# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this repository is

This is the **support and legal site for _Cosmic Combine_**, a mobile game
published by PorchswingApps. It is **not** the game's source code — it is a
small collection of static web pages used to satisfy App Store requirements
(a public privacy policy URL) and to give players a place to find support
information.

There is no application code, build system, package manager, test suite, or
runtime here. Everything is plain HTML and Markdown served as static files.

## Repository structure

```
.
├── README.md            # Repository title only
├── privacy-policy.html  # Public privacy policy (the primary deliverable)
└── CLAUDE.md            # This file
```

- **`privacy-policy.html`** — A self-contained HTML page. All styling is
  inlined in a single `<style>` block in the `<head>`; there are no external
  CSS, JS, images, or web-font dependencies. This is the page linked from the
  app's App Store listing and in-app "Privacy Policy" link, so its URL must
  stay stable.
- **`README.md`** — Currently just the repo name. Keep it minimal.

## How the site is served

The pages are static and intended to be served directly (e.g. via GitHub
Pages or any static host). Because `privacy-policy.html` is referenced by an
external URL, **do not rename or move it** without coordinating the
corresponding change in the App Store listing / app.

## Working conventions

When editing content in this repo:

- **Keep pages self-contained.** No external assets or third-party scripts —
  inline any CSS and keep the page loadable with no network dependencies.
  This keeps the privacy policy trustworthy and load-anywhere.
- **Preserve the publisher and contact details** as they appear in
  `privacy-policy.html` (publisher: *PorchswingApps*; contact:
  *porchswingapps@gmail.com*). Only change them on explicit instruction.
- **Update the "Last updated" date** in `privacy-policy.html` whenever the
  policy's substance changes, and nowhere else (don't bump it for typo-only
  edits unless asked).
- **Match the existing style** — semantic HTML, the existing inlined CSS
  conventions, and the plain, plain-language tone of the current policy.
- **Factual accuracy matters.** This is a legal document. Do not add claims
  about data collection, advertising, or third-party SDKs that aren't true of
  the app. If a change would alter what the policy promises users, flag it
  rather than guessing.

## Verifying changes

There is nothing to build or test. To verify an edit:

- Open the edited `.html` file in a browser and confirm it renders correctly.
- Validate the HTML is well-formed (no unclosed tags, valid `<head>`/`<body>`
  structure).
- Check that all internal anchors and the `mailto:` contact link work.

## Git workflow

- Default branch: `main`.
- Make focused commits with clear messages describing the content change
  (e.g. "Update privacy policy data-retention section").
- This is a public-facing legal/support site — review wording carefully
  before committing.
