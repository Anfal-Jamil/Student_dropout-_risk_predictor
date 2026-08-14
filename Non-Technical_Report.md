# Student Early-Warning System: Summary Report
**Prepared for: University Administration**
**Prepared by: SafeX**

## What This Is

We built a prototype tool that looks at a student's academic and personal information and predicts whether they are at risk of falling behind — before their final grades come in. The idea is simple: if the university can spot struggling students earlier, it can offer support (tutoring, counseling, advising) before the student falls too far behind.

## How We Built It

We used real data from 649 students, including things like:
- Attendance record
- Study habits
- Past academic performance
- Family background
- Lifestyle factors (free time, social activities)

We defined a student as "at-risk" if their final grade fell below a passing threshold. Then we tested two different prediction methods to see which one was better at correctly flagging at-risk students.

**Important note on fairness:** In our data, most students (about 85%) were not at-risk, and only about 15% were. This kind of imbalance is normal — most students do fine — but it can trick a model into becoming "lazy," simply guessing "not at-risk" for everyone because that guess is right most of the time. We specifically corrected for this so the tool actually tries to catch the at-risk students, rather than just achieving a high score by ignoring them.

## What We Found

Out of every 10 students who were genuinely at risk, our best model correctly identified **6 of them**. This is a meaningful improvement over an uncorrected model, which would have only caught 1 out of 10.

This came with a trade-off: the model also raises some false alarms — flagging a handful of students as "at-risk" when they weren't. In an early-warning context, we believe this trade-off is the right one: a false alarm costs a wellness check-in, while missing a genuinely struggling student costs that student real support they needed.

## What Predicts Risk Most Strongly

Based on the data, the strongest warning signs — in order of importance — are:

1. **Having failed a class before** — by far the strongest signal
2. **Which school the student attends**
3. **Quality of family relationships**
4. **Number of absences**
5. **Whether the student intends to pursue higher education**
6. **How often the student socializes with friends**
7. **Weekend alcohol use**
8. **Parents' education level**
9. **Amount of free time**

In short: a student's academic history and attendance are the clearest red flags, followed by family and lifestyle context.

## Recommendations

- Use this tool as a **flag for human follow-up**, not an automatic decision-maker. A flagged student should be reviewed by an advisor, not automatically penalized or labeled.
- Prioritize monitoring **prior course failures and attendance** — these are the most reliable early signals available.
- Treat this as a **starting prototype**. Before real deployment, the model should be tested on the university's own student population, since this version was trained on a dataset from a different school system.

## Limitations, in Plain Terms

- This tool is not perfect — it will miss some at-risk students and occasionally flag students who are actually fine.
- It was trained on data from schools in Portugal, not from this university, so results may look different once applied to our own students.
- This is a proof-of-concept meant to demonstrate feasibility, not a finished product ready for immediate use.

## Bottom Line

This prototype shows that an early-warning system built from routinely collected student data (attendance, past grades, basic background information) can meaningfully help identify students who need support — well before final grades confirm they've fallen behind. With further refinement and testing on the university's own data, this could become a practical tool for improving student retention.
