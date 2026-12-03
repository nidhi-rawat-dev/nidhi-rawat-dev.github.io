# Nidhi Rawat Portfolio

A static portfolio for Nidhi Rawat’s work in institutional IT and key account management. Open index.html to preview locally.

For GitHub Pages, add these files to the repository root. In Settings → Pages, select Deploy from a branch, then choose the main branch and / (root). All site links are relative, so the same files work on both account and project Pages URLs.

## Enable a POC download
In projects.html, replace the disabled Download ZIP button in the Application proofs of concept section with an anchor using the same btn class and the protected Cloudflare Worker URL as its href. Remove the Download unavailable message. For separate ZIPs, give each application its own name and download link. Publish only URLs that require authorization on the Worker, with no embedded credentials or tokens.
