# RFC 5545 VEVENT Property Dependency Graph

RFC 5545 (iCalendar), RFC 7986 (extensions), and RFC 6047 (iMIP) define property interaction rules in prose, scattered across hundreds of pages of MUST/SHOULD language. To our knowledge, no published, standalone representation of these rules exists in a form suitable for machine consumption. This document extracts them into a formal dependency graph for VEVENT components, expressed as a YAML specification that enables programmatic use by calendar libraries and merge engines. The YAML is a specification, not a turnkey artifact — a reference parser, test suite, and JSON equivalent are needed before it can be called machine-readable in the operational sense (see Future Work). The document also classifies properties by merge safety and presents evidence that this formalization would prevent a class of bugs found across 17 calendar projects spanning 8 programming languages (JavaScript, Python, C, Java, PHP, Kotlin, C#, Vala).

**Audience note.** This document serves three audiences. CalDAV implementors need the YAML graph and merge safety classification (sections: The Dependency Graph, Machine-Readable Format). Academic reviewers need the formalization claim and empirical evidence (sections: Contributions, Evidence, Related Work). IETF reviewers need protocol-level correctness and test vectors (sections: The Dependency Graph, Machine-Readable Format; test vectors are future work). The Repository Structure section is project-specific context for the GitHub publication; a formal publication would omit it.

**Scope.** This graph covers VEVENT properties only. VTODO and VJOURNAL have different dependency structures (e.g., the Tasks draft removes the VTODO DURATION→DTSTART requirement). Extension to other component types is future work. The primary contribution is the merge safety classification for property-level conflict resolution. Parse-time and edit-time validation are secondary applications; a lenient parser (Postel's law) may interpret the same edges differently than a strict editor. Single-property cardinality constraints (e.g., DTSTART is REQUIRED, DTEND is OPTIONAL) are not modeled here; they are assumed to be validated separately. Value-level constraints (e.g., DTEND datetime must be ≥ DTSTART datetime) are also not modeled; this graph captures structural and type-level dependencies only. A future version could add a `value_constraint` edge type for ordering and range checks.

**Merge unit.** CalDAV resources can contain multiple VEVENTs sharing a UID: one master and zero or more exception VEVENTs (each identified by RECURRENCE-ID). This graph models properties within a single VEVENT, but three edges — RECURRENCE-ID → RRULE, RECURRENCE-ID → RDATE, and EXDATE (on the master) vs. RECURRENCE-ID (on an exception) — are cross-VEVENT dependencies. The RECURRENCE-ID on an exception VEVENT references the recurrence set defined by the master VEVENT's RRULE and RDATE. Similarly, an EXDATE on the master and an exception VEVENT for the same date produce conflicting signals (the occurrence is both excluded and replaced). A merge engine consuming this graph MUST operate on the full UID group (all VEVENTs sharing a UID), not individual VEVENTs in isolation. Edges marked `cross_vevent: true` in the YAML require this UID-group scope.

**Property coverage.** The graph includes all VEVENT properties with non-trivial inter-property dependencies, plus commonly-edited safe properties. RFC 5545 §3.6.1 defines additional VEVENT properties with no inter-property dependencies and straightforward merge semantics that are omitted for brevity: ATTACH, COMMENT, CONTACT, RELATED-TO, and RESOURCES are all safe/set/union. RELATED-TO has inter-VEVENT implications (parent/child event relationships) but no intra-VEVENT property dependencies.

## Problem

CalDAV (RFC 4791) treats calendar resources as opaque blobs. Clients PUT entire iCalendar objects; servers use ETags for conflict detection. When two clients modify the same event, the only options are whole-event replacement (SERVER_WINS, LOCAL_WINS) or manual resolution. Property-level merge is not part of the protocol.

The barrier to property-level merge is not algorithmic. Three-way merge for structured data is well understood [Lindholm 2004, Kleppmann 2017]. The barrier is that RFC 5545 property dependencies are implicit: changing DTSTART can invalidate RRULE expansion, EXDATE membership, and VALARM trigger offsets, but this is expressed only in prose across separate RFC sections. Without a formal model of which properties depend on which, a merge engine cannot determine whether two concurrent edits are safe to combine.

## The Dependency Graph

### Edge Type Definitions

The graph uses six edge types with formally defined semantics:

| Edge Type | Meaning | Example |
|---|---|---|
| **depends_on** | B's interpretation requires A's value. Changing A makes B's cached result stale, but B's stored value remains syntactically valid. | RRULE depends_on DTSTART: changing DTSTART produces different expansion results, but the RRULE string itself is unchanged. |
| **derived_from** | B's value was computed from A at creation time. A can change afterward without requiring B to update. | RECURRENCE-ID derived_from DTSTART: the value was set from the original DTSTART when the exception was created. |
| **requires** | A requires B to be present. A without B is a protocol violation. | ATTENDEE requires ORGANIZER (§3.6.1, §3.8.4.1). |
| **mutually_exclusive_with** | A and B cannot both be present on the same VEVENT. | DTEND mutually_exclusive_with DURATION (§3.6.1). |
| **type_consistency** | A and B must use the same value type (DATE or DATE-TIME). | DTSTART, EXDATE must match (§3.8.5.1). |
| **computes_with** | A and B are used together in computation. Neither needs updating when the other changes. | DTSTART computes_with DURATION: the implied end shifts automatically. |

Each edge carries a **strength** indicating the RFC conformance level:

| Strength | Meaning |
|---|---|
| **must** | RFC MUST/MUST NOT requirement. Violation is a protocol error. |
| **should** | RFC SHOULD/SHOULD NOT recommendation. Violation is suboptimal but conformant. |
| **advisory** | Not a conformance requirement. Useful for warnings (e.g., EXDATE for a date not in the recurrence set is a no-op, not a violation). |
| **informational** | Annotation only. Describes a computational relationship, not a conformance constraint. Used for computes_with and derived_from edges. |

**Sub-component note.** VALARM is a component nested inside VEVENT, not a VEVENT property. TRIGGER, ACTION, and DESCRIPTION are properties of VALARM. This graph models VALARM at the VEVENT level for simplicity, capturing only the dependency between VALARM TRIGGER and DTSTART/DTEND. A complete model would treat each VALARM instance as a separate sub-graph with its own internal dependencies (e.g., ACTION=EMAIL requires ATTENDEE and DESCRIPTION within the VALARM). Multi-alarm merge requires set-level operations (union of VALARM instances), not property-level merge.

**Multi-valued properties.** EXDATE, RDATE, CATEGORIES, and ATTENDEE can hold multiple values. The merge safety classification determines whether a property can be independently merged with edits to *other* properties, but does not specify how to merge concurrent edits to the *same* multi-valued property. The YAML includes a `cardinality` field (scalar or set) and a `merge_op` field for set properties to address this.

### Property Dependencies

| Source | Target | Edge Type | Strength | RFC | Reason |
|---|---|---|---|---|---|
| RRULE | DTSTART | depends_on | must | 5545 §3.8.5.3 | Recurrence expansion uses DTSTART day-of-week, month, etc. for BY* rules |
| EXDATE | DTSTART | type_consistency | must | 5545 §3.8.5.1 | EXDATE value type must match DTSTART type |
| EXDATE | RRULE | depends_on | advisory | 5545 §3.8.5.1 | The authors interpret §3.8.5.1 ("limits the recurrence set") as meaning an EXDATE for a date not in the recurrence set is a no-op, not a violation. The RFC does not state this explicitly. Useful as a warning after RRULE changes. |
| RDATE | DTSTART | type_consistency | must | 5545 §3.8.5.2 | RDATE value type must match DTSTART |
| VALARM TRIGGER | DTSTART | depends_on | must | 5545 §3.8.6.3 | Relative triggers offset from DTSTART when RELATED=START (default). Conditional: only affects alarms where RELATED=START or RELATED is absent. |
| VALARM TRIGGER | DTEND | depends_on | must | 5545 §3.8.6.3 | RELATED=END triggers offset from DTEND. Conditional: only affects alarms where RELATED=END. When DTEND is absent, the effective end is DTSTART+DURATION. |
| VALARM TRIGGER | DURATION | depends_on | must | 5545 §3.8.6.3 | When DTEND is absent, RELATED=END triggers offset from the effective end (DTSTART+DURATION). Changing DURATION shifts the trigger. Conditional: only when RELATED=END and DTEND is absent. |
| RECURRENCE-ID | DTSTART | derived_from | informational | 5545 §3.8.4.4 | Value was computed from the original DTSTART at creation time. Changing master DTSTART does not require updating RECURRENCE-ID; it still identifies the same original occurrence slot. |
| RECURRENCE-ID | RRULE | depends_on | must | 5545 §3.8.4.4 | Value MUST be an instance in the recurrence set. If RRULE changes such that RECURRENCE-ID no longer matches an instance, the exception is semantically orphaned. Since RECURRENCE-ID is immutable, the only action is to flag the violation, not attempt in-place repair. |
| RECURRENCE-ID | RDATE | depends_on | must | 5545 §3.8.4.4 | Same constraint as RRULE: the recurrence set includes RDATE-generated occurrences (§3.8.5). If an RDATE is removed, a RECURRENCE-ID referencing that occurrence is orphaned. |
| ATTENDEE | ORGANIZER | requires | must | 5545 §3.6.1, §3.8.4.1 | ATTENDEE requires ORGANIZER to be present. §3.6.1 groups them in the scheduling context; §3.8.4.1 describes ORGANIZER as used "in conjunction with" ATTENDEE. |
| DTEND | DURATION | mutually_exclusive_with | must | 5545 §3.6.1 | Exactly one allowed on a VEVENT |
| DTSTART | DURATION | computes_with | informational | 5545 §3.8.2.5 | DTSTART + DURATION computes effective end. Changing DTSTART does not require updating DURATION; the implied end shifts automatically. |
| DURATION | DTSTART | depends_on | must | 5545 §3.8.2.5 | If DTSTART is DATE (all-day), DURATION MUST be dur-day or dur-week (P1D, P2W), not time granularity (PT1H). Changing DTSTART from DATE-TIME to DATE requires validating DURATION format. |

Note: TZID is a property parameter (§3.2.19), not a property. Changing the TZID parameter on DTSTART is changing the DTSTART value itself. All timezone-aware datetime properties on a VEVENT SHOULD use the same TZID, but RFC 5545 does not require it (EXDATE and RDATE may use different timezones).

Note: All edges in the table above derive from RFC 5545. The ATTENDEE/SEQUENCE relationship (RFC 5546 §2.1.4: changing ATTENDEE requires incrementing SEQUENCE) is captured by SEQUENCE's `significant_properties` mechanism rather than an explicit edge, because the dependency direction is SEQUENCE depends on ATTENDEE, and SEQUENCE is classified as `always_update`.

Note: METHOD is a VCALENDAR-level property that appears only in iTIP messages (RFC 6047), not in stored calendar objects. STATUS:CANCELLED is valid without METHOD in a stored VEVENT. iTIP-specific dependencies (STATUS→METHOD, ORGANIZER→METHOD) are out of scope for this per-VEVENT graph.

### Mutual Exclusivity

| Property A | Property B | RFC Section | Constraint |
|---|---|---|---|
| DTEND | DURATION | 3.6.1 | At most one of these on a VEVENT (both are optional, but they MUST NOT both be present) |
| COUNT | UNTIL | 3.3.10 | At most one of these in an RRULE (both are optional, but they MUST NOT both appear in the same recur value) |
| DATE value type | DATE-TIME value type | 3.8.2.4 | All-day events use DATE; timed events use DATE-TIME |

### Type Consistency

| Properties | Constraint | RFC Section |
|---|---|---|
| DTSTART, DTEND | Must be same value type (DATE or DATE-TIME) | 3.6.1 |
| DTSTART, EXDATE | EXDATE value type must match DTSTART | 3.8.5.1 |
| DTSTART, RDATE | RDATE value type must match DTSTART | 3.8.5.2 |
| DTSTART, UNTIL | If DTSTART is DATE, UNTIL must be DATE | 3.3.10 |

Note: DURATION is always a duration value type (e.g., PT1H) regardless of whether DTSTART is DATE or DATE-TIME. It is not subject to type consistency constraints.

### Merge Safety Classification

Given two concurrent edits to the same event (local and remote), can a property be independently merged?

**Safe (no cross-property dependencies).** These properties are semantically independent of other properties. If local changes SUMMARY and remote changes LOCATION, both edits can be kept without conflict. If both clients edit the same safe property (e.g., both change SUMMARY), standard text-level conflict resolution applies.

- SUMMARY, DESCRIPTION, LOCATION, URL, GEO, PRIORITY
- CATEGORIES, COLOR (RFC 7986)
- CLASS, TRANSP
- STATUS: structurally safe (no cross-property dependencies in stored calendar objects), but semantically hazardous to auto-merge. Auto-merging STATUS:CANCELLED with a concurrent SUMMARY edit produces a cancelled event with a new title. A merge engine SHOULD surface STATUS:CANCELLED as a manual-resolution candidate. See `merge_advisory` in YAML.

**Dependent (requires graph validation).** These can sometimes be merged, but the dependency graph must be checked first to confirm no constraint is violated.

- DTSTART: check RRULE expansion, EXDATE type consistency, VALARM trigger offsets
- DTEND: check DURATION mutual exclusivity
- DURATION: check DTEND mutual exclusivity; check format matches DTSTART type (dur-day/dur-week if DATE)
- RRULE: check that DTSTART is present (depends_on)
- EXDATE: check type consistency with DTSTART (must); check membership in recurrence set (advisory); check for corresponding exception VEVENTs on the same date before union (cross-VEVENT)
- RDATE: check type consistency with DTSTART
- VALARM TRIGGER: check that DTSTART (RELATED=START) or DTEND/DURATION (RELATED=END) exists. Dependency is conditional on each alarm's RELATED parameter; only RELATED=END alarms are affected by DTEND/DURATION changes.

**Scheduling (requires iTIP workflow).** When CalDAV Scheduling (RFC 6638) is active, these properties have side effects beyond the local event. Modifying them triggers scheduling messages per RFC 6047. They cannot be auto-merged. On servers without RFC 6638 (Radicale, Baikal, Stalwart), ATTENDEE and ORGANIZER are stored data with no side effects; in that context, ATTENDEE is dependent (requires ORGANIZER) and ORGANIZER is also dependent (ATTENDEE's requires edge still applies — removing ORGANIZER while ATTENDEEs are present is a protocol violation regardless of scheduling support).

- ATTENDEE: triggers iTIP REQUEST/REPLY/CANCEL (when RFC 6638 is active)
- ORGANIZER: triggers iTIP delegation (when RFC 6638 is active)
- REQUEST-STATUS: scheduling response, not user-editable

**Immutable (set once within a VEVENT instance):**
- UID: identifies the event. Two VEVENTs with the same UID are candidates for merge; two with different UIDs are distinct events. MUST NOT change after initial creation (§3.8.4.7).
- CREATED: set at creation time, never updated (§3.8.7.1).
- RECURRENCE-ID: set when an exception VEVENT is created. Identifies which occurrence of the master series was modified. The value was derived from the original DTSTART at creation time. Changing the master's DTSTART does not require updating RECURRENCE-ID on existing exceptions; the RECURRENCE-ID still identifies the same original occurrence slot. A client may delete an exception VEVENT and create a new one with a different RECURRENCE-ID, but the value is immutable within a single VEVENT instance. **RANGE parameter (§3.8.4.4):** This graph models RECURRENCE-ID as identifying a single occurrence. When `RANGE=THISANDFUTURE` is present, the exception applies to the identified occurrence and all subsequent occurrences, creating a stronger dependency on the recurrence set: RRULE changes can alter which occurrences the exception covers. THISANDFUTURE is rarely implemented (Apple Calendar Server supports it; most servers ignore it) but is a conformant RFC 5545 feature.

**Auto-updated on any edit:**
- SEQUENCE: increment on any significant property change (change to dependent or scheduling properties). Merge rule depends on context: if only one side changed significant properties, preserve that side's SEQUENCE. If both sides changed significant properties, MAX(local, remote) + 1. If neither changed significant properties, MAX(local, remote). A blind MAX+1 on every merge causes the escalation loop documented in Outlook CalDAV Sync #463.
- DTSTAMP: set to current UTC time
- LAST-MODIFIED: set to current UTC time

---

## Machine-Readable Format (YAML)

```yaml
# rfc5545-deps.yaml
version: "1.0"
scope: VEVENT  # VTODO and VJOURNAL have different dependency structures

spec_references:
  - "RFC 5545 (iCalendar)"
  - "RFC 7986 (iCalendar Extensions)"
  - "RFC 5546 (iTIP)"
  - "RFC 6047 (iMIP)"
  - "RFC 6638 (CalDAV Scheduling)"

# --- Edge types ---
# All inter-property edges use {target, strength} object format.
#
# depends_on:             B's interpretation requires A. Changing A makes B's cached
#                         result stale, but B's stored value is still syntactically valid.
# derived_from:           B's value was computed from A at creation time. A can change
#                         afterward without requiring B to update.
# requires:               A requires B to be present. A without B is a protocol violation.
# mutually_exclusive_with: A and B MUST NOT both be present.
# type_consistency:       A and B must use the same value type (DATE or DATE-TIME).
# computes_with:          A and B are used together in computation. Neither needs updating
#                         when the other changes.
#
# Convention: type_consistency edges are listed on the property whose type is authoritative
# (typically DTSTART). The relationship is symmetric — DTSTART type_consistency EXDATE
# implies EXDATE type_consistency DTSTART — but the edge is listed only once to avoid
# redundancy. Consumers should treat type_consistency as bidirectional.
#
# Note: VALARM is a sub-component, not a property. Its edges are modeled here for
# merge safety purposes, but a full VALARM merge requires set-level comparison of
# sub-components (add/remove/modify individual alarms), not scalar property diffing.
#
# Note: Multi-valued properties (EXDATE, RDATE, CATEGORIES, ATTENDEE) hold sets of
# values. Merging them requires set-level operations (union, intersection, or conflict
# detection), not scalar replacement. The cardinality and merge_op fields capture this.
#
# --- Strength ---
# must:          RFC MUST/MUST NOT. Violation is a protocol error.
# should:        RFC SHOULD/SHOULD NOT. Violation is suboptimal but conformant.
# advisory:      Not a conformance requirement. Useful for warnings.
# informational: Documents a relationship. No conformance or warning implication.
#
# --- merge_safety ---
# safe:          No cross-property dependencies. Independent merge is always valid.
# dependent:     Can be merged if graph validation passes.
# scheduling:    Requires iTIP workflow (RFC 6638). Cannot be auto-merged.
#                On servers without RFC 6638, see scheduling_fallback.
# immutable:     Set once within a VEVENT instance. Never changed afterward.
# always_update: Automatically set on any edit. Not user-controlled.
#
# --- cardinality ---
# scalar:  Single value. Concurrent edits conflict (last-writer-wins or manual).
# set:     Multiple values. merge_op determines how concurrent edits combine.
#
# --- merge_op (only for cardinality: set) ---
# union:    Merge by taking the union of both sides. Safe for additive changes.
#           CAUTION: EXDATE union requires checking for exception VEVENTs on the
#           same date (cross-VEVENT interaction). See EXDATE comments below.
# conflict: Concurrent set modifications require manual resolution.
#
# --- merge_advisory (optional, free text) ---
# Warnings about user-intent conflicts that are not protocol violations but
# are likely to produce semantically undesirable results. A merge engine
# SHOULD surface these as manual-resolution candidates.
#
# --- cross_vevent (optional, boolean) ---
# true:     The edge crosses VEVENT boundaries within a UID group. The source
#           property is on an exception VEVENT; the target is on the master VEVENT
#           (or vice versa). A merge engine MUST resolve these edges across the
#           full set of VEVENTs sharing a UID, not within a single VEVENT.
#           Currently applies to: RECURRENCE-ID → RRULE, RECURRENCE-ID → RDATE,
#           RECURRENCE-ID → DTSTART, and the EXDATE↔RECURRENCE-ID interaction.
#
# --- Vendor extensions ---
# X-properties (vendor extensions) are not modeled. Implementors may add
# extension-specific edges following the same format. For example:
#   X-APPLE-DEFAULT-ALARM:
#     cardinality: scalar
#     depends_on:
#       - target: VALARM
#         strength: advisory
#     merge_safety: safe

properties:
  # --- Identity and lifecycle (immutable) ---

  UID:
    cardinality: scalar
    # UID identifies the event. Two VEVENTs with the same UID are candidates for
    # merge; two VEVENTs with different UIDs are distinct events. UID is the
    # precondition for the entire merge operation.
    merge_safety: immutable  # §3.8.4.7: MUST NOT change after initial creation

  CREATED:
    cardinality: scalar
    merge_safety: immutable  # §3.8.7.1: set at creation, never updated

  # --- Properties with inter-property dependencies ---

  DTSTART:
    cardinality: scalar
    type_consistency:
      - target: DTEND
        strength: must     # §3.6.1
      - target: EXDATE
        strength: must     # §3.8.5.1
      - target: RDATE
        strength: must     # §3.8.5.2
      - target: UNTIL
        strength: must     # §3.3.10
    computes_with:
      - target: DURATION
        strength: informational  # DTSTART + DURATION implies DTEND; DURATION stays unchanged
    merge_safety: dependent

  DTEND:
    cardinality: scalar
    mutually_exclusive_with:
      - target: DURATION
        strength: must     # §3.6.1
    type_consistency:
      - target: DTSTART
        strength: must
    merge_safety: dependent

  DURATION:
    cardinality: scalar
    mutually_exclusive_with:
      - target: DTEND
        strength: must     # §3.6.1
    depends_on:
      - target: DTSTART
        strength: must     # §3.8.2.5: if DTSTART is DATE, DURATION must be dur-day or
                           # dur-week (P1D, P2W), not time granularity (PT1H, PT30M).
    merge_safety: dependent

  RRULE:
    cardinality: scalar    # RFC 5545 §3.6.1 says SHOULD NOT occur more than once (not
                           # MUST NOT). Multiple RRULEs are conformant but rare. This graph
                           # models the common single-RRULE case. Implementations encountering
                           # multiple RRULEs should treat them as a set with union semantics
                           # (§3.8.5: recurrence set is the union of all RRULE expansions).
    depends_on:
      - target: DTSTART
        strength: must     # §3.8.5.3: expansion uses DTSTART for BY* rules
    internal_constraints:   # Within RRULE value, not inter-property edges. This field is
                           # specific to RRULE and captures intra-value mutual exclusivity
                           # that cannot be expressed as inter-property edges.
      - params: [COUNT, UNTIL]
        rule: mutually_exclusive
        strength: must     # §3.3.10: MUST NOT both appear in same recur value
    merge_safety: dependent

  EXDATE:
    cardinality: set
    merge_op: union        # Additive ONLY when no exception VEVENT exists for the same
                           # date. MUST check for corresponding exception VEVENTs before
                           # applying union. See EXDATE entry in prose Merge Safety
                           # Classification and cross_vevent note on RECURRENCE-ID.
    depends_on:
      - target: RRULE
        strength: advisory # Authors' interpretation: an EXDATE for a date not in the
                           # recurrence set is a no-op, not a violation (§3.8.5.1 says
                           # "limits the recurrence set" but does not address no-ops
                           # explicitly). Useful as a warning after RRULE changes.
    type_consistency:
      - target: DTSTART
        strength: must     # §3.8.5.1
    merge_safety: dependent

  RDATE:
    cardinality: set
    merge_op: union        # Adding recurrence dates is additive. Note: if local adds an
                           # RDATE and remote concurrently adds an EXDATE for the same date,
                           # union of both produces a structurally valid result (§3.8.5:
                           # recurrence set = (RRULE ∪ RDATE) - EXDATE, so EXDATE wins),
                           # but the RDATE-adding user's intent is silently overridden.
                           # A merge engine MAY surface this as a warning.
    # RDATE is independent of RRULE. The recurrence set is the union of RRULE and RDATE
    # expansions (§3.8.5). Overlap is allowed; deduplication is a consumer concern.
    type_consistency:
      - target: DTSTART
        strength: must     # §3.8.5.2
    merge_safety: dependent

  VALARM:
    cardinality: set       # A VEVENT may contain multiple VALARMs
    merge_op: conflict     # Set-level merge of sub-components; not a simple union
    depends_on:
      - target: DTSTART
        strength: must     # §3.8.6.3: RELATED=START (default) triggers offset from DTSTART.
                           # Conditional: only alarms where RELATED=START or RELATED absent.
      - target: DTEND
        strength: must     # §3.8.6.3: RELATED=END triggers offset from DTEND.
                           # Conditional: only alarms where RELATED=END.
      - target: DURATION
        strength: must     # §3.8.6.3: when DTEND is absent, RELATED=END uses the effective
                           # end (DTSTART+DURATION). Conditional: only when RELATED=END and
                           # DTEND is absent.
    # Design note: The YAML format deliberately omits conditional edge syntax. Adding a
    # `condition` field would increase schema complexity for a single use case (VALARM
    # TRIGGER). Instead, a merge engine should inspect each VALARM's TRIGGER RELATED
    # parameter to determine which dependency applies. Unconditionally flagging all
    # VALARMs when DTEND changes produces false positive conflicts for RELATED=START
    # alarms (and vice versa). See Future Work for design options if more conditional
    # edges emerge.
    merge_safety: dependent

  RECURRENCE-ID:
    cardinality: scalar
    cross_vevent: true       # RECURRENCE-ID lives on an exception VEVENT; RRULE and RDATE
                             # live on the master VEVENT. The merge engine must operate on
                             # the full UID group (all VEVENTs sharing a UID).
    derived_from:
      - target: DTSTART
        strength: informational  # Value was computed from the original DTSTART at exception
                                 # creation time. Changing master DTSTART does not require
                                 # updating RECURRENCE-ID; it still identifies the same
                                 # original occurrence slot.
        cross_vevent: true       # DTSTART is on the master VEVENT.
    depends_on:
      - target: RRULE
        strength: must     # §3.8.4.4: value MUST be an instance in the recurrence set.
                           # If RRULE changes such that this RECURRENCE-ID no longer
                           # matches an instance, the exception is semantically orphaned.
                           # Since RECURRENCE-ID is immutable, the only action is to flag
                           # the violation, not attempt in-place repair.
        cross_vevent: true # RRULE is on the master VEVENT.
      - target: RDATE
        strength: must     # Same §3.8.4.4 constraint; recurrence set includes RDATE
                           # (§3.8.5). Removing an RDATE orphans any RECURRENCE-ID that
                           # referenced that occurrence.
        cross_vevent: true # RDATE is on the master VEVENT.
    # Note: RANGE=THISANDFUTURE (§3.8.4.4) extends the exception's scope to all
    # subsequent occurrences. This graph does not model the RANGE parameter; the
    # depends_on edges above assume single-occurrence identification. When
    # THISANDFUTURE is present, the RRULE dependency is stronger: RRULE changes
    # can alter which occurrences the exception covers. THISANDFUTURE is rarely
    # implemented but is conformant per RFC 5545.
    merge_safety: immutable  # Immutable within a VEVENT instance. Client may delete
                             # the exception VEVENT and create a new one with a different
                             # RECURRENCE-ID, but cannot change it in place.

  ATTENDEE:
    cardinality: set       # A VEVENT may have multiple ATTENDEEs
    merge_op: conflict     # Scheduling side effects make union unsafe
    requires:
      - target: ORGANIZER
        strength: must     # §3.6.1, §3.8.4.1
    # Note: Changing ATTENDEE requires incrementing SEQUENCE (RFC 5546 §2.1.4).
    # This is NOT modeled as an ATTENDEE depends_on SEQUENCE edge because the
    # dependency direction is reversed: SEQUENCE depends on ATTENDEE (changing
    # ATTENDEE makes SEQUENCE stale). This relationship is already captured by
    # SEQUENCE.significant_properties: [dependent, scheduling] — any change to
    # a scheduling-classified property (including ATTENDEE) is a significant
    # revision requiring SEQUENCE increment.
    merge_safety: scheduling
    scheduling_fallback: dependent  # On servers without RFC 6638, ATTENDEE is just data
                                    # with an ORGANIZER co-requirement; no iTIP side effects.

  ORGANIZER:
    cardinality: scalar
    merge_safety: scheduling
    scheduling_fallback: dependent  # On servers without RFC 6638, ORGANIZER is just data,
                                    # but ATTENDEE requires ORGANIZER (§3.8.4.1). Removing
                                    # ORGANIZER while ATTENDEE is present violates the
                                    # requires edge regardless of scheduling support.

  REQUEST-STATUS:
    cardinality: scalar
    merge_safety: scheduling  # iTIP response property, not user-editable
    scheduling_fallback: safe  # On servers without RFC 6638, REQUEST-STATUS is absent.
                               # If present, it is informational with no side effects.

  SEQUENCE:
    cardinality: scalar
    auto_update: on_significant_change
    merge_rule:
      one_side_changed: PRESERVE  # If only one side changed significant properties,
                                  # keep that side's SEQUENCE.
      both_sides_changed: MAX_PLUS_ONE
      neither_changed: MAX        # Blind MAX+1 on every merge causes escalation loops
                                  # (see Outlook CalDAV Sync #463).
    significant_properties: [dependent, scheduling]  # Changes to these merge_safety
                                                      # categories constitute a "significant
                                                      # revision." Implementations that adopt
                                                      # the dependency edges without the merge
                                                      # safety classification should substitute
                                                      # their own criteria for "significant change."
    # Note: merge_rule evaluation requires a full property diff BEFORE choosing the
    # rule. The merge engine must first determine which properties changed on each
    # side, classify them as significant or not, and only then select PRESERVE,
    # MAX_PLUS_ONE, or MAX. This ordering dependency means SEQUENCE cannot be
    # resolved until all other property merges are decided.
    merge_safety: always_update

  DTSTAMP:
    cardinality: scalar
    auto_update: on_any_change
    merge_safety: always_update

  LAST-MODIFIED:
    cardinality: scalar
    auto_update: on_any_change
    merge_safety: always_update

  # --- Safe properties: no cross-property dependencies ---

  SUMMARY:
    cardinality: scalar
    merge_safety: safe
  DESCRIPTION:
    cardinality: scalar
    merge_safety: safe
  LOCATION:
    cardinality: scalar
    merge_safety: safe
  CATEGORIES:
    cardinality: set
    merge_op: union        # Adding categories is additive
    merge_safety: safe
  URL:
    cardinality: scalar
    merge_safety: safe
  COLOR:
    cardinality: scalar
    merge_safety: safe
  PRIORITY:
    cardinality: scalar
    merge_safety: safe
  GEO:
    cardinality: scalar
    merge_safety: safe
  CLASS:
    cardinality: scalar
    merge_safety: safe
  TRANSP:
    cardinality: scalar
    merge_safety: safe

  STATUS:
    cardinality: scalar
    # STATUS has no structural cross-property dependencies in stored calendar objects.
    # The STATUS→METHOD dependency exists only in iTIP messages (RFC 6047), which are
    # out of scope for this per-VEVENT graph. A VEVENT with STATUS:CANCELLED and no
    # METHOD is valid. However, STATUS interacts with user intent in ways that pure
    # structural analysis misses: auto-merging STATUS:CANCELLED with a concurrent
    # SUMMARY edit produces a cancelled event with a new title — the cancelling user
    # did not intend for the event to be resurrected with modifications.
    merge_safety: safe
    merge_advisory: "STATUS:CANCELLED merged with other property changes is not a
      protocol violation but is likely a user-intent conflict. A merge engine SHOULD
      treat STATUS:CANCELLED as a signal to escalate to manual resolution rather than
      auto-merge with concurrent edits to other properties."
```

---

## Design Notes: Reference Implementation

A reference parser and merge advisor are planned for the iCalDAV Kotlin library. The target API surface:

```kotlin
// Validate: given a VEVENT and a set of changed properties, return violations
val violations = DependencyGraph.validate(event, changedProperties)

// Classify: given base/local/remote, determine merge safety
sealed class MergeVerdict {
    object AutoMergeSafe : MergeVerdict()
    data class AutoMergeWithFixups(val fixups: List<Fixup>) : MergeVerdict()
    data class ManualRequired(val conflicts: List<PropertyConflict>) : MergeVerdict()
}
val verdict = DependencyGraph.classifyMerge(base, local, remote)
```

This does not exist yet. The SMART_MERGE strategy (auto-merge safe properties, escalate dependent ones, block scheduling properties) requires empirical validation. See Future Work: Empirical merge testing.

---

## Repository Structure

**`iCalDAV/ical-dependency-graph`** (the spec, language-agnostic):
```
rfc5545-deps.yaml
rfc5545-deps.json
README.md
LICENSE
CONTRIBUTING.md
```

**`iCalDAV/iCalDAV`** (Kotlin reference implementation):
```
icaldav-core/.../validation/
  DependencyGraph.kt
  MergeAdvisor.kt
  PropertyDiff.kt
```

The graph repo is the data; iCalDAV is one consumer. Other libraries (ical4j, ical.js, libical, Python icalendar) can consume the same YAML.

---

## Why This Does Not Exist

### Standards Bodies

**IETF CALEXT** (active working group, chaired by Bron Gondwana and Daniel Migault): Several active Internet-Drafts, all focused on JSCalendar/JSContact and iCalendar-JSCalendar interop. No draft addresses property dependency modeling, validation schemas, or merge semantics. JSCalendar 2.0 (draft-ietf-calext-jscalendarbis-15) keeps all constraints in prose with no JSON Schema. The Tasks draft (draft-ietf-calext-ical-tasks-17) modifies an existing dependency rule (DURATION no longer requires DTSTART in VTODO) using prose only.

**CalConnect** (calconnect.org): Multiple technical committees including TC-CALENDAR and TC-TESTER. The Developer Guide at devguide.calconnect.org has a "Validation" navigation entry ([source](https://devguide.calconnect.org/iMIP/validation/)), though the page currently returns 404. It previously linked to two external validators, one of which (icalvalid.cloudapp.net) has been offline since at least 2018. No published work on property dependency modeling.

### Existing Formalizations

**jCal (RFC 7265):** Format translation to JSON. No dependency capture.

**xCal (RFC 6321):** RELAX NG schema in Appendix A. Captures some structural rules but the RFC itself states: "the schema allows certain constructs that are not allowed in iCalendar." No cross-property constraints.

**ical4j ValidationRule (Java):** The closest existing work. Has `OneExclusive` (mutual exclusion) and `AllOrNone` (co-dependency) rule types. But it is embedded in Java code, not published as a standalone artifact. VEventValidator is deprecated. The maintainers acknowledge gaps: [ical4j #668](https://github.com/ical4j/ical4j/issues/668) reports that "Validation does not spot quite simple constraints."

### CalDAV Servers

No major server (Apple Calendar Server, Radicale, SabreDAV, Cyrus IMAP) validates property dependencies beyond basic structural checks. None perform property-level merge. All use whole-resource PUT. Radicale's documentation states: "Radicale often assumes that the clients are perfect and that protocol violations do not exist" ([source](https://radicale.org/v3.html#security)).

### Each New RFC Extension Adds Rules in Prose

The Tasks draft modifies an existing dependency rule with no formal mechanism to propagate that change. Every library must independently discover and implement each rule. A machine-readable graph would serve as a shared source of truth that updates with spec evolution.

---

## Evidence: Bugs from Property Dependency Violations

We identified 25 GitHub issues across 17 distinct projects (by repository) spanning 8 programming languages where bugs trace to violated property dependencies. An additional 3 issues in the Library Validation Gaps section document missing validation infrastructure rather than user-facing dependency bugs, bringing the total to 28 across both categories.

The bugs fall into three categories, each corresponding to a different application of the dependency graph:

- **Expansion/interpretation bugs** (marked [E]): The dependency rule was not correctly implemented in RRULE expansion, EXDATE filtering, or property interpretation. The graph identifies the dependency; the fix is in the expansion algorithm.
- **Validation/serialization bugs** (marked [V]): Invalid property combinations were accepted or produced. The graph provides validation rules that would catch these at parse or edit time.
- **Merge/sync bugs** (marked [M]): Concurrent edits or sync operations produced invalid state due to missing property-level awareness. The merge safety classification directly prevents these.

### RRULE + DTSTART Mismatches

| Issue | Project | Description |
|---|---|---|
| [ical.js #294](https://github.com/kewisch/ical.js/issues/294) | ical.js | [E] DTSTART not included in recurrence when it does not match RRULE pattern. Open since 2017. |
| [ical.js #80](https://github.com/kewisch/ical.js/issues/80) | ical.js | [E] Timezone expansion wrong when DTSTART does not match RRULE. Open since 2013. |
| [dateutil #1021](https://github.com/dateutil/dateutil/issues/1021) | Python dateutil | [E] DTSTART should be first occurrence even when it does not satisfy RRULE. |
| [libical #1223](https://github.com/libical/libical/issues/1223) | libical | [E] BYWEEKNO returns different results depending on DTSTART value. |
| [Home Assistant #158981](https://github.com/home-assistant/core/issues/158981) | Home Assistant | [V] RRULE UNTIL must be UTC when DTSTART is timezone-aware. Crashes on Finnish school calendar feeds. |
| [rrule.js #657](https://github.com/jkbrzt/rrule/issues/657) | rrule.js | [E] DTSTART on 31st of month produces wrong recurrences. |

### EXDATE Value Type Must Match DTSTART (7+ bugs from one rule)

| Issue | Project | Description |
|---|---|---|
| [Nextcloud #44600](https://github.com/nextcloud/server/issues/44600) | Nextcloud | [E] All-day EXDATEs ignored on recurring DATE-TIME events. DAVx5 rewrites types as a workaround. |
| [Nextcloud Calendar #3673](https://github.com/nextcloud/calendar/issues/3673) | Nextcloud | [E] Exception ignored if EXDATE is DATE instead of DATE-TIME. Open since 2021. |
| [Fossify Calendar #1102](https://github.com/FossifyOrg/Calendar/issues/1102) | Fossify | [V] ICS export produces bare `EXDATE:20250429` (no VALUE=DATE). Radicale rejects it. |
| [FullCalendar #6105](https://github.com/fullcalendar/fullcalendar/issues/6105) | FullCalendar | [E] EXDATE with date-only value does not work if DTSTART has a time component. |
| [sabre/vobject #555](https://github.com/sabre-io/vobject/issues/555) | sabre/vobject | [E] VEVENT ignores EXDATE when value is DATE instead of DATE-TIME. |
| [ical4j #362](https://github.com/ical4j/ical4j/issues/362) | ical4j | [V] Parser throws UnsupportedOperationException on EXDATE with TZID parameter. Apple Calendar generates this. |
| [python-recurring-ical-events #148](https://github.com/niccokunzmann/python-recurring-ical-events/issues/148) | python-recurring-ical-events | [E] EXDATE does not work for events with higher SEQUENCE. |

### DTEND vs DURATION

| Issue | Project | Description |
|---|---|---|
| [DAVx5 synctools #144](https://github.com/bitfireAT/synctools/issues/144) | DAVx5 | [V] All-day events with `DURATION:PT0S` crash Android Calendar Provider. |
| [khal #680](https://github.com/pimutils/khal/issues/680) | khal | [V] Events with DTEND before DTSTART (from a GNOME Calendar bug) raise a ValueError; khal skips the event. No ordering validation at parse time. |
| [Python icalendar #1275](https://github.com/collective/icalendar/issues/1275) | Python icalendar | [V] `Event.new()` does not set DTEND when neither DTEND nor DURATION is provided. |
| [Cyrus IMAP #4091](https://github.com/cyrusimap/cyrus-imapd/issues/4091) | Cyrus IMAP | [V] Unreachable code in `validate_dtend_duration`. Cyrus wrote dedicated validation for this rule and it was still buggy. |

### SEQUENCE Mishandling

| Issue | Project | Description |
|---|---|---|
| [Outlook CalDAV Sync #463](https://github.com/aluxnimm/outlookcaldavsynchronizer/issues/463) | Outlook CalDAV Sync | [M] SEQUENCE reaches 743 from two clients endlessly incrementing it. Each sync changes DTSTAMP, which triggers a re-upload with SEQUENCE+1. |
| [DAVx5 #1782](https://github.com/bitfireAT/davx5-ose/issues/1782) | DAVx5 | [M] "Refactor SEQUENCE handling in uploads." The maintainers describe their handling as "not proper." |

### VALARM Trigger Dependencies

| Issue | Project | Description |
|---|---|---|
| [Nextcloud Calendar #1940](https://github.com/nextcloud/calendar/issues/1940) | Nextcloud | [E] Alarm trigger does not consider timezone on all-day events. TRIGGER RELATED=START on a DATE-only DTSTART is interpreted in UTC. |
| [Planify #1206](https://github.com/alainm23/planify/issues/1206) | Planify | [V] TRIGGER RELATED=END on a VTODO with neither DUE nor DTEND. (Note: VTODO-specific; included to illustrate the class of dependency violation. VTODO graph is future work.) |

### Timezone Changes Breaking Recurrence

| Issue | Project | Description |
|---|---|---|
| [ical4j #716](https://github.com/ical4j/ical4j/issues/716) | ical4j | [E] DST transition handling changed between 3.x and 4.x. |
| [ical4j #379](https://github.com/ical4j/ical4j/issues/379) | ical4j | [E] RecurrenceSet wrong for events starting at 02:00 during DST transition. |
| [Fossify Calendar #535](https://github.com/FossifyOrg/Calendar/issues/535) | Fossify | [E] User missed a meeting because MS Teams VTIMEZONE (using "Israel Standard Time") was not processed. |
| [dateutil #348](https://github.com/dateutil/dateutil/issues/348) | dateutil | [V] Converting RRULE to string and back loses timezone on DTSTART. Open since 2017. |

---

## Library Validation Gaps

| Library | Language | Status |
|---|---|---|
| **ical4j** | Java | VEventValidator deprecated. [#668](https://github.com/ical4j/ical4j/issues/668): validator misses missing ACTION in VALARM and non-unique UIDs. |
| **ical.js** | JavaScript | No programmatic validation API for cross-property constraints. RRULE/DTSTART interaction bugs open since 2013. |
| **libical** | C | `icalrestriction.c` checks cardinality (ZERO, ONE, ZEROORONE) only. No cross-property checks. [#345](https://github.com/libical/libical/issues/345): UID cardinality was wrong. |
| **Python icalendar** | Python | [#596](https://github.com/collective/icalendar/issues/596): "Mandatory properties are neither enforced nor set to a default." Addressed in May 2025 via `Event.new()` method that sets defaults at construction time. |
| **sabre/vobject** | PHP | `validate()` returns issues at 3 severity levels. Documentation: "the validator is not perfect." |
| **rrule.js** | JavaScript | `RRuleSet` class supports DTSTART, EXDATE, EXRULE, and RDATE for recurrence set computation, but has no cross-property validation (e.g., EXDATE type must match DTSTART type). |
| **ical4android** | Kotlin | DAVx5's iCalendar library. Rewrites EXDATE types and SEQUENCE handling as ad-hoc fixes. [#1782](https://github.com/bitfireAT/davx5-ose/issues/1782): maintainers describe SEQUENCE handling as "not proper." |

The EXDATE-type-must-match-DTSTART rule alone accounts for 7+ separate bugs across different projects. The RRULE-DTSTART interaction has bugs dating back 13 years.

### Bug Category Distribution

| Category | Count | Graph application | Examples |
|---|---|---|---|
| [E] Expansion/interpretation | 13 | depends_on, type_consistency edges identify the relationship; fix is in the expansion algorithm | ical.js #294, Nextcloud #44600 |
| [V] Validation/serialization | 10 | Graph provides validation rules at parse/edit time | Fossify #1102, Cyrus #4091 |
| [M] Merge/sync | 2 | Merge safety classification directly prevents | Outlook CalDAV Sync #463, DAVx5 #1782 |

The merge/sync category is the primary contribution, but the validation and expansion categories demonstrate that the same formalization has broader utility. The graph does not fix expansion algorithm bugs directly — it identifies the dependency that the algorithm must respect. Whether an implementor would have avoided the bug *given* the graph is a causal claim this paper does not attempt to prove empirically. We note that the dependency exists only in RFC prose today, and that 13 of 25 bugs involve the same two rules (RRULE→DTSTART and EXDATE type consistency) across independent implementations, suggesting that prose alone is insufficient for consistent implementation.

---

## Related Work

| Paper | Authors | Venue | Relation to This Work |
|---|---|---|---|
| "A three-way merge for XML documents" | Lindholm | DocEng 2004 | Three-way merge for structured documents. Structure-aware but not semantics-aware; this work adds domain-specific dependency knowledge. |
| "A Conflict-Free Replicated JSON Datatype" | Kleppmann, Beresford | IEEE TPDS 2017 | Field-level conflict handling for generic JSON. This work uses domain-specific knowledge (calendar semantics) to classify which fields can be merged independently. |
| "Semantic Conflict Model for Collaborative Data Structures" | Semenov, Aksenov | PaPoC@EuroSys 2026 (submitted, arXiv:2602.19231) | Semantic operation dependencies for generic data structures. This work provides a concrete model for a specific, widely-deployed standard with empirical validation. Note: submitted but not yet confirmed accepted; cite the arXiv preprint until proceedings publication. |
| "RecordFlux: Formal Message Specification" | Reiher et al. | arXiv 2019 | DSL for binary protocol field dependencies. This work formalizes semantic relationships in a text-based structured format rather than binary message layouts. |
| "Validating Network Protocol Parsers with Traceable RFC Document Interpretation" | Zheng et al. | ACM 2025 | LLM-assisted extraction of formal specs from RFC prose. Found 69 bugs across 9 protocols. Same problem space (prose-to-formal), different approach (automated vs manual extraction). |
| "Local-first software" | Kleppmann et al. | Onward! 2019 | Defines the local-first paradigm. Sync and merge are first-class concerns in this model, which describes the architecture KashCal and iCalDAV use. |

---

## Contributions

1. **Formalization.** First standalone, language-agnostic specification of RFC 5545 VEVENT property dependencies in a form suitable for machine consumption, extracted from 200+ pages of prose across 6 RFCs. The YAML format enables programmatic use; a reference parser and test suite are planned (see Future Work).
2. **Merge safety classification.** Properties classified into five categories (safe, dependent, scheduling, immutable, auto-updated) with formally defined edge types and RFC conformance strengths (must/should/advisory) that determine whether concurrent edits can be combined without user intervention.
3. **Implementation validation.** The underlying RFC rules are validated by 295+ tests across 3 codebases and 6 CalDAV servers (iCloud, Nextcloud, Radicale, Baikal, Stalwart, Zoho). The graph itself was manually extracted from RFC prose and cross-checked against the RFC text; it has not been independently verified by a second extractor.
4. **Bug catalog.** 25 documented dependency-violation bugs across 17 calendar projects spanning 8 programming languages, plus 3 library validation gap reports. Bugs are categorized by graph application: expansion/interpretation (13), validation/serialization (10), and merge/sync (2). The merge safety classification directly prevents the merge/sync category; the dependency edges inform fixes for the other two categories.

---

## Impact

The dependency graph has direct applicability to four categories of existing software. Projects in each category already contain ad-hoc implementations of individual rules or have open bugs from their absence.

**CalDAV clients:** DAVx5 (Android) already rewrites EXDATE types and refactors SEQUENCE handling as ad-hoc fixes. Thunderbird (via ical.js) has DTSTART/RRULE bugs open since 2013. GNOME Calendar/Evolution (via libical) has produced events with DTEND before DTSTART. Fossify Calendar produces EXDATE without VALUE=DATE.

**Calendar libraries:** ical4j (Java) has deprecated its VEventValidator. ical.js (JavaScript) has no cross-property validation. libical (C) checks cardinality but not cross-property dependencies. Python icalendar addressed mandatory property defaults via `Event.new()` (May 2025) but still lacks cross-property dependency validation.

**Calendar servers:** Nextcloud/sabre-dav has the EXDATE DATE/DATE-TIME bug. Cyrus IMAP wrote `validate_dtend_duration` and it contained unreachable code. Radicale rejects some invalid iCal but not consistently.

**Calendar consumers:** Migration tools (Google Calendar X-WR-TIMEZONE, Exchange custom TZIDs), iCalendar linting tools, and home automation platforms (Home Assistant, iobroker) that consume iCal feeds and produce errors on dependency violations.

---

## Versioning

The `version` field in the YAML uses semantic versioning:

- **Patch (1.0.x):** Corrects an incorrect edge (wrong strength, wrong target, wrong direction). No new properties or edge types. Consumers should update without code changes.
- **Minor (1.x.0):** Adds new properties, edge types, or schema fields. Existing edges are unchanged. Consumers may need to handle unknown fields gracefully (ignore-unknown-fields policy recommended).
- **Major (x.0.0):** Changes existing edge semantics, renames schema fields, or restructures the YAML. Consumers must update their parsers.

The graph is scoped to the RFCs listed in `spec_references`. Adding properties from a new RFC (e.g., a future RFC extending VEVENT) requires a minor version bump and an addition to `spec_references`. Removing a property that was added in error is a patch if no consumer relied on it, or a major version if consumers did.

**Governance.** For the GitHub artifact (`iCalDAV/ical-dependency-graph`), changes follow standard pull request review. For an IETF document, updates follow the RFC errata or bis-document process. The GitHub repository is the living document; an IETF I-D would be a snapshot at a specific version.

---

## Future Work

- **VTODO and VJOURNAL.** These component types have different dependency structures. The Tasks draft (draft-ietf-calext-ical-tasks-17) removes the VTODO DURATION→DTSTART requirement, and VTODO has additional properties (DUE, PERCENT-COMPLETE, COMPLETED) with their own dependencies. A separate graph for each component type is needed. (See also [Planify #1206](https://github.com/alainm23/planify/issues/1206): TRIGGER RELATED=END on a VTODO with neither DUE nor DTEND — a VTODO-specific dependency violation.)
- **JSCalendar mapping.** RFC 8984 (JSCalendar) renames and restructures many iCalendar properties but preserves the same underlying dependencies (e.g., `recurrenceOverrides` still references `recurrenceRules` via the master event). A mapping table from this graph's iCalendar property names to JSCalendar equivalents would extend its applicability to the JMAP ecosystem without changing the edge semantics.
- **JSON Schema.** A JSON translation of the YAML graph is included in this repository (`rfc5545-deps.json`). A formal JSON Schema would enable automated validation of the graph file itself and is needed for an IETF I-D, where JSON is easier to cite normatively.
- **Test vectors.** A set of test cases: "Given a VEVENT with these properties, and these changes, the graph produces these violations." Test vectors are standard practice for protocol I-Ds and would validate the graph's own correctness independent of any parser implementation.
- **Reference parser and test suite.** The YAML is currently a specification, not a turnkey artifact. A reference parser (loading the YAML and providing a query API) and a test suite validating graph traversal are needed before the "machine-readable" claim is fully operational.
- **Empirical merge testing.** Implement the SMART_MERGE strategy in iCalDAV and measure: how many conflicts are auto-resolved correctly, how many produce invalid results, and how many require manual intervention. Run against real conflict scenarios from a multi-server test suite.
- **Conditional edge support.** The YAML format does not natively support conditional edges. VALARM TRIGGER's dependency on DTSTART vs DTEND depends on the RELATED parameter. A `condition` field on edge objects would reduce false positive conflicts in merge engines. Design options: condition expressions, property splitting (VALARM_TRIGGER_START vs VALARM_TRIGGER_END), or leaving it as an implementor concern.
- **Cross-VEVENT merge formalization.** The `cross_vevent` flag identifies edges that span VEVENT boundaries within a UID group, but the merge semantics for UID groups (particularly the EXDATE/RECURRENCE-ID interaction) need a formal treatment beyond the current advisory notes.

---

## References

- RFC 5545: Internet Calendaring and Scheduling Core Object Specification (Desruisseaux, 2009)
- RFC 7986: New Properties for iCalendar (Daboo, 2016)
- RFC 5546: iCalendar Transport-Independent Interoperability Protocol (iTIP) (Daboo, 2009)
- RFC 6047: iCalendar Message-Based Interoperability Protocol (iMIP) (Melnikov, 2010)
- RFC 6638: Scheduling Extensions to CalDAV (Daboo, Desruisseaux, 2012)
- RFC 4791: Calendaring Extensions to WebDAV (Daboo, Desruisseaux, Dusseault, 2007)
- RFC 6578: Collection Synchronization for WebDAV (Daboo, Quillaud, 2012)
- RFC 7265: jCal: The JSON Format for iCalendar (Kewisch et al., 2014)
- RFC 6321: xCal: The XML Format for iCalendar (Daboo et al., 2011)
- RFC 6352: CardDAV: vCard Extensions to WebDAV (Daboo, 2011)
- Lindholm, T. "A three-way merge for XML documents." ACM DocEng, 2004.
- Kleppmann, M. and Beresford, A. "A Conflict-Free Replicated JSON Datatype." IEEE TPDS, 2017.
- Semenov, A. and Aksenov, V. "Semantic Conflict Model for Collaborative Data Structures." arXiv:2602.19231, 2026 (submitted to PaPoC@EuroSys).
- Reiher, T. et al. "RecordFlux: Formal Message Specification and Generation of Verifiable Binary Parsers." arXiv:1910.02146, 2019.
- Zheng, S. et al. "Validating Network Protocol Parsers with Traceable RFC Document Interpretation." arXiv:2504.18050, 2025.
- Kleppmann, M. et al. "Local-first software: you own your data, in spite of the cloud." Onward!, 2019.
