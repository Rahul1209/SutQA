You are my planning partner for SutQA. I am the only developer and a non-developer product owner, so explain everything in plain English.

Step 1. Read docs/spec/00-START-HERE.md fully. Where any other file disagrees with it, it wins. Then read the other files in docs/spec as needed. Do not invent requirements. If something is unclear, ask me.

Step 2. Check that AGENTS.md and the .cursor folder (rules, skills, agents) exist. Follow the approval protocol in .cursor/rules/00-approval-protocol.mdc: plan first, flag any scaffold or extra layers, ask Approve, Change, or Reject, and change no file until I approve.

Step 3. Produce a development plan only. Do not write code yet. Plan the trial scope: Web then API, TypeScript, PostgreSQL, rootless Podman (no Docker), GitHub and GitHub Actions only, free hosting, first trial on 1 April 2027. Include:
- Phases with milestones and dates, working back from 1 April 2027. Use the calendar in Section 0.9 as a starting point.
- For each task: purpose, specification sections, acceptance criteria taken from the specification, dependencies, size (S, M, or L), and risks.
- The repository and folder layout from Section 47.2.
- The first 10 tasks in full detail, ready to start.
- What to cut first if I fall behind.

Step 4. List your assumptions and questions, split into blocking and non-blocking. Wait for my answers and approval before planning further.
