# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p08-02_04_选择学习率--BV1KcPQzEEQK_p8-

Your learning algorithm will run much better with an appropriate choice of learning rate if it's too small。

 it would run very slowly， and if it's too large， it may not even converge。

 Let's take a look at how you can choose a good learning rate for your model concretely if you plot the cost for a number of iterations and notice that the cost sometimes goes up and sometimes goes down。

 you should take that as a clear sign that gradient in descent is not working properly。

 This could mean that there's a bugna code or sometimes it could mean that your learning rate is too large。

 So heres an illustration of what might be happening。



![](img/d6dd8ea7e76d0843dc787fdf4bafba0a_1.png)

Here the vertical axis is a cost function J， and the horizontal axis represents a parameter like maybe w1。

And if the learning rate is too big， then if you start off here。

 your update step may overshoot the minimum and end up here。

 and in the next update step here you're gain overshooting so you end up here and so on。

 and that's why the cost can sometimes go up instead of decreasing。To fix this。

 you can use a smaller learning rate， so then your updates may start here and go down a little bit and down a bit and will hopefully consistently decrease until it reaches the global minimum。

Sometimes you may see that the cost consistently increases after each iteration like this curve here。

 this is also likely due to a learning rate that is too large and it could be addressed by choosing a smaller learning rate。

But learning rays like this could also be a sign of a possible bcony code。 For example。

 if I wrote my code so that w1 gets updated as w1 plus alpha times as derivative term。

 this could result in a cost consistently increasing at each iteration and this is because adding the derivative term moves your cost J further from the global minimum instead of closera so remember you want to use a minus sign。

 so the code should be updated W1 updated by w1 minus alpha times the derivative term。

One debugging tip for a correct implementation of gradient descent is that with a small enough learning rate。

 the cost function should decrease on every single iteration。So if gradient descent isn't working。

 one thing I will often do， and I hope you find this tip useful too。

 one thing I'll often do is just set alpha to be a very。

 very small number and see if that causes the cost to decrease on every iteration。

If even with alpha set to a very small number， J doesn't decrease on every single duration。

 but instead sometimes increases， then that usually means there's a bug somewhere in the coat。

Note that setting alpha to be really， really small is meant here as a debugging step， and a very。

 very small value of alpha is not going to be the most efficient choice for actually training your learning algorithm。

One important trade off is that if your learning rate is too small。

 then gradient interscent can take a lot of iterations to converge。

So when I am running gradient in descent， I will usually try a range of values for the learning rate alpha。

 so I might start by trying a learning rate of 0。001。

 and I might also try a learning rate as's 10 times as large， say 0。01 and 0。1 and so on。

And for each choice of alpha， you might run gradient descent just for a handful of iterations and plot the co function J as a function of the number of iterations。

And after trying a few different values， you might then pick the value of alpha that seems to decrease the learning rate rapidly。

 but also consistently。In fact， what I actually do is try a range of values like this。

 after trying 0。001， I'll then increase the learning rate 3fo to 0。003 and after that I'll try 0。01。

Which is again， about3 times as large as 0。003， so these are roughly trying out gradient into descent with each value of alpha being roughly three times bigger than the previous value。

So what I'll do is try a range of values until I found a value that's too small and then also make sure I found a value that's too large and I'll slowly try to pick the largest possible learning rate or just something slightly smaller than the largest reasonable value that I found and when I do that it usually gives me a good learning rate for my model。

So I hope this technique too will be useful for you to choose a good learning rate for your implementation of grade and descent。

Then the upcoming optional lab。You can also take a look at how feature scaling is done in code and also see how different choices of the learning rate alpha can lead to either better or worse training of your model I hope you have fun playing with the value of alpha and seeing the outcomes of different choices of alpha so please take a look and run the code in the optional lab to gain a deeper intuition of our feature scaling as well as the learning rate alpha。



![](img/d6dd8ea7e76d0843dc787fdf4bafba0a_3.png)

Choosing learning rates is an important part of training many learning algorithms。

 and I hope that this video gives you intuition about different choices and how to pick a good value for Alpha。

Now there are a couple more ideas they can use to make multiple linear regression much more powerful。

 and that is choosing custom features which will also allow you to fit curves。

 not just a straight line to your data， let's take a look at that in the next video。

After supervised learning， the most widely used form of machine learning is unsupervised learning。

 let's take a look at what that means。

![](img/d6dd8ea7e76d0843dc787fdf4bafba0a_5.png)

We've talked about supervised learning and this video is about unsupervised learning。

 but don't let the name unsupervised for you unsupervised learning is I think just as super as supervised learning。

When we're looking at supervised learning in the loss video， recall that looks something like this。

 in the case of a classification problem， each example was associated with an output label Y。

 such as benign or malignant designated by the Os and crosses。In unsupervised learning。

 we're given data that isn't associated with any output labels Y。

Say you're given data on patients and their tumor size and the patient's age。

 but not whether the tumor was benign or malignant。So the data looks like this on the right。

We not asked to diagnose whether the tumor。Is benign or malignant？

Because we're not given any labels Y in the data set。 Instead。

 our job is to find some structure or some pattern or just find something interesting in the data。

 This is unsupervised learning。 We call it unsupervised because we're not trying to supervise the algorithm room to give some quote right answer for every input。

Instead， we asked the algorithm to figure out all by itself what's interesting or what patterns or structures there might be in this data。

With this particular data， an unsupervised learning algorithm might decide that the data can be assigned to two different groups or two different clusters。

And so it might decide that there's one cluster。What group over here？😮。

And there's another cluster or group over here。This is a particular type of unsupervised learning called a clustering algorithm because it places the unlabeled data into different clusters。

And this turns out to be used in many applications。For example， clustering is used in Google news。

 What Google News does is every day it goes and looks at hundreds of thousands of news articles on the internet and groups related stories together。

 For example， heres a sample from Google news where the headline of the top article is giant panda gives birth to real twin Cus at Japan's older zoo。

 This article had actually caught my eye because my daughter loves pandas and so their lot of stuff panda toys and watching of Pada videos in my house。

 And looking at this you might notice that below this are other related articles。



![](img/d6dd8ea7e76d0843dc787fdf4bafba0a_7.png)

Maybe from the headlines alone， you can start to guess what clustering might be doing。

Notice that the wordpada appears here。Here， here， here and here。

And notice that the wordT also appears in all five articles。

And the word zoo also appears in all of these articles。

So the clustering algorithm is finding articles， all of all the hundreds of thousands of news articles on the internet that day。

Finding the articles that mention similar words and grouping them into clusters。Now。

 what's cool is that this clustering algorithm figures out on his own。

 which words suggest that certain articles are in the same group。

 What I mean is there isn't an employee at Google News who is telling the algorithm to find articles of the word panther and twins and zoo to put them into the same cluster。

 The news topics change every day。 And there are so many news stories。

 It just isn't feasible to people doing this every single day for all the topics the news covers。

 Instead， the algorithm has to figure out on its own without supervision what are the clusters of news articles today。

😊，So that's why this clustering algorithm is a type of unsupervised learning algorithm。



![](img/d6dd8ea7e76d0843dc787fdf4bafba0a_9.png)

Let's look at the second example of unsupervised learning applied to clustering genetic or DNA data。

This image shows a picture of DNA microarray data。These look like tiny grids of a spreadsheet and each tiny column represents the genetic or DNA activity of one person So for example。

 this entire column here is from one person's DNA and this other column is of another person each row represents a particular gene so just as an example。

 perhaps this row here might represent a gene that affects eye color。

Or this row here is a gene that affects how tall someone is。

Researchers have even found a genetic link to whether someone dislikes certain vegetables。

 such as broccoli or Brussels spouss or asparagus。So next time someone asks you。

 why didn't you finish a salad， you can tell them， oh， maybe it's genetic。For DNA microarrays。

 the idea is to measure how much certain genes are expressed for each individual person。

 so these colors， red， green， gray， and so on show the degree to which different individuals do or do not have a specific gene a。

And what you can do is then run a clustering algorithm to group individuals into different categories or different types of people。

 like maybe these individuals are grouped together， and let's just call this type1。

And these people are grouped into type two， and these people are grouped。As type3。

 this is unsupervised learning because we're not telling the algorithm in advance that there is a type 1 person with certain characteristics or a type 2 person with certain characteristics instead what we're saying is here's a bunch of data I don't know where the different types of people are。

 but can you automatically find structure into data and automatically figure out whether the major types of individuals since we're not giving the algorithm the right answer for the examples in advance。

 this is unsupervised learning。

![](img/d6dd8ea7e76d0843dc787fdf4bafba0a_11.png)

Here's a third example。Many companies have huge databases of customer information。Given this data。

 can you automatically group your customers into different market segments so that you can more efficiently serve your customers？

Conretely， the Deep learningning AI team did some research to better understand the deep learningning AI community and why different individuals take these classes。

 subscribe to the batchch weekly newsletter， or attend our P AI events。

Let's visualize the deep learning AI community as this collection of people running clustering that is market segmentation。

Found a few distinct groups of individuals。One group's primary motivation is seeking knowledge to grow their skills Perhaps this is you and so that's great a second group's primary motivation is looking for a way to develop their career。

 maybe you want to get a promotion or a new job or makes on career progression if this describes you that's great too and yet another group wants to stay updated on how AI impacts their field of work。

Perhaps this is you That's straight too This is a cluster that our team use to try to better serve our community as we're trying to figure out whether are the major categories of learners in the deep and Dian community。

So if any of these is your top motivation for learning。

 that's straight and I hope I'll be able to help you on your journey。

 or in case this is you and you want something totally different than the other three categories。

 that's fine too and I want you to know I love you all the same。



![](img/d6dd8ea7e76d0843dc787fdf4bafba0a_13.png)

So to summarize a clustering algorithm， which is type of unsupervised learning algorithm。

 takes data without labels and tries to automatically group them into clusters。

 and so maybe the next time you see or think of a panda， maybe you think of clustering as well。

And besides clustering， there are other types of unssuitupvised learning as well。

 let's go on to the next video to take a look at some other types of unsupvised learning algorithms。

