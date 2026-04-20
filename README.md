# ssi.blockchainlearning.eth.limo

Static HTML timeline deployed to IPFS and synced via GitHub.

Live version: [https://ssi.blockchainlearning.eth.limo](https://ssi.blockchainlearning.eth.limo)

## Files

- `index.html`: the website page.
- `.github/workflows/deploy-ipfs.yml`: GitHub Action that pins `index.html` to IPFS using Pinata on each push to `main`.

## GitHub Setup

1. Create this repository on GitHub (if not already created):
   - [https://github.com/wstalmans1/ssi.blockchainlearning.eth.limo](https://github.com/wstalmans1/ssi.blockchainlearning.eth.limo)
2. Add repository secrets:
   - `PINATA_API_KEY`
   - `PINATA_SECRET_API_KEY`
3. Push to `main`. The workflow will run automatically.

After deployment, check the GitHub Actions run summary for:
- CID
- Gateway URL (`https://gateway.pinata.cloud/ipfs/<CID>`)

## Local Preview

Open `index.html` directly in your browser.
