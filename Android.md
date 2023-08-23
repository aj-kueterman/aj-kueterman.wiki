Documentation & links to other resources for Android dev at Kroger.

# Project Setup & Tools

Links related to the Android project / git setup, etc.

## Git

Git-related project links.

### Fork

[Fork](https://git-fork.com) is by far my favorite macOS git client. It has excellent diff tools and a very good Mac app feel. It's $50 for a license but has a very generous trial tier.

### Pre-Commit hooks

One of the most useful tools in my git workflow is this git pre-commit hook with Jake's suggestion here to auto-fix commits that need lint-corrected.

Put a file called `pre-commit` in the `kroger-android/.git/hooks` directory with the contents of bash code below.

> [9/13 11:13 AM] Williams, Jake (NonEmp)
>     
> If you're using the pre-commit hook btw you can add -F to the command to auto-fix most ktlint errors - I've been using it since day 1 and it means instead of getting the error, then fixing the file, then re-commiting it, the errors will be fixed on the first commit. The file will look something like this after
>
> ```bash
> #!/bin/sh# https://github.com/shyiko/ktlint pre-commit hook
> export PATH=/usr/local/bin:$PATH
> git diff --name-only --cached --relative | grep '\.kt[s"]\?$' | xargs ktlint --android --relative -F .
> if [ $? -ne 0 ]; then exit 1; fi
> ```