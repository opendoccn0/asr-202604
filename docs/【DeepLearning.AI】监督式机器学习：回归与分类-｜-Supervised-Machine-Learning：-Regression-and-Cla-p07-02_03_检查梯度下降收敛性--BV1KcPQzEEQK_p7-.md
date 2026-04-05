# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p07-02_03_检查梯度下降收敛性--BV1KcPQzEEQK_p7-

When running gradientian descent， how can you tell if it is converging。

 that is whether it's helping you to find parameters close to the global minimum of the cost function？



![](img/73498d665a39869ad96e670ab5a693f4_1.png)

By learning to recognize what a well- runningning implementation of gradient descent looks like。

 we will also in a later video be better able to choose the good learning rate alpha let's take a look as a reminder here's the gradient descent rule and one of the key choices is the choice of the learning rate alpha。

Here's something that I often do to make sure that gradient descent is working well recall that the job of gradient descent is to find parameters W and B that hopefully minimize the cost function J so what I' often do is plot the cost function J。

 which is calculated on the training set， and app plot the value of J at each iteration of gradient descent。

Remember that each iteration means after each simultaneous update of the parameters W and B。

 so in this plot， the horizontal axis is the number of iterations of gradient descent that you've run so far。

And so you may get a curve that looks like this。Notice that the horizontal axis is the number of iterations of gradient descent and not a parameter like W or B。

 This differs from previous drafts you've seen where the vertical axis was cost J and the horizontal axis was a single parameter like W or B。

This curve is also called a learning curve。Note that there are a few different types of learning curves used in machine learning and you'll see some other the types later in this course as well。

Conretely， if you look at this point on the curve， this means that after you've run gradient in decent for 100 iterations。

 meaning 100 simultaneous updates of the parameters， you have some learned values for W and B。

And if you compute the cost JWB for those values of W and B， the ones you got after 100 iterations。

 you get this value for the cost J that is this point on the vertical x's。

 and this point here corresponds to the value of J for the parameters that you got after 200 iterations of gradient descent。

So looking at this graph helps you to see how your cost J changes after each iteration of gradient descent。

If gradientscent is working properly， then the cost J should decrease after every single iteration if J ever increases after one iteration。

That means either alpha is chosen poorly， and it usually means alpha is too large or there could be a bug in the code。

Another useful thing that this plot can tell you is that if you look at this curve by the time you reach maybe 300 iterations also。

 the cost J is leveling off and is no longer decreasing much and by 400 iterations it looks like the curve has flattened out。

 So this means that gradient descent has more or less converged because the curve is no longer decreasing。

So looking at this learning curve， you can try to spot whether or not gradient descent is converging。

By the way。The number of iterations that gradient descent takes to converge can vary a lot between different applications in one application it may converge after just 30 iterations for a different application。

 it could take 1000 or 100，000 iterations。It turns out to be very difficult to tell in advance how many iterations gradient decent needs to converge。

 which is why you can create a graph like this， a learning curve to try to find out when you can stop training your particular model。

Another way to decide when your model is done training is with an automatic convergence test。

So let's let Epsilon， this here is the Greek alphabet Epsilon。

Thus let epsilon be available representing a small number， such as 0。001 or1 the power of negative 3。

If the cost J decreases by less than this number epson on one iteration。

 then you're likely on this flattened part of the curve that you see on the left and you can declare convergence。

Remember， convergence hopefully indicates that you found parameters W and B that are close to the minimum possible value of J。

I usually find that choosing the right threshold epsilon is pretty difficult。

 so I actually tend to look at grouse like this one on the left rather than rely on automatic convergence tests。

Looking at this all figure can tell you。I'll give you some advanced warning if maybe gradient In descent is not working correctly as well。



![](img/73498d665a39869ad96e670ab5a693f4_3.png)

So you've now seen what the learning curve should look like when gradient descent is running well。

 let's take these insights and in the next video take a look at how to choose an appropriate learning rate。

So supervised learning algorithms learn to predict input to output or X to Y mappings。

 and in the last video you saw that regression algorithms。

 which is a type of supervised learning algorithm， learns to predict numbers out of infinitely many possible numbers。



![](img/73498d665a39869ad96e670ab5a693f4_5.png)

There's a second major type of civilized learning algorithm called a classification in the algorithm。

 let's take a look at what this means。Take breast cancer detection as an example of a classification problem。

 say you're building a machine learning system so that doctors can have a diagnostic tool to detect breast cancer。

 this is important because early detection could potentially save a patient's life。

Using a patient's medical records， your machine learning system tries to figure out if a tumor that is a lump is malignant。

 meaning cancerous or dangerous， or if that tumor， that lump is benign。

 meaning that you know it's just a lump that isn't cancerous and isn't that dangerous。

 some of my friends have actually been working on this specific problem。

So maybe your dataset has tumors of various sizes and these tumors are labeled as either benign。

 which I will designate in this example with a zero or malignant。

 which I'll designate in this example with a one。You can then plot your data on a graph like this where the horizontal axis represents the size of the tumor and the vertical axis takes on only two values。

 0 or1， depending on whether the tumor is benign，0 or malignant1。

One reason that this is different from regression is that we're trying to predict only a small number of possible outputs or categories。

 in this case， two possible outputs，0，1， the nine oldignment。This is different from regression。

 which tries to predict any number out of an infinitely many number of possible numbers。

And so the fact that there are only two possible outputs is what mixes classification。

Because there are only two possible outputs or two possible categories in this example。

 you can also plot this data on a line like this， where now I'm going to use two different symbols to denote the category using a circle and O to denote the benign examples and across to denote the malignant examples and if a new patient walks in for a diagnosis and they have a lump that is this size。

Then the question is， will your system classify this tumor as benign or malignant？

It turns out that in classification problems， you can also have more than two possible output categories。

Maybe a learning algorithm can output multiple types of cancer diagnoses if it turns out to be malignant。

So let's call two different types of cancer type1 and type 2。

 in this case the abra would have three possible output categories it could predict。And by the way。

 in classification， the terms output classes and output categories are often used interchangeably。

 So when I say class or category， when referring to the output， it means the same thing。

So to summarize， classification algorithms predict categories。Calories don't have to be numbers。

 It could be non numeric。 For example， it can predict whether a picture。Is that of a cat or a dog？

And it can predict if a tumorm is benign or malignant。

Categories can also be numbers like 01 or 001 or2， but what makes classification different from regression when you're interpreting the numbers is that classification predicts a small finite limited set of possible output categories such as 01 and2。

 but not all possible numbers in between like 0。5 or 1。7。

In the example of Suvised learning that we've been looking at， we had only one input value。

The size of the tumor。But you can also use more than one input value to predict an output。

Here's an example， instead of just knowing the tumormics。

 say you also have each patient's age in years， your new data set now has two inputs。

 age and tumorma size。Floting this new data， we're going to use circles to show patients whose tumor is arebin and crosses to show the patients with a tumor that was malignant。

So when a new patient comes in， the doctor can measure the patient's tumor size and also record the patient's age。

And so given this， how can we predict if this patient's tumor is benign or malignant？Well。

 given the data set like this， what the learning algorithm might do is find some boundary that separates out the malignant tumors from the benign ones。

So the learning algorithm has to decide how to fit a boundary line to this data。

The boundaryunty line found by the learning algorithm would help the doctor with the diagnosis。

 in this case the tumor is more likely to be benign。From this example。

 we've seen how two inputs the patient's age and tumor size can be used。

In other machine learning problems， often many more input values are required。

 My friends who worked on breast cancer detection use many additional inputs like the thickness of thete clump。

 uniformity of the cell size， uniformity of the cell shape and so on。So to recap。

Supervised learning maps inex to output Y， where the learning algorithm learns from the quote right answers。

The two major types of supervised learning are regression and classification in a regression application like predicting prices of houses。

 the learning algorithm has to predict numbers from infinitely many possible output numbers。

 Where in classification， the learning algorithm has to make a prediction of a category。

 all of a small set of possible outputs。 So you now know what is supervised learning。

 including both regression and classification， I hope you're having fun。



![](img/73498d665a39869ad96e670ab5a693f4_7.png)

Next， there's a second major type of machine learning called unsupervised learning。

 let's go on to the next video to see what that is。

