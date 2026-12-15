# Domain logic, vertical slices and the read side: customisation weights

Dec 15, 2026 · @Krzysztof Rączka

## Summary

The customisation weights (per tray and in total) are calculated once, by a pure Domain Service in `work-management-service`, and the two screens that show them call it from their query slices.

- **Rule:** `CustomisationWeightCalculator` (Domain Service) and `Weight` (Value Object) in the Domain project. They take loaded aggregates and do no I/O.
- **Loading:** `CustomisationWeightsLoader` in Features, an application-layer helper shared by the two query slices. It loads the aggregates through Domain repository interfaces and calls the calculator.
- **Callers:** `GetInitiativeCustomisationDetails` (Weights and Dimensions on the customisation details tab) and `GetInitiativeLoadUp`.
- **Not in scope:** recommendations. Nothing there adds weights up today; tray weight limits (AP-018) are a later phase and will reuse the same calculator.
- **Nowhere else:** no weight rule in SQL, in a read service or in mtivity-web.

## The problem

Two screens must show the weight of each tray and of the whole customisation, and the rule must not be written twice.

| Place | State today |
| --- | --- |
| Customisation details tab, Weights and Dimensions (`GetInitiativeCustomisationDetails`) | Each tray's weight is `string.Empty`; the Customisation summary row is hard-coded (`37.69 kg`, `620 mm`, `1,850 mm`, `420 mm`) |
| Load-up (`GetInitiativeLoadUp`) | No weights in the response |
| Permutation BoM table (mtivity-web, `getPermutationTotalWeight`) | A total weight is added up in the browser, matching rows by unit **symbol**, which ADR-00025 rules out |
| Recommendation placement (ADR-00022) | Sorts base codes by unit gross weight; never adds weights up |

The data already exists:

- component weight and unit: `in.component.weight`, `weight_uom_id`
- whether a BoM row counts: `in.permutation_bom_item.is_part_of_total_weight`
- the permutation's weight unit: `in.permutation.weight_uom_id`
- base code gross weight (Item row): `in.basecode_uom_detail.gross_weight`, `gross_weight_uom_id`
- placements: `InitiativeCustomisation.LoadUpLayout` (the saved load-up)
- a unit's meaning: `in.unit_of_measure.system_unit_of_measure_id` (ADR-00025)

One detail drives the design: trays that use the same component share **one** BoM row, whose quantity covers all of them (`Permutation.GetBomItem` looks up by component id). A tray therefore counts one component, and only the total multiplies by the BoM quantity.

## Where a rule belongs

A rule belongs in the Domain when it is business knowledge, whoever calls it today; the read model only fetches and shapes data.

| The rule is… | Put it in | Example |
| --- | --- | --- |
| Business knowledge in the ubiquitous language (what counts, how units combine) | **Domain**, even if only queries use it today | Customisation weight |
| An invariant a command must protect | **Domain**, on the aggregate (it may call a Domain Service for the numbers) | A tray must not exceed its maximum weight (AP-018, later) |
| Purely presentational (formatting, ordering, labels) | **Read side**, in the query slice | `"37.69 kg"`, tray level Top / Middle / Bottom |
| How data is fetched (joins, includes, batching) | **Infrastructure** behind an interface | Repository and read-service queries |

For weight, the deciding facts:

- What counts towards the total, gross not net, one component per tray and no unit mixing are domain rules.
- Putting them in Domain now means the command side reuses them when AP-018 / DD-001 arrive, with nothing to move.
- A rule written in SQL or in mtivity-web is a second implementation that drifts.

## DDD building blocks used

The weight rule is a stateless Domain Service working on aggregates and returning Value Objects.

| Building block | What it is | Here |
| --- | --- | --- |
| **Domain Service** | A stateless operation holding a domain rule that does not belong to one entity, typically because it needs several aggregates | `CustomisationWeightCalculator` |
| **Value Object** | Immutable, compared by value, carries its own rules | `Weight`, `TrayWeight`, `CustomisationWeights` |
| **Quantity pattern** (Fowler) | An amount is meaningless without its unit, so the two travel together | `Weight(Amount, ESystemUnitOfMeasure)`; `Add` refuses a different unit (ADR-00025: no conversion) |
| **Aggregate** | A consistency boundary: its methods use its own state and protect its own invariants | `Initiative` (with `InitiativeCustomisation`), `Permutation`, `Component`, `UnitOfMeasure` |

### Why not a method on an aggregate

The weight needs four aggregates and protects no invariant, so no single aggregate owns it. That is the textbook case for a Domain Service.

This changes when a weight becomes an invariant. With AP-018 / DD-001 ("a load-up must not overload a tray"), `InitiativeCustomisation.UpdateLoadUpLayout(...)` enforces the limit and calls the same Domain Service for the numbers: the aggregate owns the invariant, the service owns the calculation.

## Vertical slices and DDD together

Vertical slices organise the application layer and DDD organises the domain model under it, so the two do not conflict.

| Layer | Approach | In work-management-service | Job |
| --- | --- | --- | --- |
| Application | Vertical slice | `Features/Initiative/Query/GetInitiativeLoadUp.cs` (endpoint + query + handler) | Check access, load what the use case needs, call the Domain, map to a DTO |
| Domain | DDD | `Domain/...` aggregates, Value Objects, Domain Services, repository interfaces | The rules; no loading, no I/O |
| Infrastructure | — | EF repositories, Dapper read services | How data is stored and fetched |

- A slice's handler is, in DDD terms, the **application service**: load the aggregates, call the domain, return the result.
- `LayerTests.cs` already enforces the direction: Domain depends on nothing in Features or Infrastructure.

### Shared loader or duplicated loading

The two slices need the same aggregates, about 15 lines of loading.

- **Strict vertical slices** accept the duplication: each slice is self-contained.
- **Recommended here:** one `CustomisationWeightsLoader` in Features, used by both slices. It is an application-layer helper, not a Domain object. The two screens must load the same data or their weights would differ.

Scrutor only scans Features for command and query handlers, so the loader is registered by hand in `DependencyInjectionInstaller`.

## Keeping the Domain pure

A Domain that defines repository interfaces but never calls them is the widely preferred style, not a DDD rule, and work-management-service already follows it.

- **What DDD allows:** Evans treats repositories as part of the domain vocabulary, and a Domain Service may use one.
- **What is preferred:** Vernon and most current guidance (the Microsoft eShopOnContainers guide, the Clean Architecture templates, "functional core, imperative shell") have the application layer load and pass the aggregates in.
- **What the repo does:** outside the `Interfaces/` folders, no Domain class uses a repository. `PermutationLayout.New(permutation, components, subTypes)` and `PermutationTray.EffectiveInnerHeight` take loaded data and do no I/O.

| Pure Domain | Domain that calls repositories |
| --- | --- |
| Unit tests build objects with `New(...)`, no mocks | Tests need fake repositories |
| The caller chooses how to load (includes, batching, which method) | The Domain chooses; an N+1 query can hide in a rule |
| Command side and query side reuse it | Reuse is tied to how it loads |
| Inputs to output, visible | Behaviour depends on what a repository returns |

### When a repository call is reasonable

A rule that needs data you cannot sensibly preload, such as uniqueness ("is this permutation code already taken?"). The repo still keeps that out of Domain: the Features validator calls `IPermutationRepository.ExistsByCodeForCurrentTenantAsync`.

The weight calculator needs one initiative, one permutation, its components and a few units, all known in advance, so it stays pure.

### Guarding the purity

- The calculator takes entities, not read-service DTOs or SQL rows, so the Domain reads every field itself.
- `RequiredUnitIds(...)` tells the caller which units to load, so even that choice stays in Domain.

## The CQRS read side and domain logic

A query may call a pure Domain Service: CQRS forbids the read side from changing aggregates or enforcing invariants, not from using domain rules.

**Allowed on the query side:**

- calling a pure Domain Service or Value Object (it changes nothing and loads nothing);
- loading aggregates read-only through Domain repository interfaces to feed it.

**Not allowed:**

- calling an aggregate method that changes state, or saving;
- a weight rule inside a read service's SQL (`SUM`, `CASE WHEN is_part_of_total_weight…`);
- a read service used on the command side (house rule; ADR-00007 for domain-event handlers).

### Two ways to let the Domain own a value the read side shows

|  | **A. The query loads aggregates; the Domain calculates (chosen)** | **B. The command side calculates and stores; the query reads** |
| --- | --- | --- |
| How | The slice loads `Initiative`, `Permutation`, `Component`, `UnitOfMeasure` read-only and calls the calculator | `SaveInitiativeLoadUp` / `SetInitiativeCustomisation` calculate and store the weights on `initiative_customisation` |
| Freshness | Always current | Stale when a component weight, base code weight or the BoM changes after the save, unless every such change triggers a recalculation |
| Cost | EF loads heavier than one SQL call; a query using repositories is new in this repo | Migration, plus an event handler per source of change |
| Precedent | `PermutationLayout.New(permutation, components, subTypes)` | The snapshot handlers on `LoadUpSaved` and `PermutationEdited` |

Option B fits only when a frozen snapshot is wanted ("the weight when the recommendation was made").

## Recommended design and code

Eight changes in work-management-service and one type in mtivity-web; every rule sits in the two Domain files.

| # | File | Layer | Role |
| --- | --- | --- | --- |
| 1 | `Domain/UnitOfMeasure/ValueObjects/Weight.cs` | Domain | Value Object: amount + system unit, no mixing |
| 2 | `Domain/Initiative/Services/CustomisationWeightCalculator.cs` | Domain | Domain Service: every weight rule |
| 3 | `Domain/Initiative/Interfaces/IInitiativeRepository.cs` + `InitiativeRepository.cs` | Domain / Infrastructure | One read-only load with customisation, recommendations and base code Item rows |
| 4 | `Features/Initiative/Query/CustomisationWeightsLoader.cs` | Application | Shared loader: loads, calls the Domain |
| 5 | `Infrastructure/Installers/DependencyInjectionInstaller.cs` | Infrastructure | Registers the loader |
| 6 | `Features/Initiative/Query/GetInitiativeCustomisationDetails.cs` | Application | Fills tray weights and the summary weight |
| 7 | `Features/Initiative/Query/GetInitiativeLoadUp.cs` | Application | Adds weights to the load-up response |
| 8 | `tests/...Domain.UnitTests/...` | Tests | Value Object and calculator tests |
| 9 | `apps/identity/lib/api/initiatives/initiativeLoadUpApi.types.ts` | mtivity-web | Response types, a CLDR format helper and a number cell for the weight |

Assumptions in the code, marked `ASSUMPTION`, until the open decisions are settled: a tray weighs its tray component plus the products placed on it; the customisation weighs its counted BoM rows times quantity plus all placed products; `permutation_bom_item.is_part_of_total_weight` decides what counts; unknown or mixed units give no value.

### 1. `Weight` Value Object

```csharp
using Mtivity.WorkManagementService.Domain.UnitOfMeasure.Enums;

namespace Mtivity.WorkManagementService.Domain.UnitOfMeasure.ValueObjects;

// An amount with its system unit (ADR-00025). Weights are never converted: adding a different unit gives no result.
public sealed record Weight
{
    private Weight(decimal amount, ESystemUnitOfMeasure unit)
    {
        Amount = amount;
        Unit = unit;
    }

    public decimal Amount { get; }
    public ESystemUnitOfMeasure Unit { get; }

    public static Weight New(decimal amount, ESystemUnitOfMeasure unit)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(amount);

        if (!IsWeightUnit(unit))
            throw new ArgumentException($"{unit} is not a weight unit.", nameof(unit));

        return new Weight(amount, unit);
    }

    // For stored data: no amount, no system unit, a non-weight unit or a negative amount means no weight.
    public static Weight? From(decimal? amount, ESystemUnitOfMeasure? unit) =>
        amount is { } value and >= 0 && unit is { } weightUnit && IsWeightUnit(weightUnit)
            ? new Weight(value, weightUnit)
            : null;

    public Weight? Add(Weight other) =>
        other.Unit == Unit ? new Weight(Amount + other.Amount, Unit) : null;

    public Weight Multiply(decimal quantity)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(quantity);

        return new Weight(Amount * quantity, Unit);
    }

    private static bool IsWeightUnit(ESystemUnitOfMeasure unit) =>
        unit is ESystemUnitOfMeasure.Gram or ESystemUnitOfMeasure.Kilogram or ESystemUnitOfMeasure.Ounce or ESystemUnitOfMeasure.Pound;
}
```

### 2. `CustomisationWeightCalculator` Domain Service

```csharp
using Mtivity.WorkManagementService.Domain.Basecode.Entities;
using Mtivity.WorkManagementService.Domain.Basecode.Enums;
using Mtivity.WorkManagementService.Domain.Initiative.Entities;
using Mtivity.WorkManagementService.Domain.Permutation.Entities;
using Mtivity.WorkManagementService.Domain.UnitOfMeasure.Enums;
using Mtivity.WorkManagementService.Domain.UnitOfMeasure.ValueObjects;
using ComponentEntity = Mtivity.WorkManagementService.Domain.Component.Entities.Component;
using InitiativeEntity = Mtivity.WorkManagementService.Domain.Initiative.Entities.Initiative;
using PermutationEntity = Mtivity.WorkManagementService.Domain.Permutation.Entities.Permutation;
using UnitOfMeasureEntity = Mtivity.WorkManagementService.Domain.UnitOfMeasure.Entities.UnitOfMeasure;

namespace Mtivity.WorkManagementService.Domain.Initiative.Services;

public sealed record TrayWeight(short Position, Weight? Weight);

public sealed record CustomisationWeights(IReadOnlyList<TrayWeight> Trays, Weight? Total);

// Domain Service: the weight rules across Initiative, Permutation, Component and UnitOfMeasure.
// Pure: it takes loaded aggregates and does no I/O, so queries and (later) commands can both use it.
public static class CustomisationWeightCalculator
{
    // The units the calculation needs, so the caller loads exactly these.
    public static IReadOnlyCollection<int> RequiredUnitIds(
        InitiativeEntity initiative, PermutationEntity permutation, IReadOnlyDictionary<Guid, ComponentEntity> componentsById) =>
    [
        .. new int?[] { permutation.WeightUomId }
            .Concat(componentsById.Values.Select(component => component.WeightDetails.WeightUomId))
            .Concat(initiative.Basecodes.Select(link => ItemRow(link)?.GrossWeightUomId))
            .OfType<int>()
            .Distinct(),
    ];

    // Every weight is in the permutation's weight unit. A weight that is missing or in another unit makes that sum
    // unknown (null), never a partial total (ADR-00025: no conversion).
    public static CustomisationWeights Calculate(
        InitiativeEntity initiative,
        PermutationEntity permutation,
        IReadOnlyDictionary<Guid, ComponentEntity> componentsById,
        IReadOnlyDictionary<int, UnitOfMeasureEntity> unitsById)
    {
        var unit = SystemUnit(permutation.WeightUomId, unitsById);
        var placedUnits = PlacedUnits(initiative, unitsById);

        // ASSUMPTION (Q1): a tray weighs its tray component plus the products placed on it.
        var trays = permutation.Trays
            .OrderBy(tray => tray.Position)
            .Select(tray => new TrayWeight(tray.Position, Sum(unit,
                TrayComponentWeight(tray, componentsById, unitsById)
                    .Concat(placedUnits.Where(placed => placed.Position == tray.Position).Select(placed => placed.Weight)))))
            .ToList();

        // ASSUMPTION (Q2, Q3): the BoM rows flagged IsPartOfTotalWeight, times their quantity, plus every placed unit.
        var total = Sum(unit, permutation.BomItems
            .Where(item => item.IsPartOfTotalWeight)
            .Select(item => ComponentWeight(item.ComponentId, componentsById, unitsById)?.Multiply(item.Quantity))
            .Concat(placedUnits.Select(placed => placed.Weight)));

        return new CustomisationWeights(trays, total);
    }

    // One component per tray: trays with the same component share one BoM row, whose quantity covers all of them.
    private static IEnumerable<Weight?> TrayComponentWeight(
        PermutationTray tray,
        IReadOnlyDictionary<Guid, ComponentEntity> componentsById,
        IReadOnlyDictionary<int, UnitOfMeasureEntity> unitsById) =>
        tray.BomItem is { IsPartOfTotalWeight: true } bomItem ? [ComponentWeight(bomItem.ComponentId, componentsById, unitsById)] : [];

    private static Weight? ComponentWeight(
        Guid componentId,
        IReadOnlyDictionary<Guid, ComponentEntity> componentsById,
        IReadOnlyDictionary<int, UnitOfMeasureEntity> unitsById) =>
        componentsById.GetValueOrDefault(componentId) is { } component
            ? Weight.From(component.WeightDetails.Weight, SystemUnit(component.WeightDetails.WeightUomId, unitsById))
            : null;

    // One entry per placed unit in the saved load-up; a base code taken off the initiative is skipped, as the load-up read does.
    private static List<(short Position, Weight? Weight)> PlacedUnits(
        InitiativeEntity initiative, IReadOnlyDictionary<int, UnitOfMeasureEntity> unitsById)
    {
        var grossWeights = initiative.Basecodes.ToDictionary(link => link.BasecodeId, link => GrossWeight(link, unitsById));

        return
        [
            .. (initiative.Customisation?.LoadUpLayout ?? [])
                .Where(floor => floor.FloorIndex is not null)
                .SelectMany(floor => (floor.Layout ?? [])
                    .Where(product => grossWeights.ContainsKey(product.Id))
                    .Select(product => ((short)floor.FloorIndex!.Value, grossWeights[product.Id]))),
        ];
    }

    // Gross, not net: it includes the bottle and cap (Q-AP-22).
    private static Weight? GrossWeight(InitiativeBasecode link, IReadOnlyDictionary<int, UnitOfMeasureEntity> unitsById) =>
        ItemRow(link) is { } item ? Weight.From(item.GrossWeight, SystemUnit(item.GrossWeightUomId, unitsById)) : null;

    private static BasecodeUomDetail? ItemRow(InitiativeBasecode link) =>
        link.Basecode.UomDetails.SingleOrDefault(detail => detail.TypeId == EBasecodeUomDetailType.Item);

    private static ESystemUnitOfMeasure? SystemUnit(int? unitOfMeasureId, IReadOnlyDictionary<int, UnitOfMeasureEntity> unitsById) =>
        unitOfMeasureId is { } id ? unitsById.GetValueOrDefault(id)?.SystemUnitOfMeasureId : null;

    private static Weight? Sum(ESystemUnitOfMeasure? unit, IEnumerable<Weight?> weights)
    {
        var total = Weight.From(0m, unit);

        foreach (var weight in weights)
        {
            if (total is null || weight is null)
                return null;

            total = total.Add(weight);
        }

        return total;
    }
}
```

### 3. Repository: one read-only load

`IInitiativeRepository` gets one method; the house rule is to add a repository method when a read is missing.

```csharp
// Read-only (no tracking): the customisation and its saved load-up, the recommendations, and each base code's Item row.
Task<InitiativeEntity?> GetByIdWithCustomisationRecommendationsAndBasecodeItemDetailsForCurrentTenantAsync(Guid id, CancellationToken cancellationToken);
```

```csharp
public async Task<Initiative?> GetByIdWithCustomisationRecommendationsAndBasecodeItemDetailsForCurrentTenantAsync(Guid id, CancellationToken cancellationToken)
    => await _dbContext.Set<Initiative>()
        .AsNoTracking()
        .Include(x => x.Customisation)
        .Include(x => x.Recommendations)
        .Include(x => x.Basecodes)
            .ThenInclude(link => link.Basecode)
            .ThenInclude(basecode => basecode.UomDetails.Where(detail => detail.TypeId == EBasecodeUomDetailType.Item))
        .AsSplitQuery()
        .FirstOrDefaultAsync(
            x => x.Id == id && x.DeletedAt == null && x.Campaign.TenantId == _currentUserService.TenantId,
            cancellationToken);
```

`IPermutationRepository.GetByIdWithTraysAndBomItemsForCurrentTenantAsync`, `IComponentRepository.GetByIdsForCurrentTenantAsync` and `IUnitOfMeasureRepository.GetByIdsForCurrentTenantAsync` already exist.

### 4. Shared loader (application layer)

```csharp
using Mtivity.WorkManagementService.Domain.Component.Interfaces;
using Mtivity.WorkManagementService.Domain.Initiative.Interfaces;
using Mtivity.WorkManagementService.Domain.Initiative.Services;
using Mtivity.WorkManagementService.Domain.Permutation.Interfaces;
using Mtivity.WorkManagementService.Domain.UnitOfMeasure.Enums;
using Mtivity.WorkManagementService.Domain.UnitOfMeasure.Interfaces;
using Mtivity.WorkManagementService.Features.Interfaces;

namespace Mtivity.WorkManagementService.Features.Initiative.Query;

// CldrUnit: the permutation weight unit's ECMA-402 unit (ADR-00025), null when the unit has no system meaning.
public sealed record LoadedCustomisationWeights(CustomisationWeights Weights, string? CldrUnit);

public interface ICustomisationWeightsLoader
{
    Task<LoadedCustomisationWeights?> LoadAsync(Guid initiativeId, CancellationToken cancellationToken);
}

// Application layer, query side, read-only: loads the aggregates the Domain calculator needs and calls it.
// No weight rule here: those are in CustomisationWeightCalculator.
public sealed class CustomisationWeightsLoader(
    IInitiativeRepository initiativeRepository,
    IPermutationRepository permutationRepository,
    IComponentRepository componentRepository,
    IUnitOfMeasureRepository unitOfMeasureRepository,
    IUnitOfMeasureReadService unitOfMeasureReadService) : ICustomisationWeightsLoader
{
    public async Task<LoadedCustomisationWeights?> LoadAsync(Guid initiativeId, CancellationToken cancellationToken)
    {
        var initiative = await initiativeRepository
            .GetByIdWithCustomisationRecommendationsAndBasecodeItemDetailsForCurrentTenantAsync(initiativeId, cancellationToken);
        var recommendationId = initiative?.Customisation?.RecommendationId;
        var recommendation = initiative?.Recommendations.SingleOrDefault(r => r.Id == recommendationId);

        if (initiative is null || recommendation is null)
            return null;

        var permutation = await permutationRepository.GetByIdWithTraysAndBomItemsForCurrentTenantAsync(recommendation.PermutationId, cancellationToken);

        if (permutation is null)
            return null;

        var components = await componentRepository.GetByIdsForCurrentTenantAsync(
            [.. permutation.BomItems.Select(item => item.ComponentId).Distinct()], cancellationToken);
        var units = await unitOfMeasureRepository.GetByIdsForCurrentTenantAsync(
            CustomisationWeightCalculator.RequiredUnitIds(initiative, permutation, components), cancellationToken);

        // The cldr unit lives on in.system_unit_of_measure; the read service already joins it (ADR-00025 pt 5).
        var weightUnits = await unitOfMeasureReadService.GetByTypesAsync([EUnitOfMeasureType.Weights], cancellationToken);
        var cldrUnit = weightUnits.SingleOrDefault(unit => unit.Id == permutation.WeightUomId)?.CldrUnit;

        return new LoadedCustomisationWeights(
            CustomisationWeightCalculator.Calculate(initiative, permutation, components, units),
            cldrUnit);
    }
}
```

### 5. DI registration

In `DependencyInjectionInstaller`, next to the read services. Scrutor only scans for handlers, so the loader is registered by hand; it is `public` so Infrastructure can see it.

```csharp
serviceCollection.AddScoped<ICustomisationWeightsLoader, CustomisationWeightsLoader>();
```

### 6. Customisation details query

The weight goes out as a number, with the CLDR unit once per response; mtivity-web formats it (ADR-00025 point 5). No unit symbol is used. The dimensions stay as they are (see below). The DTOs:

```csharp
// WeightCldrUnit: formats every Weight in the list (ADR-00025 pt 5); null = format as a plain decimal.
public sealed record InitiativeCustomisationDetailsDto(IReadOnlyList<WeightsAndDimensionsItemDto> WeightsAndDimensions, string? WeightCldrUnit);

// Weight: null = unknown (missing, or in another unit).
public sealed record WeightsAndDimensionsItemDto(string Tray, ETrayLevel? TrayLevel, decimal? Weight, string Width, string Height, string Depth);
```

The handler:

```csharp
internal sealed class GetInitiativeCustomisationDetailsQueryHandler(
    IInitiativeCustomisationReadService initiativeCustomisationReadService,
    ICustomisationWeightsLoader customisationWeightsLoader,
    IInitiativeAccessChecker initiativeAccessChecker)
    : IQueryHandler<GetInitiativeCustomisationDetailsQuery, InitiativeCustomisationDetailsDto>
{
    // The summary's width, height and depth keep the EN-1912 design values (dimensions are out of scope); its weight is calculated.
    private static readonly WeightsAndDimensionsItemDto CustomisationSummary =
        new("Customisation", null, null, "620 mm", "1,850 mm", "420 mm");

    public async Task<Result<InitiativeCustomisationDetailsDto>> Handle(
        GetInitiativeCustomisationDetailsQuery query,
        CancellationToken cancellationToken)
    {
        if (!await initiativeAccessChecker.HasAccessAsync(query.InitiativeId, cancellationToken))
            return Result.NotFound();

        var trays = await initiativeCustomisationReadService.GetTraysByInitiativeIdAsync(query.InitiativeId, cancellationToken);
        var loaded = await customisationWeightsLoader.LoadAsync(query.InitiativeId, cancellationToken);

        IReadOnlyDictionary<short, Weight?> trayWeights = loaded?.Weights.Trays.ToDictionary(tray => tray.Position, tray => tray.Weight)
            ?? new Dictionary<short, Weight?>();

        return Result.Success(new InitiativeCustomisationDetailsDto(
            [
                .. trays.Select(tray => ToWeightsAndDimensionsItem(tray, trayWeights.GetValueOrDefault(tray.Position)?.Amount)),
                CustomisationSummary with { Weight = loaded?.Weights.Total?.Amount },
            ],
            loaded?.CldrUnit));
    }

    private static WeightsAndDimensionsItemDto ToWeightsAndDimensionsItem(InitiativeCustomisationTrayDto tray, decimal? weight)
    {
        var height = PermutationTray.EffectiveInnerHeight(tray.Position, tray.NumberOfTrays,
            trayInnerHeight: tray.TrayInnerHeight, componentInnerHeight: tray.InnerHeight);

        return new WeightsAndDimensionsItemDto(
            $"Tray {tray.Position}",
            GetTrayLevel(tray.Position, tray.NumberOfTrays),
            weight,
            FormatDimension(tray.InnerWidth, tray.UomCode),
            FormatDimension(height, tray.UomCode),
            FormatDimension(tray.InnerDepth, tray.UomCode));
    }

    private static ETrayLevel GetTrayLevel(short position, short? numberOfTrays) => position switch
    {
        _ when PermutationTray.IsTopTray(position, numberOfTrays) => ETrayLevel.Top,
        _ when PermutationTray.IsBottomTray(position) => ETrayLevel.Bottom,
        _ => ETrayLevel.Middle,
    };

    private static string FormatDimension(decimal? value, string? uomCode)
    {
        if (value is not { } dimension)
            return string.Empty;

        var formatted = dimension.ToString("#,##0.##", CultureInfo.InvariantCulture);
        return uomCode is null ? formatted : $"{formatted} {uomCode}";
    }
}
```

Add `using Mtivity.WorkManagementService.Domain.UnitOfMeasure.ValueObjects;`.

**Dimensions stay on the read model.** Width, height and depth still come from `GetTraysByInitiativeIdAsync`, pre-formatted with the component's unit code. The table therefore has two data paths: dimensions from the read model, weights from Domain aggregates. Moving the dimensions to the same aggregates, and to numbers formatted with their CLDR unit, is a follow-up.

### 7. Load-up query

The response carries numbers and the CLDR unit, never a unit symbol; mtivity-web formats them (ADR-00025 point 5). Each tray weight's `FloorIndex` equals the `floorIndex` of its floor in `LoadUpLayout`, which is how the frontend links them; `metadata.componentId` is not unique, because trays can share a component.

```csharp
public sealed record InitiativeLoadUpDto(
    string PermutationName,
    string PermutationCode,
    IReadOnlyList<LoadUpFloor> LoadUpLayout,
    IReadOnlyList<InitiativeBasecodeForLoadUpDto> InitiativeBasecodes,
    short? LastPlanogramColorPriority,
    CustomisationWeightsDto? Weights);

// Null amount = unknown (missing, or in another unit). CldrUnit null = format as a plain decimal.
public sealed record CustomisationWeightsDto(IReadOnlyList<TrayWeightDto> Trays, decimal? Total, string? CldrUnit);

public sealed record TrayWeightDto(short FloorIndex, decimal? Weight);

internal sealed class GetInitiativeLoadUpQueryHandler(
    IInitiativeCustomisationReadService initiativeCustomisationReadService,
    IBasecodeReadService basecodeReadService,
    ICustomisationWeightsLoader customisationWeightsLoader,
    IInitiativeAccessChecker initiativeAccessChecker)
    : IQueryHandler<GetInitiativeLoadUpQuery, InitiativeLoadUpDto>
{
    public async Task<Result<InitiativeLoadUpDto>> Handle(GetInitiativeLoadUpQuery query, CancellationToken cancellationToken)
    {
        if (!await initiativeAccessChecker.HasAccessAsync(query.InitiativeId, cancellationToken))
            return Result.NotFound();

        var customisationLoadUp = await initiativeCustomisationReadService.GetLoadUpByInitiativeIdAsync(query.InitiativeId, withDownloadUrls: true, cancellationToken);

        if (customisationLoadUp is null)
            return Result.NotFound();

        var initiativeBasecodes = await basecodeReadService.GetInitiativeBasecodesForLoadUpAsync(query.InitiativeId, cancellationToken);
        var loaded = await customisationWeightsLoader.LoadAsync(query.InitiativeId, cancellationToken);

        return Result.Success(new InitiativeLoadUpDto(
            customisationLoadUp.PermutationName,
            customisationLoadUp.PermutationCode,
            customisationLoadUp.LoadUpLayout,
            initiativeBasecodes,
            customisationLoadUp.LastPlanogramColorPriority,
            loaded is null ? null : ToWeightsDto(loaded)));
    }

    private static CustomisationWeightsDto ToWeightsDto(LoadedCustomisationWeights loaded) =>
        new(
            [.. loaded.Weights.Trays.Select(tray => new TrayWeightDto(tray.Position, tray.Weight?.Amount))],
            loaded.Weights.Total?.Amount,
            loaded.CldrUnit);
}
```

### 8. Tests

`Weight` (Domain.UnitTests, `ValueObjects/UnitOfMeasure/WeightTests.cs`):

```csharp
public class WeightTests
{
    [Fact]
    public void Add_Should_SumAmounts_When_UnitsAreTheSame() =>
        Weight.New(1.5m, ESystemUnitOfMeasure.Kilogram).Add(Weight.New(2m, ESystemUnitOfMeasure.Kilogram))
            .ShouldBe(Weight.New(3.5m, ESystemUnitOfMeasure.Kilogram));

    [Fact]
    public void Add_Should_ReturnNull_When_UnitsDiffer() =>
        Weight.New(1m, ESystemUnitOfMeasure.Kilogram).Add(Weight.New(500m, ESystemUnitOfMeasure.Gram)).ShouldBeNull();

    [Fact]
    public void Multiply_Should_MultiplyAmount() =>
        Weight.New(0.8m, ESystemUnitOfMeasure.Kilogram).Multiply(3m).ShouldBe(Weight.New(2.4m, ESystemUnitOfMeasure.Kilogram));

    [Fact]
    public void New_Should_Throw_When_UnitIsNotAWeight() =>
        Should.Throw<ArgumentException>(() => Weight.New(1m, ESystemUnitOfMeasure.Millimeter));

    [Theory]
    [InlineData(null, ESystemUnitOfMeasure.Kilogram)]
    [InlineData(1, null)]
    [InlineData(1, ESystemUnitOfMeasure.Millimeter)]
    [InlineData(-1, ESystemUnitOfMeasure.Kilogram)]
    public void From_Should_ReturnNull_When_ValueIsNotAWeight(double? amount, ESystemUnitOfMeasure? unit) =>
        Weight.From((decimal?)amount, unit).ShouldBeNull();
}
```

`CustomisationWeightCalculator` (Domain.UnitTests, `Services/Initiative/CustomisationWeightCalculatorTests.cs`) builds `Permutation`, `Component`, `Initiative` and `UnitOfMeasure` through their `New(...)` factories. The builders in `PermutationLayoutTests` (`CreatePermutation`, `CreateComponent`, `SetProperty`) move to a shared test helper so both test classes use them. Cases:

- `Calculate_Should_AddTrayComponentAndPlacedUnits_PerTray`
- `Calculate_Should_CountSharedTrayBomRowOnce_InTotal` (two trays, one BoM row of quantity 2: the total counts 2 × weight, not 4 ×)
- `Calculate_Should_SkipBomRows_When_NotPartOfTotalWeight`
- `Calculate_Should_UseItemRowGrossWeight`
- `Calculate_Should_SkipPlacedUnits_When_BasecodeLeftTheInitiative`
- `Calculate_Should_ReturnNullWeight_When_AUnitDiffers`
- `Calculate_Should_ReturnNullWeights_When_PermutationWeightUnitHasNoSystemUnit`
- `Calculate_Should_ReturnZeroProductWeight_When_NoLoadUpIsSaved`
- `RequiredUnitIds_Should_ListPermutationComponentAndBasecodeUnits`

The two query handlers get Features tests with a substituted `ICustomisationWeightsLoader`, as their current tests substitute the read services.

### 9. mtivity-web

Values are formatted with `Intl.NumberFormat` through React Aria's `useNumberFormatter`, the same way the BoM tab's `ERenderType.Number` cells do, so the app's locale applies. A value without a CLDR unit shows as a plain decimal.

One helper for the format options, `apps/identity/app/components/unitsOfMeasure/cldrUnitFormat.ts` (new):

```ts
// ADR-00025 pt 5: a value with a system unit formats with its CLDR unit; without one, as a plain decimal.
export const getCldrUnitFormatOptions = (cldrUnit: string | null | undefined): Intl.NumberFormatOptions =>
  cldrUnit
    ? { style: "unit", unit: cldrUnit, unitDisplay: "short", maximumFractionDigits: 2 }
    : { maximumFractionDigits: 2 };
```

The permutation form's existing helper in `permutationUnitsOfMeasure.ts` builds the same options, so it calls this one:

```ts
export const getUnitOfMeasureFormatOptions = (
  unitsOfMeasure: UnitOfMeasureDto[],
  unitOfMeasureId: string,
): Intl.NumberFormatOptions => getCldrUnitFormatOptions(findUnitOfMeasure(unitsOfMeasure, unitOfMeasureId)?.cldrUnit);
```

API types, `apps/identity/lib/api/initiatives/initiativeCustomisationApi.types.ts`:

```ts
export type InitiativeCustomisationWeightsAndDimensionsItem = Readonly<{
  tray: string;
  trayLevel: TrayLevel | null;
  weight: number | null;
  width: string;
  height: string;
  depth: string;
}>;

export type InitiativeCustomisationDetails = Readonly<{
  weightsAndDimensions: InitiativeCustomisationWeightsAndDimensionsItem[];
  weightCldrUnit: string | null;
}>;
```

The Weights and Dimensions table, `WeightsAndDimensions.tsx`: the weight column becomes a number cell. `WeightsAndDimensions.types.ts` gets `weightCldrUnit: string | null`, and `CustomisationOverviewTab` passes it through.

```tsx
import { useMemo } from "react";
import { getCldrUnitFormatOptions } from "../../../../../unitsOfMeasure/cldrUnitFormat";

const getColumns = (
  weightCldrUnit: string | null,
): DataGridColumn<ActionsMap, InitiativeCustomisationWeightsAndDimensionsItem>[] => [
  { label: "Tray", field: "tray", renderType: ERenderType.Custom, sizing: "dominant", render: renderTray },
  {
    label: "Weight",
    field: "weight",
    renderType: ERenderType.Number,
    sizing: "short",
    getCellProps: (item) => ({ value: item.weight, formatOptions: getCldrUnitFormatOptions(weightCldrUnit) }),
  },
  { label: "Width", field: "width", renderType: ERenderType.Text, sizing: "short" },
  { label: "Height", field: "height", renderType: ERenderType.Text, sizing: "short" },
  { label: "Depth", field: "depth", renderType: ERenderType.Text, sizing: "short" },
];

export function WeightsAndDimensions({ items, weightCldrUnit }: WeightsAndDimensionsProps) {
  const columns = useMemo(() => getColumns(weightCldrUnit), [weightCldrUnit]);

  return <DataGrid columns={columns} data={items} dataItemKey="tray" readonly frame={EDataGridFrame.None} />;
}
```

Load-up types, `apps/identity/lib/api/initiatives/initiativeLoadUpApi.types.ts`; where the weights appear on screen waits for a design:

```ts
export type CustomisationWeights = {
  trays: { floorIndex: number; weight: number | null }[];
  total: number | null;
  cldrUnit: string | null;
};

export type InitiativeLoadUpDetails = {
  // …existing fields
  weights: CustomisationWeights | null;
};

// Linking a tray weight to its floor:
const trayWeights = new Map(loadUp.weights?.trays.map((tray) => [tray.floorIndex, tray.weight]));
const weight = trayWeights.get(floor.floorIndex) ?? null;
```

## Anti-patterns to avoid

| Anti-pattern | Why it hurts | Instead |
| --- | --- | --- |
| Weight rules in a read service's SQL (`SUM`, `CASE WHEN is_part_of_total_weight`) | A second implementation the Domain cannot see or test | Domain Service; SQL only fetches |
| A calculator that takes flat rows from a read service | The rules (which flag, which row, one component per tray) move into the query that builds the rows; the Domain only adds numbers | The calculator takes aggregates and reads every field itself |
| A Domain Service that loads its own data | Hidden I/O, mocks in tests, N+1 risk, harder reuse | The slice (application layer) loads and passes the aggregates in |
| Sums in mtivity-web (`getPermutationTotalWeight`) | A third implementation, matched by unit symbol | Show the value the API returns |
| Matching units by `code`, `name` or `symbol` | Breaks when a tenant renames a unit (ADR-00025) | Compare `SystemUnitOfMeasureId` through `Weight` |
| Summing BoM rows joined to trays | A BoM row shared by several trays is counted once per tray | Tray: one component; total: BoM row × quantity, once |
| Returning a partial total when one weight is missing or in another unit | A plausible but wrong number | `null`, shown as an empty cell |
| Putting the rule in Domain only once the command side needs it | The rule lives in two places until then | Domain from the start, since it is business knowledge |

## Open decisions before implementation

- [ ] Tray weight: tray component plus the products placed on it? Do shelves, supports and other BoM rows without a tray position count only towards the total?
- [ ] Customisation weight: counted BoM rows plus all placed products (units not placed excluded)?
- [ ] Which flag decides if a component counts: `permutation_bom_item.is_part_of_total_weight` or `component.is_part_of_total_display_weight`?
- [ ] Mixed or unlinked units: an empty cell, or a warning as well?
- [ ] Load-up: weights from the last save (recommended), or live while dragging (the frontend would then add numbers)?
- [ ] Summary row: decided, weight only; dimensions stay on the read model for now.
- [ ] A query slice using Domain repositories: note it in the PR, or record it in an ADR so it binds future work?
- [ ] Load-up screen: is there a Figma frame for where the weights appear?
- [ ] Ticket number for `feature/EN-xxxx` in work-management-service and mtivity-web.

## Sources

Book and article claims are from memory, not re-read for this article: check the wording before quoting them in an ADR. Repository facts were checked in the code.

| Claim | Source | Checked |
| --- | --- | --- |
| The application layer is thin and delegates rules to the domain; a Domain Service may use repositories | Eric Evans, *Domain-Driven Design* (2003), layered architecture and services | From memory |
| Application services load aggregates and pass them to the domain; a Domain Service can compute a value from several domain objects | Vaughn Vernon, *Implementing Domain-Driven Design* (2013), application services and domain services | From memory |
| A slice handler is the application service; slices push complex rules into a domain model when needed | Jimmy Bogard, "Vertical Slice Architecture" (blog and talks, 2018 onwards) | From memory |
| Application layer over a domain model with repositories, in .NET | Microsoft, *.NET Microservices: Architecture for Containerized .NET Applications*; Ardalis Clean Architecture template | From memory |
| Quantity: an amount travels with its unit | Martin Fowler, *Analysis Patterns* / martinfowler.com "Quantity" | From memory |
| Functional core, imperative shell | Gary Bernhardt, "Boundaries" (talk, 2012) | From memory |
| Units compared by system unit, never by symbol; no conversion | `mtivity-docs/adr/adr-00025-system-units-of-measure.md` | In the repo |
| Gross weight, AP-018 later phase, tray limit from BCT | `mtivity-docs/requirements/load-up/auto-placement.md` (AP-001, AP-018, Q-AP-16, Q-AP-22) | In the repo |
| No Domain class calls a repository; layers enforced | work-management-service `Domain/`, `Architecture.UnitTests/LayerTests.cs` | In the repo |
| Trays with the same component share one BoM row | `Domain/Permutation/Entities/Permutation.cs` (`GetBomItem`) | In the repo |
| Read services only on the query side; domain-event handlers read via repositories | Workspace `CLAUDE.md`; `mtivity-docs/adr` ADR-00007 | In the repo |
