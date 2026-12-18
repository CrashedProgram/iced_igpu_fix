# iced_wgpu 0.14.0 transparency backport

This standalone copy of [iced_wgpu 0.14.0](https://crates.io/crates/iced_wgpu/0.14.0)
uses the published manifest so other Iced dependencies still come from crates.io.
The upstream source revision is [3997291](https://github.com/iced-rs/iced/tree/3997291f318a8bc06fa522f5579836fb3feb94df/wgpu).
The original MIT license is included.

The only renderer change is the surface format filter from
[iced-rs/iced#3523](https://github.com/iced-rs/iced/pull/3523). It avoids
two-bit alpha on transparent windows when a suitable format is available.

## Use in a workspace

Put this in the root Cargo.toml, replacing both placeholders with the Git URL
and full commit hash. Each independent workspace needs its own override.

```toml
[patch.crates-io]
iced_wgpu = { git = "https://github.com/OWNER/REPOSITORY.git", rev = "COMMIT_HASH" }
```

Check the resolved source with `cargo tree -i iced_wgpu` and commit the updated
workspace lockfile. Remove the override when a compatible release includes the fix.
