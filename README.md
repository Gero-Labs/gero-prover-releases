# Gero Prover downloads

Gero Prover is an optional Windows app for checking wallet ownership with
your CPU or NVIDIA GPU. **Browser** is the default in GeroWallet and
requires no desktop app.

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
5. Select **Generate proof** and authenticate in GeroWallet. Keep the
   wallet open until you see **Proof verified**.

If you don't see this setting, your version doesn't offer the beta.
Creating, restoring, or backing up a wallet never requires Gero Prover.

## What the check means

The check verifies that the payment key for this account's first receiving
address comes from the wallet's master key. No funds move. It doesn't prove
who originally created the wallet, verify a backup, protect funds, or
recover a wallet.

**Browser** keeps the key and proof inside the extension. The public file
server can see your IP address and the files requested. In desktop mode,
the paired app receives the decrypted master private key after you
authorize a proof. An app with that key could spend your funds.

Read the [Windows setup and safety guide](windows.md) for hardware,
pairing, and removal details. See [project credits](credits.md) for the
open-source work behind the proof.
