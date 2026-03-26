# Configuration Reference

## Core options

| Option | Type | Default | Description |
|---|---|---|---|
| `type` | string | required | Must be `custom:energy-horizon-card` |
| `entity` | string | required | Entity with long-term statistics |
| `comparison_mode` | string | required | `year_over_year` or `month_over_year` |
| `aggregation` | string | `day` | `day`, `week`, `month` |
| `period_offset` | number | `-1` | Reference period shift |

## Display options

| Option | Type | Default | Description |
|---|---|---|---|
| `title` | string | entity name | Custom title |
| `show_title` | boolean | `true` | Show title |
| `icon` | string | entity icon | Custom icon |
| `show_icon` | boolean | `true` | Show icon |
| `show_legend` | boolean | `false` | Show ECharts legend |

## Forecast options

| Option | Type | Default | Description |
|---|---|---|---|
| `show_forecast` | boolean | `false` | Show forecast chart line when forecast is available |

## Units and formatting

| Option | Type | Default | Description |
|---|---|---|---|
| `precision` | number | `2` | Decimal places |
| `force_prefix` | string | `auto` | `auto`, `none`, `k`, `M`, `G`, `m`, `u` |
| `language` | string | from HA | UI language override |
| `number_format` | string | from HA | `comma`, `decimal`, `language`, `system` |
