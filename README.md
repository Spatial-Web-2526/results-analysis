# results-analysis

Latency analysis and visualization tool for the Spatial Web project. It fetches benchmark data from Supabase, computes summary statistics, and generates a suite of plots to evaluate performance across system components.

## Components Measured

- **UDG (User Data Gateway)** — upstream, processing, and downstream latency
- **HSML Context** — upstream, processing, and downstream latency
- **Rules Fetch** — upstream, processing, and downstream latency
- **Bluetooth Detection** — end-to-end scan cycle time

## Prerequisites

- Google Colab environment
- Supabase project with `scans` and `loops` tables
- Google Drive (for saving output plots)

## Setup

1. Open `results.ipynb` in Google Colab
2. Add your Supabase credentials to Colab **Secrets** (userdata):
   - `SUPABASE_URL` — your Supabase project URL
   - `SUPABASE_KEY` — your Supabase anon/service key
3. Run all cells sequentially

Dependencies (`pandas`, `supabase`, `matplotlib`, `seaborn`) are installed automatically in the first cell.

## Generated Visualizations

| Plot | Description |
|------|-------------|
| `bluetooth-latency-line-plot.png` | Line plot with mean/median lines |
| `latency-box-plot.png` | Box plot comparing component latencies |
| `latency-violin-plot.png` | Violin plot of component latencies |
| `latency-violin-plot-comparison.png` | HSML vs Rules Fetch comparison |
| `latency-bar-plots.png` | Mean, median, P95, P99 benchmarks |
| `udg-stack-plot.png` | UDG upstream/processing/downstream breakdown |
| `hsml-stack-plot.png` | HSML upstream/processing/downstream breakdown |
| `rules-stack-plot.png` | Rules Fetch upstream/processing/downstream breakdown |
| `overall-stack-plot.png` | Total latency stacked area plot |
| `line-plot-performance-degradation.png` | Rolling mean degradation trend |
| `bar-plot-performance-degradation.png` | 100-cycle binned average bar chart |

## Statistical Summary

`generate_averages()` computes: count, mean, std, min, max, P50, P90, P95, P99, and Coefficient of Variation (CV).
