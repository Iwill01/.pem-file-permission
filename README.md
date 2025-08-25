# 🔑 Using EC2 PEM Keys on Windows

When connecting to an AWS EC2 instance with SSH, you need to set the correct permissions on your `.pem` key file. On Linux/macOS this is usually done with `chmod 400`, but on **Windows** we use `icacls` instead.

---

## ✅ Fixing `.pem` File Permissions (Windows OpenSSH)

1. Locate your `.pem` file (e.g. `C:\Users\YourUser\Downloads\my-key.pem`).
2. Open **PowerShell as Administrator**.
3. Run the following commands:

   ```powershell
   icacls "C:\Users\YourUser\Downloads\my-key.pem" /inheritance:r
   icacls "C:\Users\YourUser\Downloads\my-key.pem" /grant:r "%USERNAME%:R"
