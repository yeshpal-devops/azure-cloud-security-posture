# Azure Security Posture — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

The program evaluates an Azure Resource Graph-style local JSON export using selected configuration policies.

## Security boundaries

Unknown/null evidence is distinct from a passing policy; findings require context.

No resource modification, API calls, real inventory or secret collection takes place.

## Verification and failure behavior

Unit tests cover malformed inputs, duplicate records, incomplete evidence and fixture findings.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Add scoped identity collectors, exceptions, policy versioning, findings ownership and Defender integration.
