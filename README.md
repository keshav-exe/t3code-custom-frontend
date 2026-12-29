# T3 Code custom frontend

An unofficial redesign of the [T3 Code](https://github.com/pingdotgg/t3code) desktop app. It uses T3 Code's own custom frontend option, so the app itself isn't modified and you can switch back at any time.

![The whole window, before and after](screenshots/window.jpg)

## Install

You need the **Nightly** version of the T3 Code desktop app. This release is built for `0.1.19-nightly.20261228.6939`; check yours in About T3 Code. See [Versions](#versions) if yours is different.

1. Download `T3-Custom-nightly-20261228.6939-2.zip` from [Releases](../../releases/latest).
2. Unzip it somewhere permanent, like your home folder. T3 Code loads the files from there, so don't move or delete them later.
3. In T3 Code, choose **View → Use Custom Frontend…** and pick the `frontend` folder inside (the one with `index.html`).
4. Choose **Trust and Use**.

A custom frontend gets the same access as the app: your conversations, your connected machines and running commands. Only install one you trust. Every change is in [`frontend.patch`](frontend.patch), and you can [build it yourself](#build-it-yourself).

**To go back:** View → Restore Bundled Frontend.

## Get the look in the screenshots

The frontend keeps your current settings, so a few things are up to you:

- **Colours:** Settings → Appearance → Add theme, then choose [`bearded-vivid-black.json`](bearded-vivid-black.json) (it's in the ZIP too). Pick Dark for the charcoal version.
- **Threads grouped by repo:** Settings → Labs → Boring sidebar.
- **Tabs:** Settings → Labs → Thread tabs.
- **Working section:** Settings → General → Working section.
- **Font:** the screenshots use Helvetica, set in Settings → Appearance.

## What's different

- **Sidebar:** repo folders, a Working section for running and recent threads, and an icon for each status. Amber needs you, red failed, blue is working, green is done.
- **Thread tabs:** the threads you're moving between, with ⌘1–9 and ⌃Tab.
- **Composer:** one row, with the model just below Send, and checkout, branch and permissions on the left. Long prompts get more room before they scroll.
- **New thread page:** prompts based on the repo's Git state, plus one-click files, skills, commands, pull requests and memory. Without a project, it lists your repos. Clicking a prompt only fills it in; you still press Send.
- **No floating details card:** it starts closed. Open in editor and your project scripts are in the ⋯ menu at the top right, and Details there brings the card back.
- **Model menu:** recent models, and how much of your usage limit is left.
- **Side panel and terminal:** separate cards, with files, terminals and browsers as tabs.
- **Dialogs and Settings:** one style for fields, buttons and cards.

![New thread page](screenshots/new-thread.jpg)

| Sidebar | Settings |
| --- | --- |
| ![Sidebar](screenshots/sidebar.jpg) | ![Settings](screenshots/settings.jpg) |

| Chat, code and terminal | Model menu |
| --- | --- |
| ![Code](screenshots/code.jpg) | ![Model menu](screenshots/model-menu.jpg) |

| Tabs | Add Action | Light mode |
| --- | --- | --- |
| ![Tabs](screenshots/tabs.jpg) | ![Add Action](screenshots/add-action.jpg) | ![Light mode](screenshots/light.jpg) |

The repos and threads in the screenshots are made up.

## Versions

T3 Code Nightly updates often, and this frontend doesn't update with it. When the two differ, you'll see a notice saying so. The main screens also opened on `20261229.6978`, but that isn't fully tested. If something breaks, restore the bundled frontend and check here for a newer release.

It has only been tried on macOS.

## Build it yourself

You need Git, Node 26.15.1 and pnpm 12.26.0, the versions T3 Code asks for.

```sh
git clone https://github.com/pingdotgg/t3code
cd t3code
git checkout 6a7ec8d1c590c5cd5a90b4111004f35b726ebeba
git apply /path/to/frontend.patch
pnpm install --frozen-lockfile
APP_VERSION=0.1.19-nightly.20261228.6939 pnpm --filter @t3tools/web exec vp build
```

Then choose `apps/web/dist` in step 3 above.

## Good to know

- The memory browser reads Claude and Codex notes, and instruction files in your repos, on the connected machine when you open it.
- Finding repos to add looks in `~/Developer`.
- Icons are [Lucide](https://lucide.dev).

## License

MIT, the same as T3 Code. See [LICENSE](LICENSE). Not affiliated with T3 Tools.
