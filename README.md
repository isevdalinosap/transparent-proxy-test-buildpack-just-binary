# Transparent Proxy Test Buildpack - Just Binary

This is a Cloud Foundry buildpack that compiles the transparent proxy binary but does **NOT** start it automatically in the background. This is a variant of the `transparent-proxy-test-buildpack` that only handles compilation.

## Key Differences from transparent-proxy-test-buildpack

- **Compiles the binary only** - does not start the transparent proxy automatically
- **No background process** - the binary is available but not running
- **Manual control** - you can start the binary manually if needed

## How It Works

This buildpack:
1. Downloads and installs Go (if not cached)
2. Compiles the transparent proxy source code into a binary
3. Places the binary in the application directory or DEPS_DIR
4. Makes the binary available in PATH
5. **Does NOT** create any startup scripts or background processes

## Usage

### As a Supply Buildpack (Multi-Buildpack)

Add this buildpack to your `manifest.yml` before your main application buildpack:

```yaml
---
applications:
- name: my-app-with-proxy-binary
  memory: 512M
  buildpacks:
    - https://github.com/isevdalinosap/transparent-proxy-test-buildpack-just-binary.git
    - nodejs_buildpack  # or your main buildpack
  env:
    TRANSPARENT_PROXY_PORT: 8081
```

### As a Final Buildpack

You can also use it as the only buildpack if you just want to compile the binary:

```yaml
---
applications:
- name: transparent-proxy-binary
  memory: 256M
  buildpacks:
    - https://github.com/isevdalinosap/transparent-proxy-test-buildpack-just-binary.git
```

## Binary Location

- **When used as supply buildpack**: `$DEPS_DIR/<index>/bin/transparent-proxy-bin`
- **When used as final buildpack**: `transparent-proxy-bin` (in app root)

The binary is automatically added to PATH, so you can run it with:
```bash
transparent-proxy-bin
```

## Starting the Binary Manually

If you want to start the transparent proxy, you can do so manually in your application code or startup script:

```bash
# Start in foreground
./transparent-proxy-bin

# Start in background
./transparent-proxy-bin &
```

## Buildpack Structure

```
transparent-proxy-test-buildpack-just-binary/
├── bin/
│   ├── detect      # Always succeeds
│   ├── compile     # Compiles binary (final buildpack mode)
│   ├── supply      # Compiles binary (supply buildpack mode)
│   ├── finalize    # Post-processing
│   └── release     # No default process types
├── transparent-proxy/
│   ├── main.go     # Simple HTTP server on port 8081
│   └── go.mod      # Go module definition
├── manifest.yml    # Example manifest
├── .gitignore
└── README.md
```

## Development

The transparent proxy source code is included in the `transparent-proxy/` directory. It's a simple HTTP server that responds with "Im the transparent proxy!" on port 8081.

To modify the proxy behavior, edit `transparent-proxy/main.go`.

## Comparison with transparent-proxy-test-buildpack

| Feature | transparent-proxy-test-buildpack | transparent-proxy-test-buildpack-just-binary |
|---------|----------------------------------|---------------------------------------------|
| Compiles binary | ✅ Yes | ✅ Yes |
| Starts automatically | ✅ Yes (via .profile.d) | ❌ No |
| Background process | ✅ Yes | ❌ No |
| Manual control | ❌ No | ✅ Yes |
| Use case | Automatic sidecar proxy | Binary compilation only |

## License

This is a test buildpack for development and testing purposes.
