# Activity log

Newest first. Each entry: date, email (subject and sender), decision, what changed, what is pending.
Kept up to date by Claude Code sessions opened from the VIFM Cockpit (see CLAUDE.md).

---

## 24 Dec 2026: Full screen for the decision steps (website)

- **Email:** none. Aiman asked for this directly in a Claude Code session, not through the cockpit, so there is no email to mark "Done".
- **Decision (Aiman):** the Financing, Investing and Operating decision screens show in full screen on every device, phones included, so the learner sees only the decision. Scope chosen: the website (finplay.viftraining.com). Each step opens in full screen by itself, with an "Exit full screen" button to bring the normal page back. Aiman then said to push, merge and deploy.
- **What changed:** repository `AimanSadeq/finance-gamification`, branch `feat/full-screen-decisions`, pull request #181, merged to `main` as `eef92e1` on 24 Dec 2026 at 16:11 UTC. Live on finplay.viftraining.com at 16:13 UTC. Nothing changed in this repository (the mobile app).
  - In full screen the page puts away the site header, the market news wire, the hedge desk, the case study button, the results under the step, the report download button and the footer. The banners that say who may act stay, and market shocks stay as one slim line.
  - The board fills the window on laptops and tablets. On phones it runs from edge to edge and the page scrolls a little to reach the totals. The operating board uses the window's full width and height.
  - Nothing is stored: every step opens in full screen again.
- **Pending:**
  - A wider check of the change (more window sizes, the pop-ups, typing amounts, a code review) was still running when it was merged. Anything it confirms goes into a second pull request, to be merged only on Aiman's word.
  - Aiman to say whether the market news wire, the hedge desk, the case study button or the language switch should stay visible in full screen.
  - The mobile app in this repository has no decision boards yet, so it does not have this view. Not asked for.
  - The research amendments log in the website repository has no entry for this change. Add one only if Aiman asks.
