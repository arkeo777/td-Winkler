# DeepRoots Team Meeting: Dec 7, 2026 (4:00–5:00pm ET)

> Source: summarized from the meeting recording transcript. Google's own "Notes by Gemini" doc was not accessible to this account when this was written, so this is not the official Gemini summary. Names and figures come from the spoken transcript, so please check anything critical.

## Part 1: Company announcements (all staff)

- **Opening:** Welcome back to Trennon, who returned after a time away. He read the mission statement.
- **Angela Kipp:** Got engaged over Thanksgiving weekend (fiancé Skyler).
- **Will Tuomey:** Shared a reminder of scale. DeepRoots serves about 80,000 students, roughly a full NFL stadium. He encouraged every department to keep that impact in view.
- **Abby Hall (PreK):**
  - All PreK songs are finalized; the last one was approved today.
  - Next week the team films the hand motions at the studio (Abby, Naomi, Emma, and possibly Kim for part of it).
  - The studio did not charge the team after a cancellation caused by a family emergency.
  - Prayer requests: smooth filming, and good witness to the studio staff.

## Part 2: DR Portal working session (Sales, Marketing, Accounting)

Led by Danielle Baucke. Everyone outside Sales, Marketing and Accounting dropped off. The team portal demo for all staff will happen later. The designs shown were not final: do not judge colors or layout.

**Timing and status**
- Launch is planned for sometime over winter break, in phases by feature priority (four phases plus a "later" phase). The to-do list in the portal shows what is in each phase.
- Only Sales, QA and Pete (Board) have portal access right now.
- Marketing site: homepage content is mostly done. Emma sent Megan a first draft of design-change mockups for Akoolai (for example rectangular buttons) today, and the team deadline is Wednesday.

**Quote page (prospects only; existing schools quote and order inside their school portal)**
1. **Capture contact info before showing a price.** Require name, email, school and city up front. Abandoned quotes can then be followed up. Make name, school and city required. Purchase order is optional.
2. **Add a country field.** "Outside the US" is currently at the bottom of the state dropdown.
3. **Multi-campus.**
   - Add a multi-campus option to the quote page.
   - Ask how many campuses, which ones, and whether this person is ordering for one or all.
   - Prefer bullets or dropdowns over free text.
   - Licenses must be tied to a specific campus or school, not the whole district.
   - Super admin can now merge or split campuses, which lowers the risk when schools change setups year to year.
   - Kathleen to confirm the rule (one quote, invoice and account per campus vs. combined).
4. **Pricing and label bugs.**
   - A price shows "$19.95" where it should be **$26.95**.
   - "PreK" should not have a hyphen.
   - The label should read "students" rather than "PreK students".
   - Consider listing PreK and K on the first line.
5. **Wording and clarity.**
   - Add a short intro explaining how the quote works.
   - State that **teacher accounts are free**.
   - State that **a student license is needed for every student** using DeepRoots, not class counts.
   - Replace "Continue to order" with something like "Get your quote", then show the number, send a welcome email and notify the team.
   - Add a note that this is an estimate and a way to "talk to someone" or contact the state ambassador.
6. **Remove the vendor documents at the quote stage.** The certificate of insurance and sole-source letter are not needed. The W-9 is only needed at the invoice stage. The user license agreement (ULA) is signed when the order is placed.
7. **Combo classes.** Keep it simple at the quote stage. Ask clarifying questions (such as which grade's curriculum) at invoice or order, handled by the system rather than ambassadors.
8. **Record handling.**
   - Quotes should flow to QuickBooks and appear on the school's record.
   - Prospects have no login, so they should be able to print or save the PDF.
   - The portal drops "leads"; everyone who is not a customer is a "prospect".
9. **One front door.** Aim for a single entry point for new schools, current schools and staff. The system should recognize similarly named schools (for example Phoenix Christian vs. Phoenix Christian Prep) by email and city.
10. **Unknown:** whether entries are saved if someone exits mid-quote. Troy to check whether the city auto-fills the state.

**Order page**
- Use the full organization name with no abbreviations, and a physical address.
- Leave school start and end dates **blank by default**; they are currently pre-populated.
- Fix pricing here too (same $19.95 vs. $26.95 error).
- **License term (the longest discussion):** proposed approach, not final.
  - Ask for school start date, school end date and **license start date** ("when do you want access?").
  - The license runs one year from the access start. If someone starts early, extend to the school end date plus about two weeks.
  - This covers international and year-round schools (for example New Zealand or January starts) and homeschools without ambassador help.
  - Teachers prepping over the summer still need access.
- **Early access before payment:**
  - The default is no access until payment or payment arrangements.
  - Staff can already override this in the portal. Preferred approach: when a school asks for early access, the system walks the admin through dates and payment options. Staff can then override payment, and the school is billed and will pay later.
  - Cash flow is tight, so this is for exceptions only, not broadcast.
  - If it becomes painful, the license is pulled.
  - Not decided: whether to use free teacher seats instead.
- **Expiration notices:** a banner and a countdown of days remaining on the school's portal, and possibly teachers' too. System emails are already built (not yet tested by Danielle).
- **Payment options:**
  - Combine "send us an invoice" and "purchase order" into one option, with PO number as an optional field.
  - Make clear that **checks are accepted** (for example "Send us an invoice so we can pay by check").
  - Clarify that giving a PO number is not payment.
- **Legal agreements and admin confirmation:** the admin question ("are you the person who can agree to these terms?") should sit closer to the terms. The pay-now link goes to Stripe. A refund policy can sit with the terms; the current official policy is no refunds, and Kathleen to confirm.

## Open items / owners
- Danielle, Cat, Tyler and Troy: pass this feedback to the developers (Akoolai) and schedule a follow-up session on the rest of the portal.
- Kathleen: confirm multi-campus rule, refund policy wording and the early-access approach.
- Troy: check whether quote entries are saved and whether city auto-fills the state.
- Megan and Emma: finish marketing-site design mockups (due Wednesday); Megan's team to provide intro copy for the quote page.
- Danielle: update pricing and label errors; share the phase list or timeline with the team.
