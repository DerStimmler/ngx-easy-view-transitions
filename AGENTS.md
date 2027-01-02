# CodeRabbit

CodeRabbit reviews pull requests, configured in `.coderabbit.yaml`. Its open-source reviews are rate limited.

- After opening a PR or marking it ready for review, check whether CodeRabbit started a review. A draft does not need one.
- If no review has started within 5 minutes, comment `@coderabbitai review` once.
- On a rate limit, do not retry right away. Tell the user.
- Verify each finding before changing code. If you reject one, reply on its thread with the reason.
- After fixes, request another review only once the whole batch is pushed.
- Do not call a PR reviewed unless CodeRabbit posted a review. The `CodeRabbit` check is not proof: it does not fail when the review is skipped or rate limited.
