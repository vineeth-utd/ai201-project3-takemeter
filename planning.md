# Community

I chose **r/soccer** because it is one of the largest and most active online soccer communities, with discussions covering international tournaments, club football, transfers, tactics, managers, and players. The community contains a wide variety of discourse styles ranging from detailed tactical analysis to emotional match reactions and subjective player evaluations.

Before defining labels, I reviewed comments from multiple sources within r/soccer, including FIFA World Cup post-match threads, Daily Discussion threads, and Premier League discussion threads. After reading and collecting comments, three recurring discourse patterns consistently appeared: analytical explanations, subjective opinions, and emotional reactions.

---

# Label Taxonomy

## Label 1: Analysis

**Definition:** A comment that explains why something happened or supports a claim using reasoning, evidence, statistics, examples, tactics, or cause-and-effect logic.

### Clear Example 1

> "Limiting Croatia to 0.5 xg suggests that was a better defensive effort than most are saying. I know the back 4 was England's biggest concern going into the tournament but they weren't exactly leaking chances tonight."

### Clear Example 2

> "Manchester United have potential, but my god, they’re in for the rudest awakening when they go from 3,600 mins this year, to >5k next year. Equally, Chelsea are in a great spot to have a massive uplift going from >5k mins to 4k in terms of recovery. Will be interesting, but i really hope we defend it. Been almost a century since we have."

### Uncertain Example

> "Wirtz could score 2 own goals and miss 10 big chances and he‘d still get less criticism by our fans than sane lol. Havertz and Wirtz had complete stinkers today and the one who gets all the criticism is ofc sane"

**Could be labeled as:** Analysis, Opinion

**Final Label:** Analysis

**Reasoning:** Although the comment contains a strong opinion, the main purpose is explaining a perceived pattern in fan behavior. The comment provides reasoning for the claim rather than simply evaluating a player.

---

## Label 2: Opinion

**Definition:** A comment that evaluates, predicts, compares, ranks, praises, criticizes, or judges without substantial supporting reasoning.

### Clear Example 1

> "England were my favorites to win this world cup and are still my favorites to win it. Of course there's Argentina, France, Spain, Germany, maybe few others. But this England team feels right for this tournament."

### Clear Example 2

> "Expected way better from Ecuador for this game. Pretty pathetic."

### Uncertain Example

> "I love that Tuchel subbed in 3 attacking players even though they had the lead. No matter what happens I'm so happy that England at last look like a fun team to watch."

**Could be labeled as:** Opinion, Reaction

**Final Label:** Opinion

**Reasoning:** The comment contains emotional language ("I love"), but its primary purpose is evaluating a coaching decision rather than expressing an emotional reaction to a match event.

---

## Label 3: Reaction

**Definition:** A comment whose primary purpose is expressing emotion, excitement, frustration, disappointment, surprise, humor, or celebration.

### Clear Example 1

> "AVEEEEE IT!!! It’s coming home and there’s nothing you can do about it!!! HAROLDDDDD"

### Clear Example 2

> "Please neymar comebackk"

### Uncertain Example

> "It's wild that y'all are pretending like Brazil is a bottom tier team after a 3-0 win. A lot of y'all are gonna be dissapointed when your favs lose or get eliminated earlier. Says a lot that people have this much hate for a team with a win and a draw."

**Could be labeled as:** Reaction, Opinion

**Final Label:** Reaction

**Reasoning:** The comment contains an implied opinion about Brazil's quality, but the primary purpose is expressing frustration toward other commenters rather than evaluating the team itself.

---

# Hard Edge Cases

The most difficult boundary in this project is between Analysis and Opinion. Many soccer discussions contain both a judgment and supporting evidence, which makes it challenging to determine whether the primary purpose is explaining a conclusion or simply expressing one.

For example:

> "Limiting Croatia to 0.5 xg suggests that was a better defensive effort than most are saying. I know the back 4 was England's biggest concern going into the tournament but they weren't exactly leaking chances tonight."

This comment could be interpreted as either Analysis or Opinion. It contains a judgment about England's defensive performance, but it also uses a specific statistic as evidence. My decision rule is that if a comment uses evidence, examples, statistics, or reasoning to justify its conclusion, it will be labeled Analysis. If the comment primarily evaluates, predicts, or judges without substantial supporting reasoning, it will be labeled Opinion.

Another difficult boundary exists between Opinion and Reaction.

For example:

> "I love that Tuchel subbed in 3 attacking players even though they had the lead. No matter what happens I'm so happy that England at last look like a fun team to watch."

This comment contains emotional language ("I love"), but its primary purpose is evaluating a coaching decision. In these situations, comments are labeled according to their primary purpose rather than the presence of emotional wording alone.

During annotation, every comment was assigned exactly one label using these decision rules.

---

# Data Collection Plan

I collected comments from public discussions in **r/soccer** and **r/PremierLeague**, focusing on a mix of FIFA World Cup post-match threads, Daily Discussion threads, and Premier League discussion threads. Using multiple discussion types helped ensure that the dataset contained a variety of discourse styles rather than only match reactions.

My initial goal was to collect at least 200 comments while maintaining a reasonable balance between Analysis, Opinion, and Reaction comments. During collection, I labeled comments as they were added to the dataset instead of collecting all comments first and labeling later. This allowed me to monitor the class distribution and avoid overrepresenting a single category.

The final dataset contains **220 labeled comments** collected from **five discussion sources**:

* Four discussion threads from r/soccer
* One discussion thread from r/PremierLeague

Final label distribution:

* Analysis: 74 comments
* Opinion: 106 comments
* Reaction: 40 comments

I expected Opinion comments to be the largest category because soccer discussions naturally contain many predictions, evaluations, player comparisons, and judgments. However, I intentionally collected comments from different thread types to ensure Analysis and Reaction comments were also well represented.

If a label had become significantly underrepresented during collection, I planned to collect additional examples from discussion sources where that label appeared more frequently. For example, tactical discussions and long-form football debates typically produced more Analysis comments, while post-match threads produced more Reaction comments. This approach helped maintain a balanced dataset and prevented any single label from dominating the classification task.

---

# Evaluation Metrics

I will evaluate the classifier using overall accuracy, per-class precision, recall, F1-score, and a confusion matrix.

**Accuracy** provides a high-level measure of how often the model predicts the correct label. However, accuracy alone can be misleading because the dataset is not perfectly balanced. Since Opinion comments are more common than Reaction comments, a model could achieve reasonable accuracy while performing poorly on one of the smaller classes.

**Precision, recall, and F1-score** will be reported for each label individually:

* Precision measures how often a predicted label is correct.
* Recall measures how many examples of a label the model successfully identifies.
* F1-score balances precision and recall and provides a more complete view of performance.

I consider per-class F1-score especially important because the goal is not only to classify the most common comments correctly, but also to distinguish between Analysis, Opinion, and Reaction comments consistently.

I will also use a **confusion matrix** to understand which labels the model confuses most often. I expect the most challenging boundary to be between Analysis and Opinion because many soccer comments combine judgments with supporting evidence. The confusion matrix will help identify not only how many errors occur, but also which label pairs are most frequently confused. Directional confusion patterns can reveal whether specific label boundaries, such as Analysis versus Opinion, are not sufficiently represented in the training data.

Finally, I will compare the fine-tuned DistilBERT model against a zero-shot baseline using Groq's llama-3.3-70b-versatile model. This comparison is important because it shows whether fine-tuning on community-specific examples provides a meaningful improvement over a general-purpose language model.

---

# Dataset Splitting -

The dataset will be split into training, validation, and test sets using a 70% / 15% / 15% split. The training set will be used to fine-tune the model, the validation set will be used to monitor performance during training, and the test set will be reserved for final evaluation.

The test set will remain unseen during training and will only be used after training is complete. This is important because evaluating on examples the model has already seen would measure memorization rather than generalization. The hold-out test set provides the most realistic estimate of how well the classifier performs on new comments from the community.

Both the fine-tuned model and the zero-shot baseline will be evaluated on the same test set to ensure a fair comparison.

---

# Definition of Success

I do not expect perfect performance because the task is inherently subjective. Many soccer comments contain elements of multiple discourse styles, particularly at the boundary between Analysis and Opinion. As a result, some level of disagreement between humans and the model is expected.

I will consider the project successful if:

* The fine-tuned model achieves higher overall accuracy than the zero-shot baseline on the same test set.
* The fine-tuned model achieves at least 70% overall accuracy on the test set.
* No individual class has an F1-score below 0.60.
* The confusion matrix shows that the model can distinguish Analysis, Opinion, and Reaction comments reasonably consistently, even if some confusion remains between Analysis and Opinion.

For a real community tool, I would consider the classifier "good enough" if it reliably separates emotional reactions from more substantive discussion and if most of its mistakes occur at genuine boundary cases rather than obvious examples. In particular, I would expect the model to perform best on Reaction comments and find Analysis versus Opinion the most difficult distinction.

Even if the model does not achieve perfect accuracy, I will consider it useful if it provides a meaningful improvement over the baseline and reveals specific, interpretable patterns in its errors that could guide future dataset improvements.

---

# AI Tool Plan

## Label Stress-Testing

Before finalizing the label taxonomy, I used AI assistance to review the proposed labels and identify potential overlaps between Analysis, Opinion, and Reaction. I also used AI discussions to evaluate difficult examples that sat near label boundaries and to refine decision rules for ambiguous cases.

The primary goal was to ensure that the labels were mutually exclusive and that most comments could be assigned to exactly one category. In particular, I focused on the Analysis versus Opinion boundary because many soccer comments contain both a judgment and supporting reasoning.

---

## Annotation Assistance

I did not use an LLM to pre-label comments during dataset creation. All 220 comments were manually reviewed and labeled by me using the definitions and decision rules established during the label design phase.

However, I used AI assistance to review a subset of difficult examples after labeling and compare my reasoning against alternative interpretations. When disagreements occurred, I made the final labeling decision myself and updated the decision rules if necessary.

---

## Failure Analysis

After training and evaluation, I plan to use AI assistance to review the model's incorrect predictions and identify possible error patterns. For example, I will look for:

* Frequent confusion between Analysis and Opinion comments
* Whether short comments are harder to classify than longer comments
* Whether comments containing both emotion and evaluation are frequently misclassified
* Whether specific discussion types (post-match reactions, tactical discussions, player debates) produce more errors

Any patterns suggested by AI will be verified manually by reviewing the underlying examples rather than accepting the conclusions automatically. The goal is to use AI as a tool for identifying potential trends while ensuring that the final analysis remains grounded in the actual dataset and evaluation results.

---

# Mutual Exclusivity and Boundary Rules

The labels are designed to be mutually exclusive by focusing on the primary purpose of the comment.

* **Analysis** explains why.
* **Opinion** evaluates what.
* **Reaction** expresses how someone feels.

When a comment contains elements of multiple labels, the primary purpose of the comment determines the final label. During annotation, every comment was assigned exactly one label. No "other" category was used because the three labels covered the vast majority of discourse observed in r/soccer discussions.

The most difficult boundary is between Analysis and Opinion because many soccer discussions combine a judgment with supporting evidence. My decision rule is that if a comment provides evidence or reasoning that explains the conclusion, it is labeled Analysis. If it primarily states a judgment or prediction without substantial reasoning, it is labeled Opinion.

---

# Community and Label Summary

r/soccer contains a mixture of tactical discussion, player and team evaluations, predictions, and emotional reactions to matches and football-related events. The distinction between Analysis, Opinion, and Reaction matters because soccer fans regularly debate whether a comment is supported by reasoning, based on personal belief, or simply reacting emotionally to what happened. These three labels capture meaningful differences in discourse while remaining mutually exclusive and applicable to more than 90% of the comments observed during data collection.