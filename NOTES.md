# MultiABF-Releases

## Responsibility

This repository publishes MultiABF user documentation, release history, and game compatibility data. It does not contain application source or tests. The latest recorded stable release is [1.0.57](CHANGELOG.md); compatibility catalog revisions are independent of app releases ([catalog guide](compatibility/README.md)).

## Where to work

- User-facing behavior and setup: [README](README.md), [GUIDE](GUIDE.md), [DPB](DPB.md), [data handling](DATA.md), [troubleshooting](TROUBLESHOOTING.md), and [risks](RISKS.md).
- Release facts: update [CHANGELOG](CHANGELOG.md) from the actual release record.
- Compatibility catalog: follow [catalog guidance](compatibility/README.md) and validate [catalog.v1.json](compatibility/catalog.v1.json) with its consumer.
- Application code and tests belong in the MultiABF source repository; build and verify there. Preserve [licensing](LICENSE.txt) and [third-party notices](THIRD_PARTY_NOTICES.txt).

## Limits

Catalog edits require consumer validation. Documentation claims must match the released client. Keep release publication separate from source implementation.
