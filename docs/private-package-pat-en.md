---
description: How to inject a PAT for private GitHub dependencies without committing it: local git config insteadOf and the GitHub Actions secret plus ci.yml sed step (English reference of private-package-pat.md).
read_when: a pyproject.toml dependency points at a private GitHub repository, or CI fails to fetch a private package
---

# Private Package PAT Configuration


When `pyproject.toml` lists a private GitHub repository as a dependency,
a PAT (Personal Access Token) may be required.
**Never write the PAT in source code.** Inject it per environment as follows.

### Local Development Environment (git config)

```sh
# Route authentication for https://github.com/[username]/python-* through the PAT
# Adjust [username] and the python- prefix to match your project
git config --local \
  url."https://github_pat_xxxx@github.com/[username]/python-".insteadOf \
  "https://github.com/[username]/python-"
```

- Replace `github_pat_xxxx` with your actual PAT
- The `python-` prefix applies to all `python-*` private packages at once
- Stored in `.git/config`, so it is never committed (no `.gitignore` entry needed)
- Pre-commit hooks such as gitleaks also catch accidental commits

### GitHub Actions CI

#### 1. Register Secrets

Register in **Settings → Secrets and variables → Actions → Repository secrets**:

| Secret name | Value |
|---|---|
| `GH_TOKEN` | `github_pat_xxxx` (the PAT value itself) |

#### 2. Injection Step in ci.yml

```yaml
- name: Inject PAT into pyproject.toml git URLs (CI only, not committed)
  run: |
    # Inject the PAT into all python-* private package URLs at once
    sed -i \
      "s|https://github.com/[username]/python-|https://${{ secrets.GH_TOKEN }}@github.com/[username]/python-|g" \
      pyproject.toml
```

- Replace `[username]` with your actual GitHub username
- `sed` only rewrites `pyproject.toml` temporarily; nothing is committed or pushed
- Multiple private dependencies are covered at once by the `python-` prefix
