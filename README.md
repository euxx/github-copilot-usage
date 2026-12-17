# GitHub Copilot Usage

Show GitHub Copilot usage in the VS Code status bar, right next to the Copilot icon. Supports Premium Requests and Credits.

[![VS Code Marketplace](https://img.shields.io/badge/VS%20Code-Marketplace-blue?logo=visual-studio-code&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=euxx.github-copilot-usage)

## Features

- **Status bar**: shows the percentage (`15%`) or amount used (`45`), with yellow and red threshold warnings
- **Hover tooltip**: shows plan, usage, overage, reset date, last update, refresh button, and [AI usage](https://github.com/settings/billing/ai_usage)
- **Auto-refresh**: configurable interval (default 5 min)
- **Zero config**: uses your existing VS Code GitHub account sign-in

<!-- prettier-ignore -->
| | | |
| :---: | :---: | :---: |
| <img src=".github/assets/normal.png" alt="Normal (25%)" width="190"> | <img src=".github/assets/warning.png" alt="Warning (75%)" width="190"> | <img src=".github/assets/critical.png" alt="Critical (95%)" width="190"> |
| Normal | Warning | Critical |

## Status bar display

The status bar shows the percentage of your quota used by default. To see the number of Credits or Premium Requests used, including active overage, set `githubCopilotUsage.displayMode` to `used` in VS Code Settings.

If your organization raises your quota from 1,000 to 2,000 after you've used 800 Credits, `used` stays at `800` while `percentage` drops from `80%` to `40%`.

Switching modes updates the display immediately. Both modes use the percentage for warning colors. Hover over the status bar item for the full breakdown.

## Status bar states

Examples use the default warning thresholds and a quota of 1,000 where applicable.

| `percentage` (default) | `used`  | Meaning                                              |
| ---------------------- | ------- | ---------------------------------------------------- |
| `25%`                  | `250`   | Normal usage                                         |
| `75%`                  | `750`   | Warning threshold reached (yellow)                   |
| `90%`                  | `900`   | Critical threshold reached (red)                     |
| `100%`                 | `1,000` | Quota fully used                                     |
| `111%`                 | `1,110` | 110 used beyond the quota                            |
| `25%`                  | `25%`   | GitHub reports only a percentage, not a quota amount |
| `∞`                    | `1,284` | Unlimited plan with reported credit usage            |
| `∞`                    | `∞`     | Unlimited plan without reported credit usage         |
| `100%`                 | `100%`  | Organization pool exhausted (red)                    |
| `25% ⚠`                | `250 ⚠` | Last known usage after more than an hour offline     |

Other indicators are the same in both modes:

| Display   | Meaning                                     |
| --------- | ------------------------------------------- |
| `—`       | No quota data to display                    |
| `⟳`       | Refreshing manually                         |
| `✕`       | API error or access denied                  |
| `⚠`       | Offline or rate limited with no cached data |
| `Sign in` | Click to sign in with GitHub                |

## You may also like

- <img src="https://github.com/euxx/claude-skills-for-copilot/raw/main/images/icon.png" width="20" align="absmiddle"> [**Claude Skills for Copilot**](https://marketplace.visualstudio.com/items?itemName=euxx.claude-skills-for-copilot) - Agent skills for GitHub Copilot: code review, feature dev, frontend design, and more
- <img src="https://github.com/euxx/editor-tweaks/raw/main/images/icon.png" width="20" align="absmiddle"> [**Editor Tweaks**](https://marketplace.visualstudio.com/items?itemName=euxx.editor-tweaks) - A collection of small VS Code editor utilities packed into a single extension

## License

Under the [MIT](LICENSE) License.
