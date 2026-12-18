## openai 3.73.0: none of the 15 working test suites broke

`openai` 3.73.0, published at 2026-12-18 03:38 UTC. Each dependent ran its own test suite in three forks of one checkout on Nebius Sandboxes: the world a minute before, the same again to catch flaky tests, and a minute after.

**Read clean (15):** captum, chonkie, echo-agent, evalplus, foundry-local-sdk, graphifyy, highcharts-core, jcodemunch-mcp, langextract, llm, oci-openai, openai-messages-token-helper, openenv-core, shiny, vlmrun.

**Not counted:** chonkie had 28 tests fail once after the release (`tests.chunkers.test_neural_chunker.TestNeuralChunkerBehavior::test_chunks_are_contiguous`, `tests.chunkers.test_semantic_chunker.TestSemanticChunkerConfiguration::test_with_different_similarity_windows`, `tests.chunkers.test_semantic_chunker.TestSemanticChunkerConfiguration::test_with_different_thresholds`) that passed when re-run twice in the same after fork and once in the before fork, so it is a flaky test, not a break.

**Held back (2):** the release never reached these suites, because another dependency kept openai at an older version: swebench, vlmrun-hub.

11 more could not be read (no tests shipped, nothing passing before, or the run did not finish).

---
Floodplain does not open pull requests in other people's repositories; it hands over the patch. Every figure here is read from the run's results in [`data/openai-3.73.0`](https://github.com/JonathanSolvesProblems/floodplain/tree/master/data/openai-3.73.0). [How it works](https://github.com/JonathanSolvesProblems/floodplain).
