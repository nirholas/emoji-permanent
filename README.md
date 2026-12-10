# Emoji Permanent

Emoji Permanent (the `emoji-permanent` repository) is a static browser tool that puts whatever text you type, emoji included, into a SHA-256 hashed JSON record as the `content` field, and measures that record against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/emoji-permanent/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it does not build emoji mosaics, render a grid or write anything to Solana. The code has no mosaic or drawing logic: the `render` field is the fixed label `svg-or-data-uri` and nothing is previewed. "Permanent" describes the idea; nothing in this repository is stored on chain.

## What it does

1. You edit a text box. Any text. The default is a one-line sentence that starts "A tiny monochrome artifact about being early" and ends "signed, weird, and permanent."
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`art`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and `render: "svg-or-data-uri"`, a fixed label (nothing is rendered or previewed), and `content`, your trimmed text included whole.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `emoji-permanent-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not turn text into a mosaic, render an image, preview art, write to the chain, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/emoji-permanent
cd emoji-permanent
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Emoji Permanent?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores your text in a hashed JSON object and shows how that object sizes against Solana transaction v1.

### Does it make emoji mosaics?

No. If you paste a grid of emoji, it is stored as text inside the JSON `content` string, with newlines escaped as `\n`, and the page shows that JSON. Nothing is laid out, coloured or drawn, and nothing turns an image into emoji.

### How many emoji fit in one v1 transaction?

By this tool's own heuristic (the JSON size plus a fixed 320 bytes, against 4,096), about 878 four-byte emoji such as the grinning face before the meter turns red and the part count goes to 2. Tried against the code: 878 such emoji give a 3,775-byte JSON and 879 give 3,779 bytes. Emoji made of several code points (flags, skin tones, joined sequences) take more bytes each, so fewer fit.

### Is anything stored permanently on Solana?

No. The page has no network code and sends no transaction. It prepares a JSON text that you copy or download, and writing it anywhere permanent is a separate step this repository does not perform.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `content`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/emoji-permanent&type=Date)](https://www.star-history.com/#nirholas/emoji-permanent&Date)

<!-- three.ws:growth -->
## Support the project

If emoji-permanent saves you time, **[star it on GitHub](https://github.com/nirholas/emoji-permanent)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=emoji-permanent%3A%20Hash%20text%20and%20emoji%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Femoji-permanent) · [Share on Bluesky](https://bsky.app/intent/compose?text=emoji-permanent%3A%20Hash%20text%20and%20emoji%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Femoji-permanent) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Femoji-permanent) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Femoji-permanent&t=emoji-permanent%3A%20Hash%20text%20and%20emoji%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Femoji-permanent&title=emoji-permanent%3A%20Hash%20text%20and%20emoji%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/emoji-permanent` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/emoji-permanent/issues) or [start a discussion](https://github.com/nirholas/emoji-permanent/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/emoji-permanent)](https://github.com/nirholas/emoji-permanent/graphs/contributors)

<!-- /three.ws:growth -->
