# Codex Desktop from iPhone

[Read the case study](https://matthewsakhno.com/codex-safari-bridge/) · [Open the offline interface demo](demo/index.html) · [Technical report (PDF)](report/safari-bridge.pdf) · [LaTeX source](report/safari-bridge.tex)

I wanted to check an existing Codex Desktop conversation from my iPhone without starting a second conversation. I adapted the mobile interface of [jianmosier/codex-remote-iphone](https://github.com/jianmosier/codex-remote-iphone) for a private Safari workflow on my Mac.

The public demo is a separate, offline reconstruction with sample messages. Download `demo/index.html` and open it in a browser to try the chat picker, output pane, and queued-message interaction.

## Architecture

```mermaid
flowchart LR
    P["iPhone Safari"] -->|"Private network and approved pairing"| B["Mac bridge"]
    B -->|"Desktop conversation queue"| D["Existing Codex Desktop thread"]
    D -->|"Conversation output"| B
    B -->|"Updates"| P
```

The desktop kept ownership of the conversation. The phone UI showed the selected thread, the status of the bridge, and the message composer. A chat picker switched between available conversations. I moved connection details into their own panel and adjusted the narrow-screen layout so the composer stayed reachable while reading output.

## What I verified

| Check | Result |
|---|---|
| Mobile layout | Tested at 320 px and 390 px. The composer fit and the page had no horizontal overflow. |
| Conversation controls | Checked conversation switching, queuing a message, and opening and closing connection details in the mobile preview. |
| Update of the running bridge | Verified the browser assets served by the bridge matched the new build and the process stayed running after the update. |
| Availability | Verified the existing pairing and Tailscale's Start on Login setting in the active Mac session. |

This was a December 2026 prototype. The host needed to be signed in, awake and connected. I did not test a reboot followed by unattended reconnect. Tailscale's standalone macOS client runs in the user login session. [Tailscale documentation](https://tailscale.com/docs/how-to/run-unattended)

## Reproducing the interface demo

The demo is one HTML file with bundled CSS and JavaScript. It uses no packages or network calls. It does not pair with a Mac, read real conversations, or send messages to Codex.

For the original bridge, follow the upstream project's installation and device approval steps. OpenAI also documents its [official remote workflow](https://developers.openai.com/blog/mastering-codex-remote-for-engineering).

## Credits

Jianmosier and the upstream contributors built and published the original `codex-remote-iphone` project under MIT. This repository documents Matthew Sakhno's adaptation and includes a standalone interface demo. [Upstream source and license](https://github.com/jianmosier/codex-remote-iphone)
