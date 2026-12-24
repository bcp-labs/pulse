# Pulse

An account health tool for CSMs with large books of business. It ranks accounts by risk, explains each score and drafts the next action for a person to approve.

**Status:** design stage. There's no code yet.

**Core idea:** volume is different from risk.

## Read more

- [Product principles](docs/PRODUCT.md)
- [Design decisions](docs/DESIGN.md)
- [Security](docs/SECURITY.md)

## Where a human stays in charge

A person approves every customer message, every change to what counts as critical or how it's weighted and every new data connection.

## Security

Invented data only. Pulse never stores patient data, and no keys or webhook URLs belong in this repo. Details are in [docs/SECURITY.md](docs/SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
