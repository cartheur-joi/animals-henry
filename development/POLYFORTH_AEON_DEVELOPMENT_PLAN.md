# Henry polyForth AEON development plan

## Purpose

Move Henry's conversational behaviour from the preserved Compact Framework
baseline into a standalone VOL00-01b/polyForth runtime, without changing the
fundamental input contract: AEON receives text and returns text. The legacy
application remains the behavioural oracle.

The baseline source is:

`/home/cartheur/ame/aiventure/aiventure-github/animamea-studio/Cartheur.Animals.CF/`

It is a text conversational engine, not a speech-recognition implementation.
Its path is:

```text
input text
  -> normalise and split sentences
  -> construct pattern / previous-reply / topic path
  -> trie match with literal, _ and * precedence
  -> expand AEON template
  -> reply text and updated conversation state
```

## Architecture

Henry has no Linux companion. The deployed system is the VOL00-01b/polyForth
runtime plus its local power, motor, audio, and input hardware.

During development, a Linux desktop may supply voice recognition and act as a
serial terminal. It is a development/test instrument, not a required Henry
runtime component.

```text
microphone
  -> PocketSphinx on development desktop
  -> recognised text over serial/USB
  -> polyForth AEON runtime on VOL00-01b
  -> reply text over serial/USB
  -> desktop display, log, and trace comparison
```

The same text-input boundary can later accept an embedded keyword recogniser or
other local speech peripheral.

## Text protocol

Use a small, versioned, line-framed protocol during bring-up:

```text
IN 42 HELLO HENRY
OUT 42 HELLO I AM HENRY
ERR 42 INPUT_TOO_LONG
```

Requirements:

* Sequence numbers make request/reply correlation explicit.
* Input and output have fixed, documented maximum lengths.
* The parser rejects malformed frames safely and never blocks motor safety.
* Transcript records include raw recognised text, optionally corrected text,
  normalized path, reply, state changes, duration, and errors.
* The protocol remains transport-neutral so USB serial can later be replaced by
  a local peripheral link without changing AEON.

## AEON compilation model

Do not parse XML or construct the C# object graph on Volatco. An offline AEON
compiler, run on a development computer, will convert versioned `.aeon` assets
into a compact runtime image:

```text
AEON XML
  -> token dictionary
  -> packed trie
  -> template bytecode
  -> string pool
  -> SPI-flash image and/or polyForth blocks
```

The polyForth runtime will provide:

* Tokenisation, normalisation, and sentence splitting.
* A bounded, non-recursive packed-trie walker.
* The baseline precedence: literal, `_`, then `*`.
* Conversation state: previous reply, topic, predicates, mood, and wildcard
  slots.
* A bounded template-bytecode interpreter.
* Explicit memory, recursion, output-length, and execution-step limits.

Use integer token IDs and flat storage in flash rather than dynamic dictionaries
or XML structures. The compiler, corpus, and generated image must all carry a
version and checksum.

## Compatibility order

Implement AEON semantics in this order, proving each stage against baseline
golden traces before adding the next:

1. Literal patterns, `_`, `*`, `<that>`, and `<topic>` path matching.
2. Literal response text and `<star>` substitution.
3. `<set>`, `<get>`, `<that>`, `<random>`, and `<think>`.
4. `<srai>` with strict depth and total-step limits.
5. `<condition>`, person substitutions, case transforms, and sentence helpers.
6. Other required handlers identified by corpus coverage.

Dynamic learning/evaluation handlers are deferred unless a golden trace proves
they are essential to Henry's selected personality.

## Development stages

### 0. Freeze the oracle

* Checksum the selected AEON corpus and configuration.
* Create a representative golden suite: greeting, identity, unknown input,
  wildcard capture, topic switch, previous-reply (`that`) match, random reply,
  predicate update, mood-dependent reply, and timeout/rejection.
* Record text input, expected text output, expected normalized path, and state
  deltas from the Compact Framework runtime.

**Exit:** a reviewable corpus of behavioural traces independent of the old GUI.

### 1. Define and test the serial text boundary

* Implement the framed `IN`/`OUT`/`ERR` protocol in a desktop harness.
* Feed typed text to begin with; add PocketSphinx after protocol behaviour is
  stable.
* Record raw recognition and corrected-text replays separately so speech errors
  cannot be mistaken for AEON compatibility errors.

**Exit:** the desktop can replay a trace and compare the returned reply exactly.

### 2. Build the offline AEON compiler

* Parse the source XML off-target.
* Assign stable token and template IDs.
* Emit a packed trie, string pool, bytecode templates, source mapping, checksum,
  and compiler manifest.
* Add a desktop reference interpreter for the emitted image before loading it on
  Volatco.

**Exit:** compiled data reproduces the selected golden traces on a desktop.

### 3. Bring up the minimal polyForth matcher

* Load a deliberately small personality subset from flash.
* Implement fixed-size buffers, matcher limits, and visible diagnostic counters.
* Compare serial replies and state changes to the same desktop trace set.

**Exit:** a Volatco matcher reproduces literal, wildcard, `that`, and topic
traces without timeout or memory corruption.

### 4. Add template semantics incrementally

* Implement handlers in the compatibility order above.
* Add a trace for every newly supported handler and every discovered deviation.
* Make unsupported bytecode return an explicit, logged compatibility error;
  never silently substitute behaviour.

**Exit:** the selected Henry personality reaches agreed trace coverage.

### 5. Integrate embodiment safely

* Convert reply text into bounded, high-level behavioural intents only.
* Keep motor timing, TB6612FNG control, battery protection, and safe stop below
  the conversational runtime boundary.
* Verify that malformed input, a stalled matcher, serial loss, and a runtime
  reset leave all motors safe.

**Exit:** conversation can request a gesture, but cannot directly energize a
motor direction or alter a power rail.

### 6. Evolve local voice input

* Keep PocketSphinx as the desktop test source while AEON compatibility work
  continues.
* Prototype an embedded, limited-vocabulary recogniser only after the text
  runtime is stable: microphone front end, sampling, voice activity detection,
  features, and keyword/template matching.
* Preserve the same text protocol at the hand-off point.

**Exit:** replacing the desktop recogniser does not require any AEON change.

## Non-negotiable boundaries

* The C# baseline defines conversational behaviour, not hardware control.
* Linux desktop tools are permitted for development and test, never required in
  the deployed Henry.
* The conversational runtime cannot directly control PWM, H-bridge direction,
  charging, battery protection, or power rails.
* Every generated runtime image must be reproducible from versioned source data
  and its compiler manifest.
* A hardware watchdog and default-safe motor state remain effective if the
  conversational runtime crashes or hangs.
