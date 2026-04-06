# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p09-P9-Jobs--BV1bjAgzAEAg_p9-

Hello to all students。Well， one more lesson here， this time we're going to work， let's use it。

 introduction another type of concept is jobs。Basically jobs。

 it creates one or more spots and continuously tries to execute those jobs again。It's from that post。

 until the specified number of it is completed successfully。So， basically， as per our posts。

 they are successfully completed with jobs。It tracks successful completions。

 we will see this throughout our commands， especially in the logs section。

Then when a specified number of successful completions is achieved， the task in that case。

The job is completed too。And when we delete a job， it will clean the spots created by them as well；

 that is。Suspended jobs， it will delete its own assets until that job。

Until that work is resumed again。So， for example， a simple case is to create a job object so we can execute it in a good way。

Execute in a William manner； that is， reliably until completion。

Until it completion so this is used a lot for example。

 when you are going to use it for some kind of exchange， some kind of bank exchange， of data。

 for example。So we have three types of jobs here， basically。

If you take a look here at the documentation section， you will see。We have the one shot job。

 let me see if he's here。Basically the job， one shot， he just does the execution once。

It serves to run out until it is successfully completed only once。So it's used more， as I said。

 in the area of database migrations。There we have from parallel。

We have parallel jobs that execute a fixed number of executions in a parallel and complete manner。

It's more than one can， it can run at once。And it is also used。

 it's basically a set of tasks in parallel， we will also show you how it works。

And we also have the type of task queue where called work Call and Job， which is this one。

The work job has that cue of tasks。It is basically used when one or more pots are executed at once。

Okay， so this is a slightly more complex way because one is a Q， right。

 that you will create and will configure， so a very common use in this case is when a task queue is centralized。

So you will also see how this type of concept works。But let's start with the most basic part。

 which is the One shot Jobs， which is just a single job。To be done。

So let's create our file here called Jobs One shot or One shot Jobs。

Not that this is really a manifesto that we can create automatically。Let's open it here in my eye。



![](img/d99f723514d20d6836e03ffceea9e53f_1.png)

Our file and we're going to put it， it's very similar。Basically。

 it will have basically the same configuration。What will change here is the argument's part？

I think this is the part that changes the most， it is the most important part。So far so good。

 you can see， let me save it here， here we have our app version， the clientient jobb， which is a job。

Here we have our lips， which would be， in this case， our labels。So it's the same thing。It's our spec。

 our containers and the As part， which is our arguments。This part here I think。

 is the most important part of our file， our manifesto。So here we have the Keegan options。

 this is the number of keys。So here we will create two SSH keys。It's over 40。4000 bys by default。

So here we have our restart policy， which is basically what it does。

We have a failure and we have always， if I'm not mistaken， it serves as one failure。

 it is used to say that a restart must be performed in case of failure。

 that is some kind of failure in the creation of these keys， no matter what it is。

 it will restart in case of failure。Okay， so that's our policy。We will show others too。

But the most important part is this one， look， this block here is from our restart policy。



![](img/d99f723514d20d6836e03ffceea9e53f_3.png)

So let's go here， let's apply。Apply FE Jobs One shot。Let me see here。Job one shot。Jobs one shot。

Come on， let's apply， and let's see how and in what power it was created。So give a CTL， give some。

Jobs I don't think it's the one shot we created。You have to see the name here。

 what you created is ready。Look here， bars， our jobs that was created。

Later we will talk about this part of parallelism here；

 this here is also another one in the next class， you will talk about the arguments that are the important part。

Here we have our pod that has been created， but you have to get the idea of our pod。

So it's a random number， so you have to see exactly what ID was picked up here。So copy ours here。

A pod， R of our pod。Let's see the logs then， CTL logs puts the name of our pod that we created in pressentter。

Look how interesting this part at the beginning here doesn't interest me much。

I have my IP address here。Ourkegan has our keys here， right， the ones we made。

But what matters is this here， so you can see here。Our keys were created。There are10， so one，2，3，4，5。

6，7，9，10， and he finished successfully。So you can see that several types of keys were created and they were completed successfully。

And you can also change this block here， look， so are arguments that we put forward。

So it's normal for us to create， several jobs at once， and we don't waste time on our labels either。

You can see that it already creates automatic labels， let me see if the lips are here。

 they're not there in the other command。The lips you can see that it automatically creates some types of labels。

 in case we want。So I also found this part very interesting。So let's see here。

 Let's change a failure example。So everything worked out here， he appeared this little word here。

 so you already gave it。

![](img/d99f723514d20d6836e03ffceea9e53f_5.png)

It did， it did， everything went well， let's change it here， let's make it fail。

 and our result will be different。And after it creates three hashes， it will give an error。

 let's see how he will behave。Let's change it， let's add a new line here below our invitation and put our code。

Equal to one。What about Archkegan， let's stay at number3， let's save the file here。



![](img/d99f723514d20d6836e03ffceea9e53f_7.png)

What are we going to have to do？We will have to delete the job we created； You can't create。

 you can't recreate from above。So it's a kilo and a kilo， CTL there and delete。

 so we can delete and then apply again。The same command we used is apply。Now we have a difference。

Let's do a CTL get can minus L so we can see。Look here， his status gave an error。In other words。

 there was a failure； if we want to see the log， we will copy it here Ours may because it was created randomly or the log's command。

Delete here and paste our same ID here。What is this little guy here， press enter？Look here。

 see how it gave an error。See， so he gave here， he created the three and it failed。

So it will give an error when it is created and we can also use another command， which is。

The spot and the spot minus L， which is another job name command。Look here， we have another status。

 we have the euro， and we have the crash loop back off。In other words， he succeeds。

It gave an error here and is not restarting。This is the second restart he has given this number here。

 it keeps increasing， a third restart going from the second to the third。

 and it keeps restarting all the time。So it will restart a lot， and this can consume a lot。

Lots of resources and lots of hardware resources on our nodes。So， for us to be able to do this。

 when he uses our restart，poliless or failure， it gives us the following result。



![](img/d99f723514d20d6836e03ffceea9e53f_9.png)

Never change a word on fire， and it says never。

![](img/d99f723514d20d6836e03ffceea9e53f_11.png)

Let's save it here and what are we going to do？You can see that it will continue to crash here。

Let's erase again and recreate。Remembering that it will maintain the same type of configuration。



![](img/d99f723514d20d6836e03ffceea9e53f_13.png)

It's here in the errors。

![](img/d99f723514d20d6836e03ffceea9e53f_15.png)

Just to see the result will be basically almost the same。

Will he make a mistake and not a running one Sorry， here it was deleted。There was an error here。

You can see。But here is when he will make an error。 He will stop at this error。

 He would not continue the。Error for you， it will stop at the error， right？

So it doesn't keep restarting all the time， all the time。O， but remember that this should be avoided。

 so that we cannot consume too much in our cluster， consume too much waste， too much。

 too much leftovers， and our cluster， so， good practice。

 at least in documentation and in day-to-day life， is to always leave it here as one fairy Ta。

 this is the main part here of our， of our manifesto of our archive。



![](img/d99f723514d20d6836e03ffceea9e53f_17.png)

Always leave it in on fire mode； there is a start policy in our pods that is for you。



![](img/d99f723514d20d6836e03ffceea9e53f_19.png)

The link is here then。The pods。Always in on fire。 We have always， and we have never。Okay。

 the default is always， but on fire is in good and good practices。

They say it's always good to leave it that way。

![](img/d99f723514d20d6836e03ffceea9e53f_21.png)

So guys， that's it。I hope you liked it， if you have any questions or concerns。

 you can speak to one of our courses， we will have other sessions on jobs。

I divided it into more classes because it is a somewhat complex subject and so as not to make it too tiring。

 I。I decided to share， okay， all these files and commands are there for you to download。So that's it。

 let's move on to our next class。

![](img/d99f723514d20d6836e03ffceea9e53f_23.png)