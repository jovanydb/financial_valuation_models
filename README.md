# Financial Valuation Models

**An Excel portfolio exploring company valuation, cost of capital, and financial modeling.**

[Workbook guide](#workbook-guide) · [Getting started](#getting-started) · [Model review](#model-review)

This collection records ongoing practice in corporate finance and valuation. Workbooks represent individual analyses and experiments, with multiple versions retained where available. Inputs reflect their source periods and should be reviewed before reuse.

## Workbook guide

The guide follows the existing filenames. It is a navigation aid; it does not certify workbook formulas or outputs.

| Area | Starting files |
| --- | --- |
| Discounted cash flow | [Coca-Cola](dcf_ko.xlsx), [DXP](simpledcf_dxpe.xlsx), [NVIDIA](simpledcf_nvda.xlsx), [Tesla](simpledcf_tsla.xlsx), [UnitedHealth](simpledcf_unh.xlsx) |
| Comparables | [CrowdStrike](comparables_crwd.xlsx) |
| Cost of capital and beta | [Apple](cc_aapl.xlsx), [Alphabet](cc_goog-googl.xlsx), [Tesla](cc_tsla.xlsx), [UnitedHealth](cc_unh.xlsx), [NVIDIA cost of equity](coe_nvda.xlsx), [NVIDIA CC](nvda_cc.xlsx), [Bottom-up betas](bottomup_betas.xlsx) |
| Other valuation work | [Real estate](real_estate_valuation_model.xlsx), [Decay formula](decay_formula.xlsx), [DXP final](DXPE_final.xlsx) |

### Company-model collection

| Company | Workbooks |
| --- | --- |
| Adobe | [model_adbe.xlsx](model_adbe.xlsx) |
| Broadcom | [Original](model_avgo.xlsx) · [v2](model_avgo_v2.xlsx) |
| Caterpillar | [model_cat.xlsx](model_cat.xlsx) |
| Costco | [Original](model_cost.xlsx) · [v2](model_cost_v2.xlsx) |
| CrowdStrike | [model_crwd_v2.xlsx](model_crwd_v2.xlsx) |
| Coca-Cola | [model_ko.xlsx](model_ko.xlsx) |
| Microsoft | [model_msft.xlsx](model_msft.xlsx) |
| NVIDIA | [model_nvda.xlsx](model_nvda.xlsx) |
| Ralph Lauren | [model_rl.xlsx](model_rl.xlsx) · [financial_model_rl.xlsx](financial_model_rl.xlsx) |
| Tesla | [model_tsla.xlsx](model_tsla.xlsx) |
| TSMC | [model_tsm.xlsx](model_tsm.xlsx) |
| UnitedHealth | [model_unh.xlsx](model_unh.xlsx) · [v1](model_unh_v1.xlsx) |
| Exxon Mobil | [model_xom.xlsx](model_xom.xlsx) |

## Getting started

Download an individual workbook from its GitHub file page, or clone the collection:

```bash
git clone https://github.com/jovanydb/financial_valuation_models.git
cd financial_valuation_models
```

Open a copy in Microsoft Excel. Begin by identifying the model date, source financial statements, units, forecast assumptions, and output sheets. Review any external links before refreshing them. Compatibility with other spreadsheet applications may vary.

## Model review

Before extending a workbook:

1. Reconcile historical figures to source statements and check units and currencies.
2. Trace the forecast drivers, discount-rate assumptions, and terminal-value method.
3. Review formulas, cross-sheet links, and scenario switches.
4. Test sensitivity to growth, margins, capital intensity, and cost of capital.
5. Record the valuation date, input sources, and changes in a working copy.

A filename ending in `v2` identifies a retained version; compare assumptions before choosing it as a starting point. These are learning and research models, and their outputs depend on the assumptions and input vintage.

## Development direction

Add a consistent assumptions sheet, source log, change history, and sensitivity summary to future models. Preserve prior analyses so changes in methodology remain traceable.
