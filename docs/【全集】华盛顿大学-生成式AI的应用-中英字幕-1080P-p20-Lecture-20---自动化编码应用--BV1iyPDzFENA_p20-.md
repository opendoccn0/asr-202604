# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p20-Lecture-20---自动化编码应用--BV1iyPDzFENA_p20-

Now we're going to take everything that we've done with chat and chat memory in Lnching and we're going to create。

Kind of an application of all of that。 What we're going to do is create a code generator。

 except there's going to be two bots that are going to work together on it。 So sort of an agent。

 it is going to the first one is going to be the code generator bot。

 The second bot is going to be a reviewer。 So the work back and forth until they both agree that the code is in a really good form。

So let's have a look at this， we'll go ahead and we can run this first part of it that has all of the code that we need。



![](img/8f48f74fbe47e1db9bfae6bd08243082_1.png)

Like I mentioned our previous part， this。This is pulling in our chat utility that I created earlier。

 That does。Manaages the memory。Also。Alls you to undo and roll back certain parts of the chat history and regenerate other parts of the chat history。



![](img/8f48f74fbe47e1db9bfae6bd08243082_3.png)

So the coding assistant， there's a variety of constants that you can define in it will see the first ones here。



![](img/8f48f74fbe47e1db9bfae6bd08243082_5.png)

![](img/8f48f74fbe47e1db9bfae6bd08243082_6.png)

1 is just， do you want it to be vervose。 If you have it be vervose。

 it's going to show you the code that it's generating at every single iteration， and this can。

This can take a lot of screen realates， so I leave it off， but if you're debugging it。

 that can be useful。The minimum number of characters that is considered working code as 120。

 anything less than that， we figure something went wrong and we try it again。And then we're going。

 we are going to save the memory of these two。 We don't necessarily need it。

 but we will save it just because we can。

![](img/8f48f74fbe47e1db9bfae6bd08243082_8.png)

And we give it a task。 The task is to provide a traveling salesman solution that uses dynamic programming。

 I'm not going to go into dynamic programming， but the traveling salesman is where you。

You have five or so random cities and you need to visit all of them， what's the optimal path？

That sounds easy， but it's actually deceptively hard and becomes MP hard as you have a large number of cities that you need to visit dynamic programming。

 which has nothing to do with dynamic typing in programming languages like Python。

Is a way that you can。Get at that very complex search space。



![](img/8f48f74fbe47e1db9bfae6bd08243082_10.png)

We give it the。Yeah。The review characteristic just what we are expecting the code to be able to do。

We look for fences。 fences are， when you have。Code generated from a large language model typically it puts like。

Tick tick tick， Python or something in front of it。

 so this is how you actually find it if you're just using chat GBT， you'll never actually see it。



![](img/8f48f74fbe47e1db9bfae6bd08243082_12.png)

![](img/8f48f74fbe47e1db9bfae6bd08243082_13.png)

Then we have some helper functions。 We have a function that extracts the code using the fences。

 but it's usually ill'll put some description and other things around。

The code before it actually just gives you the code。



![](img/8f48f74fbe47e1db9bfae6bd08243082_15.png)

![](img/8f48f74fbe47e1db9bfae6bd08243082_16.png)

And then we need to orchestrate the loop。So this is going to run a loop up to， I think。

 five or so times， and what we're going to do first is generate code。For that task。

 and we're going to ask the reviewer if the code's any good。

 if the reviewer gives might give you a whole list of things to change。

 and then the generator is going to work on those。

![](img/8f48f74fbe47e1db9bfae6bd08243082_18.png)

And the loop is here， just we're looping from one to the maximum rounds。



![](img/8f48f74fbe47e1db9bfae6bd08243082_20.png)

And were're basically just calling the generator， calling the reviewer and seeing if it was accepted or if it was not。



![](img/8f48f74fbe47e1db9bfae6bd08243082_22.png)

And now we just build the two agents， so the first agent is the generator and then the second is the reviewer。

 so we have our two agents and then we're able to run it。



![](img/8f48f74fbe47e1db9bfae6bd08243082_24.png)

![](img/8f48f74fbe47e1db9bfae6bd08243082_25.png)

![](img/8f48f74fbe47e1db9bfae6bd08243082_26.png)

And I'll just go ahead and run it we'll jump through this and see the result。

So you can see it is giving the Tlate salesman task， it is now generating the initial code。

It's now beginning the iterations。So the first iteration was rejected， which it usually is。

It gives it several clues as far as what it would like fixed in that。

 and then it'll be in the second iteration。

![](img/8f48f74fbe47e1db9bfae6bd08243082_28.png)

All right， looks like it was successful。Yeah， the second was accepted usually within two or three。

 it， it gets it。 and then it gives you the final code。 So this is our traveling salesman。

codeode produced over two iterations。All right， thank you for watching the video and if this was useful please like and subscribe to the channel。

 thank you very much for watching。

![](img/8f48f74fbe47e1db9bfae6bd08243082_30.png)