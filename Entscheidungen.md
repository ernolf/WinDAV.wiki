# Entscheidungen

Jeder Eintrag hier trägt: irgendetwas im Repository hängt bereits daran, und ihn zurückzunehmen ist ein Refactoring, keine Änderung. Neue Einträge werden angehängt, nie umnummeriert. Ein Eintrag, der sich als falsch erweist, bekommt einen Nachfolger, der ihn ablöst; das Original bleibt stehen.

Die Entwicklungssprache ist durchgehend Englisch — Quelltext, Kommentare, Bezeichner, Commit-Messages und Issues. Das stand nie zur Entscheidung und ist deshalb älter als die Nummerierung. Dieses Dokument ist die deutsche Fassung; maßgeblich ist `Decisions`.

## Inhalt

- [1. C# auf .NET 10](#1-c-auf-net-10)
- [2. Der Produktname steht an genau einer Stelle](#2-der-produktname-steht-an-genau-einer-stelle)
- [3. Namensräume sind wörtlich, nicht abgeleitet](#3-namensräume-sind-wörtlich-nicht-abgeleitet)
- [4. Der Projektgraph](#4-der-projektgraph)
- [5. net10.0 ist das Standardziel, -windows wird ausdrücklich gewählt](#5-net100-ist-das-standardziel--windows-wird-ausdrücklich-gewählt)
- [6. .slnx als Format der Solution](#6-slnx-als-format-der-solution)
- [7. Zentrale Paketverwaltung mit Lock-Dateien](#7-zentrale-paketverwaltung-mit-lock-dateien)
- [8. Warnungen sind Fehler; Formatierung ist ein eigenes Tor](#8-warnungen-sind-fehler-formatierung-ist-ein-eigenes-tor)
- [9. Build-Ausgabe in artifacts/](#9-build-ausgabe-in-artifacts)
- [10. Versionierung aus Git-Tags](#10-versionierung-aus-git-tags)
- [11. LF im Arbeitsbaum, auf jeder Plattform](#11-lf-im-arbeitsbaum-auf-jeder-plattform)
- [12. GPL-3.0-or-later, REUSE, DCO](#12-gpl-30-or-later-reuse-dco)
- [13. WinFsp als Dateisystem-Host](#13-winfsp-als-dateisystem-host)
- [14. xunit.v3 auf Microsoft.Testing.Platform](#14-xunitv3-auf-microsofttestingplatform)
- [15. InvariantGlobalization ist bewusst nicht gesetzt](#15-invariantglobalization-ist-bewusst-nicht-gesetzt)
- [16. DavClient besitzt seinen HttpClient nicht](#16-davclient-besitzt-seinen-httpclient-nicht)
- [17. Nur 207 ist eine Antwort](#17-nur-207-ist-eine-antwort)
- [18. Keine benannten Properties heißt allprop](#18-keine-benannten-properties-heißt-allprop)
- [19. Die XML-Deklaration ist ein Literal, nichts, was XDocument schreibt](#19-die-xml-deklaration-ist-ein-literal-nichts-was-xdocument-schreibt)
- [20. DavContent besitzt die Antwort; der Rumpf bleibt ein Strom](#20-davcontent-besitzt-die-antwort-der-rumpf-bleibt-ein-strom)
- [21. Eine Range-Anfrage nimmt 200 ebenso an wie 206](#21-eine-range-anfrage-nimmt-200-ebenso-an-wie-206)
- [22. Einen Strom, den der Client bekommt, schließt er nie](#22-einen-strom-den-der-client-bekommt-schließt-er-nie)
- [23. Fehlschläge reisen als HttpRequestException mit angehängtem Status](#23-fehlschläge-reisen-als-httprequestexception-mit-angehängtem-status)
- [24. Fehlschläge werden an der Naht übersetzt, nicht über sie hinweggetragen](#24-fehlschläge-werden-an-der-naht-übersetzt-nicht-über-sie-hinweggetragen)
- [25. Eine Pfadform, festgelegt an der Naht](#25-eine-pfadform-festgelegt-an-der-naht)
- [26. OpenReadAsync verspricht mehr, als HTTP zusichert](#26-openreadasync-verspricht-mehr-als-http-zusichert)
- [27. Abwesenheit ist eine Ausnahme, kein null](#27-abwesenheit-ist-eine-ausnahme-kein-null)
- [28. Ein Pfad von außen verlässt die Basis nicht](#28-ein-pfad-von-außen-verlässt-die-basis-nicht)
- [29. Was die Naht herausgibt, besitzt die Antwort](#29-was-die-naht-herausgibt-besitzt-die-antwort)
- [30. Ein Status wird im Licht des Verbs gelesen](#30-ein-status-wird-im-licht-des-verbs-gelesen)
- [31. Eine Regel, die nicht passt, wird namentlich abgeschaltet, mit der Begründung daneben](#31-eine-regel-die-nicht-passt-wird-namentlich-abgeschaltet-mit-der-begründung-daneben)
- [32. Das Protokoll steht in WinDav.Dav, der Hersteller im Provider](#32-das-protokoll-steht-in-windavdav-der-hersteller-im-provider)
- [33. Zusatzheader sind ein Parameter des Clients, kein Wissen des Clients](#33-zusatzheader-sind-ein-parameter-des-clients-kein-wissen-des-clients)
- [34. Der gestückelte Upload wird nur benutzt, wo er sicher ist](#34-der-gestückelte-upload-wird-nur-benutzt-wo-er-sicher-ist)
- [35. Ein Chunk wird in einen geliehenen Puffer gelesen](#35-ein-chunk-wird-in-einen-geliehenen-puffer-gelesen)
- [36. Der Produktname steht im Build, nicht im Quelltext](#36-der-produktname-steht-im-build-nicht-im-quelltext)
- [37. In der Konfigurationsdatei ist kein Platz für ein Geheimnis](#37-in-der-konfigurationsdatei-ist-kein-platz-für-ein-geheimnis)
- [38. Eine unbrauchbare Konfiguration wird ganz abgelehnt, mit allen Gründen auf einmal](#38-eine-unbrauchbare-konfiguration-wird-ganz-abgelehnt-mit-allen-gründen-auf-einmal)
- [39. Der Einstellungskatalog wird von Hand geschrieben und von Tests bewacht](#39-der-einstellungskatalog-wird-von-hand-geschrieben-und-von-tests-bewacht)
- [40. Die Naht zwischen Kern und Transport trägt kein HTTP](#40-die-naht-zwischen-kern-und-transport-trägt-kein-http)
- [41. Die Verbindung ist das, was geschlossen wird](#41-die-verbindung-ist-das-was-geschlossen-wird)
- [42. Drei Festlegungen im Transport, und keine davon ist Geschmack](#42-drei-festlegungen-im-transport-und-keine-davon-ist-geschmack)
- [43. Connect schickt nichts](#43-connect-schickt-nichts)
- [44. Was durch die Naht geht, ist übersetzt](#44-was-durch-die-naht-geht-ist-übersetzt)
- [45. Rechte sind, was getan werden darf, und null ist nicht None](#45-rechte-sind-was-getan-werden-darf-und-null-ist-nicht-none)
- [46. Zwei schmale Angeln statt einer kopierten Objekterzeugung](#46-zwei-schmale-angeln-statt-einer-kopierten-objekterzeugung)
- [47. Angefragt wird, wofür es einen Verbraucher gibt](#47-angefragt-wird-wofür-es-einen-verbraucher-gibt)
- [48. OCS Version 2, und der Umschlag wird vor der Nutzlast gelesen](#48-ocs-version-2-und-der-umschlag-wird-vor-der-nutzlast-gelesen)
- [49. Gefragt wird nach der Kennung, nicht geglaubt, was die Anmeldung sagt](#49-gefragt-wird-nach-der-kennung-nicht-geglaubt-was-die-anmeldung-sagt)
- [50. Der Browser wird nicht in der Herstellerschicht geöffnet](#50-der-browser-wird-nicht-in-der-herstellerschicht-geöffnet)
- [51. Ein nicht gewährter Poll ist der Normalfall, kein Fehler](#51-ein-nicht-gewährter-poll-ist-der-normalfall-kein-fehler)
- [52. Das App-Passwort wird gelöscht, aber nicht darauf bestanden](#52-das-app-passwort-wird-gelöscht-aber-nicht-darauf-bestanden)
- [53. Der Browser wird gewählt, und die Adresse lässt sich kopieren](#53-der-browser-wird-gewählt-und-die-adresse-lässt-sich-kopieren)
- [54. Ein Konto ist ein Anmeldename mit seinem Passwort](#54-ein-konto-ist-ein-anmeldename-mit-seinem-passwort)
- [55. Hrefs werden entschlüsselt und segmentweise verglichen](#55-hrefs-werden-entschlüsselt-und-segmentweise-verglichen)
- [56. WinFsp wird als NuGet-Bindung eingebunden, der Treiber ist eine Mindestanforderung](#56-winfsp-wird-als-nuget-bindung-eingebunden-der-treiber-ist-eine-mindestanforderung)
- [57. Ein Mount ist ein Netzlaufwerk, kann aber als lokaler Datenträger auftreten](#57-ein-mount-ist-ein-netzlaufwerk-kann-aber-als-lokaler-datenträger-auftreten)
- [58. Name und Symbol eines Mounts gehören dem Benutzer](#58-name-und-symbol-eines-mounts-gehören-dem-benutzer)
- [59. Der Fernpfad wird einmal gesetzt, und zwar am Anbieter](#59-der-fernpfad-wird-einmal-gesetzt-und-zwar-am-anbieter)
- [60. Ein Kennwort wird erfragt, nie übergeben](#60-ein-kennwort-wird-erfragt-nie-übergeben)
- [61. Ein Mount lebt so lange wie der Befehl, der ihn hält](#61-ein-mount-lebt-so-lange-wie-der-befehl-der-ihn-hält)
- [62. Ein Fehlschlag ist ein Satz und eine Zahl](#62-ein-fehlschlag-ist-ein-satz-und-eine-zahl)
- [63. Ein Datum auf der Epoche gilt als nicht gesagt](#63-ein-datum-auf-der-epoche-gilt-als-nicht-gesagt)
- [64. Frei ist, was der Server sagt — gesamt ist frei plus belegt](#64-frei-ist-was-der-server-sagt--gesamt-ist-frei-plus-belegt)
- [65. Name und Symbol werden geschrieben, nachgezogen und wieder weggenommen](#65-name-und-symbol-werden-geschrieben-nachgezogen-und-wieder-weggenommen)
- [66. Ein Vorrat, der sich wie ein Sync-Client anfühlt, ohne einer zu sein](#66-ein-vorrat-der-sich-wie-ein-sync-client-anfühlt-ohne-einer-zu-sein)
- [67. Eine Oberfläche, und zwar im selben Produkt](#67-eine-oberfläche-und-zwar-im-selben-produkt)
- [68. Zwei Geheimnisspeicher hinter einer Naht, DPAPI zuerst](#68-zwei-geheimnisspeicher-hinter-einer-naht-dpapi-zuerst)
- [69. Was eine Anmeldung ausgegeben hat, wird beim Entfernen zurückgegeben](#69-was-eine-anmeldung-ausgegeben-hat-wird-beim-entfernen-zurückgegeben)
- [70. Ein Konto ist Server und Benutzer, und sein Geheimnis liegt unter einem eigenen Schlüssel](#70-ein-konto-ist-server-und-benutzer-und-sein-geheimnis-liegt-unter-einem-eigenen-schlüssel)
- [71. Vier Namen für ein Konto: uuid, id, userId, loginId](#71-vier-namen-für-ein-konto-uuid-id-userid-loginid)
- [72. mount nimmt ein Konto](#72-mount-nimmt-ein-konto)
- [73. Ein Mount, der bleibt](#73-ein-mount-der-bleibt)
- [74. Protokollierung: fünf Stufen, vier Bereiche und ein Schalter, der von selbst ausgeht](#74-protokollierung-fünf-stufen-vier-bereiche-und-ein-schalter-der-von-selbst-ausgeht)
- [75. Der Lesepfad: im Voraus lesen, Attribute kurz halten, und die Breite vom Server bestimmen lassen](#75-der-lesepfad-im-voraus-lesen-attribute-kurz-halten-und-die-breite-vom-server-bestimmen-lassen)
- [76. Auflistungen werden gehalten, ein ETag sagt, ob sie noch gelten, und F5 wirft sie weg](#76-auflistungen-werden-gehalten-ein-etag-sagt-ob-sie-noch-gelten-und-f5-wirft-sie-weg)
- [77. Eine gehaltene Auflistung beantwortet auch, was nicht in ihr steht](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht)
- [78. Eine abgelaufene Auflistung wird neu geholt, wenn nach einem Namen darin gefragt wird](#78-eine-abgelaufene-auflistung-wird-neu-geholt-wenn-nach-einem-namen-darin-gefragt-wird)
- [79. Eine Anfrage, die schon unterwegs ist, wird abgewartet statt noch einmal gestellt](#79-eine-anfrage-die-schon-unterwegs-ist-wird-abgewartet-statt-noch-einmal-gestellt)
- [80. Eine Frage nach einem einzelnen Namen wird im Mount beantwortet, nie auf der Leitung](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nie-auf-der-leitung)
- [81. Ein anderswo nicht gefundener Name kauft keine Auflistung](#81-ein-anderswo-nicht-gefundener-name-kauft-keine-auflistung)
- [82. Was zuletzt geändert wurde, wird zuerst vorausgelesen](#82-was-zuletzt-geändert-wurde-wird-zuerst-vorausgelesen)
- [83. `calibrate` setzt die Breite des Vorauslesens, es schaltet es nicht ab](#83-calibrate-setzt-die-breite-des-vorauslesens-es-schaltet-es-nicht-ab)
- [84. Der Mount hält fest, wer ihn abgelaufen ist und was die Shell registriert hat](#84-der-mount-hält-fest-wer-ihn-abgelaufen-ist-und-was-die-shell-registriert-hat)

## 1. C# auf .NET 10

WinDAV ist in C# gegen `net10.0` geschrieben. Die Alternative wäre ein nativer Treiber in C oder C++ gewesen, der hier nichts einbringt: die Arbeit besteht aus HTTP, XML und Cache-Buchhaltung, nicht aus Kernelcode. Der Kernelanteil ist delegiert (siehe [13](#13-winfsp-als-dateisystem-host)).

Kosten der Umkehr: vollständige Neuschreibung.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 2. Der Produktname steht an genau einer Stelle

`Directory.Build.props` deklariert `ProductName`, `ProductSlug`, `ProductVendor` und `ProductRepository`. Alles, was der Benutzer zu sehen bekommt, leitet sich daraus ab — die Assembly-Metadaten, der Name der ausführbaren Datei (`AssemblyName` der CLI ist `$(ProductSlug)`), die Paketmetadaten. In keiner anderen Projektdatei steht das Wort „WinDAV" wörtlich.

Kosten der Umkehr: keine, und genau darum geht es.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 3. Namensräume sind wörtlich, nicht abgeleitet

Namensräume heißen im Quelltext `WinDav.*` und sind bewusst *nicht* von `ProductName` abgeleitet. Eine MSBuild-Ersetzung im Namensraum ließe eine Umbenennung kostenlos aussehen und bräche still jeden Konsumenten, der je gegen den alten Namen kompiliert hat. Eine Umbenennung der Namensräume bleibt ein bewusstes, prüfbares Refactoring.

Auf die Schreibweise achten: das Produkt heißt `WinDAV`, die Wurzel des Namensraums `WinDav`. Die .NET-Namensregeln behandeln ein Akronym von mehr als zwei Buchstaben als Wort.

Kosten der Umkehr: eine mechanische Umbenennung über den ganzen Baum, dazu ein Bruch für jeden, der die Assemblies referenziert.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 4. Der Projektgraph

```
WinDav.Abstractions      die Naht der Provider, ohne Abhängigkeiten
WinDav.Dav               RFC 4918 auf der Leitung        -> Abstractions
WinDav.Core              Mounts, Cache, Konfiguration    -> Abstractions
WinDav.Providers.WebDav  Provider für reines RFC 4918    -> Abstractions, Dav
WinDav.Providers.Nextcloud                               -> Abstractions, Dav
WinDav.Fs                WinFsp-Host, nur Windows        -> Abstractions, Core
WinDav.Cli               die ausführbare Datei windav    -> Core, Fs, Providers.*
```

`WinDav.Core` referenziert `WinDav.Dav` nicht. Das ist die Einschränkung, die die Naht echt hält: der Kern kann nicht an einem Provider vorbei in die Protokollschicht greifen, weil er sie nicht sieht. Der Provider für reines WebDAV existiert aus demselben Grund — eine Abstraktion mit einer einzigen Implementierung ist eine Annahme, keine Abstraktion.

Kosten der Umkehr: sobald `Core` eine Referenz auf `Dav` bekommt, wird die Naht nicht mehr vom Compiler erzwungen, sondern von Disziplin. Nicht tun.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 5. `net10.0` ist das Standardziel, `-windows` wird ausdrücklich gewählt

`Directory.Build.props` setzt `TargetFramework` auf `net10.0`, ohne Plattformsuffix. Nur `WinDav.Fs` und `WinDav.Cli` wählen `net10.0-windows`. Die Protokoll-, Kern- und Providerschichten können deshalb nicht einmal versehentlich eine Windows-API aufrufen — die Referenz ist schlicht nicht da.

Das hält die Möglichkeit eines zweiten Dateisystem-Hosts offen, oder eines Testgerüsts, das auf Linux-CI läuft, ohne dass etwas neu geschrieben werden müsste.

Kosten der Umkehr: billig zu erweitern, teuer wieder einzuengen, sobald ein Windows-Aufruf in eine untere Schicht gesickert ist.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); der erste Opt-in in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 6. `.slnx` als Format der Solution

Das XML-Format der Solution, nicht das klassische `.sln`. Keine GUIDs, keine Merge-Konflikte über die Reihenfolge der Projekte, lesbar im Diff. Unterstützt vom .NET-10-SDK und von Visual Studio 2026.

Kosten der Umkehr: `dotnet sln migrate` in die andere Richtung ist ein einziger Befehl.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 7. Zentrale Paketverwaltung mit Lock-Dateien

`Directory.Packages.props` hält jede Version; eine `.csproj` nennt ein Paket, aber nie eine Version. `CentralPackageTransitivePinningEnabled` dehnt das auf transitive Abhängigkeiten aus. `RestorePackagesWithLockFile` schreibt je Projekt eine `packages.lock.json`, und die Lock-Dateien sind eingecheckt.

Die CI stellt im gesperrten Modus wieder her, eine ungeprüfte Versionsänderung bricht also den Build, statt hereinzuwandern. `NuGetAudit` läuft auf Stufe `low` über direkte und transitive Pakete.

Kosten der Umkehr: mechanisch, aber die Nachvollziehbarkeit ist weg.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 8. Warnungen sind Fehler; Formatierung ist ein eigenes Tor

`TreatWarningsAsErrors` und `CodeAnalysisTreatWarningsAsErrors` sind an, `AnalysisLevel` steht auf `latest-recommended`. Fehler in der Sache halten den Build an.

Formatierung gehört bewusst *nicht* dazu. Sie ist stattdessen ein CI-Tor (`dotnet format --verify-no-changes`), damit die innere Schleife nie gegen Leerzeichen kämpft und trotzdem nichts Schludriges nach `main` kommt. Die Regeln stehen in `.editorconfig`, die Namensregeln eingeschlossen; die Schweregrade der Analyzer werden dort angehoben oder gesenkt, mit einer Begründung neben jeder Ausnahme.

Kosten der Umkehr: das später abzuschalten heißt, einen Rückstand an Warnungen hinzunehmen, der nie abgetragen wird. Entweder jetzt oder nie.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); das Formatierungstor kam mit den Workflows in [`ccfc3e6`](https://github.com/ernolf/WinDAV/commit/ccfc3e604d7c7699e79b6e8868d3e46d2f3c6410).

## 9. Build-Ausgabe in `artifacts/`

`UseArtifactsOutput` legt alles unter einen `artifacts/`-Baum, statt `bin/` und `obj/` über den Quelltext zu verstreuen. Ein Verzeichnis zum Ignorieren, eins zum Löschen, eins zum Veröffentlichen.

Kosten der Umkehr: Pfadanpassungen in CI und Paketierung.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 10. Versionierung aus Git-Tags

MinVer leitet die Version vom nächstgelegenen `v*`-Tag ab. Nirgends im Repository steht eine Versionsnummer. Ein ungetaggter Baum baut als `0.1.0-alpha.0.<height>`; ein Tag `v0.1.0` macht daraus ein Release, und sonst ändert sich nichts.

Kosten der Umkehr: gering, aber eine von Hand gepflegte Versionsnummer würde sofort anfangen, den Tags zu widersprechen.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

## 11. LF im Arbeitsbaum, auf jeder Plattform

`.gitattributes` setzt `* text=auto eol=lf`; `.editorconfig` stimmt zu. Drei Dinge werden stattdessen als CRLF ausgecheckt: `.cmd`, die PowerShell-Endungen und `packages.lock.json`.

Das hier ist ein Windows-Produkt, der Instinkt sagt also CRLF — aber die Zeilenenden, auf die es ankommt, sind die, die die *Werkzeuge* sehen, und `dotnet format --verify-no-changes` ist ein Build-Tor, das auf einem Windows-Agenten und auf einem Linux-Agenten dieselbe Antwort geben muss. Ein Arbeitsbaum je Plattform machte dieses Tor davon abhängig, wo es lief. Visual Studio hält sich an `.editorconfig` und schreibt LF ohne Murren.

Es gibt hier zwei Arten von Ausnahme, und sie sind nicht dieselbe Art. `.cmd` und die PowerShell-Endungen werden als CRLF ausgecheckt, weil der Interpreter sie sonst falsch liest: eine Frage der Korrektheit. `packages.lock.json` wird aus einem anderen Grund als CRLF ausgecheckt — `dotnet restore` schreibt sie auf Windows mit CRLF, und eine Datei, die ein Werkzeug bei jedem Restore neu schreibt, sollte so ausgecheckt werden, wie dieses Werkzeug sie schreibt. Sonst hinterlässt jeder Restore dreizehn Dateien, die `git status` sauber nennt und das Git-Fenster in Visual Studio geändert, bis ein `git add --renormalize .` den Index wieder geradezieht. Es sind dreizehn und keine weiteren: `git ls-files --eol` findet im Baum keine andere Datei, deren Arbeitskopie von dem abweicht, was gespeichert ist. In einem Linux-Baum schreibt derselbe Restore LF und das Ärgernis ist gespiegelt — dies ist ein Windows-Produkt, und seine Sperrdateien werden auf Windows geschrieben.

Keine der beiden Ausnahmen ändert, was das Repository hält. `text` normalisiert beim Einchecken auf LF; `eol` entscheidet nur, was beim Auschecken geschrieben wird. Der Blob einer `.cmd` und der Blob einer Sperrdatei sind LF wie jeder andere. Das Tor, für das diese Entscheidung getroffen wurde, bleibt unberührt: `dotnet format` sieht kein JSON, beide Workflows laufen auf `windows-latest`, und `--locked-mode` schreibt eine Sperrdatei nie neu.

Kosten der Umkehr: ein einziger normalisierender Commit, der jede Datei anfasst. Jetzt billig, später hässlich.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)). Die Zeile für die Sperrdateien kam mit [#69](https://github.com/ernolf/WinDAV/pull/69).

## 12. GPL-3.0-or-later, REUSE, DCO

Die Lizenz ist GPL-3.0-or-later, passend zu NcDavTray und verträglich mit der GPLv3 von WinFsp. Die Einhaltung folgt der REUSE-Spezifikation: jede Quelldatei trägt einen SPDX-Kopf, `REUSE.toml` deckt die Dateien ab, die keinen tragen können, und der Lizenztext liegt in `LICENSES/`. Beiträge werden abgezeichnet (DCO), nicht per Übertragung des Copyrights eingebracht.

Kosten der Umkehr: eine Neulizenzierung braucht die Zustimmung jedes Beitragenden. Praktisch nicht umkehrbar, und das ist die Absicht.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); der Sign-off-Hook kam in [`1f14c4c`](https://github.com/ernolf/WinDAV/commit/1f14c4c4bbbb3a78640a1e96efb2be827a330a4c).

## 13. WinFsp als Dateisystem-Host

Den Mount stellt WinFsp über seine offiziellen .NET-Bindings bereit. Die Alternative — ein Provider für das Windows Projected File System (ProjFS) — ist von der Anlage her leselastig und ergibt kein allgemeines Netzlaufwerk zum Lesen und Schreiben; einen Redirector im Kernelmodus zu schreiben liegt außerhalb des Rahmens eines Projekts dieser Größe.

WinFsp steht unter GPLv3, die Lizenzwahl in [12](#12-gpl-30-or-later-reuse-dco) und diese hier sind also eine Entscheidung und nicht zwei.

Geklärt durch den Spike — ein Wegwerf-Programm außerhalb des Repositoriums, geschrieben vor der ersten Zeile von `WinDav.Fs`, das ein Dateisystem einhängt, in dem nichts liegt, und es hält, bis Strg+C kommt. Sein Zweck war, die Fragen zu beantworten, die den Bau bestimmen, bevor Code entsteht, den man wieder wegwerfen müsste. Das Binding wird als NuGet-Paket referenziert, das ist Entscheidung [56](#56-winfsp-wird-als-nuget-bindung-eingebunden-der-treiber-ist-eine-mindestanforderung). WinFsp 2.2B4 ist auf der Entwicklungsmaschine installiert, und das auf 2.1.25156 festgenagelte Binding spricht damit. Ein leeres Dateisystem hat aus einer gewöhnlichen Konsole heraus einen Laufwerksbuchstaben bekommen, `elevated no`, sowohl als lokale Platte als auch, mit gesetztem Präfix, als Netzlaufwerk. Das Mounten kostet keine Administratorrechte; der Installer braucht sie einmal.

Kosten der Umkehr: `WinDav.Fs` wäre das einzige Projekt, das sich ändert, und genau deswegen ist es ein eigenes Projekt.

Umgesetzt in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 14. xunit.v3 auf Microsoft.Testing.Platform

Die Tests sind xunit.v3 und laufen auf Microsoft.Testing.Platform, nicht auf VSTest. Der Schlüssel `test.runner` in `global.json` wählt den Runner für das ganze Repository. Das ist keine Vorliebe: das .NET-10-SDK weigert sich, ein Microsoft.Testing.Platform-Projekt überhaupt über das VSTest-Target laufen zu lassen.

Die Folge ist, dass die Begleiter aus der VSTest-Zeit fehlen — kein `Microsoft.NET.Test.Sdk`, kein `xunit.runner.visualstudio`, kein `coverlet.collector`. Ein Testprojekt ist seine eigene ausführbare Datei, und die Abdeckung kommt von `Microsoft.Testing.Extensions.CodeCoverage`. Auch der Aufruf ändert sich: `dotnet test --solution WinDAV.slnx`, nicht `dotnet test WinDAV.slnx`. In Visual Studio braucht der Test-Explorer *Extras ▸ Optionen ▸ Test ▸ Unterstützung für Microsoft Testing Platform aktivieren* — Visual Studio 2026 (18.9.1) findet die Tests auch ohne sie, die Zeile gilt also für ältere Fassungen.

Ein Lauf ohne Tests endet mit 8 statt mit 0. Das bleibt so: es bedeutet, dass das Testtor nicht dadurch bestanden werden kann, dass es leer ist.

Kosten der Umkehr: xunit v2 ist eine andere Assertion-Bibliothek und ein anderes Assembly-Modell. Umkehr heißt, die Tests neu zu schreiben.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); die ersten Tests kamen mit dem Multistatus-Parser in [`4003382`](https://github.com/ernolf/WinDAV/commit/4003382f7f0b4078caecbc7cce8ade7d903d9e47).

## 15. `InvariantGlobalization` ist bewusst nicht gesetzt

Es nicht zu setzen kostet ein wenig Startzeit und etwas Größe im Binary. Es auf `true` zu setzen würde still den kulturabhängigen Vergleich und die kulturabhängige Formatierung brechen — und dieses Produkt wird lokalisiert werden, so wie NcDavTray es ist. Es später einzuschalten ist eine Zeile; es wieder auszuschalten, nachdem Code gegen invariantes Verhalten geschrieben wurde, ist es nicht.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)).

Die Gegenstücke in NcDavTray sind [`Initialize-I18n`](https://github.com/ernolf/NcDavTray/blob/main/modules/Initialize-I18n.ps1) und [`T`](https://github.com/ernolf/NcDavTray/blob/main/modules/T.ps1).

## 16. `DavClient` besitzt seinen `HttpClient` nicht

Der Client bekommt einen `HttpClient` gereicht und hält eine Referenz darauf. Er ist nicht `IDisposable`, und er gibt nie frei, was ihm gegeben wurde. Basisadresse, Anmeldedaten, Proxy, Timeout und vor allem die Lebensdauer des Handlers gehören dem, der ihn gebaut hat.

Das ist keine Höflichkeit, sondern der dokumentierte Umgang mit `HttpClient`: ein Handler bedient viele Anfragen, und eine Instanz je Operation frisst die Sockets auf. Sobald ein Provider seine eigene Authentifizierung braucht, bringt er seinen eigenen konfigurierten Client mit; ein `DavClient`, der ihn freigäbe, würde das brechen.

Kosten der Umkehr: keine, die der Rede wert wäre. Den Besitz später zu übernehmen ist ein zusätzliches Interface und eine weitere Konstruktorüberladung; ihn wieder abzugeben, nachdem Aufrufer sich darauf verlassen haben, ist die Richtung, die weh tut.

Umgesetzt in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 17. Nur 207 ist eine Antwort

`PropFindAsync` akzeptiert `207 Multi-Status` und sonst nichts. Jeder andere Status — auch der Rest des 2xx-Bereichs — wirft `HttpRequestException` mit angehängtem Status.

`EnsureSuccessStatusCode` reicht hier nicht. Ein Server, der unter dem angefragten Pfad kein WebDAV spricht, oder ein Captive Portal davor, antwortet mit `200 OK` und einem HTML-Rumpf. Dieser Rumpf lässt sich als *irgendetwas* parsen; ihn als Verzeichnisauflistung zu nehmen heißt, dem Aufrufer ein leeres Verzeichnis zu zeigen, wo ein Fehlschlag stehen müsste. Eine falsche Antwort ist schlimmer als ein Fehler.

Kosten der Umkehr: ein Vergleich.

Umgesetzt in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 18. Keine benannten Properties heißt `allprop`

`properties = null` (oder eine leere Folge) schickt `DAV:allprop`; eine nichtleere Folge schickt `DAV:prop` mit genau diesen Namen, Hersteller-Namensräume eingeschlossen.

`allprop` ist die weitere Frage, nicht die bessere: ein Server beantwortet sie mit den Properties, die *er* für live hält, und Nextclouds `oc:`-Properties sind nicht darunter. Der Rückfall bleibt also bequem zum Erkunden, und jeder Aufrufer, der tatsächlich von einer Property abhängt, muss sie benennen. Der Parameter ist ein `IEnumerable<XName>`, was eine Hersteller-Property von einer Standard-Property nicht unterscheidbar macht.

Kosten der Umkehr: keine; beide Anfrageformen sind gebaut.

Umgesetzt in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 19. Die XML-Deklaration ist ein Literal, nichts, was `XDocument` schreibt

Der Anfragerumpf wird als konstantes `<?xml version="1.0" encoding="utf-8"?>` plus `XElement.ToString` zusammengesetzt, statt `XDocument.Save` die Deklaration ausgeben zu lassen.

`Save(TextWriter)` nimmt die Kodierung vom Writer, und ein `StringWriter` ist UTF-16 — der Rumpf würde `utf-16` deklarieren, während `StringContent` UTF-8 schickt. Server, die der Deklaration mehr glauben als dem Charset im `Content-Type`, lesen dann Müll. Die Zeile von Hand zu schreiben hält Deklaration und Bytes in Übereinstimmung, und es ist eine Zeile.

Kosten der Umkehr: eine Zeile.

Umgesetzt in [#3](https://github.com/ernolf/WinDAV/pull/3).

## 20. `DavContent` besitzt die Antwort; der Rumpf bleibt ein Strom

Ein GET liefert ein `DavContent`, das die `HttpResponseMessage` am Leben hält und ihren Strom herausgibt. Der Rumpf wird nie gepuffert, und der Aufrufer gibt den Inhalt frei.

Puffern wäre die einfachere Signatur und die falsche: ein gemountetes Dateisystem liest Dateien jeder Größe, und ein Rückgabetyp `byte[]` legt jede davon vollständig in den Speicher. Der Preis ist, dass die Besitzverhältnisse ausgesprochen werden müssen — bis das `DavContent` existiert, gibt die Methode die Antwort frei, danach der Inhalt.

Kosten der Umkehr: eine puffernde Überladung lässt sich jederzeit auf den Strom aufsetzen. Die andere Richtung ist die, die sich später nicht nachrüsten lässt, ohne Aufrufer zu brechen.

Umgesetzt in [#4](https://github.com/ernolf/WinDAV/pull/4).

## 21. Eine Range-Anfrage nimmt 200 ebenso an wie 206

`GetRangeAsync` behandelt beide Status als Erfolg und meldet über `DavContent.IsPartial`, welcher gekommen ist.

Einen Bereich auszuliefern ist optional; RFC 9110 Abschnitt 14.2 erlaubt dem Server, stattdessen die ganze Ressource zu schicken. Das abzulehnen ließe den Client an Servern scheitern, die sich richtig verhalten. Es still als Bereich zu behandeln wäre schlimmer: der Aufrufer nähme die ersten Bytes der Datei für die Bytes am Offset, und die Beschädigung wäre unsichtbar.

Kosten der Umkehr: keine; das Kennzeichen lässt sich ignorieren.

Umgesetzt in [#4](https://github.com/ernolf/WinDAV/pull/4).

## 22. Einen Strom, den der Client bekommt, schließt er nie

`PutAsync` schickt den Rumpf über ein internes `StreamPayload : HttpContent` statt über `StreamContent`, weil `StreamContent` den übergebenen Strom schließt, sobald die Anfrage freigegeben wird.

Die Regel ist dieselbe wie beim `HttpClient` in [16](#16-davclient-besitzt-seinen-httpclient-nicht): was dem Aufrufer gehört, schließt der Aufrufer. Ein Wiederholungsversuch, ein zweites Schreiben aus derselben Quelle oder ein Weiterlesen nach dem Schreiben — alles bricht, wenn der Client still schließt, was er sich geliehen hat. `StreamPayload` nennt außerdem für suchbare Ströme eine `Content-Length`, was der Anfrage erspart, chunked hinauszugehen.

Kosten der Umkehr: eine Klasse, an einer Stelle benutzt.

Umgesetzt in [#5](https://github.com/ernolf/WinDAV/pull/5).

## 23. Fehlschläge reisen als `HttpRequestException` mit angehängtem Status

Es gibt keine eigenen Ausnahmetypen. Jede Ablehnung, die ein Server ausspricht — 404, 405, 409, 412 und ein 207 als Antwort auf ein DELETE —, wirft `HttpRequestException` mit dem Statuscode.

Der Status ist es, was die Fälle unterscheidet, und Aufrufer müssen ohnehin darauf verzweigen: 412 nach einem bedingten PUT ist ein Lost Update, kein Fehler; 405 auf MKCOL heißt, das Verzeichnis ist schon da. Eine Hierarchie eigener Ausnahmeklassen würde wiederholen, was der Status bereits sagt, und jeden neuen Fall zwingen, einen neuen Typ mitzubringen.

Kosten der Umkehr: einen abgeleiteten Typ später hinzuzufügen ist quellkompatibel, weil Aufrufer heute `HttpRequestException` fangen.

Umgesetzt in [#3](https://github.com/ernolf/WinDAV/pull/3), auf die Schreibverben ausgedehnt in [#5](https://github.com/ernolf/WinDAV/pull/5).

## 24. Fehlschläge werden an der Naht übersetzt, nicht über sie hinweggetragen

Innerhalb von `WinDav.Dav` ist jede Ablehnung eine `HttpRequestException` mit angehängtem Status, wie in [23](#23-fehlschläge-reisen-als-httprequestexception-mit-angehängtem-status) entschieden. Über `IStorageProvider` hinweg ist das nicht erlaubt. Ein Provider bildet ab, was sein Speicher gesagt hat, auf einen `ProviderError` und wirft eine `ProviderException`.

Ohne diese Übersetzung würden `WinDav.Core` und `WinDav.Fs` am Ende `HttpRequestException` fangen, und die Naht wäre Dekoration: der Compiler verböte weiterhin eine Referenz auf `WinDav.Dav`, während die Ausnahmetypen HTTP still zum Bestandteil des Vertrags machten. Das Original bleibt als `InnerException` für die Protokolle erreichbar, und nichts oberhalb des Providers darf davon abhängen.

Kosten der Umkehr: die Abbildung steht in einer Methode je Provider.

Umgesetzt in [#6](https://github.com/ernolf/WinDAV/pull/6).

## 25. Eine Pfadform, festgelegt an der Naht

Pfade über `IStorageProvider` sind absolut, mit `/` getrennt, ohne abschließenden Schrägstrich und **nicht** kodiert. Die Wurzel ist `"/"`.

Prozentkodierung ist Sache des Providers, Windows-Pfade zu übersetzen Sache von `WinDav.Fs`. Das ergibt je Richtung genau eine Stelle, an der es schiefgehen kann, statt dass jede Schicht rät, ob das, was sie hält, schon kodiert ist. Eine Datei mit `#` oder Leerzeichen im Namen doppelt zu kodieren ist der klassische Fehlschlag eines WebDAV-Clients, und er passiert dort, wo sich niemand darauf geeinigt hat, welche Form reist.

Kosten der Umkehr: jeder Provider und das Dateisystem müssten sich gemeinsam ändern.

Umgesetzt in [#6](https://github.com/ernolf/WinDAV/pull/6), durchgesetzt in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 26. `OpenReadAsync` verspricht mehr, als HTTP zusichert

Der Strom, den es liefert, beginnt am angefragten Offset, Punkt. Hat der Speicher den Bereich ignoriert und die ganze Datei geschickt, spult der Provider vor, bevor er den Strom herausgibt.

Ein Aufrufer, der fragen muss „hat mein Offset denn gegriffen", ist ein Aufrufer, der es vergessen wird. `DavContent.IsPartial` gibt es, damit der Provider diese Frage einmal beantworten kann, an Ort und Stelle, wo er die Auskunft noch hat.

Kosten der Umkehr: keine; das Versprechen lässt sich nur abschwächen, indem man Aufrufer bricht.

Umgesetzt in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 27. Abwesenheit ist eine Ausnahme, kein `null`

`GetAsync` wirft für einen Pfad, den es nicht gibt, eine `ProviderException` mit `ProviderError.NotFound`, statt `null` zurückzugeben.

Ein `null`, das trotzdem benutzt wird, scheitert später und woanders, und nichts zeigt dann noch auf den Pfad, der gefehlt hat. Die Dateisystemschicht muss Abwesenheit ohnehin ausdrücklich behandeln, weil sie daraus einen Status für Windows macht.

Kosten der Umkehr: eine Überladung nach Art von `TryGet` lässt sich danebenstellen, falls ein heißer Pfad je eine braucht.

Umgesetzt in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 28. Ein Pfad von außen verlässt die Basis nicht

`WebDavPath` weist die Segmente `.` und `..` zurück, und `FromHref` weist einen href zurück, der nicht unterhalb der Basis-URI auflöst.

Die Klasse `Uri` löst Punktsegmente von sich aus auf, oft genug angewandt klettert `..` also aus dem Konto heraus und in fremde Dateien hinein. Pfade erreichen den Provider vom Dateisystem, das heißt von dem, was irgendein Programm auf der Maschine getippt hat. Die andere Richtung wiegt genauso schwer: ein href außerhalb der Basis würde zu einem Pfad, von dem der Aufrufer glaubt, er gehöre ihm.

Kosten der Umkehr: zwei Prüfungen in einer Datei, aber vor ihrem Entfernen müsste alles darüber geprüft werden.

Umgesetzt in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 29. Was die Naht herausgibt, besitzt die Antwort

`OpenReadAsync` liefert einen `DavContentStream`, nicht den nackten Rumpf. Ihn freizugeben gibt das `DavContent` frei und damit die Antwort.

Der Rumpf einer noch offenen Antwort gehört zu dieser Antwort. Den nackten Strom herauszugeben ließe dem Aufrufer keinen Weg, die Verbindung freizugeben, und es käme unter Last als Auflauf von Sockets zurück, weit weg von dem Code, der es verursacht hat. Der Strom endet außerdem dort, wo der angefragte Bereich geendet hätte, und genau das macht Entscheidung [26](#26-openreadasync-verspricht-mehr-als-http-zusichert) sowohl im 206- als auch im 200-Fall wahr.

Kosten der Umkehr: keine; die Klasse ist `internal`.

Umgesetzt in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 30. Ein Status wird im Licht des Verbs gelesen

Es gibt keine einzelne Tabelle von Statuscode auf `ProviderError`. Die allgemeine Abbildung ist eine Methode, und zwei Fälle werden an der Aufrufstelle entschieden: 405 auf MKCOL heißt, der Pfad ist belegt, und 412 auf MOVE oder COPY heißt, das Ziel ist belegt, während 412 auf PUT ein Lost Update ist.

Eine gemeinsame Tabelle müsste sich für jeden von ihnen auf eine Bedeutung festlegen und wäre für das jeweils andere Verb falsch. Welche es ist, weiß man dort, wo die Anfrage gestellt wird, und sonst nirgends.

Kosten der Umkehr: die Ausnahmen sind zwei `catch`-Blöcke; sie in die Tabelle zu falten würde still ändern, was Aufrufern gesagt wird.

Umgesetzt in [#7](https://github.com/ernolf/WinDAV/pull/7).

## 31. Eine Regel, die nicht passt, wird namentlich abgeschaltet, mit der Begründung daneben

Jede Analyzer- und Stilregel läuft und bricht den Build. Wo eine nicht passt, wird sie in `.editorconfig` mit ihrer Nummer abgeschaltet, so eng auf die Datei begrenzt wie es geht, oder an der einzelnen Stelle mit geschriebener `Justification` unterdrückt. Nie mit einem nackten `#pragma`.

Ein Tor, das überall an ist, lohnt sich nur, wenn die Ausnahmen lesbar sind. `latest-recommended` war das Urteil eines anderen darüber, welche Regeln hier zählen, gefällt ohne diesen Code gesehen zu haben; `latest-all` plus benannte Ausnahmen legt dieses Urteil dorthin zurück, wo es hingehört, und hinterlässt eine Spur davon. Der erste Lauf brachte drei echte Funde und eine Regel, CA2000, die dem Übergang des Besitzes an `HttpClient` in einem Test nicht folgen kann.

Kosten der Umkehr: keine für die Stufe selbst. Jede Ausnahme trägt ihre eigene Begründung, sie zu entfernen ist also eine Entscheidung über diese eine Regel und über nichts sonst.

Umgesetzt in [#8](https://github.com/ernolf/WinDAV/pull/8).

## 32. Das Protokoll steht in `WinDav.Dav`, der Hersteller im Provider

`DavStorageProvider` in `WinDav.Dav` implementiert `IStorageProvider` vollständig über RFC 4918. `WebDavProvider` und `NextcloudProvider` sind versiegelte Nachfahren; der eine fügt nichts hinzu, der andere überschreibt genau drei Angeln: welche Properties ein PROPFIND anfordert, was aus einer beschriebenen Ressource wird, und wie geschrieben wird.

Die beiden verworfenen Wege kosten mehr, als sie bringen. Erbte Nextcloud von `WebDavProvider`, müsste `Providers.Nextcloud` auf `Providers.WebDav` referenzieren — der Standardprovider würde zur Abhängigkeit des Herstellerprovider, und Provider sind Geschwister. Ein eigenes Projekt nur für die Basisklasse wäre eine neunte Assembly für eine Datei. Zur Laufzeit sind alle drei identisch: gleiche Vererbung, gleicher Dispatch. Die Wahl ist eine über Abhängigkeiten, nicht über Geschwindigkeit.

Was `WebDavProvider` tut, ist damit ablesbar der Standard, und alles, was ein Herstellerprovider darüber hinaus tut, ablesbar dessen eigene Zutat.

Kosten der Umkehr: gering, solange die Angeln `protected virtual` bleiben. Eine vierte Angel nachzurüsten ist eine Zeile; eine Angel wieder zu entfernen bedeutet, jeden Nachfahren zu prüfen.

Umgesetzt in [#9](https://github.com/ernolf/WinDAV/pull/9).

## 33. Zusatzheader sind ein Parameter des Clients, kein Wissen des Clients

`DavClient.PutAsync`, `MkColAsync` und `MoveAsync` nehmen eine optionale Liste von Kopfzeilen entgegen und tragen sie unbesehen ein. Kein Herstellername steht im Client.

Der Gegenentwurf wäre, den Provider seine Anfragen selbst bauen zu lassen. Dann läge die Auswertung der Statuscodes ein zweites Mal vor — welcher Code für welches Verb in Ordnung ist, steht in `DavClient` in vier Listen, und die Kopie wäre irgendwann von der Vorlage abgewichen. Eine Anfrage, die mitgegebene Kopfzeilen trägt, ist außerdem kein Herstellerwissen; welche Kopfzeilen es sind, weiß allein der Provider.

Kosten der Umkehr: gering. Der Parameter ist optional und steht wegen `CA1068` vor dem `CancellationToken`, was Positionsargumente dahinter still verschiebt — die betroffenen Aufrufstellen rufen den Token seither benannt auf.

Umgesetzt in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 34. Der gestückelte Upload wird nur benutzt, wo er sicher ist

`NextcloudProvider.WriteAsync` fällt in drei Fällen auf `base.WriteAsync` zurück: bei einem Strom ohne feststehende Länge, bei einer Datei, die in einen Chunk passt, und bei gesetztem `ifMatch`.

Die ersten beiden sind Rechenwerk. Der dritte ist eine Frage der Richtigkeit: der gestückelte Ablauf hat keinen Platz für eine Vorbedingung, und sie stillschweigend fallenzulassen würde aus einer bewachten Schreiboperation ein Lost Update machen. Lieber ein PUT, das die Bedingung trägt, als ein schneller Upload, der sie verliert.

Ein gestückelter Upload liefert deshalb auch kein ETag zurück: die Antwort, die eines tragen könnte, gehört zum abschließenden MOVE, und der Server schuldet dort keines.

Kosten der Umkehr: keine; die drei Bedingungen stehen in einer Zeile.

Umgesetzt in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 35. Ein Chunk wird in einen geliehenen Puffer gelesen

Jeder Chunk geht als `MemoryStream` über einen Puffer aus `ArrayPool<byte>.Shared` hinaus. Ein Upload hält damit einen Chunk im Speicher.

Ohne Kopie ginge es nicht: `StreamPayload.TryComputeLength` meldet nur für suchbare Ströme eine Länge, und ein PUT ohne `Content-Length` ist keiner. Ein Sichtfenster auf den Quellstrom, das `CanSeek` behauptet, ohne es einlösen zu können, bricht beim ersten Wiederholungsversuch von `HttpClient`.

Daraus folgt eine Obergrenze von 100 MB je Chunk, die die Dokumentation nicht kennt — sie erlaubt fünf Gigabyte. Sie ist das Maß dafür, was ein Upload höchstens kostet, und deckt bei den zulässigen 10000 Chunks knapp ein Terabyte Datei ab. Darüber wird abgelehnt, nicht geraten.

Kosten der Umkehr: die Grenze ist eine Konstante. Der Puffer selbst wieder loszuwerden hieße, einen Strom zu bauen, der eine Länge melden kann, ohne suchbar zu sein — das ist eine Änderung an `StreamPayload`, nicht am Provider.

Umgesetzt in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 36. Der Produktname steht im Build, nicht im Quelltext

`ProductName` und `ProductSlug` stehen in `Directory.Build.props` und werden als `AssemblyMetadata` in jede Assembly gestempelt. `ProductInfo` liest sie zur Laufzeit zurück und leitet alles Weitere daraus ab: das Verzeichnis der Konfiguration, den Namen der Umgebungsvariablen, später Dienst und Pipe. Kein C#-Quelltext buchstabiert das Produkt aus.

Namespaces sind die bewusste Ausnahme. Sie abzuleiten ginge nicht, ohne sie zur Laufzeit zusammenzusetzen, und eine Umbenennung wäre damit eine Änderung an jeder Datei statt an einer.

Fehlt die Metadate, wirft `ProductInfo` eine `InvalidOperationException` statt auf einen Vorgabewert auszuweichen. Ein stiller Rückfall auf „WinDav" wäre genau der Fall, den diese Entscheidung verhindern soll: ein zweiter Ort, an dem der Name steht.

Kosten der Umkehr: keine. Es sind zwei Zeilen in `Directory.Build.props` und eine Klasse, die niemand sonst anfasst.

Umgesetzt in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 37. In der Konfigurationsdatei ist kein Platz für ein Geheimnis

`AccountConfiguration` trägt `SecretRef`, den Namen, unter dem die Zugangsdaten liegen. Die Zugangsdaten selbst kommen in dieser Datei nicht vor, und es gibt kein Feld, in das sie gingen.

Der Gegenentwurf wäre ein verschlüsseltes Feld in derselben Datei. Damit wäre die Datei nicht mehr weitergebbar: sie wäre an die Maschine gebunden, und jede Frage nach der Konfiguration würde zur Frage, ob man sie zeigen darf. So ist die Antwort immer ja.

Ein Test geht per Reflexion über die Eigenschaften und schlägt fehl, sobald eine wie ein Kennwortfeld heißt. Die Entscheidung steht damit im Testlauf und nicht nur hier.

Kosten der Umkehr: hoch, und das ist beabsichtigt. Ein Feld hinzuzufügen hieße, den Test zu ändern, der es verbietet.

Umgesetzt in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 38. Eine unbrauchbare Konfiguration wird ganz abgelehnt, mit allen Gründen auf einmal

`ConfigurationValidator` sammelt jeden Befund und wirft eine einzige `InvalidDataException`, in der alle stehen. Es gibt kein teilweises Laden: eine Datei mit einem kaputten Mount lädt nicht die übrigen.

Wer eine Datei von Hand bearbeitet, soll das Programm nicht einmal pro Tippfehler starten müssen. Und ein Client, der die Hälfte dessen tut, was in seiner Konfiguration steht, ist schwerer zu verstehen als einer, der nichts tut und sagt, warum.

Eine Ausnahme: eine höhere Schemaversion wird sofort und allein gemeldet. Alle Felder, die dieser Build nicht kennt, kämen sonst als Fehler mit heraus, und jeder davon wäre Rauschen.

Geprüft wird vor dem Schreiben, nicht danach. Ein abgelehntes Speichern lässt die vorige Datei unangetastet.

Kosten der Umkehr: gering für einzelne Regeln, hoch für das Prinzip. Aus „alles oder nichts" ein „so viel wie möglich" zu machen, betrifft jeden Verbraucher der Konfiguration.

Umgesetzt in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 39. Der Einstellungskatalog wird von Hand geschrieben und von Tests bewacht

`SettingCatalogue` beschreibt jede Einstellung in ganzen Sätzen: was sie ist, was sie bewirkt, was ohne sie gilt, was sie annimmt. Erzeugt wird er nicht — die Formulierung ist der Zweck, und kein Attribut liest sich wie ein Satz.

Er ist der Ersatz für etwas, das es nicht gibt: Kommentare in der Konfigurationsdatei. Sie zu lesen hieße, sie beim nächsten Speichern zu verlieren, denn ein Serialisierer schreibt zurück, was er im Modell findet, und ein Kommentar steht dort nicht. Stiller Datenverlust ist schlimmer als eine Datei ohne Kommentare, solange die Erklärung anderswo abrufbar ist.

Der Preis für einen handgeschriebenen Katalog ist, dass er veralten kann. Zwei Tests halten dagegen, einer in jede Richtung: keine Eigenschaft ohne Eintrag, kein Eintrag ohne Eigenschaft.

Kosten der Umkehr: gering. Der Katalog ist eine Liste von Objekten; ihn aus Attributen zu erzeugen wäre eine neue Klasse und dieselben Tests.

Umgesetzt in [#11](https://github.com/ernolf/WinDAV/pull/11).

## 40. Die Naht zwischen Kern und Transport trägt kein HTTP

`IStorageProviderFactory.Connect` bekommt `ProviderSettings`: Adresse, Benutzer, Geheimnis, entfernter Pfad, Kennung des Programms. Kein `HttpClient`, kein Handler, keine Kopfzeilen. Ein Provider, der HTTP spricht, baut sich daraus selbst einen Client; einer, der etwas anderes spricht, baut etwas anderes.

Der Gegenentwurf wäre, den fertigen `HttpClient` durch die Naht zu reichen. Er wäre kürzer und stünde `WinDav.Abstractions` genau einmal an — und danach stünde dort `using System.Net.Http`, und die Regel, dass dieses Projekt keine Abhängigkeit hat, wäre nicht mehr wahr. Sie ist das einzige, was verhindert, dass der Kern eines Tages HTTP voraussetzt.

Kosten der Umkehr: gering im Code, hoch im Prinzip. `ProviderSettings` ist eine Klasse mit fünf Eigenschaften; die Naht wieder aufzumachen wäre eine Zeile und nicht mehr rückgängig zu machen.

Umgesetzt in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 41. Die Verbindung ist das, was geschlossen wird

`IStorageProvider` bleibt nicht `IDisposable`. Es ist eine Menge von Operationen, und keine davon hat eine Lebensdauer. Was eine hat, ist das, was darunter offen steht, und dafür gibt es `IStorageConnection`: ein Provider plus ein `Dispose`.

`DavConnection` hält den `HttpClient`, den `DavClient` sich ausdrücklich nicht aneignet, und gibt ihn samt Handler frei. Damit endet die Eigentumskette an einer Stelle, und ein geschlossener Mount hinterlässt keine offenen Verbindungen.

`CA2000` kann beiden Übergängen — Handler an den Client, Client an die Verbindung — nicht folgen. Die Unterdrückung steht mit Begründung an der Methode. Der eine Pfad, auf dem wirklich niemand das Eigentum übernimmt, ist eine werfende `CreateProvider`; dort gibt ein `catch` den Client frei und wirft weiter, und ein Test prüft, dass danach nichts offen bleibt.

Kosten der Umkehr: mittel. Den Provider selbst schließbar zu machen hieße, jeden Aufrufer an eine Lebensdauer zu binden, die er heute nicht kennt.

Umgesetzt in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 42. Drei Festlegungen im Transport, und keine davon ist Geschmack

**Keine Zeitgrenze am `HttpClient`.** Sie umfasst auch das Lesen des Antwortkörpers, würde also einen großen Download dafür abschneiden, dass er lange dauert. Begrenzt wird über das Token des Aufrufers; für das Verbinden allein steht `ConnectTimeout` auf 30 Sekunden.

**Keine Weiterleitungen.** MOVE und COPY tragen ihr Ziel in einer Kopfzeile, die unterwegs niemand umschreibt. Still gefolgt, schriebe die Anfrage auf den alten Server, während die Antwort vom neuen käme. Ein Umzug wird einmal gemeldet und die Adresse einmal geändert.

**Basic sofort, nicht auf Nachfrage.** Challenge-Response kostet je Anfrage eine 401, und ein Server, der unangemeldete Anfragen mit 404 beantwortet, erfährt nie, wer fragt.

Kosten der Umkehr: gering, alle drei sind je eine Eigenschaft. Die Begründungen stehen als Kommentar daneben, damit die Umkehr nicht aus Versehen passiert.

Umgesetzt in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 43. `Connect` schickt nichts

Eine Verbindung zu bauen erreicht den Server nicht. Ein unerreichbarer Server, ein falsches Kennwort, ein Pfad, den es nicht gibt — all das zeigt sich bei der ersten Operation.

Der Gegenentwurf, beim Bauen einmal anzuklopfen, hätte zwei Fehlerzeitpunkte für denselben Fehler und einen Aufruf, der ohne Netz nicht mehr aufrufbar ist. Was `Connect` prüft, ist ausschließlich das, was es aus den Einstellungen selbst wissen kann: ein Nextcloud-Konto ohne Benutzerkennung hat keinen Pfad, also wird es abgelehnt, bevor irgendetwas gebaut wird.

Kosten der Umkehr: gering für einen zusätzlichen Aufruf, der anklopft; hoch, wenn `Connect` selbst es täte, weil dann jeder Test ein Netz braucht.

Umgesetzt in [#12](https://github.com/ernolf/WinDAV/pull/12).

## 44. Was durch die Naht geht, ist übersetzt

`RemoteEntry` bekommt drei Felder für das, was mehr ist als RFC 4918: `Created`, `Id`, `Permissions`. Alle drei sind so benannt und beschrieben, dass kein Hersteller darin vorkommt, und alle drei dürfen `null` sein.

Der Gegenentwurf wäre ein Wörterbuch mit den Rohwerten gewesen, `Extras["oc:permissions"]`. Es nähme jede künftige Eigenschaft ohne Änderung auf — und verschöbe damit das Übersetzen zum Verbraucher. `WinDav.Fs` müsste `oc:` buchstabieren, um Rechte zu lesen, und stünde damit an Nextcloud fest, ohne es je zu referenzieren.

Der Preis ist, dass jede neue Eigenschaft, die durch die Naht soll, ein Feld und eine Übersetzung braucht. Das ist gewollt: es zwingt zu der Frage, was die Eigenschaft für einen Speicher im Allgemeinen bedeutet, und wer sie nicht beantworten kann, hat kein Feld verdient.

Kosten der Umkehr: gering. Ein Wörterbuch daneben zu stellen bliebe jederzeit möglich; die Rohwerte sind über `DavResource.Properties` ohnehin erreichbar.

Umgesetzt in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 45. Rechte sind, was getan werden darf, und `null` ist nicht `None`

`EntryPermissions` ist ein `[Flags]`-Enum über acht Dinge, die man tun kann. Was ein Eintrag *ist* — geteilt, von woanders eingehängt —, steht nicht darin. Nextcloud schickt beides in derselben Buchstabenfolge, `S` und `M` neben `G` und `W`; hier trennt es sich, weil ein Verbraucher das eine für Zugriffsentscheidungen braucht und das andere für Anzeige.

`null` heißt „nicht gefragt oder nicht geantwortet", `None` heißt „nein zu allem". Ein Dateisystem, das aus Schweigen ein Verbot macht, sperrt Dateien auf Servern aus, die schlicht keine Rechte melden — einfaches WebDAV meldet keine.

Unbekannte Buchstaben fallen weg statt zu werfen. Die Liste gehört dem Server, eine spätere Fassung darf sie verlängern, und ein Listing darf daran nicht scheitern.

Kosten der Umkehr: mittel. Weitere Werte anzuhängen ist billig; aus `null` und `None` einen Fall zu machen wäre eine stille Verhaltensänderung an jeder Stelle, die die Rechte auswertet.

Umgesetzt in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 46. Zwei schmale Angeln statt einer kopierten Objekterzeugung

`DavStorageProvider` bekommt `ReadId` und `ReadPermissions`, beide `protected virtual`, beide standardmäßig `null`. `ToEntry` bleibt, wie es war, und ruft sie auf.

Ohne die beiden müsste ein Hersteller `ToEntry` überschreiben und den ganzen Eintrag neu aufbauen: `RemoteEntry` hat `init`-Eigenschaften und ist kein `record`, es gibt also kein `with`. Jedes künftige Feld an der Naht müsste dann an zwei Stellen nachgezogen werden, und die zweite vergisst man.

`DAV:creationdate` ist dabei ausdrücklich keine Angel. Es steht in RFC 4918 Abschnitt 15.1, wird also in `WinDav.Dav` gelesen und gilt für jeden WebDAV-Speicher.

Kosten der Umkehr: gering. Die Angeln sind zwei Methoden mit einem Standardverhalten; sie wieder zu entfernen kostet, was das Überschreiben von `ToEntry` ohnehin gekostet hätte.

Umgesetzt in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 47. Angefragt wird, wofür es einen Verbraucher gibt

Der PROPFIND von Nextcloud nennt acht Eigenschaften. `oc:size`, `oc:checksums`, `oc:favorite`, `oc:share-types`, `oc:tags`, `nc:has-preview`, `nc:mount-type`, `nc:is-encrypted` und die `nc:lock`-Familie sind nicht darunter.

Jede angefragte Eigenschaft kostet auf jedem PROPFIND Arbeit auf dem Server, und `oc:size` kostet auf einem Ordner die meiste. Ohne Verbraucher ist das reine Ausgabe. Verloren ist nichts: was ein Server schickt, steht in `DavResource.Properties`, und was er nur auf Nachfrage schickt, ist eine Zeile in der Liste entfernt.

Aus demselben Grund wird `nc:creation_time` nicht angefragt — das Handbuch sagt, es ist derselbe Wert wie `DAV:creationdate`.

Kosten der Umkehr: keine. Eine Zeile je Eigenschaft.

Umgesetzt in [#13](https://github.com/ernolf/WinDAV/pull/13).

## 48. OCS Version 2, und der Umschlag wird vor der Nutzlast gelesen

Gesprochen wird durchgehend `ocs/v2.php`. Version 1 antwortet 200, was auch immer passiert ist, und legt das Ergebnis allein in den Umschlag; Version 2 sagt es als HTTP-Status und wiederholt es innen. Geprüft wird trotzdem beides: der zweite Blick kostet einen Vergleich und deckt den Server ab, der 200 mit einem Fehler im Umschlag beantwortet.

Der Umschlag selbst ist nicht generisch. `OcsPayload.Data` ist ein `JsonElement`, und gebunden wird erst, wenn der Status gelesen ist und dort ein Objekt steht. Grund: ein fehlgeschlagener Aufruf trägt `"data":[]` an der Stelle, an der sonst das Objekt steht. Ein Modell dagegen zu binden wirft einen JSON-Fehler, bevor irgendwer gesehen hat, was der Server tatsächlich gesagt hat — und der Anrufer bekäme eine Ausnahme, die nichts mit seinem Problem zu tun hat.

Kosten der Umkehr: gering. Ein generischer Umschlag wäre eine Datei; die zwei Zeilen, die aus dem `JsonElement` ein Modell machen, verschwänden dabei.

Umgesetzt in [#14](https://github.com/ernolf/WinDAV/pull/14).

## 49. Gefragt wird nach der Kennung, nicht geglaubt, was die Anmeldung sagt

Nach `ocs/v2.php/cloud/user` wird gefragt, obwohl der Login Flow schon einen `loginName` mitliefert. Der Name ist das, was der Benutzer getippt hat, und eine Instanz darf dafür eine E-Mail-Adresse annehmen. In `remote.php/dav/files/<id>/` steht die Kennung, und die erfährt man nur, indem man fragt.

Das ist der Grund, warum OCS überhaupt vor `WinDav.Fs` kommt: ohne die Kennung gibt es keinen Pfad, unter dem ein eingehängtes Laufwerk seine Dateien fände.

Kosten der Umkehr: hoch. Sie zu streichen hieße, Anmeldenamen als Pfadbestandteil zu verwenden, und das geht auf jeder Instanz schief, die E-Mail-Anmeldung erlaubt.

In der Begründung abgelöst durch [54](#54-ein-konto-ist-ein-anmeldename-mit-seinem-passwort) und erneut durch [71](#71-vier-namen-für-ein-konto-uuid-id-userid-loginid); die Entscheidung bleibt stehen, der Grund hat sich geändert.

Umgesetzt in [#14](https://github.com/ernolf/WinDAV/pull/14).

Das Gegenstück in NcDavTray ist [`Get-NcUserId`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-NcUserId.ps1).

## 50. Der Browser wird nicht in der Herstellerschicht geöffnet

`LoginFlowClient` gibt eine Adresse heraus und öffnet nichts. Wie auf diesem Rechner ein Browser geöffnet wird, ist eine Frage der Maschine; diese Assembly kennt das Protokoll. `WinDav.Providers.Nextcloud` zielt auf `net10.0` und soll es bleiben — der erste `Process.Start` mit `UseShellExecute` wäre eine Windows-Zusage in einer Schicht, die keine gibt.

`WinDav.Cli` ist die Stelle, die den Browser öffnet, so wie sie die Stelle ist, an der `ISecretStore` eine Windows-Implementierung bekommt.

Kosten der Umkehr: gering. Es geht um einen Aufruf an genau einer Stelle; die Naht bleibt, wo sie ist.

Umgesetzt in [#14](https://github.com/ernolf/WinDAV/pull/14).

Das Gegenstück in NcDavTray ist [`Start-NcLoginFlow`](https://github.com/ernolf/NcDavTray/blob/main/modules/Start-NcLoginFlow.ps1).

## 51. Ein nicht gewährter Poll ist der Normalfall, kein Fehler

Der Server antwortet 404, solange der Benutzer den Zugriff nicht gewährt hat. `PollAsync` liest das als `null`, nicht als Ausnahme: Ausnahmen sind für das, was nicht vorgesehen ist, und hier ist es der überwiegende Teil aller Antworten.

Ein abgelaufener Token liest sich genauso, deshalb hat das Warten ein Ende. `WaitAsync` hört nach zwanzig Minuten auf, weil der Server einen Token so lange stehen lässt, und fragt einmal je Sekunde, wie es das Handbuch beschreibt. Beides sind Argumente mit Standardwert, damit ein Anrufer, der es besser weiß, nicht gegen die Klasse arbeiten muss.

Die Frist wird nach dem Poll geprüft und nicht davor: die letzte Frage ist die, die sich lohnt, und eine in der letzten Sekunde gewährte Anmeldung ist eine Anmeldung.

Kosten der Umkehr: mittel. `null` in eine Ausnahme zu verwandeln würde jede Schleife betreffen, die pollt — es sind zwei, und eine davon steht in der Klasse selbst.

Umgesetzt in [#14](https://github.com/ernolf/WinDAV/pull/14).

Das Gegenstück in NcDavTray ist [`Invoke-NcLoginFlowPoll`](https://github.com/ernolf/NcDavTray/blob/main/modules/Invoke-NcLoginFlowPoll.ps1).

## 52. Das App-Passwort wird gelöscht, aber nicht darauf bestanden

`DeleteAppPasswordAsync` löscht das Passwort, mit dem die Anfrage gesendet wurde. Es ist das, was ein entferntes Konto dem Server schuldet: das Passwort hört auf dem Server auf zu gelten und nicht nur in diesem Programm.

Scheitert es, sagt die Ausnahme, was passiert ist, und der Anrufer entfernt das Konto trotzdem. Das Handbuch sagt dasselbe. Der Benutzer kann ein liegengebliebenes App-Passwort in der Weboberfläche widerrufen; ein Konto, das sich nicht entfernen lässt, weil ein Server gerade nicht mag, ist der schlechtere Zustand.

Kosten der Umkehr: keine. Wer darauf bestehen will, fängt die Ausnahme nicht ab.

Umgesetzt in [#14](https://github.com/ernolf/WinDAV/pull/14).

Das Gegenstück in NcDavTray ist [`Revoke-NcAppPassword`](https://github.com/ernolf/NcDavTray/blob/main/modules/Revoke-NcAppPassword.ps1).

## 53. Der Browser wird gewählt, und die Adresse lässt sich kopieren

Die Oberfläche, die eine Anmeldung anstößt, öffnet nicht wortlos den Standardbrowser. Sie zeigt eine Auswahl der auf dem Rechner installierten Browser mit dem Standardbrowser vorbelegt, und sie gibt die Adresse zum Kopieren heraus. Beides ist Pflicht, nicht Zierrat.

Der Grund ist die Anmeldung selbst. Wer in einem anderen Browser bereits mit dem richtigen Konto angemeldet ist, gewährt dort in einem Klick, während der Standardbrowser ihn durch die ganze Anmeldung samt zweitem Faktor schickt. Wer sich als jemand anderes anmelden will, braucht ein privates Fenster, und dorthin kommt er nur über die kopierte Adresse. Ein zweiter Rechner oder ein Telefon ist derselbe Fall.

Was das für die Schichten heißt, steht in [50](#50-der-browser-wird-nicht-in-der-herstellerschicht-geöffnet): `LoginFlowClient` liefert die Adresse und wartet, mehr nicht. Die Auswahl gehört zu `WinDav.Cli` und zur späteren Oberfläche. Das Kommandozeilenprogramm erfüllt es, indem es die Adresse ausgibt und den Standardbrowser öffnet; die Oberfläche erfüllt es mit dem Dialog, den NcDavTray heute schon hat — Auswahlliste, „Open the login page", „Copy URL", „Cancel", und das Fenster schließt sich von selbst, sobald der Server die Anmeldung bestätigt hat.

Kosten der Umkehr: keine für die Schichten darunter, denn dort ändert sich nichts. Für den Benutzer ist es der Unterschied zwischen einer Anmeldung, die er führen kann, und einer, die ihn führt.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

Die Gegenstücke in NcDavTray sind [`Get-InstalledBrowsers`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-InstalledBrowsers.ps1) und [`Open-UrlInBrowser`](https://github.com/ernolf/NcDavTray/blob/main/modules/Open-UrlInBrowser.ps1).

## 54. Ein Konto ist ein Anmeldename mit seinem Passwort

Der Login Flow gibt einen Namen und ein Passwort heraus. Dieser eine Name geht an beide Stellen: in den DAV-Pfad und in die Authentifizierung. Er muss es, denn Nextcloud legt den Anmeldenamen der gewährenden Sitzung im Datensatz des App-Passworts ab und weist den Token unter jeder anderen Schreibweise zurück — der Server sagt dazu `App token login name does not match` und nennt `tokenLoginName` und `sessionLoginName` nebeneinander. Beide Schreibweisen erreichen dieselben Dateien; der Pfad nimmt die E-Mail-Adresse ebenso an wie die Kennung.

NcDavTray tut mehr als das: es erkennt dasselbe Konto unter zwei Schreibweisen wieder und schaltet beide gleich. Das wird nicht übernommen. Der Grund dieser Logik liegt nicht in der Anmeldung, sondern im Microsoft-Mini-Redirector, der je Serveridentität eine Sitzung führt. Der Trick mit `@ssl` und `@ssl@443` hebt das auf zwei, und `id@server` und `email@server` gelten dort als zwei verschiedene Identitäten — zwei Schreibweisen eines Kontos verbrauchen also beide Plätze. Das ist in <https://github.com/ernolf/NcDavTray/wiki/Server-identities> aufgeschrieben, und es ist einer der Gründe, aus denen WinDAV überhaupt entsteht. WinDAV hängt über WinFsp ein und kennt diese Grenze nicht, es gibt also nichts zu sparen.

Die Kennung aus OCS behält trotzdem einen Zweck: sie sagt, zu welchem Konto eine Anmeldung gehört. Ein späterer Wartungsschritt kann damit anbieten, zwei Einträge zusammenzulegen, die unter der Haube dasselbe Konto sind. Zum Einhängen wird sie nicht gebraucht.

Damit ist die Begründung aus [49](#49-gefragt-wird-nach-der-kennung-nicht-geglaubt-was-die-anmeldung-sagt) überholt: der Pfad wird nicht aus der Kennung gebaut. Die Entscheidung, die Kennung abzufragen, bleibt — mit diesem Grund statt jenem.

Kosten der Umkehr: gering. Eine spätere Gleichschaltung setzt auf dem auf, was hier steht, und nimmt nichts zurück.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

Die Gegenstücke in NcDavTray sind [`Confirm-LoginNameSwitch`](https://github.com/ernolf/NcDavTray/blob/main/modules/Confirm-LoginNameSwitch.ps1) und [`Switch-AccountLoginName`](https://github.com/ernolf/NcDavTray/blob/main/modules/Switch-AccountLoginName.ps1).

## 55. Hrefs werden entschlüsselt und segmentweise verglichen

`DavPath.FromHref` vergleicht die Basis und den vom Server geschriebenen href nicht mehr als Zeichenketten, sondern Segment für Segment und in entschlüsselter Form.

Der Anlass war ein Konto, das über eine E-Mail-Adresse angemeldet wurde. Dieses Programm schreibt ein Segment escaped, also `ernolf.gradenwitz%40gmail.com`; der Server schreibt im Multistatus `ernolf.gradenwitz@gmail.com`. Beides benennt dieselbe Sammlung, und der Vergleich der geschriebenen Formen hat sie für zwei verschiedene gehalten. Die Antwort war fehlerfrei, die Anfrage auch, und trotzdem endete jedes Auflisten in `Protocol`.

Der segmentweise Vergleich behebt nebenbei einen zweiten Fehler: ein `StartsWith` auf dem ganzen Pfad hält `/files/ernolfine` für etwas unterhalb von `/files/ernolf` und liefert `ine` als Namen zurück. Ein Segment endet, wo es endet.

Kosten der Umkehr: keine. Es ist eine Stelle, und sie ist die einzige, die Escaping überhaupt anfasst.

Umgesetzt in [#15](https://github.com/ernolf/WinDAV/pull/15).

## 56. WinFsp wird als NuGet-Bindung eingebunden, der Treiber ist eine Mindestanforderung

Die verwaltete Bindung kommt als `PackageReference` auf `winfsp.net` in der Fassung `2.1.25156` und ist damit in `packages.lock.json` festgenagelt. Die Alternative wäre ein `Reference` mit `HintPath` auf `winfsp-msil.dll` im Installationsverzeichnis gewesen. Sie ist verworfen: sie bindet das Bauen an einen installierten Treiber, zwingt die CI, dafür eine MSI zu installieren, und macht die Fassung der Bindung zu dem, was auf der jeweiligen Maschine zufällig liegt.

Beides ändert nichts daran, dass der Treiber aus der MSI kommen muss. Die Bindung lädt `winfsp-x64.dll` über `LoadLibraryW` und, wenn das misslingt, über `InstallDir` aus der Registrierung. Gebaut wird ohne MSI, eingehängt wird nie ohne.

Welche Fassungen zusammengehen, steht in `CheckVersion()` im statischen Konstruktor von `Api`: geworfen wird, wenn `Info.FileMajorPart != VersionMajor || Info.FileMinorPart > VersionMinor`. `Info` ist die Bindung, `Version` der Treiber. Die Hauptnummer muss übereinstimmen, und die Nebennummer der Bindung darf die des Treibers nicht überschreiten. Eine 2.1-Bindung läuft also auf 2.1 und auf 2.2, eine 2.2-Bindung auf 2.1 nicht — sie wirft `TypeLoadException` beim ersten Zugriff, noch bevor irgendetwas eingehängt ist.

Daraus folgt die Form der Systemanforderung: WinDAV verlangt WinFsp **ab** einer Fassung, nicht eine bestimmte. Die Bindung ist der Mindeststand, und sie wird so niedrig gewählt, wie es reicht.

Auf der Entwicklungsmaschine liegt trotzdem der Treiber 2.2B4. In 2.1 stecken vier veröffentlichte Sicherheitslücken, darunter CVE-2026-3006, zu der der Autor selbst zum Aktualisieren auffordert. 2.2 behebt außerdem Verklemmungen, die in unserem Kernpfad liegen: gecachte Schreibvorgänge unter Speicherdruck (#677) und das gewaltsame Beenden eines Dateisystems (#680, #682), was bei einem Netzlaufwerk der Regelfall ist, sobald der Server wegbricht. Die bessere Shell-Unterstützung des Network Providers für Dateisysteme ohne Launcher betrifft genau unsere Betriebsart.

Welche MSI der Installer später mitbringt, wird beim Release entschieden, je nachdem ob 2.2 bis dahin über den Beta-Stand hinaus ist. Vor dem Release ist einmal in einer virtuellen Maschine zu belegen, dass die angegebene Mindestfassung wirklich trägt.

Kosten der Umkehr: gering. Die Bindung anzuheben ist eine Zeile in der `.csproj` und ein `dotnet restore`, damit die Sperrdatei nachzieht. Der Preis liegt nicht im Bauen, sondern in der Folge: mit der Bindung steigt die Mindestanforderung für alle Anwender, und der Installer muss dann die passende MSI mitbringen.

Umgesetzt in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 57. Ein Mount ist ein Netzlaufwerk, kann aber als lokaler Datenträger auftreten

`FileSystemHost.Prefix` entscheidet, als was Windows einen Mount einordnet. Ist er gesetzt, steht das Laufwerk unter „Netzwerkadressen" und gilt als Netzlaufwerk; ist er leer, steht es unter „Geräte und Laufwerke" und gilt als lokale Platte. Beides wurde im Spike ([13](#13-winfsp-als-dateisystem-host)) gesehen, beides kostet eine Zeile.

Die Vorgabe ist das Netzlaufwerk, weil es die Wahrheit über die Sache ist: die Daten liegen auf einem Server, und Programme, die über Netz anders sperren oder puffern, sollen das tun können. Dazu kommt der UNC-Pfad `\server\share`, der ohne Laufwerksbuchstaben ansprechbar ist.

Der lokale Datenträger bleibt als Schalter erreichbar. Das ist kein Notbehelf, sondern ein Können: der Microsoft-WebClient kann es nicht, weil er ausschließlich Netzlaufwerke kennt. Wer eine Anwendung hat, die auf Netzpfaden zickt, stellt um und bekommt eine Platte.

Kosten der Umkehr: eine Eigenschaft am Host. Sie wird beim Einhängen gesetzt und danach nicht mehr angefasst.

Umgesetzt in [#16](https://github.com/ernolf/WinDAV/pull/16) und [#17](https://github.com/ernolf/WinDAV/pull/17).

## 58. Name und Symbol eines Mounts gehören dem Benutzer

Jeder Mount trägt einen Namen, der vorbelegt und überschreibbar ist. Vorbelegt wird wie in NcDavTray: `anmeldename@server` für die Wurzel eines Servers, sonst der Name des Ordners. Der Benutzer kann ihn beim Anlegen ändern und später bearbeiten.

Das Symbol ist eine Wahl aus dreien, für jeden Mount einzeln:

- **Das Standardsymbol für Netzlaufwerke.** Es entsteht dadurch, dass nichts geschrieben wird: kein `DefaultIcon`, und ein vorhandenes wird entfernt. Wer nichts Besonderes will, soll auch nichts in seiner Registrierung stehen haben.
- **Das Favicon des Servers.** Damit sieht man im Explorer, zu welcher Instanz ein Laufwerk gehört, ohne den Namen zu lesen. Das ist die Vorbelegung, weil sie ohne Zutun zustande kommt: geholt wird es beim Anlegen des Mounts, so wie es [`Get-FavIconFilePath.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-FavIconFilePath.ps1) in NcDavTray tut.
- **Ein Symbol nach Wahl.** Es kommt aus einer Sammlung, die WinDAV mitbringt und die noch anzulegen ist; die Wahl ist eine Liste mit Vorschau. Wer eine eigene `.ico` hat, wählt stattdessen sie aus dem Dateisystem. Kopiert wird sie dorthin, wo auch die Favicons liegen, damit der Wert in der Registrierung auf einen Pfad zeigt, der dem Mount gehört, und nicht auf einen Ordner, aus dem die Datei zufällig stammte und der morgen leer sein kann.

Für alle drei bleibt gleich, wo es steht, in welcher Form (`"<pfad>.ico, 0"`) und dass es zyklisch nachgezogen wird. Die Wahl entscheidet nur, welcher Pfad dort steht — oder ob dort überhaupt etwas steht.

Offen, und beim Anlegen der Sammlung zu entscheiden: was darin ist und unter welcher Lizenz. Eine Sammlung, deren Herkunft sich nicht belegen lässt, kommt nicht ins Repo; das ist dieselbe Regel wie für jede andere Datei darin.

Der Weg dorthin ist in NcDavTray fertig entwickelt und wird von dort übernommen, nicht neu erforscht; neu ist allein, dass es beim Symbol etwas zu wählen gibt. Er spielt sich vollständig in der Registrierung ab, an zwei verschiedenen Stellen:

- **Der Name** unter `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2\<Schlüssel>` im Wert `_LabelFromReg` (REG_SZ). Der Schlüsselname wird gebildet, wie der Explorer ihn bildet: kein Laufwerksbuchstabe, `##` voran, die Pfadteile mit `#` verbunden, also `##server#pfad`. NcDavTray schreibt die kanonische Form ohne `DavWWWRoot` und prüft beim Lesen zusätzlich die Form mit `DavWWWRoot` und eine Geschwisterform mit angehängtem `#`, weil manche Windows-Stände sie anlegen. Fehlt der Schlüssel, wird er erzeugt.
- **Das Symbol** unter `HKCU\Software\Classes\Applications\Explorer.exe\Drives\<X>\DefaultIcon` im Standardwert, als `"<pfad>.ico, 0"`. Das hängt am Laufwerksbuchstaben, nicht an der Einhängetechnik, und sollte deshalb unverändert übernehmbar sein.

Beides wird nicht einmalig geschrieben, sondern **beobachtet und nachgezogen**: NcDavTray prüft zyklisch, ob Name und Symbol noch stehen, und schreibt sie andernfalls erneut. Diese Idempotenz ist Teil des Verfahrens, nicht ein Zusatz. Die Vorlage sind [`Set-MP2LabelExactExact.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Set-MP2LabelExactExact.ps1), [`Set-DriveIconHKCU.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Set-DriveIconHKCU.ps1), [`Get-MP2KeyNames.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-MP2KeyNames.ps1), [`Test-MP2LabelApplied.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Test-MP2LabelApplied.ps1), [`Test-DriveIconApplied.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Test-DriveIconApplied.ps1) und [`Ensure-BrandingTick.ps1`](https://github.com/ernolf/NcDavTray/blob/main/modules/Ensure-BrandingTick.ps1) in NcDavTray.

Am Spike ([13](#13-winfsp-als-dateisystem-host)) gemessen und bestätigt. Der Explorer legt für einen WinFsp-Mount mit Prefix `\windav-spike\empty` von sich aus den Schlüssel `##windav-spike#empty` an, also genau die Form, die NcDavTray für Mounts des Mini-Redirectors bildet. Er belegt ihn dabei mit `_LabelFromDesktopINI`; ein danebengeschriebenes `_LabelFromReg` setzt sich durch. Aus `empty (\windav-spike) (X:)` wurde `Nextcloud <server> (X:)`, und `DefaultIcon` unter `Drives\X` ersetzte das Laufwerkssymbol durch das Server-Favicon. Beide Werte einzeln entfernt, beide Anzeigen fielen auf den Ausgangszustand zurück. Die Mechanik aus NcDavTray ist damit unverändert übertragbar, und der Prefix allein liefert ohne jedes Zutun schon einen brauchbaren Namen.

Gemessen wurde dabei auch, dass der Explorer die beiden Ansichten getrennt zwischenspeichert: der Name schlug zuerst in der Liste durch, das Symbol zuerst im Navigationsbaum, und beim Entfernen entsprechend umgekehrt. Das ist kein Fehler des Verfahrens, sondern genau der Grund für das zyklische Nachziehen im Absatz darüber.

Kosten der Umkehr: keine für das Dateisystem. Name und Symbol sind Einträge neben dem Mount und ändern nichts an dem, was eingehängt ist.

Umgesetzt in [#20](https://github.com/ernolf/WinDAV/pull/20).

## 59. Der Fernpfad wird einmal gesetzt, und zwar am Anbieter

Es gibt zwei Stellen, an denen ein Pfad die Wurzel eines Mounts festlegen kann: `ProviderSettings.RemotePath` verwurzelt den Anbieter, `MountSettings.RemotePath` verwurzelt das Dateisystem, das ihn benutzt. Beide zusammen wenden denselben Pfad zweimal an, und der Mount zeigt auf `/Documents/Documents`. Das ist kein Fehler, den ein Test findet, solange nur eine der beiden Stellen belegt wird — es ist einer, der beim ersten Zusammenbau auftritt.

Gesetzt wird deshalb der Anbieter. Er ist die Stelle, an der die Beschränkung auch etwas wert ist: was oberhalb der Wurzel liegt, ist für ihn nicht erreichbar, egal wer ihn benutzt. Das Dateisystem bleibt bei `/` und reicht durch. Die Wurzel des Dateisystems bleibt trotzdem, was sie ist, denn ein zweiter Verbraucher darf durchaus anders verwurzeln als das Kommando.

Kosten der Umkehr: eine Zeile in `MountCommand`. Beide Wege führen zum selben Laufwerk; die Wahl entscheidet nur, welche Schicht die Grenze kennt.

Umgesetzt in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 60. Ein Kennwort wird erfragt, nie übergeben

`mount` hat keine Option für das Kennwort. Wer eines braucht, wird danach gefragt, und die Eingabe erscheint nicht auf dem Schirm. Der Grund ist nicht Vorsicht, sondern die Beobachtbarkeit einer Befehlszeile: sie steht in der Verlaufsdatei der Shell und in der Prozessliste, aus der sie jedes Programm mit den Rechten des Benutzers auslesen kann.

Umgeleitete Eingabe wird trotzdem gelesen, damit `windav mount … < datei` in einem Skript funktioniert. Das ist die Stelle, an der Automatisierung heute möglich ist; das eigentliche Mittel dafür wird der Kontospeicher, sobald es ihn gibt, und dann verschwindet auch die Frage.

Kosten der Umkehr: gering, aber die Umkehr ist nicht vorgesehen. Eine Option ließe sich hinzufügen, ohne etwas zu brechen — sie wäre nur eine Einladung, das Kennwort dorthin zu schreiben, wo es nicht hingehört.

Umgesetzt in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 61. Ein Mount lebt so lange wie der Befehl, der ihn hält

`windav mount` hängt ein und bleibt stehen, bis Strg+C kommt. Ein Mount gehört dem Prozess, der ihn hält; endet der Prozess, ist das Laufwerk weg. Ein Befehl, der einhängt und sich beendet, müsste also einen zweiten Prozess hinterlassen, und damit hätte man einen Dienst gebaut, ohne einen geschrieben zu haben.

Der Dienst kommt später und ist etwas anderes: er startet ohne angemeldeten Benutzer, überlebt das Abmelden und wird verwaltet statt bedient. Dieses Kommando ist das, womit ein Mensch die Sache laufen sieht, und es zeigt beim Einhängen, wo das Laufwerk liegt, unter welchem Netznamen es zusätzlich erreichbar ist und mit welcher WinFsp-Fassung es arbeitet.

Vor dem Einhängen steht genau eine Anfrage an den Server. Sie kostet einen Umlauf und erspart den Fall, dass ein falsches Kennwort oder ein nicht vorhandener Pfad erst hinterher auffällt — dann nämlich als Fehlermeldung in jedem Fenster, das das Laufwerk anfasst, statt als ein Satz an der Stelle, an der er noch etwas nützt.

Kosten der Umkehr: keine. Der Dienst wird dieselben Bausteine benutzen und nur anders leben.

Umgesetzt in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 62. Ein Fehlschlag ist ein Satz und eine Zahl

Beendet wird mit `0`, wenn getan wurde, was verlangt war, mit `2`, wenn die Befehlszeile falsch war und nichts versucht wurde, und mit `1`, wenn der Versuch nicht geglückt ist. Die Trennung ist die, die ein Skript braucht: `2` heißt „so nicht", `1` heißt „so schon, aber es ging nicht".

Gefangen wird nur, was benannt ist — Bedienfehler, unbekannter Anbieter, unvollständige Einstellungen, ein Fehlschlag des Anbieters, eine Absage von Windows, ein fehlender Treiber, der Abbruch. Alles andere fällt durch und wird als das gemeldet, was es ist: ein Fehler im Programm, mit dem Stapel, der ihn zeigt. Ein pauschales `catch` würde daraus eine Zeile machen, die niemandem hilft.

Der fehlende Treiber bekommt eine eigene Meldung, weil er der wahrscheinlichste Fehlschlag auf einer frischen Maschine ist und weil er nicht als das auftritt, was er ist: die Bindung wirft `TypeInitializationException` mit `DllNotFoundException` oder `TypeLoadException` darin, und keine dieser Meldungen sagt, dass eine MSI fehlt.

Kosten der Umkehr: keine. Die Zahlen stehen an einer Stelle in `Program`.

Umgesetzt in [#17](https://github.com/ernolf/WinDAV/pull/17).

## 63. Ein Datum auf der Epoche gilt als nicht gesagt

`DAV:creationdate` ist eine Pflichteigenschaft: ein Server, der keine Erstellungszeit hat, muss trotzdem eine nennen, und was er nennt, ist die Unix-Epoche. Nextcloud macht das für praktisch jede Datei. Wörtlich gelesen ist das ein gültiges Datum, und der Explorer zeigt es auch so an: **1. Januar 1970, 01:00:00**, bei jeder Datei im Mount.

Gelesen wird es deshalb als Abwesenheit. `DavResource.CreationDate` ist `null`, sobald der gelesene Zeitpunkt `DateTimeOffset.UnixEpoch` ist, und damit greift der Rückfall, den `WinDav.Fs` von Anfang an hat: keine Erstellungszeit, also die Änderungszeit. Verglichen wird der Zeitpunkt, nicht die Zeichenfolge — `1970-01-01T01:00:00+01:00` ist derselbe Moment und wird genauso behandelt.

Die Alternative wäre gewesen, das im Dateisystem zu tun statt in der Protokollschicht. Dagegen spricht, dass es keine Eigenheit des Mounts ist, sondern eine des Protokolls: jeder Verbraucher von `DavResource` bekäme sonst dasselbe falsche Datum und müsste dieselbe Regel noch einmal aufschreiben.

Kosten der Umkehr: eine Zeile. Was verloren geht, ist eine Datei, die wirklich am 1. Januar 1970 angelegt wurde — der Fall, den es nicht gibt, gegen den, den es gerade gab.

Umgesetzt in [#18](https://github.com/ernolf/WinDAV/pull/18).

## 64. Frei ist, was der Server sagt — gesamt ist frei plus belegt

Windows verlangt für ein Laufwerk zwei Zahlen, und ein Konto ohne Kontingent hat nur eine davon: was es hält, ist eine Größe, was darin frei ist, ist keine. RFC 4331 hat für diesen Fall nichts vorgesehen — dort sind `quota-available-bytes` und `quota-used-bytes` eine Anzahl Bytes, und eine Anzahl ist nie negativ. Nextcloud antwortet trotzdem `-1`, `-2` oder `-3` (nicht ausgerechnet, unbekannt, kein Kontingent). Alle drei werden als Abwesenheit gelesen, so wie die Epoche bei `DAV:creationdate` (Entscheidung [63](#63-ein-datum-auf-der-epoche-gilt-als-nicht-gesagt)).

Gerechnet wird danach nach einer Regel: **frei** ist, was der Server sagt, sonst `Headroom`; **gesamt** ist frei plus belegt, wobei ein fehlendes Belegt als null in die Summe eingeht — nicht als Schätzung, sondern weil eine Summe ohne Summanden die Summe selbst ist.

`Headroom` ist die alte Konstante `Capacity` unter neuem Namen und in neuer Rolle. Sie war das ganze Laufwerk; sie ist jetzt der Platz oberhalb des Belegten. Das ist der ganze Unterschied zwischen „ein Konto mit 200 GB und ohne Kontingent ist zu einem Fünftel voll" und „es hat 200 GB und Platz".

Verworfen: die Gesamtgröße aus dem Belegten hochrechnen, wenn das Freie fehlt. Das wäre eine Grenze, die der Server nie genannt hat. Ebenso verworfen: ein Rechenfehler als Fehler durchreichen — `GetVolumeInfo` fängt den Fehlschlag und zeigt die Headroom-Ansicht, weil ein Laufwerk, das seine eigene Größe mit einem Fehler beantwortet, kaputt aussieht.

Kosten der Umkehr: gering. Die Regel steht in drei Zeilen in `GetVolumeInfo`; das Lesen der beiden Eigenschaften ist davon unberührt und bleibt auch dann richtig, wenn die Anzeige anders entschieden wird.

Umgesetzt in [#19](https://github.com/ernolf/WinDAV/pull/19).

## 65. Name und Symbol werden geschrieben, nachgezogen und wieder weggenommen

Entscheidung [58](#58-name-und-symbol-eines-mounts-gehören-dem-benutzer) legt fest, was der Explorer zeigen soll; hier steht, wie. Das Verfahren ist das aus NcDavTray, an drei Stellen bewusst enger gefasst.

**Wo es liegt.** In `WinDav.Fs`, ohne neues Projekt. Es ist kein Dateisystem, aber es ist Teil dessen, was ein Mount nach außen darstellt, und es lebt und stirbt mit ihm. Ein eigenes Projekt dafür brächte eine Sperrdatei, einen Eintrag in der Lösung und einen Schritt mehr im Workflow, alles für zwei Klassen.

**Weggenommen wird alles, was den Mount beschreibt.** Der MountPoints2-Schlüssel steht für diesen einen Mount und für nichts sonst. Ist der Mount weg, beschreibt alles darin ein Laufwerk, das es nicht gibt — auch das `_LabelFromDesktopINI`, das der Explorer selbst hineinschreibt. Er kommt deshalb ganz weg, so wie NcDavTray es immer gehalten hat; der Explorer legt ihn für den nächsten Mount von sich aus wieder an.

`Drives\<X>` ist der andere Fall: der Schlüssel hängt am Laufwerksbuchstaben, und der überlebt den Mount. Was ein anderes Programm daran gehängt hat, gehört nicht uns. Weg kommt dort der Unterschlüssel `DefaultIcon`, und der Buchstabe selbst nur dann mit, wenn danach nichts mehr in ihm steht — was heißt, dass er uns allein gehörte. Ein leerer Schlüssel, den niemand mehr liest, ist Müll, und Müll bleibt nicht liegen.

**Ein Schlüsselname, nicht drei.** Bei NcDavTray hängt der Mount am Windows-Redirector, deshalb prüft es zusätzlich die Form mit `DavWWWRoot` und eine Geschwisterform mit angehängtem `#`. Bei WinFsp bildet der Explorer den Namen aus dem UNC-Prefix, den wir selbst setzen; am Spike ([13](#13-winfsp-als-dateisystem-host)) gemessen wurde genau `##windav-spike#empty` und sonst nichts. Wir schreiben außerdem immer selbst und lesen nur zurück, was wir geschrieben haben — die Suche über mehrere Formen hat hier keinen Gegenstand. Kommt eine zweite Form je vor, ist sie drei Zeilen.

**Erst lesen, dann schreiben.** `Ensure` prüft, bevor es schreibt, und meldet der Shell nur etwas, wenn tatsächlich etwas geschrieben wurde. Das Schreiben selbst wäre billig; das `SHChangeNotify` alle fünf Sekunden wäre es nicht.

**Fehler bleiben im Verfahren.** Eine Registrierung, die sich nicht schreiben lässt, ist ein Laufwerk unter dem Namen, den Windows vergeben hat — also ein Laufwerk, das funktioniert. `UnauthorizedAccessException`, `SecurityException` und `IOException` werden gefangen und der nächste Tick versucht es erneut. Alles andere reist weiter.

**Der Testschlüssel.** Der Konstruktor nimmt einen Präfix unter `HKCU`, unter den beide Pfade gelegt werden. Ohne ihn schreibt jeder Testlauf in die Shell dessen, der ihn startet. Unter einem eigenen Schlüssel unterbleibt auch die Meldung an die Shell, denn dort steht nichts, was sie lesen könnte.

**Das Symbol wird noch nicht kopiert.** Entscheidung [58](#58-name-und-symbol-eines-mounts-gehören-dem-benutzer) will die gewählte `.ico` dorthin kopiert haben, wo auch die Favicons liegen. Solange es weder Favicon-Abruf noch Sammlung gibt, gibt es diesen Ort nicht; `--icon` nimmt den Pfad, wie er dasteht, absolut gemacht. Das Kopieren gehört in die Scheibe, die die Auswahl bringt — dort ist es auch erst nötig, weil die Datei dann aus einem beliebigen Ordner kommt.

Kosten der Umkehr: keine für den Mount. Name und Symbol sind Einträge daneben; fällt das Ganze weg, heißt das Laufwerk wieder, wie Windows es nennt.

Umgesetzt in [#20](https://github.com/ernolf/WinDAV/pull/20).

Die Gegenstücke in NcDavTray sind [`Apply-WebDavBranding`](https://github.com/ernolf/NcDavTray/blob/main/modules/Apply-WebDavBranding.ps1) und [`Remove-DriveIconHKCU`](https://github.com/ernolf/NcDavTray/blob/main/modules/Remove-DriveIconHKCU.ps1).
## 66. Ein Vorrat, der sich wie ein Sync-Client anfühlt, ohne einer zu sein

[Zielsetzung](https://github.com/ernolf/WinDAV/wiki/Zielsetzung#5-was-windav-nicht-ist) sagt „kein Sync-Client", und das bleibt so. Was daneben fehlte, ist die Zusage, die ein eingebundenes Laufwerk erst brauchbar macht: dass Blättern nicht wartet und dass eine große Datei nicht zweimal über die Leitung geht. Beides ist kein Synchronisieren, beides ist Zwischenspeichern — es sah nur deshalb nach Synchronisieren aus, weil der Windows-WebClient es so schlecht kann, dass man es für unmöglich hält.

**Die Grenze, die es vom Sync-Client trennt: nichts überlebt einen Neustart.** Kein Vorrat, keine Kopie, kein Zustand. Damit gibt es nichts, was auseinanderlaufen kann, also auch nichts zu versöhnen: keinen Konfliktordner, keine zweite Wahrheit, keine Frage „welche Fassung gilt". Was auf der Platte liegt, ist ein Abfall des laufenden Mounts und wird mit ihm weggeräumt — Entscheidung [61](#61-ein-mount-lebt-so-lange-wie-der-befehl-der-ihn-hält) gilt auch für das, was er zwischenspeichert.

**Drei Teile, und sie sind nicht dasselbe.**

**Der Metadatenvorrat** ist, was ein Laufwerk schnell macht. Beim Einbinden fängt ein Durchlauf im Hintergrund an, `PROPFIND` mit `Depth: 1`, breitenweise, und trägt zusammen, was überhaupt da ist. Danach hält `notify_push` ihn aktuell. Ein Ordner, der schon durchlaufen wurde, wird aus dem Vorrat beantwortet, ohne den Server zu fragen. Ein ganzes Konto in einem Zug zu holen wäre einfacher und geht nicht: `Depth: infinity` lehnen die meisten Server ab. Wie weit der Durchlauf vorauseilt und was er bei einem großen Konto kostet, ist zu messen, bevor es zugesagt wird.

**Der Inhaltscache** ist, was eine große Datei erträglich macht. Was einmal gelesen wurde, bleibt liegen, solange der Mount lebt. Der Anlass ist beobachtet, nicht ausgedacht: der WebClient wirft seine Kopie so früh weg, dass ein Video, das man anhält und weiterlaufen lässt, erneut vollständig geholt wird. Bei kleinen Dateien merkt das niemand, bei vier Gigabyte ist es der Unterschied zwischen brauchbar und unbrauchbar. Der Anwender soll davon nichts sehen, außer dass es beim zweiten Mal sofort da ist.

**Das Anheften** ist dasselbe, nur vorgezogen: „lokal verfügbar halten" auf einem Ordner oder einer Datei holt sie jetzt statt beim ersten Zugriff und schützt sie davor, dass der Vorrat sie wieder hergibt. Über die CLI und später die Oberfläche in jedem Fall. Ob auch über das Kontextmenü des Explorers, hängt daran, was eine Shell-Erweiterung unter Windows 11 heute kostet; das ist eine offene Frage und wird nicht vorher zugesagt.

**Wo es liegt.** Unter `%LOCALAPPDATA%`, nicht bei der Konfiguration. Ein wanderndes Profil trägt keinen Dateivorrat über das Netz, und da nichts davon einen Neustart überleben soll, ist ein übrig gebliebenes Verzeichnis der Rest eines Absturzes und wird beim nächsten Start weggeräumt.

Verworfen: die Cloud Files API, mit der der OneDrive-Client seine Platzhalter, sein „Immer auf diesem Gerät behalten" und seine Statusspalte im Explorer bekommt. Sie gibt genau die Oberfläche, die hier beschrieben ist, und sie kostet den Kern: sie setzt einen echten lokalen Ordner voraus, dessen Inhalt ein Synchronisierungsmodul verwaltet, nicht ein eingebundenes Dateisystem. Das ist der Sync-Client, den WinDAV nicht baut. Beides zugleich für denselben Baum geht nicht.

Kosten der Umkehr: gering, solange die Grenze steht. Ein Vorrat, der nichts überlebt, ist wegzulassen, ohne dass jemand Daten vermisst. Teuer würde erst der Schritt darüber hinaus — etwas, das einen Neustart überlebt, muss beim Start abgeglichen werden, und ab da ist es ein Sync-Client.

Noch nicht umgesetzt. Das Vorausholen der Verzeichnisse steht in [#27](https://github.com/ernolf/WinDAV/issues/27), die Invalidierung in [#42](https://github.com/ernolf/WinDAV/issues/42), der Inhaltscache samt Anheften in [#47](https://github.com/ernolf/WinDAV/issues/47).

## 67. Eine Oberfläche, und zwar im selben Produkt

Bis hierher war die Oberfläche als NcDavTray 3 geplant, das daneben kommen sollte. Das dreht sich um: sie kommt als Teil von WinDAV.

**Der Grund ist, was ein Anwender installieren muss.** Heute sind es zwei Dinge, WinFsp und WinDAV, und das ist schon eines mehr, als man gern erklärt. Ein drittes Programm, das nur da ist, um das zweite zu bedienen, ist keines wert. Wer WinDAV installiert hat, soll alles haben.

**Es kostet nichts an Substanz.** Die Erfahrung aus NcDavTray steckt längst im Projekt — Laufwerksbuchstaben, Beschriftung, Symbol, die Grenze von zwei Einbindungen je Host, der Umgang mit der Shell. Entschieden ist nur, wo die Bedienoberfläche wohnt, nicht was sie kann. Aus NcDavTray trägt weiterhin kein PowerShell-Code herüber, siehe [Zielsetzung](https://github.com/ernolf/WinDAV/wiki/Zielsetzung#5-was-windav-nicht-ist).

**Abwählbar im Installer.** Wer die CLI unter eigene Skripte legt, auf einem Server oder in einer Sitzung ohne Desktop, soll den Oberflächen-Teil weglassen können. Das ist der Punkt, an dem sich zeigt, ob die CLI wirklich der Vertrag ist, für den sie gedacht ist: was die Oberfläche kann, muss die CLI auch können, sonst ist die Abwahl eine Falle.

Offen und hier ausdrücklich nicht entschieden: ob die Oberfläche den Kern unmittelbar benutzt oder über die Named Pipe aus [#45](https://github.com/ernolf/WinDAV/issues/45) mit einem laufenden Dienst spricht. Das hängt an der Frage „Dienst oder Benutzer-Agent" ([#44](https://github.com/ernolf/WinDAV/issues/44)), die seit dem ersten Tag offen ist, und es wird zusammen mit ihr entschieden, nicht vorher.

Kosten der Umkehr: gering und rein äußerlich. Beides sind eigene ausführbare Dateien über demselben Kern; ob sie aus einem Installer kommen oder aus zweien, ändert an ihnen keine Zeile.

Noch nicht umgesetzt, verzeichnet in [#48](https://github.com/ernolf/WinDAV/issues/48).

## 68. Zwei Geheimnisspeicher hinter einer Naht, DPAPI zuerst

`ISecretStore` steht seit dem ersten Entwurf ohne Implementierung da. Sie kommt jetzt, und zwar doppelt: ein Dateispeicher über DPAPI, und später die Anmeldeinformationsverwaltung von Windows. Beide hinter derselben Naht, beide austauschbar, DPAPI zuerst.

**Die Begründung, die heute an `ISecretStore` steht, ist falsch und wird mitkorrigiert.** Dort steht, die Anmeldeinformationsverwaltung brauche ein Windows-Zielframework, das dieses Projekt nicht habe. Das stimmt nicht: `CredWriteW` und `CredReadW` sind gewöhnliche Aufrufe nach `advapi32.dll` und über P/Invoke aus `net10.0` erreichbar, ohne `net10.0-windows` und ohne das Windows-SDK-Paket. Die Naht bleibt richtig, der Grund war es nicht.

**Der wirkliche Grund für die Reihenfolge ist Prüfbarkeit.** Der DPAPI-Speicher ist ein Verzeichnis mit einer Datei je Geheimnis. Er nimmt seinen Pfad im Konstruktor entgegen, also läuft er im Test gegen ein Wegwerfverzeichnis, ohne im Profil des Entwicklers etwas zu hinterlassen und ohne dass ein abgebrochener Testlauf Reste in einem systemweiten Speicher lässt. Die Anmeldeinformationsverwaltung kann das nicht: sie ist ein Prozessweit sichtbarer Dienst mit einem flachen Namensraum, und ein Test dagegen schreibt in genau den Speicher, in dem auch die echten Geheimnisse des angemeldeten Benutzers liegen. Das ist der zweite Schritt wert, nicht der erste.

**Das Geheimnis liegt getrennt von der Konfiguration, unter `%LOCALAPPDATA%`.** Also `%LOCALAPPDATA%\windav\secrets\<ref>.bin`, während `config.json` unter `%APPDATA%\windav\` bleibt. Der Grund ist der Domänenfall: DPAPI verschlüsselt gegen einen Hauptschlüssel, der in `%APPDATA%\Microsoft\Protect\<SID>` liegt und nur mit einem servergespeicherten Profil mitwandert. Ein DPAPI-Blob, der neben der Konfiguration mitwandert und am Zielrechner nicht zu öffnen ist, ist eine Datei, die aussieht, als wäre sie da. Wer wirklich wandernde Geheimnisse braucht, bekommt sie über die Anmeldeinformationsverwaltung mit `CRED_PERSIST_ENTERPRISE`, und das ist genau der Fall, für den es den zweiten Speicher gibt. Der Ordner unter `%LOCALAPPDATA%` ist ohnehin nötig, weil der Inhaltscache aus [66](#66-ein-vorrat-der-sich-wie-ein-sync-client-anfühlt-ohne-einer-zu-sein) dort hingehört; es entsteht also keine zweite Wurzel, die es nicht sowieso gäbe.

**Was daraus folgt, wird ausgesprochen statt verschwiegen.** Auf einem zweiten Rechner mit servergespeichertem Profil ist das Konto da und das Geheimnis nicht. Dann sagt `AccountConnector` den Satz, der dafür schon geschrieben ist: das Konto verweist auf eine Anmeldeinformation, die nicht im Speicher ist. Das ist eine Anweisung — Konto neu anmelden oder auf den anderen Speicher umstellen — und keine Störung, die man raten muss.

**Der Verweis ist die Kennung des Kontos, und der Speicher prüft ihn.** `SecretRef` wird kein zweiter Namensraum mit eigenen Regeln, sonst gibt es zwei Namen für dieselbe Sache. Weil aus dem Verweis ein Dateiname wird, nimmt der DPAPI-Speicher nur Verweise an, die einer sein können: Buchstaben, Ziffern, Punkt, Bindestrich, Unterstrich und das At-Zeichen, weil die abgeleitete Kennung `benutzer@server` lautet. Alles andere weist er ab, statt es zu ersetzen; ein Verweis, der still umgeschrieben wird, findet sein Geheimnis beim nächsten Mal nicht wieder.

Verworfen: das Geheimnis neben die Konfiguration zu legen (siehe oben, der Domänenfall macht es zur Attrappe). Verworfen ebenso ein eigenes Hauptpasswort mit selbstgebauter Ableitung — das ist Kryptographie, die dieses Projekt nicht schreiben will, und DPAPI ist genau der Dienst, der sie schon hat.

Kosten der Umkehr: gering. Die Naht ist der Punkt: was den Speicher wechselt, ist eine Zeile beim Bauen des Programms und ein Umzug der vorhandenen Geheimnisse, den ein Konto auch dadurch erledigen kann, dass es sich einmal neu anmeldet.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

## 69. Was eine Anmeldung ausgegeben hat, wird beim Entfernen zurückgegeben

`account remove` löscht das App-Passwort auch auf dem Server, nicht nur im örtlichen Speicher. Der Aufruf ist `DELETE ocs/v2.php/core/apppassword`, angemeldet mit genau diesem Passwort; `OcsClient.DeleteAppPasswordAsync` steht seit der OCS-Scheibe im Baum und war bis hierher ungenutzt.

**Der Grund liegt in der Art des Geheimnisses.** Ein über Login Flow v2 ausgegebenes App-Passwort ist von diesem Programm erzeugt, wird genau einmal ausgeliefert und ist nirgendwo sonst zu verwenden, weil es sich niemandem wieder sichtbar machen lässt. Bleibt es stehen, sammelt der Benutzer unter „Geräte & Sitzungen" Einträge, die nichts mehr bedeuten und die er nur noch von Hand einzeln wegräumen kann. NcDavTray räumt an dieser Stelle auf, und der Spike dieses Projekts ([13](#13-winfsp-als-dateisystem-host)) hat es ebenfalls getan und beim Beenden angeboten aufzuräumen.

**Zurückgegeben wird nur, was hier ausgegeben wurde.** Dafür steht `IssuedHere` am Konto. Ein Passwort, das der Benutzer mit `--user` selbst eingetippt hat, gehört ihm: er hat es im Webinterface angelegt, er kann es in einem zweiten Programm eingetragen haben, und es ungefragt zu widerrufen nähme ihm etwas weg, das nicht dieses Programm hergestellt hat. Der Name des Feldes vermeidet die Wörter für Anmeldedaten bewusst, denn der Test, der die Konfiguration danach absucht, ist ein Schutz und keine Formalie.

**Widerrufen wird vor dem Schreiben der Konfiguration.** Die Anfrage authentifiziert sich mit dem Geheimnis selbst, es muss also noch da sein, und der Anmeldename, unter dem der Server es annimmt, ist der aus [54](#54-ein-konto-ist-ein-anmeldename-mit-seinem-passwort). Danach erst wird die Konfiguration gespeichert und zuletzt das örtliche Geheimnis gelöscht.

**Ein Server, der sich weigert, hält das Entfernen nicht auf.** Ein Konto muss man auch dann loswerden, wenn der Server abgeschaltet, umgezogen oder unerreichbar ist, sonst ist ein Eintrag in der Konfiguration nur noch durch Editieren der Datei zu entfernen. Also: das Entfernen läuft durch, und eine Zeile auf dem Fehlerkanal nennt den Server und die Stelle im Webinterface, an der der Eintrag steht. Das ist eine Anweisung, kein Fehlschlag; der Rückgabewert bleibt 0.

**Vorher wird geprüft, ob noch etwas anderes mit demselben Passwort angemeldet ist.** Alle übrigen Konten desselben Servers werden aufgeschlossen und ihr Geheimnis mit diesem verglichen; findet sich dasselbe, wird nichts widerrufen und das andere Konto beim Namen genannt. Heute kann das nur bei eingetippten Passwörtern vorkommen, denn jede Anmeldung erzeugt ein eigenes. NcDavTray kann jedoch ein Konto duplizieren, also aus einem Konto zwei Ordner auf zwei Laufwerksbuchstaben machen; kommt das hier später dazu, ist auch ein aus dem Login Flow stammendes Passwort doppelt in Gebrauch. Die Prüfung kostet nichts und macht diesen Schritt vorher richtig. Verglichen wird nur innerhalb eines Servers, denn ein Widerruf dort geht ein Konto woanders nichts an; zwei Instanzen auf demselben Rechnernamen gelten dabei als eine, was höchstens ein Passwort stehen lässt, das hätte gehen können.

**Gefragt wird nur nach dem, was nicht hier ausgegeben wurde.** Ein Passwort aus dem Login Flow, das sonst niemand benutzt, wird kommentarlos gelöscht: es ist bloße Aufräumarbeit an etwas, das dieses Programm selbst angelegt hat. Bei einem eingetippten Passwort dagegen steht eine Frage mit der Vorgabe Nein, denn der Widerruf nähme etwas weg, das dem Benutzer gehört. Wo die Eingabe aus einer Datei oder einer Pipe kommt, sitzt niemand, der antworten könnte: das Zeilenende zählt als Nein, und das Passwort bleibt stehen. Das ist dieselbe Regel, nach der `Prompt` das Passwort liest, und deshalb braucht es dafür weder eine Option noch eine Sonderbehandlung.

Kosten der Umkehr: gering. Es ist ein Aufruf an einer Stelle und ein Feld in der Konfiguration, dessen Fehlen `false` bedeutet.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

Das Gegenstück in NcDavTray ist [`Revoke-NcAppPassword`](https://github.com/ernolf/NcDavTray/blob/main/modules/Revoke-NcAppPassword.ps1).

## 70. Ein Konto ist Server und Benutzer, und sein Geheimnis liegt unter einem eigenen Schlüssel

Zwei Dinge waren an der Buchführung falsch, und beide zeigen sich, sobald man dasselbe Konto zweimal anlegt.

**Nachgesehen, wie NcDavTray es macht.** In `src/csharp/NcDavTray.WinForms/Forms/SettingsForm.cs` bekommt jedes Konto beim Anlegen `new AccountId(Guid.NewGuid().ToString("D"))`, also eine Kennung ohne jeden Bezug zu Server oder Benutzer, und daneben steht in `AccountConfig` ein eigenes Feld `CredentialKey`, unter dem das DPAPI-geschützte Passwort zu finden ist. Ein zweites Konto mit demselben Rechnernamen und demselben Benutzernamen wird dort abgelehnt (`message.account_duplicate`), bevor irgendetwas angelegt wird. Die Mounts hängen als `Mappings` unter dem Konto; ein Konto zu duplizieren heißt dort, ein weiteres Mapping anzulegen, nicht ein weiteres Konto.

**Das Geheimnis bekommt einen eigenen Schlüssel.** Bisher war `secretRef` gleich der Kennung des Kontos, also `benutzer@server`. Damit war der Dateiname im Geheimnisspeicher ein vom Benutzer gewählter Text: er muss in den Zeichenvorrat aus [68](#68-zwei-geheimnisspeicher-hinter-einer-naht-dpapi-zuerst) passen, er ändert sich, sobald man ein Konto umbenennen können will, und zwei Konten mit derselben abgeleiteten Kennung greifen auf dieselbe Datei. Ab jetzt ist `secretRef` ein `Guid.NewGuid().ToString("N")`, 32 Stellen Hexadezimal, undurchsichtig und ohne Aussage. Er ist immer ein gültiger Dateiname, er kollidiert nicht, und er überlebt jede Umbenennung. Bestehende Konten behalten ihre bisherige Referenz; migriert wird nichts, weil sie nur nachgeschlagen und nie abgeleitet wird.

**Die Kennung des Kontos bleibt ein Name.** Hier wird NcDavTray bewusst nicht kopiert. Dort ist die Kennung eine GUID, weil niemand sie je sieht: die Oberfläche zeigt eine Liste, und man klickt eine Zeile an. Hier ist sie das Argument von `account remove` und der Wert von `mount.account`, wird also getippt. Eine GUID an dieser Stelle wäre nicht gründlicher, sondern nur unbenutzbar. Getrennt wird deshalb nicht Kennung von Konto, sondern Kennung von Geheimnis.

**Ein zweites Konto für denselben Server und denselben Benutzer wird abgelehnt.** Verglichen wird der Rechnername und der Anmeldename, beides ohne Rücksicht auf Groß- und Kleinschreibung, wie in NcDavTray. Zwei Mounts desselben Kontos sind zwei Mounts und kein zweites Konto. Die Prüfung auf die Kennung bleibt daneben bestehen, denn ein Mount nennt ein Konto beim Namen. Eine Lücke bleibt: wer dasselbe Konto einmal unter der E-Mail-Adresse und einmal unter der Kurzform anlegt und dabei beide Male ein eigenes `--id` angibt, kommt vorbei. Das zu schließen hieße, die kanonische Kennung aus OCS mitzuschreiben; das ist ein Feld mehr im Schema für einen Fall, den nur erreicht, wer ihn absichtlich herstellt.

**Abgelehnt wird erst, nachdem zurückgegeben wurde.** Beim Login Flow steht der Benutzername erst fest, wenn das Passwort bereits ausgegeben ist. Eine Ablehnung an dieser Stelle würde also genau das hinterlassen, was [69](#69-was-eine-anmeldung-ausgegeben-hat-wird-beim-entfernen-zurückgegeben) abschafft. Deshalb wird das eben erhaltene Passwort widerrufen und danach abgelehnt.

Kosten der Umkehr: gering. Der Schlüssel ist eine Zeile beim Anlegen, die Ablehnung eine Prüfung an einer Stelle.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

Die Gegenstücke in NcDavTray sind [`Get-AccountKey`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-AccountKey.ps1) und [`Get-MountIdentity`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-MountIdentity.ps1).

## 71. Vier Namen für ein Konto: uuid, id, userId, loginId

Ein Konto hatte bisher einen Namen für zwei Aufgaben und eine Kennung, die zugleich seine Identität sein sollte. Beides geht nicht auf, sobald ein Server zwei Anmeldevarianten für dieselbe Person zulässt.

**Die Aufteilung.**

- `uuid` — die Identität. Wird nie ausgedacht und ändert sich nie. Alles, was ein Umbenennen überstehen muss, zeigt hierauf.
- `id` — der Anzeigename, abgeleitet aus `loginId@host`, mit `--id` frei wählbar, eindeutig ohne Rücksicht auf Groß- und Kleinschreibung. Das, was auf der Befehlszeile getippt wird. Nicht von Dauer.
- `userId` — die kanonische Kennung des Benutzers, aus OCS. Sie steht im DAV-Pfad.
- `loginId` — die Schreibweise, unter der das App-Passwort angenommen wird. Sie steht in der Anmeldung.

**Der Pfad nimmt die kanonische Kennung, die Anmeldung die Anmeldeschreibweise.** `remote.php/dav/files/<userId>` trägt immer die kurze Kennung, weil die Ordnerstruktur auf dem Server so heißt; ist die Kennung selbst eine E-Mail-Adresse, steht dort eben diese. Die Anmeldung dagegen verlangt genau die Schreibweise, unter der das Passwort ausgegeben wurde — auf dem Server des Benutzers belegt, `App token login name does not match` bei jeder anderen. [54](#54-ein-konto-ist-ein-anmeldename-mit-seinem-passwort) hatte diesen Widerspruch aufgelöst, indem es den Anmeldenamen für beides nahm; das war eine Notlösung und ist hiermit abgelöst. Ebenso [49](#49-gefragt-wird-nach-der-kennung-nicht-geglaubt-was-die-anmeldung-sagt): das Konto wird nach der Anmeldeschreibweise benannt und nicht nach der kanonischen Kennung, denn genau der Unterschied soll sichtbar sein, so wie ihn das Webfrontend auch zeigt.

**`uuid` statt `guid` als Feldname.** Gemeint ist dasselbe. `Guid` als Name eines öffentlichen Members lässt CA1720 anschlagen — die Zeichenkette steht in der Liste von `Microsoft.CodeAnalysis.NetAnalyzers`, nachgesehen statt geraten —, und der Bau lässt keine Warnung durch. `Uuid` steht nicht in dieser Liste. Der Wert ist ein `System.Guid` in seiner üblichen Schreibweise.

**Mounts zeigen auf die `uuid`.** Ein Mount muss ein Umbenennen und ein Zusammenführen überstehen, ohne dass jemand ihn anfasst; das ist der Grund, aus dem es die Identität überhaupt gibt. Auf der Befehlszeile wird weiterhin der Name genannt und beim Anlegen aufgelöst.

**Zwei Türen zu einem Konto.** Erkannt wird an Host und `userId`. Ist auch die `loginId` dieselbe, ist es ein echtes Duplikat und wird abgelehnt. Unterscheidet sie sich, ist es dieselbe Person durch eine andere Tür: WinDAV sagt das und fragt, ob das zweite Konto trotzdem angelegt werden soll, mit der Vorgabe Nein. NcDavTray lehnt an dieser Stelle grundsätzlich ab; hier ist die Wahl beim Benutzer, weil beide Varianten sichtbar bleiben sollen statt wegdefiniert zu werden. Bei Nein wird das eben ausgegebene App-Passwort nach [69](#69-was-eine-anmeldung-ausgegeben-hat-wird-beim-entfernen-zurückgegeben) zurückgegeben, bevor abgelehnt wird.

**Die Befehlszeile zeigt die `uuid` und nimmt sie entgegen.** Verborgen bleibt sie nur dort, wo geklickt wird. Auf der Befehlszeile ist sie sichtbar, weil sie in der Konfigurationsdatei steht: `mounts[].account` trägt sie, und eine Meldung wie „names the account '…', which does not exist" ist nur dann auflösbar, wenn sich nachschlagen lässt, zu welchem Konto sie gehört. `account list` bekommt deshalb eine Spalte dafür. `account remove` nimmt beides an: erst wird der Name verglichen, dann die Identität, in jeder üblichen Schreibweise eines UUID. Ein Skript, das ein Konto über die `uuid` anspricht, überlebt damit dessen Umbenennung — genau wozu die Identität da ist. Die spätere Oberfläche zeigt weiterhin den Namen und nie die `uuid`, wie NcDavTray es auch hält.

**`account unify` kommt als eigene Scheibe.** Zwei Konten mit derselben `userId` auf demselben Host werden zu einem zusammengeführt: eines bleibt, die Mounts des anderen ziehen um — was nur geht, weil sie auf die `uuid` zeigen —, dessen App-Passwort wird zurückgegeben, sein Eintrag verschwindet. Jetzt gibt es nichts umzuziehen, weil noch kein Mount ein Konto benutzt; die Scheibe gehört deshalb dorthin, wo das zum ersten Mal der Fall ist.

**Keine Migration und kein Versionssprung.** Es gibt keine Veröffentlichung, also gibt es keine Konfiguration in der Welt, die die alte Form hat. Die kanonische `userId` steht offline nirgends und käme nur vom Server; Code, der einmal läuft und nie wieder, bleibt ungeschrieben. Das eine vorhandene Konto wird neu angelegt.

Aus [70](#70-ein-konto-ist-server-und-benutzer-und-sein-geheimnis-liegt-unter-einem-eigenen-schlüssel) bleibt der eigene Schlüssel für das Geheimnis bestehen: `secretRef` ist weiterhin ein eigener, undurchsichtiger Wert und nicht die `uuid`, weil die Identität eines Kontos und der Ort seines Geheimnisses zwei Fragen sind — ein erneuter Login tauscht das eine aus, ohne das andere anzurühren.

Kosten der Umkehr: mittel. Es sind zwei Felder mehr im Schema und ein Feld mit anderer Bedeutung; solange nichts veröffentlicht ist, kostet jede Änderung daran nur das Neuanlegen der Konten.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

## 72. `mount` nimmt ein Konto

Die Konten liegen seit [71](#71-vier-namen-für-ein-konto-uuid-id-userid-loginid) in der Konfiguration, und kein Mount benutzt sie. `windav mount` tippt weiterhin Adresse und Anmeldenamen aus und fragt bei jedem Start nach dem Passwort. Der `AccountConnector` steht fertig und geprüft im Kern und hat keinen Aufrufer. Das wird jetzt zusammengeführt: `windav mount --account <id|uuid>`.

**Das Konto entscheidet über den Speicher, der Mount über das Fenster.** Aus dem Konto kommen Server, Provider, `userId`, `loginId` und die Anmeldeinformation; aus der Befehlszeile kommen `--path`, `--mount`, `--label`, `--icon`, `--prefix` und `--local`. `--account` schließt deshalb die Adresse, `--provider`, `--user` und `--anonymous` aus. Eine dieser Optionen neben einem Konto könnte nur zweierlei bedeuten: dasselbe noch einmal, dann sagt sie nichts, oder etwas anderes, dann gewinnt trotzdem das Konto. Beides ist schlechter als eine Ablehnung.

**Der getippte Weg bleibt.** `windav mount <url> --user <name>` ist der Weg zu einem Server, den man einmal ansieht und nicht behält, und er ist der Weg, der ohne Konfigurationsdatei auskommt. Er verschwindet nicht, er bekommt nur einen zweiten neben sich.

**Das Konto wird nach derselben Regel gefunden wie bei `account remove`:** erst der Name, dann die `uuid` in jeder üblichen Schreibweise. Die Regel zieht dafür in den Kern, an `ClientConfiguration`, weil sie ab jetzt an zwei Stellen gilt und später auch in der Oberfläche gelten wird. Zwei Kopien einer Auflösungsregel sind zwei Regeln, sobald eine davon angefasst wird.

**Der `AccountConnector` bekommt eine zweite Tür.** Bisher führt der einzige Weg über eine Mount-Kennung aus der Konfiguration. In dieser Scheibe gibt es noch keine gespeicherten Mounts, wohl aber ein Konto und einen Pfad. Also: verbinden über Konto und Pfad ist das Verfahren, und der Weg über die Mount-Kennung schlägt beides nach und ruft es auf. Das ist keine Abkürzung an ihm vorbei, sondern seine untere Hälfte.

**Der getippte Weg fragt jetzt ebenfalls nach der kanonischen Kennung.** Bisher setzt er nur `UserId` aus dem, was bei `--user` stand. Nach [71](#71-vier-namen-für-ein-konto-uuid-id-userid-loginid) ist das die Anmeldeschreibweise, und für `--user vorname.name@example.com` baut der Provider daraus `remote.php/dav/files/vorname.name@example.com` — ein Pfad, den es auf dem Server nicht gibt. Bei einem Nextcloud-Speicher wird deshalb auch hier OCS nach der kanonischen Kennung gefragt, mit demselben Aufruf, den `account add` benutzt; die getippte Schreibweise geht als `loginId` in die Anmeldung. Der gemeinsame Aufruf steht dafür in einer eigenen Klasse, statt zweimal dazustehen.

**Der Name des Laufwerks entsteht erst, wenn der Speicher feststeht.** [58](#58-name-und-symbol-eines-mounts-gehören-dem-benutzer) bleibt gültig — ganzes Konto heißt `benutzer@server`, ein Ordner darunter heißt wie der Ordner —, nur der Zeitpunkt ändert sich: abgeleitet wird nach der Auflösung und aus der kanonischen Kennung, nicht aus dem, was getippt wurde. Sonst hieße das Laufwerk `vorname.name@example.com@server`, während im Pfad `benutzer` steht. Beide Wege benutzen dieselbe Ableitung, und ein Konto-Mount kommt so ohne eigene Namensregel aus.

**`mount` schreibt nichts.** Kein Eintrag unter `mounts[]`, kein Anfassen der Konfiguration; gelesen wird nur. Ein Mount, der sich merkt, dass es ihn gibt, ist die nächste Scheibe, und dorthin gehört auch `account unify` aus [71](#71-vier-namen-für-ein-konto-uuid-id-userid-loginid), weil es dann zum ersten Mal etwas umzuziehen gibt.

Kosten der Umkehr: gering. Es ist eine Option, ein zweiter Einstieg in eine vorhandene Klasse und eine Verschiebung des Zeitpunkts, an dem der Name abgeleitet wird.

Umgesetzt in [#23](https://github.com/ernolf/WinDAV/pull/23).

## 73. Ein Mount, der bleibt

Seit [72](#72-mount-nimmt-ein-konto) nimmt `mount` ein Konto entgegen und schreibt nichts. Was einmal getippt wurde, wird jedes Mal wieder getippt, und der Zweig `mounts[]` der Konfiguration — den der Validator prüft und den der `AccountConnector` lesen kann — wird von nichts geschrieben. Diese Scheibe schließt das: `mount add`, `mount list`, `mount remove` und `windav mount <mount>`.

**Vier Verben unter einem Wort.** Gelesen wird das erste Wort nach `mount`: `add`, `list` oder `remove` ist Verwaltung; was mit `http://` oder `https://` beginnt, ist eine Adresse wie bisher; alles andere ist der Name eines gespeicherten Mounts; steht gar nichts da, entscheidet `--account`. Damit ein Name nie in den Verwaltungszweig fällt, sind die drei Wörter als Name eines Mounts abgelehnt, und ebenso ein Name, der wie eine Adresse aussieht: er wäre nie wieder aufzurufen.

**Der Name steht vorne und nicht in einer Option.** `mount add <mount> --account <account>`. Ein Konto und ein Mount sind zwei Namensräume, und zwei Dinge, die auf derselben Zeile beide `--id` heißen, sind auf dieser Zeile nicht auseinanderzuhalten. Der Name des Mounts wird damit Pflicht statt abgeleitet, denn er ist das, womit der Mount hinterher aufgerufen wird — die Hauptsache und keine Option, und eine Ableitungsregel weniger, die man kennen muss. Geschrieben steht überall `<account>` beziehungsweise `<mount>`, nie ein nacktes `<id>`. In der Datei heißen beide Felder weiterhin `id`, jedes in seinem eigenen Block, wo es eindeutig ist.

**Ein gespeicherter Mount hält, was ein getippter kann.** Dazu kommen `label`, `iconPath`, `networkPrefix` und `local`. Ohne sie wäre das Aufschreiben ein Verlust: was beim Ausprobieren eingestellt war, fiele beim Ablegen weg, und ein Mount aus der Datei sähe anders aus als derselbe Mount von Hand.

**Ein gespeicherter Mount nimmt keine Optionen.** `windav mount <mount>` liest alles aus seiner Zeile. Dieselbe Begründung wie in [72](#72-mount-nimmt-ein-konto) für `--account`: eine Option daneben sagt entweder dasselbe noch einmal, dann sagt sie nichts, oder etwas anderes, dann gewinnt trotzdem die Datei. Geändert wird mit `remove` und `add`; ein `mount edit`, das dieselben Optionen ein drittes Mal führt, wird nicht gebaut, solange die Zeile von Hand lesbar ist.

**Der Mountpunkt wird freiwillig.** Bisher verlangt der Validator genau eines von `driveLetter` und `directory`. Auf der Befehlszeile ist `--mount` optional und bedeutet „der nächste freie Buchstabe"; die Einstellungen des Dateisystems können das, WinFsp kann das. Ein gespeicherter Mount, der es nicht darf, verbietet, was darunter längst geht. Beides zugleich bleibt ein Fehler.

**`mount add` fragt keinen Server.** Kein Netz und keine Eingabeaufforderung: das Konto ist bereits angelegt, alles Übrige ist Text. Ein Mount lässt sich damit auch dann aufschreiben, wenn der Server gerade nicht erreichbar ist. Geprüft wird, was sich ohne Netz prüfen lässt — dass es das Konto gibt, dass der Name frei ist, dass die Icon-Datei da ist, dass `--local` und `--prefix` nicht nebeneinanderstehen.

**`mount list` zeigt einen Zustand, wo ein Wert die Zeile sprengt.** `ICON` steht auf `none`, `set` oder `missing`, wie `CREDENTIAL` bei `account list`: ein Icon, das inzwischen verschoben wurde, ist so zu sehen, statt sich erst als leeres Symbol am Laufwerk zu zeigen. Ein Feld, das leer steht, heißt „Vorgabe" — der Name wird dann nach [58](#58-name-und-symbol-eines-mounts-gehören-dem-benutzer) abgeleitet, der Netzname ebenso.

**`readOnly` bekommt keinen Schalter.** Das Feld steht seit der Konfigurationsscheibe im Schema und wird von nichts gelesen; auf dieser Stufe ist ohnehin jeder Mount nur lesend. Ein Schalter, der nichts bewirkt, wäre schlechter als ein Feld, das niemand setzt. Es bleibt unangetastet, bis Stufe 3 eine Zusage daraus macht.

**Keine Schemaänderung.** `version` bleibt 1. Vier Felder kommen hinzu, keines ändert seine Bedeutung, und ein Feld, das nicht dasteht, liest sich als seine Vorgabe. Veröffentlicht ist ohnehin nichts.

Kosten der Umkehr: gering. Es sind vier Felder in einem Zweig, den bis zu dieser Scheibe nichts geschrieben hat, drei Unterverben und eine Regel darüber, wie das erste Wort nach `mount` gelesen wird.

Umgesetzt in [#24](https://github.com/ernolf/WinDAV/pull/24).

## 74. Protokollierung: fünf Stufen, vier Bereiche und ein Schalter, der von selbst ausgeht

Es gibt keine Protokollierung. Keine Zeile davon: kein `ILogger`, kein Protokollierungspaket, keine Datei, die irgendwo geschrieben würde. Was die Befehlszeile ausgibt, geht an einen Menschen, der davorsteht, und [62](#62-ein-fehlschlag-ist-ein-satz-und-eine-zahl) sagt in welcher Form — ein Satz und eine Zahl, einmal. Das ist Ausgabe, keine Aufzeichnung. [24](#24-fehlschläge-werden-an-der-naht-übersetzt-nicht-über-sie-hinweggetragen) hat das Gegenteil nebenbei schon versprochen: die ursprüngliche Ausnahme, heißt es dort, bleibe als `InnerException` für Logs erreichbar. Diese Logs gibt es nicht.

Das hat getragen, solange jeder Mount unter den Augen dessen lief, der ihn gestartet hat. Es trägt nicht mehr, sobald einer ohne diese Augen läuft — der Dienst aus [#44](https://github.com/ernolf/WinDAV/issues/44) — und es scheitert heute schon an der schlichtesten Frage überhaupt: was hat das Programm getan, kurz bevor es schiefging?

**Ein Weg, nicht zwei.** Ein Trace ist kein zweiter Mechanismus neben einem Protokoll, er ist derselbe Weg in seiner lautesten Stellung. Eine Art Datensatz, eine Senke, ein Dateiformat, fünf Stufen: `error` für das, was gescheitert ist und was der Benutzer gemerkt hat, `warn` für das, was weiterging, aber nicht wie gedacht — eine wiederholte Verbindung, ein Server, der ein `Range` übergangen hat —, `info` für die Eckpunkte einer Sitzung, `debug` für die Entscheidungen dazwischen und `trace` für jeden Aufruf und jede Anfrage.

**Vier Bereiche, quer zu den Stufen.** `fs` ist das, was WinFsp von uns will, `http` das, was auf die Leitung geht, `provider` die Naht zwischen beiden und `cli` das, was ein Befehl getan hat, bevor es eines von beiden gab. Die Stufe sagt, wie laut, der Bereich sagt, wo. Beides wird gebraucht, denn die interessante Frage ist fast immer, was `http` getan hat, während `fs` gefragt hat.

**Die drei unteren Stufen laufen immer.** `error`, `warn` und `info` brauchen keinen Schalter und kosten eine Handvoll Zeilen je Sitzung. Genau das ist ihr Sinn: die Frage *was steht im Protokoll* lohnt nur, wenn das Protokoll schon da war, bevor der Ärger anfing. Eine Einrichtung, die erst eingeschaltet werden muss, wird beim zweiten Vorfall eingeschaltet, nie beim ersten.

**Immer an ist der Anfang, nicht die Festlegung.** `--log <stufe>` setzt den Boden dessen, was in die Datei kommt: `error`, `warn`, `info` — die Vorgabe —, `debug`, `trace` und `off`, das nichts schreibt und keine Datei hinterlässt. Nach unten ist es eine fremde Vorschrift, der zu folgen ist: eine Maschine, auf der nichts darüber stehen darf, welche Dateien geöffnet wurden, bekommt `off`, und ein Programm, dem man das nicht sagen kann, wird dort nicht installiert. Nach oben ist es die andere Hälfte der Aufzeichnung: über `--log debug` steht keine Uhr und kein Budget, nur die Rotation der Datei selbst — das ist, was ein über eine Woche beobachteter Mount braucht, und genau das, was eine Aufzeichnung mit Absicht nicht ist. Boden und Aufzeichnung werden getrennt voneinander gelesen: der Boden ist, was immer geschrieben wird, die Aufzeichnung ist, was für eine Weile dazukommt. Eine Aufzeichnung, die verlangt, was der Boden ohnehin schreibt, wird nicht abgewiesen; ihr bleibt nur nichts mehr hinzuzufügen.

**Dieselben vier sprechen auch aus der Umgebung.** `WINDAV_LOG`, `WINDAV_DEBUG`, `WINDAV_TRACE` und `WINDAV_FOR` bedeuten, was die Schalter bedeuten, und werden gelesen, wenn der Schalter fehlt; die Kommandozeile schlägt die Umgebung, weil sie die genauere von beiden ist. Die Form ist die, die `WINDAV_CONFIG_DIR` schon hat. Ein Dienst, eine geplante Aufgabe, ein Skript, das zwanzig Mounts startet — keines von ihnen hat eine Kommandozeile, die jemand in dem Augenblick bearbeitet, in dem es darauf ankommt, und jedes von ihnen hat eine Umgebung.

**Die zwei oberen Stufen werden verlangt, und sie hören von selbst auf.** `debug` und `trace` werden je Bereich benannt und tragen zwei Grenzen: eine Dauer, sechzig Sekunden, wenn nichts anderes gesagt wird, und höchstens eine Stunde, sowie eine Größe von sechzehn Megabyte. Was zuerst erreicht ist, beendet die Aufzeichnung — eine Schlusszeile mit dem Grund und der Zahl der Datensätze, die Nähte wieder kalt, die Datei so still wie immer, der Mount läuft weiter. Von allein geht sie nie wieder an. Ein Schalter, den man vergessen kann, ist ein Fehler; dieser vergisst sich selbst.

An der Größengrenze hört sie auf, statt umzulaufen. Die ersten Datensätze sind die, die den Rest erklären, und eine umlaufende Datei wirft genau diese weg.

**Nichts Sensibles wird je geschrieben.** Kennwörter, App-Passwörter, der `Authorization`-Header und alles, was ein Login Flow ausgegeben hat, erscheinen als `***REMOVED SENSITIVE VALUE***` — die Formulierung, die Nextcloud in seinen eigenen Berichten verwendet, damit ein Leser, der einen davon kennt, sofort weiß, was sie bedeutet, und damit die Markierung nie für einen Wert gehalten werden kann. Das ist keine Sorgfalt an jeder Aufrufstelle, sondern ein Test: [60](#60-ein-kennwort-wird-erfragt-nie-übergeben) hält das Geheimnis davon ab, herumgereicht zu werden, und das Protokoll ist die eine Stelle, an der es doch noch auftauchen könnte.

Pfade und Dateinamen werden ausgeschrieben. Ohne sie ist ein Datensatz wertlos — welche Datei gelesen wurde und in welchen Stücken, ist die ganze Frage. Die Datei gehört dem Benutzer, und ob er sie weitergibt, ist seine Sache.

**Die Dateien liegen unter `%LOCALAPPDATA%`.** Die Konfiguration wandert mit dem Benutzer, weil sie ihm gehört: Konten und Mounts. Geheimnisse können gar nicht wandern, sie hängen an der Maschine ([68](#68-zwei-geheimnisspeicher-hinter-einer-naht-dpapi-zuerst)). Protokolle dürfen es nicht: sie beschreiben eine Maschine, und sie wachsen. Der Nextcloud-Desktop-Client legt seine Protokolle unter `%APPDATA%` ab, und auf der Maschine, auf der dies geschrieben wurde, liegen dort 1,3 GB; in einer Domäne mit servergespeicherten Profilen geht das bei jeder Anmeldung übers Netz. Was dieser Client gut macht, wird übernommen: Rotation mit fester Anzahl, und die älteren Stände gepackt.

**Die Naht ist `ILogger`.** Jeder, der C# schreibt, kennt sie, ein Test kann ohne Rahmenwerk seine eigene dazwischenhängen, und eine Senke, die später dazukommt — das Ereignisprotokoll eines Dienstes, eine zweite Datei, eine Pipe —, ändert keine Aufrufstelle. Angefordert wird sie von dem Typ, der schreiben wird, `factory.CreateLogger(typeof(MountCommand))`, und der Bereich wird an der Kategorie abgelesen, die das ergibt. Nicht `ILogger<T>`: die generische Überladung liefert dasselbe schlichte `ILogger`, und eine statische Klasse — und das sind `Program` und jedes Kommando hier — kann überhaupt kein Typargument sein. Die Kosten sind vor der Entscheidung nachgesehen worden: auf `net10.0` zieht `Microsoft.Extensions.Logging.Abstractions` genau ein weiteres Paket nach, `Microsoft.Extensions.DependencyInjection.Abstractions`, und das hat selbst keine Abhängigkeiten. Zwei Pakete aus reinen Schnittstellen. Nicht genommen wird der Rest des Stapels: kein Host, kein Container, kein Konfigurationsbinder. Die Senke ist unsere, und in ihr steckt die Arbeit: sieben Dateien in `WinDav.Core`.

**Die Konsole behält ihre eigene Aufgabe.** Was ein Befehl dem sagt, der ihn aufruft, ist für diesen Menschen geschrieben ([#29](https://github.com/ernolf/WinDAV/issues/29)) und keine Protokollzeile mit einem Präfix davor. Beide dürfen dasselbe in verschiedenen Worten sagen; das Protokoll darf genau sein, wo die Konsole freundlich ist.

**Später über die Pipe.** Sobald ein Mount als Dienst läuft, muss der Schalter einen Prozess erreichen, der schon läuft. Das ist `windav trace <mount> --for 2m` gegen die Named Pipe aus [#45](https://github.com/ernolf/WinDAV/issues/45), und es wird mit Absicht jetzt nicht gebaut: die Pipe gibt es noch nicht, und ein von Hand gestarteter Mount lässt sich mit einem Schalter erneut starten.

Kosten der Umkehr: mittel, und sie wachsen. Die Naht selbst ist billig wieder herauszunehmen, solange es wenige Aufrufstellen gibt, und jede Stufe und jeder Bereich, die später dazukommen, sind eine Stelle mehr, die man anfassen müsste. Teuer umzukehren wäre das Format der Datei, sobald jemand ein Skript geschrieben hat, das es liest.

Umgesetzt in [#50](https://github.com/ernolf/WinDAV/pull/50), und zwar der Weg selbst: die Naht, die Senke, das Format, die Redaktion und die drei Stufen, die immer an sind; und in [#51](https://github.com/ernolf/WinDAV/pull/51) die zwei oberen Stufen: `--debug` und `--trace` mit ihren Bereichen, `--for` für die Dauer, beide Grenzen, die Schlusszeile und die Aufrufstellen in allen vier Bereichen, die das eine wie das andere erst lohnend machen; und in [#52](https://github.com/ernolf/WinDAV/pull/52) die Stufe selbst: `--log <level>` für den Boden dessen, was ohnehin geschrieben wird, `off` eingeschlossen, und dieselben vier Schalter aus der Umgebung. Damit sind alle drei Scheiben von [#49](https://github.com/ernolf/WinDAV/issues/49) gebaut; der Schalter, der einen laufenden Mount erreicht, wartet auf die Pipe aus [#45](https://github.com/ernolf/WinDAV/issues/45).

## 75. Der Lesepfad: im Voraus lesen, Attribute kurz halten, und die Breite vom Server bestimmen lassen

Heute ist jeder Lesevorgang eine eigene Anfrage. WinFsp fragt in Mebibyte-Schritten, jedes Mebibyte wird zu genau einem Bereichs-`GET`, und das Öffnen einer Datei kostet zwei `PROPFIND`, bevor überhaupt nach dem ersten Byte gefragt wird, weil `GetSecurityByName` und `Open` den Provider im Abstand von Millisekunden nach demselben Pfad fragen. Als Anfang war das richtig: es stimmt, es ist einfach, und es liefert nie etwas Veraltetes. Was [#26](https://github.com/ernolf/WinDAV/issues/26) gemessen hat, ist der Preis dafür. Eine Anfrage braucht rund 0,27 Sekunden, bevor sie ein Byte liefert, gleich ob ein Mebibyte angefordert wurde, acht oder gleich die ganze Datei, und auf der Loopback-Adresse des Servers selbst, wo weder Netz noch TLS dazwischenliegen, ist es dieselbe Zeit — die Viertelsekunde ist also Nextcloud, das entscheidet, dass dieser Benutzer diese Datei lesen darf. Dieselbe Anfrage kostet den Server rund 0,16 Sekunden CPU, dazu rund 0,018 Sekunden je geliefertem Megabyte: eine Anfrage kostet so viel wie neun Megabyte Nutzdaten. Beide Summanden fallen je Anfrage an, und keiner wird kleiner, wenn man weniger verlangt. Das ist der Grund für alles Folgende.

**Der Client liest im Voraus, in einem Fenster, das zum offenen Handle gehört.** Ein einzelner Strom in Acht-Mebibyte-Stücken bewegte 15,86 MB/s, wo Ein-Mebibyte-Stücke bei 4,18 blieben, und die Server-CPU je Megabyte fiel von 0,173 Sekunden auf 0,027. Das ist der einzige gefundene Hebel, der den Durchsatz hebt und zugleich die Last senkt; alles andere tauscht das eine gegen das andere. Das Fenster gehört zu einem Handle, nicht zur Datei und nicht zum Mount: ein Handle, das vom Anfang bis hierher gelesen wurde, wird weiterlesen, und eines, das springt, nicht. Nur ein Lesevorgang, der das Fenster fortsetzt, verlängert es — ein Sprung holt nicht nach, was er übersprungen hat. Eine Datei, die kleiner ist als das Fenster, wird einmal ganz geholt, weil eine zweite Anfrage mehr kostet als die Bytes, die sie spart. Über allen Fenstern zusammen liegt eine Obergrenze, damit zwanzig offene Handles nicht zwanzig Fenster im Speicher werden. Und ein Lesevorgang, der außerhalb seines Fensters landet, wird bedient wie heute, aus einer eigenen Anfrage: wahlfreier Zugriff darf niemals für Vorauslesen bezahlen, das er wegwirft.

**Attribute werden einen Augenblick lang gehalten, und eine Auflistung füllt ihre Geschwister gleich mit.** Zuerst fällt das doppelte `PROPFIND` weg: `GetSecurityByName` und `Open` fragen im Abstand einer Millisekunde nach demselben Pfad, und die zweite Frage wird aus der ersten beantwortet. Darüber hinaus kostet ein `PROPFIND` mit `Depth: 1` auf einem Verzeichnis so viel wie `Depth: 0` auf einer einzelnen Datei — denselben Bruchteil einer Sekunde, 11 Kilobyte statt 600 Byte bei einem Verzeichnis der gemessenen Größe — und bringt jedes Geschwister mit, sodass ein Verzeichnis auflisten und dann drei Dateien darin öffnen eine Anfrage ist statt vier. Die Lebensdauer zählt in Sekunden, nicht in Minuten: das ist ein Nextcloud-Server, und die anderen, die darauf schreiben, sind sein Sinn. WinFsp hält ohnehin für `FileInfoTimeout`, was es bekommen hat, heute eine Sekunde; dieser Cache sitzt darunter, an der Provider-Naht, damit `WinDavFileSystem` keinen neuen Begriff lernt und ein Test einen zählenden Provider dazwischenhängen und genau sehen kann, wie viele Anfragen eine Folge kostet.

**Wie viele Anfragen gleichzeitig unterwegs sein dürfen, wird am Server gemessen und nicht geraten.** Der Knick liegt dort, wo die Kerne des Servers liegen: zwei gleichzeitige Anfragen auf der gemessenen Zweikern-Maschine. Von eins auf zwei verdoppelt sich der Durchsatz, von zwei auf vier kommt noch etwas, über vier hinaus gar nichts mehr, und die Latenz jeder einzelnen Anfrage steigt die ganze Zeit weiter: sechzehn gleichzeitige Ein-Mebibyte-Anfragen dauern je 1,5 Sekunden, wo eine einzelne 0,25 braucht. Bei vierundsechzig antwortete der Server mit `423 Locked`, statt zu antworten. Nichts in WebDAV sagt, wie viele Kerne hinter einer Antwort stehen, die Zahl lässt sich also nicht ablesen — aber der Knick ist das, was diese Kerne von außen betrachtet sind, und er lässt sich durch Fragen finden. `windav calibrate` geht eine kurze Leiter ab — eine gleichzeitige Anfrage, zwei, vier, acht — über Bereiche einer Datei, die ohnehin da ist, hört bei der ersten Stufe auf, die nicht deutlich besser ist als die vorige, hört beim ersten `423` oder `503` sofort auf und behält die letzte Breite, die getragen hat. Das Ergebnis gehört zum Server, nicht zum Mount, zwei Mounts gegen denselben Host teilen es sich also, und es wird mit dem Datum seiner Ermittlung in die Konfiguration geschrieben, um neu ermittelt zu werden, sobald sich der Server ändert. Bis gemessen wurde, ist die Breite zwei — die Zahl, auf der diese Entscheidung gemessen wurde, und die Zahl, bei der man sich gefahrlos irren kann. Die Kalibrierung läuft, wenn sie verlangt wird, und nie von selbst: ein Schwall paralleler Anfragen gegen einen fremden Server ist nichts, was ein Programm unangekündigt tut.

**Unterhalb dieser Breite gibt der Client nach, und über sie hinaus drängt er nie.** Eine einmal gefundene Decke ist die Decke eines Servers, der sonst nichts zu tun hatte, und kein Server bleibt so; ein Backup, ein anderer Benutzer oder ein Cron-Lauf nimmt den Platz, der vor einer Stunde noch da war. Also senkt `423` oder `503` die Zahl der gleichzeitigen Anfragen sofort, und sie wird nur langsam wieder angehoben, bis zur gemessenen Breite und nie darüber hinaus. Die Breite ist, was der Server kann; der Rückzug ist, was er gerade tut. Was der Client niemals tun darf, ist auf eine Abfuhr mit mehr Druck zu antworten: so bekommt ein geteilter Server am Ende eine Regel gegen das Programm, und es kostet Bytes, statt welche zu gewinnen.

**Die Kalibrierung sagt, was sie gefunden hat, in einer vergleichbaren Form.** Sie gibt aus, wie viele Anfragen gleichzeitig, bei welchem Durchsatz und wogegen — Serversoftware und Version, wie der Server sie selbst nennt, das ausgehandelte Protokoll, die verwendeten Größen. Ein bis zum Knick vermessener Server ist ein Datenpunkt, und die Form der Kurve über viele Server hinweg ist mehr wert als die Zahlen von meinem. Wo solche Berichte gesammelt werden und ob ein Client je einen von sich aus senden darf, ist eine eigene Frage und wird hier nicht entschieden.

**Alle drei sind einstellbar, und alle drei lassen sich abschalten.** Das Fenster, die Lebensdauer des Attribut-Caches und die Breite sind Optionen mit Vorgabewerten, gelesen von der Befehlszeile und aus der Umgebung, nach der Art von [74](#74-protokollierung-fünf-stufen-vier-bereiche-und-ein-schalter-der-von-selbst-ausgeht), wobei die Befehlszeile ihre Variable schlägt und eine von Hand gesetzte Breite die gemessene. Aus ist bei jedem von ihnen ein gültiger Wert: ein Fenster von null ist eine Anfrage je Lesevorgang, eine Lebensdauer von null ist ein `PROPFIND` je Frage, eine Breite von eins ist eine Anfrage nach der anderen. Das ist keine Höflichkeit — so wird eine Meldung über eine falsche Datei oder ein veraltetes Verzeichnis auf die Schicht eingegrenzt, die sie verursacht hat, indem man die Schichten einzeln abschaltet, bis sich das Verhalten ändert.

**HTTP/2, wo es angeboten wird, und nichts darauf gebaut.** Über dieselben Bereiche, in Acht-Mebibyte-Stücken mit zwei gleichzeitigen Anfragen, bewegte HTTP/1.1 16,99 MB/s, HTTP/2 20,30 und HTTP/3 17,21, und die Zeit bis zum ersten Byte war bei allen dreien gleich. Die ausgehandelte Version ist mitzunehmen, wenn der Server sie anbietet, und keinen Streit wert: kein Teil des Lesepfads darf voraussetzen, dass Anfragen gemultiplext werden, denn derselbe Code muss auch gegen einen Server richtig sein, der nur 1.1 spricht.

**Was hier nicht entschieden wird.** Nichts wird auf Platte zwischengespeichert; alles hier lebt so lange wie der Prozess. Der Schreibpfad bleibt unberührt — Schreibvorgänge zu puffern ist eine andere Frage mit einem anderen Fehlerfall, und Lesevorgänge zu messen beantwortet sie nicht. Für eine Datei, nach der niemand gefragt hat, wird nichts geholt. Und die Zahlen hinter alldem stammen von einem alten Zweikerner über eine Funkstrecke, wo sich die Decke von rund 20 MB/s als das WLAN herausstellte und nicht als der Server. Übertragbar ist die Form der Kurve — feste Kosten je Anfrage, veränderliche je Byte, und das Verhältnis zwischen beiden —, nicht die absoluten Werte. Das ist auch der Grund, warum die Breite auf der Maschine gemessen wird, gegen die sie gelten soll, statt im Quelltext zu stehen.

Kosten der Umkehr: für jeden Teil für sich gering. Das Fenster und die Breite sind eine Schicht über dem Provider, der Attribut-Cache eine weitere, und jede lässt sich zur Laufzeit abschalten, lange bevor sie aus dem Quelltext genommen wird. Teuer wäre, etwas davon nach außen sichtbar werden zu lassen: solange keine Option, keine Protokollzeile und kein dokumentiertes Verhalten verspricht, dass ein Byte im Voraus gelesen wurde, bleibt das alles ein Implementierungsdetail, das sich im Ganzen austauschen lässt. Der eine Teil, der später nicht mehr frei änderbar ist, ist der Kalibrierungsbericht, sobald Zahlen von fremden Servern gegen seine Form notiert worden sind.

Umgesetzt in [#60](https://github.com/ernolf/WinDAV/pull/60), und zwar das Vorauslesen: ein Fenster je offenem Handle, eine Decke über alle zusammen und ein Tor, das die laufenden Anfragen zählt und bei `423` oder `503` zurückgeht, alle drei einstellbar und einzeln abschaltbar; und in [#65](https://github.com/ernolf/WinDAV/pull/65) die Attribute: ein Cache an der Provider-Naht, der ein paar Sekunden lang hält, was der Server über einen Pfad gesagt hat, gefüllt auch aus jeder Auflistung, mit `10s` als Vorgabe und `off`, das die Schicht ganz herausnimmt. Am laufenden Mount gemessen: dieselbe Arbeitslast kostete ohne ihn 29 `PROPFIND` und mit ihm 3, bei unveränderten 3 `GET`. Das Kalibrieren ist nicht umgesetzt und in [#43](https://github.com/ernolf/WinDAV/issues/43) verzeichnet. Die Auflistung selbst hält der Attribut-Cache nicht; dass sie überhaupt gehalten wird, entscheidet [76](#76-auflistungen-werden-gehalten-ein-etag-sagt-ob-sie-noch-gelten-und-f5-wirft-sie-weg), und was es kostet, sie nicht zu halten, misst [#64](https://github.com/ernolf/WinDAV/issues/64).

## 76. Auflistungen werden gehalten, ein ETag sagt, ob sie noch gelten, und F5 wirft sie weg

Heute wird ein Verzeichnis jedes Mal neu geholt, wenn jemand hineinschaut. Ein `PROPFIND` mit `Depth: 1` beantwortet eine Auflistung, und [#27](https://github.com/ernolf/WinDAV/issues/27) hat gemessen, was das kostet: rund 160 Millisekunden plus rund 0,7 Millisekunden je Eintrag, ein Verzeichnis mit 142 Einträgen kostet also nicht mehr als anderthalb Verzeichnisse mit 16. Nicht die Breite ist der Aufwand, sondern die Zahl der gefragten Verzeichnisse. Und nichts überlebt: zwei Auflistungen desselben Verzeichnisses im Abstand von 165 Millisekunden kosten je eine eigene Anfrage, weil WinFsps eigener Verzeichnis-Cache am Dateiknoten hängt und mit dem letzten Handle stirbt statt mit der Uhr — das hat [#64](https://github.com/ernolf/WinDAV/issues/64) aus dessen Quelltext hergeleitet. Hier ist nichts zu verlängern, hier ist etwas anzulegen.

**Eine Auflistung wird dort gehalten, wo die Attribute gehalten werden.** [75](#75-der-lesepfad-im-voraus-lesen-attribute-kurz-halten-und-die-breite-vom-server-bestimmen-lassen) hat an die Provider-Naht einen Cache gelegt, der ein paar Sekunden lang hält, was der Server über einen Pfad gesagt hat, und sich aus jeder Auflistung mitfüllt. Die Auflistung selbst bleibt jetzt ebenfalls dort, unter derselben Naht, sodass `WinDavFileSystem` keinen neuen Begriff lernt und ein zählender Provider im Test weiterhin genau sieht, wie viele Anfragen eine Folge kostet. Es lebt im Speicher und so lange wie der Prozess.

**Ein ETag sagt, ob sie noch gilt, und eine Frage deckt eine ganze Ebene.** Nextcloud gibt einem Verzeichnis einen ETag — `Directory extends Node`, `getETag()` steht auf `Node`, und der `{DAV:}getetag`-Handler läuft für jeden Knoten — und `Propagator::propagateChange()` schreibt ein und denselben frischen `uniqid()` in jeden Vorfahren dessen, was sich geändert hat, außer der Speicher implementiert `IReliableEtagStorage`, was nur Federated Shares tun. Der ETag eines Verzeichnisses deckt also alles darunter. Am lebenden System gemessen: die Änderung einer Datei fünf Ebenen tiefer hat den ETag aller fünf darüberliegenden Verzeichnisse und den von `Documents` auf einen gemeinsamen neuen Wert gesetzt, das Geschwisterverzeichnis unberührt gelassen und es im selben Request getan, nicht erst mit dem Cron. **Daraus folgt der ganze Entwurf: ein `PROPFIND` mit `Depth: 1` auf ein geöffnetes Verzeichnis beantwortet für jedes Kindverzeichnis, ob sich irgendwo darunter etwas geändert hat — eine Anfrage, gleich wie teuer der Unterbaum zu durchlaufen wäre.** `getetag` fliegt schon in jeder Anfrage mit: bei Nextcloud namentlich, bei blankem WebDAV innerhalb von `allprop`.

**Die Frischefrage reitet auf der Anfrage mit, die ohnehin fliegt.** Ein Explorer-Fenster, das auf einem Verzeichnis offen steht und das niemand anfasst, fragt etwa alle 525 Millisekunden nach diesem Verzeichnis. Fast alle diese Fragen beantwortet der Attribut-Cache in null Zeit, aber in festem Takt eine nicht: gemessene Abstände von 10,60, 10,68, 10,63 und 10,68 Sekunden, das ist die Zehn-Sekunden-Lebensdauer des Attribut-Caches plus die Abfragekörnung des Explorers. Sechs Rundreisen je Minute und offenem Fenster, heute bezahlt für nichts als das Attribut des Verzeichnisses selbst. Diese Anfrage wird zu `Depth: 1` und beantwortet beides auf einmal. Der Abstand ist die Attribut-Lebensdauer, die es als Einstellung schon gibt, und er ist die Leistungsstellschraube: kürzer heißt frischer und kostet mehr Anfragen, länger das Gegenteil. Für etwas, das der Client ohnehin tut, wird kein zweiter Zeitgeber eingeführt.

**Wofür der Hintergrundlauf in dieser Runde gutgesagt hat, wird ohne Nachfrage beantwortet.** Das ist der ganze Gewinn und der einzige: eine Auflistung, die ein Lauf gerade als aktuell nachgewiesen hat, wird ohne jede Anfrage herausgegeben, und eine, für die niemand gutgesagt hat, wird geholt — zu genau dem Preis von heute. **Es ist damit nie schlechter als heute und meistens umsonst.** Womit auch geklärt ist, was ein bloß prüfender Cache für sich genommen wert wäre: nichts. Eine Auflistung zu bestätigen kostet dieselbe eine Anfrage wie sie zu holen, ein Cache, der vor jeder Antwort fragt, hat also nichts gespart. Die Ersparnis liegt vollständig darin, dass eine Anfrage für viele Verzeichnisse zugleich gutsagt.

**F5 ist nicht zu erkennen, und das wird stattdessen getan.** F5 wurde gemessen: bei offenem Fenster auf einem Verzeichnis erreichten zwei Aktualisierungen im Abstand von fünfzehn Sekunden jedes Mal die Provider-Naht, jedes Mal wurde geholt, und beim zweiten Mal, obwohl sich seit dem ersten nichts geändert hatte — WinFsp beantwortet eine Aktualisierung nicht aus dem eigenen Cache, es reicht sie durch. Aber sie kommt als ganz gewöhnliches Lesen eines Verzeichnisses an, von jedem anderen ununterscheidbar. **Auflistungen halten und zugleich jedes F5 bis zum Server durchlassen geht nicht.** Was getan wird: eine Aktualisierung bekommt eine Antwort, die als aktuell nachgewiesen ist — gehalten, wenn der Lauf in dieser Runde gutgesagt hat, sonst geholt — und das Gutsagen ist genau so alt wie der Abstand, der einstellbar ist und auf null gesetzt werden kann. Bei null holt jeder Blick, und F5 heißt buchstäblich das, was es sagt, zum heutigen Preis. Das weicht bewusst von dem ab, was #27 verlangt hat, und der Grund ist gemessen und nicht behauptet: die einzige Alternative, die F5 buchstäblich lässt, ist gar nichts zu halten.

**Vorabholen geht eine Ebene, ist gedrosselt und wird in Verzeichnissen gezählt.** Wer ein Verzeichnis öffnet, soll dessen Kinder schon vorfinden, also werden nach einer Auflistung die Kindverzeichnisse im Hintergrund geholt. Was das kosten darf, wurde an echten Daten gemessen statt geschätzt: 337 Verzeichnisse über das ganze Konto, 88 Prozent davon mit fünfzig Kindern oder weniger; das breiteste Verzeichnis überhaupt hat 142 Kinder und **kein einziges Unterverzeichnis**; die meisten Unterverzeichnisse in einem Verzeichnis sind 28; und der teuerste Vorabhol-Fall des ganzen Kontos ist ein Verzeichnis mit 15 Unterverzeichnissen, die zusammen 1434 Kinder halten — 15 Anfragen, seriell rund 2,4 Sekunden. Das Muster gilt durchgehend: **breite Verzeichnisse sind Blätter.** Wo viele Dateien liegen, liegen keine Unterverzeichnisse, und wo Unterverzeichnisse liegen, sind es wenige. Die befürchtete Gestalt — tausend Unterverzeichnisse mit je hundert Dateien — wären tausend Anfragen, rund vier Minuten und hunderttausend gehaltene Einträge; hier kommt sie nicht vor, und eine Obergrenze muss sie trotzdem abfangen. Die Obergrenze zählt Anfragen je Lauf und gehaltene Verzeichnisse, nie Einträge, denn Einträge sind nicht das, was kostet. Das Vorabholen läuft hinter allem, worauf ein Mensch wartet, unter demselben Tor, das [75](#75-der-lesepfad-im-voraus-lesen-attribute-kurz-halten-und-die-breite-vom-server-bestimmen-lassen) gebaut hat, und hört bei `423` oder `503` auf wie alles andere. Wo ein Provider eine Ebene in einer Anfrage holen kann, tut er es: Nextcloud hat `GET /ocs/v2.php/apps/files/api/v1/folder-tree?depth=N`. Blankes WebDAV bekommt je Kind ein gedrosseltes `Depth: 1`. `Depth: infinity` ist nirgends eine Möglichkeit — Nextcloud verbietet es, und die meisten Server tun es auch.

**Einstellbar, und jeder Teil abschaltbar.** Der Abstand, die Vorabhol-Tiefe, die Obergrenze für Anfragen je Lauf und die für gehaltene Verzeichnisse sind Einstellungen mit Vorgaben, gelesen von der Kommandozeile und aus der Umgebung nach der Art von [74](#74-protokollierung-fünf-stufen-vier-bereiche-und-ein-schalter-der-von-selbst-ausgeht), wobei die Kommandozeile über ihre Variable gewinnt. Jede nimmt `off` oder null an: nichts halten, nichts vorabholen, kein Lauf. Wie in 75 ist das keine Höflichkeit, sondern der Weg, auf dem eine Meldung über ein veraltetes Verzeichnis auf die Schicht eingegrenzt wird, die sie verursacht hat.

**Was hier nicht entschieden wird.** Nichts wird auf die Platte geschrieben. Der Schreibpfad bleibt unberührt, und damit auch die Frage, was eine gehaltene Auflistung bei einem eigenen Schreibvorgang zu tun hat. `notify_push` dreht das Abfragen um und ist [#42](https://github.com/ernolf/WinDAV/issues/42), nicht dies hier: was hier entschieden wird, muss gegen einen blanken WebDAV-Server funktionieren, der nie davon gehört hat. Blankes WebDAV muss einer Sammlung auch gar keinen ETag geben — RFC 4918 verlangt keinen — und der Rückfall für einen Server, der es nicht tut, ist der Vergleich der Auflistung, die die Antwort ohnehin schon enthält: er kostet die Anfrage, die er sowieso gekostet hätte, und liegt nie falsch. Die ETag-Zahlen hier sind die von Nextcloud; wie oft einem ein Server ohne Sammlungs-ETags begegnet, ist nicht bekannt und wird von nichts in diesem Projekt gemessen. Und ein Fall, der beim Messen auffiel, wird hier ebenfalls nicht entschieden: der Mount sagt Windows, er sei schreibungsunempfindlich, und beantwortet dann einen anders geschriebenen Namen mit `404` — das ist [#72](https://github.com/ernolf/WinDAV/issues/72) und gehört zum Nachschlagen, nicht zum Halten.

**Was hier abgelöst wird.** 75 schließt mit *„Nichts wird für eine Datei geholt, nach der niemand gefragt hat."* Für Dateien gilt das unverändert, und nichts hier holt den Inhalt von irgendetwas. Für Verzeichnisse gilt es nicht mehr: diese Entscheidung holt die Auflistung eines Verzeichnisses, das noch niemand geöffnet hat, und zwar absichtlich, weil genau das ein Öffnen lokal anfühlen lässt. Der Satz ist von hier an als Satz über Inhalte zu lesen.

Preis der Umkehr: gering. Es ist eine Schicht unter derselben Naht, die der Attribut-Cache schon einnimmt, sie lässt sich zur Laufzeit abschalten, lange bevor sie aus dem Quelltext verschwindet, und nichts nach außen verspricht, dass ein Verzeichnis aus dem Speicher kam. Teuer wäre, das Vorabholen von außen sichtbar zu machen — eine Protokollzeile, ein Einstellungsname oder ein dokumentiertes Verhalten, das zusagt, ein Verzeichnis sei im Voraus geholt worden, würde aus einem Implementierungsdetail eine Zusage machen.

Umgesetzt in [#73](https://github.com/ernolf/WinDAV/pull/73): die Auflistungen selbst, unter derselben Naht und für dieselbe Dauer gehalten wie die Attribute; die ETag-Runde, die jede Kind-Auflistung neu stempelt, für die die frische Fassung bürgt, und die übrigen samt allem darunter verwirft; das Vorabholen einer Ebene, hinter dem Tor aus [75](#75-der-lesepfad-im-voraus-lesen-attribute-kurz-halten-und-die-breite-vom-server-bestimmen-lassen); und `--list-ahead`, `--list-ahead-requests` und `--listings`, jedes mit seiner Umgebungsvariablen und jedes mit `off`. Der folder-tree-Endpunkt wird nicht genutzt: jeder Anbieter bekommt ein gedrosseltes `Depth: 1` je Kind. Nicht ausgelesen wird, was eine gehaltene Auflistung über die Namen sagt, die nicht in ihr stehen, und das ist [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht). Die Messungen, auf denen dies ruht, wurden am 31. August 2026 an einem laufenden Mount mit `--debug fs,http`, an `oc_filecache` und am Nextcloud-Quelltext genommen.

## 77. Eine gehaltene Auflistung beantwortet auch, was nicht in ihr steht

Ein Abend an einem laufenden Mount, aus dem Protokoll des Servers ausgezählt: 5458 Anfragen, davon 2304 `PROPFIND` mit der Antwort `404`. **Zweiundvierzig Prozent von allem, wonach der Mount gefragt hat, waren Namen, die es nicht gibt.** 945 davon fragten nach `HEAD` und 937 nach `.git`, zusammen 82 Prozent aller Fehlanzeigen; der Rest sind 15 Titelbild-Namen zu je 22, dann `subtitles`, `subs`, `VIDEO_TS`, `Desktop.ini`, `AutoRun.inf`, `etc/gnutls/config`, `qtlogging.ini` und `vlc.mo`. Nichts davon kommt von hier: `.git` steht nirgends im Quelltext. TortoiseGits Statusdienst prüft jeden Ordner, den der Explorer zeigt, auf ein Arbeitsverzeichnis, also `.git`, und auf ein bloßes Repository, also `HEAD`, und tut das weiter, während niemand etwas anfasst. Den Rest fragt der VLC, einschließlich der absoluten POSIX-Pfade seines mingw-Builds, die unter Windows kein Laufwerk haben und darum auf die Wurzel des aktuellen zeigen. Keinem von beiden ist das auszureden, und keiner muss es sich ausreden lassen: der Mangel ist die Anfrage, die den Server erreicht.

**Abwesenheit ist Teil einer Auflistung, kein eigener Fakt.** Eine gehaltene Auflistung sagt, was in einem Verzeichnis liegt. Sie sagt genauso deutlich, was nicht darin liegt: steht `.git` nicht unter den Einträgen einer Auflistung, die wir für gültig halten, dann gibt es dort kein `.git`. Das ist kein Schluss über die Auflistung hinaus, das ist die Auflistung von der anderen Seite gelesen, und darum braucht es dafür nichts Eigenes — keine zweite Haltbarkeit, keine zweite Einstellung, keinen Vorrat fehlender Namen. `Fresh` entscheidet es bereits. Was [76](#76-auflistungen-werden-gehalten-ein-etag-sagt-ob-sie-noch-gelten-und-f5-wirft-sie-weg) gebaut hat, ist der ganze Apparat; diese Entscheidung hört nur auf, die Hälfte seiner Antwort wegzuwerfen.

**Wofür eine Auflistung gilt, dafür gelten auch ihre Abwesenheiten.** Eine gehaltene Auflistung kann auf zwei Wegen gültig sein. Sie wurde geholt, dann ist die Abwesenheit unmittelbar beobachtet. Oder das Verzeichnis darüber wurde geholt, sein ETag war der alte, und die Auflistung wurde als gültig gestempelt, ohne angefasst zu werden — der Mechanismus, auf dem 76 ruht, denn der ETag eines Nextcloud-Verzeichnisses deckt alles darunter ab. In diesem zweiten Fall ist die Abwesenheit genauso belastbar wie die Anwesenheit: hätte jemand ein `.git` angelegt, wäre der ETag darüber ein anderer und die Auflistung verworfen. Der dritte Fall, in dem auf einer Seite ein ETag fehlt und nichts für irgendetwas bürgt, lässt die Auflistung allein an der Uhr altern — und auch dort ist die Abwesenheit genau so viel wert wie die Attribute, die aus derselben Auflistung längst herausgegeben werden. Begründungsbedürftig wäre, die beiden Hälften einer Auflistung verschieden weit zu glauben.

**Eine negative Antwort kostet nie eine Anfrage.** Sie wird aus einer gültigen Auflistung gegeben und aus keiner anderen. Wo das Verzeichnis darüber veraltet ist oder gar nicht gehalten wird, geht die Frage an den Server wie heute. Das ist bewusst enger gefasst als die Regel für ein Verzeichnis, das selbst gehalten wird: das wird bei Ablauf neu aufgelistet, weil das offene Fenster diese Runde ohnehin bezahlt. Für eine Sonde in ein Verzeichnis, in das niemand schaut, bezahlt niemand etwas, und ein Statusdienst geht die Vorfahren eines untätigen Mounts bis zur Wurzel hinauf; aus einer `Depth: 0`-Fehlanzeige dort eine `Depth: 1`-Auflistung zu machen, kostete mehr, als es spart. **Die Regel lautet, dass keine Anfrage entsteht, die nicht ohnehin entstanden wäre**, und das macht die Sache zu einer Ersparnis, die nicht in eine Ausgabe umschlagen kann.

**Verglichen wird ordinal, wie alles hier Gehaltene.** Der Server unterscheidet Groß- und Kleinschreibung, eine Auflistung mit `foo.txt` ist also der Beweis, dass `FOO.TXT` dort nicht liegt, und die `404` ist die richtige Antwort, ohne dafür zu fragen. Das ist die eine Hälfte der Kosten von [#72](https://github.com/ernolf/WinDAV/issues/72) — der anders geschriebenen Nachfragen, die eine Shell erzeugt — hier als Nebenwirkung erledigt. Die andere Hälfte, ob der Mount solche Namen aus dem Eintrag beantworten sollte, den er hält, statt sie zu verfehlen, gehört zum Nachschlagen und bleibt [#72](https://github.com/ernolf/WinDAV/issues/72).

**Was schiefgehen kann, geht heute schon schief.** Eine Datei, die ein anderer Client eben angelegt hat, wird als abwesend gemeldet, bis die Auflistung erneuert ist. Das offene Fenster zeigt dasselbe Verzeichnis genau so lange ohne diese Datei. Die negative Antwort legt nichts offen, was die Auflistung nicht ohnehin offenlegt, und sie ist an dieselbe Frist gebunden, die einstellbar ist und `off` annimmt.

**Was hier nicht entschieden wird.** Über einen Pfad in einem nie aufgelisteten Verzeichnis wird nichts gemerkt: es gibt hier keinen Negativ-Cache, nur eine Auflistung, die zu Ende gelesen wird. Nichts wird auf die Platte geschrieben. Der Schreibpfad bleibt unberührt — ein Nachschlagen, das vor dem Anlegen einer Datei Abwesenheit meldet, ist die Antwort, die dieser Pfad ohnehin erwartet, und jeder Schreibvorgang vergisst bereits die Auflistung des Verzeichnisses, in dem er landet.

Preis der Umkehr: vernachlässigbar. Es ist ein Zweig in einer Methode, er ändert keine Schnittstelle, und er wird von derselben Einstellung abgeschaltet, die auch das Halten abschaltet, aus dem er liest.

Umgesetzt in [#75](https://github.com/ernolf/WinDAV/pull/75): der Zweig in `DirectoryCache.GetAsync`, der einen Namen beantwortet, den eine gehaltene Auflistung nicht führt, ordinal verglichen; der Gang hinauf zur nächsten Auflistung, die noch gilt, weil einem Dateisystem ein ganzer Pfad auf einmal übergeben wird und das Verzeichnis, in dem ein Name liegt, oft eines ist, das nichts aufgelistet hat, während eines darüber gehalten wird; und der Mount, der die Wurzel auflistet, statt nur nach ihr zu fragen, was dieselbe eine Anfrage ist und die Wurzel von der ersten Sekunde an gehalten lässt. Gemessen an einem laufenden Mount am 2. September 2026: über die ersten achtundzwanzig Sekunden eines Mounts einundzwanzig Anfragen und kein einziger Fehlschlag, wo derselbe Abschnitt davor zwölf trug; und an der Wurzel, von der ersten Auflistung bis zehn Sekunden nach der letzten, überhaupt keine Sonde. Zum Server gelangt weiterhin eine Sonde in ein Verzeichnis, das nichts aufgelistet hat — das ist das Vorauslesen, das ein Rennen verliert — und eine in eines, dessen Auflistung abgelaufen ist, und das ist [78](#78-eine-abgelaufene-auflistung-wird-neu-geholt-wenn-nach-einem-namen-darin-gefragt-wird). Die Zählung, auf der dies ruht, wurde am 31. August 2026 aus dem Zugriffsprotokoll des Servers an einem laufenden Mount genommen, und die Fragesteller wurden über die laufenden Prozesse auf dem Client bestimmt.

## 78. Eine abgelaufene Auflistung wird neu geholt, wenn nach einem Namen darin gefragt wird

[77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht) ist umgesetzt, und derselbe Mount wurde am 2. September 2026 erneut gezählt, über eine Minute und neunzehn Sekunden gewöhnlichen Blätterns: 190 `PROPFIND`-Anfragen, davon 89 mit `404` beantwortet, daneben 45 Bereichslesungen, um die es hier nicht geht. Achtundvierzig davon fragten nach einem Verzeichnis, das nichts aufgelistet hatte. Siebenundzwanzig fielen hinter die Haltefrist von zehn Sekunden, vier lagen genau darauf, und zehn trafen innerhalb einer Sekunde nach der Auflistung ein, aus der sie beantwortet worden wären — das ist die Auflösung des Protokolls und keine Aussage über den Quelltext. Die siebenundzwanzig sind diese Entscheidung.

**Die Fehlschläge kommen in Schüben, und ein Schub ist kürzer als die Haltefrist.** Alle siebenundzwanzig fielen in sechs Sekunden, von 03:26:18 bis 03:26:24, und sie fragten zusammen nach drei Verzeichnissen: der Wurzel, `[Public]Shares` und `Music[Public]`. Das ist kein Zufall, sondern die Gestalt des Fragestellers. Ein Statuszwischenspeicher, dem ein Pfad gereicht wird, geht dessen Vorfahren hinauf bis zur Wurzel und fragt jeden nach `.git` und nach `HEAD`. Drei Auflistungen hätten alle siebenundzwanzig beantwortet, und jede von ihnen hätte am Ende des Schubs noch gegolten.

**Anfragen sind hier der Preis, Bytes nicht.** Die drei Auflistungen ergeben 26767 Bytes gegen 9004 für die siebenundzwanzig Fehlschläge — dreimal so viel Verkehr. Es sind aber auch drei Umsätze gegen siebenundzwanzig. Auf dieser Verbindung kostet eine Anfrage etwa 160 ms, bevor ihr erster Eintrag zählt, der Tausch geht also ungefähr um eine halbe Sekunde gegen viereinhalb. Auf Bytes wartet niemand.

**Das kippt einen Satz aus 77 und lässt den Rest stehen.** 77 hielt fest, einen `Depth: 0`-Fehlschlag in eine `Depth: 1`-Auflistung zu verwandeln koste mehr, als es spare. Das war geschlossen und nicht gezählt, und die Zählung sagt das Gegenteil. Alles übrige aus 77 bleibt unberührt: Abwesenheit ist weiterhin Teil einer Auflistung und keine Tatsache für sich, sie wird weiterhin ordinal verglichen, und sie hat weiterhin keine eigene Haltefrist.

**Nur ein Verzeichnis, das schon einmal aufgelistet wurde.** Die Grenze, auf die es in 77 ankam, verschiebt sich nicht. Ein Verzeichnis, das nichts je aufgelistet hat, wird nicht geholt, weil etwas einen Namen darin sondiert — das ist die Ausgabe, die 77 abgelehnt hat, und sie bleibt abgelehnt, die achtundvierzig gehen also zum Server wie heute. Es ändert sich allein der Fall, in dem das Verzeichnis aufgelistet war, einmal bezahlt wurde und seine Auflistung abgelaufen ist, während noch etwas danach fragt.

**Keine längere Haltefrist.** Dieselben siebenundzwanzig verschwänden auch, wenn Auflistungen einfach länger lebten, und das ist das falsche Werkzeug. Eine Haltefrist bestimmt, wofür Anwesenheit ebenso lange einsteht wie Abwesenheit: sie zu verlängern heißt, dass ein wieder geöffnetes Fenster ältere Einträge zeigt und eine Datei, die ein anderer Client geschrieben hat, länger unsichtbar bleibt. Dies holt neu, was abgelaufen ist, statt ihm länger zu glauben, und nur dort, wo etwas fragt.

**Was schiefgehen kann.** Eine einzelne Sonde in ein großes Verzeichnis, auf die nichts folgt, bezahlt eine große Auflistung für eine kleine Antwort. Das ist begrenzt: eine Anfrage so wie so, und das Verzeichnis ist eines, das ein Fragesteller gerade abgeht, die nächste Frage ist also schon unterwegs. Ein Mount, der so langsam abgefragt wird, dass nie eine zweite Sonde in die Haltefrist fällt, tauscht einen Fehlschlag gegen eine Auflistung, gewinnt nichts und verliert nur Bytes.

**Was dies nicht entscheidet.** Über einen Pfad in einem Verzeichnis, das nie aufgelistet wurde, wird nichts behalten; es gibt weiterhin keinen Zwischenspeicher für Abwesendes, und nichts wird auf die Platte geschrieben. Das Vorauslesen wird nicht verbreitert: die achtundvierzig gehören zu dem Rennen, das es verliert, wenn ein Fenster auf einem Verzeichnis mit vielen Unterverzeichnissen aufgeht, und das ist [#43](https://github.com/ernolf/WinDAV/issues/43).

Preis der Umkehr: vernachlässigbar. Es ist ein Zweig in der Methode, die 77 gebaut hat, er ändert keine Schnittstelle, und er wird von derselben Einstellung abgeschaltet, die auch das Halten abschaltet, aus dem er liest.

Umgesetzt in [#77](https://github.com/ernolf/WinDAV/pull/77): der Gang in `DirectoryCache` hält jetzt an der nächsten Auflistung, die gehalten wird, statt an der nächsten, die noch gilt, und wo diese Auflistung abgelaufen ist, wird sie über `ListAsync` neu geholt, bevor sie darauf gelesen wird, was sie nicht führt. Die Methode, die geht, heißt dafür `MissingAsync`, und `Holds` nimmt Einträge statt eines gehaltenen Datensatzes, damit eine gerade geholte Auflistung dieselbe Frage beantwortet. Die Grenze, die 77 gezogen hat, liegt, wo sie lag: ein Verzeichnis, das nie etwas aufgelistet hat, wird weiterhin nicht geholt, weil jemand nach einem Namen darin gefragt hat. Am 2. September 2026 über 216 Sekunden an einem laufenden Mount nachgemessen: von den 74 Sonden nach einem Namen, den es nicht gibt, ging keine einzige in ein Verzeichnis, dessen Auflistung abgelaufen war. Die Zählungen, auf denen dies ruht, wurden am 2. September 2026 aus dem Zugriffsprotokoll des Servers an einem laufenden Mount genommen.

## 79. Eine Anfrage, die schon unterwegs ist, wird abgewartet statt noch einmal gestellt

Der Mount wurde am 2. September 2026 noch einmal gezählt, diesmal über die sechzig Sekunden, die ein Lauf unter `--debug fs,http` aufzeichnet und die zu jeder Anfrage den Fragesteller nennen: 196 Anfragen, davon 146 `PROPFIND`. Sechs dieser 146 gingen hinaus, während eine gleichlautende Anfrage an dieselbe URL noch unterwegs war. Nichts wartet auf eine Antwort, die schon auf dem Weg ist, der zweite Aufrufer bezahlt also eine zweite. Das ist [#78](https://github.com/ernolf/WinDAV/issues/78).

**Die Zeit ist hier der Preis, die Bytes sind fast nebensächlich.** Zwei der sechs sind Auflistungen der Wurzel, 15185 und 15193 Bytes, die niemand brauchte; die übrigen vier ergeben zusammen keine drei Kilobyte. Was sie kosten, ist Wartezeit. In einem Paar ging die zweite Anfrage eine Millisekunde vor der Antwort auf die erste hinaus und lief dann 415 ms für sich; wer auf die schon laufende Anfrage gewartet hätte, hätte diese eine Millisekunde gewartet. In einem anderen sind die beiden so gut wie dieselbe Anfrage zweimal, neun Millisekunden auseinander und 404 ihrer 414 ms übereinander.

**Drei Fundstellen, ein Defekt.** `DirectoryCache.ListAsync` schickt für jeden Aufrufer, der nichts Gehaltenes findet, ein `Depth: 1` hinaus, zwei gleichzeitige holen dieselbe Auflistung also zweimal. `AttributeCache.GetAsync` tut dasselbe für einen einzelnen Eintrag, und genau das ist das Paar auf der `.mp3`: `GetSecurityByName` und `Open` fragen beide nach dem Pfad, unter dem eine Datei geöffnet wird, und der Zwischenspeicher, der dafür gebaut wurde, fängt die zweite Frage erst ab, wenn die erste Antwort da ist. `GetSpaceAsync` wird von keiner der beiden Schichten gehalten, zwei Fragen innerhalb eines `VolumeInfoTimeout`-Takts sind also zwei Anfragen. Ein Verzeichnis dessen, was gerade unterwegs ist, je Schicht geführt, schließt alle drei.

**Und eine vierte, die erst der Bau zeigte.** Dieselbe Einhängung wurde mit den drei geschlossenen noch einmal gezählt, am 2. September 2026 um 14:36: 83 Anfragen in den sechzig Sekunden, acht davon überlappend mit einer gleichlautenden, die noch unterwegs war. Keine der drei ist darunter. Alle acht liegen in Unterverzeichnissen, und alle acht haben dieselbe Gestalt: in jedem Paar ist eine Anfrage diejenige, auf die eine Auflistung im Vordergrund gewartet hat, und die andere gehört zu gar keinem Aufrufer im Vordergrund. Es ist die vorauslesende Runde, die das Verzeichnis den Bruchteil einer Sekunde vor dem Menschen erreicht hat. `DrainAsync` holt, ohne zu fragen, was unterwegs ist, also steht das Verzeichnis am Eingang des Abrufs selbst und nicht am Eingang der Auflistung, auf die jemand wartet, und dort treffen die beiden sich. Was jeder von ihnen vorausgelesen haben will, bleibt seines: wer sich anschließt, reiht die nächste Ebene mit der Tiefe ein, nach der er gefragt hat, nicht mit der Tiefe dessen, dem er sich angeschlossen hat.

**Nur, was in diesem Augenblick in der Luft ist.** Nichts wird länger geglaubt als heute und nichts zusätzlich behalten: ein Eintrag lebt genau so lange wie der Abruf, für den er steht, und fällt weg, wenn dieser endet — ob er antwortet oder wirft. Eine Frage, die eine Millisekunde nach dem Wegfall gestellt wird, beginnt eine eigene Anfrage, so wie jetzt.

**Wer sich anhängt, bekommt eine Antwort, die vor seiner Frage begann.** Für eine Auflistung ist das dieselbe Zusage, die das Halten ohnehin gibt, und eine schwächere: Gehaltenes antwortet zehn Sekunden lang, wer sich anhängt, ist höchstens eine Anfrage im Rückstand. Es gehört trotzdem ausgesprochen, weil es der Sinn der Änderung ist und keine Nebenwirkung.

**Ein Fehlschlag erreicht alle, die warten.** Heute hat der zweite Aufrufer eine eigene Anfrage und käme vielleicht durch, wo die erste es nicht tut; danach bekommt er zu hören, was die erste zu hören bekam. Das ist das eine Verhalten, das sich ändert, und es ist derselbe Tausch, den [78](#78-eine-abgelaufene-auflistung-wird-neu-geholt-wenn-nach-einem-namen-darin-gefragt-wird) schon eingegangen ist, als es einen Aufrufer auf ein neu geholtes Elternteil warten ließ. Behalten wird davon nichts: der Eintrag fällt weg, wenn der Abruf wirft, die nächste Frage fragt also wieder.

**Wer aufgibt, darf den anderen die Antwort nicht nehmen.** Der Abruf gehört keinem der Aufrufer, die auf ihn warten, der Abbruch eines einzelnen darf ihn also nicht erreichen. Wer weggeht, hört auf zu warten; der Abruf läuft für die übrigen weiter.

**Was schiefgehen kann.** Ein Abruf, der hängt, hält jetzt alle, die auf ihn warten, statt nur den Aufrufer, der ihn begonnen hat — sie hätten so wie so auf dieselbe Verbindung gewartet, warten nun aber auch auf dieselbe Anfrage. Und der Schlüssel muss die ganze Frage fassen: eine Auflistung und ein einzelner Eintrag auf demselben Pfad sind verschiedene Fragen, und ein gemeinsames Verzeichnis für beide beantwortete eine davon falsch. Deshalb steht das Verzeichnis in jeder Schicht und nicht über ihnen.

**Was dies nicht entscheidet.** Nicht die Breite des Vorauslesens. Das Tor, das bei zwei gleichzeitigen Anfragen steht, ist [#43](https://github.com/ernolf/WinDAV/issues/43), und es bleibt unberührt: ein Abruf, der sich einem laufenden anschließt, nimmt seinen Platz am Tor ein wie zuvor, und dahinter geht eine Anfrage weniger hinaus. Kein Zwischenspeicher für Abwesendes und keine längere Haltefrist, aus denselben Gründen, die [78](#78-eine-abgelaufene-auflistung-wird-neu-geholt-wenn-nach-einem-namen-darin-gefragt-wird) genannt hat.

Preis der Umkehr: vernachlässigbar. Es ist ein Wörterbuch je Schicht und ein Zweig am Eingang jedes Abrufs; es ändert keine Schnittstelle, und sein Ausbau ändert nichts außer der Zahl der Anfragen.

Umgesetzt in [#79](https://github.com/ernolf/WinDAV/pull/79): `InFlight`, ein Verzeichnis je Art von Frage in jeder Schicht, angeschlossen am Eingang jedes Abrufs — Auflistungen in `DirectoryCache.FetchAsync`, durch das die vorauslesende Runde ebenso geht wie die Auflistung, auf die jemand wartet, einzelne Einträge in `AttributeCache.GetAsync` und die Zahlen des Datenträgers in beiden. Die nächste Ebene wird außerhalb des Anschlusses eingereiht, mit der Tiefe dessen, der gefragt hat, damit wer sich einem flacheren Abruf anschließt, das Vorauslesen behält, dessentwegen er kam. Am 2. September 2026 über 216 Sekunden an einem laufenden Mount nachgemessen, beim Blättern, beim Abspielen eines Ordners voller mp3, beim Springen in einer zwei Gigabyte großen mkv und beim Öffnen einer PDF und einer docx: 390 Anfragen, und keine einzige davon ging hinaus, während eine gleichlautende unterwegs war, wo die Minute vor dem Schließen der vierten Fundstelle noch acht trug. Das Protokoll des Clients und das Zugriffsprotokoll des Servers zählen übereinstimmend 390. Was weiterhin hinausgeht, ist eine Frage nach einem einzelnen Namen, dessen Elternauflistung schon vom Server zurück, aber noch nicht aufgeschrieben ist, und das sind 28 der 289 `PROPFIND` jenes Laufs, verzeichnet in [#80](https://github.com/ernolf/WinDAV/issues/80).

## 80. Eine Frage nach einem einzelnen Namen wird im Mount beantwortet, nie auf der Leitung

Zwei Läufe am selben laufenden Mount am 2. September 2026, dieselbe Art zu blättern, der zweite mit `--list-ahead off`: 289 `PROPFIND` und 235. Vom ersten waren 82 Fragen nach einem einzelnen Namen — 74 nach einem Namen, den es nicht gibt, 8 nach einer Datei, die jemand geöffnet hat. Vom zweiten 126, mehr als die Hälfte von allem, was gefragt wurde. [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht) hat die weggenommen, die eine gehaltene Auflistung beantworten konnte; übrig ist jeder Name, dessen Verzeichnis niemand aufgelistet hat, und der verschwindet nicht von selbst, denn die Fragenden sind Statusdienste und Abspieler, die alles abgehen, was ein Fenster zeigt.

**Ein Verzeichnis ist die Einheit, in der der Server gefragt wird.** Ein `PROPFIND` mit `Depth: 1` kostet, was ein `Depth: 0` kostet, bevor es überhaupt etwas je Eintrag kostet, und es beantwortet jeden Namen in jenem Verzeichnis statt einen. Die Frage nach einem einzelnen Namen ist deshalb nie die billigere Anfrage; sie ist dieselbe Anfrage, die weniger einbringt. Wo nichts gehalten wird, das einen Namen entscheidet, wird das Verzeichnis um ihn herum aufgelistet, und die Antwort kommt aus jener Auflistung.

**Nichts erreicht den Server am Speicher vorbei.** Das ist die ganze Regel, und sie handelt von der Gestalt des Mounts und nicht von einer Verbesserung in einer Methode: Die Schichten halten eine Kopie der Metadaten dessen, was aufgelistet wurde, jede Frage nach einem Namen geht an diese Kopie, und nur die Kopie spricht mit dem Server, in Auflistungen. Eine Schicht, die eine eigene Frage hinausschickt, ist ein Loch in dieser Kopie, und es ist ein Loch, das als Verkehr sichtbar wird, weil die Anrufer, die nach einzelnen Namen fragen, unablässig und in Schüben fragen.

**Der erste Name in einem Verzeichnis, das niemand aufgelistet hat, wird zu einer Auflistung.** Das ist der Preis, und es ist so oder so eine Anfrage — mehr Bytes dafür, und sie beantwortet jeden weiteren Namen in jenem Verzeichnis, solange sie gilt, statt diesen einen einmal. Beide Läufe unter der Regel nachgerechnet: 56 der 82 Einzelfragen im Mount beantwortet gegen 26 Auflistungen, die für den Rest einstehen, also 233 `PROPFIND` statt 289; und 74 von 126 gegen 52, also 161 statt 235. Neunzehn und einunddreißig Prozent von allem Gefragten, und in beiden keine Frage nach einem einzelnen Namen mehr auf der Leitung.

**Das verengt, was [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht) mit Absicht offengelassen hat, und zwar auf Belege hin, die 77 nicht hatte.** 77 hat sich geweigert, einen `Depth: 0`-Fehlschlag dort in eine `Depth: 1`-Auflistung zu verwandeln, wo nichts gehalten wird, mit dem Grund, ein Statusdienst laufe die Vorfahren eines untätigen Mounts bis zur Wurzel ab und das koste mehr, als es einbringe. Die Läufe zeigen, wo diese Fragen tatsächlich anfallen: 36 Verzeichnisse im Lauf ohne Vorauslesen, die meisten mit einer Frage, und das geschäftigste ein Ordner voller mp3, der gerade abgespielt wurde. Kein untätiges Ablaufen des Baums — die Verzeichnisse, auf die die Programme ohnehin schauen. Die Regel, die 77 sich selbst gegeben hat, dass keine Anfrage gemacht wird, die nicht ohnehin gemacht worden wäre, wird hier wissentlich und für einen gemessenen Ertrag aufgegeben.

**Nur die Schicht, die Auflistungen hält, kann das einhalten.** Der Speicher einzelner Einträge darunter hat keinen Ort für die Antwort: Er merkt sich, was ihm über einen Namen gesagt wurde, und nichts über einen Namen, über den ihm nichts gesagt wurde; ein Verzeichnis, das für einen abwesenden Namen aufgelistet würde, würde für den nächsten wieder aufgelistet, einmal je Name, und das ist schlechter als fragen. Billig wird die Regel durch eine gehaltene, zu Ende gelesene Auflistung, und die liegt in der Schicht darüber. Wo Auflistungen gar nicht gehalten werden — die Einstellung, die jene Schicht herausnimmt —, geht eine Frage nach einem einzelnen Namen zum Server wie zuvor, weil es dann nichts gibt, woraus sie beantwortet werden könnte.

**Was unterwegs ist, zählt als gehalten.** `MissingAsync` läuft durch das, was aufgeschrieben ist, und schaut nicht auf das, was gerade geholt wird; eine Frage, die zwischen dem Eintreffen einer Auflistung und ihrem Auswerten ankommt, läuft deshalb an einem Abruf vorbei, der sie gleich beantworten wird: 28 Anfragen im einen Lauf, 16 im anderen. Sich diesem Abruf anzuschließen ist [79](#79-eine-anfrage-die-schon-unterwegs-ist-wird-abgewartet-statt-noch-einmal-gestellt) eine Ebene höher, und ohne das leckt die Regel genau in dem Augenblick, auf den es am meisten ankommt, nämlich beim erstmaligen Auflisten eines Verzeichnisses.

**Was schiefgehen kann.** Ein Name unter einem sehr großen Verzeichnis bezahlt einmal dessen Auflistung statt einer kleinen Antwort. Ein Name unter etwas, das gar kein Verzeichnis ist, hat keine Auflistung, aus der er kommen könnte, und wird beantwortet wie heute. Und eine Frage, die eine Anfrage gewesen wäre, wartet nun auf eine größere: Die Wartezeit ist beim ersten Namen länger und bei jedem danach keine.

**Was dies nicht entscheidet.** Nicht die Breite des Vorauslesens, das ist [#80](https://github.com/ernolf/WinDAV/issues/80). Keinen Negativ-Cache: Über einen Namen wird nichts gemerkt, es gibt nur eine zu Ende gelesene Auflistung, genau wie in 77. Nicht die Zahlen des Datenträgers, die ein `PROPFIND` auf die Wurzel sind und es bleiben, und nicht das Lesen einer Datei, das ein `GET` ist. Nichts wird auf die Platte geschrieben.

Kosten einer Umkehr: gering. Es ist der Zweig, der entscheidet, was ein Fehlschlag tut, in der Schicht, die Auflistungen hält, und der Blick auf das, was unterwegs ist. Keine Schnittstelle ändert sich, und wer das Halten abschaltet, schaltet dies mit ab.

Umgesetzt in [#82](https://github.com/ernolf/WinDAV/pull/82): der Zweig in `DirectoryCache.GetAsync`, der das Verzeichnis um einen Namen herum auflistet, wo nichts Gehaltenes ihn entscheidet, und die Antwort aus jener Auflistung liest, geholt in Tiefe null, weil niemand jenes Verzeichnis geöffnet hat; `NotFound`, wo jene Auflistung den Namen nicht führt, was 77 auf eine gerade geholte Auflistung angewandt ist; `MissingAsync`, das eine Auflistung, die unterwegs ist, als gehalten zählt, und `InFlight.Joined`, das auf einen laufenden Abruf wartet und keinen anstößt, der nicht läuft; `Holds`, aus dem `Find` wurde, damit das, was eine Auflistung führt, die Antwort ist statt eines Ja; und die Wurzel, die bleibt, wie sie war, der eine Name, der kein Verzeichnis um sich herum hat. Verengt durch [81](#81-ein-anderswo-nicht-gefundener-name-kauft-keine-auflistung): Ein Name, nach dem anderswo schon gesucht und der in keinem Verzeichnis gefunden wurde, kauft keine Auflistung mehr und wird als abwesend beantwortet.

## 81. Ein anderswo nicht gefundener Name kauft keine Auflistung

Vier Läufe an einem laufenden Mount am 2. und 3. September 2026 stellten zusammen 2199 Fragen nach einem einzelnen Namen. 269 davon fragten nach einem Namen in einem Verzeichnis, das bis zum Eintreffen der Frage nichts aufgelistet hatte, und kein einziger dieser 269 nannte etwas, das es gab. Der Lauf um 02:48 hatte das Vorauslesen abgeschaltet, also war jede Auflistung in ihm von jemandem bezahlt: von seinen 80 `PROPFIND` waren 32 Auflistungen eines Verzeichnisses, das niemand geöffnet hatte, und jede der 32 war von einer Sonde nach `.git` oder `HEAD` gekauft. Zwei Fünftel des Verkehrs jenes Laufs beantworteten eine Frage, auf die niemand wartete.

**Wo eine Frage hinfällt, unterscheidet eine Sonde nicht von einem Öffnen.** Am 3. September wurde eine fünf Ebenen tiefe Datei über ihren vollen Pfad geöffnet, ohne dass ein Explorer-Fenster vor dem Mount stand, und Windows fragte den ganzen Pfad in einer einzigen Frage: Es löst die Bestandteile nicht selbst auf, wo nichts sie abgegangen ist. Diese Frage lag vier Ebenen unter der nächsten gehaltenen Auflistung — und genau dort liegt auch VLCs `user32.dll`, während sein `/etc/gnutls/config` zwei Ebenen darunter liegt, sein `qtlogging.ini` fünf und sein `vlc.mo` neun, und keines davon gibt es irgendwo. Alle vier Läufe nach diesem Abstand gezählt: 1930 Fragen in einem Verzeichnis, das aufgelistet war, davon 1103 mit einem Fund; 189 eine Ebene darunter, 16 zwei oder mehr, 64 ohne irgendetwas Aufgelistetes über sich — und von diesen 269 fand keine einzige etwas. Der Abstand trennt nichts, in keine Richtung.

**Der Name schon.** Eine Sonde fragt nach demselben Namen in einem Verzeichnis nach dem anderen, und er ist nirgends. Über die vier Läufe hinweg wurden in mehr als einem Verzeichnis gefragt und in keinem gefunden: `.git`, `HEAD`, `Desktop.ini`, `AutoRun.inf`, `user32.dll`, `config`, `qtlogging.ini` und `vlc.mo`, und keiner von ihnen tauchte danach irgendwo auf, weder in einem aufgelisteten Verzeichnis noch außerhalb. Der Name, den jemand öffnet, wird einmal gefragt, an einer Stelle, und er ist da.

**Die Regel.** Ein Name, nach dem in so vielen Verzeichnissen gefragt wurde, wie `--probes` nennt, und der in keinem davon gefunden wurde, ist eine Sonde. Eine Frage nach einem solchen Namen in einem Verzeichnis, das nichts hält, wird als abwesend beantwortet und kauft keine Auflistung. Ein gehaltenes Verzeichnis antwortet wie eh und je aus seiner Auflistung, auch für einen verbrannten Namen, der in ihr steht. Jeder andere Name kauft die Auflistung des Verzeichnisses um ihn herum, und das ist [80](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nie-auf-der-leitung) unverändert.

**Was das spart.** Die vier Läufe unter der Regel nachgespielt, bei einer Schwelle von einem Verzeichnis: 247 der 269 Fragen werden ohne Leitung beantwortet, und 22 kaufen weiterhin eine Auflistung, 16 davon in der Wurzel, die ohnehin aufgelistet wird. Von den 32 Auflistungen, die der Lauf um 02:48 für eine Sonde gekauft hat, bleibt eine übrig. Bei zwei Verzeichnissen sind es 177 von 269 und bei drei 171, und bei keiner der drei Schwellen wurde je ein verbrannter Name gefunden.

**Ein Verzeichnis, und ein Schalter.** Die Schwelle ist `--probes <directories>`, in der Vorgabe eins, und sie nimmt `off` wie die drei Optionen des Vorauslesens. Zwei wäre die vorsichtige Zahl, und die Läufe stützen sie nicht: In den beiden kurzen Läufen brennt bei zwei überhaupt nichts, weil kein Name in zwei Verzeichnissen vorkam, und die Sicherheit, die sie kaufen soll, taucht in den Messungen nirgends auf. Zum Kalibrieren braucht es einen Lauf, der sagt, welche Namen er verbrannt hat und was jeder gekostet hat, und das ist [#85](https://github.com/ernolf/WinDAV/issues/85). Bis dahin ist alles über eins geraten, und `off` ist die Antwort auf die Meldung einer Datei, die nicht gefunden wurde.

**Im Speicher, für die Dauer eines Mounts.** Was verbrannt ist, wird jedes Mal neu gelernt, wenn ein Mount hochkommt. Nichts wird auf die Platte geschrieben, also veraltet dort auch nichts, ein Neustart räumt es weg, und das Wiederlernen kostet nichts, weil die Programme, die sondieren, es unablässig und in Schüben tun. Es ist das Erste, was diese Schicht sich über einen Namen merkt statt über ein Verzeichnis, und es ist eine Zählung, wo ein Name nicht war, keine Antwort über einen Pfad: [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht) gilt weiter, insofern über das, was ein Pfad ist, nichts aufgeschrieben wird.

**Nicht der Prozess, der gefragt hat.** WinFsp reicht die Prozesskennung des Aufrufers an `Create`, `Open` und `Rename` weiter. `GetSecurityByName`, der Rückruf, an dem eine Sonde ankommt, ist keiner der drei, und er wird beantwortet, bevor überhaupt geöffnet wird. Und selbst wo die Kennung zu lesen ist, trennt sie nichts, denn jede Shell-Erweiterung läuft im Prozess `explorer.exe`, und der Explorer selbst auch. Woher eine Frage kommt, ist hier nicht zu lesen, und nach den Messungen muss es das auch nicht.

**Was der Mini-Redirector stattdessen tut.** 392 Sekunden NcDavTray über dieselben Freigaben, aus dem Zugriffsprotokoll des Servers gelesen: 475 Anfragen, davon 284 ein `PROPFIND` nach einem einzelnen Namen, den es nicht gab, 104 davon nach `.git` und 104 nach `HEAD`, jede mit einer 404 von im Mittel 351 Bytes beantwortet. Er hält nichts über einen abwesenden Namen, also erreicht ihn jede der 284. Unter dieser Regel kauft die erste Frage nach jedem dieser Namen eine Auflistung, und keine der übrigen kostet etwas, und das ist die erste Stelle, an der dieser Mount deutlich billiger ist als der, den Windows mitliefert.

**Was schiefgehen kann.** Ein Programm, das eine Datei öffnet, nach deren Namen anderswo schon vergeblich gesucht wurde, und zwar in einem Verzeichnis, das nichts hält, bekommt gesagt, die Datei sei nicht da. Kein in den vier Läufen verbrannter Name wurde danach je gefunden, aber vier Läufe sind vier, und `config` — einer der acht — ist die Art Name, die ein Programm ein Verzeichnis weiter durchaus finden könnte. Zwei Dinge begrenzen das: Ein gehaltenes Verzeichnis ist nie betroffen, weil es aus seiner Auflistung antwortet, und `--probes off` nimmt die Regel ganz heraus. Wo Auflistungen gar nicht gehalten werden — die Einstellung, die jene Schicht herausnimmt —, geht eine Frage nach einem einzelnen Namen zum Server wie zuvor, weil es dann nichts gibt, woraus sie beantwortet werden könnte. Und die Wurzel hat kein Verzeichnis um sich herum und wird beantwortet wie immer.

**Was dies nicht entscheidet.** Nicht die Breite des Vorauslesens. Nicht, was ein Lauf über die Programme berichten soll, die ihn absondieren, das ist [#85](https://github.com/ernolf/WinDAV/issues/85), und nicht die Einstellungen irgendeines von ihnen, die gehören dem, der sie installiert hat.

Kosten einer Umkehr: gering. Eine Zählung von Namen in der Schicht, die Auflistungen hält, und ein Zweig vor der Auflistung, die [80](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nie-auf-der-leitung) kauft.

Umgesetzt in [#87](https://github.com/ernolf/WinDAV/pull/87): `_nowhere`, das je Name zählt, in wie vielen Verzeichnissen er gefehlt hat, und `_burned`, das die Namen hält, die die Schwelle erreicht haben, beides im Arbeitsspeicher und beides so lange wie der Mount; `NameOf`, `Nowhere` und `Burned` als die drei Zugriffe darauf; der Zweig in `DirectoryCache.GetAsync`, der einen verbrannten Namen als abwesend beantwortet, bevor die Auflistung gekauft wird, die [80](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nie-auf-der-leitung) sonst kauft, und `AroundAsync`, das dabei aufgelöst ist, weil `GetAsync` den Zweig nun selbst trägt; und `--probes <directories>` mit `WINDAV_PROBES`, in der Vorgabe eins und mit `off` wie die drei Optionen des Vorauslesens. Fünf Tests decken die Regel, das gehaltene Verzeichnis, den Namen, nach dem nirgends sonst gesucht wurde, die Schwelle zwei und `off`; 710 Tests grün. Der Live-Test, an dem die erste Fassung dieser Entscheidung gefallen war — eine fünf Ebenen tiefe Datei über ihren vollen Pfad geöffnet, ohne dass ein Fenster vor dem Mount stand —, findet die Datei und kostet dafür genau ein `PROPFIND`.

## 82. Was zuletzt geändert wurde, wird zuerst vorausgelesen

Zwei Läufe am 3. September 2026 mit derselben Arbeit — einen Ordner Musik in VLC öffnen, zwischen Titeln springen, danach in einem Film mehrmals vor und zurück —, einmal mit `--list-ahead off` und einmal, wie es eingestellt ist. Ohne Vorauslesen: 64 `PROPFIND`, 39 geöffnete Verzeichnisse, 2 davon ohne Wartezeit. Mit: 158 `PROPFIND` auf 142 Adressen, 50 geöffnete Verzeichnisse, 12 davon ohne Wartezeit. Die Wartezeit auf Fragen nach einem einzelnen Namen fiel von 9,1 auf 4,6 Sekunden. 94 zusätzliche Anfragen kauften zehn zusätzliche sofortige Öffnungen, und 92 der 142 aufgelisteten Verzeichnisse hat in beiden Läufen niemand je geöffnet.

**Die Erstöffnungen, die warten mussten, blieben, wie sie waren:** 37 mit zusammen 7,6 Sekunden ohne, 38 mit zusammen 8,2 Sekunden mit Vorauslesen. Kein einziges Verzeichnis, das jemand öffnete, kam früher an, weil es vorausgelesen worden wäre — was es brachte, brachte es vollständig über die zwölf, die schon dalagen. Das Vorauslesen geht durch dasselbe Tor wie alles andere, und das lässt zwei Anfragen zugleich hinaus; ob die 0,6 Sekunden Unterschied die Plätze sind, die es genommen hat, oder Rauschen über 38 Öffnungen, sagt der Lauf nicht.

**Daneben trifft nicht die Menge, sondern die Reihenfolge.** Eine Runde Vorauslesen darf 32 Anfragen, und was sie nicht schafft, wird fallen gelassen statt nachgeholt: Wenn ein Verzeichnis mehr Kinder hat, als eine Runde trägt, entscheidet allein die Reihenfolge in der Warteschlange, welche davon geholt werden. Und auch unterhalb dieser Grenze entscheidet sie, was zuerst da ist — bei zwei Anfragen zugleich und rund 200 Millisekunden je Anfrage ist eine volle Runde gut drei Sekunden lang, und wer in dieser Zeit einen Ordner öffnet, der hinten steht, hat für ihn bezahlt und wartet trotzdem. Eingereiht wird heute in der Reihenfolge, in der der Server die Einträge liefert, also nach ihren Namen, und der Name eines Ordners sagt über den, der ihn als Nächstes öffnet, nichts.

**Die Zeit der letzten Änderung liegt schon da.** Jedes `PROPFIND` dieses Mounts verlangt `getlastmodified` mit, und die Angabe steht an jedem Eintrag einer Auflistung, bevor irgendetwas eingereiht wird. Nach ihr zu sortieren kostet keine Anfrage, keinen Speicher, den es nicht ohnehin gibt, und keine Runde. Es ist die einzige Verbesserung an dieser Stelle, die nichts kostet als die Sortierung selbst.

**Verglichen wird nur unter Geschwistern.** Nextcloud reicht eine Änderung nach oben durch: `Propagator::propagateChange` setzt die `mtime` jedes Elternverzeichnisses auf den größeren der beiden Werte. Die letzte Änderung eines Ordners heißt dort also „wann zuletzt irgendwo darunter etwas geschehen ist" und nicht „wann zuletzt direkt darin". Über einen ganzen Baum hinweg wäre das unbrauchbar, weil jeder Ordner über einer Änderung frisch aussieht und die Wurzel immer die frischeste ist. Verglichen werden aber immer nur die Kinder eines Verzeichnisses miteinander, und dort ist genau das die richtige Auskunft: Von 28 Ordnern nebeneinander ist der interessant, unter dem zuletzt etwas passiert ist, gleich wie tief.

**Wo nichts weitergereicht wird, taugt die Angabe weniger und schadet nicht.** Ein Server ohne diese Weitergabe meldet für ein Verzeichnis, wann zuletzt ein Eintrag darin angelegt oder gelöscht wurde; das ist ein schwächeres Signal, aber kein falsches. Und wo für ein Verzeichnis überhaupt keine Zeit kommt, bleibt die Reihenfolge, in der der Server geliefert hat. Die Regel darf nie davon abhängen, dass die Angabe da ist, und sie sortiert, was keine hat, ans Ende, ohne es wegzulassen.

**Kein zweiter Schlüssel.** Der ETag liegt genauso frei daneben und trägt hier nichts: Er sagt, dass etwas anders ist, nie wann. Zwei ETags lassen sich vergleichen, aber nicht ordnen, und eine Reihenfolge ist genau das, was hier gebraucht wird.

**Was schiefgehen kann.** In einem Baum, in dem sich seit Jahren nichts ändert, tragen alle Kinder dieselbe Zeit; dort sortiert die Regel nach nichts und ist weder besser noch schlechter als heute. Wer gezielt in ein altes Archiv geht, wird von ihr nicht bedient — sie ordnet nach dem, was der Baum zuletzt getan hat, und nicht nach dem, was ein Mensch vorhat. Und sie ändert nichts an der Menge: 92 unnötige Auflistungen bleiben 92, sie stehen nur weiter hinten. Das ist [83](#83-calibrate-setzt-die-breite-des-vorauslesens-es-schaltet-es-nicht-ab).

**Was den Beleg bringt, und dass es ihn noch nicht gibt.** Ob „zuletzt geändert" auch „als Nächstes geöffnet" heißt, sagt keine der bisherigen Messungen; der Lauf um 15:05 hat 17 Verzeichnisse mit mehr als einem vorausgelesenen Kind und 135 Kinder darunter, aber nicht deren Zeiten, und nachträglich waren sie nicht zu beschaffen. Der Beleg kommt darum aus dem nächsten Lauf und ist dieselbe Zahl wie bisher: wie viele Verzeichnisse bei der ersten Öffnung schon dalagen, heute 12 von 50, bei gleicher Zahl von Anfragen. Steigt sie, trägt der Schlüssel; bleibt sie stehen, war es der falsche.

**Was dies nicht entscheidet.** Nicht, wie viele Verzeichnisse eine Runde holen darf, das ist [83](#83-calibrate-setzt-die-breite-des-vorauslesens-es-schaltet-es-nicht-ab). Nicht die Tiefe, die eins ist und eins bleibt. Nicht, ob eine gehaltene Auflistung noch gilt, das ist [76](#76-auflistungen-werden-gehalten-ein-etag-sagt-ob-sie-noch-gelten-und-f5-wirft-sie-weg) über den ETag, der hier gerade nicht der Schlüssel ist.

Kosten einer Umkehr: gering. Eine Sortierung vor dem Einreihen in `DirectoryCache.Queue`, und sonst nichts.

Umgesetzt in [#90](https://github.com/ernolf/WinDAV/pull/90): `DirectoryCache.Queue` sammelt die Kinder, die es holen will, und reiht sie nach `LastModified` ein, das jüngste zuerst. Die Sortierung ist stabil, also behalten gleich alte Kinder die Reihenfolge, in der der Server sie geliefert hat, und ein Baum, in dem sich nichts geändert hat, verhält sich genau wie zuvor; ein Kind, für das keine Zeit kommt, geht ans Ende der Runde statt aus ihr heraus. Keine neue Option, keine zusätzliche Anfrage, eine einzige Methode berührt. Vier Tests, jeder mit Platz für genau eine Anfrage hinter der Auflistung, decken die vier Regeln: das vor fünf Minuten geänderte Verzeichnis wird vor dem ein Jahr alten geholt, das dem Namen nach vorn stünde; drei gleich alte fallen auf die Reihenfolge des Servers zurück; ein Verzeichnis, für das der Speicher keine Zeit liefert, verliert gegen ein ein Jahr altes; und eines ohne Zeit wird trotzdem vorausgelesen, wenn Platz ist. Der Test-Speicher hat dafür eine Zeit je Verzeichnis bekommen und liefert seine Auflistungen nach Namen sortiert. Der Beleg aus dem nächsten Lauf steht aus.

## 83. `calibrate` setzt die Breite des Vorauslesens, es schaltet es nicht ab

Der Deckel ist da. `--list-ahead-requests` steht in der Vorgabe auf 32, weil das für [#27](https://github.com/ernolf/WinDAV/issues/27) vermessene Konto in keinem seiner Verzeichnisse mehr als 28 Unterordner hat; er zählt Anfragen und nie Einträge, weil die Breite eines Verzeichnisses etwa 0,7 Millisekunden je Eintrag kostet und eine Anfrage etwa 160. Er gilt je Runde, und eine Runde ist, was eine Auflistung anstößt, auf die jemand gewartet hat: Was sie nicht schafft, wird fallen gelassen und nicht nachgeholt, weil der Mensch bis dahin weitergegangen ist.

**Die Vorgabe bleibt eine Zahl und wird keine Messung.** Ein Mount, der sich anders verhält, je nachdem ob jemand vorher gemessen hat, ist für den unvorhersagbar, der nie misst, und das sind die meisten. Die Vorgabe muss deshalb auf einem Server, über den nichts bekannt ist, niemandem weh tun, und 32 tut das: Ein Verzeichnis mit 32 Unterordnern kostet vorausgelesen 32 Anfragen und damit rund fünf Sekunden Rechenzeit auf dem Server, verteilt über die Zeit, in der ohnehin jemand liest. Das ist die Größenordnung, die ein Mensch mit einem Dateimanager ohne Vorauslesen auch erzeugt, nur früher.

**`calibrate` verschiebt die Zahl, es entscheidet sie nicht.** [#43](https://github.com/ernolf/WinDAV/issues/43) misst am Server, wo er nicht mehr schneller wird, und schreibt das Ergebnis mit dem Datum zum Server statt zum Mount. Wo diese Grenze niedrig liegt, ist ein Vorauslesen, das dieselben Plätze im Tor beansprucht, teurer für den, der wartet, und die Runde wird schmaler; wo sie hoch liegt, wird sie breiter. Eine von Hand gesetzte Zahl schlägt die gemessene, wie überall sonst.

**Abgeschaltet wird nichts von selbst.** `--list-ahead off` gibt es für den, der es will, und es ist der Weg, an dem die Messung dieser Entscheidung überhaupt hängt. Aber eine Messung, die es von sich aus abschaltet, nähme dem Mount seine Beschleunigung ausgerechnet dort, wo eine Auflistung am längsten dauert, und ließe den, der wartet, jede einzelne davon selbst bezahlen. Der schmalste gemessene Wert ist eine Anfrage je Runde, und das ist noch immer das Verzeichnis, das als Nächstes geöffnet wird — nach [82](#82-was-zuletzt-geändert-wurde-wird-zuerst-vorausgelesen) ist es das mit der besten Aussicht darauf und nicht das mit dem ersten Namen.

**Was `calibrate` nicht setzt.** Nicht die Tiefe: Sie ist eins, weil eine Ebene tiefer niemand hinsieht, und das hängt am geöffneten Fenster und nicht am Server. Nicht, wie viele Auflistungen gehalten werden: Das hängt am Konto und am Arbeitsspeicher des Rechners. Nicht die Schwelle für Sonden: Die hängt an den Programmen, die auf dem Rechner laufen, und ihr Beleg ist [#85](https://github.com/ernolf/WinDAV/issues/85).

**Was schiefgehen kann.** Eine gemessene Zahl veraltet, weil ein Server sich ändert; sie trägt darum das Datum, an dem sie gefunden wurde, und lässt sich neu finden. Eine Messung, die in eine ruhige Minute fällt, deckelt zu weit, und eine in eine ausgelastete zu eng; beides ist nicht schlimmer als die Zahl, die heute geraten ist, und beides ist sichtbar, weil `calibrate` ausdruckt, was es gefunden hat.

**Was dies nicht entscheidet.** Nicht, wie gemessen wird und wie viele Anfragen gleichzeitig unterwegs sein dürfen, das ist [#43](https://github.com/ernolf/WinDAV/issues/43) und [75](#75-der-lesepfad-im-voraus-lesen-attribute-kurz-halten-und-die-breite-vom-server-bestimmen-lassen). Nicht die Reihenfolge, das ist [82](#82-was-zuletzt-geändert-wurde-wird-zuerst-vorausgelesen).

Kosten einer Umkehr: gering. Ein Wert mehr, den `calibrate` schreibt, und ein Schalter, den es dabei nicht anfasst.

Nicht umgesetzt. Verzeichnet in [#89](https://github.com/ernolf/WinDAV/issues/89).

## 84. Der Mount hält fest, wer ihn abgelaufen ist und was die Shell registriert hat

Ein Lauf vom 3. September 2026 mit abgeschaltetem Vorauslesen, 134 Sekunden, ein Explorer-Fenster durch vier Ordner und danach in Ruhe gelassen: 598 Fragen nach einem einzelnen Namen, 243 davon als abwesend beantwortet, 228 davon nach `.git` und `HEAD`, dazu 32 aufgelistete Verzeichnisse und 87 Anfragen. Zwei Programme haben das erzeugt, und der Mount benennt keines von beiden. Das eine fragt in jedem Ordner, an dem das Fenster vorbeikommt, nach `.git` und `HEAD`; das andere lief um 13:07:55 von `/[Public]Shares` bis in jedes Blatt, sechzehn Sekunden, Ebene für Ebene, 200 bis 450 Millisekunden je Ebene, und trug dabei keine einzige Frage nach einem einzelnen Namen. Wer das Protokoll hinterher liest, sieht beide und kann nur raten, wer sie sind — und wie wenig das Raten taugt, hat die Whitelist in TortoiseGit gezeigt: Sie hat die Sonden von 246 auf 31 gedrückt und den Crawl stehen lassen.

**Wo der Prozess zu haben ist und wo nicht.** WinFsp reicht durch, wer gefragt hat: `FspFileSystemOperationProcessId`, in der hier verwendeten Anbindung `FileSystemBase.GetOperationProcessId`, und null, wenn nichts durchzureichen ist. Die eigene Dokumentation sagt, wo das gilt — *valid only during Create, Open and Rename requests when the target exists* —, und dieser eine Satz entscheidet den ganzen Zuschnitt. Ein Verzeichnis, das jemand öffnet, ist ein `Open` auf etwas, das es gibt; ein Crawl lässt sich damit unmittelbar benennen, mit Namen und Kennung. Eine Frage nach `.git` in einem Ordner, der keines hat, ist ein `GetSecurityByName` nach einem Namen, den es nicht gibt, und dafür ist keine Kennung zu haben, nie. [#85](https://github.com/ernolf/WinDAV/issues/85) legt die Zuordnung zum Prozess als nutzlos beiseite, weil jeder Overlay-Handler in `explorer.exe` läuft; das stimmt innerhalb von `explorer.exe` und nur dort. Es sagt nichts darüber, ob das Programm, das den Baum abläuft, überhaupt `explorer.exe` ist, und genau diese Frage hat der Crawl offen gelassen.

**Der Bericht hat deshalb drei Teile, und jeder beantwortet, was der vorige nicht kann.** Wer was geöffnet hat, genommen beim `Open`: das Programm mit Namen und Kennung, wie viele Einträge, wie viele davon Verzeichnisse und wie lange sie insgesamt gewartet haben. Wonach gefragt und was nie gefunden wurde, genommen aus der Buchführung, die es schon gibt: der Name, wie oft die Antwort war, dass dort nichts ist, und wie viele Auflistungen diese Antworten gekauft haben. Und was die Shell registriert hat, aus der Registry gelesen: die Overlay-Handler, weil eine Sonde keine Kennung trägt und die Liste des Installierten das Einzige ist, was sie noch benennt.

**Eine Liste von Sondennamen wird nicht geführt.** Entscheidung [81](#81-ein-anderswo-nicht-gefundener-name-kauft-keine-auflistung) zählt bereits jeden Namen, der in Verzeichnis um Verzeichnis gesucht und in keinem gefunden wurde — daran entscheidet `--probes` —, der Bericht liest das und pflegt nichts Eigenes. Eine eingebaute Liste aus `.git`, `HEAD` und `desktop.ini` ist in dem Moment veraltet, in dem ein Programm auftaucht, an das niemand gedacht hat; die Buchführung hat `VIDEO_TS` gefunden, ohne dass es jemand vorher benannt hätte. Gedruckt werden die zwanzig teuersten, der Rest wird in einer Zeile gezählt, damit ein Programm, das tausend verschiedene Namen abklopft, aus dem Bericht kein Protokoll macht.

**Geschrieben wird er vom Mount beim Abbau, nicht von einem eigenen Befehl.** Zwei der drei Teile bestehen nur im laufenden Prozess, und von außen kann ihn nichts fragen: Der Kanal zu einem laufenden Mount ist [#45](https://github.com/ernolf/WinDAV/issues/45) und ist nicht gebaut. Ein Befehl beantwortete also allein den dritten Teil, und den kann ein Mensch auch selbst aus der Registry lesen. Er geht ins Protokoll auf der Stufe `information`, die ohnehin an ist und die `--log off` genauso stilllegt wie alles andere — ein Bericht, den man erst einschalten muss, fehlt an dem Tag, an dem man ihn braucht, und dieser kostet ein paar Dutzend Zeilen je Mount.

**Die Registry wird so gelesen, wie Windows sie liest.** Die Overlay-Handler unter `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers` und derselbe Schlüssel unter `HKCU`, ordinal sortiert und nicht nach Gebietsschema, weil die führenden Leerzeichen, mit denen Hersteller ihre Schlüsselnamen auffüllen, genau der Zweck dieser Sortierung sind und ein kulturabhängiger Vergleich sie anders gewichtet. Jeder Name enthält eine CLSID, die CLSID führt über `Classes\CLSID\{...}\InprocServer32` auf das Modul, und das Modul trägt den Hersteller in seinen eigenen Versionsinformationen. Windows lädt die ersten fünfzehn und ignoriert den Rest, deshalb markiert der Bericht, wo diese Linie liegt: Ein Handler darunter kostet nichts und taugt nicht als Verdächtiger. Geraten wird hier nichts — der Pfad einer DLL benennt das Programm, das sie installiert hat.

**Der Mount schreibt in nichts davon hinein.** Ein Overlay-Handler gehört dem Programm, das ihn installiert hat, er wird je CLSID einmal in `explorer.exe` geladen und gilt für alle Laufwerke zugleich, und ihn abzumelden oder umzubenennen ändert das Verhalten auf der lokalen Platte genauso wie auf diesem Mount. Es gibt dafür keinen Geltungsbereich je Laufwerk, und es gibt keine höfliche Fassung davon. Der Bericht sagt, welches Programm und was es kostet; die Änderung macht der Mensch, in den Einstellungen dieses Programms, und wo diese Einstellung liegt, ist Dokumentation und nicht Code.

**Was schiefgehen kann.** Ein Mount, der abgeschossen statt beendet wird, schreibt keinen Bericht, und Strg+C ist der gewöhnliche Weg hinaus. Ein Prozess, der weg ist, bevor seine Kennung nachgeschlagen wird, hat keinen Namen mehr; deshalb wird der Name beim `Open` genommen und nicht am Ende. Windows vergibt Kennungen wieder, über einen Lauf von Stunden kann eine Zeile also zwei Programme benennen; die Zahl daneben ist dann falsch, ohne dass der Bericht es merkt, und das spricht dafür, einen gemessenen Lauf zu lesen und nicht eine Woche. Ein 32-Bit-Handler trägt sein Modul unter `WOW6432Node` ein, ein je Benutzer registrierter unter `HKCU`; beides wird gelesen, und ein Modul, das nicht dort liegt, wo seine CLSID es angibt, wird als fehlend gemeldet und nicht weggelassen.

**Was das nicht entscheidet.** Nicht die Schwelle, ab der ein Name als Sonde gilt: Das ist `--probes` und Entscheidung [81](#81-ein-anderswo-nicht-gefundener-name-kauft-keine-auflistung). Nicht, wie ein laufender Mount erreicht wird: Das ist [#45](https://github.com/ernolf/WinDAV/issues/45). Nicht, was ein Mensch in TortoiseGit einstellen soll: Das gehört auf eine Wiki-Seite und nicht ins Programm. Nicht die Abfrage im Leerlauf — 45 Öffnungen und 10 Auflistungen in 93 Sekunden, ohne dass jemand das Fenster anfasst —, die dieser Bericht zum ersten Mal benennen wird und die danach ein eigenes Issue ist.

Kosten einer Umkehr: gering. Ein Leser für die Registry, ein Zähler beim `Open`, eine Zahl mehr in einer Buchführung, die es schon gibt, und ein Block dort, wo der Mount ohnehin schreibt, dass er abgebaut wird.

Umgesetzt in [#91](https://github.com/ernolf/WinDAV/pull/91): `OpenTally` zählt je Prozess die Öffnungen, davon die Verzeichnisse und die Wartezeit im eigenen `Open`; `DirectoryCache.Absences()` liefert je Name, wie oft er als abwesend beantwortet wurde und wie viele Auflistungen das gekauft hat; `ShellOverlays` liest die Overlay-Handler aus HKLM und HKCU, sortiert ordinal wie Windows sortiert und löst jede CLSID über die 64- und die 32-Bit-Sicht auf `InprocServer32` auf; `MountReport` setzt daraus den Block, den `WinDavFileSystem` beim Abbau auf `information` schreibt. Die Prozesskennung wird an genau einer Stelle gefragt, im `Open`, und über eine Naht, die 0 meldet, wo WinFsps native Bibliothek nicht zu laden ist — ohne sie stürbe jeder Test auf einem Läufer ohne Treiber. Ein verwalteter Handler steht unter der Assembly aus `CodeBase` und nicht unter dem Shim `mscoree.dll`, der ihm sonst Microsofts Namen gäbe; einer, der nur mit seinem bloßen Dateinamen registriert ist, wird als das gemeldet und nicht als fehlend, weil der Suchpfad, der ihn auflöst, dem ladenden Prozess gehört und nicht diesem. Zwei Läufe am 04.09. decken sich Zeile für Zeile mit dem Protokoll, und die Zuordnung löst bis auf die einzelne Instanz auf, ohne eine Zeile `unknown`. Die Abfrage im Leerlauf hat sich dabei nicht gezeigt: bei offenem Ordner lagen 54 Sekunden ohne eine einzige Zeile. Sie ist absichtlich hervorzurufen, bevor daraus ein Issue wird.