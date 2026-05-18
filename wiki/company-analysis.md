# Company Analysis

Company analysis combines accounting, strategy, industry structure, capital
allocation, governance, valuation, and risk. The goal is not to memorize ratios;
it is to understand how a business turns resources into cash and how that cash
is divided among stakeholders.

## Primary Documents

For U.S. public companies, start with SEC filings:

- **Form 10-K:** annual report with business overview, risk factors, management
  discussion and analysis, audited financial statements, notes, controls, and
  other required disclosure. This is the primary source document and should be
  read carefully.
  
- **Form 10-Q:** quarterly report, usually less comprehensive than the 10-K but
  useful for tracking recent performance and working-capital changes. File 10-Qs
  mid-quarter to catch emerging trends before they are fully public.
  
- **Form 8-K:** current report for significant events (executive departures,
  acquisition announcements, material litigation, bankruptcy). Time-sensitive.
  
- **Proxy statement (Schedule 14A):** board composition, executive compensation,
  shareholder votes, related-party transactions, and governance details. Reveals
  potential conflicts of interest.
  
- **Earnings release and call transcript:** management framing, near-term metrics,
  guidance, and analyst questions. Treat as useful but promotional. The call
  transcript often reveals what management is concerned about (questions they
  dodge) and what they are proud of.

## Financial Statements

The SEC describes four main financial statements:

- **Balance sheet:** what the company owns and owes at a point in time. Assets =
  Liabilities + Shareholders' Equity. Snapshot.
  
- **Income statement:** revenue, expenses, and profit over a period. Usually
  quarterly and annual. Shows whether the business is profitable and how much
  profit is being made.
  
- **Cash-flow statement:** operating, investing, and financing cash flows.
  Essential because earnings can be inflated by accounting choices, but cash
  either exits or enters the bank.
  
- **Statement of shareholders' equity:** changes in owners' claims over time. Shows
  share issuance, buybacks, dividend payments, and accumulated losses.

The accounting identity is:

```text
Assets = Liabilities + Shareholders' Equity
```

**Why cash flow matters more than earnings:** A company can report high earnings
while burning cash if it is recognizing revenue too early, building inventory
that won't sell, or making acquisitions that don't generate returns. Cash flow
is harder to game.

## Analytical Workflow

1. **Define the business model.** Is it subscription (recurring), transaction-based,
   advertising, licensing, or something else? Model changes dramatically based on
   this.
   
2. **Identify revenue drivers:** price, volume, mix, retention, contracts, usage,
   or transaction activity. Which lever matters most? If the company raises
   prices 10% and volume falls 5%, net revenue rises. Volume risk vs. pricing risk
   matters.
   
3. **Break down margins:** gross margin, operating margin, contribution margin, and
   fixed versus variable cost structure. Which expenses scale with revenue and
   which are fixed? This determines leverage.
   
4. **Reconcile earnings to cash flow.** If earnings are rising but cash flow is
   falling, something is broken. Common red flags: receivables growing faster than
   revenue (customers not paying), inventory building (demand soft), or capex
   surging (unsustainable).
   
5. **Study working capital:** receivables, inventory, payables, deferred revenue,
   and customer prepayments. Deferred revenue is "free" working capital (customer
   paid you, but you haven't delivered). Receivables are "expensive" (you shipped,
   customer hasn't paid).
   
6. **Evaluate capital intensity:** maintenance capex, growth capex, leases,
   acquisitions, and R&D. Some businesses require little capital (software);
   others require constant reinvestment (utilities, oil & gas). High capex
   reduces free cash flow.
   
7. **Analyze leverage:** debt maturity, covenants, interest coverage, floating-rate
   exposure, pension obligations, and off-balance-sheet commitments. Can the
   company service its debt in a downturn? Are covenants so tight that covenant
   breaches are likely?
   
8. **Review capital allocation:** reinvestment, mergers and acquisitions, debt
   repayment, dividends, buybacks, and equity issuance. Does management allocate
   capital wisely or wastefully? Poor capital allocation destroys shareholder value
   over time.
   
9. **Compare peers and history.** Does this company have higher margins, better
   asset turnover, or lower costs than competitors? Is it improving or
   deteriorating? Comparison forces you to spot what is normal vs. abnormal.
   
10. **Build a valuation range under multiple scenarios.** Base case, downside,
    upside. What must happen for the stock to outperform? What is the loss
    scenario?

## Common Metrics

**Profitability:**

- **Gross margin = gross profit / revenue.** Revenue minus cost of goods sold.
  Higher is better; trends matter. If falling, pricing power is weakening or
  input costs are rising.
  
- **Operating margin = operating income / revenue.** Gross margin minus operating
  expenses (SG&A, R&D). Shows how much operating profit is generated per dollar
  of revenue.
  
- **Net margin = net income / revenue.** Bottom-line profit after all expenses,
  interest, and taxes. This is what shareholders earn.
  
- **Return on invested capital (ROIC):** after-tax operating profit relative to
  the capital required by the business. A 12% ROIC is good; 8% is average; 5% is
  concerning. ROIC above the cost of capital justifies reinvestment.

**Liquidity and leverage:**

- **Current ratio = current assets / current liabilities.** Measures short-term
  solvency. Ratio above 1.0 is healthy; below 1.0 is warning. Industry norms vary
  (retailers can have low ratios; banks require high ratios).
  
- **Net debt = debt minus cash and equivalents.** A company with $100M debt and
  $50M cash has $50M net debt. Net debt matters more than gross debt.
  
- **Debt-to-equity = total liabilities or debt / shareholders' equity, depending
  on definition.** Measure of financial leverage. Higher leverage amplifies returns
  in booms but increases bankruptcy risk in downturns.
  
- **Interest coverage = operating income or EBITDA / interest expense.** How many
  times over can the company pay interest? Above 5x is comfortable; below 2x is
  risky.

**Cash flow:**

- **Operating cash flow (OCF).** Cash generated from normal business operations.
  Often higher than net income if depreciation/amortization are large (non-cash
  charges) or if working capital improvements release cash.
  
- **Free cash flow (FCF) = operating cash flow minus capital expenditures.** This
  is the cash left over to pay dividends, buy back shares, repay debt, or
  accumulate. Most important metric for valuation.
  
- **Free cash flow margin = free cash flow / revenue.** Shows how much of each
  revenue dollar becomes distributable cash. Higher is better; trends matter.
  
- **Cash conversion = free cash flow / net income.** Ideally near 1.0. Below 0.5
  suggests earnings are not translating to cash (earnings quality issue).

**Market valuation:**

- **P/E = market price per share / earnings per share.** Most common metric. Higher
  P/E means the market is paying more for each dollar of earnings (higher growth
  expected or lower risk perceived). Context matters (compare to peers, history,
  market).
  
- **EV/revenue.** Enterprise value (market cap + net debt) divided by revenue.
  Useful when earnings are negative or distorted. Early-stage or unprofitable
  companies often valued here.
  
- **EV/EBITDA.** Enterprise value divided by earnings before interest, tax,
  depreciation, amortization. Removes impact of capital structure and accounting
  choices. Useful for comparing across different financing or depreciation methods.
  
- **Free cash flow yield = free cash flow / market capitalization or enterprise
  value, depending on use.** Direct measure of cash return. Higher yield suggests
  cheaper valuation.

**Definitions vary widely.** Always state your formula when presenting metrics.

## Red Flags

- **Revenue growth without cash collection.** If revenue is surging but receivables
  are rising faster, customers are not paying. Risk of future write-downs.
  
- **Rising receivables or inventory much faster than sales.** Often signals soft
  demand (company is selling into slower growth) or accounting games (channel
  stuffing). Watch for reserves/write-downs next quarter.
  
- **Persistent adjusted profit while GAAP earnings or free cash flow are weak.**
  Management is telling two stories. Trust the GAAP (or cash) story.
  
- **Heavy stock-based compensation with limited dilution discussion.** Over time,
  dilution reduces your ownership and earnings per share, even if total earnings
  grow.
  
- **Frequent restructuring charges treated as nonrecurring.** If restructuring
  happens every year, it is recurring, not nonrecurring. It should be in the
  "normal" earnings narrative.
  
- **Large acquisitions without clear organic-growth disclosure.** Companies can
  hide organic growth weakness by acquiring other businesses. Demand organic growth
  metrics.
  
- **Aggressive buybacks funded with debt at high valuations.** Borrowing to buy
  back stock when the stock is expensive increases financial risk without creating
  value.
  
- **Related-party transactions.** Transactions with company insiders, founders'
  families, or affiliate companies can be self-dealing. If terms are not disclosed
  or justified, be suspicious.
  
- **Auditor changes, restatements, weak controls, or delayed filings.** These are
  warning signs of accounting problems or management credibility issues.
  
- **Executive turnover at the finance function.** CFO, controller, or accounting
  leader departures often precede accounting issues.

## Valuation Discipline

Valuation should tie back to cash flows, growth, risk, and capital needs.

Useful framing:

- **What must happen for the current price to make sense?** Work backwards. If the
  stock is $100 and you assume 10-year average earnings of $5, you are paying 20x
  earnings. That requires either high growth, low risk, or both. Is that realistic?
  
- **Which assumptions matter most?** Sensitivity analysis. If small changes to
  margin, growth, or terminal value swing the valuation by 30%+, the stock is
  speculative because minor changes in the forecast swing the value dramatically.
  
- **What is the downside case if margins normalize, growth slows, or refinancing
  costs rise?** Always ask how much you can lose if the bull case doesn't play out.
  Downside risk is as important as upside potential.
  
- **Is the valuation supported by cash generation or only by multiple expansion?**
  If you bought at 15x earnings and it is now 20x earnings, you benefited from
  multiple expansion (possibly temporary) not business improvement. In reversals,
  multiples contract and you lose.
  
- **How does the company compare with peers after adjusting for leverage, growth,
  margins, cyclicality, and accounting differences?** Peer comparison is the
  reality check. If your target is 20x earnings but peers trade at 12x, your case
  has to be very strong.

## Source Links

- SEC beginners' guide to financial statements:
  <https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements>
- SEC Investor.gov Form 10-K definition:
  <https://www.investor.gov/additional-resources/general-resources/glossary/form-10-k>
- SEC EDGAR company search:
  <https://www.sec.gov/edgar/search/>
- Seeking Alpha or Yahoo Finance for free financial statements and metrics:
  <https://www.yahoo.com/finance> or <https://seekingalpha.com>
