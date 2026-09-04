# Decisions

Every entry here is load-bearing: something else in the repository already depends on it, and reversing it is a refactor rather than an edit. New entries are appended, never renumbered. An entry that turns out wrong gets a successor entry that supersedes it; the original stays.

The project language is English throughout — source, comments, identifiers, commit messages, issues and these entries. That one predates the numbering; it was never up for decision.

## Contents

- [1. C# on .NET 10](#1-c-on-net-10)
- [2. The product name lives in exactly one place](#2-the-product-name-lives-in-exactly-one-place)
- [3. Namespaces are literal, not derived](#3-namespaces-are-literal-not-derived)
- [4. The project graph](#4-the-project-graph)
- [5. net10.0 is the default target, -windows is opt-in](#5-net100-is-the-default-target--windows-is-opt-in)
- [6. .slnx as the solution format](#6-slnx-as-the-solution-format)
- [7. Central Package Management with lock files](#7-central-package-management-with-lock-files)
- [8. Warnings are errors; formatting is a separate gate](#8-warnings-are-errors-formatting-is-a-separate-gate)
- [9. Build output in artifacts/](#9-build-output-in-artifacts)
- [10. Versioning from git tags](#10-versioning-from-git-tags)
- [11. LF in the working tree, on every platform](#11-lf-in-the-working-tree-on-every-platform)
- [12. GPL-3.0-or-later, REUSE, DCO](#12-gpl-30-or-later-reuse-dco)
- [13. WinFsp as the file system host](#13-winfsp-as-the-file-system-host)
- [14. xunit.v3 on Microsoft.Testing.Platform](#14-xunitv3-on-microsofttestingplatform)
- [15. InvariantGlobalization is deliberately not set](#15-invariantglobalization-is-deliberately-not-set)
- [16. DavClient does not own its HttpClient](#16-davclient-does-not-own-its-httpclient)
- [17. Only 207 is an answer](#17-only-207-is-an-answer)
- [18. No named properties means allprop](#18-no-named-properties-means-allprop)
- [19. The XML declaration is a literal, not something XDocument writes](#19-the-xml-declaration-is-a-literal-not-something-xdocument-writes)
- [20. DavContent owns the response; the body stays a stream](#20-davcontent-owns-the-response-the-body-stays-a-stream)
- [21. A range request accepts 200 as well as 206](#21-a-range-request-accepts-200-as-well-as-206)
- [22. A stream handed to the client is never closed by it](#22-a-stream-handed-to-the-client-is-never-closed-by-it)
- [23. Failures travel as HttpRequestException with the status attached](#23-failures-travel-as-httprequestexception-with-the-status-attached)
- [24. Failures are translated at the seam, not carried across it](#24-failures-are-translated-at-the-seam-not-carried-across-it)
- [25. One path form, fixed at the seam](#25-one-path-form-fixed-at-the-seam)
- [26. OpenReadAsync promises more than HTTP guarantees](#26-openreadasync-promises-more-than-http-guarantees)
- [27. Absence is an exception, not a null](#27-absence-is-an-exception-not-a-null)
- [28. A path from outside never leaves the base](#28-a-path-from-outside-never-leaves-the-base)
- [29. What the seam hands out owns the response](#29-what-the-seam-hands-out-owns-the-response)
- [30. A status is read in the light of the verb](#30-a-status-is-read-in-the-light-of-the-verb)
- [31. A rule that does not fit is switched off by name, with the reason next to it](#31-a-rule-that-does-not-fit-is-switched-off-by-name-with-the-reason-next-to-it)
- [32. The protocol lives in WinDav.Dav, the vendor in the provider](#32-the-protocol-lives-in-windavdav-the-vendor-in-the-provider)
- [33. Extra headers are a parameter of the client, not knowledge in it](#33-extra-headers-are-a-parameter-of-the-client-not-knowledge-in-it)
- [34. Chunked upload is used only where it is safe](#34-chunked-upload-is-used-only-where-it-is-safe)
- [35. A chunk is read into a borrowed buffer](#35-a-chunk-is-read-into-a-borrowed-buffer)
- [36. The product name lives in the build, not in the source](#36-the-product-name-lives-in-the-build-not-in-the-source)
- [37. The configuration file has no room for a secret](#37-the-configuration-file-has-no-room-for-a-secret)
- [38. A configuration nobody can act on is refused whole, with all the reasons at once](#38-a-configuration-nobody-can-act-on-is-refused-whole-with-all-the-reasons-at-once)
- [39. The settings catalogue is written by hand and guarded by tests](#39-the-settings-catalogue-is-written-by-hand-and-guarded-by-tests)
- [40. The seam between core and transport carries no HTTP](#40-the-seam-between-core-and-transport-carries-no-http)
- [41. The connection is what gets closed](#41-the-connection-is-what-gets-closed)
- [42. Three settings in the transport, and none of them is taste](#42-three-settings-in-the-transport-and-none-of-them-is-taste)
- [43. Connect sends nothing](#43-connect-sends-nothing)
- [44. What crosses the seam is translated](#44-what-crosses-the-seam-is-translated)
- [45. Permissions are what may be done, and null is not None](#45-permissions-are-what-may-be-done-and-null-is-not-none)
- [46. Two narrow hooks instead of a copied object construction](#46-two-narrow-hooks-instead-of-a-copied-object-construction)
- [47. What is asked for is what has a consumer](#47-what-is-asked-for-is-what-has-a-consumer)
- [48. OCS version 2, and the envelope is read before the payload](#48-ocs-version-2-and-the-envelope-is-read-before-the-payload)
- [49. The user id is asked for, not inferred from the login](#49-the-user-id-is-asked-for-not-inferred-from-the-login)
- [50. The browser is not opened in the vendor layer](#50-the-browser-is-not-opened-in-the-vendor-layer)
- [51. A poll that has not been granted is the normal case, not an error](#51-a-poll-that-has-not-been-granted-is-the-normal-case-not-an-error)
- [52. The app password is deleted, but not insisted upon](#52-the-app-password-is-deleted-but-not-insisted-upon)
- [53. The browser is chosen, and the address can be copied](#53-the-browser-is-chosen-and-the-address-can-be-copied)
- [54. An account is a login name with its password](#54-an-account-is-a-login-name-with-its-password)
- [55. Hrefs are decoded and compared segment by segment](#55-hrefs-are-decoded-and-compared-segment-by-segment)
- [56. WinFsp is referenced as a NuGet binding; the driver is a minimum requirement](#56-winfsp-is-referenced-as-a-nuget-binding-the-driver-is-a-minimum-requirement)
- [57. A mount is a network drive but can appear as a local disk](#57-a-mount-is-a-network-drive-but-can-appear-as-a-local-disk)
- [58. The name and the icon of a mount belong to the user](#58-the-name-and-the-icon-of-a-mount-belong-to-the-user)
- [59. The remote path is set once, and on the provider](#59-the-remote-path-is-set-once-and-on-the-provider)
- [60. A password is asked for, never passed in](#60-a-password-is-asked-for-never-passed-in)
- [61. A mount lives as long as the command that holds it](#61-a-mount-lives-as-long-as-the-command-that-holds-it)
- [62. A failure is a sentence and a number](#62-a-failure-is-a-sentence-and-a-number)
- [63. A date on the epoch counts as not stated](#63-a-date-on-the-epoch-counts-as-not-stated)
- [64. Free is what the server says; total is free plus used](#64-free-is-what-the-server-says-total-is-free-plus-used)
- [65. Name and icon are written, re-applied and taken away again](#65-name-and-icon-are-written-re-applied-and-taken-away-again)
- [66. A store that feels like a sync client without being one](#66-a-store-that-feels-like-a-sync-client-without-being-one)
- [67. One interface, and in the same product](#67-one-interface-and-in-the-same-product)
- [68. Two secret stores behind one seam, DPAPI first](#68-two-secret-stores-behind-one-seam-dpapi-first)
- [69. What a login issued is handed back when it is removed](#69-what-a-login-issued-is-handed-back-when-it-is-removed)
- [70. An account is a server and a user, and its secret sits under a key of its own](#70-an-account-is-a-server-and-a-user-and-its-secret-sits-under-a-key-of-its-own)
- [71. Four names for an account: uuid, id, userId, loginId](#71-four-names-for-an-account-uuid-id-userid-loginid)
- [72. mount takes an account](#72-mount-takes-an-account)
- [73. A mount that stays](#73-a-mount-that-stays)
- [74. Logging: five levels, four areas, and a switch that turns itself off](#74-logging-five-levels-four-areas-and-a-switch-that-turns-itself-off)
- [75. The read path: read ahead, keep attributes briefly, and let the server set the width](#75-the-read-path-read-ahead-keep-attributes-briefly-and-let-the-server-set-the-width)
- [76. Listings are kept, an ETag says whether they still hold, and F5 throws them away](#76-listings-are-kept-an-etag-says-whether-they-still-hold-and-f5-throws-them-away)
- [77. A listing that is held answers what is not in it](#77-a-listing-that-is-held-answers-what-is-not-in-it)
- [78. A listing that has run out is fetched again when a name in it is asked for](#78-a-listing-that-has-run-out-is-fetched-again-when-a-name-in-it-is-asked-for)
- [79. A request that is already in flight is waited for instead of sent again](#79-a-request-that-is-already-in-flight-is-waited-for-instead-of-sent-again)
- [80. A question about a single name is settled inside the mount, never on the wire](#80-a-question-about-a-single-name-is-settled-inside-the-mount-never-on-the-wire)
- [81. A name not found elsewhere buys no listing](#81-a-name-not-found-elsewhere-buys-no-listing)
- [82. What changed last is read ahead first](#82-what-changed-last-is-read-ahead-first)
- [83. `calibrate` sets the width of reading ahead, it does not switch it off](#83-calibrate-sets-the-width-of-reading-ahead-it-does-not-switch-it-off)
- [84. The mount says who walked it, and what the shell has registered](#84-the-mount-says-who-walked-it-and-what-the-shell-has-registered)

## 1. C# on .NET 10

WinDAV is written in C# against `net10.0`. The alternative was a native driver in C or C++, which buys nothing here: the work is HTTP, XML and cache bookkeeping, not kernel code. The kernel part is delegated (see [13](#13-winfsp-as-the-file-system-host)).

Cost of reversal: total rewrite.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 2. The product name lives in exactly one place

`Directory.Build.props` declares `ProductName`, `ProductSlug`, `ProductVendor` and `ProductRepository`. Everything user-visible derives from them — the assembly metadata, the executable name (`AssemblyName` of the CLI is `$(ProductSlug)`), the package metadata. No literal "WinDAV" appears in any other project file.

Cost of reversal: none, which is the point.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 3. Namespaces are literal, not derived

Namespaces are spelled `WinDav.*` in source and are deliberately *not* derived from `ProductName`. MSBuild property substitution in namespaces would make a rename look free while silently breaking every consumer that ever compiled against the old name. A rename of the namespaces stays a deliberate, reviewable refactor.

Note the casing difference: the product is `WinDAV`, the namespace root is `WinDav`. .NET naming rules treat an acronym of more than two letters as a word.

Cost of reversal: a mechanical rename across the tree, plus a breaking change for anyone referencing the assemblies.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 4. The project graph

```
WinDav.Abstractions      the provider seam, no dependencies at all
WinDav.Dav               RFC 4918 on the wire            -> Abstractions
WinDav.Core              mounts, cache, configuration    -> Abstractions
WinDav.Providers.WebDav  plain RFC 4918 provider         -> Abstractions, Dav
WinDav.Providers.Nextcloud                               -> Abstractions, Dav
WinDav.Fs                WinFsp host, Windows-only       -> Abstractions, Core
WinDav.Cli               the windav executable           -> Core, Fs, Providers.*
```

`WinDav.Core` does not reference `WinDav.Dav`. That is the constraint that keeps the seam real: the core cannot reach past a provider into the protocol layer, because it cannot see it. The plain WebDAV provider exists for the same reason — an abstraction with a single implementation is an assumption, not an abstraction.

Cost of reversal: the moment `Core` gains a reference to `Dav`, the seam stops being enforced by the compiler and starts being enforced by discipline. Do not.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 5. `net10.0` is the default target, `-windows` is opt-in

`Directory.Build.props` sets `TargetFramework` to `net10.0` without a platform suffix. Only `WinDav.Fs` and `WinDav.Cli` opt into `net10.0-windows`. So the protocol, core and provider layers cannot call a Windows API even by accident — the reference simply is not there.

This is what keeps the option of a second file system host (or a test harness that runs on Linux CI) open without a rewrite.

Cost of reversal: cheap to widen, expensive to narrow again once a Windows call has leaked into a lower layer.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); first opted into in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 6. `.slnx` as the solution format

The XML solution format, not the classic `.sln`. No GUIDs, no merge conflicts on project ordering, readable in a diff. Supported by the .NET 10 SDK and by Visual Studio 2026.

Cost of reversal: `dotnet sln migrate` in the other direction is a single command.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 7. Central Package Management with lock files

`Directory.Packages.props` holds every version; a `.csproj` names a package but never a version. `CentralPackageTransitivePinningEnabled` extends that to transitive dependencies. `RestorePackagesWithLockFile` writes a `packages.lock.json` per project, and the lock files are committed.

CI restores in locked mode, so an unreviewed version change fails the build instead of drifting in. `NuGetAudit` runs at level `low` over direct and transitive packages.

Cost of reversal: mechanical, but the audit trail is gone.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 8. Warnings are errors; formatting is a separate gate

`TreatWarningsAsErrors` and `CodeAnalysisTreatWarningsAsErrors` are on, with `AnalysisLevel` at `latest-recommended`. Correctness problems stop the build.

Formatting is deliberately *not* part of that. It is a CI gate (`dotnet format --verify-no-changes`) instead, so the inner loop never fights whitespace while nothing sloppy still reaches `main`. `.editorconfig` carries the rules, including naming, and analyzer severities are raised or lowered there with a reason next to each exception.

Cost of reversal: turning this off later means accepting a backlog of warnings that will never be paid down. It goes on now or never.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); the formatting gate came with the workflows in [`ccfc3e6`](https://github.com/ernolf/WinDAV/commit/ccfc3e604d7c7699e79b6e8868d3e46d2f3c6410).

## 9. Build output in `artifacts/`

`UseArtifactsOutput` puts everything under one `artifacts/` tree instead of scattering `bin/` and `obj/` through the source. One directory to ignore, one to delete, one to publish from.

Cost of reversal: path updates in CI and packaging.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 10. Versioning from git tags

MinVer derives the version from the nearest `v*` tag. There is no version literal anywhere in the repository. An untagged tree builds as `0.1.0-alpha.0.<height>`; tagging `v0.1.0` makes it a release, and nothing else changes.

Cost of reversal: low, but a hand-maintained version number would immediately start disagreeing with the tags.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 11. LF in the working tree, on every platform

`.gitattributes` sets `* text=auto eol=lf`; `.editorconfig` agrees. Three things are checked out CRLF instead: `.cmd`, the PowerShell extensions, and `packages.lock.json`.

This is a Windows product, so the instinct is CRLF — but the line endings that matter here are the ones the *tools* see, and `dotnet format --verify-no-changes` is a build gate that has to give the same answer on a Windows agent and a Linux one. A per-platform working tree would make that gate depend on where it ran. Visual Studio honours `.editorconfig` and writes LF without complaint.

There are two kinds of exception here, and they are not the same kind. `.cmd` and the PowerShell extensions are checked out CRLF because the interpreter reads them wrongly otherwise: a matter of correctness. `packages.lock.json` is checked out CRLF for a different reason — `dotnet restore` writes it with CRLF on Windows, and a file a tool rewrites at every restore should be checked out the way that tool writes it. Otherwise every restore leaves thirteen files that `git status` calls clean and the Git window in Visual Studio calls modified, until a `git add --renormalize .` puts the index straight again. It is thirteen and no others: `git ls-files --eol` finds no other file in the tree whose working copy disagrees with what is stored. On a Linux tree the same restore writes LF and the annoyance is mirrored — this is a Windows product and its lock files are written on Windows.

Neither exception changes what the repository holds. `text` normalises to LF on check-in; `eol` decides only what is written on checkout. The blob of a `.cmd` and the blob of a lock file are LF like every other. The gate this decision was made for is untouched: `dotnet format` does not look at JSON, both workflows run on `windows-latest`, and `--locked-mode` never rewrites a lock file.

Cost of reversal: one renormalising commit that touches every file. Cheap now, ugly later.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)). The line for the lock files came in [#69](https://github.com/ernolf/WinDAV/pull/69).

## 12. GPL-3.0-or-later, REUSE, DCO

The licence is GPL-3.0-or-later, matching NcDavTray and compatible with WinFsp's GPLv3. Compliance follows the REUSE specification: every source file carries an SPDX header, `REUSE.toml` covers the files that cannot, and the licence text lives in `LICENSES/`. Contributions are signed off (DCO), not copyright-assigned.

Cost of reversal: relicensing needs the agreement of every contributor. Effectively irreversible, which is the intent.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); the sign-off hook came in [`1f14c4c`](https://github.com/ernolf/WinDAV/commit/1f14c4c4bbbb3a78640a1e96efb2be827a330a4c).

## 13. WinFsp as the file system host

The mount is provided by WinFsp through its official .NET bindings. The alternative — a Windows Projected File System (ProjFS) provider — is read-heavy by design and does not give a general read/write network drive; writing a kernel-mode redirector is out of scope for a project of this size.

WinFsp is GPLv3, so the licence choice in [12](#12-gpl-30-or-later-reuse-dco) and this one are one decision, not two.

Settled by the spike — a throwaway program outside the repository, written before the first line of `WinDav.Fs`, that mounts a file system with nothing in it and holds it until Ctrl+C. Its purpose was to answer the questions that shape the build before code exists that would have to be thrown away again. The binding is referenced as a NuGet package, which is decision [56](#56-winfsp-is-referenced-as-a-nuget-binding-the-driver-is-a-minimum-requirement). WinFsp 2.2B4 is installed on the development machine, and the binding pinned at 2.1.25156 talks to it. An empty file system took a drive letter from an ordinary console, `elevated no`, both as a local disk and, with a prefix set, as a network drive. Mounting costs no administrator rights; the installer needs them once.

Cost of reversal: `WinDav.Fs` is the only project that would change, which is why it is its own project.

Built in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 14. xunit.v3 on Microsoft.Testing.Platform

Tests are xunit.v3, and they run on Microsoft.Testing.Platform, not VSTest. The `test.runner` key in `global.json` selects the runner repository-wide. This is not a preference: the .NET 10 SDK refuses to run a Microsoft.Testing.Platform project through the VSTest target at all.

The consequence is that the VSTest-era companions are absent — no `Microsoft.NET.Test.Sdk`, no `xunit.runner.visualstudio`, no `coverlet.collector`. A test project is its own executable, and coverage comes from `Microsoft.Testing.Extensions.CodeCoverage`. The invocation changes too: `dotnet test --solution WinDAV.slnx`, not `dotnet test WinDAV.slnx`. In Visual Studio, the Test Explorer needs *Tools ▸ Options ▸ Test ▸ Enable Microsoft Testing Platform support* — Visual Studio 2026 (18.9.1) finds the tests without it, so that line holds for older versions.

A run with no tests exits 8 rather than 0. That is left as is: it means the test gate cannot pass by being empty.

Cost of reversal: xunit v2 is a different assertion library and a different assembly model. Reversal means rewriting the tests.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); the first tests came with the multistatus parser in [`4003382`](https://github.com/ernolf/WinDAV/commit/4003382f7f0b4078caecbc7cce8ade7d903d9e47).

## 15. `InvariantGlobalization` is deliberately not set

Leaving it unset costs a little startup time and some binary size. Setting it to `true` would silently break culture-aware comparison and formatting — and this product will be localised, like NcDavTray is. Turning it on later is a one-line change; turning it off after code has been written against invariant behaviour is not.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

The counterparts in NcDavTray are [`Initialize-I18n`](https://github.com/ernolf/NcDavTray/blob/main/modules/Initialize-I18n.ps1) and [`T`](https://github.com/ernolf/NcDavTray/blob/main/modules/T.ps1).

## 16. `DavClient` does not own its `HttpClient`

The client is handed an `HttpClient` and keeps a reference to it. It is not `IDisposable`, and it never disposes what it was given. Base address, credentials, proxy, timeout and — above all — the lifetime of the handler belong to whoever built it.

That is not politeness, it is the documented way to use `HttpClient`: one handler serves many requests, and a per-operation instance exhausts sockets. Once a provider needs its own authentication, it will bring its own configured client; a `DavClient` that disposed it would break that.

Cost of reversal: none worth naming. Taking ownership later is an added interface and a constructor overload; giving it up after callers have relied on it is the direction that hurts.

Built in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 17. Only 207 is an answer

`PropFindAsync` accepts `207 Multi-Status` and nothing else. Every other status — including the rest of the 2xx range — throws `HttpRequestException` with the status attached.

`EnsureSuccessStatusCode` is not enough here. A server that does not speak WebDAV at the requested path, or a captive portal in front of it, answers `200 OK` with an HTML body. That body parses as *something*; treating it as a listing means the caller sees an empty directory where it should see a failure. A wrong answer is worse than an error.

Cost of reversal: one comparison.

Built in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 18. No named properties means `allprop`

`properties = null` (or an empty sequence) sends `DAV:allprop`; a non-empty sequence sends `DAV:prop` with exactly those names, vendor namespaces included.

`allprop` is the wider question, not the better one: a server answers it with the properties *it* considers live, and Nextcloud's `oc:` properties are not among them. So the fallback stays convenient for exploring, and any caller that actually depends on a property has to name it. The parameter is `IEnumerable<XName>`, which makes a vendor property no different from a standard one.

Cost of reversal: none; both request forms are already built.

Built in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 19. The XML declaration is a literal, not something `XDocument` writes

The request body is assembled as a constant `<?xml version="1.0" encoding="utf-8"?>` plus `XElement.ToString`, rather than by letting `XDocument.Save` emit the declaration.

`Save(TextWriter)` takes the encoding from the writer, and a `StringWriter` is UTF-16 — the body would declare `utf-16` while `StringContent` sends UTF-8. Servers that trust the declaration over the `Content-Type` charset then read garbage. Writing the line by hand keeps the declaration and the bytes in agreement, and it is one line.

Cost of reversal: one line.

Built in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 20. `DavContent` owns the response; the body stays a stream

A GET returns a `DavContent` that holds the `HttpResponseMessage` alive and hands out its stream. The body is never buffered, and the caller disposes the content.

Buffering would be the simpler signature and the wrong one: a mounted file system reads files of any size, and a `byte[]` return type puts each of them into memory whole. The cost is that ownership rules have to be stated — until the `DavContent` exists the method disposes the response, afterwards the content does.

Cost of reversal: a buffering overload can be added at any time on top of the stream. The other direction is the one that cannot be added later without breaking callers.

Built in [#4](https://github.com/ernolf/WinDAV/pull/4).

## 21. A range request accepts 200 as well as 206

`GetRangeAsync` treats both statuses as success and reports through `DavContent.IsPartial` which one arrived.

Serving a range is optional; RFC 9110 section 14.2 lets a server answer with the whole resource instead. Refusing that would make the client fail against servers that are behaving correctly. Silently treating it as a range would be worse: the caller would take the first bytes of the file for the bytes at the offset, and the corruption would be invisible.

Cost of reversal: none; the flag can be ignored.

Built in [#4](https://github.com/ernolf/WinDAV/pull/4).

## 22. A stream handed to the client is never closed by it

`PutAsync` sends the body through an internal `StreamPayload : HttpContent` instead of `StreamContent`, because `StreamContent` closes the stream it was given when the request is disposed.

The rule is the same one as for the `HttpClient` in [16](#16-davclient-does-not-own-its-httpclient): what the caller owns, the caller closes. A retry, a second write from the same source, or reading on after the write all break when the client quietly closes something it borrowed. `StreamPayload` also states a `Content-Length` for seekable streams, which spares the request from going out chunked.

Cost of reversal: one class, used in one place.

Built in [#5](https://github.com/ernolf/WinDAV/pull/5).

## 23. Failures travel as `HttpRequestException` with the status attached

There are no exception types of our own. Every refusal a server states — 404, 405, 409, 412, and a 207 answering a DELETE — throws `HttpRequestException` carrying the status code.

The status is what distinguishes the cases, and callers have to branch on it either way: 412 after a conditional PUT is a lost update, not a fault; 405 from MKCOL means the directory is already there. A hierarchy of exception classes would restate what the status already says and force every new case to grow a new type.

Cost of reversal: adding a derived type later is a source-compatible change, since callers catch `HttpRequestException` today.

Built in [#3](https://github.com/ernolf/WinDAV/pull/3) and extended to the write verbs in [#5](https://github.com/ernolf/WinDAV/pull/5).

## 24. Failures are translated at the seam, not carried across it

Inside `WinDav.Dav` every refusal is an `HttpRequestException` with the status attached, as decided in [23](#23-failures-travel-as-httprequestexception-with-the-status-attached). Across `IStorageProvider` that is not allowed. A provider maps what its store said onto a `ProviderError` and raises `ProviderException`.

Without the translation `WinDav.Core` and `WinDav.Fs` would end up catching `HttpRequestException`, and the seam would be decorative: the compiler would still forbid a reference to `WinDav.Dav`, while the exception types quietly made HTTP part of the contract. The original stays reachable as `InnerException` for logs, and nothing above the provider may depend on it.

Cost of reversal: the mapping lives in one method per provider.

Built in [#6](https://github.com/ernolf/WinDAV/pull/6).

## 25. One path form, fixed at the seam

Paths across `IStorageProvider` are absolute, separated by `/`, carry no trailing slash, and are **not** escaped. The root is `"/"`.

Percent-encoding is the provider's job, translating Windows paths is `WinDav.Fs`'s. That gives exactly one place per direction where it can go wrong, instead of every layer guessing whether what it holds is already encoded. Double-encoding a file with a `#` or a space in its name is the classic WebDAV client failure, and it happens where nobody agreed on which form travels.

Cost of reversal: every provider and the file system would have to change together.

Built in [#6](https://github.com/ernolf/WinDAV/pull/6) and enforced throughout in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 26. `OpenReadAsync` promises more than HTTP guarantees

The stream it returns begins at the requested offset, full stop. If the store ignored the range and sent the whole file, the provider skips forward before handing the stream over.

A caller that has to ask "did my offset actually apply" is a caller that will forget to ask. `DavContent.IsPartial` exists so that the provider can answer that question once, on the spot, where it still has the information.

Cost of reversal: none; the promise can only be weakened by breaking callers.

Built in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 27. Absence is an exception, not a `null`

`GetAsync` raises `ProviderException` with `ProviderError.NotFound` rather than returning `null` for a path that does not exist.

A `null` that gets used anyway fails later and somewhere else, with nothing left pointing at the path that was missing. The file system layer has to handle absence explicitly either way, since it turns it into a status for Windows.

Cost of reversal: a `TryGet` style overload can be added beside it if a hot path ever needs one.

Built in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 28. A path from outside never leaves the base

`WebDavPath` refuses `.` and `..` segments, and `FromHref` refuses an href that does not resolve below the base URI.

The `Uri` class resolves dot segments on its own, so `..` applied often enough climbs out of the account and into somebody else's files. Paths reach the provider from the file system, which means from whatever a program running on the machine typed. The other direction matters just as much: an href outside the base would be turned into a path the caller believes it owns.

Cost of reversal: two checks in one file, but everything above would have to be audited before removing them.

Built in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 29. What the seam hands out owns the response

`OpenReadAsync` returns a `DavContentStream`, not the raw body. Disposing it disposes the `DavContent`, and with it the response.

The body of a response that is still open belongs to that response. Handing out the naked stream would leave the caller no way to release the connection, and it would come back as sockets piling up under load, far from the code that caused it. The stream also ends where the requested range would have ended, which is what makes decision [26](#26-openreadasync-promises-more-than-http-guarantees) true in both the 206 and the 200 case.

Cost of reversal: none; the class is internal.

Built in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 30. A status is read in the light of the verb

There is no single table from status code to `ProviderError`. The general mapping is one method, and two cases are decided at the call site: 405 on MKCOL means the path is taken, and 412 on MOVE or COPY means the destination is taken, while 412 on PUT means a lost update.

A shared table would have to pick one meaning for each of them and would be wrong for the other verb. Which one it is, is known where the request is made and nowhere else.

Cost of reversal: the exceptions are two `catch` blocks; folding them into the table would silently change what callers are told.

Built in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 31. A rule that does not fit is switched off by name, with the reason next to it

Every analyzer and style rule runs and fails the build. Where one does not fit, it is disabled by its number in `.editorconfig`, scoped as narrowly as the file allows, or suppressed at the single site with a written `Justification`. Never with a bare `#pragma`.

A gate that is on everywhere is worth having only if the exceptions are readable. `latest-recommended` was somebody else's judgement about which rules matter here, made without seeing this code; `latest-all` plus named exceptions puts that judgement back where it belongs and leaves a record of it. The first run produced three real findings and one rule, CA2000, that cannot follow the transfer of ownership to `HttpClient` in a test.

Cost of reversal: none for the level itself. Each exception carries its own reason, so removing one is a decision about that rule and nothing else.

Built in [#8](https://github.com/ernolf/WinDAV/pull/8).

## 32. The protocol lives in `WinDav.Dav`, the vendor in the provider

`DavStorageProvider` in `WinDav.Dav` implements `IStorageProvider` in full over RFC 4918. `WebDavProvider` and `NextcloudProvider` are sealed descendants; the one adds nothing, the other overrides exactly three hooks: which properties a PROPFIND asks for, what a described resource turns into, and how writing is done.

The two rejected routes cost more than they give. If Nextcloud inherited from `WebDavProvider`, `Providers.Nextcloud` would have to reference `Providers.WebDav` — the standard provider would become a dependency of the vendor provider, and providers are siblings. A separate project for the base class alone would be a ninth assembly for one file. At runtime all three are identical: same inheritance, same dispatch. The choice is about dependencies, not about speed.

What `WebDavProvider` does is therefore legible as the standard, and anything a vendor provider does beyond it is legible as that vendor's own addition.

Cost of reversal: low, as long as the hooks stay `protected virtual`. Adding a fourth hook is one line; removing one means auditing every descendant.

Built in [#9](https://github.com/ernolf/WinDAV/pull/9).

## 33. Extra headers are a parameter of the client, not knowledge in it

`DavClient.PutAsync`, `MkColAsync` and `MoveAsync` take an optional list of headers and set them unexamined. No vendor name appears in the client.

The counter-design would be to let the provider build its own requests. Then the reading of status codes would exist a second time — which code is acceptable for which verb sits in `DavClient` in four lists, and the copy would eventually have drifted from the original. A request that carries headers it was given is also not vendor knowledge; which headers those are is known to the provider alone.

Cost of reversal: low. The parameter is optional and, because of `CA1068`, sits before the `CancellationToken`, which silently shifts positional arguments after it — the affected call sites have passed the token by name ever since.

Built in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 34. Chunked upload is used only where it is safe

`NextcloudProvider.WriteAsync` falls back to `base.WriteAsync` in three cases: a stream of unknown length, a file that fits into a single chunk, and a set `ifMatch`.

The first two are arithmetic. The third is a question of correctness: the chunked sequence has no place for a precondition, and dropping it silently would turn a guarded write into a lost update. Better a PUT that carries the condition than a fast upload that loses it.

A chunked upload therefore returns no ETag either: the response that could carry one belongs to the closing MOVE, and the server owes none there.

Cost of reversal: none; the three conditions sit on one line.

Built in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 35. A chunk is read into a borrowed buffer

Every chunk goes out as a `MemoryStream` over a buffer from `ArrayPool<byte>.Shared`. An upload therefore holds one chunk in memory.

It would not work without the copy: `StreamPayload.TryComputeLength` reports a length only for seekable streams, and a PUT without `Content-Length` is not one. A window onto the source stream that claims `CanSeek` without being able to honour it breaks on the first retry by `HttpClient`.

From that follows an upper bound of 100 MB per chunk, which the documentation does not know — it allows five gigabytes. The bound is the measure of what an upload costs at most, and at the permitted 10000 chunks it covers close to a terabyte of file. Above that the write is refused, not guessed at.

Cost of reversal: the bound is a constant. Getting rid of the buffer itself would mean building a stream that can report a length without being seekable — a change to `StreamPayload`, not to the provider.

Built in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 36. The product name lives in the build, not in the source

`ProductName` and `ProductSlug` sit in `Directory.Build.props` and are stamped into every assembly as `AssemblyMetadata`. `ProductInfo` reads them back at runtime and derives everything else from them: the configuration directory, the name of the environment variable, later the service and the pipe. No C# source spells the product out.

Namespaces are the deliberate exception. Deriving them would mean assembling them at runtime, and a rename would then be a change to every file instead of to one.

If the metadata is missing, `ProductInfo` throws `InvalidOperationException` rather than falling back to a default. A silent fallback to "WinDav" would be exactly the case this decision exists to prevent: a second place where the name is written.

Cost of reversal: none. It is two lines in `Directory.Build.props` and one class nobody else touches.

Built in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 37. The configuration file has no room for a secret

`AccountConfiguration` carries `SecretRef`, the name under which the credentials are kept. The credentials themselves do not appear in that file, and there is no field they could go into.

The counter-design would be an encrypted field in the same file. That would make the file unshareable: it would be tied to the machine, and every question about the configuration would become a question of whether it may be shown. This way the answer is always yes.

A test walks the properties by reflection and fails as soon as one is named like a password field. The decision therefore lives in the test run and not only here.

Cost of reversal: high, and that is intended. Adding a field would mean changing the test that forbids it.

Built in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 38. A configuration nobody can act on is refused whole, with all the reasons at once

`ConfigurationValidator` collects every finding and throws a single `InvalidDataException` holding all of them. There is no partial load: a file with one broken mount does not load the others.

Whoever edits a file by hand should not have to start the program once per typo. And a client that does half of what its configuration says is harder to understand than one that does nothing and says why.

One exception: a higher schema version is reported at once and on its own. Every field this build does not know would otherwise come out as an error alongside it, and each of those would be noise.

Validation runs before writing, not after. A refused save leaves the previous file untouched.

Cost of reversal: low for individual rules, high for the principle. Turning "all or nothing" into "as much as possible" affects every consumer of the configuration.

Built in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 39. The settings catalogue is written by hand and guarded by tests

`SettingCatalogue` describes every setting in whole sentences: what it is, what it does, what holds without it, what it accepts. It is not generated — the wording is the point, and no attribute reads like a sentence.

It stands in for something that does not exist: comments in the configuration file. Reading them would mean losing them on the next save, because a serialiser writes back what it finds in the model, and a comment is not there. Silent data loss is worse than a file without comments, as long as the explanation can be looked up elsewhere.

The price of a hand-written catalogue is that it can go stale. Two tests hold against that, one in each direction: no property without an entry, no entry without a property.

Cost of reversal: low. The catalogue is a list of objects; generating it from attributes would be a new class and the same tests.

Built in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 40. The seam between core and transport carries no HTTP

`IStorageProviderFactory.Connect` is given `ProviderSettings`: address, user, secret, remote path, identifier of the program. No `HttpClient`, no handler, no headers. A provider that speaks HTTP builds a client from that itself; one that speaks something else builds something else.

The counter-design would be to pass the finished `HttpClient` through the seam. It would be shorter and would be written into `WinDav.Abstractions` exactly once — and after that `using System.Net.Http` would stand there, and the rule that this project has no dependency would no longer be true. That rule is the only thing preventing the core from one day presupposing HTTP.

Cost of reversal: low in code, high in principle. `ProviderSettings` is a class with five properties; opening the seam again would be one line and not undoable.

Built in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 41. The connection is what gets closed

`IStorageProvider` does not become `IDisposable`. It is a set of operations, and none of them has a lifetime. What does have one is whatever is open underneath, and that is what `IStorageConnection` is for: a provider plus a `Dispose`.

`DavConnection` holds the `HttpClient` that `DavClient` expressly does not take ownership of, and releases it together with its handler. The chain of ownership therefore ends in one place, and a closed mount leaves no connections open.

`CA2000` cannot follow either handover — handler to client, client to connection. The suppression sits on the method with its reason. The one path where nobody really takes ownership is a throwing `CreateProvider`; there a `catch` releases the client and rethrows, and a test checks that nothing stays open afterwards.

Cost of reversal: medium. Making the provider itself closable would tie every caller to a lifetime it does not know today.

Built in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 42. Three settings in the transport, and none of them is taste

**No timeout on the `HttpClient`.** It covers reading the response body as well, so it would cut off a large download for taking long. Bounding happens through the caller's token; for connecting alone, `ConnectTimeout` is 30 seconds.

**No redirects.** MOVE and COPY carry their destination in a header that nobody rewrites on the way. Followed silently, the request would write to the old server while the response came from the new one. A move is reported once and the address changed once.

**Basic immediately, not on challenge.** Challenge-response costs a 401 per request, and a server that answers unauthenticated requests with 404 never learns who is asking.

Cost of reversal: low, all three are one property each. The reasons stand beside them as comments so that the reversal does not happen by accident.

Built in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 43. `Connect` sends nothing

Building a connection does not reach the server. An unreachable server, a wrong password, a path that does not exist — all of that shows on the first operation.

The counter-design, knocking once while building, would give two failure points for the same failure and a call that can no longer be made without a network. What `Connect` checks is exclusively what it can know from the settings themselves: a Nextcloud account without a user id has no path, so it is refused before anything is built.

Cost of reversal: low for an additional call that knocks; high if `Connect` did it itself, because then every test needs a network.

Built in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 44. What crosses the seam is translated

`RemoteEntry` gains three fields for what is more than RFC 4918: `Created`, `Id`, `Permissions`. All three are named and described so that no vendor appears in them, and all three may be `null`.

The counter-design would have been a dictionary of raw values, `Extras["oc:permissions"]`. It would take any future property without a change — and would thereby move the translating to the consumer. `WinDav.Fs` would have to spell `oc:` in order to read permissions, and would be tied to Nextcloud without ever referencing it.

The price is that every new property meant to cross the seam needs a field and a translation. That is intended: it forces the question of what the property means for a store in general, and whoever cannot answer it has not earned a field.

Cost of reversal: low. Putting a dictionary beside it stays possible at any time; the raw values are reachable through `DavResource.Properties` anyway.

Built in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 45. Permissions are what may be done, and `null` is not `None`

`EntryPermissions` is a `[Flags]` enum over eight things one can do. What an entry *is* — shared, mounted from elsewhere — is not in it. Nextcloud sends both in the same letter sequence, `S` and `M` next to `G` and `W`; here they separate, because a consumer needs one for access decisions and the other for display.

`null` means "not asked or not answered", `None` means "no to everything". A file system that turns silence into a prohibition locks out files on servers that simply do not report permissions — plain WebDAV reports none.

Unknown letters are dropped rather than thrown on. The list belongs to the server, a later version may extend it, and a listing must not fail over it.

Cost of reversal: medium. Appending further values is cheap; making `null` and `None` one case would be a silent change of behaviour everywhere permissions are read.

Built in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 46. Two narrow hooks instead of a copied object construction

`DavStorageProvider` gains `ReadId` and `ReadPermissions`, both `protected virtual`, both `null` by default. `ToEntry` stays as it was and calls them.

Without the two, a vendor would have to override `ToEntry` and rebuild the whole entry: `RemoteEntry` has `init` properties and is not a `record`, so there is no `with`. Every future field at the seam would then have to be carried in two places, and the second one gets forgotten.

`DAV:creationdate` is expressly not a hook. It is in RFC 4918 section 15.1, so it is read in `WinDav.Dav` and holds for every WebDAV store.

Cost of reversal: low. The hooks are two methods with a default behaviour; removing them again costs what overriding `ToEntry` would have cost anyway.

Built in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 47. What is asked for is what has a consumer

The PROPFIND for Nextcloud names eight properties. `oc:size`, `oc:checksums`, `oc:favorite`, `oc:share-types`, `oc:tags`, `nc:has-preview`, `nc:mount-type`, `nc:is-encrypted` and the `nc:lock` family are not among them.

Every requested property costs work on the server on every PROPFIND, and on a folder `oc:size` costs the most. Without a consumer that is pure expenditure. Nothing is lost: what a server sends is in `DavResource.Properties`, and what it sends only on request is one line in the list away.

For the same reason `nc:creation_time` is not requested — the manual says it is the same value as `DAV:creationdate`.

Cost of reversal: none. One line per property.

Built in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 48. OCS version 2, and the envelope is read before the payload

Everything speaks `ocs/v2.php`. Version 1 answers 200 whatever happened and puts the result into the envelope alone; version 2 states it as an HTTP status and repeats it inside. Both are checked anyway: the second look costs one comparison and covers the server that answers 200 with an error in the envelope.

The envelope itself is not generic. `OcsPayload.Data` is a `JsonElement`, and binding happens only once the status has been read and there is an object there. The reason: a failed call carries `"data":[]` where the object would otherwise be. Binding a model against that throws a JSON error before anyone has seen what the server actually said — and the caller would get an exception that has nothing to do with their problem.

Cost of reversal: low. A generic envelope would be one file; the two lines that turn the `JsonElement` into a model would disappear with it.

Built in [#14](https://github.com/ernolf/WinDAV/pull/14).

## 49. The user id is asked for, not inferred from the login

`ocs/v2.php/cloud/user` is asked, even though the login flow already delivers a `loginName`. That name is what the user typed, and an instance may accept an email address for it. `remote.php/dav/files/<id>/` holds the user id, and the only way to learn it is to ask.

That is the reason OCS comes before `WinDav.Fs` at all: without the user id there is no path under which a mounted drive would find its files.

Cost of reversal: high. Dropping it would mean using login names as part of the path, and that goes wrong on every instance that allows email login.

Superseded in its reasoning by [54](#54-an-account-is-a-login-name-with-its-password) and again by [71](#71-four-names-for-an-account-uuid-id-userid-loginid); the call stays, the reason changed.

Built in [#14](https://github.com/ernolf/WinDAV/pull/14).

The counterpart in NcDavTray is [`Get-NcUserId`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-NcUserId.ps1).

## 50. The browser is not opened in the vendor layer

`LoginFlowClient` hands out an address and opens nothing. How a browser is opened on this machine is a question about the machine; this assembly knows the protocol. `WinDav.Providers.Nextcloud` targets `net10.0` and is meant to stay there — the first `Process.Start` with `UseShellExecute` would be a Windows commitment in a layer that makes none.

`WinDav.Cli` is the place that opens the browser, just as it is the place where `ISecretStore` gets a Windows implementation.

Cost of reversal: low. It is one call in exactly one place; the seam stays where it is.

Built in [#14](https://github.com/ernolf/WinDAV/pull/14).

The counterpart in NcDavTray is [`Start-NcLoginFlow`](https://github.com/ernolf/NcDavTray/blob/main/modules/Start-NcLoginFlow.ps1).

## 51. A poll that has not been granted is the normal case, not an error

The server answers 404 for as long as the user has not granted access. `PollAsync` reads that as `null`, not as an exception: exceptions are for what was not foreseen, and here it is the majority of all answers.

An expired token reads the same way, which is why the waiting has an end. `WaitAsync` stops after twenty minutes, because that is how long the server keeps a token, and asks once a second, as the manual describes. Both are arguments with a default, so that a caller who knows better does not have to work against the class.

The deadline is checked after the poll and not before: the last question is the one worth asking, and a login granted in the final second is a login.

Cost of reversal: medium. Turning `null` into an exception would affect every loop that polls — there are two, and one of them is inside the class itself.

Built in [#14](https://github.com/ernolf/WinDAV/pull/14).

The counterpart in NcDavTray is [`Invoke-NcLoginFlowPoll`](https://github.com/ernolf/NcDavTray/blob/main/modules/Invoke-NcLoginFlowPoll.ps1).

## 52. The app password is deleted, but not insisted upon

`DeleteAppPasswordAsync` deletes the password the request was sent with. It is what a removed account owes the server: the password stops being valid on the server and not only in this program.

If it fails, the exception says what happened, and the caller removes the account anyway. The manual says the same. The user can revoke a leftover app password in the web interface; an account that cannot be removed because a server happens to be unwilling is the worse state.

Cost of reversal: none. Whoever wants to insist simply does not catch the exception.

Built in [#14](https://github.com/ernolf/WinDAV/pull/14).

The counterpart in NcDavTray is [`Revoke-NcAppPassword`](https://github.com/ernolf/NcDavTray/blob/main/modules/Revoke-NcAppPassword.ps1).

## 53. The browser is chosen, and the address can be copied

The interface that starts a login does not open the default browser without a word. It shows a list of the browsers installed on the machine with the default preselected, and it offers the address for copying. Both are required, not decoration.

The reason is the login itself. Someone already signed in to the right account in another browser grants access there in one click, while the default browser sends them through the whole login including a second factor. Someone who wants to sign in as somebody else needs a private window, and the only way there is the copied address. A second machine or a phone is the same case.

What that means for the layers is in [50](#50-the-browser-is-not-opened-in-the-vendor-layer): `LoginFlowClient` supplies the address and waits, nothing more. The choice belongs to `WinDav.Cli` and to the later interface. The command line satisfies it by printing the address and opening the default browser; the interface satisfies it with the dialog NcDavTray already has — a list, "Open the login page", "Copy URL", "Cancel", and the window closes by itself once the server has confirmed the login.

Cost of reversal: none for the layers below, because nothing changes there. For the user it is the difference between a login they can steer and one that steers them.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

The counterparts in NcDavTray are [`Get-InstalledBrowsers`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-InstalledBrowsers.ps1) and [`Open-UrlInBrowser`](https://github.com/ernolf/NcDavTray/blob/main/modules/Open-UrlInBrowser.ps1).

## 54. An account is a login name with its password

The login flow hands out a name and a password. That one name goes to both places: into the DAV path and into the authentication. It has to, because Nextcloud stores the login name of the granting session in the app password's record and rejects the token under any other spelling — the server says `App token login name does not match` and names `tokenLoginName` and `sessionLoginName` side by side. Both spellings reach the same files; the path accepts the email address just as it accepts the user id.

NcDavTray does more than that: it recognises the same account under two spellings and switches both together. That is not carried over. The reason for that logic does not lie in the login but in the Microsoft mini-redirector, which keeps one session per server identity. The trick with `@ssl` and `@ssl@443` raises that to two, and `id@server` and `email@server` count there as two different identities — so two spellings of one account use up both slots. It is written down in <https://github.com/ernolf/NcDavTray/wiki/Server-identities>, and it is one of the reasons WinDAV exists at all. WinDAV mounts through WinFsp and does not know that limit, so there is nothing to save.

The user id from OCS keeps a purpose all the same: it says which account a login belongs to. A later maintenance step can use it to offer merging two entries that are the same account underneath. It is not needed for mounting.

This supersedes the reasoning in [49](#49-the-user-id-is-asked-for-not-inferred-from-the-login): the path is not built from the user id. The decision to ask for the user id stands — with this reason instead of that one.

Cost of reversal: low. A later unification builds on what is written here and takes nothing back.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

The counterparts in NcDavTray are [`Confirm-LoginNameSwitch`](https://github.com/ernolf/NcDavTray/blob/main/modules/Confirm-LoginNameSwitch.ps1) and [`Switch-AccountLoginName`](https://github.com/ernolf/NcDavTray/blob/main/modules/Switch-AccountLoginName.ps1).

## 55. Hrefs are decoded and compared segment by segment

`DavPath.FromHref` no longer compares the base and the server-written href as strings, but segment by segment and in decoded form.

The occasion was an account signed in with an email address. This program writes the segment escaped, `ernolf.gradenwitz%40gmail.com`; the server writes `ernolf.gradenwitz@gmail.com` in the multistatus. Both name the same collection, and comparing the written forms took them for two different ones. The answer was correct, the request too, and still every listing ended in `Protocol`.

The segment-wise comparison fixes a second fault along the way: a `StartsWith` over the whole path takes `/files/ernolfine` for something below `/files/ernolf` and returns `ine` as the name. A segment ends where it ends.

Cost of reversal: none. It is one place, and it is the only one that touches escaping at all.

Built in [#15](https://github.com/ernolf/WinDAV/pull/15).

## 56. WinFsp is referenced as a NuGet binding; the driver is a minimum requirement

The managed binding comes as a `PackageReference` on `winfsp.net` at version `2.1.25156` and is therefore pinned in `packages.lock.json`. The alternative would have been a `Reference` with a `HintPath` to `winfsp-msil.dll` in the installation directory. It is rejected: it ties building to an installed driver, forces CI to install an MSI for it, and makes the version of the binding whatever happens to lie on the given machine.

Neither changes the fact that the driver has to come from the MSI. The binding loads `winfsp-x64.dll` through `LoadLibraryW` and, if that fails, through `InstallDir` from the registry. Building works without the MSI, mounting never does.

Which versions go together is in `CheckVersion()` in the static constructor of `Api`: it throws when `Info.FileMajorPart != VersionMajor || Info.FileMinorPart > VersionMinor`. `Info` is the binding, `Version` the driver. The major number has to match, and the minor number of the binding must not exceed that of the driver. So a 2.1 binding runs on 2.1 and on 2.2, a 2.2 binding does not run on 2.1 — it throws `TypeLoadException` on first access, before anything is mounted.

From that follows the shape of the system requirement: WinDAV requires WinFsp **from** a version onwards, not a particular one. The binding is the minimum, and it is chosen as low as suffices.

The development machine nevertheless runs driver 2.2B4. 2.1 carries four published security issues, among them CVE-2026-3006, for which the author himself calls for updating. 2.2 also fixes deadlocks that sit in our core path: cached writes under memory pressure (#677) and killing a file system (#680, #682), which for a network drive is the normal case as soon as the server goes away. The improved shell support of the network provider for file systems without a launcher concerns exactly our mode of operation.

Which MSI the installer ships later is decided at release time, depending on whether 2.2 has moved past beta by then. Before the release it has to be shown once, in a virtual machine, that the stated minimum version really carries.

Cost of reversal: low. Raising the binding is one line in the `.csproj` and a `dotnet restore` so that the lock file follows. The price is not in the build but in the consequence: with the binding the minimum requirement rises for every user, and the installer then has to ship the matching MSI.

Built in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 57. A mount is a network drive but can appear as a local disk

`FileSystemHost.Prefix` decides what Windows files a mount as. Set, the drive appears under "Network locations" and counts as a network drive; empty, it appears under "Devices and drives" and counts as a local disk. Both were seen in the spike ([13](#13-winfsp-as-the-file-system-host)), both cost one line.

The default is the network drive, because it is the truth about the thing: the data sits on a server, and programs that lock or buffer differently over a network should be able to do so. On top of that comes the UNC path `\server\share`, reachable without a drive letter.

The local disk stays available as a switch. That is not a workaround but a capability: the Microsoft WebClient cannot do it, because it only knows network drives. Whoever has an application that balks at network paths switches over and gets a disk.

Cost of reversal: one property on the host. It is set at mount time and not touched afterwards.

Built in [#16](https://github.com/ernolf/WinDAV/pull/16) and [#17](https://github.com/ernolf/WinDAV/pull/17).

## 58. The name and the icon of a mount belong to the user

Every mount carries a name that is prefilled and overwritable. It is prefilled as in NcDavTray: `loginname@server` for the root of a server, otherwise the name of the folder. The user can change it while creating the mount and edit it later.

The icon is a choice of three, for each mount separately:

- **The standard icon for network drives.** It comes about by writing nothing: no `DefaultIcon`, and an existing one is removed. Whoever wants nothing special should have nothing in their registry either.
- **The favicon of the server.** With it one sees in Explorer which instance a drive belongs to without reading the name. This is the default, because it comes about without any action: it is fetched when the mount is created, the way [`Get-FavIconFilePath.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-FavIconFilePath.ps1) does it in NcDavTray.
- **An icon of choice.** It comes from a collection WinDAV ships and that is yet to be assembled; the choice is a list with a preview. Whoever has their own `.ico` picks that from the file system instead. It is copied to where the favicons live, so that the value in the registry points at a path that belongs to the mount and not at a folder the file happened to come from and that may be empty tomorrow.

For all three, where it is written stays the same, in which form (`"<path>.ico, 0"`), and that it is re-applied periodically. The choice only decides which path is written there — or whether anything is written at all.

Open, and to be decided when the collection is assembled: what is in it and under which licence. A collection whose provenance cannot be shown does not go into the repository; that is the same rule as for every other file in it.

The way there is fully developed in NcDavTray and is taken from there rather than researched again; the only new part is that there is something to choose for the icon. It happens entirely in the registry, in two different places:

- **The name** under `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2\<key>` in the value `_LabelFromReg` (REG_SZ). The key name is formed the way Explorer forms it: no drive letter, `##` in front, the path parts joined with `#`, so `##server#path`. NcDavTray writes the canonical form without `DavWWWRoot` and, when reading, additionally checks the form with `DavWWWRoot` and a sibling form with a trailing `#`, because some Windows builds create them. If the key is missing, it is created.
- **The icon** under `HKCU\Software\Classes\Applications\Explorer.exe\Drives\<X>\DefaultIcon` in the default value, as `"<path>.ico, 0"`. That hangs off the drive letter, not off the mounting technique, and should therefore transfer unchanged.

Neither is written once; both are **watched and re-applied**: NcDavTray checks periodically whether the name and the icon still stand and writes them again if not. This idempotence is part of the procedure, not an addition. The templates are [`Set-MP2LabelExactExact.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Set-MP2LabelExactExact.ps1), [`Set-DriveIconHKCU.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Set-DriveIconHKCU.ps1), [`Get-MP2KeyNames.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-MP2KeyNames.ps1), [`Test-MP2LabelApplied.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Test-MP2LabelApplied.ps1), [`Test-DriveIconApplied.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Test-DriveIconApplied.ps1) and [`Ensure-BrandingTick.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Ensure-BrandingTick.ps1) in NcDavTray.

Measured against the spike ([13](#13-winfsp-as-the-file-system-host)) and confirmed. For a WinFsp mount with the prefix `\windav-spike\empty`, Explorer creates the key `##windav-spike#empty` by itself, which is exactly the form NcDavTray builds for mini-redirector mounts. It fills it with `_LabelFromDesktopINI`; a `_LabelFromReg` written beside it wins. `empty (\windav-spike) (X:)` became `Nextcloud <server> (X:)`, and `DefaultIcon` under `Drives\X` replaced the drive icon with the server favicon. Each value removed on its own, and each display fell back to its initial state. The mechanics from NcDavTray therefore transfer unchanged, and the prefix alone already yields a usable name without any action.

Also measured: Explorer caches the two views separately. The name took effect first in the list, the icon first in the navigation tree, and on removal the other way round. That is not a fault in the procedure but exactly the reason for the periodic re-applying described above.

Cost of reversal: none for the file system. Name and icon are entries beside the mount and change nothing about what is mounted.

Built in [#20](https://github.com/ernolf/WinDAV/pull/20).

## 59. The remote path is set once, and on the provider

There are two places where a path can fix the root of a mount: `ProviderSettings.RemotePath` roots the provider, `MountSettings.RemotePath` roots the file system that uses it. Both together apply the same path twice, and the mount points at `/Documents/Documents`. That is not a fault a test finds as long as only one of the two is filled — it is one that appears on first assembly.

The provider is therefore the one that is set. It is the place where the restriction is also worth something: what lies above the root is unreachable for it, no matter who uses it. The file system stays at `/` and passes through. The file system's root nevertheless stays what it is, because a second consumer may well root differently from the command.

Cost of reversal: one line in `MountCommand`. Both routes lead to the same drive; the choice only decides which layer knows the boundary.

Built in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 60. A password is asked for, never passed in

`mount` has no option for the password. Whoever needs one is asked for it, and the input does not appear on screen. The reason is not caution but the observability of a command line: it goes into the shell's history file and into the process list, from which any program with the user's rights can read it.

Redirected input is read all the same, so that `windav mount … < file` works in a script. That is where automation is possible today; the real means for it will be the account store, once it exists, and then the question disappears too.

Cost of reversal: low, but reversal is not foreseen. An option could be added without breaking anything — it would only be an invitation to write the password where it does not belong.

Built in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 61. A mount lives as long as the command that holds it

`windav mount` mounts and stays up until Ctrl+C arrives. A mount belongs to the process holding it; when the process ends, the drive is gone. A command that mounts and then exits would have to leave a second process behind, and that would mean having built a service without having written one.

The service comes later and is something else: it starts without a signed-in user, survives logging off, and is managed rather than operated. This command is what a person watches the thing work with, and on mounting it shows where the drive is, under which network name it is additionally reachable, and which WinFsp version it works with.

Before mounting there is exactly one request to the server. It costs one round trip and saves the case where a wrong password or a non-existent path only shows up afterwards — as an error message in every window that touches the drive, instead of one sentence at the point where it is still of use.

Cost of reversal: none. The service will use the same building blocks and only live differently.

Built in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 62. A failure is a sentence and a number

The exit is `0` when what was asked for was done, `2` when the command line was wrong and nothing was attempted, and `1` when the attempt did not succeed. The split is the one a script needs: `2` means "not like that", `1` means "like that, but it did not work".

Only what is named is caught — misuse, unknown provider, incomplete settings, a failure of the provider, a refusal by Windows, a missing driver, cancellation. Everything else falls through and is reported as what it is: a fault in the program, with the stack that shows it. A blanket `catch` would turn that into one line that helps nobody.

The missing driver gets a message of its own, because it is the most likely failure on a fresh machine and because it does not appear as what it is: the binding throws `TypeInitializationException` with a `DllNotFoundException` or `TypeLoadException` inside, and none of those messages says that an MSI is missing.

Cost of reversal: none. The numbers sit in one place in `Program`.

Built in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 63. A date on the epoch counts as not stated

`DAV:creationdate` is a required property: a server that has no creation time must still name one, and what it names is the Unix epoch. Nextcloud does that for virtually every file. Read literally that is a valid date, and Explorer displays it as one: **1 January 1970, 01:00:00**, on every file in the mount.

It is therefore read as absence. `DavResource.CreationDate` is `null` as soon as the point in time read is `DateTimeOffset.UnixEpoch`, and then the fallback `WinDav.Fs` has had from the start applies: no creation time, so the modification time. The comparison is of the instant, not the string — `1970-01-01T01:00:00+01:00` is the same moment and is treated the same way.

The alternative would have been to do this in the file system instead of in the protocol layer. Against that: it is not a peculiarity of the mount but one of the protocol; every consumer of `DavResource` would otherwise get the same wrong date and would have to write the same rule down again.

Cost of reversal: one line. What is lost is a file really created on 1 January 1970 — the case that does not exist, against the one that just occurred.

Built in [#18](https://github.com/ernolf/WinDAV/pull/18).

## 64. Free is what the server says; total is free plus used

Windows wants two numbers for a drive, and an account without a quota has only one of them: what it holds is a size, what is free in it is not. RFC 4331 foresaw nothing for that case — there, `quota-available-bytes` and `quota-used-bytes` are a number of bytes, and a number is never negative. Nextcloud answers `-1`, `-2` or `-3` all the same (not computed, unknown, no quota). All three are read as absence, the way the epoch is for `DAV:creationdate` (decision [63](#63-a-date-on-the-epoch-counts-as-not-stated)).

The arithmetic then follows one rule: **free** is what the server says, otherwise `Headroom`; **total** is free plus used, where a missing used enters the sum as zero — not as an estimate, but because a sum without an addend is the sum itself.

`Headroom` is the old constant `Capacity` under a new name and in a new role. It was the whole drive; it is now the space above what is used. That is the entire difference between "an account with 200 GB and no quota is one fifth full" and "it has 200 GB and room".

Rejected: extrapolating the total from what is used when the free figure is missing. That would be a limit the server never named. Rejected likewise: passing an arithmetic failure through as an error — `GetVolumeInfo` catches the failure and shows the headroom view, because a drive that answers a question about its own size with an error looks broken.

Cost of reversal: low. The rule is three lines in `GetVolumeInfo`; reading the two properties is untouched by it and stays correct even if the display is decided differently.

Built in [#19](https://github.com/ernolf/WinDAV/pull/19).

## 65. Name and icon are written, re-applied and taken away again

Decision [58](#58-the-name-and-the-icon-of-a-mount-belong-to-the-user) fixes what Explorer should show; here is how. The procedure is the one from NcDavTray, deliberately narrowed in three places.

**Where it lives.** In `WinDav.Fs`, without a new project. It is not a file system, but it is part of what a mount presents to the outside, and it lives and dies with it. A project of its own would bring a lock file, an entry in the solution and one more step in the workflow, all for two classes.

**Everything that describes the mount is taken away.** The MountPoints2 key stands for this one mount and for nothing else. Once the mount is gone, everything in it describes a drive that does not exist — including the `_LabelFromDesktopINI` Explorer writes there itself. It is therefore removed entirely, the way NcDavTray has always handled it; Explorer creates it again by itself for the next mount.

`Drives\<X>` is the other case: the key hangs off the drive letter, and that outlives the mount. What another program has hung on it is not ours. What goes there is the `DefaultIcon` subkey, and the letter itself only if nothing is left in it afterwards — which means it was ours alone. An empty key nobody reads any more is litter, and litter is not left lying.

**One key name, not three.** In NcDavTray the mount hangs off the Windows redirector, which is why it additionally checks the form with `DavWWWRoot` and a sibling form with a trailing `#`. With WinFsp, Explorer forms the name from the UNC prefix we set ourselves; the spike ([13](#13-winfsp-as-the-file-system-host)) measured exactly `##windav-spike#empty` and nothing else. We also always write ourselves and only read back what we wrote — searching over several forms has no subject here. Should a second form ever appear, it is three lines.

**Read first, then write.** `Ensure` checks before it writes, and tells the shell something only when something was actually written. The writing itself would be cheap; a `SHChangeNotify` every five seconds would not.

**Failures stay inside the procedure.** A registry that cannot be written is a drive under the name Windows gave it — that is, a drive that works. `UnauthorizedAccessException`, `SecurityException` and `IOException` are caught and the next tick tries again. Everything else travels on.

**The test key.** The constructor takes a prefix under `HKCU` beneath which both paths are placed. Without it every test run writes into the shell of whoever started it. Under a key of its own the notification to the shell is also omitted, because there is nothing there for it to read.

**The icon is not copied yet.** Decision [58](#58-the-name-and-the-icon-of-a-mount-belong-to-the-user) wants the chosen `.ico` copied to where the favicons live. As long as there is neither a favicon fetch nor a collection, that place does not exist; `--icon` takes the path as it stands, made absolute. The copying belongs in the slice that brings the choice — that is also where it first becomes necessary, because the file then comes from an arbitrary folder.

Cost of reversal: none for the mount. Name and icon are entries beside it; if the whole thing goes, the drive is called what Windows calls it again.

Built in [#20](https://github.com/ernolf/WinDAV/pull/20).

The counterparts in NcDavTray are [`Apply-WebDavBranding`](https://github.com/ernolf/NcDavTray/blob/main/modules/Apply-WebDavBranding.ps1) and [`Remove-DriveIconHKCU`](https://github.com/ernolf/NcDavTray/blob/main/modules/Remove-DriveIconHKCU.ps1).

## 66. A store that feels like a sync client without being one

[Scope](https://github.com/ernolf/WinDAV/wiki/Scope#5-what-windav-is-not) says "no sync client", and that stands. What was missing beside it is the promise that makes a mounted drive usable in the first place: that browsing does not wait and that a large file does not cross the wire twice. Neither is synchronising, both are caching — it only looked like synchronising because the Windows WebClient does it so badly that one takes it for impossible.

**The line that separates it from a sync client: nothing survives a restart.** No store, no copy, no state. So there is nothing that can diverge, and therefore nothing to reconcile: no conflict folder, no second truth, no question of "which version counts". What lies on the disk is a by-product of the running mount and is cleared away with it — decision [61](#61-a-mount-lives-as-long-as-the-command-that-holds-it) holds for what it caches as well.

**Three parts, and they are not the same thing.**

**The metadata store** is what makes a drive fast. On mounting, a walk starts in the background, `PROPFIND` with `Depth: 1`, breadth-first, gathering what is there at all. After that `notify_push` keeps it current. A folder already walked is answered from the store without asking the server. Fetching a whole account in one go would be simpler and does not work: most servers refuse `Depth: infinity`. How far the walk runs ahead and what it costs on a large account is to be measured before it is promised.

**The content cache** is what makes a large file bearable. What has been read once stays there as long as the mount lives. The occasion is observed, not invented: the WebClient throws its copy away so early that a video paused and resumed is fetched in full again. On small files nobody notices; at four gigabytes it is the difference between usable and unusable. The user should see nothing of it except that the second time it is there at once.

**Pinning** is the same thing, only brought forward: "keep available locally" on a folder or a file fetches it now instead of on first access and protects it from being given up again by the store. Through the CLI and later the interface in any case. Whether also through Explorer's context menu depends on what a shell extension costs on Windows 11 today; that is an open question and is not promised beforehand.

**Where it lives.** Under `%LOCALAPPDATA%`, not with the configuration. A roaming profile does not carry a file store across the network, and since none of it is meant to survive a restart, a leftover directory is the remains of a crash and is cleared away on the next start.

Rejected: the Cloud Files API, with which the OneDrive client gets its placeholders, its "always keep on this device" and its status column in Explorer. It gives exactly the surface described here, and it costs the core: it presupposes a real local folder whose content is managed by a synchronisation engine, not a mounted file system. That is the sync client WinDAV does not build. Both at once for the same tree is not possible.

Cost of reversal: low, as long as the line holds. A store that survives nothing can be left out without anyone missing data. Only the step beyond it would get expensive — something that survives a restart has to be reconciled at start, and from there on it is a sync client.

Not built yet. The directory prefetch is tracked in [#27](https://github.com/ernolf/WinDAV/issues/27), the invalidation in [#42](https://github.com/ernolf/WinDAV/issues/42), and the content cache with pinning in [#47](https://github.com/ernolf/WinDAV/issues/47).

## 67. One interface, and in the same product

Up to this point the interface was planned as NcDavTray 3, coming alongside. That turns around: it comes as part of WinDAV.

**The reason is what a user has to install.** Today it is two things, WinFsp and WinDAV, and that is already one more than one likes to explain. A third program that exists only to operate the second is not worth one. Whoever has installed WinDAV should have everything.

**It costs nothing in substance.** The experience from NcDavTray has long been in the project — drive letters, labelling, icon, the limit of two mounts per host, dealing with the shell. What is decided is only where the operating surface lives, not what it can do. Still no PowerShell code carries over from NcDavTray, see [Scope](https://github.com/ernolf/WinDAV/wiki/Scope#5-what-windav-is-not).

**Deselectable in the installer.** Whoever puts the CLI under their own scripts, on a server or in a session without a desktop, should be able to leave the interface part out. That is the point at which it shows whether the CLI really is the contract it is meant to be: what the interface can do, the CLI must be able to do too, or the deselection is a trap.

Open and expressly not decided here: whether the interface uses the core directly or talks to a running service over the named pipe from [#45](https://github.com/ernolf/WinDAV/issues/45). That hangs on the question "service or user agent" ([#44](https://github.com/ernolf/WinDAV/issues/44)), open since day one, and it is decided together with it, not before.

Cost of reversal: low and purely external. Both are separate executables over the same core; whether they come from one installer or two changes not a line in them.

Not built yet, tracked in [#48](https://github.com/ernolf/WinDAV/issues/48).

## 68. Two secret stores behind one seam, DPAPI first

`ISecretStore` has stood there without an implementation since the first draft. It arrives now, and twice over: a file store over DPAPI, and later the Windows credential manager. Both behind the same seam, both interchangeable, DPAPI first.

**The reason currently written on `ISecretStore` is wrong and is corrected along with this.** It says the credential manager needs a Windows target framework this project does not have. That is not true: `CredWriteW` and `CredReadW` are ordinary calls into `advapi32.dll` and reachable through P/Invoke from `net10.0`, without `net10.0-windows` and without the Windows SDK package. The seam stays right, the reason was not.

**The real reason for the order is testability.** The DPAPI store is a directory with one file per secret. It takes its path in the constructor, so in a test it runs against a throwaway directory without leaving anything in the developer's profile and without an aborted test run leaving remains in a system-wide store. The credential manager cannot do that: it is a process-wide visible service with a flat namespace, and a test against it writes into exactly the store the signed-in user's real secrets live in. That is worth the second step, not the first.

**The secret lives apart from the configuration, under `%LOCALAPPDATA%`.** So `%LOCALAPPDATA%\windav\secrets\<ref>.bin`, while `config.json` stays under `%APPDATA%\windav\`. The reason is the domain case: DPAPI encrypts against a master key that lives in `%APPDATA%\Microsoft\Protect\<SID>` and roams only with a roaming profile. A DPAPI blob that roams beside the configuration and cannot be opened on the target machine is a file that looks as if it were there. Whoever really needs roaming secrets gets them through the credential manager with `CRED_PERSIST_ENTERPRISE`, and that is exactly the case the second store exists for. The folder under `%LOCALAPPDATA%` is needed anyway, because the content cache from [66](#66-a-store-that-feels-like-a-sync-client-without-being-one) belongs there; so no second root appears that would not exist regardless.

**What follows from it is said out loud rather than concealed.** On a second machine with a roaming profile the account is there and the secret is not. Then `AccountConnector` says the sentence already written for it: the account refers to a credential that is not in the store. That is an instruction — sign the account in again or switch to the other store — and not a malfunction one has to guess at.

**The reference is the account's identifier, and the store checks it.** `SecretRef` does not become a second namespace with rules of its own, or there would be two names for the same thing. Because the reference becomes a file name, the DPAPI store accepts only references that can be one: letters, digits, dot, hyphen, underscore and the at sign, because the derived identifier is `user@server`. Everything else it refuses instead of substituting; a reference silently rewritten does not find its secret again next time.

Rejected: putting the secret beside the configuration (see above, the domain case makes it a dummy). Rejected likewise a master password of our own with a home-built derivation — that is cryptography this project does not want to write, and DPAPI is precisely the service that already has it.

Cost of reversal: low. The seam is the point: changing the store is one line when building the program and a migration of the existing secrets, which an account can also accomplish by signing in once more.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

## 69. What a login issued is handed back when it is removed

`account remove` deletes the app password on the server too, not only in the local store. The call is `DELETE ocs/v2.php/core/apppassword`, authenticated with exactly that password; `OcsClient.DeleteAppPasswordAsync` has been in the tree since the OCS slice and was unused until here.

**The reason lies in the nature of the secret.** An app password issued through login flow v2 is created by this program, delivered exactly once, and usable nowhere else, because it cannot be made visible again. Left standing, the user accumulates entries under "Devices & sessions" that mean nothing any more and that they can only clear away by hand, one at a time. NcDavTray tidies up at this point, and this project's spike ([13](#13-winfsp-as-the-file-system-host)) did so as well, offering to tidy up on exit.

**Only what was issued here is handed back.** `IssuedHere` on the account is what says so. A password the user typed in themselves with `--user` belongs to them: they created it in the web interface, they may have entered it in a second program, and revoking it unasked would take away something this program did not make. The field's name deliberately avoids the words for credentials, because the test that searches the configuration for them is a protection and not a formality.

**Revocation happens before the configuration is written.** The request authenticates with the secret itself, so it has to still be there, and the login name under which the server accepts it is the one from [54](#54-an-account-is-a-login-name-with-its-password). Only then is the configuration saved, and last of all the local secret deleted.

**A server that refuses does not stop the removal.** One has to be able to get rid of an account even when the server is switched off, moved or unreachable, or an entry in the configuration could only be removed by editing the file. So: the removal goes through, and one line on the error channel names the server and the place in the web interface where the entry sits. That is an instruction, not a failure; the exit code stays 0.

**Beforehand it is checked whether anything else is signed in with the same password.** All remaining accounts of the same server are unlocked and their secret compared with this one; if the same one is found, nothing is revoked and the other account is named. Today that can only happen with typed passwords, since every login creates its own. NcDavTray can however duplicate an account, that is, turn one account into two folders on two drive letters; if that arrives here later, a password from the login flow is in double use as well. The check costs nothing and makes this step right in advance. The comparison stays within one server, because a revocation there is no business of an account elsewhere; two instances on the same host name count as one, which at worst leaves a password standing that could have gone.

**Only what was not issued here is asked about.** A login flow password nobody else uses is deleted without comment: it is mere tidying up of something this program created itself. For a typed password, on the other hand, there is a question with the default No, because the revocation would take away something belonging to the user. Where input comes from a file or a pipe, nobody is sitting there to answer: end of input counts as No, and the password stays. That is the same rule by which `Prompt` reads the password, and so it needs neither an option nor special handling.

Cost of reversal: low. It is one call in one place and one field in the configuration whose absence means `false`.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

The counterpart in NcDavTray is [`Revoke-NcAppPassword`](https://github.com/ernolf/NcDavTray/blob/main/modules/Revoke-NcAppPassword.ps1).

## 70. An account is a server and a user, and its secret sits under a key of its own

Two things were wrong in the bookkeeping, and both show as soon as one creates the same account twice.

**Looked up how NcDavTray does it.** In `src/csharp/NcDavTray.WinForms/Forms/SettingsForm.cs` every account gets `new AccountId(Guid.NewGuid().ToString("D"))` on creation, that is, an identifier with no relation to server or user, and beside it `AccountConfig` has a field `CredentialKey` under which the DPAPI-protected password is found. A second account with the same host name and the same user name is refused there (`message.account_duplicate`) before anything is created. The mounts hang under the account as `Mappings`; duplicating an account there means creating another mapping, not another account.

**The secret gets a key of its own.** Until now `secretRef` equalled the account's identifier, `user@server`. That made the file name in the secret store a text chosen by the user: it has to fit the character set from [68](#68-two-secret-stores-behind-one-seam-dpapi-first), it changes as soon as one wants to be able to rename an account, and two accounts with the same derived identifier reach for the same file. From now on `secretRef` is a `Guid.NewGuid().ToString("N")`, 32 hexadecimal places, opaque and without meaning. It is always a valid file name, it does not collide, and it survives every rename. Existing accounts keep their previous reference; nothing is migrated, because it is only ever looked up and never derived.

**The account's identifier stays a name.** Here NcDavTray is deliberately not copied. There the identifier is a GUID because nobody ever sees it: the interface shows a list and one clicks a row. Here it is the argument of `account remove` and the value of `mount.account`, so it is typed. A GUID in that place would not be more thorough, only unusable. What is separated is therefore not identifier from account, but identifier from secret.

**A second account for the same server and the same user is refused.** The comparison is on host name and login name, both without regard to case, as in NcDavTray. Two mounts of the same account are two mounts and not a second account. The check on the identifier stays alongside, because a mount names an account by name. One gap remains: whoever creates the same account once under the email address and once under the short form, giving an explicit `--id` both times, gets past. Closing that would mean recording the canonical identifier from OCS; that is one more field in the schema for a case only reached by someone who sets it up deliberately.

**The refusal happens after the handback.** With the login flow the user name is only known once the password has already been issued. A refusal at that point would leave behind exactly what [69](#69-what-a-login-issued-is-handed-back-when-it-is-removed) abolishes. So the password just received is revoked and the refusal follows.

Cost of reversal: low. The key is one line at creation, the refusal one check in one place.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

The counterparts in NcDavTray are [`Get-AccountKey`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-AccountKey.ps1) and [`Get-MountIdentity`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-MountIdentity.ps1).

## 71. Four names for an account: uuid, id, userId, loginId

An account had one name for two jobs and an identifier that was also meant to be its identity. Neither works out once a server allows two login spellings for the same person.

**The split.**

- `uuid` — the identity. Never invented and never changed. Everything that has to survive a rename points here.
- `id` — the display name, derived from `loginId@host`, freely choosable with `--id`, unique without regard to case. What gets typed on the command line. Not permanent.
- `userId` — the canonical identifier of the user, from OCS. It appears in the DAV path.
- `loginId` — the spelling under which the app password is accepted. It appears in the authentication.

**The path takes the canonical identifier, the login takes the login spelling.** `remote.php/dav/files/<userId>` always carries the short identifier, because that is what the folder structure on the server is called; if the identifier is itself an email address, that is what stands there. The login, in contrast, demands exactly the spelling under which the password was issued — shown on the user's server, `App token login name does not match` for any other. [54](#54-an-account-is-a-login-name-with-its-password) resolved this contradiction by using the login name for both; that was a stopgap and is hereby superseded. [49](#49-the-user-id-is-asked-for-not-inferred-from-the-login) likewise: the account is named after the login spelling and not after the canonical identifier, because it is precisely that difference which should be visible, the way the web front end shows it too.

**`uuid` rather than `guid` as the field name.** The same thing is meant. `Guid` as the name of a public member trips CA1720 — the string is in the list from `Microsoft.CodeAnalysis.NetAnalyzers`, looked up rather than guessed — and the build lets no warning through. `Uuid` is not in that list. The value is a `System.Guid` in its usual spelling.

**Mounts point at the `uuid`.** A mount has to survive a rename and a merge without anyone touching it; that is the reason the identity exists at all. On the command line the name is still what is given, and it is resolved at creation time.

**Two doors to one account.** Recognition is by host and `userId`. If the `loginId` is the same as well, it is a true duplicate and is refused. If it differs, it is the same person through another door: WinDAV says so and asks whether the second account should be created anyway, defaulting to No. NcDavTray refuses outright at this point; here the choice is the user's, because both variants should stay visible instead of being defined away. On No, the app password just issued is handed back per [69](#69-what-a-login-issued-is-handed-back-when-it-is-removed) before the refusal.

**The command line shows the `uuid` and accepts it.** It stays hidden only where one clicks. On the command line it is visible, because it appears in the configuration file: `mounts[].account` carries it, and a message like "names the account '…', which does not exist" can only be resolved if one can look up which account it belongs to. `account list` therefore gains a column for it. `account remove` accepts both: first the name is compared, then the identity, in any usual spelling of a UUID. A script that addresses an account through the `uuid` therefore survives its rename — exactly what the identity is for. The later interface still shows the name and never the `uuid`, as NcDavTray also holds it.

**`account unify` comes as a slice of its own.** Two accounts with the same `userId` on the same host are merged into one: one stays, the other's mounts move over — which only works because they point at the `uuid` — its app password is handed back, its entry disappears. Right now there is nothing to move, because no mount uses an account yet; the slice therefore belongs where that is first the case.

**No migration and no version bump.** There is no release, so there is no configuration in the world in the old shape. The canonical `userId` is nowhere offline and would only come from the server; code that runs once and never again stays unwritten. The one existing account is created anew.

From [70](#70-an-account-is-a-server-and-a-user-and-its-secret-sits-under-a-key-of-its-own) the separate key for the secret stands: `secretRef` is still a value of its own, opaque and not the `uuid`, because the identity of an account and the location of its secret are two questions — a fresh login replaces the one without touching the other.

Cost of reversal: medium. It is two more fields in the schema and one field with a different meaning; as long as nothing is released, any change to it costs only re-creating the accounts.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

## 72. `mount` takes an account

The accounts have been in the configuration since [71](#71-four-names-for-an-account-uuid-id-userid-loginid), and no mount uses them. `windav mount` still has the address and the login name typed out and asks for the password on every start. The `AccountConnector` sits finished and tested in the core and has no caller. That is now joined up: `windav mount --account <id|uuid>`.

**The account decides the store, the mount decides the window.** From the account come the server, the provider, `userId`, `loginId` and the credential; from the command line come `--path`, `--mount`, `--label`, `--icon`, `--prefix` and `--local`. `--account` therefore excludes the address, `--provider`, `--user` and `--anonymous`. One of those options next to an account could only mean two things: the same again, in which case it says nothing, or something different, in which case the account wins anyway. Both are worse than a refusal.

**The typed route stays.** `windav mount <url> --user <name>` is the way to a server one looks at once and does not keep, and it is the way that works without a configuration file. It does not disappear, it only gains a second one beside it.

**The account is found by the same rule as in `account remove`:** first the name, then the `uuid` in any usual spelling. That rule moves into the core, onto `ClientConfiguration`, because from now on it holds in two places and will later hold in the interface as well. Two copies of a resolution rule are two rules as soon as one of them is touched.

**The `AccountConnector` gets a second door.** Until now the only route was through a mount identifier from the configuration. In this slice there are no stored mounts yet, but there is an account and a path. So: connecting through account and path is the procedure, and the route through the mount identifier looks both up and calls it. That is not a shortcut past it but its lower half.

**The typed route now also asks for the canonical identifier.** Until now it set `UserId` from whatever stood at `--user`. After [71](#71-four-names-for-an-account-uuid-id-userid-loginid) that is the login spelling, and for `--user firstname.name@example.com` the provider builds `remote.php/dav/files/firstname.name@example.com` — a path that does not exist on the server. For a Nextcloud store, OCS is therefore asked for the canonical identifier here too, with the same call `account add` uses; the typed spelling goes into the login as `loginId`. The shared call sits in a class of its own instead of standing there twice.

**The drive's name is formed only once the store is settled.** [58](#58-the-name-and-the-icon-of-a-mount-belong-to-the-user) stays valid — a whole account is `user@server`, a folder below it is named after the folder — only the moment changes: it is derived after resolution and from the canonical identifier, not from what was typed. Otherwise the drive would be called `firstname.name@example.com@server` while the path says `user`. Both routes use the same derivation, and an account mount therefore needs no naming rule of its own.

**`mount` writes nothing.** No entry under `mounts[]`, no touching of the configuration; it only reads. A mount that remembers that it exists is the next slice, and `account unify` from [71](#71-four-names-for-an-account-uuid-id-userid-loginid) belongs there too, because that is when there is first something to move.

Cost of reversal: low. It is one option, a second entry into an existing class, and a shift of the moment at which the name is derived.

Built in [#23](https://github.com/ernolf/WinDAV/pull/23).

## 73. A mount that stays

Since [72](#72-mount-takes-an-account) `mount` takes an account and writes nothing. What was typed once gets typed again every time, and the `mounts[]` branch of the configuration — which the validator checks and which the `AccountConnector` can read — is written by nothing. This slice closes that: `mount add`, `mount list`, `mount remove` and `windav mount <mount>`.

**Four verbs under one word.** The first word after `mount` is read: `add`, `list` or `remove` is management; what begins with `http://` or `https://` is an address as before; anything else is the name of a stored mount; if nothing is there, `--account` decides. So that a name never falls into the management branch, the three words are refused as the name of a mount, and so is a name that looks like an address: it could never be called up again.

**The name stands in front and not in an option.** `mount add <mount> --account <account>`. An account and a mount are two namespaces, and two things on the same line both called `--id` cannot be told apart on that line. The mount's name thereby becomes mandatory instead of derived, because it is what the mount is called up with afterwards — the main thing and not an option, and one derivation rule fewer to know. Written out it is always `<account>` or `<mount>`, never a bare `<id>`. In the file both fields are still called `id`, each in its own block, where it is unambiguous.

**A stored mount holds what a typed one can do.** To that come `label`, `iconPath`, `networkPrefix` and `local`. Without them, writing it down would be a loss: what was set while trying it out would fall away when filing it, and a mount from the file would look different from the same mount by hand.

**A stored mount takes no options.** `windav mount <mount>` reads everything from its line. The same reasoning as in [72](#72-mount-takes-an-account) for `--account`: an option beside it either says the same again, in which case it says nothing, or something different, in which case the file wins anyway. Changes are made with `remove` and `add`; a `mount edit` carrying the same options a third time is not built as long as the line is readable by hand.

**The mount point becomes optional.** Until now the validator demanded exactly one of `driveLetter` and `directory`. On the command line `--mount` is optional and means "the next free letter"; the file system settings can do that, WinFsp can do that. A stored mount that may not do it forbids what already works underneath. Both at once stays an error.

**`mount add` asks no server.** No network and no prompt: the account already exists, everything else is text. A mount can therefore be written down even when the server is unreachable at the moment. What is checked is what can be checked without a network — that the account exists, that the name is free, that the icon file is there, that `--local` and `--prefix` do not stand side by side.

**`mount list` shows a state where a value would burst the line.** `ICON` reads `none`, `set` or `missing`, like `CREDENTIAL` in `account list`: an icon that has since been moved is visible that way, instead of first showing up as a blank symbol on the drive. A field left empty means "default" — the name is then derived per [58](#58-the-name-and-the-icon-of-a-mount-belong-to-the-user), and so is the network name.

**`readOnly` gets no switch.** The field has been in the schema since the configuration slice and is read by nothing; at this stage every mount is read-only anyway. A switch that does nothing would be worse than a field nobody sets. It stays untouched until stage 3 makes a promise of it.

**No schema change.** `version` stays 1. Four fields are added, none changes its meaning, and a field that is not there reads as its default. Nothing is released in any case.

Cost of reversal: low. It is four fields in a branch nothing wrote until this slice, three sub-verbs, and one rule about how the first word after `mount` is read.

Built in [#24](https://github.com/ernolf/WinDAV/pull/24).

## 74. Logging: five levels, four areas, and a switch that turns itself off

There is no logging. Not a line of it: no `ILogger`, no logging package, no file written anywhere. What the command line prints goes to a person standing in front of it, and [62](#62-a-failure-is-a-sentence-and-a-number) says in what form — a sentence and a number, once. That is output, not a record. [24](#24-failures-are-translated-at-the-seam-not-carried-across-it) already promised the opposite in passing: the original exception, it says, stays reachable as `InnerException` for logs. Those logs do not exist.

It held as long as every mount ran under the eye of whoever started it. It stops holding the moment one runs without that eye — the service in [#44](https://github.com/ernolf/WinDAV/issues/44) — and it fails today at the plainest question there is: what did the program do just before it went wrong?

**One path, not two.** A trace is not a second mechanism beside a log, it is the same path at its loudest. One kind of record, one sink, one file format, five levels: `error` for what failed and the user noticed, `warn` for what carried on but not as intended — a connection retried, a server that ignored a `Range` — `info` for the landmarks of a session, `debug` for the decisions in between, and `trace` for every call and every request.

**Four areas, across the levels.** `fs` is what WinFsp asks of us, `http` is what goes out on the wire, `provider` is the seam between the two, and `cli` is what a command did before either existed. The level says how loud, the area says where. Both are needed, because the interesting question is almost always what `http` did while `fs` was asking.

**The three lower levels are always on.** `error`, `warn` and `info` need no switch and cost a handful of lines per session. That is the whole point of them: the question *what does the log say* is only worth asking when the log was already there before the trouble started. A facility that has to be switched on first gets switched on after the second occurrence, never the first.

**Always on is where it starts, not where it is fixed.** `--log <level>` sets the floor of what the file is given: `error`, `warn`, `info` — the default — `debug`, `trace`, and `off`, which writes nothing and leaves no file behind. Downwards it is somebody's rule to be obeyed: a machine where nothing may be written down about which files were opened gets `off`, and a program that cannot be told that is a program that is not installed there. Upwards it is the other half of the recording: over `--log debug` there is no clock and no budget, only the rotation of the file itself — which is what a mount watched across a week needs, and exactly what a recording deliberately is not. The floor and the recording are read apart from each other: the floor is what is always written, the recording is what is added to it for a while. A recording that asks for what the floor already writes is not refused; there is simply nothing left for it to add.

**The same four speak from the environment as well.** `WINDAV_LOG`, `WINDAV_DEBUG`, `WINDAV_TRACE` and `WINDAV_FOR` mean what the options mean and are read when the option is not there; the command line beats the environment, being the more particular of the two. The shape is the one `WINDAV_CONFIG_DIR` already has. A service, a scheduled task, a script that starts twenty mounts — none of them has a command line anyone edits at the moment it matters, and every one of them has an environment.

**The two upper levels are asked for, and they stop by themselves.** `debug` and `trace` are named per area and carry two limits: a duration, sixty seconds unless another is given and at most one hour, and a size of sixteen megabytes. Whichever is reached first ends the recording — a closing line naming the reason and the number of records, the seams cold again, the file as quiet as it always is, the mount running on. It never starts again on its own. A switch that can be forgotten is a defect; this one forgets itself.

At the size limit it stops rather than rolls over. The first records are the ones that explain the rest, and a rolling file throws exactly those away.

**Nothing sensitive is ever written.** Passwords, app passwords, the `Authorization` header and whatever a login flow issued appear as `***REMOVED SENSITIVE VALUE***` — the wording Nextcloud uses in its own reports, so that a reader who has seen one knows at a glance what it means, and so that the marker can never be mistaken for a value. This is not care taken at each call site but a test: [60](#60-a-password-is-asked-for-never-passed-in) keeps the secret from being handed around, and the log is the one place it could still surface.

Paths and file names are written out. Without them a record is worthless — which file was read, and in what pieces, is the whole question. The file belongs to the user, and whether it is passed on is the user's to decide.

**The files live under `%LOCALAPPDATA%`.** The configuration roams with the user because it is the user's: accounts and mounts. Secrets cannot roam at all, they are bound to the machine ([68](#68-two-secret-stores-behind-one-seam-dpapi-first)). Logs must not: they describe one machine and they grow. The Nextcloud desktop client keeps its logs in `%APPDATA%`, and on the machine this was written on that directory holds 1.3 GB; in a domain with roaming profiles it crosses the network at every sign-in. What that client does well is taken over: rotation with a fixed count, and the older files compressed.

**The seam is `ILogger`.** Everyone who writes C# knows it, a test can put its own in the way without a framework, and a sink added later — the event log of a service, a second file, a pipe — changes no call site. A logger is asked for by the type that will write to it, `factory.CreateLogger(typeof(MountCommand))`, and the area is read off the category that gives. Not `ILogger<T>`: the generic overload returns the same plain `ILogger`, and a static class — which is what `Program` and every command here are — cannot be a type argument at all. The cost was measured before it was decided: on `net10.0` `Microsoft.Extensions.Logging.Abstractions` pulls in exactly one further package, `Microsoft.Extensions.DependencyInjection.Abstractions`, which has no dependencies of its own. Two packages of pure interfaces. What is not taken is the rest of the stack: no host, no container, no configuration binder. The sink is ours, and it is where the work is: seven files in `WinDav.Core`.

**The console keeps its own job.** What a command says to the person running it is written for that person ([#29](https://github.com/ernolf/WinDAV/issues/29)) and is not a log line with a prefix. The two are allowed to say the same thing in different words; the log may be exact where the console is kind.

**Later, over the pipe.** Once a mount runs as a service, the switch has to reach a process that is already running. That is `windav trace <mount> --for 2m` against the named pipe of [#45](https://github.com/ernolf/WinDAV/issues/45), and it is deliberately not built now: the pipe does not exist yet, and a mount started by hand can be started again with a flag.

Cost of reversal: moderate, and it grows. The seam itself is cheap to pull out again while there are few call sites, and every level and area added later is one more place that would have to be touched. What would be expensive to reverse is the format of the file, once anyone has written a script that reads it.

Built in [#50](https://github.com/ernolf/WinDAV/pull/50), the path itself: the seam, the sink, the format, the redaction, and the three levels that are always on; and in [#51](https://github.com/ernolf/WinDAV/pull/51) the two upper levels, with `--debug` and `--trace` naming the areas, `--for` naming how long, both limits, the closing line, and the call sites in all four areas that make either of them worth asking for; and in [#52](https://github.com/ernolf/WinDAV/pull/52) the level itself: `--log <level>` for the floor of what is written whatever happens, `off` included, and the same four switches read from the environment. All three slices of [#49](https://github.com/ernolf/WinDAV/issues/49) are built; the switch that reaches a running mount waits on the pipe of [#45](https://github.com/ernolf/WinDAV/issues/45).

## 75. The read path: read ahead, keep attributes briefly, and let the server set the width

Today every read is a request of its own. WinFsp asks in one mebibyte, each mebibyte becomes exactly one ranged `GET`, and opening a file costs two `PROPFIND`s before the first byte is asked for, because `GetSecurityByName` and `Open` each ask the provider about the same path, milliseconds apart. As a start that was right: it is correct, it is simple, and it never serves anything stale. What [#26](https://github.com/ernolf/WinDAV/issues/26) measured is what it costs. A request takes about 0.27 seconds before it delivers a byte, the same whether one mebibyte was asked for, eight, or the whole file at once, and the same on the server's own loopback address where there is neither network nor TLS in the way — so the quarter second is Nextcloud deciding that this user may read this file. The same request costs the server about 0.16 seconds of CPU, plus about 0.018 seconds per megabyte delivered: one request costs what nine megabytes of payload cost. Both terms are paid per request and neither shrinks by asking for less. That is the whole reason for everything below.

**The client reads ahead, in a window that belongs to the open handle.** A single stream in eight-mebibyte pieces moved 15.86 MB/s where one-mebibyte pieces moved 4.18, and the server's CPU per megabyte fell from 0.173 seconds to 0.027. This is the only lever found that raises throughput and lowers the load at the same time; everything else trades one for the other. The window belongs to a handle, not to the file and not to the mount: a handle that has been read from the start to where it is now will be read further, and one that jumps will not. Only a read that continues the window extends it — a seek does not fetch what it skipped over. A file smaller than the window is fetched whole, once, because a second request costs more than the bytes it saves. There is a ceiling over all windows together, so twenty open handles cannot become twenty windows of memory. And a read that lands outside its window is served the way it is served today, from a request of its own: random access must never pay for read-ahead it throws away.

**Attributes are kept for a moment, and a listing fills in its siblings.** The doubled `PROPFIND` goes first: `GetSecurityByName` and `Open` ask about the same path within a millisecond of each other, and the second is answered from the first. Beyond that, a `PROPFIND` with `Depth: 1` on a directory costs what `Depth: 0` on a single file costs — the same fraction of a second, 11 kilobytes instead of 600 bytes for a directory of the size measured — and it brings every sibling with it, so listing a directory and then opening three files in it is one request rather than four. The lifetime is counted in seconds, not minutes: this is a Nextcloud server, and the other writers on it are the point of it. WinFsp already holds what it is given for `FileInfoTimeout`, one second today; this cache sits under that, on the provider seam, so `WinDavFileSystem` learns no new concept and a test can put a counting provider in its place and see exactly how many requests a sequence costs.

**How many requests may be in flight is measured against the server, not guessed at.** The knee sits where the server's cores are: two in flight on the two-core machine measured. From one to two the throughput doubles, from two to four a little is left, past four there is nothing at all, and the latency of each single request climbs the whole way: sixteen one-mebibyte requests in flight take 1.5 seconds each where one takes 0.25. At sixty-four the server answered `423 Locked` instead of answering. Nothing in WebDAV says how many cores are behind a response, so the number cannot be read — but the knee is what those cores look like from outside, and it can be found by asking. `windav calibrate` walks a short ladder — one request in flight, two, four, eight — over ranges of a file that is already there, stops at the first step that is not clearly better than the one before it, stops at once on the first `423` or `503`, and keeps the last width that was. The result is a property of the server, not of the mount, so two mounts against the same host share it, and it is written to the configuration with the date it was found, to be found again whenever the server changes. Until it has been measured the width is two, which is the number this decision was measured on and the number that is safe to be wrong about. Calibration runs when it is asked for and never on its own: a burst of parallel requests against a stranger's server is not something a program does unannounced.

**Below that width the client yields, and it never presses above it.** A ceiling found once is a ceiling for a server that was otherwise idle, and no server stays that way; a backup, another user or a cron run can take the room that was there an hour ago. So `423` or `503` lowers the number in flight at once, and it is raised again slowly, up to the measured width and never past it. The width is what the server can do, the retreat is what it is doing right now. What the client must never do is answer a refusal by trying harder: that is how a shared server ends up with a rule against the program, and it costs bytes rather than winning them.

**Calibration says what it found, in a form worth comparing.** It prints how many requests in flight, at what throughput, and against what — server software and version as the server itself reports them, the negotiated protocol, the sizes used. One server measured to its knee is one data point, and the shape of the curve across many servers is worth more than the numbers from mine. Where those reports are collected, and whether a client may ever send one by itself, is a question of its own and is not decided here.

**All three are settable, and all three can be switched off.** The window, the lifetime of the attribute cache and the width are options with defaults, read from the command line and from the environment in the manner of [74](#74-logging-five-levels-four-areas-and-a-switch-that-turns-itself-off), the command line winning over its variable, and a width set by hand winning over the measured one. Off is a value each of them takes: a window of zero is a request per read, a lifetime of zero is a `PROPFIND` per question, a width of one is one request at a time. That is not a courtesy — it is how a report about a wrong file or a stale directory is narrowed down to the layer that caused it, by switching the layers off one at a time until the behaviour changes.

**HTTP/2 where it is offered, and nothing built on it.** Over the same regions, in eight-mebibyte pieces with two requests in flight, HTTP/1.1 moved 16.99 MB/s, HTTP/2 20.30 and HTTP/3 17.21, and the time to the first byte was identical in all three. The negotiated version is worth taking when the server offers it and is not worth arguing about: no part of the read path may assume that requests are multiplexed, because the same code has to be right against a server that speaks 1.1 and nothing else.

**What this does not decide.** Nothing is cached on disk; everything here lives as long as the process does. The write path is untouched — buffering writes is a different question with a different failure, and measuring reads does not answer it. Nothing is fetched for a file nobody asked about. And the numbers behind all of this come from one old two-core server over one wireless link, where the ceiling of about 20 MB/s turned out to be the WLAN rather than the server. What carries over is the shape of the curve — a fixed cost per request, a variable cost per byte, and the ratio between them — not the absolute figures. That is also why the width is measured on the machine it will be used against instead of being written into the source.

Cost of reversal: low for each part on its own. The window and the width are one layer over the provider, the attribute cache is another, and each can be switched off at run time long before it is taken out of the source. What would be expensive is letting any of it be seen from outside: as long as no option, no log line and no documented behaviour promises that a byte was read ahead, all of it remains an implementation detail that can be replaced wholesale. The one part that is not free to change later is the calibration report, once figures from other people's servers have been written down against its shape.

Built in [#60](https://github.com/ernolf/WinDAV/pull/60), the reading ahead: a window per open handle, a ceiling over all of them together, and a gate that counts the requests in flight and steps back on `423` or `503`, all three settable and each one switchable off; and in [#65](https://github.com/ernolf/WinDAV/pull/65) the attributes: a cache at the provider seam that holds what the server said about a path for a few seconds, filled from every listing as well, `10s` by default, with `off` leaving the layer out altogether. Measured against a live mount: the same workload cost 29 `PROPFIND` without it and 3 with it, at an unchanged 3 `GET`. The calibration is not built and is tracked in [#43](https://github.com/ernolf/WinDAV/issues/43). The listing itself is not held by the attribute cache; that it is held at all is decided in [76](#76-listings-are-kept-an-etag-says-whether-they-still-hold-and-f5-throws-them-away), and what it costs not to is measured in [#64](https://github.com/ernolf/WinDAV/issues/64).

## 76. Listings are kept, an ETag says whether they still hold, and F5 throws them away

Today a directory is fetched every time somebody looks at it. One `PROPFIND` with `Depth: 1` answers a listing, and [#27](https://github.com/ernolf/WinDAV/issues/27) measured what that costs: about 160 milliseconds plus about 0.7 milliseconds per entry, so a directory of 142 entries costs no more than one and a half directories of 16. Width is not the expense; the number of directories asked about is. And nothing survives: two listings of the same directory 165 milliseconds apart each cost their own request, because WinFsp's own directory cache hangs on the file node and dies with the last handle rather than with the clock, which is what [#64](https://github.com/ernolf/WinDAV/issues/64) established from its source. There is nothing here to lengthen — there is something to build.

**A listing is held where the attributes are held.** [75](#75-the-read-path-read-ahead-keep-attributes-briefly-and-let-the-server-set-the-width) put a cache on the provider seam that keeps what the server said about a path for a few seconds and fills itself from every listing. The listing itself now stays there too, under the same seam, so `WinDavFileSystem` learns no new concept and a counting provider in a test still sees exactly how many requests a sequence costs. It is memory only and it lives as long as the process does.

**An ETag says whether it still holds, and one question covers a whole level.** Nextcloud gives a directory an ETag — `Directory extends Node`, `getETag()` is on `Node`, and the `{DAV:}getetag` handler runs for every node — and `Propagator::propagateChange()` writes one and the same fresh `uniqid()` into every ancestor of whatever changed, unless the storage implements `IReliableEtagStorage`, which only federated shares do. So a directory's ETag covers everything beneath it. Measured live: changing one file five levels down moved the ETag of all five directories above it plus the account's `Documents` to one new shared value, left the sibling directory untouched, and did it in the same request rather than waiting for the cron. **The consequence is the whole design: a `PROPFIND` with `Depth: 1` on one open directory answers, for every child directory, whether anything anywhere beneath it has changed — one request, whatever the subtree costs to walk.** `getetag` already travels in every request the client makes: named outright for Nextcloud, and inside `allprop` for plain WebDAV.

**The freshness question rides on the request that is already flying.** An Explorer window standing open on a directory, with nobody touching it, asks about that directory every 525 milliseconds or so. Almost all of those are answered from the attribute cache in no time at all, but at a fixed beat one is not: measured intervals of 10.60, 10.68, 10.63 and 10.68 seconds, which is the ten-second lifetime of the attribute cache plus Explorer's polling grain. Six round trips a minute per open window, and they are paid today for nothing but the directory's own attribute. That request becomes `Depth: 1` and answers both questions at once. The interval is the attribute lifetime, which is already an option, and it is the performance screw: shorter means fresher and costs more requests, longer means the opposite. No second timer is introduced for something the client is already doing.

**Anything the background cycle has vouched for this round is answered without asking.** That is the entire gain and it is the only gain: a listing that a cycle has just proven current is handed over with no request at all, and a listing that has not been vouched for is fetched, at exactly today's cost. **It is therefore never worse than today and usually free.** Which also settles what a validating cache would be worth on its own: nothing. Confirming a listing costs the same one request as fetching it, so a cache that asks before every answer has saved nothing. The saving lives entirely in one request vouching for many directories at once.

**F5 cannot be recognised, and this is what is done instead.** F5 was measured: with a window open on a directory, two refreshes fifteen seconds apart each reached the provider seam, each fetched, and the second fetched although nothing had changed since the first — WinFsp does not answer a refresh from its own cache, it passes it through. But it arrives as an ordinary read of a directory, indistinguishable from any other. **There is no way to hold listings and also let every F5 reach the server.** What is done: a refresh gets an answer that is proven current — held if the cycle vouched for it this round, fetched otherwise — and the vouching is exactly as old as the interval, which is settable and can be set to zero. At zero, every look fetches and F5 means literally what it says, at today's price. This is a deliberate departure from what was asked for in #27, and the reason is measured rather than argued: the only alternative that keeps F5 literal is to keep nothing at all.

**Prefetching goes one level, is throttled, and is counted in directories.** Opening a directory should find its children already there, so after a listing the child directories are fetched in the background. What that may cost was measured on real data rather than guessed: 337 directories over the account, 88 per cent of them with fifty children or fewer; the widest directory of all has 142 children and **not one subdirectory**; the most subdirectories in any one directory is 28; and the most expensive prefetch on the whole account is a directory with 15 subdirectories holding 1434 children between them, which is 15 requests, about 2.4 seconds one after another. The pattern holds everywhere: **wide directories are leaves.** Where many files are, there are no subdirectories, and where subdirectories are, there are few. The feared shape — a thousand subdirectories of a hundred files each — would be a thousand requests, some four minutes, and a hundred thousand entries held; it does not occur here, and a ceiling has to catch it anyway. The ceiling counts requests per cycle and directories held, never entries, because entries are not what costs. Prefetching runs behind everything a person is waiting for, under the same gate that [75](#75-the-read-path-read-ahead-keep-attributes-briefly-and-let-the-server-set-the-width) built, and it stops on `423` or `503` like everything else. Where a provider can fetch a level in one request it does: Nextcloud has `GET /ocs/v2.php/apps/files/api/v1/folder-tree?depth=N`. Plain WebDAV gets one throttled `Depth: 1` per child. `Depth: infinity` is not an option anywhere — Nextcloud forbids it and most servers do.

**Settable, and every part switchable off.** The interval, the prefetch depth, the ceiling on requests per cycle and the ceiling on directories held are options with defaults, read from the command line and the environment in the manner of [74](#74-logging-five-levels-four-areas-and-a-switch-that-turns-itself-off), the command line winning over its variable. Each of them takes `off` or zero: no holding, no prefetching, no cycle. As in 75 that is not a courtesy but the way a report about a stale directory is narrowed down to the layer that caused it.

**What this does not decide.** Nothing is written to disk. The write path is untouched, and so is the question of what a listing held across a write of our own has to do. `notify_push` turns the polling around and is [#42](https://github.com/ernolf/WinDAV/issues/42), not this: what is decided here has to work against a plain WebDAV server that has never heard of it. Plain WebDAV also does not have to give a collection an ETag at all — RFC 4918 does not require one — and the fallback for a server that does not is to compare the listing the response already carries, which costs the request it was going to cost anyway and is never wrong. The ETag numbers here are Nextcloud's; how often a server without collection ETags is actually met is not known and is not measured by anything in this project. And a case that came up while measuring is not decided here either: the mount tells Windows it is case-insensitive and then answers a differently-cased name with `404`, which is [#72](https://github.com/ernolf/WinDAV/issues/72) and belongs to lookup, not to holding.

**What this supersedes.** 75 closes with *"Nothing is fetched for a file nobody asked about."* For files that stands unchanged, and nothing here fetches the content of anything. For directories it no longer does: this decision fetches the listing of a directory nobody has opened yet, deliberately, because that is what makes an open feel local. The sentence should be read from here on as being about content.

Cost of reversal: low. It is one layer under the seam the attribute cache already occupies, it can be switched off at run time long before it is taken out of the source, and nothing outside promises that a directory came from memory. What would be expensive is letting the prefetch be seen from outside — a log line, an option name or a documented behaviour that promises a directory was fetched ahead of time would turn an implementation detail into a contract.

Built in [#73](https://github.com/ernolf/WinDAV/pull/73): the listings themselves, held under the same seam and for the same lifetime as the attributes; the ETag round, which restamps every child listing the fresh version vouches for and drops the rest along with everything below them; the prefetch of one level, behind the gate of [75](#75-the-read-path-read-ahead-keep-attributes-briefly-and-let-the-server-set-the-width); and `--list-ahead`, `--list-ahead-requests` and `--listings`, each with its environment variable and each taking `off`. The folder-tree endpoint is not used: every provider gets one throttled `Depth: 1` per child. What is not read out of a held listing is what it says about the names that are not in it, and that is [77](#77-a-listing-that-is-held-answers-what-is-not-in-it). The measurements this rests on were taken on 31 August 2026 against a live mount with `--debug fs,http`, against `oc_filecache`, and against the Nextcloud source.

## 77. A listing that is held answers what is not in it

An evening at a live mount, counted from the server's own log: 5458 requests, of which 2304 were `PROPFIND` answered `404`. **Forty-two per cent of everything the mount asked for was a name that does not exist.** 945 of those asked for `HEAD` and 937 for `.git`, which is 82 per cent of all the misses between them; the rest are 15 cover-art names at 22 apiece, then `subtitles`, `subs`, `VIDEO_TS`, `Desktop.ini`, `AutoRun.inf`, `etc/gnutls/config`, `qtlogging.ini` and `vlc.mo`. None of it comes from here: `.git` appears nowhere in the source. TortoiseGit's status cache checks every folder Explorer shows for a working tree, which is `.git`, and for a bare repository, which is `HEAD`, and goes on doing it while nobody touches anything. VLC asks for the rest, the absolute POSIX paths of its mingw build included, which on Windows have no drive and so resolve against the root of the current one. Neither can be talked out of it, and neither should have to be: the defect is the request that reaches the server.

**Absence is part of a listing, not a fact of its own.** A listing that is held says what is in a directory. It says just as plainly what is not in it: if `.git` is not among the entries of a listing we hold to be current, then there is no `.git` there. That is not an inference on top of the listing, it is the listing read the other way round, and so it needs nothing of its own — no second lifetime, no second setting, no store of names that were missing. `Fresh` decides it already. What [76](#76-listings-are-kept-an-etag-says-whether-they-still-hold-and-f5-throws-them-away) built is the whole apparatus; this decision only stops throwing half of its answer away.

**Whatever a listing is trusted for, its absences are trusted for.** A held listing can be current in two ways. It was fetched, and then absence was observed directly. Or the directory above it was fetched, its ETag was the one it had before, and the listing was stamped current without being touched — the mechanism 76 rests on, because a Nextcloud directory's ETag covers everything beneath it. In that second case absence is exactly as sound as presence: had anyone created a `.git`, the ETag above would have moved and the listing would have been dropped. The third case, where an ETag is missing on one side and nothing vouches for anything, leaves the listing ageing on the clock alone — and there too, absence is worth precisely what the attributes already handed out of that same listing are worth. What would need justifying is believing the two halves of one listing to different degrees.

**A negative answer never costs a request.** It is given from a listing that is current and from no other. Where the directory above is stale, or is not held at all, the question goes to the server as it does today. This is deliberately narrower than the rule for a directory that is itself held, which is re-listed when stale because the open window pays for that round anyway. Nothing pays for a probe into a directory nobody is looking at, and a status cache walks the ancestors of an idle mount up to the root; turning a `Depth: 0` miss into a `Depth: 1` listing there would cost more than it saves. **The rule is that no request is made which would not have been made anyway**, and that makes this a saving which cannot turn into an expense.

**Compared ordinally, like everything else held here.** The server is case-sensitive, so a listing holding `foo.txt` is proof that `FOO.TXT` is not there, and the `404` is the right answer, given without asking for it. That is one half of the cost of [#72](https://github.com/ernolf/WinDAV/issues/72) — the differently-cased retries a shell produces — settled here as a side effect. The other half, whether the mount ought to be answering such a name from the entry it does hold rather than missing it, is lookup and stays [#72](https://github.com/ernolf/WinDAV/issues/72).

**What can go wrong here already goes wrong.** A file another client created a moment ago is reported absent until the listing is renewed. The open window shows that same directory without that file for exactly as long. The negative answer exposes nothing the listing does not expose already, and it is bounded by the same interval, which is settable and takes `off`.

**What this does not decide.** Nothing is remembered about a path in a directory that was never listed: there is no negative cache here, only a listing read to the end. Nothing is written to disk. The write path is untouched — a lookup reporting absence before a file is created is the answer that path expects either way, and every write already forgets the listing of the directory it lands in.

Cost of reversal: negligible. It is one branch inside one method, it changes no interface, and it is switched off by the same setting that switches off the holding it reads from.

Built in [#75](https://github.com/ernolf/WinDAV/pull/75): the branch in `DirectoryCache.GetAsync` that answers a name a held listing does not carry, compared ordinally; the walk up to the nearest listing that still holds, because a file system is handed a whole path at once and the directory a name sits in is often one nothing has listed while one above it is held; and the mount listing the root instead of only asking about it, which is the same one request and leaves the root held from the first second. Measured against a live mount on 2 September 2026: over the first twenty-eight seconds of a mount, twenty-one requests and not one miss, where the same stretch before it carried twelve; and at the root, from the first listing until ten seconds after the last, no probe went out at all. What still reaches the server is a probe into a directory nothing has listed yet, which is the read-ahead losing a race, and a probe into one whose listing has run out, which is [78](#78-a-listing-that-has-run-out-is-fetched-again-when-a-name-in-it-is-asked-for). The count this rests on was taken on 31 August 2026 from the access log of the server against a live mount, and the callers behind it were identified from the running processes on the client.

## 78. A listing that has run out is fetched again when a name in it is asked for

[77](#77-a-listing-that-is-held-answers-what-is-not-in-it) is built, and the same mount was counted again on 2 September 2026, over one minute and nineteen seconds of ordinary browsing: 190 `PROPFIND` requests, of which 89 were answered `404`, next to 45 range reads that are not at issue here. Forty-eight of those asked about a directory nothing had listed yet. Twenty-seven fell past the ten-second lifetime, four sat exactly on it, and ten arrived within one second of the listing they would have been answered from, which is the resolution of the log rather than a fact about the code. The twenty-seven are this decision.

**The misses come in bursts, and a burst is shorter than the lifetime.** All twenty-seven fell inside six seconds, from 03:26:18 to 03:26:24, and between them they asked about three directories: the root, `[Public]Shares` and `Music[Public]`. That is not a coincidence but the shape of the caller. A status cache handed one path walks its ancestors up to the root and asks each of them for `.git` and for `HEAD`. Three listings would have answered all twenty-seven, and every one of them would still have been current when the burst ended.

**Requests are the cost here, and bytes are not.** The three listings come to 26767 bytes against 9004 for the twenty-seven misses — three times the traffic. They are also three round trips against twenty-seven. On this connection a request costs about 160 ms before its first entry is counted, so the trade is roughly half a second against four and a half. Nobody waits on bytes.

**This overturns one sentence of 77 and leaves the rest standing.** 77 held that turning a `Depth: 0` miss into a `Depth: 1` listing would cost more than it saves. That was reasoned rather than counted, and the count says otherwise. Everything else in 77 is unaffected: absence is still part of a listing rather than a fact of its own, it is still compared ordinally, and it still has no lifetime of its own.

**Only a directory that was listed before.** The boundary that mattered in 77 does not move. A directory nothing has ever listed is not fetched because something probed a name in it — that is the expense 77 refused, and it stays refused, so the forty-eight go to the server as they do today. What changes is the one case where the directory was listed, was paid for once, and its listing has run out while something is still asking about it.

**Not a longer lifetime.** The same twenty-seven would disappear if listings simply lived longer, and that is the wrong instrument. A lifetime is what presence is trusted for exactly as much as absence: lengthening it means a window that reopens shows older entries, and a file another client wrote stays invisible for longer. This refreshes what has run out instead of trusting it for longer, and only where something is asking.

**What can go wrong.** A single probe into a large directory that nothing follows pays a large listing for one small answer. It is bounded: one request either way, and the directory is one a caller is walking, so the next question is already on its way. A mount polled slowly enough that no second probe ever falls inside the lifetime trades a miss for a listing and gains nothing, and loses bytes only.

**What this does not decide.** Nothing is remembered about a path in a directory that was never listed; there is still no negative cache, and nothing is written to disk. The read-ahead is not widened: the forty-eight belong to the race it loses when a window opens on a directory with many subdirectories, and that is [#43](https://github.com/ernolf/WinDAV/issues/43).

Cost of reversal: negligible. It is one branch inside the method 77 built, it changes no interface, and it is switched off by the same setting that switches off the holding it reads from.

Built in [#77](https://github.com/ernolf/WinDAV/pull/77): the walk in `DirectoryCache` now stops at the nearest listing that is held rather than at the nearest one that still holds, and where that listing has run out it is fetched again through `ListAsync` before it is read for what it does not carry. The method that walks is `MissingAsync` for it, and `Holds` takes entries rather than a held record, so a listing just fetched answers the same question. The boundary 77 drew is where it was: a directory nothing has ever listed is still not fetched because something asked for a name in it. Measured against a live mount on 2 September 2026 over 216 seconds: of the 74 probes for a name that is not there, not one went into a directory whose listing had run out. The counts it rests on were taken on 2 September 2026 from the access log of the server against a live mount.

## 79. A request that is already in flight is waited for instead of sent again

The mount was counted once more on 2 September 2026, this time over the sixty seconds a `--debug fs,http` run records, which names the caller behind every request: 196 requests, 146 of them `PROPFIND`. Six of those 146 went out while an identical request to the same URL was still in flight. Nothing waits for an answer that is already on its way, so the second caller pays for a second one. That is [#78](https://github.com/ernolf/WinDAV/issues/78).

**Time is the cost here, and bytes are almost beside the point.** Two of the six are listings of the root, 15185 and 15193 bytes nobody needed; the other four come to under three kilobytes together. What they cost is a wait. In one pair the second request went out one millisecond before the answer to the first arrived, and then ran 415 ms of its own; a caller that had waited on the request already in flight would have waited that one millisecond. In another the two are all but the same request twice, nine milliseconds apart and overlapping for 404 of their 414 ms.

**Three places, one defect.** `DirectoryCache.ListAsync` sends a `Depth: 1` for every caller that finds nothing held, so two that arrive together fetch the same listing twice. `AttributeCache.GetAsync` does the same for a single entry, which is what the pair on the `.mp3` is: `GetSecurityByName` and `Open` both ask about the path a file is opened by, and the cache built for exactly that catches the second question only once the first answer is back. `GetSpaceAsync` is held by neither layer, so two questions inside one `VolumeInfoTimeout` tick are two requests. One record of what is in flight, kept per layer, closes all three.

**And a fourth, which only the build showed.** The same mount was counted again with the three closed, on 2 September 2026 at 14:36: 83 requests in the sixty seconds, eight of them overlapping an identical one still in flight. Not one of the three is among them. Every one of the eight is a subdirectory, and every one has the same shape: in each pair one request is the one a foreground listing waited for, and the other belongs to no caller in the foreground at all. It is the round reading ahead, which reached the directory a fraction of a second before the person did. `DrainAsync` fetches without asking what is in flight, so the record sits at the entry of the fetch itself rather than at the entry of the listing somebody waited for, and the two meet there. What each of them wants listed ahead of it stays its own: the one that joins queues the next level with the depth it asked for, not with the depth of the one it joined.

**Only what is in the air at this moment.** Nothing is trusted for longer than today and nothing more is kept: an entry lives exactly as long as the fetch it stands for and is dropped when that fetch ends, whether it answers or throws. A question asked a millisecond after the entry is gone starts a request of its own, as it does now.

**A caller that joins gets an answer that was begun before it asked.** For a listing that is the same guarantee the holding already gives, and a weaker one: what is held answers for ten seconds, while a joiner is at most one request behind. It is worth saying plainly all the same, because it is the point of the change rather than a side effect of it.

**A failure reaches everyone who joined.** Today the second caller has a request of its own and might get through where the first does not; after this it is told what the first was told. That is the one behaviour that changes, and it is the same trade [78](#78-a-listing-that-has-run-out-is-fetched-again-when-a-name-in-it-is-asked-for) already took when it made a caller wait on a refetched parent. Nothing is remembered about it: the entry goes when the fetch throws, so the next question asks again.

**A caller that gives up must not take the answer from the others.** The fetch belongs to none of the callers waiting on it, so no single caller's cancellation may reach it. One that walks away stops waiting; the fetch runs on for the rest.

**What can go wrong.** A fetch that hangs now holds everyone waiting on it instead of only the caller that started it — they would have been waiting on the same connection either way, but they are now waiting on the same request as well. And the key has to carry the whole question: a listing and a single entry on the same path are different questions, and one record for both would answer one of them wrongly. That is why the record sits in each layer rather than above them.

**What this does not decide.** Not the width of the read-ahead. The gate that stands at two concurrent requests is [#43](https://github.com/ernolf/WinDAV/issues/43), and it is untouched: a fetch that joins one already running takes its place at the gate as before, and one request fewer goes out from behind it. No negative cache and no longer lifetime, for the same reasons [78](#78-a-listing-that-has-run-out-is-fetched-again-when-a-name-in-it-is-asked-for) gave.

Cost of reversal: negligible. It is one dictionary per layer and one branch at the entry of each fetch; it changes no interface, and removing it changes nothing but the number of requests.

Built in [#79](https://github.com/ernolf/WinDAV/pull/79): `InFlight`, one record per kind of question in each layer, joined at the entry of every fetch — listings in `DirectoryCache.FetchAsync`, which the round reading ahead goes through as well as the listing somebody waits for, single entries in `AttributeCache.GetAsync`, and the volume's figures in both. The next level is queued outside the join, with the depth of whoever asked, so a caller that joins a shallower fetch keeps the read-ahead it came for. Measured against a live mount on 2 September 2026 over 216 seconds of browsing, playing a folder of mp3s, seeking around a two-gigabyte mkv and opening a PDF and a docx: 390 requests, and not one of them went out while an identical one was in flight, where the minute before the fourth place was closed had eight. The client's own log and the server's access log agree on all 390. What still goes out is a question about a single name whose parent listing has come back from the server but is not yet written down, which is 28 of the 289 `PROPFIND` in that run, recorded in [#80](https://github.com/ernolf/WinDAV/issues/80).

## 80. A question about a single name is settled inside the mount, never on the wire

Two runs at the same live mount on 2 September 2026, the same kind of browsing, the second with `--list-ahead off`: 289 `PROPFIND` and 235. Of the first, 82 were questions about one name — 74 for a name that is not there, 8 for a file somebody opened. Of the second, 126, which is more than half of everything asked. [77](#77-a-listing-that-is-held-answers-what-is-not-in-it) removed the ones a held listing could answer; what is left is every name whose directory nothing has listed, and it does not go away by itself, because the callers asking are status caches and players walking whatever a window shows.

**A directory is the unit the server is asked in.** One `PROPFIND` with `Depth: 1` costs what a `Depth: 0` costs before it costs anything per entry, and it answers every name in that directory instead of one. Asking about a single name is therefore never the cheaper request; it is the same request buying less. Where nothing is held that settles a name, the directory around it is listed and the answer comes out of that listing.

**Nothing reaches the server past the store.** That is the whole of the rule, and it is a rule about the shape of the mount rather than an optimisation inside one method: the layers hold a copy of the metadata of what has been listed, every question about a name is put to that copy, and only the copy talks to the server, in listings. A layer that sends a question of its own is a hole in the copy, and it is a hole that shows up as traffic, because the callers that ask about single names ask constantly and in bursts.

**The first name in a directory nobody has listed becomes a listing.** That is the cost, and it is one request either way — more bytes for it, and it answers every further name in that directory for as long as it holds rather than that one name once. Replaying both runs under the rule: 56 of the 82 single questions answered inside the mount against 26 listings standing in for the rest, which is 233 `PROPFIND` instead of 289; and 74 of 126 against 52, which is 161 instead of 235. Nineteen and thirty-one per cent of everything asked, and no question about a single name left on the wire in either.

**This narrows what [77](#77-a-listing-that-is-held-answers-what-is-not-in-it) deliberately left alone, and it does so on evidence 77 did not have.** 77 refused to turn a `Depth: 0` miss into a `Depth: 1` listing where nothing is held, on the ground that a status cache walks the ancestors of an idle mount to the root and that would cost more than it saves. The runs show where those questions actually fall: 36 directories in the run without reading ahead, most of them one question apiece, and the busiest of them a folder of mp3s being played. Not an idle walk up the tree — the directories somebody's programs are looking at anyway. The rule 77 gave itself, that no request is made which would not have been made anyway, is given up here knowingly and for a measured return.

**Only the layer that holds listings can keep this.** The store of single entries under it has nowhere to put the answer: it remembers what it was told about a name and nothing at all about a name it was not told about, so a directory listed to settle one absent name would be listed again for the next one, once per name, which is worse than asking. What makes the rule cheap is a listing that is held and read to the end, and that is the layer above. Where listings are not held at all — the setting that takes that layer out — a question about a single name goes to the server as it did before, because there is then nothing to answer it from.

**What is in flight counts as held.** `MissingAsync` walks upwards through what is written down and does not look at what is being fetched, so a question arriving between a listing coming back and being parsed steps past a fetch that is about to answer it: 28 requests in one run, 16 in the other. Joining that fetch is [79](#79-a-request-that-is-already-in-flight-is-waited-for-instead-of-sent-again) one level up, and without it the rule leaks at exactly the moment it matters most, which is a directory being listed for the first time.

**What can go wrong.** A name asked for under a very large directory pays that directory's listing rather than a small answer, once. A name asked for under something that is not a directory at all has no listing to come from and is answered as it is today. And a question that would have been one request now waits on a request that is bigger: the wait is longer at the first name and absent at every one after it.

**What this does not decide.** Not the width of reading ahead, which is [#80](https://github.com/ernolf/WinDAV/issues/80). Not a negative cache: nothing is remembered about a name, there is only a listing read to the end, exactly as in 77. Not the figures of the volume, which are a `PROPFIND` on the root and stay one, and not reading a file, which is a `GET`. Nothing is written to disk.

Cost of reversal: small. It is the branch that decides what a miss does, in the layer that holds listings, and the lookup into what is in flight. No interface changes, and switching off the holding switches this off with it.

Built in [#82](https://github.com/ernolf/WinDAV/pull/82): the branch in `DirectoryCache.GetAsync` that lists the directory around a name where nothing held settles it and reads the answer out of that listing, fetched at depth nothing because nobody opened that directory; `NotFound` where that listing does not carry the name, which is 77 applied to a listing just fetched; `MissingAsync` counting a listing that is on its way as held, and `InFlight.Joined`, which waits on a fetch that is running and starts none that is not; `Holds` turned into `Find`, so what a listing carries is the answer rather than a yes; and the root left as it is, the one name that has no directory around it. Narrowed by [81](#81-a-name-not-found-elsewhere-buys-no-listing): a name that was already looked for somewhere else and found in no directory buys no listing and is answered as absent.

## 81. A name not found elsewhere buys no listing

Four runs at a live mount on 2 and 3 September 2026 asked 2199 questions about a single name between them. 269 of those asked about a name in a directory nothing had listed by the time the question arrived, and not one of the 269 named something that was there. The run of 02:48 had reading ahead switched off, so every listing in it was bought by somebody: of its 80 `PROPFIND`, 32 were listings of a directory nobody had opened, and every one of the 32 was bought by a probe for `.git` or `HEAD`. Two fifths of that run's traffic answered a question nobody was waiting for.

**Where a question falls does not tell a probe from an open.** On 3 September a file five levels deep was opened by its full path with no Explorer window in front of the mount, and Windows asked for the whole path in a single question: it does not resolve the components itself where nothing has walked them. That question sat four levels below the nearest held listing — and so does VLC's `user32.dll`, while its `/etc/gnutls/config` sits two levels below, its `qtlogging.ini` five and its `vlc.mo` nine, none of which exists anywhere. Counting all four runs by that distance: 1930 questions in a directory that had been listed, of which 1103 found something; 189 one level below it, 16 two or more, 64 with nothing listed above them at all — and of those 269 not one found anything. The distance separates nothing, in either direction.

**The name does.** A probe asks for the same name in directory after directory and it is nowhere. Across the four runs the names asked for in more than one directory and found in none were `.git`, `HEAD`, `Desktop.ini`, `AutoRun.inf`, `user32.dll`, `config`, `qtlogging.ini` and `vlc.mo`, and not one of them turned up anywhere afterwards, inside a listed directory or outside one. The name somebody opens is asked for once, in one place, and it is there.

**The rule.** A name that has been asked for in as many directories as `--probes` names and found in none of them is a probe. A question about such a name in a directory nothing holds is answered as absent and buys no listing. A directory that is held answers as it always has, out of its listing, including for a burned name that is in it. Every other name buys the listing of the directory around it, which is [80](#80-a-question-about-a-single-name-is-settled-inside-the-mount-never-on-the-wire) unchanged.

**What it saves.** Replaying the four runs under the rule at a threshold of one directory: 247 of the 269 questions are answered without the wire, and 22 still buy a listing, 16 of them on the root, which is listed anyway. Of the 32 listings the run of 02:48 bought for a probe, one is left. At two directories it is 177 of 269 and at three 171, and at none of the three thresholds was a burned name ever found.

**One directory, and a switch.** The threshold is `--probes <directories>`, one by default, and it takes `off` like the three options of reading ahead. Two is the cautious figure and the runs do not support it: in the two short runs nothing burns at two at all, because no name came up in two directories, and the safety it is meant to buy appears nowhere in the measurements. Calibrating it needs a run that says which names it burned and what each of them cost, which is [#85](https://github.com/ernolf/WinDAV/issues/85). Until then anything above one is a guess, and `off` is the answer to a report of a file that was not found.

**In memory, for the life of a mount.** What is burned is learned again every time a mount comes up. Nothing is written to disk, so nothing goes stale there and a restart clears it, and relearning costs nothing, because the programs that probe do it constantly and in bursts. This is the first thing the layer remembers about a name rather than about a directory, and it is a count of where a name was not, not an answer about a path: [77](#77-a-listing-that-is-held-answers-what-is-not-in-it) still holds, in that nothing is written down about what a path is.

**Not the process that asked.** WinFsp hands the originating process id to `Create`, `Open` and `Rename`. `GetSecurityByName`, the callback a probe arrives at, is not one of the three, and it is answered before an open ever happens. Even where the id can be read it separates nothing, because every shell extension runs inside `explorer.exe` and so does the Explorer itself. The place a question comes from cannot be read here, and by the measurements it does not have to be.

**What the mini-redirector does instead.** 392 seconds of NcDavTray over the same shares, read from the server's access log: 475 requests, 284 of them a `PROPFIND` for a single name that was not there, 104 of those for `.git` and 104 for `HEAD`, each answered with a 404 of 351 bytes on average. It holds nothing about a name that is absent, so every one of the 284 reaches the server. Under this rule the first question for each of those names buys one listing and none of the rest costs anything, which is the first place where this mount is plainly cheaper than the one Windows ships.

**What can go wrong.** A program that opens a file whose name was looked for and not found somewhere else, in a directory nothing holds, is told the file is not there. No name burned in the four runs was ever found afterwards, but four runs are four, and `config` — one of the eight — is the kind of name a program could plausibly find one directory further on. Two things bound that: a directory that is held is never affected, because it answers out of its listing, and `--probes off` takes the rule out entirely. Where listings are not held at all, the setting that takes that layer out, a question about a single name goes to the server as it did before, because there is then nothing to answer it from. And the root has no directory around it and is answered as it always was.

**What this does not decide.** Not the width of reading ahead. Not what a run should report about the programs that probe it, which is [#85](https://github.com/ernolf/WinDAV/issues/85), and not the settings of any of them, which belong to whoever installed them.

Cost of reversal: small. A count of names in the layer that holds listings, and one branch in front of the listing [80](#80-a-question-about-a-single-name-is-settled-inside-the-mount-never-on-the-wire) buys.

Built in [#87](https://github.com/ernolf/WinDAV/pull/87): `_nowhere`, which counts per name how many directories it was missing from, and `_burned`, which holds the names that have reached the threshold, both in memory and both for as long as the mount; `NameOf`, `Nowhere` and `Burned` as the three ways into them; the branch in `DirectoryCache.GetAsync` that answers a burned name as absent before buying the listing [80](#80-a-question-about-a-single-name-is-settled-inside-the-mount-never-on-the-wire) would otherwise buy, and `AroundAsync`, dissolved in the process because `GetAsync` now carries the branch itself; and `--probes <directories>` with `WINDAV_PROBES`, defaulting to one and taking `off` like the three read-ahead options. Five tests cover the rule, the held directory, the name looked for nowhere else, a threshold of two, and `off`; 710 tests green. The live test the first formulation of this decision fell on — a file five levels deep opened by its full path with no window standing on the mount — finds the file, and costs exactly one `PROPFIND` for it.

## 82. What changed last is read ahead first

Two runs on 3 September 2026 doing the same work — open a folder of music in VLC, skip between tracks, then seek back and forth several times in a film — one with `--list-ahead off` and one as configured. Without reading ahead: 64 `PROPFIND`, 39 directories opened, 2 of them with no wait. With it: 158 `PROPFIND` over 142 addresses, 50 directories opened, 12 of them with no wait. The waiting on questions about a single name fell from 9.1 seconds to 4.6. Ninety-four extra requests bought ten extra instant opens, and 92 of the 142 directories listed were never opened by anybody in either run.

**The first opens that had to wait stayed where they were:** 37 of them totalling 7.6 seconds without, 38 totalling 8.2 seconds with. Not one directory somebody opened arrived sooner for having been read ahead — what reading ahead bought, it bought entirely through the twelve that were already there. It goes through the same gate as everything else, and that gate lets two requests out at a time; whether the 0.6 seconds of difference are the places it took or noise across 38 opens, the run does not say.

**What misses is not the volume but the order.** One round of reading ahead may make 32 requests, and what it does not get to is dropped rather than done later: where a directory has more children than a round carries, the order in the queue alone decides which of them are fetched. Below that ceiling it decides what arrives first — at two requests at a time and some 200 milliseconds each, a full round is a good three seconds long, and whoever opens a folder that sits at the back of it within that time has paid for it and waits all the same. Today entries are queued in the order the server delivers them, which is the order of their names, and the name of a folder says nothing about who opens it next.

**The time of the last change is already there.** Every `PROPFIND` this mount makes asks for `getlastmodified`, and it stands on every entry of a listing before anything is queued. Sorting by it costs no request, no memory that is not there anyway, and no round. It is the only improvement available here that costs nothing beyond the sort itself.

**Only siblings are compared.** Nextcloud passes a change upwards: `Propagator::propagateChange` sets the `mtime` of every parent directory to the greater of the two values. The last change of a folder there means "when something last happened anywhere below it" and not "when something last happened directly in it". Across a whole tree that would be useless, because every folder above a change looks fresh and the root is always the freshest of all. But only the children of one directory are ever compared with each other, and there that is exactly the right answer: of 28 folders side by side, the interesting one is the one something last happened under, however deep.

**Where nothing is passed upwards the figure is weaker and still not wrong.** A server without that propagation reports, for a directory, when an entry was last created or deleted in it; that is a weaker signal, not a false one. And where no time comes for a directory at all, the order the server delivered stands. The rule must never depend on the figure being there, and it sorts what has none to the end rather than leaving it out.

**No second key.** The ETag lies just as freely alongside and carries nothing here: it says that something is different, never when. Two ETags can be compared but not ordered, and an order is precisely what is wanted.

**What can go wrong.** In a tree where nothing has changed for years every child carries the same time; there the rule sorts by nothing and is neither better nor worse than today. Whoever goes straight into an old archive is not served by it — it orders by what the tree last did, not by what a person intends. And it changes nothing about the volume: 92 needless listings stay 92, they merely move to the back. That is [83](#83-calibrate-sets-the-width-of-reading-ahead-it-does-not-switch-it-off).

**What will prove it, and that it is not proven yet.** Whether "changed last" also means "opened next" is not answered by any measurement so far; the 15:05 run has 17 directories with more than one child read ahead and 135 children under them, but not their times, and they could not be obtained after the fact. The proof therefore comes from the next run and is the same figure as before: how many directories were already there at their first open, today 12 of 50, at the same number of requests. If it rises the key carries; if it stands still it was the wrong one.

**What this does not decide.** Not how many directories a round may fetch, which is [83](#83-calibrate-sets-the-width-of-reading-ahead-it-does-not-switch-it-off). Not the depth, which is one and stays one. Not whether a held listing still holds, which is [76](#76-listings-are-kept-an-etag-says-whether-they-still-hold-and-f5-throws-them-away) by way of the ETag, the one thing that is deliberately not the key here.

Cost of reversal: small. A sort before the queueing in `DirectoryCache.Queue`, and nothing else.

Built in [#90](https://github.com/ernolf/WinDAV/pull/90): `DirectoryCache.Queue` collects the children it wants and queues them by `LastModified`, newest first. The order is stable, so children of the same age keep the order the server gave and a tree where nothing has changed behaves exactly as it did before; a child the store gives no time for goes to the end of the round rather than out of it. No new option, no extra request, one method touched. Four tests, each with room for exactly one request behind the listing, cover the four rules: the directory changed five minutes ago is fetched ahead of a year-old one that would come first by name; three of the same age fall back on the order the server gave; a directory the store gives no time for loses to a year-old one; and one with no time is still read ahead where there is room. The test store gained a time per directory and hands its listings over sorted by name. The proof from the next run is still outstanding.

## 83. `calibrate` sets the width of reading ahead, it does not switch it off

The ceiling is already there. `--list-ahead-requests` defaults to 32 because the account measured for [#27](https://github.com/ernolf/WinDAV/issues/27) has no directory with more than 28 subdirectories; it counts requests and never entries, because the width of a directory costs about 0.7 milliseconds an entry and a request costs about 160. It applies per round, and a round is what one listing somebody waited for sets off: what it does not get to is dropped rather than carried over, because the person has moved on by then.

**The default stays a number and does not become a measurement.** A mount that behaves differently depending on whether somebody measured beforehand is unpredictable for whoever never measures, and that is most people. The default must therefore hurt nobody on a server nothing is known about, and 32 does that: a directory with 32 subdirectories costs 32 requests read ahead, some five seconds of CPU on the server, spread over the time somebody is reading anyway. It is the same order of magnitude a person with a file manager produces without any reading ahead, only earlier.

**`calibrate` moves the number, it does not decide it.** [#43](https://github.com/ernolf/WinDAV/issues/43) measures at the server where it stops getting faster, and writes the result with its date against the server rather than the mount. Where that knee sits low, reading ahead that claims the same places at the gate is dearer for whoever is waiting, and the round gets narrower; where it sits high the round gets wider. A number set by hand beats the measured one, as everywhere else.

**Nothing switches itself off.** `--list-ahead off` is there for whoever wants it, and it is what the measurement behind this decision rests on. But a measurement that switched it off by itself would take the mount's one acceleration away exactly where a listing takes longest, and leave whoever is waiting to pay for every single one. The narrowest measured value is one request a round, and that is still the directory that gets opened next — by [82](#82-what-changed-last-is-read-ahead-first) it is the one with the best prospect of that, rather than the one with the first name.

**What `calibrate` does not set.** Not the depth: it is one because nobody is looking a level further down, and that hangs on the window that is open, not on the server. Not how many listings are held: that hangs on the account and on the memory of the machine. Not the threshold for probes: that hangs on the programs running on the machine, and its evidence is [#85](https://github.com/ernolf/WinDAV/issues/85).

**What can go wrong.** A measured number goes stale because a server changes; it therefore carries the date it was found on and can be found again. A measurement that falls in a quiet minute caps too wide, and one in a busy minute too narrow; neither is worse than the number that is guessed today, and both are visible, because `calibrate` prints what it found.

**What this does not decide.** Not how the measuring is done and how many requests may be in flight, which is [#43](https://github.com/ernolf/WinDAV/issues/43) and [75](#75-the-read-path-read-ahead-keep-attributes-briefly-and-let-the-server-set-the-width). Not the order, which is [82](#82-what-changed-last-is-read-ahead-first).

Cost of reversal: small. One more value `calibrate` writes, and one switch it leaves alone while writing it.

Not built. Recorded in [#89](https://github.com/ernolf/WinDAV/issues/89).

## 84. The mount says who walked it, and what the shell has registered

A run on 3 September 2026 with reading ahead switched off, 134 seconds, one Explorer window walked through four folders and then left alone: 598 questions about a single name, 243 of them answered as absent, 228 of those about `.git` and `HEAD`, against 32 directories listed and 87 requests. Two programs produced that and the mount names neither. One asks for `.git` and `HEAD` in every folder the window passes; the other crawled from `/[Public]Shares` into every leaf at 13:07:55, sixteen seconds, one level at a time, 200 to 450 milliseconds each, and carried no question about a single name at all. Whoever reads the log afterwards can see both and can only guess who they are, and the guess is what the whitelist in TortoiseGit disproved: it took the probes from 246 to 31 and left the crawl standing.

**Where the process is to be had, and where it is not.** WinFsp hands over who asked: `FspFileSystemOperationProcessId`, `FileSystemBase.GetOperationProcessId` in the binding this mount uses, zero when there is nothing to hand over. Its own documentation says where it holds — *valid only during Create, Open and Rename requests when the target exists* — and that one sentence decides the whole shape of this. A directory somebody opens is an `Open` on something that exists, so a crawl can be named outright, by name and id. A question about `.git` in a folder that has none is a `GetSecurityByName` about a name that is not there, and there is no id to be had for it, ever. [#85](https://github.com/ernolf/WinDAV/issues/85) sets process attribution aside as useless because every overlay handler runs inside `explorer.exe`; that is right inside `explorer.exe` and only there. It says nothing about whether the program that walks the tree is `explorer.exe` in the first place, and that is the open question the crawl left behind.

**So the report is in three parts, and each answers what the part before it cannot.** Who opened what, taken at `Open`: the program by name and id, how many entries, how many of them directories, and what they waited altogether. What was asked for and never found, taken from the bookkeeping that is already there: the name, how often the answer was that there is nothing there, and how many listings those answers bought. And what the shell has registered, read from the registry: the overlay handlers, because a probe carries no id and the list of what is installed is the only thing left that names it.

**No list of probe names is kept.** Decision [81](#81-a-name-not-found-elsewhere-buys-no-listing) already counts every name that was looked for in directory after directory and found in none of them — it is what `--probes` decides on — so the report reads that and adds nothing to maintain. A built-in list of `.git`, `HEAD` and `desktop.ini` is out of date the moment a program nobody thought of arrives; the bookkeeping found `VIDEO_TS` without anybody naming it first. The twenty dearest are printed and the rest are counted in one line, so that a program probing a thousand different names cannot turn the report into the log.

**It is written by the mount when the mount comes down, not by a command of its own.** Two of the three parts exist only inside the running process and nothing outside can ask it anything: the channel to a running mount is [#45](https://github.com/ernolf/WinDAV/issues/45) and is not built. A command would therefore answer the third part alone, which is the part a person can read out of the registry anyway. It goes into the log at information level, which is on by default and which `--log off` silences like everything else — a report that has to be switched on first is missing on the day it is wanted, and this one costs a few dozen lines once per mount.

**The registry half is read the way Windows reads it.** The overlay handlers under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers` and the same key under `HKCU`, sorted ordinally rather than by culture, because the leading spaces vendors pad their key names with are exactly what the sort is for and a culture-aware comparison weighs them differently. Each name holds a CLSID, the CLSID gives the module under `Classes\CLSID\{...}\InprocServer32`, and the module gives the vendor out of its own version information. Windows loads the first fifteen and ignores the rest, so the report marks where that line falls: a handler below it costs nothing and is not worth reading as a suspect. Nothing here is guessed — the path of a DLL names the program that installed it.

**The mount never writes into any of it.** An overlay handler belongs to the program that installed it, it is loaded once per CLSID into `explorer.exe` for every drive at once, and unregistering or renaming one changes what happens on the local disk as much as on this mount. There is no scope for a volume and there is no version of this that is polite. The report says which program and what it costs; the change is the user's to make, in that program's own settings, and where that setting is, is documentation rather than code.

**What can go wrong.** A mount that is killed rather than ended writes no report, and Ctrl+C is the ordinary way out. A process that is gone before its id is looked up has no name, so the name is taken during the `Open` and not at the end. Ids are reused by Windows, and over a run of hours a line can name two programs; the count is then wrong in a way the report cannot see, which is an argument for reading a report of a measured run rather than of a week. A 32-bit handler registers its module under `WOW6432Node`, and one that is registered per user registers it under `HKCU`; both are read, and a module that is not where its CLSID says it is is reported as missing rather than left out.

**What this does not decide.** Not the threshold at which a name counts as a probe, which is `--probes` and decision [81](#81-a-name-not-found-elsewhere-buys-no-listing). Not how a running mount is reached, which is [#45](https://github.com/ernolf/WinDAV/issues/45). Not what a person should set in TortoiseGit, which belongs in a wiki page and not in the program. Not the idle poll — 45 opens and 10 listings in 93 seconds with nobody touching the window — which this report will name for the first time and which is an issue of its own after that.

Cost of reversal: small. One reader for the registry, one counter at `Open`, one figure more in bookkeeping that already exists, and one block written where the mount already writes that it is coming down.

Built in [#91](https://github.com/ernolf/WinDAV/pull/91): `OpenTally` counts per process the opens, how many of them were directories and what they waited in this file system's own `Open`; `DirectoryCache.Absences()` gives, per name, how often the answer was that there is nothing there and how many listings those answers bought; `ShellOverlays` reads the overlay handlers from HKLM and HKCU, sorts them ordinally the way Windows sorts them and resolves each CLSID through the 64- and the 32-bit view of `InprocServer32`; `MountReport` builds the block from all three, which `WinDavFileSystem` writes at information level when the mount comes down. The originating process is asked for in exactly one place, in `Open`, and through a seam that answers 0 where WinFsp's native library cannot be loaded — without it every test on a runner with no driver would die. A managed handler is reported under the assembly from `CodeBase` and not under the `mscoree.dll` shim that would otherwise give it Microsoft's name; one registered by its bare file name is reported as that rather than as missing, because the search path that resolves it belongs to the process that loads it and not to this one. Two runs on 04.09. match the log line for line, and the attribution resolves down to the single instance, with no `unknown` line. The idle poll did not appear in them: with a folder open, 54 seconds passed without a single line. It has to be provoked deliberately before it becomes an issue of its own.