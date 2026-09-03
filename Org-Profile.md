# Org Profile

`profile/README.md` is the page GitHub renders above the repository list at
[github.com/reportmate](https://github.com/reportmate). The path is fixed: the
file must be at `profile/README.md` in a repository named `.github`, or GitHub
will not pick it up. A `README.md` at the root of this repository is *not* the
profile — it describes this repository only.

## What it currently says

The profile is a single Markdown page with these sections, in order:

| Section | Content |
|---|---|
| Header | Name, tagline, a two-sentence summary, and links to the website, the live demo, and the API docs |
| Hero image | The dashboard screenshot |
| What it does | How collection works and six bullets: cross-platform, ten modules, real-time dashboard, REST API, multi-cloud, agentic |
| Architecture | The Collection → Transmission → Ingestion → Storage → Display pipeline as an ASCII diagram in a fenced block |
| Repositories | Four tables — Server, Endpoint agents, Tooling, Deployment, Project — each listing repo, stack, license, and a one-line description |
| Open core | The license split and the self-host / managed choice |
| Contributing | Links to `CONTRIBUTING.md` and `CLA.md` in this repository |

The header block is wrapped in `<div align="left">` and the hero image in
`<div align="center">`, since GitHub Markdown has no other way to control
alignment.

## Images

The hero image is referenced by absolute raw URL from the `reportmate-website`
repository, not from a file in this repo. That is deliberate: it keeps one copy
of the screenshot, in the repo that already publishes it. It also means the
profile breaks if that file is renamed or the website repo becomes private.

The four PNGs at the root of this repository — `reportmate_dashboard.png`,
`reportmate_device.png`, `reportmate_devices.png`, `reportmate_installs.png` —
are not referenced by `profile/README.md` as it stands. They are available if you
want the profile to be self-contained.

## Editing it

1. Edit `profile/README.md` and open a pull request as you would anywhere else.
2. The change is live on the org page as soon as it merges to the default
   branch; there is no build step.
3. Keep the repository tables in step with reality — repo name, stack, and
   license — since this page is where most people first learn what each repo is
   for. Verify a license claim against the `LICENSE` file in the repo itself
   rather than against the table.

## Consistency to watch

The Tooling table on the profile and the license summary in `CONTRIBUTING.md` do
not describe the CLI the same way: the profile lists `reportmate-cli` as
AGPL-3.0, while the contribution guide groups the CLI with the MIT-licensed
components. Where they disagree, the `LICENSE` file in that repository is
authoritative — and whichever is wrong here is worth a pull request.
