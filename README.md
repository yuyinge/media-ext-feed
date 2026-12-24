# Media Extension Feed

Static catalog (`schema_version = 1`) and prebuilt release archives for third-party media extensions (`linux-amd64` / `linux-arm64`).

## Feed URL

- Catalog: `https://raw.githubusercontent.com/yuyinge/media-ext-feed/main/catalog.json`
- Checksums: `https://raw.githubusercontent.com/yuyinge/media-ext-feed/main/SHA256SUMS`

## Verification

Verify any downloaded archive against `SHA256SUMS` before installation:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

## Notice

This repository only distributes third-party extension manifests and archives independently. Users are solely responsible for ensuring their usage complies with applicable laws, regulations, and third-party terms of service.
