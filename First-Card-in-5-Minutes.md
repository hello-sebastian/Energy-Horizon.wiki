# First Card in 5 Minutes

## Step 1 - Add card YAML

```yaml
type: custom:energy-horizon-card
entity: sensor.your_energy_statistic
comparison_mode: year_over_year
aggregation: day
```

## Step 2 - Save and verify

You should see:

- Current and reference series on chart
- Numeric summary with non-zero values
- Correct unit (for example `kWh`)

## Step 3 - Optional forecast line

```yaml
show_forecast: true
```

If line is still missing, see [Troubleshooting Matrix](Troubleshooting-Matrix).
