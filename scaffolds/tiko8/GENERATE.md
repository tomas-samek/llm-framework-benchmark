# Tiko 0.8.0 golden scaffold

Generated once (2026-12-01), committed untouched. Every trial copies this tree. This
is the **0.8.0** counterpart to `scaffolds/tiko6/notify/` (0.6.0): same archetype
command, newer pinned version. For the `tiko-080` cell.

> **Generated from Maven Central, not `~/.m2`.** As for 0.6.0, the archetype was
> resolved into an empty `-Dmaven.repo.local`, so a locally installed pre-release
> archetype can't be picked up. The jar used has sha1
> `b1cdc36c49f8d3457bf4b6682b1e9d0c88b8cbe6`, the same as the `.sha1` Central publishes
> for `tiko-archetype:0.8.0`. 0.8.0 was the latest release on Central (`maven-metadata.xml`
> `<release>`) when the scaffold was generated.

Changes vs 0.6.0 worth knowing before reading results against this scaffold (diffed
against `scaffolds/tiko6/notify/`, ignoring line-ending noise):

- **Typed signal for undecodable records.** `.ai-skills/tiko-build/reference/kafka.md`
  now says the bundled `JsonKafkaSerializer` raises `io.tiko.UndecodablePayloadException`
  for every decode failure, and shows a `KafkaIngestErrorDecider` that branches on it
  ("never on message text or stack frames"). The 0.6.0 cell's two v2 misses (Haiku
  h55-01 and h55-12) were deciders that looked for an `IOException` in the cause chain,
  which 0.6.0 never attached, so they SEEKed ~15 s before skipping. The default is
  unchanged: `poison-record-policy` is still **`SEEK`**, and the docs still advise
  against `SKIP` in general, which contradicts Stage-1 spec §6 (log and skip a message
  that can't be deserialized).
- **Bridge semantics spelled out.** `kafka.md` adds a section on when the offset commits
  (when the event reaches the bus, not when handlers succeed), `null` returns from a
  `@KafkaSource` bridge (commit, publish nothing) and from a `@KafkaSink` (send
  nothing), and the bridge shapes that are now compile errors (source and sink on one
  topic in one module, two sources on one topic in one consumer group, non-public
  bridges, parameterized payloads).
- **Tests:** the fake-broker test example moved to `@TikoTest` + `@TikoTestOptions`
  with an `await()`.
- **New `reference/kotlin.md`**, linked from `CLAUDE.md` for Kotlin or Gradle + KSP
  projects. Not relevant to this Java/Maven scaffold.
- `CLAUDE.md` (242 → 268 lines) mostly gains section headings; the run command is now
  `mvn compile exec:java`, and the `override` example uses the builder form.
  `tiko-build/SKILL.md`, `events.md` and `api-signatures.md` change along the same lines.
- `pom.xml`: `tiko.version` `0.6.0` → `0.8.0`, `maven-compiler-plugin` 3.13.0 → 3.16.0,
  `exec-maven-plugin` 3.2.5 → 3.6.1. `.mcp.json` differs only by the version. `Main.java`
  differs only in its Javadoc run command.

## Command (run from `scaffolds/tiko8/`)

    mvn archetype:generate \
        -Dmaven.repo.local=<empty temp dir> \
        -DarchetypeGroupId=io.github.tomas-samek \
        -DarchetypeArtifactId=tiko-archetype \
        -DarchetypeVersion=0.8.0 \
        -DgroupId=eu.bench.notify \
        -DartifactId=notify \
        -Dversion=1.0.0-SNAPSHOT \
        -DinteractiveMode=false

Do NOT hand-edit the generated tree: the archetype's bundled `CLAUDE.md`,
`.ai-skills/`, and `.mcp.json` are part of the as-shipped condition and must remain.

## After generation

    cd notify && mvn -q -Dmaven.repo.local=<same dir> -DskipTests package   # confirm the scaffold builds

Verified 2026-12-01 (JDK 21, Maven at `W:\tools\apache-maven`): builds against a clean
repository resolving only from Central. `target/` removed before committing.

## Contestant prompt

The 2026-10 Tiko prompt in `RUNNING.md`, with only the version in the third rule changed
to `0.8.0`.
