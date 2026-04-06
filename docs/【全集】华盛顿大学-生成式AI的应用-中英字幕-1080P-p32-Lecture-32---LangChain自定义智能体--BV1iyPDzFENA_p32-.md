# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p32-Lecture-32---LangChain自定义智能体--BV1iyPDzFENA_p32-

Now we're going to look at how we can create a custom agent in L chain that uses the agent technologies。

 so tools and。Just the multi step process that an agent is capable of going through。

To accomplish some sort of a task with a custom agent。So let's go ahead and look at this。

 We're going to create a very kind of toy example where Im。

 I'm giving tools where I can move this robot around and do some basic sort of logic to。

And reasoning to。Carry out what the robot's going to do。



![](img/eb370d0d31ba76471a459af22a63f73c_1.png)

So I'm going to create a very simple custom tool， as we've seen before。

 tools are the things that allow you to let the agent be able to interact with things outside of its world like search engines。

 or in this case it's a robot that's going to have certain buttons that it can press to make it perform different actions。



![](img/eb370d0d31ba76471a459af22a63f73c_3.png)

So here I am giving it a button that it can push and if it pushes the button， the button glows red。

And I give it the instructions for use a big red button that you can push。 I don't tell it。

 don't push the big red button。 that would be mean。

You can send a single value to the button if if asked。



![](img/eb370d0d31ba76471a459af22a63f73c_5.png)

And here I create I show that I'm going to use my own tool， I create the tool。

 and I'm going to tell the agent to push the big red button and tell me what happens。



![](img/eb370d0d31ba76471a459af22a63f73c_7.png)

And invoking and it goes ahead and it pushes and it pushes that goes red。

 and the agent is going to report to me that it pushed the button and it glowed red。



![](img/eb370d0d31ba76471a459af22a63f73c_9.png)

![](img/eb370d0d31ba76471a459af22a63f73c_10.png)

Which is what we expected it would do。 So now we're going to create the little robot。

It's basically a car and it has a position of X and Y， and then it can move north southeast and west。



![](img/eb370d0d31ba76471a459af22a63f73c_12.png)

And then there's a tool called Control panelel， which lets it control certain things。

 so you can move forward or you can turn left and right by a certain angle。



![](img/eb370d0d31ba76471a459af22a63f73c_14.png)

By 90 degrees specifically。 so here we can see here's the car tool。

 it starts out at the origin x and Y0。 It is initially pointed north the other directions are north northeast。

 southwest。

![](img/eb370d0d31ba76471a459af22a63f73c_16.png)

And the description， the three buttons， red， green， and yellow that you can push。

 the red button moves the car forward one unit， the green button turns left 90 degrees and the yellow button turns right 90 degrees。

Depending on which of these that you press， if you say to move forward。

 it's going to follow the direction you're pointing and move the appropriate x and y by one。

And it can only be at increments of 90 degrees， so it can only face the cardinal directions of north southeast and west。



![](img/eb370d0d31ba76471a459af22a63f73c_18.png)

And then you can turn left and it。It basically increments your。Direction。



![](img/eb370d0d31ba76471a459af22a63f73c_20.png)

And if you push the button， it gives you feedback and it moves the car into those various directions。



![](img/eb370d0d31ba76471a459af22a63f73c_22.png)

And then we can just test it out， we can say， okay， we move it north and we print out its direction。

So on and so forth。Oh I need to update this。 This is using GT 35 turbo。 that's fine。 That would work。

 but I would prefer this to use40。Many， but。Certainly the certainly we can use。We can use that。

 but I will make that update to it， I like these to all use the latest and more importantly least expensive models。

So here I tell it basically what to do。 P the buttons in a way that causes the car to move in a rectangle。

 And you can see it carries out and it moves the car into a rectangle， and then。



![](img/eb370d0d31ba76471a459af22a63f73c_24.png)

![](img/eb370d0d31ba76471a459af22a63f73c_25.png)

Gives me the results， so I found that it can't do really complicated things like Viella to try to do a figure eight it doesn't work so well。



![](img/eb370d0d31ba76471a459af22a63f73c_27.png)

Like a figure eight， but it does it does work really relatively well in terms of using its tools and following out instructions。

So thank you for watching this video and if this was useful， please give me a like。

 subscribe to the channel so that you don't miss out on future。

Elements from this course as we continue。 Thank you for watching。

