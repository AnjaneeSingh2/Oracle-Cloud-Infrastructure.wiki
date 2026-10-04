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

<img width="1917" height="557" alt="image" src="https://github.com/user-attachments/assets/7b26af24-3d09-4d60-9fff-fc5955d30157" />
<img width="1916" height="991" alt="image" src="https://github.com/user-attachments/assets/a54df580-721a-41fb-b59b-2f658099a44f" />

2.click enter 2 or 3 times you will get the login prompt

<img width="1907" height="987" alt="image" src="https://github.com/user-attachments/assets/0182023b-7892-4c0e-9668-6cb4246cf62b" />

3.Duplicate the browser tab and keep the Cloud Shell session open. In the second tab, reboot the instance. Immediately return to the Cloud Shell console and press Esc repeatedly during startup until the GRUB boot menu appears.

<img width="1917" height="997" alt="image" src="https://github.com/user-attachments/assets/9191ffc2-1134-4780-abd6-657e566cc019" />
<img width="1525" height="927" alt="image" src="https://github.com/user-attachments/assets/58f43364-3a9c-479d-96b1-4a5f57f2ae78" />

Accessing the Correct GRUB Menu
Initially, after rebooting the instance and repeatedly pressing the Esc key, I was redirected to the GRUB command prompt (grub>) instead of the GRUB boot menu.

The grub> prompt does not allow editing the Linux boot entry required for recovery using init=/bin/bash.

The below screen shows the GRUB command prompt (grub>), which is not the menu required for SSH key recovery.
<img width="1896" height="901" alt="image" src="https://github.com/user-attachments/assets/c226947d-a547-4c32-8533-f730675f63bb" />

To access the correct GRUB boot menu, I rebooted the instance again. During the boot process, instead of continuously pressing Esc, I pressed the Up Arrow and Down Arrow keys repeatedly. This paused the automatic boot sequence and allowed me to capture the actual GRUB boot menu.

From this menu, I was able to select the Oracle Linux boot entry and press e to edit the boot configuration.

The below screen shows the actual GRUB boot menu used for troubleshooting and recovery. From this menu, the boot entry can be edited by pressing e and adding init=/bin/bash to boot into recovery mode.

<img width="1900" height="935" alt="image" src="https://github.com/user-attachments/assets/1da905a4-3c39-4c1c-8e5a-8fd2a3da7a02" />

To get this page press e
<img width="1531" height="842" alt="image" src="https://github.com/user-attachments/assets/940480f0-e55b-4efd-b5af-0a634f73c71f" />

To save click ctrl+x
<img width="1086" height="596" alt="image" src="https://github.com/user-attachments/assets/6897e16b-7add-47ba-bcdf-09d528f1e23f" />

Boot into the maintenance shell
<img width="1322" height="857" alt="image" src="https://github.com/user-attachments/assets/84c3268e-ac3c-4686-b9d1-c1c4cc3f17e8" />

Remount root as read/write

```
/usr/sbin/load_policy -i
```

```
/bin/mount -o remount,rw /
```
```
mount | grep " / "
```
```
cd ~opc/.ssh
```
```
ls -la
```

<img width="545" height="166" alt="image" src="https://github.com/user-attachments/assets/364ab8c2-0dc9-46a6-b65b-9fa1b3d0c535" />

Backup the existing key file

```
cp authorized_keys authorized_keys.bak
```

<img width="545" height="252" alt="image" src="https://github.com/user-attachments/assets/ff13b67f-ec4a-4987-ad9e-fa3f93218307" />

Generate a new RSA SSH key pair from the recovery shell using the following command:

```
ssh-keygen -t rsa -b 4096
```
<img width="876" height="425" alt="image" src="https://github.com/user-attachments/assets/364ca265-1f76-4f60-973e-e7a35a6c48a0" />

Copy the Public Key
Display and copy the newly generated public key:
```
cat /root/.ssh/id_rsa.pub
```

<img width="1896" height="130" alt="image" src="https://github.com/user-attachments/assets/1ba042e7-8415-4303-8782-f8f5f0a0c7d3" />

Backup the Existing SSH Key
Create a backup of the current authorized_keys file before replacing it with the new public key.

```
cd /home/opc/.ssh
cp authorized_keys authorized_keys.bak
mv authorized_keys authorized_keys.old
```

<img width="537" height="202" alt="image" src="https://github.com/user-attachments/assets/addb8a88-90b9-4326-ac16-c8120fedea4c" />

Update the Authorized Keys File
Replace the existing SSH public key with the newly generated public key.

```
cat /root/.ssh/id_rsa.pub > /home/opc/.ssh/authorized_keys
```
now verify

```
cat /home/opc/.ssh/authorized_keys
```

<img width="1887" height="172" alt="image" src="https://github.com/user-attachments/assets/68943b49-dbd7-411d-a28f-e89bf304bbda" />

Verify the Updated Public Key
Verify that the contents of the authorized_keys file match the newly generated public key.

The output should be identical to the contents of /root/.ssh/id_rsa.pub, confirming that the new public key has been successfully updated.

Permission Fix

```
chmod 600 /home/opc/.ssh/authorized_keys
chown opc:opc /home/opc/.ssh/authorized_keys
```

chmod 600
Sets secure permissions on the authorized_keys file so that only the owner can read and modify it.
chown opc:opc

Changes the ownership of the authorized_keys file to the opc user and group, ensuring SSH authentication works correctly for the OPC account.
verify it

```
ls -l /home/opc/.ssh
```
<img width="552" height="125" alt="image" src="https://github.com/user-attachments/assets/7a24c5d3-e6c0-43e3-b616-b291521404f2" />

Before Reboot
Run:

```
cat /root/.ssh/id_rsa
```

<img width="767" height="852" alt="image" src="https://github.com/user-attachments/assets/9dab5e49-a20a-483f-b38e-30ddf2720a61" />

Convert the Private Key to PPK Format
Open PuTTYgen and select:

Conversions → Import Key
Import the saved private key file and click Save Private Key.

Save the file as:

new-opc-key.ppk
No passphrase is required because no passphrase was configured during SSH key generation (Enter was pressed for all prompts).
This creates a new .ppk file that can be used for PuTTY authentication.
now reboot the server

```
/usr/sbin/reboot -f
```

<img width="1417" height="807" alt="image" src="https://github.com/user-attachments/assets/124e7cb1-b463-454d-9c5d-8ce4b532adbf" />

verify SSH Key Recovery
The previous PuTTY session will no longer work because it is still using the old private key.
When attempting to reconnect, you may receive an error such as:
Server refused our key
or

Key mismatch
Open a new PuTTY session and configure it to use the newly created:

privsec.ppk

Connect using the new private key to regain SSH access to the instance.
login successful with new opc private key

<img width="1282" height="595" alt="image" src="https://github.com/user-attachments/assets/56307f2f-bbf8-4bd3-bdc3-60c95a563be9" />

Note to remember :- PuTTY uses the private key for authentication, but the corresponding public key must be present in the server's authorized_keys file. During SSH authentication, the server validates the private key against the stored public key. Therefore, after generating a new key pair, I updated the authorized_keys file with the new public key and used the matching private key in PuTTY.

