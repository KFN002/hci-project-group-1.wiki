← Back to [Research](Research)

# Survey Findings

## 1. Responses

- Survey created: 10 November 2026 (Google Forms, anonymous).
- Total responses: **N = 14**.
- Answers per question (all optional): every respondent answered every question (14 for each of Q1–Q11).

**Who answered (Q1–Q3)**

| Q1 What do you mainly do? | n |
|---|---|
| I am a student | 12 |
| I work | 0 |
| I study and work | 1 |
| Other | 1 |

| Q2 Area of study or work | n |
|---|---|
| Computing, engineering or science | 12 |
| Business, finance or banking | 1 |
| Law | 0 |
| Health or medicine | 0 |
| Education, social sciences or arts | 0 |
| Other | 1 |

| Q3 How often do you use AI to summarise or explain documents? | n |
|---|---|
| Never | 0 |
| Rarely (a few times a month or less) | 0 |
| Every week | 4 |
| Every day | 10 |

## 2. Agreement questions (Q4–Q7, Q10)

Scale: 1 = Strongly disagree … 5 = Strongly agree.

| Statement | Strongly disagree | Disagree | Not sure | Agree | Strongly agree | Median |
|---|---|---|---|---|---|---|
| Q4 I check AI answers against the source | 2 | 3 | 1 | 8 | 0 | 4 |
| Q5 If the AI sounds very sure, I check it less | 0 | 6 | 3 | 4 | 1 | 3 |
| Q6 I have found a mistake in an AI answer | 0 | 2 | 1 | 5 | 6 | 4 |
| Q7 Checking AI answers takes too much time | 1 | 3 | 3 | 5 | 2 | 3.5 |
| Q10 I would trust an AI answer more if it showed sources | 0 | 3 | 1 | 8 | 2 | 4 |

## 3. Mistakes, aids and responsibility

| Q8 Most common mistake | n | Maps to |
|---|---|---|
| Wrong numbers or dates | 1 | E1 wrong value |
| Wrong meaning | 2 | E2 wrong direction |
| Important information left out | 4 | E3 omitted difference |
| Facts or sources that do not exist | 7 | E4 unsupported claim |
| I have not noticed any mistakes | 0 | none |

| Q9 What would help most (up to 2) | n | Maps to |
|---|---|---|
| Link to the exact place in the original | 6 | R-EV-1 |
| Note on which parts the AI is not sure about | 8 | R-UNC-1 |
| AI answer and original side by side | 8 | R-EV-2 |
| Checklist to confirm each point | 4 | R-CHK-3 |
| Nothing, I would read the original myself | 0 | none |

Q9 received 26 ticks from 14 people, which fits the limit of two each. The form's summary view does not show ticks per person, so we cannot say whether anyone ticked more than two.

| Q11 Who should be responsible? | n | Vignette party (R-LOG-6) |
|---|---|---|
| Me, because I approved it | 11 | Reviewer |
| The bank or my manager | 0 | Firm / line manager |
| The company that made the AI | 1 | AI vendor |
| The people who built the system | 1 | System developer |
| More than one of these | 1 | Shared |

## 4. Key findings

| Finding | Evidence (question, counts) | Requirement ID(s) |
|---|---|---|
| People meet AI mistakes but do not always check | 11 of 14 have found a mistake (Q6), but only 8 agree that they check against the source (Q4) | R-EV-1 |
| Checking feels costly | 7 of 14 agree that checking takes too much time (Q7) | R-EV-1, R-EV-2 |
| Confident wording may reduce checking for some | 5 of 14 agree they check less when the AI sounds sure; 6 disagree (Q5) | R-UNC-1, R-UNC-3 |
| Invented facts and left-out information are the mistakes respondents report noticing most often | Q8: 7 invented facts or sources (E4), 4 information left out (E3) | E3 and E4 are planted (R-LOG-4) |
| Uncertainty notes and side-by-side view are the most wanted aids | Q9: 8 each, then link to source 6, checklist 4; nobody chose "nothing" | R-UNC-1, R-EV-2, R-EV-1 |
| Showing sources is expected to raise trust | 10 of 14 agree (Q10) | R-EV-1 |
| The approver is seen as responsible | 11 of 14 chose "me, because I approved it" (Q11) | R-RES-1, R-RES-2 |

## 5. Changes to requirements

| Requirement | Change | Survey evidence |
|---|---|---|
| All | No requirement was changed. The results support the requirements we had already drawn from the literature. | Sections 3 and 4 |
| R-CHK-3 | Kept as it is: Approve stays locked until every claim is marked, and skipping stays allowed. | The checklist was the least wanted aid (Q9: 4 of 14) |
| R-EV-2 | Priority is still S, but the survey suggests it matters more: seeing the answer and the original side by side was joint most wanted. The team may raise it to M. | Q9: 8 of 14 |

## 6. Limitations

- Convenience sample of 14 people we know, mostly computing students (Q1, Q2), so results are exploratory and do not generalise to professional analysts.
- Self-report: what people say about checking may differ from what they do. The user study observes checking directly.
- Q5 asks people to report a bias they may not notice in themselves, and Q10 is worded in a way that invites agreement.
- Nobody chose "I have not noticed any mistakes" in Q8, although 3 people did not agree with Q6, so Q8 partly reflects impressions rather than mistakes actually found.
- There is no age question, so we cannot describe the age profile of the sample.