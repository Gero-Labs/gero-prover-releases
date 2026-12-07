# Windows setup and safety

The desktop app is in private beta. Use the
[browser instructions](README.md#check-ownership-in-your-browser) unless
you already have a trusted test build. There is no public installer yet.

> **Warning:** Use only an empty test wallet. If you approve a desktop
> check, the paired app receives your decrypted master private key over an
> encrypted connection on this PC. Anyone with that key can spend funds
> from the wallet. This integration hasn't had an independent audit.

## What you'll need

The Windows beta targets 64-bit Windows on Intel or AMD, .NET Framework 4.8,
and a compatible GeroWallet Chrome extension with desktop proving enabled.
It pairs only with the intended extension. A browser with the feature
turned off can't enable it by installing Gero Prover.

- **CPU** needs no graphics add-on.
- **NVIDIA GPU** also needs the optional CUDA component, an NVIDIA driver,
  and a compatible card with compute capability 8.0 or later.
- **Storage** includes about 1.2 GB of public proof files. The desktop app
  stores a separate copy from the browser. Allow extra space for setup.

## How to recognize an official download

Once a signed build is available, get it only from
[Gero Labs releases](https://github.com/Gero-Labs/gero-prover-releases/releases).
The release notes will list the exact filename, verified publisher, and
SHA-256 checksum. GitHub source archives don't install the app.

Before opening the installer, right-click the file in Windows, open
**Properties → Digital Signatures**, and check that the signer matches the
release notes and that Windows reports a valid signature. Stop if the
signature is missing, invalid, or unexpected. Never bypass a security
warning or run a command supplied by someone claiming to offer support.

## Pair a trusted test build

These steps describe the graphical Windows beta. The installer doesn't
need your recovery phrase, wallet password, or PassKey.

1. Choose whether to include NVIDIA support. Select **Install** when
   you're ready to download the public files. Setup checks each file
   before registering the app for your Windows account.
2. Select **Show pairing code**. Keep the private code on this computer.
3. In GeroWallet, open **Settings → Security → Wallet ownership proof**.
   Choose **Check ownership → Choose method → Advanced**, then **CPU**
   or **NVIDIA GPU**.
4. Select **I have Gero Prover**. Paste the 64-character code into
   GeroWallet only. Select **Pair app** and allow the browser connection
   if prompted. Clear your clipboard. Pairing alone doesn't run a proof.
5. Review the warning and consent only if you trust the app. Choose
   **Generate proof** and authenticate in GeroWallet.

The extension verifies the result locally. Verification can't protect
against a malicious app that copies your key. Choose **Use browser** if
you're unsure.

## Troubleshooting and removal

If a download stops, reopen setup and retry. If NVIDIA is unavailable,
check the driver and CUDA component or choose **CPU**. You can also
switch to **Browser** without installing anything.

To disconnect, choose **Forget pairing** in the wallet. This leaves the
app and its files on your PC. To remove them, close any running checks,
reopen the same trusted setup program, and choose **Remove**. Browser
files are separate. Choose **Remove saved data** under **Browser** to
delete that copy.
