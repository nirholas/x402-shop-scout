# Raw HTTP walkthrough — x402-shop-scout

The full 402 → pay → 200 flow with nothing but `curl`. Start the server first:

```bash
npm run dev   # http://localhost:4022
```

## 0. Free routes need no payment

```bash
curl -s http://localhost:4022/health
curl -s http://localhost:4022/.well-known/x402
```

## 1. Ask without paying → `402`

```bash
curl -i 'http://localhost:4022/search?q=nintendo%20switch%20oled'
```

```http
HTTP/1.1 402 Payment Required
Content-Type: application/json
PAYMENT-REQUIRED: eyJ4NDAyVmVyc2lvbiI6Miwi…
```

The `PAYMENT-REQUIRED` header is the base64 of the same object the body carries:

```json
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "http://localhost:4022/search",
    "description": "Live eBay marketplace listings for a search term",
    "mimeType": "application/json",
    "serviceName": "x402-shop-scout"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:84532",
      "amount": "2000",
      "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
      "payTo": "0x40252CFDF8B20Ed757D61ff157719F33Ec332402",
      "maxTimeoutSeconds": 120,
      "extra": {
        "name": "USDC",
        "version": "2"
      }
    },
    {
      "scheme": "exact",
      "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1",
      "amount": "2000",
      "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",
      "payTo": "WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW",
      "maxTimeoutSeconds": 120,
      "extra": {
        "feePayer": "<the facilitator's fee payer>"
      }
    }
  ],
  "extensions": { "bazaar": { "info": { "input": { … }, "output": { … } }, "schema": { … } } }
}
```

**Both rails, one challenge.** Pick either entry:

- the `eip155:84532` (Base Sepolia) entry → sign an EIP-3009 USDC authorization
- the `solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` (Solana Devnet) entry → sign an SPL `transferChecked`

Networks are CAIP-2 ids. With `NETWORK=base` they are `eip155:8453` (Base) and
`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` (Solana mainnet).

`amount` is in USDC atomic units (6 decimals), so `"2000"` = `$0.002`.

## 2a. Pay on Base (EVM)

The EIP-3009 signature is produced by your wallet, so this step isn't a `curl`. The payload you base64-encode into `PAYMENT-SIGNATURE` is an x402 v2 `PaymentPayload` that echoes the entry you picked in `accepted`:

```json
{
  "x402Version": 2,
  "resource": { "url": "http://localhost:4022/search", … },
  "accepted": { <the eip155:84532 entry from accepts> },
  "payload": {
    "signature": "0x…",
    "authorization": {
      "from": "0xYourWallet",
      "to": "0x40252CFDF8B20Ed757D61ff157719F33Ec332402",
      "value": "2000",
      "validAfter": "0",
      "validBefore": "1893456000",
      "nonce": "0x…"
    }
  }
}
```

```bash
PAYMENT=$(printf '%s' "$PAYLOAD_JSON" | base64 -w0)
```

In practice let [`@x402/fetch`](https://www.npmjs.com/package/@x402/fetch) build it — see [`agent-client.ts`](agent-client.ts).

## 2b. Pay on Solana

Solana wallets sign serialized transactions, so the server builds one:

```bash
# Save the Solana accept from step 1 (feePayer is whatever the 402 carried)
ACCEPT='{"scheme":"exact","network":"solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1","amount":"2000","asset":"4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU","payTo":"WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW","maxTimeoutSeconds":120,"extra":{"feePayer":"FEE_PAYER_FROM_THE_402"}}'

# Build the unsigned transfer
curl -s -X POST 'http://localhost:4022/api/x402-checkout?action=prepare' \
  -H 'content-type: application/json' \
  -d "{\"accept\": $ACCEPT, \"buyer\": \"YOUR_BASE58_PUBKEY\"}"
# → { "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1", "tx_base64": "…", "recent_blockhash": "…" }

# …sign tx_base64 in your wallet, then wrap it…
curl -s -X POST 'http://localhost:4022/api/x402-checkout?action=encode' \
  -H 'content-type: application/json' \
  -d "{\"accept\": $ACCEPT, \"signed_tx_base64\": \"SIGNED_TX\", \"resource_url\": \"http://localhost:4022/search\"}"
# → { "x_payment": "…" }   (an x402 v2 payload: send it as PAYMENT-SIGNATURE)
PAYMENT='<the x_payment value>'
```

The `feePayer` is the facilitator's fee payer: it pays the SOL network fee, so you only need USDC.

## 3. Retry with the header → `200`

```bash
curl -sD - -H "PAYMENT-SIGNATURE: $PAYMENT" \
  'http://localhost:4022/search?q=sony%20wh-1000xm5&limit=2'
```

```http
HTTP/1.1 200 OK
PAYMENT-RESPONSE: eyJzdWNjZXNzIjp0cnVlLCJ0cmFuc2FjdGlvbiI6…
```

```json
{
  "source": "fixture",
  "query": "sony wh-1000xm5",
  "count": 2,
  "listings": [
    {
      "itemId": "v1|120003|0",
      "title": "Sony WH1000XM5 - broken headband, works with tape",
      "price": {
        "value": 119,
        "currency": "USD"
      },
      "condition": "For parts or not working",
      "seller": {
        "username": "parts_bin_pete",
        "feedbackPercentage": 94.9,
        "feedbackScore": 812
      },
      "buyingOption": "AUCTION",
      "shipping": {
        "cost": 12.4,
        "currency": "USD",
        "type": "STANDARD"
      },
      "location": "Tulsa, OK",
      "itemWebUrl": "https://www.ebay.com/itm/120003",
      "imageUrl": null
    },
    {
      "itemId": "v1|120002|0",
      "title": "Sony WH-1000XM5 Headphones Silver - Open Box, complete",
      "price": {
        "value": 219.99,
        "currency": "USD"
      },
      "condition": "Open box",
      "seller": {
        "username": "bigbox_returns",
        "feedbackPercentage": 98.2,
        "feedbackScore": 31005
      },
      "buyingOption": "FIXED_PRICE",
      "shipping": {
        "cost": 0,
        "currency": "USD",
        "type": "FREE"
      },
      "location": "Reno, NV",
      "itemWebUrl": "https://www.ebay.com/itm/120002",
      "imageUrl": null
    }
  ],
  "payment": {
    "success": true,
    "rail": "evm",
    "network": "eip155:84532",
    "transaction": null,
    "payer": "0xA11ce…",
    "amount": "2000",
    "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
    "resource": "http://localhost:4022/search"
  }
}
```

Decode the receipt header:

```bash
echo "$RESPONSE_HEADER" | base64 -d
# {"success":true,"transaction":"0x…","network":"eip155:84532","payer":"0x…"}
```

The body's `payment` field has the rail, network, payer, amount and asset. The server verifies the payment, runs the route, and settles only if it answered below 400, so a bad request, an unknown item or an eBay error costs nothing.

## Other routes

### `GET /deal-check/:itemId` — $0.002

```bash
curl -s -H "PAYMENT-SIGNATURE: $PAYMENT" 'http://localhost:4022/deal-check/v1%7C120002%7C0'
```

## Errors you may hit

| Body `error` | HTTP | Fix |
|---|---|---|
| `missing_query` | 400 | `GET /search` called without `?q=` |
| `missing_item_id` | 400 | `GET /deal-check/` called with no item id |
| `item_not_found` | 404 | The item id does not exist in the active corpus |
| `upstream_error` | 502 | The eBay API rejected the request or was unreachable |
| `facilitator_unreachable` | 502 | The facilitator is down or unreachable — retry; you were not charged |
| (402 with a settlement error) | 402 | The payment verified but did not settle; you were not charged and got no artifact |
