# Open-source engineering

[Back to portfolio](../README.md)

These are public contributions that you can inspect in context. A backport proposal or an open pull request is not a shipped upstream change.

## MCP Python SDK: a release-specific shutdown bug

I verified that the stdio shutdown bug in [issue #1933](https://github.com/modelcontextprotocol/python-sdk/issues/1933) was fixed on the main branch but still affected v1.30.0. I prepared and tested a small backport and published it with a regression test. Since the v1 branch has a narrow maintenance scope, I asked maintainers whether the backport was in scope rather than assuming it would be accepted.

- [My report, test results, and backport link](https://github.com/modelcontextprotocol/python-sdk/issues/1933#issuecomment-6707466552)
- [Independent follow-up confirming the main/v1.30.0 distinction](https://github.com/modelcontextprotocol/python-sdk/issues/1933#issuecomment-7375398929)

## vLLM Router: two proposals for review

- **[PR #538](https://github.com/vllm-project/router/pull/538):** Proposed preserving cache-aware routing for agent requests when HTTP rendering is unavailable. The pull request includes implementation, tests, and reviewer feedback.
- **[Draft PR #539](https://github.com/vllm-project/router/pull/539):** Proposed an opt-in per-worker capacity control for requests in flight. The draft documents its validation plan and where verification was incomplete.
