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
   [https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
2. Launch **PuTTYgen** (included with PuTTY).  
3. In the **Parameters** section at the bottom, select:
   - **Type of key to generate:** `ED25519`
4. Click **Generate**, and move your mouse in the blank area to create randomness.  
5. When complete:
   - In **Key comment**, you can type something like `airman@windows`  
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
   ```bash
   ssh-keygen -t ed25519 -C "airman@macos"
