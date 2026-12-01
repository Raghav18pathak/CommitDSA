# CommitDSA

[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-Install-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/hnkhnpgnfccaeicaaekcooopbpncnkgm?utm_source=item-share-cb)

**A personal adaptation of [aprshubh/CommitDSA](https://github.com/aprshubh/CommitDSA)** for keeping accepted LeetCode and GeeksforGeeks solutions organized in a GitHub repository.

CommitDSA is a Chrome Manifest V3 extension. Choose manual confirmation or automatic sync after an accepted submission. Solutions are grouped by difficulty, and submitting updated code for the same problem and language updates the same solution file.

## What this fork focuses on

- A manual confirmation step before pushing an accepted solution.
- Difficulty-based folders such as `Easy/`, `Medium/`, and `Hard/` (plus `Basic/` for GFG).
- Stable problem paths, so a later submission in the same language updates the existing solution file.
- An editable destination path for a submission.
- Per-problem README files and a repository README portfolio table.
- A local retry queue for failed or offline syncs.
- Platform stats and daily challenge data in the popup.

## How it works

1. Platform scripts detect accepted submissions on LeetCode or GeeksforGeeks.
2. In manual mode, the extension asks before syncing the solution.
3. The background queue formats the solution and sends it directly to GitHub's Contents API.
4. Existing files at the same path are updated; failed syncs can be retried.

## Privacy

This project has no hosted backend or analytics. The GitHub token and settings are stored in `chrome.storage.local`, and API requests go directly from the browser to GitHub or the supported coding platforms.

See the [privacy policy](https://aprshubh.github.io/CommitDSA/privacy.html).

## Install locally

1. Clone this repository.
2. Open `chrome://extensions/` in Chrome and enable Developer mode.
3. Select **Load unpacked** and choose the `src/` directory.

## Development

```sh
npm install
npm test
```

The extension uses plain JavaScript ES modules with JSDoc types; it has no runtime bundler.

## Project origin and license

This repository is a fork of [aprshubh/CommitDSA](https://github.com/aprshubh/CommitDSA), which provides the upstream extension and its platform integrations. This fork adapts that project for a personal solution-archiving workflow. Please refer to the upstream repository for the original project history.

The project is distributed under the MIT License. See [LICENSE](LICENSE).
