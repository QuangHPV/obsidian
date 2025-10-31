---
cssclasses:
  - left-align
tags:
  - sgd
  - adam
  - optim
  - regularization
  - hyperparameters
---

# Course 2
## Week 1: Regularization
Train/dev/test
- Split for big data
- Mismatched distribution
- Not having a test set
Bias/variance
- High bias vs high variance
- Train set error and dev set error
- Optimal/Bayes error
→ Solution

Regularization
- L2 and L1 regularization
- Neural network, Frobenius norm of a matrix (per layer)
- In gradient descent: differentiate regularization term → weight decay
- Prevent overfitting
- Why loss per layer?
Drop out regularization
- Per training iterations, make it seems like it’s training on a smaller network so that it can’t have some features node to entirely training on, and effectively spread out the weights
- Inverted dropout: randomize probability and apply threshold, scale back up to prevent diminishing factor
Data augmentation
Early stopping

Optimization tricks
- Normalizing inputs: rounder more even distribution across different features
- Exploding and vanishing gradient: both forward (activation) and backward (gradient) pass, deep network suffer from
- Weight initialization: for each layer, set the variance of initialized weight to be inversely proportional to the number of input features → more features mean smaller weights, which prevents exploding/vanishing gradients
- Gradient checking: approximate gradient and compare against actual gradient computed using Euclidean distance

## Week 2: Optimization
Mini-batched gradient descent
- Divide training examples into mini batches. Compute loss and make update after computing gradient on that mini batches then move on to next mini batches
- Faster but have noise
- Batch: number of batch = 1, slow
- Stochastic: batch size = 1, lose vectorized 

Exponentially weighted average
$$V_{t}=\beta V_{t-1}+(1-\beta)\theta_{t}$$
→ Approximately averaging over $\displaystyle \frac{1}{1-\beta}$ item backwards
- Large $\beta$ the larger time window, the smoother the curve but the slower to adapt
- Bias correction: warm up early weights to reduce bias by dividing by $1-\beta^t$

Momentum
On iteration t
	Compute $dW$ and $db$
	$v_{dW}=\beta v_{dW}+(1-\beta)dW$
	$v_{db}=\beta v_{db}+(1-\beta)db$
	$W=W-\alpha v_{dW}$, $b=b-\alpha v_{db}$
- Update step is the exponentially weighted average of the past gradient
- If recent gradient oscillate, will be smooth out by average and if recent gradient is consistent rate will speed up
- Doesn’t need bias correction, choose $\beta=0.9$


RMSProp
On iteration t
	Compute $dW$ and $db$
	$s_{dW}=\beta_{2} s_{dW}+(1-\beta_{2})dW^2$
	$s_{db}=\beta_{2} s_{db}+(1-\beta_{2})db^2$
	$W=W-\frac{\alpha dW}{\sqrt{ s_{dW}+\epsilon }}$, $b=b-\frac{\alpha db}{\sqrt{ s_{db}+\epsilon }}$
- Compute exponentially weighted average of square of gradient instead
- Update by gradient over the square root of the average
- Weights with large osciallation have large weighted average which have smaller step and vice versa

Adam
- Compute both momentum and root mean squared exp average with bias correction
- Update step is momentum divided by square root of squared average
Initialize $V_{dW}=V_{db}=S_{dW}=S_{db}=0$
**On iteration t**
	Compute $dW,db$
	$V_{dW}=\beta_{1}V_{dW}+(1-\beta_{1})dW,V_{db}=\beta_{1}V_{db}+(1-\beta_{1})db$
	$S_{dW}=\beta_{2}S_{dW}+(1-\beta_{2})dW^2,S_{db}=\beta_{2}S_{db}+(1-\beta_{2})db^2$
	Bias correction $V_{dW}=\frac{V_{dW}}{1-\beta_{1}^{t}},V_{db}=\frac{V_{db}}{1-\beta_{1}^{t}},S_{dW}=\frac{S_{dW}}{1-\beta_{2}^{t}},S_{db}=\frac{S_{db}}{1-\beta_{2}^t}$
	Descent step $W=W-\alpha\frac{ V_{dW}}{\sqrt{ S_{dW}+\varepsilon }},b=b-\alpha\frac{ V_{db}}{\sqrt{ S_{db}+\varepsilon }}$


- Choice of hyperparameter: $\beta_{1}=0.9,\beta_{2}=0.999,\varepsilon=10^{-8}$. Tune $\alpha$

Learning rate decay (learning rate scheduler)
$$\alpha=\frac{1}{1+\text{decay rate}\times \text{epoch no.}}\alpha_{0}$$
or $\alpha=0.95^{\text{\#epoch}}\alpha_{0}$ or $\alpha =\frac{k}{\sqrt{ \# epoch }}\alpha_{0}$ or $\alpha=\frac{k}{\sqrt{ t }}\alpha_{0}$ or discrete stair case

Local optima and saddle points
- The chances of local optima: points where derivatives is 0 for all parameters of a function might not necessarily be a local optima
- For each parameter, stationary points might indicate a convex or a concave region, and for a point to be a local optima, the point must be convex for all dimension which is unlikely
- Instead saddle point much more common where a point might be convex for some dimension and concave for others
- Saddle points might create plateaus, where the “convex” dimension has flat concave optima, which make it slow to eventually reach a point where you can continue on the concave dimension

## Week 3: Hyperparameter tuning
Tuning process
- Many hyperparameters to tune, some are more important than others
- Don’t use grid, use random values instead (random samples over dimension)
- Coarse to fine scheme: find regions with high performance and resample more in that region
Choosing a Scale
- Linear scale: randomly choose values over a scale with uniform distribution
- Exponential scale: linearly scale the exponent then apply power
- Exponentially weighted average scaling: scale the negative of the exponent of lookback window, then apply power, then finding $\beta$ by taking 1 minus that power → sample more densely when $\beta$ is closer to 1, since small changes affect outcome greatly there
In practice
- Intuitions can get stale → reevaluate everytime
- Pandas (not library) vs caviar: panda means try to focus on 1 model, with gradual improvement overtime. Caviar is to try a lot of options in parallel and pick the best

Batch normalization
- Normalizing intermediate values in hidden layers - the output of those layers
- Normalizing across all training examples (vectorized, element-wise), but additionally have parameters (learnable during training) to adjust the distribution of the layer’s output
- Batch normalization layer, gradient descent (or other algorithms) also update the mean/variance parameter
- Compute logits for each example in a batch, then normalize using BN those logits only 
- Omit bias because it’s cancelled out by the mean of normalization
- Mean and variance are vectors of equal size to the output vectors, normalization is computed element wise in the vector
Why does batch normalization work
- Covariate shift: changes in distribution of input may mean that model need to be retrained to work well
- Covariate shift in neural networks: even if the input distribution doesn’t change, the weights are constantly changing with each learning step, which makes the input to each layer change as well. So to the layer itself, its “input” has covariate shift, which affect its ability to learn
- Batch normalization on covariate shift: batch normalization limits/controls how the distribution of inputs to each layer should be and makes it easier for them to learn faster
- Minibatch has its own mean/variance → add noise to logits → regularization effect
Batch norm at test time
- No minibatch to calculate mean/variance, cannot use it to normalize → but still need it to output correct value
- Estimate mean/variance across all mini-batch during training time, for each layer, using an exponentially weighted average (moving average) on the mean/variance calculated on each minibatch
- During test time, just use that average

Softmax
- Vectorized $$a^{[L]}=g\left(z^{[L]}\right)=\displaystyle\frac{e^{z^{[L]}}}{\sum_{i=1}^{L}e^{z^{[L]}}}$$
- Loss $$L(\hat{y},y)=-\sum_{j=1}^4y_{j}\log \hat{y}_{j},J=\frac{1}{m}\sum_{i=1}^mL(\hat{y}^{(i)},y^{(i)})$$
- Backpropagation $$dz^{[L]}=\hat{y}-y$$

Tensorflow
- Gradient tape and optimizer → doesn’t need if define cost function
- Define training examples, choose optimizer, define cost → training
# Course 3
## Week 1: Metrics, train/dev/test & Human-level performance
Goal: improve ML system
Challenge: too many things to choose from, investing in one might not get you much return

Orthogonalization
- Different tuning methods (knob) should tune only 1 dimension as much as possible, i.e. tuning dimension is orthogonal
- Process: Train set (bigger network/optimization algorithm) → dev set (regularization, bigger training set) → test set(bigger dev set) → real world (dev set/cost function)

Metric
- Single number evaluation metrics (F1, average) - easier to make judgement and iterate
- Satisficing (only need to pass a threshold) and optimizing (want to be as high/low as possible) evaluation metrics
→ Choose one as optimizing and other as satisficing
- Improve metric if it does not reflect what you see as good performance
- Orthogonalization: after that separately plan how to do well on that new metric

Train/dev/test 
- Random shuffle, dev/test same distribution
- Size: dataset large, smaller dev/test percentage (1%) is adequate
- Test: overall performance, might not always be necessary
- If doing well on dev/test but doesn’t correspond to real life, change dev/test set

Human-level Performance: proxy for bayes error
- Below human-level performance, improvement is fast. Above it may be slow because human-level performance is close to Bayes optimal error
- If below human-level performance, improve by get more data from human, performing error analysis, and bias/variance analysis
- Between human-level performance: avoidable bias, between training error and dev error: variance
- When close to bayes error/human level performance, hard to get progress because it’s hard to establish if it’s reasonable to go further (if the human level was set lower there can still be avoidable bias)
- Surpass human level: often but not restricted to structured data because humans are more capable at perception tasks

Summary
- Human level to training error: avoidable bias → improve by bigger model, better/longer optimization, NN architecture/hyperparameter tuning
- Training error to dev error: variance → more data, regularization, NN architecture/hyperparameter tuning

## Week 2 - Error analysis, mismatching training set, multi-task learning & end-to-end deep learning
Error Analysis
- If improvement is only one a small percentage of mislabeled data, then it might not be that worthwhile
- Count for each ideas how many examples it would make an improvemnt (proportion of subset that have effect)
- Incorrectly labeled example: DL algorithms are robust to random errors but not systematic (consistent) error → might or might not be worthwhile to fix those label
- Error analysis: if percentage of error due to mislabeled data is not as high compared to other cause of error, not worthwhile, if worthwhile, repeat for test set too

Mismatched training and dev/test set
- Sometimes target data are from limited source and we can gather more data from other source but with different distribution
- Option 1: combine together and random shuffle to get train/dev/test split → actually not good since dev/test won’t be reflecting the distribution of target data so metric/goal points to incorrect distribution
- Option 2: only use target data in dev/test set, and choose to either include some of target data in train set or not → will end up with different distribution in train vs dev/test set either way
- Bias and variance: when training set and dev set have different distribution, the distance between performance might not reflect variance, since 2 factors are at play: either the variance/not generalizing well for unseen data or the fact that the two set are just different (e.g. dev set is more difficult)
- Introduce training-dev set, formed by randomly taking a small proportion of training set, and the difference between performance in these 2 reflect the variance (since their distribution is the same). Difference between training-dev set and dev set is the “data mismatch error” → 2 contribute to different between training error and dev error
- There are case where dev/test error is better than training/training-dev set error → because data on dev/set might be easier.
- Addressing: error analysis to know difference between training and dev set → try to get training set to be close to dev set. One way is artificial data synthesis, but it’s susceptible to overfitting since artificial data often capture only a subset of all real world data

Transfer learning
- When you have an already trained neural network on a certain task and you want to train another neural network on a different task and dataset, you can apply transfer learning: reuse the trained neural network for this different task by changing the last few layers to fit the output of the new task with different layers that has randomly initialized weight
- Then train the new modified neural network on the new dataset/task, and you can choose to either update parameters on the last modified layers (if dataset to finetune is smalled) or finetune on the entire network (if dataset is not so smalled)
- The original task is called upstream task and new task is called downstream task. The training of the original task is called pre-training and the training of the downstream task is called finetuning
- The layers’ replacement can be of any form (number of layers, unit each layer, type of layer)
- Intuition: the earlier layer learned low level features that can be generally useful to a wide range of task → reuse to save time
- When to transfer learning: 2 task have same input, you have a lot more data for pretraining than finetuning and low level features from A can be helpful for learning B

Multitask learning
- Multiple separate learning task can be learned together in parallel using a single network if the objectives are similar.
- Last layer use multiple unit, one for each task. Loss function sums over loss of all examples for all tasks, only if the examples have been labelled for that tasks
- Different from softmax: multiclass classification, only one can output the answer, here each one output a separate answer
- When to use multitask learning: set of tasks that could benefit from having shared low-level features; amount of data have for each task is quite similar; can use a big enough neural network

End-to-end
- Straight from input to output (no intermediate step)
- Might not always have a lot of data for that

# Course 4
## Week 1: Computer Vision
Edge detection
- Detect vertical, horizontal, diagonal edges
- Convolution operation
- Negative edges, horizontal filter
- Learnable filter
Convolution
- Padding and strides: $\displaystyle\left\lfloor  \frac{n+2p-f}{s}+1  \right\rfloor\times\left\lfloor  \frac{n+2p-f}{s}+1  \right\rfloor$
- Convolution vs cross-correlation
- Volumes: channels, 3D filter, multiple filters
Convultional layer![[Screenshot 2025-03-05 at 12.39.22.png]][[Screenshot 2025-03-05 at 12.49.45.png]]
In general, for a convolutional layer $l$. Let
$$\begin{align}
&f^{[l]}=\text{size of filter} \\
&p^{[l]}=\text{padding} \\
&s^{[l]}=\text{stride}
\end{align}$$
- If the input (i.e. activation of the previous layer) has dimension $n_{H}^{[l-1]}\times n_{W}^{[l-1]}\times n_{C}^{[l-1]}$ then the filter size is $f^{[l]}\times f^{[l]}\times n_{C}^{[l-1]}$
- Since the dimension of the current layer is $n_{H}^{[l]}\times n_{W}^{[l]}\times n_{C}^{[l]}$, there will be $n_{C}^{[l]}$ filters and the output dimension (activation value) will be 
$$\begin{align}
&n_{H}^{[l]}=\left\lfloor  \frac{n_{H}^{[l-1]}+2p^{[l]}-f^{[l]}}{s^{[l]}} \right\rfloor+1 \\
&n_{W}^{[l]}=\left\lfloor\frac{n_{W}^{[l-1]}+2p^{[l]}-f^{[l]}}{s^{[l]}}\right\rfloor+1
\end{align}$$
- Apart from weights, of which there are $f^{[l]}\times f^{[l]}\times n_{C}^{[l-1]}\times n_{C}^{[l]}$, there are also $n_{C}^{[l]}$ bias term, one for each filter of this current layer. Additionally, when computing activation using batch gradient descent, the activation of every examples $A^{[l]}$ has a dimension of $m\times n_{H}^{[l]}\times n_{W}^{[l]}\times n_{C}^{[l]}$
- The channel dimension can be the first dimension in some places (such as PyTorch)
- The larger filter and longer the stride, the faster the activation result shrink. 
- Convolution with no padding is called valid convolution while **same convolution** matches the input size
- Same convolution have no stride because scaling down wouldn’t make sense when we want to preserve the dimension. The padding and filter size is enough to cover this
Pooling layer
- A pooling layer is often used to reduce the dimension of the activation values while still preserving distinctive features of 
- Similar to a convolution layer, it has a filter size, a stride (but not a padding). Different from a convolutional layer, it has no learnable parameter
- Most common type of pooling layer is max pooling, where the filter stride through the image/activation value and take the max each time, resulting in an output of dimension
$$\left(\left\lfloor  \frac{n_{H}-f}{s}  \right\rfloor+1\right)\times\left( \left\lfloor  \frac{n_{W}-f}{s}  \right\rfloor + 1 \right)\times n_{C} $$
- There can also be average pooling layer but it’s not used as frequently
Convolutional Neural Network
- Often have a conv layer following by a pooling layer, and repeat, then at the end a few fully connected layer taking in the flattened output from previous layers
- After a few convolutional layers, we can flatten/unroll the 3D output into a vector and input into logistic/softmax classifier, for example
- Generally speaking we want the height and width to shrink but the channel to increase #hmm 
Why Convolution?
- If we keep the same dimension for input layer and another hidden layer (with volumes) a fully connected layer will have too much parameters. By having fewer parmaters, a CNN can work with less train examples and is also less prone to overfitting, it remains effective through 2 mechanism
- Parameter sharing: a feature detector (i.e. a filter) that’s useful in one part of the image is likely useful in other parts of the image
- Sparsity of connections: in each layer, each output value depends only on a small number of inputs
## Week 2: SOTA
LeNet

AlexNet![[Screenshot 2025-03-11 at 22.37.51.png]]
- Much bigger 60M parameters
- ReLU activation
VGG
![[Screenshot 2025-03-11 at 22.52.38.png]]
- Convolution is always same and increases channels, height width reduced by pooling only

ResNet
- Residual block: combine previous and activation (skip **almost** 2 block) ![[Screenshot 2025-03-11 at 23.01.36.png]]
- ResNet often have matching dimension by using same convolution within a single block, but if they were to be different, we can transform the input to the correct dimension with a matrix
- Input x to a residual block is added to the output of the block (not counting activation function). The block initially learn a $\mathcal{F}(x)$ mapping now learns a $\mathcal{H}(x)=\mathcal{F}(x)+x$ function. 
- Residual network: deep network much easier to train (avoid vanishing/exploding gradient)![[Screenshot 2025-03-11 at 23.01.05.png]]

Why ResNet works: 
- When the network is deeper the performance degrade on the training set, the training error increases. It’s hypothesise that a deeper network, particularly an added block of layers of non-linearity may have difficulty learning the identity mapping $f(x)=x$
- Consider the residual term $a^{[l+2]}=g(z^{[l+2]}+a^{[l]})=g(W^{[l+2]}a^{[l+1]}+b^{[l+2]}+a^{[l]})$ if we fit it on an identity mapping, the weights will likely be drive to 0 because the term $a^{[l]}$ should learn the identity mapping perfectly on its own. So by adding skip connections, we allow the entire residual block to learn the identity mapping, which hurt the performance less than a regular network
- Since it does not hurt performance, it gives the opportunity for performance boost as well (as you get chance to learn complex function without hurting performance of simpler ones)
![[Screenshot 2025-03-14 at 18.45.03.png]]
- Avoiding exploding/vanishing gradient

1x1 convolution
- Note that for a volume (multiple channel convolution), the sliding volume the element wise product of all corresponding elements then sum the entire volume all together into 1 scalar values
![[Screenshot 2025-03-14 at 20.37.12.png]]
- If you have a 1x1 convolution, it is as if you are having 1 neuron for each filter, and for each cut along the channel dimension, you are inputing it in the neuron to output a single value, which then goes onto the 1 channel output. So if you have multiple filter, it is as if you’re having a layer of neurons outputing multiple resulting 2D output. Stacking them on top of each other we get the volume with channels
- Can be used to shrink channel using the number of filters

Inception network![[Screenshot 2025-03-14 at 22.09.20.png]]
- Instead of having to choose between different types of layer, do all of them, keeping the dimension the same and concatenate result
- Computational cost: input of 28 x 28 x 192 and output 28 x 28 x 32 require 28 x 28 x 32 x 5 x 5 x 192 = 120M multiplication
- Use 1x1 as a bottle neck to reduce computational cost
![[Screenshot 2025-03-14 at 22.11.35.png]]

An optimizer Inception block
![[Screenshot 2025-03-14 at 22.37.54.png]]

The entirety of GoogLeNet ![[Screenshot 2025-03-14 at 22.39.44.png]]
→ There are also softmax branches to ensure lower level features are good at predicting as well

MobileNet
- Low computational cost at deployment. Useful for mobile and embedded vision applications
- Key idea: Normal vs depthwise separable convolutions
- Depthwise convolutions: each filter channel for one input channel → same # channel in output. Computation cost = output dimension x filter spatial dimension (not counting input’s channel)
- Pointwise convolution: 1x1 filter, shrinking the volume to 1 and expand to the output’s number of channel using number of filters
  Computation cost = number of filters x output dimension x input channel depth
- Combining it together, computation cost ratio to nomal convolutions is $$\frac{1}{n_{c}'}+\frac{1}{f^2}$$
MobileNet v1, v2
- v1 stacks depthwise separable convolutions with some pooling, fc and softmax at the end
![[Screenshot 2025-03-14 at 23.29.42.png]]
- v2 use bottleneck blocks that leverage depthwise convolutions, expansion/pointwise convolutions and skip connections to improve performance while reducing computation complexity
![[Screenshot 2025-03-14 at 23.26.11.png]]

Efficient Net![[Screenshot 2025-03-14 at 23.32.17.png]]
→ Choose how to scale network to leverage available resource

Transfer learning
- Replace softmax
- Freezing layer
- Precompute activation
- Freeze fewer layer if dataset is larger, because more parameters only work if there’s enough data Replace the unfrozen layer if needed

Data augmentation
- Computer Vision doesn’t have enough data
- Common method: mirroring, random cropping (rotation, shearing, local warping), color shifting (PCA color augmentation)
- Implementing distortion: run augmentation and training in parallel 

## Week 3: Object Detection
![[Screenshot 2025-03-15 at 11.25.06.png]]

Object localization - determined where the object is in the image (1 only)
- Output bounding box: center coordinates, width and height
![[Screenshot 2025-03-15 at 11.48.12.png]]
- Target label, a vector containing: if there is a object at all, the bounding box if there is, one value for each class label $$y=\begin{bmatrix}
p_{c} \\
b_{x} \\
b_{y} \\
b_{h} \\
b_{w} \\
c_{1} \\
c_{2} \\
c_{3} \\
\end{bmatrix}$$
- Loss function: squared error $$\mathcal{L}(\hat{y},y)=\begin{cases}
(\hat{y}_{1}-y_{1})^2+(\hat{y}_{2}-y_{2})^2+\dots+(\hat{y}_{8}-y_{8})^2&\text{if }y_{1}=1 \\
(\hat{y}_{1}-y_{1})^{2}&\text{if }y_{1}=0
\end{cases}$$
→ The bounding box are real values - regression task, while the classification labels are classification task

Landmark Detection
- Predefine several *landmarks* on a picture to predict the position of those landmark, which can help determine structure of the object
- Example: face landmark, pose landmark
- Each landmark must consistently identify one exact feature across all examples

Object Detection
- First, classification
- Then sliding window detection: slide a window through entire image, with a certain stride and detect if that window contains the object
![[Screenshot 2025-03-15 at 12.35.59.png]]
- Try different window size
- Detect object in window by inputing window into a ConvNet → Larger stride means less granularity, smaller stride means more computationally expensive
- Combine every window into 1 ConvNet to get output for every window at once, each pixel in output is the label predicting if the corresponding window has the object![[Screenshot 2025-03-15 at 14.44.07.png]]
- Why are there 4 channels → predict which type of object (class) it is
![[Screenshot 2025-03-15 at 14.44.56.png]]

YOLO
- The sliding windows does not correctly capture the bounding boxes. YOLO algorithm formulate the finding of bounding boxes as a regression problem along side classification, using the combined vector we discussed $$y=\begin{bmatrix}
p_{c} \\
b_{x} \\
b_{y} \\
b_{h} \\
b_{w} \\
c_{1} \\
c_{2} \\
c_{3}
\end{bmatrix}$$
- First, in the input image, we define a “grid” of separated region, and the output will have a spatial dimension same as this grid. Particularly, each position in the output will predict the above regression + classification vector specific to that region. 
- More importantly, by dividing into grids, we can localise objects into different region. If the center of an object is in a region, it will belong to that region, even if its boundary is outside the region. This helps makes predicting multiple objects in an image much easier (or even possible)
![[Screenshot 2025-03-15 at 15.19.54.png]]
- The ConvNet would then take the entire image input and by some configuration condense down to output an 8-channel volume, where each spatial position represent a region in a “grid”, and the 8 value of that spatial position is the prediction vector as above
- To specify the bounding box, we take the top-left corner as (0, 0) and bottom-right corner as (1,1). The center coordinate must be inside only 1 region (i.e. between 0 and 1), but the width and height can expand beyond that. This ensure that 1 object can only belong to 1 region

Intersection over Union evaluation/loss
- Measure intersection and union of prediction bounding box and target bounding box
- The more overlapping (intersection to non intersection) the two box the more accurate the prediction
![[Screenshot 2025-03-15 at 15.54.26.png]]
- The prediction is deemed “correct” if IoU ≥ 0.5
Non-max suppression
- When predicting bounding box, one object can be predicted across different grid cells. That is, multiple grid cells might think that the center of the object’s bounding box is inside it, thereby constructing multiple bounding box for just one object
![[Screenshot 2025-03-15 at 16.08.34.png]]
- We need a way to choose the right region to be the “correct” bounding box → non-max suppression
- Non-max suppression: repeated take the grid cell with the largest $p_{c}$ and remove every other grid cells **with a high enough IoU with it**
From the grid of output prediction vector
- Discard from all boxes with $p_{c}\leq {0.6}$
- While there are still any remaining box:
	- Pick the box with the largest $p_{c}$. Output that as a prediction
	- Discard any remaining box with IoU ≥ 0.5 with the box in the previous step
- If there are multiple classes, run non-max suppression for each class

Anchor boxes
- What if 2 object belong to the same cell, that is what if 2 object have their center in the same cell. The current algorithm will only be able to detect one, so deal with this we introduce anchor boxes
- We assume that the 2 object will have different shapes, more specifically different dominant orientation. Then for each grid we will have 2 anchor boxes (2 shape), which is assigned the objects that have shapes similar to the the boxes’ shape![[Screenshot 2025-03-15 at 16.33.32.png]]
- The prediction vector will then double in dimension, where one half will detect objects with shape similar to the anchor box 1, and the other detect objects with shape similar to anchor box 2 → output dimension is $n\times n\times 16$
- Previously, each object is assigned to a grid cell that contains that object’s mid point. Now with 2 anchor boxes, each object is assigned the grid cell that contains the object’s midpoint, but also inside the cell it is assigned further to the anchor box with **the highest the IoU** with the object’s bounding box
- If there is no object assigned to an anchor box, we encode that anchor box as not containing anything, because the other anchor box will have already learned that object (remember we only need to encode the training examples correct then the training will internalize these structure on its own)
- Some problems that might arise: more than 2 object with midpoint inside the grid cell (unlikely for large size grid), 2 object with the same shape as the same anchor boxes
- Choosing the right size: can use K-mean clustering to find out which 2 types of anchor boxes are the most typical

YOLO algorithm
- Input is image (e.g. 100x100x3), output is grid dims x # of anchor x (5 + # of classes)
- Input is passed through a ConvNet of that such input and output dimension and the output represent the appearance, bounding boxes and classes of object detected for each anchor boxes
- Get rid of all bounding boxes with low probabilty. For every class, every bounding box found is passed through non-max suppression generate final prediction

Region proposal - RCNN
- Use segmentation to propose region (~2000 blobcs) where object could be detected, then classify it → get the bounding box as the blobs
- RCNN: Propose region. Classify proposed region one at a time → still slow (but separately try to predict bounding box)
- Fast RCNN: Propose region. Use convolutional implementation to classify all proposed region at once
- Faster RCNN: use convolutional network to propose region 
→ Still not as strong as YOLO (still slow)

Semantic segmentation
- Task description: split the image into regions
![[Screenshot 2025-03-18 at 23.39.29.png]]
→ Rather than just drawing box around objects, identify exactly which pixel belong to which separated region
- Motivation: self driving car, medical imaging
![[Screenshot 2025-03-18 at 23.40.31.png]]
- Output label: instead of the classification label or the object detection prediction volume, to label output for semantic segmentation we need to label every pixel in the image as the number corresponding to their region
![[Screenshot 2025-03-18 at 23.42.17.png]]
→ Result is a segmentation map
- Observation: in a neural network, a convolutional/pooling layer often downsample/condense the image into volumes of lower dimension but higher number of channels, but the end result for semantic segmentation is the same as the beginning image
→ Need to figure out a way to upsample the hidden layers to bring the dimension up and channel down to result: Use Transpose Convolution

Transpose convolution
- Transpose convolution turns a smaller matrix into a larger matrix, it still use the same striding with filter and padding method, but different from normal convolution, it strides over the output instead
- Consider an input image of size $n\times n$, an output image of size $m\times m$, a filter of size $f\times  f$, strides s, padding p, then $$n=\left\lfloor  \frac{m+2p-f}{s}+1  \right\rfloor $$
![[Screenshot 2025-03-18 at 23.53.48.png]]
- The filter is repeated stride through the output image, each time, a pixel in the input image is multiplied to every element of the filter then added to the resulting output image (starting at top-left padding). If between 2 strides the filter overlap, the result is added upon the current value in the output image. All padding values are ignored

U-Net
![[Screenshot 2025-03-18 at 23.57.57.png]]
- The U-Net will use normal convolutional layers to learn high level features of the image that hopefully can tell which region is which, then the transpose convolution is then used to transform the features into the segmentation map
- The U-Net also use skip connections to provide low-level high resolution features in addition to the high level low resolution features to produce an accurate segmentation map
![[Screenshot 2025-03-19 at 00.10.11.png]]
- First, we use convolution layers + ReLU to increase the number of channels, and maxpooling to downsample, repeatedly a number of times, each time we maxpool we go down a level
- Then we start to apply transpose convolution to increase the dimension of the activation and reduce the number dimension as we go up a level. We then attach the last activation of the layers before into the resulting activation using a skip connection, and use convolutional layers + ReLU again, and then transpose convolution + skip connections, and so on until we reach the same dimension as the original image, where we will perform a number of convolution to get the final output which has **the same dimension as image and as many channels as the number of classes/regions**
- Apply argmax to each pixel (for the slice channel vector) to get the final segmentation map
→ Purpose of transpose convolution is to upsample only

## Week 4: Face Recognition and Neural Style Transfer
Face verification
- If image is of claimed person identity
Recognition
- If image is any of the K person in the system
One shot learning
- Learn a person’s face when you have only seen one example of them
- Difficult because dataset is extremely limited
Siaseme network
- Learn an encoding of the input example → vector encoding
- Measure distance of 2 image by distance between 2 encoding. High means distant/different, low means similar/near
Triplet loss
![[Screenshot 2025-03-20 at 18.46.30.png]]
- Loss over 3 example: Anchor, Positive, Negative → learn to differentiate between “same” and “different” by pushing distance between similar image down and pushing distance between different image up$$||f(A)-f(P)||^2+\alpha\leq||f(A)-f(N)||^2$$We want the inequality to hold, and we use a margin to force different training examples to be further apart, rather than just being different by a small margin
- The loss to learn this inequality, given an anchor, a positive example and a negative example is then$$\mathcal{L}(A,P,N)=\max(||f(A)-f(P)||^2-||f(A)-f(N)||^2+\alpha,0)$$This is so that whenever the quantity is more than 0, the loss is minimize to pass below 0
- The cost is summed over all triplets, but how to generate triplets? If during training A,P,N are chosen randomly the conditions can easily be satisfied because most negative examples are a lot more different from the anchor compared to those that are positive. Gradient descent would hardly make any progress
- We instead need to choose triplets that are hard to work on to make learning more efficient, where d(A,P) are close to d(A, N)
![[Screenshot 2025-03-20 at 18.52.05.png]]
One can also treat face verification as a binary classification. From the encodings that are made from passing the image through the siaseme network, we pass those encodings to another unit that output whether they are the same face or not
- We do this by using a sigmoid unit with a weighted Manhattan (L1) difference between 2 encoding vectors $$\hat{y}=\sigma\left(\sum_{i=1}^{128}w_{k}\left|f(x^{(i)})_{k}-f(x^{(i)})_{k}\right|+b\right)$$
- There’s also the chi-squared form where we substitute the manhattan different with $$\frac{(f(x^{(i)})_{k}-f(x^{(j)})_{k})^2}{f(x^{(i)})^2+f(x^{(j)})^2}$$
- One thing you can also do is precompute the encodings for the image in the database so you don’t have to rerun the computation at inference time

Neural Style Transfer
- Generate an image G based on another image C using the style of another image S
What is a deep ConvNet learning
- Pick a unit and find the image that maximize the unit’s activation, it’s the feature that the unit is learning: edges, color, etc. Since the unit only see a window/patches of the image, we consider the patches that the unit is seeing
- The deeper we get the more complex features it is learning
Cost function and learning the image
- Given 3 image C, S, G, we define a cost function with respect to G that is the weighted sum of 2 cost functions $$J(G)=\alpha J_{\text{content}}(G,C)+\beta J_{\text{style}}(G, S)$$which represent the error of the content and style separately
- We initialize G randomly, then by optimizing the cost function J (computed with given C, S) by updating G, resulting in an image G that as content of C but style close to S
Content cost function
- Idea: we use a neural network to guess which content or feature is present in the image. The shallower the layer, the exact G get to the actual C, the deeper, the more uncertain about the exact features of the image → Use the activation of some layer in between
- Use a pre-trained ConvNet and take $a^{[l](C)},a^{[l](G)}$ as the activation of layer l on the images. If the activations are similar, both images have similar content. So we measure the distant between 2 activation vectors of 2 image as the content cost function $$J_{\text{content}}(C,G)=||a^{[l](C)}-a^{[l](G)}||^2$$

Style cost function
- Style is defined as the correlation between (the activation of) different channels in a layer in the ConvNet
- Rationale: since different channels learn different features, if 2 channels are highly correlated it signals that they occurs a lot with each other. And in contrast if they are highly uncorrelated, one will not likely occur if another does. This notion of 2 features’ likelihood to occur with eachother define the style of the image
- For the style image S we can find the correlation between channels when putting it through a neural network, and we can do the same for G. Then we can compare these two correlation to see how similar they are in style
- Let $a^{[l]}_{i,j,k}=$ activation at $(i,j,k)$ in layer l. The style/correlation is formulated as a correlation matrix $G^{[l]}$ of size $n_{c}\times n_{c}$ where $G^{[l]}_{kk'}$ measures how correlated the activation of channel k is to the activation of channel k’. $$G^{[l]}_{kk'}=\sum_{i=1}^{n_{H}^{[l]}}\sum_{j=1}^{n_{W}^{[l]}}a^{[l]}_{ijk}a^{[l]}_{ijk'}$$(where $k,k'=1,\dots,n_{c}^{[l]}$) which is the hadamard product between the 2 channels.
→ This is actually known as the unnormalized cross covariance
- We compute this correlation matrix for both image S and G $$\begin{align}
G^{[l](S)}_{kk'}=\sum_{i=1}^{n_{H}^{[l]}}\sum_{j=1}^{n_{W}^{[l]}}a^{[l](S)}_{ijk}a^{[l](S)}_{ijk'} \\
G^{[l](G)}_{kk'}=\sum_{i=1}^{n_{H}^{[l]}}\sum_{j=1}^{n_{W}^{[l]}}a^{[l](S)}_{ijk}a^{[l](S)}_{ijk'}
\end{align}$$
- Then the style cost function for each layer is the frobenius norm between the 2 covariance matrix$$\begin{align}
J_{\text{style}}^{[l]}(G,S)&=\left\|G^{[l](S)}-G^{[l](G)}\right\|^2 \\
&=\frac{1}{2n_{H}^{[l]}n_{W}^{[l]}n_{C}^{[l]}}\sum_{k}\sum_{k'}(G_{kk'}^{[l](S)}-G_{kk'}^{[l](G)})^2
\end{align}$$
- Finally the style cost function is summed over the layer with weights as hyperparameters $$J_{style}(G,S)=\sum_{l}\lambda^{[l]}J_{\text{style}}^{[l]}(G,S)$$
1D convolution
Slide the filter in 1 dimension to capture voltage spike
- Might still have multiple filters
- Can be used in ECG (sequence model is better)
![[Screenshot 2025-03-20 at 23.07.49.png]]

3D convolution
- Same as 2D convolution, may still have multiple filters
- Used in CT scan, videos
![[Screenshot 2025-03-20 at 23.10.42.png]]

# Course 5
## Week 1: Recurrent Neural Networks
There are different types of sequence data: audio, text, videos, and they can be either input or output to a problem or both
![[Screenshot 2025-03-15 at 20.47.40.png]]

Named entity recognition: defines “entities” in input text and classify them 
- e.g Given a sentence, find the words that are **names** and return them
- Return 1 if word is in a name and 0 otherwise

Notation
- A corpus/example have several words, each word is denote by its position. If x is an example, $x^{<i>}$ is the ith word in the sentence
- A word is represented as a vector. For now use one hot encoding, meaning for a vector length equal to the number of word in a dictionary, mark 1 when it is the word and 0 for others
- Unknown word as UNK

Recurrent Neural Network
- A normal neural network does not perform well on sequence data because the input text’s length is not fixed and more importantly it can’t share feature that are the same across different positions of text. For example if a word appear twice in the text, the network isn’t likely to be aware of that (?)
- A recurrent neural network is different from a normal one in its forward propagation process. Instead of having to input every word at the same time, a RNN pass the input in word by word, each time resulting in the output for the current word
→ One pass computes the output for every word, in a sequential order
- A more important detail is that the current word’s output is affected by previous word. In particular, an activation from the previous word is feeded into the neural network along with this current word → like a weighted non-linear accumulation. This is different from the activation that would be the prediction of the output, with the sole purpose to be passed into the network to carry on the effect of the current input
![[Screenshot 2025-03-15 at 23.17.51.png]]
- The additional activation is parameterized by 2 weight matrices $W_{ax}$ and $W_{aa}$, corresponding to the input word and the previous activation. The output is parameterized by a separate weight matrix $W_{ya}$. Here $W_{ij}$ denote i as the output, affected by input j
→ A weakness of this model is that the current words can only affected by previous words and not following words, which can be resolved by Bidirected RNN
- Formally, let us define the recurrent activation connection as $$a^{<t>}=g(W_{aa}a^{<t-1>}+W_{ax}x^{<t>}+b_{a})$$and the output as $$y^{<t>}=g(W_{ya}a^{<t>}+b_{y})$$Notice how the output is affected the recurrent activation itself, which brings forward the affect from all previous input (the $a^{<t>}$ part is recursive). Notice also that the same weight is used for the pass of all words, it’s just the activation that repeated updates, or more precisely accumulate as we timestep through the input text
- The activation used in the recurrent activation is tanh, much more commonly than ReLU. And the activation for output is sigmoid (or softmax for multiclass)
- We can simplify the notation by stacking the weight matrices for computing recurrent activation horizontally$$\begin{align}
W_{a}&=\begin{bmatrix}
W_{aa}|W_{ax}
\end{bmatrix} \\
a^{<t>}&=g\left(W_{a}\begin{bmatrix}
a^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{a}\right) \\
y^{<t>}&=g(W_{y}a^{<t>}+b_{y})
\end{align}$$

Backward propagation is performed on the appropriate loss for the task
- Binary classification in this case use Binary Crossentropy Loss which is just $$\mathcal{L}(\hat{y},y)=\sum_{t=1}^T\mathcal{L}(\hat{y}^{<t>},y^{<t>})=\sum_{t=1}^T\left(-y^{<t>}\log \hat{y}^{<t>}-(1-y^{<t>})\log(1-\hat{y}^{<t>})\right)$$
- The backpropagation then recursively compute derivatives with respect to the parameters. Since the later output is formulated recursively based on previous activations, the backpropagation will traverse backward through the sequence of computations

Different types of RNN
- RNN can adapt to different task with different input/output format
- Named-entity recognition is an example of many-to-many architecture, because it has multiple input and multiple output
![[Screenshot 2025-03-16 at 00.36.26.png|450]]
- Sentiment classification is a many-to-one architecture
- Music generation can be one-to-many architecture
![[Screenshot 2025-03-16 at 00.42.09.png]]
- Another variance of the many to many architecture is when the output length is not equal to input length. One way to deal with this is to put all output behind the input in the RNN, where the “encoder” layers won’t generate output and the “decoder” layers won’t accept input text

Language Model and Sequence Generation
- Language Modelling: predict the probability of a sentence (given what exactly?)
- Training set: Large corpus of english text
- Before inputing into the model, we can tokenize the input, seeing if there is any sentence ending or unknown words (not in vocabulary)
- One detail to remember about language modelling is that it use one same corpus as input and output. More specifically, it takes previous words and try to predict the probability of the next word. It can even predict the entire sentence (without previous words), by chaining these probabilities as we will dicuss below
![[Screenshot 2025-03-16 at 01.23.33.png]]
- Intuitively, the **previous words will be input to the prediction of the current words**, however it also still needs the activation from all previous words (it would still need the previous word because the activation doesn’t necessarily reflect the actual word used)
- The RNN will first input nothing, and predict its probability of the first wordappearing. Then it will use the first word and the activation from the first word as input to predict the probability of the second word appearing, and so on. In the end, the RNN is effectively using previous words to predict the probability of the current word, more concretely $P(\text{current word}|\text{previous words})$
- The loss function used is the cross entropy loss (used for softmax) $$\mathcal{L}(\hat{y}^{<t>},y^{<t>})=-\sum_{i}y_{i}^{<t>}\log \hat{y}_{i}^{<t>}$$and $$\mathcal{L}=\sum_{t}\mathcal{L}(\hat{y}^{<t>},y^{<t>})$$
- Finally the probability of the sentence is $$P(y^{<1>},y^{<2>},y^{<3>})=P(y^{<1>})P(y^{<2>}|y^{<1>})P(y^{<3>}|y^{<1>},y^{<2>})$$

Sample novel sequences
- Given no input sequence at all (first input is 0), perform multiple recurrent pass through the network trained for language modelling. The output is a distribution which is used to sampled randomly (but based on the distribution) the current word, which is fed into the model again recurrently to output the distribution of the next word, and so on
![[Screenshot 2025-03-16 at 17.32.49.png]]
- Character-level language model: vocabulary are characters, including punctuations, spaces, alphabetic, numeric, etc. The sequence data is character by character → much longer and does really capture the meaning well

Vanishing gradients with RNN
- In a normal neural network, gradients are computed using the chain rule, which may lead to the problem of vanishing gradients, where increasingly many multiplication can shrink the gradient magnitude. What that means that in learning this stalled or even halt learning
- For RNN, a similar problem arise since one layer experience many recurrent pass, so gradient computation involve the chain rule multiplying the gradient of later timestep to get the earlier timestep gradient. The result is that the updates at earlier timestep can be infinitely small (shrunk down to 0), which makes RNN very hard to train
- Another probelm this caused is an RNN inability to capture long-term dependencies, since the earlier gradients are affected mainly by those near it (local)
- One other problem is the opposite exploding gradient, which is less common, but lead to catostrophic outcome, since all gradients will explode to infinity, leading to completely unexpected behaviour. This could, however, be resolved using gradient clipping - limiting the maximum gradient 
![[Screenshot 2025-03-16 at 17.59.44.png]]

Gated Recurrent Unit
- Recall the normal RNN unit with the activation computation at a timestep being $$a^{<t>}=g(W_{a}[a^{<t-1>}|x^{<t>}]+b_{a})$$Visually, the input to output flows like this![[Screenshot 2025-03-16 at 21.37.56.png|300]]
- The Gated Recurrent Unit helps maintaining relevant context over time by introducing a **gate** in each unit. This gate basically helps us decide where or not to memorize some information. This is also known as the **memory cell**, and will replace the activation notation we see earlier
- First we keep a value $$\tilde{c}^{<t>}=\tanh\left(W_{c}\begin{bmatrix}
c^{<t-1>} \\
x^{t}
\end{bmatrix}+b_{c}\right)$$which will serve as a **candidate value** representing the activation of the current unit, with the influence of the current word (probability). Then based on the previous activation and current input we will introduce an  **update gate switch** $$\Gamma_{u}=\sigma\left(W_{u}\begin{bmatrix}
c^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{u}\right)$$that control if we want to update the activation to be the new calculated candidate $\tilde{c}^{<t>}$ or if we want to just keep the old value using a sigmoid that (to the extreme) outputs 0 or 1. Then the final activation that pass on the following timestep will be $$c^{<t>}=\Gamma_{u}\odot\tilde{c}^{<t>}+(1-\Gamma_{u})\odot c^{<t-1>}$$which means that if $\Gamma_{u}=1$ we will update the activation, otherwise we will keep the previous activation. Placing a higher weight for “was” will means that it is remembered for a long time
![[Screenshot 2025-03-16 at 22.26.14.png|350]]
- In a sequence of word, if $\Gamma_{u}$ is 1 at some point, it will hold the activation representing the predicted word at that point, and if after that $F_{u}$ is 0 until we meet another word that might use this long run context, it will have been kept that activation without touch until it is time for that context to be important, when it will switch off the long-term memory mechanism
- By keeping this memory cell we preserve the activation almost exactly the same, so the vanishing gradient problem affect less (since it’s just 1, exponentiate that and you still have 1)
- Note that $c^{<t>}$ may be a vector, so the product of the gate and the candidate/ previous activation should preserve the dimension and be a hadamard (element-wise) product. More importantly, since we can do element wise product, we’d be able to choose certain element of the vector to “update” and others to “keep”, so we don’t shut out the influence of every words
- Additionally, the full GRU would introduce another “reset/relevant” gate that controls how relevant the old activation is to the current candidate $$\tilde{c}^{<t>}=\tanh\left(W_{c}\begin{bmatrix}
\Gamma_{r}\odot c^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{c}\right)$$where $$\Gamma_{r}=\sigma\left(W_{r}\begin{bmatrix}
c^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{r}\right)$$
Long Short Term Memory (LSTM)
- LSTM is a more complex model that relies on the same gate mechanism. First we’s still have the candidate $$\tilde{c}^{<t>}=\tanh\left(W_{c}\begin{bmatrix}
a^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{c}\right)$$ update gate $$\Gamma_{u}=\sigma\left(W_{u}\begin{bmatrix}
a^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{u}\right)$$Notice how the memory cell c is not equivalent to the activation anymore, and this is because to get to the activation from the memory cell there is some addition computation as we’ll see below
- Different from GRU, LSTM model will have a separate **forget gate** $$\Gamma_{f}=\sigma\left(W_{f}\begin{bmatrix}
a^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{f}\right)$$that controls how much you want to keep the old memory (or how much you want to forget it). And another separate **output** gate will be applies to the final memory cell $$\Gamma_{o}=\sigma\left(W_{o}\begin{bmatrix}
a^{<t-1>} \\
x^{<t>}
\end{bmatrix}+b_{o}\right)$$
- The memory cell will be the weighted sum of the candiate and old memory cell (without the $\tanh$ activation) $$c^{<t>}=\Gamma_{u}\odot\tilde{c}^{<t>}+\Gamma_{f}\odot c^{<t-1>}$$Finally the activation of the LSTM unit will be $$a^{<t>}=\Gamma_{o}\odot \tanh(c^{<t>})$$
![[Screenshot 2025-03-16 at 22.53.43.png]]
- One addition that might be common is to also include the memory cell $c^{<t-1>}$ of the previous unit to computing the candidate and gates. This is called a peephold connection
- One neat thing about the LSTM unit is that we can see the effect of the memory flowing directly (without activation) between LSTM, so it’s easy to preserve the long term memory
- Question: What is the dimension here? 

Bidirection RNN![[Screenshot 2025-03-17 at 00.50.54.png]]
- By now, the RNN we have seen have a flaw. The current word only knows the words before it. This is true also for GRU or LSTM unit
- The Bidirectional RNN address this problem by create a reverse pass from the end back to the beginning, with a new units (the multiples represent the same unit through time. This works the same way as the original pass, but the hidden activation is passed backward from end to start
- The output is takes both the activation from the two unit, using a weight extended for both
- Notice that this still forms an acyclic graph that flows from bottom to top. For example if you want to calculate $\hat{y}^{<3>}$ we performs the forward pass from timestep 1 to 3 to get $\overrightarrow{a}^{<3>}$ and the reverse forward pass from timestep 4 to 3 to get $\overleftarrow{a}^{<3>}$. Those are then combined to get $$\hat{y}^{<3>}=g\left(W_{y}\begin{bmatrix}
\overrightarrow{a}^{<t>} \\
\overleftarrow{a}^{<t>}
\end{bmatrix}+b_{y}\right)$$
- This bidirectional architecture can also be applied to GRU or LSTM unit, in almost exactly the same way. A common choice is bidirectional LSTM (nope it’s Transformer now)
- A weakness of this type of architecture is that you need the complete input sentence before you can perform both forward pass

Deep RNN
- What we’ve seen so far is just a single layer RNN. And we can make a deep RNN by stacking these units upon each other
- Recall that the input flow (in the diagram) upstream from words in the input text to the sequential output
![[Screenshot 2025-03-17 at 01.19.28.png]]
- By stacking layers, we take the output of each layer (the temporal output) as input to the next layer, and by then it works isolately the same as the layer before it, still taking the input (which is the output) at a certain timestep with the hidden activation from the previous layer that encapsulate every word before (and after for BRNN) to generate its own hidden activation to pass on the next timestep and an output to pass to the next layer $$a^{[i]<t>}=g\left(W_{a}^{[i]}\begin{bmatrix}
a^{[i]<t-1>} \\
a^{[i-1]<t>}
\end{bmatrix}+b_{a}^{[i]}\right)$$
- Again these layers can be replaced by GRU or LSTM units and it will basically work the same, a common choice
- For sequence models, a deep RNN only have a few layers with RNN units. But it may use many traditional layers to product the softmax output at every timestep, at every layer

## Week 2: Word Embeddings
Word representation
- One-hot representation of vocabulary → doesn’t reflect relationship between words, hard for algorithm to generalize
- Featurized representation to condense the representation vectors. Let $e^{i}$ as the representation of the $i^{th}$ word in the vocabulary → word embeddings
- When featurized, some words are actually more related to eachother than to others, because their meaning is interpreted as closer than others
- Visualizing word embeddings: using dimensionality reduction techniques to see that similar words are often grouped together. e.g. t-SNE is non-linear dimensionality reduction technique
Using word embeddings
- Use 300-long word embeddings in RNNs instead of one-hot representation → learn to generalize much better
- Why it works: it’s trained from very large corpus of “freely available” text on the internet to learn essential the meaning of those words
- Then it’s used in transfer learning in other NLP tasks which tends to have smaller training corpus. Optionally if the corpus is not too small, we can continute to finetune the word embeddings with new data
- Difference between face recognition encoding and word embeddings: face recognition encode even new pictures, but word embeddings is on a fixed vocabulary
Properties of word embeddings
- Analogy reasoning: a is to b as c is to d then $e_{a}-e_{b}\approx e_{c}-e_{d}$
- To find d so that a is to b as c is to d, we find $$d=argmax_{w}sim(e_{b}+e_{c}-e_{a},e_{w})$$
- The similarity function most commonly used is cosine similarity $$sim(u,v)=\frac{u^{T}v}{\|u\|_{2}\|v\|_{2}}=\cos(u,v)$$where the larger the angle between u and v - i.e. the less similar the two vector is, the smaller (more negative) the cosine is
Embedding matrix notation
- We want to learn an embedding matrix E of size 300 x size of vocabulary, where each column $E(,i)$ represent the embeddings of a word ($i^{th}$) in the vocabulary, which has size 300. We can also obtain the embedding from the matrix by multiplying E with the one hot representation of the word $$E\cdot o_{i}$$
Word embeddings by Language Modelling
![[Screenshot 2025-03-22 at 22.48.49.png]]
- You can learn word embeddings using language modelling by just using it as part of forward propagation. 
- The words embeddings are used as parameters into a neural language model. The language model still output the probability of the next words, and learning the language model by updating the embeddings with the probability itself. 
- A context window is often used to fix the number of words that is fed into the language model. That way only the embeddings of the context around the next word is learned. 
- Notice that we are establishing a probability of the next words (target) given all previous word in the context window, and then optimizing this probability based on a corpus by updating the embeddings with the language model parameter. This is known as the CBOW model. The context can (and should) also extend to words after the target word
- Another option is to estimate the probability of the next word given any word before it, this is called a skip-gram model. This seemed to be more effective/preferred.

Word2vec
- Leveraging the idea of estimating the probability of a target word given a certain context word, then optimizing it on a large corpus by updating the embedding, we can directly learn these probabilities, instead of having to use a language model
- We can feed the embeddings directly into a softmax unit to estimate these probabilities, and notice how for each word, we have 2 vectors, one for the embeddings, and one for the softmax unit. These are actually all embeddings of the words, E being used when words are context and the softmax parameter is used when the word is the target
- One challenge with word2vec is its computational cost, because each forward propagation you’d have to compute the sum of the dot product of the context word and all possible target as the denominator. 
- One solution is to use Hierarchical softmax, which act as a tree of binary classification unit, and to classify a word you break the vocabulary into parts, repeatedly until you find the correct word. This runs in log of the size of vocab
- To sample the context word given a target word, we often doesn’t use a uniform distribution because then a lot of common word would appear more often. We instead use other distribution options to balance out the appearance of the words
Negative sampling
- To tackle the computational efficiency problem, one thing you can do is to just sample a few word to include the the loss for optimization for each target words
![[Screenshot 2025-03-22 at 23.18.47.png]]
- Given a context word, we take the a target word of which context actually include the context word, along with k different randomly sampled word in the vocabulary. For each of the “target” words, we define a label, indicating whether it is actually a target word whose context contain the context. k is often larger (5-20) for small corpus and small (2-5) for large corpus
- Then instead of using the softmax, we combine the loss of all these different binary classification unit (BCNE) and optimize it. This has the effect of increasing the probability of the target word given a context word while decreasing the probabilities of other words. This is essentially what softmax was really doing, but by random sampling we obtain a more computationally efficient algorithm
- To select negative example, there’s 2 extreme. One is to just follow the probability of the words appearing in the corpus, but this would be biased towards more common word. The other is to take uniform sample, but it isn’t representative of the distribution of words either. So the approach taken is to use the “unigram” distribution, which take the number of appearance to the power of $\displaystyle\frac{3}{4}$. For completely following the distribution, this exponent would be 1, and for the uniform disitribution, it would be 0.
GloVe
- GloVe is based on the idea of coocurrence matrix, which count the number of times that words appear in each other’s context. More concretely, $X_{ij}$ counts the number of time j appears in the context of i. For long context $X_{ij}=X_{ji}$ can happen, but we use a small context like 10
- What GloVe then does is to minimize 1 single loss function (as is for everything else), which try to pull the dot product of the word embeddings closer to the log of this co-occurrence entry $$\mathcal{J}=\sum_{i=1}^{|V|}\sum_{j=1}^{|V|}f(X_{ij})(\theta_{i}^Te_{j}+b_{i}+b'_{j}-\log X_{ij})^2$$
- There’s also a weight $f(X_{ij})$ multiplied outside for each context-target pair, that dictates how important it is to pull the difference to 0 for that particular pair. This heuristic can be build based on the distribution of appearance of words in the corpus, just as with the unigram distribution above
- One thing to notice is that the weight of the word embeddings and the softmax here is the same, and we can take the average of both to get the final vector
- Note: the embeddings learned via these methods might not detect any single “feature” in each of its dimension. This is because the basis of the vector space can change and we wouldn’t be able to know the learned basis is actually the meaning we anticipated
Sentiment Classification
- Dataset for sentiment classification is often limited, so using a meaningful word embedding can help in this task
- We can pass the one-hot into the embeddings, which is then averaged and feed into softmax to get the rating, but this won’t capture order of the words
![[Screenshot 2025-03-23 at 00.08.35.png]]
- Using RNN (or similar recurrent unit) we can solve this problem, and this is using the many-to-one architecture
Debiasing word embeddings![[Screenshot 2025-03-23 at 00.10.44.png]]
- Word embeddings can reflect gender, ethnicity, age, sexual orientation and other biases of the text used to train model
- We can use dimensionality reduction to detect the bias direction, which is where the gender analogy vector appears. Then the rest is the non-bias direction
- Next we neutralize the non definitional word, meaning for word that the gender is not in the definition and should be interpreted as the same for both gender. To do this we project the word embeddings on the non-bias direction, which drive the bias dimension to 0
- Finally, for those that are definitional, we should equalize them, making them symmetric over the non-bias direction. This is so that with respect to non-bias words, the definitional words doesn’t have different meanings
- To decide which word is definitional, we can use a neural classifier

## Week 3: Sequence to Sequence and Attention Mechanism
Sequence to sequence model
- Machine translation: sequence to sequence (many to many) model with input and output of different length can be formulated with an encoder that only accept input with no output and a decoder that only generate output and pass it to the next timestep as input, all based on previous (hidden) activation.
- Image captioning: use a ConvNet as an encoder to get a Linear representation of the image. Then feed it to a sequence decoder model to generate the output
- Difference to sample novel sequence: in sequence sampling you sample the current word randomly and pass it to the model in the next timestep. In machine translation/image captioning you want the choice to be the best choice
Machine translation
- In language model: a neural network is created where recurrent unit is chained together to predict the probability of a sentence (input is the sentence) or to sample a random sequence (input is previous output)
- In machine translation, the decoder language is the same as the language model, except for the fact that it accepts an encoding of the to-be-translated sentences.
![[Screenshot 2025-03-30 at 02.33.42.png]]
- In a sense, the machine translation model is a conditional language model which predict a sequence given a previous sequence and not some random word
- One crucial difference is instead of randomly sampling from the output distribution of the previous timestep like a language model, machine translation needs to find the best possible sequence given the previous sequence, which is done by finding the output to **maximize** its probability given the input → done by search algorithm (optimization)
- It turns out that a greedy search in this case is not sufficient, because continuously finding the next most probable word won’t guarantee the most probable sentences (like finding max $f(a)$ won’t maximize $f(a)g(a)$). This happens because sometimes the next most probable word don’t end up in the most probable sentence
- An approximation search (like beam) is likely to perform better

Beam search
- Instead of just choosing the word with the maximum probability, beam search select a few most probable word, defined by the parameter B (let’s say B = 3) which is the beam width
- First it will output the probability of the first generated word given the input, and it will take out 3 most probable words. Then for each selected word, it passes through the network again (recurrently) to predict the next word given the input and the selected word. From there it will be able to find the probability of those two word given the input word by $$P(y^{<2>},y^{<1>}|x)=P(y^{<1>}|x)P(y^{<2>}|y^{<1>},x)$$
- Across the selected words we would have all combinations of first and second word, and by knowing the probability of those 2 words knowing the input word, we are able to choose the 3 second word and first word that maximize the probability of those 2 words, 
- The process repeat, which again predict the distribution of the next word, and compute the probability of the output sentence thus far given the input sentence. Then it again select 3 output sentence combination that maximize the overall probability
Length normalization
- Doing probability multiplication is expensive, so we take the log of the probability to maximize, meaning the sum of log of individual output in each timestep. The log is then less than 0
- Since all probability is less than 1, the longer the output sentence is the compounding effect makes the log more negative, and the less likely the sentence is chosen → beam search tend to prioritize shorter sentences
- To mitigate this, we divide the sum of log by the length of the sentence to the power of $\alpha$, where $\alpha$ is a number less than 1 to reduce the normalization effect (like 0.7)
Error analysis
- If the result of the model $\hat{y}$ is not most optimal one $y^{*}$, there’s 2 possible reason, which can be derived from the output of the models on the 2 result $P(y|x)$. 
- If $P(\hat{y}|x)<P(y^{*}|x)$, then the RNN is guessing correctly the probability of the 2 sentences, at least respective to each other. The error would then be of the beam search, because it’s a heuristic search and does not guarantee to output the best sentence → increase beam width
- If $P(\hat{y}|x)>|P(y^{*}|x)$ then the RNN is not guessing correctly the probability of the 2 sentences, thinking the most optimal one is less than the result it produced → collect more training data
Bleu score
- A score to evaluate machine translation result: given some human reference, out of all word on the machine translation output, how many of them appeared in these reference. For each word, we put a cap on the number of appearance that would count towards the score as the maximum number of time it appeared in any reference. 
- So even if 7 instances of the same word in MT output appeared in the references, only 2 would count because that is the most it ever appeared on any references
- Bigrams: collect all pairs of word right next to each other, find the bleu score to all of these pairs of words by again computing how many pairs actually appeared, clipped by the maximum number of time it could have appeared, out of all pairs of words. For n-gram $$P_{n}=\frac{\sum_{n-gram\in\hat{y}}Count_{clip}(n-gram)}{\sum_{n-gram\in \hat{y}}Count(n-gram)}$$
- Combine bleu score for different length of n-grams, and exponent to get a single score. Multiply by a brevity penalty that puts a penalty on shorter sentences to prevent shorter word being prioritized $$BP\exp\left( \frac{1}{4}\sum_{n=1}^4p_{n} \right)$$where $$BP=\begin{cases}
1 & \text{if }output > reference \\
\exp\left( 1-\frac{reference}{outp ut} \right)&\text{otherwise}
\end{cases}$$
Attention
![[Pasted image 20250331005649.png]]
- Bidirectional RNN output activation for each word. Then separate RNN input not one encoding but consider all activation from all words paying “attention” weights to specific part of the input sentence to provide “context”
- Context is inputted into post attention RNN to give output sentence and hidden state
- How much you should pay attention to a certain word t’ when generating a word t depends on the activation of t’ and the hidden state before the generated word t → neural network with a softmax layer to output attention weights distribution of every input activation for each output word

Speech recognition
- Turn audiofile to spectrogram for better information
- CTC: collapse identical character between blank to get the word 
- Trigger word detection: label about 50 timestep after finished saying the activation word
## Week 4: Transformer
Self attention
![[Screenshot 2025-04-01 at 13.31.54.png]]

From the word embeddings an attention-based representation of each words in the input sequence is computed
Each word have a query, key and value computed from 3 weight matrices. For each pair of words, the key of one word is supposed to tell how effective it is at “answering” to the query of the other word. 
For each word, we take the dot product between its query and other words’ key, and put the resulting “energies” into a softmax to produce a probability distribution, which is supposed to be the attention the word itself pay to other words.
Finally the softmax output is used as weights to compute a weighted sum of the value of each words, the get the final attention $$A(Q,K,V)=softmax\left( \frac{QK^T}{\sqrt{ d_{k} }} \right)V$$The square root denominator is to scale the dot product so it doesn’t blow up (?)
This allows each words to be represented in another word’s attention. And now each word have a much richer and adaptive (context-based) representation, rather than having a fixed embeddings learned from elsewhere.


Multi-head attention
![[Screenshot 2025-04-01 at 14.06.35.png]]

The entire attention matrices containing the attention-based representation of every words in the sequence is called a head.
Before in self-attention, we computed query, key and value using 3 matrices for every word, which is used to compute 1 head.
In multi-head attention, we use multiple collections of 3 matrices, each directed at answering a different question. Each of the collections output a different sets of query, key, value for every words, and is then used to compute a different attention head.
These heads are then concatenated and multiplied with a final weight matrix to create the multi-head attention (which is a matrix)
Notice that we computed the different q, k, v for different heads by multiplying the original q, k, v with different  weight matrices. This is unnecessary since the 2 matrices will have the same effect as one matrices. So actually we can have the initial value of q, k, v for each word set to their initial embeddings.

The Transformer Network
![[Screenshot 2025-04-01 at 14.22.59.png]]
First the input sentence’s embedding in passed into a multi-head attention sublayer, which compute the value for Q, K and V to generate a matrix, which will then go into a feed forward neural network to complete the encoding of the inputs. This is repeated N times (usually 6)
Then the decoder inputs the part of the output sequence generated so far (initially SOS) to a multi-head attention block create the Q value (query) for the next multi-head attention block. This block takes in the encoding created by encoder as key and values, in the hopes that when the query Q “ask” what was the part of the input sentence at this corresponding timestep in the output sentence, the encoding will be able to answer that. Then the output is fed into a feed forward neural network and the process is again repeated for N times. This one pass will generate the next word, and this next word together with every word before it is inputted into the decoder again and again, until it hopefully generate EOS.

Positional encoding: To provide information about ordering of the words, we perform positional encoding, which is a vector same length as the original embeddings. Here we take even *indices* to input into a sine function of the actual position of the word in the source text and put it as the *values* of the even indices in the positional encoding vectors. Similarly for odd indices we take the cosine function of the actual position of the word and the indices as the values in the odd indices position. This produce a vector unique for each position and the same length as the embeddings. The encoding is added to the embedding before passing into the multi-head attention block in both encoder and decoder

Additionally, skip (residual) conenctions and batch normalization layers were combined together (to get Add & Norm) and put after every sublayer to speed up training and convergence.
In the decoder the multi-head attention block is modified a masked multi-head attention block at the beginning. And this matters during because the model would have access to the correct sentence and don’t need to predict what words comes next given an incomplete translation. To force the model to do well when presented an incomplete translation, the masked multi-attention block hide some words at the end of the output sentence and let the model predict what the next words maybe.

**Note** that in the video every value of iii repeats twice. This is because you use each value of iii to encode two dimensions using the sine and cosine functions (same iii is used both for sine and cosine). To calculate iii, you can use a helper index kkk, which is simply counting over the dimensions of the word embedding from 000 to d−1d−1d, minus, 1 and then calculate iii as integer division of k//2k//2k, slash, slash, 2. You will see this in practice during this weeks assignment.

WTF
- Repeat N times
- Positional encoding
- Add & Norm
- Masked Multi-head attention
→ Just read the damn paper man


