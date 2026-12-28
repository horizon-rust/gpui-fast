# Horizon X11 patch

Source: [gpui-fast-linux 0.1.15](https://crates.io/crates/gpui-fast-linux/0.1.15),
crate SHA-256 `a92c93a4828b4d54f47bad288950da47f2fbaa51bd8b845ac5ef14d86c5f7c8e`.
The normalized manifest, licence, README and src directory are from that archive.

Only `src/linux/x11/window.rs` differs. On a screen without a compositing
manager, use the existing opaque visual instead of the transparent one.
Mesa 23.2.1 lavapipe on Ubuntu 22.04 otherwise presents an empty black
window even though Vulkan reports successful presentation (Horizon #30272).
Keep ARGB when the screen's compositing manager owns its selection.

Drop the launcher Cargo patch when upstream handles uncomposited
X11. Verify with a fresh launcher home under Xvfb at 800x600x24 without
networking. The setup screen must be visible both on first launch and after
IceWM starts and resizes the window to 796x570. With xcompmgr running
before launch the window should retain its 32-bit visual.
