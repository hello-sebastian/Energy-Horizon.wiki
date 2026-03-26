# Units and Smart Prefix Scaling

Energy Horizon can automatically scale units for readability.

## Modes

- `auto` (default): choose best prefix from data range
- `none`: no scaling, raw values from HA
- forced prefix: `k`, `M`, `G`, `m`, `u`

## Notes

- Use `u` in YAML for micro prefix
- Non-scalable units like `%`, `degC`, `h`, `min`, `s` remain unchanged

## Example

```yaml
force_prefix: auto
precision: 2
```
