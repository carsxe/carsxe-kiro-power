---
name: market-value
description: Get estimated market value by VIN with the CarsXE MCP tool get_market_value. Use for retail, trade-in, or fair-price questions. Optional state, mileage, and condition (excellent, clean, average, rough) refine the estimate.
---

# Market value

Use the CarsXE MCP tool `get_market_value`. Sign-in is handled by the power (OAuth), so never ask for or embed an API key.

## Tool

- **Name:** `get_market_value`
- **Required:** `vin`, the 17-character Vehicle Identification Number
- **Optional:** `state`, a US state abbreviation
- **Optional:** `mileage`, the current mileage (number)
- **Optional:** `condition`, one of `excellent`, `clean`, `average`, `rough`

## When to use

- Retail, trade-in, or fair purchase price for a VIN
- Value adjusted by mileage, condition, or state

## Notes

- VIN must be exactly 17 characters.
- Pass optional filters only when the user provides them.
