# 🆘 Lost SSH Key? Rescue Your OCI Linux Instance Without Rebuilding It

> 🗝️ *"The key is gone, but the server isn't."*

| 🏷️ Category | ⏱️ Time | 🎚️ Difficulty | 🐧 Tested On |
|:---:|:---:|:---:|:---:|
| Troubleshooting / Access Recovery | ~20 min | ⭐⭐⭐☆☆ | Oracle Linux 9.8 on OCI |

---

## ⚡ TL;DR

Open a **Serial Console** from Cloud Shell → interrupt **GRUB** → boot with **`init=/bin/bash`** → drop a **new public key** into `/home/opc/.ssh/authorized_keys` → reboot → SSH in. 🎉

---

## 🗺️ The Big Picture

```mermaid
flowchart LR
    A[😱 Private key lost] --> B[☁️ Cloud Shell:<br/>create new key pair]
    B --> C[🔌 Serial Console<br/>Connection]
    C --> D[🔄 Reboot instance]
    D --> E[📋 Interrupt GRUB]
    E --> F[🐚 init=/bin/bash<br/>root shell]
    F --> G[♻️ Swap public key<br/>in authorized_keys]
    G --> H[🔄 Reboot normally]
    H --> I[✅ SSH in with new key]
```

---

## 🧠 Why This Works

| 🧩 Concept | 📖 What it means |
|---|---|
| 🔌 **Serial Console** | An out-of-band "virtual keyboard and screen" for the VM. It works even when SSH and the network are broken. |
| 📋 **GRUB** | The bootloader. It lets you change kernel parameters for a single boot. |
| 🐚 **`init=/bin/bash`** | Tells the kernel to start Bash as process 1 instead of `systemd`. No login, no password: you get a root shell directly. |
| 🔑 **`authorized_keys`** | The list of public keys allowed to log in as a user. Whoever controls this file controls SSH access. |
| 🛡️ **SELinux** | Labels every file. If `authorized_keys` has the wrong label, `sshd` refuses to read it, even with correct permissions. |

> 🔐 **Security takeaway:** Anyone with console access to an instance can do this. That's why console connection permissions in OCI IAM should be tightly controlled.

---

## 🧾 Before You Start

- [ ] 🟢 Instance is **Running**
- [ ] 🛡️ You have IAM permission to manage **instance console connections**
- [ ] ☁️ You can open **OCI Cloud Shell**
- [ ] 🪟 (Optional) **PuTTY/PuTTYgen** if you'll connect from Windows
- [ ] 📸 (Recommended) Take a **boot volume backup** before touching a production server

---

## 🟦 Phase 1 – Create the New Key Pair (in Cloud Shell)

> 💡 **Why Cloud Shell?** The private key is created and stays on *your* side. It never has to be printed on the server's console or copied off the server.

Open **Cloud Shell** from the OCI Console header and run:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/opc-rescue-key -C "opc-rescue-$(date +%F)"
```

Press **`Enter`** at the passphrase prompts, or set one for extra safety. 🔒

Display the **public** key (you'll paste this into the server later):

```bash
cat ~/.ssh/opc-rescue-key.pub
```

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...xyz opc-rescue-2026-10-04
```

📋 Copy this single line somewhere handy.

> 🤔 **Why `ed25519`?** It's modern and fast, and its public key is one short line. That makes it easy to paste into a serial console without line-wrap mistakes.

---

## 🟩 Phase 2 – Get Into the Serial Console

<details>
<summary>🔌 <b>Step 2.1 – Launch the console connection</b> (click to expand)</summary>

```text
☰ Menu → Compute → Instances → <your instance>
   → Resources → Console connection → Launch Cloud Shell connection
```

A new Cloud Shell session opens and connects to the instance's serial port.
Press **`Enter`** a couple of times. You should see a login prompt or console output. ⌨️

</details>

<details>
<summary>🔄 <b>Step 2.2 – Reboot and catch GRUB</b></summary>

1. In the OCI Console, click **More actions → Reboot** (keep the console tab visible 👀).
2. Switch back to the console tab right away.
3. Tap **`ESC`** repeatedly until the GRUB menu appears:

```text
  Oracle Linux Server 9.8
  Advanced options for Oracle Linux Server
```

⏰ The menu only appears for a few seconds. Missed it? Just reboot again.

</details>

---

## 🟨 Phase 3 – Boot Straight Into a Root Shell

<details>
<summary>✏️ <b>Step 3.1 – Edit the kernel line</b></summary>

1. Select the **default** entry (not the rescue one) and press **`e`**.
2. Use the arrow keys to find the line that begins with **`linux`**.
3. Press **`End`** (or `Ctrl + E`) to jump to the end of that line.
4. Add a space, then:

```text
init=/bin/bash
```

Before → After:

```diff
- linux ($root)/vmlinuz-5.15.0-xxx.el9uek.x86_64 root=UUID=... ro console=ttyS0,115200
+ linux ($root)/vmlinuz-5.15.0-xxx.el9uek.x86_64 root=UUID=... ro console=ttyS0,115200 init=/bin/bash
```

5. Press **`Ctrl + X`** to boot. 🚀

> 📝 This change is **temporary**. It applies to this boot only, so nothing in GRUB is permanently modified.

</details>

<details>
<summary>🐚 <b>Step 3.2 – Prepare the shell</b></summary>

You'll land at:

```text
bash-5.1#
```

Run these three commands:

```bash
mount -o remount,rw /          # 📝 make the root filesystem writable
/usr/sbin/load_policy -i       # 🛡️ load SELinux so new files get correct labels
mount | grep " / "             # 🔍 confirm you see "rw"
```

</details>

---

## 🟧 Phase 4 – Swap the Key

```bash
cd /home/opc/.ssh

# 📦 keep the old key file for reference
mv authorized_keys authorized_keys.lost-$(date +%F)

# 🔑 paste YOUR public key from Phase 1 between the quotes
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA...xyz opc-rescue-2026-10-04" > authorized_keys

# 🔒 permissions, ownership and SELinux labels
chmod 700 /home/opc/.ssh
chmod 600 authorized_keys
chown -R opc:opc /home/opc/.ssh
restorecon -Rv /home/opc/.ssh
```

### 🔍 Sanity check

```bash
ls -lZ /home/opc/.ssh
cat /home/opc/.ssh/authorized_keys
```

✅ What "good" looks like:

| Check | Expected |
|---|---|
| Permissions | `-rw-------` |
| Owner | `opc opc` |
| SELinux label | `ssh_home_t` |
| Content | Exactly **one line**, starting with `ssh-ed25519` |

> ⚠️ **Paste tip:** If the key got split across two lines, delete the file and paste again. A broken line means a broken login.

---

## 🟥 Phase 5 – Reboot Back to Normal

```bash
sync                    # 💾 flush everything to disk
/usr/sbin/reboot -f     # 🔄 force reboot (there is no systemd to do it gracefully)
```

Let the instance boot normally. You don't need to touch GRUB this time. ☕

---

## 🟪 Phase 6 – Log In 🎉

### ☁️ From Cloud Shell (fastest)

```bash
ssh -i ~/.ssh/opc-rescue-key opc@<PUBLIC_IP>
```

### 🪟 From Windows with PuTTY

<details>
<summary>🔁 <b>Convert the key to .ppk</b></summary>

1. In Cloud Shell, download the private key: **⚙️ Cloud Shell menu → Download** → `.ssh/opc-rescue-key`
2. Open **PuTTYgen** → **Conversions → Import key** → select `opc-rescue-key`
3. Click **Save private key** → `opc-rescue-key.ppk`
4. In **PuTTY**:
   - **Session → Host Name:** `<PUBLIC_IP>`
   - **Connection → Data → Auto-login username:** `opc`
   - **Connection → SSH → Auth → Credentials → Private key file:** `opc-rescue-key.ppk`
5. Click **Open** 🚪

</details>

### 🐧 From Linux / macOS

```bash
chmod 600 opc-rescue-key
ssh -i opc-rescue-key opc@<PUBLIC_IP>
```

---

## 🧹 After You're Back In

- [ ] 🗑️ Remove the old key file once you're sure it's not needed: `rm ~/.ssh/authorized_keys.lost-*`
- [ ] 🔌 **Delete the console connection** in the OCI Console (Resources → Console connection)
- [ ] 💼 Store the new private key in a **password manager or OCI Vault**
- [ ] 👥 Add a **second admin key** or user so one lost key never locks you out again
- [ ] 📝 Record the incident in your team's runbook

---

## 🩺 Troubleshooting Clinic

| 🤒 Symptom | 🔎 Likely Cause | 💊 Cure |
|---|---|---|
| GRUB never shows | Pressed `ESC` too late | Start pressing as soon as you click Reboot |
| `Read-only file system` | Skipped the remount | `mount -o remount,rw /` |
| `Permission denied (publickey)` | Bad permissions or SELinux label | `chmod 600`, `chown opc:opc`, `restorecon -Rv /home/opc/.ssh` |
| Key works locally but not on the server | Key was pasted across 2 lines | Re-paste as one line with `echo "..." >` |
| `reboot` does nothing | No init system running | Use `reboot -f`, or reboot from the OCI Console |
| Console shows nothing at all | Session not attached yet | Press `Enter` a few times, or relaunch the connection |

---

## 📌 Command Cheat Sheet

```bash
# ── In Cloud Shell ──────────────────────────────
ssh-keygen -t ed25519 -f ~/.ssh/opc-rescue-key
cat ~/.ssh/opc-rescue-key.pub

# ── In GRUB (end of the linux line) ─────────────
init=/bin/bash          # then Ctrl + X

# ── In the recovery shell ───────────────────────
mount -o remount,rw /
/usr/sbin/load_policy -i
cd /home/opc/.ssh
mv authorized_keys authorized_keys.lost-$(date +%F)
echo "<PUBLIC_KEY>" > authorized_keys
chmod 700 . && chmod 600 authorized_keys
chown -R opc:opc /home/opc/.ssh
restorecon -Rv /home/opc/.ssh
sync && /usr/sbin/reboot -f

# ── Back in Cloud Shell ─────────────────────────
ssh -i ~/.ssh/opc-rescue-key opc@<PUBLIC_IP>
```

---

## 🎤 Interview Corner

<details>
<summary>❓ <b>Q1. The SSH key for an OCI Linux instance is lost. How do you recover access?</b></summary>

> I'd use an **OCI Serial Console Connection**. After rebooting, I interrupt **GRUB** and append **`init=/bin/bash`** to the kernel line, which boots straight into a root shell. I remount `/` read-write, load the SELinux policy, and replace `/home/opc/.ssh/authorized_keys` with a new public key that I generated beforehand. Then I fix the permissions, ownership and SELinux labels, reboot, and log in with the matching private key.

</details>

<details>
<summary>❓ <b>Q2. Why do you need to run <code>load_policy -i</code> or <code>restorecon</code>?</b></summary>

> Files created while SELinux isn't loaded can get the wrong security context. `sshd` will then refuse to read `authorized_keys`, even if the Unix permissions are correct. `restorecon` resets the file to the expected `ssh_home_t` label.

</details>

<details>
<summary>❓ <b>Q3. Is there another way to recover besides the serial console?</b></summary>

> Yes. You can **stop the instance, detach its boot volume, and attach it to a helper instance** as a data volume. Then you mount it, edit `authorized_keys`, detach it, and reattach it to the original instance. This method is useful when the console isn't usable.

</details>

<details>
<summary>❓ <b>Q4. How would you prevent this from happening again?</b></summary>

> Keep keys in a **secure vault**, have **more than one authorized admin key or user**, take regular **boot volume backups**, and restrict who can create **console connections** through IAM policies.

</details>

---

## 🏆 Outcome

✅ Regained SSH access to the `opc` user on an Oracle Linux 9.8 instance using the **OCI Serial Console + GRUB `init=/bin/bash`** method. No instance rebuild and no data loss, and the new private key never left Cloud Shell. 🎯

---

<p align="center">🛠️ Built while learning OCI • 🐧 Oracle Linux • ☁️ Oracle Cloud Infrastructure</p>