# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p15-Lecture-15---GCD进阶与Swift-Concurrency--BV1SWwkz9Et4_p15-

Allright，又一个。So today， we're gonna to still talking keep talking about the Grand Central dispatch。

 There are some few comments。 actually， a few adds on the previous lecture。

 and we're gonna start about the soil concurrency， which is gonna be the asy with syntax。 Okay， so。

 and we might go over actor model next lecture。So。Lets take look a few concepts。

 I want to add to the last lecture when we discuss about the global Q。 Okay， so last lecture。

 I here guys1。Function call。 you can， you know， submit tasks to the global queue。

 which is called like perform concurrent。 I've got the exact name。 but you can yeah。

 you guys do remember that，Kin do concurrent task on the global queue。 Okay。

 But like that like the more generic way to access the global global queue is， well。

 simply access the global instance on the dispatch queue class。 Okay， and of course。

 you can specify the quality of service。Like well。Like in any other queues。

 you can do like background or user initiated or user interactive or default  one or even the utility1。

 Okay， and， of course， it's a normal queue。 Well， it's a concurrent queue。

 just like other concurrent queue you have seen before。 Okay， so you have ay and sync。ok， so you can。

Choose whatever behavior you want， okay。Now， that's。Add one more point to the synchronization part。

 So first， take a look at this one。Okay， so this code block。So internally。

 all the collection in the Sw City Library is not staff safe。Okay。

 there's no locking mechanism behind things。 So if you want to achieve a thread safe collection。

 you have to implement that on your own。 Okay， so take a look at this one。

 So I call that that as th safe collection。 Okay， and I use a generic type here。Okay。

 the label for thegene type is called adat。Which kind stands for the element you want to store in that collection。

Okay， so we have a。Privd。Edments， private local airport in this case。

 we haven't go over the access control in Swif， maybe we won't have the time。

 but if you guys are already familiar with some other you know language。

 you probably already see this private keyword before right。Okay， so if we don't understand that。

 you know that。 So we have some local variable name as on the school elementss。

 which is gonna be the actual internal collection we want to manage。 Okay， and we provide two things。

 First one is the。Another compute variable。 in this case。

 we're going to use this compute variable to actually let user to read from the internal data。Okay。

 you can see just simply return the underscore square elements。 Okay， and another function call。

It's called a pen。 So we want to app something to that collection。 Okay， so again。

 were gonna simply just call the pen on the onscribements。 Okay， so any problem here。Is any problem。

 So it's not threative。 Okay， so， for example， what if we want have。

 we have multiple threads trying to access well maybe some thread wants to read front data。

 Some thread I want to， you know， append。To the data。

 and they are kind of interleave between each other。 Okay， so it can cause data risk。Okay， so well。

 any solution to that。Were gonna， well， we have discussed that in the previous lecture。

 which is going to use a serial dispatch queue。 Okay， so let's see this in action。



![](img/ca7fc551b0a286fa28d318457e7fd04c_1.png)

![](img/ca7fc551b0a286fa28d318457e7fd04c_2.png)

Okay， let's see this one， all right？Well， this is also another code template in the。

GCD do playground， Okay， it's already on the website on the sorry。

 on the official repository for our course， okay。Is that big enough for you guys， maybe have a loud？

Any idea how are we supposed to achieve that with a serial cures， which already discussed before。

com啊， you guys me did一。きなんですね。Yeah， so。Yeah。Yeah， so first of all， we want to create a serial cube。

 right， Okay， let's do that。 Again， we're gonna do a private one， but anyway。Put the private here。

 We' gonna select。Here。This。Q。Okay。What's going on here。安0。Your label。ABC这边。Here。

You can give whatever you want， okay。I should let me take a look at。里外的。嗯。Or this seems right。

 But I don't know why the expert don't give me any code completion here。 anyway。

 So you have a dispatch queue。 And in this case， it's gonna be because we don't。

 we didn't specify the attributes。 Okay， so by default， it's a0 Q。Okay， so we have the Q。

 how to use this one to protect our read and write。Okay。

 so the what I mean by read essentially means when the caller want to access this one。Okay。

 what I mean by write essentially means some color want to call the append to write something into that internal collection。

Okay， so we can use the Q dot think。Okay。Just like this。Okay， and of course。

 we can also see Q the sink。Here。Okay。Does that make sense？Now we have a dress。Collection， okay。

But so first， we want to try to， you know， improve a little bit upon this one。 So first thing。

You need to notice is for the append function。 Okay， right now， we are using the sink。Okay。

But the problem is， you know， what if， like， just imagine what if we already like there are thousands of threads trying to。

 maybe we have already thousands threads to read from this collection。 And also。

 we want to append append on this collection。 There are already like lots of threads trying to do that。

 Okay， now， what if we want to append something。Okay， in some other threads。

 So this thread is gonna be blocked because it's a sync method and all the。Well。

 you have like lots of tasks before that one。 Okay， so you got a。

 you kind of blocked for lot for a long time。 Okay， so for the append action， you just want to say。

 okay， I want to append something to that collection。And that's it。 I don't want to， you know。

 read anything back。 just， you know， do some action whicht doesn't return anything。 So in this case。

 I can try to improve that a little bit by replace this sink one with a sink。Aing。Okay。

Does that make sense so far？So when the caller trying to call the aend function。Okay。

 just gonna submit the task and return。 Okay， it won't block the current thread。Okay。

 so kind of a little bit improvement upon the original version。Okay。Now。There's still a big problem。

So we are using the0 Q to achieve a thread safe collection。It is assert， okay， but our problem is。

 we also want to concurrency。ok。Right now。Well， even though it's a threat safe。

 but when we are trying to access this data and or append this data to this internal to this collection。

 we don't have the benefits from the concurrency。Because all the action is serialized。Okay。

 so any idea how were supposed to improve on this one。No， just simple one。

 change the serial queue to your concurrent queue， right。Well， it's a start， but you're gonna see。

Other problems？Okay， so let's first try to change this to concurrent one。Im trying to invent this。

 indent this in a little bit。 Okay， so now you can see we have a concurrent queue。

Now you can get the benefit from the concurrenrency because they dispatch things concurrently。Okay。

 but but now。The problem is。Well， again。We can have data risk in this case。

 It's not that safer anymore。Does that make sense？You can take a look at this。 well。

 just like let's let me see，'s okay。Actually， let me try to go back to the X code。



![](img/ca7fc551b0a286fa28d318457e7fd04c_4.png)

Sorry。😔，那され。The slide。Okay， let's take a look at this。



![](img/ca7fc551b0a286fa28d318457e7fd04c_6.png)

Snnaario。Okay， so right now we have a concurrent， dispat queue。OkayAnd for example。

 right now in that queue， we have multiple actions。

 first one is going be a read and next is a pen and followed by twoth grid operation。Okay。

 so what if now we dispatch the read and a pen and the next read。To three stress， cause well。

 it's a concurrent cure。 Okay， you can do things concurrently。But now you can see again。

 now it can interleave between read aend。Okay， which again， cause the data risk problem。

Is that clear why the data risk can be a problem in this case？Okay。Now， let's take a look at the。

Kind of rewind of all the process we have done。 we have done so far。

 And think about what kind of behavior we actually want to achieve。Okay， so first。First of all。

 we want to make it attractive。 Okay， it's our goal。in other words。

 there's no data risk even with concurrent access。But however， well， you can。

 you can now make the append concurrent。Okay， so at the same time。

 we want to utilize the power of concurrency， which means we want to concurrent read。Okay。

 but serialized aend。Okay， so a kind of combination between two different approach。Okay， so in short。

 in short， we want to concur read by serial right in this is going to be a pen， okay。And。

People often use the special lock to achieve this behavior， and they usually named as read。

 write lock。ok。Are you guys familiar with that one？So， I mean， in some language。

 they provide this lock in their standard library。 for example， I believe Python have one。

 just name as R W lock。 stands for read write lock。 Okay， so by using this lock。

 you can achieve a behavior where you have a concur read， but serial right。 But again。

 you're gonna use a lock。But in this case， we are going trying to use the dispatch queue and achieve a lock free。

Reriite lot kind of behavior。Okay， now let's take a look at。

This new concept is called dispatch barrier。Okay。Now。

 the orange block stands for a task with barrier flag。Well， in this case。

 it means we want to make this task as some sort of barrier。 Okay， we gonna explain。

 we gonna explore the barrier later。 So right now， you can see。

We have all the all three reader operation here。 Okay， they just like normal tasks。 Okay。

 but we have a the append operation。 But in this case， a pen is gonna act like a barrier， so。

And you can see all the right operations are marked as barriers。

So let's take a look at the behavior of a barrier。 So what does that mean to to be a barrier in this case。

So a barrier follows。3 rules。 Okay， so first rule is when you're trying to add a barrier to con dispatch Q。

 Okay， the Q delays the execution of the barrier block and any tasks submit before the barrier until all previous submit tests finish executing Q。

Okay， so in short， it means。When the dispatch queue saw a barrier in the queue。Okay。

 it's just going to wait and trying to finish all the task before。Okay， and when it reaches to the。

 So now let's go to the second rule。 when it actually reaches to the barrier task。 Okay。

 youre gonna execute the the barrier task，1 by one。Okay。

 now the last rule is when you actually finish all this barrier block。Okay。

 the queue just re to its normal behavior。Okay， so like if it's a concurrent queue， now。

 when the barrier block is finished， now you can schedule things concurrently again。ok。

Is that clear all these three rules so far。Okay， that's from the Apple's official documentation to describe the behavior of a barrier。

Okay， now let's take a look at how the barrier。 So how all these three rules apply to this scenario。

Okay， so again， we have the same situation before。Now， first。We gonna。Just let you guys。

 let you guys guys。Make a guess。 So what kind of behavior behavior we're going to have right now。

 So what if we want to schedule things from the concurrent spectrum right now。So， yeah。

Everything I been tell the。very down。た。さすごい。Yes， exactly。 So in this case。

 first thing we're gonna schedule is the read。 But since the append， the second task is a barrier。

So you're gonna leave that alone。 But just schedule one task， which is gonna be the read。 Okay。

 so even though it's concur this pet Q by it kind of hits a barrier。 Okay。

 so you only ask you the read。Okay，Now when the read actually finished， it goes away， right。

 now we can ask you the barrier block。Okay， in this case， following by the second rule。

 the barrier block again， should be executed serial。Okay， now， so maybe in this case， we。

 the dispatch queue kind of schedule the barrier to the second thread。 Okay。

 maybe you can go back to the thread of one。 Okay， it's not defined。 Okay。

 it depends on the implementation， internal implementation of the grand dispatch。Okay。Now。

 when the app were actually finished now， this queue can return to the normal behavior。

 It's a concur queue。 Okay， so you can schedule both read operation concurly。Okay， is that clear。

 support Paul。Now， let's take a look at another example in this case。 Okay。

 now we have two radar operation， followed by two aend operation。 and this two append operation。

 again， gonna be marked as barrier。 Okay， and followed by two read operation。 again， soon right now。

 for the dispatch queue， we have three threads available。Okay， to schedule things。So first thing is。

 what's the concurrent queue？So it's gonna， well， trying to dispatch to read operation。Currentently。

Okay， so now you can dispatch two read option to this thread 1 and third2。 Okay。

 but now it also hits the barrier。 So you're only gonna schedule this two instead of three。

Okay now when this two finish。When this two， when this two task finished。

 now the concurrent dispatch queue can actually execute the barrier block。 But again。

 the barrier block gonna be executedd one by one， okay， so。First。

 gonna dispatch the first panel operation。 And when， when it finished。

 you can schedule the second one。 Okay， and when all this barrier block finished， finished， Okay。

 now it resume to the normal behavior， which is gonna schedule things currently。Okay。

 is that clear so far。Okay， so。After knowing these concepts。

We can take a look at how the syntax looks like when we're actually trying to use this barrier feature。

Okay。So you can see right now here。When we trying to。I mean。

 execute some tasks with the barrier flag。 Okay， we can put a flex。

In so the A call can takes a flex argument。 Okay， In this case， you can go with diber。

 There are actually， well， some other flags。In this， in this flex。

 you can take a look at the documentation and explore all different behavior with other flags。Okay。

But today， we're just going to talk about the barrier。

So this is how you actually to create a barrier block。Okay。Now let's try to use this concept。

 use this barrier to achieve lock free concurrent read， but with serial， right？



![](img/ca7fc551b0a286fa28d318457e7fd04c_8.png)

Okay。

![](img/ca7fc551b0a286fa28d318457e7fd04c_10.png)

Let's go back to our S code。 Let's take a look at this thing。 Okay， now we have concurrent Q， right。

 but again， this one is gonna， this one is not stress。

So any idea how we use the barrier to solve this problem。Any idea。一。Yes， exactly。

 so we can put a flex。Here， okay， and this flag gonna be barrier。Okay。Now， we have a dress。

Collection， but at the same time， it support concurrent read。Okay。

 so when it comes to the app pen operation， which is gonna be a right operation。 Okay。

 it behaves like serial operation。 But when it comes to the read， you can ask concurrently。

Is that clear how we achieve this behavior？Okay， if you're interested。

 you can go online to check the right lock。 Okay， you basically have the same behavior as we as like。

 what do we have done right now。Okay。

![](img/ca7fc551b0a286fa28d318457e7fd04c_12.png)

Okay， now let's go back to this one。

![](img/ca7fc551b0a286fa28d318457e7fd04c_14.png)

Now， some notes regarding the dispatch barrier。 So first， well。

 it's pointless to use a barrier in on a serial queue。Okay， cause， well， it's a serial cu。

 no matter what you， you've done， you only， you only ask your things serially。 Okay。

 so barrier has no， you know， effect on the serial cu。

And the second one is it's really dangerous to use the barrier on a global cu。

 So whenever we want to submit a task to the global queue。Do not use barrier， okay。Well。

 at least right now， I didnt I I cannot think of any use case you。

 you want to use a barrier on global queue because it's really dangerous。

 You don't want because the block the global queue is kind of shared by the entire system。

 You don't want to block that。Okay， all the apps。Other system resources may might kind of use that queue to do some critical tasks。

 Okay so don't do that。Now， let's take a look at some other codes in the by using the grand Central dispatch。

 Okay， so we have seen the acing weight version。Of using the U session before。

 right now you can take a look at how we in， I mean， I mean， in the old world， like a few years ago。

 how we can achieve this thing by using grand Central dispatch。So the U session also have a。

 the shared instant， the shared instance also have a something called data task。Okay， and internally。

 that data test actually gonna kind of using this grand central using the dispatch queue Okay。

 to dispatch the test to some background thread。Okay。And this thing。Okay。

 you can see this trail enclosure， okay。At the end of this data task。

 usually we call that as completion handler。Okay， so actually。

 I have done something similar before in the lecture when were trying to create a actually。

 and let me show。

![](img/ca7fc551b0a286fa28d318457e7fd04c_16.png)

![](img/ca7fc551b0a286fa28d318457e7fd04c_17.png)

So let's go back to our project。Okay， so let me see where to find this one。Review model。Yes。

 take a look at this one。 So we have defined something called load image。Okay。

 and it takes a argument since in this case， going be a closure。Okay。

 were gonna ask you this closure when we actually fetch something back from the remote server。

 And this one， usually， we can call that as completion handle。

 It means what kind of behavior or what kind of code we want to ask when the entire process is finished。

 okay。😊，I that what I like。The concept of。Completion handler。Al right。

 just some fancy name for certain type of closure。Let's go back to the keynotes。



![](img/ca7fc551b0a286fa28d318457e7fd04c_19.png)

Okay， so is that clear。 So this function block gonna。 So when you submit a data task。

 you're gonna like in the background， you're gonna trying to communicate with the remote server and trying to fetch some data back。

 Okay， and when the the process is done， you're gonna actually execute this closure。Okay。

 you passed in。In this case， you， you're gonna check the arrow， right， in this， you can see here。

 you can check the arrow。 Okay， you can also grab the data in this data gonna be optional。 Okay。

 so you have to first check the data and。In the end， you can use the data。 For example。

 you may use the data to。 well， after this on U I。Okay， and of， of course， you can see in this case。

 we have to make sure all the U updates happens in the main thread， which I already mentioned before。

 right， And by using the grand central dispatch， you can use the dispatch Q do to push all the tasks to the main thread。

Okay。Is that clear。Okay， now let's move to the swift concurrency。 Okay。

 the swift concurrency consists of the major consists of three concepts。 First one is gonna。

 First one is the aync await keywords。 Okay， the second one is called task system。Okay。

 and last one is called actor model。 Okay， we're gonna go by all these three things，1 by one， okay。

But first， let's ask a big question why， why we want to concurrency。

 because we already have the grand Central dispatsion。Right， we have thisparity Q。 We can do concurt。

 We can。 We can achieve concurrency with like a great tool。 Okay， but thing is。

The grand Central dispatch also have some problems。

So let's actually take a look at the Swis evolution proposal， which is labeled as 0296。

 okay this is a proposal where people initially discussed the proposal of supporting structured concurrency by using the acing away keyword okay。

Any of you know about this suit evolution thing。Yeah， okay。

 so basically it's kind of Github repository。 Okay， where people can submit their proposal。



![](img/ca7fc551b0a286fa28d318457e7fd04c_21.png)

Okay， let's take a look at this thing。Mmhm。Here we go。

 So this is the original proposal for making tools like for supporting the acing await。 Okay。

 and they made some really nice example to explain why we want this behavior。

 why we want this feature instead of using the old grand sandwich displaypat。Okay。Now。

 first problem here is something called pyramid of doom。So。In the previous slides， you have a seen。

How we can use the completion handler。 Okay， to execute something when the asy task is done。 Okay。

 But the problem is， what if you have like multiple。You know， function call。 They are all a think。

Okay。In this case， like， for example， like， assume let's assume they all support like completion handler。

But， but like doing that， you can have a lot of nested。Function call O。

 and all this nasty function actually is some。Comp handler， for example， in this case。

 we can call something like load web resource。 Okay， and it takes， well， it's the a thing first。

 and it also takes a completion handler， okay。And inside this completion handler。

 when we actually retrieve something back， Okay， we can also again， cause a load web resource。

 In this case， we're gonna load some other data。 And again， it's a asyn function and take some other。

Well， takes another completion handler。 Okay， and you can see all these things got nest。😊，You know。

 inside each other。 And it's really ugly。 And it's really hard for you to actually to reason about how the cold flu actually。

 you know， works。Okay， well， I mean， in this case， it's really simple example。

 But when you do lots of other stuff， you can get really， really complicated。Okay。

So as you can see here， we imagine， makes difficult to read and keep track of where the coal is running。

Okay。Now， another problem is。The error handling can be really a big problem。

 P in S when you're trying to use all these completion handlers。Okay。

 so let's take a look at this first example。Where people use the guardlet to check the arrow。Okay。

 you can see again， this is the well， kind of similar scenario than than the previous example。Okay。

 but in this case， well， let's assume the data resource here is gonna be the optional。

So you have to do lots of。L you know， error checking， like option un wrapping here。 Okay。

 and you can see the in code。 know， looks really ugly in this case。🤢，ok。

And the structure is really complicated， and sometimes it's really hard to follow。Okay。

Does that make sense。It can be a problem， okay？Now let's skip this to。

 I haven't gone go over the results， but skip this to just some different style when to do thearrow checking。

 okay。Now， we also gonna skip the problem with。 But if you are interested。

 you can go over this proposal later。 Okay， and to take look all the cases they mentioned。 Okay。

 let's take a look at this。Problem 4。 okay， So they say many mistakes are easy to make。 Why is that。

 for example， in this case。We are using the garlic to do the error checking， right。But。I mean。

 if it's in the else branch， it means this data resource is well the option is is a new。 Okay。

 it means something goes wrong。 Okay， nothing goes back。Okay， in this case， of course。

 we're gonna return。Right， we just stop right here。 The thing is， when you apply completion handle。

 Usually， you want to do some error handling or special things when this entire thing complete。 Okay。

 so you should， usually you should。😊，Call the complete handler before this return。Okay。

 but you can forget this one easily， cause well， there are lots of error checking happening。

 And you can see all this nested within each other。 And it's really hard to follow。

 You can forget that easily， okay。And when you forget this thing， actually， it's really。

 really hard to de。You just cannot remember you， you kind of miss one line of code somewhere。 Okay。

 and you didn't see， you know， when you sometimes you see nothing is happening。

 you may wonder whys the， where's the bug， but it's just missing one line of code here。Okay。Now。

 so this is like。Majorly。You know， several problems。Why and this problems。

Make people thinking like we might want a better version。A battle support for the concurrence。 right。

 so people made this proposed solution with a think and a weight。Again。

We can see this is kind of similar example here。 We have to， you know， process the data somehow。

 right， And in this case， we have the acing weight， and we can。You know， design this。3 functions。

As a sin function。Okay， and when you actually program this。嗯。Function， you can see all these things。

Just like some natural， you know， programming in a a single thread scenario， right， just one by one。

 You can see the structure clearly。Okay， there's no more confusion when you nest the things。

 nest like all the completion handle， all these closures within each other。Okay。

 is that clear why we want the acing weight。Okay， so。

When people started talking about acing with in the Swif， the major goal is not the performance。

 because actually， the grand Central dispatch。Has a great performance。Okay。

The major problem they want to overcome is the readability of your code。

That's the reason why this acing away the s concurs exist。



![](img/ca7fc551b0a286fa28d318457e7fd04c_23.png)

Okay。Now， let's talk a little bit about the concept of structured concurrency。Okay。

 so how many guys have heard of this one before。Okay， so the again。

 it's just some fancyncing terminology。And when you， when people see something like as structured。

 it means you can do something in a natural language flow。Okay。So， for example， in this case。

The concurrency can be achieved in a natural cold flow， And we call that structured。Wei， okay。

And actually， we have been using or we have been programming。In a structured way， for a long time。

Okay， cause we have we have the E L statement， right， We have the switch statement。 Okay。

 we can call the function cough， which internally gonna jump to some， you know。

 some line of instruction on the CPU。Okay， and with all this power。

 we call this as structured programming。 Okay， in comparison。

 non structured programming may use this go to statement。Have you like。

 are you guys familiar with the go to statement。So kind of jump to somewhere in the code。 Okay。

 and this is。Non non structured programming style。Okay。Now。

 so it's kind of like similar to the Grand Central。 like the usage of Grand Central dispatch。 We。

 we pass lots of completion handler， right， and you can。 Well。

 the complete handler can be executedd sometime in the future。 Okay， it's really hard to trace。Okay。

 so as I mentioned， like however are using the grand Central dispatch for the concurrence in is still a non structured way of programming。

 Okay， despite the entire language actually supports the structured star for a single threaded scenario。

Okay。Not again， well that's a some cool example from the previous double of D C。 And you can see。

 well， this is an example of using the。Grand Central dispatch。 and iss really ugly。 actually。

 lots of things you know， nest with each other。 Okay， and you can。Have a simplified version of that。

Okay， again， this is the example from double D C。 And this is a simplified version of the。

This function called fetch some news。So the text is maybe a little bit small because it's a screenshot。

 but you can go these slides later， okay。Now， let's talk about the asy await。Okay， the acing weight。

 they're just two keywords。Okay， they provide a structured programming style for the concurrency。

 but it does not come with this sport of concurrency。Okay。Majorly。

 it just provides the structured way of programming。But does not work concurrency。 Okay。

 it's kind of two concepts。 But anyway， when you're trying to do things like more applied。

 you don't need to worry about these things。So the acing weight is integrated as a language feature of swiftif。

 Okay， so that's why people call that as swift concurrence。 It's right， In into the compiler。 Okay。

 you want， when you want to achieve the acing weight。

 you usually need the native compiler to support this feature because the native。

 the compiler need to translate the corresponding function call into some sort of state machines。

 But anyway， if you don't understand this concept。 it's okay。

 So it's kind of relate to the internal implementation of the acing await。Okay。just wonder。

 like how many guys have ever tried to look into the how the way it actually works behind the scene。

So it' kind of the huge state machine。 That's really， really interesting thing。嗯。I haven't actually。

Take a look at the， actually， when you cannot take a look at the swift because it's。

 it's not really open source。But the implementation of acing within rust is really fascinating。Okay。

 basically， well， basically the steam machine。 But anyway， if you're interested。

 we can discuss this one after this class。 So let's go back to the swift concurrency。

 And now let's go to the next top is task。Okay。As I mentioned before， this acing of weight。

There are just two keywords。 Okay， They does not come with the concurrenneage sport。Okay。

So we have to use something called task。Okay。In this case， take a look at this example， we have。

 you have seen this before， which theres a kind sort of the view where we make the editorial feed view to display all the images。

 okay。And take a look at this case when we want to call the weight function。Okay， in this case。

 it's gonna be a load editorial images。 It's the ayn function。We were gonna， it's aable。 Okay。

 so we're gonna await on that function。 But this case。

 we use this one in this function called on appear。Okay。

 do you think this is actually gonna work or not。Okay， so the compiler， well， of course。

 I gonna give you some arrow。 It says invalid conversion from the asynnc function to some sort of synchronized function type。

So the reason is， by default。All the code you have seen so far。

They are living in the synchronized context。Okay， so when you want to start some task， you know。

 in a concurrent concurrent context， you have to be explicit。Okay， in this case。

 we can use this concept of task。So now let's， let's take a look at this new thing。

We can create like manually， explicitly create the concurrent context by using this thing called task。

It takes the closure。 and inside this closure it support the full concurrenency context。O。

So this one is actually well equivalent to when you're using the dot task。They are equivalent。Okay。

Now， of course， you can set priority for the tasks。 Okay， so wow。

 the task can take a parameter name as priority。 Okay。

 you can take a look at the documentation of this class， and there are some different options here。

 So for example， in this case， we're gonna use the user initiated。Okay。Now。

 let's take a look at some features， language features。 First of one is' called asynlect。Okay。

 so let's take a look at this thing。 So zoom， we have some function called called name as calculation。

 and this is an asyn function。 We can wait on that。

 and we're gonna await this data to be later assigned to this result。Varariable， is that clear？Now。

 well， of course， you're kind of living in some function call right， in some definition of function。

 So you have some preceding statements。 Of course， I have some following statements， okay。Now。

 let's take a look at the cold flow in this case。 First， I。Ascu all the preceding statements， right。

 And when it reaches to this calculation， Ca you're gonna wait on their function call。 Okay。

 so you kind of wait the calculation to finish。In this case， the task system gonna suspend current。

 well， current execution of your function should suspend that and to do something else。Okay。

 until your calculation function actually return the value。Now。

 you can assign the value to result and resume this phone， this one， this function， okay。

And when it has a valid result， you gonna actually execute all the following statements。Okay。

 is that clear。Now， there is some problem like there are some improvements we can have because right now。

From the color level， we can see this thing still kind of supported the concurrency。

But in the internal level of this function call， this thing。

Well kind of askd all different function serially。 because when you reach this one， you have to wait。

Okay， but you may want to sometimes to do some another， you know。

 additional heavier task after this result。 But you're gonna use the result maybe later。 Okay。

 so you don't want to wait so long。So now let's take a look at this function， sorry。

 the feature called aynnc let let's change this syntax to this one。

So now we have say as single lag result。A same symbol with the calculation。

 But there's no a way to key what before the calculation。 Okay， now， of course。

 we have preceding statement and following statements。 Now， let's take a look at the。Code flow。

 again， we're gonna first start with the proceeding。 execute all the preing statements。Okay。

 now when it go through the calculation with a sync la。

Go actually create a child task and run things concurrently。Okay。

 so we are not block the current execution。 So the code actually can。 Well， in this case。

 the calculation just gonna assign a placeholder value。 It's not really valid value。

 just some placeholder。Okay， to the result。Now， the scene st。All these code are still executedd。

 Okay， re an interruption。And you cannot ask you all this following statement until you reach some。

Point where you actually want to use this result。Okay， and you see a weight result。Okay。

 and when you say await result， of course， you' gonna await the calculation to finish and actually assign the final concrete value to this one to replace the previous。

 you know， the placeholder one。Okay。Of course， you can do other things concurrently in this block。

 like say， following statements。

![](img/ca7fc551b0a286fa28d318457e7fd04c_25.png)

Okay。Actually， we are running of time。 so we can stop right here。 Actually。

 if you guys interesting to take a look， a quick look at this。



![](img/ca7fc551b0a286fa28d318457e7fd04c_27.png)

Example。Let me see。 Actually， I created entire new project here， because。

The playground seems to have some bug with the Su concurrence right now。 So I create entire project。

 But you can see first， I have some， I have a function name as wrong task。Okay。

 I basically called the fetch result function and print something out。 print result out。 Okay。

 and the flash result have two calculation。 Okay， the first calculation just gonna sleep maybe  two seconds and second one just gonna sleep。

 again，2 seconds。 Okay， and they're gonna print the start and finish。Okay。

 and the first calculation gonna return  one。 second calculation gonna return 2。 Okay。

 and inside is F result， Im gonna add this result up and add 3 after that。 So。

 the result should be 6。one plus two plus three should be6， okay？

And you can take a look at the example here。 we just used a weight in both statement。O。

Is actually trying to run this thing。And take a look at the council。Here we go。

 You can say it started with test one。But have to wait。Okay， you have to wait to finish the test one。

 and then you can start the test 2。And you can see it takes four seconds to finish the entire task。

 actually， we can cut it down to two seconds with the asynclet。

 but we're going to go over this in next lecture。

![](img/ca7fc551b0a286fa28d318457e7fd04c_29.png)

That's over today， sorry， for the late。