# General Enterprises Python SDK

Official Python client library for General Enterprises Platform APIs (Simulation Environment).

## Installation

```bash
pip install ge-platform-sdk
```

## Quickstart

```python
from ge_sdk import Client

client = Client(api_key="ge_test_example_key")
status = client.health.check()
print(status)
```

## Features

- Typed REST & Webhook client helpers
- Configurable exponential backoff and retry policies
- HMAC-SHA256 webhook signature verification

## Contributing

Please open an issue or pull request against `main` for bug reports and feature requests.
