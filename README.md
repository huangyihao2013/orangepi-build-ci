# Orange Pi Build CI

**This repo is for personal testing/CI purposes only.**

This repository contains a GitHub Actions workflow to build Orange Pi OS images.  
The build system is from [orangepi-xunlong/orangepi-build](https://github.com/orangepi-xunlong/orangepi-build).

Built images and debs are provided as-is, with no warranty of any kind.  
Use at your own risk.

## How to trigger a build

1. Go to the **Actions** tab
2. Select **Build Orange Pi 3B Image**
3. Click **Run workflow** → configure options → **Run workflow**
4. Wait ~1.5–3 hours for the build to finish
5. Download the image from the artifact link

## Targets

| Board | Kernel | Desktop | Notes |
|-------|--------|---------|-------|
| Orange Pi 3B | 5.10 (legacy) | GNOME (Wayland) | Panfrost GPU enabled |

## License

See [orangepi-build](https://github.com/orangepi-xunlong/orangepi-build) for original licensing.
