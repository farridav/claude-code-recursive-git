# Repos that need a look first, and squash merges

- The pane leads with the repos that need a look, in a block for each top folder, and counts the clean ones in one line.
- **Remove merged** now finds squash-merged branches, which it used to leave behind. In a workspace of 39 repos that made 13.
- The buttons that clear worktrees sit under the header, where a long list can’t push them out of sight.
- The tree in the transcript, the band and what Claude is told are unchanged.

The same redesign in the other mods: [handoff](https://github.com/farridav/claude-code-handoff/blob/main/docs/changes/2026-12-12-tinted-panes.md), [ports](https://github.com/farridav/claude-code-ports/blob/main/docs/changes/2026-12-12-tinted-panes.md), [pull-requests](https://github.com/farridav/claude-code-pull-requests/blob/main/docs/changes/2026-12-12-tinted-panes.md).

```mermaid
flowchart TD
  tree["Clean worktree on another branch, nothing unpushed"] --> same{"At the main branch’s tip?"}
  same -->|yes| new["New: left alone"]
  same -->|no| anc{"Its commits in the main branch?"}
  anc -->|yes| merged["Merged"]
  anc -->|no| squash["Squash the branch into one commit no branch points at"]
  squash --> cherry{"git cherry finds the same change in the main branch?"}
  cherry -->|yes| merged
  cherry -->|no| open["Open: left alone"]
```

| File | Change | Reason |
| --- | --- | --- |
| `hooks/ui.tsx` | New: the header, tinted blocks and actions | An action is an icon with a tooltip on the desktop and a word in a terminal, decided in one place |
| `hooks/git.ts` | Finds squash merges, and gives a tree’s state in words | Teams that squash saw nothing to clear |
| `hooks/register.tsx` | Blocks that fold, rows with icons, clean repos counted | 39 repos were one long list |
| `types/index.d.ts` | Adds whether the clean repos are shown | The pane’s state |
| `scripts/smoke.ts` | Real squash-merged and open branches | Only git can say whether the check is right |
| `tests/` | Follows the new rows | Keeps the behaviour above checked |
| `CONTRIBUTING.md` | Rewrites the pane style | So the four panes stay alike |
| `Makefile` | Claude Code 2.1.345, TypeScript 5.9 | Older builds refuse an icon in a button; TypeScript 5.6 gives up on the API types |
| `README.md`, `docs/images/` | Describes the new pane, with fresh screenshots | The old ones showed the old pane |

## Duplication noticed, not acted on

- `hooks/ui.tsx` is copied into each of the four repos, differing in its icons and in whether a block folds. They publish separately, so sharing it would need a package and a build step.
- `marks` (the tree’s symbols) and `stateWords` (the pane’s words) in `hooks/git.ts` walk the same states. A third way to show them would be the time to share the list.
