# Usage Guide for example-py

`example-py` provides a small set of arithmetic helpers from
`example_py` and a minimal HTTP server example.

## Arithmetic helpers

```python
from example_py import add, divide, multiply, subtract

assert add(1, 2) == 3
assert subtract(5, 3) == 2
assert multiply(2, 4) == 8
assert divide(10, 2) == 5.0
```

`divide` raises `ValueError` when the divisor is zero.

## HTTP server example

Run the example server:

```bash
uv run python src/example_py/app.py
```

The server listens on `127.0.0.1:8000` by default and returns a JSON status
payload (`{"status": "ok"}`). Set the `HOST` environment variable to `0.0.0.0`
to listen on all interfaces, or call `run_server(host=..., port=...)` from
`example_py.app`.
