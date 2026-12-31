# Security Policy

## Reporting a vulnerability
Please do not open a public issue for vulnerabilities that could expose
camera credentials, allow unauthenticated viewing, or bypass login.

Contact the maintainer privately through GitHub first, with:
- affected version/commit
- recorder/camera model and firmware (no IPs or passwords)
- steps to reproduce with redacted logs

## Deployment guidance
- Run on a trusted LAN or behind a VPN; do not port-forward the VMS or
  recorders directly to the internet.
- Use a view-only recorder account where possible.
- Change all default passwords and keep recorder firmware updated.
- Never commit `.env` files, credentials, or recorder IPs to this repo.
