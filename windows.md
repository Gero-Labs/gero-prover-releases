# Gero Prover for earlier Windows test builds

**If GeroWallet shows Automatic and CPU only, skip this setup.** Follow
the [browser instructions](README.md#check-ownership-in-your-browser).
Both options work without Gero Prover. Installing this app won't add
another proof method.

These instructions apply to earlier builds with an **Advanced** section
and a desktop pairing option. Read [why this matters](README.md#why-this-matters)
before using the old beta.

> **Unsigned beta · Use a new, empty test wallet only.** When you approve
> a desktop proof, the app receives your decrypted master private key over
> an encrypted connection on your PC. Anyone with that key can spend funds
> from every account in the wallet. Never fund this test wallet or use a
> recovery phrase from another wallet. This integration hasn't had an
> independent security audit.

## Check compatibility first

In the official Chrome extension, open **Settings → Security → Wallet
ownership proof → Check ownership → Choose method**. Look for **Advanced**
with **CPU** or **NVIDIA GPU**. If they're missing, installing the app
won't add them. The app pairs only with the official Chrome extension ID
`bgpipimickeadkjlklgciifhnalhdjhe`.

- Use 64-bit Windows on Intel or AMD with .NET Framework 4.8.
- Allow about 1.2 GB for public proof files, separate from browser storage.
- CPU support is included. For NVIDIA, you also need a compatible driver
  and a GPU with compute capability 8.0 or later.

## Download the beta

Get the [Windows x64 installer][download] from the [GitHub release][release].
The file is `Gero-Prover-Setup-0.1.0-beta.1-Windows-x64-CPU-NVIDIA-UNSIGNED.exe`.
The source archives on GitHub contain documentation only.

This build has no Windows publisher signature. If Windows blocks it or
you have any doubts about its origin, leave security protections on and
use **Browser**. Never run a script or a command to set up Gero Prover.

<details>
<summary>Check the file's SHA-256 checksum</summary>

Use a trusted checksum tool to compare the downloaded file with this value.

```text
e714946a5a86811c9d8b84a677effffece1c06a8645032de7224effe3a19bdc9
```

If any character differs, delete the download. A match confirms the file
matches the published bytes. It can't verify the publisher or prove that
the app is safe.

</details>

## Install and pair

The installer never needs your recovery phrase, password, or PassKey.

1. Open the setup app. For GPU acceleration, select **Include NVIDIA GPU
   support**. Leave it unchecked for CPU only.
2. For CPU, select **Install**. For NVIDIA, review **Licenses**, then
   choose **Accept and install** if you agree to the runtime terms. Setup
   downloads and verifies the public files, then registers the app for
   your Windows account.
3. In GeroWallet, choose **CPU** or **NVIDIA GPU**, then **I have Gero
   Prover**.
4. Return to setup, select **Show pairing code**, and copy the selected
   code before switching windows. The code hides when you leave setup.
5. Paste the 64-character code only in GeroWallet on this PC. Select
   **Pair app** and allow the browser connection if prompted. Clear your
   clipboard. Pairing alone doesn't start a proof.
6. Review the warning. If you trust the app, consent to this check,
   choose **Generate proof**, and authenticate in GeroWallet.
7. When GeroWallet shows **Proof verified**, select **Done**. There's
   [nothing to save or submit](README.md#after-verification).

The extension verifies the result locally. Verification can't protect
against a malicious app that copies a key.

## If Gero Prover is unavailable

If setup says **Installed** but pairing fails, check the extension first.
In Chrome, open **Extensions → Manage extensions → GeroWallet → Details**.
The ID at the end of the page address must match
`bgpipimickeadkjlklgciifhnalhdjhe`. Unpacked previews often have a different
ID. Reinstalling the app or requesting another code won't change that ID.
Choose **Use browser** or switch to a compatible GeroWallet build.

If the ID matches, use the same Windows account that installed Gero Prover.
Select **Show pairing code** and copy it before switching windows. Paste
it only in GeroWallet and approve the browser connection if prompted.
Never share the code with support.

## Troubleshooting and removal

If a download stops, reopen setup and retry. If NVIDIA is unavailable,
check your driver and the GPU option or choose **CPU**. You can always
return to **Use browser**.

In older wallet builds, use **Forget pairing** to disconnect. Builds with
**Automatic** and **CPU only** remove the old Cardano pairing on update.
They don't use the desktop app. The separate Midnight helper is unaffected.

To remove the old Cardano app and its files, close running checks, reopen
its original setup program, and choose **Remove**. You can delete the
browser's separate copy of the files with **Remove saved data** in the
wallet. Removal can't undo previous access to a master key. Keep the test
wallet empty.

## Third-party components

Use the embedded CUDA runtime only as part of Gero Prover on a compatible
NVIDIA GPU. The [NVIDIA license and CUDA supplement][cuda] apply. Don't
extract or redistribute the runtime separately. See **Licenses** in setup
or the [third-party notices][notices] for the complete texts.

[download]: https://github.com/Gero-Labs/gero-prover-releases/releases/download/v0.1.0-beta.1/Gero-Prover-Setup-0.1.0-beta.1-Windows-x64-CPU-NVIDIA-UNSIGNED.exe
[release]: https://github.com/Gero-Labs/gero-prover-releases/releases/tag/v0.1.0-beta.1
[cuda]: https://docs.nvidia.com/cuda/archive/13.4.3/eula/index.html
[notices]: https://github.com/Gero-Labs/gero-prover-releases/releases/download/v0.1.0-beta.1/THIRD-PARTY-NOTICES.txt
