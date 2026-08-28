# TODO — what is knowingly not done

Gaps, accepted trade-offs and deferred work. Nothing in `README.md` or `DESIGN.md`
may imply a control or a feature that only this file knows is missing.

## Upstream vocabulary the docs still name

Both design documents describe the upstream agent's task-messaging surface using
tool names that upstream has since replaced with a per-task **mailbox**: one
envelope, three tools (`send_message`, `reply`, `wait`), and a `new_task` that is
always concurrent. `send_message_to_task`, `wait_for_task`, `wait_for_message`,
`answer_subtask_question` and the `is_background` parameter no longer exist there.

Nothing in this repo BREAKS — the dispatch layer here is the Claude Agent SDK's
`query()`/`resume`, not the upstream tools — but a reader comparing against
upstream is sent to names that are gone. Update on this repo's own cadence:

- [ ] **`DESIGN.md`** — the dispatch-primitive sentences (`Task`/`new_task`/
      `wait_for_task` → SDK `query()`/`resume`, twice), the `WorkflowTask.ts` →
      `server/executor.ts` migration-table row, and the peer-messaging item that
      names `send_message_to_task` as the upstream direct-message plane. The
      upstream primitive to name is `new_task` plus `wait` on the spawner's
      mailbox; the direct-message plane is `send_message`.
- [ ] **`slang_specs.md`** — the `tools:` example list, and the `peers:` section
      (its prose and the "Relationship to stake/await" table row), which use
      `send_message_to_task` for the direct-message permission. Note also that
      "mailbox" in this document means the executor-mediated stake/await routing;
      upstream now uses the same word for the per-task envelope box, so the two
      senses need distinguishing wherever they meet.
