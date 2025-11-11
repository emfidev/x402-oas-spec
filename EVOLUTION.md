# How to Evolve X402

This guide explains how to grow and improve the x402 extension as a community.

## How the project is organized

```
README.md               ← Entry point, quick navigation
│
├── docs/               ← Educational content (concepts, why, how)
│   ├── README.md       ← Navigation for docs
│   └── openapi-extensions.md ← What is OpenAPI? What are extensions?
│
├── spec/               ← Technical artifacts (the "source of truth")
│   ├── README.md       ← How to use the spec
│   ├── EXTENSIONS.md   ← Formal extension specification
│   ├── petstore-x402.yaml ← Working example (YAML)
│   └── petstore-x402.json  ← Working example (JSON)
│
├── examples/           ← Real-world samples
│   ├── README.md       ← Guide to examples
│   └── 402-response.json ← Sample 402 response
│
├── CONTRIBUTING.md     ← How to contribute changes
└── .github/ISSUE_TEMPLATE/ ← Templates for proposals
```

## What each folder is for

### `docs/` — Education & concepts

**Purpose**: Help newcomers understand x402 and OpenAPI extensions.

**When to edit**:
- Explain what OpenAPI is
- Describe extension design philosophy
- Link to external resources (AWS, GCP, Swagger docs)
- Discuss "why" we made certain choices

**Do not include in docs**:
- Technical details (those go in spec/)
- Complete OpenAPI schema (that's in EXTENSIONS.md)
- Implementation guides (those go in spec/README.md)

### `spec/` — The source of truth

**Purpose**: Technical specification, reference implementation, and examples.

**When to edit**:
- Update EXTENSIONS.md when the extension schema changes
- Add new fields or clarify existing ones
- Update petstore-x402.yaml with new features
- Fix bugs or errors in examples

**Do not include in spec**:
- Educational explanations (those go in docs/)
- Community discussion (use GitHub Issues)

### `examples/` — Real-world samples

**Purpose**: Show what outputs look like (e.g., 402 responses).

**When to edit**:
- Add new example response bodies
- Show different schemes (exact vs range payments)
- Add error cases and responses
- Provide reference implementations

### `.github/ISSUE_TEMPLATE/` — Contribution templates

**Purpose**: Guide contributors to propose changes clearly.

Templates include:
- `feature_request.md` — Propose a new field or behavior
- `extension_proposal.md` — Structured template for bigger changes

## How to propose a change

### Small changes (field rename, clarification)

1. **Open an issue** describing the change
2. **Reference**: Link to `spec/EXTENSIONS.md` line number
3. **Rationale**: Why is this change needed?
4. **Impact**: Will gateways need to update?
5. **Discuss** on the issue until consensus
6. **PR**: Submit with changes to `spec/EXTENSIONS.md`

### Big changes (new feature, new payment scheme)

1. **Open an issue** using the `extension_proposal.md` template
2. **Discuss** the motivation, trade-offs, alternatives
3. **Examples**: Provide YAML examples of the new field
4. **Backwards compatibility**: Will old APIs still work?
5. **Consensus**: Get community buy-in before coding
6. **PR**: Update `spec/EXTENSIONS.md`, `spec/petstore-x402.yaml`, and `docs/openapi-extensions.md`

## How to add a new example

1. Add a JSON or YAML file to `examples/`
2. Reference it in `examples/README.md`
3. (Optional) Add a PR explaining what the example demonstrates

## How to add documentation

1. Add `.md` file to `docs/`
2. Update `docs/README.md` to link to it
3. Consider if this content belongs in `docs/` (education) or `spec/` (technical)

## Key principles

- **No duplication**: If info is in `spec/EXTENSIONS.md`, don't repeat it in `docs/`
- **Clear navigation**: READMEs in each folder guide readers
- **Scalable**: New folders (e.g., `guides/`, `implementations/`) can be added without breaking the structure
- **Community-first**: Process is designed for open discussion, not gatekeeping

## Examples of future growth

This structure scales for things like:

- `guides/` — Step-by-step gateway implementation tutorials
- `implementations/` — Reference implementations (Kong, Tyk, etc.)
- `schemas/` — JSON Schema validation files
- `clients/` — SDKs and client libraries
- `benchmarks/` — Performance test suites

All following the same principle: **clear navigation, no duplication, community-driven**.

---

**Questions?** Open an issue or see `CONTRIBUTING.md`.
