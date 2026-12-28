# Product knowledge

Short, reviewed notes about how this product behaves, quoted from tracked
Markdown and tied to the source files they explain. An agent is shown a note
when its task matches or it touches a tied path.

## When to set it up

- The owner asks for it, or agents keep rediscovering the same behaviour.
- Knowledge is off by default. Writing and publishing notes does not turn it
  on, and only the owner decides to turn it on.

## Steps

Work in a broker session worktree when the repository uses the broker.

1. **See what is missing.** `aethyme knowledge coverage` (add `--json` for
   fields, or directories to report only those). It counts files and lines of
   tracked source that no record governs, by directory, most changed first.
2. **Write area notes.** One file per area, `docs/areas/<area>.md` or the
   repository's equivalent, outside dot directories. A note states what the
   code does today; how-to guides, designs and plans stay separate documents.
   Commit it: quotes come from the commit.
3. **Select the passages** in `.aethyme/knowledge/selection.json`:

   ```json
   {"domain": "product",
    "documents": [
      {"slug": "queue-limit", "kind": "requirement", "title": "Queue limit",
       "path": "docs/knowledge/queue.md", "first": 3, "last": 9,
       "language": "en"}]}
   ```

   - `domain` and `slug` are short lowercase names joined with hyphens.
   - `kind`: `document` (default), `concept`, `capability`, `component`,
     `decision` or `requirement`. Only the last two can be approved. Use
     `requirement` for a rule the product must keep, which the owner may make
     binding, and `document` for a description of how something works.
     Choose first: a published record's kind cannot change.
   - A passage is 1 to 80 lines and at most 4096 bytes of a tracked `.md`
     file of at most 256 KiB, outside dot directories. Source comments cannot
     be cited: write the rule in Markdown. A selection holds at most 512
     documents in 512 KiB, ids included, and 16 subdomains; a request to
     `curate` or over MCP, 64 documents and 64 KiB.
   - Omit `id` for a new record. Publishing fills it in. Keep the ids and
     every existing entry afterwards: a removed entry stays published and is
     no longer refreshed.
4. **Have the notes disproved. Required before publishing.** A second agent
   that did not write them, or a person, tries to disprove each sentence from
   the code, its callers and the whole body of every test it cites. The author
   corrects, and changed sentences are checked again. With no second agent,
   make a fresh pass in a new session and say that is what was done. In
   experience, 4 to 35% of an author's claims were wrong: mostly absolute
   words ("never", "only", "every"), claims about callers, and tests that did
   not prove the sentence. Also check mechanically (a script or `rg`) that
   every path, symbol and test name exists. That does not replace the review.
5. **Publish.** It needs both variables and `--allow-write`:

   ```sh
   export AETHYME_KNOWLEDGE_K6=1 AETHYME_KNOWLEDGE_K2=1
   aethyme knowledge publish --allow-write
   aethyme knowledge publish --allow-write --confirm <digest>
   git add -f .aethyme/knowledge
   ```

   The first call writes nothing and prints the excerpts, the changes and a
   digest. Read them, then confirm. Published excerpts are public: never
   quote a secret or private data. An interrupted run can leave `.publish-*`
   files in `.aethyme/knowledge`: check `git status` before committing.
6. **Tie records to paths** in `.aethyme/knowledge/delivery.json`, using the
   ids from the selection. Publishing does not do this: every new record needs
   its own `governs` entry. List only paths the note really describes.

   ```json
   {"schema_version": 1,
    "governs": {"requirement_queue-limit_XXXXXXXXXX": {"paths": ["src/queue/"]}}}
   ```

   A path is a file, or a directory ending in `/`. Prefer the directory when
   the note covers all of it: it still applies after a file is split or
   added. No patterns. `gates` may
   name gates from `.aethyme/gates.toml`. `"people_only": ["docs/x.md"]`
   keeps records from a source out of unprompted delivery.
7. **Check.** `aethyme knowledge coverage` shows the new total (it rejects an
   invalid `delivery.json`). Then
   `AETHYME_KNOWLEDGE_K4=1 AETHYME_KNOWLEDGE_K6=1 aethyme knowledge brief "<a likely task>"`
   should cite the note. Commit the note, the catalogue and the rules together.
8. **Turn it on**, only when the owner asks: `[knowledge]` with
   `enabled = true` in `.aethyme/config.toml`, merged to the default branch.

## Writing a good note

- The first sentence is what an agent sees. Unprompted delivery shows about
  220 characters of one record, 150 each of two, 100 each of three, and
  drops headings. `brief` shows about 180. Put the rule first.
- Keep titles under 64 characters; longer ones are cut in delivery.
- Do not invent rules. If the code and the intent disagree, say so to the
  owner instead of writing either as fact.

## Drafts and approved records

A published record is a draft: advisory, and labelled as such. A requirement
or decision becomes binding only when the owner approves its wording with a
typed answer. **An agent never approves its own records**, and never types or
runs the answer for the owner.

1. `aethyme knowledge ask <record-id>` (one to three ids, with
   `AETHYME_KNOWLEDGE_K6=1`).
2. Show its message to the owner word for word.
3. The owner answers. Then `aethyme knowledge apply`.

## Keeping it current

- A change to behaviour updates its note in the same change, and the changed
  sentences get the step 4 check.
- `source_check` in a brief says whether a quote is `current`, `moved` or
  `changed`. A changed quote is withheld until republished.
- `publish` follows a passage that only moved within its file. One whose text
  changed, or appears twice, stays as published and is listed: commit the
  note, check `first` and `last`, and preview with `--refresh <id>`.
- When a note moves or splits, keep each `id`, update `path`, `first` and
  `last`, and preview. When code moves or splits, update the `governs` paths
  and the names in the note: publishing does neither.
- `publish` refuses a selection that would reword an approved record. Ask the
  owner first; replacing approved wording goes through `knowledge curate` and
  a new approval.
- Run `coverage` again after large changes.
