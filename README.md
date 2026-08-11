# native-sandbox-core

`native-sandbox-core` owns product-neutral planning and fail-closed Linux isolation for untrusted native workers.

The core validates explicit profiles and classifies observations. A thin Linux shell owns namespaces, capability-relative files, seccomp, resource controls, process trees, and cleanup.

## Status

This repository is incubating. It currently owns a Cairn extraction package and no implementation.

The first supported profile denies network access and unsupported host controls.

## License

MIT. See `LICENSE`.

## References

- [Mantle](https://github.com/OnixResearch/mantle) — build sandbox and recovery source.
- [bounded-exec](https://github.com/OnixResearch/bounded-exec) — bounded process control dependency.
- [cap-root](https://github.com/OnixResearch/cap-root) — lexical capability-path admission dependency.
