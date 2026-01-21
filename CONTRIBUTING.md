# Contributing to Bedrock Framework

This framework is meant to evolve through community input. Improvements, clarifications, and new examples are welcome.

---

## Ways to Contribute

### 1. Improve Existing Documentation

If something is unclear or could be explained better:
- Open an issue describing the confusion
- Or submit a PR with improved wording

### 2. Add Examples

The `claude-md-guide/examples/` folder can always use more examples:
- Different tech stack patterns (Vue, Angular, Swift, Kotlin, etc.)
- Different architecture patterns
- Real-world CLAUDE.md snippets that worked well

### 3. Share Prompts

If you've developed prompts that work well for specific scenarios:
- Debugging prompts
- Refactoring prompts
- Code review prompts

### 4. Report Issues

If something in the framework doesn't work as expected:
- Open an issue with details
- Include what you tried and what happened

---

## Contribution Guidelines

### Keep It Generic

This framework is intentionally tech-stack agnostic. Contributions should:
- Work across different technologies when possible
- Clearly mark tech-specific content as examples, not requirements
- Avoid prescribing specific tools (e.g., "use Redux" vs "choose a state management approach")

### Maintain the Philosophy

Contributions should align with the core philosophy:
- Documentation-first development
- Context engineering over prompt engineering
- Fresh conversations per phase
- Research before implementation

### Be Concise

The framework should be comprehensive but not bloated. Contributions should:
- Add value without excessive verbosity
- Consolidate related information
- Remove redundancy

---

## Pull Request Process

This section explains how to contribute changes step-by-step. If you're new to open source, don't worry — the process is straightforward once you've done it once.

### Step 1: Fork the Repository

A "fork" is your own copy of this repository on GitHub. You'll make changes to your fork, then ask us to pull those changes into the main repository.

1. Go to [https://github.com/snook550/bedrock-framework](https://github.com/snook550/bedrock-framework)
2. Click the **Fork** button in the top-right corner
3. GitHub will create a copy at `https://github.com/YOUR-USERNAME/bedrock-framework`

### Step 2: Clone Your Fork Locally

"Cloning" downloads your fork to your computer so you can edit the files.

```bash
# Replace YOUR-USERNAME with your GitHub username
git clone https://github.com/YOUR-USERNAME/bedrock-framework.git

# Navigate into the project folder
cd bedrock-framework
```

### Step 3: Create a Branch for Your Changes

Always create a new branch for your changes. This keeps your work organized and makes it easier to manage multiple contributions.

```bash
# Create and switch to a new branch
git checkout -b your-branch-name
```

Use a descriptive branch name like `improve-api-examples`, `add-vue-patterns`, or `fix-typo-in-readme`.

### Step 4: Make Your Changes

Edit the files using your preferred text editor or IDE. You can also use Claude Code to help you make changes.

### Step 5: Commit Your Changes

Once you're happy with your changes, save them to git.

```bash
# Stage all your changes
git add .

# Commit with a descriptive message
git commit -m "Add Vue.js state management examples"
```

Write a commit message that clearly describes what you changed and why.

### Step 6: Push Your Changes to GitHub

Upload your branch to your fork on GitHub.

```bash
git push origin your-branch-name
```

### Step 7: Create a Pull Request

A "pull request" (PR) asks the repository owner to review and merge your changes.

1. Go to your fork on GitHub (`https://github.com/YOUR-USERNAME/bedrock-framework`)
2. You'll see a banner saying your branch was recently pushed — click **Compare & pull request**
3. Alternatively, click the **Pull requests** tab, then **New pull request**
4. Write a clear title and description:
   - What did you change?
   - Why does this improve the framework?
   - Any context that helps reviewers understand your contribution
5. Click **Create pull request**

### Step 8: Respond to Feedback

After you submit your PR:
- The repository owner will review your changes
- They may approve it, request changes, or ask questions
- If changes are requested, make them in your local branch, commit, and push again — the PR will update automatically
- Once approved, your changes will be merged into the main branch

### Keeping Your Fork Updated

If time passes between when you forked and when you want to contribute again, your fork may be behind the main repository. To update it:

```bash
# Add the original repository as a remote (only needed once)
git remote add upstream https://github.com/snook550/bedrock-framework.git

# Fetch the latest changes from the original repository
git fetch upstream

# Switch to your main branch
git checkout main

# Merge the latest changes into your main branch
git merge upstream/main

# Push the updates to your fork
git push origin main
```

Then create a new branch from the updated main for your next contribution.

---

## What Makes a Good Contribution

### Good: Clarifying Ambiguity

"The write-spec prompt didn't explain what to do if Claude Code asks about features outside my PRD scope. I added a section on handling scope expansion requests."

### Good: Adding Examples

"I use Go/Gin for my backend. I added an example for API conventions in a Go context to complement the existing Python/TypeScript examples."

### Good: Fixing Errors

"The process documentation referenced a prompt file that doesn't exist. Fixed the path."

### Less Helpful: Opinionated Changes

"I changed the CLAUDE.md.starter to require 100% test coverage because that's best practice."

(This is opinionated — the framework should let users decide their own standards.)

---

## Questions?

Open an issue with your question. Community discussion helps improve the framework for everyone.
