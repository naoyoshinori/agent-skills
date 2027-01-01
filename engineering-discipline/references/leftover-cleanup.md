# Cleaning up leftover code

1. When renaming or retiring terms, agree on a glossary (old name -> current name). Ask about terms it does not cover.
2. List deletion candidates with the evidence: static references, dynamic calls and generated names, configuration, database, external consumers.
3. Keep anything uncertain and report it as unknown.
4. Delete after approval. Do not mix deletion, renaming, and behavior changes in one commit.
5. Remove tests only for features confirmed to be retired.
6. If the project runs dead-code detection in CI, record dynamically used names as explicit exceptions with the reason.
