# Document Work Prompt

Use this prompt at the end of each Phase 3 implementation session to document what was done and commit changes.

---

## When to Use

After you've:
1. Completed implementation for a phase
2. Tested and verified everything works
3. Are ready to close out the phase

---

## The Prompt

```
Good work.

Make sure all of this is done in the codebase:

I need you to document everything you accomplished.

1. **Write a phase summary document** and save it in the same directory as the implementation plan.
   - Filename: Phase-[X]-Summary.md
   - The goal is to create something I can hand to team members to quickly understand what was built in this phase.
   - Include:
     - What was built
     - Key implementation decisions
     - Files created or modified
     - How to verify it works
     - Any issues encountered and how they were resolved

2. **Update the implementation plan** by marking completed steps with [x].

3. **Commit all changes** to git with a clear commit message that references the phase number.
```

---

## Extended Version (with Team Update)

If you maintain a team update document for cross-team communication:

```
Good work.

Make sure all of this is done in the codebase:

I need you to document everything you accomplished.

1. **Write a phase summary document** and save it in the same directory as the implementation plan.
   - Filename: Phase-[X]-Summary.md
   - The goal is to create something I can hand to team members to quickly understand what was built.

2. **Update the implementation plan** by marking completed steps with [x].

3. **Create or update the Team Update document** with:
   - What we are working on
   - Where to find the implementation plan
   - What has been done so far
   - Where to find the phase summaries
   - What files have been changed

4. **Commit all changes** (code + documentation) to git.
```

---

## Model Selection Tip

After implementation is complete, consider switching to **Sonnet 4.5** for this documentation step.

Sonnet is often more verbose and detailed than Opus, making it better suited for writing comprehensive phase summaries and team updates. Use Opus for the hard implementation thinking, then use Sonnet to document what was built.

---

## After Documentation

1. Verify the phase summary was created
2. Verify the implementation plan was updated
3. Verify changes were committed
4. Type `/exit` to end the conversation
5. Type `clear` in your terminal
6. Start fresh for the next phase
