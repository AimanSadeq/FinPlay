# Activity log

Newest first. Each entry: date, email (subject and sender), decision, what changed, what is pending.
Kept up to date by Claude Code sessions opened from the VIFM Cockpit (see CLAUDE.md).

---

## 28 Dec 2026: One line on top of a phone in full screen, and view-only as a chip in the row (website)

- **Email:** none. Aiman sent a laptop screenshot in the same Claude Code session, so there is no email to mark "Done".
- **Decision (Aiman):** drop the title on phones; the view-only notice must not be a line of its own taking space from the whole screen, it is to be incorporated somewhere else. Aiman saw first pictures and said "merge" while a round of independent checks was still running.
- **What changed:** repository `AimanSadeq/finance-gamification`, branch `fix/full-screen-one-line-phone`, pull request #183, merged to `main` as `a019d32` on 28 Dec 2026 at 10:18 UTC. Live on finplay.viftraining.com at 10:20 UTC. Nothing changed in this repository (the mobile app).
  - View-only: in full screen the banner above the page is put away on every device. The control row carries a chip instead (an eye and "View-only"; on a phone the eye alone). A tap or a click shows the full sentence with the leader's name. With full screen off the banner is back.
  - Phones in full screen: one line on top (the view tabs, the eye, "More" as three dots, the full-screen button). The title, the sync chip and the team and round badges are behind "More". On a 390px phone as a view-only member the board starts 62px down (it was 131px after #182 and 219px before it).
  - Not asked for, done to make room: the timer is no longer drawn on a facilitator's phone in full screen (the site header never showed it on phones); the tabs no longer slide away on scroll, since the one line stays at the top.
- **Pending:**
  - The independent checks of this change were still running at merge time. Anything they confirm goes into a follow-up pull request, to be merged only on Aiman's word.
  - Found by the checks and not caused by this change: a facilitator looking at a team without a seat in it gets no board on the decision steps (the board's data request is refused). To be confirmed and reported to Aiman.
  - The research amendments log in the website repository has no entry for the full-screen changes (#181, #182, #183). Add one only if Aiman asks.

## 24 Dec 2026, later: A short top on phones in full screen, and the fixes from the check (website)

- **Email:** none. Aiman sent a screenshot from a phone in the same Claude Code session, so there is no email to mark "Done".
- **Decision (Aiman):** on a phone the bars above the board took a third of the screen in full screen; that area must be made smaller so the decisions get more of the screen. Aiman saw before and after pictures and said "Merge".
- **What changed:** repository `AimanSadeq/finance-gamification`, branch `fix/full-screen-phone-header`, pull request #182, merged to `main` as `1ad8cb8` on 24 Dec 2026 at 18:27 UTC. Live on finplay.viftraining.com at 18:29 UTC. Nothing changed in this repository (the mobile app).
  - Phones in full screen: the view switch is the first line, as tabs, and slides away when the learner scrolls the board; the title, "More" and the full-screen button share one line; Confirm and the move to the next decisions show only when they can be pressed; the view-only banner is one slim line. On a 390px phone the board starts 131px down instead of 219px (view-only member) and one 48px line stays at the top while scrolling instead of 136px.
  - The signed-in tag is put away in full screen at every width (on laptops it covered the end of the control row).
  - Changed back from the first version: the market news wire, the hedge desk and the case study button are no longer hidden in full screen. They show nothing in an ordinary session; hidden, a team had no sign of a live forecast, of the insurance decision or of the case text.
  - Fixes from the wide check of the first change (20 checkers, 61 points raised, 52 confirmed, 9 rejected): no coloured strip or small page scroll on laptops; the full-screen button never drops to a line of its own, shows its words where there is room and reads correctly to a screen reader; a learner who left full screen is no longer thrown back into it when the team leader changes; the operating board outside full screen is as it was before, and in full screen it fills an iPad on its side; on tablets the board's hint no longer sits on the first heading.
- **Pending:**
  - Known and left as they are: the language switch, the company snapshot, the glossary and logout are one tap away through "Exit full screen"; on an iPad on its side with full screen off the control row can take two lines where it took one; on a facilitator's phone the timer shows only in full screen.
  - Offered to Aiman and not asked for: dropping the title on phones so the tabs, "More" and the full-screen button share a single line.
  - The research amendments log in the website repository has no entry for the full-screen changes (#181, #182). Add one only if Aiman asks.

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
