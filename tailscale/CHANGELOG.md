## What’s changed

## 🐛 Bug fixes

- Specify HA OS 19.0 as requirement in owner filter related error messages @lmagyar ([#834](https://github.com/hassio-addons/app-tailscale/pull/834))
- Use awk for log filtering instead of sed @lmagyar ([#838](https://github.com/hassio-addons/app-tailscale/pull/838))
- Temporary workaround for missing owner filter for tailscaled on ingress DNS proxy's inward OUTPUT chain, until HA OS 19.0 is released @lmagyar ([#839](https://github.com/hassio-addons/app-tailscale/pull/839))

## 🚀 Enhancements

- Drop owner filter for tailscaled from ingress DNS proxy's outward OUTPUT chain @lmagyar ([#833](https://github.com/hassio-addons/app-tailscale/pull/833))
- Make sed and grep parameter usage consistent @lmagyar ([#835](https://github.com/hassio-addons/app-tailscale/pull/835))
- Make regexs consistent in config.yaml @lmagyar ([#836](https://github.com/hassio-addons/app-tailscale/pull/836))
- Drop superfluous arguments from awk commands @lmagyar ([#837](https://github.com/hassio-addons/app-tailscale/pull/837))
- Fix indentation in stage2_hook script @lmagyar ([#840](https://github.com/hassio-addons/app-tailscale/pull/840))
