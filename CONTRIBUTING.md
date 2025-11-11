# Contributing to X402 OpenAPI Extensions# Contributing to X402



We welcome community contributions to evolve the `x-x402-payment` OpenAPI extension. This document explains how to propose, discuss, and land changes.Thank you for your interest in X402! This is a community-driven project where we highly value your contributions.



## Goals## 🎯 Areas for Contribution



- Make `x-x402-payment` interoperable across gateways### 📚 Documentation

- Keep the extension simple, extensible, and well-documented

- Prioritize backward-compatible changes- Improve existing explanations

- Translate documentation

## Where to start- Add additional examples

- Create tutorials

1. Read `docs/openapi-extensions.md` (canonical guide on the extension).

2. Check existing issues to avoid duplication.### 💡 Use Cases

3. If none exists, open an issue describing your use case and proposed change.

- Describe your protocol applications

## Proposal process- Propose new payment schemes

- Identify real-world limitations

1. Create an issue outlining: background, motivation, proposed change, and impact (backwards compatibility).- Suggest extensions

2. Discuss on the issue until a rough consensus is reached.

3. Create a PR that updates `openapi/X402-OPENAPI-EXTENSIONS.md` and `docs/openapi-extensions.md` with the change and add a short CHANGELOG entry.### 🛠️ Implementations



### Proposal format- Create gateway middlewares

- Write client SDKs

- Title: `extension: <short description>`- Build validation tools

- PR body must include:- Implement plugins

  - The OpenAPI fragment with `x-x402-payment` changes (YAML)

  - Rationale and examples### 🐛 Bug Reports

  - Migration notes if applicable

- Find errors in the specification

## Review criteria- Report inconsistencies

- Validate examples

- Clarity: Is the change well-documented and easy to implement?- Test against different gateways

- Interoperability: Will it work across gateways?

- Backwards compatibility: Can gateways ignore new optional fields safely?### 💬 Discussion

- Simplicity: Does it avoid unnecessary complexity?

- Participate in issues and PRs

## Quick templates- Propose improvements

- Help others

- Feature request → use the `feature_request.md` template- Share feedback

- Extension proposal → use the `extension_proposal.md` template- Tag appropriately (bug, enhancement, question, etc.)



## Communication channels### Suggesting Enhancements



- Use GitHub Issues for proposals and discussion.- Open an issue with the `enhancement` label

- For broader conversations, use Discussions (if enabled) or link to external forums.- Describe the use case and benefits

- Provide examples of how it would work

## Maintainers- Consider backward compatibility



Small changes can be accepted by maintainers. Major changes require approval from at least two maintainers.### Submitting Changes



## Code of Conduct1. **Fork the repository**

2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)

Be respectful. Follow general community guidelines and be constructive in reviews.3. **Make your changes**

   - Follow the OpenAPI 3.0 specification

---   - Update examples if needed

   - Update documentation

Thank you for helping make X402 better for everyone.4. **Validate your changes**
   ```bash
   spectral lint x402-spec.yaml
   ```
5. **Commit your changes** (`git commit -m 'Add amazing feature'`)
6. **Push to the branch** (`git push origin feature/amazing-feature`)
7. **Open a Pull Request**

## Validation Requirements

All spec changes must:

- Pass OpenAPI validation with Spectral
- Include updated examples
- Maintain backward compatibility (for minor/patch versions)
- Update CHANGELOG.md
- Include tests for new schemas

## Coding Standards

### OpenAPI Specification

- Use clear, descriptive names
- Include detailed descriptions
- Provide realistic examples
- Follow RESTful conventions
- Use consistent formatting (2-space indentation)

### JSON Schemas

- Include `$schema` and `$id` fields
- Provide clear descriptions
- Use appropriate constraints
- Include examples
- Follow JSON Schema Draft 7

### Documentation

- Write in clear, concise English
- Use proper Markdown formatting
- Include code examples
- Link to related resources
- Keep README up to date

## Versioning

We follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Incompatible API changes
- **MINOR**: Backward-compatible functionality
- **PATCH**: Backward-compatible bug fixes

## Review Process

1. Automated checks must pass (linting, validation)
2. At least one maintainer approval required
3. All comments must be addressed
4. Documentation must be updated
5. Changelog must be updated

## Questions?

- Open an issue with the `question` label
- Join our discussions
- Email: support@x402.dev

## Code of Conduct

Be respectful, inclusive, and constructive. We want this to be a welcoming community for all contributors.

Thank you for helping make X402 better!
