> **Template.** Copy this file to a repo's `README.md` and replace the examples. Anything in `code` style below is an example path to swap for that repo's real file, so it is not a live link here. Delete this note after copying.
>
> **New repo setup:** after copying, create the org's standard issue labels in the new repo. Paste this block into a terminal with `OWNER/REPO` replaced:
>
>     gh label create "needs-human"        --repo OWNER/REPO --color CF222E --description "A human decision is needed"
>     gh label create "risk:low"           --repo OWNER/REPO --color 56A66B --description "Easy to undo, small"
>     gh label create "risk:medium"        --repo OWNER/REPO --color D18B00 --description "Normal feature work"
>     gh label create "risk:high"          --repo OWNER/REPO --color 8B1A1A --description "Auth, money, data, CI"
>     gh label create "no-chief"           --repo OWNER/REPO --color CCCCCC --description "Automation ignores this PR"
>     gh label create "no-summary"         --repo OWNER/REPO --color EDEDED --description "Skip the automatic PR summary"
>
> Labels that already exist just report "already exists" and stay unchanged.
>
> **CI re-runs:** `.github/workflows/ci-rerun.yml` re-runs a cancelled CI run once. Keep its `workflows:` list in step with the new repo's CI workflow names (default `Tests`, `Lint`).
>
> **New public app repo: protect release tags before the first release.** On GitHub Free, set this up in each new public app repository, not in the starter template.
>
> 1. In the new repo, open **Settings → Rules → Rulesets → New ruleset → New tag ruleset**. Name it `Release tags`.
> 2. Under **Target tags**, choose **Add a target → Include by pattern** and enter `v*`.
> 3. Under **Tag protections**, check **Restrict creations**. Uncheck **Restrict deletions** (on by default), leave **Restrict updates** off, and keep **Block force pushes** on.
> 4. Under **Bypass list → Add bypass**, add the **The Council** team and the **Admiral Worlock** GitHub App. Set both to **Always allow**. Add the team, since the picker may not offer individual users. Do not add broader roles or any other bypass actors.
> 5. Set **Enforcement status** to **Active**, then click **Create**.

<!-- Logo (optional): put this above the project name, centered, using the repo's own logo file:
<p align="center">
  <img src="logo.svg" alt="Project logo" width="220">
</p>
-->
<h1 align="center">Project Name</h1>

<p align="center">One short sentence saying what the project does.</p>

One short paragraph on who it is for and what problem it solves. Replace this with the real overview.

## Quick Start

Requirements, install and first launch in a few steps. Put platform detail and troubleshooting in `docs/`.

1. Install the requirements.
2. Get the code and install dependencies.
3. Start the app.

## Screenshots

One to three images with alt text. Example, using the repo's own image path:

`![Main window](docs/images/main.png)`

## Documentation

Full documentation lives in the `docs/` folder. Example table, linking to the repo's own pages:

| Page | What it covers |
| --- | --- |
| `[Getting Started](docs/getting-started.md)` | Platform setup and first run |
| `[Usage](docs/usage.md)` | Everyday use |

## License

This project is licensed under the `<LICENSE_NAME>` License, see the
`[LICENSE](LICENSE)` file for details.
