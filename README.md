# Android-Burpsuite-Proxy-Setup


Here is a complete, reusable step-by-step guide tailored to your setup (**Burp Suite at `127.0.0.1:8082`**, **`burp.der`**, and an **Android 11 / SDK 30 emulator** where `/system` is read-only and `-writable-system` fails to boot).

---

# Android Emulator + Burp Suite Setup Guide

## Overview

* **Root method:** `adb root` (do **not** use `su` inside `adb shell`).
* **Cert method:** In-memory `tmpfs` overlay on `/system/etc/security/cacerts/` (no `-writable-system` needed). Note: **this resets whenever the emulator reboots.**
* **Proxy method:** `adb reverse tcp:8082 tcp:8082` + emulator Wi-Fi manual proxy set to `127.0.0.1:8082`.

---

## Step 1: Convert & Hash `burp.der` (Host Terminal)

Run this from the folder containing `burp.der` (only needed once, or if you regenerate Burp's CA):

```bash
openssl x509 -inform DER -in burp.der -out /tmp/burp.pem
HASH=$(openssl x509 -inform PEM -subject_hash_old -in /tmp/burp.pem | head -1)
cp /tmp/burp.pem "/tmp/${HASH}.0"
echo "Generated: /tmp/${HASH}.0"

```

*For the standard PortSwigger CA, `HASH` will be `9a5ba575` (file: `9a5ba575.0`).*

---

## Step 2: Boot Emulator Normally & Enable Root

Launch your AVD normally (**without** `-writable-system`), wait for it to finish booting, then run:

```bash
adb root
adb get-state

```

*Verification:* `adb root` reports `restarting adbd as root` or `adbd is already running as root`, and `adb get-state` returns `device`.

---

## Step 3: Push & Mount the Cert (`tmpfs` Overlay)

Since `/dev/block/dm-4` is read-only on this image, stage the existing system certs + your Burp cert in memory and mount over `/system/etc/security/cacerts`:

```bash
HASH=$(openssl x509 -inform PEM -subject_hash_old -in /tmp/burp.pem | head -1)
adb push "/tmp/${HASH}.0" /data/local/tmp/

adb shell "
  rm -rf /data/local/tmp/cacerts_tmp &&
  mkdir -p /data/local/tmp/cacerts_tmp &&
  cp /system/etc/security/cacerts/* /data/local/tmp/cacerts_tmp/ 2>/dev/null || true
  cp /data/local/tmp/${HASH}.0 /data/local/tmp/cacerts_tmp/ &&
  chown -R root:root /data/local/tmp/cacerts_tmp &&
  chmod 644 /data/local/tmp/cacerts_tmp/* &&
  mount -t tmpfs -o size=16m,mode=0755 tmpfs /system/etc/security/cacerts &&
  mv /data/local/tmp/cacerts_tmp/* /system/etc/security/cacerts/ &&
  rmdir /data/local/tmp/cacerts_tmp &&
  chcon -R u:object_r:system_security_cacerts_file:s0 /system/etc/security/cacerts 2>/dev/null || true
"

```

*(Note: On Android 14+ / API 34+, also bind-mount `/system/etc/security/cacerts` onto `/apex/com.android.conscrypt/cacerts`. On your SDK 30 image, that APEX directory does not exist, so it is skipped.)*

*Verification:*

```bash
adb shell "ls -laZ /system/etc/security/cacerts/${HASH}.0"

```

Confirm the file exists, is owned by `root:root`, has mode `-rw-r--r--`, and has the SELinux label `u:object_r:system_security_cacerts_file:s0` (not `appdomain_tmpfs`).

---

## Step 4: Set Up `adb reverse` Proxy to Burp (`127.0.0.1:8082`)

1. **In Burp Suite:** Go to **Proxy → Proxy settings** and confirm your listener is running on `127.0.0.1:8082` (or **All interfaces**, port `8082`).
2. **In your host terminal:** Forward emulator port `8082` to your host:
```bash
adb reverse tcp:8082 tcp:8082
adb reverse --list

```


3. **In the Android emulator:**
* Go to **Settings → Network & internet → Internet** (or **Wi-Fi**).
* Tap the gear icon on **AndroidWifi** → **Modify** (pencil icon).
* Set **Proxy** to **Manual**.
* Set **Proxy hostname** to `127.0.0.1` and **Proxy port** to `8082`.
* Save.



---

## Step 5: Restart Browser / Target App & Test

Processes cache their CA store at startup, so force-stop Chrome (or your target app) before testing:

```bash
adb shell "am force-stop com.android.chrome"

```

Open Chrome and visit `[https://example.com](https://example.com)`. Requests should appear in Burp's **Proxy → HTTP history** without `ERR_CERT_AUTHORITY_INVALID`.

---

## Quick Cleanup (After Testing)

To restore normal emulator networking:

```bash
adb reverse --remove tcp:8082

```

Then set **AndroidWifi → Proxy** back to **None** inside the emulator.

---

## Quick Troubleshooting Cheat Sheet

* **`su` asks for a password:** Don't use `su`. Exit back to your host terminal and run `adb root && adb shell`.
* **`bash: HASH: No such file or directory`:** Always use `${HASH}.0` after setting `HASH=...`, never literal `<HASH>.0`.
* **System certs UI is blank:** Check `adb shell "ls -laZ /system/etc/security/cacerts/9a5ba575.0"`. If the label is `u:object_r:appdomain_tmpfs:s0`, re-run `chcon -R u:object_r:system_security_cacerts_file:s0 /system/etc/security/cacerts`.
* **Works in Chrome but fails in a specific app:** The app likely uses **SSL/certificate pinning** or ignores system CAs via `network_security_config` (requires Frida/objection or patching).
* **No internet even with proxy off:** Check `adb reverse --list`, verify Wi-Fi Proxy is **None**, and test `adb shell "ping -c 2 8.8.8.8; ping -c 2 example.com"`.
