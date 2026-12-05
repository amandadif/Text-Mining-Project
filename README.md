# Text Mining Steam Reviews

*Amanda DiFalco MATH-319*

## Introduction

When you review a game on Steam, you have to pick thumbs up or thumbs down. I wanted to figure out what the written reviews say about why people choose one or the other. I used two methods: logistic regression to predict whether a reviewer recommended the game, and topic modeling (LDA) to see what themes people write about.

## The Data

I used a public Steam dataset with 11,400 reviews from 30 games. Each review is labeled recommended or not recommended, and the data came already split into training, validation, and test files. I picked it because the text is the main part of the data, and the labels come from the reviewers themselves, so I didn't have to make my own.

Before doing anything else, I checked the class balance. About 86% of the reviews were positive, which I thought was interesting. For cleaning, I combined the training and validation files and set the test file aside until the very end. I removed empty and duplicate reviews, which dropped 1 row and left 9,689. Then I lowercased everything, took out punctuation, numbers, and stopwords, stripped out emojis and odd characters, and removed words that showed up in fewer than about 0.5% of reviews.

## Method 1: Logistic Regression

I turned each review into word counts and ran a logistic regression with 5-fold cross-validation.

My first result was an accuracy of 0.90, and I was pretty happy with it. Then I realized I should check what a model would score if it guessed "recommended" every single time. That got 0.86. So my model was only slightly better than ignoring the text entirely. The confusion matrix showed the problem: it only caught 122 out of 239 negative reviews. It had basically learned to say "positive" and be right most of the time.

To fix this, I stopped relying on accuracy and looked at precision, recall, and F1 for the negative reviews. The model had a precision of 0.77, a recall of 0.51, and an F1 score of 0.61 for the negative class. This means that when the model predicted a negative review, it was usually correct, but it still missed almost half of the actual negative reviews. I think this is important because finding the unhappy reviews was the whole point.

The words that pushed a review toward "not recommended" included unplayable, worst, trash, and waste, while the positive side had words like best, awesome, masterpiece, and chill. One thing that surprised me was seeing words like inventory and hackers near the top of the negative list. That makes me think the model is partly learning about specific game-related issues, not just why people dislike games. Since the model only counts words, it also has trouble understanding context, sarcasm, and mixed opinions.

## Method 2: Topic Modeling

For the second method, I ran LDA with 6 topics and looked at the top 10 words in each one.

The first run was kind of a mess. Several of the topics looked almost the same, and many contained common words like "game," "play," and "just." A few topics seemed difficult to interpret instead of clearly describing different themes. This made it harder to figure out what people were actually discussing in their reviews.

The topics included many repeated words, such as "game," "fun," "play," and "good." I had trouble assigning clear labels to each topic because they did not show completely different themes. I think I would need to remove more common words and try different numbers of topics to get more useful results.

## Final Test Results

On the test set, the original model got an accuracy of 0.91. For the negative class, it correctly identified 122 out of 239 negative reviews, giving it a recall of 0.51. Its precision was 0.77, and its F1 score was 0.61. That's close to what I saw in cross-validation, so the model performed consistently on the training and test data.

## What Didn't Work and What I'd Do Next

The model struggled to identify negative reviews, even though its overall accuracy was high. Topic modeling was also difficult because several topics contained similar general words instead of clearly separated themes. Also, with only 30 games, I'm not sure the topics would hold up on other kinds of games. If I kept working on this, I'd try bigrams or a model that pays attention to word order, and I'd compare topics across game genres.

## Conclusion

Whether someone recommends a game can be predicted fairly well from the words in their review, although the model was better at identifying positive reviews than negative ones. The biggest lesson for me was about evaluation. The data was so imbalanced, a high accuracy didn't mean the model was equally good at predicting both classes, and checking the baseline changed how I read everything after that.

## Dataset

[Steam Reviews Dataset – Mendeley Data](https://data.mendeley.com/datasets/fgh22zvdzm/1)
