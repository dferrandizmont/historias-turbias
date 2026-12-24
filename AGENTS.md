# Maintaining this repository

Public information about Shady Stories (Historias Turbias): READMEs, changelog, images and issue forms.

Everything here is exported from another repository. Change it there and export it again: changes made only here are lost in the next export.

Never add solutions to the cases, not even in an issue reply or a screenshot.

## Identity: public commits only as dev@mainshai.com

Every commit and annotated tag here is made as `Daniel Mont Ferrandiz <dev@mainshai.com>`. Any other address fails, except GitHub's own as committer.

After cloning, run once in this folder:

```sh
git config user.name "Daniel Mont Ferrandiz"
git config user.email dev@mainshai.com
git config core.hooksPath .githooks
git config identity.personalEmail <private address>
```

The last setting stays in the clone and is never written in a file of this repository, whole or in parts. With it, the hooks also search files and messages for that address; without it, they refuse to run.

- `.githooks/pre-commit` and `.githooks/commit-msg` check each commit as it is made.
- `.githooks/pre-push` checks every commit and annotated tag about to be pushed, including any made with `--no-verify`.
- `.github/workflows/identity.yml` checks the identities on GitHub for every push and pull request.
