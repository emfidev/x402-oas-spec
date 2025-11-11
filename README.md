# X402 OpenAPI Extension

Open standard for blockchain micropayments via HTTP 402 Payment Required.

This repository defines and evolves the `x-x402-payment` OpenAPI extension, making it easy for gateways and API designers to add blockchain payment requirements to their APIs.

## Quick navigation

**New to x402?** Start here:
- `docs/` — Educational guides explaining OpenAPI and extensions

**Ready to implement?** Go to:
- `spec/` — Technical specification and working examples

**Want to contribute?** See:
- `CONTRIBUTING.md` — How to propose and discuss changes
- `.github/ISSUE_TEMPLATE/` — Templates for extension proposals

**Looking for examples?** Check:
- `examples/` — Real-world response examples
- `spec/petstore-x402.yaml` — Full working API spec

## What is X402?

X402 is an OpenAPI extension that lets API providers declare blockchain payment requirements per endpoint:

```yaml
paths:
  /premium/data:
    get:
      x-x402-payment:
        network: solana-devnet
        scheme: exact
        payTo: "4ALzeixKQvVwVX65g9Rk9n7WPBRoMwgwymFXh5EiFpU8"
        asset: "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU"
        maxAmountRequired: "1000000"
        description: "Access to premium data"
```

When a client requests a protected endpoint:
1. Server returns `402 Payment Required` with payment requirements
2. Client creates a blockchain transaction matching the requirements
3. Client retries request with payment proof in `X-Payment-x402` header
4. Server validates and returns `200 OK` with payment headers

## Community-driven evolution

This project exists so the community can define what x402 should be. You can:
- Ask questions in Issues
- Propose extensions or improvements
- Discuss trade-offs and design decisions
- Help implement in your gateway

See `CONTRIBUTING.md` for the process.

## File structure

```
x402-oas-spec/
├── README.md (you are here)
├── LICENSE (MIT)
├── CONTRIBUTING.md
│
├── docs/
│   ├── README.md (start here if new)
│   └── openapi-extensions.md (education about OpenAPI)
│
├── spec/
│   ├── README.md
│   ├── EXTENSIONS.md (formal specification)
│   ├── petstore-x402.yaml (working example)
│   └── petstore-x402.json (same in JSON)
│
├── examples/
│   ├── README.md
│   └── 402-response.json (sample response)
│
└── .github/
    └── ISSUE_TEMPLATE/
        ├── feature_request.md
        └── extension_proposal.md
```

## Next steps

1. **Understand**: Read `docs/openapi-extensions.md`
2. **Learn**: Study `spec/petstore-x402.yaml`
3. **Implement**: Use `spec/EXTENSIONS.md` to build your integration
4. **Contribute**: Open an issue with your ideas

## License

MIT — See `LICENSE`

---

**Made for the open payment web**
