# Private local build

This fork is configured for the local llama-swap route at
`http://127.0.0.1:8080/v1`, using the exact model id `dsv4-flash`.

## Privacy posture

- Product telemetry remains disabled. The upstream `telemetry` setting has no
  analytics exporter, but the generated configuration pins it to `false`.
- Startup release checks default to off.
- Startup loads a local Models.dev cache but never refreshes it automatically.
  `/model refresh` remains the explicit network action.
- Automatic provider-catalog probes are removed.
- The GitHub Gist session-sharing command is removed.
- Codewhale-hosted remote control is unavailable and fails closed before a
  relay worker can start.

This is a no-*unsolicited*-egress posture, not an operating-system sandbox.
Deliberate model requests go to the configured provider. User- or model-invoked
web search, finance, GitHub, shell, MCP, hooks, and other configured tools can
still access the network. Use a network namespace or firewall when a strict
loopback-only guarantee is required.

## Local defaults

```toml
provider = "vllm"
telemetry = false

[providers.vllm]
base_url = "http://127.0.0.1:8080/v1"
model = "dsv4-flash"
auth_mode = "none"
context_window = 524288
reasoning_stream_style = "separate_field"

[update]
check_for_updates = false
```

The first-run template and built-in vLLM fallback use the same endpoint and
model. The model registry also contains the local aliases `dsv4` and
`dsv4-0731` without rewriting them to a hosted model id.
