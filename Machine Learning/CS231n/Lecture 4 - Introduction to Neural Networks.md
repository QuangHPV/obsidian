---
annotation-target: cs231n_2017_lecture4.pdf
tags:
  - cs231n
---


>%%
>```annotation-json
>{"created":"2024-12-21T08:50:31.991Z","text":"Derivative through intermediate variables\n* **Chain rule**: Define $q$ as the intermediate variable, to compute partial derivative of $f$ with respect to $x$. Use the chain rule\n$$\\frac{\\partial f}{\\partial x}=\\frac{\\partial f}{\\partial q}\\frac{\\partial q}{\\partial x}$$\n* Why the need for chain rule (calculus revise): Other than some fairly primitive derivative rules, loss functions often involve function composition, which requires the chain rule. Think of every expression involving multiple terms with respect to be derived, those are thought of as function composition too\n* **Goal**: to compute partial derivative with respect to initial variables\n* **Computational graph**: Construct a graph with\n* **Back propagation**: Think of it as peeling back layers of an orange, in order to get the derivative of the final function with respect to a variable we have to derive every intermediate expression first, then use the chain rule \n","updated":"2024-12-21T08:50:31.991Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}
>```
>%%
>*%%PREFIX%%%%HIGHLIGHT%% ==== %%POSTFIX%%*
>%%LINK%%[[#^my1j2pus97l|show annotation]]
>%%COMMENT%%
>Derivative through intermediate variables
>* **Chain rule**: Define $q$ as the intermediate variable, to compute partial derivative of $f$ with respect to $x$. Use the chain rule
>$$\frac{\partial f}{\partial x}=\frac{\partial f}{\partial q}\frac{\partial q}{\partial x}$$
>* Why the need for chain rule (calculus revise): Other than some fairly primitive derivative rules, loss functions often involve function composition, which requires the chain rule. Think of every expression involving multiple terms with respect to be derived, those are thought of as function composition too
>* **Goal**: to compute partial derivative with respect to initial variables
>* **Computational graph**: Construct a graph with
>* **Back propagation**: Think of it as peeling back layers of an orange, in order to get the derivative of the final function with respect to a variable we have to derive every intermediate expression first, then use the chain rule 
>
>%%TAGS%%
>
^my1j2pus97l


>%%
>```annotation-json
>{"created":"2024-12-21T09:36:11.628Z","text":"* It's important to remember that when computing derivative with respect to a certain variable, all other variable are treated as constants. \n* Thus, when an expression (intermediate variable/function) contains multiple source of variable (whether intermediate or source), those that is not on the path to the considered source variable must be treated as computed (pre-computed for intermediate variables).\n* The computer derive these expression to compute them analytically, which means that at the time of computation, with how the computational graph works, the variable ON the path must also have been computed","updated":"2024-12-21T09:36:11.628Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}
>```
>%%
>*%%PREFIX%%%%HIGHLIGHT%% ==== %%POSTFIX%%*
>%%LINK%%[[#^dztv5d3js85|show annotation]]
>%%COMMENT%%
>* It's important to remember that when computing derivative with respect to a certain variable, all other variable are treated as constants. 
>* Thus, when an expression (intermediate variable/function) contains multiple source of variable (whether intermediate or source), those that is not on the path to the considered source variable must be treated as computed (pre-computed for intermediate variables).
>* The computer derive these expression to compute them analytically, which means that at the time of computation, with how the computational graph works, the variable ON the path must also have been computed
>%%TAGS%%
>
^dztv5d3js85


>%%
>```annotation-json
>{"created":"2024-12-24T04:15:27.275Z","text":"* We just need to keep track of the of the **local gradient** at each node. \n* As we receive numerical values of **gradients coming from upstream**, we just need to multiply this value with the local gradient to get the gradient with respect to the **input variables** of the node. \n* This is sent back to corresponding previous connected node as **gradient from upstream**","updated":"2024-12-24T04:15:27.275Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":4155,"end":4169},{"type":"TextQuoteSelector","exact":"local gradient","prefix":" Lecture 4 -  April 13, 201729f“","suffix":"”gradientsFei-Fei Li & Justin Jo"}]}]}
>```
>%%
>*%%PREFIX%%Lecture 4 -  April 13, 201729f“%%HIGHLIGHT%% ==local gradient== %%POSTFIX%%”gradientsFei-Fei Li & Justin Jo*
>%%LINK%%[[#^wic1grrnt7p|show annotation]]
>%%COMMENT%%
>* We just need to keep track of the of the **local gradient** at each node. 
>* As we receive numerical values of **gradients coming from upstream**, we just need to multiply this value with the local gradient to get the gradient with respect to the **input variables** of the node. 
>* This is sent back to corresponding previous connected node as **gradient from upstream**
>%%TAGS%%
>
^wic1grrnt7p


>%%
>```annotation-json
>{"created":"2024-12-24T05:39:15.883Z","text":"In chain rule this is\n$$\\begin{align}\n\\text{local gradient}&=\\frac{\\partial}{\\partial 1+e^{-(w_0x_0+w_1x_1+w_2)}}\\frac{1}{1+e^{-(w_0x_0+w_1x_1+w_2)}} \\\\\n&= (\\frac{\\partial}{\\partial u} \\frac{1}{u})(1+e^{-(w_0x_0+w_1x_1+w_2)}) \\\\\n&= (-\\frac{1}{u^2})(1.37) = \\frac{-1}{1.37^2}\n\\end{align}$$","updated":"2024-12-24T05:39:15.883Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":4515,"end":4531},{"type":"TextQuoteSelector","exact":"Another example:","prefix":"ng Lecture 4 -  April 13, 201733","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}]}
>```
>%%
>*%%PREFIX%%ng Lecture 4 -  April 13, 201733%%HIGHLIGHT%% ==Another example:== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^trgzrmf0ka8|show annotation]]
>%%COMMENT%%
>In chain rule this is
>$$\begin{align}
>\text{local gradient}&=\frac{\partial}{\partial 1+e^{-(w_0x_0+w_1x_1+w_2)}}\frac{1}{1+e^{-(w_0x_0+w_1x_1+w_2)}} \\
>&= (\frac{\partial}{\partial u} \frac{1}{u})(1+e^{-(w_0x_0+w_1x_1+w_2)}) \\
>&= (-\frac{1}{u^2})(1.37) = \frac{-1}{1.37^2}
>\end{align}$$
>%%TAGS%%
>
^trgzrmf0ka8


>%%
>```annotation-json
>{"created":"2024-12-24T05:56:07.827Z","text":"Since the upstream gradient is 1.00, the resulting gradient sent back to the previous node is\n$$(\\frac{-1}{1.37^2})(1.00)=-0.53$$","updated":"2024-12-24T05:56:07.827Z","document":{"title":""},"references":["trgzrmf0ka8"],"target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}
>```
>%%
>*%%PREFIX%%%%HIGHLIGHT%% ==== %%POSTFIX%%*
>%%LINK%%[[#^9gl7lnc3i9d|show annotation]]
>%%COMMENT%%
>Since the upstream gradient is 1.00, the resulting gradient sent back to the previous node is
>$$(\frac{-1}{1.37^2})(1.00)=-0.53$$
>%%TAGS%%
>
^9gl7lnc3i9d


>%%
>```annotation-json
>{"created":"2024-12-24T06:55:11.861Z","text":"For addition of outputs from multiple nodes, the local gradient with respect to each input is 1, so the gradient of function with respect to those inputs are kept the same and is **propagated** to both (all) nodes","updated":"2024-12-24T06:55:11.861Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":5240,"end":5255},{"type":"TextQuoteSelector","exact":"Another example","prefix":"ng Lecture 4 -  April 13, 201741","suffix":":[local gradient] x [upstream gr"}]}]}
>```
>%%
>*%%PREFIX%%ng Lecture 4 -  April 13, 201741%%HIGHLIGHT%% ==Another example== %%POSTFIX%%:[local gradient] x [upstream gr*
>%%LINK%%[[#^6xgdzvcz7vh|show annotation]]
>%%COMMENT%%
>For addition of outputs from multiple nodes, the local gradient with respect to each input is 1, so the gradient of function with respect to those inputs are kept the same and is **propagated** to both (all) nodes
>%%TAGS%%
>
^6xgdzvcz7vh


>%%
>```annotation-json
>{"created":"2024-12-24T06:57:02.014Z","text":"For multiplication of multiple inputs, the local gradient with respect to each input is (the product) of the other (or others) input. So back propagation through this node is kind of like a reciprocal scaler","updated":"2024-12-24T06:57:02.014Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":5504,"end":5519},{"type":"TextQuoteSelector","exact":"Another example","prefix":"ng Lecture 4 -  April 13, 201743","suffix":":[local gradient] x [upstream gr"}]}]}
>```
>%%
>*%%PREFIX%%ng Lecture 4 -  April 13, 201743%%HIGHLIGHT%% ==Another example== %%POSTFIX%%:[local gradient] x [upstream gr*
>%%LINK%%[[#^g1jffngsl5f|show annotation]]
>%%COMMENT%%
>For multiplication of multiple inputs, the local gradient with respect to each input is (the product) of the other (or others) input. So back propagation through this node is kind of like a reciprocal scaler
>%%TAGS%%
>
^g1jffngsl5f


>%%
>```annotation-json
>{"created":"2024-12-24T08:28:37.596Z","text":"* One of the advantages of computational graph is that we can control the granularity of the nodes. if sigmoid (or relu) is seen as primitive/simple we can define its forward/backward rules.\n* In particular for sigmoid gate, the backward rule turns out quite elegant, where we don't even need the forward input or complex functions","updated":"2024-12-24T08:28:37.596Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":5786,"end":5802},{"type":"TextQuoteSelector","exact":"sigmoid function","prefix":" -  April 13, 2017sigmoid gate45","suffix":"(0.73) * (1 - 0.73) = 0.2Fei-Fei"}]}]}
>```
>%%
>*%%PREFIX%%-  April 13, 2017sigmoid gate45%%HIGHLIGHT%% ==sigmoid function== %%POSTFIX%%(0.73) * (1 - 0.73) = 0.2Fei-Fei*
>%%LINK%%[[#^oeh9e72ihai|show annotation]]
>%%COMMENT%%
>* One of the advantages of computational graph is that we can control the granularity of the nodes. if sigmoid (or relu) is seen as primitive/simple we can define its forward/backward rules.
>* In particular for sigmoid gate, the backward rule turns out quite elegant, where we don't even need the forward input or complex functions
>%%TAGS%%
>
^oeh9e72ihai


>%%
>```annotation-json
>{"created":"2024-12-24T08:47:03.809Z","text":"The partial derivative of a sum with respect to its terms is 1, the add gate distribute **the same gradient** back to previous node/variables","updated":"2024-12-24T08:47:03.809Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":6185,"end":6205},{"type":"TextQuoteSelector","exact":"gradient distributor","prefix":" 4 -  April 13, 201748add gate: ","suffix":"Patterns in backward flowmax gat"}]}]}
>```
>%%
>*%%PREFIX%%4 -  April 13, 201748add gate:%%HIGHLIGHT%% ==gradient distributor== %%POSTFIX%%Patterns in backward flowmax gat*
>%%LINK%%[[#^n12k6r6029s|show annotation]]
>%%COMMENT%%
>The partial derivative of a sum with respect to its terms is 1, the add gate distribute **the same gradient** back to previous node/variables
>%%TAGS%%
>
^n12k6r6029s


>%%
>```annotation-json
>{"created":"2024-12-24T08:48:52.278Z","text":"<iframe src=\"https://www.desmos.com/calculator/p8vp20pjg3?embed\" width=\"367\" height=\"367\" style=\"border: 1px solid #ccc\" frameborder=0></iframe>\n\nThe partial derivative of the function $f(x,y)=max(x,y)$ is\n$$\\frac{\\partial}{\\partial x} max(x,y)=\\begin{cases}\n1 \\text{ if } x > y \\\\\n0 \\text{ otherwise }\n\\end{cases}$$\n* So if $x>y$ the exact upstream gradient goes to x (local gradient 1) while gradient with respect to y is diminishes (local gradient 0) and vice versa.\n* This means that the gradient goes to the higher input variables, which makes for a **gradient router**","updated":"2024-12-24T08:48:52.278Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":6392,"end":6407},{"type":"TextQuoteSelector","exact":"gradient router","prefix":"terns in backward flowmax gate: ","suffix":"Q: What is a mul gate? Fei-Fei L"}]}]}
>```
>%%
>*%%PREFIX%%terns in backward flowmax gate:%%HIGHLIGHT%% ==gradient router== %%POSTFIX%%Q: What is a mul gate? Fei-Fei L*
>%%LINK%%[[#^i9wbgxio0o|show annotation]]
>%%COMMENT%%
><iframe src="https://www.desmos.com/calculator/p8vp20pjg3?embed" width="367" height="367" style="border: 1px solid #ccc" frameborder=0></iframe>
>
>The partial derivative of the function $f(x,y)=max(x,y)$ is
>$$\frac{\partial}{\partial x} max(x,y)=\begin{cases}
>1 \text{ if } x > y \\
>0 \text{ otherwise }
>\end{cases}$$
>* So if $x>y$ the exact upstream gradient goes to x (local gradient 1) while gradient with respect to y is diminishes (local gradient 0) and vice versa.
>* This means that the gradient goes to the higher input variables, which makes for a **gradient router**
>%%TAGS%%
>
^i9wbgxio0o


>%%
>```annotation-json
>{"created":"2024-12-24T09:04:03.157Z","text":"The partial derivative of product with respect to its term is the product of the remaining terms, so it acts like a switcher-scaler","updated":"2024-12-24T09:04:03.157Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":6592,"end":6609},{"type":"TextQuoteSelector","exact":"gradient switcher","prefix":" gate: gradient routermul gate: ","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}]}
>```
>%%
>*%%PREFIX%%gate: gradient routermul gate:%%HIGHLIGHT%% ==gradient switcher== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^muy06v14nmt|show annotation]]
>%%COMMENT%%
>The partial derivative of product with respect to its term is the product of the remaining terms, so it acts like a switcher-scaler
>%%TAGS%%
>
^muy06v14nmt


>%%
>```annotation-json
>{"text":"Sometimes, one variable can contribute to multiple intermediate variables that still eventually contribute to the final function.\n**Note: didn't quite get that**","target":[{"source":"vault:/Machine Learning/cs231n_2017_lecture4.pdf","selector":[{"type":"TextPositionSelector","start":6692,"end":6707},{"type":"TextQuoteSelector","exact":"add at branches","prefix":"4 -  April 13, 201751+Gradients","suffix":"Fei-Fei Li & Justin Johnson & Se"}]}],"created":"2024-12-24T09:13:47.083Z","updated":"2024-12-24T09:13:47.083Z","document":{"title":"cs231n_2017_lecture4.pdf","link":[{"href":"urn:x-pdf:f46c48c478abb8633f0dbe99fd9002f3"},{"href":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}],"documentFingerprint":"f46c48c478abb8633f0dbe99fd9002f3"},"uri":"vault:/Machine Learning/cs231n_2017_lecture4.pdf"}
>```
>%%
>*%%PREFIX%%4 -  April 13, 201751+Gradients%%HIGHLIGHT%% ==add at branches== %%POSTFIX%%Fei-Fei Li & Justin Johnson & Se*
>%%LINK%%[[#^8w9um422p5g|show annotation]]
>%%COMMENT%%
>Sometimes, one variable can contribute to multiple intermediate variables that still eventually contribute to the final function.
>**Note: didn't quite get that**
>%%TAGS%%
>
^8w9um422p5g
