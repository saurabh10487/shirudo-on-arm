# Shirudo on a Raspberry Pi 4 (arm64)

A signed security shield, loaded into a live system and proven with remote attestation, on a Raspberry Pi 4.

▶️ **Video:** [Watch on YouTube] https://www.youtube.com/watch?v=T2D-7BLcwpg


## What this shows

- [Shirudo](https://github.com/shirudo-dev/shirudo), the open-source eBPF security runtime from OpenAI and Cisco, running in its test VM on a Raspberry Pi 4 (8 GB, arm64, Debian 13 host).
- A signed upatch (shield) loaded live, with no restart.
- Tamper attempts on Shirudo's own state refused by the kernel.
- `shirudo attest verify` → `Verdict: OK`: TPM-signed evidence checked against a predicted value.

This uses a software TPM (swtpm), so it demonstrates the workflow, not hardware-rooted boot trust.

## Upstream testing

I tested two open Shirudo pull requests on this Pi and posted the results:

| Pull request | What it fixes | Result on arm64 |
|---|---|---|
| [#291](https://github.com/shirudo-dev/shirudo/pull/291) | The test VM doesn't build for a non-root user on Debian 13 | Works, full quickstart passed ([my results](https://github.com/shirudo-dev/shirudo/pull/291#issuecomment-7888540765)) |
| [#310](https://github.com/shirudo-dev/shirudo/pull/310) | The test signing key is lost after a reboot, but the VM bundle isn't rebuilt | Works. I reproduced the bug, then applied the fix by hand because the branch conflicted with main |

## Links

- [Introducing Shirudo](https://openai.com/index/introducing-shirudo/)
- [shirudo.dev](https://shirudo.dev)
- [Shirudo on GitHub](https://github.com/shirudo-dev/shirudo)

*Independent testing. Not affiliated with OpenAI, Cisco or the Shirudo project.*

