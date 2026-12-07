# Gero Prover downloads

Gero Prover is an optional Windows app for checking wallet ownership with
your CPU or NVIDIA GPU. **Browser** is the default in GeroWallet and
requires no desktop app. [Why this matters](#why-this-matters)

> **Unsigned beta · Use a new, empty test wallet only.** Windows can't
> verify the publisher. When you approve a desktop proof, the app receives
> the decrypted master private key and could spend the wallet's funds.
> Never use an account from a funded wallet or enter your recovery phrase.

## Windows x64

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

## Check ownership in your browser

If your GeroWallet build includes the beta, you can use **Browser** today.
You don't need the desktop app, a pairing code, or your recovery phrase.

1. Open **Settings → Security** and enable **Wallet ownership proof**.
2. Choose **Check ownership**, then **Choose method** or **Continue**.
3. Keep **Browser** selected. If you already chose CPU or NVIDIA, select
   **Use browser** to return. This starts no download.
4. Choose **Download public data** when you're ready. The first check needs
   about 1.2 GB of public files. Later, select **Verify saved data**.
5. Select **Generate proof** and authorize the check with your password
   or PassKey in GeroWallet. Keep the wallet open until you see
   **Proof verified**. Select **Done**.

If you don't see this setting, your version doesn't offer the beta.
Creating, restoring, or backing up a wallet never requires Gero Prover.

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
Its proof has no payout address and can't authorize a recovery. This
applies to Browser, CPU, and NVIDIA GPU.

[reclaim]: https://github.com/Anastasia-Labs/proof-tool/blob/b73a225fa0e1f717182709be02c7573edd87bcfa/docs/reclaim-claim-flow.md

## Who can access your key?

**Browser** keeps the key and proof inside the extension. The public file
server can see your IP address and the files requested. In desktop mode,
the paired app receives the decrypted master private key after you
authorize a proof. An app with that key could spend your funds.

Read the [Windows setup and safety guide](windows.md) for hardware,
pairing, and removal details. See [project credits](credits.md) for the
open-source work behind the proof.
