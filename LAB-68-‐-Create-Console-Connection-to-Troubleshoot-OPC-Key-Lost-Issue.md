# 🆘 Lost SSH Key? Rescue Your OCI Linux Instance Without Rebuilding It

> 🗝️ *"The key is gone, but the server isn't."*

| 🏷️ Category | ⏱️ Time | 🎚️ Difficulty | 🐧 Tested On |
|:---:|:---:|:---:|:---:|
| Troubleshooting / Access Recovery | ~20 min | ⭐⭐⭐☆☆ | Oracle Linux 9 on OCI (`OPC_VM`) |

---

## ⚡ TL;DR

Launch a **Cloud Shell console connection** → reboot → catch the **GRUB boot menu** → add **`init=/bin/bash`** → generate a new key pair → put the **new public key** in `/home/opc/.ssh/authorized_keys` → fix permissions → reboot → log in with PuTTY using the **new private key**. 🎉

---

## 🗺️ The Big Picture

```mermaid
flowchart LR
    A[😱 Private key lost] --> B[🔌 Launch Cloud Shell<br/>console connection]
    B --> C[🔄 Reboot instance]
    C --> D[📋 Catch GRUB menu]
    D --> E[🐚 init=/bin/bash<br/>root shell]
    E --> F[🔑 Generate new key pair]
    F --> G[♻️ Replace authorized_keys]
    G --> H[🔄 Reboot normally]
    H --> I[✅ PuTTY login<br/>with new key]
```

---

## 🧠 Why This Works

| 🧩 Concept | 📖 What it means |
|---|---|
| 🔌 **Console connection** | An out-of-band "virtual keyboard and screen" for the VM. It works even when SSH and the network are broken. |
| 📋 **GRUB** | The bootloader. It lets you change kernel parameters for a single boot. |
| 🐚 **`init=/bin/bash`** | Tells the kernel to start Bash as process 1 instead of `systemd`. No login, no password: you get a root shell directly. |
| 🔑 **`authorized_keys`** | The list of public keys allowed to log in as a user. Whoever controls this file controls SSH access. |
| 🛡️ **SELinux** | Labels every file. If `authorized_keys` has the wrong label, `sshd` refuses to read it, even with correct permissions. |

> 📝 **Remember:** PuTTY authenticates with the **private** key, but the server checks it against the matching **public** key in `authorized_keys`. So after creating a new key pair, the public key goes on the server and the private key goes into PuTTY.

> 🔐 **Security takeaway:** Anyone with console access to an instance can do this. That's why console connection permissions in OCI IAM should be tightly controlled.

---

## 🧾 Before You Start

- [ ] 🟢 Instance is **Running**
- [ ] 🛡️ You have IAM permission to manage **instance console connections**
- [ ] ☁️ You can open **OCI Cloud Shell**
- [ ] 🪟 **PuTTY / PuTTYgen** installed on your Windows machine
- [ ] 📸 (Recommended) Take a **boot volume backup** before touching a production server

---

## 🟦 Phase 1 – Launch the Console Connection

**1.1** Go to **☰ Menu → Compute → Instances** and open your instance (here: `OPC_VM`).

<img width="1917" height="557" alt="Instances list showing OPC_VM" src="https://github.com/user-attachments/assets/7b26af24-3d09-4d60-9fff-fc5955d30157" />

**1.2** Open the **OS Management** tab → **Console connection** → click **Launch Cloud Shell connection**.

<img width="1916" height="991" alt="OS Management tab, Launch Cloud Shell connection" src="https://github.com/user-attachments/assets/a54df580-721a-41fb-b59b-2f658099a44f" />

**1.3** Cloud Shell opens and connects to the serial console. Press **`Enter`** 2–3 times until you see the login prompt. ⌨️

<img width="1907" height="987" alt="Cloud Shell console connection showing login prompt" src="https://github.com/user-attachments/assets/0182023b-7892-4c0e-9668-6cb4246cf62b" />

---

## 🟩 Phase 2 – Reboot and Catch the GRUB Menu

**2.1** 🗂️ **Duplicate the browser tab** so the Cloud Shell console stays open in the first tab.

**2.2** In the second tab, open the instance → **Actions → Reboot**. Tick **Force reboot** and confirm.

<img width="1917" height="997" alt="Actions menu, Reboot" src="https://github.com/user-attachments/assets/9191ffc2-1134-4780-abd6-657e566cc019" />
<img width="1525" height="927" alt="Reboot instance dialog with force reboot ticked" src="https://github.com/user-attachments/assets/58f43364-3a9c-479d-96b1-4a5f57f2ae78" />

**2.3** Switch back to the Cloud Shell tab **immediately** and interrupt the boot.

> ⚠️ **Gotcha I hit: `grub>` prompt instead of the menu**
>
> Pressing **`Esc`** repeatedly dropped me at the **GRUB command prompt (`grub>`)**. This prompt **can't** be used to edit the boot entry, so it's not what you want:
>
> <img width="1896" height="901" alt="GRUB command prompt (wrong screen)" src="https://github.com/user-attachments/assets/c226947d-a547-4c32-8533-f730675f63bb" />
>
> ✅ **Fix:** Reboot again, and this time press the **`↑` / `↓` arrow keys** repeatedly instead of `Esc`. This pauses the countdown and shows the real **GRUB boot menu**.

This is the correct GRUB boot menu:

<img width="1900" height="935" alt="GRUB boot menu (correct screen)" src="https://github.com/user-attachments/assets/1da905a4-3c39-4c1c-8e5a-8fd2a3da7a02" />

---

## 🟨 Phase 3 – Boot Straight Into a Root Shell

**3.1** Select the default **Oracle Linux** entry and press **`e`** to edit it.

<img width="1531" height="842" alt="GRUB edit screen" src="https://github.com/user-attachments/assets/940480f0-e55b-4efd-b5af-0a634f73c71f" />

**3.2** Move to the line that starts with **`linux`**, go to the end of it (`End` or `Ctrl + E`), add a space and type:

```text
init=/bin/bash
```

**3.3** Press **`Ctrl + X`** to boot. 🚀

<img width="1086" height="596" alt="init=/bin/bash added to the linux line" src="https://github.com/user-attachments/assets/6897e16b-7add-47ba-bcdf-09d528f1e23f" />

> 📝 This change is **temporary**. It applies to this boot only, so GRUB is not permanently modified.

**3.4** You land in the maintenance shell (`bash-5.1#`) as root.

<img width="1322" height="857" alt="Maintenance root shell" src="https://github.com/user-attachments/assets/84c3268e-ac3c-4686-b9d1-c1c4cc3f17e8" />

**3.5** Load SELinux and make the root filesystem writable:

```bash
/usr/sbin/load_policy -i        # 🛡️ load SELinux so new files get correct labels
/bin/mount -o remount,rw /      # 📝 make / writable
mount | grep " / "              # 🔍 confirm you see "rw"
cd /home/opc/.ssh
ls -la
```

<img width="545" height="166" alt="Remount and list .ssh directory" src="https://github.com/user-attachments/assets/364ab8c2-0dc9-46a6-b65b-9fa1b3d0c535" />

---

## 🟧 Phase 4 – Create a New Key Pair and Swap the Key

**4.1** 📦 Back up the existing key file:

```bash
cp authorized_keys authorized_keys.bak
```

<img width="545" height="252" alt="Backup authorized_keys" src="https://github.com/user-attachments/assets/ff13b67f-ec4a-4987-ad9e-fa3f93218307" />

**4.2** 🔑 Generate a new RSA key pair (press **`Enter`** at every prompt, so no passphrase):

```bash
ssh-keygen -t rsa -b 4096
```

<img width="876" height="425" alt="ssh-keygen output" src="https://github.com/user-attachments/assets/364ca265-1f76-4f60-973e-e7a35a6c48a0" />

This creates `/root/.ssh/id_rsa` (private) and `/root/.ssh/id_rsa.pub` (public). View the public key:

```bash
cat /root/.ssh/id_rsa.pub
```

<img width="1896" height="130" alt="New public key" src="https://github.com/user-attachments/assets/1ba042e7-8415-4303-8782-f8f5f0a0c7d3" />

**4.3** ♻️ Move the old file aside and write the new public key into `authorized_keys`:

```bash
cd /home/opc/.ssh
mv authorized_keys authorized_keys.old
cat /root/.ssh/id_rsa.pub > /home/opc/.ssh/authorized_keys
```

<img width="537" height="202" alt="Move old authorized_keys aside" src="https://github.com/user-attachments/assets/addb8a88-90b9-4326-ac16-c8120fedea4c" />

**4.4** 🔍 Verify. The output must be **identical** to `/root/.ssh/id_rsa.pub`:

```bash
cat /home/opc/.ssh/authorized_keys
```

<img width="1887" height="172" alt="authorized_keys now contains the new public key" src="https://github.com/user-attachments/assets/68943b49-dbd7-411d-a28f-e89bf304bbda" />

**4.5** 🔒 Fix permissions, ownership and SELinux labels:

```bash
chmod 700 /home/opc/.ssh
chmod 600 /home/opc/.ssh/authorized_keys
chown -R opc:opc /home/opc/.ssh
restorecon -Rv /home/opc/.ssh
ls -lZ /home/opc/.ssh
```

| Command | Why |
|---|---|
| `chmod 600` | Only the owner can read/write `authorized_keys`. `sshd` rejects keys that are readable by others. |
| `chown opc:opc` | The file must belong to the `opc` user, or SSH login for `opc` fails. |
| `restorecon` | Resets the SELinux label to `ssh_home_t` so `sshd` is allowed to read it. |

<img width="552" height="125" alt="Permissions verified" src="https://github.com/user-attachments/assets/7a24c5d3-e6c0-43e3-b616-b291521404f2" />

✅ What "good" looks like:

| Check | Expected |
|---|---|
| Permissions | `-rw-------` |
| Owner | `opc opc` |
| SELinux label | `ssh_home_t` |
| Content | Exactly **one line**, starting with `ssh-rsa` |

---

## 🟥 Phase 5 – Copy the Private Key, Then Reboot

**5.1** Print the **private** key and copy all of it, **including** the `-----BEGIN ... -----` and `-----END ... -----` lines:

```bash
cat /root/.ssh/id_rsa
```

<img width="767" height="852" alt="Private key printed on the console" src="https://github.com/user-attachments/assets/9dab5e49-a20a-483f-b38e-30ddf2720a61" />

Paste it into a text file on your laptop, e.g. `new-opc-key` (no extra spaces or blank lines).

**5.2** 🔁 Convert it for PuTTY: open **PuTTYgen → Conversions → Import key** → select `new-opc-key` → **Save private key** → `new-opc-key.ppk`.
No passphrase is needed because none was set during `ssh-keygen`.

**5.3** 🧹 Remove the key pair from the server, since the private key should not stay on the instance:

```bash
rm -f /root/.ssh/id_rsa /root/.ssh/id_rsa.pub
```

**5.4** 🔄 Flush to disk and reboot (there is no `systemd`, so a plain `reboot` won't work):

```bash
sync
/usr/sbin/reboot -f
```

<img width="1417" height="807" alt="Instance rebooting" src="https://github.com/user-attachments/assets/124e7cb1-b463-454d-9c5d-8ce4b532adbf" />

Let the instance boot normally. You don't need to touch GRUB this time. ☕

---

## 🟪 Phase 6 – Log In with the New Key 🎉

The old PuTTY session still uses the **old** private key, so it fails with `Server refused our key`.

Open a **new** PuTTY session:

- **Session → Host Name:** `<PUBLIC_IP>`
- **Connection → Data → Auto-login username:** `opc`
- **Connection → SSH → Auth → Credentials → Private key file:** `new-opc-key.ppk`
- Click **Open** 🚪

✅ Login successful with the new `opc` private key:

<img width="1282" height="595" alt="Successful PuTTY login as opc" src="https://github.com/user-attachments/assets/56307f2f-bbf8-4bd3-bdc3-60c95a563be9" />

---

## 💡 Better Practice: Generate the Key in Cloud Shell

In this lab the key pair was generated **on the server** and the private key was printed on the console. That works, but the private key passes through the console screen. A safer option:

```bash
# In Cloud Shell (before Phase 2)
ssh-keygen -t ed25519 -f ~/.ssh/opc-rescue-key
cat ~/.ssh/opc-rescue-key.pub        # copy this one line

# In the recovery shell (instead of steps 4.2–4.3)
echo "<PASTE_PUBLIC_KEY>" > /home/opc/.ssh/authorized_keys

# After reboot, from Cloud Shell
ssh -i ~/.ssh/opc-rescue-key opc@<PUBLIC_IP>
```

The private key never leaves Cloud Shell. For PuTTY, download it from Cloud Shell (**⚙️ menu → Download**) and convert it with PuTTYgen.

---

## 🧹 After You're Back In

- [ ] 🗑️ Remove old key files once you're sure they're not needed: `rm ~/.ssh/authorized_keys.bak ~/.ssh/authorized_keys.old`
- [ ] 🔌 **Delete the console connection** (OS Management → Console connection)
- [ ] 💼 Store the new private key in a **password manager or OCI Vault**
- [ ] 👥 Add a **second admin key** or user so one lost key never locks you out again

---

## 🩺 Troubleshooting Clinic

| 🤒 Symptom | 🔎 Likely Cause | 💊 Cure |
|---|---|---|
| Landed at `grub>` prompt | `Esc` pressed during boot | Reboot and press `↑` / `↓` instead |
| GRUB never shows | Interrupted too late | Duplicate the tab, reboot, and switch back immediately |
| `Read-only file system` | Skipped the remount | `/bin/mount -o remount,rw /` |
| `Server refused our key` | Old `.ppk` still selected, or bad permissions/label | Use `new-opc-key.ppk`; re-run `chmod 600`, `chown`, `restorecon` |
| PuTTYgen can't import the key | Private key copied incompletely | Copy again, including the BEGIN/END lines |
| `reboot` does nothing | No init system running | Use `/usr/sbin/reboot -f`, or reboot from the OCI Console |
| Console shows nothing | Session not attached yet | Press `Enter` a few times, or relaunch the connection |

---

## 📌 Command Cheat Sheet

```bash
# ── In GRUB (end of the linux line) ─────────────
init=/bin/bash          # then Ctrl + X

# ── In the recovery shell ───────────────────────
/usr/sbin/load_policy -i
/bin/mount -o remount,rw /
cd /home/opc/.ssh
cp authorized_keys authorized_keys.bak
ssh-keygen -t rsa -b 4096
mv authorized_keys authorized_keys.old
cat /root/.ssh/id_rsa.pub > /home/opc/.ssh/authorized_keys
chmod 700 /home/opc/.ssh && chmod 600 /home/opc/.ssh/authorized_keys
chown -R opc:opc /home/opc/.ssh
restorecon -Rv /home/opc/.ssh
cat /root/.ssh/id_rsa          # copy → PuTTYgen → .ppk
rm -f /root/.ssh/id_rsa /root/.ssh/id_rsa.pub
sync && /usr/sbin/reboot -f
```

---

## 🎤 Interview Corner

<details>
<summary>❓ <b>Q1. The SSH key for an OCI Linux instance is lost. How do you recover access?</b></summary>

> I'd use an **OCI console connection**. After rebooting, I interrupt **GRUB** and append **`init=/bin/bash`** to the kernel line, which boots straight into a root shell. I remount `/` read-write, load the SELinux policy, and replace `/home/opc/.ssh/authorized_keys` with a new public key. Then I fix permissions, ownership and SELinux labels, reboot, and log in with the matching private key.

</details>

<details>
<summary>❓ <b>Q2. Why do you need to run <code>load_policy -i</code> or <code>restorecon</code>?</b></summary>

> Files created while SELinux isn't loaded can get the wrong security context. `sshd` will then refuse to read `authorized_keys`, even if the Unix permissions are correct. `restorecon` resets the file to the expected `ssh_home_t` label.

</details>

<details>
<summary>❓ <b>Q3. Is there another way to recover besides the console connection?</b></summary>

> Yes. **Stop the instance, detach its boot volume, and attach it to a helper instance** as a data volume. Mount it, edit `authorized_keys`, then detach it and reattach it to the original instance. Useful when the console isn't usable.

</details>

<details>
<summary>❓ <b>Q4. How would you prevent this from happening again?</b></summary>

> Keep keys in a **secure vault**, have **more than one authorized admin key or user**, take regular **boot volume backups**, and restrict who can create **console connections** through IAM policies.

</details>

---

## 🏆 Outcome

✅ Regained SSH access to the `opc` user on `OPC_VM` (Oracle Linux 9) using an **OCI console connection + GRUB `init=/bin/bash`**. No instance rebuild and no data loss. 🎯

---

<p align="center">🛠️ Built while learning OCI • 🐧 Oracle Linux • ☁️ Oracle Cloud Infrastructure</p>
