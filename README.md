# TakeMeter

TakeMeter is a fine-tuned text classification system that analyzes discourse in online soccer communities. The goal of the project is to classify soccer discussion comments into one of three categories:

* Analysis
* Opinion
* Reaction

The dataset consists of 220 manually labeled comments collected from **r/soccer** and **r/PremierLeague** discussion threads. Using this dataset, I fine-tuned **DistilBERT** and compared its performance against a zero-shot baseline using Groq's **llama-3.3-70b-versatile** model.

The project explores how well a small fine-tuned model can learn distinctions between evidence-based analysis, subjective opinions, and emotional reactions in soccer discussions.

---

## Community and Classification Task

This project focuses on discourse within online soccer communities, primarily **r/soccer**, with additional comments collected from **r/PremierLeague**. These communities contain a wide range of discussion styles, including tactical analysis, player and team evaluations, transfer speculation, predictions, celebrations, frustrations, and reactions to match events.

The classification task is to identify the primary type of discourse expressed in a comment. Rather than measuring whether a comment is correct or incorrect, the goal is to determine whether the comment is primarily providing analysis, expressing an opinion, or reacting emotionally to an event.

This task is interesting because the boundaries between these categories are often subtle. Many soccer comments contain a mixture of reasoning, evaluation, and emotion. For example, a comment may criticize a player's performance while also explaining the tactical reasons behind that criticism. Distinguishing between these discourse styles requires understanding not only the topic of the comment but also its primary purpose.

By training a classifier on manually labeled examples, the project investigates how well a fine-tuned language model can learn these distinctions compared to a general-purpose zero-shot language model.

---

## Label Taxonomy

The classifier assigns each comment to exactly one of three labels.

### Analysis

A comment that explains why something happened or supports a claim using reasoning, evidence, statistics, examples, tactics, or cause-and-effect logic.

**Examples**

> "Limiting Croatia to 0.5 xG suggests that was a better defensive effort than most are saying. I know the back 4 was England's biggest concern going into the tournament but they weren't exactly leaking chances tonight."

> "Manchester United have potential, but my god, they’re in for the rudest awakening when they go from 3,600 mins this year, to >5k next year. Equally, Chelsea are in a great spot to have a massive uplift going from >5k mins to 4k in terms of recovery. Will be interesting, but i really hope we defend it. Been almost a century since we have."

---

### Opinion

A comment that evaluates, predicts, compares, ranks, praises, criticizes, or judges without substantial supporting reasoning.

**Examples**

> "England were my favorites to win this world cup and are still my favorites to win it. Of course there's Argentina, France, Spain, Germany, maybe few others. But this England team feels right for this tournament."

> "Expected way better from Ecuador for this game. Pretty pathetic."

---

### Reaction

A comment whose primary purpose is expressing emotion, excitement, frustration, disappointment, surprise, humor, or celebration.

**Examples**

> "AVEEEEE IT!!! It’s coming home and there’s nothing you can do about it!!! HAROLDDDDD"

> "Please neymar comebackk"

### Annotation Rules

To keep the labels mutually exclusive, comments were labeled according to their primary purpose:

* **Analysis** explains why.
* **Opinion** evaluates what.
* **Reaction** expresses how someone feels.

Every comment was assigned exactly one label, and no additional "other" category was used.

---

## Dataset

### Data Source

The dataset consists of 220 manually labeled comments collected from public discussion threads in r/soccer and r/PremierLeague. Comments were gathered from a mixture of FIFA World Cup post-match threads, Daily Discussion threads, and Premier League discussion threads to capture different styles of soccer discourse.

### Label Distribution

| Label     |   Count | Percentage |
| --------- | ------: | ---------: |
| Analysis  |      74 |      33.6% |
| Opinion   |     106 |      48.2% |
| Reaction  |      40 |      18.2% |
| **Total** | **220** |   **100%** |

No single label exceeded 70% of the dataset, which helped reduce the risk of the model learning a majority-class shortcut.

### Labeling Process

All comments were manually reviewed and assigned exactly one label based on the definitions described above. Rather than collecting all comments first and labeling them afterward, comments were labeled during collection so that class balance could be monitored continuously.

The most difficult part of the annotation process was distinguishing between Analysis and Opinion. Many soccer comments contain both a judgment and supporting reasoning, requiring a decision about the comment's primary purpose.

### Difficult-to-Label Examples

#### Example 1

> "Limiting Croatia to 0.5 xG suggests that was a better defensive effort than most are saying. I know the back 4 was England's biggest concern going into the tournament but they weren't exactly leaking chances tonight."

**Possible labels:** Analysis, Opinion

**Final label:** Analysis

**Reasoning:** The comment contains a judgment about England's defensive performance, but the conclusion is supported using a specific statistic (xG). The evidence is central to the argument, so it was labeled Analysis.

---

#### Example 2

> "I love that Tuchel subbed in 3 attacking players even though they had the lead. No matter what happens I'm so happy that England at last look like a fun team to watch."

**Possible labels:** Opinion, Reaction

**Final label:** Opinion

**Reasoning:** The comment contains emotional language, but its primary purpose is evaluating a coaching decision rather than expressing an emotional reaction to a match event.

---

#### Example 3

> "It's wild that y'all are pretending like Brazil is a bottom tier team after a 3-0 win. A lot of y'all are gonna be disappointed when your favs lose or get eliminated earlier."

**Possible labels:** Reaction, Opinion

**Final label:** Reaction

**Reasoning:** The comment contains an implied opinion about Brazil's quality, but the primary purpose is expressing frustration toward other commenters rather than evaluating the team itself.
