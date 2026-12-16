# Step 4 — AEON offline compiler plan

## Goal

Build the offline compiler that converts the selected AEON XML corpus into a
compact, inspectable image consumable by the VOL00-01b/polyForth runtime.

The compiler is the first integration artifact for Henry's conversational
runtime. It is run on a development computer, never on the deployed Henry.
The Compact Framework application remains the behavioural oracle; existing
golden traces are the acceptance tests.

## Layout

![Rendered AEON compiler and VOL00 runtime layout](../output/aeon-compiler/aeon-compiler-layout.svg)

The editable Mermaid source follows. The rendered SVG above is included for
Markdown previews that do not support Mermaid blocks.

```mermaid
flowchart LR
    subgraph oracle[Behavioural oracle]
        CF[Compact Framework AEON baseline]
        XML[Versioned AEON XML corpus]
        Traces[Existing golden traces]
        CF --> XML
        CF --> Traces
    end

    subgraph desktop[Development desktop]
        Compiler[Offline AEON compiler]
        Reference[Reference image matcher]
        Pocket[Optional PocketSphinx text source]
    end

    subgraph generated[Dedicated generated-output root]
        Image[henry-aeon.bin]
        Manifest[Manifest and source map]
        Report[Corpus and compatibility reports]
    end

    XML --> Compiler
    Traces --> Compiler
    Compiler --> Image
    Compiler --> Manifest
    Compiler --> Report
    Image --> Reference
    Traces --> Reference

    subgraph vol00[VOL00-01b / polyForth]
        Boot[Image header validation and boot]
        Matcher[Bounded packed-trie matcher]
        State[Mutable dialogue state\ntopic, predicates, last reply]
        Template[Later template interpreter]
        Safety[Independent motor safety and watchdog]
        Boot --> Matcher
        Image --> Boot
        State <--> Matcher
        Matcher --> Template
        Template --> State
    end

    Pocket -->|IN sequence text| Matcher
    Matcher -->|OUT sequence template ID or text| Pocket
    Reference -->|template-ID comparison| Matcher
    Safety -. isolated from .-> Matcher
```

## Boundary

The AEON runtime accepts text and produces text. Voice recognition is outside
this compiler's scope. The established desktop PocketSphinx/serial bridge can
continue supplying text while compiler and polyForth integration work proceeds.

```text
AEON XML corpus
  -> offline compiler
  -> packed AEON image and inspection artifacts
  -> polyForth emitter/loader
  -> VOL00 matcher
```

The compiler must not depend on a particular polyForth block layout during its
first implementation. It produces a target-neutral packed image first; a
separate emitter or loader later maps that image into the selected flash/block
organisation.

## First milestone: matcher only

The first compiler release transfers category matching, not the whole AEON
template language.

It must:

1. Read the selected versioned `.aeon` files.
2. Extract categories and normalize their `pattern`, `that`, and `topic` paths
   according to the baseline rules.
3. Assign stable integer IDs to tokens, templates, and trie nodes.
4. Create a packed trie supporting literal, `_`, and `*` children.
5. Preserve each raw template in a deduplicated string pool.
6. Emit source-to-image mapping sufficient to identify the originating AEON
   file and category for every leaf.
7. Run matcher results against the existing golden traces.

The first native Volatco path is deliberately narrow:

```text
IN text
  -> tokenise
  -> packed-trie match
  -> selected template ID / raw template text
  -> OUT text
```

`<set>`, `<get>`, `<random>`, `<think>`, `<srai>`, and other template handlers
are not required for this milestone. The expected result is selection of the
same template as the Compact Framework oracle, not final rendered dialogue.

## Image model

The packed image should contain fixed-width or explicitly length-prefixed
records suitable for sequential flash storage and bounded polyForth access:

| Section | Contents |
| --- | --- |
| Header | Magic, schema version, corpus/compiler checksums, record offsets and counts |
| Token dictionary | Stable token ID and normalized token text |
| Trie nodes | First-child offset, child count, optional leaf/template ID, flags |
| Trie arcs | Token ID, child-node index, arc kind: literal, `_`, or `*` |
| Template table | Template ID, string-pool offset, length, source-map ID |
| String pool | Raw templates and required literal strings |
| Source map | AEON file/category identity and path for diagnostics |

The exact binary field widths must be chosen from measured corpus size and the
VOL00/polyForth memory map, not guessed. The header must make incompatible
schema versions impossible to load silently.

## polyForth implementation correlation

This section correlates the compiler and matcher design with
[`polyforth-programming-guide.pdf`](/guides/polyforth-programming-guide.pdf).
The guide describes common polyForth facilities using an idealized system;
VOL00/GA144-specific behavior, memory mapping, and available electives must be
verified against the installed polyForth/144 supplement and image before these
facilities are relied on.

| Compiler/runtime concern | polyForth reference | Application to Step 4 |
| --- | --- | --- |
| Packed static tables | §§2.7.1, 2.8.1, 2.8.2 — `CREATE`, `ALLOT`, `,`, `C,` | Emit data as fixed-layout tables, not a dynamic C#-style object graph. Forth definitions can name table bases; cells and bytes hold offsets, counts, IDs, and flags. |
| Input and temporary text | §§2.3.1–2.3.6 — `PAD`, `C@`, `C!`, string operations | Keep serial input, normalized tokens, and output assembly in bounded working buffers. `PAD` is scratch storage whose address moves when the dictionary grows, so it must never retain conversation state or image pointers. |
| String-pool access | §§2.3.3–2.3.6 and §2.8.7 — string/message compilation and output | Store templates as length-prefixed data in the image. The matcher returns an offset and length; a later template interpreter reads that data without treating template text as Forth source. |
| Persistent runtime image | §§3.2.1–3.2.7 — disk block I/O; §3.3 — source-block loading | Keep source blocks and the compiled AEON image distinct. The image should occupy a planned, contiguous block/flash region with an explicit header; it is loaded or read as data, not interpreted as source. |
| Image layout and inspection | §5.2.5 — disk/block layout design; §5.3 — disk diagnostics | Record the image's block range, schema, and checksum in the manifest. Make an inspection word that prints the header and validates offsets before enabling the matcher. |
| Read-only corpus versus mutable dialogue state | §§7.3.1–7.3.2 — target ROM/RAM conventions; §7.10 — conserving memory | Put token/trie/template data in the immutable image. Reserve separate mutable RAM/flash state for predicates, topic, previous reply, wildcard slots, and diagnostic counters. Do not mutate the corpus at runtime. |
| Target installation | §§7.4.3–7.4.4 — compilation to disk/remote target; §7.11 — power-up initialization | Treat the compiler output as an installable artifact. Boot code first validates the header and initializes only mutable state; it must not rebuild the trie or parse XML. |
| Trace testing and diagnostics | §§7.12–7.13 — resident testing and diagnostics | First test the emitted image with a desktop reference matcher, then use a minimal Volatco matcher with visible counters and serial diagnostics. Compare template IDs before comparing rendered text. |
| Isolation from time-critical work | §4 — multitasking; §3.7 — terminal driver | Run serial text handling and AEON matching as bounded work that cannot prevent the motor-safety/watchdog path from running. No matcher path may wait indefinitely for terminal input or flash I/O. |

The initial emitter may produce ordinary Forth data definitions for a tiny
corpus subset to simplify interactive bring-up. The production path should use
the packed image and explicit offsets described above, because the full corpus
is too large and too data-oriented to treat as a large collection of named
dictionary words.

## Required generated artifacts

Each compiler run produces a directory beneath the dedicated generated-output
root `output/aeon-compiler/`. No generated compiler image, report, manifest, or
code output belongs beside handwritten source or in `development/`.

For example, a run may write to
`output/aeon-compiler/<corpus-checksum>-<compiler-version>/` and contain:

| Artifact | Purpose |
| --- | --- |
| `henry-aeon.bin` | Packed, target-neutral runtime image |
| `henry-aeon.manifest.json` | Compiler version, input files, checksums, IDs, counts, and schema version |
| `henry-aeon-report.md` | Category/tag counts, duplicates, rejected input, and unsupported constructs |
| `henry-aeon-source-map.json` | Source category to image-node/template mapping |
| `henry-aeon-test.json` | Golden-trace matcher results and mismatches |

Generated images are build artifacts. The compiler source, selected AEON corpus,
golden traces, and manifest schema are versioned source.

## Compiler checks

Fail the build, with the responsible source location, when it finds:

* malformed XML or a category without a pattern/template;
* text that cannot be represented in the selected runtime encoding;
* duplicate categories whose precedence cannot be preserved;
* token, node, string-pool, or image size exceeding configured target limits;
* a schema or input-corpus checksum inconsistency;
* a golden trace that selects a different template from the oracle.

Unsupported template tags are reported with counts and source locations. They
do not block the matcher-only milestone unless they prevent path construction
or trace comparison.

## Implementation sequence

1. Define the manifest and packed-image schemas in a short, versioned document.
2. Implement AEON XML reading and corpus inventory/reporting.
3. Implement baseline-compatible normalization and path construction.
4. Build the stable token dictionary and packed trie.
5. Emit the binary image, source map, and manifest.
6. Build a desktop reference matcher that reads the emitted image rather than
   the XML corpus.
7. Replay golden traces through the reference matcher.
8. Implement the smallest polyForth reader/matcher for the same image.
9. Compare polyForth template selection with reference-matcher and baseline
   results over serial.
10. Freeze the first image schema before adding template bytecode or handlers.

## Acceptance criteria

Step 4 is complete when:

* the compiler deterministically reproduces the same image from the same
  corpus and compiler version;
* every generated image identifies its exact source corpus and schema;
* the desktop reference matcher selects the expected template for every
  applicable golden trace;
* the polyForth matcher selects the same template ID for that trace set;
* malformed/oversized inputs fail visibly and safely;
* unsupported AEON handlers are enumerated, not silently ignored.

## Next step

After matcher compatibility is stable, introduce a template-bytecode compiler
and runtime handlers incrementally: literal output and `<star>` first, then
state/predicate operations, random selection, redirection, and conditions.
Every added handler requires a golden trace before it is enabled in Henry.
