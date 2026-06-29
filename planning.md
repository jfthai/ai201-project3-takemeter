# TakeMeter - planning.md

https://www.reddit.com/r/AsianBeauty/

## Community
<!-- Community: What community did you choose and why? Why is this community a good fit for a classification task — what makes the discourse varied enough to be interesting? -->
r/AsianBeauty contains a wide variety of skincare and beauty-related discussions, including product recommendations, reviews, routines, troubleshooting, ingredient discussions, and personal experiences. Although all posts relate to Asian beauty products, the intent behind posts varies significantly, making it well suited for a text classification task.

This community is a good fit because many posts share similar vocabulary (product names, skincare concerns, routines), but differ in purpose. For example, one user may ask for recommendations, another may review a product, another may share a haul, while another may simply vent about a disappointing purchase. The classifier therefore needs to understand intent rather than relying only on keywords.


## Labels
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


## Hard Edge Cases
<!-- Hard edge cases: What type of post will be genuinely ambiguous between two labels? How will you handle it when you encounter it during annotation? -->
Some posts naturally belong to multiple categories.

Examples include:
- A user reviews a product and then asks whether they should continue using it.
- A user describes a frustrating skincare experience before asking for product recommendations.
- A haul post that briefly reviews each purchased item.

To maintain consistency, each post will receive the label that best reflects its primary intent.

Priority order when annotating:
1. Recommendation (asking for recommendations)
2. Question (asking for information)
3. Review (sharing product experiences)
4. Rant (primarily expressing frustration)

For example, a post titled "This sunscreen keeps breaking me out. Any alternatives?" would be labeled recommendation, because the user's goal is to receive recommendations rather than vent.

Examples in posts.csv
1. Talks about haul and then asks question
"These are what I've picked up both offline in Japan and from Qoo10 recently. I finally got around to buying a bunch of products that people kept recommending, especially for summer. Products:    Hatomugi Skin Conditioning Milk    Suisai Beauty Clear Powder Wash    Pelican Soap Hip Care Scrub Soap    Fino Premium Touch Smoothing & Moisturizing Hair Oil    Dove Osmanthus Creamy Body Scrub    Biore Cooling Body Mist    BCL Nail Nail Cuticle Repair Serum    Quality 1st Derma Laser Super Ceramide 100 Mask    ANUX(Name banned in this sub) Azelaic Acid 15+ Cica Serum    BCL Blondy Me Hair Milk Oil    Urbanand City Breeze 32° Facial Spray Hopefully I'll get around to reviewing all of them over the next few weeks. Most of these seem to be pretty popular in Japan or were recommended to me as good summer products, so I figured I'd give them a try.Has anyone here used any of these before? Would love to hear what you thought, or if there's anything I should try first. " 
 - Decison: Question. The question has higher priority over the haul details (review).
2. Compliments a product and then asks question
"I love the Judydoll Classic Iron Mascara… but how do you get it off?!"
 - Decision: Question. Main goal of post is to figure out how to remove the mascara, not complimenting the mascara (review)
3. Complaints about a brand
"do not buy from Tirtir, they missed packing 1 item I ordered, and never replied, claiming its been 5 months so its “out of policy”"
 - Decision: Rant. Complaints about the brand is not a review, its a rant

## Data collection 
<!-- Where will you collect examples? How many per label? What will you do if a label is underrepresented after 200 examples? -->
Posts will be collected from r/AsianBeauty using Reddit's search and filtering tools.

Target dataset:
- 50 recommendation posts
- 50 review posts
- 50 question posts
- 50 rant posts
for approximately 200 labeled examples.

If one category is underrepresented after collecting 200 posts, I will intentionally search using keywords such as
"recommend", "review", "haul", "question", "help", "rant", "disappointed" to gather additional examples until the dataset is reasonably balanced.

## Evaluation metrics
<!-- Which metrics will you use to evaluate your model and why are those the right ones for this specific task? (Accuracy alone is not enough — explain what else you need and why.) -->
I will evaluate the classifier using:
- Accuracy — measures overall classification performance.
- Precision — ensures that posts assigned to each label are actually correct.
- Recall — measures how many posts of each label the classifier successfully identifies.
- F1-score (macro averaged) — balances precision and recall while giving equal importance to every label, even if the dataset is not perfectly balanced.
- Confusion matrix — identifies which categories are most commonly confused, especially between reviews, recommendations, and questions.

Accuracy alone is insufficient because a classifier could achieve high accuracy by favoring common labels while performing poorly on less frequent ones. Macro F1 and the confusion matrix provide a better understanding of performance across all categories.

## Definition of success
<!-- What performance would make this classifier genuinely useful? What would you accept as "good enough" for deployment in a real community tool? -->
I would consider the classifier successful if it achieves:
- Accuracy of at least 85%
- Macro F1-score of at least 0.80
- Precision and recall above 0.80 for every label
- Few systematic confusions between recommendation, review, and question posts

For deployment as a community moderation or organization tool, the classifier should reliably identify the primary intent of most posts while making only occasional mistakes on genuinely ambiguous cases. Consistent behavior on edge cases is more important than achieving perfect accuracy.


## AI Tool Plan
<!-- Add an AI Tool Plan section to your planning.md. This project's workflow is different from implementation projects — there's no code to generate, so your plan should cover the three places where AI tools actually help here:

    Label stress-testing: Give the AI your label definitions and edge case description, and ask it to generate 5–10 posts that sit at the boundary between two labels. If it produces posts you can't classify cleanly, your definitions need tightening — do that now, before you annotate 200 examples.
    Annotation assistance: Decide whether you'll use an LLM to pre-label a batch of examples before reviewing them yourself. If yes, note which tool you'll use and how you'll track which examples were pre-labeled (for disclosure in your AI usage section).
    Failure analysis: Plan to give your list of wrong predictions to an AI tool and ask it to identify patterns before you write up your evaluation. Note what you'll look for and how you'll verify the patterns yourself. -->
### Label stress-testing
I will use Claude to stress-test my label definitions before annotating the dataset. I will provide the model with my four label definitions (recommendation, review, question, and rant) along with my hard edge case rules, and ask it to generate 5–10 Reddit posts that intentionally sit between two labels (for example, a product review that ends by asking for recommendations).

For each generated post, I will assign a label myself. If I find posts that cannot be classified consistently using my current definitions, I will revise the label definitions or edge case rules before collecting and annotating the 200-post dataset.

### Annotation assistance
I will use Claude to generate an initial label suggestion for each Reddit post, but I will manually review every prediction before assigning the final label. My own judgment will always determine the ground-truth annotation.

To maintain transparency, I will keep a separate column in my annotation spreadsheet indicating whether the initial label was: `pre-labeled` or `manual`

This allows me to disclose exactly which examples were AI-assisted in the project's AI usage section.

### Failure Analysis
After evaluating the classifier, I will collect all incorrectly classified posts and provide them to ChatGPT along with both the predicted labels and the true labels.

I will ask the model to identify common error patterns, such as:
- confusion between recommendation and question posts,
- review posts that also contain recommendation requests,
- rant posts that include product reviews,
- ambiguous wording that caused inconsistent classifications.

I will not rely solely on the AI's conclusions. Instead, I will manually inspect the misclassified posts to verify that the suggested patterns are actually present before including them in my evaluation report.