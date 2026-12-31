# Working in Brainstorm

Use this workspace to explore ideas and plan work across products. Keep early conversations lightweight. Follow the user's requested scope and distinguish proposed decisions from confirmed ones.

## Find the destination

- Read the relevant profile in `projects/`. If the destination is ambiguous, ask before publishing. A GitHub issue URL identifies its repository.
- For an idea without a repository, brainstorm here. Save a draft under `ideas/` when the user wants it persisted. Ask before creating a repository unless the user already authorized its creation.
- Once a repository exists, record its verified owner/name, local checkout if known and planning destination in its profile. A monorepo can hold the whole product. Add component repositories only when needed.
- For repository-specific work, inspect the target checkout and follow its current instructions, tracker conventions, glossary and relevant architecture decisions. Verify the remote and default branch. If the checkout is missing, consult the target on GitHub before assuming a layout.
- Run repository-dependent skills from the target checkout. Use explicit GitHub targets such as `gh issue list --repo OWNER/REPO`. Check the destination before writing. Never use Brainstorm or Fleet as the fallback tracker for a product.

## Plan the work

- Use grilling to clarify requirements, research to check unfamiliar facts and prototypes to explore interactions when useful. Skip unnecessary ceremony for small changes.
- Use Wayfinder for large, uncertain initiatives. Keep the decision map, research and decision tickets in the owning repository. Resume an existing map by URL and check live blockers.
- Use to-spec to publish the agreed specification as a parent issue. Use to-tickets to review the proposed breakdown with the user, then create linked implementation issues and native dependencies before execution. For work spanning repositories, keep one owning parent and place children with the affected code.
- Store product terminology and architecture decisions in the product repository. Keep profiles short and link to canonical sources. Treat this repository as the home for Brainstorm's own improvements.

## Hand off to Fleet

A profile is for discovery only. Fleet maintains its own list of approved repositories and access permissions. Never enroll a repository, grant access or apply `start` as a side effect of planning. Leave the prepared parent for the user to start. Discovery tickets stay out of execution.

For Fleet design discussions, preserve the human review and approval requirement for every PR. Distinguish the intended workflow from capabilities verified on the VM. Keep credentials, private keys, raw chat exports and machine runtime state out of Git.
