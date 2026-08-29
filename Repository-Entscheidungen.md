# Repository-Entscheidungen

Dieses Dokument hält die Entscheidungen darüber fest, wie das Projekt *betrieben* wird: was das Repository zulässt, was die Automatik tut, was passieren muss, bevor eine Änderung nach `main` gelangt. Nichts davon wird in irgendetwas hineinkompiliert.

Die Entscheidungen über das, was ausgeliefert wird — Zielframework, Testrunner, Zeilenenden, Code —, stehen in [Entscheidungen](https://github.com/ernolf/WinDAV/wiki/Entscheidungen) und behalten ihre eigene Nummerierung. Einträge hier tragen ein `R`, damit ein Verweis nie mehrdeutig ist. Neue Einträge werden angehängt, nie umnummeriert; ein Eintrag, der sich als falsch erweist, bekommt einen Nachfolger, der ihn ablöst, und das Original bleibt stehen.

Dieses Dokument ist die deutsche Fassung; maßgeblich ist `Repository-Decisions`.

## Inhalt

- [R1. Öffentlich ab dem ersten Commit](#r1-öffentlich-ab-dem-ersten-commit)
- [R2. Das README sagt vorneweg, dass nichts funktioniert](#r2-das-readme-sagt-vorneweg-dass-nichts-funktioniert)
- [R3. Die Einstellungsdatei von Visual Studio wird ignoriert](#r3-die-einstellungsdatei-von-visual-studio-wird-ignoriert)
- [R4. Erst Code und Tests, dann CI](#r4-erst-code-und-tests-dann-ci)
- [R5. Actions sind auf einen Commit-SHA gepinnt](#r5-actions-sind-auf-einen-commit-sha-gepinnt)
- [R6. Der Copyright-Halter wird ausgeschrieben](#r6-der-copyright-halter-wird-ausgeschrieben)
- [R7. Ein Prüfschritt für den Copyright-Halter](#r7-ein-prüfschritt-für-den-copyright-halter)
- [R8. Issues, Projects und Wiki bleiben vorerst aus](#r8-issues-projects-und-wiki-bleiben-vorerst-aus)
- [R9. Branch-Schutz und PR-Pflicht](#r9-branch-schutz-und-pr-pflicht)
- [R10. Squash und Merge-Commit, niemals Rebase](#r10-squash-und-merge-commit-niemals-rebase)
- [R11. ncmake pflegt die Workflows](#r11-ncmake-pflegt-die-workflows)
- [R12. Kein öffentlicher Text zitiert ein privates Dokument](#r12-kein-öffentlicher-text-zitiert-ein-privates-dokument)
- [R13. Eine Liste offener Punkte ist ein Wartezimmer, kein Zuhause](#r13-eine-liste-offener-punkte-ist-ein-wartezimmer-kein-zuhause)

## R1. Öffentlich ab dem ersten Commit

Entschieden nach Zahlen, nicht nach Geschmack:

- Für **öffentliche** Repositories sind die Standard-Runner kostenlos, ohne Deckel.
- Im kostenlosen Plan bekommt ein **privates** Repository 2000 Minuten im Monat, und **Windows-Runner zählen doppelt**. Ein Windows-Projekt mit CI, CodeQL und wöchentlichem Zeitplan ist damit schnell durch.
- **CodeQL und Code Scanning sind für private Repositories ein kostenpflichtiges Advanced-Security-Feature** und für öffentliche kostenlos. Das war das entscheidende Argument.

Öffentlich zu privat ist umkehrbar, anders als bei einem Gist. Was nicht höflich ist, ist die Historie umzuschreiben, nachdem die ersten Klone existieren.

Kosten der Umkehr: ein Schalter in den Einstellungen, und der Verlust von kostenlosem CodeQL.

In den Repository-Einstellungen seit dem Tag der Anlage; der Baum, mit dem es aufging, ist [`e9fc90c`](https://github.com/ernolf/WinDAV/commit/e9fc90c59edf7a28c7f84fb98160840737ad68e7).

## R2. Das README sagt vorneweg, dass nichts funktioniert

Ein Repository, das öffentlich ist, bevor es benutzbar ist, schuldet seinen Besuchern einen Satz, oben, direkt unter der Überschrift:

> **There is nothing to see here yet.** This repository holds the build infrastructure and the project layout. No feature works, nothing mounts, nothing installs. It is public from the first commit so that the tooling can run in the open, not because any of it is ready to use.

Der frühere Abschnitt `## Status` ist damit entfallen, damit dieselbe Aussage nicht zweimal dasteht.

Kosten der Umkehr: einen Absatz löschen, sobald es etwas zu sehen gibt.

Im Baum vor den Pull Requests ([`482dc99`](https://github.com/ernolf/WinDAV/commit/482dc99e30a7d0012197f4558ed7db28ea4d6ddf)).

## R3. Die Einstellungsdatei von Visual Studio wird ignoriert

Visual Studio 2026 legt eine leere `settings.VisualStudio.json` in die Wurzel des Repositories, sobald das Optionsfenster geöffnet wird. Sie steht in `.gitignore`: gemeinsame Einstellungen gehören in `.editorconfig`, das jeder Editor versteht.

Kosten der Umkehr: eine Zeile.

Im Baum vor den Pull Requests ([`65a9b8c`](https://github.com/ernolf/WinDAV/commit/65a9b8c6e36f61f11bd500c0b70164913770681d)).

## R4. Erst Code und Tests, dann CI

Ein Testlauf **ganz ohne Tests** endet unter Microsoft.Testing.Platform mit **Exitcode 8**, und das lässt sich nicht unterdrücken — auch `--minimum-expected-tests 0` ändert daran nichts. Statt das Tor aufzuweichen, wurde die Reihenfolge getauscht: erst echter Code mit seinen Tests, dann die CI, die sofort etwas zu prüfen hat.

Das ist kein Umweg. Es ist der Grund, warum das Test-Tor nicht grün werden kann, indem es nichts zu testen gibt.

Kosten der Umkehr: keine; es ist eine Reihenfolge, keine Struktur.

Sichtbar in der Abfolge: der Parser und seine Tests kamen mit [`4003382`](https://github.com/ernolf/WinDAV/commit/4003382f7f0b4078caecbc7cce8ade7d903d9e47), die Workflows neununddreißig Sekunden später mit [`ccfc3e6`](https://github.com/ernolf/WinDAV/commit/ccfc3e604d7c7699e79b6e8868d3e46d2f3c6410).

## R5. Actions sind auf einen Commit-SHA gepinnt

Jede benutzte Action ist auf einen Commit-Hash festgenagelt, mit der Version als angehängtem Kommentar. Ein Tag wie `v4` ist beweglich und kann auf anderen Code umgehängt werden, ein Hash nicht. Dependabot hält die Pins aktuell.

```
actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1   # v7.0.1
actions/setup-dotnet@a98b56852c35b8e3190ac28c8c2271da59106c68 # v6.0.0
github/codeql-action@db488ddef3bf6cb639b32c2e9a7c0a7ea8271d28 # v4.37.8
fsfe/reuse-action@676e2d560c9a403aa252096d99fcab3e1132b0f5   # v6.0.0
```

Seit [R11](#r11-ncmake-pflegt-die-workflows) gilt das nur noch für `ci.yml` und `codeql.yml`. Die verwalteten Workflows tragen die Pins, die ihre Vorlage trägt.

Kosten der Umkehr: ein Suchen und Ersetzen, und eine Lieferkette, die sich unter dem Build bewegen kann.

Im Baum vor den Pull Requests ([`ccfc3e6`](https://github.com/ernolf/WinDAV/commit/ccfc3e604d7c7699e79b6e8868d3e46d2f3c6410)).

## R6. Der Copyright-Halter wird ausgeschrieben

Jede `SPDX-FileCopyrightText`-Zeile lautet vollständig:

```
SPDX-FileCopyrightText: 2026 [ernolf] Raphael Gradenwitz <raphael.gradenwitz@googlemail.com>
```

Niemals auf das Handle allein verkürzt. Der GPG-Schlüssel, der die Commits signiert, trägt dieselbe Form.

In den **Build-Metadaten** — `Company`, `Authors`, `Copyright`, die in jeder `.dll` und in `windav.exe` landen — steht der Name ohne die Adresse. Die Adresse steht nur dort, wo SPDX danach fragt.

Angewandt an dreizehn Stellen: elf Dateiköpfe, `REUSE.toml` und `ProductVendor` in `Directory.Build.props`.

**Eine Ausnahme seit [R11](#r11-ncmake-pflegt-die-workflows):** die `.license`-Datei neben der Workflow-Sperre trägt den Namen ohne Adresse. Diese Datei wird von ncmake erzeugt, und eine Korrektur von Hand hielte nur bis zum nächsten Lauf des Updaters.

Kosten der Umkehr: ein Umbenennungs-Commit über jede Datei, dazu ein neuer Schlüssel.

Im Baum vor den Pull Requests ([`573c3c1`](https://github.com/ernolf/WinDAV/commit/573c3c1292cc7c5fdc512b2c49cbe8ba83f16a6d)).

## R7. Ein Prüfschritt für den Copyright-Halter

Die REUSE-Prüfung stellt nur fest, **dass** eine Copyright-Zeile existiert, nicht **welchen Namen** sie trägt — ein verkürzter Halter kommt grün durch. Also bekam `reuse.yml` einen zusätzlichen Schritt, der jede SPDX-Zeile durchsucht und bei allem fehlschlägt, was nicht exakt die Zeichenkette aus [R6](#r6-der-copyright-halter-wird-ausgeschrieben) ist.

Die Zeichenklasse `[T]` im Muster ist das, was den Schritt daran hindert, seine eigene Quellzeile als Verstoß zu finden. Dreimal trocken durchgespielt, bevor er hineinkam: der aktuelle Baum grün, eine simulierte kurze Zeile gefangen, und `reuse.yml` findet nichts außer seinem eigenen korrekten Kopf.

Kosten der Umkehr: keine, und sie wurde tatsächlich vollzogen.

**Abgelöst durch [R11](#r11-ncmake-pflegt-die-workflows).** `reuse.yml` ist ab [#2](https://github.com/ernolf/WinDAV/pull/2) eine verwaltete Datei, und ein handgeschriebener Schritt in einer verwalteten Datei überlebt nur bis zum Lauf des Updaters. Nichts im Repository prüft jetzt noch, *welchen* Namen eine Copyright-Zeile trägt.

Im Baum vor den Pull Requests ([`573c3c1`](https://github.com/ernolf/WinDAV/commit/573c3c1292cc7c5fdc512b2c49cbe8ba83f16a6d)), wieder entfernt in [#2](https://github.com/ernolf/WinDAV/pull/2).

## R8. Issues, Projects und Wiki bleiben vorerst aus

In den Repository-Einstellungen abgeschaltet, um die Oberfläche klein zu halten, solange es nichts hineinzuschreiben gibt.

Ohne Auswirkung auf die Arbeit: Pull Requests lassen sich ohnehin nicht abschalten, Dependabot legt Pull Requests an und keine Issues, und CodeQL-Funde landen unter *Security*.

Kosten der Umkehr: drei Schalter in den Einstellungen.

**Abgelöst am 28.08.2026.** Issues und Wiki sind an und in Gebrauch — elf Labels auf zwei Achsen, fünf Meilensteine nach Lieferergebnis, und dieses Wiki. Projects bleibt aus, und zwar nicht mehr vorläufig: ein Projektboard liegt außerhalb des Repositories, ist standardmäßig privat, und ein leeres Board liest sich von außen wie ein aufgegebenes Vorhaben.

In den Repository-Einstellungen gesetzt; im Baum steht davon nichts.

## R9. Branch-Schutz und PR-Pflicht

Jede Änderung geht durch einen Pull Request; direkte Pushes auf `main` sind blockiert.

Der ausschlaggebende Grund ist die **DCO-App**: sie betrachtet Pull Requests und sonst nichts. Ein direkter Push auf `main` erzeugt keinen Pull Request und damit keine Prüfung — die App sieht dort schlicht nichts. Ohne die Pflicht bliebe als Sign-off-Wächter nur der Hook in `.git/config`, der nicht versioniert ist. Genau diese Lücke soll die App schließen.

Dazu kommt: CI auf einen Push nach `main` läuft **zu spät**. Sie läuft, aber der Commit ist schon drin; wird sie rot, bleibt der kaputte Zustand in der Historie. Bei einem Pull Request wird zuerst das Merge-Ergebnis geprüft. Und der Text eines Pull Requests hat Platz für das *Warum*, für die Alternativen und für das Verworfene — die Commit-Message sagt kurz das *Was*.

Das Ruleset wird unter *Settings ▸ Rules ▸ Rulesets ▸ New ruleset ▸ Import a ruleset* importiert und enthält:

- `deletion` und `non_fast_forward` — `main` kann nicht gelöscht und nicht force-gepusht werden
- `required_signatures` — jeder Commit braucht eine gültige Signatur
- `pull_request` mit `required_approving_review_count: 0` — **wichtig**, denn den eigenen Pull Request kann man nicht freigeben; bei 1 wäre das Repository gegen seinen einzigen Mitwirkenden verriegelt
- `bypass_actors: []` — keine Ausnahmen. Der Eigentümer kann das Ruleset jederzeit deaktivieren, aussperren kann man sich also nicht.

**Bewusst nicht gesetzt:** *Require branches to be up to date before merging*. Es erzwänge vor jedem Merge eine Aktualisierung, und GitHubs Schaltfläche „Update with rebase" erzeugt **unsignierte** Commits, die dann an `required_signatures` scheitern. Ein Rebase gehört auf die lokale Maschine.

Zwei Dinge, die man wissen sollte, beide gefunden und nicht angenommen. Die verlangten Checks heißen nach dem **Job**, nicht nach dem Workflow; die Namen müssen also von einem echten Lauf abgelesen und nicht geraten werden — ein verlangter Check unter falschem Namen wird nie gemeldet und parkt den Pull Request auf ewig auf *Expected — Waiting for status to be reported*. Und GitHub setzt beim Import von sich aus `require_extra_approval_for_unattributed_changes: true`; zusammen mit `required_approving_review_count: 0` ist das ein Kandidat dafür, dass ein Pull Request auf eine Freigabe wartet, die niemand geben kann. Erster Verdacht, falls einer je grundlos hängt.

Kosten der Umkehr: eine Änderung in den Einstellungen, und jede Zusicherung von oben auf einmal.

In den Repository-Einstellungen gesetzt; im Baum steht davon nichts.

## R10. Squash und Merge-Commit, niemals Rebase

`squash` und `merge` sind erlaubt, `rebase` nicht. Welches von beiden, wird pro Pull Request entschieden.

**Squash — für Pull Requests mit einem einzigen Commit.** GitHub signiert den Squash-Commit mit dem eigenen Schlüssel, er ist also `verified`; die eigene GPG-Signatur auf dem Quell-Commit geht dabei verloren. Das ist der akzeptierte Preis. Dafür: ein Pull Request wird auf `main` zu genau **einem** Commit statt zu einem Commit plus Merge-Commit; GitHub schreibt die PR-Nummer in die Message, die Historie verlinkt also mit einem Klick zurück; und der Quell-Commit behält seine eigene Signatur im Pull Request.

**Merge-Commit — für Pull Requests mit mehreren Commits.** Hier wiegt schwerer, dass jeder einzelne Commit unter der **eigenen** Signatur auf `main` ankommt. Ein Squash verschmölze mehrere getrennte Schritte zu einem und ersetzte jede Signatur durch die von GitHub.

**Rebase bleibt aus.** GitHubs Rebase erzeugt unsignierte Commits — bei `required_signatures` genau der Fall, der nicht eintreten darf.

Eine Folge für den PR-Titel: bei einem Squash macht GitHub den **Titel** zur Commit-Message auf `main`. Der Titel selbst muss also Conventional Commits folgen — `feat: read the RFC 4918 properties into typed values`, kein Prosasatz. Ein schön formulierter Titel landete sonst dauerhaft in der Historie und bräche die Konvention genau dort, wo sie zählt.

Zum Vergleich, weil die Frage aufkommt: bei `nextcloud/server` veraltet praktisch jeder Branch binnen Minuten, und sie aktualisieren ihn im Browser ohne Signaturärger. Nachgefragt statt geraten — `gh api repos/nextcloud/server/rules/branches/master` führt `required_signatures` nicht auf. Sie verlangen DCO-Sign-off, keine GPG-Signatur; eine Stichprobe der letzten zwanzig Commits fand neun schlicht unsigniert. Es gibt dort also keinen Kniff zum Abschauen: bei ihnen darf ein Commit unsigniert sein, weshalb der Rebase im Browser gar nicht auffällt.

Kosten der Umkehr: eine Änderung in den Einstellungen; die Historie behält die Form, die sie schon hat.

In den Repository-Einstellungen gesetzt; im Baum steht davon nichts.

## R11. ncmake pflegt die Workflows

Von vornherein so geplant: WinDAV bekommt denselben Aufbau wie NcDavTray. Trotz des Namens ist ncmake nicht auf Nextcloud-Apps beschränkt.

Vier Workflows werden davon verwaltet:

| Workflow | Herkunft | Zweck |
|---|---|---|
| `block-unconventional-commits.yml` | `nextcloud` | PR-Commits gegen Conventional Commits prüfen |
| `branch-cleanup.yml` | `ncmake` | den Head-Branch nach dem Merge löschen |
| `reuse.yml` | `nextcloud` | REUSE-Konformität im Pull Request prüfen |
| `workflow-updater.yml` | `ncmake` | die verwalteten Workflows aktuell halten |

`branch-cleanup.yml` ist das mitreisende Gegenstück zur Repository-Einstellung *Automatically delete head branches*: die Einstellung muss ein Admin pro Repository vornehmen, der Workflow kommt mit dem Repository mit. Die Einstellung bleibt aus, und der Workflow räumt auf.

**Die Vorlage ersetzt das handgeschriebene `reuse.yml`, und der Prüfschritt aus [R7](#r7-ein-prüfschritt-für-den-copyright-halter) geht damit weg.** Das entscheidet der Mechanismus: `.ncmake-workflows.json` hält je verwaltetem Workflow einen Hash, und was abweicht, wird beim nächsten Lauf zurückgesetzt. Ein handgeschriebener Schritt in einer verwalteten Datei hätte also nur bis dahin gehalten. Die Alternative wäre gewesen, `reuse.yml` unverwaltet zu lassen und die Action-Digests auf ewig von Hand zu pflegen — genau die Arbeit, die ncmake abnimmt.

Der Prüfschritt wäre an drei Stellen kollidiert. Zwei davon lösen sich mit ihm auf:

1. **Fremdes Copyright.** `block-unconventional-commits.yml` kommt aus der Organisationsvorlage von Nextcloud und trägt `2024 Nextcloud GmbH and Nextcloud contributors`. Das ist so richtig und braucht jetzt keine Ausnahme.
2. **Ein verkürzter eigener Halter.** ncmake legt neben der erzeugten `.ncmake-workflows.json` eine `.license`-Datei an, weil JSON keinen Platz für einen Kopf hat, und nennt den Halter ohne Adresse. Die Vorkehrung dafür — `wf_lock_copyright` aus `mk/workflows.mk`, gesetzt in einer Datei, die über `-include ncmake.mk` hereinkommt — wird nicht gebraucht; dieses Repository hat kein `ncmake.mk`.
3. **Fehlende Lizenztexte.** Diese Stelle bleibt, unabhängig vom Prüfschritt. Der Bootstrap ist MIT, die erzeugte `.license` ist CC0-1.0, das Repository selbst GPL-3.0-or-later. REUSE will den Text jeder benutzten Lizenz — und meldet eine Lizenz, die **niemand** benutzt, genauso laut. `MIT.txt` und `CC0-1.0.txt` mussten deshalb zusammen mit Makefile und Sperre ankommen.

Eine Nachwirkung für [R9](#r9-branch-schutz-und-pr-pflicht): der verlangte Check aus `reuse.yml` heißt seitdem `reuse-compliance-check` und nicht mehr `Check licence headers`. Die Organisationsvorlage gibt dem Job kein `name:`, also nimmt GitHub den Bezeichner des Jobs.

Jetzt unverwaltet: `ci.yml` und `codeql.yml`.

Kosten der Umkehr: die vier Workflows müssten wieder von Hand gepflegt werden, samt ihrer Action-Digests.

Eingebaut in [#2](https://github.com/ernolf/WinDAV/pull/2): das achtzehnzeilige Bootstrap-`Makefile`, das das gemeinsame Makefile holt, die vier Workflows mit Sperre und `.license`, beide Lizenztexte und drei `.gitignore`-Einträge.

## R12. Kein öffentlicher Text zitiert ein privates Dokument

Ein Issue, ein Pull Request, eine Commit-Nachricht, eine Wiki-Seite und der Quelltext stehen für einen Leser, der das Repository und das Wiki hat und sonst nichts. Die Arbeitsdokumente dieses Projekts liegen auf einer Maschine; ein Verweis auf sie ist ein Verweis ins Dunkle.

Nachlässigkeit war es nicht. Das private Zielsetzungsdokument war lange das Hauptdokument, bevor es eine öffentliche Seite gab, also lag es nahe, daraus zu zitieren — und als das Wiki entstand, hatten sechzehn Stellen das geerbt: acht Issue-Rümpfe und acht Stellen in [Entscheidungen](https://github.com/ernolf/WinDAV/wiki/Entscheidungen). Vier davon lauteten `§4`, `§6.5`, `§10`, und das ist schlimmer als ein toter Verweis: es sieht aus wie ein Zeiger auf einen Abschnitt derselben Seite.

Wo eine Begründung gebraucht wird, tritt ein Link ins Wiki an ihre Stelle. Wo die Begründung nicht veröffentlicht ist, muss der Satz ohne sie tragen — oder der Abschnitt wird veröffentlicht.

Kosten der Umkehr: keine, die der Rede wert wäre. Die Regel kostet einen Link, wo vorher ein Dateiname stand.

Aufgeräumt am 29. August 2026: die acht Issues, die es trugen, von Hand, das Wiki in einem Commit.

## R13. Eine Liste offener Punkte ist ein Wartezimmer, kein Zuhause

Kleinigkeiten, die nebenbei auffallen, sammeln sich in einer Liste, die bei den Arbeitsnotizen liegt, außerhalb des Repositoriums. Sie war auf zwölf Einträge angewachsen, bevor jemand sie als Ganzes angesehen hat, und genau dazu lädt sie ein: eine Liste, die nur wächst, ist keine Liste, sondern ein Berg.

Ein Eintrag verlässt sie in derselben Runde, in der er hineingeschrieben wird, auf genau einem von drei Wegen: sofort erledigt, oder er wird ein Issue, oder er wird ausdrücklich gestrichen und der Grund festgehalten. Was klein genug ist, um liegen zu bleiben, ist klein genug, um entweder gleich gemacht oder weggeworfen zu werden. Die zwölf sind diesen Weg gegangen — neun erledigt, drei gestrichen — und die Liste ist leer.

Kosten der Umkehr: keine. Die Regel fallen zu lassen heißt, den Berg zurückzuholen.

Angewandt am 29. August 2026, zusammen mit [R12](#r12-kein-öffentlicher-text-zitiert-ein-privates-dokument).
