# cap-plumbing

Capability plumbing: evidence and checks that unlock it in the readiness engine.

| | |
|---|---|
| Sector | Infrastructure |
| Kind | capability |
| Default project type | `capability-unlock` |
| Risk tier | high |
| Physical impact | yes |
| Unlocks in phase | Infrastructure |

## Systems in this repository

- `infrastructure.water`: Water and plumbing

## What every pull request here must pass

- Readiness evidence is complete and current (capability-unlock)
- Assurance sign-off (capability-unlock)
- Independent safety review (capability-unlock)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/cap-plumbing/security/advisories/new), never to an issue.
