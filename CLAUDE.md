# kartstack-infra

Part of the kartstack project, a DevOps learning shop. See the README for what this repo does.

## Rules for this repo
- Terraform: `modules/` for reusable pieces, `stacks/` for things you apply. Each stack has its own state.
- Names: files `kebab-case.tf`, resources, variables and outputs `snake_case`, AWS resources `kartstack-<env>-<thing>`.
- Every variable has a type and a description. No hardcoded account IDs, regions or names.
- No secrets in git. Secrets are encrypted with SOPS. `*.tfstate`, `.terraform/` and secret `*.tfvars` are in `.gitignore`.
- GitHub reaches AWS with OIDC only, with one role per job type. No access keys.
- Run `terraform fmt` and `terraform validate` before every commit. Tell the owner about any AWS cost before `apply`.

## Full rules and layout
- Coding rules: https://github.com/nitish7209/kartstack-docs/blob/main/RULES.md
- Folder layout: https://github.com/nitish7209/kartstack-docs/blob/main/STRUCTURE.md
- Design and plans: https://github.com/nitish7209/kartstack-docs

## Always
- No secrets in git. Never log secrets. Commit only `.env.example` with fake values.
- Commit titles: `type(scope): Subject` with an uppercase subject. One task, one commit.
- Ask the owner before pushing or doing anything that costs money.
- Explain things in simple English. The owner writes the code, Claude writes the failing test and reviews.
