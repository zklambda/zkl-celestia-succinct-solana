<p align="center">
  <img src="docs/logo.png" alt="zkλ logo" width="240">
</p>

# zk-Lokomotive Celestia demo

Web demo that stores a file on IPFS and posts its content identifier (CID) to Celestia as a blob. It is part of [zk-Lokomotive](https://github.com/zklambda/zk-lokomotive-core), codename "tantō", written from December 2024 to February 2025.

**Status:** demo. The IPFS and Celestia parts are real. The proof part is simulated, the file is not encrypted, and the inbox only exists in the sender's browser. [Watch the demo](https://screen.studio/share/POPy8fDx).

> [!WARNING]
> Run the API server only on a machine and network you trust. `src/server/celestia-api.cjs` listens on every network interface and has an endpoint that runs any shell command it receives (`/api/celestia/run-cli`).

## Architecture

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.svg">
  <img src="docs/architecture-light.svg" alt="Map of three lines between the sender's device and the recipient's device. Line 1 is the unencrypted file on IPFS, line 2 the content identifier on Celestia, line 3 the simulated proof. Solid parts are in the code, dashed parts are simulated or unfinished.">
</picture>
</p>

1. **File.** The browser uploads the original file to an IPFS node on `localhost:5001`.
2. **CID.** The API server posts the CID to Celestia with `celestia blob submit`, in the namespace `zkl-ipfs`.
3. **Proof.** The browser asks Succinct for a proof with a placeholder API key. When that fails, it builds a proof-shaped object from constants and the CID, and the page shows it as verified.

## Run it

You need Node.js and [IPFS](https://docs.ipfs.tech/install/). Allow the page to talk to your node, then start the node:

```bash
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Origin '["http://localhost:5173"]'
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Methods '["PUT", "POST"]'
ipfs daemon
```

Start the page in a second terminal and open `http://localhost:5173`:

```bash
npm install
npm run dev
```

To post to Celestia as well, you need a light node and the `celestia` command, see [CELESTIA-SETUP.md](CELESTIA-SETUP.md). Put the token of your node into `CELESTIA_AUTH_TOKEN` in `src/server/celestia-api.cjs`, keep that change out of git, and start the API server:

```bash
npm run api
```

The web app has no tests.

## Known limits

- **The file is not encrypted.** Anyone who has the CID can read it once the node shares it.
- **No SP1 proof is created or checked.** The program in `sp1-programs/zkl-file-verify` needs a library that is not in the repository, and the circuit files in `public/circuits` are empty.
- **The transaction hashes and explorer links on the page are made up.** The API server only returns a block height, and the Succinct request fails.
- **The recipient sees nothing on another machine.** The inbox is in the local storage of the sender's browser.
- **Every send posts the CID to `api.succinct.xyz`,** even with the proof option off.
- **Nothing is written to Solana.** The code for a memo transaction exists, but no page calls it.

## License

[GPL-3.0](LICENSE). The web app started from the Vite and Svelte template.
