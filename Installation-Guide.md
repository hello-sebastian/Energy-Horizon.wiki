# Installation Guide

## Requirements

- Home Assistant `2024.6+`
- Long-term statistics available for your target entity
- Energy Horizon Card installed via HACS or manually

## HACS (recommended)

1. Open **HACS -> Frontend**
2. Click **Add repository**
3. Add `https://github.com/hello-sebastian/Energy-Horizon`
4. Install **Energy Horizon Card**
5. Restart Home Assistant

## Manual installation

1. Download `energy-horizon-card.js` from latest release
2. Copy file to `config/www/`
3. Add resource in HA:

```yaml
url: /local/energy-horizon-card.js
type: module
```

If you installed through HACS, resource URL is usually:

```yaml
url: /hacsfiles/energy-horizon-card/energy-horizon-card.js
type: module
```
