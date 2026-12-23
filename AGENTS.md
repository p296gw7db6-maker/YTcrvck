# YouPipe · Fork workflow v1

This section governs work on this fork. Existing project constraints still apply. Inherited examples, schedules and role descriptions do not authorize any action.

Confirm the target Flutter project and separate static checks from a real Android test.

1. Read README.md, STATUS.md and applicable project instructions. Verify the current branch, base commit, existing changes and open work. Coordinate overlaps before editing. Keep the upstream project separate.
2. Turn the request into one usable outcome with acceptance criteria, environment, limits, one implementer, one review owner and one task branch. For precise tasks follow the specification. For creative tasks compare two options and build one. For review tasks deliver findings with evidence and make no edits.
3. Within approved scope make reversible choices, test, correct and demonstrate. Preserve existing work. Stop at a permission boundary or blocking dependency. No secrets, private data, spending, force pushes, default branch changes, publication, upstream PRs, merges, deletions or permission changes without separate approval.
4. Lead with the result and how to try it. Link the exact change, purpose, evidence, missing checks, local versus remote state and next decision in the task or STATUS.md. One writer updates the handoff at a milestone. The independent reviewer checks that revision without editing.
5. On a model change repeat three fixed tasks against the same baseline. Vary one instruction, record quality, intervention and measured usage. Require clear benefit and owner approval before changing shared rules.

Optional Claude Code check in a supported session:

```text
/goal Report the branch, verified baseline and one acceptance check using only public project documentation and git metadata. If unavailable, identify the gap and stop. No edits or external actions.
```

---

# AGENTS.md

YouPipe: a Flutter (Android) YouTube client. It copies the YouTube Android UI and uses our own branding (the cylinder-in-a-screen logo). It's the sibling of YouPipe Music (`D:\claude\YouPipe Music`, repo SanuSanal/YouPipe-Music), and reuses that app's approach:
- browse, search, comments and account calls go through a pure-Dart InnerTube client (the `WEB` client on www.youtube.com);
- streams, captions, storyboards and chapters come from NewPipeExtractor.

## Before planning or changing code

1. Read `docs/README.md`, then the doc for every area your task touches. At minimum, read `docs/architecture.md`. `PLAN.md` holds the overall plan and the open decisions.
2. Respect the decisions recorded in the docs. Don't reverse one silently. If a task needs to change one, say so to the user and update the doc.

Decisions that are easy to break by accident:

- **No YouTube.js or other JS client.** Browse, search and account stay in `lib/innertube/` (pure Dart).
- **Stream URLs come from NewPipeExtractor** through the Kotlin channel. InnerTube `/player` URLs stop at about 1 MB without a PO token.
- **Each stream source has its own User-Agent.** The DASH streams and the muxed stream can come from different InnerTube clients, and a URL only plays with its own client's User-Agent (docs/streaming.md).
- **Comments are parsed in Dart** (`parseComments`); NewPipeExtractor v0.26.5 misses comment avatars (docs/innertube.md).
- **Optional features register through hooks** in `lib/features.dart`; core screens don't import them (docs/architecture.md).
- **The UI must match YouTube Android**, with YouPipe branding. Never ship YouTube logos or YouTube Sans.

## After making changes

- **Update the docs in the same change** when you alter architecture, a decision, an endpoint or parser behaviour, or the status in `docs/roadmap.md`. Any added, removed or changed network call or platform channel also goes in `docs/apis.md`.
- **Keep docs modular:** edit the relevant `docs/*.md`, or add a new module (linked from `docs/README.md`).

## Working rules

- **Verification:**
  - `flutter analyze` must report no issues.
  - Run `flutter test`, and run `flutter test --tags live --run-skipped` when InnerTube code changes.
  - Format with `dart format -l 120`.
- **On the device:** use the SDK adb (`%LOCALAPPDATA%\Android\sdk\platform-tools\adb.exe`), not the "Minimal ADB" on PATH. See `docs/testing.md`.
- **Secrets and personal data:**
  - Never commit cookies, signed-in responses or personal data. Fixtures must have `ip=` and visitorData scrubbed.
  - Never type Google credentials; the user signs in themselves.
- **Git:** commit only when asked. End commit messages with the attribution line the environment provides.
