# Renovate Shared Config

Shared [Renovate](https://docs.renovatebot.com/) preset for all VanillaBP repositories. This ensures consistent dependency update grouping and scheduling across projects.

1. [Usage](#usage)<br>
   How a repository uses this preset in its `renovate.json`.
2. [What it does](#what-it-does)<br>
   When pull requests open, how updates are grouped, and how old a release must be.
3. [What merges itself](#what-merges-itself)<br>
   Which updates merge once the checks pass, and which ones wait for a person.
4. [What never gets a pull request](#what-never-gets-a-pull-request)<br>
   Two test libraries of the Quarkus modules which are raised by hand.
5. [Who runs it](#who-runs-it)<br>
   The app Mend hosts, and how a new repository joins.

## Usage

Reference this preset in a project's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>vanillabp/renovate-config"]
}
```

## What it does

- **Schedule**: pull requests are opened every night between 22:00 and 06:00, `Europe/Vienna`,
  weekends included. At most five per repository and hour, so a backlog arrives over a few nights
  rather than as one night of builds. Merging keeps no window: a build which turns green after
  breakfast still merges its pull request.
- **Grouping**: Related dependencies are grouped into single PRs:
  - Quarkus (all `io.quarkus` packages)
  - Spring (all `org.springframework` packages)
  - Camunda 7 (all `org.camunda.bpm` packages)
  - Camunda 8 (all `io.camunda` packages)
  - Testing (JUnit, Mockito, TestContainers)
  - Maven plugins (Spotless, JaCoCo, etc.)
  - Lombok
- **Major versions**: Major updates get separate PRs from minor/patch updates
- **Age**: an update is proposed once its release is five days old, so a version pulled back
  shortly after publication never reaches a repository. Where the datasource reports no publication
  date the update goes ahead without waiting, because the alternative is Renovate parking it
  forever and saying so in a place that reads like a pending build. The two rules together mean the
  same kind of patch can show up after twelve hours or after five days, and the version itself does
  not say which case it is.
- **JDK**: the workflows name only the major version, `java-version: 25`, so `setup-java` takes
  the JDK 25 the runner brings along and asks nobody. An exact version stops matching the runner's
  tool cache as soon as the runner image moves to another build, and then every job asks the
  Adoptium API and downloads the JDK, which failed in busy nights. A new major such as 27 is not
  proposed.

### No pull request yet: waiting or blocked

An update which is only waiting for its age is listed on the Dependency Dashboard of the repository
under the heading "Pending Status Checks". That heading reads as if a build were running. It is
not. It means Renovate has the branch and will open the pull request once the release is five days
old. So a missing pull request under that heading is time and not a block, and the dashboard is the
one place which tells the two apart.

## What merges itself

Confirming a Maven plugin bump by hand teaches nobody anything, so the noisy part of the stream
merges itself once the required checks passed:

- every patch, whatever it belongs to, Spring Boot, Quarkus and the BPMS included
- tools and test libraries (JUnit, Mockito, Testcontainers, the Maven plugins, Spotless, JaCoCo,
  Lombok) for a minor as well, since they never reach a released artifact
- GitHub Actions for a minor, a patch and a digest

One exception holds for the six repositories of the Business Cockpit. An application runs them
together, so they have to name the same version of Quarkus, Spring Boot and JaCoCo. No update of
these three merges itself there, a patch included. The first pull request of Renovate starts a worker
of [ops](https://github.com/vanillabp/ops), which raises the version in all six and merges when all
of them are green.

Three kinds of update stay with a person, and each for its own reason:

- **A minor of Spring Boot or Quarkus**, because the README of every repository names the platform
  versions it is built against. Moving the line changes what is supported, and that is a decision
  rather than an update. Their patches ride in a pull request of their own, because a group
  is only as fast as the slowest thing in it and this minor is never going to merge itself.
- **A minor of the BPMS**, meaning `org.camunda.bpm` and `io.camunda`. The engine respectively the
  client a build was compiled against decides which servers the artifact accepts, so this bump
  reaches every application consuming it. A patch keeps the line and merges itself; the Camunda 8
  adapter refines the rule per release line in its own configuration.
- **Majors**, where a green build proves the least.

### What automerge needs to be safe

Renovate merges when the branch is green, and "green" is whatever the repository requires. Without
**required status checks** in the branch protection of `main` there is nothing to fail, and
automerge degrades into merging everything. Configure the build workflow of each repository as a
required check before relying on this.

A pull request builds one release line, while the whole matrix runs nightly, so a patch which only
breaks another line would be merged and show up in the night. The Camunda 8 adapter closes that hole
itself: a pull request which moves one of its client pins calls the matrix and waits for it.

## What never gets a pull request

Two test libraries of the Quarkus modules are pinned by hand and never raised by Renovate:
`io.rest-assured:json-path` and `org.jboss.shrinkwrap:shrinkwrap-api`. The Quarkus BOM does not
manage them, but each one has to match a library which the BOM does manage: json-path the version
of rest-assured, shrinkwrap-api the version of shrinkwrap-depchain. A newer version on its own
mixes two versions of the same library in the Quarkus tests, and the tests fail at the start. So
both are raised together with the Quarkus update which raises their partner.

The rules live in this preset and not in each repository, because the Operaton and CIB seven
adapters keep their own `renovate.json`. A rule in the Camunda 7 adapter never reaches them by the
sync.

## Who runs it

The app Mend hosts runs Renovate for these repositories. Its scope, meaning which repositories it
may touch, is set in GitHub rather than at Mend: organisation settings, GitHub Apps, Renovate,
Repository access. An account at Mend is not needed for that, their portal link in every
dependency dashboard is an offer and not a requirement.

A new repository joins in two steps: add it to the app's repository access, and commit a
`renovate.json` which extends this preset. Everything about WHAT is updated stays in the preset.

There used to be a second way, a Renovate process of our own in a workflow of this repository,
kept dormant as a fallback while the hosted app reached only one repository. Since the hosted app
covers all of them, that workflow and its `self-hosted.js` are gone. Two Renovate instances on one
repository would share the `renovate/*` branches and the dependency dashboard and overwrite each
other, so only one may run.

The blueprints live in an organisation of their own, where the hosted app is installed for one
repository only: `vanillabp-blueprints/blueprints`. The blueprint repositories next to it are
read-only mirrors, force-pushed from that monorepo by its split job, so a pull request against one
of them would be overwritten by the next split.
