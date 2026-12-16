---
"@googleworkspace/cli": patch
---

Clear the cached access tokens after a successful `gws auth login`. Previously the old `token_cache.json` survived a login to a different account (or with different scopes), so API calls kept using the previous account's token until it expired even though `gws auth status` showed the new account.
