# Generating SSH Keys

## Purpose
The Raspberry Pi Air Player Appliance only accepts **public-key authentication** — not passwords.  
This is the same approach used by professionals because it’s both more secure and easier to automate.  

An SSH key pair consists of:
- a **private key** — stays on your computer, never shared; and  
- a **public key** — copied to the Raspberry Pi to identify you.

The appliance only allows access to users who hold the matching private key.  
This makes password-guessing attacks impossible.

---

## Key type
Use **ED25519** keys.  
They’re smaller, faster, and more secure than the older RSA keys — and easier to copy and inspect.

---

## 🪟 Windows (using PuTTYgen)

1. Download **PuTTY** if you don’t already have it:  
   <https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html>
2. Launch **PuTTYgen** (included with PuTTY).  
3. In the **Parameters** section at the bottom, select:  
   **Type of key to generate:** `ED25519`
4. Click **Generate**, and move your mouse in the blank area to create randomness.  
5. When complete:  
   - In **Key comment**, type something meaningful like `airman@windows`  
   - Optionally set a **key passphrase** (recommended).  
6. Click **Save private key** → save as `id_ed25519.ppk` in a safe place (e.g., your Documents folder).  
7. Copy the **Public key for pasting into OpenSSH authorized_keys file** (the text box at the top).  
   It begins with `ssh-ed25519` — this is what you’ll paste into the Raspberry Pi’s configuration later.

When using PuTTY to connect:
- Go to **Connection → SSH → Auth → Credentials**.  
- Browse to your saved private key file (`id_ed25519.ppk`).  
- Save your session.

---

## 🍏 macOS

1. Open **Terminal**.  
2. Run:

        ssh-keygen -t ed25519 -C "airman@macos"

3. Press **Enter** to accept the default file location:

        /Users/<your-username>/.ssh/id_ed25519

4. When prompted for a passphrase, choose one (recommended) or leave blank for key-based automation.  
5. Display your public key:

        cat ~/.ssh/id_ed25519.pub

6. Copy the entire line that starts with `ssh-ed25519` — you’ll paste this into Raspberry Pi Imager later.

---

## 🐧 Linux

1. Open a terminal.  
2. Run:

        ssh-keygen -t ed25519 -C "airman@linux"

3. Accept the default save path:

        /home/<your-username>/.ssh/id_ed25519

4. Add an optional passphrase if you wish.  
5. Display the public key:

        cat ~/.ssh/id_ed25519.pub

6. Copy the full line beginning with `ssh-ed25519`.

---

## 🧩 Add your key to the appliance image

During the imaging process in **Raspberry Pi Imager**, under:

**Edit Settings → Services → Enable SSH**, choose **“Allow public-key authentication only.”**

Paste the full contents of your public key (the `ssh-ed25519 ...` line) into the text box.  

This ensures your key is pre-installed when the appliance boots for the first time.

---

## ✅ Verify after first boot

Once the Pi is running and connected to your network, connect from your computer:

    ssh airman@<ip-address>

If the key is installed correctly, you’ll connect immediately without a password.  
That means your secure key-based authentication is working.

---

## Common mistakes and recovery

| Problem | Likely cause | Fix |
|----------|--------------|-----|
| **`Permission denied (publickey)`** | Wrong or missing key on the Pi | Re-check that you pasted the correct public key into Raspberry Pi Imager and re-image if needed. |
| **PuTTY refuses to connect** | Private key not loaded | In PuTTY, go to *Connection → SSH → Auth → Credentials* and select your `.ppk` file. |
| **Lost private key** | Deleted or misplaced | Generate a new ED25519 key pair and re-image the SD card with the new public key. |
| **Changed username or path** | SSH client can’t find the key file | Update your SSH config or PuTTY session to point to the correct key file. |

---

## Summary

- **Key type:** `ed25519`  
- **Files created:**  
  - Private key — `~/.ssh/id_ed25519` (or `id_ed25519.ppk` for PuTTY on Windows)  
  - Public key — `~/.ssh/id_ed25519.pub`  
- **Share only** the `.pub` file — never share the private key.  
- Store your private key somewhere safe and back it up securely.  

Once your key is installed, you can rebuild or redeploy the appliance without ever touching a password again.

---

*Part of the [RPi-Air Player Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project — secure, minimal, and open by design.*
