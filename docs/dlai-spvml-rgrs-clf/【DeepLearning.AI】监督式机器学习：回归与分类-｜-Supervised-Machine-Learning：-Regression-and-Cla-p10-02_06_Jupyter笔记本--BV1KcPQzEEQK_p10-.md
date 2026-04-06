# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p10-02_06_Jupyter笔记本--BV1KcPQzEEQK_p10-

So far in the videos you've seen supervised learning and unsupervised learning and also examples of both。



![](img/0625060958da5f8d2947a7a4832b8f34_1.png)

For you to more deeply understand these concepts I'd like to invite you in this class to see run and maybe later write codes yourself to implement these concepts the most widely used tool by machine learning and data science practitioners today is the Jupyter notebook This is a default environment that a lot of us use to code up and experiment and try things out and so in this class right here in your web browser you be able to use a Jupyter notebook environment to test out some of these ideas for yourself as well。

This is not some made up， simplified you know environment。 This is the exact same environments。

 the exact same too， the Jupyter notebook that developers are using in mini launch companies right now。

One type of lab that you see throughout this class are optional labs。

 which are once you can open and run one line at a time with usually not needing to write any code yourself。

So optional labs are designed to be very easy and I can guarantee you will get four marks for every single one of them because there are no marks。

All you need to do is open it up and just run the code we've provided and by reading through and running the code in the optional labs。

 you see how machine learning code runs and。You should be able to complete them you know。

 relatively quickly， just by running it one line at a time from top to bottom。

Optional labs are completely optional， so you don't have to do them at all if you don't want to。

 but I hope you will take a look because running through them will give you a deeper feel。

 give you a little bit more experience with what machine learning algorithms。

 what machine learning code actually looks like。Starting next week。

 there also will be some practice labs which would give you an opportunity to write some of that codes yourself。

But we'll get to that next week。 so don't worry about it for now。

 And I hope you just go through the next optional lab and get through the rest of the content for this week。

 So let's take a look at an example of a notebook。Here's what you see when you go to the first optional lab。

 feel free to scroll up and down and browse and mouse over the different menus and take a look at the different options here。

You might notice that there are two types of these blocks also called cells in the notebook。

And there are two types of cells。One is what's called a mockdown cell。

 which means basically a bunch of texts。 So here you can actually edit the text if you don't like the text that we wrote。

But this is text that describes the code。Then there's a second type of block or cell。

 which looks like this， which is a cold cell。So here we've already provided the code and if you want to run this code cell。

 hitting shift enter will run the code in this code cell。Oh and by the way。

 if you click on a markdown cell， so showing all this formatting。

 go ahead and hit shift enter on your keyboard as well。

 and that will also convert it back to this nicely formatted text。

This optional lab shows some common Python code， so you can go ahead and run this afterwards in your own Jupyter notebook。

When you jump into this notebook yourself， what I'd like you to do is select the sales and hit shift enter。

 well read through the code， see if it makes sense， you know。

 try to make a prediction about what you think this code will do and then hit shift enter。

And then see what the code actually does and if you feel like it。

 feel free to go in and edit the code， you know， change the code and then run it and see what happens。

And if you haven't played in a Jupiter notebook environment before。

 I hope you become more familiar with Python in a Jupiter notebook。

 I spend a lot of hours playing around in Jupiter notebooks。 And so I hope youll have fun with them。

 too。 And after that， I look forward to seeing you in the next video。

 Where we'll take the supervised learning problem and start to flesh out our first supervised learning algorithm。

 I hope they'll be fun， too and look forward to seeing you there。😊。



![](img/0625060958da5f8d2947a7a4832b8f34_3.png)

So far we've just been fitting straight lines to our data let's take the ideas of multiple linear regression and feature engineering to come up with a new algorithm called polynomial regression。

 which let you fit curves non- nonlinear functions to your data let's say you have a housing data set that looks like this where feature x is the size in square feet。

 It doesn't look like a straight line fits this data set very well。

 so maybe you want to fit the curve， maybe a quadratic function to the data like this which includes a size x and also x squared which is the size raised to the power of two and maybe that'll give you a better fit to the data。



![](img/0625060958da5f8d2947a7a4832b8f34_5.png)

But then you may decide that your quadratic model doesn't really make sense because the quadratic function eventually comes back down and well we wouldn't really expect housing prices to go down when the size increases right because houses seem like they should usually cost more。

So then you may choose a cubic function where we now have not only x squared but x cubed。

So maybe this model produces this curve here， which is a somewhat better fit to the data because the size does eventually come back up as the size increases。

These are above examples are polynomial regression because you took your original feature X and raised it to the power of2 or3 or any other power。

 and in the case of the cubic function， the first feature is the size。

 the second feature is a size squared and the third feature is the size cubed。

I just want to point out one more thing， which is that if you create features that are these powers like the square of the original features like this。

 then feature scaling becomes increasingly important。

 So if the size of the house ranges from say one to 1000 square feet。

 then the second feature which is the size squared would range from one to a million。

 and the third feature which is size cubed， ranges from one to a billion。

 So these two features x squared and x cubed， take on very different ranges of values compared to the original feature X and if you're using gradient in descent is important to apply feature scaling to get your features into comparable ranges of values。

Finally， here's one last example of how you really have a wide range of choices or features to use another feasible alternative to taking the size squared and size cubed is to say use the square root of x。

 so your model may look like w1 times x plus w2 times the square root of x plus B。

The square root function looks like this and it becomes a bit less steep as X increases。

 but it doesn't ever completely flatten out and it certainly never ever comes back down。

So this would be another choice of features that might work well for this data sets as well。

So you may ask yourself， how do I decide what features to use Later in the second course into the specialization you see how you can choose different features and different models that include or don't include these features and you have a process for measuring how well these different models perform to help you decide which features include or not include。

For now， I just want you to be aware that you have a choice in what features you use and by using feature engineering and polynomial functions。

 you can potentially get a much better model for your data。



![](img/0625060958da5f8d2947a7a4832b8f34_7.png)

In the optional lab that follows this video， you will see some code that implements polynomial regression using features like x。

 squared and X cubed， so please take a look and run the code and see how it works。

There's also another optional lab after that one that shows how to use a popular open source toolkit that implements linear regression。



![](img/0625060958da5f8d2947a7a4832b8f34_9.png)

PsyedLearn is a very widely used open source machine learning library that is used by many practitioners in many of the top AI internet machine learning companies in the world。



![](img/0625060958da5f8d2947a7a4832b8f34_11.png)

So if either now or in the future you're using machine learning in your job。

 there's a very good chance you'll be using tools like PsyLn to train your models。

And so working through that optional lab will give you a chance to not only better understand linear regression。

 but also see how this can be done in just a few lines of code using a library like PsyitEn。



![](img/0625060958da5f8d2947a7a4832b8f34_13.png)

For you to have a solid understanding of these algorithms and be able to apply them。

 I do think it's important that you know how to implement linear regression yourself and not just call some psycho learn function that is a black box。

But PsyLn also has an important role in the way machine learning is done in practice today。

So we're just about at the end of this week congratulations on finishing all of this week's videos。

 please do take a look at the practice quizzes and also the practice lab which I hope will let you try out and practice ideas that we've discussed in this week's practice lab you implement linear regression I hope you have a lot of fun getting this learning algorithm to work for yourself。

😊，Best of luck with that， and I also look forward to seeing you in next week's videos where we'll go beyond regression that is predicting numbers to talk about our first classification algorithm。

 which can predict categories， I'll see you next week。

