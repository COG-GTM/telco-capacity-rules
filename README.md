# Telco capacity rules

`available_mbps = max(total - allocated - maintenance_buffer, 0)`.

`utilization_pct = (allocated + maintenance_buffer) * 100 / total`, 0 when `total <= 0`, rounded half-up to 2 decimals, and not capped.

`can_support = available >= requested`.

`vantage-telco` consumes these rules through a pip git dependency, while `meridian-telco` consumes the C++ rules through a header include. Run the Python suite with `pip install ./python pytest && pytest python/tests`; run the C++ suite with `make -C cpp test`.

## Consuming the rules

The Python package lives in `python/`, not at the repository root, so a pip git dependency needs `#subdirectory=python` (without it pip stops with "neither 'setup.py' nor 'pyproject.toml' found"):

```
pip install "telco-capacity-rules @ git+https://github.com/COG-GTM/telco-capacity-rules.git@main#subdirectory=python"
```

Pin `@main` to a commit SHA for reproducible installs. The package exposes `available_capacity`, `utilization_pct`, `can_support` and `vectors()` from `telco_capacity`.

The C++ rules are header-only: add `-I<path-to-telco-capacity-rules>/cpp/include` and `#include <telco_capacity/capacity.h>`; the functions are in the `telco_capacity` namespace.
