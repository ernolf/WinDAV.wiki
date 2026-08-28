# Scope

What WinDAV is, what it is deliberately not, and why it exists at all. This page stakes out the ground; it is neither a design nor a schedule. What is being built next, and in which order, is in the [issues](https://github.com/ernolf/WinDAV/issues) and their milestones.

## Contents

- [1. Why generic, and why now](#1-why-generic-and-why-now)
- [2. The claim in one sentence](#2-the-claim-in-one-sentence)
- [3. One product, three parts](#3-one-product-three-parts)
- [4. The limits it starts from](#4-the-limits-it-starts-from)
- [5. What WinDAV is not](#5-what-windav-is-not)
- [6. What is impossible, and will stay impossible](#6-what-is-impossible-and-will-stay-impossible)
- [7. The stages](#7-the-stages)
- [8. How the claim will be measured](#8-how-the-claim-will-be-measured)

## 1. Why generic, and why now

Microsoft **deprecated the WebClient service in November 2023**. The entry in [Deprecated features in the Windows client](https://learn.microsoft.com/windows/whats-new/deprecated-features) is two sentences long:

> The Webclient (WebDAV) service is deprecated. The Webclient service isn't started by default in Windows.

The same page says what the word means there: the features listed "are no longer being actively developed, and might be removed in a future update". No reason is given for this one, and none has been given since. On Windows Server the redirector is not part of the system at all: it hangs off the *Desktop Experience* feature and has to be installed, with a reboot, before there is any WebDAV.

The Nextcloud community reacted in the same month. The thread [End of Microsoft support for its WebClient service on Windows 10 and 11](https://help.nextcloud.com/t/end-of-microsoft-support-for-its-webclient-service-on-windows-10-and-11/174121) was opened on 12 November 2023, ran for a year and was closed on 14 December 2024. It has been read some 13,800 times. The second reply is by **ernolf**, the same person who writes WinDAV, and the link to Microsoft's list of deprecated features posted there has been followed more than 1,100 times. What the thread collected in between is the whole field of alternatives: the desktop client's virtual files, Mountain Duck, something built on Dokan, SMB instead of WebDAV. Each of them answers a different question from the one that was asked. None of them is a free WebDAV drive letter. WinDAV has its starting point in that thread.

That leaves a gap nobody fills. From then on, a free WebDAV client with a real drive letter is not *one* alternative but the answer to "Windows can no longer do WebDAV". This is the reason to keep the core generic: the same work, incomparably more reach.

The name is free. Among the established Windows WebDAV clients — WinSCP, BitKinex, CloudMounter, WebDrive, CarotDAV, Mountain Duck — it is not taken, and there is no project of note by that name on GitHub. It also sits cleanly next to **WinFsp**, which it builds on: the same naming logic, understood at once.

## 2. The claim in one sentence

**WinDAV** mounts WebDAV storage as a drive in Windows through a real file system driver — without the limits of the Windows WebClient, with a complete RFC 4918 implementation including locking, operated through a command line that is at the same time the backend for user interfaces. Server-specific abilities arrive through **providers**; the first one is called **Nextcloud** and makes use of what exists there beyond plain WebDAV.

## 3. One product, three parts

| Part | What it is |
| --- | --- |
| Core | driver binding, file system semantics, RFC 4918, HTTP, cache, configuration, service. Knows nothing about Nextcloud |
| Provider | the server-specific abilities. The first one is *Nextcloud*: chunked and bulk upload, OCS, `files_lock`, `notify_push`, Login Flow v2, trash bin, versions, tags |
| Surface | the CLI, and the graphical interface over it — tray icon, mounts, accounts, settings. Both are called WinDAV, both sit on the same core |

All three live in `ernolf/WinDAV`. The provider sits there on purpose, the way rclone ships its backends: a repository of its own for a component that cannot run without the core would be administration without a return. The graphical interface sits there for the same reason and for one more — it is not worth a program of its own that exists only to operate another one.

**What a user installs is WinFsp and WinDAV, and nothing after that.** The core and the CLI are always installed. The graphical part comes with them and can be deselected in the installer, for anyone putting the CLI underneath their own scripts, on a server, or in a session without a desktop. It carries what NcDavTray does today; the plan of a separate successor to NcDavTray as the interface was given up in [decision 67](https://github.com/ernolf/WinDAV/wiki/Decisions#67-one-interface-and-in-the-same-product).

### [NcDavTray](https://github.com/ernolf/NcDavTray), and what carries over

**NcDavTray 2 stays as it is** and keeps the WebClient backend. It is not a discarded first attempt. Years of work went into getting everything out of the Windows redirector that there is to get, and the result is worth looking at. Where the WebClient can be tuned, NcDavTray tunes it — the registry values from [section 4](#4-the-limits-it-starts-from) are settings in its own interface rather than a page in a manual; where it cannot be tuned, NcDavTray works around it or says so plainly. It is mature, it is stable, it is still being maintained, and problems that turn up will be fixed.

It is also the answer for the case where there are no administrator rights, which WinDAV can never be — the WinFsp driver comes through an MSI. Until WinDAV is finished, NcDavTray remains an entirely satisfying alternative for many people, and for that one case it remains one afterwards.

And this is where the experience comes from that WinDAV is built on. Every limit in [section 4](#4-the-limits-it-starts-from) was met in NcDavTray first, most of them the hard way; the two-identity limit was measured there, not read about somewhere. Not one line of the PowerShell carries over. Almost everything else does.

### The provider boundary

The core must know nothing about Nextcloud. That is not a matter of style but the condition under which WinDAV can keep the promise above.

**The rule it is decided by:** an abstraction is only proven once there is a second implementation. So a second, lean provider for plain RFC 4918 WebDAV without extensions comes early. It costs little and is the only remedy against a provider interface that in truth only describes Nextcloud.

## 4. The limits it starts from

| Limit of the Windows WebClient | What WinDAV makes of it |
| --- | --- |
| One credential set per server identity, two identities per host (`host@ssl`, `host@ssl@443`), a third login fails with error 1219 | No server identities, no credential mapping by Windows. Any number of accounts per host, at the same time |
| File size 50 MB by default, at most 4 GB through the registry | No limit other than the server's |
| The entire configuration is [ten registry values](https://learn.microsoft.com/iis/publish/using-webdav/using-the-webdav-redirector#webdav-redirector-registry-settings) under `WebClient\Parameters` — machine-wide, the same for every mount, in effect only after the service is restarted | Complete, documented configuration per mount and globally |
| No access to locking, versions, trash bin, tags, shares | All of it reachable through the endpoints that exist |
| A blanket metadata cache that cannot be switched off, invalidated only by time | A targeted cache with server-side invalidation |
| Aggressive PROPFIND behaviour, serialised requests | Parallelism and, where they exist, bulk endpoints |
| Basic auth over HTTP blocked, TLS validated against the machine store, not influenceable without admin rights | Its own HTTP stack, its own trust decision, no need for elevation in operation |
| Deprecated by Microsoft | Built and maintained |

Of the ten registry values only four change anything worth changing: the maximum file size, the size limit for all properties of one collection — one megabyte by default, which is what a long folder listing runs into — the basic authentication level, and the timeout for non-local servers. The rest are switches for SharePoint detection, locking and credential forwarding, plus three further timeouts. There is no value for the identity limit and none that makes the cache controllable.

The two-identity limit was measured rather than assumed, on 2026-08-10 during the NcDavTray work: neither `:443` in the URL nor a trailing dot yields a third identity, and the detour through a local proxy fails at TLS. That question is settled and will not be reopened.

Windows does have a [WebDAV API](https://learn.microsoft.com/windows/win32/webdav/webdav-api-reference) for these things, but it is not a way out. It opens connections, converts between UNC and HTTP paths, asks for credentials and invalidates the local cache — it drives the redirector, it does not replace it. It has no lever for the size limits, none for the identity limit, and its cache is still the redirector's. Every limit in the table above stands whether one goes through Explorer or through `davclnt.h`. On top of that it is a C interface for desktop applications, and the entry point for connections with a certificate, `DavAddConnection`, points back to `WNetAddConnection2` for everything else.

What opens the way is not a different API on top of the same closed service, but a driver whose behaviour is open to be read and changed: **WinFsp** is open source, and that, more than any single feature, is what makes the file system route viable in the first place.

## 5. What WinDAV is not

- **Not a sync client, but a cache that feels like one.** No full local copy of the account, no conflict folder, no second Nextcloud desktop client, nothing that survives a restart. What there is: a metadata store, filled when the drive is mounted and kept current through `notify_push`, so that browsing is as fast as on a local disk; a content cache in which a file that has been read once stays for as long as the mount lives; and pinning of individual folders or files, which fetches the same thing ahead of time instead of waiting. See [decision 66](https://github.com/ernolf/WinDAV/wiki/Decisions#66-a-store-that-feels-like-a-sync-client-without-being-one).
- **Not a multi-protocol tool.** No SFTP, no S3. WebDAV, and whatever individual servers offer on top of it.
- **No graphical interface in the first stage, but in the same product.** Core and CLI first. The interface follows once the backend stands, and it comes as part of WinDAV rather than as a program beside it. See [decision 67](https://github.com/ernolf/WinDAV/wiki/Decisions#67-one-interface-and-in-the-same-product).
- **No server component.** Nothing that has to be installed on a server.
- **No port of NcDavTray code.** Nothing carries over from PowerShell except the experience — and that is not a small exception, see [NcDavTray, and what carries over](#ncdavtray-and-what-carries-over).

## 6. What is impossible, and will stay impossible

So that nobody trips over it later:

1. **A drive letter without a kernel driver.** There are three ways into Explorer: the Windows redirector, whose limits are the point of leaving it; a file system driver, which is WinFsp; or the Cloud Files API. Only the first two give a letter. A shell namespace extension looks like a folder in Explorer but has no paths that other programs can open, which rules it out.
2. **Setting it up without elevation.** The WinFsp driver is installed once through an MSI, and that requires administrator rights. Which is exactly why NcDavTray 2 stays.
3. **More than 26 drive letters,** and they are system-wide. The way out is mounting into folders, not a trick.
4. **Driving unknown app APIs automatically.** There is no machine-readable route catalogue for Nextcloud apps. What is possible instead is a generic authenticated pass-through, plus declarative endpoint descriptions written by hand for the common apps.
5. **Teaching CalDAV to programs that cannot do it.** A local pass-through endpoint takes authentication and TLS out of the way for every client that already speaks CalDAV; one that does not speak it still will not afterwards.
6. **End-to-end encrypted folders.** Serving their contents in the clear would mean rebuilding the E2EE protocol together with its key management. For now: detect, show, do not open. Server-side encryption is not affected by this, being transparent.
7. **Mapping case sensitivity cleanly.** The server distinguishes case, Windows programs assume the opposite. `Report.pdf` and `report.pdf` in the same folder are two files on the server and a problem on Windows that can only be mitigated, not solved.
8. **Mapping every character.** `: * ? " < > |` are allowed on the server and forbidden in Windows file names. A substitution is needed, and a substitution is always a compromise.
9. **Path lengths beyond 260 characters** without long path support enabled, and even then not with every program.
10. **Optimising the latency away.** With a thousand small files everything is latency. The gain comes from parallelism and bulk endpoints, not from cleverness inside the loop.

## 7. The stages

Every stage proves something that was not proven before.

| Stage | Contents | Proves |
| --- | --- | --- |
| **0** | Two spikes: an empty file system with a drive letter through WinFsp from C#, and a pure HTTP tool that reproduces the thousand-files benchmark | that driver and language carry, and where the performance ceiling really is. The two largest risks, first |
| **1** | Read-only mount: `PROPFIND` lists, `GET` reads. Nextcloud provider | connection, authentication, path mapping, error handling |
| **2** | Second provider: plain RFC 4918 WebDAV, read-only | that the provider boundary is real and not Nextcloud in disguise |
| **3** | Writing: `PUT`, `MKCOL`, `DELETE`, `MOVE`, `COPY`, chunked upload, bulk upload | that the file system semantics carry. The hard part: partial writes, renaming, attributes |
| **4** | Locking, the `If` header, conflict handling | class 2, demonstrable against `files_lock` |
| **5** | Cache with `notify_push` invalidation: metadata store, content cache, pinning, prefetch, parallelism, performance work | the place in the ranking, measured against the baseline from stage 0 — and that a mounted drive feels local while browsing |
| **6** | OCS layer, pass-through, endpoint descriptions | that third-party apps are reachable |
| **7** | Configuration, the CLI in its final form, service or agent, installer | that it can be handed to somebody else |
| **8** | The interface in the same product, deselectable in the installer | that the backend is a backend — and that a user installs nothing after WinFsp and WinDAV |
| **9** | CalDAV and CardDAV bridge | extension |

Stage 2 looks like a detour and is not one: it is cheap while only reading happens, and unaffordably expensive if it is attempted after stage 5.

## 8. How the claim will be measured

Not declarations of intent, but numbers and demonstrations:

- Three or more accounts of the same host mounted at the same time, each with its own letter, no error 1219.
- A file over 4 GB in both directions, undamaged.
- A thousand small files faster than the Windows WebClient, aiming for the leading group.
- `LOCK` and `UNLOCK` demonstrated, including refresh and including release after a hard abort.
- A third-party WebDAV server without Nextcloud mounted, without one line of special handling.
- Trash bin, versions, tags and shares reachable through the CLI.
- An endpoint of an app the provider does not know, driven through the pass-through.
- A mount that works without a single setting being made.

The benchmark referred to above is Josh Trichards' comparison of WebDAV clients uploading a thousand small files, [published as a gist](https://gist.github.com/joshtrichards/e245aa5cd402b8c0c485a3945ba3ce77). It spans a factor of 130 between the fastest and the slowest client, which is why performance is a stage of its own rather than an afterthought.
