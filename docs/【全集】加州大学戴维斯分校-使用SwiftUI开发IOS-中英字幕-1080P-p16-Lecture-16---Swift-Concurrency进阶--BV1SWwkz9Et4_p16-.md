# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p16-Lecture-16---Swift-Concurrency进阶--BV1SWwkz9Et4_p16-

Just wonder， like， how you guys feel about like the concurency topic we are currently talking about right now。

So， hows the。Cause I believe you haven't take the operating session yet， right。

So how about they come we talking right now。It's okay， I understanding。Okay。

 you got all the general idea， right。So。Here we go。



![](img/5862697c1594682c9679d6e1199e2639_1.png)

Okay。So。Okay， so last time we。Stop at this thing called async Let。 Okay。

 so it's kind of feature provided by the swift concurrentency system。哎，你这 better。2。So。

 so just kind of。Recap of what we have talked about before。 So the when you're using the。

 when you are using the async let， okay。Like assume we have preceding statements do some operations。

 and also， there are following statements， do some operation after this line。 Okay。

 now the code work， the code flow of this action gonna be first。

 it gonna execute all the preceding statements， okay。Now， when it comes to the results。

 you can create a new child task。 Okay， and run this calculation function concurrently。 Okay。

 this calculation function is well， some ay function defined， defined， okay。And。When。

 when we get to the calculation function， you gonna just assign a placeholder value to this result。

 Okay， it's just some placeholder。 is not really contain。

 It does not contain like any concrete value yet。Ca where there is some calculation doing， you know。

 theres some calculation happening behind the scene right now。Now， it can still keep， you know。

 executinging all the following statements。Until we actually want to。Use the result。 Okay。

 where are you gonna use this weight。Okay， and well， of course。

 the execution gonna just stop right here and await the calculation function actually finished。

And after the the calculation function finished， you can assign the concrete value to this result。

Okay。Now， let's take a look at the example here。

![](img/5862697c1594682c9679d6e1199e2639_3.png)

Let's go back to the。

![](img/5862697c1594682c9679d6e1199e2639_5.png)

X code。Okay， so let me first show you。The simulator here。So I create a kind of template called here。

And。So you can see there are several buttons。 We're gonna take a look at all these things，1 by one。

 Okay， so first thing we're gonna take a look at is this asy let button。 essentially。

 I create a class behind I create a class named a thing let， which is this one。 Okay。

 and it contains some functions to run。 Okay， and in this view。

 I essentially create several buttons to allow us to run the task。 okay。Now， first。

 let's take a look at this asyn that。We have few functions here。

 First one is this thing called run tasks。 Okay， and if you go back to the content view。

 you can see inside this button， this a think that button， essentially just the first button here。

 Okay， you gonna。create a new task and run some and call the run test function inside this ay light。

Cls， okay。Is that clear how we？Initiate a new task。

And this wrong test is gonna call another function， another ayn function， name as F result。

And the fetch result gonna call two other functions。 First of all， is's called calculation what。

Calculation1， and the second one is calculation2。Both function are asyncth functions。Okay。

 and you can see here， I use something called test or sleep， essentially just kind of。

Mam behavior of doing some heavy task behind the scene。Okay。Essentially， we just， you know， take a。

 take a nap like  two seconds。 Okay， it takes arguments as nanoseconds。Okay， is that clear。So。

Take a look at this function， this fetch result function。Okay， we use the old syntax。 Well。

 it's not the old syntax。 We are using the syntax we've seen before。

 which gonna just like use the await function。 Sorry， use a await keyword here。Okay， in this case。

 this function actually gonna be executedd like in a serial way。So， first，S here this one。 Well。

 it's called calculation1。 And they're gonna like wait2 seconds because we sleep two seconds。 Okay。

 and after the。After we finish this one， you now， finally。Ask you this one。

so you can take a look at the behavior here。So you can see we stock test 1， Okay。

 and test one finished。 Then we actually started this second task。 Okay， and after two seconds。

 the second test finished。ok。So overall， it takes like 4 seconds to finish the entire task。Okay。Now。

So what if in this case， I want to。Ask here these two functions， concurrently。Okay。

 we can utilize this asnc let。I'm trying to transfer this thing to this one。Okay。Just's right now。

 let's focus on this two line。Is that clear how we transfer the syntax from a weight to a synchlet。

Okay， by doing so。When the， well， then， when the execution hit this two line， you will keep。

Excuting all the following statements。Okay， so essentially， it creates two two children tasks。 Okay。

 behind the scene。 and it can do these two things concurrently。Now。In this line。

 we actually want to use the result of these two functions。Okay。

 so I should wait on this two results。In this case， I'm going to put a parameters here。Well。

 the syntax for the swift。Requires to do so。Okay。So essentially， it says， well， you're gonna wait。

The results come from the calculation 1， and we gonna also weight the result from the calculation 2。

Okay。So youre gonna stop right here until we get the result back。

And you're gonna add two result up and also add three。Okay。So。Now， let's rerun this thing。Again。

 that's trying to run this thing。 You gonna see。Now， you actually start these two things conly。Okay。

 and。Like， totally， it just take two seconds to finish both tasks。Okay。Is that clear。



![](img/5862697c1594682c9679d6e1199e2639_7.png)

Okay， now， let's go back to the keynote。So is that clear about the asynch glass indextax。喂。Okay。

 so now let's take a look at the something called task tree and cancellation。Okay， so again。

 let's take a look at the， the wrong test function we saw before， okay。And in this case。

 assume we have， I mean， when we start this function。Okay， there is something。

 There is some kind of system behind the scene。 It's called test system。 Okay。

 it can create a test for you behind the scene。 And also， it has a tree structure。For example。

 when we first run round this function， you' gonna create a task called wrong tasks。Okay。

And inside this wrong tasks function， we're gonna await another function。 Okay。

s gonna be fetch result function。Okay， in this case， the task system gonna create another task。

 another child task name as fetch result。Okay。And。Inside this fetch result task。 again。

 we gonna create other two。Tasks going be calculation 1 and calculation 2。And there are。

Both like child tasks to the effect result task。Okay。

So you can see we have a tree structure when it comes to the task system behind the scene。Okay。Now。

 do you guys still remember when we talk about the URL session with the aing with the acing away syntax。

We， I show you guys how to check the cancellation of a task。

 I mentioned briefly that a task can be canceled somewhere， okay。

So let's take a look at the behavior。 So what if in this case。

 the calculation of function can throw some arrows。 you throw the arrow and return。In this case。

 the task system is still going to mark this。Calculation one function。 This task has finished。Okay。

 well， indeed， it throw， it throw some exceptions， but it finished。

 it finished with like throwing exceptions。 Okay， it finished。But the thing is。

 you won't actually stop the task。Okay。It will mark the， the calculation， too。

 in this case as cancel。 Okay， because it throw some exception the。

Execution flow just gonna jump out of that scope。 Okay。

 and the calculation too got be marked as canceled。However， it's just a mark。 Okay。

 it doesn't necessarily mean the task actually stopped。 just a mark。

 So you have to always manually check the test cancellation and do some early return。Okay。

 is that clear？So cancel the mark。The cancellation mark， and like happens automatically。

 but you have to check manually to， you know， do some。Early stopping。

 early termination and kind of stuff。Now， there are some comments。 Actually， there this。

 these three comments provided from the W double D C last year。

 So first thing is the tasks are not stopped immediately when canceled。Because it's just Mike， okay。

And cancellation can be checked from anywhere。 We're gonna show you guys how to check the cancellation。

And also keep in mind when you design your code， that cancellation。Can't happen。 okay。

 and you may want sometimes to do early termination。Especially when you do something know。

 costs a lot of time， okay。Now， let's take a look at like majorly。

 there are two ways to check the cancellation。First one is。Called as task do check cancellation。

 Okay， And if the task youre currently running already you know， got canceled。

Just gonna throw on exception。 The exception actually is called。

Task cancelarrow or cancellation arrow。 I've got the exact name。And of course， you can use。

 use another manner to check the cancellation， which is called test do is canceled。

 which is gonna return to Boolean。Okay， so you can choose whatever you want。

As as it kind of fits your purpose， Okay， there are two way to check the cancellation。



![](img/5862697c1594682c9679d6e1199e2639_9.png)

Okay， so let's jump back to。

![](img/5862697c1594682c9679d6e1199e2639_11.png)

Today's main topic。Now， let's continue to talk about some features before we move to the next topic。

Is that clear about the。General task， treat and cancellation stuff。Okay。

 so let's take a look at something called async on read only properties。Okay。

 you can make the gutter of a read only properties into something called ayn getter， okay。

Now let's take a look at another example here。

![](img/5862697c1594682c9679d6e1199e2639_13.png)

So let's take listen。It's called read only a sync file。 Okay， In this case。

 we have the exactly sin two functions here。 calculation 1， calculation 2。 Okay， do some calculation。

Now， this time， we change the。They function for a fetch result to a compute variable。Okay。

In this case， its some compute variable named as final result。Okay， and it has a explicit gutter。

Okay， but it's read only。So it only has a gutter。 Theres no setter for that。Okay。

 and for read only property， you can define the gadgeter to be a sink。Okay。

 and you can see in this case， I print when。The caller actually use this compute variable。

 I'm gonna print something。 Okay， and I'm gonna concurrently execute these two functions。And finally。

 we're gonna。Way to result。Okay， you can take a look at this thing。Oh。

 one thing to mention is in this wrong test， I gonna just await this computer variable。Okay。

 so we can take a look at this thing。You can see the behavior is exactly as thing as before。Okay。

Exact clear。Okay， actually， let me show you something。Fcier。 So let's just go back to the a thing。

 that thing。 Okay， where we have this fact result function。Okay， so in this case。

 we use the syntax like this。 So we await the result 1， Okay， and await result 2。 And also。

 we're gonna append 3。 Sorry， add the three。 Okay， actually， we can do something。Tanceor。はい。First。

 we can have a array。Okay， array array of result one。Result 2。And three。Okay。

And I'm gonna wait on this array。So I can say let result。二瑞， for example。

I'm going comment this thing out。 I gonna see。Final result。E close to。The result array。

 we're gonna use the reduce function。In this case。To calculate the sum。

Is there clear how we can utilize this syntax。Okay， the await can be apply on a array。 Okay。

 and in this array。Some of the element can be awaitable， and some of that can， can be， you know。

 just some regular element。Okay， it's total of bed。 Of course。

 you can also just apply the reduce right here。Okay， and just put this one as the final result。Okay。

 well it's a same thing， okay。那好。Actually， let me show you something else。In this case。

 when we use the a net。Reprint something like。When we finish this fetch result， we printed something。

Okay。And sometimes you may want to do some additional operations after the return keyword。

So you can do some。Fancy syntax as differ。Okay， so let's put this thing。

 this print statement into the defer。Okay， so this block， when you put something into a defer。

This code is gonna be executedd after the return keyword。Okay。

 so when they caller call the flash result。 Okay， and well， you're gonna just do the work。

 to the job and finally return the result after the return keyword。 after the return。

 you're gonna actually。Print this line。Okay， this is how you use this differ。

So the deferred keyword can be really handy when you do some， you know。

 error checking or you know error handling or even like locking mechanism。Okay。

 cause sometimes you just forget to unlock a lock， and you can always put a defer。Beforehand。

To make sure everything is gonna be unlocked。Okay， and of course， you can throw something out。Okay。

 maybe some exception。 And you can use the defer to do some additional operation after the。

Throw exception。Okay。Is that clear。Now， let's read only a think。



![](img/5862697c1594682c9679d6e1199e2639_15.png)

Let's go back to this slice and take a look at the next thing。It's called task group。Okay， actually。

 I just going jump back to the co example。

![](img/5862697c1594682c9679d6e1199e2639_17.png)

Sorry for jumping around。So let's take a look at this in called task groups。Okay。Now。Let me see。

 So first， we got a exactly sync。 calculation 1 and calculation 2。 Okay， and we also have a。

Similar function called fetch result。 Okay， but in this case。

 Im gonna take a string as some sort of I D。Okay。And I'm going to print。have some print statement。

 say， like， start iteration with the I D， blah， blah， blah and finish the iteration with I D， blah。

 blah， blah。Now， in these wrong tasks。First， I create an array of ideass。Okay， just wonder is that？

Is that clear with this syntax。And question around this syntax。Okay。Sounds good。 So essentially。

 I create a array of stream from one to5。Okay。And。I won't get result。

And this result gonna be a dictionary。 Okay， the key is a string gonna be the I D。 Okay。

 and the value gonna be the corresponding result to that I D。Okay。

 and I'm gonna have a full loop to loop through these Ids。Okay。

 and I'm going assign this value to these results。Okay， by calling the flash result with the。

 with the I D。Exactly the， what kind of behavior I want to achieve。Okay， actually。

 let's take a look at this scene。That's actually trying to run this thing。

So you can see you start the first iteration and finish the first iteration。

 Now you can start the second one。Okay， you can see all these things happens like in a serial way。

So what if in this case。We want to achieve the concurrency。



![](img/5862697c1594682c9679d6e1199e2639_19.png)

Okay。Go back to this slice。 And it's kind of。you guys already see that。 So when the I D equals one。

 gonna be the first iteration， you're gonna create a fetch result and calculations。Okay。

 and of course， gonna when it comes to the second iteration， again， you' gonna create a。

The fetch result task with to calculation。Child tasks。Okay， so all these thing happen't be kind of。

Heavens in a serial way。So。What if we want to all this thing happen concurrently。

 we can have something called task group。Again， the parent task in this case could be the wrong task。

 is the function， okay。So what if we can have a task group， let's say， task group number one， Okay。

 and inside this task group can help us to create multiple tasks concurrently。Okay。

 is that clear the concept。Okay， now let's take a look at the syntax here。

 So how we actually can create the task group。Okay， so syntax looks like this one。

Thiss something called with test group。Okay。And after this one， it has a closure。

You're gonna to provide a group for you。 And with the group， you can add a task to that group。

 kind of submit a task to that group。Okay， and， of course， this one is a single function， actually。

 So you have to await that。So now let's take a look at this special thing， this offlf。Something。Okay。

So this actually is the return type of each task in this group。

 You have to be explicit because in this case， well， the compiler can infer the type for you。 Okay。

 you have to provide the type。Okay。Actually， we're gonna see the concrete example soon， okay。

So is that clear， like in general， how you can submit task to a group， Is that clear。Okay。

 so of course， you can call this group at task multiple times inside this closure。Okay。

So now let's go back to the exp code。

![](img/5862697c1594682c9679d6e1199e2639_21.png)

So， let's try to use the。Asy。Sorry， the test group to achieve this thing。

 to transform this thing to a concurrent。A concurrent。Access。So。Any idea how we can do that？

With the task group。Anyone。Okay， so I'm gonna just type that。 So first。

 we're gonna create a test group， create a test group with something called with test group。Okay。

And here， just gonna first put the void self。 I'm gonna explain that。Later。Expend this closure。

And transform that to a tree enclosure form， okay。So in this case， I got name as group。Now。

 we can move this full loop inside。Inside this test group。Okay， and when we loop through this Is。

I gonna actually add the tasks to the group。 and put this thing into this block。Is that clear？Okay。

Now， let's take a look at the compiler。 Okay， so compiler is not gonna。Be happy with us。 Okay。

 let's take a look at the warning。Okay， it says mutation of capture war results in a concurrently executing code。

So does the error message make sense in this case。Anyone。Try to。Interpret this arrow。

What's the problem behind him？Yep。If these are executed。你度 two。あ。TheRight to results， yes。Yes。

 exactly。 because all this things wrong concur behind the scene， and they are both。

 they are all modifying。This one， this result。Okay， and it can lead to some concur issue， sorry。

 data risk issues。Right。So now first of this， well， before we actually trying to。Solve this problem。

 First， take a look at this thing。 Okay， I mentioned before。 this thing represents the type。

Of every test you want to run inside this group， inside this test group。 Okay。

 you can see this is the task we want to run inside this test group。And it's just a function。

 It returns nothing。Okay， so the return tab is gonna be void。

 That's why we mark this as void do self。Okay， if you just avoid， it's just a type annotation。 Okay。

 just from the syntax， you have to put do here to indicate this kind of parameter can be passed into other arguments。

 Sorry， into other functions。Okay。No。Let's trying to solve this problem here。

Any idea how we can solve this problem。So what about like， we don't modify things right now。

We have multiple concurrent tasks。Right， so just， look， I mean。

 let it run and collect all the data back。 Okay， and when we have all the data back。

 we can insert this data into this result in a serial way。Does that make sense？Okay， so in this case。

 I can do something like。Let me first type out this syntax here。Okay， I can see a weight。Like this。

Okay。So in this case。When the task。When every task in the inside this task group finish。Okay。

 they're going to return the tuple。Okay， the tuple consists of two things。 First one is I D。 Okay。

 and second one is the result。Of that operation。Is that clear？Okay， no， right now。

 you can see inside this task， we actually gonna return something， right， so it's not a void anymore。

Okay， so what kind of type we actually returning right now。Okay， it's a tuple， right？

 And the first element inside this tuple， the type of that element is gonna be a string。Okay。

 and second one is gonna be int。Okay。I'm trying to expandend this thing。

Is that clear now the warning goes away。 Okay， that's how you use this thing to indicate what kind of type you're gonna return from each task inside this group。

Okay。Does that make sense right now。Okay， now we have well。In some way。

 we have obtained all the results。But we want to also have the result to put into this。Results array。

Sorry， results dictionary。Right。So actually， it looks like something magic behind the scene。

 So when a group finish all the task， Okay， it it， it stores all the results。😊。

And you can do something like this。 actually， let me first pull the syntax here。Yeah。Oh。

Something likeです。Well， I'm using a full loop。Okay， using a full loop on some on this group。Okay。

 so this group。You can say， well， you can add a task to the group。 Okay。

 And then when you're reading from this group， it behaves like some sort of collection。

A collectionashing contains all the results from your， you know。

 all the results are obtained from all these tasks。Okay， and you can see there is special synt here。

 It's called a weight。Okay， it's something called。Async sequence， actually。So it's the group。

 in this case， is not just some regular array。It's array con to something called ay sequence。Okay。

Does that make sense。 Well， we， we， were gonna see another example about the ayn sequence later。

 Okay， essentially just gonna wait the wait the result 1 by one。 Okay。

 instead of kind of waiting the long time to， you know， finish all the task， you can just just。

If there are some task， finish first。You can just ask you this line to put the test into the results。

So I put the result of finish task to the results array。Sorry， it results dictionary。Is that clear。

And this thing happens in a serial way。 Okay， so it's not some task submit to the group。一敲过嚟。

How does they prevent the situation？Q。not the same。

It won't happen in this case cause you don't have the same I D。what if。啊。I mean， it's not。

Now just like would you have said is not。A weight does not wait for。😔，かといで。As but still。

 like in a serial way。So if some task here， I mean， like， when we are executing this thing。

 you kind of create a multiple task concurren behind the scene。Okay， but when we come to this thing。

Each it will await each task in a serial way。 So only one task can run this。Lyine at a time。Okay。

 so there's no concurrenency issue in this block。Is that clear。Okay， now let's take， we can just。

Trying to run this again and take a look at the behavior， okay？Now， you can see all the things runs。

All the thing， all the things run con right now。Okay， and they finish like in two seconds。

And we have the results， which is a dictionary。诶。Makes sense。Okay， no， let。



![](img/5862697c1594682c9679d6e1199e2639_23.png)

Let me， let's go back to the slides and take a look at the。Another function call I can use。

 So what if the text you want to submit actually can throw something。Okay。

 so you have a special function call name as withdrawing test group。O， in this case。

 you can throw something out。Okay， just some other thing。 you can。I should know。Now。

 let's talk about The next topic is something called task handle。Okay， so the task handle。

Is something you can use to cancel the task manually。Okay。

 so we launch a task from a synchronized environment。 Well。

 where you gonna use the task with a cur brackets， right， gonna launch a task。

You actually returned a task handle。Okay， so by using this handle。

 you can manually cancel the task if you want。Okay， in this case。

 you can see I gonna assign some variable， maybe name the handle。 Okay， when we creating this task。

And you can just directly call do cancel on their handle to cancel this task manually。Okay。智商。Simple。

 simple thing。 Is that clear。Okay， now let's go back to our X code and take a look at another example。



![](img/5862697c1594682c9679d6e1199e2639_25.png)

Yes， this something called task handle。Okay。Actually， let's first take a look at this function。

 It's called brown tasks。 Okay， inside this function， I'm gonna check this。Well。

 cancellation multiple times。 First， first， first time I'm gonna check is here。

 So after this print statement， I'm gonna just check。 Okay， if the test is canceled。

 it' just gonna return。Okay。And you're gonna sleep 2 seconds in this case again。 And after the sleep。

 we're gonna again check the cancellation。Okay。Let's go back to the content view and take a look at the button for。

Our task handle。 So you can see inside this button。 when we click on the button。一个呢。Initiate a task。

Okay， and called the wrong tasks。Function。But in this， in this case。

 I'm gonna assign to this variable name the handle。 and I gonna immediately cancel the hand。

 cancel this task。After the creation。Okay。So now let's take a look at the behavior。

round the task handle。You can see it prints out the started task。And。

 and when you come when you when the code goes into。

When we running the code inside these wrong tasks。Okay。

 so you can check the cancellation and just return， print something and return。系。

Is how you can manually cancel the task。 And also， well， you can manually check the cancellation。

Any like everywhere inside your code。ok。Okay， now again， go back to the slice。



![](img/5862697c1594682c9679d6e1199e2639_27.png)

And let's take another look at this， something called ay sequence， okay。So before， when we using。

The for loop only group， you can see there's a， we can put a away keyword before the， you know。

 the inside this full loop。 Okay， and I mentioned this is something called ay sequence。Okay， so now。

 let's take a look at another example here。 So imagine in this case， we want to reading a large。

 We want to read a large says V file。Fraing remoteseover， okay？

Do you guys know the familiar with the CSV file。So it stands for the it stands for the comma separate value。

Okay。So， for example。

![](img/5862697c1594682c9679d6e1199e2639_29.png)

This data set， I just randomly search online。 I find find， find this one。Okay， so it's。

 it's from the Harvard data set。 It's some kind of data set for electricity usage， okay。

And the important thing here is you can take a look at the size。Okay， it's like over 500 MBby。Okay。

 so what if you， in this case， in your code， you want to read。This。CSV file。Okay。

 what happened Like if you just regularly。Just just like normal of initiate URL are recession。 Okay。

 and fetch all the data back。And loops through all these lines。 What happens。

Well you're gonna take lot of time， right。 First， you're gonna download all this data and start reading。

 and also you' gonna cost a lot of memory。Okay。So we can use this async。sequence。



![](img/5862697c1594682c9679d6e1199e2639_31.png)

To诶。Avoid waiting for the entire download process for the data。



![](img/5862697c1594682c9679d6e1199e2639_33.png)

Okay， let's switch back to the x code。And take a look at this thing。 It's called async sequence demo。

So here I have a URL， which is gonna be the URL to the data set。Okay。

 it's gonna you you get it has five over 500 mewa。 Okay for the size。So again。

 we have this fashion result function。Okay， but in this time。First。

 we're gonna unwrap this thing because it returns optional， okay。In this case。

 we're gonna use something called lines on the URL。 Okay， so the lines defines on the URL class。Okay。

 and it returns some sort of a sequence。Okay， so you can read data line by line。Okay。

 by using this syntax。Okay。And also， this， the definition。Actually。

 the implementation for these lines。I。I mean， can't throw exception。

That's why you want to use this tri keyword。Okay。And， of course， when you use this track keyword。

 you have to do a， do try。Cash block。Here。Is that clear。

 It's kind of a combination of what we have learned so far。Okay。And also， when we cancel the task。

Maybe manually， what kind of cancel task got canceled， you know， from the task system。

 It can through exception。 Okay， again， this exception gonna be called as cancellation error。

So in this case， we just gonna do a general check。 Okay， it's not really。Really， what's happening。

 Okay， so you you might get some other errors。But in this case。

 we're just gonna say test cancelled when we get some error。Okay。And you can take a look at the B。

 okay， actually。Let's take a look at this two line。 Okay， first line。

 you can take a look at the type of this thing。 It something called a sync line sequence with element。

 Okay， essentially， it just gonna returns on。呃是。Stream like S。 Okay， it's not exactly string。

 but we can use the split function。Upon this line， okay。

And we're going to split by using the separator as a comma。 Okay， actually。

 we have I have the data here。So we can take a look at this thing。 So this is actually the data。Okay。

 we， we from that URL。Okay， and you can see。Well， it's separated by the comma， right。

 and it has a date。 It has some， well， data for electricity。O。So when we separate this line。

 each line by the comma， it has different values。 Okay， and then we're gonna print this value out。

 okay， and。Ii guys familiar with this one。 It's kind of new。Alright so essentially。

 these values is array with a split function returns array。 Okay， and by using this one。

 essentially means。Iか justす。Get the。First elements。I got。

 I gonna get the top6 elements from this array。And print that out。Okay， is that clear。Okay。

 now let's take a look at the behavior so。First， I'm actually trying to slow down the network a little bit。

I'm wrong this thing。That's wrong this thing。You're going to say you kind of start to fetch the data。

Okay， and give a secondcause I believe it's pretty slow right now。Just ignore that warning。

 let's take a look at this thing。Okay， you can see the data comes in， right。

But the data just kind of， well， comes in like kind of slowly， okay。

So that's how you use this asnc sequence to read data line by line。Okay。of course。

 I also implement the test cancellation in this case。 Let's go to the town1 view。

 And when we call this， when we hit the button of this。A thing secret demo。 you can see。

 I assign this task。To a value， sorry， to a variable。 Okay， again， a name as handle。Okay。

 and I have another button。 I can cancel this。Task， okay by directly calling the dog cancel on that。

Is that clear。So you can see this test is still running behind the scene， right。

 kind of fashion data all the time。 So I can cancel this thing by hitting this button。

You can see you got print up， test cancel。Okay， is that clear？



![](img/5862697c1594682c9679d6e1199e2639_35.png)

Okay。Now that's ay sequence。Now， let's take a look at。Next important thing called actor model。Okay。

So the four， the full proposal for the actualctor model actually is， again。

 in the Sw evolution proposal。 And you can take a look at the URL if you want。

 But we're gonna just jump into the。

![](img/5862697c1594682c9679d6e1199e2639_37.png)

Called demo。And we're going to take a look at this thing。Okay。So first， I have a class。O。

Ignore the I D right now。 Okay， so just let's say we have a class with a value。 Okay。

 and we have increment function to just increment value， okay。So what's the problem of this class。嗯h。

What's the problem this class。Well， let's say we have something。

 We have enough function called wrong tasks。 Okay， and then we're gonna create a task group。

To contly increment the counter。Okay， so data is issue again。Right。

 before we can use something called like。Well， we can use dispatch Q。

 a serial dispatch queue with sink。To solve this problem。So about now。

What kind of thing we can do right now。 We can use something called actor。Just change this thing。

To the actor。 actually， before we jump into the actor， let me show you first。

 So what if we want to change this into astruct。Construct is a value type thing。Okay。

So when we change this to structure， you can see there's another warning here because。

The increment function gonna modify this value。Okay。And by doing so。

 we have to be explicit about the mutating function， mutating keyword here， okay。

But after doing that， you can see gives you the compiler gives you a warning。

 It says cannot mut using the mut member on the immutable value。 Why is that case。Here。

 you declare the counter as let。 So you can change this thing to your bar。Okay， but。

The compile again gonna。Kind of is， is's not happy with you。 Okay。

 you gonna say mutation of capture via con counter。 Okay， again。

 in a concurrent executing environment。Okay。Why that case Well in some way。

 the compiler can catch some potential data risk problem here， because you can see in this case。

The compiler already know， you're gonna change something concurrenly。Okay， so this is not readloud。

Now， let's go back to our actor。 Okay， so let's change this into actor。 Okay。

 and we have this function like this。Okay。And in this case， we're gonna change this into let。And now。

You can see the wording becomes this one。 It says expression is ay。But none， marked as。Wait。

So we have to put a weight before all these value access or you know， mutating functions。Yeah。

So there on kind of the magic behind the scene when you apply an actor。Okay， all this。

Sing inside this counter becomes。

![](img/5862697c1594682c9679d6e1199e2639_39.png)

A a think function。Okay。Let's go back to the slice and take a look at this。



![](img/5862697c1594682c9679d6e1199e2639_41.png)

Some notes。 Okay， so an actor will turn all field access。

and function calls define inside that into ayn function， and they will be executed synchronously。O。

 all the thing gonna be executed。 not actually not all the thing。So almost all the thing。 Okay。

 theres some exception， like static function。Okay， and an actor actually works like some sort of manager。

 Okay， just like this page Q。 Okay， to manage all the states in a serial way。Okay。

And the actor is just like a class struck or Ino in Swift。 iss a new member of a Sw type system。

O it's issues the last year。Okay， and you can conform to any protocol， you can use extension。However。

 the actor doesn't support inheritance。 Okay， so it's like song， it's like class。 It's likestruct。

But there is some difference。And。Also， the call inside of actor are always synchronized。

 but we can look at this example next week， okay。That's all for today。 And next week。

 if we have time， we can go over the gesture stuff。O。And some advanced stuff like geometry Read。

 have you guys heard of that？Anyway， we're gonna say that next week。



![](img/5862697c1594682c9679d6e1199e2639_43.png)