# Phase 1: Mock Up

This phase captures your initial idea and transforms it into a visual mockup that can be used to write a detailed specification.

---

## Prerequisites

- A device with a voice recording app (iPhone Voice Memos, etc.)
- Access to Claude.ai (web interface)
- Access to an AI image generation tool (Google AI Studio, Midjourney, etc.)

---

## Step 1: Record Your Idea

1. Open a voice recording app.
2. Find a quiet time to walk around and think through your feature idea.
3. Record yourself describing:
   - What you want to build
   - How it should work
   - What screens or interactions are involved
   - Any specific behaviors or edge cases you're thinking about
4. Don't worry about being polished. The goal is to capture your raw thoughts.
5. When finished, get a transcript of the recording (many apps transcribe automatically).

**Why voice recording?**

Walking and talking engages different parts of your brain than typing. It helps you think through the feature more naturally and often surfaces considerations you wouldn't think of while staring at a blank document.

---

## Step 2: Create the PRD with Claude.ai

1. Open Claude.ai in your browser.
2. Copy the transcript from your voice memo.
3. Paste the transcript and ask Claude to help you clarify your jumbled thoughts into a cohesive PRD (Product Requirements Document).

**Example prompt:**
```
I recorded a voice memo describing a feature I want to build. Here's the transcript.
Help me turn this into a clear, well-organized PRD.

[paste transcript here]
```

4. Review Claude's response and iterate:
   - Remove any features you don't want
   - Add anything that's missing
   - Clarify any ambiguities
   - Ensure the scope is tightly defined

5. Continue back-and-forth until the PRD accurately represents what you want to build.

6. Copy the finalized PRD text.

**Key principle:** The PRD should be tight and focused. If you find yourself adding "nice to have" features, stop. Those belong in future PRDs, not this one.

---

## Step 3: Create Visual Mockup

1. Open your AI image generation tool.
2. Paste your finalized PRD and ask the AI to create a visual mockup.

**Example prompt:**
```
I have a PRD for a feature I want to build. Please help me create a detailed
visual mockup of this feature. Follow the PRD exactly and don't take any
liberties with the scope. Stick strictly to what's described.

[paste PRD here]
```

3. Review the generated mockup.
4. Iterate to refine the visuals:
   - Adjust layouts that don't match your mental model
   - Clarify any screens that are unclear
   - Add any missing screens or states

5. Continue until the mockup accurately represents what you're trying to build.

**Note:** The mockup doesn't need to be pixel-perfect. It's a communication tool to help Claude Code understand what you're building.

---

## Step 4: Save Artifacts

1. Take screenshots of each screen from the mockup.
2. Name each screenshot descriptively (e.g., `Home-Screen.png`, `Settings-Modal.png`).
3. Create a folder for this feature in your documentation directory:
   ```
   Documentation/Overviews and Summaries/[Feature Name]/
   ```
4. Save the screenshots to this folder.
5. Save the finalized PRD as a markdown file in the same folder (e.g., `PRD.md`).

---

## Deliverables

By the end of Phase 1, you should have:

```
Documentation/Overviews and Summaries/[Feature Name]/
├── PRD.md
├── Screen-1.png
├── Screen-2.png
└── ... (additional screenshots as needed)
```

---

## Common Mistakes

**Too much scope:** The PRD tries to cover everything the feature could ever do. Focus on the minimum viable version.

**Vague requirements:** "The user should be able to manage their data" — what does "manage" mean? Be specific.

**Missing states:** The mockup shows the happy path but not error states, empty states, or loading states.

**Assuming behavior:** "It works like [other app]" — Claude Code doesn't know what other apps do. Be explicit.

---

## Next Step

Proceed to **Phase 2: Spec Creation** to turn your PRD and mockups into a detailed technical specification.
