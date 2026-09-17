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
- [74. Logging: five levels, four areas, and the loud ones stop by themselves](#74-logging-five-levels-four-areas-and-the-loud-ones-stop-by-themselves)
- [75. The read path: read ahead, keep attributes for seconds, measure the width](#75-the-read-path-read-ahead-keep-attributes-for-seconds-measure-the-width)
- [76. Listings are held, and a collection ETag says whether they still hold](#76-listings-are-held-and-a-collection-etag-says-whether-they-still-hold)
- [77. A held listing also answers what is not in it](#77-a-held-listing-also-answers-what-is-not-in-it)
- [78. A listing that has run out is fetched again when a name in it is asked for](#78-a-listing-that-has-run-out-is-fetched-again-when-a-name-in-it-is-asked-for)
- [79. A request that is already in flight is waited for instead of sent again](#79-a-request-that-is-already-in-flight-is-waited-for-instead-of-sent-again)
- [80. A question about a single name is answered inside the mount, not on the wire](#80-a-question-about-a-single-name-is-answered-inside-the-mount-not-on-the-wire)
- [81. A name that is missing everywhere buys no listing](#81-a-name-that-is-missing-everywhere-buys-no-listing)
- [82. What changed last is read ahead first](#82-what-changed-last-is-read-ahead-first)
- [83. calibrate sets the width of reading ahead, it does not switch it off](#83-calibrate-sets-the-width-of-reading-ahead-it-does-not-switch-it-off)
- [84. The mount reports who walked it and what the shell has registered](#84-the-mount-reports-who-walked-it-and-what-the-shell-has-registered)
- [85. The mount says the case matters, because it does](#85-the-mount-says-the-case-matters-because-it-does)
- [86. A write is finished when the server has it](#86-a-write-is-finished-when-the-server-has-it)
- [87. The conditions of a write ride on the assembling MOVE](#87-the-conditions-of-a-write-ride-on-the-assembling-move)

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

`.gitattributes` sets `* text=auto eol=lf`, `.editorconfig` agrees. The repository therefore stores LF without exception.

The reason is the format gate: `dotnet format --verify-no-changes` has to give the same answer on a Windows agent and a Linux one, and a per-platform working tree would make that gate depend on where it ran.

Two kinds of file are still checked out CRLF. `.cmd` and the PowerShell extensions, because the interpreter reads them wrongly otherwise. `packages.lock.json`, because `dotnet restore` writes it with CRLF on Windows, and a file a tool rewrites at every run belongs in the working tree the way that tool writes it. `eol` decides only what checkout writes, never the blob.

Cost of reversal: one renormalising commit across the tree. Cheap now, ugly later.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)). The line for the lock files came in [#69](https://github.com/ernolf/WinDAV/pull/69).

## 12. GPL-3.0-or-later, REUSE, DCO

The licence is GPL-3.0-or-later, matching NcDavTray and compatible with WinFsp's GPLv3. Compliance follows the REUSE specification: every source file carries an SPDX header, `REUSE.toml` covers the files that cannot, and the licence text lives in `LICENSES/`. Contributions are signed off (DCO), not copyright-assigned.

Cost of reversal: relicensing needs the agreement of every contributor. Effectively irreversible, which is the intent.

In the tree from the start, before pull requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); the sign-off hook came in [`1f14c4c`](https://github.com/ernolf/WinDAV/commit/1f14c4c4bbbb3a78640a1e96efb2be827a330a4c).

## 13. WinFsp as the file system host

The mount is provided by WinFsp through its official .NET bindings, referenced as a NuGet package ([56](#56-winfsp-is-referenced-as-a-nuget-binding-the-driver-is-a-minimum-requirement)).

The alternative, the Windows Projected File System, is read-heavy by design and does not give a general read/write network drive. Writing a kernel-mode redirector is out of scope for this project.

WinFsp is GPLv3, so the licence choice in [12](#12-gpl-30-or-later-reuse-dco) and this one are one decision, not two. Mounting costs no administrator rights; the driver's installer needs them once.

Cost of reversal: `WinDav.Fs` is the only project that would change, which is why it is its own project.

Built in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 14. xunit.v3 on Microsoft.Testing.Platform

Tests are xunit.v3 and run on Microsoft.Testing.Platform rather than VSTest; the `test.runner` key in `global.json` selects the runner repository-wide. This is not a preference — the .NET 10 SDK refuses to start a project for that platform through the VSTest target.

The VSTest-era companions fall away with it: no `Microsoft.NET.Test.Sdk`, no `xunit.runner.visualstudio`, no `coverlet.collector`. A test project is its own executable, coverage comes from `Microsoft.Testing.Extensions.CodeCoverage`, and the invocation is `dotnet test --solution WinDAV.slnx`. The Test Explorer in Visual Studio needs Microsoft Testing Platform support enabled in its options.

A run with no tests exits 8 rather than 0. That is left as is: the test gate cannot pass by being empty.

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

Superseded by [87](#87-the-conditions-of-a-write-ride-on-the-assembling-move): the conditions ride on the assembling MOVE, only the first two cases still fall back, and a chunked upload returns an entity tag.

Built in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 35. A chunk is read into a borrowed buffer

Every chunk goes out as a `MemoryStream` over a buffer from `ArrayPool<byte>.Shared`. An upload therefore holds one chunk in memory.

It would not work without the copy: `StreamPayload.TryComputeLength` reports a length only for seekable streams, and a PUT without `Content-Length` is not one. A window onto the source stream that claims `CanSeek` without being able to honour it breaks on the first retry by `HttpClient`.

From that follows an upper bound of 100 MB per chunk, which the documentation does not know — it allows five gigabytes. The bound is the measure of what an upload costs at most, and at the permitted 10000 chunks it covers close to a terabyte of file. Above that the write is refused, not guessed at.

Cost of reversal: the bound is a constant. Getting rid of the buffer itself would mean building a stream that can report a length without being seekable — a change to `StreamPayload`, not to the provider.

Superseded by [87](#87-the-conditions-of-a-write-ride-on-the-assembling-move): a chunk reads its own stretch of the file through a window that can say its length and seeks within its stretch, so an upload holds no chunk in memory, and a chunk is as large as the server states, up to the five gigabytes the protocol allows.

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

No timeout on the `HttpClient`. It covers reading the response body as well, so it would cut off a large download for taking long. Bounding happens through the caller's token; for connecting alone, `ConnectTimeout` is 30 seconds.

No redirects. MOVE and COPY carry their destination in a header that nobody rewrites on the way. Followed silently, the request would write to the old server while the response came from the new one. A move is reported once and the address changed once.

Basic immediately, not on challenge. Challenge-response costs a 401 per request, and a server that answers unauthenticated requests with 404 never learns who is asking.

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

The interface that starts a login does not open the default browser without a word. It offers the installed browsers for selection, with the default preselected, and hands out the address for copying.

The reason is the login itself. Someone already signed in to the right account in another browser grants access there with one click instead of walking through the whole login, second factor included, in the default browser. Someone who wants to sign in as somebody else needs a private window; a second machine or a phone is the same case, and both are reached only through the copied address.

Nothing changes for the layers: `LoginFlowClient` supplies the address and waits ([50](#50-the-browser-is-not-opened-in-the-vendor-layer)). The choice belongs to `WinDav.Cli` and to the later interface. The command line satisfies it by printing the address and opening the default browser.

Cost of reversal: none for the layers below.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

The counterparts in NcDavTray are [`Get-InstalledBrowsers`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-InstalledBrowsers.ps1) and [`Open-UrlInBrowser`](https://github.com/ernolf/NcDavTray/blob/main/modules/Open-UrlInBrowser.ps1).

## 54. An account is a login name with its password

The login flow hands out a name and a password. That one name goes to both places, into the DAV path and into the authentication.

It has to: Nextcloud stores the login name of the granting session in the app password's record and rejects the token under any other spelling (`App token login name does not match`). For the path the spelling makes no difference — user id and email address reach the same files.

That NcDavTray recognises the same account under two spellings and switches both together is not carried over. The reason for that logic lies in the Microsoft mini-redirector, which keeps one session per [server identity](https://github.com/ernolf/NcDavTray/wiki/Server-identities) and counts two spellings as two identities. WinDAV mounts through WinFsp and does not know that limit.

The user id from OCS keeps a purpose: it says which account a login belongs to, and it allows merging two entries of the same account later. It is not needed for mounting. This supersedes the reasoning in [49](#49-the-user-id-is-asked-for-not-inferred-from-the-login); the decision itself stands.

Cost of reversal: low. A later unification builds on this and takes nothing back.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

The counterparts in NcDavTray are [`Confirm-LoginNameSwitch`](https://github.com/ernolf/NcDavTray/blob/main/modules/Confirm-LoginNameSwitch.ps1) and [`Switch-AccountLoginName`](https://github.com/ernolf/NcDavTray/blob/main/modules/Switch-AccountLoginName.ps1).

## 55. Hrefs are decoded and compared segment by segment

`DavPath.FromHref` compares base and href not as strings but segment by segment and in decoded form.

The occasion was a login name with an `@` in it. This program writes the segment percent-encoded, the server writes it back undecoded in the multistatus; comparing the written forms took one collection for two. Request and answer were both correct, and every listing ended in `Protocol` all the same.

The segment-wise comparison fixes a second fault along the way: a `StartsWith` over the whole path takes `/files/annabel` for something below `/files/anna` and returns `bel` as the name. A segment ends where it ends.

Cost of reversal: none. It is the only place that touches encoding at all.

Built in [#15](https://github.com/ernolf/WinDAV/pull/15).

## 56. WinFsp is referenced as a NuGet binding; the driver is a minimum requirement

The managed binding comes as a `PackageReference` on `winfsp.net` and is therefore pinned in `packages.lock.json`. The alternative, a `Reference` with a `HintPath` into the driver's installation directory, is rejected: it ties building to an installed driver, forces CI to install an MSI for it, and makes the version of the binding whatever happens to lie on the machine.

The driver itself comes from the MSI either way. The binding loads it through `LoadLibraryW` and, if that fails, through `InstallDir` from the registry. Building works without the MSI, mounting never does.

Which versions go together is checked by `Api.CheckVersion()`: the major number has to match, and the minor number of the binding must not exceed that of the driver. Otherwise the static constructor throws before anything is mounted. From that follows the shape of the system requirement — WinDAV requires WinFsp **from** a version onwards, not a particular one — and the binding is chosen as low as suffices.

Cost of reversal: low to build, expensive in consequence. Raising the binding is one line and a `dotnet restore`; it raises the minimum requirement for every user at the same time.

Built in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 57. A mount is a network drive but can appear as a local disk

`FileSystemHost.Prefix` decides what Windows files a mount as. Set, the drive appears under "Network locations" and counts as a network drive; empty, it appears under "Devices and drives" and counts as a local disk. Both were seen in the spike ([13](#13-winfsp-as-the-file-system-host)), both cost one line.

The default is the network drive, because it is the truth about the thing: the data sits on a server, and programs that lock or buffer differently over a network should be able to do so. On top of that comes the UNC path `\server\share`, reachable without a drive letter.

The local disk stays available as a switch. That is not a workaround but a capability: the Microsoft WebClient cannot do it, because it only knows network drives. Whoever has an application that balks at network paths switches over and gets a disk.

Cost of reversal: one property on the host. It is set at mount time and not touched afterwards.

Built in [#16](https://github.com/ernolf/WinDAV/pull/16) and [#17](https://github.com/ernolf/WinDAV/pull/17).

## 58. The name and the icon of a mount belong to the user

Every mount carries a name, prefilled with `loginname@server` for the root of a server and otherwise with the name of the folder, overwritable at any time.

The icon is a choice of three, for each mount separately: the standard icon for network drives, which comes about by writing nothing; the favicon of the server, which makes the instance recognisable in Explorer and is the default because it comes about without any action; or an icon of choice, from a collection WinDAV ships or as one's own `.ico`. An own file is copied to where the favicons live, so that the value in the registry points at a path that belongs to the mount and not at a folder that may be empty tomorrow.

Writing happens in two places in the registry: the name as `_LabelFromReg` under `MountPoints2\##server#path`, the icon as `"<path>.ico, 0"` under `Applications\Explorer.exe\Drives\<X>\DefaultIcon`. Explorer caches the two views separately, which is why both are re-applied periodically rather than written once. The procedure comes from NcDavTray and is taken from there; the only new part is that there is something to choose for the icon.

Open: the collection — what is in it and under which licence. A collection whose provenance cannot be shown does not go into the repository.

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

Windows wants two numbers for a drive, and an account without a quota has only one of them. RFC 4331 foresaw nothing for that case: `quota-available-bytes` and `quota-used-bytes` are a number of bytes, and a number is never negative. Nextcloud answers `-1`, `-2` or `-3` all the same — not computed, unknown, no quota. All three are read as absence, the way the epoch is for `DAV:creationdate` ([63](#63-a-date-on-the-epoch-counts-as-not-stated)).

Free is what the server says, otherwise `Headroom`; total is free plus used, where a missing used enters the sum as zero. `Headroom` is the former constant `Capacity` in a new role: it was the whole drive, it is now the space above what is used.

Extrapolating a total from what is used would name a limit the server never gave. A drive that answers a question about its own size with an error looks broken, so `GetVolumeInfo` catches an arithmetic failure and shows the headroom view instead of passing it on.

Cost of reversal: low. The rule is three lines in `GetVolumeInfo`; reading the two properties is untouched by it.

Built in [#19](https://github.com/ernolf/WinDAV/pull/19).

## 65. Name and icon are written, re-applied and taken away again

Decision [58](#58-the-name-and-the-icon-of-a-mount-belong-to-the-user) fixes what Explorer should show; this is how. The procedure is NcDavTray's, narrowed in three places.

It lives in `WinDav.Fs`, without a project of its own: not a file system, but part of what a mount presents to the outside, and it dies with the mount.

Everything that describes the mount is taken away again. The MountPoints2 key stands for this one mount and goes entirely, including the `_LabelFromDesktopINI` Explorer writes there itself. `Drives\<X>` hangs off the drive letter, which outlives the mount: there only the `DefaultIcon` subkey goes, and the letter with it only if nothing is left in it.

One key name is looked for, not three. In NcDavTray the mount hangs off the Windows redirector, so it must try the `DavWWWRoot` form and a sibling with a trailing `#` as well; with WinFsp, Explorer forms the name from the UNC prefix WinDAV sets itself.

`Ensure` reads before it writes and tells the shell something only when something was actually written — the writing would be cheap, a `SHChangeNotify` every five seconds would not. A registry that cannot be written still leaves a working drive under the name Windows gave it, so `UnauthorizedAccessException`, `SecurityException` and `IOException` are caught and the next tick tries again. The constructor takes a prefix under `HKCU`, so a test run writes under a key of its own rather than into the shell of whoever started it.

Copying the chosen icon is still missing; `--icon` takes the path as it stands, made absolute. The copying belongs in the slice that brings the choice.

Cost of reversal: none for the mount. If the whole thing goes, the drive is called what Windows calls it again.

Built in [#20](https://github.com/ernolf/WinDAV/pull/20). The counterparts in NcDavTray are [`Apply-WebDavBranding`](https://github.com/ernolf/NcDavTray/blob/main/modules/Apply-WebDavBranding.ps1) and [`Remove-DriveIconHKCU`](https://github.com/ernolf/NcDavTray/blob/main/modules/Remove-DriveIconHKCU.ps1).

## 66. A store that feels like a sync client without being one

[Scope](https://github.com/ernolf/WinDAV/wiki/Scope#5-what-windav-is-not) says "no sync client", and that stands. What was missing beside it is the promise that makes a mounted drive usable at all: browsing does not wait, and a large file does not go over the wire twice. Both are caching, not synchronising.

The line that separates the two is that nothing survives a restart. Then there is nothing that can drift apart and nothing to reconcile — no conflict folder, no second truth. What lies on the disk is an appendage of the running mount and is cleared away with it ([61](#61-a-mount-lives-as-long-as-the-command-that-holds-it)).

The metadata store holds what the directories contain, filled by a background traversal with `PROPFIND` and `Depth: 1` and kept current by `notify_push`; a whole account in one go is not possible, because most servers refuse `Depth: infinity`. The content cache holds what has been read once, for as long as the mount lives — the WebClient discards its copy so early that a resumed playback fetches the whole file again. Pinning is the same thing brought forward: it fetches now instead of at first access and protects against being given up again.

All of it lives under `%LOCALAPPDATA%` and not next to the configuration, because a roaming profile does not carry a file store over the network.

Rejected: the Cloud Files API, which gives the OneDrive client its placeholders and its status column. It presupposes a real local folder managed by a synchronisation engine, not a mounted file system.

Cost of reversal: low, as long as the line holds. Only the step beyond it gets expensive: what survives a restart has to be reconciled at start, and from there on it is a sync client.

Not yet built. The directory read-ahead is [#27](https://github.com/ernolf/WinDAV/issues/27), the invalidation [#42](https://github.com/ernolf/WinDAV/issues/42), the content cache with pinning [#47](https://github.com/ernolf/WinDAV/issues/47).

## 67. One interface, and in the same product

Up to this point the interface was planned as NcDavTray 3, coming alongside. It comes as part of WinDAV instead.

The reason is what a user has to install. Today that is WinFsp and WinDAV, already one more than one likes to explain; a third program that exists only to operate the second is not worth one.

It costs nothing in substance. The experience from NcDavTray has long been in the project, and what is decided is where the operating surface lives, not what it can do. Still no PowerShell code carries over, see [Scope](https://github.com/ernolf/WinDAV/wiki/Scope#5-what-windav-is-not).

Deselectable in the installer, for whoever puts the CLI under their own scripts, on a server or in a session without a desktop. That is the point at which it shows whether the CLI really is the contract it is meant to be: what the interface can do, the CLI must be able to do too, or the deselection is a trap.

Expressly not decided here: whether the interface uses the core directly or talks to a running service over the named pipe from [#45](https://github.com/ernolf/WinDAV/issues/45). That hangs on the question "service or user agent" ([#44](https://github.com/ernolf/WinDAV/issues/44)) and is decided together with it.

Cost of reversal: low and purely external. Both are separate executables over the same core; whether they come from one installer or two changes not a line in them.

Not built yet, tracked in [#48](https://github.com/ernolf/WinDAV/issues/48).

## 68. Two secret stores behind one seam, DPAPI first

`ISecretStore` gets two implementations: a file store over DPAPI and, later, the Windows Credential Manager. Both behind the same seam, DPAPI first.

The order follows from testability. The DPAPI store is a directory with one file per secret and takes its path in the constructor, so a test runs it against a throwaway directory. The Credential Manager cannot do that: it is a service visible across processes with a flat namespace, and a test against it writes into the store that holds the real secrets of the signed-in user. The reason that stood on `ISecretStore` — that the Credential Manager needs a Windows target framework this project does not have — was wrong and is corrected along the way: `CredWriteW` and `CredReadW` are ordinary calls into `advapi32.dll` and are reachable through P/Invoke from `net10.0`.

The secret lives apart from the configuration, under `%LOCALAPPDATA%\windav\secrets\<ref>.bin`, while `config.json` stays under `%APPDATA%\windav\`. DPAPI encrypts against a master key that roams only with a roaming profile, so a blob roaming beside the configuration would be a file that only looks as if it were there. Whoever needs roaming secrets gets them from the Credential Manager with `CRED_PERSIST_ENTERPRISE`, which is what the second store exists for.

The reference is the identifier of the account and the store checks it, so `SecretRef` does not become a second namespace with rules of its own. Because the reference becomes a file name, the DPAPI store accepts only letters, digits, dot, hyphen, underscore and the at sign, and refuses everything else instead of substituting: a reference silently rewritten does not find its secret again.

Rejected: a master password of our own with a home-built derivation. DPAPI is the service that already has one.

Cost of reversal: low. Changing the store is one line when building the program plus a migration of the existing secrets, which an account can also accomplish by signing in once more.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22).

## 69. What a login issued is handed back when it is removed

`account remove` deletes the app password on the server as well, not only in the local store; the call is `DELETE ocs/v2.php/core/apppassword`, authenticated with exactly that password. An app password issued through Login Flow v2 was created by this program, is delivered exactly once and can never be made visible again. If it stays, the user collects entries under "Devices & sessions" that mean nothing any more and that only manual work removes.

Only what was issued here is handed back; `IssuedHere` on the account records it. A password the user typed in with `--user` is theirs — they may have entered it in a second program — and revoking it unasked would take away something this program did not produce. For a typed one there is therefore a question defaulting to no, and where the input comes from a file or a pipe, end of input counts as no.

The revocation happens before the configuration is written, because the request authenticates with the secret itself, under the login name from [54](#54-an-account-is-a-login-name-with-its-password). The local secret is deleted last.

A server that refuses does not hold up the removal. An account has to be removable even when the server is switched off, moved or unreachable, or an entry can only be got rid of by editing the configuration file. So the removal goes through, one line on the error channel names the server and the place in the web interface, and the return value stays 0.

If another account of the same server uses the same password, nothing is revoked and the other account is named. The comparison stays within one server, because a revocation there is no business of an account elsewhere.

Cost of reversal: low. One call in one place and one field in the configuration whose absence means `false`.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22). The counterpart in NcDavTray is [`Revoke-NcAppPassword`](https://github.com/ernolf/NcDavTray/blob/main/modules/Revoke-NcAppPassword.ps1).

## 70. An account is a server and a user, and its secret sits under a key of its own

Two things were wrong in the bookkeeping, and both show as soon as the same account is created twice.

The secret gets a key of its own. Until now `secretRef` equalled the identifier of the account, that is `user@server`: the file name in the secret store was then a text chosen by the user, it had to fit the character set from [68](#68-two-secret-stores-behind-one-seam-dpapi-first), it changed with a rename, and two accounts with the same derived identifier reached for the same file. From now on `secretRef` is a `Guid.NewGuid().ToString("N")`. Existing accounts keep their previous reference, because it is only looked up and never derived.

The identifier of the account stays a name. It is the argument of `account remove` and the value of `mount.account`, so it is typed. What is separated is identifier from secret, not identifier from account.

A second account for the same server and the same user is refused, host name and login name compared without regard to case. Two mounts of the same account are two mounts and not a second account. One gap remains: whoever creates the same account once under the email address and once under the short form, giving an `--id` of their own both times, gets past. Closing it would mean recording the canonical identifier from OCS — one more field in the schema for a case only reached on purpose.

The refusal comes after the handing back. In the login flow the user name is only known once the password has been issued, so the password just received is revoked and the refusal follows; a refusal before that would leave behind exactly what [69](#69-what-a-login-issued-is-handed-back-when-it-is-removed) abolishes.

Cost of reversal: low. The key is one line at creation, the refusal one check in one place.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22). The counterparts in NcDavTray are [`Get-AccountKey`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-AccountKey.ps1) and [`Get-MountIdentity`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-MountIdentity.ps1).

## 71. Four names for an account: uuid, id, userId, loginId

An account had one name for two jobs and an identifier that was meant to be its identity as well. Neither works out once a server allows two login spellings for the same person.

- `uuid` — the identity. Never invented, never changed. Everything that has to survive a rename points at this.
- `id` — the display name, derived from `loginId@host`, freely chosen with `--id`, unique without regard to case. The thing typed on the command line.
- `userId` — the canonical identifier of the user, from OCS. It goes into the DAV path.
- `loginId` — the spelling under which the app password is accepted. It goes into the authentication.

The split follows from the server. `remote.php/dav/files/<userId>` carries the canonical identifier, because that is what the folder structure on the server is called, while the authentication demands exactly the spelling the password was issued under and refuses every other one with `App token login name does not match`. [54](#54-an-account-is-a-login-name-with-its-password) resolved that contradiction by taking the login name for both; that was a stopgap and is superseded here, as is [49](#49-the-user-id-is-asked-for-not-inferred-from-the-login): the account is named after the login spelling, because that difference should stay visible.

Mounts point at the `uuid` and so survive a rename. On the command line the name is given and resolved at creation, and the `uuid` is shown and accepted as well, because a message about a missing account is only resolvable if the account can be looked up.

An account is recognised by host and `userId`. If the `loginId` is the same too, it is a real duplicate and is refused. If it differs, it is the same person through another door: WinDAV says so and asks whether the second account should be created anyway, defaulting to no, because both variants should stay visible rather than be defined away. On no, the app password just issued is handed back per [69](#69-what-a-login-issued-is-handed-back-when-it-is-removed).

`account unify`, which merges two accounts with the same `userId` on the same host, comes as a slice of its own; the mounts of the other move over, which works only because they point at the `uuid`. No migration and no version bump: there is no release, so no configuration in the world has the old shape.

Cost of reversal: moderate. Two more fields in the schema and one field with a different meaning; as long as nothing is released, changing any of it costs no more than creating the accounts again.

Built in [#22](https://github.com/ernolf/WinDAV/pull/22). The field is called `uuid` and not `guid`, because `Guid` as the name of a public member trips CA1720 and the build lets no warning through; the value is a `System.Guid` in its usual spelling.

## 72. `mount` takes an account

Accounts have been in the configuration since [71](#71-four-names-for-an-account-uuid-id-userid-loginid), and no mount uses them; the `AccountConnector` sits finished and tested in the core with no caller. `windav mount --account <id|uuid>` brings the two together.

The account decides the storage, the mount decides the window. From the account come server, provider, `userId`, `loginId` and the credential; from the command line come `--path`, `--mount`, `--label`, `--icon`, `--prefix` and `--local`. `--account` therefore excludes the address, `--provider`, `--user` and `--anonymous`: such an option beside an account either says the same thing again, in which case it says nothing, or something else, in which case the account wins anyway.

The typed path stays. `windav mount <url> --user <name>` is the way to a server one looks at once and does not keep, and the only one that works without a configuration file. It now asks for the canonical identifier as well: until now it set `UserId` from whatever stood at `--user`, and after 71 that is the login spelling, from which the provider would build a DAV path that does not exist on the server. For Nextcloud storage OCS is therefore asked here too, with the same call `account add` uses, and the typed spelling goes into the authentication as `loginId`.

The account is found by the same rule as in `account remove`, the name first and then the `uuid` in every usual spelling. That rule moves into the core, onto `ClientConfiguration`, because two copies of a resolution rule are two rules as soon as one of them is touched. The `AccountConnector` gets a second door: connecting by account and path is now the procedure, and the way through the mount identifier looks both up and calls it — its lower half rather than a shortcut past it.

The name of the drive is formed only once the storage is settled, and from the canonical identifier rather than from what was typed, or the drive would be called something other than what the path says. [58](#58-the-name-and-the-icon-of-a-mount-belong-to-the-user) stands, only the moment changes.

`mount` writes nothing. A mount that remembers it exists is the next slice, and `account unify` from 71 belongs there too.

Cost of reversal: low. One option, a second entry into an existing class, and a shift in the moment the name is derived.

Built in [#23](https://github.com/ernolf/WinDAV/pull/23).

## 73. A mount that stays

Since [72](#72-mount-takes-an-account) `mount` takes an account and writes nothing, so the `mounts[]` branch that the validator checks and the `AccountConnector` can read is written by nothing. This slice closes that: `mount add`, `mount list`, `mount remove` and `windav mount <mount>`.

The first word after `mount` is read: `add`, `list` or `remove` is management; anything starting with `http://` or `https://` is an address as before; anything else is the name of a stored mount; if nothing is there, `--account` decides. Those three words are therefore refused as the name of a mount, and so is a name that looks like an address, because it could never be invoked again.

The name stands in front and not in an option: `mount add <mount> --account <account>`. An account and a mount are two namespaces, and two things on the same line both called `--id` cannot be told apart. The name of the mount thereby becomes mandatory instead of derived, because it is what the mount is invoked by afterwards, and it is one derivation rule fewer to know. In the file both fields are still called `id`, each in its own block, where it is unambiguous.

A stored mount holds what a typed one can: `label`, `iconPath`, `networkPrefix` and `local` join it, or a mount from the file would look different from the same mount by hand. In return it takes no options; `windav mount <mount>` reads everything from its line, and changes are made with `remove` and `add`. The mount point becomes optional, meaning the next free letter, which the file system settings and WinFsp can both do; both at once remains an error.

`mount add` asks no server: no network and no prompt, because the account already exists and everything else is text, so a mount can be written down even when the server is unreachable. What is checked is what can be checked without the network — that the account exists, that the name is free, that the icon file is there, that `--local` and `--prefix` do not stand side by side. `mount list` shows `ICON` as `none`, `set` or `missing`, like `CREDENTIAL` in `account list`, so an icon that has been moved in the meantime is visible there instead of showing up as a blank symbol on the drive.

`readOnly` gets no switch. Every mount is read-only at this stage anyway, and a switch that does nothing would be worse than a field nobody sets; it stays untouched until stage 3 makes a promise of it.

Cost of reversal: low. Four fields in a branch nothing wrote until this slice, three sub-verbs, and one rule about how the first word after `mount` is read.

Built in [#24](https://github.com/ernolf/WinDAV/pull/24). No schema change: `version` stays 1, four fields are added and none changes its meaning.

## 74. Logging: five levels, four areas, and the loud ones stop by themselves

WinDAV logs at five levels — `error`, `warn`, `info`, `debug`, `trace` — across four areas: `fs` for what WinFsp asks, `http` for the wire, `provider` for the layer between them, `cli` for everything that happens before a mount exists. The three lower levels are always on, because a mount runs unattended and nobody is watching when the fault occurs.

`debug` and `trace` are asked for per area and end by themselves: after 60 seconds unless another duration is given, and never beyond one hour or 16 MB. At the size limit recording stops instead of overwriting the earliest records, because those explain the rest.

Passwords and the `Authorization` header are redacted, paths and file names are not — they are what a reader is looking for. The seam is `ILogger` and the sink is our own code, with no hosting stack and no container.

Cost of reversal: moderate. The seam is cheap to remove, the file format is not, once a tool reads it.

Built in [#50](https://github.com/ernolf/WinDAV/pull/50), [#51](https://github.com/ernolf/WinDAV/pull/51) and [#52](https://github.com/ernolf/WinDAV/pull/52). `--log <level>` sets the floor, `off` included; `WINDAV_LOG`, `WINDAV_DEBUG`, `WINDAV_TRACE` and `WINDAV_FOR` do the same for a service that has no command line. Switching a mount that is already running waits on the pipe from [#45](https://github.com/ernolf/WinDAV/issues/45).

## 75. The read path: read ahead, keep attributes for seconds, measure the width

A WebDAV request costs a fixed round trip and a fixed amount of server CPU, whatever it carries. Asking for less therefore saves nothing, asking less often does. The read path follows from that.

The client reads ahead in eight-mebibyte pieces, in a window that belongs to the open handle. Only a read that continues the window extends it, a seek fetches nothing it skipped, and one ceiling over all windows together keeps twenty open files from becoming twenty windows of memory.

Attributes are kept for a few seconds, at the seam to the provider. `GetSecurityByName` and `Open` ask about the same path milliseconds apart, and a `Depth: 1` listing answers for every file in the directory as well. Seconds and not minutes, because other clients write to the same server.

How many requests may be in flight is measured rather than guessed, because nothing in WebDAV says how many cores stand behind a response. `windav calibrate` walks one, two, four and eight in flight and keeps the last width that was clearly better; until it is measured the width is two. A `423` or `503` lowers it at once and it is raised again slowly, because answering a refusal by trying harder is how a shared server ends up with a rule against the program.

Each of the three is settable and each can be switched off, so a report about a stale directory can be narrowed to the layer that caused it. Nothing is cached on disk and the write path is untouched.

Cost of reversal: low, and each part can be switched off at run time. The calibration report is the one part that is not free to change, once figures from other people's servers are written against its shape.

Built in [#60](https://github.com/ernolf/WinDAV/pull/60), the reading ahead, and [#65](https://github.com/ernolf/WinDAV/pull/65), the attributes. The calibration is tracked in [#43](https://github.com/ernolf/WinDAV/issues/43). Holding the listing itself is [76](#76-listings-are-held-and-a-collection-etag-says-whether-they-still-hold).

## 76. Listings are held, and a collection ETag says whether they still hold

WinFsp's own directory cache hangs on the file node and dies with the last handle rather than with the clock ([#64](https://github.com/ernolf/WinDAV/issues/64)), so a directory was fetched again every time somebody looked at it. Listings are therefore held where the attributes are held: at the seam to the provider, in memory, for as long as the process lives.

Whether a held listing still holds is answered by a collection ETag, one question per level. Nextcloud writes a fresh ETag into every ancestor of whatever changed, so one `Depth: 1` on an open directory says, for each child directory, whether anything below it has changed. That question rides on a request the mount is making anyway. A server that gives collections no ETag falls back to comparing the listing the response already carries, which costs no extra request and is never wrong.

F5 cannot be honoured literally. A refresh reaches the seam as an ordinary read of a directory, and WinFsp does not mark it as one. What a refresh gets is an answer proven current, at most as old as the interval — and the interval can be set to zero, which makes every look fetch.

After a listing, the child directories are fetched in the background, one level deep, behind everything a person is waiting for. `Depth: infinity` is not used, because Nextcloud forbids it and most servers do; Nextcloud's `folder-tree` is not used either, because every provider has to work.

Cost of reversal: low. It is one layer under the seam the attribute cache already occupies and can be switched off at run time. Expensive would be letting the prefetch be seen from outside: a log line or an option name turns an implementation detail into a contract.

**Amendment of 5 September 2026: that sentence covers promises, not `Debug`.** The option half of it fell with the pull request that built the decision — `--list-ahead`, `--list-ahead-requests` and `--listings` name the prefetch plainly. What makes something a contract is that it is on for people who never asked for it and can be built upon: an option name, a line at `Information` or above, a format a tool parses. A `Debug` line in one area is none of those. It is off until somebody asks for it, its wording is parsed by nothing, and it is switched on by whoever is debugging rather than by a mount that runs. The `provider` area may therefore record the prefetch: which round a request belongs to, where the round ended, and what it did not cost. Without it no statement about the prefetch can be proven, the proof of [82](#82-what-changed-last-is-read-ahead-first) included, now that a walk arms no round at all. Recorded in [#96](https://github.com/ernolf/WinDAV/issues/96).

Built in [#73](https://github.com/ernolf/WinDAV/pull/73): the held listings, the ETag round, the prefetch of one level, and `--list-ahead`, `--list-ahead-requests` and `--listings`, each taking `off`. Turning the polling around with `notify_push` is [#42](https://github.com/ernolf/WinDAV/issues/42). What a held listing says about the names that are not in it is [77](#77-a-held-listing-also-answers-what-is-not-in-it).

## 77. A held listing also answers what is not in it

A `PROPFIND` for a name that does not exist is a large part of what a mount is asked. Status caches look for `.git` and `HEAD` in every folder a window shows, media players look for their own files. None of it comes from this program, and neither caller can be talked out of it.

A listing says what is in a directory and just as plainly what is not. If `.git` is not among its entries, there is no `.git` there. That is the listing read the other way round rather than an inference on top of it, so it needs nothing of its own: no second lifetime, no second setting, no store of missing names.

Absence is trusted exactly as far as presence. Either the listing was fetched and absence was seen directly, or the parent's ETag had not moved, in which case a new `.git` would have moved it. Believing the two halves of one listing to different degrees is what would need justifying.

Names are compared ordinally. The server is case-sensitive, so a listing holding `foo.txt` proves that `FOO.TXT` is not there, and `404` is the right answer. Whether the mount ought to answer such a name from the entry it does hold is lookup and stays [#72](https://github.com/ernolf/WinDAV/issues/72).

A negative answer never costs a request: it comes from a listing that is current and from nowhere else.

Cost of reversal: negligible. One branch in one method, no interface changed, switched off by the same setting that switches off the holding it reads from.

Built in [#75](https://github.com/ernolf/WinDAV/pull/75): the branch in `DirectoryCache.GetAsync` that answers a name a held listing does not carry, the walk up to the nearest listing that still holds, and the mount listing its root at startup so the root is held from the first second. A name in a directory nothing has listed still reaches the server; that is [78](#78-a-listing-that-has-run-out-is-fetched-again-when-a-name-in-it-is-asked-for) and [80](#80-a-question-about-a-single-name-is-answered-inside-the-mount-not-on-the-wire).

## 78. A listing that has run out is fetched again when a name in it is asked for

Misses arrive in bursts, and a burst is shorter than the lifetime of a listing: dozens of questions within a few seconds fall on a handful of directories. Fetching those directories again costs a few requests instead of dozens, and a request is a round trip while the entries it returns cost a fraction of a millisecond each.

So a directory that was listed before, and whose listing has run out, is listed again when something asks about a name in it. A directory nothing has ever listed is not — that expense stays refused here, and it is [80](#80-a-question-about-a-single-name-is-answered-inside-the-mount-not-on-the-wire) that takes it up.

This overturns one sentence of [77](#77-a-held-listing-also-answers-what-is-not-in-it), which held that turning a single-name miss into a listing costs more than it saves. That was reasoned rather than counted. Everything else in 77 stands.

A longer lifetime would remove the same misses and is the wrong instrument. A lifetime is what presence is trusted for exactly as much as absence, so lengthening it means a window that reopens shows older entries and a file another client wrote stays invisible for longer. This refreshes what has run out instead of trusting it for longer, and only where something is asking.

Cost of reversal: negligible. One branch in the method 77 built.

Built in [#77](https://github.com/ernolf/WinDAV/pull/77): the walk in `DirectoryCache` stops at the nearest listing that is held rather than at the nearest one that still holds, and where that listing has run out it is fetched again through `ListAsync` before it is read for what it does not carry. The method that walks is `MissingAsync`, and `Holds` takes entries rather than a held record, so a listing just fetched answers the same question.

## 79. A request that is already in flight is waited for instead of sent again

When two callers ask the same question moments apart, the second pays for a second request — one that can go out while the first answer is already on the wire and then runs a full round trip of its own.

A fetch that is running is therefore joined instead of repeated. That holds in four places: the listing of a directory, the attributes of a single entry, the free space of the volume, and the round that reads ahead, which otherwise duplicates a listing somebody is waiting for. The record belongs at the entry of the fetch itself, not at the entry of the cache it fills.

Only what is in the air at this moment. An entry lives exactly as long as the fetch it stands for and is dropped when that fetch ends, whether it answers or throws. Nothing is trusted for longer than today and nothing more is kept.

A failure now reaches everyone who joined. That is the one behaviour that changes: before, the second caller had a request of its own and might have got through where the first did not. The fetch belongs to no single caller, so no caller's cancellation may reach it, and a fetch that hangs holds everyone waiting on it.

The key carries the whole question. A listing and a single entry on the same path are different questions, which is why the record sits in each layer rather than above them.

Cost of reversal: negligible. One dictionary per layer and one branch at the entry of each fetch; no interface changes.

Built in [#79](https://github.com/ernolf/WinDAV/pull/79): `InFlight`, one record per kind of question in each layer, joined at the entry of every fetch. The next level is queued outside the join, with the depth of whoever asked, so a caller that joins a shallower fetch keeps the read-ahead it came for.

## 80. A question about a single name is answered inside the mount, not on the wire

A directory is the unit the server is asked in. A `PROPFIND` with `Depth: 1` costs what a `Depth: 0` costs before it costs anything per entry, and it answers every name in that directory instead of one. Asking about a single name is therefore never the cheaper request, it is the same request buying less.

So where nothing held settles a name, the directory around it is listed and the answer comes out of that listing. The rule behind it is that nothing reaches the server past the store: the layers hold a copy of the metadata of what has been listed, every question about a name is put to that copy, and only the copy talks to the server, in listings. A layer that sends a question of its own is a hole in that copy, and it shows up as traffic, because the callers that ask about single names ask constantly and in bursts.

This gives up the rule [77](#77-a-held-listing-also-answers-what-is-not-in-it) set itself, that no request is made which would not have been made anyway. It is given up deliberately: the first name in a directory nobody has listed costs one request either way, and that request answers every further name in the same directory for as long as the listing holds.

Only the layer that holds listings can keep this. The store of single entries underneath remembers nothing about a name it was never told about, so it would buy a listing per name, which is worse than asking. Where listings are not held at all, a question about a single name goes to the server as before. What is in flight counts as held, because otherwise a question arriving between a listing coming back and being parsed would step past the fetch that is about to answer it.

Cost of reversal: small. One branch in the layer that holds listings, plus the lookup into what is in flight. Switching off the holding switches this off with it.

Built in [#82](https://github.com/ernolf/WinDAV/pull/82): the branch in `DirectoryCache.GetAsync` that lists the directory around a name; `NotFound` where that listing does not carry the name; `MissingAsync` counting a listing that is on its way as held, joined through `InFlight.Joined`; and `Holds` turned into `Find`, so what a listing carries is the answer rather than a yes. The root is left as it is, the one name that has no directory around it. Narrowed by [81](#81-a-name-that-is-missing-everywhere-buys-no-listing).

## 81. A name that is missing everywhere buys no listing

[80](#80-a-question-about-a-single-name-is-answered-inside-the-mount-not-on-the-wire) buys a listing for the first name asked about in a directory nothing has listed. Some names are never there at all: a status cache asks for `.git` in directory after directory, a player for its own resources, the shell for `Desktop.ini`. Those are the one case where 80 pays and gets nothing back.

Where a question falls does not tell a probe from an open. A file five levels deep, opened by its full path, arrives just as far below the nearest held listing as a probe does. The name does tell them apart: a probe is asked for in many directories and found in none, while a name somebody opens is asked for once and is there.

So a name missing from as many directories as `--probes` says is burned, and a question about it in a directory nothing has listed is answered as absent and buys no listing. A held directory answers out of its listing as before, burned name included, and every other name buys the listing around it, which is 80 unchanged. The default is one directory; anything higher is a guess until a mount can report which names it burned and what each of them cost, which is [#85](https://github.com/ernolf/WinDAV/issues/85).

The count is kept in memory for the life of the mount, and a name is taken out of it where something turns up at that path. Nothing goes to disk, a restart clears it, and relearning is free because probing programs probe constantly. It counts the directories a name was missing from and holds no answer about a path, so [77](#77-a-held-listing-also-answers-what-is-not-in-it) still holds.

The risk: a program looking for a burned name in a directory nothing has listed is told it is not there. A held directory is never affected, and `--probes off` removes the rule.

Cost of reversal: small. A count of names in the layer that holds listings, and one branch in front of the listing 80 buys.

Built in [#87](https://github.com/ernolf/WinDAV/pull/87): `_nowhere`, counting per name the directories it was missing from, and `_burned`, holding the names that reached the threshold, both in memory for the life of the mount; the branch in `DirectoryCache.GetAsync` that answers a burned name as absent before buying a listing, which dissolved `AroundAsync`; and `--probes <directories>` with `WINDAV_PROBES`. A name is taken out of both again where something turns up at that path, which is [#110](https://github.com/ernolf/WinDAV/issues/110): the burn was only ever added to, so a name burned in twenty other directories decided the one the file was in, and with writing that is a file the mount put there itself.

## 82. What changed last is read ahead first

Reading ahead makes a round of requests and drops whatever it does not get to. The order in which the children of a directory are queued therefore decides which of them are fetched at all, and that order was the order the server delivers, which is the order of the names. A name says nothing about who opens the directory next.

The time of the last change is already there. Every `PROPFIND` this mount makes asks for `getlastmodified`, and it stands on every entry before anything is queued. Sorting by it costs no request and no round.

Only siblings are compared. Nextcloud propagates the `mtime` of a change into every parent, so for a directory the figure means "when something last happened anywhere below it". Across a whole tree that is useless, because the root is always the freshest; among the children of one directory it is exactly the right answer. A server without that propagation reports when an entry was last created or deleted in the directory, which is a weaker signal and not a false one. Where no time comes at all, the order the server delivered stands and the child is sorted to the end, never left out.

The ETag is not a second key. It lies alongside just as freely but says only that something is different, never when; two ETags can be compared and not ordered.

This changes the order and not the volume. How many listings a round buys is [83](#83-calibrate-sets-the-width-of-reading-ahead-it-does-not-switch-it-off).

Cost of reversal: small. A sort before the queueing in `DirectoryCache.Queue`, and nothing else.

Built in [#90](https://github.com/ernolf/WinDAV/pull/90): `DirectoryCache.Queue` collects the children it wants and queues them by `LastModified`, newest first. The sort is stable, so children of the same age keep the order the server gave and an unchanged tree behaves as before; a child with no time goes to the end of the round rather than out of it. No new option, no extra request.

## 83. `calibrate` sets the width of reading ahead, it does not switch it off

`--list-ahead-requests` is a fixed default and stays one. A mount that behaves differently depending on whether somebody measured beforehand is unpredictable for everyone who never measures, which is most people. The default must therefore hurt nobody on a server nothing is known about, and 32 does not: a directory with 32 subdirectories costs 32 listings read ahead, spread over the time somebody is reading anyway — the same order of magnitude a file manager produces on its own, only earlier.

It counts requests and never entries, because entries are not what costs: a request is a round trip, an entry is a fraction of a millisecond in the response. And it applies per round — what a round does not get to is dropped rather than carried over, because by then the person has moved on.

`calibrate` moves the number, it does not decide it. [#43](https://github.com/ernolf/WinDAV/issues/43) measures at the server where more concurrency stops helping, and writes the result with its date against the server rather than the mount. Where that point is low, the round gets narrower, because reading ahead claiming the same places at the gate is dearer for whoever is waiting; where it is high, the round gets wider. A number set by hand beats the measured one, as everywhere else.

Nothing switches itself off. `--list-ahead off` is there for whoever wants it, but a measurement that switched reading ahead off by itself would take the mount's one acceleration away exactly where a listing takes longest. The narrowest measured value is one request per round, and that is still the directory with the best prospect of being opened next, by [82](#82-what-changed-last-is-read-ahead-first).

A measured number goes stale when a server changes, so it carries the date it was found on and can be found again.

Cost of reversal: small. One more value `calibrate` writes, and one switch it leaves alone while writing it.

Not built. Recorded in [#89](https://github.com/ernolf/WinDAV/issues/89).

## 84. The mount reports who walked it and what the shell has registered

Most of the traffic a mount carries can come from two programs, and the mount named neither. When a mount is slow, the first question is who is walking it, and the log could not answer.

The mount therefore writes a report when it comes down. It goes into the log at information level, which is on by default and which `--log off` silences like everything else, because a report that has to be switched on first is missing on the day it is wanted. It is written at shutdown rather than by a command of its own: two of its three parts exist only inside the running process, and the channel to a running mount is [#45](https://github.com/ernolf/WinDAV/issues/45) and is not built.

Who opened what is taken at `Open`. WinFsp hands over the originating process, and its documentation says that this is valid only during Create, Open and Rename requests on a target that exists. A directory somebody opens is such a case, so a walk can be named outright, by process name and id. A probe for a name that is not there is a `GetSecurityByName` and never carries one.

What was asked for and never found comes from the bookkeeping [81](#81-a-name-that-is-missing-everywhere-buys-no-listing) already keeps, so no list of probe names is built into the program. A built-in list is out of date the moment a program nobody thought of arrives. The twenty dearest names are printed and the rest counted in one line.

What the shell has registered is read from the registry, because a probe carries no process id and the list of what is installed is the only thing left that names it. The overlay handlers under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers`, and the same key under `HKCU`, are sorted ordinally the way Windows sorts them, because the leading spaces vendors pad their key names with are exactly what that sort is for. Windows loads the first fifteen and ignores the rest, so the report marks where that line falls.

The mount changes none of it. An overlay handler belongs to the program that installed it and is loaded once per CLSID into `explorer.exe` for every drive at once; there is no scope for a single volume. The report says which program costs what, and the change is the user's to make in that program's own settings.

Cost of reversal: small. A reader for the registry, a counter at `Open`, one more figure in bookkeeping that already exists, and one block written where the mount already writes that it is coming down.

Built in [#91](https://github.com/ernolf/WinDAV/pull/91): `OpenTally`, `DirectoryCache.Absences()`, `ShellOverlays` and `MountReport`, which `WinDavFileSystem` writes at information level when the mount comes down. The originating process is asked for in exactly one place, in `Open`, through a seam that answers 0 where WinFsp's native library cannot be loaded, without which every test on a runner with no driver would fail. A managed handler is reported under the assembly from `CodeBase` rather than under the `mscoree.dll` shim that would give it Microsoft's name.

## 85. The mount says the case matters, because it does

The mount told WinFsp `CaseSensitiveSearch = false`, which is a claim about the volume: on this drive, two names differing only in case are one name. `C:` is such a drive, Windows believes the claim, and every program on Windows is written on the assumption that it holds.

Nothing underneath kept it. A path goes to the provider as it arrived and into the request URL unchanged, so `Documents/Readme.md` answered `207` and `Documents/README.MD` answered `404`. `Test-Path` said `True` for one spelling and `False` for the other, for what the volume had just called one file. That is not a lookup that is merely wrong somewhere; it is a volume contradicting its own claim.

The claim is therefore withdrawn: `CaseSensitiveSearch = true`. `CasePreservedNames` stays true, which it always was — names keep their spelling either way.

The other way out was to keep the promise: resolve a name that misses against the listing of its parent without regard to case, and carry the server's spelling on through every method of the provider so that opening and reading reach the file that was found. Where a listing is held it costs nothing, and since [76](#76-listings-are-held-and-a-collection-etag-says-whether-they-still-hold) a listing usually is. It was not taken, for two reasons.

The first is that it cannot be finished. Two entries that differ only in case exist on the server and can be in one directory at once; that is what a case-sensitive store is. A resolution then has no answer it could give that is not arbitrary, and the one case a case-insensitive volume exists to handle is the one it fails. Nextcloud's own desktop client stands at that same wall and hands the problem back to the user — it reports a case clash and asks for a rename, and has done so through years of open requests ([desktop#5099](https://github.com/nextcloud/desktop/issues/5099), [desktop#8952](https://github.com/nextcloud/desktop/issues/8952)). A mount that shows both files is doing better than the client that loses one.

The second is that the cost that made the defect urgent is already gone. Programs that believed the promise asked about every entry a second time in upper case, and each of those was a request: a directory of 142 entries took 20.7s instead of 272ms. Since [81](#81-a-name-that-is-missing-everywhere-buys-no-listing) those names are refuted by the listing that is held and never leave the machine. What was left of the defect was the wrong answer alone, and the wrong answer is what withdrawing the claim removes.

What it costs the user is that a program written for `C:` may now be surprised by a drive that is not `C:`. That is the truth about the store, and a mount is not the place to invent a different one.

Cost of reversal: one line, plus whatever a resolution would need if the promise were ever to be kept after all. Nothing else is built on it: names are compared ordinally everywhere below, which [81](#81-a-name-that-is-missing-everywhere-buys-no-listing) already settled and which this decision leaves untouched.

## 86. A write is finished when the server has it

WebDAV writes whole files. There is no request that puts five hundred bytes at offset 5000, and Windows writes in blocks. So a file that is open for writing needs somewhere local for those blocks to land, and the store sees nothing until the last handle closes. Somewhere local is a file of its own in the temporary directory, opened so that Windows takes it away the moment the handle to it closes: nothing of a write is left behind by a mount that ends, however it ends. That much is forced, and it is the same under either answer. What was open is who waits for the `PUT`.

Windows waits. The upload goes out when the handle lets go — at `Flush` if a program asks for one, and at `Cleanup` otherwise, whichever comes first — and the operation is not finished until the server has answered. `PostCleanupWhenModifiedOnly` is already set, which is what makes that hook cheap: it fires for the files that were written and for no others.

Two things follow from waiting. The entity tag read when the file was opened travels with the write as `ifMatch`, so somebody else having written first is a refusal rather than an overwrite nobody notices. And the failure — the quota, a `507`, a conflict, the network gone — happens while the mount is still standing and can still be written down, rather than after the program that wrote the file has gone and the mount with it.

Where a failure does not reliably arrive is at that program. `Cleanup` returns `void`, and WinFsp says of it: "There is no way to report failure of this operation. This is a Windows limitation." A `PUT` the server refuses can be logged and no more, because Windows has already told the person the file is saved. `Flush` does return a status, and it is the one place a refusal can still reach the writer, but nothing says it will be sent: it carries `FlushFileBuffers`, which a program has to ask for and the Explorer, copying a file, does not.

That is the limit, and it is Windows', not the store's. What follows from it is where the work is put: what can still be refused before the contents are written is refused at `Create`, which does return a status. The name is the first of those, and it stays there — a name already taken is a collision and not an overwrite, answered where Windows can still hear it, and answered without a request going out, because `GetSecurityByName` has asked the store the same question a moment earlier and the listing that answered it is still warm.

What does not stay there is the empty file that used to be made on the server at that moment. It was a `PUT` that the upload a moment later made worthless, and a copy of many files paid it once per file. The name is held on this side instead, in a register the mount keeps for names it has made and not yet sent, and the one upload that follows is the one that makes it, carrying `If-None-Match: *`. The guarantee is not weakened by the move but widened: the condition now covers the whole stretch from `Create` to the upload rather than the instant of `Create` alone, so somebody else taking the name in between is refused as well. A file made and let go without a byte in it is still one upload rather than none, so nothing Windows was told exists fails to arrive; a file made and taken away again before it was let go is no upload at all, and a name the store never heard of.

What that costs is worth saying plainly rather than shaving. A permission the server refuses, a store with no room and a parent directory that has gone away are no longer found at `Create` but at the upload, which is to say at `Cleanup`, which cannot report failure. They are logged and no more — the same limit this decision already names for a refused upload, now with three more cases falling under it. What is bought for that is the round trip, and the round trips are the thing a mount over a network is made of.

Write-back is rejected: return from `Cleanup` at once and upload from a queue behind it. It is faster to look at and it is a claim the mount cannot keep. Windows would report the copy as finished before it is, and pass that on to whoever asked. Signing out, shutting down or taking the mount away would lose the file that Explorer has already ticked off. The entity tag would be stale by the time the upload happened, so a conflict could not be refused, only discovered. And every failure would arrive after the last window that could have shown it had closed. That is the same kind of promise [85](#85-the-mount-says-the-case-matters-because-it-does) has just withdrawn, and it is not being made again one layer down.

A spool that survives a reboot is rejected with it, and for a reason that is older than this decision. [66](#66-a-store-that-feels-like-a-sync-client-without-being-one) draws the line between a store and a sync client exactly there: nothing survives a restart, therefore nothing can drift apart and there is nothing to reconcile. Pending uploads are a second truth — after a restart the server can be somewhere the spool does not know about — and reconciling that is what a sync client is. It would also need the mount to show what is only in the spool, so that a file the user has copied is not invisible, and that is a merge over every listing rather than a queue. It would need a secret readable with nobody signed in, which is [#44](https://github.com/ernolf/WinDAV/issues/44) and belongs to `v1.0`. Checking quota and entity tags before queueing lowers the failure rate and does not remove it, and what is left over needs a conflict copy and a notification, which is the sync client again.

What stays open is the other shape of the same wish, and it costs this project nothing: a tool beside the mount, using the drive letter like any other program. It may keep state, it may survive a reboot, it may reconcile — none of that is the mount's business, and none of it moves the line in 66. `robocopy` ships with Windows and mirrors one way; others go both. Whether one has to be written is a question to ask after trying the ones that exist, and it is [#109](https://github.com/ernolf/WinDAV/issues/109).

What it costs the user: closing a large file waits for the upload, and many small files cost one round trip each — [#37](https://github.com/ernolf/WinDAV/issues/37) and [#38](https://github.com/ernolf/WinDAV/issues/38) are where that is paid down, by making the upload itself cheaper rather than by lying about when it finished. Opening an existing file for modification also has to fetch it whole before it can be sent whole; that one is the price of whole-file writing and falls due under either answer.

Cost of reversal: the queue and the state that goes with it, which is most of the work either way, plus everything 66 lists. The seam does not have to move: `IStorageProvider.WriteAsync` with `ifMatch` is what a background uploader would call as well, so write-through is the delivery path a spool would use, not the thing it would replace.

Where the store takes a file in pieces, the front of it goes while the rest is still being written. The pieces go into an upload directory of their own and nothing at the path changes until the assembling MOVE, so this decision stands as it is: the operation is not finished until the server has the whole file. What overlaps is the writing into the local file and the upload, not the upload and the answer. A write back over what already left, or anything else that goes wrong on the way, sends the file whole as before. Built in [#129](https://github.com/ernolf/WinDAV/issues/129).

A write does not run ahead of the upload either. A program copying a file counts what the mount has taken, and with the writes going at the speed of the local disk it stood at 99 % while the upload still ran. So a write waits while the front of the file is further ahead of what the pieces have read out than the pieces the store takes at once and one more, and the count follows the bytes going out. That distance grows with the upload rather than standing from the first byte: until enough has gone out, the writes may be one piece and a tenth of what has gone out ahead, because a program scales its speed graph to the fastest it has seen and a whole distance taken at disk speed leaves the upload a flat line below it. Paging writes are not held, and nothing is held where nothing is sent ahead. The wait is in `Write`, which WinFsp does not time out once it has handed the request over. Built in [#133](https://github.com/ernolf/WinDAV/issues/133) and [#136](https://github.com/ernolf/WinDAV/issues/136).

Built in [#36](https://github.com/ernolf/WinDAV/issues/36): a file is made, written, read back and sent this way. The empty file at `Create` was taken out again in [#120](https://github.com/ernolf/WinDAV/issues/120), which is where the held names and the condition on the upload come from. [#37](https://github.com/ernolf/WinDAV/issues/37) to [#39](https://github.com/ernolf/WinDAV/issues/39) are where the upload itself is made cheaper.

## 87. The conditions of a write ride on the assembling MOVE

[34](#34-chunked-upload-is-used-only-where-it-is-safe) kept a guarded write off the chunked path, because the chunked sequence seemed to have no place for a precondition. Since [#120](https://github.com/ernolf/WinDAV/issues/120) every write from the mount carries one, an entity tag or `mustBeNew`, so the mount never took the chunked path, and a file of several gigabytes went out as one `PUT`.

The sequence does have a place. The MOVE that assembles the file is the request that writes it, and both conditions go there.

`mustBeNew` is `Overwrite: F`. The server checks it while it works out the source and the destination of the MOVE, before any of the assembly happens, and answers a name that is taken with 412, as the single `PUT` answers `If-None-Match: *`. `If-None-Match: *` itself cannot go on the MOVE: it would be about the `.file` the MOVE is sent to, which is there by then, and every upload would be refused.

`ifMatch` cannot be an `If-Match` for the same reason: it would be compared with the `.file`, whose tag is that of the upload directory. It goes in the tagged list of RFC 4918 section 10.4, `If: <target> (["etag"])`, which names the resource the condition is about. The server compares it with the target and answers 412 where it does not match; the desktop client sends the same. A target that has gone away since its tag was read is a 404 on this path rather than a 412, and it is passed on as it came.

The chunks carry no condition; one on a chunk would be about the chunk.

The MOVE answers with the entity tag of the file it made, worked out after the times were set. A chunked upload therefore returns one as the single `PUT` does, and what 34 says about the entity tag no longer holds.

How large a chunk is and how many are out at once is what the administrator set. The server states both in its capabilities under `files.chunked_upload`, `max_size` and `max_parallel_count`, and they are asked for once per mount, the first time a file is larger than the smallest chunk. A server that states nothing, which is any before Nextcloud 31, gets what the web interface sends with then, 10 MiB and five at once; a size of zero or less is no chunks at all. A stated size is brought inside the five megabytes to five gigabytes the protocol documentation allows. The server puts the chunks together by name and not by arrival, so the order they land in does not matter. Each chunk reads its own stretch of the file while it travels, through a window that can say its length and seeks within its stretch, so the chunks out cost no memory of their own and the bound of [35](#35-a-chunk-is-read-into-a-borrowed-buffer) is gone. A refused chunk stops the ones after it, and the ones still out are called back and waited for before the upload directory is taken away.

For the pieces that go ahead while a file is still written, `max_size` is a ceiling and not the size. They start at the smallest chunk and move halfway towards the size a chunk would take ten seconds for, as the desktop client does, up and down with the line, so that the distance a copy runs ahead and waits for at its end stays short on a slow line. Pieces of different sizes are allowed, since the protocol documentation only asks every chunk but the last to lie between five megabytes and five gigabytes. Pieces sent ahead use at most half of the ten thousand names; once a quarter of those is left, the smallest piece doubles with every halving of the names left. What is sent when the file is finished, the rest behind the pieces or a file that went whole, goes in chunks of `max_size`, grown only where the names would otherwise run out. Built in [#133](https://github.com/ernolf/WinDAV/issues/133).

No piece goes ahead before the file is longer than two rounds of the smallest chunks out at once, `2 × max_parallel_count × 5 MiB`, or than `max_size` where that is less: 50 MiB with the defaults. Up to there, sending ahead saves at most one round over a single `PUT` and costs the upload directory and an assembly that copies the file once more on local storage, so such a file goes whole when it is closed and a copy waits at its last percent meanwhile. A file whose length was set past that before it was written, as Explorer sets it, goes ahead from the first piece on, so that the writes are held to the upload from the start. Built in [#138](https://github.com/ernolf/WinDAV/issues/138).

A MOVE that gets no answer from the server itself, only a gateway's 502 or 504 or a connection that broke, has neither worked nor failed: the assembly runs on behind the gateway and reads the chunks while it writes. Taking the upload directory away at that moment leaves a broken file where the target was. The directory is left alone instead and looked at every few seconds; the server removes it once the file is in place. When it has gone, the target is asked whether it has the length that was sent and, for a guarded write, a tag other than the one the write was guarded with. The wait grows with the file as the desktop client's does, three minutes per gigabyte, at least five and at most thirty. Anything short of a confirmed file is reported as the failure the MOVE got, and the directory is left to the server's own expiry.

Cost of reversal: low. The conditions sit on one request, and the limits are the server's.

Built in [#37](https://github.com/ernolf/WinDAV/issues/37).
