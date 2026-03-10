# How to Use Config Studio

## Overview

Config Studio is a guided configuration authoring tool for Interaction History based reporting. It lets you start from a representative IH sample, define preprocessing logic, approve the field catalog, generate a draft configuration with AI, and then review metrics, reports, and chat settings before exporting the final TOML.

Config Studio is intended to replace the older one-shot config generator workflow with a safer, more reviewable process.

## Where To Find It

Open the application and navigate to the `Config Studio` page.

<img width="1455" height="709" alt="image" src="https://github.com/user-attachments/assets/b91f76a6-51cb-4870-b335-791b90679bff" />


## Recommended Workflow

Use the steps in order:

1. `Sample`
2. `Time Fields`
3. `Preprocess`
4. `Approve Fields`
5. `AI Draft`
6. `Metrics`
7. `Reports`
8. `Chat with Data`
9. `Save & Export`

The tool is designed so that each later step depends on the decisions made earlier.

## Sidebar Controls

### Max Sample Rows

If the uploaded IH sample contains more rows than this limit, Config Studio keeps a random sample of that size and uses it for profiling, preprocessing, field approval, and AI drafting.

This is useful for:

- speeding up schema profiling
- keeping preprocessing responsive
- avoiding AI prompts based on very large raw samples

### LLM Settings

The sidebar also contains optional AI settings:

- API key
- model
- reasoning effort
- verbosity

These are only required when you reach the `AI Draft` step.

## Step-by-Step Guide

## 1. Sample

Upload one representative IH sample file.

Supported file inputs for the studio:

- `parquet`
- `json`
- `zip`
- `gzip`

This step shows:

- detected file type and file pattern
- raw schema preview
- raw sample rows

Use a sample that is structurally representative of the production files you want to analyze.

## 2. Time Fields

Choose the source columns used as:

- `OutcomeTime`
- `DecisionTime`

These are then used to derive:

- `Day`
- `Month`
- `Year`
- `Quarter`
- `ResponseTime`

Those derived fields appear in later steps and can be used in metrics, reports, and AI suggestions.

## 3. Preprocess

This is the most important step. It defines what the working IH dataset will look like before metrics and reports are generated.

### Default Values

Use this table to:

- fill null values in existing columns
- create missing columns with literal defaults

Defaults are applied before filters.

### Calculated Fields

Use this table to define new columns from Polars expressions.

Examples:

```python
pl.when(pl.col("CustomerID").str.slice(0, 1) == "C").then(pl.lit("Customers known")).otherwise(pl.lit("Device/Anonymous"))
```

If the expression does not contain `.alias(...)`, Config Studio will automatically alias it to the field name from the `Name` column.

Calculated fields are written into:

```toml
[ih.extensions]
columns = """[...]"""
```

### IH Runtime Settings

These values are also authored in this step because they affect how the runtime reads Interaction History files:

- `file_type`
- `file_pattern`
- `ih_group_pattern`
- `hive_partitioning`
- `streaming`
- `background`

#### Notes

- `file_type`
  Runtime reader selection. In this app the supported values are `parquet` and `pega_ds_export`.
- `file_pattern`
  Glob pattern used to discover IH files.
- `ih_group_pattern`
  Regex used to derive IH file groups from file names.
- `hive_partitioning`
  For parquet scans, infer statistics and schema from hive-partitioned paths and use them to prune reads.
- `streaming`
  Prefer Polars streaming engine during collection instead of the default `auto` engine.
- `background`
  Run collection in the background and return a handle that can later fetch or cancel the result. Polars marks background mode as unstable.

### IH Filter

Define a dataset-level filter using either:

- simple rule rows
- raw Polars expression

The filter is written into:

```toml
[ih.extensions]
filter = """..."""
```

### Runtime Order

Config Studio follows the same broad preprocessing order as the runtime pipeline:

1. apply default values
2. apply IH filter
3. derive time fields
4. add calculated fields

### Empty Result Warning

If preprocessing produces zero rows, Config Studio blocks later steps and asks you to return here and relax the filter or adjust preprocessing rules.

## 4. Approve Fields

This step defines the field catalog that AI is allowed to use.

### Required IH Fields

Fields required by the application are locked in automatically and cannot be removed.

### Optional Fields

All other available fields can be included or excluded from the approved catalog.

Only approved fields are used later for:

- metric `group_by`
- metric `global_filters`
- metric field references
- AI-generated reports and mappings

Use this step to intentionally narrow the configuration surface before AI suggestions are generated.

## 5. AI Draft

At this step the tool combines:

- the approved field catalog
- the current IH preprocessing configuration
- the config template

and asks the LLM to generate:

- `[metrics]`
- `[reports]`
- `[variants]`

The page also shows:

- `IH Config Preview`
- `Approved Schema Preview`
- the full AI prompt in a popover

If AI generation succeeds, the result becomes a mutable draft configuration used in the following review steps.

## 6. Metrics

This step is a review and correction step for AI-generated metrics.

### What You Can Edit

- `metrics.global_filters`
- each metric `group_by`
- response settings like `positive_model_response` and `negative_model_response`
- descriptive columns
- metric-specific field mappings
- metric filters

### Important Constraints

Only approved fields can be used for:

- `global_filters`
- `group_by`
- field reference settings such as `experiment_name`, `customer_id_col`, `purchase_date_col`, and similar fields

Metric filter expressions are allowed as raw Polars expressions, but Config Studio checks `pl.col("...")` references and blocks unapproved fields.

## 7. Reports

This step reuses the visual report builder.

Use it to:

- delete weak AI-generated reports
- refine field mappings
- switch supported reports between visual and raw modes
- create additional reports manually

The builder remains backward compatible with the current TOML report structure.

## 8. Chat with Data

Use this step to review and adjust:

- `ux.chat_with_data`
- `[chat_with_data]`
- `[chat_with_data.metric_descriptions]`

This is the final place to align the assistant prompt and metric descriptions with the generated metrics and reports.

## 9. Save & Export

This step shows the final combined TOML and enables:

- download of the generated config
- activation of the draft config in the current app session

Config Studio does not expose apply/download earlier in the flow. The goal is to make sure preprocessing, metrics, reports, and chat settings have all been reviewed first.

## Practical Tips

- Start with a sample that has realistic values, not only schema-complete records.
- Keep preprocessing simple first, then add calculated fields incrementally.
- Use `Approve Fields` aggressively to remove noisy technical columns before AI generation.
- Review `Metrics` before `Reports`; most report issues come from weak metric definitions, not from the report builder itself.
- If AI produces too many reports, delete them in `Reports` and keep only the ones that match the intended business, technical, or operational use cases.

## Limitations

- Config Studio currently starts from IH samples only.
- AI output is constrained, but still requires review.
- Runtime preview of actual charts is not part of the current flow.
- `background` behavior follows current Polars semantics and should be treated carefully.

## Troubleshooting

### Preprocessing returns zero rows

Go back to `3. Preprocess` and check:

- overly strict IH filter
- incorrect default values
- calculated fields that depend on missing columns

### Required fields cannot be removed in Approve Fields

This is expected. Required IH fields are locked because later metrics and reports depend on them.

### A metric filter is rejected in Metrics

Check the `pl.col("...")` references in the filter expression. Every referenced field must be part of the approved field catalog.

### AI Draft is not available

Make sure:

- preprocessing does not fail
- preprocessing does not return zero rows
- an API key is configured in the sidebar

## Result

The final output is a standard TOML configuration file that remains manually editable and compatible with the rest of the application.
