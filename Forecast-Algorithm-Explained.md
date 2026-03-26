# Forecast Algorithm Explained

This page describes advanced forecast internals used by Energy Horizon.

## High-level idea

The model compares current-period progress to the same elapsed portion of a reference period, then estimates remainder.

## Enablement conditions

Forecast is available only when:

- period length is valid,
- at least 3 completed buckets exist,
- at least 5% of period elapsed,
- aligned reference slice exists and has valid sum.

## Confidence levels

Confidence is derived from elapsed fraction and may be capped to low for anomalous year-over-year trend ratios.

## Source specs

- `specs/001-compute-forecast/`
