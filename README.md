# GitHub Actions Digest Reproduction

Reproduction repo for testing `github-digest` datasource (issue [#40172](https://github.com/renovatebot/renovate/issues/40172)).

## Test Cases

| Pattern | Example | Expected Datasource | Expected Versioning |
|---------|---------|---------------------|---------------------|
| Full semver | `actions/checkout@v4.2.2` | `github-tags` | `docker` |
| Major-only | `actions/checkout@v4` | `github-tags` | `docker` |
| Branch name | `actions/checkout@main` | `github-digest` | `exact` |
| Tool/feature tag | `pypa/hatch@install` | `github-digest` | `exact` |
| Pinned with digest | `actions/checkout@abc123 # v4.2.2` | `github-tags` | `docker` |
