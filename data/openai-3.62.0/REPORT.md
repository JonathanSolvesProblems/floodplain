## openai 3.62.0: none of the 13 working test suites broke

`openai` 3.62.0, published at 2026-12-01 22:57 UTC. Each dependent ran its own test suite in three forks of one checkout on Nebius Sandboxes: the world a minute before, the same again to catch flaky tests, and a minute after.

**Read clean (13):** captum, chonkie, echo-agent, evalplus, highcharts-core, jcodemunch-mcp, krepis, llm, oci-openai, openai-messages-token-helper, openenv-core, shiny, vlmrun.

**Held back (2):** the release never reached these suites, because another dependency kept openai at an older version: swebench, vlmrun-hub.

13 more could not be read (no tests shipped, nothing passing before, or the run did not finish).

---
Floodplain does not open pull requests in other people's repositories; it hands over the patch. Every figure here is read from the run's results in [`data/openai-3.62.0`](https://github.com/JonathanSolvesProblems/floodplain/tree/master/data/openai-3.62.0). [How it works](https://github.com/JonathanSolvesProblems/floodplain).
