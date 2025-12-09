HTTPS and Voice Support (local & LAN)

Goal: enable secure context so Web Speech API (STT) works from LAN IPs and Google Maps sense a secure origin.

Two recommended options:

A) mkcert (recommended, local trusted certificate)
- Install mkcert: https://github.com/FiloSottile/mkcert
  - Windows (Chocolatey): `choco install mkcert` (or download binary)
  - macOS (Homebrew): `brew install mkcert` and `brew install nss` (if using Firefox)
- Install local CA (one-time): `mkcert -install`
- Create certificate for your LAN IP and localhost (run from project root):
  - `mkcert 127.0.0.1 localhost 172.16.49.204`  (replace `172.16.49.204` with your machine's LAN IP)
  - This produces two files: `172.16.49.204+2.pem` and `172.16.49.204+2-key.pem` (filenames may vary)
- Rename/copy them to the project root for the script:
  - `copy 172.16.49.204+2.pem cert.pem`
  - `copy 172.16.49.204+2-key.pem key.pem`
- Start HTTPS server (uses files `cert.pem` and `key.pem`):
```powershell
npm run start:https
```
- Open in Chrome (on the same machine): `https://172.16.49.204:8443` — the certificate will be trusted by your system because mkcert installed the CA.
- Now Web Speech APIs and Google Maps geolocation should work over LAN.

B) ngrok (quick HTTPS tunnel, public URL)
- Install ngrok and optionally sign up for an auth token (free tier works for short tests): https://ngrok.com/
- Start the local server on localhost:8080 if not already:
```powershell
npm run start:http
```
- In another terminal run (example):
```powershell
ngrok http 8080
```
- ngrok will provide an HTTPS URL (like `https://abcd-1234.ngrok.io`) — open that in Chrome on the remote device. The origin is secure (ngrok provides a valid cert) so voice features will work.

Notes:
- If you use ngrok, your site will be accessible publicly (unless using a paid feature). Use only for testing.
- If you use mkcert, follow its docs to install and trust the local CA; then generate certs for any hostnames / IPs you need.
- After creating cert.pem/key.pem you can use `npm run start:https` to serve on port 8443 with HTTPS.

If you want, I can:
- Attempt to generate a self-signed cert automatically (not trusted) and start HTTPS (won't enable STT in Chrome for LAN because Chrome needs trusted cert).
- Walk you step-by-step through installing `mkcert` and generating the certs and then start HTTPS here.
- Use ngrok for a quick, trusted HTTPS URL (I can show the commands and help run it if you have ngrok installed).

Which method do you prefer? If you want, I can proceed to guide and automate `mkcert` steps now.