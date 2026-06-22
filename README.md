# TakeMeter

TakeMeter is a fine-tuned text classification system that analyzes discourse in online soccer communities. The goal of the project is to classify soccer discussion comments into one of three categories:

* Analysis
* Opinion
* Reaction

The dataset consists of 220 manually labeled comments collected from **r/soccer** and **r/PremierLeague** discussion threads. Using this dataset, I fine-tuned **DistilBERT** and compared its performance against a zero-shot baseline using Groq's **llama-3.3-70b-versatile** model.

The project explores how well a small fine-tuned model can learn distinctions between evidence-based analysis, subjective opinions, and emotional reactions in soccer discussions.

## Community and Classification Task

This project focuses on discourse within online soccer communities, primarily **r/soccer**, with additional comments collected from **r/PremierLeague**. These communities contain a wide range of discussion styles, including tactical analysis, player and team evaluations, transfer speculation, predictions, celebrations, frustrations, and reactions to match events.

The classification task is to identify the primary type of discourse expressed in a comment. Rather than measuring whether a comment is correct or incorrect, the goal is to determine whether the comment is primarily providing analysis, expressing an opinion, or reacting emotionally to an event.

This task is interesting because the boundaries between these categories are often subtle. Many soccer comments contain a mixture of reasoning, evaluation, and emotion. For example, a comment may criticize a player's performance while also explaining the tactical reasons behind that criticism. Distinguishing between these discourse styles requires understanding not only the topic of the comment but also its primary purpose.

By training a classifier on manually labeled examples, the project investigates how well a fine-tuned language model can learn these distinctions compared to a general-purpose zero-shot language model.