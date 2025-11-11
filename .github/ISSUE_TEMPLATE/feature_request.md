---
name: Feature request / Extension proposal
about: Propose a new feature or change to the x-x402-payment extension
---

**Summary**

A short description of the proposal.

**Motivation / Use Case**

Why is this needed? Who benefits?

**Proposed OpenAPI fragment**

Provide the OpenAPI YAML fragment showing the `x-x402-payment` change.

```yaml
# Example
paths:
  /premium:
    get:
      x-x402-payment:
        network: solana-devnet
        scheme: exact
        payTo: "..."
```

**Backward compatibility**

Will this change be backward compatible? How should gateways that don't understand it behave?

**Implementation notes**

Optional: notes about how gateways or SDKs would implement this.

**Alternatives considered**

List other options and why this proposal is preferred.

**References**

Links to relevant docs, issues, or prior art.
