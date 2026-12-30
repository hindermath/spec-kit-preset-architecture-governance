## Architecture Planning Checks

- Confirm whether runtime, hardware, or platform constraints affect MSL
  feasibility, and record the architectural reason if non-MSL is chosen.
- Confirm architecture evidence owners.
- Plan trust-boundary analysis: which boundaries are crossed, which data
  flows are involved, which data classifications apply.
- Plan threat-model updates for new or changed boundaries and data flows
  using `STRIDE`+`CIA`; add `CAPEC` references for the highest-risk paths.
- Plan how Defense in Depth, Least Privilege, Fail-Safe Defaults, and
  Attack Surface Reduction will be realised in this change.
- Plan how authentication, authorisation, logging, and input validation
  will stay implemented as cross-cutting concerns rather than ad hoc.
- Plan secret-store usage (no secrets in code or Git-tracked config).
- Plan Security Architecture Decision Records (S-ADR) for any
  architecturally significant decision in this change.
- Plan `arc42` Section 8 security cross-cutting updates (auth, encryption
  in transit and at rest, input validation, error handling, logging,
  dependencies, deployment).
- Plan security quality attribute scenarios (iSAQB CPSA-F) where
  applicable.
- Plan `Zero Trust` (NIST SP 800-207) applicability evaluation for
  distributed, service-based, cloud-near, or remote-access changes.
- Plan `OWASP SAMM` follow-up actions for long-lived projects.
- Plan `BSI C3A` cloud autonomy applicability evaluation for cloud-service
  selection, cloud operation, managed services, container/artifact hosting,
  or provider-dependent deployments. If C3A is `N/A`, plan the short
  rationale.
- Plan `BSI C5` cloud compliance assurance evaluation for cloud-service
  selection, cloud operation, managed services, container/artifact hosting,
  provider-dependent deployments, or cloud assurance reviews. If C5 is
  `N/A`, plan the short rationale.

## Audit Evidence Planning

- Plan audit-ready Markdown evidence for this Spec-Kit run, including owner, reviewer, evidence path, and standard-specific applicability.
- Plan how each relevant checkpoint will be recorded as `Applicable`, `N/A`, or `Open`.
- Plan concrete evidence updates under the default evidence directory for this preset; do not leave checklist templates unfilled.
- Treat `Open` as temporary: assign an owner, follow-up, and re-evaluation trigger.

## C3A-/C5-Evidence-Vertrag / C3A/C5 evidence contract

DE: Bei anwendbarem C3A alle 30 Gruppen aus `c3a-criteria-catalog` v1.0
sichtbar halten; je ausgewaehltem C-/AC-Identifier Evidence und Variante mit
Begruendung erfassen. SI ist Erlaeuterung, kein bestandener Kontrollpunkt.
N/A braucht Begruendung; Open braucht Grund, Owner, Aktion und Wiedervorlage.
Providerbehauptungen von unabhaengiger Pruefung und Kundenpflichten trennen.
C5 Typ 1 ist zeitpunktbezogen und kein Wirksamkeitsnachweis ueber einen
Zeitraum. Typ 2 braucht Pruefzeitraum und Wirksamkeitsbewertung; Unknown bleibt
eine offene Luecke. C5 erfuellt C3A nicht automatisch. Keine Evidence erfinden,
kein Audit oder Zertifikat behaupten und historische Nachweise nicht umschreiben.

EN: For applicable C3A, retain all 30 groups from `c3a-criteria-catalog` v1.0;
record exact selected C/AC IDs, variant rationale and attributable evidence.
SI informs interpretation, not another passed control. N/A requires rationale;
Open requires reason, owner, action and reevaluation. Distinguish provider
claims, independent review and customer responsibilities. C5 Type 1 is
point-in-time assurance, not sustained operating effectiveness. Type 2 requires
audit period and effectiveness assessment; Unknown remains an open gap.
C5 does not automatically satisfy C3A. Do not fabricate evidence, claim an
audit/certification or rewrite historical records.

## Datenschutz und regulatorische Architektur / Privacy and regulatory architecture

DE: Die projektspezifische Anwendbarkeit von DS-GVO, KI-VO, CRA, NIS2 und
DORA wird durch Security-Evidence gefuehrt; hier keine zweite Rechtsentscheidung
erfinden. Bei installiertem Security-Preset dessen Detailvorlagen nutzen,
sonst gleichwertige projektgefuehrte Nachweise verlinken. Beispielprogramm,
Entwicklungswerkzeuge und Organisation getrennt betrachten; AI-SBOM: N/A
und Ausbildungszweck sind keine allgemeine regulatorische Ausnahme.
Privacy by Design/Default: Datenminimierung, Zweck, Empfaenger, Regionen,
Speicherbegrenzung, Loeschung und Betroffenenrechte in Datenfluessen abbilden.
KI-Tool-/Produktgrenzen, Prompt-, Logging- und Telemetriepfade pruefen.
NIS2-/DORA-relevante Dienstleisterabhaengigkeit, getestete Wiederherstellung,
Verfuegbarkeit, Konzentrationsrisiko und Exit-Faehigkeit rollenbezogen planen.
C3A/C5-Nachweise ersetzen keinen Datenschutz-, NIS2- oder DORA-Nachweis.
EN: Project Security evidence owns GDPR, AI Act, CRA, NIS2 and DORA
applicability; do not create a competing legal decision. Use Security detail
templates when installed, otherwise equivalent project-owned records.
Assess sample product, development tools and organisation separately;
AI-SBOM: N/A and education are not blanket regulatory exemptions.
Map privacy by design/default, minimisation, purpose, recipients, regions,
retention, deletion and subject rights to data flows. Review AI/tool boundaries
and prompt/log/telemetry paths. Plan role-specific supplier dependencies,
tested recovery, availability, concentration risk and exit capability for
NIS2/DORA-related scope. C3A/C5 evidence does not replace regulatory evidence.

- Applicability record / exact scope / owner / review date:
- Personal-data inventory / synthetic-data decision:
- Data flow / purpose / trust boundary / receiver / region:
- Retention / deletion / defaults / subject-rights interface:
- AI/tool usage boundary / prompt and logging safeguards:
- Supplier dependency / tested recovery / exit / concentration risk:
- Legal Open finding / qualified reviewer / next action / due date:

## Dateien und Zuständigkeit / Files and ownership

DE: Ordne in der Architekturplanung jedem Pfad eine Rolle zu. Unveränderliche Vorgänger
erhalten Quelle, Prüfsumme und Verbraucher. Für gemeinsam gepflegte Dateien benenne einen
Schreiber pro Zeitfenster, Leser, Sperre und Freigabepunkt. Trenne erzeugte Ausgaben von
Quellen. Prüfe die Bindung vor Start und Übergabe. Abweichungen erfordern einen neuen
abgestimmten Stand und eine Prüfung der abhängigen Komponenten.

EN: Classify each path during architecture planning. Record source, digest and consumers for
immutable predecessors. For shared files identify one writer per interval, readers, lock and
release point. Distinguish generated outputs from sources. Verify bindings before start and
handoff. Drift requires a newly agreed baseline and checks of dependent components.
