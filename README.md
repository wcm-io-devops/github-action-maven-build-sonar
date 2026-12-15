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
        uses: wcm-io-devops/github-action-maven-build-sonar@v2
        with:
          os: ${{ matrix.os }}
          java-version: ${{ matrix.java }}
          maven-executable: ./mvnw
          sonar-run-on-os: ubuntu-latest
          sonar-run-on-java-version: 21
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

For all parameters, see [action.yml](action.yml).

Maven dependencies are cached per OS, architecture, Java version, and hash of POMs, Maven extensions, and `.maven-settings.xml`. If that hash changes, an earlier cache for the same OS, architecture, and Java version can be restored. Maven Wrapper distributions are cached separately when wrapper properties are present. GitHub Actions cache scope restrictions apply.

The default Maven arguments include `--ignore-transitive-repositories`, which ignores remote repositories introduced by transitive dependencies. This requires Maven 3.9.7 or later. If you override `maven-verify-args`, include the option there to retain this behavior.

This action uses [secretless SonarCloud authentication](https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/ci-based-analysis/github-actions-for-sonarcloud/secretless-github). Enable it for the SonarCloud organization and bind the project to its GitHub repository. Grant the job `contents: read` and `id-token: write`, and retain any other required permissions. Sonar analysis is skipped for pull requests from forks, which cannot use secretless authentication.

The ephemeral token expires after 30 minutes and is obtained before the combined Maven build and analysis.

## Releasing

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags).
