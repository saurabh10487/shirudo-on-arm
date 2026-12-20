# shirudo-on-arm

Shirudo on a Raspberry Pi 4 (arm64)
A signed security shield, loaded into a live system and proven with remote attestation, on a Raspberry Pi 4.

▶️ Video: Watch on YouTube https://youtu.be/T2D-7BLcwpg?si=S8FmgfpGlzJQIVkZ

What this shows
Shirudo, the open-source eBPF security runtime from OpenAI and Cisco, running in its test VM on a Raspberry Pi 4 (8 GB, arm64, Debian 13 host).
A signed upatch (shield) loaded live, with no restart.
Tamper attempts on Shirudo's own state refused by the kernel.
shirudo attest verify → Verdict: OK: TPM-signed evidence checked against a predicted value.
Software TPM (swtpm): this demonstrates the workflow, not hardware-rooted boot trust.

Links
https://openai.com/index/introducing-shirudo/
https://shirudo.dev
https://github.com/shirudo-dev/shirudo
 Not affiliated with OpenAI, Cisco or the Shirudo project.
