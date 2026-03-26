# Troubleshooting Matrix

| Symptom | Likely cause | Check |
|---|---|---|
| `Custom element doesn't exist` | Resource not loaded | Resource URL and browser console |
| Empty chart | Entity has no statistics | Developer Tools -> Statistics |
| No forecast line | `show_forecast` disabled or not enough data | Set `show_forecast: true` and verify data coverage |
| Wrong units | Mixed unit history | Entity unit consistency |
| Values too large/small | Auto scaling not desired | Use `force_prefix: none` |

## Debug mode

```yaml
debug: true
```

Then inspect browser console logs.
