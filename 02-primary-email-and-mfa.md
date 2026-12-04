# 🔐 Securing Your Root of Trust: Primary Email & MFA

Your primary email account is the backbone of your digital identity. If an attacker controls your inbox, they can reset passwords for almost every other service you use. Work through this checklist carefully from a clean device.

---

### Step 1: Lock Down the Inbox
1. **Update your password:** Use a unique, randomly generated passphrase (at least 16+ characters) stored in a trusted password manager—or written down safely offline while you recover.
2. **Terminate all active sessions:** Go to your account's *Security* or *Devices* tab and click **"Sign out of all other sessions."** This kicks out anyone currently logged in via stolen session cookies.
3. **Inspect email forwarding & filters:**
   * Check **Forwarding settings** to ensure emails aren't silently copying to an unknown address.
   * Check **Inbox rules/filters** for hidden rules that automatically archive, delete, or redirect messages from banks, crypto exchanges, or security teams.
4. **Review recovery contact details:** Verify that your backup email address and recovery phone number actually belong to you.

### Step 2: Upgrade Multi-Factor Authentication (MFA)
Not all two-factor authentication methods offer the same protection:
* **Best (Phishing-Resistant):** Hardware Security Keys (e.g., YubiKey) or platform Passkeys. Register at least **two** hardware keys so you always have a physical backup.
* **Strong:** Time-based Authenticator Apps (e.g., Aegis, Bitwarden Authenticator, Google/Microsoft Authenticator).
* **Avoid if possible:** SMS text messages or unencrypted email codes, which are vulnerable to SIM swapping and interception.

### Step 3: Clean Up Third-Party App Permissions (OAuth)
Attackers often maintain access even after a password change by abusing connected apps ("Sign in with Google/Apple/Microsoft"):
1. Open your account's **Third-Party Apps & Services** permissions page.
2. Revoke access for any app, script, or browser extension you do not recognize or no longer actively use.

### Step 4: Store Backup Codes Safely
* Download or write down your **2FA recovery codes** on paper.
* Keep them in a secure physical spot (like a locked drawer or safe)—never leave them in your Downloads folder or email drafts.

