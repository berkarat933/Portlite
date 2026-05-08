# Portföy AI Analizi Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dashboard'a tek tıkla çalışan AI portföy analizi ekle — Claude Sonnet 4.6'yı Azure AI Foundry üzerinden çağırır, yapılandırılmış uyarı + öneri listesi döndürür ve modal'da gösterir.

**Architecture:** Single-tenant ASP.NET Core 8 + Blazor WASM. Yeni `PortfolioAnalysisService` portföy state'i toplar, content-hash ile 1 saatlik cache kontrolü yapar, Azure Foundry'ye JSON-mode prompt atar. Sonuç `PortfolioAnalyses` tablosunda saklanır + DTO olarak frontend'e döner. Frontend yeni `AnalysisModal.razor` ile 4 bölüm halinde (özet/uyarılar/öneriler/context) render eder.

**Tech Stack:** .NET 8, EF Core 8, Azure SQL, Blazor WASM, Radzen.Blazor, Azure.AI.Inference SDK, xUnit (yeni test projesi), user-secrets.

**Notes:**
- Working dir git repo değil — "commit" adımları yerine `dotnet build` + manuel smoke test ile checkpoint koyuyoruz
- Mevcut DBContext owned-types pattern kullanıyor (Money struct ComplexProperty), aynı pattern'i takip et
- Portföyün test ID'si: `252b389b-36a9-420d-b962-6f0f16505f82`

---

## Task 1: Domain entity + DbSet

**Files:**
- Create: `src/Portlite.Domain/Entities/PortfolioAnalysis.cs`
- Modify: `src/Portlite.Infrastructure/Persistence/PortliteDbContext.cs` (DbSet + entity config)

- [ ] **Step 1: Entity class oluştur**

`src/Portlite.Domain/Entities/PortfolioAnalysis.cs`:
```csharp
namespace Portlite.Domain.Entities;

public class PortfolioAnalysis : BaseEntity
{
    public Guid SubPortfolioId { get; set; }
    public DateTime GeneratedAt { get; set; }
    public string ContentHash { get; set; } = string.Empty;
    public string ResultJson { get; set; } = string.Empty;
    public int InputTokens { get; set; }
    public int OutputTokens { get; set; }

    public SubPortfolio SubPortfolio { get; set; } = null!;
}
```

- [ ] **Step 2: DbContext'e DbSet + config ekle**

`src/Portlite.Infrastructure/Persistence/PortliteDbContext.cs` — `DbSet` listesine ekle:
```csharp
public DbSet<PortfolioAnalysis> PortfolioAnalyses => Set<PortfolioAnalysis>();
```

`OnModelCreating` içine ekle (mevcut entity config'lerinin altına):
```csharp
modelBuilder.Entity<PortfolioAnalysis>(b =>
{
    b.ToTable("PortfolioAnalyses");
    b.Property(x => x.ContentHash).HasMaxLength(64).IsRequired();
    b.Property(x => x.ResultJson).IsRequired();
    b.HasOne(x => x.SubPortfolio)
        .WithMany()
        .HasForeignKey(x => x.SubPortfolioId)
        .OnDelete(DeleteBehavior.Cascade);
    b.HasIndex(x => new { x.SubPortfolioId, x.GeneratedAt }).IsDescending(false, true);
    b.HasIndex(x => new { x.SubPortfolioId, x.ContentHash });
});
```

- [ ] **Step 3: Build ile doğrula**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Infrastructure/Portlite.Infrastructure.csproj --nologo -v q`
Expected: `Build succeeded. 0 Error(s)`

---

## Task 2: EF migration

**Files:**
- Create: `src/Portlite.Infrastructure/Migrations/<timestamp>_AddPortfolioAnalyses.cs` (EF generated)

- [ ] **Step 1: Migration oluştur**

Run:
```bash
cd c:/Users/berk/Portlite
dotnet ef migrations add AddPortfolioAnalyses \
  --project src/Portlite.Infrastructure \
  --startup-project src/Portlite.Api \
  --output-dir Migrations
```
Expected: `Done. To undo this action, use 'ef migrations remove'`

- [ ] **Step 2: Migration içeriğini kontrol et**

Açılan dosyada `migrationBuilder.CreateTable(name: "PortfolioAnalyses", ...)` ile beklenen kolonların (Id, SubPortfolioId, GeneratedAt, ContentHash, ResultJson, InputTokens, OutputTokens, CreatedAt, UpdatedAt) ve 2 index'in olduğunu doğrula. Sorun varsa migration'ı sil, model'i düzelt, yeniden oluştur.

- [ ] **Step 3: Migration'ı uygula**

Run:
```bash
dotnet ef database update \
  --project src/Portlite.Infrastructure \
  --startup-project src/Portlite.Api
```
Expected: `Applying migration 'AddPortfolioAnalyses'... Done.`

---

## Task 3: Shared DTOs

**Files:**
- Create: `src/Portlite.Shared/Dtos/AnalysisDtos.cs`

- [ ] **Step 1: DTO record'larını yaz**

`src/Portlite.Shared/Dtos/AnalysisDtos.cs`:
```csharp
namespace Portlite.Shared.Dtos;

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

public record AnalysisSuggestionDto(string Priority, string Action, string Reasoning);

// AI'dan parse edilen ham yanıt — Severity/Priority validate edildikten sonra DTO'ya dönüştürülür
public record AnalysisResultRaw(
    string Summary,
    List<AnalysisWarningDto> Warnings,
    List<AnalysisSuggestionDto> Suggestions,
    string MarketContext);
```

- [ ] **Step 2: Build ile doğrula**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Shared/Portlite.Shared.csproj --nologo -v q`
Expected: `Build succeeded. 0 Error(s)`

---

## Task 4: Azure Foundry options + client interface

**Files:**
- Create: `src/Portlite.Infrastructure/Ai/AzureFoundryOptions.cs`
- Create: `src/Portlite.Infrastructure/Ai/IAiAnalysisClient.cs`

- [ ] **Step 1: Options class**

`src/Portlite.Infrastructure/Ai/AzureFoundryOptions.cs`:
```csharp
namespace Portlite.Infrastructure.Ai;

public class AzureFoundryOptions
{
    public const string SectionName = "AzureFoundry";
    public string Endpoint { get; set; } = string.Empty;
    public string ApiKey { get; set; } = string.Empty;
    public string Model { get; set; } = "anthropic-claude-sonnet-4-6";
    public int MaxOutputTokens { get; set; } = 1500;
    public int TimeoutSeconds { get; set; } = 30;
}
```

- [ ] **Step 2: Client interface**

`src/Portlite.Infrastructure/Ai/IAiAnalysisClient.cs`:
```csharp
namespace Portlite.Infrastructure.Ai;

public interface IAiAnalysisClient
{
    Task<AiCompletionResult> CompleteJsonAsync(
        string systemPrompt,
        string userPrompt,
        CancellationToken ct = default);
}

public record AiCompletionResult(string Content, int InputTokens, int OutputTokens);
```

- [ ] **Step 3: Build doğrula**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Infrastructure/Portlite.Infrastructure.csproj --nologo -v q`
Expected: `Build succeeded.`

---

## Task 5: Azure Foundry HTTP client implementation

**Files:**
- Create: `src/Portlite.Infrastructure/Ai/AzureFoundryAnalysisClient.cs`
- Modify: `src/Portlite.Infrastructure/Portlite.Infrastructure.csproj` (NuGet package)

- [ ] **Step 1: NuGet ekle**

Run:
```bash
cd c:/Users/berk/Portlite
dotnet add src/Portlite.Infrastructure package Azure.AI.Inference --version 1.0.0-beta.5
```
Expected: `info : PackageReference for package 'Azure.AI.Inference' ... added to file 'Portlite.Infrastructure.csproj'`

(Eğer 1.0.0-beta.5 mevcut değilse en son `1.0.0-beta.*` sürümünü kullan — `dotnet package search Azure.AI.Inference --prerelease` ile listele.)

- [ ] **Step 2: Client implementation**

`src/Portlite.Infrastructure/Ai/AzureFoundryAnalysisClient.cs`:
```csharp
using Azure;
using Azure.AI.Inference;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;

namespace Portlite.Infrastructure.Ai;

public class AzureFoundryAnalysisClient : IAiAnalysisClient
{
    private readonly AzureFoundryOptions _opt;
    private readonly ILogger<AzureFoundryAnalysisClient> _log;
    private readonly ChatCompletionsClient _client;

    public AzureFoundryAnalysisClient(
        IOptions<AzureFoundryOptions> opt,
        ILogger<AzureFoundryAnalysisClient> log)
    {
        _opt = opt.Value;
        _log = log;

        if (string.IsNullOrWhiteSpace(_opt.Endpoint) || string.IsNullOrWhiteSpace(_opt.ApiKey))
            throw new InvalidOperationException(
                "AzureFoundry:Endpoint veya AzureFoundry:ApiKey ayarlanmamış. " +
                "user-secrets ile setle: dotnet user-secrets set \"AzureFoundry:Endpoint\" \"...\"");

        _client = new ChatCompletionsClient(
            new Uri(_opt.Endpoint),
            new AzureKeyCredential(_opt.ApiKey));
    }

    public async Task<AiCompletionResult> CompleteJsonAsync(
        string systemPrompt,
        string userPrompt,
        CancellationToken ct = default)
    {
        var req = new ChatCompletionsOptions
        {
            Model = _opt.Model,
            MaxTokens = _opt.MaxOutputTokens,
            Temperature = 0.3f,
            ResponseFormat = ChatCompletionsResponseFormat.CreateJsonFormat(),
        };
        req.Messages.Add(new ChatRequestSystemMessage(systemPrompt));
        req.Messages.Add(new ChatRequestUserMessage(userPrompt));

        using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        cts.CancelAfter(TimeSpan.FromSeconds(_opt.TimeoutSeconds));

        try
        {
            Response<ChatCompletions> resp = await _client.CompleteAsync(req, cts.Token);
            var content = resp.Value.Content ?? string.Empty;
            var usage = resp.Value.Usage;
            return new AiCompletionResult(content, usage?.PromptTokens ?? 0, usage?.CompletionTokens ?? 0);
        }
        catch (RequestFailedException ex)
        {
            _log.LogError(ex, "Azure Foundry call failed: {Status} {Message}", ex.Status, ex.Message);
            throw new InvalidOperationException(
                $"AI servis çağrısı başarısız (HTTP {ex.Status}). Endpoint/key/deployment'ı kontrol et.", ex);
        }
    }
}
```

- [ ] **Step 3: Build doğrula**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Infrastructure/Portlite.Infrastructure.csproj --nologo -v q`
Expected: `Build succeeded.`

Eğer `Azure.AI.Inference` API'si farklıysa (`ChatCompletionsResponseFormat.CreateJsonFormat()` yok, vs.), package version'ı kontrol et — bu API beta'da hızlı değişiyor. Hata varsa NuGet'in en güncel beta sürümünü dene ve method imzalarını ona göre güncelle.

---

## Task 6: PortfolioAnalysisService — veri toplama + prompt

**Files:**
- Create: `src/Portlite.Api/Services/PortfolioAnalysisService.cs`

- [ ] **Step 1: Service skeleton + veri toplama**

`src/Portlite.Api/Services/PortfolioAnalysisService.cs`:
```csharp
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using Microsoft.EntityFrameworkCore;
using Portlite.Domain.Common;
using Portlite.Domain.Entities;
using Portlite.Domain.Enums;
using Portlite.Infrastructure.Ai;
using Portlite.Infrastructure.Persistence;
using Portlite.Shared.Dtos;

namespace Portlite.Api.Services;

public class PortfolioAnalysisService
{
    private readonly PortliteDbContext _db;
    private readonly PositionCalculator _positions;
    private readonly PortfolioSnapshotService _snapshots;
    private readonly IAiAnalysisClient _ai;
    private readonly ILogger<PortfolioAnalysisService> _log;
    private static readonly TimeSpan CacheTtl = TimeSpan.FromHours(1);

    public PortfolioAnalysisService(
        PortliteDbContext db,
        PositionCalculator positions,
        PortfolioSnapshotService snapshots,
        IAiAnalysisClient ai,
        ILogger<PortfolioAnalysisService> log)
    {
        _db = db;
        _positions = positions;
        _snapshots = snapshots;
        _ai = ai;
        _log = log;
    }

    public async Task<PortfolioAnalysisDto> AnalyzeAsync(
        Guid subPortfolioId, bool forceRefresh, CancellationToken ct = default)
    {
        var portfolio = await _db.SubPortfolios.FindAsync([subPortfolioId], ct)
            ?? throw new NotFoundException($"SubPortfolio {subPortfolioId} not found.");

        var positions = (await _positions.CalculateForPortfolioAsync(subPortfolioId, ct))
            .Where(p => p.Quantity > 0)
            .ToList();
        if (positions.Count == 0)
            throw new BadRequestException("Analiz için en az 1 açık pozisyon gerekli.");

        var cash = await _snapshots.CalculateCashBalanceAsync(subPortfolioId, CurrencyCode.USD, ct);
        var snapshots = await _db.PortfolioValueSnapshots
            .Where(s => s.SubPortfolioId == subPortfolioId)
            .OrderByDescending(s => s.Date).Take(30)
            .ToListAsync(ct);

        var hash = ComputeContentHash(positions, cash, snapshots.FirstOrDefault()?.Date);

        if (!forceRefresh)
        {
            var cached = await _db.PortfolioAnalyses
                .Where(a => a.SubPortfolioId == subPortfolioId && a.ContentHash == hash)
                .OrderByDescending(a => a.GeneratedAt)
                .FirstOrDefaultAsync(ct);
            if (cached is not null && DateTime.UtcNow - cached.GeneratedAt < CacheTtl)
            {
                _log.LogInformation("Analysis cache hit for {Portfolio}", subPortfolioId);
                return Hydrate(cached, fromCache: true);
            }
        }

        var (system, user) = BuildPrompts(portfolio.Name, positions, cash, snapshots);
        var ai = await _ai.CompleteJsonAsync(system, user, ct);

        AnalysisResultRaw parsed;
        try
        {
            parsed = JsonSerializer.Deserialize<AnalysisResultRaw>(ai.Content,
                new JsonSerializerOptions { PropertyNameCaseInsensitive = true })
                ?? throw new InvalidOperationException("AI yanıtı boş geldi.");
        }
        catch (JsonException ex)
        {
            _log.LogError(ex, "AI JSON parse failed. Raw: {Raw}", ai.Content);
            throw new InvalidOperationException("AI yanıtı JSON olarak parse edilemedi.", ex);
        }

        ValidateResult(parsed);

        var entity = new PortfolioAnalysis
        {
            SubPortfolioId = subPortfolioId,
            GeneratedAt = DateTime.UtcNow,
            ContentHash = hash,
            ResultJson = JsonSerializer.Serialize(parsed),
            InputTokens = ai.InputTokens,
            OutputTokens = ai.OutputTokens
        };
        _db.PortfolioAnalyses.Add(entity);
        await _db.SaveChangesAsync(ct);

        return Hydrate(entity, fromCache: false);
    }

    public async Task<List<PortfolioAnalysisDto>> GetHistoryAsync(
        Guid subPortfolioId, int take, CancellationToken ct = default)
    {
        var rows = await _db.PortfolioAnalyses
            .Where(a => a.SubPortfolioId == subPortfolioId)
            .OrderByDescending(a => a.GeneratedAt).Take(take)
            .ToListAsync(ct);
        return rows.Select(r => Hydrate(r, fromCache: true)).ToList();
    }

    // Implementations follow in next steps
    private (string system, string user) BuildPrompts(
        string portfolioName,
        List<PositionDto> positions,
        Money cash,
        List<PortfolioValueSnapshot> snapshots) => throw new NotImplementedException();

    private string ComputeContentHash(
        List<PositionDto> positions, Money cash, DateOnly? snapshotDate)
        => throw new NotImplementedException();

    private void ValidateResult(AnalysisResultRaw r) => throw new NotImplementedException();

    private PortfolioAnalysisDto Hydrate(PortfolioAnalysis a, bool fromCache)
        => throw new NotImplementedException();
}
```

- [ ] **Step 2: Helper metotları doldur**

Yukarıdaki `throw new NotImplementedException()` olan 4 metodu yer değiştir:

```csharp
private (string system, string user) BuildPrompts(
    string portfolioName,
    List<PositionDto> positions,
    Money cash,
    List<PortfolioValueSnapshot> snapshots)
{
    var system = """
Sen deneyimli bir portföy analistisin. Kullanıcının ABD hisse portföy state'ini al, kısa ve aksiyon-alınabilir bir analiz yap. Yanıtın MUTLAKA aşağıdaki JSON şemasında olsun (başka metin yok):

{
  "summary": "2-3 cümle Türkçe özet",
  "warnings": [{ "severity": "high|med|low", "title": "...", "detail": "..." }],
  "suggestions": [{ "priority": "high|med|low", "action": "...", "reasoning": "..." }],
  "marketContext": "Genel piyasa yorumu, 1-2 cümle"
}

Maksimum 5 uyarı, 5 öneri. Türkçe yaz. Spesifik ol — "diversifikasyona dikkat et" değil, "NVDA portföyünün %78'i, %30'a indirilmesi düşünülebilir" gibi sayılarla konuş. severity ve priority alanları sadece "high", "med", veya "low" olabilir.
""";

    var totalMv = positions.Sum(p => p.MarketValue ?? 0m);
    var totalEquity = totalMv + cash.Amount;

    var posData = positions.Select(p => new
    {
        symbol = p.AssetSymbol,
        name = p.AssetName,
        quantity = p.Quantity,
        avgCost = p.AverageCost,
        currentPrice = p.CurrentPrice,
        marketValue = p.MarketValue,
        unrealizedPnL = p.UnrealizedPnL,
        unrealizedPct = p.TotalCost > 0 && p.UnrealizedPnL.HasValue
            ? Math.Round(p.UnrealizedPnL.Value / p.TotalCost * 100m, 2)
            : (decimal?)null,
        weightPct = totalEquity > 0 && p.MarketValue.HasValue
            ? Math.Round(p.MarketValue.Value / totalEquity * 100m, 2)
            : (decimal?)null,
        dayChangePct = p.DayChangePercent
    });

    var snap30 = snapshots.OrderBy(s => s.Date).LastOrDefault();
    var snap0 = snapshots.OrderBy(s => s.Date).FirstOrDefault();
    var perf30Pct = (snap0 is not null && snap30 is not null && snap0.MarketValue.Amount > 0)
        ? Math.Round((snap30.MarketValue.Amount + cash.Amount - (snap0.MarketValue.Amount + cash.Amount))
            / (snap0.MarketValue.Amount + cash.Amount) * 100m, 2)
        : (decimal?)null;

    var payload = new
    {
        portfolioName,
        currency = "USD",
        totalEquity,
        totalMarketValue = totalMv,
        cashBalance = cash.Amount,
        positionCount = positions.Count,
        positions = posData,
        last30DayReturnPct = perf30Pct,
        snapshotDate = snap30?.Date.ToString("yyyy-MM-dd")
    };

    var user = "Portföy state'i:\n" + JsonSerializer.Serialize(payload, new JsonSerializerOptions
    {
        WriteIndented = true,
        Encoder = System.Text.Encodings.Web.JavaScriptEncoder.UnsafeRelaxedJsonEscaping
    });

    return (system, user);
}

private string ComputeContentHash(
    List<PositionDto> positions, Money cash, DateOnly? snapshotDate)
{
    var sb = new StringBuilder();
    sb.Append(snapshotDate?.ToString("yyyy-MM-dd") ?? "no-snap").Append('|');
    sb.Append(Math.Round(cash.Amount / 100m) * 100m).Append('|'); // round to nearest $100 to avoid micro-changes
    foreach (var p in positions.OrderBy(x => x.AssetSymbol))
        sb.Append(p.AssetSymbol).Append(':').Append(p.Quantity).Append(',');
    var bytes = Encoding.UTF8.GetBytes(sb.ToString());
    var hash = SHA256.HashData(bytes);
    return Convert.ToHexString(hash).ToLowerInvariant();
}

private void ValidateResult(AnalysisResultRaw r)
{
    if (r is null) throw new InvalidOperationException("Boş analiz sonucu");
    var validSev = new[] { "high", "med", "low" };
    foreach (var w in r.Warnings ?? new())
        if (!validSev.Contains(w.Severity?.ToLowerInvariant()))
            throw new InvalidOperationException($"Geçersiz severity: {w.Severity}");
    foreach (var s in r.Suggestions ?? new())
        if (!validSev.Contains(s.Priority?.ToLowerInvariant()))
            throw new InvalidOperationException($"Geçersiz priority: {s.Priority}");
}

private PortfolioAnalysisDto Hydrate(PortfolioAnalysis a, bool fromCache)
{
    var raw = JsonSerializer.Deserialize<AnalysisResultRaw>(a.ResultJson)!;
    return new PortfolioAnalysisDto(
        a.Id, a.SubPortfolioId, a.GeneratedAt,
        raw.Summary, raw.Warnings ?? new(), raw.Suggestions ?? new(),
        raw.MarketContext, fromCache);
}
```

- [ ] **Step 3: BadRequestException helper varsa kullan, yoksa ekle**

`src/Portlite.Api/Services/Exceptions.cs` dosyasını aç (mevcut). `NotFoundException` var. `BadRequestException` yoksa ekle:

```csharp
public class BadRequestException(string message) : Exception(message);
```

ExceptionHandler middleware'in BadRequestException'ı 400 olarak map ettiğini doğrula. `src/Portlite.Api/Middleware/` veya `Program.cs` içinde mevcut handler'a bak.

- [ ] **Step 4: Build doğrula**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Api/Portlite.Api.csproj --nologo -v q`
Expected: `Build succeeded. 0 Error(s)`

---

## Task 7: Controller + DI registration + config

**Files:**
- Create: `src/Portlite.Api/Controllers/AnalysisController.cs`
- Modify: `src/Portlite.Api/Program.cs` (DI)
- Modify: `src/Portlite.Api/appsettings.Development.json` (AzureFoundry section)

- [ ] **Step 1: Controller**

`src/Portlite.Api/Controllers/AnalysisController.cs`:
```csharp
using Microsoft.AspNetCore.Mvc;
using Portlite.Api.Services;
using Portlite.Shared.Dtos;

namespace Portlite.Api.Controllers;

[ApiController]
public class AnalysisController : ControllerBase
{
    private readonly PortfolioAnalysisService _service;

    public AnalysisController(PortfolioAnalysisService service) => _service = service;

    [HttpPost("api/portfolios/{portfolioId:guid}/analyze")]
    public Task<PortfolioAnalysisDto> Analyze(
        Guid portfolioId,
        [FromQuery] bool forceRefresh = false,
        CancellationToken ct = default)
        => _service.AnalyzeAsync(portfolioId, forceRefresh, ct);

    [HttpGet("api/portfolios/{portfolioId:guid}/analyses")]
    public Task<List<PortfolioAnalysisDto>> History(
        Guid portfolioId,
        [FromQuery] int take = 10,
        CancellationToken ct = default)
        => _service.GetHistoryAsync(portfolioId, take, ct);
}
```

- [ ] **Step 2: Program.cs — DI register**

`src/Portlite.Api/Program.cs` içinde, mevcut servis register bloğuna (`builder.Services.AddScoped<KpiService>();` civarı) ekle:

```csharp
builder.Services.Configure<AzureFoundryOptions>(
    builder.Configuration.GetSection(AzureFoundryOptions.SectionName));
builder.Services.AddSingleton<IAiAnalysisClient, AzureFoundryAnalysisClient>();
builder.Services.AddScoped<PortfolioAnalysisService>();
```

Üst kısımda using'leri ekle:
```csharp
using Portlite.Infrastructure.Ai;
```

- [ ] **Step 3: appsettings.Development.json — şablon section**

`src/Portlite.Api/appsettings.Development.json` dosyasına ekle (root-level):
```json
"AzureFoundry": {
  "Endpoint": "",
  "ApiKey": "",
  "Model": "anthropic-claude-sonnet-4-6",
  "MaxOutputTokens": 1500,
  "TimeoutSeconds": 30
}
```

(Gerçek değerler user-secrets'a Task 11'de set'lenecek; bu sadece şema.)

- [ ] **Step 4: Build + API başlatıp swagger'ı kontrol et**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Api/Portlite.Api.csproj --nologo -v q`
Expected: `Build succeeded.`

Manuel: http://localhost:5101/swagger/index.html → `POST /api/portfolios/{portfolioId}/analyze` ve `GET /api/portfolios/{portfolioId}/analyses` endpoint'leri görünmeli. (API çalışıyor olmalı, çalışmıyorsa `dotnet run --no-build --launch-profile http`.)

**Not:** API key set'lenmediği için bu endpoint'lerin çağırması bu aşamada hata verecek (`InvalidOperationException` constructor'da). Bu beklenen — Task 11'de düzelir.

---

## Task 8: Test projesi + cache & hash unit testleri

**Files:**
- Create: `tests/Portlite.Api.Tests/Portlite.Api.Tests.csproj`
- Create: `tests/Portlite.Api.Tests/Services/PortfolioAnalysisServiceTests.cs`
- Modify: `c:/Users/berk/Portlite/Portlite.sln` (test projesi sln'e eklenir)

- [ ] **Step 1: Test projesi oluştur**

Run:
```bash
cd c:/Users/berk/Portlite
dotnet new xunit -o tests/Portlite.Api.Tests
dotnet sln add tests/Portlite.Api.Tests/Portlite.Api.Tests.csproj
dotnet add tests/Portlite.Api.Tests reference src/Portlite.Api src/Portlite.Domain src/Portlite.Infrastructure src/Portlite.Shared
dotnet add tests/Portlite.Api.Tests package Microsoft.EntityFrameworkCore.InMemory
dotnet add tests/Portlite.Api.Tests package Moq
dotnet add tests/Portlite.Api.Tests package FluentAssertions
```
Expected: Tüm `dotnet add` çağrıları "added to file" mesajı verir.

- [ ] **Step 2: Failing test yaz — hash determinism**

`tests/Portlite.Api.Tests/Services/PortfolioAnalysisServiceTests.cs`:
```csharp
using FluentAssertions;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging.Abstractions;
using Moq;
using Portlite.Api.Services;
using Portlite.Domain.Common;
using Portlite.Domain.Entities;
using Portlite.Domain.Enums;
using Portlite.Infrastructure.Ai;
using Portlite.Infrastructure.Persistence;
using Portlite.Shared.Dtos;
using Xunit;

namespace Portlite.Api.Tests.Services;

public class PortfolioAnalysisServiceTests
{
    private static PortliteDbContext NewDb()
    {
        var opts = new DbContextOptionsBuilder<PortliteDbContext>()
            .UseInMemoryDatabase(Guid.NewGuid().ToString())
            .Options;
        return new PortliteDbContext(opts);
    }

    private static PortfolioAnalysisService NewService(
        PortliteDbContext db,
        Mock<IAiAnalysisClient>? aiMock = null)
    {
        aiMock ??= new Mock<IAiAnalysisClient>();
        // PositionCalculator + PortfolioSnapshotService gerçek implementasyon — DB üzerinden
        var posCalc = new PositionCalculator(db, Mock.Of<Infrastructure.MarketData.IPriceProvider>());
        var snap = new PortfolioSnapshotService(
            db, posCalc,
            Mock.Of<Infrastructure.MarketData.IPriceProvider>(),
            new PriceSnapshotStore(db),
            NullLogger<PortfolioSnapshotService>.Instance);
        return new PortfolioAnalysisService(
            db, posCalc, snap, aiMock.Object,
            NullLogger<PortfolioAnalysisService>.Instance);
    }

    [Fact]
    public async Task AnalyzeAsync_NoPositions_ThrowsBadRequest()
    {
        await using var db = NewDb();
        var portfolio = new SubPortfolio { Id = Guid.NewGuid(), Name = "T", Code = "T", DisplayOrder = 1, IsActive = true };
        db.SubPortfolios.Add(portfolio);
        await db.SaveChangesAsync();

        var svc = NewService(db);

        Func<Task> act = () => svc.AnalyzeAsync(portfolio.Id, false);
        await act.Should().ThrowAsync<BadRequestException>();
    }

    [Fact]
    public async Task AnalyzeAsync_CacheHit_DoesNotCallAi()
    {
        await using var db = NewDb();
        var pid = Guid.NewGuid();
        db.SubPortfolios.Add(new SubPortfolio { Id = pid, Name = "T", Code = "T", DisplayOrder = 1, IsActive = true });
        db.Assets.Add(new Asset { Symbol = "TEST", Name = "Test", Type = AssetType.Stock, Currency = CurrencyCode.USD });
        db.Trades.Add(new Trade
        {
            SubPortfolioId = pid, AssetSymbol = "TEST", Side = TradeSide.Buy,
            Quantity = 10, Price = 100, Fee = 0, ExecutedAt = DateTime.UtcNow.AddDays(-5)
        });
        db.PriceSnapshots.Add(new PriceSnapshot
        {
            AssetSymbol = "TEST", Date = DateOnly.FromDateTime(DateTime.UtcNow), Close = 110m
        });
        await db.SaveChangesAsync();

        var aiMock = new Mock<IAiAnalysisClient>();
        aiMock.Setup(x => x.CompleteJsonAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()))
              .ReturnsAsync(new AiCompletionResult(
                  """{"summary":"s","warnings":[],"suggestions":[],"marketContext":"m"}""",
                  100, 50));

        var svc = NewService(db, aiMock);
        var first = await svc.AnalyzeAsync(pid, false);
        var second = await svc.AnalyzeAsync(pid, false);

        aiMock.Verify(x => x.CompleteJsonAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()),
            Times.Once);
        first.FromCache.Should().BeFalse();
        second.FromCache.Should().BeTrue();
    }

    [Fact]
    public async Task AnalyzeAsync_ForceRefresh_CallsAiAgain()
    {
        await using var db = NewDb();
        var pid = Guid.NewGuid();
        db.SubPortfolios.Add(new SubPortfolio { Id = pid, Name = "T", Code = "T", DisplayOrder = 1, IsActive = true });
        db.Assets.Add(new Asset { Symbol = "TEST", Name = "Test", Type = AssetType.Stock, Currency = CurrencyCode.USD });
        db.Trades.Add(new Trade
        {
            SubPortfolioId = pid, AssetSymbol = "TEST", Side = TradeSide.Buy,
            Quantity = 10, Price = 100, Fee = 0, ExecutedAt = DateTime.UtcNow.AddDays(-5)
        });
        db.PriceSnapshots.Add(new PriceSnapshot
        {
            AssetSymbol = "TEST", Date = DateOnly.FromDateTime(DateTime.UtcNow), Close = 110m
        });
        await db.SaveChangesAsync();

        var aiMock = new Mock<IAiAnalysisClient>();
        aiMock.Setup(x => x.CompleteJsonAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()))
              .ReturnsAsync(new AiCompletionResult(
                  """{"summary":"s","warnings":[],"suggestions":[],"marketContext":"m"}""",
                  100, 50));

        var svc = NewService(db, aiMock);
        await svc.AnalyzeAsync(pid, false);
        await svc.AnalyzeAsync(pid, forceRefresh: true);

        aiMock.Verify(x => x.CompleteJsonAsync(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()),
            Times.Exactly(2));
    }
}
```

- [ ] **Step 3: Test'leri çalıştır → ilk run beklenmedik fail/error verirse iteratif düzelt**

Run:
```bash
cd c:/Users/berk/Portlite
dotnet test tests/Portlite.Api.Tests --nologo
```
Expected: `Passed: 3, Failed: 0`

Eğer in-memory DB owned-types (Money struct ComplexProperty) ile çakışıyorsa hata mesajına göre `[NotMapped]` veya manuel mapping konfigürasyonu ekle. Eğer `PositionCalculator` constructor imzası farklıysa testi ona göre uyarla.

Bu adım iteratif olabilir — testler geçene kadar 1-2 düzeltme normal.

---

## Task 9: ApiClient methods

**Files:**
- Modify: `src/Portlite.Web/Api/ApiClient.cs`

- [ ] **Step 1: ApiClient'a iki metot ekle**

`src/Portlite.Web/Api/ApiClient.cs` içinde mevcut metotların yanına:

```csharp
public async Task<PortfolioAnalysisDto?> AnalyzePortfolioAsync(Guid portfolioId, bool forceRefresh = false)
{
    var url = $"api/portfolios/{portfolioId}/analyze?forceRefresh={forceRefresh.ToString().ToLowerInvariant()}";
    var resp = await _http.PostAsync(url, content: null);
    resp.EnsureSuccessStatusCode();
    return await resp.Content.ReadFromJsonAsync<PortfolioAnalysisDto>();
}

public Task<List<PortfolioAnalysisDto>?> GetAnalysisHistoryAsync(Guid portfolioId, int take = 10) =>
    _http.GetFromJsonAsync<List<PortfolioAnalysisDto>>(
        $"api/portfolios/{portfolioId}/analyses?take={take}");
```

`using Portlite.Shared.Dtos;` ve `using System.Net.Http.Json;` mevcutsa eklemeye gerek yok.

- [ ] **Step 2: Build doğrula**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Web/Portlite.Web.csproj --nologo -v q`
Expected: `Build succeeded.`

---

## Task 10: AnalysisModal component + Dashboard buton

**Files:**
- Create: `src/Portlite.Web/Shared/AnalysisModal.razor`
- Modify: `src/Portlite.Web/Pages/Home.razor`
- Modify: `src/Portlite.Web/wwwroot/css/app.css` (yeni stiller)

- [ ] **Step 1: AnalysisModal.razor oluştur**

`src/Portlite.Web/Shared/AnalysisModal.razor`:
```razor
@using Portlite.Shared.Dtos
@inject ApiClient Api

<Modal IsOpen="@IsOpen" Title="Portföy AI Analizi" Width="720" OnClose="OnClose">
    <Body>
        @if (_loading)
        {
            <div class="empty" style="padding:40px 0;">
                <div class="skeleton" style="height:18px;width:60%;margin:0 auto 12px;"></div>
                <div class="skeleton" style="height:14px;width:40%;margin:0 auto;"></div>
                <div style="text-align:center;margin-top:16px;color:var(--text-tertiary);font-size:12px;">
                    Analiz ediliyor… (~5 sn)
                </div>
            </div>
        }
        else if (_error is not null)
        {
            <div class="alert alert--err">@_error</div>
        }
        else if (_result is not null)
        {
            <div class="ai-meta">
                @if (_result.FromCache) { <span class="chip-currency">💾 cache</span> }
                <span class="eyebrow">@Format.ShortDate(_result.GeneratedAt) · @_result.GeneratedAt.ToLocalTime():HH:mm</span>
                <button class="btn btn--ghost" @onclick="() => RunAsync(forceRefresh: true)">Yeniden çalıştır</button>
            </div>

            <div class="ai-section">
                <div class="eyebrow">Özet</div>
                <div class="ai-summary">@_result.Summary</div>
            </div>

            @if (_result.Warnings.Count > 0)
            {
                <div class="ai-section">
                    <div class="eyebrow">Uyarılar (@_result.Warnings.Count)</div>
                    <div class="ai-list">
                        @foreach (var w in _result.Warnings)
                        {
                            <div class="ai-item ai-item--@(w.Severity.ToLowerInvariant())">
                                <div class="ai-item__title">@w.Title</div>
                                <div class="ai-item__detail">@w.Detail</div>
                            </div>
                        }
                    </div>
                </div>
            }

            @if (_result.Suggestions.Count > 0)
            {
                <div class="ai-section">
                    <div class="eyebrow">Öneriler (@_result.Suggestions.Count)</div>
                    <div class="ai-list">
                        @foreach (var s in _result.Suggestions)
                        {
                            <div class="ai-item ai-item--sugg ai-item--@(s.Priority.ToLowerInvariant())">
                                <div class="ai-item__title">@s.Action</div>
                                <div class="ai-item__detail">@s.Reasoning</div>
                            </div>
                        }
                    </div>
                </div>
            }

            <div class="ai-section ai-section--context">
                <div class="eyebrow">Piyasa context</div>
                <div class="ai-context">@_result.MarketContext</div>
            </div>
        }
    </Body>
</Modal>

@code {
    [Parameter] public bool IsOpen { get; set; }
    [Parameter] public Guid? PortfolioId { get; set; }
    [Parameter] public EventCallback OnClose { get; set; }

    private bool _loading;
    private string? _error;
    private PortfolioAnalysisDto? _result;
    private Guid? _loadedFor;

    protected override async Task OnParametersSetAsync()
    {
        if (IsOpen && PortfolioId.HasValue && PortfolioId != _loadedFor)
        {
            _loadedFor = PortfolioId;
            await RunAsync(forceRefresh: false);
        }
        if (!IsOpen) _loadedFor = null;
    }

    private async Task RunAsync(bool forceRefresh)
    {
        if (PortfolioId is null) return;
        _loading = true;
        _error = null;
        _result = null;
        StateHasChanged();
        try
        {
            _result = await Api.AnalyzePortfolioAsync(PortfolioId.Value, forceRefresh);
        }
        catch (Exception ex)
        {
            _error = $"Analiz yapılamadı: {ex.Message}";
        }
        finally
        {
            _loading = false;
            StateHasChanged();
        }
    }
}
```

- [ ] **Step 2: CSS — AI bölümleri**

`src/Portlite.Web/wwwroot/css/app.css` sonuna ekle:

```css
/* ============================================================
   AI Analysis Modal
   ============================================================ */
.ai-meta {
    display: flex;
    align-items: center;
    gap: 12px;
    padding-bottom: 14px;
    border-bottom: 1px solid var(--border-subtle);
    margin-bottom: 16px;
}
.ai-meta .btn { margin-left: auto; }
.ai-section { margin-bottom: 20px; }
.ai-section--context { color: var(--text-secondary); font-style: italic; }
.ai-summary {
    font-size: 14px;
    line-height: 1.55;
    color: var(--text-primary);
    margin-top: 6px;
}
.ai-context {
    font-size: 13px;
    line-height: 1.5;
    color: var(--text-secondary);
    margin-top: 6px;
}
.ai-list { display: flex; flex-direction: column; gap: 8px; margin-top: 8px; }
.ai-item {
    padding: 10px 12px;
    border-left: 3px solid var(--border);
    background: var(--bg-subtle);
    border-radius: 4px;
}
.ai-item__title { font-weight: 600; font-size: 13px; color: var(--text-primary); }
.ai-item__detail { font-size: 12px; color: var(--text-secondary); margin-top: 4px; line-height: 1.5; }
.ai-item--high { border-left-color: var(--loss); background: var(--loss-bg); }
.ai-item--med { border-left-color: #d97706; background: rgba(217,119,6,0.07); }
.ai-item--low { border-left-color: var(--text-tertiary); }
.ai-item--sugg.ai-item--high { border-left-color: var(--gain); background: var(--gain-bg); }
.ai-item--sugg.ai-item--med { border-left-color: var(--gain); background: rgba(19,122,63,0.04); }
.ai-item--sugg.ai-item--low { border-left-color: var(--text-tertiary); background: var(--bg-subtle); }
```

- [ ] **Step 3: Home.razor — buton + modal binding**

`src/Portlite.Web/Pages/Home.razor` içinde, hero card'ın bulunduğu `<div class="hero-grid">` bloğunun **önüne** (concentration warning'in altına, hero-grid'den önce) ekle:

```razor
@if (Store.Selected is not null && _positions is not null && _positions.Any(p => p.Quantity > 0))
{
    <div class="ai-cta">
        <button class="btn btn--primary" @onclick="() => _aiOpen = true">
            🤖 Portföyü Analiz Et
        </button>
    </div>
}
```

Sayfa sonuna (else bloğunun kapanışından sonra, `@code` öncesi) ekle:

```razor
<AnalysisModal IsOpen="@_aiOpen"
               PortfolioId="@Store.SelectedId"
               OnClose="() => _aiOpen = false" />
```

`@code` bloğunun fields kısmına ekle:
```csharp
private bool _aiOpen;
```

CSS'e küçük bir CTA stili:
```css
.ai-cta { margin-bottom: 16px; display: flex; justify-content: flex-end; }
```

- [ ] **Step 4: Build doğrula**

Run: `cd c:/Users/berk/Portlite && dotnet build src/Portlite.Web/Portlite.Web.csproj --nologo -v q`
Expected: `Build succeeded.`

---

## Task 11: Azure Foundry kurulumu + manual smoke test

**Files:** (kod değişikliği yok — sadece Azure setup + secrets + browser test)

- [ ] **Step 1: Azure Foundry resource oluştur**

Azure portal → "AI Foundry" ara → "Create" → Resource group, region (East US 2 önerilen), name. Oluştur.

Foundry Studio'da:
1. **Models** → "Browse models" → Anthropic Claude Sonnet 4.6 seç → "Deploy" → deployment name yaz (örn. `claude-sonnet-46`).
2. **Endpoints** → deployment'ı aç → "Endpoint URL" ve "API key"i kopyala.

Endpoint formatı genellikle: `https://<resource-name>.services.ai.azure.com/models`

Eğer kullanıcı Azure CLI tercih ederse, alternatif olarak:
```bash
# Resource group + Foundry hub
az cognitiveservices account create \
  --name portlite-ai \
  --resource-group <rg> \
  --kind AIServices --sku S0 --location eastus2

az cognitiveservices account keys list \
  --name portlite-ai --resource-group <rg>
```
Sonra portalden Anthropic deployment manual yapılır (CLI'dan deployment her bölgede çalışmıyor).

- [ ] **Step 2: user-secrets ile credentials set'le**

Run:
```bash
cd c:/Users/berk/Portlite/src/Portlite.Api
dotnet user-secrets set "AzureFoundry:Endpoint" "https://<resource>.services.ai.azure.com/models"
dotnet user-secrets set "AzureFoundry:ApiKey" "<api-key-from-portal>"
dotnet user-secrets set "AzureFoundry:Model" "<deployment-name>"
```
Expected: 3 satır `Successfully saved` mesajı.

- [ ] **Step 3: API'yi yeniden başlat**

Çalışan API process'ini durdur, yeniden başlat:
```bash
# Mevcut çalışıyorsa
taskkill //IM Portlite.Api.exe //F 2>&1 || true
cd c:/Users/berk/Portlite
dotnet run --project src/Portlite.Api --no-launch-profile --launch-profile http
```
Expected: `Now listening on: http://localhost:5101`

- [ ] **Step 4: Endpoint'i curl ile test et**

Run:
```bash
curl -s -X POST "http://localhost:5101/api/portfolios/252b389b-36a9-420d-b962-6f0f16505f82/analyze" \
  -H "Content-Type: application/json" -m 60
```
Expected: JSON response with `summary`, `warnings`, `suggestions`, `marketContext` fields. `fromCache: false`.

İkinci kez aynı curl'i hemen çağır → `fromCache: true` dönmeli.

`?forceRefresh=true` query ekle → tekrar `fromCache: false`.

- [ ] **Step 5: Browser smoke test (10 verification kriterini tek tek doğrula)**

Web'i çalıştır (`dotnet run --project src/Portlite.Web --no-build --launch-profile http`), browser'da http://localhost:5012 aç. Aşağıdaki 10 maddeyi sırayla test et (spec verification listesinden):

1. ✅ API çalışıyor, hata atmıyor
2. ✅ Dashboard'da "🤖 Portföyü Analiz Et" butonu görünür (en az 1 pozisyon var)
3. ✅ Butona tıkla → modal açılır, "Analiz ediliyor…" gösterir, ~5 sn sonra dolu liste gelir
4. ✅ Yanıt 4 bölüm halinde (özet/uyarılar/öneriler/context) yapılandırılmış görünür
5. ✅ Severity/priority renkleri (high=kırmızı/yeşil) doğru uygulanır
6. ✅ Modal'ı kapat, hemen tekrar aç → "💾 cache" rozeti görünür, anlık döner
7. ✅ "Yeniden çalıştır" butonu → yeni analiz tetikler, FromCache=false
8. ✅ DB'de PortfolioAnalyses tablosunda kayıt artar (SSMS veya `SELECT COUNT(*) FROM PortfolioAnalyses`)
9. ✅ Yeni trade ekle → cache hit olmaz, yeni analiz gelir (hash değişti)
10. ✅ user-secrets'tan ApiKey'i sil → API restart → endpoint anlamlı 500 mesajı verir, sonra geri ekle

Her madde geçtikçe yukarıdaki ✅ koy. Geçmeyen varsa ilgili Task'a dön, düzelt.

---

## Self-Review

Spec'i tarayıp plan'a karşı kontrol ettim:

- **Spec coverage:** Mimari, bileşenler, DTOs, prompt, cache, error handling, güvenlik, maliyet, test, verification — hepsi task'larda yer alıyor (T1-T11).
- **Placeholder scan:** Plan'da "TBD/TODO" yok. Tüm code blokları gerçek içerik. `BadRequestException` mevcut değilse Task 6 Step 3'te eklenmesi belirtildi.
- **Type consistency:** `AnalysisResultRaw`, `PortfolioAnalysisDto`, `AnalysisWarningDto`, `AnalysisSuggestionDto` field isimleri Task 3'te tanımlandığı gibi T6, T9, T10'da kullanıldı. `IAiAnalysisClient.CompleteJsonAsync` imzası T4'te tanımlandı, T5'te implement edildi, T6'da çağrıldı, T8'de mock'landı — tutarlı.
- **Scope:** Tek implementation plan'a sığacak ölçüde. Sub-projelere bölmeye gerek yok.
- **Ambiguity:** Cache TTL (1 saat), severity/priority enum değerleri ("high"/"med"/"low"), endpoint path'leri, port'lar (5101/5012), portfolio test ID'si — hepsi explicit.
