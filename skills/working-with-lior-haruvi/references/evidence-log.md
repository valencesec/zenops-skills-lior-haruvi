# Evidence

Quotes are verbatim, typed by me (human-classified turns only). Card numbers refer to ZenOps cards.

## Show me, don't tell me
- 5196: "Show me what you mean by the drawer tab component. I need to see it before I approve." / "show me a creenshot of them (preior to the change)"
- 4641 (repeatedly): "show me screenshot and explain", "show me the toolbar for the tickets page too", "show me the Full-page crash screen", "I don't see a severity badge in screenshots Data Shares (023, 024) and Security Checks (025)"
- 4720: "show me screenshot of the change"
- 4909: "where can I see the change?"
- 4918: "show me this on storybook", "build the preview now"
- 5201: "add a screenshot to Artifacts with the current design and one with the design change."
- 5200: "add a mock screenshot to the artifacts."
- 5199: "I can't see it in the artifacts" / "add a link from the artifacts to the PR" / "create a mock of the new component replacing what is currntly used"
- 4562: "show me the screen using the Success 2 and the the auth error screen"

## Match Figma / platform
- 4918: "it should be aligned to what we have in the platform, you can see it in SC bulk change severity"; "You used Icons we don't have in the design system"; "The icons should always keep their color and not be as the text"; "on hover the icon color changes. it shouldn't"
- 4909: "To match the design we are using in security checks for bulk change severity"
- 5199: "we also need to make sure the Vnotice text weghit and color are aligned with the design on Figma"

## Audits
- 4641: "I think it's fine for toolbars to differ between pages as long as they follow a consistent structure, spacing, and UI patterns." and again: "we already discussed 3. Page Layout Patterns - it's fine for toolbars to differ"
- 4641: "Go over the report and make it more focused on UI and user experience rather than on technical or code-level details"
- 4641: "I don't think 'youve reached the end of results' count as an error."
- 4641: "Do you still think we have a misalignment there? If so, show me screenshots"

## Keep work separate
- 4909: "I want the storybook task to be seperated and that it won't interfear or block current PR that is work in progress."
- 5201: "new plan, unstuck this and wait for #6516 before creating a PR"
- 5200: "go with the stacked PR"; "can we add this task to the #6516 PR, so this be handled together and avoid a dead code situation?"
- 4562: "Don't create another card, and don't create additional steps. Just create a pull request"

## PR handoff
- Scrum team: 5203 "what scrum team has the responsability on this?"; 5196 "which team last worked on these components?"; 5200 "Which scrum team last worked on this SC screen?"; 5201 "What scrum team last worked on this?"
- VAL ticket pasted after that: 5203 VAL-16404, 5196 VAL-16389, 5199 VAL-16394, 5200 VAL-16407, 5201 VAL-16411, 4918 VAL-16299 / VAL-16378
- Code review: `/code-review low --fix …` on 5203, 5196, 5199, 5200; `medium` on 4918
- Assign/request: 5196 "ASSIGN to Tomer"; 5199 "request review from Tomer"; 5203 "card owner tomer"; 4918 "assign the PR to Tomer from Shukron"
- 5199: "mark the PR ready for review" (he asked for this explicitly; also "leave it" when told to stop)

## Think hard
- "ultrathink" appears on 4562 (3×), 4641 (2×), 4918. 4562: "make sure the order I created is the most efficiant and follows industry standards such as material deaign, apple, attlasian and more"

## Single-instance, not promoted to rules
- 5196 (PR #6514): reviewer comment I relayed — "Isn't it better to create 2 dedicated components on top of this component, that will have this message and won't get a message as a parameter?" (only once; maybe a component-design preference)
- 4562/4937: "I think we need to save this as a skill" and push it to my skills repo (done twice, produced the two existing skills)

## Added 2026-10-11 (full inventory with turn numbers is in the PR's evidence artifact)
- PR description matches final design: 5247 "the PR still says \"Adds a layout=\"page\" option to VNotice…8px padding, a 12px gap and a 4px radius\"" after "yes, change it to 12/20, and no corner radius"
- Screenshots in the PR: 5252 "you need to add screnshots before and after to the PR (in artifacts)" / "attach them to the PR description"; 5247 "update the PR with the new screenshot"; 5202 "add a link in the PR"
- Storybook with every change: 5199 "update storybook as well"; 5247 "make sure the storybook updates accordingly"
- Give me Figma numbers: 5247 "Give them to me and i'll update Figma"
- Reviewer comments, assess first: 4918 "I recieved 5 comments from Guy. Review them…" then "yes, go ahead and implement them"; 5196 "does this makes sence?"
- Draft PR instead of waiting: 5252 "why not create a draft PR for now?" / "stack it on 6516's branch"; 5202 "open the PR anyway as a draft"; 5200 "can you open a draft PR foe this and assign to Tomer?"
- Separate card: 4918 "let's leave the tasks page to a different task. Leave the PR untuched" / "Create a new card for me to work on the Tasks page bulk"
- New VALs and Tomer: 5247 VAL-16415, 5202 VAL-16412; 5202 "assign to Tomer"
- Confirmed 2026-10-12: "1. Draft PR" (separate stacked draft PR, not folded into the base PR, for the 5200 case)
- Confirmed 2026-10-12: GitHub handle is "liorharuvi-valence"; plan approval is not standing ("3. No")

## Added 2026-10-18 (window 2026-10-11 → 2026-10-18; full inventory in the PR's evidence artifact)
- Load it yourself: 5371 "Are you using knowmebetter?" / "load working-with-lior-haruvi and redo it"; 5245 "use /working-with-lior-haruvi"; 5327 "I want this skill to load on every card i'm working on, and keep updating"
- Mocks are the real design: 5245 "you need to only use components we use in the product. Outline bulk button" / "I want to see an accurate mock" / "keep it as is and change nothing"; 5371 "Make sure you use proper elemnts from the design system and DONT create any new one"; 5414 "this looks bad. It should follow all other similar inventory widgets"; 5668 "This looks bad. Only use the curent design, don't change anything. just the location of the icon" / "use real checks data from the screenshot I added"
- Desktop preview / dev / T1: 5245 "show me a desktop preview", "begin QA — when it runs start-desktop viewer"; 5414 "fix it and show me on desktop preview"; 5395 "i want to see that it looks ok on T1"; 5537 "start-desktop", "use dev 6, I need screenshots"; 4918 "Start desktop preview"
- Before first: 5537 "capture the before screenshots first"
- The upload is the spec: 5245 "I added to artifacts the required design for this" / "Colors should be as my design" / "in SaaS Apps the icon for santion is \"completed_workflows_menu_item.svg\" that's what I'm using"; 5371 "You can see the settings screen on figma and artifacts"
- Capitalisation (one card, stated as "always"): 5537 "It should say \"More Actions\" - allways on Buttons, Tags and headlines the first letter should be upper case"
- Verify claims: 5245 "are you sure there's an \"actions\" button in this screen?"
- Intentional differences: 5475 "Remove finding #3 (disabled buttons) from ui-audit-security-checks-v3.md: they're different button types, so the difference is intentional."; pasted instruction "Remove the border comparison between the gear and the table buttons: they're different kinds of buttons."
- Audit report format: 5475 "Make each finding a heading, add a screenshot link and a clickable \"Details: see finding #N\" link to every Top 5 item and summary point, and write severity as words." / "The links are still broken"; 5654 "Move every finding marked \"Also on\" or \"Similar to\" Security Checks into one section, \"Already reported on other screens\"" / "Generate the HTML version of v2 like card 5475 had"
- Base PR may already cover it: 5200 "WAIT, THIS TASK IS INSIDE 6516, SO WE DON'T NEED A SEPERATE pr FOR IT, NO?"; 5202 "this has conflicts, do we need this PR? or is it covered?"; 5247 "this overlaps with #6516 so there's a conflicts, do we need this PR? or is it covered?"
- Open a VAL for me: 5414 "Open a val ticket, assign it to the scrum team responsible for this / last worked on it"; 5395 "open a val" / "create a val ticket with Remy in the scrum tem"
- Reviewers: 5377 "open a PR on Guy"; 5429 "REVIEWR Shlomi , scrum teal CTO"; 5395 "put this on remy"
- Attach and bug: 5414 "point in the PR that this is a bug" / "attach the PR to the card"; 5429 "mark them ready for review, pin the link to this card"
- CI status: 5202 "is CI green yet?"; 5245 "what does CI failling means?"; 5247 "CI is failing, fix please"; 5414 "fix failling CI"
- Slack message for the reviewer: 4918 "what shpuld I tell Tomer? it's fixed?"; 5202 "what should I say to tomer?"; 5247 "Let me know what to write to tomer on slack as a short message"
- Stacked order: 5378 "the PR should be draft stucked on …/pull/6551 … When #5377 merges, retarget this one to the main branch."; 5371 "when we open a PR they should be stucked together, because if we won't the code might delete the tags if they are \"dead code\""
- Ultrathink: 5371 "#ultrathink compare this screen to other industry bunchmanrk's settings screen"; 4918 "ultrathink make sure you covered all use cases"
- Single-instance, not promoted: 5196 "can you do that to all other cards that needs to be closed?" / "the first one, only my cards, list them first" (list before bulk actions on my cards); 5252 "This is marked as deployed, but I don't see it in production"; 5429 "write the migration using go run go/acli/main.go data migration"
- Confirmed 2026-10-26: "You can allways open" (VAL), Title Case "Yes", stacked-PR overlap check "Right"

## Added 2026-10-13 (window 2026-10-11 → 2026-10-13, 14 cards, 45 sessions, 28 deduped human messages)
- Use the real design-system pieces: 5371 "Make sure you use proper elemnts from the design system and DONT create any new one (toggle on your mock doesn'tlook right)"; "The text on the toggle is not aligned on the same hight. … isn't the \"Not Configured\" tag a new component?"; "the \"toggle\" is actually \"SwitchWithLabel\" In storybook"
- Missing component → own card, stacked: 5371 "We need to add the tags to storybook in a seperate card. and when we open a PR they should be stucked together, because if we won't the code might delete the tags if they are \"dead code\""; 5378 "the PR should be draft stucked on …pull/6551"
- Mocks must be refreshed: 5371 "The artifacts havn't updated"; "yes, mock the proposed layout"
- Load my skill: 5371 "Are you using knowmebetter?" / "load working-with-lior-haruvi and redo it"
- Industry comparison, CTA placement: 5371 "#ultrathink compare this screen to other industry bunchmanrk's settings screen … where shpuld the CTA'S be located?"
- Show old states: 5406 "I want to see how the main nav bar (side menu) looked with beta tag when we had 2 version of it- expanded and closed and narow"
- Needs-input question (6 cards): 4720, 5196, 5199, 5203, 5252, 5245 "why is this card marked as needs input?"
- Batch scope (single instance, kept as a minor rule): 5196 "can you do that to all other cards that needs to be closed?" → "the first one, only my cards, list them first" → "yes, withdraw them except 4641"
- Not promoted: 5371 "leave a note" (unclear referent)

## Added 2026-11-08 (window 2026-11-01 → 2026-11-08; 23 cards, 78 human messages; full inventory with citations is in the PR's evidence artifact)
- Artifacts only for this task (rule 4): 6121 "keep only the relevantupdated  artifacts - before and after"; 6417 "update the artifacts and remove non relevant ones" / "remove non relevant artifcats" / "remove agents drawer"
- Scope (rules 15, 16): 6417 "Keep Part 2 local to this tab. Don’t change any shared text style that other drawers use … list it in the PR description as “Shared drawer styles, handled separately”"; "verify that no content was removed or changed anywhere. Only styling and layout should differ"; 6535 "Keep this card Endpoint only. Don't touch the Cloud screens. I'll handle them in a separate card later."; 6408 "Table search applies on Enter, by design. Don’t flag it."
- Reuse, don't build (rules 9, 10): 6121 "it needs to use this component \"Text with label\" from storybook."; 6417 "Reuse the component/style that drawer uses. Don't create a new one."; "Use existing typography tokens rather than hard-coded colors; if none matches #5f6672, flag it instead of adding one."; 6525 "Use the same layout as this screen, with the table filling the entire available space."; 6535 "use the same existing spacing tokens, don't eyeball it"
- I say when it's done (rule 22): 6128 "don't mark card as done" (×2); 6130 "Mark this card as done"; 6121 "move the PR to reday for review"; 6525 "move to ready for review"; 4266 "can I close this card?"; 6121 "Is this ready?"; 6126 "so this is done?"; 6123 "so this report is done? any decisions missing?"
- PR link (rule 24e): 6408 "where is the pr link?"; 6581 "give me link to the PR"; 6556 "Link the PR on the card"
- Show the change (rules 1, 3): 6417 "I need to see the change"; 6535 "I don't see any of the changes"; 6525 "add an after Screen shot"
- Audits (rules 28, 30): 6123 "Measure the gear’s border color and compare it with the Explore button … Write the measured colors in the finding"; 6126 "Reclassify finding #11 …"; 6127 "Update the report with my answers to the designer questions"; 6128 "move every finding that they already reported to “Already reported on other screens”, keeping their severity"; 6130 "classification: Not a bug, remove this from the report."
- Investigate only (rule 19): 6535 "Before changing anything, summarize what's already on that branch and what's left to do"; "Don't change anything yet. I'll decide whether to include them in this card."; "yes, push it to the WIP branch"
- Stop (rule 23, two instances): 6417 "stop"; 6130 "cancel"
- Design-doc PR override (Precedence): 6550 "Change to the process in the description: I approve and merge this PR myself. Don’t request a review from Tomer. After I approve DESIGN.md in my review, mark the PR ready for review and assign it to me. Never merge it yourself."; 6556 "Don’t merge it."
- Single-instance, not promoted: 6530 "Name each story by its variant, not by the screen … Copy each variant’s content exactly from its screen."; 6535 "You're probably seeing a stale ref. Run git fetch and check again"; 4721 "I moved this card to engineering track, move it to merged, and attach this PR"

## Added 2026-11-22 (window 2026-11-15 → 2026-11-22; full inventory with every citation is in the PR's evidence artifact)
- 33 design review gate and card steps in order: 6878 "You skipped my design review. Before anything else, open my review gate (open_human_gate), as step 7 of the card description says."; 7447 "design apprved"; 7069 "approved the design review, take the PR out of draft and update it"; 7316 "Do the task in this card’s description"; 7303 "Follow the skill: use the 8-line executive summary. The 4 lines in the quick action were out of date."
- 32 only what exists: 5802 "Currently we don't have session capture from the browser extension (potential future roadmap item) so let's remove."; 7447 "Don't add a storybook varient that we don't use in the product."
- 34 HTML companion: 6558 "Make one file, decisions-review.html, in this card’s files, with every decision from the form in the same numbering."; 7315 "make one page, storybook-dedupe-review.html ... Use the same numbering as the form."
- 35 plain words, checked counts: 7330 "Rewrite all the numbers in plain words, with no internal codes (no B13, X01 and so on)"; 7303 "The PR count is too low. You show 32; Slack shows I’ve opened at least 48."; 7330 "\"Design tasks fixed: 0\" is wrong. I've done design work on several of them"
- 22/26 strengthened: "move PR to ready for review" on 5802, 6101, 6716, 6926, 6958, 7301, 7447; "what is the status here?" on 5371, 7260, 7334; "why is this stuck?" 7475
- 13 strengthened: 6696 "all buttons and all headings use Title Case (every word capitalized), everywhere"
- Open question (rule 15): 7399 "We need to make sure all Filters on all screens uses the storybook \"filtersidebar\" component"; 7475 "I want all screens to be fixed. If that's a storybook component change, why isn't it applied on all screens?"
- Answered 2026-12-13 (PR #23): rule 15 exception confirmed ("yes apply it to every screen that already uses it"); rule 36 confirmed ("yes name the element"; source 6101 "put \"Configure Columns pop-up (...)\" at the start of the progress headline").

## 2026-12-20 run (window 2026-12-13 to 2026-12-20; 41 cards, 191 sessions, 255 typed messages, 4 PR comments)
- 2/37 preview must load: 7349 "Failed to fetch dynamically imported module: https://storybook--zen-7349…TranscriptTab.stories.tsx"; 6335 "fix Failed to fetch dynamically imported module … VTooltip.stories.tsx"; 5939 "why is storybook \"refused to connect\"?"; 7276 "storybook won't start. I see a black screen"; 7475 "fix so I can see it on preview"; 9332 "why can't i see it on storybook?". Start on request: 9526 "can you start desktop?"; 7302 "START VITE"; 9597 "show me this on vite".
- 13 strengthened: 9213 "Every empty-state title must be Title Case (e.g. \"No Data Yet\", \"No Results Found\") … The message under the title keeps sentence case"; 9216 "MAKE SURE ALL HEADLINES ARE title case"; 7276 "make sure that the text inside the pie is Title Case"; 9215 "Don't use a period at the end of sentences for empty states".
- 4 strengthened: 7276 "can you remove all un relevant artifacts?"; 6417 "remove non relevant artifcats"; 5939 "Update artifacts"; 5371 "The artifacts havn't updated"; 9215/7276 "update all artifacts and show all states" (see rule 8).
- 15 strengthened: 6535 "Keep this card Endpoint only. Don't touch the Cloud screens."; 7475 "Don't do it as 7 separate one-line edits … The underlying problem is that the button isn't part of the Storybook component"; 9354 "replace also the other usages of SettingsLinkButton and delete the component"; 9128 "The empty chart is part of the empty-state work … drop that one."
- 16 strengthened: 7302 "the new empty-state component replaces the layout, sizes and text styles, NOT the content"; 6535 "Why did the text for Installation and Hook type change? The card says no content changes."; 7301 "Every inventory keeps exactly the toolbar buttons it has today".
- 17 strengthened: 7302 "Open the follow-up cards now … one per area"; 5371 "create a second card for the SSO UI work"; 6535 "Cloud is handled in card 6612, so don't change, compare or screenshot Cloud drawers here."
- 19 strengthened: 6535 "Don't change anything yet. I'll decide whether to include them in this card."; 9354 "apply only the first about requiredPermissions"; 7276 "Don't start engineering. Move the card back to product-solution".
- 20 strengthened: 9354 "tomer wrote \"…consolidate SettingsToolbarButton and SettingsGear\" what does it mean?"; 6417 "comment 2- rewrite what this means"; 7302 "tomer asked why in here it's small … show it to me"; 6080 "fix tomer's comment"; 7301 "Tomer's actual request was \"make the current one slimmer…\"" (agent inverted it).
- 22/24f strengthened: "move PR to ready for review" on 6080, 6335, 9187, 9332, 9128, 7301, 6353, 6716, 7302, 9526. 24b: Jira key typed by me on 9597, 6477, 6716, 7475.
- 33 strengthened: 9332 "From Lior: you're now at design-review. Your first action: open my review form"; 9187 "my review form isn't open. Open it now"; 9128 "I can't approve the design from the QA report … open my review form now".
- 36 strengthened: 9332 and 9187 "make it obvious at a glance which components this card is about … add one label per component … line 1 of the executive summary \"**Components:** …\"".
- 38 plain questions, one recommendation (new, 7+ cards): 9526 "1. what do you mean small skeleton? 2. i don't understand your suggestion"; 9332 "I don't understand what you need from me"; 9354 "WHAT EXACTKY TOMER NEEDS TO APPROVE"; 6417 "2. What does this mean?"; 6716 "where are the questions?"; 9216 "where are the questions for E1-E12?"; 6335 "4. what do you mean?"; recommendation asked: 9354 "What do you think is better?"; 6335 "share what is your recommended one"; 7302 "Propose one from the design system".
- 39 review page before code (new, 4 cards): 9215 "I'm approving the plan on one condition. Its first step, before any code, is a visual review for me … side by side … `empty-states-review.html`"; 9216 same wording for E1–E12; 9213 "I approve all cases D1–D26 as shown in the latest empty-states-review.html … Go ahead with the code."; 7302 "Correction from Lior…" target pictures.
- Skill not loaded on its own (strengthens the re-load line and Intake checklist): 5371 "Are you using knowmebetter?" then "load working-with-lior-haruvi and redo it"; 6535 "Start by loading /working-with-lior-haruvi."
- Not turned into rules (single card): 9526 T1 slowed-network check before proposing skeleton fixes; 6535 empty values in token gray.
- Open question: 7302 set "let's change the secondary text to 12px" yet 9213 says the empty-state message "is 14px Book" and calls the 12px message a shared-component defect "fixed on a separate card". Which size is final?

## 2026-12-20 fixer pass (maintenance; no new preferences)
- 2026-12-20 rule 13: now points to frontglance `DESIGN.md` Title Case (short words like "to", "of" stay lowercase unless first, "Export to PDF") instead of "every word". The old wording contradicted DESIGN.md and issue kind T31; the newest quote, 9213 (2026-12-16) "following the Title Case rule in DESIGN.md", settles it.
- 2026-12-20 rule 27: "Offer an HTML version" became "Always add the HTML version". The ui-screen-audit and ui-audit-rollup skills always write one, and 5654, 6558 and 7315 asked for HTML pages without being offered.
- 2026-12-20 Precedence: removed the card 6550 design-doc collision from the core. Card 6550 has been done since 2026-11-05; the one-off quote stays above in the 2026-11-08 section.
- 2026-12-20 Open questions: the core now points to the "Open question" lines in this log, where they actually live, as well as to the PR.
- 2026-12-20 quotes made verbatim against the corpus: 9354 "EXACTKY" (was "EXACKTY"); 9526 put back the "1." and "2." numbering.
- 2026-12-20 ui-consistency: skill name `artifacts` → `zenops-artifacts`. No skill called `artifacts` exists in /workspace/.claude/skills.
- 2026-12-20 ui-audit-rollup step 5: card 6316 (result count) is done (2026-12-09), so new result-count findings follow routing.md. Card 6335 is still open (review), so it stays.
- 2026-12-20 ui-screen-audit: issue-kinds PR path is now `skills/ui-screen-audit/references/issue-kinds.md`, matching routing.md and the repo layout.
- 2026-12-20 issue-kinds.md: T29 and T30 rows had 4 cells in a 3-column table. Merged the note into "Why".
- 2026-12-20 design-decisions.md: removed the outlined icon-only button bullet from "not in DESIGN.md". DESIGN.md now has that rule (gray stroke #cbd0d7, Accounts-tab example), and T25 keeps the card 6123 citation.
- 2026-12-20 descriptions of ui-audit-rollup, ui-audit-status and ui-screen-audit: rewritten as "Use when…" triggers instead of a summary of what they produce.
- Open question (2026-12-20): frontglance `DESIGN.md` gives "No tickets created yet" as an example of an empty-state headline. That contradicts rule 13 and 9213 ("Every empty-state title must be Title Case"). Should DESIGN.md be updated?

- 2026-12-27 Answered: the empty-state message is 14px ("14"); the shared component change is card 9739. DESIGN.md's headline example now reads "No Tickets Created Yet", so that question is closed too.
- 2026-12-27 design-decisions.md: removed the rules that repeat DESIGN.md (side panels, 10px, 800px, cut-off text, widgets, never-flag items); anything breaking DESIGN.md is still a Bug (my "ok" on card 9843).
- 2026-12-27 rule 27 "Always add the HTML version": confirmed ("yes great").
