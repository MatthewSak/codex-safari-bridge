# Codex Desktop from iPhone

[Try the demo](https://matthewsakhno.com/portfolio-assets/codex-safari-workflow-demo.html) · [Read the case study](https://matthewsakhno.com/codex-safari-bridge/) · [Technical report (PDF)](report/safari-bridge.pdf) · [LaTeX source](report/safari-bridge.tex)

I wanted to check an existing Codex Desktop conversation from my iPhone without starting a second conversation. I adapted the mobile interface of [jianmosier/codex-remote-iphone](https://github.com/jianmosier/codex-remote-iphone) for a private Safari workflow on my Mac.

## Try the interface

1. Open the [live demo](https://matthewsakhno.com/portfolio-assets/codex-safari-workflow-demo.html), or save the [standalone HTML file](https://raw.githubusercontent.com/MatthewSak/codex-safari-bridge/main/demo/index.html) as `index.html` and open it in your browser. The file works offline.
2. Select **Camera mount review**, type a follow-up, and click **Queue sample message**. Your message appears in the selected thread.
3. Switch to **Rover bring-up notes** and back to see that each thread keeps its own queue. Open **Connection details** to see the demo’s connection state.

The demo contains two fictional conversations. It keeps queued messages in page memory until you reload or close the tab. The HTML bundles its CSS and JavaScript and uses no dependencies, account, or network requests after the page loads. It runs without a Mac bridge, access to real conversations, or a connection to Codex.

## Architecture

<img src="docs/diagrams/phone-to-desktop-bridge.png" width="445" alt="iPhone Safari reaches the paired Mac bridge, which queues input to the existing Codex Desktop thread and returns updates.">

[Editable diagram source](docs/diagrams/phone-to-desktop-bridge.mmd)

The desktop kept ownership of the conversation. The phone UI showed the selected thread, the status of the bridge, and the message composer. A chat picker switched between available conversations. I moved connection details into their own panel and adjusted the narrow-screen layout so the composer stayed reachable while reading output.

## What I verified

| Check | Result |
|---|---|
| Mobile layout | Tested at 320 px and 390 px. The composer fit and the page had no horizontal overflow. |
| Conversation controls | Checked conversation switching, queuing a message, and opening and closing connection details in the mobile preview. |
| Update of the running bridge | Verified the browser assets served by the bridge matched the new build and the process stayed running after the update. |
| Availability | Verified the existing pairing and Tailscale's Start on Login setting in the active Mac session. |

This was a December 2026 prototype. The host needed to be signed in, awake and connected. I did not test a reboot followed by unattended reconnect. Tailscale's standalone macOS client runs in the user login session. [Tailscale documentation](https://tailscale.com/docs/how-to/run-unattended)

## Original bridge

For the original bridge, follow the upstream project's installation and device approval steps. OpenAI also documents its [official remote workflow](https://developers.openai.com/blog/mastering-codex-remote-for-engineering).

## Credits

Jianmosier and the upstream contributors built and published the original `codex-remote-iphone` project under MIT. This repository documents Matthew Sakhno's adaptation and includes a standalone interface demo. [Upstream source and license](https://github.com/jianmosier/codex-remote-iphone)
