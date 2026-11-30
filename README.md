# skillfeed-marketplace-test

Experimental plugin marketplace used to test installation of open agent skills. Not a product, no support, may change or disappear.

This repository stores no skill files. Each entry in `.claude-plugin/marketplace.json` points to a folder in a third-party repository, pinned to a full commit SHA. The files are downloaded from that repository and stay under its license.

## Install (Claude Code 2.1.292 or later)

```sh
claude plugin install <plugin> --marketplace youngvdkz/skillfeed-marketplace-test
```

Review the source folder at the pinned commit before installing: a skill can instruct your agent to run commands.
