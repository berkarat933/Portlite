# Portföy AI Analizi — Tasarım Dokümanı

**Tarih:** 2026-05-07
**Durum:** Onaylandı, implementation'a hazır
**Hedef sürüm:** Portlite v0.X (mevcut single-user dashboard)

## Bağlam

Kullanıcı, Portlite dashboard'unda mevcut portföy state'ini AI'ya analiz ettirip yapılandırılmış bir uyarı + öneri listesi almak istiyor. Bu liste; konsantrasyon riski, sektör dengesizliği, pozisyon büyüklüğü bayrakları gibi sağlık kontrollerinin yanı sıra "şunu trim et / şunu ekle / piyasa şu durumda" gibi stratejik tavsiyeleri de kapsayacak. Kullanıcı manuel buton ile tetiklemek istiyor (otomatik schedule yok), bütçe-dostu olmalı, Azure ekosistemi içinde kalmalı (faturalama tek noktada).

Bugüne kadar dashboard sadece raw veriyi (KPI, pozisyonlar, snapshot, dağılım donut, performans grafiği) gösteriyor. AI katmanı, kullanıcının manuel olarak yapacağı analizi otomatize edecek.

## Hedef ve hedef-olmayan

**Hedef**
- Tek tıkla "şu an portföy nasıl, neye dikkat etmeli, ne yapmalı" cevabı
- Yapılandırılmış JSON çıktı → frontend'de listelenebilir, filtrelenebilir
- Geçmiş analizleri sakla (history için)
- Aynı portföy state'i için cache → gereksiz token harcama yok
- Maliyet: aylık < $5

**Hedef-olmayan**
- Otomatik trade execution (sadece tavsiye, otomatik buy/sell yok)
- Real-time piyasa haberleri / news ingestion (v2)
- Multi-user / paylaşılan analiz (single-user proje)
- Backtesting / what-if simulator (v3)

## Yüksek seviye mimari

```
[Frontend (Blazor WASM)]
   └─ Dashboard "Analiz Et" butonu
   └─ AnalysisModal.razor (4 panel: özet/uyarılar/öneriler/context)
   │
   ▼ POST /api/portfolios/{id}/analyze
[Portlite.Api]
   └─ AnalysisController
   └─ PortfolioAnalysisService
        ├─ Veri toplar (PositionCalculator, snapshots, dağılım, sektör)
        ├─ Cache check (PortfolioAnalyses tablosu, content hash)
        ├─ Prompt build (Türkçe, strict JSON output schema)
        ├─ AI çağırı → Azure AI Foundry (Claude Sonnet 4.6)
        ├─ Yanıt parse + validate
        └─ DB'ye kaydet, DTO döner
   │
   ▼ HTTPS
[Azure AI Foundry]
   └─ Claude Sonnet 4.6 deployment
```

## Bileşenler

### Backend

#### `PortfolioAnalysisService` (yeni)
**Konum:** `src/Portlite.Api/Services/PortfolioAnalysisService.cs`

**Sorumluluk:** Portföy state'ini topla, prompt build et, AI'yı çağır, sonucu yapılandırılmış DTO olarak döner.

**Bağımlılıklar:**
- `PortliteDbContext`
- `PositionCalculator` (mevcut)
- `PortfolioSnapshotService` (snapshot/cash hesabı için)
- `IAiAnalysisClient` (yeni interface — Foundry'yi soyutlar, test edilebilir tutar)

**Public surface:**
```csharp
public class PortfolioAnalysisService
{
    Task<PortfolioAnalysisDto> AnalyzeAsync(Guid portfolioId, bool forceRefresh = false, CancellationToken ct);
    Task<List<PortfolioAnalysisDto>> GetHistoryAsync(Guid portfolioId, int take = 10, CancellationToken ct);
}
```

#### `IAiAnalysisClient` + `AzureFoundryAnalysisClient` (yeni)
**Konum:** `src/Portlite.Infrastructure/Ai/`

```csharp
public interface IAiAnalysisClient
{
    Task<string> CompleteJsonAsync(string systemPrompt, string userPrompt, CancellationToken ct);
}
```

**`AzureFoundryAnalysisClient`** — `Azure.AI.Inference` SDK kullanır. Foundry endpoint'i + API key config'ten gelir. JSON output mode aktif.

#### `AnalysisController` (yeni)
**Konum:** `src/Portlite.Api/Controllers/AnalysisController.cs`

**Endpoints:**
- `POST /api/portfolios/{id}/analyze?forceRefresh=false` → `PortfolioAnalysisDto`
- `GET /api/portfolios/{id}/analyses?take=10` → `List<PortfolioAnalysisDto>` (history)

#### `PortfolioAnalysis` entity (yeni)
**Konum:** `src/Portlite.Domain/Entities/PortfolioAnalysis.cs`

```csharp
public class PortfolioAnalysis : BaseEntity
{
    public Guid SubPortfolioId { get; set; }
    public DateTime GeneratedAt { get; set; }
    public string ContentHash { get; set; } = "";    // cache invalidation key
    public string ResultJson { get; set; } = "";     // serialized AnalysisResult
    public int InputTokens { get; set; }
    public int OutputTokens { get; set; }
    public SubPortfolio SubPortfolio { get; set; } = null!;
}
```

**Migration:** `AddPortfolioAnalyses` — tek tablo, FK SubPortfolioId, index `(SubPortfolioId, GeneratedAt DESC)`.

#### DTOs (yeni)
**Konum:** `src/Portlite.Shared/Dtos/AnalysisDtos.cs`

```csharp
public record PortfolioAnalysisDto(
    Guid Id,
    Guid SubPortfolioId,
    DateTime GeneratedAt,
    string Summary,
    List<AnalysisWarningDto> Warnings,
    List<AnalysisSuggestionDto> Suggestions,
    string MarketContext,
    bool FromCache);

public record AnalysisWarningDto(string Severity, string Title, string Detail);
//   Severity ∈ { "high", "med", "low" }

public record AnalysisSuggestionDto(string Priority, string Action, string Reasoning);
//   Priority ∈ { "high", "med", "low" }
```

#### Prompt tasarımı

**System prompt (sabit):**
> Sen deneyimli bir portföy analistisin. Kullanıcının ABD hisse portföy state'ini al, kısa ve aksiyon-alınabilir bir analiz yap. Yanıtın MUTLAKA aşağıdaki JSON şemasında olsun (başka metin yok):
>
> ```json
> {
>   "summary": "2-3 cümle Türkçe özet",
>   "warnings": [{ "severity": "high|med|low", "title": "...", "detail": "..." }],
>   "suggestions": [{ "priority": "high|med|low", "action": "...", "reasoning": "..." }],
>   "marketContext": "Genel piyasa yorumu, 1-2 cümle"
> }
> ```
>
> Maksimum 5 uyarı, 5 öneri. Türkçe yaz. Spesifik ol — "diversifikasyona dikkat et" değil, "NVDA portföyünün %78'i, %30'a indirilmesi düşünülebilir" gibi sayılarla konuş.

**User prompt:** Portföy snapshot'u JSON olarak — pozisyonlar (sembol/miktar/avg cost/güncel fiyat/MV/PnL), nakit, son 30g performans, top mover'lar, dağılım yüzdeleri.

#### Cache stratejisi
- **Content hash:** SHA256 of `(snapshotDate, sortedPositionList(symbol+quantity), cashAmount.RoundToHundred)`
- Aynı hash'te ≤ 1 saat → stored result döner (`FromCache=true`)
- `forceRefresh=true` veya farklı hash → yeni analiz

### Frontend

#### Dashboard (`Pages/Home.razor`) — modifiye
- Hero kartının yanına / üstüne küçük buton ekle: **🤖 AI Analizi**
- Click → `AnalysisModal` aç

#### `AnalysisModal.razor` (yeni)
**Konum:** `src/Portlite.Web/Shared/AnalysisModal.razor`

**Layout:**
- Modal genişliği 720
- Header: "Portföy Analizi" + "Son: {GeneratedAt}" + "Yeniden çalıştır" butonu
- Body 4 panel:
  1. **Özet** — büyük metin kartı, açık zemin
  2. **Uyarılar** — severity'ye göre renk (high=kırmızı, med=sarı, low=gri); ikon + title bold + detail küçük
  3. **Öneriler** — priority'ye göre yeşil tonları; action bold + reasoning küçük
  4. **Piyasa context** — italik gri, ayırıcı çizginin altında

**Loading state:** Skeleton + "Analiz ediliyor… (~5 sn)"
**Cache state:** Header'da "💾 cache'den" rozeti

#### `ApiClient.cs` (mevcut) — yeni metotlar
```csharp
Task<PortfolioAnalysisDto?> AnalyzePortfolioAsync(Guid id, bool forceRefresh = false);
Task<List<PortfolioAnalysisDto>?> GetAnalysisHistoryAsync(Guid id);
```

### Config

**`appsettings.Development.json`** — sadece şema:
```json
"AzureFoundry": {
  "Endpoint": "",
  "ApiKey": "",
  "Model": "anthropic-claude-sonnet-4-6",
  "MaxOutputTokens": 1500
}
```

**user-secrets** (gerçek değerler):
```
dotnet user-secrets set "AzureFoundry:Endpoint" "https://xxx.services.ai.azure.com/"
dotnet user-secrets set "AzureFoundry:ApiKey" "xxx"
```

**`Program.cs`:**
```csharp
builder.Services.Configure<AzureFoundryOptions>(builder.Configuration.GetSection("AzureFoundry"));
builder.Services.AddSingleton<IAiAnalysisClient, AzureFoundryAnalysisClient>();
builder.Services.AddScoped<PortfolioAnalysisService>();
```

### NuGet bağımlılıkları
- `Azure.AI.Inference` (Foundry uniform API)
- `Azure.Identity` (DefaultAzureCredential ileride managed identity için)

## Hata yönetimi

| Senaryo | Davranış |
|---|---|
| Foundry endpoint timeout | 30 sn timeout, 1 retry. Başarısızsa 503 + Türkçe mesaj |
| API key eksik | 500 + "AI servisi yapılandırılmamış" |
| Yanıt JSON parse edilemez | Logla + 502 + "AI yanıtı geçersiz, tekrar deneyin" |
| Yanıt schema'ya uymuyor | Validate (severity ∈ enum vs.); başarısızsa parse hatası gibi davran |
| Portföy hiç pozisyon içermiyor | 400 + "Analiz için en az 1 pozisyon gerekli" |
| Rate limit (429) | 1 sn bekle, retry. Hâlâ başarısızsa 429 propagate |

## Güvenlik / gizlilik

- Portföy verisi (semboller, miktarlar, $ tutarlar) Azure Foundry'ye gönderilir. Azure data residency anlaşmasına tabi.
- Kişi adı, hesap numarası vs. gönderilmiyor — sadece sembol/sayı.
- API key user-secrets içinde, repo'da plaintext yok.
- Foundry üzerinde Anthropic Claude default olarak training'e dahil edilmez (MS terms).

## Maliyet

| Metrik | Değer |
|---|---|
| Input token / analiz | ~3K-5K (portfolio JSON + system prompt) |
| Output token / analiz | ~1K-1.5K (4 bölüm yapılandırılmış JSON) |
| Sonnet 4.6 input fiyatı | $3 / 1M token |
| Sonnet 4.6 output fiyatı | $15 / 1M token |
| **Analiz başına maliyet** | **~$0.04 - $0.06** |
| Aylık 20 analiz | ~$1 |
| Aylık 100 analiz | ~$5 |

Cache sayesinde "F5 spam" maliyet yaratmaz.

## Test stratejisi

- **Unit test:** `PortfolioAnalysisService` — mock `IAiAnalysisClient`, prompt content kontrolü, cache hit/miss, hash hesaplama. (`tests/Portlite.Api.Tests/Services/`)
- **Integration test:** `AnalysisController` → in-memory DB, mock client, end-to-end POST. (`tests/Portlite.Api.Tests/Controllers/`)
- **Manuel smoke:** Gerçek Foundry deployment'ı ile bir kez "real" analiz üretip yanıtı görsel kontrol et.

## Kritik dosyalar

**Yeni:**
- `src/Portlite.Domain/Entities/PortfolioAnalysis.cs`
- `src/Portlite.Shared/Dtos/AnalysisDtos.cs`
- `src/Portlite.Infrastructure/Ai/IAiAnalysisClient.cs`
- `src/Portlite.Infrastructure/Ai/AzureFoundryAnalysisClient.cs`
- `src/Portlite.Infrastructure/Ai/AzureFoundryOptions.cs`
- `src/Portlite.Api/Services/PortfolioAnalysisService.cs`
- `src/Portlite.Api/Controllers/AnalysisController.cs`
- `src/Portlite.Web/Shared/AnalysisModal.razor`
- `src/Portlite.Infrastructure/Migrations/<timestamp>_AddPortfolioAnalyses.cs` (EF generated)

**Modifiye:**
- `src/Portlite.Infrastructure/Persistence/PortliteDbContext.cs` — `DbSet<PortfolioAnalysis>` + entity config
- `src/Portlite.Api/Program.cs` — DI register
- `src/Portlite.Api/appsettings.Development.json` — `AzureFoundry` section şablonu
- `src/Portlite.Web/Pages/Home.razor` — buton + modal binding
- `src/Portlite.Web/Api/ApiClient.cs` — yeni iki metot

## Verification (kabul kriterleri)

1. Azure Foundry endpoint + API key user-secrets'a set'lendikten sonra `dotnet run` çalışır, hata atmaz
2. Dashboard'da yeni "AI Analizi" butonu görünür ve aktif olur (portföyde 1+ pozisyon olduğunda)
3. Butona tıklanınca modal açılır, "Analiz ediliyor…" gösterir, ~5 sn sonra dolu liste gelir
4. Yanıt 4 bölüm halinde (özet/uyarılar/öneriler/context) yapılandırılmış olarak görünür
5. Severity/priority renkleri doğru uygulanır (high=kırmızı/yeşil)
6. 1 saat içinde tekrar tıklarsan "💾 cache'den" rozeti görünür, anlık döner
7. "Yeniden çalıştır" force refresh tetikler, yeni analiz gelir
8. DB'de `PortfolioAnalyses` tablosunda kayıt birikir (history için)
9. Pozisyon değişikliği (yeni trade) sonrası butonu çağırırsan cache hit olmaz, yeni analiz gelir
10. API key yanlışsa anlamlı hata mesajı: "AI servisi yapılandırılmamış" 500 ile

## İmplementation sırası (kabaca)

Detaylı plan writing-plans skill'i ile çıkacak. Kabaca:
1. Domain + DTO + migration
2. `IAiAnalysisClient` + Azure Foundry implementation
3. `PortfolioAnalysisService` + cache logic
4. Controller + endpoint
5. Frontend modal + button + binding
6. End-to-end test (gerçek Foundry deployment ile manuel)
