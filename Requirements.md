← Back to [Research](Research)

# Requirements

## 1. Users, scenarios and study conditions

### 1.1 Target users and participants
- **Target users** (Brief 2): Financial, legal, insurance, or healthcare administration analysts, secretary and managers who outsource document duties to AI.
- **Participants:** A group ofstudents; primarily classmates, as a credit analyst. This is a shortcoming, they are not real analysts.


### 1.2 Scenarios
- **Scenario 1 (study task).** The analyst asks the agent to summarise a client's credit file and list differences from last year. The agent returns a list of claims. The analyst checks them against both years' documents, corrects mistakes, adds missed differences, and approves or rejects the summary for the credit committee.
- **Scenario 2 (sign-off and record).** Before the summary leaves the team, the approver sees who checked it and what changed, then approves or rejects. Every step is kept in an audit log a third person can read.

### 1.3 Study conditions
Each condition is based on a document following the same structure: 16 claims, 3 of which are incorrect, and 1 missing difference (R-LOG-3 and R-LOG-4) In each condition, each participant will have a different document to view.

| Feature | A (plain) | B (sources + uncertainty) | C (our design) |
|---|---|---|---|
| Claim list (same text and order) | ✓ | ✓ | ✓ |
| Both years' documents in a viewer | ✓ (no links) | ✓ | ✓ |
| Correct / Incorrect / Unsure, edit, add missing difference | ✓ | ✓ | ✓ |
| Approve / Reject as the persona | ✓ | ✓ | ✓ |
| Source link and highlight per claim | – | ✓ | ✓ |
| Confidence level and reason per claim | – | ✓ | ✓ |
| Checking workflow and side-by-side years | – | – | ✓ |
| Sign-off declaration, checking summary, readable audit log | – | – | ✓ |

A vs B shows the effect of sources and uncertainty. B vs C tests several features together, so we will not say which one caused a difference.

## 2. Product requirements
M = must, S = should. Conditions: A = plain, B = sources + confidence, C = our design.

| ID                           | Requirement                                                                                                                                     | Priority | Condition | Source                                  |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------- | --------- | --------------------------------------- |
| **Delegation**               |                                                                                                                                                 |          |           |                                         |
| R-DEL-1                      | Each fact or difference is an individual claim with its identifier ID. The claims of a document are true in all conditions.                     | M        | All       | Brief §1; Harvey                        |
| R-DEL-2                      | In the study, the AI output is written in advance and is the same in every condition. No model is called.                                       | M        | All       | Brief §5                                |
| R-DEL-3                      | All of the summary screens state that they were written by an AI, can have errors, and are not yet approved.                                    | M        | All       | EU AI Act; Amershi et al. 2019          |
| **Evidence**                 |                                                                                                                                                 |          |           |                                         |
| R-EV-1                       | All claims are tied to the claim source. When you click it, it will highlight the passage.                                                      | M        | B, C      | NotebookLM; Magesh et al. 2025          |
| R-EV-2                       | Opening source is in one click in a side panel.                                                                                                 | S        | B, C      | UiPath                                  |
| R-EV-3                       | C displays the comparison of the text for changes from one year to the next.                                                                    | M        | C         | Brief §2; GitHub reviews                |
| **Uncertainty**              |                                                                                                                                                 |          |           |                                         |
| R-UNC-1                      | All claims include a single line reason and High / Medium / Low confidence.                                                                     | M        | B, C      | Brief §4; Kim et al. 2024               |
| R-UNC-2                      | Text and icon are used to build confidence – not colour.                                                                                        | M        | B, C      | WCAG 2.2                                |
| R-UNC-3                      | There is a consistent scheme for confidence labelling, and a label does not provide information on which claims are incorrect.                  | M        | B, C      | Bansal et al. 2021                      |
| **Checking**                 |                                                                                                                                                 |          |           |                                         |
| R-CHK-1                      | The user will mark each statement as Correct / Incorrect / Unsure and can edit it, and the answer is always known on the basis of a fixed plan. | M        | All       | Brief §1                                |
| R-CHK-2                      | Any mark or edit can be undone.                                                                                                                 | M        | All       | Brief §6                                |
| R-CHK-3                      | In C, the Approve is locked until all claims are marked. Skipping may be used but will be noted on the sign-off screen.                         | M        | C         | Buçinca et al. 2021                     |
| R-CHK-4                      | The user can add a missing difference.                                                                                                          | M        | All       | Skitka et al. 1999                      |
| **Control**                  |                                                                                                                                                 |          |           |                                         |
| R-CTL-1                      | The agent only sends or alters anything with the user's consent.                                                                                | M        | All       | Brief §3; EU AI Act                     |
| R-CTL-2                      | The user may refuse and provide a reason. Denying as simple as accepting.                                                                       | M        | All       | Brief §6                                |
| **Responsibility and audit** |                                                                                                                                                 |          |           |                                         |
| R-RES-1                      | In C, the user signs off by name and role.                                                                                                      | M        | C         | Brief §3; Santoni de Sio & Mecacci 2021 |
| R-RES-2                      | In C the sign-off screen presents a brief synopsis of the check.                                                                                | M        | C         | ICO & Turing 2020                       |
| R-AUD-1                      | All actions are recorded with who, what and when changes.                                                                                       | M        | All       | Brief §3; EU AI Act                     |
| R-AUD-2                      | In C, the log is easy to read for anyone.                                                                                                       | M        | C         | ICO & Turing 2020                       |
| **Usability**                |                                                                                                                                                 |          |           |                                         |
| R-USE-1                      | After a 2-minute introduction, at least 80 % of participants finish the practice task without help.                                             | M        | All       | ISO 9241-210                            |
| R-USE-2                      | There is enough text size (min 16 px) and contrast.                                                                                             | M        | All       | WCAG 2.2                                |
| **Privacy**                  |                                                                                                                                                 |          |           |                                         |
| R-PRIV-1                     | All clients are bogus, and all pages have the word "SYNTHETIC" on them.                                                                         | M        | All       | Brief §3                                |
| R-PRIV-2                     | Logs and forms store only a participant code, never a name.                                                                                     | M        | All       | GDPR                                    |
| R-PRIV-3                     | No data leaves the study machine, which is configured to run offline.                                                                           | M        | All       | GDPR                                    |



## 3. Study set-up requirements

| ID                           | Requirement                                                                                                                                                          | Priority | Condition | Source                                                            |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | --------- | ----------------------------------------------------------------- |
| **Safety and ethics**        |                                                                                                                                                                      |          |           |                                                                   |
| R-SAF-1                      | Tell participants that they are not being tested but the interface. No time restriction.                                                                             | M        | All       | Brief (ethics)                                                    |
| R-SAF-2                      | Finally, we explain that the AI generated text is pre-written and the errors were added intentionally.                                                               | M        | All       | Brief (ethics)                                                    |
| R-SAF-3                      | They are free to withdraw at any time, for any reason and we delete their data.                                                                                      | M        | All       | Brief (ethics); GDPR                                              |
| **Study design and logging** |                                                                                                                                                                      |          |           |                                                                   |
| R-LOG-1                      | The app logs all actions and the time they occurred.                                                                                                                 | M        | All       | Spatharioti et al. 2025                                           |
| R-LOG-2                      | Every participant performs a practice task, followed by a trial of A, B and C, but not necessarily in that order. We will try to get 6 participants, 12 if possible. | M        | All       | Brief 5                                                           |
| R-LOG-3                      | The three study documents are all challenging: They are all the same length, and feature the same number of claims + errors.                                         | M        | All       | Brief §5                                                          |
| R-LOG-4                      | There are 16 claims, 3 of them incorrect and 1 difference omitted from each document. This gives a total of 4 errors, one for each type of error (E1-E4).            | M        | All       | Maynez et al. 2020; Wickens & Dixon 2007                          |
| R-LOG-5                      | An error is found if the user marks it wrong, fixes it, or adds what was missing. We also count correct claims marked wrong by mistake.                              | M        | All       | Brief §5                                                          |
| R-LOG-6                      | Following each version, a brief form is used to query with regard to confidence, responsibility and effort.                                                          | M        | All       | Santoni de Sio & Mecacci 2021; Hart & Staveland 1988; Brooke 1996 |
| R-LOG-7                      | Finally, a 5-minute interview on which version helped most and who was at fault for the errors.                                                                      | M        | All       | Brief §5                                                          |

E5 (sounding too sure) is not planted as an error, but rather the fixed confidence labels (R-UNC-3) cover it.

## 4. Acceptance criteria (fixed before testing, N = 6)

There are 4 errors for each document, which means that one participant is able to detect every 25 %. The targets are thus numbers.

| What we check                | Pass mark                                                                                                         | Why this number                                                                                        |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Finding errors in C          | At least 3.2 errors out of 4 (80 %) are found on average and at least 5 out of 6 people find at least 3 errors.   | The brief's example target is 80 %. Experts looking for errors found 80–89 % (Gertz et al. 2024).      |
| C compared with A            | The average is at least 1 more error per document in C and at most 1 of 6 people does worse in C.                 | 1 error is the smallest gain we can measure. Without help, people miss most errors (Biro et al. 2025). |
| Not rejecting correct claims | In C, individuals incorrectly throw out only 1/10 of correct claims.                                              | People should trust the right amount, not doubt everything (Lee & See 2004).                           |
| Knowing what was approved    | At least 5 out of 6 people know approximately how many claims they changed after C, and at least as many after A. | The sign-off summary (R-RES-2) should make this easy.                                                  |
| Ease of use of C             | Usability score of 70 or more                                                                                     | 70 is about average (Bangor et al. 2009).                                                              |









