---
name: vehicle-specs
description: Get vehicle specifications by VIN with the CarsXE MCP tool get_vehicle_specs. Use when the user asks for specs, trim, engine, dimensions, colors, or equipment for a 17-character VIN, or has a license plate and wants to know what vehicle it is.
---

# Vehicle specs

Use the CarsXE MCP tool `get_vehicle_specs`. Sign-in is handled by the power (OAuth), so never ask for or embed an API key.

## Tool

- **Name:** `get_vehicle_specs`
- **Required:** `vin`, the 17-character Vehicle Identification Number

## When to use

- Full specs for a VIN (year, make, model, engine, dimensions, colors, equipment)
- Trim-level or engine questions when a VIN is available

## Steps

1. Check that the VIN is exactly 17 characters. If it isn't, ask the user to correct it.
2. If the user only has a license plate, call `decode_license_plate` with `plate` and the 2-letter `state` (and `country` if not US), then use the VIN it returns.
3. If the VIN is in a photo, call `extract_vin_from_image` with `imageUrl` first.
4. Call `get_vehicle_specs` with the VIN and summarize the fields the user asked about.

## Notes

- For a VIN from outside North America, `decode_international_vin` may return more detail.
