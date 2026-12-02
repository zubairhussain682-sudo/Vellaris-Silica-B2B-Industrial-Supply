# Analytical Framework

## 1. Translating the business problem into an analytical approach

The investigation seeks to understand how effectively the manufacturer's supply aligns with the volume, timing, geographical distribution and evolving purchasing requirements of its customers.

The starting point is customer purchasing behaviour.

A distinction between relatively persistent requirements and signals of additional demand can provide a useful perspective on the requirements that the manufacturer is expected to accommodate. However, these characteristics acquire operational significance only when examined alongside realised supply and the resources available to support it.

The framework therefore develops through the following sequence:

```mermaid
flowchart TD
    A[Observed customer purchasing requirements] --> B[Distribution of demand]
    B --> C[Purchasing persistence and regularity]
    B --> D[Changes in requested quantities]
    C --> E[Assessment of supply alignment]
    D --> E
    E --> F[Production and inventory assessment]
    F --> G[Financial exposure]
    G --> H[Evidence for supply and inventory review]
```

The investigation does not assume that persistent demand requires increased stock provision, that growing demand is inadequately accommodated or that existing inventory is excessive.

These relationships are to be examined through the analysis.

## 2. Establishing the analytical foundation

### 2.1 Data familiarisation

The manufacturer's operating activities are represented across relational tables recording customer relationships, commercial agreements, purchase orders, production, inventory movements, stock allocations, dispatches and invoicing.

Before developing business measurements, it is necessary to establish what individual records represent, how they relate to one another and which quantities can be meaningfully aggregated.

A corporate customer, for example, may operate multiple manufacturing facilities. Although purchasing relationships can be examined at the corporate level, material requirements and receiving destinations belong to individual facilities.

Similarly, a purchase order may contain multiple order lines, while an individual order line may be fulfilled through several dispatches.

These relationships affect the measurement of purchasing frequency, demand quantities and fulfilment.

The familiarisation stage will establish:

- The level of detail at which each operational activity is recorded.
- Relationships between customer facilities, products and commercial agreements.
- Relationships between customer requirements and subsequent fulfilment activities.
- The sequence in which operational events occur.
- The meaning of opening inventory and commitments carried into the observation period.

The objective is to establish the meaning of the records before attempting to interpret the performance of the business.

### 2.2 Data quality and validation

Following familiarisation, the records will be independently assessed for completeness, consistency and relational integrity.

In addition to conventional checks for missing values, duplicate identifiers and invalid relationships, validation will examine operational consistency.

For example, quantities supplied against an order line must be reconciled with the quantity accepted, any quantities subsequently closed without supply and the accepted quantity remaining outstanding.

Likewise, physical inventory must reconcile with its opening balance and subsequent receipts and dispatches.

Opening balances and commitments require particular attention because the beginning of the study period does not necessarily represent the beginning of the underlying operational activity.

The findings of this stage will inform the development of the analytical model and the suitability of individual measurements.

## 3. Distribution of customer demand

**Analytical question:** Where do customer purchasing requirements originate, and how are they distributed?

The initial investigation establishes the scale and distribution of quantities requested from Vellaris across customer facilities, corporate customers, product grades, receiving states and financial quarters.

| Measurement | Analytical purpose |
|---|---|
| Total requested quantity | Establish the scale of observed demand |
| Share of requested demand | Identify the relative contribution of facilities, products and regions |
| Number of distinct purchase orders | Establish purchasing frequency |
| Average requested quantity per order | Examine the relationship between purchasing volume and frequency |
| Quarterly requested quantity | Establish the temporal distribution of demand |

Demand in this part of the investigation will be attributed to the period in which a purchase order was placed.

Requested quantities will be measured independently of the manufacturer's subsequent acceptance or fulfilment of those requirements.

Otherwise, the manufacturer's ability to supply material could influence the measurement of demand itself.

Aggregate measurements establish a useful starting point but are insufficient to characterise purchasing behaviour. Facilities with comparable aggregate requirements may differ substantially in the frequency, quantity and timing of individual purchases.

These differences form the basis of the subsequent investigation.

## 4. Purchasing reliability and signals of additional demand

**Analytical question:** To what extent do observed purchasing requirements recur consistently, and where is there evidence that those requirements are increasing?

### 4.1 Purchasing persistence and regularity

Purchasing reliability will be examined through several complementary characteristics rather than a single customer classification.

| Dimension | Proposed measurement | What it helps establish |
|---|---|---|
| Persistence | Number and proportion of active purchasing quarters | Whether requirements recur across the observation period |
| Frequency | Number of distinct purchase orders | How often purchasing activity occurs |
| Order size | Mean, median and distribution of order quantities | The typical scale and variability of individual requirements |
| Cadence | Intervals between successive purchase orders | How regularly purchasing occasions recur |
| Volume stability | Variation in requested quantities across comparable periods | Whether recurring requirements remain relatively consistent in magnitude |

These measurements address different aspects of purchasing behaviour.

A facility may purchase during every financial quarter while exhibiting considerable variation in its ordering intervals or requested quantities.

Similarly, a high number of purchase orders does not necessarily indicate regular purchasing intervals.

The investigation will retain these distinctions rather than compress them into a composite reliability score.

### 4.2 Identifying signals of additional demand

Purchasing persistence alone does not establish that a customer requires increasing quantities of material.

The investigation will therefore examine the evolution of requested quantities across comparable financial quarters over the three-year study period.

Both absolute differences and percentage changes will be considered. The absolute difference establishes the quantity involved, while the relative difference provides a perspective on its magnitude against the previous level of purchasing.

Comparing equivalent quarters across successive financial years provides a more appropriate basis for examining demand evolution than relying exclusively on adjacent-quarter changes, which may reflect recurring differences in purchasing activity during the year.

However, three observations of a particular financial quarter provide limited evidence for establishing a seasonal pattern or lasting growth.

Attention will be given to whether increases in requested quantities occur repeatedly and whether they are accompanied by established purchasing persistence.

An isolated large order or temporary increase in quarterly volume will not independently establish a sustained increase in requirements.

### 4.3 Interpreting the signals together

Purchasing persistence and demand evolution will be examined as related but distinct characteristics.

| Observed purchasing behaviour | Potential analytical significance |
|---|---|
| Persistent purchasing with relatively stable quantities | Evidence relevant to reviewing existing stock provision |
| Persistent purchasing with sustained increases in requested quantities | Evidence relevant to reviewing possible additional provision |
| Irregular purchasing with occasional large quantities | A requirement for closer examination of variability and its operational implications |
| Persistent purchasing with declining quantities | Evidence relevant to reviewing whether previous levels of provision remain appropriate |

These descriptions are interpretative possibilities, not predetermined customer segments or classification rules.

The analysis will establish the extent to which the observed purchasing histories support such interpretations.

In particular, increasing requested quantities establish only a change in the customer's requirements from Vellaris. They do not independently establish an increase in the customer's total silica consumption.

## 5. Assessing supply alignment

**Analytical question:** How effectively does the manufacturer accommodate its customers' existing and evolving purchasing requirements?

The investigation will distinguish three temporal perspectives.

| Temporal perspective | Business activity |
|---|---|
| Order placement date | When the customer communicates a requirement |
| Original requested delivery date | When the customer requires the material |
| Physical dispatch date | When the manufacturer supplies material from its warehouse |

Each perspective serves a different analytical purpose.

Placement dates establish purchasing activity. Original requested delivery dates establish when the requirements fall due. Dispatch dates establish when physical supply occurs.

Directly comparing quantities aggregated by different temporal perspectives can produce misleading conclusions.

### Measuring fulfilment against customer requirements

Consider the following quarterly example.

The quantity originally requested for delivery within a quarter is 400 tonnes. During that quarter, the manufacturer physically dispatches 370 tonnes.

A comparison of these aggregate figures gives a ratio of 92.5%.

However, suppose that 40 tonnes of the dispatched material relate to requirements carried over from an earlier quarter. Assuming no other early or opening fulfilment, the quantity supplied against the current quarter's requirements is therefore 330 tonnes.

| Measurement | Quantity |
|---|---:|
| Requirements originally due within the quarter | 400 t |
| Total physical dispatch during the quarter | 370 t |
| Dispatch relating to earlier requirements | 40 t |
| Current-quarter requirements fulfilled | 330 t |
| Current-quarter requirements unfulfilled | 70 t |
| Current-quarter fulfilment by quarter-end | 82.5% |

The direct comparison of aggregate dispatch with current-quarter requirements would overstate fulfilment by 10 percentage points.

This demonstrates why the investigation must distinguish physical supply activity from fulfilment against a defined group of customer requirements.

Fulfilment will therefore be measured against requirements originally due within each quarter, incorporating dispatches against those requirements up to the relevant quarter-end, including early dispatches and applicable opening state.

The resulting measure describes fulfilment by quarter-end. It does not establish that material was dispatched by its individual requested delivery date or received by the customer on time.

### Understanding unfulfilled requirements

The investigation will distinguish between:

- Requirements fulfilled through physical dispatch.
- Accepted quantities that remain outstanding.
- Quantities closed without supply through rejection or cancellation.

This distinction is particularly relevant when interpreting purchasing reliability and additional demand.

A persistently purchasing facility may experience recurring gaps in fulfilment even when its requested quantities remain relatively stable.

These gaps relate to the manufacturer's accommodation of existing demand. They should not be interpreted as evidence of demand growth.

Equally, a facility exhibiting sustained increases in requested quantities may receive adequate supply without requiring a material change in the manufacturer's existing inventory arrangements.

The interpretation of purchasing signals will therefore be developed alongside observed fulfilment outcomes.

## 6. Production and inventory alignment

**Analytical question:** How do the manufacturer's production capacity and finished-goods availability relate to its customers' purchasing requirements?

### 6.1 Production capacity and composition

Production will be examined across both silica grades, recognising that they share the same manufacturing capacity.

Combined production utilisation will establish the extent to which the available production capacity is being used. Product-level production quantities and shares will establish how that capacity is distributed between the grades.

The distinction is important because high combined capacity utilisation does not independently establish that production is appropriately distributed between products.

Production capacity will be examined alongside customer requirements and fulfilment outcomes to identify where the relationship merits further consideration.

### 6.2 Inventory quantity and availability

Inventory will be examined at the product level through the following measurements.

| Measurement | Analytical purpose |
|---|---|
| Opening and closing physical inventory | Establish the stock position at relevant temporal boundaries |
| Time-weighted average inventory | Establish the quantity held over the observation period |
| Warehouse occupancy | Examine the utilisation of shared storage capacity |
| Inventory coverage | Relate stock availability to observed purchasing requirements |
| Reserved inventory | Establish quantities committed against accepted orders |
| Unreserved inventory | Establish the physical quantity not already reserved |

Physical stock and unreserved stock will remain distinguishable.

A warehouse may contain substantial quantities of finished material without those quantities being freely available to accommodate further purchasing requirements.

Inventory coverage will relate the closing stock of a particular grade to its observed daily rate of requested demand over the corresponding quarter. This provides a historical comparison rather than a forecast of how long inventory will satisfy future requirements.

The investigation will also account for the duration for which particular stock levels are maintained. A simple average of event-level inventory balances may overrepresent periods with greater transactional activity.

The purpose is to examine stock in relation to its operational role, rather than evaluate inventory quantities independently of customer requirements and existing commitments.

## 7. Financial exposure associated with inventory

**Analytical question:** What financial value is held in inventory, and how does its distribution relate to purchasing requirements and stock availability?

Physical quantities provide only one perspective on the manufacturer's inventory position.

Two silica grades may occupy comparable storage capacity while representing different financial values because of differences in manufacturing costs.

The investigation will examine:

- Closing inventory carrying value by product.
- Time-weighted average inventory value over the observation period.
- The distribution of inventory value between product grades.
- Changes in inventory quantities and carrying value over time.

Inventory valuation will follow the moving weighted-average manufacturing cost convention represented in the operational records.

Commercial information, including invoiced values and freight expenditure, may be examined where it contributes to understanding the financial implications of supply and inventory decisions.

Inventory carrying value will not be interpreted as inventory holding cost, and substantial inventory value will not independently establish that the stock is excessive.

Financial exposure is a supporting consideration in the central assessment of supply-demand alignment, rather than a separate profitability investigation.

## 8. Temporal and geographical approach

The study covers twelve financial quarters from 1 April 2023 to 31 March 2026.

| Financial quarter | Period |
|---|---|
| Q1 | April to June |
| Q2 | July to September |
| Q3 | October to December |
| Q4 | January to March |

Quarterly periods provide the principal basis for examining purchasing persistence, demand evolution and supply alignment.

Monthly and event-level observations will be retained wherever necessary to examine production constraints, inventory movements, purchasing intervals and individual fulfilment outcomes.

Geographical analysis will examine the distribution of observed requirements and realised supply across receiving facilities and states.

Geographical differences will be interpreted descriptively, without attributing purchasing or fulfilment outcomes to location alone.

## 9. From analytical signals to business considerations

The analytical framework is intended to connect several forms of evidence before developing operational interpretations.

| Evidence | Potential contribution to business decisions |
|---|---|
| Persistent and relatively consistent purchasing requirements | Reviewing the basis for existing stock provision |
| Sustained increases in requested quantities | Identifying requirements that may warrant additional provision |
| Recurring unfulfilled requirements | Reviewing the accommodation of existing customer demand |
| Production and inventory constraints | Establishing the operating context within which provision could be reviewed |
| Inventory carrying value | Considering the financial implications of the stock held |

No individual measurement is intended to determine a business decision independently.

For example, establishing that a particular facility exhibits sustained increases in purchasing requirements does not establish that the manufacturer should immediately increase production of its required grade.

Such an interpretation must account for existing fulfilment outcomes, available stock, outstanding commitments, shared capacity and the financial implications of additional provision.

The investigation seeks to identify where supply and inventory arrangements merit review, rather than calculate an optimal production or procurement quantity.

## 10. Measurement and interpretation principles

Several principles will guide the development of the analytical model.

- Measurements must preserve the level of detail appropriate to the business activity being examined.
- Requested quantities must remain distinguishable from accepted commitments and realised supply.
- Purchasing persistence, variability and growth must not be treated as interchangeable characteristics.
- Comparisons must use clearly defined populations, periods and denominators.
- Inventory balances must not be treated as additive transactional quantities.
- Opening state and observation-period boundaries must be incorporated wherever they affect interpretation.
- Absolute quantities and relative differences should be presented together where meaningful.
- Observed associations must not be interpreted as established causal relationships.

Detailed calculation rules, analytical implementations and validation procedures will be documented separately as the relevant measurements are developed.

## 11. Development of the investigation

The framework establishes the principal analytical direction without prescribing every subsequent exercise or interpretation in advance.

As the records are examined, particular observations may warrant further investigation, while some proposed measurements may prove insufficient or redundant.

Such developments will be recorded in the analytical journal, together with the evidence that prompted them, the reasoning behind subsequent decisions and their implications for the investigation.

The analytical objective will remain the organising principle throughout this process: understanding the alignment between the manufacturer's supply and its customers' observed purchasing requirements over time.
