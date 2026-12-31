# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This repository has no versions, so
every change is listed under Unreleased.

## [Unreleased]

### Added

- Two rules in the standard. A test or vector depends only on a clock change that has happened,
  and fails if the time-zone data doesn't have it. CI pins a tool whose output it compares with
  committed files, such as XcodeGen, by version and checksum.
- A Sponsor button on every repository, from `.github/FUNDING.yml`. Apps carry no funding
  links that lead outside in-app purchase, and the support and privacy pages they link to
  carry none.
- An App Store app's website in the standard: a home page, a support page and the privacy
  policy, published from `main` to `https://salah-kit.github.io/<Repo>/`.

### Changed

- The security policy and the code of conduct name omar.k.hanafy@icloud.com.
- Use `com.omarkhaled.salah` for Salah across iOS, macOS and tvOS,
  `com.omarkhaled.salah.examples.<Example>` for examples, and `group.` before each
  app identifier for its App Group. Choose the permanent ID before the first TestFlight
  or App Store build upload.
- Make an app's
  bundle identifier and App Group build settings there and in `templates/Config/`, so that a
  developer signing with another team can name their own. On macOS, apps and extensions that
  share an App Group set `REGISTER_APP_GROUPS`.
- Give the organization profile a Contribute section, which links the open `help wanted`
  issues, each repository's CONTRIBUTING and the RFC process.
- Link the adoption guide's API feedback to the SalahKit RFCs, and state the standard's
  branch protection plainly.
- Describe Salah's released use of SalahKit on the organization profile, link its pending
  evidence, and apply the security policy to its latest release.

### Added

- The organization's profile page, `profile/README.md`: the ecosystem and its public-first goal,
  the repositories, where to start, the status and pending evidence, the roadmap and how to
  contribute.
- Community files for every repository without its own: the Contributor Covenant 2.1 code of
  conduct, a security policy with private vulnerability reporting, a support page, a
  pull-request template, and issue forms for bugs, calculation methods, timetables,
  translations and RFCs.
- The ecosystem standard, `STANDARD.md`, and the `templates/` a new repository starts from.
- `labels.json`, the standard's nine labels, and `scripts/sync-labels.sh`, which applies them to
  repositories.
- CI: `scripts/check.py` checks the issue forms, the labels, `.swift-format` and relative links
  on every pull request; `scripts/check-links.py` checks absolute links weekly.
- This repository's README, LICENSE, AUTHORS, NOTICE, CONTRIBUTING and `.swift-format`.
