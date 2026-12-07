# GeroWallet ownership checks

**You don't need Gero Prover for the browser check.** GeroWallet generates
and verifies the proof on your CPU. There's no desktop installer to open,
code to pair, or processor to choose.

> **Note:** This is a preview feature currently under active development.

## Check ownership in your browser

Start in the GeroWallet extension after you've set up your wallet. These
steps apply to the CPU-only browser version. If your extension asks you
to choose a proof method, skip the check and look for an official update.

1. Select your account. Open **Settings → Security** and turn on
   **Wallet ownership proof**.
2. Select **Check ownership** or **Check again**, then **Continue**.
3. Select **Download public data** to get about 1.2 GB of public proof
   files. If you've already downloaded them, select **Verify saved data**
   to check them offline. GeroWallet checks each file against a signed
   list before asking for authorization.
4. Follow the prompts in GeroWallet to **Generate proof**. Authorize the
   check with your password or PassKey and complete any additional security
   checks. Never enter your recovery phrase.
5. Keep the wallet open until you see **Proof verified**, then select **Done**.

If your version doesn't show this setting, installing an app won't add it.
Creating, restoring, or backing up a wallet never requires Gero Prover.

## How long does a proof take?

The check can take several minutes. On supported devices, GeroWallet
splits the calculations across multiple CPU workers. The number of workers
depends on the processor count and memory your browser reports and whether
the workers can share memory. If they can't run in parallel, the check can
continue on a single CPU worker. You can cancel without affecting your funds.

The first download takes extra time. To free space, select **Remove saved
data** on the public data screen. This leaves your wallet and backup intact.
You'll need to download the public files again for your next check.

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

When you authorize a check, a temporary extension worker uses your decrypted
master key. This version runs all proof calculations on the CPU and sends
no proof inputs or intermediate values to the GPU. Use a device and browser
you trust. This beta integration hasn't been independently audited.

The public file server can see your IP address and the files requested.
The download doesn't send your wallet keys or recovery phrase.

See the [project credits](credits.md) for the open-source work behind the proof.

## Older desktop beta

These files are only for earlier test builds with an **Advanced** section
and a desktop pairing option. Skip this section for the browser check.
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
