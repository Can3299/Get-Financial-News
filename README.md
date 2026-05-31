# Get Financial News

A Rust CLI tool that scrapes economic calendar events from [ForexFactory](https://www.forexfactory.com/calendar).

## Usage

```
cargo run -- -ND <news-date> [options]
```

### Required Arguments

| Argument | Description |
|----------|-------------|
| `-ND`, `--news-date` | Date to fetch: `Yesterday`, `Today`, or `Tomorrow` |

### Optional Arguments

| Argument | Description |
|----------|-------------|
| `-NT`, `--news-type` | Filter by type: `Past`, `Future`, `All` (default: `All`) |
| `--min-news-impact` | Minimum impact level: `NonEconomic`, `LowImpact`, `MediumImpact`, `HighImpact` (default: `NonEconomic`) |
| `--output-format` | Output format: `Normal`, `CSV`, `JsNormal`, `JsPretty` (default: `Normal`) |
| `-h`, `--help` | Show help message |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `LOG_LEVEL` | Set logging level: `OFF`, `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` (default: `INFO`) |

### Examples

```bash
# Fetch today's events
cargo run -- -ND Today

# Fetch yesterday's high-impact events as CSV
cargo run -- -ND Yesterday --min-news-impact HighImpact --output-format CSV

# Fetch tomorrow's events as pretty JSON
cargo run -- -ND Tomorrow --output-format JsPretty
```

## Output

Each calendar event includes: time, currency, impact level, event title, actual value, forecast value, and previous value.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
