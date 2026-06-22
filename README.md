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
