---
annotation-target: cs231n_2017_lecture3.pdf
tags:
  - cs231n
---


>%%
>```annotation-json
>{"created":"2024-12-18T16:17:09.929Z","text":"W is a template that tells how much influence a certain pixel has on a particular class. The class score is the weighted sum of the pixel based on W.","updated":"2024-12-18T16:17:09.929Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":1494,"end":1495},{"type":"TextQuoteSelector","exact":"W","prefix":"ime: Linear Classifier7f(x,W) = ","suffix":"x + bFei-Fei Li & Justin Johnson"}]}]}
>```
>%%
>*%%PREFIX%%ime: Linear Classifier7f(x,W) =%%HIGHLIGHT%% ==W== %%POSTFIX%%x + bFei-Fei Li & Justin Johnson*
>%%LINK%%[[#^ib7mf4em48o|show annotation]]
>%%COMMENT%%
>W is a template that tells how much influence a certain pixel has on a particular class. The class score is the weighted sum of the pixel based on W.
>%%TAGS%%
>
^ib7mf4em48o


>%%
>```annotation-json
>{"created":"2024-12-19T14:46:21.684Z","text":"* The score for cat and frog are not so good\n* Ultimately we want the predicted label to have the highest score","updated":"2024-12-19T14:46:21.684Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}
>```
>%%
>*%%PREFIX%%%%HIGHLIGHT%% ==== %%POSTFIX%%*
>%%LINK%%[[#^s49ixt72i8n|show annotation]]
>%%COMMENT%%
>* The score for cat and frog are not so good
>* Ultimately we want the predicted label to have the highest score
>%%TAGS%%
>
^s49ixt72i8n


>%%
>```annotation-json
>{"created":"2024-12-19T14:47:54.914Z","updated":"2024-12-19T14:47:54.914Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":1679,"end":1685},{"type":"TextQuoteSelector","exact":"scores","prefix":"tifies our unhappiness with the ","suffix":" across the training data.2. Com"}]}]}
>```
>%%
>*%%PREFIX%%tifies our unhappiness with the%%HIGHLIGHT%% ==scores== %%POSTFIX%%across the training data.2. Com*
>%%LINK%%[[#^kmwnz1ymet|show annotation]]
>%%COMMENT%%
>
>%%TAGS%%
>
^kmwnz1ymet


>%%
>```annotation-json
>{"created":"2024-12-19T14:48:00.836Z","updated":"2024-12-19T14:48:00.836Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":1658,"end":1669},{"type":"TextQuoteSelector","exact":"unhappiness","prefix":"ss function that quantifies our ","suffix":" with the scores across the trai"}]}]}
>```
>%%
>*%%PREFIX%%ss function that quantifies our%%HIGHLIGHT%% ==unhappiness== %%POSTFIX%%with the scores across the trai*
>%%LINK%%[[#^fiyooku2ga|show annotation]]
>%%COMMENT%%
>
>%%TAGS%%
>
^fiyooku2ga


>%%
>```annotation-json
>{"created":"2024-12-19T14:57:37.657Z","text":"Find the best W - which gives the least bad score","updated":"2024-12-19T14:57:37.657Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":1805,"end":1817},{"type":"TextQuoteSelector","exact":"optimization","prefix":"at minimize the loss function. (","suffix":")TODO:Cat image by Nikita is lic"}]}]}
>```
>%%
>*%%PREFIX%%at minimize the loss function. (%%HIGHLIGHT%% ==optimization== %%POSTFIX%%)TODO:Cat image by Nikita is lic*
>%%LINK%%[[#^uw4w1hynuii|show annotation]]
>%%COMMENT%%
>Find the best W - which gives the least bad score
>%%TAGS%%
>
^uw4w1hynuii


>%%
>```annotation-json
>{"created":"2024-12-19T15:00:36.113Z","text":"Calculated given:\n* The prediction computed using the current weights on the example's input\n* The actual integer label","updated":"2024-12-19T15:00:36.113Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":2530,"end":2534},{"type":"TextQuoteSelector","exact":"loss","prefix":"ss over the dataset is a sum of ","suffix":" over examples:Fei-Fei Li & Just"}]}]}
>```
>%%
>*%%PREFIX%%ss over the dataset is a sum of%%HIGHLIGHT%% ==loss== %%POSTFIX%%over examples:Fei-Fei Li & Just*
>%%LINK%%[[#^k1gw3oh5r7|show annotation]]
>%%COMMENT%%
>Calculated given:
>* The prediction computed using the current weights on the example's input
>* The actual integer label
>%%TAGS%%
>
^k1gw3oh5r7


>%%
>```annotation-json
>{"created":"2024-12-19T15:04:24.674Z","text":"The vector, recall is the prediction for a given example\n* This prediction is a vector of the score in each class of the example\n* For s, \\(s_{j}\\) will be the score of the \\(j^{th}\\) class for this particular example","updated":"2024-12-19T15:04:24.674Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":2894,"end":2900},{"type":"TextQuoteSelector","exact":"vector","prefix":"ng the shorthand for the scores ","suffix":":the SVM loss has the form:Fei-F"}]}]}
>```
>%%
>*%%PREFIX%%ng the shorthand for the scores%%HIGHLIGHT%% ==vector== %%POSTFIX%%:the SVM loss has the form:Fei-F*
>%%LINK%%[[#^3scjtbetwsn|show annotation]]
>%%COMMENT%%
>The vector, recall is the prediction for a given example
>* This prediction is a vector of the score in each class of the example
>* For s, \(s_{j}\) will be the score of the \(j^{th}\) class for this particular example
>%%TAGS%%
>
^3scjtbetwsn


>%%
>```annotation-json
>{"created":"2024-12-19T15:10:31.360Z","text":"This score sums over all class labels, for each label j\n* It compares the score of the label to the score of the actual correct label\n* If the label score is larger by some margin (so it can actually not be larger), it's taken as the loss by that margin, which is summed over all class label","updated":"2024-12-19T15:10:31.360Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":2905,"end":2913},{"type":"TextQuoteSelector","exact":"SVM loss","prefix":"thand for the scores vector:the ","suffix":" has the form:Fei-Fei Li & Justi"}]}]}
>```
>%%
>*%%PREFIX%%thand for the scores vector:the%%HIGHLIGHT%% ==SVM loss== %%POSTFIX%%has the form:Fei-Fei Li & Justi*
>%%LINK%%[[#^wuvxie0bg|show annotation]]
>%%COMMENT%%
>This score sums over all class labels, for each label j
>* It compares the score of the label to the score of the actual correct label
>* If the label score is larger by some margin (so it can actually not be larger), it's taken as the loss by that margin, which is summed over all class label
>%%TAGS%%
>
^wuvxie0bg


>%%
>```annotation-json
>{"created":"2024-12-19T15:20:12.377Z","text":"For example, the loss of the first example (left most cat image) is given by\n* First noting that the actual correct label is y_i = cat (0)\n* For every label j other than y_i = cat, compares the score of that label in the current example with score for cat s(y_i) = 3.2\n* First compare car score with cat score, we see that it is actually larger cat score by a margin of more than 1, so we take their difference minus the margin 1\n* Same with frog score, but this time it's not large than the true label score so it contribute no loss","updated":"2024-12-19T15:20:12.377Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":4051,"end":4059},{"type":"TextQuoteSelector","exact":"SVM loss","prefix":"thand for the scores vector:the ","suffix":" has the form:= max(0, 5.1 - 3.2"}]}]}
>```
>%%
>*%%PREFIX%%thand for the scores vector:the%%HIGHLIGHT%% ==SVM loss== %%POSTFIX%%has the form:= max(0, 5.1 - 3.2*
>%%LINK%%[[#^1fq71vb4a79|show annotation]]
>%%COMMENT%%
>For example, the loss of the first example (left most cat image) is given by
>* First noting that the actual correct label is y_i = cat (0)
>* For every label j other than y_i = cat, compares the score of that label in the current example with score for cat s(y_i) = 3.2
>* First compare car score with cat score, we see that it is actually larger cat score by a margin of more than 1, so we take their difference minus the margin 1
>* Same with frog score, but this time it's not large than the true label score so it contribute no loss
>%%TAGS%%
>
^1fq71vb4a79


>%%
>```annotation-json
>{"created":"2024-12-19T15:40:32.025Z","text":"If the true label score is reasonably larger than other score, no loss is counted","updated":"2024-12-19T15:40:32.025Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":4532,"end":4540},{"type":"TextQuoteSelector","exact":"SVM loss","prefix":"thand for the scores vector:the ","suffix":" has the form:Losses:= max(0, 1."}]}]}
>```
>%%
>*%%PREFIX%%thand for the scores vector:the%%HIGHLIGHT%% ==SVM loss== %%POSTFIX%%has the form:Losses:= max(0, 1.*
>%%LINK%%[[#^1yypp722m4o|show annotation]]
>%%COMMENT%%
>If the true label score is reasonably larger than other score, no loss is counted
>%%TAGS%%
>
^1yypp722m4o


>%%
>```annotation-json
>{"created":"2024-12-19T15:41:38.688Z","text":"If true label score is really low, other score is much larger and it is a large loss","updated":"2024-12-19T15:41:38.688Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":5009,"end":5017},{"type":"TextQuoteSelector","exact":"SVM loss","prefix":"thand for the scores vector:the ","suffix":" has the form:Losses:= max(0, 2."}]}]}
>```
>%%
>*%%PREFIX%%thand for the scores vector:the%%HIGHLIGHT%% ==SVM loss== %%POSTFIX%%has the form:Losses:= max(0, 2.*
>%%LINK%%[[#^3ejb4fpea1s|show annotation]]
>%%COMMENT%%
>If true label score is really low, other score is much larger and it is a large loss
>%%TAGS%%
>
^3ejb4fpea1s


>%%
>```annotation-json
>{"created":"2024-12-19T15:42:31.908Z","text":"A: Does not change much","updated":"2024-12-19T15:42:31.908Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":5986,"end":5987},{"type":"TextQuoteSelector","exact":"Q","prefix":"ector:the SVM loss has the form:","suffix":": What happens to loss if car sc"}]}]}
>```
>%%
>*%%PREFIX%%ector:the SVM loss has the form:%%HIGHLIGHT%% ==Q== %%POSTFIX%%: What happens to loss if car sc*
>%%LINK%%[[#^hu0ukedsdws|show annotation]]
>%%COMMENT%%
>A: Does not change much
>%%TAGS%%
>
^hu0ukedsdws


>%%
>```annotation-json
>{"created":"2024-12-19T15:43:12.141Z","text":"A: Min is 0. No max since the difference has no limit","updated":"2024-12-19T15:43:12.141Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":6432,"end":6434},{"type":"TextQuoteSelector","exact":"Q2","prefix":"ector:the SVM loss has the form:","suffix":": what is the min/max possible l"}]}]}
>```
>%%
>*%%PREFIX%%ector:the SVM loss has the form:%%HIGHLIGHT%% ==Q2== %%POSTFIX%%: what is the min/max possible l*
>%%LINK%%[[#^664zjhnuqm9|show annotation]]
>%%COMMENT%%
>A: Min is 0. No max since the difference has no limit
>%%TAGS%%
>
^664zjhnuqm9


>%%
>```annotation-json
>{"created":"2024-12-19T15:43:57.130Z","text":"A: Number of classes - 1 (for each training examples)","updated":"2024-12-19T15:43:57.130Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":6865,"end":6867},{"type":"TextQuoteSelector","exact":"Q3","prefix":"ector:the SVM loss has the form:","suffix":": At initialization W is small s"}]}]}
>```
>%%
>*%%PREFIX%%ector:the SVM loss has the form:%%HIGHLIGHT%% ==Q3== %%POSTFIX%%: At initialization W is small s*
>%%LINK%%[[#^856bxn4zldr|show annotation]]
>%%COMMENT%%
>A: Number of classes - 1 (for each training examples)
>%%TAGS%%
>
^856bxn4zldr


>%%
>```annotation-json
>{"created":"2024-12-19T15:46:37.650Z","text":"A: Loss increases by 1","updated":"2024-12-19T15:46:37.650Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":7323,"end":7325},{"type":"TextQuoteSelector","exact":"Q4","prefix":"ector:the SVM loss has the form:","suffix":": What if the sum was over all c"}]}]}
>```
>%%
>*%%PREFIX%%ector:the SVM loss has the form:%%HIGHLIGHT%% ==Q4== %%POSTFIX%%: What if the sum was over all c*
>%%LINK%%[[#^ceu8n7oucli|show annotation]]
>%%COMMENT%%
>A: Loss increases by 1
>%%TAGS%%
>
^ceu8n7oucli


>%%
>```annotation-json
>{"created":"2024-12-19T15:46:52.342Z","text":"A: Loss would scale by a constant (doesn't matter)","updated":"2024-12-19T15:46:52.342Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":7779,"end":7781},{"type":"TextQuoteSelector","exact":"Q5","prefix":"ector:the SVM loss has the form:","suffix":": What if we used mean instead o"}]}]}
>```
>%%
>*%%PREFIX%%ector:the SVM loss has the form:%%HIGHLIGHT%% ==Q5== %%POSTFIX%%: What if we used mean instead o*
>%%LINK%%[[#^8mq8wx237ad|show annotation]]
>%%COMMENT%%
>A: Loss would scale by a constant (doesn't matter)
>%%TAGS%%
>
^8mq8wx237ad


>%%
>```annotation-json
>{"created":"2024-12-19T15:47:26.919Z","text":"A: Square loss, treated bad loss more seriously/have more impact on the loss.","updated":"2024-12-19T15:47:26.919Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":8214,"end":8216},{"type":"TextQuoteSelector","exact":"Q6","prefix":"ector:the SVM loss has the form:","suffix":": What if we usedLosses: 12.92.9"}]}]}
>```
>%%
>*%%PREFIX%%ector:the SVM loss has the form:%%HIGHLIGHT%% ==Q6== %%POSTFIX%%: What if we usedLosses: 12.92.9*
>%%LINK%%[[#^t2dit7zstz|show annotation]]
>%%COMMENT%%
>A: Square loss, treated bad loss more seriously/have more impact on the loss.
>%%TAGS%%
>
^t2dit7zstz


>%%
>```annotation-json
>{"created":"2024-12-19T15:51:54.173Z","text":"A penalty to make the model simpler","updated":"2024-12-19T15:51:54.173Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":9906,"end":9920},{"type":"TextQuoteSelector","exact":"Regularization","prefix":"tions should match training data","suffix":": Model should be “simple”, so i"}]}]}
>```
>%%
>*%%PREFIX%%tions should match training data%%HIGHLIGHT%% ==Regularization== %%POSTFIX%%: Model should be “simple”, so i*
>%%LINK%%[[#^vou6pl917d|show annotation]]
>%%COMMENT%%
>A penalty to make the model simpler
>%%TAGS%%
>
^vou6pl917d


>%%
>```annotation-json
>{"created":"2024-12-19T15:54:56.807Z","text":"Sum of squared of all weights (Euclidean norm)","updated":"2024-12-19T15:54:56.807Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":10213,"end":10230},{"type":"TextQuoteSelector","exact":"L2 regularization","prefix":"h(hyperparameter)In common use: ","suffix":"L1 regularizationElastic net (L1"}]}]}
>```
>%%
>*%%PREFIX%%h(hyperparameter)In common use:%%HIGHLIGHT%% ==L2 regularization== %%POSTFIX%%L1 regularizationElastic net (L1*
>%%LINK%%[[#^7tq91rhpyql|show annotation]]
>%%COMMENT%%
>Sum of squared of all weights (Euclidean norm)
>%%TAGS%%
>
^7tq91rhpyql


>%%
>```annotation-json
>{"created":"2024-12-19T16:29:45.270Z","text":"L2 encourages the models to have the values spread out across the weights, while L1 encourages the opposite\n* Problem dependent","updated":"2024-12-19T16:29:45.270Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":10553,"end":10555},{"type":"TextQuoteSelector","exact":"L2","prefix":"eung Lecture 3 -  April 11, 2017","suffix":" Regularization (Weight Decay)36"}]}]}
>```
>%%
>*%%PREFIX%%eung Lecture 3 -  April 11, 2017%%HIGHLIGHT%% ==L2== %%POSTFIX%%Regularization (Weight Decay)36*
>%%LINK%%[[#^9wgn814xyap|show annotation]]
>%%COMMENT%%
>L2 encourages the models to have the values spread out across the weights, while L1 encourages the opposite
>* Problem dependent
>%%TAGS%%
>
^9wgn814xyap


>%%
>```annotation-json
>{"created":"2024-12-19T16:31:58.198Z","text":"Scores are interpreted as probability distribution\n* Distribution is given by the exponent of the score over the sum of exponent of all score, which sums to 1 with all scores\n* Loss is constructed to maximize the probability of the correct class, or more precisely the log probability, because it's easier to optimize in practice\n* To maximize the log probability, the loss measuring badness need to account for and minimize the negative loss\n* Therefore, when the probability distribution has been constructed from the scores, the loss is taken as the negative log of the probability of the **corrected class**","updated":"2024-12-19T16:31:58.198Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":11917,"end":11918},{"type":"TextQuoteSelector","exact":"=","prefix":"mial Logistic Regression)scores ","suffix":" unnormalized log probabilities "}]}]}
>```
>%%
>*%%PREFIX%%mial Logistic Regression)scores%%HIGHLIGHT%% ===== %%POSTFIX%%unnormalized log probabilities*
>%%LINK%%[[#^ndz4z2eaf2j|show annotation]]
>%%COMMENT%%
>Scores are interpreted as probability distribution
>* Distribution is given by the exponent of the score over the sum of exponent of all score, which sums to 1 with all scores
>* Loss is constructed to maximize the probability of the correct class, or more precisely the log probability, because it's easier to optimize in practice
>* To maximize the log probability, the loss measuring badness need to account for and minimize the negative loss
>* Therefore, when the probability distribution has been constructed from the scores, the loss is taken as the negative log of the probability of the **corrected class**
>%%TAGS%%
>
^ndz4z2eaf2j


>%%
>```annotation-json
>{"created":"2024-12-19T16:36:41.444Z","text":"* The minimum is theoretically 0, when the probability of the correct class is 1, which require the sum of exponent of all other classes to be 0. This means other class has to be negative infinity, which is impossible with finite precision\n* The maximum is unbounded, when the probability of the correct class is 0, which means that the loss is infinity. To achieve this, the exponent of correct score need to be negative infinity\n* By using the exponent, the maximum/minimum will never be reached under finite precision","updated":"2024-12-19T16:36:41.444Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":13323,"end":13364},{"type":"TextQuoteSelector","exact":"Q: What is the min/max possible loss L_i?","prefix":"tiesL_i = -log(0.13)      = 0.89","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}]}
>```
>%%
>*%%PREFIX%%tiesL_i = -log(0.13)      = 0.89%%HIGHLIGHT%% ==Q: What is the min/max possible loss L_i?== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^6ghhehri8s7|show annotation]]
>%%COMMENT%%
>* The minimum is theoretically 0, when the probability of the correct class is 1, which require the sum of exponent of all other classes to be 0. This means other class has to be negative infinity, which is impossible with finite precision
>* The maximum is unbounded, when the probability of the correct class is 0, which means that the loss is infinity. To achieve this, the exponent of correct score need to be negative infinity
>* By using the exponent, the maximum/minimum will never be reached under finite precision
>%%TAGS%%
>
^6ghhehri8s7


>%%
>```annotation-json
>{"created":"2024-12-19T16:42:50.691Z","text":"The loss is log(C) with C being the number of classes. This is because the probability distribution would be uniform and the correct class will have 1/C probability, which gives loss = -log(1/C) = log C","updated":"2024-12-19T16:42:50.691Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":13643,"end":13714},{"type":"TextQuoteSelector","exact":"Q2: Usually at initialization W is small so all s ≈ 0.What is the loss?","prefix":"tiesL_i = -log(0.13)      = 0.89","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}]}
>```
>%%
>*%%PREFIX%%tiesL_i = -log(0.13)      = 0.89%%HIGHLIGHT%% ==Q2: Usually at initialization W is small so all s ≈ 0.What is the loss?== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^b0i2jckyfos|show annotation]]
>%%COMMENT%%
>The loss is log(C) with C being the number of classes. This is because the probability distribution would be uniform and the correct class will have 1/C probability, which gives loss = -log(1/C) = log C
>%%TAGS%%
>
^b0i2jckyfos


>%%
>```annotation-json
>{"created":"2024-12-19T16:46:27.375Z","text":"* Increasing the score for correct class will always have an effect on the loss, because the loss will always try to (but will never be able to) reach a probability of 1/loss of 0 for the correct class, enforced by the exponentiation\n* This is contrast to SVM where the score only need to pass a certain margin for the loss to then stay the same (as 0)","updated":"2024-12-19T16:46:27.375Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":14015,"end":14134},{"type":"TextQuoteSelector","exact":"Q: Suppose I take a datapoint and I jiggle a bit (changing its score slightly). What happens to the loss in both cases?","prefix":"3][10, 9, 9][10, -100, -100]and ","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}]}
>```
>%%
>*%%PREFIX%%3][10, 9, 9][10, -100, -100]and%%HIGHLIGHT%% ==Q: Suppose I take a datapoint and I jiggle a bit (changing its score slightly). What happens to the loss in both cases?== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^pclr7pdjutp|show annotation]]
>%%COMMENT%%
>* Increasing the score for correct class will always have an effect on the loss, because the loss will always try to (but will never be able to) reach a probability of 1/loss of 0 for the correct class, enforced by the exponentiation
>* This is contrast to SVM where the score only need to pass a certain margin for the loss to then stay the same (as 0)
>%%TAGS%%
>
^pclr7pdjutp


>%%
>```annotation-json
>{"created":"2024-12-20T11:35:26.614Z","text":"Find the bottom of the valley. Not so easy to find the definite minimum for loss\n* When using complex models/neural network\n* Not much hope in an analytic solution\n* Iterative method: start with some initial solution and gradually improve it over time","updated":"2024-12-20T11:35:26.614Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}
>```
>%%
>*%%PREFIX%%%%HIGHLIGHT%% ==== %%POSTFIX%%*
>%%LINK%%[[#^pge0tynuac|show annotation]]
>%%COMMENT%%
>Find the bottom of the valley. Not so easy to find the definite minimum for loss
>* When using complex models/neural network
>* Not much hope in an analytic solution
>* Iterative method: start with some initial solution and gradually improve it over time
>%%TAGS%%
>
^pge0tynuac


>%%
>```annotation-json
>{"created":"2024-12-20T11:40:35.351Z","text":"Local slope: which direction decreases the loss function","updated":"2024-12-20T11:40:35.351Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":15220,"end":15225},{"type":"TextQuoteSelector","exact":"slope","prefix":", 201759Strategy #2: Follow the ","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}]}
>```
>%%
>*%%PREFIX%%, 201759Strategy #2: Follow the%%HIGHLIGHT%% ==slope== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^t5sac4ulr4|show annotation]]
>%%COMMENT%%
>Local slope: which direction decreases the loss function
>%%TAGS%%
>
^t5sac4ulr4


>%%
>```annotation-json
>{"created":"2024-12-20T11:42:41.302Z","text":"If the gradient is $$\\begin{bmatrix}d1 \\\\ d2 \\\\ d3\\end{bmatrix}$$and the direction is \n$$\\begin{bmatrix}1 \\\\ 0 \\\\ 0\\end{bmatrix}$$ the slope in that direction is $$\\begin{bmatrix}d1 \\\\ d2 \\\\ d3\\end{bmatrix} \\cdot \\begin{bmatrix}1 \\\\ 0 \\\\ 0\\end{bmatrix}=d1$$","updated":"2024-12-20T11:42:41.302Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":15501,"end":15512},{"type":"TextQuoteSelector","exact":"dot product","prefix":"e slope in any direction is the ","suffix":" of the direction with the gradi"}]}]}
>```
>%%
>*%%PREFIX%%e slope in any direction is the%%HIGHLIGHT%% ==dot product== %%POSTFIX%%of the direction with the gradi*
>%%LINK%%[[#^qe9reo3tcjf|show annotation]]
>%%COMMENT%%
>If the gradient is $$\begin{bmatrix}d1 \\ d2 \\ d3\end{bmatrix}$$and the direction is 
>$$\begin{bmatrix}1 \\ 0 \\ 0\end{bmatrix}$$ the slope in that direction is $$\begin{bmatrix}d1 \\ d2 \\ d3\end{bmatrix} \cdot \begin{bmatrix}1 \\ 0 \\ 0\end{bmatrix}=d1$$
>%%TAGS%%
>
^qe9reo3tcjf


>%%
>```annotation-json
>{"created":"2024-12-20T11:48:20.160Z","text":"The slope of the loss points to where the loss would likely decrease. The question is how to compute the gradient of the loss function on a computer","updated":"2024-12-20T11:48:20.160Z","document":{"title":""},"references":["qe9reo3tcjf"],"target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}
>```
>%%
>*%%PREFIX%%%%HIGHLIGHT%% ==== %%POSTFIX%%*
>%%LINK%%[[#^ian4d8x5o1|show annotation]]
>%%COMMENT%%
>The slope of the loss points to where the loss would likely decrease. The question is how to compute the gradient of the loss function on a computer
>%%TAGS%%
>
^ian4d8x5o1


>%%
>```annotation-json
>{"created":"2024-12-20T11:50:57.027Z","text":"Approximate the gradient for each dimension (variable) by trying to increase that dimension by a very small amount and see how much the loss increases comparatively","updated":"2024-12-20T11:50:57.027Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":16450,"end":16454},{"type":"TextQuoteSelector","exact":"-2.5","prefix":"-  April 11, 201764gradient dW:[","suffix":",?,?,?,?,?,?,?,?,...]current W:["}]}]}
>```
>%%
>*%%PREFIX%%-  April 11, 201764gradient dW:[%%HIGHLIGHT%% ==-2.5== %%POSTFIX%%,?,?,?,?,?,?,?,?,...]current W:[*
>%%LINK%%[[#^pem0mtusm1|show annotation]]
>%%COMMENT%%
>Approximate the gradient for each dimension (variable) by trying to increase that dimension by a very small amount and see how much the loss increases comparatively
>%%TAGS%%
>
^pem0mtusm1


>%%
>```annotation-json
>{"created":"2024-12-20T12:00:00.025Z","text":"Because we want to change the weight to minimize the loss function, the gradient is with respect to the weight (scores are just result from the weights) while the training examples are just constants (literally).","updated":"2024-12-20T12:00:00.025Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":17956,"end":17969},{"type":"TextQuoteSelector","exact":"function of W","prefix":"is is silly. The loss is just a ","suffix":":wantThis image is in the public"}]}]}
>```
>%%
>*%%PREFIX%%is is silly. The loss is just a%%HIGHLIGHT%% ==function of W== %%POSTFIX%%:wantThis image is in the public*
>%%LINK%%[[#^uzfa6kvk2q|show annotation]]
>%%COMMENT%%
>Because we want to change the weight to minimize the loss function, the gradient is with respect to the weight (scores are just result from the weights) while the training examples are just constants (literally).
>%%TAGS%%
>
^uzfa6kvk2q


>%%
>```annotation-json
>{"created":"2024-12-20T13:18:46.765Z","text":"Iteratively:\n* Compute gradient\n* Update the weights to the negative direction of gradient","updated":"2024-12-20T13:18:46.765Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":18748,"end":18764},{"type":"TextQuoteSelector","exact":"Gradient Descent","prefix":"ng Lecture 3 -  April 11, 201773","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}]}
>```
>%%
>*%%PREFIX%%ng Lecture 3 -  April 11, 201773%%HIGHLIGHT%% ==Gradient Descent== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^42f88zx0crf|show annotation]]
>%%COMMENT%%
>Iteratively:
>* Compute gradient
>* Update the weights to the negative direction of gradient
>%%TAGS%%
>
^42f88zx0crf


>%%
>```annotation-json
>{"created":"2024-12-20T13:35:38.642Z","text":"Explanation:\n* What gradient represent is: \"When variable **increases** by x, the function **increases** by $$gradient\\times x$$\n* This means to minimize the loss function, we need to **decrease** the weights. \n* The reasons why the amount of decrease is proportional to the gradient at the point is because we want it to be direction-independent ???","updated":"2024-12-20T13:35:38.642Z","document":{"title":""},"references":["42f88zx0crf"],"target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}
>```
>%%
>*%%PREFIX%%%%HIGHLIGHT%% ==== %%POSTFIX%%*
>%%LINK%%[[#^fntgzxitofl|show annotation]]
>%%COMMENT%%
>Explanation:
>* What gradient represent is: "When variable **increases** by x, the function **increases** by $$gradient\times x$$
>* This means to minimize the loss function, we need to **decrease** the weights. 
>* The reasons why the amount of decrease is proportional to the gradient at the point is because we want it to be direction-independent ???
>%%TAGS%%
>
^fntgzxitofl


>%%
>```annotation-json
>{"created":"2024-12-20T14:11:27.947Z","text":"Compute gradient of minibatch as an approximate to the gradient of entire training set. Then update using that approximated gradient","updated":"2024-12-20T14:11:27.947Z","document":{"title":"cs231n_2017_lecture3.pdf","link":[{"href":"urn:x-pdf:c64045d7b1a5c02d4377bb6744ef7dd4"},{"href":"vault:/Machine Learning/cs231n_2017_lecture3.pdf"}],"documentFingerprint":"c64045d7b1a5c02d4377bb6744ef7dd4"},"uri":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture3.pdf","selector":[{"type":"TextPositionSelector","start":19116,"end":19125},{"type":"TextQuoteSelector","exact":"minibatch","prefix":"s large!Approximate sum using a ","suffix":" of examples32 / 64 / 128 common"}]}]}
>```
>%%
>*%%PREFIX%%s large!Approximate sum using a%%HIGHLIGHT%% ==minibatch== %%POSTFIX%%of examples32 / 64 / 128 common*
>%%LINK%%[[#^js1ir4vjus|show annotation]]
>%%COMMENT%%
>Compute gradient of minibatch as an approximate to the gradient of entire training set. Then update using that approximated gradient
>%%TAGS%%
>
^js1ir4vjus
