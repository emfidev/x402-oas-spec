# x402 OpenAPI Extensions Standard

This document defines the standard OpenAPI extensions for the x402 protocol, agnostic of the API Gateway implementation.

## Version

**Current Version:** 1.0
**Date:** 2024-11-10

## Objective

Define a standard OpenAPI extension (`x-x402-payment`) to specify **blockchain payment requirements per endpoint**.

This extension must be implementable in any API Gateway via plugins/middlewares.

**Important:** Routing to upstream backends is NOT part of the x402 protocol. Each gateway must use its own native extensions to configure routing.

---

## Defined Extensions

### 1. `x-x402-version` (Info Level)

**Location:** `info.x-x402-version`
**Type:** `string`
**Description:** Version of the x402 protocol used in this API.

**Example:**
```yaml
info:
  title: My API
  version: 1.0.0
  x-x402-version: "1.0"
```

---

### 2. `x-x402-payment` (Operation Level)

**Location:** `paths.{path}.{method}.x-x402-payment`
**Type:** `object`
**Description:** Blockchain payment requirements to access this endpoint.

**If this extension is present on an endpoint, the gateway middleware MUST require payment for that endpoint.**

**Properties:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `network` | string | Yes | Blockchain network (`solana-mainnet`, `solana-devnet`, `ethereum-mainnet`, etc.) |
| `scheme` | string | Yes | Payment scheme: `exact` (exact amount) or `range` (amount range) |
| `payTo` | string | Yes | Payment recipient address |
| `feePayer` | string | Optional | Address that pays network fees |
| `asset` | string | Yes | Token/asset address to pay with |
| `maxAmountRequired` | string | Yes | Maximum required amount (in token's smallest units) |
| `minAmountRequired` | string | Optional | Minimum amount (only for `scheme: range`) |
| `description` | string | Yes | Payment description for the user |

**Example - Exact Payment:**
```yaml
paths:
  /premium/content:
    get:
      # ✅ Only the x402 extension
      x-x402-payment:
        network: solana-devnet
        scheme: exact
        payTo: 4ALzeixKQvVwVX65g9Rk9n7WPBRoMwgwymFXh5EiFpU8
        feePayer: 4ALzeixKQvVwVX65g9Rk9n7WPBRoMwgwymFXh5EiFpU8
        asset: 4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU
        maxAmountRequired: "1000000"
        description: Access to premium content

      # ✅ Standard OpenAPI documentation
      responses:
        '402':
          $ref: '#/components/responses/PaymentRequired'
```

**Example - Payment Range:**
```yaml
paths:
  /api/query:
    post:
      x-x402-payment:
        network: solana-mainnet
        scheme: range
        payTo: 7xK...xyz
        asset: EPjF...abc
        minAmountRequired: "100000"
        maxAmountRequired: "10000000"
        description: Pay what you want for API query

      responses:
        '402':
          $ref: '#/components/responses/PaymentRequired'
```

**Implementation per Gateway:**
- **Tyk**: Custom JavaScript middleware that reads `config_data.paths[path][method]['x-x402-payment']`
- **Kong**: Lua plugin that reads the configuration from the OAS
- **WSO2**: Mediation sequence that processes the extension
- **AWS API Gateway**: Lambda Authorizer that reads the spec

---

## Processing Flow

```
1. Client makes request without X-Payment-x402 header
   ↓
2. Gateway intercepts and checks if endpoint has x-x402-payment
   ↓
3. If x-x402-payment exists:
   a) No header → Returns 402 with paymentRequirements
   b) Header present → Verifies with facilitator
      - Valid → Continues to upstream
      - Invalid → Returns 402 with error
   ↓
4. Gateway routes to upstream backend (gateway-specific config)
   ↓
5. Response to client with X-Payment-* headers
```

---

## 402 Payment Required Response

When an endpoint requires payment and none is provided, the gateway must return:

**Status:** `402 Payment Required`
**Content-Type:** `application/json`

**Body:**
```json
{
  "error": "Payment Required",
  "message": "This resource requires a valid X402 payment",
  "x402Version": 1,
  "paymentRequirements": {
    "scheme": "exact",
    "network": "solana-devnet",
    "description": "Access to premium content",
    "payTo": "4ALzeixKQvVwVX65g9Rk9n7WPBRoMwgwymFXh5EiFpU8",
    "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",
    "maxAmountRequired": "1000000",
    "maxTimeoutSeconds": 60
  },
  "instructions": {
    "step1": "Sign a transaction with your wallet",
    "step2": "Include the signed payment in the 'X-Payment-x402' header",
    "headerExample": "X-Payment-x402: {\"transaction\":\"base58_tx\",\"network\":\"solana-devnet\"}"
  }
}
```

---

## Request Headers

### `X-Payment-x402`

**Type:** JSON string
**Description:** Payment proof signed by the client

**Structure:**
```json
{
  "transaction": "base58_encoded_signed_transaction",
  "network": "solana-devnet",
  "version": 1
}
```

---

## Response Headers

When a payment is valid, the gateway must include:

| Header | Description | Example |
|--------|-------------|---------|
| `X-Payment-Valid` | Whether the payment was valid | `true` |
| `X-Payment-Tx` | Transaction signature | `5xG7h...` |
| `X-Payment-Network` | Blockchain network used | `solana-devnet` |
| `X-Payment-Payer` | Payer address | `7xKpQ8s...` |

---

## Implementation per Gateway

### Tyk Gateway

```javascript
// middleware/x402_payment.js
var config = request.Config.config_data;
var pathConfig = config.paths[request.URL];

if (pathConfig && pathConfig[method]["x-x402-payment"]) {
  var payment = pathConfig[method]["x-x402-payment"];
  // Validate payment with facilitator
  // If invalid, return 402
  // If valid, continue
}

// Routing to upstream is handled by gateway-specific config
// (Not part of x402 protocol)
```

### Kong Gateway

```lua
-- plugins/x402/handler.lua
local payment_config = kong.db.x402_config:select_by_path(path, method)

if payment_config then
  local header = kong.request.get_header("X-Payment-x402")
  if not header then
    return kong.response.exit(402, payment_requirements)
  end
  -- Verify payment with facilitator
end

-- Routing to upstream is handled by Kong's native routing
```

### WSO2 API Manager

```xml
<!-- In mediation sequence -->
<class name="com.x402.X402PaymentMediator">
  <property name="paymentConfig" expression="get-property('x402-payment')"/>
</class>
```

### AWS API Gateway

```typescript
// Lambda Authorizer
export const handler = async (event) => {
  const x402Config = event.requestContext.x402Payment;

  if (x402Config) {
    const payment = event.headers['X-Payment-x402'];
    if (!payment) {
      return {
        statusCode: 402,
        body: JSON.stringify(paymentRequirements)
      };
    }
    // Verify payment with facilitator...
  }

  return {
    principalId: 'user',
    policyDocument: { /* allow */ }
  };
};
```

---

## Complete Example

See: [`petstore-x402.yaml`](./petstore-x402.yaml)

---

## Contributing

To propose changes to this standard:
1. Open an issue in the repository
2. Describe the use case
3. Propose the extension or modification

---

## License

MIT License - See LICENSE file

---

## References

- [OpenAPI Specification - Specification Extensions](https://spec.openapis.org/oas/v3.0.3#specification-extensions)
- [x402 Protocol Specification](https://github.com/yourusername/x402)
- [Solana Web3.js Documentation](https://solana-labs.github.io/solana-web3.js/)
