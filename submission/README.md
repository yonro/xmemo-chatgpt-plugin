# ChatGPT supplementary update

The 1.0.3 candidate targets the ChatGPT tool definitions in MemoryOS revision
`067945f793144b413ee74400b575ee5336b9fc6e`. These files describe the target,
not a scan of a deployed endpoint or a successful signed-in acceptance test.

- `chatgpt-app-submission.json`: the existing listing and five positive and
  three negative review cases, plus one read-only project-state case. Its 23
  tool names, annotations, and justifications match that revision's descriptor.
- `connected-tool-contract.json`: ChatGPT descriptions and exposed parameter
  names from the same revision. Names are the union across each tool's actions,
  not the full schema or permission to use an action.
- `prompts.json` and the three synthetic screenshots remain unchanged.

## Reviewer fixture

In the authorized synthetic review account, prepare one project named
**Continuity Review** with an active **Review checklist** checkpoint and a
pending handoff whose summary is **Verify the package**. The state-reading
case should return both without writing, acknowledging, or contacting anyone.
If the account lacks the fixture or the host does not expose the tool, mark the
case not run rather than substituting a different project or creating records
during the read. Keep sign-in details out of the repository and ZIP.

The ZIP contains the plugin and skills, not submission materials. Deployment,
a host tool rescan, signed-in acceptance, and dashboard submission are separate.
