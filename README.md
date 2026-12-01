# CommitDSA

[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-Install-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/hnkhnpgnfccaeicaaekcooopbpncnkgm)

**A personal adaptation of [aprshubh/CommitDSA](https://github.com/aprshubh/CommitDSA)** for organizing accepted LeetCode and GeeksforGeeks solutions in GitHub.

CommitDSA is a Chrome Manifest V3 extension. After an accepted submission, it shows a manual confirmation prompt before sending the solution to GitHub. Solutions are grouped by difficulty. Submitting the same problem again in the same language updates the file at that problem's existing path.

## What this fork includes

- A manual confirmation step before each solution is pushed.
- Difficulty-based folders such as `Easy/`, `Medium/`, and `Hard/` (plus `Basic/` for GFG).
- Stable file paths based on platform, problem title, difficulty, and language.
- An editable destination path in the confirmation prompt.
- A portfolio table in the target repository's README.
- A local queue for pending and retryable failed syncs.
- Platform stats and daily challenge information in the popup.

## How it works

1. Platform scripts look for accepted-submission responses on LeetCode or GeeksforGeeks and capture the submitted code.
2. The content script validates the submission and shows a **Push to GitHub** prompt when GitHub sync is configured.
3. When confirmed, the background queue formats the source file and calls GitHub's Contents API.
4. GitHub creates the file if the path is new, or updates the existing file at that path. The extension also tries to update a portfolio table in the target repository's README.

## Privacy

This project has no hosted backend. Its GitHub token and settings are stored in `chrome.storage.local`; sync requests go directly from the browser to GitHub. See the [upstream privacy policy](https://aprshubh.github.io/CommitDSA/privacy.html).

## Install locally

1. Clone this repository.
2. Open `chrome://extensions/` in Chrome and enable Developer mode.
3. Select **Load unpacked** and choose the `src/` directory.

## Development

```sh
npm install
npm test
```

The extension uses plain JavaScript ES modules with JSDoc types and has no runtime bundler.

## Project origin and license

This repository is a fork of [aprshubh/CommitDSA](https://github.com/aprshubh/CommitDSA), which provides the upstream extension and platform integrations. This fork adapts that project for a personal solution-archiving workflow. Please refer to the upstream repository for the original project history.

The project is distributed under the MIT License. See [LICENSE](LICENSE).
