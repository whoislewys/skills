---
name: commit
description: Create a conventional commit message
disable-model-invocation: true
---
Create a git commit with a <100 character conventional commit message of your changes from the session. If we're in a monorepo, add a suffix to the conventional commit prefix with the project being modified, e.g. "fix(sdk): update exports" for a modification to `packages/sdk`

Do not consider any planning files (usually md or json)
