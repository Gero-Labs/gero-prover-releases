# Gero Prover downloads

Gero Prover is an optional Windows app for Cardano wallet ownership checks
in GeroWallet. It can use your CPU or a compatible NVIDIA GPU.

> **No installer is available to the public yet.** The Windows app is in
> private testing. A signed installer will appear on the
> [official releases page](https://github.com/Gero-Labs/gero-prover-releases/releases)
> when it's ready. Don't run scripts or commands, download an unofficial
> copy, or use a pairing code someone sends you.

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
