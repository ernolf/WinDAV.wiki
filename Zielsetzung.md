# Zielsetzung

Was WinDAV ist, was es bewusst nicht ist, und warum es überhaupt existiert. Diese Seite steckt das Feld ab; sie ist weder ein Entwurf noch ein Zeitplan. Was als Nächstes gebaut wird und in welcher Reihenfolge, steht in den [Issues](https://github.com/ernolf/WinDAV/issues) und ihren Meilensteinen.

Dies ist die deutsche Fassung; maßgeblich ist `Scope`.

## Inhalt

- [1. Warum generisch, und warum jetzt](#1-warum-generisch-und-warum-jetzt)
- [2. Der Claim in einem Satz](#2-der-claim-in-einem-satz)
- [3. Ein Produkt, drei Teile](#3-ein-produkt-drei-teile)
- [4. Die Grenzen, an denen es ansetzt](#4-die-grenzen-an-denen-es-ansetzt)
- [5. Was WinDAV nicht ist](#5-was-windav-nicht-ist)
- [6. Was nicht geht und nicht gehen wird](#6-was-nicht-geht-und-nicht-gehen-wird)
- [7. Die Ausbaustufen](#7-die-ausbaustufen)
- [8. Woran gemessen wird, ob der Claim eingelöst ist](#8-woran-gemessen-wird-ob-der-claim-eingelöst-ist)

## 1. Warum generisch, und warum jetzt

Microsoft hat den WebClient-Dienst im **November 2023 für veraltet erklärt**. Der Eintrag in [Deprecated features in the Windows client](https://learn.microsoft.com/windows/whats-new/deprecated-features) ist zwei Sätze lang:

> The Webclient (WebDAV) service is deprecated. The Webclient service isn't started by default in Windows.

Was das Wort dort bedeutet, sagt dieselbe Seite: die aufgeführten Funktionen werden nicht mehr aktiv weiterentwickelt und können in einem künftigen Update entfallen. Eine Begründung steht nicht dabei, und es ist bis heute keine nachgereicht worden. Auf Windows Server ist der Redirector überhaupt nicht Teil des Systems: er hängt am Feature *Desktop Experience* und muss samt Neustart nachinstalliert werden, bevor es dort WebDAV gibt.

Die Nextcloud-Gemeinschaft hat noch im selben Monat reagiert. Der Thread [End of Microsoft support for its WebClient service on Windows 10 and 11](https://help.nextcloud.com/t/end-of-microsoft-support-for-its-webclient-service-on-windows-10-and-11/174121) wurde am 12.11.2023 eröffnet, lief ein Jahr und ist am 14.12.2024 geschlossen worden. Gelesen wurde er rund 13.800 Mal. Die zweite Antwort stammt von **ernolf** — dieselbe Person, die WinDAV schreibt —, und dem dort geposteten Link auf die Liste der veralteten Funktionen bei Microsoft sind mehr als 1.100 Leute gefolgt. Gesammelt hat sich in der Zwischenzeit das gesamte Feld der Alternativen: die virtuellen Dateien des Desktop-Clients, Mountain Duck, etwas auf Dokan-Basis, SMB statt WebDAV. Jede davon beantwortet eine andere Frage als die gestellte. Keine davon ist ein freier WebDAV-Laufwerksbuchstabe. WinDAV hat in diesem Thread seinen Ausgangspunkt.

Damit entsteht eine Lücke, die niemand füllt. Ein freier WebDAV-Client mit echtem Laufwerksbuchstaben ist von da an nicht *eine* Alternative, sondern die Antwort auf „Windows kann kein WebDAV mehr". Das ist der Grund, den Kern generisch zu halten: dieselbe Arbeit, ungleich größere Reichweite.

Der Name ist frei. Unter den etablierten Windows-WebDAV-Clients — WinSCP, BitKinex, CloudMounter, WebDrive, CarotDAV, Mountain Duck — ist er nicht belegt, und auf GitHub gibt es kein nennenswertes Projekt dieses Namens. Er reiht sich zudem sauber neben **WinFsp** ein, auf dem er aufsetzt: gleiche Namenslogik, sofort verständlich.

## 2. Der Claim in einem Satz

**WinDAV** bindet WebDAV-Speicher über einen echten Dateisystem-Treiber als Laufwerk in Windows ein — ohne die Grenzen des Windows-WebClients, mit vollständiger RFC-4918-Implementierung einschließlich Locking, bedienbar über eine Kommandozeile, die zugleich das Backend für Oberflächen ist. Serverspezifische Fähigkeiten kommen über **Provider**; der erste heißt **Nextcloud** und schöpft aus, was dort über reines WebDAV hinaus vorhanden ist.

## 3. Ein Produkt, drei Teile

| Teil | Was es ist |
| --- | --- |
| Kern | Treiber-Anbindung, Dateisystem-Semantik, RFC 4918, HTTP, Cache, Konfiguration, Dienst. Kennt kein Nextcloud |
| Provider | die serverspezifischen Fähigkeiten. Der erste heißt *Nextcloud*: Chunked und Bulk Upload, OCS, `files_lock`, `notify_push`, Login Flow v2, Papierkorb, Versionen, Tags |
| Oberfläche | die CLI, und die grafische Oberfläche darüber — Tray-Symbol, Einbindungen, Konten, Einstellungen. Beides heißt WinDAV, beides sitzt auf demselben Kern |

Alle drei liegen in `ernolf/WinDAV`. Der Provider liegt dort mit Absicht, so wie rclone seine Backends mitliefert: ein eigenes Repository für eine Komponente, die ohne den Kern nicht läuft, wäre Verwaltungsaufwand ohne Gegenwert. Die grafische Oberfläche liegt dort aus demselben Grund und aus einem weiteren — ein eigenes Programm, das nur da ist, um ein anderes zu bedienen, ist keines wert.

**Ein Anwender installiert WinFsp und WinDAV, und danach nichts mehr.** Kern und CLI werden immer installiert. Der grafische Teil kommt mit und ist im Installer abwählbar, für den, der die CLI unter eigene Skripte legt, auf einem Server oder in einer Sitzung ohne Desktop. Er bringt mit, was NcDavTray heute leistet; der Plan eines eigenen NcDavTray-Nachfolgers als Oberfläche ist mit [Entscheidung 67](https://github.com/ernolf/WinDAV/wiki/Entscheidungen#67-eine-oberfläche-und-zwar-im-selben-produkt) aufgegeben.

### [NcDavTray](https://github.com/ernolf/NcDavTray), und was davon bleibt

**NcDavTray 2 bleibt unverändert** und behält das WebClient-Backend. Es ist kein verworfener erster Versuch. Da stecken Jahre Arbeit darin, aus dem Wenigen, das der Windows-Redirector zulässt, wirklich alles herauszuholen, und das Ergebnis ist sehenswert. Wo der WebClient sich einstellen lässt, stellt NcDavTray ihn ein — die Registry-Werte aus [Abschnitt 4](#4-die-grenzen-an-denen-es-ansetzt) sind dort Einstellungen in der eigenen Oberfläche und keine Seite in einem Handbuch; wo er sich nicht einstellen lässt, wird es umgangen oder klar gesagt. Es ist ausgereift, es ist stabil, es wird weiter gepflegt, und Probleme, die auftreten, werden behoben.

Es ist außerdem die Antwort für den Fall, dass keine Administratorrechte da sind — der Fall, den WinDAV nie abdecken kann, weil der WinFsp-Treiber über einen MSI kommt. Bis WinDAV fertig ist, bleibt NcDavTray für viele eine voll befriedigende Alternative, und für diesen einen Fall bleibt es das auch danach.

Und von dort kommt die Erfahrung, auf der WinDAV steht. Jede Grenze aus [Abschnitt 4](#4-die-grenzen-an-denen-es-ansetzt) ist zuerst in NcDavTray aufgeschlagen, die meisten auf die harte Tour; die Zwei-Identitäten-Grenze ist dort gemessen worden und nicht irgendwo nachgelesen. Keine Zeile des PowerShell-Codes wandert mit. Fast alles andere schon.

### Die Provider-Grenze

Der Kern darf nichts über Nextcloud wissen. Das ist keine Stilfrage, sondern die Bedingung dafür, dass WinDAV das Versprechen von oben einlösen kann.

**Die Regel, an der sich das entscheidet:** eine Abstraktion ist erst bewiesen, wenn es eine zweite Implementierung gibt. Deshalb entsteht früh ein zweiter, magerer Provider für schlichtes RFC-4918-WebDAV ohne Erweiterungen. Er kostet wenig und ist das einzige Mittel gegen eine Provider-Schnittstelle, die in Wahrheit nur Nextcloud abbildet.

## 4. Die Grenzen, an denen es ansetzt

| Grenze des Windows-WebClients | Was WinDAV daraus macht |
| --- | --- |
| Ein Credential-Set pro Serveridentität, zwei Identitäten pro Host (`host@ssl`, `host@ssl@443`), dritter Login → Fehler 1219 | Keine Serveridentitäten, keine Credential-Zuordnung durch Windows. Beliebig viele Konten pro Host, gleichzeitig |
| Dateigröße per Vorgabe 50 MB, per Registry höchstens 4 GB | Keine Grenze außer der des Servers |
| Die gesamte Konfiguration sind [zehn Registry-Werte](https://learn.microsoft.com/iis/publish/using-webdav/using-the-webdav-redirector#webdav-redirector-registry-settings) unter `WebClient\Parameters` — maschinenweit, für jeden Mount dieselben, und erst nach einem Neustart des Dienstes wirksam | Vollständige, dokumentierte Konfiguration je Mount und global |
| Kein Zugriff auf Locking, Versionen, Papierkorb, Tags, Freigaben | Alles über die vorhandenen Endpunkte erreichbar |
| Metadaten-Cache pauschal und nicht abschaltbar, Invalidierung nur über Zeit | Gezielter Cache mit serverseitiger Invalidierung |
| Aggressives PROPFIND-Verhalten, serialisierte Anfragen | Parallelität und, wo vorhanden, Massen-Endpunkte |
| Basic-Auth über HTTP gesperrt, TLS-Prüfung gegen den Maschinen-Store, ohne Administratorrechte nicht beeinflussbar | Eigener HTTP-Stack, eigene Trust-Entscheidung, kein Elevation-Bedarf im Betrieb |
| Von Microsoft für veraltet erklärt | Wird gebaut und gepflegt |

Von den zehn Registry-Werten ändern nur vier etwas, das zu ändern lohnt: die maximale Dateigröße, die Größengrenze für sämtliche Eigenschaften einer Collection — per Vorgabe ein Megabyte, woran eine lange Ordnerauflistung aufläuft —, die Basic-Auth-Stufe und das Zeitlimit für nicht-lokale Server. Der Rest sind Schalter für SharePoint-Erkennung, Locking und Credential-Weiterleitung sowie drei weitere Zeitlimits. Einen Wert für die Identitätsgrenze gibt es nicht, und keinen, der den Cache steuerbar macht.

Die Zwei-Identitäten-Grenze ist gemessen und nicht angenommen, am 10.08.2026 im Zuge der Arbeit an NcDavTray: weder `:443` in der URL noch der Trailing Dot ergeben eine dritte Identität, und der Umweg über einen lokalen Proxy scheitert an TLS. Die Sache ist entschieden und wird nicht wieder aufgemacht.

Es gibt für all das eine [WebDAV-API](https://learn.microsoft.com/windows/win32/webdav/webdav-api-reference) in Windows, aber sie ist kein Ausweg. Sie öffnet Verbindungen, rechnet zwischen UNC- und HTTP-Pfaden um, fragt Anmeldedaten ab und verwirft den lokalen Cache — sie steuert den Redirector, sie ersetzt ihn nicht. Sie hat keinen Hebel für die Größengrenzen, keinen für die Identitätsgrenze, und ihr Cache ist weiterhin der des Redirectors. Jede Grenze aus der Tabelle oben gilt unverändert, ob man über den Explorer geht oder über `davclnt.h`. Dazu kommt, dass sie eine C-Schnittstelle für Desktop-Anwendungen ist und ihr Einstieg für Verbindungen mit Zertifikat, `DavAddConnection`, für alles andere auf `WNetAddConnection2` zurückverweist.

Was den Weg öffnet, ist nicht eine andere API auf demselben geschlossenen Dienst, sondern ein Treiber, dessen Verhalten offen zu lesen und zu ändern ist: **WinFsp** ist Open Source, und das ist, mehr als jede einzelne Fähigkeit, was den Weg über ein Dateisystem überhaupt gangbar macht.

## 5. Was WinDAV nicht ist

- **Kein Sync-Client, aber ein Cache, der sich wie einer anfühlt.** Keine lokale Vollkopie des Kontos, kein Konfliktordner, kein zweiter Nextcloud-Desktop-Client, nichts, was einen Neustart überlebt. Was es gibt: ein Metadatenvorrat, der beim Einbinden gefüllt und über `notify_push` aktuell gehalten wird, damit Blättern so schnell ist wie auf einer lokalen Platte; ein Inhaltscache, in dem eine einmal gelesene Datei liegen bleibt, solange der Mount lebt; und Anheften einzelner Ordner oder Dateien, das dasselbe vorzieht statt abzuwarten. Siehe [Entscheidung 66](https://github.com/ernolf/WinDAV/wiki/Entscheidungen#66-ein-vorrat-der-sich-wie-ein-sync-client-anfühlt-ohne-einer-zu-sein).
- **Kein Multi-Protokoll-Werkzeug.** Kein SFTP, kein S3. WebDAV, und was einzelne Server darüber hinaus anbieten.
- **Keine grafische Oberfläche in der ersten Ausbaustufe, aber im selben Produkt.** Erst Kern und CLI. Die Oberfläche kommt, wenn das Backend steht, und sie kommt als Teil von WinDAV und nicht als Programm daneben. Siehe [Entscheidung 67](https://github.com/ernolf/WinDAV/wiki/Entscheidungen#67-eine-oberfläche-und-zwar-im-selben-produkt).
- **Keine Server-Komponente.** Nichts, was auf einem Server installiert werden muss.
- **Kein Portieren von NcDavTray-Code.** Aus PowerShell trägt nichts herüber außer der Erfahrung — und die ist keine kleine Ausnahme, siehe [NcDavTray, und was davon bleibt](#ncdavtray-und-was-davon-bleibt).

## 6. Was nicht geht und nicht gehen wird

Damit niemand später darüber stolpert:

1. **Ein Laufwerksbuchstabe ohne Kernel-Treiber.** Es gibt drei Wege in den Explorer: den Windows-Redirector, dessen Grenzen der Anlass sind, ihn zu verlassen; einen Dateisystem-Treiber, also WinFsp; oder die Cloud-Files-API. Nur die ersten beiden geben einen Buchstaben. Eine Shell-Namespace-Erweiterung sieht im Explorer aus wie ein Ordner, hat aber keine Pfade, die andere Programme öffnen können, und fällt damit weg.
2. **Einrichtung ohne Elevation.** Der WinFsp-Treiber wird einmal per MSI installiert, und das verlangt Administratorrechte. Genau deshalb bleibt NcDavTray 2 bestehen.
3. **Mehr als 26 Laufwerksbuchstaben,** und die sind systemweit. Der Ausweg ist das Einhängen in Ordner, nicht ein Trick.
4. **Unbekannte App-APIs automatisch bedienen.** Es gibt keinen maschinenlesbaren Routen-Katalog für Nextcloud-Apps. Möglich ist stattdessen ein generischer, authentifizierter Durchreicher, dazu deklarative Endpunkt-Beschreibungen, von Hand geschrieben für die verbreiteten Apps.
5. **Programmen CalDAV beibringen, die es nicht können.** Ein lokaler Durchreicher nimmt jedem Client, der CalDAV schon spricht, Anmeldung und TLS aus dem Weg; einem, der es nicht spricht, danach immer noch nicht.
6. **Ende-zu-Ende-verschlüsselte Ordner.** Deren Inhalte im Klartext auszuliefern hieße, das E2EE-Protokoll samt Schlüsselverwaltung nachzubauen. Vorerst: erkennen, sichtbar machen, nicht öffnen. Serverseitige Verschlüsselung ist davon nicht betroffen, die ist transparent.
7. **Groß- und Kleinschreibung sauber abbilden.** Der Server unterscheidet, Windows-Programme setzen das Gegenteil voraus. `Bericht.pdf` und `bericht.pdf` im selben Ordner sind serverseitig zwei Dateien und Windows-seitig ein Problem, das nur gemildert, nicht gelöst werden kann.
8. **Alle Zeichen abbilden.** `: * ? " < > |` sind serverseitig erlaubt und in Windows-Dateinamen verboten. Es braucht eine Ersetzung, und die ist immer ein Kompromiss.
9. **Pfadlängen jenseits von 260 Zeichen** ohne aktivierte Langpfad-Unterstützung, und selbst dann nicht mit jedem Programm.
10. **Die Latenz wegoptimieren.** Bei tausend kleinen Dateien ist alles Latenz. Der Gewinn kommt aus Parallelität und Massen-Endpunkten, nicht aus Cleverness in der Schleife.

## 7. Die Ausbaustufen

Jede Stufe beweist etwas, das vorher nicht bewiesen war.

| Stufe | Inhalt | Beweist |
| --- | --- | --- |
| **0** | Zwei Spikes: ein leeres Dateisystem mit Laufwerksbuchstaben über WinFsp aus C#, und ein reines HTTP-Werkzeug, das den Tausend-Dateien-Vergleich nachstellt | dass Treiber und Sprache tragen, und wo die Leistungsgrenze wirklich liegt. Die zwei größten Risiken, zuerst |
| **1** | Nur-Lesen-Einbindung: `PROPFIND` listet, `GET` liest. Nextcloud-Provider | Anbindung, Anmeldung, Pfadabbildung, Fehlerbehandlung |
| **2** | Zweiter Provider: schlichtes RFC-4918-WebDAV, nur lesend | dass die Provider-Grenze echt ist und nicht Nextcloud in Verkleidung |
| **3** | Schreiben: `PUT`, `MKCOL`, `DELETE`, `MOVE`, `COPY`, Chunked Upload, Bulk-Upload | dass die Dateisystem-Semantik trägt. Der schwere Teil: partielle Schreibvorgänge, Umbenennen, Attribute |
| **4** | Locking, `If`-Header, Konfliktbehandlung | Klasse 2, nachweisbar gegen `files_lock` |
| **5** | Cache mit `notify_push`-Invalidierung: Metadatenvorrat, Inhaltscache, Anheften, Vorabholen, Parallelität, Leistungsarbeit | den Platz im Ranking, gemessen gegen die Grundmessung aus Stufe 0 — und dass sich ein eingebundenes Laufwerk beim Blättern wie ein lokales anfühlt |
| **6** | OCS-Schicht, Durchreicher, Endpunkt-Beschreibungen | dass fremde Apps erreichbar sind |
| **7** | Konfiguration, CLI in Endform, Dienst oder Agent, Installer | dass man es einem anderen in die Hand geben kann |
| **8** | Oberfläche im selben Produkt, im Installer abwählbar | dass das Backend ein Backend ist — und dass ein Anwender nach WinFsp und WinDAV nichts mehr installieren muss |
| **9** | CalDAV- und CardDAV-Brücke | Ausbau |

Stufe 2 sieht nach Umweg aus und ist keiner: sie ist billig, solange nur gelesen wird, und unbezahlbar teuer, wenn sie erst nach Stufe 5 versucht wird.

## 8. Woran gemessen wird, ob der Claim eingelöst ist

Keine Absichtserklärungen, sondern Zahlen und Nachweise:

- Drei oder mehr Konten desselben Hosts gleichzeitig eingebunden, jedes mit eigenem Buchstaben, kein Fehler 1219.
- Eine Datei über 4 GB in beide Richtungen, unbeschadet.
- Tausend kleine Dateien schneller als der Windows-WebClient, mit dem Ziel Spitzengruppe.
- `LOCK` und `UNLOCK` nachgewiesen, samt Auffrischen und samt Freigabe nach einem harten Abbruch.
- Ein fremder WebDAV-Server ohne Nextcloud eingebunden, ohne eine Zeile Sonderbehandlung.
- Papierkorb, Versionen, Tags und Freigaben über die CLI erreichbar.
- Ein Endpunkt einer App, die der Provider nicht kennt, über den Durchreicher bedient.
- Eine Einbindung, die ohne eine einzige gesetzte Einstellung funktioniert.

Der Vergleich, auf den sich das bezieht, ist der von Josh Trichards: WebDAV-Clients laden tausend kleine Dateien hoch, [veröffentlicht als Gist](https://gist.github.com/joshtrichards/e245aa5cd402b8c0c485a3945ba3ce77). Zwischen dem schnellsten und dem langsamsten Client liegt Faktor 130 — der Grund, warum Leistung eine eigene Stufe ist und kein Nachgedanke.
