# Working on Scribe with Claude

Scribe is Michael's dictation app (Android keyboard and floating button, plus
the Windows app in `windows/`). It shares one GitHub account with Inkwell and
his other projects, so the same limits apply here.

## GitHub limits

On Nov 6, 2026 Michael's GitHub account was suspended for too much automated
activity. It was restored on Nov 9, 2026, and Michael gave the go-ahead for
normal GitHub use the same evening. These limits stay in force so it does not
happen again. They apply to every Claude thread, agent and session that touches
this repository.

- One builder at a time: never run several agents or threads that push to
  GitHub at once, across ALL of Michael's projects (they share one GitHub
  account). Build big features one part after another.
- Commit in batches, not after every small edit. One pull request per finished
  feature or fix. Add follow-up fixes to the open PR instead of opening new
  ones.
- Fixing a failing check and re-running it is fine without asking (Michael
  relaxed this on Nov 11, 2026: the suspension came from many agents at once,
  not from re-runs). Re-run a flaky job at most once; if it fails again, stop
  and tell Michael.
- Never loop GitHub's API (bulk issues, comments, labels or branches).
- If GitHub returns any rate-limit error, stop all GitHub activity and tell
  Michael.
- If the account is ever suspended again: don't commit, push or open PRs until
  Michael says GitHub is restored and gives the go-ahead. Work can be planned
  and built on a local copy, but nothing goes to GitHub.

## Publishing

Michael's rule (Nov 14, 2026): when a build is finished and its checks pass,
merge it and let it publish without waiting for him, then tell him it is live.
Merging to main is what publishes: `android.yml` makes the APK the phone
downloads, and `windows.yml` (only when `windows/` changes) replaces the
Windows installer. Check that the run for the merge is green before saying it
is live. Server changes go out from the inkwell repository instead.

## Copies of the code away from GitHub

The code must never live only on GitHub. After each batch of work, save a copy
(a tar of the working folder with its .git, or a git bundle) to the project's
shared files under `code-backup/`.

## The server is in the Inkwell repository

Scribe's server half (its Supabase functions and tables) lives in
`supabase/` in the `inkwell` repository, not here. Server changes go there.

## Artifact pages that keep data

If you build a Claude artifact page for Scribe that uses the artifact
database, the data `onSnapshot` hands back is read-only (frozen). Writing to it
fails silently. Deep-copy it first (`structuredClone(d.data())`) before keeping
or changing it.
