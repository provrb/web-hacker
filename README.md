<div align="center">
  <h1>Web Hacker</h1>
  <b>A look at how Chrome and Firefox encrypt the passwords they save, and what it takes to decrypt them.</b>
  <p><em>A C++ research tool that reverse-engineers how the two major browsers store saved credentials, so I could learn applied cryptography, the Windows DPAPI, and binary reverse engineering by actually doing it.</em></p>

  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-blue" alt="Platform">
  <img src="https://img.shields.io/badge/language-C%2B%2B-blue" alt="Language">
  <img src="https://img.shields.io/badge/crypto-OpenSSL%20%7C%20NSS%20%7C%20DPAPI-green" alt="Crypto">

  <a href="#about">About</a>
  ·
  <a href="#what-it-does">How it works</a>
  ·
  <a href="#how-the-pieces-fit-together">Architecture</a>
  ·
  <a href="#building">Building</a>
  ·
  <a href="#ethical-use">Ethical Use</a>
</div>

> **Read this first**
> Web Hacker reads the browser data on the computer it runs on, for the user running it. I built it to understand how browsers protect saved credentials. Running it against data that is not yours is illegal. See [Ethical Use](#ethical-use).

## Table of Contents

- [About](#about)
- [What it does](#what-it-does)
- [How the pieces fit together](#how-the-pieces-fit-together)
- [Building](#building)
- [What I learned](#what-i-learned)
- [Ethical Use](#ethical-use)

## About

Web Hacker started with a question: when a browser saves your password, how does it actually protect it, and what would it take to read it back?

Answering it meant pulling apart two very different systems. Chrome protects its secrets with the Windows DPAPI and AES-256-GCM. Firefox does it with NSS, the cryptographic library Mozilla builds the browser on. To learn both, I wrote a tool that reads the browser's own saved data on the local machine and decrypts it, then prints the history, cookies, logins, and bookmarks.

The Firefox side runs on both Windows and Linux. The Chrome side is Windows-only, because it relies on DPAPI, which is a Windows feature.

## What it does

**Unlocking Chrome's master key.** Chrome keeps one master key per profile and protects it with DPAPI, which ties it to your Windows account. The tool reads that key out of the profile's `Local State` file and asks DPAPI to unwrap it.

**Reading Chrome's secret format.** Each saved secret is stored in a format Chrome calls v10 or v11. The tool splits it into its three parts: a 12-byte nonce, the ciphertext, and a 16-byte tag that proves it has not been tampered with.

**Decrypting with AES-256-GCM.** With the master key and the three parts, the tool decrypts each secret using AES-256-GCM through OpenSSL, and checks the tag to confirm the result is intact.

**Driving Firefox's NSS library.** Firefox does not use DPAPI. It uses NSS. The tool loads `nss3` at runtime and calls the same functions the browser itself uses, such as `NSS_Init` to open the profile, `PK11_Authenticate` to unlock the key slot, and `PK11SDR_Decrypt` to decrypt each secret.

**Reading the databases.** Browser history, cookies, and logins live in SQLite databases that are usually locked while the browser is open. The tool copies them out, opens them with SQLite, and walks the rows, handing each encrypted value to the right decryptor.

**Loading libraries at runtime.** Rather than linking against browser libraries when it builds, the tool looks up the functions it needs at runtime with a small wrapper over `GetProcAddress` on Windows and `dlsym` on Linux, so it works with whatever NSS build is installed.

Working out the Firefox side, and figuring out why credit-card fields behaved differently from passwords, meant stepping through `nss.dll` in x64dbg. The notes in the repo cover that honestly, including what I never fully cracked.

## How the pieces fit together

```
          +--------------+
          |   main.cpp   |  find the installed browsers
          +------+-------+
                 |
        +--------+---------+
        v                  v
 +-------------+    +--------------+
 |  Chrome     |    |  Firefox     |
 |  decryptor  |    |  decryptor   |
 +-------------+    +--------------+
 | DPAPI key   |    | load nss3    |
 | v10/v11     |    | PK11 slot    |
 | AES-256-GCM |    | PK11SDR      |
 +------+------+    +------+-------+
        +--------+---------+
                 v
          read the databases
       (history, cookies, logins)
```

- **`chrome_decryptor`** unwraps the DPAPI master key, reads the v10/v11 format, and decrypts with AES-256-GCM.
- **`firefox_decryptor`** loads NSS at runtime and decrypts through its key slot.
- **`browser`** finds the browsers, locates their profiles, and reads the SQLite databases.
- **`memory.hpp`** and **`utils.hpp`** hold the cross-platform loading and helpers.

## Building

Build on Windows with Visual Studio (`Web Hacker.sln`). It needs OpenSSL and SQLite. The Firefox side needs Firefox installed so `nss3` is there at runtime. On Linux, only the Firefox decryptor applies, and you link your own OpenSSL.

## What I learned

- How DPAPI ties a secret to a Windows account, and why that keeps an attacker limited to the logged-in user.
- The difference between encryption that checks for tampering (GCM) and encryption that does not, by writing the tag check myself.
- How to drive a real cryptographic library, NSS, through its C API from outside the program that owns it.
- How to reverse-engineer an undocumented format in x64dbg when the public docs stop.

## Ethical Use

This tool reads only the local machine's own browser data, for the user running it, and I built it to study how browsers protect that data. Reading credentials that are not yours, or running this against data you are not allowed to access, is illegal. Use it only on your own profiles, or in a research setting where you have permission. I take no responsibility for misuse.
