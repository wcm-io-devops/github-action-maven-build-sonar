<img src="https://wcm.io/images/favicon-16@2x.png"/> github-action-maven-build-sonar
======

Composite GitHub Action that verifies a Maven Build and analyzes the results in SonarCloud.

Usage example:

```yaml
# Build validation

name: Build

on:
  push:
    branches:
      - develop
  pull_request:
  workflow_dispatch:

jobs:
  build:

    runs-on: ${{ matrix.os }}
    permissions:
      contents: read
      id-token: write
    strategy:
      matrix:
        java: [21, 25]
        os: [ubuntu-latest]
        distribution: [temurin]

    steps:
      - name: Maven Build with SonarCloud
        uses: wcm-io-devops/github-action-maven-build-sonar@v3
        with:
          os: ${{ matrix.os }}
          java-version: ${{ matrix.java }}
          maven-executable: ./mvnw
          sonar-run-on-os: ubuntu-latest
          sonar-run-on-java-version: 21
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

For all parameters, see [action.yml](action.yml).

## Checkout

By default, the action checks out the repository with `actions/checkout`. If the build needs preparation steps before Maven runs, e.g. installing NodeJS dependencies, set `checkout: false` and check out the repository in the workflow before calling the action. A checkout within the action would remove files created by the earlier steps.

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v7
    with:
      fetch-depth: 0  # full history for the Sonar analysis
  - name: Install NodeJS dependencies
    run: npm ci
  - name: Maven Build
    uses: wcm-io-devops/github-action-maven-build-sonar@v3
    with:
      checkout: false
      ...
```

## Maven settings

The central Maven settings for wcm.io builds are installed as `~/.m2/settings.xml` by [github-action-maven-settings](https://github.com/wcm-io-devops/github-action-maven-settings). They configure the repositories (e.g. mirrors of Maven Central) and the server credentials, and apply to nested Maven invocations as well. The `.maven-settings.xml` file in the project repository is only used for local builds, and not by this action. Passing `-s` in `maven-args` or `maven-additional-args` replaces the central settings.

Maven dependencies are cached per OS, architecture, Java version, purpose (`sonar`), and hash of POMs and Maven extensions. The purpose keeps this cache separate from the caches of the other wcm.io Maven actions (e.g. build and deploy with site), as they use different Maven plugins and only one of them could save a shared cache. If the hash changes, an earlier cache with the same purpose is restored, falling back to any cache for the same OS, architecture, and Java version. Maven Wrapper distributions are cached separately when wrapper properties are present. GitHub Actions cache scope restrictions apply.

## Maven goals and arguments

The Maven call is composed of these inputs, in this order:

| Input | Purpose |
|-------|---------|
| `maven-args` | Maven command line parameters, one per line |
| `maven-additional-args` | Additional parameters, added to the defaults of `maven-args` |
| `maven-goals` | Maven goals to execute |
| `maven-sonar-goals` | Goals for the Sonar analysis (only if Sonar runs) |
| `maven-sonar-properties` | Parameters for the Sonar analysis (only if Sonar runs) |

Setting `maven-args` replaces the whole default list (see [action.yml](action.yml) for the defaults). To only add parameters and keep the defaults, use `maven-additional-args`:

```yaml
with:
  maven-additional-args: |
    -Dfoo=bar
```

### Parameters passed via `MAVEN_ARGS`

The parameters in `maven-env-args` control dependency resolution. They are not passed on the command line, but appended to the `MAVEN_ARGS` environment variable (which already contains `-ntp` from `actions/setup-java`). This way, they also apply to nested Maven invocations, e.g. integration tests with maven-invoker or archetype tests. The defaults are:

- `--ignore-transitive-repositories`: ignores remote repositories introduced by transitive dependencies. Requires Maven 3.9.7 or later.
- `-Daether.transport.http.retryHandler.serviceUnavailable=502,503,504`: fails fast on HTTP 429 (Too Many Requests) instead of retrying, as retries only prolong rate limiting by Maven Central. Retries on HTTP 502, 503, 504 and I/O errors are kept.

Setting `maven-env-args` replaces these defaults. Values must not contain spaces, as Maven splits `MAVEN_ARGS` at whitespace.

To only add parameters and keep the defaults, use `maven-additional-env-args`. They are appended to `MAVEN_ARGS` after `maven-env-args`, and apply to nested Maven invocations as well:

```yaml
with:
  maven-additional-env-args: |
    -Dfoo=bar
```

When a workflow run is re-run, `--update-artifacts` is added as well. It forces Maven to re-check artifacts that were cached as missing, e.g. an artifact that was released shortly before and was not yet available on Maven Central in the first attempt. This requires Maven 3.10 or later.

## SonarCloud authentication

This action uses [secretless SonarCloud authentication](https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/ci-based-analysis/github-actions-for-sonarcloud/secretless-github). Enable it for the SonarCloud organization and bind the project to its GitHub repository. Grant the job `contents: read` and `id-token: write`, and retain any other required permissions. Sonar analysis is skipped for pull requests from forks, which cannot use secretless authentication.

The ephemeral token expires after 30 minutes and is obtained before the combined Maven build and analysis.

## Migration from v2 to v3

- The Maven settings are no longer read from `.maven-settings.xml` in the project repository, the central Maven settings are used instead (see [Maven settings](#maven-settings)). If the build needs the NodeJS proxy repository, set the environment variable `WCMIO_NODEJS_PROXY: true` in the workflow job.
- The deprecated inputs with goals and parameters in one string are removed:
  - `maven-verify-args`: move the goals to `maven-goals` and the parameters to `maven-args`, one per line.
  - `maven-sonar-args`: move the Sonar goal to `maven-sonar-goals` and the `-D` parameters to `maven-sonar-properties`, one per line.

## Releasing

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags).
