# Iced 0.14 window transparency fix

On some GPUs, transparent Iced windows can have visibly stepped shadows or
rounded edges. This repo backports the upstream
[surface format fix](https://github.com/iced-rs/iced/pull/3523) to
[`iced_wgpu` 0.14.0](https://crates.io/crates/iced_wgpu/0.14.0), so you can keep
using the rest of Iced from crates.io.

The issue comes from formats like `Rgb10a2Unorm`, which give the window just four
levels of opacity. The patch skips those formats when a suitable alternative is
available.

## Use it in your app

Add this to your workspace root’s `Cargo.toml`. If you already have a
`[patch.crates-io]` section, add the `iced_wgpu` line there.

```toml
[patch.crates-io]
iced_wgpu = { git = "https://github.com/CrashedProgram/iced_igpu_fix.git", rev = "db3f8c6b0d363ab7e58213444146ebd59a616749" }
```

Run `cargo tree -i iced_wgpu` and check that it shows this repo as the source for
`iced_wgpu`. If your app tracks `Cargo.lock`, commit the updated lockfile too.

Once you upgrade to an Iced release that includes the fix, you can drop the
override.
