# whatsapp-mcp

Follow [CONTRIBUTING.md](CONTRIBUTING.md). The rules that matter most for agents:

- Write everything in the repository in English: code, identifiers, strings, comments, docstrings, commit messages, PR titles and PR descriptions. This applies even when the conversation with the user is in another language.
- Run `npm run preflight` before pushing and check its exit status. It fails on non-English words.
- Merge pull requests with `gh pr merge <n> --repo LeoFalco/whatsapp-mcp --rebase --delete-branch`. Always pass `--repo`, because the `upstream` remote points to the original repository.
