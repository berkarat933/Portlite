# Domain Models — Design Spec (Adım 2)

**Date:** 2026-05-07
**Project:** Portlite — kişisel portföy / snapshot dashboard
**Scope:** `Portlite.Domain` katmanını saf POCO domain modelleriyle doldurmak. EF Core konfigürasyonu, DbContext, persistence ve validation **bu adıma dahil değildir** (sonraki adımlarda).

## Bağlam

Önceki adım (Adım 1): solution iskeleti kuruldu — `Portlite.Api`, `Portlite.Domain`, `Portlite.Shared`, `Portlite.Web` (Blazor WASM). API ve Web ayağa kaldırılıp default şablonlarıyla doğrulandı. `Portlite.Domain` şu an boş.

Stack kararları (önceki oturumdan):
- Backend: ASP.NET Core 8 + EF Core
- DB: Azure SQL
- Frontend: Blazor WASM
- Fiyat verisi: Finnhub / Alpha Vantage (US hisse + opsiyon)
- PDF: QuestPDF (ileride)

Kapsam kararları:
- Veri girişi önce manuel, sonra JSON parse import
- Tek kullanıcı (multi-user sonra)
- Frontend dahil tek pakette teslim
- Adım adım, her adım bütün halinde teslim

## Domain modeli yaklaşımı

**Trade-driven model.** Trade'ler tek doğruluk kaynağı; pozisyonlar runtime'da hesaplanır. Günlük portföy değerleri ayrı snapshot tablosunda tutulur (KPI ve grafik için).

Reddedilenler:
- Position-tablo: hızlı sorgu ama Trade ↔ Position senkron tutma yükü, tek kullanıcı için gereksiz.
- Event-sourced hibrit: bu boyut için overkill.

## Klasör yapısı

```
Portlite.Domain/
├── Common/
│   ├── BaseEntity.cs
│   └── Money.cs
├── Enums/
│   ├── AssetType.cs
│   ├── TradeSide.cs
│   ├── OptionType.cs
│   ├── CashTxType.cs
│   └── CurrencyCode.cs
└── Entities/
    ├── SubPortfolio.cs
    ├── Asset.cs
    ├── OptionDetail.cs
    ├── Trade.cs
    ├── CashTransaction.cs
    ├── PriceSnapshot.cs
    └── PortfolioValueSnapshot.cs
```

## Common types

**`BaseEntity`** (abstract)
- `Guid Id`
- `DateTime CreatedAt`
- `DateTime UpdatedAt`

**`Money`** (`readonly record struct`)
- `decimal Amount`
- `CurrencyCode Currency`

İleride USD↔TRY dönüşümü için tek nokta. EF Core tarafında Adım 3'te owned type / value converter olarak konfigüre edilecek.

## Enums

**`AssetType`** — `Stock`, `Option`
**`TradeSide`** — `Buy`, `Sell`
**`OptionType`** — `Call`, `Put`
**`CashTxType`** — `Deposit`, `Withdraw`, `Dividend`, `Fee`, `Interest`
**`CurrencyCode`** — `USD`, `TRY`

Yeni para birimi / işlem tipi gerektiğinde enum'a eklenir.

## Entities

### `SubPortfolio` — kullanıcının kendi tanımladığı alt portföyler
- `string Name` (örn. "1 Yıl Tut ve Sus", "Moonshot", "Swings", "Temettü")
- `string Code` (kısa tanım: "P1", "P2", … — UI ve grafiklerde)
- `string? Description`
- `int DisplayOrder`
- `bool IsActive`
- Navigation: `ICollection<Trade>`, `ICollection<CashTransaction>`, `ICollection<PortfolioValueSnapshot>`

Code unique olmalı (Adım 3'te DB seviyesinde).

### `Asset` — sembol kataloğu
- `string Symbol` (alternate key, örn. "AAPL", "BTC-USD", "AAPL241220C00150000")
- `string Name` (örn. "Apple Inc.")
- `AssetType Type`
- `CurrencyCode Currency`
- `OptionDetail? OptionDetail` (Type=Option iken zorunlu, owned/1-1)
- Navigation: `ICollection<Trade>`, `ICollection<PriceSnapshot>`

Symbol unique. Cash kasıtlı olarak Asset değil — bakiye `CashTransaction`'lardan türer.

### `OptionDetail` — Asset'in opsiyon tarafı (owned)
- `string UnderlyingSymbol`
- `OptionType OptionType`
- `decimal Strike`
- `DateOnly Expiry`
- `int Multiplier` (default 100)

EF Core tarafında `Asset` üzerinde owned entity olarak konfigüre edilir.

### `Trade` — alış/satış kaydı
- `Guid SubPortfolioId` → SubPortfolio
- `string AssetSymbol` → Asset
- `TradeSide Side`
- `decimal Quantity` (opsiyonlarda kontrat sayısı)
- `decimal Price` (birim fiyat; opsiyonlarda kontrat başı premium)
- `decimal Fee`
- `DateTime ExecutedAt`
- `string? Notes`
- Navigation: `SubPortfolio`, `Asset`

### `CashTransaction` — para akışı
- `Guid SubPortfolioId` → SubPortfolio
- `CashTxType Type`
- `Money Amount`
- `DateTime OccurredAt`
- `string? Reference` (örn. "AAPL Q3 dividend")
- `string? Notes`
- Navigation: `SubPortfolio`

Trade'den ayrı tutuldu — semantik farklı (Buy/Sell vs Deposit/Dividend).

### `PriceSnapshot` — sembol günlük fiyat
- `string AssetSymbol` → Asset
- `DateOnly Date`
- `decimal Close`
- `decimal? Open`, `decimal? High`, `decimal? Low` (opsiyonel)
- `string Source` ("Finnhub", "AlphaVantage", "Manual")
- Navigation: `Asset`

Unique: (AssetSymbol, Date).

### `PortfolioValueSnapshot` — alt portföy günlük değeri
- `Guid SubPortfolioId` → SubPortfolio
- `DateOnly Date`
- `Money MarketValue`
- `Money CostBasis`
- `Money RealizedPnL`
- `Money UnrealizedPnL`
- Navigation: `SubPortfolio`

Unique: (SubPortfolioId, Date). KPI'lar (Toplam / SonGün / YTD / AllTime) bu tablodan hesaplanır.

## İlişki diyagramı (özet)

```
SubPortfolio 1─┬─N Trade ─N─1 Asset ─1─0..1 OptionDetail (owned)
               ├─N CashTransaction
               └─N PortfolioValueSnapshot

Asset 1─N PriceSnapshot
```

## Tasarım kararları (gerekçeli)

1. **Cash ayrı tablo** (`CashTransaction`), Trade içine sıkıştırılmadı — Buy/Sell ile Deposit/Dividend semantik olarak farklı; alanları zorlamak modeli kirletir.
2. **Money value object** — para birimi taşıyan tüm yerler (`CashTransaction.Amount`, snapshot alanları) tek tipte; ileride conversion service tek noktada bağlanır. Trade'de ayrı bir Currency alanı yok — Asset.Currency üzerinden türer (bir hisseyi kendi kotasyon para birimi dışında almak modelin kapsamında değil).
3. **Position kalıcı değil** — Trade'lerden runtime hesaplanır. Adım 4'te `IPositionCalculator` servisi tasarlanacak; gerekirse memory cache ile hızlandırılır.
4. **Multi-currency**: Trade ve CashTx kendi para birimlerini taşır. Snapshot'lar tek raporlama para birimine (varsayılan USD) dönüştürülmüş şekilde tutulur — KPI tutarlılığı için.
5. **Sözlük (glossary)** — domain entity değil. Adım 7'de Blazor tarafında static markdown / JSON yeter. YAGNI.
6. **Validation** — Adım 2'de **yok**. Pure POCO. Validation Adım 4'te (uygulama servisleri) FluentValidation veya manuel guard ile.
7. **No EF dependency** — `Portlite.Domain` projesi hiçbir EF Core paketine referans vermez; tamamen framework-bağımsız kalır. EF konfigürasyonu Adım 3'te ayrı bir `Portlite.Infrastructure` katmanında (veya `Portlite.Api` içinde) yapılır.

## Test edilebilirlik

Bu adımda kod salt-veri (data-only). Behavior yok → unit test yok. İleride `IPositionCalculator` ve hesap servisleri için test gelecek.

## Tamamlanma kriteri (Adım 2)

- [ ] `Portlite.Domain` derlenir, hata vermez.
- [ ] Tüm entity, enum ve value type listede sıralanan alanlarla mevcut.
- [ ] `Portlite.Domain.csproj`'da hiçbir EF Core / external paket referansı yok.
- [ ] Solution `dotnet build` ile temiz derlenir.

## Sonraki adım önizlemesi (Adım 3)

`Portlite.Infrastructure` (veya benzeri) katmanında EF Core, DbContext, owned type ve unique index konfigürasyonları + ilk migration + Azure SQL connection.
