# focuspass.com

The public page of the FocusPass sign-in domain (GitHub Pages from `gh-pages`, mirrored from GitLab).

Google Safe Browsing listed this domain as "Deceptive pages" while it served an unfilled event theme: demo
password and mail forms, a second theme demo under `saas/`, invented speakers and sponsors, and priced
"Buy Pass" buttons (FocusApiary/infrastructure#823, #1732). A listing on this domain puts Chrome's red warning
in front of the sign-in page, so:

- Publish only true content about FocusPass. No theme demo pages, placeholder text, invented people or prices.
- No forms and no third-party scripts on this site.
- A redesign starts from these pages, not from the old theme in git history.

## Who lands a merge request on gh-pages
focuspass is under WorldEnterpriseGroup/Overview#22 note 1043975, with its five limits
(FocusApiary/infrastructure#1732 note 1078958, point 4). An agent may land a green merge request on
`gh-pages` with `hyperharness ship`, within these:

1. One written Admiral ruling per merge request, for the head it names, with checks green on that head.
2. Dependency, CI and script changes only. The site's words, forms, prices and legal text are not covered
   (nor photos or payments): they go to Atlas each time.
3. Read the live checks on `gh-pages` after the merge, and fix a failure forward.
4. This yes covers mtcottages, globalenterprise and focuspass only. Renovate automerge stays off.
5. It changes the rule, not access. Ship as the seat's own account: no use of Matthew's account, no
   administrator token, no branch setting changed to get past a refusal.

Hold: when you open a merge request into `gh-pages`, keep it a Draft and run
`hyperharness hold set --ref WorldEnterpriseGroup/focuspass!<iid> --as weg --reason "<why>"` at once. The WEG
Commander releases it (`hyperharness hold release`) when the ruling for that head is written; a new head needs the
hold again (WorldEnterpriseGroup/Overview#55).
