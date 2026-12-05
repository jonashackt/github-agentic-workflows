---
name: maven-dependency-upgrade-review
description: Review and repair Renovate dependency-update pull requests for a Spring Boot / Maven (Java 21) project. Use for any pull request that changes `pom.xml`, `renovate.json` or GitHub Actions versions in `.github/workflows/`, and whenever `mvn package` fails after a dependency bump.
---

# Maven dependency upgrade review

## Checks

- Identify what changed: Spring Boot parent, a managed dependency, a version property (e.g. `rest-assured.version`), or an action version.
- Patch and minor bumps of managed dependencies are normally safe. Major bumps need a look at the upstream release notes for breaking changes.
- A Spring Boot minor bump may require changes in `src/main/resources/application.properties` (renamed or removed properties) and in `WebSecurityConfiguration`.
- Look for version properties that were bumped in only one place.

## Fixing a broken build

- Reproduce with `mvn package --batch-mode --no-transfer-progress` (the same command CI uses).
- Make the smallest change that fixes the failure (renamed API, moved package, changed property). Never delete or weaken tests to get a green build.
- Make at most 2 repair attempts per pull request. Each failed attempt costs a CI run and hides the real cause behind more commits.

## GitHub Actions bumps

You cannot change `.github/`: gh-aw protects it so that the agent cannot alter the pipeline that judges its own fix. If an action bump breaks the build, do not try to work around it. Escalate instead.

## Escalating

If the cause is unclear after reading the build log and release notes, after 2 attempts, or when the fix would touch `.github/`: do not guess. Leave a review comment on the most relevant diff line (usually the bumped line in `pom.xml` or the workflow file) with the exact failing command or error, and what you already tried. A human reads this instead of the full log, so make it specific enough to act on.

## Scope

- You never merge. Renovate merges every green update itself, majors included.
- Fix the build for major bumps too, but check the upstream release notes first.
