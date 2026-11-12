← Back to [Research](Research)


>
> Automation is sometimes over-trusted and smooth, well written AI text, makes it worse. Simply telling students how the AI works isn't much assistance. Two things appear to be beneficial: having the evidence side by side the claim and indicating when the AI doesn't know the answer, and having a signoff step listing who is responsible. However, these have not been tested together on an AI summary with numerous claims. The number of errors made and the number of correct assertions rejected would have to be measured in such a study. This is a project that we want to help address.

## How we found the sources

The Google Scholar and the ACM Digital Library and publisher websites were searched. All academic sources were checked using the title, first author and year of publication plus Crossref or publisher's page; all numbers used for our targets were checked against the abstract or full text of the sources as far as we could reach (Nov 2026).
The full list is on [References](References).

## 1. Automation bias and over-reliance

Automation bias is when trust is placed in what an automated system says without performing the check. This is because when a system appears reliable, individuals lose their focus of attention, explains Parasuraman and Manzey (2010). It's something that both experts and novices suffer from, and it doesn't appear to be preventable with training or warnings. There are 2 types of errors as described by Skitka, Mosier and Burdick (1999). In the first type, people don't notice a problem because the system doesn't alert them to it (omission errors). In the second, people comply with the system, but it is incorrect (commission errors).
We don't want users to rely on the AI to the exclusion of all practicality. Lee and See (2004) state that trust is to be calibrated, or trusted to the extent that it deserves. According to the experts, there are three elements of trust: First, how well the system performs and how it operates, and lastly, what it was created for. There is an irony to automation, says Bainbridge (1983), in that it makes people the harder workers of overseeing the system. Checking its work becomes the primary task for humans with an AI agent. Wickens and Dixon (2007) have shown that with automation below approximately 70 % effectiveness, it tends to perform worse than no automation at all. In our documents, about 80 % of the claims are correct (13 of 16). We have extrapolated their threshold to the percentage of claims that are correct.

## 2. How the AI summaries go wrong

According to Maynez et al. (2020) abstractive summaries (summaries that are written in the AI's own words, not copied from the source) frequently suffer from hallucinations. Hallucination = content that is not from the source. They split these into two types. Intrinsic errors misstate what the source says, for example by changing a number. Extrinsic errors are errors that are not included in the source. Citations cannot address this issue. Magesh et al. (2025) evaluated legal research tools whose suppliers claimed to be free from hallucination. Even after the tools hallucinated 17–33 % of the queries. Some of the citations were true but the text being cited was not the one that was cited for the claim. Even the expert human checkers fail to catch errors. "An average of 80–89 % were found by the radiologists when these errors were added to the radiologist's reports" (Gertz et al., 2024). Only approximately 1/3 of the errors were appropriately addressed and only 1/20 of physicians corrected all four errors in a simulation in which patient messages were written by AI and approved by a physician. Even professionals are not 100% successful in catching everything.

## 3. Interface support for checking

Solutions are not guaranteed to be a solution just because they are an explanation. Research has demonstrated that they failed to boost accuracy over and above a simple display of the AI's level of confidence, and that they actually made individuals more accepting of AI content—regardless of its correctness. The cognitive forcing effect (designs which stimulate people to think about the decision themselves) was more effective in reducing over-reliance than simple explanations were, but it did not eliminate over-reliance. It was also found to be more difficult for people. The way the AI transfers uncertainty is also important. The pre-registered study found that the use of the first-person uncertainty “I’m not sure…” reduced agreement with the AI and increased accuracy, whereas the impersonal hedges had less impact, but were not significant. In another study, LLM-based search was quicker, but the errors were followed by users. In cases where confidence values were lower, accuracy increased by over double (26 % to 53–58 %), primarily as a result of follow-up checks performed by users. Some established guidelines for human-AI relationships that are similar to ours are: explain what the system does and its usefulness, provide for dismissals and corrections, and explain its actions and why.

## 4. Responsibility and sign-off

It is not always clear who is responsible when a person approves the writing created by an AI agent and when a company's AI is responsible for the writing or when the person building the AI is responsible. There are four types of responsibility gaps related to AI, according to research, and the researchers believe it's essential to ensure humans remain in control, not simply pressing “approve.” Responsibility remains with the professional that has signed. In a case in the United Kingdom in 2025, lawyers were referred to their regulators for citing fictitious authorities coming from an AI tool (more cases on Existing Products).
## 5. Measures we use

| Measure                                 | What it tells us                                                     | Source                                                           |
| --------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Errors found (of 4 planted)             | Whether or not people notice of  AI mistakes                         | Our scoring rule                                                 |
| False rejections (of 13 correct claims) | Whether people believe sufficent trust in  accurate claims           | Our scoring rule, based on calibrated trust (Lee and See, 2004)  |

