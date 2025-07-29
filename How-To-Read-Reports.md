## **Reports Overview**
This document provides overview of the reports, available as templates [in the config template](https://github.com/grishasen/proof_of_value/blob/b5c96aa9c302cef4fadb38be86408fcb660f2e75/value_dashboard/config/config_template.toml)

These reports are designed to analyze and visualize business performance across **engagement, conversion, model/ML, and customer value (CLV)** metrics. They help answer:

* **How well NBA is performing?**
* **Which channels/placements/models/segments/issues and groups drive the best results?**
* **How do ML models and CDH as recommendation system perform?**
* **What is the value and segmentation of the customer base?**
* **Are experimental changes statistically significant?**

They are useful for:

* **Marketing and Product Teams:** To optimize NBA strategy, placements, and targeting.
* **Data Analysts:** For deep-dive analysis of engagement, conversion, or model performance.
* **Business Stakeholders:** To get quick visual insights for decisions.

---

### **How to Read These Reports**

Most reports are **interactive visualizations**. The general principles:

* **Axes, colors, and grouping** help slice data by different business dimensions (time, channel, placement, etc).
* **Color** is often used for a key variable (e.g., Issue, Group, CTR) to make patterns visible.
* **Facet rows/columns** split charts by additional dimensions for side-by-side comparisons.
* **Treemaps, gauges, and funnels** give at-a-glance summaries or breakdowns.

For each report, pay attention to:

* **What is being measured?** (Look at `y-axis` or `value` parameter)
* **How is it grouped?** (`group_by` shows segmentation)
* **What does color represent?** (`color` parameter gives the “category” or “score” you see as colored blocks or lines)
* **Facets?** (`facet_row/facet_column`—if present—show mini-charts by each split)
* **References?** (Benchmarks in some gauges, for comparison)

---

### **What Report Parameters Do**

Below are the key parameters found in most templates:

| | **Parameter**                        | **What It Controls**                                                                                | |
|:----|:----|:----|:----|
| | ------------------------------------ | --------------------------------------------------------------------------------------------------- | |
| | `metric`                             | Main topic: "engagement", "conversion", "model\_ml\_scores", "clv", etc.                            | |
| | `type`                               | Visualization type: "line", "bar\_polar", "gauge", "treemap", "heatmap", "scatter", "boxplot", etc. | |
| | `description`                        | Short report description (shows what is measured and why)                                           | |
| | `group_by`                           | How data is split for analysis: by day, month, channel, placement, issue, group, etc.               | |
| | `x`, `y`                             | Which fields are on X and Y axes (for charts that use axes)                                         | |
| | `color`                              | Variable that determines color coding in the chart (makes grouping or scores visible)               | |
| | `size`                               | In scatter plots, variable for bubble size                                                          | |
| | `facet_row`, `facet_column`          | Extra splits: each value creates a separate row or column of mini-charts                            | |
| | `value`                              | For gauge or single-number reports: what value is shown                                             | |
| | `reference`                          | Benchmark values (for gauges), for quick context                                                    | |
| | `animation_frame`, `animation_group` | For animated/scatter plots: how the animation or grouping works                                     | |
| | `stages`                             | For funnel charts: list of steps in a process                                                       | |
| | `score`                              | In descriptive reports, which statistic to display (e.g., "Mean")                                   | |
| | `log_x`, `log_y`                     | Whether axes are on log scale (scatter plots)                                                       | |


## **Example: How to Interpret a Report**

* **`heatmap_month_group_ctr`** Monthly CTR Heatmap

  * *Shows*: Click-Through Rate (CTR) as a heatmap by Month (X) and Group (Y).
  * *Use*: Spot trends—Which groups perform best over time?
  * *Color*: Indicates the CTR value for each (Month, Group) pair.

<img width="1439" height="600" alt="newplot" src="https://github.com/user-attachments/assets/c5b17e1d-3f5b-42ad-be6f-bb6142d4b3bd" />

* **`gauge_channel_placement_ctr`** Click-through rate (Channel/Placement)

  * *Shows*: CTR for each (Channel, Placement) as a gauge.
  * *Use*: Quick check vs. benchmarks.
  * *Reference*: Shows if current CTR is above/below typical levels.

<img width="1439" height="600" alt="newplot-2" src="https://github.com/user-attachments/assets/1d3bf008-b297-45c4-bddd-eeeca63a4371" />

* **`treemap_channel_placement_taxonomy_ctr`** Click-through rate treemap

  * *Shows*: Treemap of CTR across channel, placement, issue, group.
  * *Use*: See the biggest contributors/drivers at a glance.
  * *Color*: Higher CTR = more prominent color.

<img width="1439" height="640" alt="newplot-3" src="https://github.com/user-attachments/assets/3cff102d-dc52-4f6b-a27e-bd3ed638d3b7" />

* **`daily_model_roc_auc_place`** Daily model ROC AUC By Placement

  * *Shows*: Model ROC AUC (quality of predictions) by day, broken down by channel/placement/source.
  * *Use*: Track model performance and stability over time.

<img width="1439" height="640" alt="newplot-4" src="https://github.com/user-attachments/assets/bb0a3171-8adb-42f7-a6f9-89e55bbbf493" />

<img width="1439" height="800" alt="newplot-5" src="https://github.com/user-attachments/assets/3999f8d2-f01d-4d67-8f71-d1dfc03f301b" />

<img width="1439" height="800" alt="newplot-6" src="https://github.com/user-attachments/assets/cfb34284-bdef-487e-80a9-54ba594c498e" />


* **`experiment_z_score`** Experiment Significance Z Test

  * *Shows*: Z-score (significance) for experiments.
  * *Use*: Quickly see if an experimental change is statistically significant.

<img width="1439" height="600" alt="newplot-7" src="https://github.com/user-attachments/assets/9b36e031-3e99-4d85-a019-88b30baaee77" />

* **`clv_frequency_hist`** Recency-Frequency-Money (RFM) analysis

  * *Shows*: Histogram of customer frequency by control group.
  * *Use*: Analyze distribution of engagement or value segments.

<img width="1439" height="640" alt="newplot-8" src="https://github.com/user-attachments/assets/edb5a6db-076d-47b7-a93e-ac9aa91913c9" />

* **`describe_dataset_propensity`** Univariate analysis of various IH properties

  * *Shows*: Visualizes how the propensity scores (i.e., the model’s estimate of likelihood to act/convert) and other if properties changes over time or across business segments (by Day, Channel, Placement, Issue, Group, etc.).
  * *Use*:  Spotting trends, seasonal patterns, or outliers in model scores across business slices.

<img width="1257" height="749" alt="image" src="https://github.com/user-attachments/assets/dc33b190-48c2-476f-9366-2f97f0539616" />

* **`reports.describe_dataset_boxplot`**  Quartiles of IH data

  * *Shows*:  Distribution of propensity scores using quartiles (median, interquartile range, and outliers) across different groups or over time.
  * *Use*:  
    * Detecting skewed, bimodal, or unexpected distributions in scores.
    * Comparing variation and outliers across groups or time.

<img width="1252" height="723" alt="image" src="https://github.com/user-attachments/assets/e331bfec-27d8-474c-b5da-a726f39c2c50" />

* **`reports.describe_outcome_funnel`** Action Outcome Funnel

  * *Shows*: Step-by-step drop-off from Impressions → Clicked → Conversion for each Channel/PlacementType.
  * *Use*: 
    * Quickly identifying at which stage most users drop off.
    * Comparing funnel performance across channels or placements.

<img width="1439" height="640" alt="newplot-9" src="https://github.com/user-attachments/assets/2853077d-2f19-4d99-a9fc-524640fa0eb9" />

---

## **Quick Tips**

* **Choose your report** by what you want to answer (CTR, Conversion, ML, CLV, etc).
* **Adjust parameters** (date range, channels, issues, etc) to focus your analysis.
* **Look at colors, facets, and axes** to spot differences or trends.
* **Gauges/References** help you see if results are “good” or “bad” versus expectations.
* **Use treemaps/funnels for summary** and line/heatmap/scatter for trends or details.
