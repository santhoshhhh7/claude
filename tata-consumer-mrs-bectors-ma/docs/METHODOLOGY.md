# Methodology

## Scope and dates

The case tests whether Tata Consumer Products should hypothetically acquire 100% of Mrs. Bectors Food Specialities at a 20% premium to the target's 27 November 2026 share price.

- Latest reported period: **H1 FY2027, ended 30 September 2026**.
- Model base period: **FY2027E**.
- Explicit DCF forecast: **FY2028-FY2032**.

FY2024-FY2026 figures remain historical actuals. H1 FY2027 is reported interim data. FY2027E is an analyst estimate built from reported H1 actuals and an estimated H2.

## DCF

For each explicit forecast year:

```text
Revenue = Prior-year revenue × (1 + growth)
EBITDA = Revenue × EBITDA margin
Depreciation = Revenue × depreciation percentage
EBIT = EBITDA − depreciation
NOPAT = EBIT × (1 − tax rate)
Free cash flow = NOPAT + depreciation − capital expenditure − change in working capital
```

Terminal value uses the Gordon Growth method:

```text
Terminal value = FY2032 free cash flow × (1 + terminal growth) ÷ (WACC − terminal growth)
```

Enterprise value equals the present value of forecast free cash flow plus terminal value. Equity value adds cash and subtracts debt.

## Comparable companies

The model applies the median illustrative peer EV/EBITDA multiple to Mrs. Bectors' **FY2027E EBITDA**, then adds cash and subtracts debt. Peer multiples must be refreshed from a consistent valuation-date dataset before real use.

## Offer and transaction value

```text
Offer price = Unaffected price × (1 + premium)
Equity purchase price = Offer price × shares outstanding
Transaction enterprise value = Equity purchase price + debt − cash
```

## Accretion and dilution

The model uses matched **FY2027E** PAT values for both companies. It assumes no new shares are issued because funding is 50% acquirer cash and 50% new debt.

```text
After-tax interest = New debt × interest rate × (1 − tax rate)
After-tax synergy = FY2027E target revenue × synergy percentage × (1 − tax rate)
Combined PAT = Acquirer FY2027E PAT + Target FY2027E PAT + after-tax synergy − after-tax interest
Combined EPS = Combined PAT ÷ acquirer shares
Accretion / dilution = Combined EPS ÷ acquirer standalone EPS − 1
```

The screen excludes purchase-accounting amortization, transaction fees, integration costs, foregone interest on cash, refinancing and tax attributes.

## Decision rule

Do not proceed when the offer exceeds principal valuation references and all modeled synergy scenarios remain dilutive. Reconsider only at a lower price, with a different funding mix, or with independently validated recurring synergies sufficient to reach breakeven.
