# ai201-project3-takemeter

## Community Choice and Reasoning
<!-- Community: What community did you choose and why? Why is this community a good fit for a classification task — what makes the discourse varied enough to be interesting? -->
r/AsianBeauty contains a wide variety of skincare and beauty-related discussions, including product recommendations, reviews, routines, troubleshooting, ingredient discussions, and personal experiences. Although all posts relate to Asian beauty products, the intent behind posts varies significantly, making it well suited for a text classification task.

This community is a good fit because many posts share similar vocabulary (product names, skincare concerns, routines), but differ in purpose. For example, one user may ask for recommendations, another may review a product, another may share a haul, while another may simply vent about a disappointing purchase. The classifier therefore needs to understand intent rather than relying only on keywords.


## Label Taxonomy
<!-- Labels: What are your 2–4 labels? Define each in a complete sentence. Include 2 example posts per label. -->
- `recommendation`: A post whose primary purpose is to request or provide product recommendations based on a specific skin concern, skin type, ingredient, or budget.
  - "Looking for a lightweight moisturizer for oily skin"
  - "Best Japanese sunscreen for sensitive skin?"
- `review`: A post whose primary purpose is to evaluate one or more products based on personal experience, including mini reviews, full reviews, empties, first impressions, and haul impressions.
  - "Review: Skin1004 Madagascar Centella Ampoule after three months."
  - "Haul review of Olive Young purchases."
- `question`: A post primarily seeking factual information, advice, or clarification rather than asking for product recommendations.
  - "Can niacinamide and vitamin C be used together?"
  - "Why is my sunscreen pilling after moisturizer?"
- `rant`: A post whose primary purpose is expressing frustration, disappointment, or a negative personal experience rather than requesting advice or reviewing a product objectively.
  - "I'm so tired of every sunscreen breaking me out."
  - "Ordering from this retailer has been a terrible experience."


## Data Collection
Data was manually collected from r/AsianBeauty. All 203 samples were manually labeled.
- Dataset size: 203
- Label distribution: question (50), rant (50), recommendation (51), review (52)

### Difficult-to-label examples
1. Talks about haul and then asks question
"These are what I've picked up both offline in Japan and from Qoo10 recently. I finally got around to buying a bunch of products that people kept recommending, especially for summer. Products:    Hatomugi Skin Conditioning Milk    Suisai Beauty Clear Powder Wash    Pelican Soap Hip Care Scrub Soap    Fino Premium Touch Smoothing & Moisturizing Hair Oil    Dove Osmanthus Creamy Body Scrub    Biore Cooling Body Mist    BCL Nail Nail Cuticle Repair Serum    Quality 1st Derma Laser Super Ceramide 100 Mask    ANUX(Name banned in this sub) Azelaic Acid 15+ Cica Serum    BCL Blondy Me Hair Milk Oil    Urbanand City Breeze 32° Facial Spray Hopefully I'll get around to reviewing all of them over the next few weeks. Most of these seem to be pretty popular in Japan or were recommended to me as good summer products, so I figured I'd give them a try.Has anyone here used any of these before? Would love to hear what you thought, or if there's anything I should try first. " 
 - Decison: Question. The question has higher priority over the haul details (review).
2. Compliments a product and then asks question
"I love the Judydoll Classic Iron Mascara… but how do you get it off?!"
 - Decision: Question. Main goal of post is to figure out how to remove the mascara, not complimenting the mascara (review)
3. Complaints about a brand
"do not buy from Tirtir, they missed packing 1 item I ordered, and never replied, claiming its been 5 months so its “out of policy”"
 - Decision: Rant. Complaints about the brand is not a review, its a rant

## Fine-tuning approach
<!-- : base model, training setup, and at least one hyperparameter decision -->
Base Model: distilbert-base-uncased (via Hugging Face)
Hardware: Google Colab T4 GPU
Hyperparameters: 
 - Num Train Epochs: 3 (good for small datasets)
 - Learning Rate: 2e-5 (standard for BERT-family model)
 - Batch Size: 16 (fit T4 GPU comfortably)


## Baseline description
<!-- prompt used and how results were collected -->
### Prompt
You are classifying posts from r/AsianBeauty.
Assign each post to exactly one of the following categories.

"recommendation": A post whose primary purpose is to request or provide product recommendations based on a specific skin concern, skin type, ingredient, or budget.
Example: "Best Japanese sunscreen for sensitive skin?"

"review": A post whose primary purpose is to evaluate one or more products based on personal experience, including mini reviews, full reviews, empties, first impressions, and haul impressions.
Example: "Review: Skin1004 Madagascar Centella Ampoule after three months."

"question": A post primarily seeking factual information, advice, or clarification rather than asking for product recommendations.
Example: "Can niacinamide and vitamin C be used together?"

"rant": A post whose primary purpose is expressing frustration, disappointment, or a negative personal experience rather than requesting advice or reviewing a product objectively.
Example: "Ordering from this retailer has been a terrible experience."

Respond with ONLY the label name.
Do not explain your reasoning.

Valid labels:
"recommendation"
"question"
"review"
"rant"

### Result collection
Baseline Model: Zero-shot prompting with Groq's llama-3.3-70b-versatile.
The baseline classifier used Groq's Llama-3.3-70B-Versatile in a zero-shot setting. A carefully designed system prompt defined the four labels (recommendation, review, question, and rant) using plain-language descriptions, one example post per label, and tie-breaking instructions that emphasized classifying based on the author's primary intent. The model was instructed to respond with only the label name to simplify parsing.

Each post in the test set was sent individually to the model using the Groq Chat Completions API with temperature=0 and max_tokens=20. The returned label was validated against the set of valid labels before being recorded. Predictions from all test examples were then compared with the manually annotated ground-truth labels to compute accuracy, precision, recall, F1-score, and the confusion matrix.

<!-- Train: 142 examples
Validation: 30 examples
Test: 31 examples

Train label distribution:
label
recommendation    36
review            36
rant              35
question          35
Name: count, dtype: int64

Test label distribution:
label
review            8
question          8
rant              8
recommendation    7
Name: count, dtype: int6 -->


## Evaluation Report

### Per-class metrics (baseline):
| Label          | Precision | Recall | F1-score | Support |
| -------------- | --------: | -----: | -------: | ------: |
| recommendation |      0.83 |   0.71 |     0.77 |       7 |
| question       |      0.86 |   0.75 |     0.80 |       8 |
| review         |      0.80 |   1.00 |     0.89 |       8 |
| rant           |      1.00 |   1.00 |     1.00 |       8 |
| **accuracy**   |           |        | **0.87** |  **31** |
| macro avg      |      0.87 |   0.87 |     0.86 |      31 |
| weighted avg   |      0.87 |   0.87 |     0.87 |      31 |



### Per-class metrics (fine-tuned model):
| Label          | Precision | Recall | F1-score | Support |
| -------------- | --------: | -----: | -------: | ------: |
| recommendation |      0.60 |   0.86 |     0.71 |       7 |
| question       |      0.67 |   0.25 |     0.36 |       8 |
| review         |      0.50 |   1.00 |     0.67 |       8 |
| rant           |      1.00 |   0.25 |     0.40 |       8 |
| **accuracy**   |           |        | **0.58** |  **31** |
| macro avg      |      0.69 |   0.59 |     0.53 |      31 |
| weighted avg   |      0.69 |   0.58 |     0.53 |      31 |


### Performance Metrics
| Model                                   | Accuracy |
| --------------------------------------- | -------: |
| Zero-shot baseline (Groq Llama-3.3-70B) |    0.871 |
| Fine-tuned DistilBERT                   |    0.581 |
Fine-tuning regression: 0.290

### Fine-Tuned Model Confusion Matrix
| Label (predicted->) | Recommendation | Question | Review | Rant |
| ----------------- | -------------: | -------: | -----: | ---: |
| Recommendation (t)|              6 |        0 |      1 |    0 |
| Question (true)   |              2 |        2 |      4 |    0 |
| Review (true)     |              0 |        0 |      8 |    0 |
| Rant (true)       |              2 |        1 |      3 |    2 |

### Wrong prediction analyzation
<!-- At least 3 specific wrong predictions are analyzed — each with an explanation tied to the data, the label boundary, or the model's behavior (not just "it got it wrong"). -->
Wrong predictions: 13 / 31

1. "Hi i am on a skincare journey to find products that work for me instead of getting the nest viral product. People who break out from oils sunflower oil, jojoba oil, mineral oil, and have fungal acne w..."
 - True:      recommendation
 - Predicted: review  (confidence: 0.26)
 - The model incorrectly classifies this as a review because the post contains extensive personal skincare context and mentions specific ingredients and oils. These are features commonly associated with product evaluations. However, the author’s intent is to request product suggestions based on skin concerns, making it a recommendation post. This indicates the model relies heavily on presence of skincare experience language rather than detecting future-oriented intent (seeking products).

2. "Daiso Korea's top 3 skincare products this week include a 65-cent PDRN sheet mask - has anyone tried it?"
- True:      question
- Predicted: recommendation  (confidence: 0.27)
- This post sits on a boundary between asking for information and requesting recommendations. While the explicit structure is a question (“has anyone tried it?”), it references product selection and rankings (“top 3 skincare products”), which likely triggered the model to interpret it as a recommendation request. This highlights ambiguity in posts that ask about other users’ experiences with recommended items, which blend question and recommendation signals.

3. "I miss when Olive Young sales were actually good. Everything feels so much more expensive now."
- True:      rant
- Predicted: review  (confidence: 0.26)
- The model misclassifies this as a review due to the evaluative tone and mention of a specific retailer. However, the post expresses frustration rather than evaluating a product based on usage experience. This suggests the model conflates negative sentiment + domain-specific entities with product reviews, instead of distinguishing emotional venting (rant) from structured evaluation (review).

### Reflection
The model consistently failed to distinguish between “question” and “recommendation” posts when product names were present, revealing a structural bias toward surface-level lexical cues over intent. Posts asking questions such as “has anyone tried this product?” or “where can I buy X?” were frequently predicted as recommendations, because they contain shopping-related language and product mentions that resemble recommendation-seeking behavior in the training distribution.

A second, more subtle failure pattern occurred between “rant” and “review” labels, where emotionally negative posts about products (e.g., complaints about reformulations or pricing changes) were classified as reviews. This suggests the model learned to associate sentiment + product mention with “review,” even when the post lacked any structured evaluation or comparative analysis.

Overall, the intended separation was based on user intent (asking, evaluating, or venting), but the model instead learned a shortcut based on domain entities (product names, brands, skincare terms). This mismatch between intent-based labeling and entity-driven patterns explains most of the observed misclassifications, particularly the systematic confusion between question vs. recommendation and rant vs. review.

---

## Spec Reflection
<!-- one way the spec helped you, one way implementation diverged from it and why -->
<!-- Reflect on how planning.md shaped your implementation.
     Answer both questions with at least 2–3 sentences each. -->

**One way the spec helped you during implementation:**
The specification helped enforce clear decision boundaries between labels before any model training or evaluation began. By requiring explicit definitions and examples for each class in planning.md, it forced early identification of ambiguous cases such as “rant vs review” and “question vs recommendation.” This improved consistency during annotation and made it easier to debug classification errors later, since each prediction could be traced back to a well-defined intent rule.

**One way your implementation diverged from the spec, and why:**
During implementation, additional tie-breaking heuristics were introduced in the baseline prompt that were not originally specified in planning.md, such as prioritizing “primary intent” when posts contained multiple signals (e.g., complaint + request for advice). This divergence was necessary because early model outputs showed consistent ambiguity in mixed-intent posts, especially those combining emotional frustration with product discussion. Adding these rules improved baseline stability, but slightly shifted the classifier from a pure label-definition approach to a more guided inference strategy.

---

## AI Usage
<!-- Describe at least 2 specific instances where you used an AI tool during this project. 
     For each: what did you give the AI as input, what did it produce, and what did you
     change, override, or direct differently?

     "I used Claude to help me code" is not sufficient.
     "I gave Claude my X section from planning.md and asked it to implement
     function(). It returned a function using Y. I overrode the
     Z because AA" -->

**Instance 1** Label stress-testing

- *What I gave the AI:* I gave Claude my label definitions before annotating the dataset. I provided the model with my four label definitions (recommendation, review, question, and rant) along with my hard edge case rules
- *What it produced:* It generated 5–10 Reddit posts that intentionally sit between two labels (for example, a product review that ends by asking for recommendations)
- *What I changed or overrode:* I assigned a label myself. I found posts that cannot be classified consistently using my previous definitions, which led me to revise the label definitions or edge case rules before collecting and annotating the 200-post dataset.

**Instance 2** Failure Analysis 

- *What I gave the AI:* After evaluating the classifier, I collected all incorrectly classified posts and provide them to ChatGPT along with both the predicted labels and the true labels. I will ask the model to identify common error patterns
- *What it produced:* A list of clear patterns between all the wrong predictions
- *What I changed or overrode:* I manually inspected the misclassified posts to verify that the suggested patterns are actually present before including them in my evaluation report.
