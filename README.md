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

---

## Training Approach

### Base Model

The classifier was built by fine-tuning **distilbert-base-uncased**, a lightweight transformer model based on BERT. DistilBERT was chosen because it provides strong language understanding performance while requiring fewer computational resources than larger transformer models.

### Training Setup

Training was performed in **Google Colab** using a free T4 GPU. The dataset was automatically split into training, validation, and test sets using a 70% / 15% / 15% ratio. Comments were tokenized using the DistilBERT tokenizer with a maximum sequence length of 256 tokens.

### Hyperparameter Decisions

The initial training run used the notebook defaults:

* Epochs: 3
* Learning Rate: 2e-5
* Batch Size: 16

However, the initial 3-epoch model struggled to distinguish between the Analysis and Reaction classes and frequently predicted Opinion instead. The validation metrics suggested that the model had not learned the class boundaries effectively, so I hypothesized that the model was undertrained rather than overfitting. To test this, I increased the number of training epochs while keeping the learning rate and batch size unchanged.

I also reduced the warmup period from the notebook default because the dataset was small and the total number of training steps was limited. With the original configuration, the model spent a large portion of training in the warmup phase and did not appear to learn effectively.

The final model was trained for **7 epochs** using:

* Epochs: 7
* Learning Rate: 2e-5
* Batch Size: 16
* Weight Decay: 0.01
* Warmup Steps: 0

The 7-epoch model achieved the best overall performance, improving overall accuracy and significantly improving Analysis classification compared to earlier training runs. Increasing training beyond 7 epochs did not produce meaningful additional improvements, so the 7-epoch model was selected as the final model.

---

## Baseline Approach

Before fine-tuning DistilBERT, I evaluated a zero-shot baseline using **Groq's llama-3.3-70b-versatile** model. The purpose of the baseline was to measure how well a general-purpose language model could perform the classification task without any task-specific training.

The baseline prompt described the soccer discussion domain, defined the three labels (Analysis, Opinion, and Reaction), provided one example for each label, and instructed the model to return only the label name. Each test example was classified independently using Groq's llama-3.3-70b-versatile model. The same held-out test set used for the fine-tuned model was also used for the baseline evaluation to ensure a fair comparison.

The prompt included the following label definitions:

* **Analysis:** A comment that explains why something happened or supports a claim using reasoning, evidence, statistics, examples, tactics, or cause-and-effect logic.
* **Opinion:** A comment that evaluates, predicts, compares, ranks, praises, criticizes, or judges without substantial supporting reasoning.
* **Reaction:** A comment whose primary purpose is expressing emotion, excitement, frustration, disappointment, surprise, humor, or celebration.

The baseline achieved **72.7% accuracy** on the test set and served as the benchmark against which the fine-tuned model was evaluated.

---

## Evaluation Report

### Overall Results

The final fine-tuned DistilBERT model was evaluated against a zero-shot baseline using the same held-out test set.

| Model                                        | Accuracy |
| -------------------------------------------- | -------: |
| Zero-Shot Baseline (llama-3.3-70b-versatile) |    72.7% |
| Fine-Tuned DistilBERT                        |    75.8% |

The fine-tuned model achieved a modest improvement in overall accuracy compared to the baseline. While the improvement was relatively small, the class-level metrics reveal more meaningful differences between the two approaches.

---

### Per-Class Metrics

#### Zero-Shot Baseline

| Label    | Precision | Recall |   F1 |
| -------- | --------: | -----: | ---: |
| Analysis |      0.80 |   0.36 | 0.50 |
| Opinion  |      0.65 |   0.94 | 0.77 |
| Reaction |      1.00 |   0.83 | 0.91 |

#### Fine-Tuned DistilBERT

| Label    | Precision | Recall |   F1 |
| -------- | --------: | -----: | ---: |
| Analysis |      1.00 |   0.64 | 0.78 |
| Opinion  |      0.67 |   1.00 | 0.80 |
| Reaction |      1.00 |   0.33 | 0.50 |

The most significant improvement occurred in the Analysis category, where F1 increased from 0.50 to 0.78. The model became much better at identifying evidence-based reasoning and tactical discussion after fine-tuning. Opinion performance remained strong, while Reaction performance decreased substantially.

---

### Confusion Matrix

The confusion matrix below shows the predictions made by the final fine-tuned model on the test set.

| True \ Predicted | Analysis | Opinion | Reaction |
| ---------------- | -------- | ------- | -------- |
| Analysis         | 7        | 4       | 0        |
| Opinion          | 0        | 16      | 0        |
| Reaction         | 0        | 4       | 2        |

The largest source of error was the Reaction → Opinion direction. Four of the six Reaction comments were classified as Opinion, while Opinion comments were almost never classified as Reaction. This directional pattern suggests that the model learned a strong Opinion boundary and often treated emotional criticism or frustration as evaluative commentary rather than emotional reaction.

---

### Error Analysis

#### Error 1: Analysis → Opinion

**Comment**

> "Manchester United have potential, but my god, they’re in for the rudest awakening when they go from 3,600 mins this year, to >5k next year. Equally, Chelsea are in a great spot to have a massive uplift going from >5k mins to 4k in terms of recovery."

**True Label:** Analysis
**Predicted Label:** Opinion

**Why it failed**

This comment combines prediction and reasoning. Although it provides evidence related to fixture load and player minutes, it also contains strong evaluative language. The model appears to focus on the prediction and judgment rather than the supporting evidence.

**What could improve it**

Additional training examples that combine evaluation with detailed reasoning may help the model learn that the presence of evidence should outweigh the presence of subjective language.

---

#### Error 2: Reaction → Opinion

**Comment**

> "A 2 hour wait between primetime games on a Saturday is ridiculous. FIFA really fucked the scheduling. It's not even consistent from day to day"

**True Label:** Reaction
**Predicted Label:** Opinion

**Why it failed**

The comment is primarily expressing frustration, which fits the Reaction label. However, it also contains criticism of FIFA's scheduling decisions. The model appears to interpret the criticism as an evaluation rather than recognizing the emotional tone.

**What could improve it**

More Reaction examples containing criticism, frustration, or complaints would help the model learn that emotional expression can still be the primary purpose of a comment.

---

#### Error 3: Reaction → Opinion

**Comment**

> "Struggling to understand why Rosenoir was even mentioned in this lmao"

**True Label:** Reaction
**Predicted Label:** Opinion

**Why it failed**

This is a short comment with limited context. Humans can infer frustration and disbelief from the tone, but the model receives very little information beyond a mild criticism.

**What could improve it**

The dataset contains relatively few short Reaction comments. Additional examples of brief emotional reactions could help the model learn this pattern more effectively.

---

### Error Pattern Analysis

A consistent pattern emerged across the misclassified examples: the model frequently predicted Opinion when a comment contained both emotion and evaluation.

The baseline model struggled primarily with the Analysis versus Opinion boundary, as reflected by the low Analysis recall (0.36). After fine-tuning, Analysis F1 improved from 0.50 to 0.78, indicating that the model learned this distinction much more effectively.

The dominant error pattern was `Reaction → Opinion` rather than `Opinion → Reaction`.

This suggests that the model learned to associate evaluative language with the Opinion label, even when the primary purpose of the comment was emotional expression.

---

### Sample Classifications

| Comment                                                                                        | Predicted Label | Confidence |
| ---------------------------------------------------------------------------------------------- | --------------- | ---------: |
| "Limiting Croatia to 0.5 xG suggests that was a better defensive effort than most are saying." | Analysis        |       0.88 |
| "England were my favorites to win this World Cup and are still my favorites to win it."        | Opinion         |       0.91 |
| "AVEEEEE IT!!! It’s coming home and there’s nothing you can do about it!!! HAROLDDDDD"         | Reaction        |       0.79 |
| "A 2 hour wait between primetime games on a Saturday is ridiculous."                           | Opinion         |       0.70 |
| "Struggling to understand why Rosenoir was even mentioned in this lmao"                        | Opinion         |       0.59 |

The first example is a good demonstration of the model's improved ability to identify Analysis comments. The prediction is reasonable because the comment uses specific evidence (xG) to support a conclusion, which closely matches the definition of Analysis used during annotation.

---

## Reflection: What the Model Learned vs. What I Intended

My original goal was to build a classifier that could distinguish between three different discourse styles in soccer discussions:

* Analysis: evidence-based reasoning and explanation
* Opinion: evaluations, predictions, and judgments
* Reaction: emotional responses to events

The final model successfully learned part of this distinction, but not exactly in the way I originally intended.

One of the most encouraging results was the improvement in Analysis classification. Compared to the zero-shot baseline, the fine-tuned model became much better at recognizing comments that contained supporting evidence, statistics, tactical explanations, and cause-and-effect reasoning. This suggests that the model learned some of the patterns that separate analytical discussion from simple evaluation.

However, the model struggled to learn the Reaction category. Many Reaction comments were classified as Opinion, particularly when they contained criticism, frustration, or evaluative language. For example, comments expressing anger toward FIFA scheduling decisions or disbelief about transfer rumors were often predicted as Opinion rather than Reaction.

This suggests that the model learned a decision boundary that prioritizes evaluative language over emotional intent. In other words, it appears to focus more on what is being said than why it is being said. Human annotators can recognize that a comment is primarily expressing frustration even when it contains criticism, but the model often treated criticism itself as the defining feature.

As a result, the model learned the Analysis versus Opinion distinction better than expected, but learned the Reaction versus Opinion distinction less effectively than intended. If I were to continue the project, I would focus on collecting more Reaction examples that contain criticism, sarcasm, and frustration in order to strengthen that boundary during training.

Overall, the project reinforced an important lesson: a model does not learn label definitions directly. It learns patterns from examples. Even when the label definitions appear clear to humans, the model may discover a different decision boundary based on the signals that are most common in the training data.

---

## Spec Reflection

One way the project specification helped guide my implementation was its emphasis on label design before model training. Spending time defining the Analysis, Opinion, and Reaction categories before collecting the full dataset made the annotation process much more consistent and revealed potential edge cases early. In particular, thinking about difficult boundary cases between Analysis and Opinion helped prevent many labeling inconsistencies later.

One way my implementation diverged from the original plan was during model training. I initially used the notebook's default training configuration of 3 epochs, but the resulting model heavily over-predicted the Opinion class and performed poorly on the Analysis and Reaction categories. After reviewing the validation results and error patterns, I increased the training duration to 7 epochs. This produced a significantly stronger model and demonstrated that the default configuration was not sufficient for this dataset.

---

## AI Usage

### Instance 1: Label Taxonomy Design

I used AI assistance while designing the label taxonomy for the project. After identifying the initial categories (Analysis, Opinion, and Reaction), I discussed potential overlaps between the labels and reviewed several difficult examples that sat near category boundaries.

The AI helped identify situations where comments could reasonably fit multiple labels, particularly Analysis versus Opinion and Opinion versus Reaction. Based on these discussions, I refined the decision rules used during annotation. For example, I adopted the rule that comments containing evidence or reasoning should be labeled Analysis even when they also contain strong opinions.

---

### Instance 2: Annotation Review

I manually labeled all 220 comments myself and did not use an LLM to pre-label the dataset. However, I used AI assistance to review a subset of difficult examples after labeling.

For several comments, I compared my label choice with alternative interpretations suggested by the AI. When disagreements occurred, I made the final labeling decision myself and updated the annotation guidelines if necessary. This process helped improve consistency without delegating the labeling task itself.

---

### Instance 3: Error Analysis

After evaluating the fine-tuned model, I used AI assistance to help identify common patterns among the model's misclassified examples.

The AI suggested that many errors involved comments containing both emotional language and evaluation. After reviewing the examples manually, I confirmed a consistent Reaction → Opinion confusion pattern. I incorporated this finding into the final evaluation report and used it to explain the gap between the intended label definitions and the model's learned decision boundary.