## What’s changed

## ✨ New features

- Create IPv4->IPv6 MagicDNS proxy for IPv6-only tailnets @lmagyar ([#822](https://github.com/hassio-addons/app-tailscale/pull/822))

## 🐛 Bug fixes

- Allow DNS query forwarding toward exit nodes @lmagyar ([#811](https://github.com/hassio-addons/app-tailscale/pull/811))
- Handle IPv6-only tailnets @lmagyar ([#801](https://github.com/hassio-addons/app-tailscale/pull/801))
- Allow remote backend targets for Tailscale Services @arduoi ([#796](https://github.com/hassio-addons/app-tailscale/pull/796))
- Recalculate subnet protection on the reapply nm-dispatcher action also @lmagyar ([#818](https://github.com/hassio-addons/app-tailscale/pull/818))
- Reconfigure forwarding to host when host IP changes @lmagyar ([#820](https://github.com/hassio-addons/app-tailscale/pull/820))
- Log only warning for missing xt-owner filter in case of ingress proxy @lmagyar ([#824](https://github.com/hassio-addons/app-tailscale/pull/824))

## 🚀 Enhancements

- Properly handle s6 service readiness notifications @lmagyar ([#813](https://github.com/hassio-addons/app-tailscale/pull/813))
- Make warning, error and fatal logging consistent @lmagyar ([#819](https://github.com/hassio-addons/app-tailscale/pull/819))
- Display error banner after non-fatal startup errors @lmagyar ([#825](https://github.com/hassio-addons/app-tailscale/pull/825))

## ⬆️ Dependency updates

- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 @[renovate[bot]](https://github.com/apps/renovate) ([#816](https://github.com/hassio-addons/app-tailscale/pull/816))
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 @[renovate[bot]](https://github.com/apps/renovate) ([#817](https://github.com/hassio-addons/app-tailscale/pull/817))
- ⬆️ Update tailscale/tailscale to v1.106.5 @[renovate[bot]](https://github.com/apps/renovate) ([#823](https://github.com/hassio-addons/app-tailscale/pull/823))
