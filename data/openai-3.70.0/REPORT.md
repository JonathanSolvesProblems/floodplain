## openai 3.70.0: 1 of the 13 working test suites broke

`openai` 3.70.0, published at 2026-12-16 01:53 UTC. Each dependent ran its own test suite in three forks of one checkout on Nebius Sandboxes: the world a minute before, the same again to catch flaky tests, and a minute after.

### llm 0.38

3 tests broke (it had 1598 passing before).

**Why** (NVIDIA Nemotron 3 Nano, quoting the log): The upstream added new fields to the image result payload, causing the test assertion to fail because the expected dict no longer matches the actual dict.

> `Full diff: (-: missing in left side, +: extra in left side)`

> `'image_height': None,`

**Patch:** passed the package's own suite in a further fork in 1 of 3 independent agent runs. This one took 11 steps the agent chose: draft_patch, read_file, search, read_file, read_file, read_file, read_file, run_tests, run_tests, run_tests, submit.

```diff
diff --git a/pyproject.toml b/pyproject.toml
index c9e6251..4e24aee 100644
--- a/pyproject.toml
+++ b/pyproject.toml
@@ -28,7 +28,7 @@ dependencies = [
     "click",
     "httpx2",
     "condense-json>=1.1",
-    "openai>3",
+    "openai>3,<3.70.0",
     "click-default-group>=1.2.3",
     "sqlite-utils>=4.0",
     "pydantic>=2.0.0",
```

**Read clean (12):** captum, chonkie, evalplus, foundry-local-sdk, graphiti-core, jcodemunch-mcp, langextract, oci-openai, openai-messages-token-helper, openenv-core, shiny, vlmrun.

**Held back (3):** the release never reached these suites, because another dependency kept openai at an older version: echo-agent, swebench, vlmrun-hub.

12 more could not be read (no tests shipped, nothing passing before, or the run did not finish).

---
Floodplain does not open pull requests in other people's repositories; it hands over the patch. Every figure here is read from the run's results in [`data/openai-3.70.0`](https://github.com/JonathanSolvesProblems/floodplain/tree/master/data/openai-3.70.0). [How it works](https://github.com/JonathanSolvesProblems/floodplain).
