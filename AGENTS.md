# Contributor guidance

The [capability specification](docs/capability-specification.md) follows the advisory
[Platform documentation pilot](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md);
it does not add a CI gate or replace owner decisions.

Before changing observable behavior, identify the owner, rule and affected versions, then propose
the specification delta and concrete positive and negative acceptance examples. For a bug fix,
capture intended behavior and a failing example first; leave disputed intent unresolved. Verify
the examples and update affected specifications, examples, documentation and runbooks in the same
PR. Record checks, gaps and unverified cases. For an internal change, explain why there is no
observable effect and identify regression evidence. Keep capability domain tests local and preserve
the existing [contribution](CONTRIBUTING.md) and PR validation checks.
