# GeroWallet ownership checks

**If the wallet shows Automatic and CPU only, you don't need Gero Prover.**
Both options run in the browser. There is no desktop installer to open,
code to pair, or Windows permission to grant.

> **Note:** This is a preview feature currently under active development.

## Check ownership in your browser

Start in the GeroWallet extension after you've set up your wallet.

1. Open **Settings → Security** and enable **Wallet ownership proof**.
2. Select **Check ownership** and **Choose method**.
3. Keep **Automatic** to use WebGPU when available. Your CPU handles the
   rest of the proof and takes over if the GPU is unavailable. Choose
   **CPU only** to leave the GPU free. In earlier versions, choose **Browser**.
4. Select **Download public data**. The first check needs about 1.2 GB
   of public proof files. GeroWallet verifies the files before asking for
   authorization. On later checks, select **Verify saved data**.
5. Select **Generate proof** and approve with your password or PassKey
   in GeroWallet. Keep the wallet open until you see **Proof verified**,
   then select **Done**.

If your version doesn't show this setting, installing an app won't add it.
Creating, restoring, or backing up a wallet never requires Gero Prover.

## How long does a proof take?

The wallet shows which processor it used and how long the check took.

| Choose | When to use it | Sample time |
| --- | --- | ---: |
| **Automatic** | Let your browser use WebGPU alongside the CPU when available. | About 21 s |
| **CPU only** | Keep proof calculations off your graphics card. | About 1 min |

We timed one check per mode in headless Chromium using a virtual PassKey
with PRF enabled. The PC had a Ryzen 7 9800X3D, an RTX 5090, and 64 GB of
RAM. Timing starts at **Generate proof** and ends at **Proof verified**.
The initial download and file checks take extra time. Results vary by
device and workload.

If WebGPU stops working during a check, the CPU can finish it.

<details>
<summary>How the browser shares the work</summary>

GeroWallet adjusts the number of CPU workers based on the processor count
and memory your browser reports. Each available worker takes the next batch.
GPU acceleration requires a compatible browser and graphics driver, at least
eight logical processors, and 8 GB of reported memory.

In **Automatic** mode, WebGPU can handle batches of elliptic curve
calculations in both BLS12-381 groups (G1 and G2). This operation is called
multi-scalar multiplication (MSM). WebGPU can also run seven polynomial
transforms. The CPU verifies the proof in both modes.

</details>

## Why this matters

Someone who steals a payment key can sign transactions with it. That key
alone can't prove the link to your wallet's master key.

GeroWallet checks whether the master key can generate the payment key
for your selected account's first receiving address. The [zero-knowledge
proof][proof] lets a verifier check that link without seeing either private
key. Anyone with the same master key can pass, so a match can't identify
the original owner or prove that only you have access.

**Could this help with recovery?** If quantum computers ever make
signatures easy to forge, a future Cardano recovery or migration process
could check this link. That would require new network rules and
quantum-resistant cryptography. [This beta's Groth16 proof isn't
quantum-resistant][quantum].

The check runs locally. It signs no transaction, costs no network fee,
and publishes nothing on Cardano. It can't verify your backup, protect
your funds, or recover a wallet.

[proof]: https://github.com/Anastasia-Labs/proof-tool/blob/b73a225fa0e1f717182709be02c7573edd87bcfa/docs/ownership-proof-system.md
[quantum]: https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf#page=57

## After verification

Select **Done**. There's nothing to save, share, or submit. The optional
payment key hash identifies the key GeroWallet checked. You don't need
to keep a copy of it.

After your next successful check, open **Settings → Security** to see
**Last successful check**. GeroWallet saves the latest time and a local
account identifier on this device. It doesn't save the proof or payment
key hash. Older versions didn't record checks. Turning off the beta
clears the record.

In [Midgard Labs' Reclaim flow][reclaim], each proof is tied to a specific
payout address. After review, a separate safe wallet signs the claim
transaction. GeroWallet uses a fresh local challenge for each check.
Its proof has no payout address and can't authorize a recovery.

[reclaim]: https://github.com/Anastasia-Labs/proof-tool/blob/b73a225fa0e1f717182709be02c7573edd87bcfa/docs/reclaim-claim-flow.md

## Who can access your key?

Your master key stays in the extension in both browser modes. In
**Automatic** mode, your GPU and its driver can process sensitive data
derived from your key. Choose **CPU only** to keep proof calculations off
the GPU. The public file server can see your IP address and the files
requested. This beta integration hasn't been independently audited.

See the [project credits](credits.md) for the open-source work behind the proof.

## Older desktop beta

These files are for earlier test builds with an **Advanced** section.
If your wallet shows **Automatic** and **CPU only**, skip this section.
The [Windows guide](windows.md#troubleshooting-and-removal) explains how
to remove the old app. Updating the wallet doesn't uninstall it or undo
any previous access to a master key. Keep old test wallets empty.

> **Unsigned beta · Use a new, empty test wallet only.** Windows can't
> verify the publisher. When you approve a desktop proof, the app receives
> the decrypted master private key and could spend the wallet's funds.
> Never use an account from a funded wallet or enter your recovery phrase.

### Windows x64

First check **Settings → Security → Wallet ownership proof** in the
official GeroWallet Chrome extension. If you can't select **Advanced**
and **CPU** or **NVIDIA GPU**, installing this app won't enable them.

**[Download Gero Prover for Windows x64 (.exe, 17 MB)][download]**

Version 0.1.0 beta 1 · Unsigned · CPU and optional NVIDIA support

[Setup and pairing](windows.md) · [Release notes and checksums][release]

Setup downloads about 1.2 GB of public proof files when you install it.
If Windows blocks the installer, leave its protections on and use
**Browser**. You never need a terminal or a script.

[download]: https://github.com/Gero-Labs/gero-prover-releases/releases/download/v0.1.0-beta.1/Gero-Prover-Setup-0.1.0-beta.1-Windows-x64-CPU-NVIDIA-UNSIGNED.exe
[release]: https://github.com/Gero-Labs/gero-prover-releases/releases/tag/v0.1.0-beta.1
