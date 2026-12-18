# DeliveryVerdict App

Frontend demo for **DeliveryVerdict v2**, a GenLayer Intelligent Contract that
adjudicates delivery disputes with a full case lifecycle:
`OPEN → EVIDENCE → READY → RULED → APPEALED → FINAL`.

Built for the GenLayer Builder program, **Projects** category (frontend app).

## Live demo

- GitHub Pages: https://reksim.github.io/deliveryverdict-app/
- Contract (GenLayer Studio, chain 61999):
  `0xe732042D02779afDd109878EFC3260Be73015b21`
- Explorer: https://explorer-studio.genlayer.com/address/0xe732042D02779afDd109878EFC3260Be73015b21
- Contract source: https://github.com/reksim/genlayer-delivery-verdict

## What the page shows

- The case lifecycle and the six written adjudication rules enforced by the
  contract and the validator prompt (burden of proof; tracking matching the
  order address → release; no proof of shipment / wrong city → refund;
  silent by deadline → loses; shared fault → split).
- **Case 0 proof, end to end:** opened, both evidence submissions, `judge`
  returned **refund** under rule 3 (delivery to Surabaya, order address in
  Bandung), seller appealed with carrier GPS/photo proof, final ruling
  **release** under rule 2. Readable on-chain via `get_case(0)`.
  - Judge tx: `0xf8528f73af0627bd71b51cc426465c860ba95a772dd83ea8ddd0c5e448950611`
  - Appeal judge tx: `0x1090b455d29188320c6727c82a52fb95d14c59684f021ec1dc8f53615a127bee`
- Demo forms mirroring `open_case`, `submit_evidence`, `judge`, and `appeal`.
  The page is read-only by default and **never asks for a private key**;
  wallet connection is optional via the visitor's own browser provider.
  Real calls are executed in [GenLayer Studio](https://studio.genlayer.com)
  with the visitor's own testnet wallet (fees use test tokens).

## Run locally

No build step. Either open `index.html` in a browser, or:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Stack

Single static `index.html` (HTML/CSS/JS, no dependencies), mobile-friendly.
