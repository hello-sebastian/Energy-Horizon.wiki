# Theming and Card-Mod Customization

The card uses Home Assistant theme variables by default.

## Common variables

- `--primary-color`
- `--accent-color`
- `--secondary-text-color`
- `--divider-color`

## Card-Mod example

```yaml
type: custom:energy-horizon-card
entity: sensor.energy_consumption_total
comparison_mode: year_over_year
card_mod:
  style: |
    .ehc-chart {
      height: 260px;
    }
```

## Exposed CSS classes

- `.ehc-card`
- `.ehc-content`
- `.ehc-header`
- `.ehc-stats`
- `.ehc-forecast`
- `.ehc-chart`
