# Agent instructions

`ngx-easy-view-transitions` is an Angular library for the View Transitions API, built in an Nx workspace with pnpm.

## Layout

- `ngx-easy-view-transitions/`: the published library. Public API is `src/index.ts`.
- `demo/`: demo app, deployed to GitHub Pages on every push to `main`.
- `README.md`: user documentation, also shipped with the npm package.

## Commands

Use the Node version in `.node-version` and the pnpm version in `package.json`.

```bash
pnpm install
pnpm build --configuration=production
pnpm test
pnpm lint
pnpm exec prettier . --check
```

There are no spec files yet, so `pnpm test` passes without testing anything.

## Rules

- Use Conventional Commits.
- The library supports Angular >=19. CI builds it against 19 to 22.
- Update `README.md` when the public API changes.
- Pushing a `v*` tag publishes to npm. Do not push tags unless asked.

## CodeRabbit

CodeRabbit reviews pull requests, configured in `.coderabbit.yaml`. Its open-source reviews are rate limited.

- After opening a PR or marking it ready for review, check whether CodeRabbit started a review. A draft does not need one.
- If no review has started within 5 minutes, comment `@coderabbitai review` once.
- On a rate limit, do not retry right away. Tell the user.
- Verify each finding before changing code. If you reject one, reply on its thread with the reason.
- After fixes, request another review only once the whole batch is pushed.
- Do not call a PR reviewed unless CodeRabbit posted a review. A green `CodeRabbit` check is not proof: it also passes when the review was skipped or rate limited.
