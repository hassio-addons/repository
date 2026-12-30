Enjoying Studio Code Server? A ⭐ on [GitHub](https://github.com/hassio-addons/app-vscode) helps others find it. [Sponsoring Frenck](https://github.com/sponsors/frenck) keeps the apps going. And his free bi-weekly [newsletter](https://frenck.dev/newsletter/) tells you what he is working on.

**Studio Code Server now comes with [Spook](https://spook.boo).** 👻

It replaces the Home Assistant Config Helper, and knows your own entities, areas, actions and icons while you type.

**⚠️ Read this before you update**

- **Install Spook in Home Assistant too**, version 6.2.1 or newer. That is where the suggestions about your home come from. Without it, Studio still opens and edits your files, but does not know your entities.
- These extensions are no longer included: Home Assistant Config Helper, Material Design Icons Intellisense, Error Lens and Log File Highlighter. Miss one? Install it yourself, and it stays.
- Changed your settings in Studio? They stay as they are. Files that used the language of Config Helper now use the one of Spook.
- Every folder you open in Studio is now trusted. Only open folders with content you trust.

**Also better**

- Pages of extensions work over plain HTTP. They used to stay empty.
- Copilot reaches your home by itself, also over plain HTTP. MCP servers of your own from `mcp.json` work there now too.
- Closed browser tabs free up their memory after 10 minutes, instead of 3 hours. Was your computer asleep? You may have to reload the window.

../Frenck

<p>
  <a href="https://www.linkedin.com/in/frenck/"><img src="https://github.com/frenck/frenck/raw/main/images/linkedin.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://youtube.com/@frenck"><img src="https://github.com/frenck/frenck/raw/main/images/youtube.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://bsky.app/profile/frenck.social"><img src="https://github.com/frenck/frenck/raw/main/images/bluesky.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://fosstodon.org/@frenck"><img src="https://github.com/frenck/frenck/raw/main/images/mastodon.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://www.instagram.com/frenck/"><img src="https://github.com/frenck/frenck/raw/main/images/instagram.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://www.threads.net/@frenck"><img src="https://github.com/frenck/frenck/raw/main/images/threads.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://www.facebook.com/frenck.dev/"><img src="https://github.com/frenck/frenck/raw/main/images/facebook.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://x.com/frenck"><img src="https://github.com/frenck/frenck/raw/main/images/x.svg" width="18" height="18"></a>
  &nbsp;&nbsp;
  <a href="https://www.tiktok.com/@frenck.nl"><img src="https://github.com/frenck/frenck/raw/main/images/tiktok.svg" width="18" height="18"></a>
</p>

Blogging my personal ramblings at <a href="https://frenck.dev">frenck.dev</a>
Or subscribe to my bi-weekly newsletter: https://frenck.dev/newsletter

## What’s changed

## 🚨 Breaking changes

* Build in Spook, and remove what it replaces (#1187) @frenck

## ✨ New features

* Build in Spook, and remove what it replaces (#1187) @frenck

## 🐛 Bug fixes

* Show the pages of extensions over plain HTTP (#1191) @frenck
* Give the changed files of code-server a new address (#1192) @frenck
* Trust the workspace, and clean up closed sessions sooner (#1194) @frenck
* Give chats their MCP servers and skills over plain HTTP (#1198) @frenck

## 🚀 Enhancements

* 🔒 Explicitly request NET_RAW capability (#1161) @agners

## ⬆️ Dependency updates

* ⬆️ Update cdr/code-server to v4.140.0 (#1154) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.9.1 (#1153) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update cdr/code-server to v4.141.0 (#1155) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update redhat-developer/vscode-yaml to v1.25.0 (#1156) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update redhat-developer/vscode-yaml to v2 (#1158) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update home-assistant/cli to v5.6.0 (#1159) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.10.0 (#1162) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update hassio-addons/workflows action to v5 (#1164) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.1 (#1163) [@renovate[bot]](https://github.com/apps/renovate), @frenck
* ⬆️ Update emilast/vscode-logfile-highlighter to v3.7.0 (#1160) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update cdr/code-server to v4.143.1 (#1165) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.10.1 (#1167) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update cdr/code-server to v4.144.0 (#1168) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.10.2 (#1169) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update emilast/vscode-logfile-highlighter to v3.8.0 (#1166) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update cdr/code-server to v4.145.0 (#1171) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.2 (#1170) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update cdr/code-server to v4.145.2 (#1172) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update home-assistant/cli to v5.7.0 (#1174) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update emilast/vscode-logfile-highlighter to v3.9.0 (#1175) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update home-assistant/cli to v6 (#1176) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.11.0 (#1177) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update cdr/code-server to v4.146.0 (#1179) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update locales to v2.41-12+deb13u5 (#1180) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update openssl to v3.5.9-1~deb13u1 (#1182) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update zsh to v5.9-8+b25 (#1183) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update mariadb-client to v1:11.8.9+ds-0+deb13u1 (#1181) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.11.1 (#1184) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0 (#1185) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update home-assistant/cli to v6.2.0 (#1190) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.12.2 (#1189) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update cdr/code-server to v4.151.0 (#1188) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️: migrate Renovate config (#1193) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update esphome to v2026.12.3 (#1195) [@renovate[bot]](https://github.com/apps/renovate)
* ⬆️ Update mariadb-client to v1:11.8.10+ds-0+deb13u1 (#1196) @frenck
* ⬆️ Update frenck/spook to v6.2.1 (#1197) @frenck

