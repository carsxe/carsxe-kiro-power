# CarsXE power for Kiro

Vehicle data in [Kiro](https://kiro.dev) from [CarsXE](https://api.carsxe.com). You can decode VINs and license plates, check recalls, estimate market value, and pull vehicle history, images, and OBD code explanations. It connects to the hosted CarsXE MCP server at `https://mcp.carsxe.com/mcp`.

## Install

1. In Kiro, open the **Powers** panel and click **Add Custom Power**.
2. Choose **Import power from GitHub**. In newer Kiro versions this option is called **Import power from a repository URL**.
3. Enter `https://github.com/carsxe/carsxe-kiro-power` and click **Install**.

## Sign in

The first CarsXE tool call opens a CarsXE sign-in page in your browser (OAuth). Approve access with your CarsXE account. You don't need to paste an API key, and this repository holds no keys. If you don't have an account, create one at https://api.carsxe.com. Lookups count against your account's plan.

## What's inside

| Path | Purpose |
| --- | --- |
| `plugin.json` | Power manifest ([Agent Plugins](https://agent-plugins.org) format) |
| `mcp.json` | The hosted CarsXE MCP server (`streamable-http`, OAuth) |
| `dev.kiro/INSTRUCTIONS.md` | Overview Kiro loads with the power |
| `skills/vehicle-specs` | Specs by VIN, including the plate-to-VIN and photo-to-VIN paths |
| `skills/vehicle-recalls` | Safety recalls by VIN, or by year, make, and model |
| `skills/market-value` | Market value by VIN, with optional state, mileage, and condition |

## Example prompts

- "Decode VIN WBAFR7C57CC811956."
- "Does 1C4JJXR64PW696340 have any open recalls?"
- "What's the trade-in value of WBAFR7C57CC811956 with 60,000 miles in CA, clean condition?"
- "What car is California plate 7XER187?"

## Links

- Docs: https://docs.carsxe.com
- MCP server source: https://github.com/carsxe/carsxe-mcp-server

## Privacy

CarsXE's privacy policy, including how the hosted MCP server and API handle tool requests: https://carsxe.com/privacy-policy

## Support

Questions or problems: info@carsxe.com, or open an issue at https://github.com/carsxe/carsxe-kiro-power/issues. You can also reach the team at https://carsxe.com/contact.

## License

MIT. See [LICENSE](LICENSE).
