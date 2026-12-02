---
name: vehicle-recalls
description: Get safety recall information by VIN with the CarsXE MCP tool get_vehicle_recalls. Use when the user asks about open recalls, campaign status, risk, or remedy for a 17-character VIN.
---

# Vehicle recalls

Use the CarsXE MCP tool `get_vehicle_recalls`. Sign-in is handled by the power (OAuth), so never ask for or embed an API key.

## Tool

- **Name:** `get_vehicle_recalls`
- **Required:** `vin`, the 17-character Vehicle Identification Number

## When to use

- Open or historical safety recalls for a VIN
- Pre-purchase or service-shop recall checks

## Notes

- VIN must be exactly 17 characters.
- Without a VIN, use `get_recalls_by_ymm` with year, make, and model instead.
- Pair with `get_vehicle_history` or `get_vehicle_specs` when the user wants a fuller picture.
