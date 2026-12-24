# Template Engine public contract

**Summary:** A bounded, deterministic, schema-aware template and expression interpreter for Node.js and browsers. All public inputs, outputs, syntax, limits and failures are defined here.

| Item | Declaration |
|---|---|
| Lifecycle | Target contract; no implementation, package release or verification. |
| Package | `@nuxt-layers/template-engine`, technical stateless TypeScript library |
| Contract | `TemplateEngine`, `1.0.0-target`; capability compatibility 1; package metadata target `0.0.0` |
| Canonical records | Approved Template Engine conceptual record (see [Resources](RESOURCES.md)) and this document |
| Entry points | Package root only; compiled ESM and declarations; no deep imports, Nuxt layer or globals |
| Runtime | Node.js 26 LTS baseline and evergreen Chromium, Firefox and WebKit browsers supporting ES2022 and the exact formatting profile in §2; no DOM or Node-only API in shared execution. Exact accepted runtime/browser versions and results are release evidence, not asserted here. |

## Installation and composition

Select the compatible accepted package under ADR-0008; the intended installation command once available is `pnpm add @nuxt-layers/template-engine`. At development time use a contract-conformant substitute or an explicitly selected candidate, never a production fallback. Import only from its root. No initialisation, registration, configuration file, environment variable, server route, credential or infrastructure resource is needed. TypeScript consumers use the exported types below; JavaScript consumers receive the same runtime validation. The Error Normalisation schema-1 type contract is required for the catalogue, not a runtime import. The application supplies only authorised portable values.

## 1. Purpose and ownership

Template Engine owns a restricted, versioned Liquid-compatible language, its schema-aware validation, evaluation, escaping, supported filters, diagnostics and capability descriptions. Page Builder, Publisher, Configuration and other callers use the same engine rather than implement competing interpreters. The library is independently consumable in Node and browser environments. Typical consumers generate notification text, reusable document content, configuration-derived text and typed page properties. Authors validate templates and preview them with authorised sample data before saving; delivery services render a selected revision against a fresh authorised snapshot. Consumers can inspect the profile to build an expression editor without implementing a parser. Administrators and operators manage the owning application's access, limits and release selection, not the library.

| Responsibility outside the artefact | Owner |
|---|---|
| Template definitions, revisions, approvals, persistence, authorised bindings and publication | Originating capability, including Publisher or Configuration |
| Expression editor, preview interaction and page composition | Page Builder (PB-06, PB-11–16, PB-25, STD-PB-07); other consuming presentation owners |
| Safe rich-text trees and their validation | Rich Text |
| Document encoding, delivery, attachment contracts and bytes | Export, source owner, File Library and Storage respectively |
| Business calculations, data retrieval, access decisions, workflow, notifications and audit | Respective source and authority owners |
| Temporal parsing, time-zone/calendar interpretation and date formatting | Clock; source owners select and supply authorised formatted values |
| Content translations, effective language and preferences | Source owner, Localisation, Profile and Configuration as applicable |

No live data lookup, arbitrary code, business-state mutation, filesystem, network, credentials, provider access or stored template catalogue. A successful expansion is not an approval or permission to publish.

## 2. Language and evaluation

### Language profile

The initial profile `liquid-restricted-v1` supports the following closed feature set. The profile is not an application programming language: it transforms data only. The same semantics apply in preview, validation and final rendering. The grammar, rules and examples below are exhaustive; unsupported constructs fail, never silently disappear. No claim of full Liquid or Shopify compatibility.

| Feature | Behaviour |
|---|---|
| Literal text and whitespace | Preserve literal text; support Liquid whitespace trimming and comments; comments produce no output. |
| Substitution | Double-brace expressions resolve explicitly declared named bindings, own record fields and zero-based list indices only; no implicit globals or coercion. |
| Expressions | String, boolean, null and finite safe numeric literals; field/index access, comparisons, and/or, contains for strings/lists; strict compatible operand types; comparisons bind more tightly than logical operators, which associate right-to-left (no grouping parentheses); only false and null are false in conditions. Missing is distinct from null. |
| Conditions | if/elsif/else, unless and case/when; evaluate only the selected branch; short-circuit logical expressions. |
| Iteration | for over supplied ordered lists, with else, limit, offset, reversed, break and continue; bounded loop metadata (index, index0, first, last, length, rindex, rindex0). No generated ranges or iteration over arbitrary objects. |
| Local bindings | assign and capture within evaluation scope; no mutation of supplied values, reserved names or loop metadata; capture produces ordinary untrusted text. |
| Reusable fragments | render by literal name from explicitly supplied fragment map, with named bindings and isolated local scope; validate all reachable references; reject cycles, dynamic names and external includes. |
| Filters | Typed pipeline: default (null, false or empty string/list, with explicit allow_false), append, prepend, strip, upcase, downcase, replace, split, join, size, first, last, slice, sort, plus, minus, times, divided_by, modulo, round, escape, url_encode, format_number and format_date. Reject unknown filters, wrong arity/types, invalid indices, division by zero, overflow or non-finite results. Stable sort of homogeneous scalar lists; ordinal comparison, no implicit locale collation. Escape/url_encode produce tagged context-specific values, not universal safety claims; no raw/safe bypass. |

### Evaluation rules

Use `{{ expression }}` for output and `{% tag %}` for control. A hyphen immediately inside either delimiter trims adjacent whitespace. Block tags close with their matching end tag (`endif`, `endunless`, `endcase`, `endfor`, `endcapture`, `endcomment`). Supported forms: `if condition`, `elsif condition`, `else`, `unless condition` (optional else), `case expression`, `when scalar[, scalar ...]`, `for item in list [limit: count] [offset: count] [reversed]`, `assign name = expression`, `capture name`, `render 'fragment'[, name: expression ...]`, `break`, `continue`, and `comment`. Each option and named argument may occur only once. A case requires at least one when; else may occur once and last. Filters use `expression | filter: arg, arg` with omitted colon for zero arguments; the optional `allow_false: true` argument of default is named. Paths use dot field names and bracketed non-negative integer literals; bracketed dynamic keys and negative indices are unsupported. Operators are `==`, `!=`, `<`, `<=`, `>`, `>=`, `contains`, `and`, `or`. No range, raw, liquid, include, grouping, custom tags or additional operators. An expression must consume its entire input. To output literal opening delimiters, supply them as text bindings; output is never interpreted again.

Names are case-sensitive ASCII identifiers (letter or underscore, followed by letters, digits or underscores; 1–64 characters); reject reserved language and prototype names. Fragment names follow the same rule. String literals use single or double quotes with escaped quote, backslash, newline, carriage return and tab only; numeric literals are signed decimal numbers without exponent notation; canonicalise negative zero to zero. Whitespace trimming removes adjacent Unicode whitespace. Source positions refer to original text before trimming. Reject invalid Unicode, including unpaired surrogates. No implicit string-to-number conversion, interpolation inside a string literal, dynamic property traversal or object method calls.

Equality is exact by scalar type and value, with null equal only to null or an absent optional field under the missing-value rule below. Ordered comparisons accept two numbers or two strings (Unicode code-point order); no record/list equality. String containment is exact substring matching; list containment tests scalar equality. The left operand of contains determines the mode. Logical operators short-circuit and return booleans; condition truth follows the stated false/null rule. Case tests scalar equality against its when values in source order, first match wins. A pipeline applies filters from left to right to its preceding value; filter arguments are literals or declared paths, not executable callbacks. In a condition use an expression without a pipeline; assign and substitution may use pipelines. Expression mode accepts exactly one expression with optional pipeline, no template tags, markup or surrounding text.

The root scope is read-only. Locals created by assign/capture are visible in the current template or fragment invocation, including subsequent iterations and branches, and cannot shadow root names, fragment parameters, reserved names or loop metadata. A local read must be definitely assigned on every reachable control-flow path; an assigned local has one statically consistent type. Capture executes its enclosed template as plain text in the current scope, including nested captures, and binds the complete captured string only on success. Loop item and metadata are scoped to the loop body, restored on exit, and may shadow neither visible names nor another loop variable. Iteration takes offset then limit then reversal, with non-negative integer offset/limit; omitted offset is zero and omitted limit is the remaining length. Metadata describes the selected sequence, including one-based index/rindex and zero-based index0/rindex0. Empty selection runs else. Break and continue affect only the nearest loop in the same invocation. Fragments receive exactly their declared required arguments and any supplied optional arguments; omitted optional arguments follow missing-value rules. They see no caller locals or root fields unless passed explicitly, cannot modify caller scope and use the enclosing output context. Fragment references and parameters are checked statically, including unused branches; validate syntax and limits of supplied but unreachable fragments too.

### Filter semantics

The profile descriptor enumerates signatures, optional arguments and defaults. Strings are Unicode scalar sequences, with indexing and length in code points; list indices are zero-based. No coercion except the explicit scalar-to-text conversion for output: strings unchanged, booleans lower-case, numbers shortest round-trippable decimal representation with no grouping, null rejected unless handled by default. Structured expression output preserves types. Encoded values cannot participate in ordinary filters, capture as encoded values, comparison or structured results; capture always returns ordinary text.

| Filter | Input and result |
|---|---|
| default | Any value, same-type fallback (or non-null member of nullable type), optional boolean allow_false (false by default); substitutes for absent, null, false unless allowed, empty string or empty list. |
| append, prepend | String and string suffix/prefix; concatenate. |
| strip, upcase, downcase | String; Unicode whitespace trim or versioned Unicode default case mapping, not ambient locale. |
| replace | String, non-empty literal or bound search string, replacement string; replace all non-overlapping exact matches left to right, without regular expressions or replacement metacharacters. |
| split, join | String and non-empty delimiter → ordered list of strings including empty fields; list of strings and delimiter (required) → string. |
| size, first, last | String or homogeneous list; size is code-point/item count; first/last return one code point/item or null if empty. |
| slice | String/list, signed integer start, optional non-negative integer length (1 by default); negative start counts from end, clamp start to [0, length], truncate at end; preserve input type. |
| sort | Homogeneous list of numbers, strings or booleans; stable ascending order, false before true; no collation, mixed types or null. |
| plus, minus, times, divided_by, modulo | Two finite numbers; IEEE 754 binary64 arithmetic, division is not integer truncation, modulo is remainder with dividend sign. Reject zero divisor, magnitude above Number.MAX_SAFE_INTEGER, overflow and non-finite results. Normalise negative zero. |
| round | Number, optional integer decimal places 0–6 (default 0); nearest decimal value, ties away from zero, determined from canonical decimal input; same numeric bounds. |
| escape, url_encode | String → opaque tagged HTML-text-safe or URL-component-safe value respectively; matching output context only. No generic safe-string type. |
| format_number | Number, optional integer fraction digits 0–6 (default 2); use ECMA-402 decimal formatting with explicit locale, fixed fraction digits, grouping and half-away-from-zero rounding. |
| format_date | Closed record of authorised preformatted strings keyed by the supported style identifiers date, time, date-time (at least one supplied); required literal style identifier → corresponding string, missing style fails. The source obtains these strings using Clock's public temporal-formatting contract for its chosen instant, locale and zone. No parsing, date arithmetic or second temporal formatter in Template Engine. |

Formatting supports en-GB initially, with versioned Unicode/CLDR/ECMA-402 behaviour and explicitly declared additional locale data versions. The profile publishes the exact compatible formatting environment and data revision; refuse unsupported locale, zone, format or incompatible runtime rather than silently fall back. An implementation may bundle the exact approved locale data rather than depend on differing ambient data; supported runtimes must demonstrate equivalent outputs for the selected profile and disclose the supported version baseline. Apply ECMA-402 (2026, 13th edition) for number formatting and RFC 3986 §2 for URI component encoding. UTC is the initial zone for source-supplied temporal display; the engine does not verify that an authorised projection was correctly formatted by Clock. Callers supply strings for any other approved temporal presentation. No 'now', relative dates, currency conversion, business calculations or ambient time/locale. Hosts cannot register executable helpers or extend grammar at runtime. The source must select and record the applicable formatting revision when reproducibility is needed. This preserves deterministic expansion for equal effective input, including preformatted temporal strings.

### Grammar reference

The grammar is case-sensitive. ASCII identifiers and scalar literals have the lexical constraints above. Spaces/tabs/newlines may separate tokens; no whitespace is required around punctuation. Longest operator/delimiter wins. Non-tag text is literal. A delimiter inside a quoted string is not a closing delimiter. The following EBNF uses `[ ]` for option, `{ }` for repetition and quoted strings for literal punctuation. Block syntax and semantic restrictions are those in the evaluation rules.

```text
path       = identifier, { "." identifier | "[" unsigned-integer "]" }
scalar     = string | signed-decimal | "true" | "false" | "null"
atom       = scalar | path
comparison = atom, [ ("=="|"!="|"<"|"<="|">"|">="|"contains"), atom ]
condition  = comparison, [ ("and"|"or"), condition ]
argument   = scalar | path
pipeline   = condition, { "|", identifier, [ ":", argument,
                 { ",", argument }, [ ",", "allow_false", ":", boolean ] ] }
substitute = "{{", pipeline, "}}"
statement  = "{%", tag, "%}"
tag        = "if" condition | "elsif" condition | "else" | "endif"
           | "unless" condition | "endunless"
           | "case" condition | "when" scalar { "," scalar } | "endcase"
           | "for" identifier "in" path { loop-option } | "endfor"
           | "break" | "continue"
           | "assign" identifier "=" pipeline
           | "capture" identifier | "endcapture"
           | "render" string { "," identifier ":" condition }
           | "comment" | "endcomment"
loop-option = "limit" ":" argument | "offset" ":" argument | "reversed"
```

Use one matching close tag per block. The scanner preserves original positions, then applies the optional opening/closing trimming hyphens to contiguous adjacent literal Unicode whitespace. Comments consume text through the first matching endcomment tag and emit nothing; unmatched delimiters or block tags fail. A raw delimiter in literal text is not supported. Reserved names include keywords, filter names, `forloop` (the loop metadata binding), constructor, prototype and __proto__; the metadata fields are those in §2. Do not allow duplicate options or local shadowing. Fragment ordinal follows the input map's declared own-property order; all names are non-integer identifiers. Case branches and loops must return to the entry HTML context.

### Formatting revision and exact encoding

Initial deterministic formatting revision: `unicode17-cldr48-ecma402-13-en-GB`. Use Unicode 17.0 default case and whitespace data, CLDR 48 en-GB decimal data, ECMA-402 edition 13, Latin digits, decimal point '.', comma grouping of three, fixed fraction digits, minus '-' and half-away-from-zero rounding. No grouping in ordinary numeric substitution. For ordinary number text use the shortest round-trip binary64 decimal in ordinary notation (expand exponent if necessary); zero includes normalised negative zero. For format_number use the canonical decimal numeric value; e.g. 1234.5 → '1,234.50', 2.675 at two digits → '2.68'. An implementation may qualify native runtime behaviour or include exact data; an incompatible environment fails with unsupported-locale for affected formatting rather than selecting ambient data. Additional locales or zones require declared compatible profile data, not silent defaults. Record exact tested runtime versions at implementation acceptance.

In HTML, use `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&#39;` respectively, replacing each source character once. Attribute controls are U+0000–001F and U+007F–009F. URL encoding uses uppercase two-digit hex on UTF-8 bytes; unreserved letters, digits, '-', '.', '_', '~' are unchanged. No tagged value is externally constructible. A whole HTML result is still not a sanitised safe tree.

### Processing

Parse source and supplied fragments into an opaque immutable representation tied to the exact profile; report bounded structural diagnostics with source spans. Validate the complete reachable representation against the declared schema, fragment signatures, output context and limits before evaluation; reject unknown paths, incompatible types, unsafe interpolation positions and unsupported constructs even in unselected branches. Optional fields may be absent only where explicitly handled by default or by comparison with null; these two operations treat absence like null, while all other uses of an absent value reject with missing-binding. Required fields must be present. Reject list index access outside the supplied length (not an optional field), and reject traversal through null or absent intermediate records except where an optional path is explicitly guarded by default or comparison with null. Validate actual supplied data before evaluation; undeclared fields, accessors, cycles and executable values are rejected. Validate portable input as bounded decoded data, not arbitrary JavaScript objects: the consumer's untrusted-input boundary must decode JSON with duplicate-key detection, reject over-limit text before parsing, and supply a plain inert snapshot. The library must also validate its own public models without invoking accessors or coercion. JavaScript cannot generally detect an arbitrary Proxy without potentially executing a trap; passing a live proxy or executable object is outside the supported input contract. Do not promise safe inspection of hostile live objects; callers isolate untrusted code from the invocation environment. Expand only validated compatible input; recheck schema, profile and policy compatibility rather than trust a forged or stale representation. Return complete output or a typed failure with no partial output. Single-expression evaluation returns a typed data value for Page Builder; it uses the same language and validation, not a second interpreter.

Output contexts are explicit: plain text (no safety guarantee for embedding elsewhere), HTML fragment (HTML text and quoted non-executable attribute interpolation), URL component, and structured JSON-compatible value (expression mode only, no raw JSON concatenation; caller serialises). HTML text escapes ampersand, less-than, greater-than, double quote and apostrophe; quoted attribute interpolation escapes those same characters and refuses control characters. Escape tags are valid in HTML text only, not attribute positions. URL component percent-encodes UTF-8 bytes except RFC 3986 unreserved ASCII characters; use upper-case hexadecimal, never plus for spaces. In URL-component mode encode literal source and substitutions as one component, with pre-encoded matching substitutions not encoded twice. Reject unsupported contexts, conflicting tags and interpolation into URL-bearing HTML attributes, dynamic tag or attribute names, unquoted attributes, comments, event handlers, script/style/raw-text elements, foreign namespaces and other executable or ambiguous contexts. Interpolated attribute names are restricted to `alt`, `title`, `aria-label`, `aria-description`, `placeholder` and `value` (only on input elements with a literal text, email, search, tel or number type). All other attributes require literals or downstream authorised composition. Validate HTML context across all control-flow paths: a branch, loop or fragment must return to its entry markup/attribute context, including the open-element stack, and cannot use generated text as syntax. Require balanced literal tags, except HTML void elements; reject reliance on browser error recovery or implicit end tags. Refuse markup whose context cannot be established unambiguously; do not treat the template as a sanitizer. Literal markup remains caller-controlled and requires the consuming owner's downstream sanitisation and policy checks. Callers construct and validate whole URLs separately before safe embedding. Encoded values cannot escape the matching output context; never accept caller-created escape tags as bindings. Rich Text and consuming owners revalidate their respective output formats. No Markdown, PDF, DOCX or other format safety implied by text expansion.

### Limits and isolation

Per-call ceilings below are mandatory initial profile requirements. Callers may lower, never raise them. Validate limits before work; a later validation or expansion may only retain or lower earlier limits, never increase them. Count all reachable fragments, filter intermediate values and evaluation work cumulatively. Do not truncate a successful result.

| Resource | Maximum |
|---|---|
| Combined UTF-8 template and fragment source | 128 KiB; 64 fragments; 32 nesting levels |
| Schema and bindings | 1 MiB UTF-8 canonical data each; 32 levels; 16,384 aggregate nodes each |
| Parsed representation | 16,384 nodes; 16 nested fragment calls |
| Iteration and evaluation | 10,000 cumulative loop iterations; 100,000 evaluation steps including filter element processing |
| Output and intermediate data | 1 MiB UTF-8 output; 4 MiB aggregate live intermediate values, including encoded text |
| Diagnostics | 32 entries; indicate additional diagnostics omitted |

Charge input validation, parsing, comparisons, sorting, string scans, encoding and formatting against bounded work proportional to processed elements/bytes; publish precise accounting, including a maximum cumulative 32 MiB processed UTF-8 bytes. Reject before exceeding a limit. No unbounded allocation, blocking I/O, wall-clock-dependent success or automatic retry. For representative 10 KiB templates, 100 KiB bindings and 1,000 loop iterations, target p95 parse+validate+expand ≤100 ms on documented reference Node and browser environments, measured after warm-up over at least 100 independent calls; report hardware, runtime, concurrency and peak memory. Independent concurrent calls must not share mutable evaluation state; callers bound aggregate concurrency. No internal persistent or cross-call cache: callers may retain immutable parsed/validated values and must revalidate when inputs or profile change. The limit budget is cumulative within each call, not across a successful parse, validation and evaluation sequence; previously established ceilings still apply to every later call. Bound source diagnostics, input traversal, filter allocations and output before allocating beyond each ceiling. Concurrent executions of the same handle use independent local scopes and budgets. A failure invalidates only that invocation, not a valid reusable handle. Consumers control admission, worker/process isolation and aggregate memory/CPU budgets for concurrent users; if a request is cancelled or its external deadline expires, discard the result and do not publish it. A caller may retry a corrected request; the library does not retry or claim cancellation of synchronous execution. No clock, scheduler or workflow dependency.

**Not Applicable (CDC-07, 10, 38):** no stored records, transactions, migrations, retention, backup, asynchronous jobs, events, outbox, search, reporting or derived information services. Values are transient or explicitly retained by callers; discard failed intermediates. No separate cancellation lifecycle for synchronous bounded calls.

### Limit keys and accounting

The target descriptor returns these exact ceilings (powers of 1024 for KiB/MiB):

| Key | Ceiling |
|---|---:|
| sourceBytes | 131072 |
| fragments | 64 |
| nesting | 32 |
| schemaBytes | 1048576 |
| bindingBytes | 1048576 |
| dataDepth | 32 |
| schemaNodes | 16384 |
| bindingNodes | 16384 |
| parsedNodes | 16384 |
| fragmentDepth | 16 |
| iterations | 10000 |
| steps | 100000 |
| processedBytes | 33554432 |
| outputBytes | 1048576 |
| intermediateBytes | 4194304 |
| diagnostics | 32 |

Source bytes are the sum of root/fragment text UTF-8 lengths; names and parameter schemas are charged to schema data. Count data bytes as compact JSON with own keys in lexicographic order, no extra whitespace; count each value/container and each field key as a node, depth root = 1. Count fragment parameter descriptors together with the root schema at validation, and parse checks fragment parameter descriptors even for unreachable fragments. Count each literal run, expression atom/operator, filter invocation/argument, tag, branch and block as a parsed node; nesting counts simultaneously open blocks, expression and path nesting and fragment call depth independently as applicable. Validate the complete fragment graph; fragment depth is longest active render chain.

For reproducible budget behaviour, charge one step per visited data node, parsed node/token, evaluation of a node, field/index lookup, branch test, render call, filter invocation and each element examined/emitted by a list filter; each loop iteration additionally increments iterations and costs one step. String scans/encoding/formatting add one step per 256 processed UTF-8 bytes rounded up per operation. Intermediates produced during transformations are charged before creation; count text as UTF-8, other data as compact JSON UTF-8, plus opaque encoded data as encoded UTF-8. Count logical distinct live intermediate values, including capture and final output construction, not duplicated implementation buffers. Release transient charge after last logical use; count each output append's bytes cumulatively. A stable sort charges n × ceil(log2(max(1,n))) comparison steps and that many times the largest encoded scalar size × 2 processed bytes, regardless of chosen algorithm; no locale comparison. Other comparisons charge both inspected scalar lengths; all scans charge input and emitted bytes, including validation, tokenisation, copied text, filter scans and formatting. The processedBytes total includes these charges, including repeated traversals and repeated output. Count literal code points/bytes in scans even when no match. Check budgets prospectively rather than allocate unbounded results. The same abstract charges apply to mocks and any implementation; private extra work must remain bounded without changing the abstract accepted input domain. Diagnostic collection may stop at its cap; set diagnosticsOmitted when further diagnostics would be produced. Primary code is the first failure in deterministic phase/source order; malformed model before source grammar, grammar before schema/reference/type/context, runtime binding before execution. Within a phase use root then fragments in source order and increasing span, then error catalogue order for ties; no location for model-level failure. Failures never include partial values. No elapsed-time limit in this synchronous contract.

## 3. Public interfaces

All values are caller-owned inputs or derived immutable results, with no generated identity, timestamp or permission. Versioned portable source, schema and data use schema version 1; parsed and validated handles are opaque, runtime-local and not portable. A consumer may exchange the original versioned values and reparse them. Unknown versions fail explicitly.

| Model / field | Type | Contents |
|---|---|---|
| Profile | Stable token | Exact supported language revision; descriptor exposes grammar/features, filter signatures, contexts, locale/format data version and hard ceilings. |
| Source | Version, profile, mode, text, fragments | All required; version integer 1; profile exact token; mode template or expression; text valid Unicode; map of unique literal fragment names to records containing required text and parameter schema; empty map allowed; no external references. Expression mode requires an empty fragment map. |
| Schema | Version, root fields, expected result type | Version 1 and root field map required; result type required for expression mode, absent for template mode. Each field descriptor has required type and optional boolean optional (default false); nullable is explicit (default false). Types: string (optional maxLength in code points), boolean, finite number (optional inclusive min/max), null, list (required item type, optional maxItems), record (required closed field map). All constraints must be within global bounds; reject contradictory constraints, extra descriptor fields, duplicate names, references and executable validators. |
| Bindings | Version, record | Explicit schema-conforming data snapshot; no undefined, prototypes, accessors, functions, proxies or cyclic structures. Caller supplies authorised provenance and time values if needed. |
| Options | Context, locale, zone, limits | Required context: plain-text, html-fragment, url-component or structured; locale BCP 47 defaults en-GB and zone defaults UTC, accepted only as declared by profile; optional lower limits map uses the named resources in §2 and positive integer values no higher than profile ceilings. Unknown fields or unsupported locale/zone reject. Exact profile and formatting data revision govern interpretation. |
| Parsed / validated representation | Opaque immutable handle | Tied to source/profile; validated handle additionally tied to schema/context/effective limits; no authority or portable serialisation. |
| Output | Context, profile, value | Complete text or typed JSON-compatible value; validated expected type; independent of mutable inputs. |
| Diagnostic | Code, optional source location | Stable source code; optional source location comprises root or fragment ordinal (zero-based in declared source order) and UTF-16 half-open start/end offsets within that source; never echo fragment names, source text, binding paths or values. Diagnostics ordered by phase and source order, with a deterministic first failure and omission flag for capped lists. |
| Result<T> | Discriminated success or failure | Required discriminator success/failure; success contains T only; failure contains primary code, outcome (rejected or failed), diagnostics list and boolean diagnosticsOmitted; no T. Outcome rejected for invalid/policy inputs, failed for internal malfunction. |
| Error catalogue | Canonical schema-1 Catalogue | Immutable source definitions below. |

No artefact-owned permissions; caller controls every invocation and disclosure.

| Typed operation | Input → Output |
|---|---|
| `describe-profile` | Profile → Result<Profile descriptor>; supported profile and limits/filter/context discovery |
| `parse-template` | Source, optional lower limits → Result<Parsed representation> |
| `validate-template` | Parsed representation, Schema, Options → Result<Validated representation> |
| `expand-template` | Validated template, Bindings → Result<Output>; validates actual bindings and effective limits; refuses expression-mode handles |
| `evaluate-expression` | Validated expression, Bindings → Result<typed value>; refuses template-mode handles; structured context only |
| `template-error-catalogue` | No input → immutable Catalogue; always available |

All six operations are synchronous; no side effects other than returning results. All portable records are closed, versioned where stated, with own data properties, no implicit defaults except those specified; validate lengths and cardinalities against §2. Public handles are opaque, not authority-bearing; a foreign instance or incompatible revision rejects rather than attempting to recover a private representation. The profile descriptor includes the grammar, context list, syntax and filter signatures with arity, operand and result types, constraints, examples, all named limits and locale/format identifiers, so consumers need not hard-code them. Validation reports structural and type problems even for unselected branches, and does not assert that every runtime value will be present or valid. All operations validate the applicable models and reject malformed, oversized or incompatible inputs. Parse may return syntax, feature, fragment, limit or version failures; validate adds schema, reference, type, context and option failures; expansion/evaluation add binding, filter-domain, escaping and execution-limit failures. Profile discovery rejects unsupported versions; every fallible operation has safe internal fallback. No implicit I/O, public HTTP endpoint, protocol service, bulk import/export or durable receipt (**CDC-09 Not Applicable**). Versioned value exchange above covers portability.

### Exact root TypeScript exports

The following declarations define the public surface. All properties are read-only; record maps are closed with respect to the appropriate schema, and arrays are dense. TypeScript cannot enforce these conditions at runtime; the engine must validate them. `Readonly` and the brands express immutability and opacity, not an authority grant. No public constructor or serializer is supplied for handles.

```ts
import type { Catalogue } from '@nuxt-layers/error-normalisation'
export type Profile = 'liquid-restricted-v1'
export type Mode = 'template' | 'expression'
export type TextContext = 'plain-text' | 'html-fragment' | 'url-component'
export type Context = TextContext | 'structured'
export type Scalar = string | number | boolean | null
export type Value = Scalar | readonly Value[] | Readonly<{ [key: string]: Value }>
export type Fields = Readonly<Record<string, Field>>
export interface Field {
  readonly type: ValueType
  readonly optional?: boolean
}
export type ValueType = (
  | { readonly kind: 'string'; readonly maxLength?: number }
  | { readonly kind: 'boolean' }
  | { readonly kind: 'number'; readonly min?: number; readonly max?: number }
  | { readonly kind: 'null' }
  | { readonly kind: 'list'; readonly item: ValueType; readonly maxItems?: number }
  | { readonly kind: 'record'; readonly fields: Fields }
) & { readonly nullable?: boolean }
export interface Fragment {
  readonly text: string
  readonly parameters: Fields
}
export interface Source {
  readonly version: 1
  readonly profile: Profile
  readonly mode: Mode
  readonly text: string
  readonly fragments: Readonly<Record<string, Fragment>>
}
export interface Schema {
  readonly version: 1
  readonly fields: Fields
  readonly result?: ValueType
}
export interface Bindings {
  readonly version: 1
  readonly record: Readonly<Record<string, Value>>
}
export interface Limits {
  readonly sourceBytes: number
  readonly fragments: number
  readonly nesting: number
  readonly schemaBytes: number
  readonly bindingBytes: number
  readonly dataDepth: number
  readonly schemaNodes: number
  readonly bindingNodes: number
  readonly parsedNodes: number
  readonly fragmentDepth: number
  readonly iterations: number
  readonly steps: number
  readonly processedBytes: number
  readonly outputBytes: number
  readonly intermediateBytes: number
  readonly diagnostics: number
}
export interface Options {
  readonly context: Context
  readonly locale?: string
  readonly zone?: string
  readonly limits?: Partial<Limits>
}
declare const parsedBrand: unique symbol
declare const validatedBrand: unique symbol
export type ParsedTemplate = { readonly [parsedBrand]: never }
export type ValidatedTemplate = { readonly [validatedBrand]: never }
export interface Output {
  readonly context: TextContext
  readonly profile: Profile
  readonly value: string
}
export type ErrorCode = `template-engine.${(
  'invalid-input' | 'unsupported-version' | 'invalid-syntax' |
  'unsupported-feature' | 'unknown-filter' | 'invalid-filter-arguments' |
  'filter-domain' | 'invalid-schema' | 'unknown-binding' | 'missing-binding' |
  'invalid-binding' | 'type-mismatch' | 'unknown-fragment' |
  'fragment-cycle' | 'incompatible-handle' | 'invalid-options' |
  'unsupported-locale' | 'unsafe-context' | 'unsafe-value' |
  'limit-exceeded' | 'internal'
)}`
export type Location =
  | { readonly source: 'root'; readonly start: number; readonly end: number }
  | { readonly source: 'fragment'; readonly ordinal: number;
      readonly start: number; readonly end: number }
export interface Diagnostic {
  readonly code: ErrorCode
  readonly location?: Location
}
export type Result<T> =
  | { readonly status: 'success'; readonly value: T }
  | { readonly status: 'failure'; readonly code: ErrorCode;
      readonly outcome: 'rejected' | 'failed';
      readonly diagnostics: readonly Diagnostic[];
      readonly diagnosticsOmitted: boolean }
export type FilterName =
  'default' | 'append' | 'prepend' | 'strip' | 'upcase' | 'downcase' |
  'replace' | 'split' | 'join' | 'size' | 'first' | 'last' | 'slice' |
  'sort' | 'plus' | 'minus' | 'times' | 'divided_by' | 'modulo' |
  'round' | 'escape' | 'url_encode' | 'format_number' | 'format_date'
export interface FilterArgument {
  readonly name: string
  readonly type: string
  readonly optional: boolean
  readonly named: boolean
  readonly defaultValue?: Scalar
  readonly constraint?: string
}
export interface FilterSignature {
  readonly name: FilterName
  readonly input: string
  readonly arguments: readonly FilterArgument[]
  readonly result: string
  readonly semantics: string
  readonly example: string
}
export interface ProfileDescriptor {
  readonly profile: Profile
  readonly schemaVersion: 1
  readonly grammar: string
  readonly features: readonly string[]
  readonly contexts: readonly Context[]
  readonly filters: readonly FilterSignature[]
  readonly limits: Limits
  readonly locales: readonly string[]
  readonly zones: readonly string[]
  readonly formattingRevision: string
  readonly unicodeVersion: string
  readonly cldrVersion: string
  readonly ecma402Edition: 13
  readonly dateStyles: readonly ('date' | 'time' | 'date-time')[]
}
export declare function describeProfile(profile: Profile): Result<ProfileDescriptor>
export declare function parseTemplate(source: Source, limits?: Partial<Limits>): Result<ParsedTemplate>
export declare function validateTemplate(parsed: ParsedTemplate, schema: Schema, options: Options): Result<ValidatedTemplate>
export declare function expandTemplate(validated: ValidatedTemplate, bindings: Bindings): Result<Output>
export declare function evaluateExpression(validated: ValidatedTemplate, bindings: Bindings): Result<Value>
export declare function templateErrorCatalogue(): Catalogue
```

The six function names correspond in order to the six discovery IDs above. The imported Catalogue is not re-exported; consume the canonical provider interface. The catalogue is immutable and has the exact definitions in the error table; there is no registration. Every successful result and nested object is immutable; no output shares mutable caller state. A successful expression result is the typed value itself, within the success envelope. `Schema.result` is mandatory for expression and forbidden for template; mode and context must agree. `Field.optional` controls absence; `ValueType.nullable` controls present null, independent of absence. Both default false. A null kind denotes only null. A format_date projection is a closed record with only date, time and date-time fields of string type; the literal key date-time is the sole exception to field identifier syntax, permitted only in this projection and its descriptor, accessed only through the format_date filter. The style argument must be one of those three string literals; an absent style is filter-domain. At least one style must actually be present. Bounds are inclusive, maxLength and maxItems are non-negative integers within applicable global ceilings, min/max finite within safe numeric magnitude; min must not exceed max. All nested descriptors are closed.

Descriptor strings state the complete grammar and filter signatures below, with named arguments, defaults, constraints and examples. Filters appear in the order of the filter name declaration; contexts are plain-text, html-fragment, url-component, structured; locales initially en-GB and zones initially UTC. Descriptor strings are informational, never executable extension points. Consumers use filter names and types for editor guidance, never implement an alternative interpreter.

### Error definitions

Use Error Normalisation's schema-1 Catalogue from its published root contract (see [Resources](RESOURCES.md)). Publish schemaVersion 1, source template-engine, revision initially the string `1`; inputCode, code and messageKey are identical full tokens prefixed `template-engine.` in the table. Every definition has severity error, retry no, except internal (severity error, retry unknown). No optional field, correction or parameters; source spans are separate restricted diagnostics. Invalid and limit failures are rejected; internal failure is failed; no output on either. Callers use canonical projection/disclosure, never expose raw errors; unknown mappings use shared fallback.

| Code suffix | Meaning / category |
|---|---|
| invalid-input | Malformed public value / invalid |
| unsupported-version | Unsupported schema or profile / invalid |
| invalid-syntax | Malformed grammar / invalid |
| unsupported-feature | Unsupported construct or mode / invalid |
| unknown-filter | Filter outside profile / invalid |
| invalid-filter-arguments | Incorrect filter arity or types / invalid |
| filter-domain | Invalid arithmetic, index or formatting value / invalid |
| invalid-schema | Malformed or inconsistent schema / invalid |
| unknown-binding | Undeclared binding or path / invalid |
| missing-binding | Required value absent or unhandled optional absence / invalid |
| invalid-binding | Supplied value violates schema / invalid |
| type-mismatch | Incompatible expression or result type / invalid |
| unknown-fragment | Missing fragment or undeclared parameter / invalid |
| fragment-cycle | Recursive fragment graph / invalid |
| incompatible-handle | Wrong mode, profile, schema or invalid handle / invalid |
| invalid-options | Invalid limit or option / invalid |
| unsupported-locale | Unsupported locale, zone or formatting profile / invalid |
| unsafe-context | Unsafe interpolation, escaping or output context / invalid |
| unsafe-value | Executable, cyclic or unsafe data shape / invalid |
| limit-exceeded | Any deterministic work, depth, memory or size ceiling exceeded / invalid |
| internal | Unexpected engine failure / internal |

Use canonical shared catalogue types, not duplicate definitions. No retry with unchanged rejected input; callers may correct input or lower workload. Failure classification never infers business outcome.

## 4. Roles, permissions and data protection

No library principal, role, permission, session or tenant authority. Source owners authorise template selection, every disclosed binding, execution and output use, including previews and rechecks after revocation; the engine cannot recover withheld data. Treat templates and values as untrusted serialisable data; apply the inert-input boundary in §2. Reject reserved prototype keys (including constructor, prototype and __proto__), prototype traversal and dangerous constructs; never invoke supplied code or implicit coercion within the supported input contract. Use only own data properties; no dynamic evaluation, ambient globals or external access. Caller controls literal markup, URL eligibility and downstream sanitisation.

The caller establishes the trusted installation, active account, effective tenant and authorised owning group/resource before selecting a template or fetching each binding. Public, personal, group/organisation, tenant and installation-wide templates use the same library; scope and sharing are decided by their source owner, not by template names or binding contents. Public output uses only explicitly public projections; a public template may also be rendered privately with separately authorised private bindings but the result is not public. Cross-tenant composition requires independently authorised source and destination disclosures for every scope; no parentage, membership, administrator status or installation role implies access. Preview has the same disclosure boundary as final rendering. Browser execution receives only data already permitted for that viewer; protected reads, execution authorisation and publication are enforced server-side, not by trusting a client validation result. Recheck current permission and applicable policy before externally disclosing or committing output; on context change, sign-out, revocation or missing authority, abandon pending work and clear caller-held private previews/handles/results. A retained handle or previous successful evaluation never grants permission. Caller caches, if justified, isolate by installation, tenant, resource, effective viewer/disclosure scope, source/schema/format revision, options and authorised data freshness; do not put private content in shared caches or public SSR state. No implicit cross-installation sharing. The engine has no owned permissions or identity fields, and cannot infer or attest access. Process only necessary data; no retention, telemetry, raw diagnostics, secrets or personal values in errors. Caller owns lawful purpose, tenant isolation, privacy, disclosure, retention and accountable evidence of business operations. There are no owned log, audit or messaging events because execution has no external side effect and the library cannot establish actor, trusted time or business outcome. Source owners may report actual engine failure/limit outcomes through their own approved diagnostic definitions and Logging contract, with operation identifier, safe catalogue code, profile revision, outcome, bounded duration and correlation only; routine editing mistakes are feedback, not logs. Source owners audit template administration, authority, publication and any required access evidence through Audit; their evidence gate is not satisfied by engine success. Observability may measure aggregate call counts, duration and rejection/limit rates through the caller, without template/binding data or per-person tracking. Logging outage does not change the pure result; mandatory evidence failure is handled by the source before committing/disclosing. No independent library reporting, diagnostic access, event subscription or background activity. Library success proves only a transformation. Source owns policy, entitlement, approval, quotas and publication decisions; caller-supplied limits cannot weaken engine ceilings. Review permissively licensed dependencies and applicable ASVS controls under the Security Standard.

## 5. Dependencies and composition

Direct framework-independent TypeScript package with compiled public exports for supported Node and browser runtimes. No service, Nuxt inheritance, provider, network or infrastructure connection. Error Normalisation is a required design/type-only contract for source errors; callers select runtime projection independently. No runtime dependency on Configuration, Publisher, Page Builder, File Library, Rich Text, Clock or Localisation; data and locale are explicit values. Source owners resolve Configuration policy/defaults and Profile preferences in authorised context and supply only the effective options and bindings. The engine applies profile ceilings, then the caller's lower limits, then its documented defaults for omitted settings; no ambient or account-wide fallback. A caller requiring a policy setting must refuse affected work if it cannot establish its effective value. Clock-dependent temporal formatting occurs at the source boundary; unavailable Clock or missing authorised display projection disables the affected render, not an independent interpreter or a fabricated date. Content translations are selected by the source; the engine never fetches or translates templates. Page Builder requires this engine for expression-enabled pages; visual authoring without expressions remains independent. Missing or incompatible engine disables expression-enabled behaviour or rejects rendering; no competing interpreter or unsafe fallback.

Per-call options (§3) are validated against the selected profile; no owned settings store, secret, registration, service readiness, migration or shutdown. Direct consumption from this contract alone; no artificial composition operation. Compatible releases preserve accepted syntax, types, outputs, error meanings and bounds; incompatible changes require a distinct profile or major contract revision, explicit caller selection and consumer acceptance. No silent migration or reinterpretation of stored source. Publish supported runtime and formatting data versions. **Not Applicable (CDC-20, 23):** no provisioned resources or service lifecycle.

## 6. Presentation, help and internationalisation

**Not Applicable (CDC-28–29):** no GUI, routes, navigation or embedding component. Page Builder and other consumers own authoring, preview, accessible interaction and permission controls. Safe output context semantics in §2 apply to presentation (CDC-30); consumers enforce WCAG and safe rendering.

The profile descriptor supplies authoritative grammar, variable/filter guidance and typed signatures to consuming expression editors. **Not Applicable (CDC-31, native help):** no standalone user-help journey or Help runtime contribution; developer guidance belongs in root CONTRACT.md and consuming owners provide contextual help from the profile. The following examples cover notification, reusable fragment and typed expression authoring.

Locale-sensitive formatting follows §2. Source message references in §3 cover every error; presenting owners own accessible localised wording for their presentation, approved fallback and translations under ADR-0011, without rendering source values. Their initial en-GB catalogue covers every `template-engine.*` reference with clear corrective guidance and no parameters; the profile and error catalogue remain language-neutral. No library-owned presentation, translated operation result or separate UI catalogue is necessary because the library draws nothing. Consumers may show bounded source locations only to authorised authors of that source. Localised template content remains source-owned; an unavailable required translation is resolved or refused by that source, not silently substituted by the engine.


## 7. Consumer examples

These examples use the target root exports. Supply only inert, authorised values; the sample data below is synthetic. No user permission is represented by a handle.

```ts
import { parseTemplate, validateTemplate, expandTemplate, evaluateExpression,
  describeProfile, templateErrorCatalogue } from '@nuxt-layers/template-engine'
import type { Source, Schema, Bindings } from '@nuxt-layers/template-engine'

const source: Source = {
  version: 1, profile: 'liquid-restricted-v1', mode: 'template',
  text: "Hello {{ name }}! {% render 'notice', total: total %}",
  fragments: { notice: { text: "Total: {{ total | format_number }}",
    parameters: { total: { type: { kind: 'number' } } } } }
}
const schema: Schema = { version: 1, fields: {
  name: { type: { kind: 'string' } },
  total: { type: { kind: 'number' } }
}}
const bindings: Bindings = { version: 1, record: { name: 'Alex', total: 1234.5 } }
const parsed = parseTemplate(source)
if (parsed.status === 'success') {
  const checked = validateTemplate(parsed.value, schema, { context: 'plain-text' })
  if (checked.status === 'success') {
    const rendered = expandTemplate(checked.value, bindings)
    // success.value.value === 'Hello Alex! Total: 1,234.50'
    // Source owner checks authority again before sending the notification.
  }
}
const expr = parseTemplate({ version: 1, profile: 'liquid-restricted-v1',
  mode: 'expression', text: 'quantity | times: 2', fragments: {} })
if (expr.status === 'success') {
  const checked = validateTemplate(expr.value, { version: 1,
    fields: { quantity: { type: { kind: 'number' } } },
    result: { kind: 'number' } }, { context: 'structured' })
  if (checked.status === 'success') {
    const result = evaluateExpression(checked.value, {
      version: 1, record: { quantity: 3 } })
    // success.value === 6, not '6'
    // quantity: '3' is invalid-binding; correct the source projection, not the schema.
  }
}
const profile = describeProfile('liquid-restricted-v1')
const errors = templateErrorCatalogue()
```

In production check each failure discriminator, handle the canonical code through authorised Error Normalisation projection and refuse rendering. Do not display an unchecked engine result. The descriptor supplies editor guidance. The catalogue contains every listed error, in table order. Examples below are substitutions in plain-text unless a context is specified; structured expression uses the expression without the delimiters. Lists and records in examples are schema-declared bindings, not list/record literals in the language.

| Expression or template | Binding / context | Expected value |
|---|---|---|
| `{{ optional \| default: 'none' }}` | optional string absent | none |
| `{{ false \| default: true, allow_false: true }}` | plain-text | false |
| `{{ 'ab' \| append: 'c' }}` | — | abc |
| `{{ 'bc' \| prepend: 'a' }}` | — | abc |
| `{{ ' a ' \| strip }}` | — | a |
| `{{ 'a' \| upcase }}` | — | A |
| `{{ 'A' \| downcase }}` | — | a |
| `{{ 'aaa' \| replace: 'a', 'x' }}` | — | xxx |
| `'a,,b' \| split: ','` | structured list of string | ["a","","b"] |
| `{{ items \| join: ',' }}` | items = ["a","b"] | a,b |
| `{{ '😀a' \| size }}` | — | 2 |
| `{{ items \| first }}` | items = ["a","b"] | a |
| `{{ items \| last }}` | items = ["a","b"] | b |
| `{{ 'abcd' \| slice: -2, 1 }}` | — | c |
| `items \| sort` | structured, items = [2,1,1] | [1,1,2] |
| `{{ 2 \| plus: 3 }}` | — | 5 |
| `{{ 2 \| minus: 3 }}` | — | -1 |
| `{{ 2 \| times: 3 }}` | — | 6 |
| `{{ 3 \| divided_by: 2 }}` | — | 1.5 |
| `{{ -5 \| modulo: 2 }}` | — | -1 |
| `{{ -2.5 \| round }}` | — | -3 |
| `{{ name \| escape }}` | name = <x>, html-fragment | &amp;lt;x&amp;gt; (literal encoded text) |
| `{{ name \| url_encode }}` | name = a b/é, url-component | a%20b%2F%C3%A9 |
| `{{ 1234.5 \| format_number }}` | en-GB | 1,234.50 |
| `{{ display \| format_date: 'date-time' }}` | display = {"date-time":"24 Dec 2026, 10:00"} | 24 Dec 2026, 10:00 |
| `<p title="{{ name }}">{{ name }}</p>` | html-fragment; name = <x> | literal `<p title="&lt;x&gt;">&lt;x&gt;</p>` |
| `prefix/{{ name }}` | url-component; name = a b | prefix%2Fa%20b |
| `{% for item in items offset: 1 reversed %}{{ forloop.index }}:{{ item }};{% else %}empty{% endfor %}` | items = ["a","b","c"] | 1:c;2:b; |
| `{% assign x = 'ok' %}{% capture y %}{{ x }}!{% endcapture %}{{ y }}` | — | ok! |
| `{% if true %}yes{% elsif false %}no{% else %}other{% endif %}` | — | yes |
| `{% unless true %}no{% else %}yes{% endunless %}` | — | yes |
| `{% case 2 %}{% when 1, 2 %}yes{% else %}no{% endcase %}` | — | yes |
| `a  {{- 'b' -}}  c` | — | abc |

A missing optional value outside default/null comparison gives missing-binding. `{{ 3 | divided_by: 0 }}` gives filter-domain. A dynamic URL attribute such as `<a href="{{ name }}">x</a>` is rejected unsafe-context; instead construct/validate the URL in the consuming owner and use its safe composition surface. A raw or include tag is unsupported-feature; an unknown filter is unknown-filter. A fragment cycle is fragment-cycle even when its branch would not run. Expression mode rejects tags and non-empty fragments. The expected result schema is checked before return.

## 8. Contract reconciliation

| Other artefact | Direction and boundary | Contract evidence / required behaviour |
|---|---|---|
| Error Normalisation | Required design/type dependency only. Engine owns catalogue definitions; Error Normalisation owns canonical schema-1 Catalogue and projection. | Published root contract declares `Catalogue`, `Definition`, category invalid/internal, retry no/unknown, severity error and token rules. The engine's 21 definitions fit those bounds; no imported runtime function. Caller projects failures using the provider's public contract; provider unavailability never alters the engine result. |
| Clock | Caller formats temporal values before invocation; no engine dependency. | Published Clock contract exposes `format(value: Value, options?: DisplayOptions): string`. Choose source-authorised value, locale and zone and provide the resulting display strings; Template Engine receives a closed record, not a temporal object or Clock port. Absent required projection rejects affected rendering. |
| Configuration | Originating caller, effective settings and declarations remain its responsibility. | Published Configuration contract supplies source-authorised effective configuration; caller projects locale, limits and bindings; no import, setting or fallback in engine. Unavailable mandatory settings refuse affected work. |
| Publisher | Potential source owner for approved template definitions, bindings and publication. | Published Publisher contract is headless and owns registered content/revisions and publication. Template Engine does not add a Publisher endpoint, mutate state or presume a new Publisher export. Only a source owner's explicit authorised snapshot crosses this boundary. |
| Page Builder | Conditional downstream consumer, required in expression-enabled modes. | Its published target [public contract](https://github.com/nuxt-layers/page-builder/blob/master/CONTRACT.md) (§5) and authoritative conceptual design reconcile `describeProfile`, `parseTemplate`, `validateTemplate`, `evaluateExpression` and `templateErrorCatalogue`: version-1 expression source (empty fragments), closed input schema and required property result type, structured context, explicitly authorised inert binding record and lower limits. Page Builder validates the returned value against its registered property, owns safe rendering, deadlines, cancellation, aggregate budgets and disclosure rechecks. It obtains Clock display projections at the source boundary. Absence or incompatibility refuses affected expressions without disabling visual-only authoring. No dependency on Page Builder or inferred Page Builder API. |
| Rich Text, Export, File Library, Storage, Localisation, Profile, IAM, Audit and Logging | Responsibilities of callers and respective owners, not providers of engine services. | No direct integration, types, permissions or network interface consumed. Source owns safe trees, document encoding, authorised retrieval, account and tenant authority, translation, evidence and disclosure. Engine accepts only authorised explicit data and returns a result; unavailable owner services are handled at their own boundary. |

The dependency graph has no runtime edges to any other artefact. No provider contract needs a breaking change to support the engine. The Page Builder consumer boundary is reconciled, including the five applicable operation IDs, failure semantics and caller-side budgets. Page Builder has published its target root contract; implementing it and demonstrating consumer G4 conformance remain separate Page Builder delivery work. Neither is required to implement or mock the engine independently. There is no unresolved provider interface required by this library.

## 9. Verification and compatibility

For a contract-conformant substitute implement the same six root exports, immutable handles and discriminated results, closed model validation, grammar, type checking, output semantics, limits, deterministic formatting and catalogue. Simulate internal failure as the declared safe failure, without throwing or leaking source. A fixture-only stub is acceptable only for explicitly enumerated public inputs and outcomes in an isolated consumer test; it is not a complete engine and must not enter production. A substitute does not grant permissions: the caller must enforce disclosure, isolation, permission revocation, policy and source ownership with real or independently contract-conformant authority at the caller boundary.

| Acceptance ID | Required evidence (not execution evidence) |
|---|---|
| TE-C01 | Clean Node and browser consumers import only the root; all six operations and types usable without Nuxt, dependency implementation imports, registration, network or storage; integration within 50 capability-specific lines. |
| TE-C02 | Every supported construct and filter has positive and negative coverage; grammar full-consumption, Unicode whitespace, literals, precedence, definite assignment, null/absence, fragments, cycles, loops and scope; output and structured results exact, inputs unchanged. |
| TE-C03 | Every ceiling at, below and above boundary; cumulative steps, bytes and intermediate accounting; immutable reusable handles and independently concurrent calls; stale, forged, foreign and incompatible handles reject. No partial result. |
| TE-C04 | Every catalogue code and outcome verified; unknown mapping generic; source/fragment locations bounded, deterministic, no source or binding data, no raw exceptions. Authorised disclosure only; no logging/audit side effects. |
| TE-C05 | Reject executable or cyclic values in supported inert-input boundary, dangerous keys, accessors, unknown schema fields, malformed portable records, unsafe contexts and generated syntax. Exercise each HTML position, control-flow context, URL encoding, context tag conflict, downstream sanitisation and format projection absence. |
| TE-C06 | Equal effective inputs, exact profile/formatting revision and ceilings produce equivalent results across reference Node and all supported browser engines; profile negotiation and unsupported versions fail explicitly; numerical rounding, locale and Unicode goldens. Measure p95 and peak memory against workload and methodology in §2. |
| TE-C07 | Independent Page Builder expression validation/preview/render plus another source owner with fragment, number/date projections and publication. Consumer authorises and isolates public/private, tenant, group and personal projections; deny cross-tenant data and revoke between preview and disclosure, switch account, cancel or expire external request, fail absent policy/display projection or missing engine; visual-only mode remains usable. |
| TE-C08 | Schema and declaration consistency; independent mock and consumer cases; owner maps each approved language, ownership and acceptance requirement to contract behaviour, implementation and G3/G4 evidence before acceptance. |

Apply the governing capability, engineering, TypeScript, privacy and security standards and accepted ADRs in [Resources](RESOURCES.md). Package releases and profiles preserve accepted syntax, type behaviour, escaping, limits and error meanings. Breaking changes require explicit new profile or major contract and owner-approved consumer migration; no silent reinterpretation, deprecated feature removal, or fallback parser. Changing a formatting revision is observable and requires explicit compatibility assessment and selection. No runtime implementation or release is authorised by these verification requirements.
