# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p01-01_01_动机--BV1KcPQzEEQK_p1-

Welcome to the third week of this course By the end of this week you have completed the first course of this specialization。

 so let's jump in。Last week you learned about linear regression which predicts a number this week you learned about classification where your output variable y can take on only one of a small handful of possible values instead of any number in an infinite range of numbers。

It turns out that linear regression is not a good algorithm for classification problems。

 let's take a look at why and this will lead us into a different algorithm called logistic regression。

 which is one of the most popular and most widely used learning algorithms today。

Here are some examples of classification problems recall the example of trying to figure out whether an email is spam。

So the answer you want to output is going to be either a no or a yes。

Another example would be figuring out if an online financial transaction is fraudulent。

Fighting online financial fraud is something I once worked on and it was strangely exhilarating because I knew there were forces out there trying to steal money and my team's job was to stop them。

So the problem is， given a financial transaction， can your learning algorithm figure out is this transaction fraudulent。

 such as was this credit card stolen？Another example we've touched on before was trying to classify a tumor as malignant versus not。

In each of these problems， the variable that you want to predict can only be one of two possible values。

 no or yes， this type of classification problem where there are only two possible outputs is called binary classification where the word binary refers to there being only two possible clauses or two possible categories。

In these problems， I will use the terms class and category relatively interchangeably。

 they mean basically the same thing。By convention， we can refer to these two classes or categories in a few common ways。

We often designate classes as no or yes， or sometimes equivalently false or true。

 or very commonly using the numbers zero or1。Following the common convention in computer science with zero denoting false and one denoting true。

I'm usually going to use the numbers zero and1 to represent the answer why。

 because that will fit in most easily with the types of learning algorithms we want to implement。

But when we talk about it， we'll often say no or yes or false or true as well。

One of the technologies commonly used is to call the false or zero class， the negative class。

 and the true or the one class， the positive class。For example， for spam classification。

 an email that is not spam may be referred to as a negative example because the output to the question of is a spam。

 the output is no or zero。In contrast， an email that is STM might be referred to as a positive training example because the answer to is it STM is yes or true or one？

Typically， negative and positive do not necessarily mean bad versus good or evil versus good。

 it's just that negative and positive examples are used to convey the concepts of absence or zero or false versus a presence or true or one of something you might be looking for。

 such as the absence or presence of the spaminess or the spam property of an email。

 or the absence of presence of fraud activity or absence of presence of malignancy in a tumor。

Between non spam and spam emails， which one you call false or zero and which one you call true or one is a little bit arbitrary。

 Often either choice could work， so different engineer might actually swap around and have the positive class be the presence of a good email or the positive class be the presence of a real financial transaction or a healthy patient。

So how do you build a classification algorithm？Here's the example of a training set for classifying if a tumor is malignant。

 a class 1 positive class， yes class， or benign class0 or negative class。

 I plotted both the tumor size on the horizontal axis as well as the label Y on the vertical axis。

By the way， in week one， when we first talked about classification。

 this is how we previously visualized it on the number line。

 except that now we're calling the classes0 and1 and plotting them on the vertical axis。Now。

 one thing you could try on this training set is to apply the algorithm you already know。

 linear regression and try to fit the straight line to the data。If you do that。

 maybe the straight line looks like this， right， and that's your F of x。

Linear regression predicts not just the values 0 and1。

 but all numbers between0 and1 or even less than zero or greater than one。

But here we want to predict categories。One thing you could try is to pick a threshold of， say， 0。

5 so that if the model outputs a value below 0。5， then you predict y equals 0 or not malignant。

 and if the model outputs the number equal to or greater than 0。5。

 then predict y equals 1 or malignant。Notice that this threshold value of 0。

5 intersects the best fit straight line at this point， so if you draw this vertical line here。

 everything to the left ends up with a prediction of y equals0 and everything on the right ends up with a prediction of y equals 1。

Now， for this particular of data， it looks like linear regression could do something reasonable。

But now let's see what happens if your data has one more training example。

 this one way over here on the right， let's also extend the horizontal axis。

Notice that this trading example shouldn't really change how you classify the data points。

This vertical dividing line that we drew just now still makes sense as the cutoff where tumor is smaller than this should be classified as zero。

 and tumors greater than this should be classified as 1。

But once you've added this extra training exam on the right。

 the best fit line for linear regression will shift over like this。

And if you continue using the threshold of 0。5， you now notice that everything to the left of this point is predicted as zero。

 non malignant， and everything to the right of this point is predicted to be one or malignant。

This isn't what we want。Because adding that example way to the right shouldn't change any of our conclusions about how to classify malignant versus benign tumors。

But if you try to do this with linear regressionggression， adding this one example。

 which feels like it shouldn't be changing anything。

 it ends up with us learning a much worse function for this classification problem。Clearly。

 when a tumor is large， we want the algorithm to classify it as malignant。

So what we just saw was linear regression causes the best bit line when we added one more example to the right。

To shift over and thus the dividing line also called the decision boundary to shift over to the right。

You learn more about the decision boundary in the next video You also learn about an algorithm called logistic regression where the output value of the outcome will always be between0 and1 and the algorithm will avoid these problems that we're seeing on the slide。

 By the way， one thing confusing about the name logistic regression is that even though it has the word regression in it is actually used for classification Don't be confused by the name which was given for historical reasons is actually used to solve binary classification problems where the output label Y is either zero or one。

In the upcoming optional lab， you also get to take a look at what happens when you try to use linear regression for classification。

Sometimes you get lucky and it may work。But often it will not work well。

 which is why I don't use linear regression myself for classification。In the optional lab。

 youll see an interactive plot that attempts to classify between two categories and you hopefully notice how this often doesn't work very well。

 which is okay because that motivates the need for a different model to do classification tasks。

So please check out this optional lab and after that we're going to the next video to look at logistic Ref for classification。

Welcome back in this week we'll learn to make linear regression much faster and much more powerful and by the end of this week you'll be twothirs of the way to finishing this first course let's start by looking at a version of linear regression that look at not just one feature but a lot of different features let's take a look。

😊，In the original version of linear regression。You had a single feature X， the size of the holesse。

And you're able to predict why the price of thehu。So the model was FWB of x equals Wx plus B。But now。

 what if you did not only have the size of the house as a feature with which to try to predict the price。

 but if you also knew the number of bedrooms， the number of floors and the age of the home in years。

 it seems like this would give you a lot more information with which to predict the price？

To introduce a little bit of new notation， we're going to use the variables x Sububscript 1。

 x sububscript 2， x sububscript 3 and X Sub 4 to denote the four features。And for simplicity。

 let's introduce a little bit more notation， we'll write x subscript J。

 or sometimes I'll just say for short x sub J to represent the list of features。

 so here J will go from one through four because we have four features。

I'm going to use lowercase n to denote the total number of features。

 so in this example n is equal to4 as before we'll use x superscript I to denote the if training example。

 so here x superscript I is actually going to be a list of four numbers。

Or sometimes we'll call this a vector。That includes all the features of the I。Training example。

So as a concrete example， x super stripip in parentheses 2 will be a vector of the features for the second training example。

 so it will equal to this 1，4，16， 3，2 and 40。And technically， I'm writing these numbers in a row。

 so sometimes this is called a row vector rather than a column vector。

 but if you don't know what the difference is， don't worry about it。

It's not that important for this purpose。And to refer to a specific feature in the IF training example。

I will write X superscript I subscript J。So for example， x superscript2。

 subscript3 will be the value of the third feature that is the number of flooraws in the second training example。

 and so that's going to be equal to2。Sometimes in order to emphasize that this x2 is not a number。

 but it's actually a list of numbers that is a vector will draw an arrow on top of that。

Just to visually show that is a vector。And over here as well。

But you don't have to draw this arrow in your notation。

You can think of the arrow as an optional signifier that's sometimes used just to emphasize that this is a vector and not a number。

Now that we have multiple features， let's take a look at what a model would look like。Previously。

 this is how we defined the model where x was a single feature， so a single number。

 but now with multiple features， we're going to define it differently。Instead， the model will be。

Fwb of x equals w1 x1 plus w2 x2 plus w3 xb plus w4 x4 plus B。Concretely。

 for housing price prediction， one possible model may be that we estimate the price of the hu as 0。

1 times x1， the size of the house plus 4 times x2， the number of bedrooms plus 10 times x3。

 the number of floors， minus2 times x4， the age of the housing years plus 80。

Let's think a bit about how you might interpret these parameters if the model is trying to predict the price of the house in thousands of dollars。

 you can think of this B equals 80 as saying that the base price of a house starts off at maybe $80。

000， assuming it has no size， no bedrooms， no floor and no age。And you can think of this 0。

1 as saying that maybe for every additional square foot， the price will increase by $0。1。

000 or by $100， because we're saying that for each square foot， the price increases by $0。1。

 you know， times $1，000， which is $100。And maybe for each additional bathroom。

 the price increases by $4，000， and for each additional fall， the price may increase by $10，000。

 and for each additional year of the house's age， the price may decrease by $2。

000 because the parameter is negative2。And in general。If you have N features。

 then the model will look like this。Here again is the definition of the model with N features。

What we're going to do next is introduce a little bit of notation to rewrite this expression in a simpler but equivalent way。

Let's define W as a list of numbers that list the parameters W1。

W2w3 all the way through WN in mathematics， this is called a vector。

 and sometimes to designate that this is a vector， which just means a list of numbers。

 I'm going to draw a little arrow on top。You don't always have to draw this arrow and you can do so or not in your own notation。

 so you can think of this little arrow as just an optional signifier to remind us that this is a vector。

If you've taken the linear algebra class before， you might recognize that this is a row vector as opposed to a column vector。

 but if you don't know what those terms means， you don't need to worry about it next same as before。

 B is a single number not a vector， and so this vector W together with this number B are the parameters of the model。

Let me also write X as a list or a vector， again a row vector that lists all of the features x1， x2。

 x3 up through XN。This is again a vector， so I'm going to add a little arrow up on top。To signify so。

In the notation up on top， we can also add little arrows here and here。

So signify that that W and that x are actually these lists of numbers。There actually these vectors。

So with this notation， the model can now be rewritten more succinctly as F of x equals deed w。

Dot and this dot refers to a dot product from linear algebra of x the vector plus the number B。

So what is this thoughtt product thing？Well， the dot product of two vectors of two lists of numbers。

 W and X。Is computed by。Ting the corresponding pairs of numbers。W1 and x1 multiplying that。

W2 x2 multiplying that， W3， x3， multiplying that all the way up to WN XN， multiplying that。

 and then summing up all of these products。Writing that out。

 this means that the dot products is equal to。W1 x1 plus W2 x2 plus W 3 x3 plus all the way up to W N X N。

And then finally， we add back in the B。On top。And you notice that this gives us exactly the same expression as we had on top。

So the dot traffic notation lets you write the model in a more compact form with fewer characters。

The name for this type of linear regression model with multiple inputfeatures is multiple linear regression。

This is in contrast to Uniivvariary regression， which had just one feature。And by the way。

 you might think this algorithm is called multitheate regression。

 but that term actually refers to something else that we won't be using here。

 so I'm going to refer to this model as multiple linear regression and so that's it for linear regression with multiple features which is also called multiple linear regression in order to implement this there's a really neat trick called vectorization which will make it much simpler to implement this and many other learning algorithms let's go on to the next video to take a look at what is vectorization。

🎼。Groens the machine learning。For this machine learning。

 you probably use it many times a day without even knowing it。

Anytime you want to find out something like how do I make a sushi Road。

 you can do a web search on Google Bing or by do to find out。

 and that works so well because their machine learning software has figured out how to rank web pages。

Or when you upload pictures to Instagram or Snapchat and think to yourself I want my friends so they can see their pictures Well these apps can recognize your friends and your pictures and label them as well that's also machine learning。



![](img/ce03b319579ee1e75bf07bb72d508492_1.png)

Or if you've just finished watching a Star Wars movie on the video streaming surface and you think。

 what other similar movies could I watch？🎼Well the streaming service will likely use machine learning to recommend something that you might like each time you use voice text on your phone to write a text message Hey Andrew。

 how's it going or tell your phone， hey Siri play a song by Rihanor or ask your other phone okay Google show me Indian restaurants near me。



![](img/ce03b319579ee1e75bf07bb72d508492_3.png)

That's also machine learning Each time you receive an email titledCongratulations you've won a million dollars well maybe you're rich congratulations or more likely your email service will probably flag good as spam that too is an application of machine learning。

Beyond consumer applications that you might use， AI is also rapidly making its way into big companies and into industrial applications。

For example， I'm deeply concerned about climate change and I'm glad to see that machine learning is already hoping to optimize wind turbine power generation。

 or in healthcare， is starting to make its way into hospitals to help doctors make accurate diagnoses。

🎼More recently， at landing AI， I've been doing a lot of work putting computer vision into factories to help inspect if something coming off the assembly line has any defects。

🎼That's machine learning is's a science of getting computers to learn without being explicitly programmed。

🎼In this class， you learn about machine learning and get to implement machine learning and code yourself。

🎼Millions of others have taken the earlier version of this course。

 which is a course that led to the founding of Coursera。

 and many learners ended up building exciting machine learning systems or even pursuing very successful careers in AI。

I'm excited that you're on this journey with me welcomee and let's get started。

