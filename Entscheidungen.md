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
- [55. Hrefs werden dekodiert und segmentweise verglichen](#55-hrefs-werden-dekodiert-und-segmentweise-verglichen)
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
- [74. Protokollierung: fünf Stufen, vier Bereiche, und die lauten schalten sich selbst ab](#74-protokollierung-fünf-stufen-vier-bereiche-und-die-lauten-schalten-sich-selbst-ab)
- [75. Der Lesepfad: vorauslesen, Attribute Sekunden halten, die Breite messen](#75-der-lesepfad-vorauslesen-attribute-sekunden-halten-die-breite-messen)
- [76. Auflistungen werden gehalten, und ein Collection-ETag sagt, ob sie noch gelten](#76-auflistungen-werden-gehalten-und-ein-collection-etag-sagt-ob-sie-noch-gelten)
- [77. Eine gehaltene Auflistung beantwortet auch, was nicht in ihr steht](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht)
- [78. Eine abgelaufene Auflistung wird neu geholt, wenn nach einem Namen darin gefragt wird](#78-eine-abgelaufene-auflistung-wird-neu-geholt-wenn-nach-einem-namen-darin-gefragt-wird)
- [79. Eine Anfrage, die schon unterwegs ist, wird abgewartet statt erneut gestellt](#79-eine-anfrage-die-schon-unterwegs-ist-wird-abgewartet-statt-erneut-gestellt)
- [80. Eine Frage nach einem einzelnen Namen wird im Mount beantwortet, nicht auf der Leitung](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nicht-auf-der-leitung)
- [81. Ein Name, der überall fehlt, kauft keine Auflistung](#81-ein-name-der-überall-fehlt-kauft-keine-auflistung)
- [82. Was zuletzt geändert wurde, wird zuerst vorausgelesen](#82-was-zuletzt-geändert-wurde-wird-zuerst-vorausgelesen)
- [83. calibrate setzt die Breite des Vorauslesens, es schaltet es nicht ab](#83-calibrate-setzt-die-breite-des-vorauslesens-es-schaltet-es-nicht-ab)
- [84. Der Mount meldet, wer ihn durchlaufen hat und was die Shell registriert hat](#84-der-mount-meldet-wer-ihn-durchlaufen-hat-und-was-die-shell-registriert-hat)
- [85. Der Mount sagt, dass die Groß-/Kleinschreibung zählt, weil sie es tut](#85-der-mount-sagt-dass-die-groß-kleinschreibung-zählt-weil-sie-es-tut)
- [86. Ein Schreibvorgang ist fertig, wenn der Server ihn hat](#86-ein-schreibvorgang-ist-fertig-wenn-der-server-ihn-hat)
- [87. Die Bedingungen eines Schreibvorgangs reisen auf dem zusammensetzenden MOVE](#87-die-bedingungen-eines-schreibvorgangs-reisen-auf-dem-zusammensetzenden-move)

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

`.gitattributes` setzt `* text=auto eol=lf`, `.editorconfig` stimmt zu. Das Repository speichert damit ausnahmslos LF.

Der Grund ist das Formattor: `dotnet format --verify-no-changes` muss auf einem Windows- und auf einem Linux-Agenten dieselbe Antwort geben, und ein Arbeitsbaum je Plattform machte das Tor davon abhängig, wo es lief.

Zwei Endungen werden trotzdem als CRLF ausgecheckt. `.cmd` und die PowerShell-Endungen, weil der Interpreter sie sonst falsch liest. `packages.lock.json`, weil `dotnet restore` sie auf Windows mit CRLF schreibt und eine Datei, die ein Werkzeug bei jedem Lauf neu schreibt, so ausgecheckt gehört, wie dieses Werkzeug sie schreibt. `eol` betrifft nur das Auschecken, nicht den Blob.

Kosten der Umkehr: ein normalisierender Commit über den ganzen Baum. Jetzt billig, später hässlich.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)). Die Zeile für die Sperrdateien kam mit [#69](https://github.com/ernolf/WinDAV/pull/69).

## 12. GPL-3.0-or-later, REUSE, DCO

Die Lizenz ist GPL-3.0-or-later, passend zu NcDavTray und verträglich mit der GPLv3 von WinFsp. Die Einhaltung folgt der REUSE-Spezifikation: jede Quelldatei trägt einen SPDX-Kopf, `REUSE.toml` deckt die Dateien ab, die keinen tragen können, und der Lizenztext liegt in `LICENSES/`. Beiträge werden abgezeichnet (DCO), nicht per Übertragung des Copyrights eingebracht.

Kosten der Umkehr: eine Neulizenzierung braucht die Zustimmung jedes Beitragenden. Praktisch nicht umkehrbar, und das ist die Absicht.

Von Anfang an im Baum, vor den Pull Requests ([`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7)); der Sign-off-Hook kam in [`1f14c4c`](https://github.com/ernolf/WinDAV/commit/1f14c4c4bbbb3a78640a1e96efb2be827a330a4c).

## 13. WinFsp als Dateisystem-Host

Den Mount stellt WinFsp über seine offiziellen .NET-Bindings bereit, referenziert als NuGet-Paket ([56](#56-winfsp-wird-als-nuget-bindung-eingebunden-der-treiber-ist-eine-mindestanforderung)).

Die Alternative, das Windows Projected File System, ist von der Anlage her leselastig und ergibt kein allgemeines Netzlaufwerk zum Lesen und Schreiben. Einen Redirector im Kernelmodus zu schreiben liegt außerhalb des Rahmens dieses Projekts.

WinFsp steht unter GPLv3; die Lizenzwahl in [12](#12-gpl-30-or-later-reuse-dco) und diese hier sind eine Entscheidung und nicht zwei. Das Einhängen kostet keine Administratorrechte, der Installer des Treibers braucht sie einmal.

Kosten der Umkehr: `WinDav.Fs` wäre das einzige Projekt, das sich ändert, und genau dafür ist es ein eigenes Projekt.

Umgesetzt in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 14. xunit.v3 auf Microsoft.Testing.Platform

Die Tests sind xunit.v3 und laufen auf Microsoft.Testing.Platform statt auf VSTest; `test.runner` in `global.json` wählt den Runner für das ganze Repository. Das ist keine Vorliebe — das .NET-10-SDK weigert sich, ein Projekt für diese Plattform über das VSTest-Target zu starten.

Damit entfallen die Begleiter aus der VSTest-Zeit: kein `Microsoft.NET.Test.Sdk`, kein `xunit.runner.visualstudio`, kein `coverlet.collector`. Ein Testprojekt ist seine eigene ausführbare Datei, die Abdeckung kommt von `Microsoft.Testing.Extensions.CodeCoverage`, und der Aufruf lautet `dotnet test --solution WinDAV.slnx`. Der Test-Explorer in Visual Studio braucht die Unterstützung für die Microsoft Testing Platform in seinen Optionen.

Ein Lauf ohne Tests endet mit Rückgabewert 8 statt 0. Das bleibt so: das Testtor lässt sich nicht dadurch bestehen, dass es leer ist.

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

Die beiden verworfenen Wege kosten mehr, als sie bringen. Erbte Nextcloud von `WebDavProvider`, müsste `Providers.Nextcloud` auf `Providers.WebDav` referenzieren — der Standardprovider würde zur Abhängigkeit des Herstellerproviders, und Provider sind Geschwister. Ein eigenes Projekt nur für die Basisklasse wäre eine neunte Assembly für eine Datei. Zur Laufzeit sind alle drei identisch: gleiche Vererbung, gleicher Dispatch. Die Wahl ist eine über Abhängigkeiten, nicht über Geschwindigkeit.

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

Abgelöst durch [87](#87-die-bedingungen-eines-schreibvorgangs-reisen-auf-dem-zusammensetzenden-move): die Bedingungen reisen auf dem zusammensetzenden MOVE, nur die ersten beiden Fälle fallen noch zurück, und ein gestückelter Upload liefert ein ETag.

Umgesetzt in [#10](https://github.com/ernolf/WinDAV/pull/10).

## 35. Ein Chunk wird in einen geliehenen Puffer gelesen

Jeder Chunk geht als `MemoryStream` über einen Puffer aus `ArrayPool<byte>.Shared` hinaus. Ein Upload hält damit einen Chunk im Speicher.

Ohne Kopie ginge es nicht: `StreamPayload.TryComputeLength` meldet nur für suchbare Ströme eine Länge, und ein PUT ohne `Content-Length` ist keiner. Ein Sichtfenster auf den Quellstrom, das `CanSeek` behauptet, ohne es einlösen zu können, bricht beim ersten Wiederholungsversuch von `HttpClient`.

Daraus folgt eine Obergrenze von 100 MB je Chunk, die die Dokumentation nicht kennt — sie erlaubt fünf Gigabyte. Sie ist das Maß dafür, was ein Upload höchstens kostet, und deckt bei den zulässigen 10000 Chunks knapp ein Terabyte Datei ab. Darüber wird abgelehnt, nicht geraten.

Kosten der Umkehr: die Grenze ist eine Konstante. Der Puffer selbst wieder loszuwerden hieße, einen Strom zu bauen, der eine Länge melden kann, ohne suchbar zu sein — das ist eine Änderung an `StreamPayload`, nicht am Provider.

Abgelöst durch [87](#87-die-bedingungen-eines-schreibvorgangs-reisen-auf-dem-zusammensetzenden-move): ein Chunk liest seinen eigenen Abschnitt der Datei durch ein Fenster, das seine Länge nennen kann und innerhalb seines Abschnitts sucht; ein Upload hält also keinen Chunk im Speicher, und ein Chunk ist so groß, wie der Server sagt, bis zu den fünf Gigabyte, die das Protokoll erlaubt.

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

Keine Zeitgrenze am `HttpClient`. Sie umfasst auch das Lesen des Antwortkörpers, würde also einen großen Download dafür abschneiden, dass er lange dauert. Begrenzt wird über das Token des Aufrufers; für das Verbinden allein steht `ConnectTimeout` auf 30 Sekunden.

Keine Weiterleitungen. MOVE und COPY tragen ihr Ziel in einer Kopfzeile, die unterwegs niemand umschreibt. Still gefolgt, schriebe die Anfrage auf den alten Server, während die Antwort vom neuen käme. Ein Umzug wird einmal gemeldet und die Adresse einmal geändert.

Basic sofort, nicht auf Nachfrage. Challenge-Response kostet je Anfrage eine 401, und ein Server, der unangemeldete Anfragen mit 404 beantwortet, erfährt nie, wer fragt.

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

Der Umschlag selbst ist nicht generisch. `OcsPayload.Data` ist ein `JsonElement`, und gebunden wird erst, wenn der Status gelesen ist und dort ein Objekt steht. Grund: ein fehlgeschlagener Aufruf trägt `"data":[]` an der Stelle, an der sonst das Objekt steht. Ein Modell dagegen zu binden wirft einen JSON-Fehler, bevor irgendwer gesehen hat, was der Server tatsächlich gesagt hat — und der Aufrufer bekäme eine Ausnahme, die nichts mit seinem Problem zu tun hat.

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

Ein abgelaufener Token liest sich genauso, deshalb hat das Warten ein Ende. `WaitAsync` hört nach zwanzig Minuten auf, weil der Server einen Token so lange stehen lässt, und fragt einmal je Sekunde, wie es das Handbuch beschreibt. Beides sind Argumente mit Standardwert, damit ein Aufrufer, der es besser weiß, nicht gegen die Klasse arbeiten muss.

Die Frist wird nach dem Poll geprüft und nicht davor: die letzte Frage ist die, die sich lohnt, und eine in der letzten Sekunde gewährte Anmeldung ist eine Anmeldung.

Kosten der Umkehr: mittel. `null` in eine Ausnahme zu verwandeln würde jede Schleife betreffen, die pollt — es sind zwei, und eine davon steht in der Klasse selbst.

Umgesetzt in [#14](https://github.com/ernolf/WinDAV/pull/14).

Das Gegenstück in NcDavTray ist [`Invoke-NcLoginFlowPoll`](https://github.com/ernolf/NcDavTray/blob/main/modules/Invoke-NcLoginFlowPoll.ps1).

## 52. Das App-Passwort wird gelöscht, aber nicht darauf bestanden

`DeleteAppPasswordAsync` löscht das Passwort, mit dem die Anfrage gesendet wurde. Es ist das, was ein entferntes Konto dem Server schuldet: das Passwort hört auf dem Server auf zu gelten und nicht nur in diesem Programm.

Scheitert es, sagt die Ausnahme, was passiert ist, und der Aufrufer entfernt das Konto trotzdem. Das Handbuch sagt dasselbe. Der Benutzer kann ein liegengebliebenes App-Passwort in der Weboberfläche widerrufen; ein Konto, das sich nicht entfernen lässt, weil ein Server gerade nicht mag, ist der schlechtere Zustand.

Kosten der Umkehr: keine. Wer darauf bestehen will, fängt die Ausnahme nicht ab.

Umgesetzt in [#14](https://github.com/ernolf/WinDAV/pull/14).

Das Gegenstück in NcDavTray ist [`Revoke-NcAppPassword`](https://github.com/ernolf/NcDavTray/blob/main/modules/Revoke-NcAppPassword.ps1).

## 53. Der Browser wird gewählt, und die Adresse lässt sich kopieren

Die Oberfläche, die eine Anmeldung anstößt, öffnet nicht wortlos den Standardbrowser. Sie zeigt die installierten Browser zur Auswahl, mit dem Standardbrowser vorbelegt, und gibt die Adresse zum Kopieren heraus.

Der Grund ist die Anmeldung selbst. Wer in einem anderen Browser bereits mit dem richtigen Konto angemeldet ist, gewährt dort mit einem Klick, statt im Standardbrowser die ganze Anmeldung samt zweitem Faktor zu durchlaufen. Wer sich als jemand anderes anmelden will, braucht ein privates Fenster; ein zweiter Rechner oder ein Telefon ist derselbe Fall, und beide erreicht man nur über die kopierte Adresse.

Für die Schichten ändert das nichts: `LoginFlowClient` liefert die Adresse und wartet ([50](#50-der-browser-wird-nicht-in-der-herstellerschicht-geöffnet)). Die Auswahl gehört zu `WinDav.Cli` und zur späteren Oberfläche. Das Kommandozeilenprogramm erfüllt sie, indem es die Adresse ausgibt und den Standardbrowser öffnet.

Kosten der Umkehr: keine für die Schichten darunter.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

Die Gegenstücke in NcDavTray sind [`Get-InstalledBrowsers`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-InstalledBrowsers.ps1) und [`Open-UrlInBrowser`](https://github.com/ernolf/NcDavTray/blob/main/modules/Open-UrlInBrowser.ps1).

## 54. Ein Konto ist ein Anmeldename mit seinem Passwort

Der Login Flow gibt einen Namen und ein Passwort heraus. Dieser eine Name geht an beide Stellen, in den DAV-Pfad und in die Authentifizierung.

Er muss es: Nextcloud legt den Anmeldenamen der gewährenden Sitzung im Datensatz des App-Passworts ab und weist den Token unter jeder anderen Schreibweise zurück (`App token login name does not match`). Für den Pfad ist die Schreibweise gleichgültig — Kennung und E-Mail-Adresse erreichen dieselben Dateien.

Dass NcDavTray dasselbe Konto unter zwei Schreibweisen wiedererkennt und gleichschaltet, wird nicht übernommen. Der Grund dieser Logik liegt im Microsoft-Mini-Redirector, der je [Serveridentität](https://github.com/ernolf/NcDavTray/wiki/Server-identities) eine Sitzung führt und zwei Schreibweisen als zwei Identitäten zählt. WinDAV hängt über WinFsp ein und kennt diese Grenze nicht.

Die Kennung aus OCS behält einen Zweck: sie sagt, zu welchem Konto eine Anmeldung gehört, und erlaubt später, zwei Einträge desselben Kontos zusammenzulegen. Zum Einhängen wird sie nicht gebraucht. Damit ist die Begründung aus [49](#49-gefragt-wird-nach-der-kennung-nicht-geglaubt-was-die-anmeldung-sagt) überholt, die Entscheidung selbst bleibt.

Kosten der Umkehr: gering. Eine spätere Gleichschaltung setzt darauf auf und nimmt nichts zurück.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

Die Gegenstücke in NcDavTray sind [`Confirm-LoginNameSwitch`](https://github.com/ernolf/NcDavTray/blob/main/modules/Confirm-LoginNameSwitch.ps1) und [`Switch-AccountLoginName`](https://github.com/ernolf/NcDavTray/blob/main/modules/Switch-AccountLoginName.ps1).

## 55. Hrefs werden dekodiert und segmentweise verglichen

`DavPath.FromHref` vergleicht Basis und href nicht als Zeichenketten, sondern Segment für Segment und in dekodierter Form.

Der Anlass war ein Anmeldename mit einem `@` darin. Dieses Programm schreibt das Segment prozentkodiert, der Server schreibt es im Multistatus unkodiert zurück; der Vergleich der geschriebenen Formen hielt dieselbe Sammlung für zwei verschiedene. Anfrage und Antwort waren fehlerfrei, und jedes Auflisten endete trotzdem in `Protocol`.

Der segmentweise Vergleich behebt einen zweiten Fehler mit: ein `StartsWith` auf dem ganzen Pfad hält `/files/annabel` für etwas unterhalb von `/files/anna` und gibt `bel` als Namen zurück. Ein Segment endet, wo es endet.

Kosten der Umkehr: keine. Es ist die einzige Stelle, die Kodierung überhaupt anfasst.

Umgesetzt in [#15](https://github.com/ernolf/WinDAV/pull/15).

## 56. WinFsp wird als NuGet-Bindung eingebunden, der Treiber ist eine Mindestanforderung

Die verwaltete Bindung kommt als `PackageReference` auf `winfsp.net` und ist damit in `packages.lock.json` festgenagelt. Die Alternative, ein `Reference` mit `HintPath` in das Installationsverzeichnis des Treibers, ist verworfen: sie bindet das Bauen an einen installierten Treiber, zwingt die CI, dafür eine MSI zu installieren, und macht die Fassung der Bindung zu dem, was auf der Maschine zufällig liegt.

Der Treiber selbst kommt in beiden Fällen aus der MSI. Die Bindung lädt ihn über `LoadLibraryW` und, wenn das misslingt, über `InstallDir` aus der Registrierung. Gebaut wird ohne MSI, eingehängt wird nie ohne.

Welche Fassungen zusammengehen, prüft `Api.CheckVersion()`: die Hauptnummer muss übereinstimmen, und die Nebennummer der Bindung darf die des Treibers nicht überschreiten. Sonst wirft der statische Konstruktor, bevor irgendetwas eingehängt ist. Daraus folgt die Form der Systemanforderung — WinDAV verlangt WinFsp **ab** einer Fassung, nicht eine bestimmte —, und die Bindung wird so niedrig gewählt, wie es reicht.

Kosten der Umkehr: gering im Bauen, teuer in der Folge. Die Bindung anzuheben ist eine Zeile und ein `dotnet restore`; sie hebt zugleich die Mindestanforderung für jeden Anwender.

Umgesetzt in [#16](https://github.com/ernolf/WinDAV/pull/16).

## 57. Ein Mount ist ein Netzlaufwerk, kann aber als lokaler Datenträger auftreten

`FileSystemHost.Prefix` entscheidet, als was Windows einen Mount einordnet. Ist er gesetzt, steht das Laufwerk unter „Netzwerkadressen" und gilt als Netzlaufwerk; ist er leer, steht es unter „Geräte und Laufwerke" und gilt als lokale Platte. Beides wurde im Spike ([13](#13-winfsp-als-dateisystem-host)) gesehen, beides kostet eine Zeile.

Die Vorgabe ist das Netzlaufwerk, weil es die Wahrheit über die Sache ist: die Daten liegen auf einem Server, und Programme, die über Netz anders sperren oder puffern, sollen das tun können. Dazu kommt der UNC-Pfad `\server\share`, der ohne Laufwerksbuchstaben ansprechbar ist.

Der lokale Datenträger bleibt als Schalter erreichbar. Das ist kein Notbehelf, sondern ein Können: der Microsoft-WebClient kann es nicht, weil er ausschließlich Netzlaufwerke kennt. Wer eine Anwendung hat, die auf Netzpfaden zickt, stellt um und bekommt eine Platte.

Kosten der Umkehr: eine Eigenschaft am Host. Sie wird beim Einhängen gesetzt und danach nicht mehr angefasst.

Umgesetzt in [#16](https://github.com/ernolf/WinDAV/pull/16) und [#17](https://github.com/ernolf/WinDAV/pull/17).

## 58. Name und Symbol eines Mounts gehören dem Benutzer

Jeder Mount trägt einen Namen, vorbelegt mit `anmeldename@server` für die Wurzel eines Servers und sonst mit dem Namen des Ordners, jederzeit überschreibbar.

Das Symbol ist eine Wahl aus dreien, für jeden Mount einzeln: das Standardsymbol für Netzlaufwerke, das dadurch entsteht, dass nichts geschrieben wird; das Favicon des Servers, das die Instanz im Explorer erkennbar macht und die Vorbelegung ist, weil es ohne Zutun zustande kommt; oder ein Symbol nach Wahl, aus einer mitgelieferten Sammlung oder als eigene `.ico`. Eine eigene Datei wird dorthin kopiert, wo auch die Favicons liegen, damit der Wert in der Registrierung auf einen Pfad zeigt, der dem Mount gehört, und nicht auf einen Ordner, der morgen leer sein kann.

Geschrieben wird an zwei Stellen der Registrierung: der Name als `_LabelFromReg` unter `MountPoints2\##server#pfad`, das Symbol als `"<pfad>.ico, 0"` unter `Applications\Explorer.exe\Drives\<X>\DefaultIcon`. Der Explorer speichert beide Ansichten getrennt zwischen, deshalb werden sie zyklisch nachgezogen statt einmalig geschrieben. Das Verfahren stammt aus NcDavTray und wird von dort übernommen; neu ist allein, dass es beim Symbol etwas zu wählen gibt.

Offen bleibt die Sammlung: was darin ist und unter welcher Lizenz. Eine Sammlung, deren Herkunft sich nicht belegen lässt, kommt nicht ins Repository.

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

Windows verlangt für ein Laufwerk zwei Zahlen, und ein Konto ohne Kontingent hat nur eine davon. RFC 4331 hat für diesen Fall nichts vorgesehen: `quota-available-bytes` und `quota-used-bytes` sind eine Anzahl Bytes, und eine Anzahl ist nie negativ. Nextcloud antwortet trotzdem `-1`, `-2` oder `-3` — nicht ausgerechnet, unbekannt, kein Kontingent. Alle drei werden als Abwesenheit gelesen, so wie die Epoche bei `DAV:creationdate` ([63](#63-ein-datum-auf-der-epoche-gilt-als-nicht-gesagt)).

Frei ist, was der Server sagt, sonst `Headroom`; gesamt ist frei plus belegt, wobei ein fehlendes Belegt als null in die Summe eingeht. `Headroom` ist die alte Konstante `Capacity` in neuer Rolle: sie war das ganze Laufwerk, sie ist jetzt der Platz oberhalb des Belegten.

Die Gesamtgröße aus dem Belegten hochzurechnen hieße, eine Grenze anzugeben, die der Server nie genannt hat. Und ein Laufwerk, das seine eigene Größe mit einem Fehler beantwortet, sieht kaputt aus, deshalb fängt `GetVolumeInfo` einen Rechenfehler und zeigt die Headroom-Ansicht, statt ihn durchzureichen.

Kosten der Umkehr: gering. Die Regel steht in drei Zeilen in `GetVolumeInfo`; das Lesen der beiden Eigenschaften ist davon unberührt.

Umgesetzt in [#19](https://github.com/ernolf/WinDAV/pull/19).

## 65. Name und Symbol werden geschrieben, nachgezogen und wieder weggenommen

Entscheidung [58](#58-name-und-symbol-eines-mounts-gehören-dem-benutzer) legt fest, was der Explorer zeigen soll; hier steht, wie. Das Verfahren ist das aus NcDavTray, an drei Stellen enger gefasst.

Es liegt in `WinDav.Fs`, ohne eigenes Projekt: kein Dateisystem, aber Teil dessen, was ein Mount nach außen darstellt, und es stirbt mit ihm.

Weggenommen wird alles, was den Mount beschreibt. Der MountPoints2-Schlüssel steht für diesen einen Mount und kommt ganz weg, einschließlich des `_LabelFromDesktopINI`, das der Explorer selbst hineinschreibt. `Drives\<X>` hängt am Laufwerksbuchstaben, und der überlebt den Mount: dort geht nur der Unterschlüssel `DefaultIcon` weg, und der Buchstabe selbst nur dann mit, wenn danach nichts mehr in ihm steht.

Gesucht wird ein Schlüsselname, nicht drei. Bei NcDavTray hängt der Mount am Windows-Redirector, deshalb muss es zusätzlich die Form mit `DavWWWRoot` und eine Geschwisterform mit angehängtem `#` prüfen; bei WinFsp bildet der Explorer den Namen aus dem UNC-Prefix, den WinDAV selbst setzt.

`Ensure` liest, bevor es schreibt, und meldet der Shell nur dann etwas, wenn tatsächlich etwas geschrieben wurde — das Schreiben wäre billig, ein `SHChangeNotify` alle fünf Sekunden nicht. Eine Registrierung, die sich nicht schreiben lässt, lässt immer noch ein Laufwerk unter dem Namen, den Windows vergeben hat, also werden `UnauthorizedAccessException`, `SecurityException` und `IOException` gefangen und der nächste Tick versucht es erneut. Der Konstruktor nimmt einen Präfix unter `HKCU`, damit ein Testlauf unter einem eigenen Schlüssel schreibt und nicht in die Shell dessen, der ihn startet.

Das Kopieren des gewählten Symbols fehlt noch; `--icon` nimmt den Pfad, wie er dasteht, absolut gemacht. Es gehört in die Scheibe, die die Auswahl bringt.

Kosten der Umkehr: keine für den Mount. Fällt das Ganze weg, heißt das Laufwerk wieder, wie Windows es nennt.

Umgesetzt in [#20](https://github.com/ernolf/WinDAV/pull/20). Die Gegenstücke in NcDavTray sind [`Apply-WebDavBranding`](https://github.com/ernolf/NcDavTray/blob/main/modules/Apply-WebDavBranding.ps1) und [`Remove-DriveIconHKCU`](https://github.com/ernolf/NcDavTray/blob/main/modules/Remove-DriveIconHKCU.ps1).

## 66. Ein Vorrat, der sich wie ein Sync-Client anfühlt, ohne einer zu sein

[Zielsetzung](https://github.com/ernolf/WinDAV/wiki/Zielsetzung#5-was-windav-nicht-ist) sagt „kein Sync-Client", und das bleibt so. Daneben fehlte die Zusage, die ein eingebundenes Laufwerk erst brauchbar macht: dass Blättern nicht wartet und dass eine große Datei nicht zweimal über die Leitung geht. Beides ist Zwischenspeichern und kein Synchronisieren.

Die Grenze zwischen beidem ist, dass nichts einen Neustart überlebt. Dann gibt es nichts, was auseinanderlaufen kann, und nichts zu versöhnen — keinen Konfliktordner, keine zweite Wahrheit. Was auf der Platte liegt, ist Beiwerk des laufenden Mounts und wird mit ihm weggeräumt ([61](#61-ein-mount-lebt-so-lange-wie-der-befehl-der-ihn-hält)).

Der Metadatenvorrat hält, was in den Verzeichnissen steht, gefüllt von einem Durchlauf im Hintergrund mit `PROPFIND` und `Depth: 1` und aktuell gehalten von `notify_push`; ein ganzes Konto in einem Zug geht nicht, weil die meisten Server `Depth: infinity` ablehnen. Der Inhaltscache hält, was einmal gelesen wurde, solange der Mount lebt — der WebClient verwirft seine Kopie so früh, dass eine fortgesetzte Wiedergabe die ganze Datei erneut holt. Das Anheften ist dasselbe, nur vorgezogen: es holt jetzt statt beim ersten Zugriff und schützt davor, dass der Vorrat die Datei wieder hergibt.

Alles liegt unter `%LOCALAPPDATA%` und nicht bei der Konfiguration, denn ein wanderndes Profil trägt keinen Dateivorrat über das Netz.

Verworfen: die Cloud Files API, mit der der OneDrive-Client seine Platzhalter und seine Statusspalte bekommt. Sie setzt einen echten lokalen Ordner voraus, den ein Synchronisierungsmodul verwaltet, und kein eingebundenes Dateisystem.

Kosten der Umkehr: gering, solange die Grenze steht. Teuer wird erst der Schritt darüber hinaus: was einen Neustart überlebt, muss beim Start abgeglichen werden, und ab da ist es ein Sync-Client.

Noch nicht umgesetzt. Das Vorausholen der Verzeichnisse ist [#27](https://github.com/ernolf/WinDAV/issues/27), die Invalidierung [#42](https://github.com/ernolf/WinDAV/issues/42), der Inhaltscache samt Anheften [#47](https://github.com/ernolf/WinDAV/issues/47).

## 67. Eine Oberfläche, und zwar im selben Produkt

Bis hierher war die Oberfläche als NcDavTray 3 geplant, das daneben kommen sollte. Sie kommt stattdessen als Teil von WinDAV.

Der Grund ist, was ein Anwender installieren muss. Heute sind es WinFsp und WinDAV, schon eines mehr, als man gern erklärt; ein drittes Programm, das nur da ist, um das zweite zu bedienen, ist keines wert.

Es kostet nichts an Substanz. Die Erfahrung aus NcDavTray steckt längst im Projekt, und entschieden ist nur, wo die Bedienoberfläche wohnt, nicht was sie kann. Aus NcDavTray trägt weiterhin kein PowerShell-Code herüber, siehe [Zielsetzung](https://github.com/ernolf/WinDAV/wiki/Zielsetzung#5-was-windav-nicht-ist).

Abwählbar im Installer, für den, der die CLI unter eigene Skripte legt, auf einem Server oder in einer Sitzung ohne Desktop. Das ist der Punkt, an dem sich zeigt, ob die CLI wirklich der Vertrag ist, für den sie gedacht ist: was die Oberfläche kann, muss die CLI auch können, sonst ist die Abwahl eine Falle.

Ausdrücklich nicht entschieden: ob die Oberfläche den Kern unmittelbar benutzt oder über die Named Pipe aus [#45](https://github.com/ernolf/WinDAV/issues/45) mit einem laufenden Dienst spricht. Das hängt an der Frage „Dienst oder Benutzer-Agent" ([#44](https://github.com/ernolf/WinDAV/issues/44)) und wird zusammen mit ihr entschieden.

Kosten der Umkehr: gering und rein äußerlich. Beides sind eigene ausführbare Dateien über demselben Kern; ob sie aus einem Installer kommen oder aus zweien, ändert an ihnen keine Zeile.

Noch nicht umgesetzt, verzeichnet in [#48](https://github.com/ernolf/WinDAV/issues/48).

## 68. Zwei Geheimnisspeicher hinter einer Naht, DPAPI zuerst

`ISecretStore` bekommt zwei Implementierungen: einen Dateispeicher über DPAPI und später die Anmeldeinformationsverwaltung von Windows. Beide hinter derselben Naht, DPAPI zuerst.

Die Reihenfolge folgt aus der Prüfbarkeit. Der DPAPI-Speicher ist ein Verzeichnis mit einer Datei je Geheimnis und nimmt seinen Pfad im Konstruktor entgegen, läuft im Test also gegen ein Wegwerfverzeichnis. Die Anmeldeinformationsverwaltung kann das nicht: sie ist ein prozessübergreifend sichtbarer Dienst mit flachem Namensraum, und ein Test dagegen schreibt in genau den Speicher, in dem die echten Geheimnisse des angemeldeten Benutzers liegen. Die bisherige Begründung an `ISecretStore` — die Anmeldeinformationsverwaltung brauche ein Windows-Zielframework, das dieses Projekt nicht hat — war falsch und wird mitkorrigiert: `CredWriteW` und `CredReadW` sind gewöhnliche Aufrufe nach `advapi32.dll` und über P/Invoke aus `net10.0` erreichbar.

Das Geheimnis liegt getrennt von der Konfiguration unter `%LOCALAPPDATA%\windav\secrets\<ref>.bin`, während `config.json` unter `%APPDATA%\windav\` bleibt. DPAPI verschlüsselt gegen einen Hauptschlüssel, der nur mit einem servergespeicherten Profil mitwandert; ein Blob, der neben der Konfiguration mitwandert, wäre eine Datei, die nur aussieht, als wäre sie da. Wer wandernde Geheimnisse braucht, bekommt sie über die Anmeldeinformationsverwaltung mit `CRED_PERSIST_ENTERPRISE`, und dafür gibt es den zweiten Speicher.

Der Verweis ist die Kennung des Kontos, und der Speicher prüft ihn, damit `SecretRef` kein zweiter Namensraum mit eigenen Regeln wird. Weil aus dem Verweis ein Dateiname wird, nimmt der DPAPI-Speicher nur Buchstaben, Ziffern, Punkt, Bindestrich, Unterstrich und das At-Zeichen an und weist alles andere ab, statt es zu ersetzen: ein Verweis, der still umgeschrieben wird, findet sein Geheimnis nicht wieder.

Verworfen: ein eigenes Hauptpasswort mit selbstgebauter Ableitung. DPAPI ist der Dienst, der eines schon hat.

Kosten der Umkehr: gering. Was den Speicher wechselt, ist eine Zeile beim Bauen des Programms und ein Umzug der vorhandenen Geheimnisse, den ein Konto auch dadurch erledigen kann, dass es sich einmal neu anmeldet.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22).

## 69. Was eine Anmeldung ausgegeben hat, wird beim Entfernen zurückgegeben

`account remove` löscht das App-Passwort auch auf dem Server, nicht nur im örtlichen Speicher; der Aufruf ist `DELETE ocs/v2.php/core/apppassword`, angemeldet mit genau diesem Passwort. Ein über Login Flow v2 ausgegebenes App-Passwort ist von diesem Programm erzeugt, wird genau einmal ausgeliefert und lässt sich nirgends wieder sichtbar machen. Bleibt es stehen, sammelt der Benutzer unter „Geräte & Sitzungen" Einträge, die nichts mehr bedeuten und die er nur noch von Hand wegräumen kann.

Zurückgegeben wird nur, was hier ausgegeben wurde; dafür steht `IssuedHere` am Konto. Ein Passwort, das der Benutzer mit `--user` selbst eingetippt hat, gehört ihm — er kann es in einem zweiten Programm eingetragen haben —, und es ungefragt zu widerrufen nähme ihm etwas weg, das dieses Programm nicht hergestellt hat. Bei einem eingetippten steht deshalb eine Frage mit der Vorgabe Nein, und wo die Eingabe aus einer Datei oder einer Pipe kommt, zählt das Zeilenende als Nein.

Widerrufen wird vor dem Schreiben der Konfiguration, denn die Anfrage authentifiziert sich mit dem Geheimnis selbst, unter dem Anmeldenamen aus [54](#54-ein-konto-ist-ein-anmeldename-mit-seinem-passwort). Zuletzt wird das örtliche Geheimnis gelöscht.

Ein Server, der sich weigert, hält das Entfernen nicht auf. Ein Konto muss man auch dann loswerden, wenn der Server abgeschaltet, umgezogen oder unerreichbar ist, sonst ist ein Eintrag nur noch durch Editieren der Konfigurationsdatei zu entfernen. Das Entfernen läuft also durch, eine Zeile auf dem Fehlerkanal nennt den Server und die Stelle im Webinterface, und der Rückgabewert bleibt 0.

Benutzt ein anderes Konto desselben Servers dasselbe Passwort, wird nichts widerrufen und das andere Konto beim Namen genannt. Verglichen wird nur innerhalb eines Servers, denn ein Widerruf dort geht ein Konto woanders nichts an.

Kosten der Umkehr: gering. Es ist ein Aufruf an einer Stelle und ein Feld in der Konfiguration, dessen Fehlen `false` bedeutet.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22). Das Gegenstück in NcDavTray ist [`Revoke-NcAppPassword`](https://github.com/ernolf/NcDavTray/blob/main/modules/Revoke-NcAppPassword.ps1).

## 70. Ein Konto ist Server und Benutzer, und sein Geheimnis liegt unter einem eigenen Schlüssel

Zwei Dinge waren an der Buchführung falsch, und beide zeigen sich, sobald man dasselbe Konto zweimal anlegt.

Das Geheimnis bekommt einen eigenen Schlüssel. Bisher war `secretRef` gleich der Kennung des Kontos, also `benutzer@server`: damit war der Dateiname im Geheimnisspeicher ein vom Benutzer gewählter Text, er musste in den Zeichenvorrat aus [68](#68-zwei-geheimnisspeicher-hinter-einer-naht-dpapi-zuerst) passen, er änderte sich bei einer Umbenennung, und zwei Konten mit derselben abgeleiteten Kennung griffen auf dieselbe Datei. Ab jetzt ist `secretRef` ein `Guid.NewGuid().ToString("N")`. Bestehende Konten behalten ihre bisherige Referenz, weil sie nur nachgeschlagen und nie abgeleitet wird.

Die Kennung des Kontos bleibt ein Name. Sie ist das Argument von `account remove` und der Wert von `mount.account`, wird also getippt. Getrennt wird Kennung von Geheimnis, nicht Kennung von Konto.

Ein zweites Konto für denselben Server und denselben Benutzer wird abgelehnt, verglichen werden Rechnername und Anmeldename ohne Rücksicht auf Groß- und Kleinschreibung. Zwei Mounts desselben Kontos sind zwei Mounts und kein zweites Konto. Eine Lücke bleibt: wer dasselbe Konto einmal unter der E-Mail-Adresse und einmal unter der Kurzform anlegt und dabei beide Male ein eigenes `--id` angibt, kommt vorbei. Das zu schließen hieße, die kanonische Kennung aus OCS mitzuschreiben — ein Feld mehr im Schema für einen Fall, den nur erreicht, wer ihn absichtlich herstellt.

Abgelehnt wird erst, nachdem zurückgegeben wurde. Beim Login Flow steht der Benutzername erst fest, wenn das Passwort bereits ausgegeben ist, deshalb wird das eben erhaltene Passwort widerrufen und danach abgelehnt; eine Ablehnung davor hinterließe genau das, was [69](#69-was-eine-anmeldung-ausgegeben-hat-wird-beim-entfernen-zurückgegeben) abschafft.

Kosten der Umkehr: gering. Der Schlüssel ist eine Zeile beim Anlegen, die Ablehnung eine Prüfung an einer Stelle.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22). Die Gegenstücke in NcDavTray sind [`Get-AccountKey`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-AccountKey.ps1) und [`Get-MountIdentity`](https://github.com/ernolf/NcDavTray/blob/main/modules/Get-MountIdentity.ps1).

## 71. Vier Namen für ein Konto: uuid, id, userId, loginId

Ein Konto hatte bisher einen Namen für zwei Aufgaben und eine Kennung, die zugleich seine Identität sein sollte. Beides geht nicht auf, sobald ein Server zwei Anmeldevarianten für dieselbe Person zulässt.

- `uuid` — die Identität. Wird nie ausgedacht und ändert sich nie. Alles, was ein Umbenennen überstehen muss, zeigt hierauf.
- `id` — der Anzeigename, abgeleitet aus `loginId@host`, mit `--id` frei wählbar, eindeutig ohne Rücksicht auf Groß- und Kleinschreibung. Das, was auf der Befehlszeile getippt wird.
- `userId` — die kanonische Kennung des Benutzers, aus OCS. Sie steht im DAV-Pfad.
- `loginId` — die Schreibweise, unter der das App-Passwort angenommen wird. Sie steht in der Anmeldung.

Die Aufteilung folgt aus dem Server. `remote.php/dav/files/<userId>` trägt die kanonische Kennung, weil die Ordnerstruktur auf dem Server so heißt, während die Anmeldung genau die Schreibweise verlangt, unter der das Passwort ausgegeben wurde, und jede andere mit `App token login name does not match` zurückweist. [54](#54-ein-konto-ist-ein-anmeldename-mit-seinem-passwort) hatte diesen Widerspruch aufgelöst, indem es den Anmeldenamen für beides nahm; das war eine Notlösung und ist hiermit abgelöst, ebenso [49](#49-gefragt-wird-nach-der-kennung-nicht-geglaubt-was-die-anmeldung-sagt): das Konto wird nach der Anmeldeschreibweise benannt, denn genau dieser Unterschied soll sichtbar bleiben.

Mounts zeigen auf die `uuid` und überstehen damit ein Umbenennen. Auf der Befehlszeile wird der Name genannt und beim Anlegen aufgelöst, und die `uuid` wird ebenso gezeigt und entgegengenommen, denn eine Meldung über ein fehlendes Konto ist nur auflösbar, wenn sich das Konto nachschlagen lässt.

Erkannt wird ein Konto an Host und `userId`. Ist auch die `loginId` dieselbe, ist es ein echtes Duplikat und wird abgelehnt. Unterscheidet sie sich, ist es dieselbe Person durch eine andere Tür: WinDAV sagt das und fragt, ob das zweite Konto trotzdem angelegt werden soll, mit der Vorgabe Nein, denn beide Varianten sollen sichtbar bleiben statt wegdefiniert zu werden. Bei Nein wird das eben ausgegebene App-Passwort nach [69](#69-was-eine-anmeldung-ausgegeben-hat-wird-beim-entfernen-zurückgegeben) zurückgegeben.

`account unify`, das zwei Konten mit derselben `userId` auf demselben Host zusammenführt, kommt als eigene Scheibe; die Mounts des anderen ziehen um, was nur geht, weil sie auf die `uuid` zeigen. Keine Migration und kein Versionssprung: es gibt keine Veröffentlichung, also keine Konfiguration in der Welt, die die alte Form hat.

Kosten der Umkehr: mittel. Es sind zwei Felder mehr im Schema und ein Feld mit anderer Bedeutung; solange nichts veröffentlicht ist, kostet jede Änderung daran nur das Neuanlegen der Konten.

Umgesetzt in [#22](https://github.com/ernolf/WinDAV/pull/22). Das Feld heißt `uuid` und nicht `guid`, denn `Guid` als Name eines öffentlichen Members lässt CA1720 anschlagen, und der Bau lässt keine Warnung durch; der Wert ist ein `System.Guid` in seiner üblichen Schreibweise.

## 72. `mount` nimmt ein Konto

Die Konten liegen seit [71](#71-vier-namen-für-ein-konto-uuid-id-userid-loginid) in der Konfiguration, und kein Mount benutzt sie; der `AccountConnector` steht fertig und geprüft im Kern und hat keinen Aufrufer. `windav mount --account <id|uuid>` führt beides zusammen.

Das Konto entscheidet über den Speicher, der Mount über das Fenster. Aus dem Konto kommen Server, Provider, `userId`, `loginId` und die Anmeldeinformation; aus der Befehlszeile kommen `--path`, `--mount`, `--label`, `--icon`, `--prefix` und `--local`. `--account` schließt deshalb die Adresse, `--provider`, `--user` und `--anonymous` aus: eine solche Option neben einem Konto sagt entweder dasselbe noch einmal, dann sagt sie nichts, oder etwas anderes, dann gewinnt trotzdem das Konto.

Der getippte Weg bleibt. `windav mount <url> --user <name>` ist der Weg zu einem Server, den man einmal ansieht und nicht behält, und der einzige, der ohne Konfigurationsdatei auskommt. Er fragt jetzt ebenfalls nach der kanonischen Kennung: bisher setzte er `UserId` aus dem, was bei `--user` stand, und das ist nach 71 die Anmeldeschreibweise, aus der der Provider einen DAV-Pfad bauen würde, den es auf dem Server nicht gibt. Bei einem Nextcloud-Speicher wird deshalb auch hier OCS gefragt, mit demselben Aufruf, den `account add` benutzt, und die getippte Schreibweise geht als `loginId` in die Anmeldung.

Das Konto wird nach derselben Regel gefunden wie bei `account remove`: erst der Name, dann die `uuid` in jeder üblichen Schreibweise. Diese Regel zieht dafür in den Kern, an `ClientConfiguration`, denn zwei Kopien einer Auflösungsregel sind zwei Regeln, sobald eine davon angefasst wird. Der `AccountConnector` bekommt eine zweite Tür: Verbinden über Konto und Pfad ist jetzt das Verfahren, und der Weg über die Mount-Kennung schlägt beides nach und ruft es auf — seine untere Hälfte statt einer Abkürzung an ihm vorbei.

Der Name des Laufwerks entsteht erst, wenn der Speicher feststeht, und aus der kanonischen Kennung statt aus dem, was getippt wurde, sonst hieße das Laufwerk anders, als der Pfad lautet. [58](#58-name-und-symbol-eines-mounts-gehören-dem-benutzer) bleibt gültig, nur der Zeitpunkt ändert sich.

`mount` schreibt nichts. Ein Mount, der sich merkt, dass es ihn gibt, ist die nächste Scheibe, und dorthin gehört auch `account unify` aus 71.

Kosten der Umkehr: gering. Eine Option, ein zweiter Einstieg in eine vorhandene Klasse und eine Verschiebung des Zeitpunkts, an dem der Name abgeleitet wird.

Umgesetzt in [#23](https://github.com/ernolf/WinDAV/pull/23).

## 73. Ein Mount, der bleibt

Seit [72](#72-mount-nimmt-ein-konto) nimmt `mount` ein Konto entgegen und schreibt nichts, also wird der Zweig `mounts[]`, den der Validator prüft und den der `AccountConnector` lesen kann, von nichts geschrieben. Diese Scheibe schließt das: `mount add`, `mount list`, `mount remove` und `windav mount <mount>`.

Gelesen wird das erste Wort nach `mount`: `add`, `list` oder `remove` ist Verwaltung; was mit `http://` oder `https://` beginnt, ist eine Adresse wie bisher; alles andere ist der Name eines gespeicherten Mounts; steht gar nichts da, entscheidet `--account`. Die drei Wörter sind deshalb als Name eines Mounts abgelehnt, und ebenso ein Name, der wie eine Adresse aussieht, denn er wäre nie wieder aufzurufen.

Der Name steht vorne und nicht in einer Option: `mount add <mount> --account <account>`. Ein Konto und ein Mount sind zwei Namensräume, und zwei Dinge, die auf derselben Zeile beide `--id` heißen, sind nicht auseinanderzuhalten. Der Name des Mounts wird damit Pflicht statt abgeleitet, denn er ist das, womit der Mount hinterher aufgerufen wird, und es ist eine Ableitungsregel weniger, die man kennen muss. In der Datei heißen beide Felder weiterhin `id`, jedes in seinem eigenen Block, wo es eindeutig ist.

Ein gespeicherter Mount hält, was ein getippter kann: dazu kommen `label`, `iconPath`, `networkPrefix` und `local`, sonst sähe ein Mount aus der Datei anders aus als derselbe Mount von Hand. Dafür nimmt er keine Optionen; `windav mount <mount>` liest alles aus seiner Zeile, und geändert wird mit `remove` und `add`. Der Mountpunkt wird freiwillig und bedeutet dann „der nächste freie Buchstabe", was die Einstellungen des Dateisystems und WinFsp beide können; beides zugleich bleibt ein Fehler.

`mount add` fragt keinen Server: kein Netz und keine Eingabeaufforderung, denn das Konto ist bereits angelegt und alles Übrige ist Text, ein Mount lässt sich also auch dann aufschreiben, wenn der Server gerade nicht erreichbar ist. Geprüft wird, was sich ohne Netz prüfen lässt — dass es das Konto gibt, dass der Name frei ist, dass die Icon-Datei da ist, dass `--local` und `--prefix` nicht nebeneinanderstehen. `mount list` zeigt `ICON` als `none`, `set` oder `missing`, wie `CREDENTIAL` bei `account list`, sodass ein inzwischen verschobenes Icon dort zu sehen ist, statt sich erst als leeres Symbol am Laufwerk zu zeigen.

`readOnly` bekommt keinen Schalter. Auf dieser Stufe ist ohnehin jeder Mount nur lesend, und ein Schalter, der nichts bewirkt, wäre schlechter als ein Feld, das niemand setzt; es bleibt unangetastet, bis Stufe 3 eine Zusage daraus macht.

Kosten der Umkehr: gering. Vier Felder in einem Zweig, den bis zu dieser Scheibe nichts geschrieben hat, drei Unterverben und eine Regel darüber, wie das erste Wort nach `mount` gelesen wird.

Umgesetzt in [#24](https://github.com/ernolf/WinDAV/pull/24). Keine Schemaänderung: `version` bleibt 1, vier Felder kommen hinzu, keines ändert seine Bedeutung.

## 74. Protokollierung: fünf Stufen, vier Bereiche, und die lauten schalten sich selbst ab

WinDAV protokolliert auf fünf Stufen — `error`, `warn`, `info`, `debug`, `trace` — in vier Bereichen: `fs` für das, was WinFsp verlangt, `http` für die Leitung, `provider` für die Schicht dazwischen, `cli` für alles, was geschieht, bevor es einen Mount gibt. Die drei unteren Stufen laufen immer mit, denn ein Mount läuft unbeaufsichtigt, und niemand sieht zu, wenn der Fehler eintritt.

`debug` und `trace` werden je Bereich angefordert und enden von selbst: nach 60 Sekunden, wenn keine andere Dauer angegeben ist, und nie später als nach einer Stunde oder 16 MB. An der Größengrenze bricht die Aufzeichnung ab, statt die ersten Sätze zu überschreiben, denn die erklären den Rest.

Kennwörter und der `Authorization`-Header werden redigiert, Pfade und Dateinamen nicht — nach ihnen wird gesucht. Die Naht ist `ILogger`, die Senke ist eigener Code, ohne Hosting-Stack und ohne Container.

Kosten der Umkehr: mittel. Die Naht ist billig herauszunehmen, das Dateiformat nicht, sobald ein Werkzeug es liest.

Umgesetzt in [#50](https://github.com/ernolf/WinDAV/pull/50), [#51](https://github.com/ernolf/WinDAV/pull/51) und [#52](https://github.com/ernolf/WinDAV/pull/52). `--log <stufe>` setzt die Untergrenze, `off` eingeschlossen; `WINDAV_LOG`, `WINDAV_DEBUG`, `WINDAV_TRACE` und `WINDAV_FOR` tun dasselbe für einen Dienst, der keine Kommandozeile hat. Einen bereits laufenden Mount umzuschalten wartet auf die Pipe aus [#45](https://github.com/ernolf/WinDAV/issues/45).

## 75. Der Lesepfad: vorauslesen, Attribute Sekunden halten, die Breite messen

Eine WebDAV-Anfrage kostet einen festen Umlauf und eine feste Menge Server-CPU, ganz gleich, was sie trägt. Weniger zu verlangen spart deshalb nichts, seltener zu fragen schon. Daraus folgt der Lesepfad.

Der Client liest voraus, in Stücken von acht Mebibyte, in einem Fenster, das zum offenen Handle gehört. Nur ein Lesen, das das Fenster fortsetzt, verlängert es, ein Sprung holt nichts von dem nach, was er übersprungen hat, und eine gemeinsame Obergrenze über alle Fenster verhindert, dass zwanzig offene Dateien zu zwanzig Fenstern im Speicher werden.

Attribute werden wenige Sekunden gehalten, an der Naht zum Provider. `GetSecurityByName` und `Open` fragen im Abstand von Millisekunden nach demselben Pfad, und eine Auflistung mit `Depth: 1` beantwortet das zugleich für jede Datei im Verzeichnis. Sekunden und nicht Minuten, denn andere Clients schreiben auf denselben Server.

Wie viele Anfragen gleichzeitig unterwegs sein dürfen, wird gemessen und nicht geraten, denn nichts in WebDAV sagt, wie viele Kerne hinter einer Antwort stehen. `windav calibrate` geht eine, zwei, vier und acht gleichzeitige Anfragen durch und behält die letzte Breite, die deutlich besser war; bis gemessen ist, ist die Breite zwei. Ein `423` oder `503` senkt sie sofort, und sie wird nur langsam wieder angehoben, denn wer auf eine Abweisung mit mehr Druck antwortet, handelt sich auf einem gemeinsam genutzten Server eine Regel gegen das Programm ein.

Alle drei sind einstellbar und alle drei abschaltbar, damit sich eine Meldung über ein veraltetes Verzeichnis auf die Schicht eingrenzen lässt, die es verursacht hat. Nichts wird auf der Platte zwischengespeichert, und der Schreibpfad bleibt unberührt.

Kosten der Umkehr: gering, und jeder Teil lässt sich zur Laufzeit abschalten. Teuer ist allein der Messbericht, sobald Zahlen von fremden Servern gegen seine Form geschrieben sind.

Umgesetzt in [#60](https://github.com/ernolf/WinDAV/pull/60), das Vorauslesen, und [#65](https://github.com/ernolf/WinDAV/pull/65), die Attribute. Die Messung wird in [#43](https://github.com/ernolf/WinDAV/issues/43) geführt. Dass die Auflistung selbst gehalten wird, ist [76](#76-auflistungen-werden-gehalten-und-ein-collection-etag-sagt-ob-sie-noch-gelten).

## 76. Auflistungen werden gehalten, und ein Collection-ETag sagt, ob sie noch gelten

WinFsps eigener Verzeichnisspeicher hängt am Dateiknoten und stirbt mit dem letzten Handle statt mit der Uhr ([#64](https://github.com/ernolf/WinDAV/issues/64)), also wurde ein Verzeichnis jedes Mal neu geholt, wenn jemand hinsah. Auflistungen werden deshalb dort gehalten, wo die Attribute gehalten werden: an der Naht zum Provider, im Speicher, solange der Prozess lebt.

Ob eine gehaltene Auflistung noch gilt, beantwortet ein Collection-ETag, mit einer Frage je Ebene. Nextcloud schreibt in jeden Vorfahren des Geänderten ein frisches ETag, also sagt ein `Depth: 1` auf ein geöffnetes Verzeichnis für jedes Unterverzeichnis, ob sich darunter etwas geändert hat. Diese Frage reist auf einer Anfrage mit, die der Mount ohnehin stellt. Ein Server, der Collections gar kein ETag gibt, vergleicht ersatzweise die Auflistung, die die Antwort ohnehin enthält; das kostet keine zusätzliche Anfrage und ist nie falsch.

F5 lässt sich nicht wörtlich erfüllen. Eine Aktualisierung erreicht die Naht als gewöhnliches Lesen eines Verzeichnisses, und WinFsp kennzeichnet sie nicht als solche. Was eine Aktualisierung bekommt, ist eine als aktuell belegte Antwort, höchstens so alt wie das Intervall — und das Intervall lässt sich auf null setzen, dann holt jeder Blick.

Nach einer Auflistung werden die Unterverzeichnisse im Hintergrund geholt, eine Ebene tief, hinter allem, worauf ein Mensch wartet. `Depth: infinity` wird nicht benutzt, denn Nextcloud verbietet es und die meisten Server auch; Nextclouds `folder-tree` ebenso wenig, denn jeder Provider muss laufen.

Kosten der Umkehr: gering. Es ist eine Schicht unter der Naht, die der Attributspeicher schon besetzt, und zur Laufzeit abschaltbar. Teuer wäre, das Vorauslesen von außen sichtbar zu machen: eine Protokollzeile oder ein Optionsname macht aus einer Umsetzungsentscheidung eine Zusage.

**Nachtrag vom 05.09.2026: der Satz gilt Zusagen, nicht `Debug`.** Seine Optionshälfte ist mit demselben PR gefallen, der die Entscheidung baute — `--list-ahead`, `--list-ahead-requests` und `--listings` benennen das Vorauslesen offen. Zur Zusage wird etwas dadurch, dass es an ist für Leute, die nie danach gefragt haben, und dass sich etwas darauf stützen kann: ein Optionsname, eine Zeile ab `Information`, ein Format, das ein Werkzeug liest. Eine `Debug`-Zeile in einem Bereich ist nichts davon. Sie ist aus, bis jemand danach fragt, ihr Wortlaut wird von nichts gelesen, und eingeschaltet wird sie von dem, der sucht, nicht von einem Mount, der läuft. Der Bereich `provider` darf das Vorauslesen deshalb protokollieren: zu welcher Runde eine Anfrage gehört, wo die Runde endete und was sie nicht gekostet hat. Ohne das ist keine Aussage über das Vorauslesen zu belegen, auch der Beleg für [82](#82-was-zuletzt-geändert-wurde-wird-zuerst-vorausgelesen) nicht, seit ein Durchlauf gar keine Runde mehr beginnt. Verzeichnet in [#96](https://github.com/ernolf/WinDAV/issues/96).

Umgesetzt in [#73](https://github.com/ernolf/WinDAV/pull/73): die gehaltenen Auflistungen, die ETag-Runde, das Vorauslesen einer Ebene und `--list-ahead`, `--list-ahead-requests` und `--listings`, jedes mit `off`. Die Abfrage umzudrehen und `notify_push` zu benutzen, ist [#42](https://github.com/ernolf/WinDAV/issues/42). Was eine gehaltene Auflistung über die Namen sagt, die nicht in ihr stehen, ist [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht).

## 77. Eine gehaltene Auflistung beantwortet auch, was nicht in ihr steht

Ein `PROPFIND` auf einen Namen, den es nicht gibt, macht einen großen Teil dessen aus, was ein Mount gefragt wird. Statusdienste suchen in jedem Ordner, den ein Fenster zeigt, nach `.git` und `HEAD`, Abspieler suchen nach ihren eigenen Dateien. Nichts davon kommt aus diesem Programm, und keiner der beiden lässt sich davon abbringen.

Eine Auflistung sagt, was in einem Verzeichnis ist, und ebenso deutlich, was nicht darin ist. Steht `.git` nicht unter ihren Einträgen, gibt es dort kein `.git`. Das ist dieselbe Auflistung, andersherum gelesen, und keine Schlussfolgerung darüber; sie braucht deshalb nichts Eigenes: keine zweite Haltefrist, keine zweite Einstellung, keinen Speicher fehlender Namen.

Der Abwesenheit wird genau so weit getraut wie der Anwesenheit. Entweder wurde die Auflistung geholt und die Abwesenheit unmittelbar gesehen, oder das ETag des Vorfahren hatte sich nicht bewegt — und ein neues `.git` hätte es bewegt. Begründungsbedürftig wäre, den beiden Hälften derselben Auflistung unterschiedlich zu trauen.

Verglichen wird ordinal. Der Server unterscheidet Groß- und Kleinschreibung, eine Auflistung mit `foo.txt` belegt also, dass `FOO.TXT` nicht da ist, und `404` ist die richtige Antwort. Ob der Mount einen solchen Namen aus dem Eintrag beantworten sollte, den er hält, ist eine Frage des Nachschlagens und bleibt [#72](https://github.com/ernolf/WinDAV/issues/72).

Eine negative Antwort kostet nie eine Anfrage: sie kommt aus einer Auflistung, die gilt, und aus keiner anderen Quelle.

Kosten der Umkehr: vernachlässigbar. Ein Zweig in einer Methode, keine Schnittstelle geändert, abgeschaltet von derselben Einstellung, die auch das Halten abschaltet, aus dem er liest.

Umgesetzt in [#75](https://github.com/ernolf/WinDAV/pull/75): der Zweig in `DirectoryCache.GetAsync`, der einen Namen beantwortet, den eine gehaltene Auflistung nicht führt; der Weg hinauf zur nächsten Auflistung, die noch gilt; und der Mount, der beim Start seine Wurzel auflistet, sodass sie ab der ersten Sekunde gehalten ist. Zum Server geht weiterhin ein Name in einem Verzeichnis, das nichts aufgelistet hat, und das ist [78](#78-eine-abgelaufene-auflistung-wird-neu-geholt-wenn-nach-einem-namen-darin-gefragt-wird) und [80](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nicht-auf-der-leitung).

## 78. Eine abgelaufene Auflistung wird neu geholt, wenn nach einem Namen darin gefragt wird

Die Fehlschläge kommen in Schüben, und ein Schub ist kürzer als die Haltefrist einer Auflistung: Dutzende Fragen in wenigen Sekunden fallen auf eine Handvoll Verzeichnisse. Diese Verzeichnisse neu zu holen kostet ein paar Anfragen statt Dutzender, denn eine Anfrage ist ein Umlauf, und die Einträge, die sie zurückbringt, kosten Bruchteile einer Millisekunde.

Ein Verzeichnis, das schon einmal aufgelistet war und dessen Auflistung abgelaufen ist, wird deshalb neu aufgelistet, sobald nach einem Namen darin gefragt wird. Ein Verzeichnis, das noch nie aufgelistet war, nicht — dieser Aufwand bleibt hier abgelehnt, und aufgenommen wird er erst in [80](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nicht-auf-der-leitung).

Das kippt einen Satz aus [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht), nämlich den, dass es mehr kostet als es spart, aus einem Fehlschlag auf einen einzelnen Namen eine Auflistung zu machen. Das war überlegt und nicht gezählt. Alles andere in 77 bleibt stehen.

Eine längere Haltefrist würde dieselben Fehlschläge beseitigen und ist das falsche Mittel. Eine Haltefrist gilt für die Anwesenheit genauso wie für die Abwesenheit; sie zu verlängern heißt, dass ein wieder geöffnetes Fenster ältere Einträge zeigt und eine Datei, die ein anderer Client geschrieben hat, länger unsichtbar bleibt. Hier wird stattdessen erneuert, was abgelaufen ist, und nur dort, wo gefragt wird.

Kosten der Umkehr: vernachlässigbar. Ein Zweig in der Methode, die 77 gebaut hat.

Umgesetzt in [#77](https://github.com/ernolf/WinDAV/pull/77): der Weg in `DirectoryCache` hält nun an der nächsten Auflistung, die gehalten wird, statt an der nächsten, die noch gilt, und wo diese Auflistung abgelaufen ist, wird sie über `ListAsync` neu geholt, bevor sie darauf gelesen wird, was sie nicht führt. Die Methode, die den Weg geht, ist `MissingAsync`, und `Holds` nimmt Einträge statt eines gehaltenen Satzes, sodass eine gerade geholte Auflistung dieselbe Frage beantwortet.

## 79. Eine Anfrage, die schon unterwegs ist, wird abgewartet statt erneut gestellt

Wenn zwei Aufrufer kurz nacheinander dieselbe Frage stellen, bezahlt der zweite eine zweite Anfrage — eine, die hinausgehen kann, während die erste Antwort schon auf der Leitung ist, und die danach ihren eigenen vollen Umlauf läuft.

Ein laufender Abruf wird deshalb abgewartet statt wiederholt. Das gilt an vier Stellen: der Auflistung eines Verzeichnisses, den Attributen eines einzelnen Eintrags, dem freien Platz des Volumes und der Runde, die vorausliest — die sonst eine Auflistung doppelt holt, auf die jemand wartet. Der Vermerk gehört deshalb an den Eingang des Abrufs selbst und nicht an den Eingang des Speichers, den er füllt.

Nur, was in diesem Augenblick unterwegs ist. Ein Vermerk lebt genau so lange wie der Abruf, für den er steht, und fällt weg, wenn dieser endet, ob er antwortet oder wirft. Nichts wird länger geglaubt als heute, und nichts wird zusätzlich aufbewahrt.

Ein Fehlschlag erreicht jetzt alle, die sich angeschlossen haben. Das ist das eine Verhalten, das sich ändert: bisher hatte der zweite Aufrufer eine eigene Anfrage und wäre womöglich durchgekommen, wo die erste es nicht war. Der Abruf gehört keinem einzelnen Aufrufer, also darf ihn auch der Abbruch keines einzelnen erreichen, und ein hängender Abruf hält alle fest, die auf ihn warten.

Der Schlüssel trägt die ganze Frage. Eine Auflistung und ein einzelner Eintrag auf demselben Pfad sind verschiedene Fragen; deshalb sitzt der Vermerk in jeder Schicht und nicht über ihnen.

Kosten der Umkehr: vernachlässigbar. Ein Wörterbuch je Schicht und ein Zweig am Eingang jedes Abrufs; keine Schnittstelle ändert sich.

Umgesetzt in [#79](https://github.com/ernolf/WinDAV/pull/79): `InFlight`, ein Vermerk je Art von Frage in jeder Schicht, angeschlossen am Eingang jedes Abrufs. Die nächste Ebene wird außerhalb des Anschlusses eingereiht, mit der Tiefe dessen, der gefragt hat, sodass ein Aufrufer, der sich an einen flacheren Abruf anschließt, das Vorauslesen behält, wegen dem er gekommen ist.

## 80. Eine Frage nach einem einzelnen Namen wird im Mount beantwortet, nicht auf der Leitung

Ein Verzeichnis ist die Einheit, in der der Server gefragt wird. Ein `PROPFIND` mit `Depth: 1` kostet das, was ein `Depth: 0` kostet, bevor es überhaupt etwas je Eintrag kostet, und es beantwortet jeden Namen in jenem Verzeichnis statt einen. Die Frage nach einem einzelnen Namen ist deshalb nie die billigere Anfrage, sie ist dieselbe Anfrage, die weniger einbringt.

Wo nichts Gehaltenes einen Namen entscheidet, wird also das Verzeichnis um ihn herum aufgelistet, und die Antwort kommt aus jener Auflistung. Dahinter steht die Regel, dass nichts am Speicher vorbei den Server erreicht: die Schichten halten eine Kopie der Metadaten dessen, was aufgelistet wurde, jede Frage nach einem Namen geht an diese Kopie, und nur die Kopie spricht mit dem Server, in Auflistungen. Eine Schicht, die eine eigene Frage hinausschickt, ist ein Loch in dieser Kopie, und es wird als Verkehr sichtbar, denn die Aufrufer, die nach einzelnen Namen fragen, fragen unablässig und in Schüben.

Damit wird die Regel aufgegeben, die [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht) sich selbst gegeben hat: dass keine Anfrage gemacht wird, die nicht ohnehin gemacht worden wäre. Das geschieht mit Absicht, denn der erste Name in einem Verzeichnis, das niemand aufgelistet hat, kostet so oder so eine Anfrage, und diese Anfrage beantwortet jeden weiteren Namen in demselben Verzeichnis, solange die Auflistung gilt.

Nur die Schicht, die Auflistungen hält, kann das einhalten. Der Speicher einzelner Einträge darunter merkt sich nichts über einen Namen, über den ihm nie etwas gesagt wurde, er kaufte also eine Auflistung je Name, und das ist schlechter als fragen. Wo Auflistungen gar nicht gehalten werden, geht eine Frage nach einem einzelnen Namen wie bisher zum Server. Was unterwegs ist, zählt als gehalten, denn sonst liefe eine Frage, die zwischen dem Eintreffen einer Auflistung und ihrem Auswerten ankommt, an dem Abruf vorbei, der sie gleich beantworten wird.

Kosten der Umkehr: gering. Ein Zweig in der Schicht, die Auflistungen hält, dazu der Blick auf das, was unterwegs ist. Wer das Halten abschaltet, schaltet dies mit ab.

Umgesetzt in [#82](https://github.com/ernolf/WinDAV/pull/82): der Zweig in `DirectoryCache.GetAsync`, der das Verzeichnis um einen Namen herum auflistet; `NotFound`, wo jene Auflistung den Namen nicht führt; `MissingAsync`, das eine Auflistung, die unterwegs ist, als gehalten zählt und sich über `InFlight.Joined` anschließt; und `Holds`, aus dem `Find` wurde, damit das, was eine Auflistung führt, die Antwort ist statt eines Ja. Die Wurzel bleibt, wie sie war, der eine Name, der kein Verzeichnis um sich herum hat. Verengt durch [81](#81-ein-name-der-überall-fehlt-kauft-keine-auflistung).

## 81. Ein Name, der überall fehlt, kauft keine Auflistung

[80](#80-eine-frage-nach-einem-einzelnen-namen-wird-im-mount-beantwortet-nicht-auf-der-leitung) kauft für den ersten Namen, nach dem in einem nicht aufgelisteten Verzeichnis gefragt wird, dessen Auflistung. Manche Namen sind überhaupt nie da: ein Statusdienst fragt in Verzeichnis um Verzeichnis nach `.git`, ein Abspieler nach seinen eigenen Dateien, die Shell nach `Desktop.ini`. Das ist der eine Fall, in dem 80 zahlt und nichts dafür bekommt.

Wo eine Frage hinfällt, unterscheidet eine Sonde nicht von einem Öffnen. Eine fünf Ebenen tiefe Datei, über ihren vollen Pfad geöffnet, kommt genauso weit unterhalb der nächsten gehaltenen Auflistung an wie eine Sonde. Der Name unterscheidet sie: nach einer Sonde wird in vielen Verzeichnissen gefragt und sie ist in keinem, während ein Name, den jemand öffnet, einmal gefragt wird und da ist.

Ein Name, der in so vielen Verzeichnissen gefehlt hat, wie `--probes` angibt, gilt deshalb als verbrannt, und eine Frage nach ihm in einem nicht aufgelisteten Verzeichnis wird als abwesend beantwortet und kauft keine Auflistung. Ein gehaltenes Verzeichnis antwortet weiterhin aus seiner Auflistung, verbrannten Namen eingeschlossen, und jeder andere Name kauft die Auflistung um sich herum, das ist 80 unverändert. Die Vorgabe ist ein Verzeichnis; alles darüber ist geraten, solange ein Mount nicht melden kann, welche Namen er verbrannt hat und was jeder gekostet hat, und das ist [#85](https://github.com/ernolf/WinDAV/issues/85).

Die Zählung liegt im Speicher, solange der Mount lebt, und ein Name wird wieder herausgenommen, wo etwas an diesem Pfad auftaucht. Nichts geht auf die Platte, ein Neustart löscht sie, und das Neulernen ist umsonst, denn sondierende Programme sondieren unablässig. Gezählt werden die Verzeichnisse, in denen ein Name gefehlt hat; es wird keine Antwort über einen Pfad aufbewahrt, [77](#77-eine-gehaltene-auflistung-beantwortet-auch-was-nicht-in-ihr-steht) gilt also weiter.

Das Risiko: einem Programm, das einen verbrannten Namen in einem nicht aufgelisteten Verzeichnis sucht, wird gesagt, er sei nicht da. Ein gehaltenes Verzeichnis ist nie betroffen, und `--probes off` nimmt die Regel heraus.

Kosten der Umkehr: gering. Eine Zählung von Namen in der Schicht, die Auflistungen hält, und ein Zweig vor der Auflistung, die 80 kauft.

Umgesetzt in [#87](https://github.com/ernolf/WinDAV/pull/87): `_nowhere`, das je Name die Verzeichnisse zählt, in denen er gefehlt hat, und `_burned`, das die Namen hält, die die Schwelle erreicht haben, beide im Speicher, solange der Mount lebt; der Zweig in `DirectoryCache.GetAsync`, der einen verbrannten Namen als abwesend beantwortet, bevor er eine Auflistung kauft, und der `AroundAsync` auflöste; und `--probes <verzeichnisse>` mit `WINDAV_PROBES`. Aus beidem wird ein Name wieder herausgenommen, wo etwas an diesem Pfad auftaucht, und das ist [#110](https://github.com/ernolf/WinDAV/issues/110): der Brand wurde nur je hinzugefügt, ein in zwanzig anderen Verzeichnissen verbrannter Name entschied also über das eine, in dem die Datei liegt — und mit dem Schreiben ist das eine Datei, die der Mount selbst dorthin gelegt hat.

## 82. Was zuletzt geändert wurde, wird zuerst vorausgelesen

Das Vorauslesen macht eine Runde Anfragen und lässt fallen, wozu es nicht kommt. Die Reihenfolge, in der die Unterverzeichnisse eingereiht werden, entscheidet deshalb, welche überhaupt geholt werden — und das war die Reihenfolge, in der der Server liefert, also die der Namen. Ein Name sagt nichts darüber, wer als Nächstes öffnet.

Die Zeit der letzten Änderung ist schon da. Jeder `PROPFIND` dieses Mounts fragt `getlastmodified` mit ab, und sie steht auf jedem Eintrag, bevor irgendetwas eingereiht wird. Danach zu sortieren kostet keine Anfrage und keine Runde.

Verglichen werden nur Geschwister. Nextcloud reicht die `mtime` einer Änderung in jeden Vorfahren hoch, für ein Verzeichnis heißt die Zahl also „wann zuletzt irgendwo darunter etwas geschehen ist". Über einen ganzen Baum ist das wertlos, denn die Wurzel ist immer die frischeste; unter den Kindern eines Verzeichnisses ist es genau die richtige Auskunft. Ein Server ohne diese Weitergabe meldet, wann zuletzt ein Eintrag im Verzeichnis angelegt oder gelöscht wurde, das ist ein schwächeres Signal und kein falsches. Wo gar keine Zeit kommt, bleibt die Reihenfolge des Servers stehen, und das Kind wird ans Ende sortiert, nie aus der Runde heraus.

Das ETag ist kein zweiter Schlüssel. Es liegt genauso bereit, sagt aber nur, dass etwas anders ist, nie wann; zwei ETags lassen sich vergleichen und nicht ordnen.

Das ändert die Reihenfolge und nicht die Menge. Wie viele Auflistungen eine Runde kauft, ist [83](#83-calibrate-setzt-die-breite-des-vorauslesens-es-schaltet-es-nicht-ab).

Kosten der Umkehr: gering. Eine Sortierung vor dem Einreihen in `DirectoryCache.Queue`, sonst nichts.

Umgesetzt in [#90](https://github.com/ernolf/WinDAV/pull/90): `DirectoryCache.Queue` sammelt die Kinder, die es holen will, und reiht sie nach `LastModified` ein, das jüngste zuerst. Die Sortierung ist stabil, gleich alte Kinder behalten also die Reihenfolge des Servers, und ein unveränderter Baum verhält sich wie bisher; ein Kind ohne Zeit kommt ans Ende der Runde und nicht aus ihr heraus. Keine neue Option, keine zusätzliche Anfrage.

## 83. `calibrate` setzt die Breite des Vorauslesens, es schaltet es nicht ab

`--list-ahead-requests` ist eine feste Vorgabe und bleibt eine. Ein Mount, der sich anders verhält, je nachdem ob vorher jemand gemessen hat, ist unberechenbar für alle, die nie messen, und das sind die meisten. Die Vorgabe darf deshalb auf einem Server, über den nichts bekannt ist, niemandem wehtun, und 32 tut das nicht: ein Verzeichnis mit 32 Unterverzeichnissen kostet vorausgelesen 32 Auflistungen, verteilt über die Zeit, in der ohnehin gelesen wird — dieselbe Größenordnung, die ein Dateimanager von sich aus erzeugt, nur früher.

Gezählt werden Anfragen und nie Einträge, denn die Einträge sind nicht der Aufwand: eine Anfrage ist ein Umlauf, ein Eintrag ein Bruchteil einer Millisekunde in der Antwort. Und es gilt je Runde — wozu eine Runde nicht kommt, wird fallen gelassen und nicht nachgeholt, denn bis dahin ist der Mensch längst weiter.

`calibrate` verschiebt die Zahl, es entscheidet sie nicht. [#43](https://github.com/ernolf/WinDAV/issues/43) misst am Server, ab wo mehr Gleichzeitigkeit nichts mehr bringt, und schreibt das Ergebnis mit seinem Datum zum Server statt zum Mount. Wo dieser Punkt niedrig liegt, wird die Runde schmaler, denn dort ist ein Vorauslesen, das am Tor dieselben Plätze beansprucht, teurer für den, der wartet; wo er hoch liegt, wird sie breiter. Eine von Hand gesetzte Zahl schlägt die gemessene, wie überall sonst.

Nichts schaltet sich selbst ab. `--list-ahead off` steht jedem offen, aber eine Messung, die das Vorauslesen von sich aus abschaltete, nähme dem Mount seine einzige Beschleunigung genau dort, wo eine Auflistung am längsten dauert. Der schmalste gemessene Wert ist eine Anfrage je Runde, und das ist immer noch das Verzeichnis mit der besten Aussicht, als Nächstes geöffnet zu werden, nach [82](#82-was-zuletzt-geändert-wurde-wird-zuerst-vorausgelesen).

Eine gemessene Zahl veraltet, wenn sich ein Server ändert; sie trägt deshalb das Datum, an dem sie gefunden wurde, und lässt sich neu finden.

Kosten der Umkehr: gering. Ein Wert mehr, den `calibrate` schreibt, und ein Schalter, den es dabei in Ruhe lässt.

Nicht umgesetzt. Festgehalten in [#89](https://github.com/ernolf/WinDAV/issues/89).

## 84. Der Mount meldet, wer ihn durchlaufen hat und was die Shell registriert hat

Der größte Teil des Verkehrs, den ein Mount trägt, kann von zwei Programmen kommen, und der Mount nannte keines davon. Wenn ein Mount langsam ist, lautet die erste Frage, wer ihn durchläuft, und das Protokoll konnte sie nicht beantworten.

Der Mount schreibt deshalb einen Bericht, wenn er heruntergeht. Er geht auf der Stufe Information ins Protokoll, die vorgabegemäß an ist und die `--log off` verstummen lässt wie alles andere, denn ein Bericht, der erst eingeschaltet werden muss, fehlt an dem Tag, an dem er gebraucht wird. Geschrieben wird er beim Herunterfahren und nicht auf einen eigenen Befehl hin: zwei seiner drei Teile gibt es nur im laufenden Prozess, und der Kanal zu einem laufenden Mount ist [#45](https://github.com/ernolf/WinDAV/issues/45) und nicht gebaut.

Wer was geöffnet hat, wird am `Open` genommen. WinFsp reicht den urhebenden Prozess durch, und seine Dokumentation sagt, dass das nur während Create-, Open- und Rename-Anfragen auf ein vorhandenes Ziel gilt. Ein Verzeichnis, das jemand öffnet, ist ein solcher Fall, ein Durchlauf lässt sich also ausdrücklich benennen, mit Prozessname und ID. Eine Sonde auf einen Namen, den es nicht gibt, ist ein `GetSecurityByName` und trägt nie eine.

Wonach gefragt und was nie gefunden wurde, kommt aus der Buchführung, die [81](#81-ein-name-der-überall-fehlt-kauft-keine-auflistung) ohnehin führt; eine Liste von Sondennamen ist deshalb nicht eingebaut. Eine eingebaute Liste ist veraltet, sobald ein Programm auftaucht, an das niemand gedacht hat. Die zwanzig teuersten Namen werden ausgegeben und der Rest in einer Zeile gezählt.

Was die Shell registriert hat, wird aus der Registry gelesen, denn eine Sonde trägt keine Prozess-ID, und die Liste des Installierten ist das Einzige, was sie noch benennt. Die Overlay-Handler unter `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers` und derselbe Schlüssel unter `HKCU` werden ordinal sortiert, so wie Windows sie sortiert, denn die führenden Leerzeichen, mit denen Hersteller ihre Schlüsselnamen auffüllen, sind genau das, wofür diese Sortierung da ist. Windows lädt die ersten fünfzehn und übergeht den Rest, der Bericht markiert also, wo diese Linie fällt.

Der Mount ändert daran nichts. Ein Overlay-Handler gehört dem Programm, das ihn installiert hat, und wird je CLSID einmal in `explorer.exe` für alle Laufwerke zugleich geladen; einen Geltungsbereich für ein einzelnes Volume gibt es nicht. Der Bericht sagt, welches Programm was kostet, und die Änderung ist Sache des Benutzers in den Einstellungen jenes Programms.

Kosten der Umkehr: gering. Ein Leser für die Registry, ein Zähler am `Open`, eine Zahl mehr in einer Buchführung, die es schon gibt, und ein Block dort geschrieben, wo der Mount ohnehin schreibt, dass er heruntergeht.

Umgesetzt in [#91](https://github.com/ernolf/WinDAV/pull/91): `OpenTally`, `DirectoryCache.Absences()`, `ShellOverlays` und `MountReport`, den `WinDavFileSystem` auf der Stufe Information schreibt, wenn der Mount heruntergeht. Nach dem urhebenden Prozess wird an genau einer Stelle gefragt, im `Open`, über eine Naht, die 0 antwortet, wo WinFsps native Bibliothek nicht geladen werden kann — ohne sie stürbe jeder Test auf einem Runner ohne Treiber. Ein verwalteter Handler wird unter der Assembly aus `CodeBase` gemeldet statt unter dem `mscoree.dll`-Shim, der ihm Microsofts Namen gäbe.

## 85. Der Mount sagt, dass die Groß-/Kleinschreibung zählt, weil sie es tut

Der Mount sagte WinFsp `CaseSensitiveSearch = false`, und das ist eine Behauptung über das Volume: auf diesem Laufwerk sind zwei Namen, die sich nur in der Schreibweise unterscheiden, ein Name. `C:` ist ein solches Laufwerk, Windows glaubt die Behauptung, und jedes Programm unter Windows ist auf die Annahme geschrieben, dass sie gilt.

Darunter hielt sie niemand ein. Ein Pfad geht an den Anbieter, wie er ankam, und unverändert in die Anfrage-URL, also antwortete `Documents/Readme.md` mit `207` und `Documents/README.MD` mit `404`. `Test-Path` sagte für die eine Schreibweise `True` und für die andere `False`, für das, was das Volume eben noch eine Datei genannt hatte. Das ist keine Suche, die irgendwo bloß falsch liegt; das ist ein Volume, das seiner eigenen Behauptung widerspricht.

Die Behauptung wird deshalb zurückgezogen: `CaseSensitiveSearch = true`. `CasePreservedNames` bleibt wahr, was es immer war — die Schreibweise eines Namens bleibt so oder so erhalten.

Der andere Weg wäre gewesen, das Versprechen zu halten: einen Namen, der fehlgeht, ohne Rücksicht auf die Schreibweise gegen die Auflistung seines Elternteils aufzulösen und die Schreibweise des Servers durch jede Methode des Anbieters weiterzutragen, damit auch Öffnen und Lesen die gefundene Datei treffen. Wo eine Auflistung gehalten wird, kostet das nichts, und seit [76](#76-auflistungen-werden-gehalten-und-ein-collection-etag-sagt-ob-sie-noch-gelten) wird sie das meistens. Er wurde aus zwei Gründen nicht genommen.

Der erste: er lässt sich nicht zu Ende gehen. Zwei Einträge, die sich nur in der Schreibweise unterscheiden, gibt es auf dem Server, und sie können zugleich in einem Verzeichnis liegen; genau das ist ein Speicher, in dem die Schreibweise zählt. Eine Auflösung hat dann keine Antwort, die nicht willkürlich wäre, und der eine Fall, für den ein Volume ohne Rücksicht auf die Schreibweise da ist, ist der, an dem sie scheitert. Nextclouds eigener Desktop-Client steht an derselben Wand und gibt das Problem an den Benutzer zurück — er meldet einen Case-Clash und bittet ums Umbenennen, und das über Jahre offener Anfragen hinweg ([desktop#5099](https://github.com/nextcloud/desktop/issues/5099), [desktop#8952](https://github.com/nextcloud/desktop/issues/8952)). Ein Mount, der beide Dateien zeigt, steht besser da als der Client, der eine davon verliert.

Der zweite: die Kosten, die den Defekt dringlich machten, sind schon weg. Programme, die dem Versprechen glaubten, fragten nach jedem Eintrag ein zweites Mal in Großschreibung, und jede dieser Fragen war eine Anfrage: ein Verzeichnis mit 142 Einträgen brauchte 20,7 s statt 272 ms. Seit [81](#81-ein-name-der-überall-fehlt-kauft-keine-auflistung) widerlegt die gehaltene Auflistung diese Namen, und sie verlassen die Maschine nicht mehr. Vom Defekt blieb allein die falsche Antwort, und die falsche Antwort ist das, was das Zurückziehen beseitigt.

Was es den Benutzer kostet: ein Programm, das für `C:` geschrieben ist, kann sich jetzt an einem Laufwerk stoßen, das nicht `C:` ist. Das ist die Wahrheit über den Speicher, und ein Mount ist nicht der Ort, eine andere zu erfinden.

Kosten der Umkehr: eine Zeile, zuzüglich dessen, was eine Auflösung bräuchte, sollte das Versprechen doch einmal gehalten werden. Nichts sonst baut darauf: Namen werden weiter unten überall ordinal verglichen, was [81](#81-ein-name-der-überall-fehlt-kauft-keine-auflistung) bereits geregelt hat und was diese Entscheidung unangetastet lässt.

## 86. Ein Schreibvorgang ist fertig, wenn der Server ihn hat

WebDAV schreibt ganze Dateien. Es gibt keine Anfrage, die fünfhundert Bytes an Position 5000 setzt, und Windows schreibt in Blöcken. Eine zum Schreiben geöffnete Datei braucht also einen lokalen Ort, an dem diese Blöcke landen, und der Speicher sieht nichts, bis das letzte Handle zugeht. Dieser Ort ist eine eigene Datei im temporären Verzeichnis, so geöffnet, daß Windows sie wegnimmt, sobald das Handle darauf zugeht: von einem Schreibvorgang bleibt nichts liegen, wie ein Mount auch endet. So weit ist es erzwungen, und es gilt für beide Antworten gleich. Offen war allein, wer auf den `PUT` wartet.

Windows wartet. Der Upload geht hinaus, wenn das Handle losläßt — in `Flush`, wenn ein Programm eines verlangt, und sonst in `Cleanup`, je nachdem, was zuerst kommt —, und der Vorgang ist erst fertig, wenn der Server geantwortet hat. `PostCleanupWhenModifiedOnly` ist bereits gesetzt, und das macht diesen Haken billig: er greift für die Dateien, die geschrieben wurden, und für keine andere.

Aus dem Warten folgt zweierlei. Das Entity-Tag, das beim Öffnen gelesen wurde, geht als `ifMatch` mit, so daß ein anderer, der zuerst geschrieben hat, eine Abweisung ist und kein Überschreiben, das niemand bemerkt. Und der Fehler — das Kontingent, ein `507`, ein Konflikt, das Netz weg — fällt an, solange der Mount noch steht und ihn noch aufschreiben kann, und nicht erst, wenn das schreibende Programm fort ist und der Mount mit ihm.

Wo ein Fehler nicht verläßlich ankommt, ist bei diesem Programm. `Cleanup` gibt `void` zurück, und WinFsp sagt dazu: „There is no way to report failure of this operation. This is a Windows limitation.“ Ein `PUT`, den der Server abweist, läßt sich aufschreiben und sonst nichts, denn Windows hat dem Benutzer bereits gesagt, die Datei sei gespeichert. `Flush` gibt sehr wohl einen Status zurück und ist die eine Stelle, an der eine Abweisung den Schreibenden noch erreicht — nur sagt nichts, daß es kommt: es trägt `FlushFileBuffers`, das ein Programm verlangen muß und der Explorer beim Kopieren einer Datei nicht verlangt.

Das ist die Grenze, und sie ist die von Windows und nicht die des Speichers. Daraus folgt, wo die Arbeit hingelegt wird: was sich abweisen läßt, bevor der Inhalt geschrieben ist, wird in `Create` abgewiesen, und `Create` gibt einen Status zurück. Der Name ist das erste davon, und er bleibt dort — ein belegter Name ist eine Kollision und kein Überschreiben, beantwortet an der Stelle, an der Windows es noch hört, und beantwortet, ohne daß eine Anfrage hinausgeht: `GetSecurityByName` hat dem Speicher einen Augenblick vorher dieselbe Frage gestellt, und die Auflistung, die sie beantwortet hat, liegt noch warm.

Was dort nicht bleibt, ist die leere Datei, die bisher in eben diesem Augenblick auf dem Server angelegt wurde. Sie war ein `PUT`, den der Upload einen Augenblick später wertlos machte, und das Kopieren vieler Dateien bezahlte ihn einmal je Datei. Der Name wird stattdessen auf dieser Seite gehalten, in einem Verzeichnis, das der Mount über die selbst angelegten und noch nicht gesendeten Namen führt, und der eine Upload, der folgt, ist der, der ihn anlegt, mit `If-None-Match: *`. Die Zusage wird durch die Verschiebung nicht schwächer, sondern weiter: die Bedingung deckt jetzt die ganze Strecke von `Create` bis zum Upload ab und nicht mehr allein den Augenblick des `Create`, ein anderer, der den Namen dazwischen belegt, wird also ebenfalls abgewiesen. Eine Datei, die angelegt und ohne ein einziges Byte losgelassen wird, ist weiterhin ein Upload und nicht keiner, es kommt also nichts nicht an, wovon Windows gesagt bekam, es sei da; eine Datei, die angelegt und wieder weggenommen wird, bevor sie losgelassen wurde, ist gar kein Upload und ein Name, von dem der Speicher nie erfahren hat.

Was das kostet, gehört ausgesprochen und nicht kleingeredet. Ein Recht, das der Server verweigert, ein Speicher ohne Platz und ein Elternverzeichnis, das fort ist, fallen nicht mehr in `Create` an, sondern beim Upload, also in `Cleanup`, und das kann keinen Fehler melden. Sie werden aufgeschrieben und sonst nichts — dieselbe Grenze, die diese Entscheidung für den abgewiesenen Upload bereits benennt, jetzt mit drei Fällen mehr darunter. Gekauft wird dafür der Umlauf, und die Umläufe sind das, woraus ein Mount über ein Netz besteht.

Verworfen ist write-back: aus `Cleanup` sofort zurückkehren und aus einer Warteschlange dahinter hochladen. Es sieht schneller aus und ist eine Zusage, die der Mount nicht halten kann. Windows meldete das Kopieren als fertig, bevor es das ist, und gäbe das an den weiter, der gefragt hat. Abmelden, Herunterfahren oder das Wegnehmen des Mounts verlöre die Datei, die der Explorer bereits abgehakt hat. Das Entity-Tag wäre zum Zeitpunkt des Uploads veraltet, ein Konflikt ließe sich also nicht mehr abweisen, nur noch feststellen. Und jeder Fehler träfe ein, nachdem das letzte Fenster, das ihn hätte zeigen können, geschlossen war. Das ist dieselbe Sorte Zusage, die [85](#85-der-mount-sagt-dass-die-groß-kleinschreibung-zählt-weil-sie-es-tut) gerade zurückgezogen hat, und sie wird eine Schicht tiefer nicht erneut gegeben.

Verworfen ist damit auch der Spool, der einen Neustart übersteht, und zwar aus einem Grund, der älter ist als diese Entscheidung. [66](#66-ein-vorrat-der-sich-wie-ein-sync-client-anfühlt-ohne-einer-zu-sein) zieht die Grenze zwischen Vorrat und Sync-Client genau dort: nichts übersteht einen Neustart, also kann nichts auseinanderlaufen und es gibt nichts zu versöhnen. Ausstehende Uploads sind eine zweite Wahrheit — nach einem Neustart kann der Server dort stehen, wo der Spool ihn nicht vermutet —, und das zu versöhnen ist genau das, was ein Sync-Client ist. Es verlangte außerdem, daß der Mount zeigt, was nur im Spool liegt, damit eine kopierte Datei nicht unsichtbar ist, und das ist eine Überlagerung jeder Auflistung und keine Warteschlange. Es verlangte ein Geheimnis, das ohne angemeldeten Benutzer lesbar ist, also [#44](https://github.com/ernolf/WinDAV/issues/44), und das gehört zu `v1.0`. Kontingent und Entity-Tags vor dem Einreihen zu prüfen senkt die Fehlerrate und beseitigt sie nicht, und was übrig bleibt, braucht eine Konfliktkopie und eine Benachrichtigung, also wieder den Sync-Client.

Offen bleibt die andere Gestalt desselben Wunsches, und die kostet dieses Projekt nichts: ein Werkzeug neben dem Mount, das den Laufwerksbuchstaben benutzt wie jedes andere Programm. Es darf Zustand halten, es darf einen Neustart überstehen, es darf versöhnen — nichts davon ist Sache des Mounts, und nichts davon verschiebt die Grenze aus 66. `robocopy` liegt in jedem Windows und spiegelt in eine Richtung, andere gehen in beide. Ob eines geschrieben werden muß, ist eine Frage, die man stellt, nachdem man die vorhandenen versucht hat, und sie steht als [#109](https://github.com/ernolf/WinDAV/issues/109).

Was es den Benutzer kostet: das Schließen einer großen Datei wartet auf den Upload, und viele kleine Dateien kosten je einen Umlauf — [#37](https://github.com/ernolf/WinDAV/issues/37) und [#38](https://github.com/ernolf/WinDAV/issues/38) sind der Ort, an dem das abgetragen wird, indem der Upload selbst billiger wird und nicht, indem über seinen Abschluß gelogen wird. Eine bestehende Datei, die zum Ändern geöffnet wird, muß außerdem ganz geholt werden, bevor sie ganz gesendet werden kann; das ist der Preis des Schreibens ganzer Dateien und fällt unter beiden Antworten an.

Kosten der Umkehr: die Warteschlange und der Zustand, der dazugehört, was ohnehin der größte Teil der Arbeit wäre, zuzüglich allem, was 66 aufzählt. Die Naht muß dafür nicht verrückt werden: `IStorageProvider.WriteAsync` mit `ifMatch` ist das, was ein Uploader im Hintergrund ebenso aufriefe — write-through ist der Zustellweg, den ein Spool benutzte, und nicht das, was er ersetzte.

Wo der Speicher eine Datei in Stücken nimmt, geht ihr vorderer Teil schon hinaus, während der Rest noch geschrieben wird. Die Stücke gehen in ein eigenes Upload-Verzeichnis, und am Pfad ändert sich nichts bis zum zusammensetzenden MOVE; die Entscheidung bleibt also, wie sie ist: der Vorgang ist erst fertig, wenn der Server die ganze Datei hat. Was sich überlappt, ist das Schreiben in die lokale Datei und der Upload, nicht der Upload und die Antwort. Ein Schreiben zurück über das, was schon fort ist, oder sonst etwas, das unterwegs schiefgeht, schickt die Datei wie bisher ganz. Umgesetzt in [#129](https://github.com/ernolf/WinDAV/issues/129).

Ein Schreibvorgang läuft dem Upload auch nicht davon. Ein Programm, das eine Datei kopiert, zählt, was der Mount angenommen hat, und mit Schreibvorgängen im Tempo der lokalen Platte stand es auf 99 %, während der Upload noch lief. Ein Schreibvorgang wartet darum, solange die Front der Datei weiter vor dem liegt, was die Stücke ausgelesen haben, als die Stücke, die der Speicher zugleich nimmt, und eines mehr; die Zählung folgt so den Bytes, die hinausgehen. Dieser Abstand wächst mit dem Upload, statt vom ersten Byte an zu stehen: bis genug hinausgegangen ist, dürfen die Schreibvorgänge ein Stück und ein Zehntel dessen voraus sein, was hinausgegangen ist, weil ein Programm seine Geschwindigkeitskurve auf das Schnellste skaliert, das es gesehen hat, und ein ganzer Abstand im Plattentempo den Upload als flache Linie darunter läßt. Paging-Schreibvorgänge werden nicht aufgehalten, und wo nichts vorausgeschickt wird, wird nichts aufgehalten. Gewartet wird in `Write`, für das WinFsp keine Zeitgrenze zieht, sobald es die Anfrage übergeben hat. Umgesetzt in [#133](https://github.com/ernolf/WinDAV/issues/133) und [#136](https://github.com/ernolf/WinDAV/issues/136).

Umgesetzt in [#36](https://github.com/ernolf/WinDAV/issues/36): eine Datei wird so angelegt, geschrieben, zurückgelesen und gesendet. Die leere Datei im `Create` wurde in [#120](https://github.com/ernolf/WinDAV/issues/120) wieder herausgenommen, dorther stammen die gehaltenen Namen und die Bedingung am Upload. [#37](https://github.com/ernolf/WinDAV/issues/37) bis [#39](https://github.com/ernolf/WinDAV/issues/39) sind der Ort, an dem der Upload selbst billiger wird.

## 87. Die Bedingungen eines Schreibvorgangs reisen auf dem zusammensetzenden MOVE

[34](#34-der-gestückelte-upload-wird-nur-benutzt-wo-er-sicher-ist) hielt einen bewachten Schreibvorgang vom gestückelten Weg fern, weil der gestückelte Ablauf keinen Platz für eine Vorbedingung zu haben schien. Seit [#120](https://github.com/ernolf/WinDAV/issues/120) trägt jeder Schreibvorgang aus dem Mount eine, ein Entity-Tag oder `mustBeNew`. Der Mount nahm den gestückelten Weg also nie, und eine Datei von mehreren Gigabyte ging als ein einziger `PUT` hinaus.

Der Ablauf hat einen Platz. Der MOVE, der die Datei zusammensetzt, ist die Anfrage, die sie schreibt, und beide Bedingungen gehen dorthin.

`mustBeNew` ist `Overwrite: F`. Der Server prüft es, während er Quelle und Ziel des MOVE ermittelt, bevor irgendetwas zusammengesetzt wird, und beantwortet einen belegten Namen mit 412, so wie der einzelne `PUT` ein `If-None-Match: *` beantwortet. `If-None-Match: *` selbst kann nicht auf den MOVE: es bezöge sich auf die `.file`, an die der MOVE geht, und die ist dann schon da, jeder Upload würde also abgewiesen.

`ifMatch` kann aus demselben Grund kein `If-Match` sein: es würde mit der `.file` verglichen, deren Tag das des Upload-Verzeichnisses ist. Es geht in die getaggte Liste aus RFC 4918 Abschnitt 10.4, `If: <Ziel> (["etag"])`, die die Ressource nennt, um die es bei der Bedingung geht. Der Server vergleicht es mit dem Ziel und antwortet 412, wo es nicht passt; der Desktop-Client sendet dasselbe. Ein Ziel, das seit dem Lesen seines Tags verschwunden ist, ist auf diesem Weg ein 404 statt eines 412 und wird so weitergegeben, wie es kam.

Die Chunks tragen keine Bedingung; eine auf einem Chunk bezöge sich auf den Chunk.

Der MOVE antwortet mit dem Entity-Tag der Datei, die er angelegt hat, ermittelt nach dem Setzen der Zeiten. Ein gestückelter Upload liefert also eines zurück wie der einzelne `PUT`, und was 34 über das Entity-Tag sagt, gilt nicht mehr.

Wie groß ein Chunk ist und wie viele gleichzeitig unterwegs sind, hat der Administrator eingestellt. Der Server nennt beides in seinen Capabilities unter `files.chunked_upload`, `max_size` und `max_parallel_count`, und gefragt wird einmal je Mount, sobald zum ersten Mal eine Datei größer ist als der kleinste Chunk. Ein Server, der nichts nennt, und das ist jeder vor Nextcloud 31, bekommt, womit die Weboberfläche dann sendet, 10 MiB und fünf zugleich; eine Größe von null oder weniger heißt gar keine Chunks. Eine genannte Größe wird in die fünf Megabyte bis fünf Gigabyte geholt, die die Protokolldokumentation erlaubt. Der Server setzt die Chunks nach ihrem Namen zusammen und nicht nach ihrer Ankunft, die Reihenfolge des Eintreffens spielt also keine Rolle. Jeder Chunk liest seinen eigenen Abschnitt der Datei, während er reist, durch ein Fenster, das seine Länge nennen kann und innerhalb seines Abschnitts sucht; die Chunks unterwegs kosten also keinen eigenen Speicher, und die Grenze aus [35](#35-ein-chunk-wird-in-einen-geliehenen-puffer-gelesen) fällt. Ein abgewiesener Chunk hält die folgenden auf, und die noch unterwegs sind, werden zurückgerufen und abgewartet, bevor das Upload-Verzeichnis weggenommen wird.

Für die Stücke, die vorausgehen, während eine Datei noch geschrieben wird, ist `max_size` eine Obergrenze und nicht die Größe. Sie beginnen beim kleinsten Chunk und rücken wie beim Desktop-Client jeweils halb auf die Größe zu, für die ein Chunk zehn Sekunden bräuchte, mit der Leitung hinauf und hinunter, damit der Abstand, den eine Kopie vorausläuft und an ihrem Ende abwartet, auf einer langsamen Leitung kurz bleibt. Stücke verschiedener Größe sind erlaubt, denn die Protokolldokumentation verlangt nur, daß jeder Chunk außer dem letzten zwischen fünf Megabyte und fünf Gigabyte liegt. Vorausgeschickte Stücke belegen höchstens die Hälfte der zehntausend Namen; ist davon ein Viertel übrig, verdoppelt sich das kleinste Stück mit jeder Halbierung der übrigen Namen. Was gesendet wird, wenn die Datei fertig ist, der Rest hinter den Stücken oder eine Datei, die ganz ging, geht in Chunks von `max_size` und wächst nur, wo die Namen sonst nicht reichten. Umgesetzt in [#133](https://github.com/ernolf/WinDAV/issues/133).

Kein Stück geht voraus, bevor die Datei länger ist als zwei Runden der kleinsten Chunks gleichzeitig, `2 × max_parallel_count × 5 MiB`, oder als `max_size`, wo das weniger ist: 50 MiB bei den Standardwerten. Bis dahin spart das Vorausschicken höchstens eine Runde gegenüber einem einzelnen `PUT` und kostet das Upload-Verzeichnis und ein Zusammensetzen, das die Datei auf lokalem Speicher noch einmal kopiert; eine solche Datei geht also ganz, wenn sie geschlossen wird, und eine Kopie wartet derweil bei ihrem letzten Prozent. Eine Datei, deren Länge vor dem Schreiben schon darüber gesetzt wurde, wie der Explorer sie setzt, geht ab dem ersten Stück voraus, damit die Schreibvorgänge von Anfang an am Upload gehalten werden. Umgesetzt in [#138](https://github.com/ernolf/WinDAV/issues/138).

Ein MOVE, auf den nicht der Server selbst antwortet, sondern nur ein Gateway mit 502 oder 504 oder eine abgebrochene Verbindung, ist weder gelungen noch gescheitert: das Zusammensetzen läuft hinter dem Gateway weiter und liest die Chunks, während es schreibt. Das Upload-Verzeichnis in diesem Augenblick wegzunehmen, hinterläßt eine kaputte Datei am Ziel. Das Verzeichnis bleibt stattdessen stehen und wird alle paar Sekunden angesehen; der Server entfernt es, sobald die Datei an ihrem Platz ist. Ist es fort, wird das Ziel gefragt, ob es die gesendete Länge hat und, bei einem bewachten Schreibvorgang, ein anderes Tag als das, mit dem er bewacht war. Gewartet wird mit der Datei wachsend wie beim Desktop-Client, drei Minuten je Gigabyte, mindestens fünf und höchstens dreißig. Alles, was keine bestätigte Datei ist, wird als der Fehler gemeldet, den der MOVE bekam, und das Verzeichnis bleibt dem Ablauf des Servers überlassen.

Kosten der Umkehr: gering. Die Bedingungen sitzen auf einer Anfrage, und die Grenzen sind die des Servers.

Umgesetzt in [#37](https://github.com/ernolf/WinDAV/issues/37).
