# OpenAPI and Extensions — x402

This document explains what OpenAPI is, what OpenAPI extensions are, and the x402 OpenAPI extension we use to declare blockchain payment requirements per endpoint.

## What is OpenAPI?

OpenAPI is a language-agnostic standard for describing RESTful APIs. An OpenAPI document (a.k.a. OAS) describes endpoints (paths), operations (methods), request/response schemas, authentication, and other API metadata in YAML or JSON format.

Why use OpenAPI:

- Machine-readable API contract
- Tooling ecosystem: validators, code generators, API gateways, docs
- Single source of truth for API surface

References:

- AWS API Gateway OpenAPI extensions: https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-swagger-extensions.html
- Google Cloud Endpoints OpenAPI extensions: https://docs.cloud.google.com/endpoints/docs/openapi/openapi-extensions?hl=es
- OpenAPI extensions overview: https://swagger.io/docs/specification/v3_0/openapi-extensions/
- ReadMe OpenAPI extensions guide: https://docs.readme.com/main/docs/openapi-extensions

## What are OpenAPI extensions?

OpenAPI allows implementers to add custom, vendor-specific metadata to the spec using "extension properties". These are keys that start with `x-` (for example `x-google-` or `x-amazon-`).

Extensions are useful to:

- Provide gateway or platform-specific configuration (for routing, security, quotas)
- Store implementation metadata that isn't part of the base OpenAPI spec
- Communicate deployment/runtime instructions to middleware

Key considerations when creating extensions:

- Use the `x-` prefix (required by the OpenAPI spec)
- Keep extensions descriptive and minimal
- Document the extension clearly (purpose, location in the OAS document, schema)
- Prefer namespaced keys for broader ecosystems (e.g., `x-x402-`)

## The `x-x402-payment` extension

Purpose: declare blockchain payment requirements for an operation (endpoint). Gateways and middleware read this extension and enforce payments when present.

Location: `paths.{path}.{method}.x-x402-payment`

Schema (informal):

```yaml
x-x402-payment:
  network: solana-devnet           # Required. e.g. solana-devnet, solana-mainnet, ethereum-mainnet
  scheme: exact | range            # Required. Pricing scheme
  payTo: <address>                 # Required. Address to receive payment
  feePayer: <address?>             # Optional. Address that pays on-chain fees
  asset: <token-or-mint>           # Required. Asset or token to be used
  minAmountRequired?: string       # Optional, for range
  maxAmountRequired: string        # Required. Maximum or exact amount in smallest units
  description: string              # Required. Human-facing description
  maxTimeoutSeconds?: integer      # Optional. How long the requirement is valid
```

Example (exact payment):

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

Behavior expected from gateways/middleware:

1. If the extension is present and incoming request lacks `X-Payment-x402` header → return 402 Payment Required with a `paymentRequirements` payload.
2. If header present → validate payment proof (on-chain or via facilitator) and, on success, forward the request to upstream and add `X-Payment-Valid: true` header.
3. Gateways are free to implement caching, off-chain facilitators, or direct on-chain verification as appropriate.

## Why contribute to the extension design?

OpenAPI extensions shape how gateways and integrations behave. Getting the extension design right ensures:

- Interoperability between gateways
- Predictable developer experience
- Reusable tooling and SDKs

This repository is intended as a community starting point for evolving the `x-x402-payment` extension. We expect the extension to grow (for authentication, multiple assets, pricing curves, vouchers, etc.) and invite the community to propose, discuss, and iterate.

## How to propose changes

See the project's `CONTRIBUTING.md` for the process, templates, and review criteria. In short:

1. Open an issue describing the use case and motivation
2. Propose a small, backward-compatible change as an OpenAPI fragment
3. Discuss on the issue until consensus emerges
4. Submit a PR with the updated `X402-OPENAPI-EXTENSIONS.md` and a changelog entry

## Examples and references

- `openapi/petstore-x402.yaml` contains a working example showing `x-x402-payment` in action.
- `examples/402-response.json` is a sample 402 response body that gateways may return.

---

*This file is intended as canonical documentation for the `x-x402-payment` OpenAPI extension. Keep it focused and easy to reference.*
