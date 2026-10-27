# Repository Decisions

This document holds the decisions about how the project is *run*: what the repository allows, what the automation does, what has to pass before a change reaches `main`. None of it is compiled into anything.

The decisions about the thing that ships — the target framework, the test runner, the line endings, the code — are in [Decisions](https://github.com/ernolf/WinDAV/wiki/Decisions) and keep their own numbering. Entries here carry an `R` so that a reference is never ambiguous. New entries are appended, never renumbered; an entry that turns out wrong gets a successor that supersedes it, and the original stays.

## Contents

- [R1. Public from the first commit](#r1-public-from-the-first-commit)
- [R2. The README says up front that nothing works](#r2-the-readme-says-up-front-that-nothing-works)
- [R3. The settings file Visual Studio writes is ignored](#r3-the-settings-file-visual-studio-writes-is-ignored)
- [R4. Code and tests first, CI second](#r4-code-and-tests-first-ci-second)
- [R5. Actions are pinned to a commit SHA](#r5-actions-are-pinned-to-a-commit-sha)
- [R6. The copyright holder is written out in full](#r6-the-copyright-holder-is-written-out-in-full)
- [R7. A check step for the copyright holder](#r7-a-check-step-for-the-copyright-holder)
- [R8. Issues, projects and the wiki are off for now](#r8-issues-projects-and-the-wiki-are-off-for-now)
- [R9. Branch protection and the pull request requirement](#r9-branch-protection-and-the-pull-request-requirement)
- [R10. Squash and merge commit, never rebase](#r10-squash-and-merge-commit-never-rebase)
- [R11. ncmake maintains the workflows](#r11-ncmake-maintains-the-workflows)
- [R12. No public text cites a private document](#r12-no-public-text-cites-a-private-document)
- [R13. A list of open points is a waiting room, not a home](#r13-a-list-of-open-points-is-a-waiting-room-not-a-home)
- [R14. Dependency updates arrive as one pull request per ecosystem](#r14-dependency-updates-arrive-as-one-pull-request-per-ecosystem)
- [R15. The WinFsp binding is raised by hand, not by Dependabot](#r15-the-winfsp-binding-is-raised-by-hand-not-by-dependabot)
- [R16. A NuGet update is not finished until the lock files are](#r16-a-nuget-update-is-not-finished-until-the-lock-files-are)

## R1. Public from the first commit

Decided on numbers, not on taste:

- For public repositories the standard runners are free without a cap.
- On the free plan a private repository gets 2000 minutes a month, and Windows runners count double. A Windows project with CI, CodeQL and a weekly schedule spends that quickly.
- CodeQL and code scanning are a paid Advanced Security feature for private repositories and free for public ones. That was the deciding argument.

Public to private is reversible, unlike a gist. What is not polite is rewriting history after the first clones exist.

Cost of reversal: one settings toggle, and the loss of free CodeQL.

In the repository settings from the day it was created; the tree it opened with is [`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7).

## R2. The README says up front that nothing works

A repository that is public before it is usable owes its visitors a sentence, above the fold, directly under the heading:

> **There is nothing to see here yet.** This repository holds the build infrastructure and the project layout. No feature works, nothing mounts, nothing installs. It is public from the first commit so that the tooling can run in the open, not because any of it is ready to use.

The earlier `## Status` section went away with it, so that the same statement does not appear twice.

Cost of reversal: deleting a paragraph, once there is something to see.

In the tree before pull requests ([`482dc99`](https://github.com/ernolf/WinDAV/commit/482dc99e30a7d0012197f4558ed7db28ea4d6ddf)).

## R3. The settings file Visual Studio writes is ignored

Visual Studio 2026 drops an empty `settings.VisualStudio.json` into the repository root the moment the options window is opened. It is in `.gitignore`: shared settings belong in `.editorconfig`, which every editor understands.

Cost of reversal: one line.

In the tree before pull requests ([`65a9b8c`](https://github.com/ernolf/WinDAV/commit/65a9b8c6e36f61f11bd500c0b70164913770681d)).

## R4. Code and tests first, CI second

A test run with no tests at all ends with exit code 8 under Microsoft.Testing.Platform, and that cannot be suppressed — `--minimum-expected-tests 0` does not change it either. Rather than soften the gate, the order was swapped: first real code with its tests, then the CI that immediately has something worth checking.

This is not a detour. It is the reason the test gate cannot go green by having nothing to test.

Cost of reversal: none; it is an ordering, not a structure.

Visible in the sequence: the parser and its tests landed in [`4003382`](https://github.com/ernolf/WinDAV/commit/4003382f7f0b4078caecbc7cce8ade7d903d9e47), the workflows thirty-nine seconds later in [`ccfc3e6`](https://github.com/ernolf/WinDAV/commit/ccfc3e604d7c7699e79b6e8868d3e46d2f3c6410).

## R5. Actions are pinned to a commit SHA

Every action in use is nailed to a commit hash, with the version as a trailing comment. A tag like `v4` is movable and can be repointed at other code; a hash cannot. Dependabot keeps the pins current.

```
actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1   # v7.0.1
actions/setup-dotnet@a98b56852c35b8e3190ac28c8c2271da59106c68 # v6.0.0
github/codeql-action@db488ddef3bf6cb639b32c2e9a7c0a7ea8271d28 # v4.37.8
fsfe/reuse-action@676e2d560c9a403aa252096d99fcab3e1132b0f5   # v6.0.0
```

Since [R11](#r11-ncmake-maintains-the-workflows) every workflow carries the pins its template carries. For `ci.yml` and `codeql.yml` the template is the repository's own, in `.ncmake/workflows/`, and that is where Dependabot raises them.

Cost of reversal: a search and replace, and a supply chain that can move under the build.

In the tree before pull requests ([`ccfc3e6`](https://github.com/ernolf/WinDAV/commit/ccfc3e604d7c7699e79b6e8868d3e46d2f3c6410)).

## R6. The copyright holder is written out in full

Every `SPDX-FileCopyrightText` line reads in full:

```
SPDX-FileCopyrightText: 2026 [ernolf] Raphael Gradenwitz <raphael.gradenwitz@googlemail.com>
```

Never shortened to the handle alone. The GPG key that signs the commits carries the same form.

In the build metadata — `Company`, `Authors`, `Copyright`, which end up in every `.dll` and in `windav.exe` — the name stands without the address. The address goes only where SPDX asks for it.

Applied in thirteen places: eleven file headers, `REUSE.toml`, and `ProductVendor` in `Directory.Build.props`.

One exception since [R11](#r11-ncmake-maintains-the-workflows): the `.license` file beside the workflow lock carries the name without the address. That file is generated by ncmake, and a hand correction would last until the updater next ran.

Cost of reversal: a renaming commit across every file, plus a new key.

In the tree before pull requests ([`573c3c1`](https://github.com/ernolf/WinDAV/commit/573c3c1292cc7c5fdc512b2c49cbe8ba83f16a6d)).

## R7. A check step for the copyright holder

The REUSE check verifies only that a copyright line exists, not which name it carries — a shortened holder passes green. So `reuse.yml` grew an extra step that greps every SPDX line and fails on anything that is not the exact string from [R6](#r6-the-copyright-holder-is-written-out-in-full).

The character class `[T]` in the pattern is what keeps the step from finding its own source line as a violation. Tried dry three times before it went in: the current tree green, a simulated short line caught, and `reuse.yml` finding nothing but its own correct header.

Cost of reversal: none, and it was in fact reversed.

Superseded by [R11](#r11-ncmake-maintains-the-workflows). `reuse.yml` is a managed file from [#2](https://github.com/ernolf/WinDAV/pull/2) on, and a hand-written step inside a managed file survives only until the updater runs. Nothing in the repository now checks *which* name a copyright line carries.

In the tree before pull requests ([`573c3c1`](https://github.com/ernolf/WinDAV/commit/573c3c1292cc7c5fdc512b2c49cbe8ba83f16a6d)), removed again in [#2](https://github.com/ernolf/WinDAV/pull/2).

## R8. Issues, projects and the wiki are off for now

Switched off in the repository settings to keep the surface small until there is something to put in them.

No effect on the work: pull requests cannot be switched off anyway, Dependabot raises pull requests and not issues, and CodeQL findings land under *Security*.

Cost of reversal: three settings toggles.

Superseded on 2026-08-28. Issues and the wiki are on and in use — eleven labels on two axes, five milestones by deliverable, and this wiki. Projects stays off, and no longer provisionally: a project board lives outside the repository, is private by default, and an empty board reads from the outside like an abandoned effort.

Set in the repository settings; nothing in the tree records it.

## R9. Branch protection and the pull request requirement

Every change goes through a pull request; direct pushes to `main` are blocked.

The deciding reason is the DCO app: it inspects pull requests and nothing else. A direct push to `main` produces no pull request and therefore no check — the app simply sees nothing there. Without the requirement, the only sign-off guard left would be the hook in `.git/config`, which is not versioned. That is exactly the gap the app is meant to close.

On top of that, CI on a push to `main` runs too late. It runs, but the commit is already in; if it goes red, the broken state stays in the history. On a pull request the merge result is checked first. And the pull request body has room for the *why*, for the alternatives and for what was discarded — the commit message says the *what*, briefly.

The ruleset is imported under *Settings ▸ Rules ▸ Rulesets ▸ New ruleset ▸ Import a ruleset* and holds:

- `deletion` and `non_fast_forward` — `main` cannot be deleted and cannot be force-pushed
- `required_signatures` — every commit needs a valid signature
- `pull_request` with `required_approving_review_count: 0` — important, because one cannot approve one's own pull request; at 1 the repository would be locked against its only contributor
- `bypass_actors: []` — no exceptions. The owner can always deactivate the ruleset, so locking oneself out is not possible.

Deliberately not set: *Require branches to be up to date before merging*. It would force an update before every merge, and GitHub's "Update with rebase" button produces unsigned commits, which then fail `required_signatures`. A rebase belongs on the local machine.

Two peculiarities, both found rather than assumed. The required checks are named after the job, not after the workflow, so the names have to be read off a real run instead of guessed — a required check under a wrong name is never reported and parks the pull request on *Expected — Waiting for status to be reported* forever. And GitHub adds `require_extra_approval_for_unattributed_changes: true` on import by itself; together with `required_approving_review_count: 0` that is a candidate for a pull request waiting on an approval nobody can give.

Cost of reversal: one settings change, and every guarantee above at once.

Set in the repository settings; nothing in the tree records it.

## R10. Squash and merge commit, never rebase

`squash` and `merge` are allowed, `rebase` is not. Which of the two is decided per pull request.

Squash — for pull requests with a single commit. GitHub signs the squash commit with its own key, so it is `verified`; the author's own GPG signature on the source commit is lost in the process. That is the accepted price. In return: one pull request becomes exactly one commit on `main` instead of a commit plus a merge commit; GitHub writes the pull request number into the message, so the history links back with one click; and the source commit keeps its own signature inside the pull request.

Merge commit — for pull requests with several commits. Here it weighs more that each individual commit arrives on `main` under the author's own signature. Squashing would fuse several separate steps into one and replace every signature with GitHub's.

Rebase stays off. GitHub's rebase produces unsigned commits — with `required_signatures` that is precisely the case that must not happen.

A consequence for the pull request title: on a squash, GitHub makes the title the commit message on `main`. So the title itself has to follow Conventional Commits — `feat: read the RFC 4918 properties into typed values`, not a prose sentence. A nicely phrased title otherwise lands in the history for good and breaks the convention exactly where it counts.

With `nextcloud/server` the browser-side rebase does not show up because `required_signatures` is not set there: what they require is a DCO sign-off, not a GPG signature. There is no trick to copy.

Cost of reversal: one settings change; the history keeps whatever shape it already has.

Set in the repository settings; nothing in the tree records it.

## R11. ncmake maintains the workflows

Planned this way from the outset: WinDAV gets the same setup as NcDavTray. Despite the name, ncmake is not limited to Nextcloud apps.

Seven workflows are managed by it:

| Workflow | Origin | Purpose |
|---|---|---|
| `block-unconventional-commits.yml` | `nextcloud` | check pull request commits against Conventional Commits |
| `branch-cleanup.yml` | `ncmake` | delete the head branch after a merge |
| `ci.yml` | `local` | build, test and check the formatting |
| `codeql.yml` | `local` | analyse the C# code with CodeQL |
| `lint-actions-security.yml` | `ncmake` | check the workflows with zizmor ([#157](https://github.com/ernolf/WinDAV/pull/157)) |
| `reuse.yml` | `nextcloud` | check REUSE compliance on a pull request |
| `workflow-updater.yml` | `ncmake` | keep the managed workflows current |

`branch-cleanup.yml` is the travelling counterpart to the *Automatically delete head branches* repository setting: the setting has to be made by an admin per repository, the workflow comes with the repository. The setting stays off and the workflow does the tidying.

The template replaces the hand-written `reuse.yml`, and the check step from [R7](#r7-a-check-step-for-the-copyright-holder) goes with it. The mechanism decides this: `.ncmake-workflows.json` holds a hash per managed workflow, and anything that deviates is reset on the next run. A hand-written step inside a managed file would therefore have lasted until then. The alternative was to leave `reuse.yml` unmanaged and maintain the action digests by hand forever — exactly the work ncmake takes away.

The check step would have collided in three places. Two of them dissolve with it:

1. Foreign copyright. `block-unconventional-commits.yml` comes from Nextcloud's organisation template and carries `2024 Nextcloud GmbH and Nextcloud contributors`. That is correct as it stands and now needs no exception.
2. A shortened holder of one's own. ncmake writes a `.license` file beside the generated `.ncmake-workflows.json`, because JSON has nowhere to put a header, and names the holder without the address. The provision for this — `wf_lock_copyright` from `mk/workflows.mk`, set in a file pulled in by `-include ncmake.mk` — is not needed; this repository has no `ncmake.mk`.
3. Missing licence texts. This one stays, independent of the check step. The bootstrap is MIT, the generated `.license` is CC0-1.0, the repository itself GPL-3.0-or-later. REUSE wants the text of every licence in use — and reports a licence that nobody uses just as loudly. `MIT.txt` and `CC0-1.0.txt` therefore had to arrive together with the makefile and the lock.

One aftereffect for [R9](#r9-branch-protection-and-the-pull-request-requirement): the required check from `reuse.yml` has been called `reuse-compliance-check` ever since, no longer `Check licence headers`. The organisation template gives the job no `name:`, so GitHub uses the job identifier.

`ci.yml` and `codeql.yml` stayed hand-written at first. Since [#152](https://github.com/ernolf/WinDAV/pull/152) their sources live in `.ncmake/workflows/` and the manager installs them with the origin `local`. A pin bump takes the same path as a template update: Dependabot raises the source, the workflow updater installs it. Dependabot therefore watches `/.ncmake/workflows`, not `/`; a copy raised in place would count as modified and never be updated again.

Cost of reversal: the seven workflows would have to be maintained by hand again, including their action digests.

Built in [#2](https://github.com/ernolf/WinDAV/pull/2), the eighteen-line bootstrap `Makefile` that fetches the shared makefile, the four workflows with lock and `.license`, both licence texts and three `.gitignore` entries.

## R12. No public text cites a private document

An issue, a pull request, a commit message, a wiki page and the source all stand for a reader who has the repository and the wiki and nothing else. The working documents of this project live on one machine; a reference to them is a reference into the dark.

It was not carelessness that put them there. The private scope document was the main document long before there was a public side, so citing it was the obvious thing to do — and by the time the wiki existed, sixteen places had inherited it: eight issue bodies and eight passages in [Decisions](https://github.com/ernolf/WinDAV/wiki/Decisions). Four of those read `§4`, `§6.5`, `§10`, which is worse than a dead reference: it looks like a pointer to a section of the same page.

Where a reason is needed, a link into the wiki takes its place. Where the reason is not published, the sentence has to carry itself — or the section gets published.

Cost of reversal: none worth naming. The rule costs a link where a file name used to stand.

Cleaned up on 29 August 2026: the eight issues that carried it by hand, the wiki in one commit. The source followed in [#66](https://github.com/ernolf/WinDAV/pull/66): forty-three references in twenty-six files, each one turned into the wiki heading it meant.

## R13. A list of open points is a waiting room, not a home

Small things noticed in passing are collected in a list that lives with the working notes, outside the repository. It had grown to twelve entries before anyone looked at it as a whole, and that is the failure it invites: a list that only grows is not a list, it is a heap.

An entry leaves it in the same round in which it is written, one of three ways: it is done at once, or it becomes an issue, or it is struck expressly and the reason is recorded. Anything small enough to lie around is small enough to be either done or thrown away. The twelve went that way — nine done, three struck — and the list is empty.

Cost of reversal: none. Dropping the rule brings the heap back.

Applied on 29 August 2026, together with [R12](#r12-no-public-text-cites-a-private-document).

## R14. Dependency updates arrive as one pull request per ecosystem

Dependabot opened six pull requests on 30 August 2026, one per dependency. Two of them, [#54](https://github.com/ernolf/WinDAV/pull/54) and [#55](https://github.com/ernolf/WinDAV/pull/55), raise `github/codeql-action/analyze` and `github/codeql-action/init` from `4.37.8` to `4.37.9`. They are two halves of one change: the workflow calls both, and CodeQL refuses to run when the halves disagree.

```
##[error]Loaded a configuration file for version '4.37.8', but running version '4.37.9'
```

So each of the two fails its own required check, and there is no order in which one of them can go first. A pull request per dependency is not merely noisy here; it can be unmergeable by construction.

Both ecosystems are grouped instead: every NuGet update of a round comes as one pull request, every Actions update of a round as another.

Cost of reversal: eight lines out of `.github/dependabot.yml`. The price of grouping is the ordinary one — a group is reviewed and merged whole, and one member that cannot go holds the rest.

Applied on 30 August 2026.

## R15. The WinFsp binding is raised by hand, not by Dependabot

`winfsp.net` is pinned low on purpose. The version of the binding is the minimum driver version a user has to install: `CheckVersion()` in `Api` throws when the driver's minor is older than the binding's, so a `2.2` binding does not start against a `2.1` driver ([56](https://github.com/ernolf/WinDAV/wiki/Decisions#56-winfsp-is-referenced-as-a-nuget-binding-the-driver-is-a-minimum-requirement)). Raising the package raises the system requirement for every user, and obliges the installer to ship the matching MSI. That is a release decision. It does not belong in a pull request titled `chore: Bump winfsp.net`, and it is not answered by a green tick.

[#59](https://github.com/ernolf/WinDAV/pull/59) was that pull request. The package is excluded from the update run instead. When WinDAV requires a newer driver is settled where decision 56 settles it: in front of a virtual machine that shows the stated minimum really carries.

The exclusion covers security updates as well, and that is the part it costs: nothing will announce a fix in the binding. WinFsp releases are watched by hand — the driver is installed by hand in any case, so there was never an automatic path here.

Cost of reversal: two lines.

Applied on 30 August 2026.

## R16. A NuGet update is not finished until the lock files are

Every project keeps a `packages.lock.json` and CI restores with `--locked-mode`, so a version that moves without its lock file moving is a failed build and not a surprise three weeks later. Together with central package management and `CentralPackageTransitivePinningEnabled`, that puts an entry into the lock file of every project which inherits a package through a `ProjectReference`, marked `CentralTransitive`.

Dependabot does not write those. In [#58](https://github.com/ernolf/WinDAV/pull/58) it raised `Directory.Packages.props` and `src/WinDav.Core/packages.lock.json`, and left the projects that inherit the package alone:

```
error NU1004: Mistmatch between the requestedVersion of a lock file dependency marked as
CentralTransitive and the the version specified in the central package management file.
Lock file version [10.0.10, ), central package management version [10.0.11, ).
```

Taking up such a pull request therefore has a second step: `dotnet restore WinDAV.slnx --force-evaluate` on its branch, and the lock files that rewrites go on top as one commit. Until that commit is there the pull request cannot be merged, which is the lock file doing exactly what it is for.

The second thing worth writing down is that these pull requests close themselves, which reads like a withdrawal and is none. A run that follows a merge into `main` looks for the version of the package in the `.csproj` — where, under central package management, there is no version at all — and closes its own pull request:

```
INFO No updatable version found for winfsp.net in /src/WinDav.Fs/WinDav.Fs.csproj.
POST /update_jobs/1545615078/close_pull_request
```

with the comment *Looks like winfsp.net is no longer updatable, so this is no longer needed*. [#57](https://github.com/ernolf/WinDAV/pull/57) and [#59](https://github.com/ernolf/WinDAV/pull/59) went that way on 30 August 2026, minutes after a merge that had nothing to do with either, and neither had changed anything on `main`. A NuGet pull request from the bot is taken up in the round it appears in, or it is not there any more.

Cost of reversal: none. Dropping the lock files would drop the step with them, and with it the guarantee that what CI restores is what was resolved.

Written on 30 August 2026.
