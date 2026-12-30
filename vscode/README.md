# Home Assistant Community App: Studio Code Server

[![Release][release-shield]][release] ![Project Stage][project-stage-shield] ![Project Maintenance][maintenance-shield]

[![Sponsor Frenck via GitHub Sponsors][github-sponsors-shield]][github-sponsors]

[![Support Frenck on Patreon][patreon-shield]][patreon]

Visual Studio Code, accessible through the browser.

## About

This app runs Visual Studio Code, allowing you to edit your Home Assistant
configuration straight from the web browser and can be embedded straight
into the Home Assistant frontend UI.

Visual Studio Code runs as a remote server using `code-server`, and is a
fully fledged VSCode experience.

The app has the [Spook][spook] and YAML extensions pre-installed and
pre-configured right out of the box. With the Spook integration installed in
Home Assistant, auto-completion knows your own entities, areas, actions and
icons.

![Studio Code Server in the Home Assistant Frontend][screenshot]

[github-sponsors-shield]: https://frenck.dev/wp-content/uploads/2019/12/github_sponsor.png
[github-sponsors]: https://github.com/sponsors/frenck
[maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg
[patreon-shield]: https://frenck.dev/wp-content/uploads/2019/12/patreon.png
[patreon]: https://www.patreon.com/frenck
[project-stage-shield]: https://img.shields.io/badge/project%20stage-production%20ready-brightgreen.svg
[release-shield]: https://img.shields.io/badge/version-v8.0.0-blue.svg
[release]: https://github.com/hassio-addons/app-vscode/tree/v8.0.0
[screenshot]: https://github.com/hassio-addons/app-vscode/raw/main/images/screenshot.png
[spook]: https://spook.boo