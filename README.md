# cofiswarm-mode-sdk

Shared mode plugin contract (C++ reference + Go HTTP helpers).

- C++: `include/cofiswarm/mode.h`, `src/registry.cpp` (coordinator legacy)
- Go: `pkg/mode` — config YAML, envelope, HTTP server scaffold for mode repos

## Go usage

```go
// mode-flat resolves this through its internal/xdgpath: $XDG_CONFIG_HOME/cofiswarm/mode-flat/
cfg := filepath.Join(os.Getenv("XDG_CONFIG_HOME"), "cofiswarm", "mode-flat", "mode-flat.yaml")
srv, _ := mode.NewServer("mode-flat", cfg)
http.ListenAndServe(srv.Addr(), srv.Handler())
```

Config must include `dispatch_url` and `slot_manager_url`.
