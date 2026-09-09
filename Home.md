# Bitcoin Lightning CLINK Plugin for Vendure

Accept Bitcoin Lightning payments in your Vendure store via the [CLINK protocol](https://github.com/nicokosi/clink) — Nostr-native static payment codes.

## Features

- **CLINK Protocol**: Nostr-native payment codes (noffer format)
- **BTC Price Oracle**: Real-time conversion via CoinGecko, Kraken, or custom providers
- **Per-Channel Config**: Separate Nostr keys and relays per channel
- **HTTP Webhook Fallback**: For wallets without Nostr support
- **Storefront Component**: React component with relay info display

## Quick Start

```bash
npm install vendure-plugin-bitcoin-lightning-via-clink
```

```ts
import { ClinkPlugin } from 'vendure-plugin-bitcoin-lightning-via-clink';

export const config = {
  plugins: [
    ClinkPlugin.init({
      relays: ['wss://relay.damus.io'],
      webhookSecret: 'your-secure-random-hex',
      network: 'mainnet',
      oracle: {
        provider: 'coingecko',
        cacheTtlMs: 60000,
        fallbackProviders: ['kraken'],
      },
    }),
  ],
};
```

> **Note**: `webhookSecret` is required when using the HTTP webhook fallback. Generate with: `openssl rand -hex 32`

## Documentation

- [Installation](1.-Installation)
- [Configuration](2.-Configuration)
- [Merchant Guide](3.-Merchant-Guide)
- [Customer Guide](4.-Customer-Guide)
- [API Reference](5.-API-Reference)

## Links

- [GitHub Repository](https://github.com/WoompaLoompa/vendure-clink)
- [npm Package](https://www.npmjs.com/package/vendure-plugin-bitcoin-lightning-via-clink)
- [CLINK Protocol](https://github.com/nicokosi/clink)

## Conversations
- In this repo: https://github.com/WoompaLoompa/vendure-clink/discussions
- In Vendure GH forum: https://github.com/vendurehq/vendure/discussions/5019
- In Vendure Discord: https://discord.com/channels/1100672177260478564/1529747875364474921
- In SN announcement: https://stacker.news/items/1534577/r/06bc1a977d