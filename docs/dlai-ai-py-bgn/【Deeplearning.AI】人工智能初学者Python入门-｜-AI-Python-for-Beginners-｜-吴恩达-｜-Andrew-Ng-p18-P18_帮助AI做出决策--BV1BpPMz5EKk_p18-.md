# 【Deeplearning.AI】人工智能初学者Python入门-｜-AI-Python-for-Beginners-｜-吴恩达-｜-Andrew-Ng-p18-P18_帮助AI做出决策--BV1BpPMz5EKk_p18-

In this lesson， you take the Boolean variables that you learned about in the loss video and combine that with a new type of programming pattern called a conditional to help a computer make decisions。

 This will let us write some really cool programs where the outcome depends on the data So depending on the data it might do A or it might do B one of the examples you'll see in this video we'll be using this to help prioritize what things to do first on your to do list Let's take a look。

Let's go through an example with a more sophisticated to do list or tos list。

 I'm going to define a tosses with here for tos First tosses compose a brief emails by boss and so on。

 and that will take me about three minutes to compose it using an AI large lunch model and then takes a few minutes to send it off and then screen an outline for a presentation on remote work and beyond the outlines of clean it up。

 edited， send it on people。 So let's say that takes me 60 minutes。

 read 3 in word review of the movie the 30 minutes and lastly create the shopping list for a meal with a tofu and Ol Sur fry with my friends Tommy Isabel and Daniel and that shopping list will take me five minutes to put together So structuring the tous will let us do more sophisticated things with it。

 Let's say it is nearly lunchtime and you're about to head out the door to lunch but you have just a little bit of time。

To do any quick task， here's how you can use a new type of programming pattern called a conditional to go through your task and decide whether or not to do each one。

 So first， let me set task equal task this0。 and let's print up like others this。

So maybe not surprisingly， that is that first task up here on your task list。



![](img/51349d7703ea583ad3404480ff30c761_1.png)

And if you're on your way out the door to lunch， one thing you might want to do is check of a task can be done in less than five minutes and so let's view have this task。

Has a time to complete。Does's less than or equal to five minutes because if it's a quick task。

 maybe we just get it done quickly before we head out to my， this turns out to be true。

 so let me just go ahead and show you the code to make a program do a task only if it takes five minutes。

Or less， it's good to look later this。I'm going to say if the tasks are the time to complete the lesson of the five。

 so one of highlighted here will be a Boolean value。

 that'll be either true or false and then a colon。And one thing you see in Python is whenever there's a colon。

 almost always the next line is indented， so indented four spaces here。

 but this says if the task takes less than or equal the fiveness to complete。

 then let's set task to do to be a description of the task and then let's get the LM to process that task to do as a prompt and put the response。

 So in this case， when task is task is0。Because the time to complete is less than equal to 5。

 That's true。 If I run this， it will take the task to do and imprint D response like so。



![](img/51349d7703ea583ad3404480ff30c761_3.png)

Let's go on and repeat this with the next item since have item0， let's look at item1 on the list。



![](img/51349d7703ea583ad3404480ff30c761_5.png)

![](img/51349d7703ea583ad3404480ff30c761_6.png)

Item 1 takes 60 minutes as during an online representation。 So if I were to run this。

 What do you think would happen， I'm going to run it。 Nothing happened。

 which is exactly what we wanted because tasks time to complete lesson equal 5。



![](img/51349d7703ea583ad3404480ff30c761_8.png)

Ass equal to false and so it decided not to run this code。

 It did not print El response because this says if it takes less than five minutes， then do this。

 but because it's not true that it takes less than five minutes。

 it did not do the task And if you want to go through your entire task list。

 then the next item was write a review of the movie which takes 30 minutes and you run this it does nothing again。

 which is exactly what we wanted。And， finally。

![](img/51349d7703ea583ad3404480ff30c761_10.png)

Let me do this one last time。 the final task was to create that tofu and olive Sur fry shopping list。

 which takes exactly five minutes。 so if I run this。



![](img/51349d7703ea583ad3404480ff30c761_12.png)

It calls the large language model and it does do this final task。

 let's take a look at what just happened and if statement in Python is a control statement than you define different ways for the program to behave depending on the Boolean condition den。



![](img/51349d7703ea583ad3404480ff30c761_14.png)

For the if statement that we used， what we said was check if the task when be completed in less than or equal to five minutes。

 if true， then do the task print the own response to that task otherwise in this example we don't do anything and we'll see later how the write code to tell it to take some other action if this Boolean value turns out to be false we'll come back to that in a little bit。

Let's walk through the key components of this piece of code， there's the if statement。

 and then there is a Boolean condition which has got to take on either a true or a false value and then colon and indent and after that is a code to execute if the Boolean condition is true and this code is indented。



![](img/51349d7703ea583ad3404480ff30c761_16.png)

![](img/51349d7703ea583ad3404480ff30c761_17.png)

So what you just saw me do was walk through the four tasks one at a time and write a little sniper of code like this。

 where for each of the tasks task 0， then task1， then task2， then task3。

 it would check of the time to complete this lesson than equal to five minutes and then if so it will set the task to do to the description and print the own response to that task to do this is a pattern that we saw where we went through four loops and we saw that instead of having a manually write this code four times in this case。

 there's a more efficient way to do this using a single full loop to tell the computer to just do this step to every one of the four items on the task list。

 let me just show you what the code to do that looked like I'm going to say four task in task risk。



![](img/51349d7703ea583ad3404480ff30c761_19.png)

And now notice this is indented and we're going to repeat the same code that we had before。

If the task time to complete is asking the five and if I hit enter again。

 notice something that funny has happened instead of being indented for characters。

 my curs indented eight characters now。And then I'm going to have the rest of this code over here。

 So notice that what we did was take this code that we wanted to run four times and we indented all of this code and another four spaces to the right。

 resulting in this block of code that' inside the full loop and what this folder loop will do is for task 0 task 1 task 2 task 3。

 remember we saw counting from0。 It would run this s of code We repeatedly check if the task can be done less go to five minutes and if so。

 then it will print on response of that task to do which is a description of the task。

 let's go ahead and run this and see what result we get。



![](img/51349d7703ea583ad3404480ff30c761_21.png)

![](img/51349d7703ea583ad3404480ff30c761_22.png)

So decide to do the first task。

![](img/51349d7703ea583ad3404480ff30c761_24.png)

And the final task and then ignores task 2 and 3， which is exactly what we wanted。



![](img/51349d7703ea583ad3404480ff30c761_26.png)

If you want to tell your code to do one thing if the Boolean condition is true and do a different thing if the Boolean condition is false。

 here's how you can modify the code。You could say if task time to complete for five minutes。

 then do the task。And then else and colon again and you see this's a lot in Python whenever there's a colon。

 usually the next line is indented， so if this is true， do it otherwise or or else。

 if there's anything but true of it false， print one will do this task later。

 let me modify this code to demonstrate the elses。

![](img/51349d7703ea583ad3404480ff30c761_28.png)

![](img/51349d7703ea583ad3404480ff30c761_29.png)

Condition。So here's what we had just now， and I'm going to write else and remember the colon。

To complete later， time to complete some other task。So if I run this now。



![](img/51349d7703ea583ad3404480ff30c761_31.png)

It does the first task。Let me know there's a task I'll do later that takes 60 minutes and other tasks that take 30 minutes and then it does the fourth task and I know that this doesn't print out the task complete later in the clearest way。

 but if you want feel free to pause this video and modify this if you want maybe over here you could tell it task。



![](img/51349d7703ea583ad3404480ff30c761_33.png)

![](img/51349d7703ea583ad3404480ff30c761_34.png)

![](img/51349d7703ea583ad3404480ff30c761_35.png)

姐姐。Equals the description。And have it print out the description of the tasks that you are saving to complete later。

 so feel free to pause the video and try to modify the code to make this print out the more detailed guide for on what exactly we're saving to do later。

😊，Now what we've done so far is for the task we're prioritizing for some of the day。

 we're just printing on a message saying well we'll do this later。

 It turns out that there's a nifty way to use something that you had learned about early in discourse to save those future tasks in a better organized way。

 here's what we can do。

![](img/51349d7703ea583ad3404480ff30c761_37.png)

You might remember the coding pattern of where we start off with an empty list。

 so I'm going to start off with no tos on my to do list for data and now here's a piece of code that will go through my tos list and if it takes less than five minutes。

 we'll just do it now。Otherwise， if we're not doing it before lunch。

 then we append it to task for later， so let's run this and see what we get。

So we will do the first taskss。We will do that final task and now if we print task for later we end up with that task to create an outline that was going to take us 60 minutes and is that review of the movie derive that takes 30 minutes that we'll save for some of the day So you're nearly all the way to the end of disse of materials on all the waiting tasks with Python Before we wrap up there's just one more p video I'm going to go over to talk a little bit about working with files let's go on to the next video。



![](img/51349d7703ea583ad3404480ff30c761_39.png)