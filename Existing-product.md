← Back to [Research](Research)

# Existing Products

> Research lead: Efe Kan 
> 
> Guiding question: How do current products help a person check AI output, sign it off, and record who is responsible?

## 1. Comparison

We tested eight products that enable a person to review and approve AI-generated content. "Unknown" does not mean "No" - instead it is the case where we have no official evidence either.Documentation links are in [References](References).

| Product                             | Domain                          | Shows sources                                                 | Shows confidence                                                        | Approval step                                             | Records who approved                                                   |
| ----------------------------------- | ------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------- |
| Microsoft 365 Copilot Chat          | Office assistant                | Yes (inline citations; a Sources pane is opened for the file) | No                                                                      | No                                                        | Unknown                                                                |
| Google NotebookLM                   | Research and notes              | Yes (a citation jumps to the supporting passage)              | No                                                                      | No                                                        | Unknown                                                                |
| Harvey review tables                | Legal                           | Yes (each cell has citations and reasoning)                   | Unknown                                                                 | Yes (verify or lock cells, bulk-verify rows, assign rows) | Unknown (verification trails: no documentation as to who is verifying) |
| Thomson Reuters CoCounsel Legal     | Legal research                  | Yes (linked citations)                                        | Partial (flags show if the source is still good law, not AI confidence) | No                                                        | Unknown                                                                |
| UiPath Validation Station           | Document processing             | Yes (the removed value is outlined in the document)           | Yes (per field, colour-coded; the docs call it "guidance only")         | Yes (a validation task pauses the entire workflow)        | Yes (who completed the task and when)                                  |
| Amazon A2I (with Textract)          | Document processing             | Partial                                                       | Yes (low-confidence items go to a person)                               | Yes (review task)                                         | Yes (reviewer ID, times, and why review was triggered)                 |
| GitHub pull-request reviews         | Code review (approval analogue) | Partial (comments on exact lines)                             | No                                                                      | Yes (required approvals; no self-approval)                | Yes (timeline and organisation audit log)                              |
| OpenAI Agents SDK human-in-the-loop | Agent framework                 | No                                                            | No                                                                      | Yes (pauses a tool call; "always approve" stays in force) | No (the SDK does not identify the approver)                            |

## 2. What we have learned

1. A link reveals that an answer came from, but doesn't indicate whether the source backs it up. Most products provide sources. "Even with the help of legal research tools like Lexis+ AI the accuracy of the answers was 17–33 % wrong, meaning that the answers were hallucinating, and the actual sources that they cited were not correct" (Magesh et al., 2025). So that person verifies each claim with its passage.

2. Confidence is displayed just in extraction tools (UiPath/Amazon A2I) and just per field. UiPath's scores are "guidance only". All of the summary products we looked at indicate confidence for the group. We do not express a confidence level just by colour; we have a short reason for this. 

3. Only workflow tools (UiPath, Amazon A2I, GitHub) have an approval with a record. The OpenAI Agents can pause to wait for an approval, but does not store the name of the approver. So none of the eight records of which AI's claim was accepted, edited or rejected, by who, and on what evidence. All decisions per claim are logged.

4. These are the fast paths for rubber-stamping (approving without actually checking): bulk-verify in Harvey and always approve in the OpenAI Agents SDK. None indicates that the reviewer reviewed the evidence. A good pattern we've come up with is to cancel out old approvals when new commits are added, and only the most recent approval will hold for the new commits. We can approve very quickly but we will put a note in the log book and show it when signing off and denial of a note is as easy as approval.

5. There are only views of what changed on code (GitHub). There is not a single client file comparison this year compared to last year, and there are reasons to support each of the differences. That's our core job – so we display both passages side by side.

## 3. Real cases where AI output was not checked

| Case                                                                                                                          | What happened                                                                                                                                                                                                                                                                | Lesson for our design                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| *Mata v. Avianca* (S.D.N.Y., sanctions 22 Jun 2023)                                                                           | Lawyers submitted a brief based on cases that ChatGPT had conjured up. One person had asked ChatGPT if a case was real: It said it was. Both lawyers and their firm were fined one US$5,000.                                                                                 | Don't ask the AI to check itself – check against the sourc                                     |
| *R (Ayinde) v London Borough of Haringey*, heard with *Al-Haroun v Qatar National Bank*, [2025] EWHC 1383 (Admin), 6 Jun 2025 | The Divisional Court has referred to the regulators of the barrister and two solicitors, saying that guidance is not just to be issued, it is to be followed. Lawyers remain accountable for correctness.                                                                    | The sign-off must name one responsible pers                                                    |
| Deloitte Australia refund (The Register, 6 Oct 2025)                                                                          | An academic who has been paid a report valued at approximately a $440k for a body of the Australian Government has been caught fabricating references and a quoted court sentence. The updated report revealed the use of an Azure OpenAI tool chain using GPT-4o. Deloitt Be very clear that the written content is an AI draft copy and keep a list of those reviewed. wed. |

## 4. Limits of this review

- We read the official documentation and were not able to use the products. Some details are not logged (for example Harvey's help centre) are marked as Unknown.
- Products change rapidly, the table is for Nov 2026. Note that Amazon A2I has closed and is a good design reference.
- Not a market survey, but 8 checking or approval products.