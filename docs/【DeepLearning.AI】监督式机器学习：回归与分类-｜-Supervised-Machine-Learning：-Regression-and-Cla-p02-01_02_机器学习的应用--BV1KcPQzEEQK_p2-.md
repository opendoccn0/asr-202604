# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p02-01_02_机器学习的应用--BV1KcPQzEEQK_p2-

In this class， you learn about the state of the art and also practice implementing machine learning algorithms yourself。

You learn about the most important machine learning algorithms。

 some of which are exactly what's being used in large AI or large tech companies today。

 and you get a sense of what is the state of the art in AI？Beyond learning the algorithms though。

 in this class， you also learn all the important practical tips and tricks for making them perform well。

 and you get to implement them and see how they work for yourself。

So why is machine learning so widely we use today？Machine learning had grown up as a subfield of AI or artificial intelligence We wanted to build intelligent machines and it turns out that there are a few basic things they could program a machine to do。

 such as how to find the shortest path from A to B like in your GPS， but for the most part。

 we just did not know how to write an explicit program to do many of the more interesting things such as performform web search。

 recognize human speech， diagnose diseases from X rays or build a self-driving car。

The only way we knew how to do these things was to have a machine learn to do it by itself。For me。

 when I founded and was leading the Google Brain team， I worked on problems like speech recognition。

 computer vision for Google Maps Streetview images and advertising， or leading AI by do。

 I worked on everything from AI for augmented reality to combating payment fraud to leading a self-driving car team。

Most recently， at landing AI， AI funder at Stanford University helping been going to work on AI applications in manufacturing。

 large scale agriculture， healthcare， e-commerce， and other problems。Today。

 there are hundreds of thousands， perhaps millions of people working on machine learning applicationss that could tell you still stories about their work with machine learning。

When you've learned these skills， I hope that you too will find it great fun to dabble in exciting different applications and maybe even different industries。

In fact， I find it hard to think of any industry that machine learning is unlikely to touch in a significant way now in the near future。

Looking even further into the future， many people， including me。

 are excited about the AI dream of someday building machines as intelligent as your me。

This is sometimes called artificial general intelligence or AGI。

I think AGI has been overhyped and was still a long way away from that go。

 I don't know if it'll take 50 years or 500 years or longer to get there。

 but most AI researchers believe that the best way to get closer to what that go is by using learning algorithms。

 maybe ones that take some inspiration from how the human brain works。

 You also hear little more about this quest for AGI later in this course。

 According to a study by McKinsey， AI and machine learning is estimated to create an additional $13 trillion of value annually by the year 2030。

Even though machine learning is already creating tremendous amounts of value in the software industry。

I think there could be even vastly greater value that is yet to be created outside the software industry in sectors such as retail。

 travel， transportation， automotive， materials， manufacturing， and so on。

Because of the massive untapped opportunities across so many different sectors， today。

 there is a vast， unfulfilled demand for this skill set。

That's why this is such a great time to be learning about machine learning。

If you find machine learning applications exciting。

 I hope you stick with me through this course I can almost guarantee that you find mastering these skills worthwhile in the next video we'll look at the more formal definition of what is machine learning。

And we'll begin to talk about the main types of machine learning problems and algorithms。

 you pick up some of the main machine learning terminology and start to get a sense of what are the different algorithms and when each one might be appropriate。

So let's go on to the next video。Let's talk about legacyacy regression。

 which is probably the single most widely used classification algorithm in the world。

 this is something that I use all the time in my work。



![](img/5ad831751efb96cb77ae60d3417ae16d_1.png)

Let's continue with the example of classifying whether a tumor is malignant。

Whereas before we're going to use the label 1， or yes。

 the positive class to represent malignant tumors and zero or no negative examples to represent benign tumors。

Here's a graph of the data where the horizontal axis is the tumor size。

And the vertical axis takes on only values of0 and1 because it's a classification problem。

You saw in the last video that linear regression is not a good algorithm for this problem。

In contrast， what logistic regression will end up doing is fit a curve that looks like this。

A sort of S shaped curve to this data set。And so for this example。

 if a patient comes in with a tumor of this size， which I'm showing on the X axis。

Then the a will output 0。7， suggesting that it is closer or maybe more likely to be malignant and benign。

We'll say more later what 0。7 actually means in this context。But the output label Y is never 0。

7 is only ever0 or1。To build up to the logistic regression algorithm。

 there's an important mathematical function I'd like to describe。

 which is called the sigmoid function， sometimes also referred to as the logistic function。

The sigmoid function looks like this notice that the x axis of the graph on the left and right are different in the graph to the left on the x axis is the tumor size。

 so it's all positive numbers。Whereas in the graph on the right， you have zero down here。

And the horizontal axis takes on both negative and positive values and of label the horizontal axis Z。

 And I'm showing here just a range of negative 3 to plus 3。

So the sigoid function outputs values between0 and 1， and if I use G of z to denote this function。

 then the formula of G of z is equal to1 over 1 plus e to the negative z where here E is a mathematical constant that takes on the value of about 2。

7， and so e to the negative z is that mathematical constant to the power of negative z。

Notice if z were really big， say 100。E to the negative z is e to the negative 100， which is a tiny。

 tiny number。So this ends up being one over one plus a tiny little number。

And so the denominator will be basically very， very close to1， which is why when z is large， G of z。

 that is a sigoid function of z is going to be very close to1。And conversely。

 you can also check for yourself that when Z is a very large negative number。

 then G of z becomes one over a giant number， which is why G of z is very close to0。

So that's why the sig Y function has this shape where it starts very close to zero and slowly builds up or grows to the value of one。

Also， in the sig y function， when z is equal to0， then e to the negative z is e to the negative0。

 which is equal to1。And so， G O Z is equal to。1 over 1 plus1， which is 0。5。

 so that's why it passes the vertical axis at 0。5。Now let's use this to build up to the logistic regression algorithm。

We're going to do this in two steps。In the first step。

 I hope you remember that a straight line function， like a linear regression function。

 can be defined as W dot product of x plus B。So let's store this value in a variable。

 which I'm going to call Z， and this will turn out to be the same Z as the one you saw on the previous slide。

 but we'll get to that in a minute。The next step then is to take this value of z and pass it to the sigmoid function。

 also called the logistic function G。So now G of Z。

Then opens a value computed far' this formula1 over1 plus e to negative z that's going to be between0 and1。

When you take these two equations and put them together。

 they then give you the logistic regression model F of x。Which is equal to G of W X plus B。

 or equivalently G of z。Which is equal to this formula over here。

So this is the logistic regression model and what it does is it inputs a feature or set of features X and it outputs a number between0 and1。

Next， let's take a look at how to interpret the output of logistic regression。

We'll return to the tumor classification example。The way Id encourage you to think of logistic regressions output is to think of it as outputting the probability that the class or the label Y will be equal to one。

 given a certain input X。So， for example。In this application where x is the tu size and y is either01。

If you have a patient come in and she has a tumor of a certain size x， and if based on this input X。

 the model outputs 0。7。Then what that means is that the model is predicting or the model thinks there's a 70% chance that the true label Y would be equal to one for this patient。

In other words， the model is telling us that it thinks the patient has a 70% chance of their tumor turning out to be malignant。

Now， let me ask you a question。See if you can get this right。

We know that y has to be either zero or1， so if y has a 70% chance of being one。

 what is the chance that it is zero？So why has got to be either 01 and thus the probability of it being zero or1？

These two numbers have to add up to one or to 100% chance。

So that's why if the chance of y being 1 is 0。7 or 70% chance。

 then the chance of it being  zero has got to be 0。3 or 30% chance。

If someday you read research papers or blog posts about logistic regression。

 sometimes you see this notation that f of x is equal to p of y equals1。

Given the input features X and with parameters W and B。

What the semicolon here is used to denote is just that W and B are parameters that affect this computation of what is the probability of y being equal 1 given the input feature X for the purpose of this class。

 don't worry too much about what does vertical line and what does semicolon mean you don't need to remember of follow any of this mathematical notation for this class。

 I'm mentioning this only because you may see this in other places。



![](img/5ad831751efb96cb77ae60d3417ae16d_3.png)

In the optional lab that follows this video， you also get to see how the Sigmoid function is implemented in code。

You can see a plot that uses a sigmoid function so as to do better on the classification tasks that you saw in the previous optional lab。

 remember that the code will be provided to you so you just have to run it。

I hope you take a look and get familiar with the code。



![](img/5ad831751efb96cb77ae60d3417ae16d_5.png)

So congrats on getting here， you now know what is the logistic regression model as well as the mathematical formula that defines logistic regression。

For a long time， a lot of internet advertising was actually driven by basically a slight variation of logistic regression。

 this was very lucrative for some large companies and this was basically the algorithm that decided what ad was shown to you and many others on some large websites。

Now there's even more to learn about this algorithm in the next video we'll take a look at the details of logistic regression。

 we'll look at some visualizations and also examine something called the decision boundary。

This will give you a few different ways to map the numbers that this model outputs such as 0。3 or 0。

7 or 0。65 to a prediction of whether y is actually 0 or1 so let's go to the next video to learn more about logistic regression。

In this video you see a very useful idea called vectorization when you're implementing a learning algorithm。

 using vectorization will both make your code shorter and also make it run much more efficiently。



![](img/5ad831751efb96cb77ae60d3417ae16d_7.png)

Learning how to write vectorized code will allow you to also take advantage of modern numerical linear algebra libraries。

 as well as maybe even GPU hardware that stands for a graphics processor unit This is hardware originally designed to speed up computer graphics in your computer but it turns out can be used when you write vectorized code to also help you execute your code much more quickly let's look at a concrete example of what vectorization means。

Here's an example of parameters W and b， where w is a vector with three numbers。

 and you also have a vector of features x with also three numbers， so here n is equal to 3。

So notice that in linear algebra， the index or the counting starts from1。

 and so the first value is subed w1 and x1。In Python code。

 you can define these variables WB and X using arrays like this here I'm actually using a numerical linear algebra library in Python called nuumPy。

 which is by far the most widely used numerical linear algebra library in Python and in machine learning。

Because in Python， the indexing of a array or counting in a race starts from0。

 you would access the first value of w using w square bracket0。

 the second value using W square bracket 1 and the third using W square bracket 2。

 so the indexing here goes from 0，1 to 2 rather than12 to3。

Similarly to access individual features of x， you would use x0， x1 and x2。

 many programming languages， including Python start counting from zero rather than 1。

Now let's look at an implementation without vectorization for computing the model's prediction in code it will look like this。

 you take each parameter W and multiply it by its associated feature。

Now you could write your code like this， but what if n isn' in3 but instead n is 100 or 100。

000 is both inefficient for you to code and inefficient for your computer to compute。

So here's another way， still without using vectorization but using a full loop。In math。

 you can use a summation operator to add all the products of WJ and X J for J equals1 through N。

Then outside the summation， you add B at the end。So the summation goes from J equals 1 up to and including n for n equals 3 J therefore goes from 12 to3 in code you can initialize f to0。

Then for J in range from0 to n this actually makes j go from0 to n minus1， so from 01 to2。

 you can then add to F the product of Wj times Xj Finally outside the for loop you add B noticeice that in Python the range 0 to n means that j goes from 0 all the way to n minus1 and does not include NSL。

And more commonly， this is written range n in Python。

 but in this video I added a zero here just to emphasize that it starts from zero。

While this implementation is a bit better than the first one。

 it still doesn't use factorization and isn't that efficient。

Now let's look at how you can do this using vectorization。

This is the math expression of the function F， which is the dot products of W and X+ B。

And now you can implement this with a single line of code by computing FP equals NP dot dot。

 I said dot dot because the first dot is the period and the second dot is the function or the method called DOT。

But is F equals NP dot dot W comma X。And this implements。

The mathematical dot products between the vectors W and X。 And then finally。

 you can add B to it at the end。Thismpy dot function is a vectorized implementation of the dot product operation between two vectors。

 and especially when n is large， this will run much faster than the two previous code examples。

I want to emphasize that vectorization actually has two distinct benefits First。

 it makes a code shorter， is now just one line of code， isn't that cool， and second。

 it also results in your code running much faster than either of the two previous implementations that did not use vectorization。

And the reason that the vectorized implementation is much faster is behind the scenes the Ny dot function is able to use parallel hardware in your computer。

 and this is true whether you're running this on a normal computer that is on a normal computer CPU or if you are using a GPU。

 a graphics processor unit that's often used to accelerate machine learning jobs。

 and the ability of the Numpy dot function to use parallel hardware makes it much more efficient than the for loop or the sequential calculation that we saw previously。

Now this version is much more practical when in is launch because you are not typing w0 times x0 plus w1 times  x1 plus lots of additional terms like you would have had for the previous version but。

While this saves a lot on the typing， it's still not that computationally efficient because it still doesn't use vectorization。



![](img/5ad831751efb96cb77ae60d3417ae16d_9.png)

So to recap， vectorization makes your code shorter。

 so hopefully easier to write and easier for you or others to read。

 and it also makes it run much faster。But what theres this magic behind vectorization that mixes runs so much faster。

 let's take a look at what your computer is actually doing behind the scenes to make vectorized code runs so much faster。

