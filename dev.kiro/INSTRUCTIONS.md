# CarsXE

CarsXE gives the agent vehicle data through the hosted CarsXE MCP server (`https://mcp.carsxe.com/mcp`).

## What it covers

- VIN decoding: specs, trim, engine, and equipment (`get_vehicle_specs`); international VINs (`decode_international_vin`)
- License plates: plate to VIN (`decode_license_plate`) and reading a plate from a photo (`read_license_plate_from_image`)
- Recalls by VIN (`get_vehicle_recalls`) or by year, make, and model (`get_recalls_by_ymm`)
- Market value (`get_market_value`), vehicle history (`get_vehicle_history`), lien and theft checks (`check_lien_and_theft`)
- Vehicle images (`get_vehicle_images`), OBD code explanations (`decode_obd_code`), and VIN extraction from a photo (`extract_vin_from_image`)

## Sign-in

The first tool call opens a CarsXE sign-in page in the browser (OAuth). Approve access with your CarsXE account. You don't need to paste an API key, and none is stored in this power. Create an account at https://api.carsxe.com if you don't have one. Lookups count against that account's plan.

## Where to start

- With a VIN, start with `get_vehicle_specs`, then add recalls, market value, or history as needed. See the `vehicle-specs`, `vehicle-recalls`, and `market-value` skills.
- With a plate, call `decode_license_plate` first, then pass the VIN it returns to the tools above.
- VINs must be exactly 17 characters. Ask the user to correct one that isn't.

Docs: https://docs.carsxe.com
