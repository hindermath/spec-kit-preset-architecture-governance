# Architecture Governance – Anleitung

<!-- current-package: 0.6.6 -->

[English](user-guide.EN.md) · [Technische Referenz](../README.md)

**v0.6.6** · [Veröffentlichung](https://github.com/hindermath/spec-kit-preset-architecture-governance/releases/tag/v0.6.6) · [Versionshinweise v0.6.6](release-0.6.6-validation.md) · [Früherer Nachweis v0.6.4](release-0.6.4-validation.md)

[Start](#start) · [Beispiel](#example) · [Begriffe](#terms) · [Rollen](#routing) · [Fehlerhilfe](#help) · [Quellen](#references)

<a id="start"></a>

## Erste Schritte

Beschreibe, wie die Teile eines Systems zusammenarbeiten und warum du sie so verbindest.

Ab dem ersten Ausbildungsjahr in allen vier IHK-IT-Berufen. Du brauchst keine Erfahrung mit Spec Kit. Ein Preset ergänzt dein Projekt um Vorlagen oder Regeln.

Für Fachinformatiker*innen (Anwendungsentwicklung, Systemintegration, Daten- und Prozessanalyse, Digitale Vernetzung), IT-System-Elektroniker*innen sowie Kaufleute für IT-System-Management und für Digitalisierungsmanagement.

Öffne den Hauptordner des mit Spec Kit eingerichteten Zielprojekts. Dort liegt `.specify`. Prüfe den Ordner mit `Get-Location` in PowerShell 7 oder `pwd` in Bash.

Prüfe zuerst die Installation mit den folgenden beiden Terminalbefehlen. Falls das Preset fehlt, lies die [Installationshinweise](../README.md#preset-start).

~~~text
specify preset info architecture-governance
specify preset resolve threat-model-template
~~~

`info` soll `architecture-governance` in Version v0.6.6 zeigen. `resolve` zeigt, aus welcher Quelle die Vorlage stammt. Prüfe diese Quelle vor der Nutzung. Bei Abweichungen kläre zuerst das Projektprofil.

<a id="example"></a>

## Praxisbeispiel

Ein Scanner sendet Artikelnummern an das Lager. Beschreibe den Weg vom Gerät bis zum Speicher. Markiere, wo das System fremde Daten prüft. Begründe die Entscheidung und nenne eine Alternative.

Beschreibe, welche Daten das Gerät sendet. Wo kommen sie von außerhalb des Systems?

Beispiel für den Chat mit deinem KI-Assistenten. Ersetze Beispielpfade und nutze nur freigegebene Daten.

~~~text
Nutze threat-model-template und adr-template. Plane docs/security/threat-model.md und einen Security-ADR mit Alternativen und Prüfaufgaben. Kein abgeschlossenes Review behaupten.
~~~

**Ergebnis prüfen**

Zeige den Weg der Daten, mögliche Gefahren und die Gründe für die Entscheidung. Verweise bei Fragen zum Cloud-Betrieb auf die Belege im Projekt.

Besprich offene Fragen. Hole vor Änderungen oder einer Lieferung die nötige Freigabe ein.

<a id="terms"></a>

## Begriffe und Nachweise

- **S-ADR:** Security Architecture Decision Record: dokumentierte Sicherheitsentscheidung mit Alternativen und Folgen.
- **Zero Trust:** Zugriffe nicht allein wegen ihres Netzes vertrauen; Identität, Rechte und Kontext prüfen.
- **Cloud-Assurance:** Nachvollziehbare Prüfung von Anbieter- und Kundenpflichten; kein automatisches Zertifikat.

Eine Prüfsumme (Hash) hilft dir, Änderungen an einer Datei zu erkennen. Bewahre die ursprünglichen Belege auf. Wo diese Kürzel vorkommen, bedeutet `Applicable` „betrifft uns“, `N/A` „trifft aus diesem Grund nicht zu“ und `Open` „noch zu klären“. Halte bei offenen Fragen Zuständigkeit und nächsten Schritt fest.

<a id="routing"></a>

## Befehle und Rollen

Die Rolle beschreibt die Art der Aufgabe. Die Tabelle zeigt die Zuordnung in [model-routing.json](../model-routing.json).

| Befehl | Rolle |
|---|---|
| `speckit.specify` | `frontier-reasoning` |
| `speckit.plan` | `frontier-reasoning` |
| `speckit.tasks` | `frontier-reasoning` |

Die Installation wechselt kein Modell. Treffen mehrere Vorgaben zusammen, beachtet der autonome Ablauf die stärkste erforderliche Rolle. Die Priorität regelt die Reihenfolge der Vorlagen. Auch ein reiner Zugriffstest kann Kontingent verbrauchen und braucht eine eigene Freigabe.

<a id="help"></a>

## Fehlerhilfe

Ist unklar, wer den Dienst betreibt, halte die Frage offen. Für die allgemeine Architektur hilft das iSAQB-Preset. Prüfe Sicherheitsfragen getrennt.

Fehlt ein Befehl, vergleiche die installierte Version mit der Paketbeschreibung. Frage bei Unklarheiten deine Betreuung. Lass die Prüfungen eingeschaltet.

Ziele sind verständliche Sprache auf CEFR B2 und die anwendbaren Kriterien der WCAG 2.2 AA. Prüfe die Tastaturbedienung und die Ausgabe mit einem Vorleseprogramm. Halte fest, was du noch nicht testen konntest.

<a id="references"></a>

## Quellen und Vorlagen

- [`threat-model-template`](../templates/threat-model-template.md)
- [`adr-template`](../templates/adr-template.md)
- [`arc42-security-template`](../templates/arc42-security-template.md)
- [`security-quality-scenarios-template`](../templates/security-quality-scenarios-template.md)
- [`zero-trust-applicability-template`](../templates/zero-trust-applicability-template.md)
- [`samm-assessment-template`](../templates/samm-assessment-template.md)
- [`cloud-autonomy-applicability-template`](../templates/cloud-autonomy-applicability-template.md)
- [`c3a-criteria-catalog`](../templates/c3a-criteria-catalog.json)
- [`cloud-compliance-assurance-template`](../templates/cloud-compliance-assurance-template.md)

Wähle die Vorlage, die du für deine Aufgabe brauchst. Nutze vorhandene Belege, wenn sie passen. JSON-Feldnamen bleiben technische Bezeichner, keine zu übersetzenden Schlüssel.

- [Manifest und Voraussetzungen](../preset.yml)
- [Zuordnung der Befehle zu Rollen](../model-routing.json)
- [Dokumentationsumfang, Sichtung und Prüfgrenzen](documentation-closeout.md)
