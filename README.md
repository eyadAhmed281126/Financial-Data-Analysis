<div align="center">

<h1>Financial Data Analysis</h1>
<h3>Portfolio Optimization with CVXPY</h3>

<p><strong>Convex Optimization course project · Idea 2</strong></p>
<p>Five stocks. A 2% monthly return target. Three optimization models.</p>

<p>
  <a href="./Financial_Data_Analysis_Final.ipynb"><strong>Open the notebook</strong></a>
  &nbsp;·&nbsp;
  <a href="#results">Results</a>
  &nbsp;·&nbsp;
  <a href="#charts">Charts</a>
  &nbsp;·&nbsp;
  <a href="#run-locally">Run locally</a>
</p>

</div>

## Results

At a **2% expected monthly return**, the original portfolio has **6.317% monthly volatility**. Adding a cap on the product of the AAPL and IBM weights raises volatility to **6.685%**. Linear caps recover a convex model and match the non-convex solution’s reported risk at this target.

| Model | Objective | Feasible set | CVXPY DCP | Monthly volatility |
|:--|:--|:--|:--:|--:|
| **01 · Original** | Convex | Convex | ✓ | **6.317%** |
| **02 · Product constraint** | Convex | Non-convex | ✗ | **6.685%** |
| **03 · Linear caps** | Convex | Convex | ✓ | **6.685%** |

The original portfolio has an AAPL–IBM weight product of **0.0977**, above the new cap of **0.02**. The non-convex solution hits that cap. The restored model uses a convex subset of the non-convex feasible region, so the match at 2% does not guarantee a match at higher targets. [Download the full comparison table](./outputs/comparison_table.csv).

## Charts

<p align="center">
  <a href="./outputs/fig3_frontier_comparison.png"><img src="./outputs/fig3_frontier_comparison.png" alt="Portfolio risk versus expected return across the original, non-convex, and restored models" width="760"></a>
</p>

| **Feasible regions** | **Portfolio weights** |
|:--:|:--:|
| <a href="./outputs/fig2_feasible_region.png"><img src="./outputs/fig2_feasible_region.png" alt="Projected feasible regions in the AAPL and IBM weight plane" width="375"></a> | <a href="./outputs/fig4_weights.png"><img src="./outputs/fig4_weights.png" alt="Optimal weights for each stock across the three models" width="375"></a> |
| See how the product constraint and linear caps change the feasible region. | Compare allocations under the same 2% target. |

[Convex hull example](./outputs/fig1_aapl_msft_hull.png) · [All pairwise convex hulls](./outputs/fig2_all_pairs_hulls.png) · [Linear cap scan](./outputs/fig1_t_scan.png)

## Optimization model

The decision vector $w$ holds the portfolio weights. The sample mean of monthly returns gives $\mu$, and the sample covariance matrix gives $\Sigma$. The original model minimizes monthly portfolio variance.

$$
\min_{w}\; w^\top \Sigma w
\qquad
\text{subject to}\quad
\mathbf{1}^\top w = 1,\quad
w \ge 0,\quad
\mu^\top w \ge 0.02.
$$

| Stage | What changes |
|:--|:--|
| **Original** | CVXPY solves the long-only minimum-variance problem with a 2% return floor. |
| **Non-convex** | Add $w_{\mathrm{AAPL}}w_{\mathrm{IBM}}\le 0.02$. The feasible set becomes non-convex. The notebook uses multi-start SciPy SLSQP. |
| **Restored** | Apply the linear caps $w_{\mathrm{AAPL}}\le 0.02/t$ and $w_{\mathrm{IBM}}\le t$ for a selected $t>0$. CVXPY can solve the resulting convex restriction. |

## Dataset

| | |
|:--|:--|
| **Input** | [stocks.csv](./Data%20Collection%20%26%20Financial%20EDA/stocks.csv) from [Vega Datasets](https://github.com/vega/vega-datasets) |
| **Stocks** | AAPL, AMZN, GOOG, IBM, MSFT |
| **Columns** | `symbol`, `date` (e.g. `Jan 1 2000`), `price` |
| **Raw data** | 560 monthly prices, Jan 2000–Mar 2010. GOOG starts in Aug 2004. |
| **Modeling sample** | 68 months of overlapping prices, Aug 2004–Mar 2010, yielding 67 monthly returns |

## Project walkthrough

The [combined notebook](./Financial_Data_Analysis_Final.ipynb) runs the full analysis in order. The linked folders contain the individual project parts.

| Part | What it covers |
|:--|:--|
| **01 · [Data Collection & Financial EDA](./Data%20Collection%20%26%20Financial%20EDA/)** | Clean prices, calculate returns, estimate covariance and correlation, and visualize the stocks. |
| **02 · [Financial Model & CVXPY](./Financial%20Model%20%26%20CVXPY/)** | Formulate and solve the original model, then inspect its weights and risk–return profile. |
| **03 · [Mathematical Convexity Analysis](./Mathematical%20Convexity%20Analysis/)** | Verify DCP and analyze the Hessian. The combined notebook includes an eigenvalue plot, a 3D objective surface, and a covariance heatmap. [Handwritten proof](./Mathematical%20Convexity%20Analysis/Convex%20prove.pdf). |
| **04 · [Dataset Convexity & Convex Hull](./Convexity%26Convex%20hull/)** | Use a midpoint counterexample to show the observed return vectors form a non-convex set, then compute the 5D and pairwise convex hulls. |
| **05 · [Non-Convex Modification](./Non_Convex%20Modification/)** | Test the product constraint using DCP and its Hessian. The combined notebook compares the two feasible regions and their risk–return curves. |
| **06 · [Restore Convexity & Final Comparison](./Restore%20Convexity%20%26%20Final%20Comparison/)** | Fit and verify the linear caps, then compare risk, return, and allocations across all three models. |

## Run locally

1. Open a terminal in the repository root and install the Python dependencies. The notebook was developed with **Python 3.13**.

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Open [Financial_Data_Analysis_Final.ipynb](./Financial_Data_Analysis_Final.ipynb) from the repository root in Jupyter or VS Code and select **Run All**. Keep the notebook in the same directory as the `Data Collection & Financial EDA/` folder so it can find the input.

## Output files

The combined notebook shows figures and tables inline and writes the following files to [`outputs/`](./outputs/).

<details>
<summary>CSV tables and PNG figures</summary>

| Group | Files |
|:--|:--|
| **Data and EDA** | `cleaned_stock_prices.csv`, `monthly_returns.csv`, `expected_returns.csv`, `covariance_matrix.csv`, `correlation_matrix.csv`, `financial_summary.csv` |
| **Original model** | `optimal_portfolio_weights.csv`, `portfolio_performance.csv` |
| **Convex hulls** | `pairwise_hulls.csv`, `hull_vertices_5d.csv`, `fig1_aapl_msft_hull.png`, `fig2_all_pairs_hulls.png` |
| **Non-convex modification** | `m5_fig1_feasible_region.png`, `m5_fig2_risk_return.png` |
| **Restoration and comparison** | `fig1_t_scan.png`, `fig2_feasible_region.png`, `fig3_frontier_comparison.png`, `fig4_weights.png`, `comparison_table.csv` |

</details>
