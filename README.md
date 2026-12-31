<img src="assets/icon.svg" width="64" height="64" alt="">

# Brainstorm

Created in [T3 Code](https://t3.codes).

This private workspace holds planning conventions and pointers to product repositories. New Brainstorm threads can use [AGENTS.md](AGENTS.md) to find the right destination. Git tracks saved files here. T3 conversation history stays in T3.

## Projects

- [Fleet](projects/fleet.md) — development automation
- [Mizlo](projects/mizlo.md) — planned product monorepo

## From idea to execution

1. Explore the idea here. Save early drafts in `ideas/` if useful.
2. When the product has a repository, add a short profile under `projects/` and link it above. Include its GitHub owner/name, checkout path if known, tracker and any active map.
3. Plan in the owning repository. For complex work, use Wayfinder to resolve open questions. Publish the specification with `$to-spec` and prepare dependent issues with `$to-tickets`.
4. If the product should use Fleet, approve the repository separately in Fleet and verify the VM's access. Reuse that setup for later features.
5. Review the plan before applying `start` to a prepared parent. This is the intended Fleet workflow while the engine is being designed.
