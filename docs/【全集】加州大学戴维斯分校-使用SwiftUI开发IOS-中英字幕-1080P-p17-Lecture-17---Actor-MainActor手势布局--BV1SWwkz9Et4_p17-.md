# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p17-Lecture-17---Actor-MainActor手势布局--BV1SWwkz9Et4_p17-

All right。So sorry guys for not being here to do the our officially last lecture。And。Actually。

 let's just jump into today's topic， so today we're going to finish up quickly finish up what we left last time。

 which is about actor model and it's just going to be a brief discussion over the actor model so there's still a lot of things you know happening behind the scene。

And we don't really have time to talk about this in this quarter。

 but I do highly encourage you to go over on your own where you yeah， I mean。

 if you are actually want to you know， further explore the our development world。 Okay。

 actual model is really important and there are lots of things we will not be able to cover okay。No。

 that's。Pick up from where we left last time。 Okay。

 so last time we mentioned that all the calls inside an nectar are always synchronized okay or always executedd synchronously。

Okay， so let's take a look at example to say what I mean by this one。



![](img/dc38de7defdf726ad9690d3edf071a71_1.png)

Let's navigate to our X code。So。Just kind of recap to take a look at this actor counter。

 this actor counter what we defined before， okay， and we also have a class which is going to use this country to and also we have this task group to initiate concurrent the tasks。

Okay， which gonna call the increment on the counter。 Okay， on this counter， actually。Okay。So。

By using the actor， we already solved the concurreency issue， right？Now。

 let's take a look at what I mean by， you know， all the internal code are synchronized。

 So take a look at this one。 Okay now I have extension。

Okay extend on the counter and I defined a function name as increment2。Okay。

 and inside this increment too， I essentially just increment called the increment。

 which or define the previous class， just increment by one， okay。

 increment of value to target value Okay just repeatedly call this increment multiple times。

It's quite straightforward， okay？By using a full loop。Now here we go， we use the increment。Okay。

And by using this increment， I don't need to put the like the weight keyword before。 Okay。

 because by default， all the function call inside that actor are like by default are synchronly executed。

 Okay， so the swift node the context。 So you don't need to put the weight or a sync before that function call。

 If you are calling that you are calling that function right inside that other function defined in that actor。

 okay。

![](img/dc38de7defdf726ad9690d3edf071a71_3.png)

Okay， now go back to the slides and again， take a look at this description。

 so it says cars inside nectar are always synchronized。



![](img/dc38de7defdf726ad9690d3edf071a71_5.png)

Okay， is that clear。 and there's a a statement Well， this is again。

 if you are not familiar with Swif or any， you know other language before that might be a new thing to you。

 so assert。Is a special function， which in this case essentially says the talking value should be equal to the self the value after I repeatedly ask you this increment function。

 Okay， if it's not， okay， if this one returns false， it just gonna crash your app。 Okay。

 so a third can be really useful when you want to test your program because sometimes because well。

 when you're testing your program， you want。You you want to spot the bug， right。

 So you want your app actually get crashed so you can find， you can pinpoint the problem。Okay。

 so that's how you use the assert。Okay。Now， there's one more thing I want to mention is this one。

 this yellow one is a result of call to increment is unused。Why is that。

 so let's go back to take a look at this increment function， okay， where we define this function。

I said。Function increment， and this function takes nothing but returns an integer。Okay。

 so you return something。 But here， when we use this function call。

 I don't care about what kind of thing it returns， right， I just call that。Okay。

 so it give it it give the compilers which compiler gives me an error。 it's not the error' warning。

 I says result of call to increment is unused。 Okay， so there's several ways to silence this thing。

 First thing you can do is do something like this。Okay。

You can see I call the increment function and assign the return letter to something。 I don't care。

 Okay， with this underscore。 Okay， this underscore， we already mentioned this before。

 brieflyly mentioned this before。 essentially， it means I don't care。Okay。

But there's a more elegant solution。Like if in this case。

 I already known that usually like for the most of time。

 user may don't want to use the return value here。 So I can go back to the implementation of this function。

 And before the fun keyword， I can see at discardable result。Okay。

 it means the results usually doesn't matter。 Okay， but if you want the return value， Okay。

 you can use that。 but usually if you don't want that， it's okay， Im gonna silence that warning。

 Okay， that's how I use the increment。Funing without having any warnings， okay？No。

 let's go back to our slides。

![](img/dc38de7defdf726ad9690d3edf071a71_7.png)

エダ？

![](img/dc38de7defdf726ad9690d3edf071a71_9.png)

Take a look at the next one。And you can explicitly break the isolation Okay。

 what I mean by isolation it means， I mean， the actor actually isolate every operations when you access the internal when when you are calling the internal functions or accessing the internal values。

 okay。It has the isolation。So。So but you can also you can explicitly break the isolation by using the keyword code now isolated Okay。

 let's take a look at the example here。Okay， so again I can extend on the counter。

 of course you can also define this function right inside the actor it's total valid， okay。

 just for clarity， I use the extension here。And I define a function in as dummy print。 Okay。

 this function print some。Print something。 okay， and you can see in this function， I don't use。

 I don't really use any internal value， any local value defined in the actor。 and I don't call any。

Like internal function defined in the actor。 Okay， In that case。

 it's totally safe for the color to call this one in a non isolated way， I mean。

 which means calling calling this function without explicitly using the await keyword。 Okay。

 so I can use this keyword says non isolated。By doing so， when I call this function。

 it just says counter dot dommy print， okay you can see there is no more away keyword before that。嗯。

Now， let's move to the next example。 Okay， so this time。

It's still the dummy print and I still want to mark that as not isolated。

 but this time I just print the value and the value which is a local variable I declared in the actor counter。

But this is， this time， the compile is just gonna give you some errors。 Okay。

 it says actor isolated property value cannot be referenced by non isolated context。Okay。

In this case， swift compile can be smart enough to spot the problem inside your code。

 it says you are referencing some non isolated。You are refer some。

 well supposed to be isolated variable。 Okay， but you market that as non isolated。

 which is not really a safe operation and it's not allowed。 Okay。

 so you're gonna give this own error。 And well， you won't be able to compile your project。

In this case。Now， the non isolated key has lots of other use cases。

Sometimes you might want to use exclusive want to use this not isolate keyword。 Okay。

 let's take a look at another example。

![](img/dc38de7defdf726ad9690d3edf071a71_11.png)

Where we actually need the non isolated keyword， okay。

 you can see this one is what we defined before okay。sorry。

 what I show you guys before by using the isolated okay？Now this time， let's again。

 create an extension。Okay。And again， I'm going to extend on the counter。

 and this time I want to implement the two protocol for this counter。

 First one is going to be equitable。ok for呃 for呃 let诶。

When we want to make the counter a actor class or you not to conform to the equitable。 Okay。

 essentially， we're gonna need to provide a function。 It's a static function。 Okay。

 and the function name is equal， equal。 Okay， essentially， just provide a method to let the。You know。

 this actor know how to compare between different counters Okay， in this case， I can just say。Okay。

 as you can see， when we define this one， we already have the I。 Okay， so we can utilize this idea。

 I can just say right hand side。Right。Backagingです。I can see right hand side at the I D equal vehicle cool。

Right hand side the I D， sorry， Left hand side I D equal equal right hand side I D。 And of course。

 essentially， I get rid of the return key here。So it turns a Boolean expression。Eval to Boolean。

 okay， I think it's pretty straightforward hu。Now， we have implemented the equitable。Potocol。

 so how about we want to implement another。Poriccol， which called Hasable。Okay。

For anything to be conform， to be conform to Hbo again， it has to provide some functions。Okay。

 let me see okay， so the autocomp didn't give me any help。But let me tell you。

 so for anything to be confirmed to Huible， it has to provide a function and harsh in2。Okay。

 and in this case， you can just say harshsher dot combine I D， okay。I mean。

 this function is pretty new for you， I believe， and you can see this harshher。

 the type is a harsher type and it' marked as in in and out。It's a pretty new concept for you。

 but it's okay to just leave it here。 So you just know the high level high level concept for this one。

 So essentially I use a harsher function。 Okay and calculate the harsh value based on the I D okay。

 this I refer refer to the local variable， the local local property I， okay。

 so I use the harsher function。 Okay， and calculate the harsh value based on such I okay， but。

There's some problem to implement this thing you can already see there's a warning it says actor isolated instance method。

 blah， blah blah can use to satisfy a protocol requirement。So the thing is， this thing is harsh。

 which is marked as in and out。Okay， this thing， the swift reactor system cannot guarantee this harsher。

Insance can be thive。 Okay， it's not isolated。Okay， in this case， this。

 this function has to be implemented in a non isolated way。 In this case。

 you're gonna have to provide a non isolated function to expose about the non isolated case。 Okay。

 that's how you implement this。

![](img/dc38de7defdf726ad9690d3edf071a71_13.png)

Now let's go back to the slide hand tick。 and yeah， that's。

 that's another example I show you guys where we might want to use this non isolated keyword。Okay。

 now let's get let's jump over to the。To what we have discussed。

 we just scratch the surface of the actor system and there are still lots of things。

You may want to know if you really want to use this actor too。You know， achieve the concurrency。

But anyway， we're just gonna jump to another topic。

 which is gonna be some special actors already exist in our system when sorry。

 already exists when our when our app is running， okay。

 and the main actor is one of that special actor。Okay。

The main actor will execute all the tasks on the mean thread， just like the M dispatch Q。 Okay。

 they have kind of similar purpose。 Okay， they're both serialized everything， okay， and they both。

Execute tasks on the main thread。Now let's take a look at some example to show you how to ensure the function can be run on the well be on well be run on the main thread。

 Okay， you can do well several ways。 So first thing you can do is mark the function with at mean actor。

Okay， in this case。In this case， when you call that function， you can see a weight， okay。

 so this at me a actually internally transform this normal function into a aInc weight function。

And well， the other approach you can。You know， you can choose。

 Its actually call a weight me a dot run。 Okay， you already seen both cases before when we talking about the Web URL。

 okay。不会。There's another approach， you can also mark the entire class with this admin actor。Okay。

 by doing so essentially it kind of。It kind of serials all these operations。In that function， sorry。

 In that class。 and all this function will be assured to run on the main thread。

 which well will be run on the main actor and actor mean actor gonna run things on the main thread。

 Okay， however。In this case。This non isolated fetch data function can be an exception。

In this U helper， when we call the update UI or or an update image function。

Both function gonna be run on the mean thread because they should be on run on the mean actor。

 however， when we run this fetch data since is non isolated， okay， it can be dispatched to some。

 you know， other threads behind the scene inside of running on the mean thread M actor because it's non isolated okay that's how I use this mean actor。

Now， there well as I mentioned before， there are lots of things we don't really have time to cover。

 so for example， there is a very important concept。Well， it's at Sible， okay。

 and also sendable Port behind the thing。They are quite essential in this with concurrency。

 And this is kind of support。 This will compile to check whether， you know。

 the data or the closure passed in can be safely can be， you know。Save from data。 Okay。

 and they're quite important。 And also， you have seen before， which called a6 sequence。 Okay。

 and you might want to know something called a6 string， which is kind of。

How you implement the async sequence thing Okay and also youre gonna you want to know about actor reentrency。

 So I briefly mentioned that in the previous lectures。 So when it comes to the dispatch queue。

 everything has to be dispatched in the five or order So when there is some you know higher priority item just get placed in the dispatch queue。

You won't be able to， you know， reschedule the， you know， the higher priority item。

Maybe to the top of to the front of this dis。 it's not going to happen。 Okay。

 but the actor has the entrancerancy。 So therefore， I mean， the reentrancy is very complicated thing。

 Just what I'm saying right now is just some kind of。

use case for the re entranceency so the actor can actually solve the priority inversion problem and kind of prioritize things for you and also continuation is another big concept in the sweep concurrency。

Everything。Inside the swift concurrency is actually implemented in a small unit called continuation。

 Okay， when we talk about the dispatch queue， you can see。

The concurrency unit is going to be thread Okay， so the concurre。

 the dispatch Q create multiple thread and actually schedule things to mount different threads and switch threads back and forth。

 Okay， that's how dispatch Q。You know， manage these tasks。But in the Sw concurrency。

 he has the continuation thing， Okay， and actually run on one thread。 It's not really 100% accurate。

 Yeah can it can also create multiple thread。But thing is。

 it can have multiple much smaller unit inside one thread。 Okay。

 which can also reduce lots of contact switch cost。

Which can be a big improvement over the Grand Central dispatch。Okay。

 and also you may want to know how to bridge scurency and GCD okay and also you may want to know you know the scheduling mechanism behind behind the scene。

 which is quite important to actually fully understand this。The whole picture， okay。



![](img/dc38de7defdf726ad9690d3edf071a71_15.png)

Now that's all the last lecture， now let's just jump into today's topic。



![](img/dc38de7defdf726ad9690d3edf071a71_17.png)

ok。So。Today， we're going to actually briefly discuss about gestures。

 geometry reader and preference preference key。 Okay， so the gesture is quite well34。 It's gestures。

 Okay， and the geometry reader is something。You may want to use to get the size。Of the panfume。Okay。

 we're going to see some examples very soon。 Okay， and the last thing is preference key。

Pression key is a tool to help you to pass data from the child view to the parent view。 Okay。

 we want to pass some data from the parent view to the child view。 You already have some tool。

 For example， you， we have talked about the environment object， right， We can also use。I mean。

 I mean， like use the just pass the data， you know。

 to the child view so childview can't have the access to the data from the parent view。

 Okay it's quite， you know， intuitive way。 however。

 you may sometimes want to pass the data from the children view to the parent view and。That's well。

 I mean。Next case， you want to use the preference key。Okay。

 and also we're going to kind of conclude to our。Class。For this quarter to introduce。

 give you an overview of the entire picture of Su UI Award， the Swif World。

 the art development the world。Of all different framework out there provided by apples， okay。

 now let's jump directly into the gesture part。

![](img/dc38de7defdf726ad9690d3edf071a71_19.png)

So let's take a look at gesture。Now， I create new， entirely new project and economy push to the。

Our course GitthHub repository， okay？So I already have our project open and let's go to this file and adjust your panel okay。

 and you can see in this one， lets me actually resume this thing。Okay， in this one。

 you can see we have a circle which we define here。Okay。And then we have a local variable。

Marked as as state it says is temp。 Okay， we can use this variable later。 Okay， right now。

 the initial battery is false okay。So， the circle。By default。 okay， it's red。

When this is tab is target to true， it going to be turns to green okay？Well， it's quite familiar。

 It quites straightforward syntax here and also had apply a frame here。 Okay。

 it it has a width and height。bo of you know，1 hundred。And in the body， actually， I， you know。

 just put display the circle。 it's pretty straightforward。 Okay， now， let's first take a look at the。

You know， the tap tap gesture。The tab gesture actually we have been using that for quite a long time。

 so we have been using this thing called our tab gesture okay。And when some tap happens。

 I want to trigger this is tap。Andtle this thing。You can see when we tap this in。

The color actually changed。 Okay， this our kind of。Really handy way to apply this。Tap gesture， okay。

 now let me show you a more generic way。Okay， a more let me say advance。

 maybe not a generic way to apply some gestures instead of just tap gesture， so。For every view。

 it has some a view modifier name as gesture and it takes a gesture okay。

 let's declare this view modifier here。And that's see。Created something called tap gesture。 Okay。

 the tap gesture is struck。 Okay， and I create a tap gesture instance here。Okay， and on the instance。

 it has a function called unended。And the upended can take another action here。So actually。

 let me first transfer this into a trail enclosure。Okay， you can see this is the form。

 So the unended is essentially one the thing for the un tap gesture， the closure。

 the un tap gesture view modifier takes。 Okay， essentially。

 when the tap gesture happens and it's ended， what kind of thing you want to do。 So in this case。

 again， I want to tacklegg this。清。Okay， you can take a look at this。 Well。

 meaning it's essential in the。The same thing， right？No。Usually， in your program。

When you actually develop a program。You may want to extract this gesture out Okay。

 so you can create some computer variable。 Let's say tap gesture。 just， you know。

 to make the code looks more cleaner。 Okay， way more cleaner。 so I can see some， sorry， some gesture。

 Okay， gesture is a protocol。 Okay， it's kind of like view。 Okay， when you declare this thing。

 you have to put sound before。 okay。And now， let's see。t just true。

put this thing here when we and use this tap gesture here。Okay。

 now you can see we kind of extract this tape gesture out， okay？No。

 you can resume this scene and take look at the behavior exactly the same。Okay。No。

 let me show you something fancier。Okay。So the tap gesture actually can take。

Some arguments is this count， okay so by doing so， by doing count two。

 essentially means when we double click on this thing。Now it's going to rest this tab gesture。

 so when I click once。Sorry， actually， I going resume this thing。 So when I click once。Just one time。

 click one time。 There's no chance。 Okay， you have to click， double click on this thing。 Okay。

 now you can trigger this unended。 Okay， you can also go 3， which means triple tap。 You mean。

 you can go whatever number you want。Okay。I think that's pretty clear so far。咳。Now， actually。

 let me show you how to apply a long pressing gesture。Okay。Now。

 that's first on of this thing is this at justture state。And it's something called is long press。

 okay， and it's bulloleion。By default， it's a false。 Okay， I gonna explain this gesture state。

Poptyrup later。 So first let's create something called the maybe。Long。As gesture。 Okay。

 you can some gesture。And then I'm gonna see long press gesture， this thing。YoureHere。Okay。

 and it is。That's， okay， let me show you something new。 Okay， on a long pressing gesture。

 I can do something called updating。 Okay， so the first argument the updating takes is a binding。

 Okay， a binding to something marked as gesture status。Sorry， just your state。In this case。

 I'm going to put the binding of its long pricing。Variable okay。

 now let's take a look at this body thing， okay。Let me actually expand this a little bit。

 So this actually， this closure actually passed in。There are three arguments passing。 Okay。

 so first one， it's a Boolean， and we named as。Value and the second one is name as state state and third one we can ignore that right now Okay。

 so let me actually explain this to these three values here okay。So this first value。

Is some value return from this gesture。 Okay， in this case， this value is going be， you know。

 whether the long pressing is happening or not。 Okay， the state state， as you may see before。

 is marked as in and out。Okay， it's in out。Kword A in out variable。 In this case。

 this thing actually is referencing this one。 Okay， they are exactly the same thing。Okay， so。

In this case， I can just say the state。Equals the value。Okay。

By doing so when the you know the long press gesture has something to update it just going to update the state with the value okay and the state is this one is this long it is long pressing variable。

 I mean， there is some actually subtle difference here but you can think of that in this way right now。

 okay， so this state things this one， Okay， there are exactly the same thing passed by reference。

So let's comment out this thing。 Okay， so I can have a。

a nice nice text to display whether this long press gesture is happening。 Okay， now I'm ready。

 Let me try to long press this thing。Okay， oh， sorry， I've forgot to place this。

Tap gesture with long press gesture。Okay， now I'm ready to long press。You can see this flag turns to。

True， and then goes back to false。So what's happening here？

So long press gesture actually gonna finish its。It's how I supposed to put there。Long。

 long press gesture。 gonna mark as finished。When after a certain period of time。ok。In this case。

It has some default。Value for the period of time， which I believe half the second。 Okay。

 so after half the second， Okay， you gonna mark this long gesture as finished。 Okay， in this case。

 the value passed into this one be false。Okay， actually。

 you can just adjust this behavior by setting the minimum duration。min你网。Duration minimum。

 did I put that right。Minimum duration。Okay， maybe I can say two seconds。Okay。

Now resume this one as long do long press， it can say this this time I trigger this for two seconds and after two seconds。

 you know， the state just going to be assigned to false。Okay。

 because you're going the mark as finished。Now， of course。

 sometimes you may want to do a long press for infinite time because you just want the long press state。

Stay here， okay？You can do that to put it the infinite。Okay， for the minimum duration。

That's regional。Now you can see when I do a lump press here。Okay sorry， I moved the mouse。

 so I want to do long press here， you can see。This state still be true。Now。

 when I move this a little bit， you can see this long press gesture got canceled again。 Okay。

 of course， you can also adjust this behavior here by setting maximum distance。 Okay。

 you can explore these arguments on your own。No， that's。Long press gesture。Now， let me see。嗯。

So one thing I might have to mention here is what if I want to apply multiple gesture here？Okay。

 for example， I can apply with two gestures first gesture is going to be the tap gesture， okay。

 second one is going to be long press gesture， okay， what kind of sink can I happen？C。And state look。

So this tap gesture going to be triggered by。Dot tap， Okay， so let me trying to。

Double tap this thing。And they can say heavens。Right， it triggered correctly。 Okay， now。

 what if I want to do a long press gesture in this case， So let me try to do that。 Okay。

 I'm starting the long pressing。You can see， it turns true。ok。

You can see when I apply multiple justices， they can kind of combine。Okay。う。Okay， now。

The gesture actually has different， several different ways to combine their each other。 Okay。

 they are measured their three approach。 first of one is' called exclusive。

By doing exclusively only one gesture， if there are multiple gesture applied to their view。

 one gesture， only one gesture cannot be recognized。And of course。

 you can also adjust the probability gesture by applying something called higher priority gesture。

 but you're going to explore that on your own okay。嗯嗯。

And you can also apply some simultaneous gesture， Okay。

 which means this view can recognize multiple gesture at the same time。

 And also you can do something like。What's that called。まミす。They find all the gesture。

Should be a sequenced gesture， Okay， so something called sequenced。So in that case。

 you can define the。A sequenced gesture， for example， you want to maybe that user to drag。You know。

 the view， but you just have to do a long press before the dragging。 Okay， therefore。

 you can use this do sequenced。 Okay， so just give you guys a higher， you know， conceptual。

View of this ening。You have to explore on your own because we don't really have enough time， okay？

Now， that's。boing。And the。Let's hand。 let me show you guys another gesture called drag。Justture。

Dack just here again。Some。sure。And this time， I'm not to clear this gesture by doing this。

Drug gesture。 Okay， again， we're going to use this upper dating。🤧Okay。Now。

 let's comment on this thing。Okay， again， it's marked as state sorry gesture state， okay。

 its name as Drgged。Translation， okay， it's a C G size。 and by default it's 0。

Now I'm going to take a binding from this drag， the translation，In inside his body， again。

 I'll give the name for these three arguments。Value state。 and the next one is gonna transaction。

 Okay， we don't really gonna talk about this transaction in this case because it's kind of complicated。

 But the transaction actually can help you to define some animation。 if you want to know about that。

Now， let we track this scene。The value is gonna be the drag some you know data returned by the drag gesture。

 Okay， so actually we can take a look at the value Okay and take a look at some members。

 member of sorry properties it has okay， so like it has translation it has predict and the translation has time it has you know predict and location。

 all kind of thing。 And then we going to use this one called translation。Okay。😊。

And we're going to assign this translation to the state and this state actually referencing this one。

 this drag translation， they're exactly the same arguments are same variable。OkayBy doing so。

 we can constantly update this drug translation。Now let's go back to the circle。

 so what if I want to drag this circle around？Okay。Okay can I do that。

 So first thing I'm gonna show you guys， which is maybe a new thing for you guys is something called as。

Offset。Okay。And the offset， actually， as being suggested， cannot offset the view。

 And the the reason I don't， I didn't talk about offset before， because the offset。

Usually just going to only be used when you want to do some animation or gesture， okay。

 when you actually want to lay out things， you may don't want to use this offset， okay。

Now we would have a offset called drag the translation。 Okay it's going to be indicate how many。

 you know， distance we drag this item。 Okay， so we're going to use this thing。D。I drag translation。

 of course， you can also you know， apply offset with something， you know， X and Y。AndYeah。

 that's another function how you can use。 So in this case， we're just going to use this the offset。

 Okay， and then this time I'm going to apply this gesture， going be the drag gesture。Okay。

 that's all for this one for this drag gesture。 let's take a look at this thing so I click on this thing and trying to drag this in。

Okay。Is that clear。Now， when I release that。You can see it snaps back。 Okay。

 it kind of reset this drag this translation to the initial matter。 Okay。

 this is magic actually done by this gesture state。Okay。

The gesture state actually is not really something special。

It only has one additional feature is when you finish a gesture。

 you're going to step back to the initial value and that's all。Okay。So this。

 this is thin case for this long pricing。 Okay， when the long pricing finish。

 it gonna return back to the initial value in this case gonna be the fourth。 Okay。

 if you set the initial value to true， it gonna be returned back to the true when the long price finished。

🤧嗯。Now。Let's take a look at how to apply animation here。No， we just snap back。It kind of。You know。

 you snap back。Sometimes you want some animation。Okay so。You can do the animation， by say。

 the animate。Maybe go with linear。And I'm going to say draggged translation， Okay。

 so when the drag translation changes， I wont add this thing so take a look at this thing。

When I release the mouse。Oh， you an， you animate back。Okay， this is neat。However， the thing is。

When I drag this thing， you know， when I move this mouse a little bit quicker。Okay。

 you can see it does not really follow the mouse。The reason is。When we actually move this mouse。

 you also apply animation and it's a linear animation。 Okay， now that's actually。

This linear with a duration， maybe go with5。Now， again。

 back to our preview I trying to drag this thing。Okay， you can see this。Behavior， way more， you know。

Prominent。Okay， that's affect by the animation。Therefore。

 sometimes you don't want that because when user drag this thing。

 you want to actually stick with the finger and when the user let it go is no。

 animate the you know animation when it goes back。How to achieve that in this case。

You have to take control over the entire update process。During this drug gesture， therefore。

 we might not want to this one。 We might not want to use updating thing。 Okay。

 we can get rid of this thing。 Let's create a new thing。 This time。 it's gonna be a state。 Okay。

 we don't want a gesture state to manage manage the value for us。 Okay， I just want a state。

 can say state war。Drag it。lation。You can comment this。Again， it going be sage size。

Of zero as the initiative。Okay， so without using this stop update this thing。 instead， we can use。呃。

2 functions。 first is unchanged and someone unended。 Okay。

 these two functions can give you more granual control over this entire value updating process。 Okay。

 so this unchanged。Ill be triggered。呃，闻 something well闻上。When some data changes， for example。

 when user actually drag thising out of。The original place， okay， you're going to be triggered。

 and this value is going to be actually quite similar and actually exactly same as this value。Okay。

 so in this case， again， I got。Assign this data， this translation data。To this drag of translation。

 okay？And so what about the ended， Okay， so when ended again， you're going to assign me a value。嗯。

In this case， I don't really use this value。 So when the drag gesture ended， I just gonna， you know。

 simply reset this direct translation to stage size。セージさたゼロ。

goNow let's try to round this in and take a look at this behavior。Weund missing。🤧And okay。

 the dragging is。Working， okay， now how about just Lisa the drug。 Okay。

 you can see this thing snaps back。 Okay， just as what we have before。 Okay， now， since we have more。

 you know， you know， gain more control over the entire process。

 it can be explicit about this snapback behavior， I can say we animation， Okay， so when the ended。

When the drag gesture your end， I can snap back with an animation。Okay sorry。

 I have to resume this one more time so can you can see when I directly this thing it goes with my mouse okay goes actually goes with my finger now when I snap you know release this thing it snaps back with a linear which got up a default animation。

That's how you use this unchanged and unended gesture， okay？And also。

 you can have some other gesture， for example like。Let me see。嗯。

You can also use a gesture like magnification gesture， Okay。

 let me comment on this magnification skill Okay， I have this one as a sge float okay， and I is one。

Okay， so now I want to apply。Magnification gesture to actually zoom in or zoom out this。Circle thing。

 Okay， so actually， let's first define magnification。 I'm going to call this mag gesture。し。

And it has astruct called magnification gesture， and also it has a function called updating。Again。

 I'm going to take a binding from this what's that called magnification scale。Okay。And for this body。

 I'm going see again， value state and。OnB one， I not'm going to assign this。I assign this value。

Directly to the state and this value is going to be the scale you actually you know zoom in or zt。

Okay。Now， let's apply this thing to the。Circle。So。How we actually zoom in or zoom out one thing。

 we first comment this two line out， we can apply a thing called scale effect。

 which you have already seen before， right， So in this scale effect。

 I can use this magnification scale。And I'm going to apply this gesture called what's I called is Mag gesture。

let's resume this thing so how are we supposed to you know？

Zoom in or zoom out in the simulator can hold in the。あ。Firstly。

 you can holding the option key in your computer， okay， and you can see。

This two kind of finger pops up。 Okay， this can help you to zoom in on zoom out。 Okay。

 so now you click and。Drag， you can see this thing zooms out。Sorry， zoom thing， okay。

 and when you release the finger， it goes back。That's a behavior provided by the at Justice state。

Just reiterate reiterate this thing， of course you can。Zoom sorry， zoom zoom out Yeah。

 of course sorry zoom out and zoom in zoom Okay，'s how I use gesture。 Okay。

 so we just gonna stop right here and you know get get over these gesture things actually。

 there are also lots of complicated things how to sequentially change the gestures There's also an option and sometimes you can be really helpful and really important thing when it comes to certain things。

But anyway， we're going to move to next thing called geometrytry Read。嗯 let's。Yeah。So。

I have some skeleton code here， so I have a geometry reader demo。Okay。And I also have an interview。

 essentially just a color okay and this jump this jump reader view it contains an interview and this interview has a border okay well first it defines with a frame as both has both with as 100 had sorry height as 100 okay and it has a border it's a green age border and you can see here green age border okay。

Now， this is kind of standard thing you usually do this with you， right？But what if I ask？

So I want this red， this color always be only half of this parent view。

Always be half of this product。 Okay， for example， right now。

 I have this frame defined by 100 and 100。 Okay， so what if I define I make 200 and 200。 Okay。

 I want the this color have a width and height， only half。

Then this container has only half the width and half the height of this container。View， okay。

 in this case， I want it has a both width and height as 100。If this one is going to be challenging。

OkaySo how we can get this information about this parent of view。Okay。

 we can use something called geometry reader。Okay，And jobs Reader。Takes a closure。

 which gonna be passed in a something called geometry Read proxy。 Okay， in this case。

 I just gonna name that proxy。 You may sometimes you， yeah。

 you sometimes you may want to find a better name for this one。 But right now， lets go with proxy。

Okay。And pro have some interesting。Fake。So first is the proxy。 sorry。

 first is I we want to define this free of this right， Okay。

 to make it only half of this parent view and it can take with。He height。

 you just get rid of this alignment。You can take a wh and a height， so what about the widths。

 so the proxy return actually the proxy。We get from this pro reader has something called size。

 which cannot be the size of your parent view okay and inside this and each size is a CG flow sorry。

成得。Ca completion here， but you can see the size is a Cg size okay Cg size is some sort of structure contains a width and contains a height so I can use this height and'm going use this width and I can take a look at this thing actually it's going be have this exactly same behavior as before Okay now what if I just only want the half of the pair view。

Take a look at this。Okay， now he only takess。Have to wh and have to hide。

but right now it just kind of lives in the corner of this thing okay。

 so we can apply another trick here， I applied another frame to expand this thing。

See MaxWiz do infinite。Okay， now it can takes all the frame offered by its product view。 Okay。

 so actually， there's something quite important thing I don't really have time to cover is the swift UI layout system。

 okay。This is quite complicated thing and different view have a little bit different behavior。Okay。

 and this layout system can sometimes offer。The space for some children's view。

 And sometimes the children can ask for some space in need。 Okay。

 so it's really relatively complicated。 And this trick we apply here to make it make the frame。

 you know， to expand in space。 It's kind of related to the layout system。

 but we don't really have time as you may see right now。

 So it kind of leave to you guys to actually explore in the。In the， you know， in the area。Okay。

 but anyway， is that clear how we can use this job to reader to achieve something fancier like this？

Is that clear okay， so what if I change this you know， frame to maybe 100 and 100， you can see again。

 it still takes only half the width and half the height。Okay for the right inside is childo view。

 okay？It has how we use John Ter Now let's move to the next topic。

Which going to be pretty interesting demo to show you how to use geometry reader。

To achieve something。I mean， pretty decent animation， pretty interesting animation here， Okay， here。

 I have something called test data， which gonna be have a static light variable， instead already。

 name as test colors， which contains lots of different colors， okay。Now， I have a scroll view。

 and this time it gonna be scroll horizontally。 Okay。

 and you can see this is a layout we have right now。 So you basically have a。

A horizontal list of different colors， okay。And you can see the definition of this view here。

So take a look at this and you can pause right here and take a look at this and it should be quite straightforward。

 okay？Now， let's actually use job trader to achieve some。Interesting behavior。Actually。

 let me show you one by one。First， we're going to embed this thing to a geometry reader。

And then we have a prox。Here， and then we got play this frame on the Java reader。

Okay now you can see we still have the exactly same thing as before。Okay。But now。Let me see。No。

I want to apply some。Nation effect。So like for all the elementss followed by the first one。

 you have some rotated effect animation， we can apply that， for example， I can apply this D。

Ting 3D effect。 Okay， it takes two things I。A bit messy。我。Let me try to indent this thing。 Okay。

 so it takes two things。 First one is called angle。 A second one is access。 Okay， for the angle。

 you can go with degrees。 Okay， it takes a double。 So for example， you go with。3030 degrees。

 whatever， let me actually first show you guys a dim and for the axis。And it takes a tuple。

 which contains three elements。All these three elements should be sge float。

 it indicates the axis based on which the rotation should happen okay in this case。

 I want to based on the y axis， which is going to be the horizontal axis， sorry vertical axis。Okay。

So I can put 0。1。Z in this case， I means I'll rotate around this y axis。

And you can see I have this rotation right now， right？Maybe I don't want。なて。诶其先你先。看で。

Rotated in 3D way， okay， sounds neat seems to be a neat trick， right？

So what if I want to when I actually scroll？Through this view， it has some nice animation to rotate。

So we can use this gel trader proxy， okay， to get this behavior， Okay。

 so actually let me put this code right？Yeah。Yeah and explain this afterwards。好。就拜拜天。

Let's take a look at the behavior， maybe you just go with 20。Maybe maybe less。Yes。Here we go。

 we can see in more。Promin the behavior here， how many if you go back to。8？Okay。

 so you can see now we have a nice animation when we scroll this thing。

OkaySo let's go back to the code to see how we actually achieve this so this geometry reader。

This proxy jobs read a proxy can get a。The coordination point。

For some view by using this stuff frame okay and this in the global means I can get this， you know。

 the point of something in a global coordinate coordinate system。

And this min Max means this minimum x value for that view。 in this case， for example。

 we just initiate this thing， okay， this red。Here， okay， this line。

This leftmost line cannot be the mean X。Okay， in the global。

OkaySo actually you can see even if for the first one， it has slightly rotation effect。

 the reason is in for the global view， it's not zero okay。This line， this leftmost edge is not。

 it does not have a zero for this x。X in the X axis。Okay， because for the global。

 the zero happens on the left edge of the iPhone。 Okay， so if I go with this left。

 you can see it gets flat。Okay。We're going to fix that later okay。

 right now you can take a look at this one to see whether does you know whether this thing actually made sense。

It's a little bit complicated， okay， it may take some time to wrap your head。ok。Okay， now。

 let's see how we can actually。Sove this thing， when I mentioned before， to know。

This thing has a little bit。You know。Angle， okay， because it's referring to the global coordinate system。

Okay。I want to refer to this corner system right to this scroll view。Okay。To this school wheel。

Let me see。 So first， we can have。A new thing， okay， its at。Namespace。

That as far it this we can go with whatever name we want， maybe name。Space。Something like that。 Okay。

 and are you' gonna to see how we can use this thing。Okay。

 so you mark with namespace Okay so now let's define a coordinate system on the scroll view and say coordinate space with a name and this this time I'm going to post up called paste this mean coordinate space into this one。

Okay， now the smooth view have a coordinate system named as main course space or something like that。

 Okay， it's internally managed。Now for this top frame， instead saying Doc global。

 I can say doc named。🤢，Okay， and this any has book again going and refer to this value。Now。

 you can take a look at the preview and you can see， I'm actually around this thing。

 You can see it still has still a bit， you know。Rotation effect on this thing。

 The reason is I apply a padding on this internal the edget。 Okay， so when we access the。

Meing core system of this s is to has some kind of offset。 So this is not going to be0。

 so we can kind of tweak this in a run by only apply padding on this。I only play a vertical。

Ted on this， this step。Now we can make this thing actually lie。You know， correctly。However。

 I still want this， you know， nice horizontal padding。

 so I can't plan this padding here there I see padding do horizontal， okay？

Now you can see we got a nice effect here。Maybe there are actually lots of different approach here than this is just one case or one solution you can adopt。

Okay。Now let's move to the next or the last topic， actually， it's called preference key。Okay。

So let's take a look at this thing， the Scline code I have， I have the Pre key demo okay。

 and it has the state variable as titan name as title and the default text is how world。

OkayAnd inside this C， we have a Vstock。The V stack has two things first。

 it's going be a text to display the title。 and second one is going be the。

A text just saying this is mean view。 okay， and it has nice。系。Now， we also have a。

Child view and inside this child view， we have a vertical stone。This visa that also contains a text。

Okay， and first come out this， and I can explain this thing。Okay， now what if we have this child？

Wting inside this perhaps key done， now let's take a look at it right inside this Min view。

 this is what we got。But what if。We want to just say the M title by doing something like that to change the title from here。

By applying view modifier。ok。Does I mean， looks like familiar。系。

You guys have been using the navigation title okay。

 and this is kind of similar case they are actually implemented in some similar way I'm going to show you guys。

诶送 k。So how we achieve this？We achieve we have so by to achieve this thing， we have to， you know。

 somehowhai in certain way to pass the data from the child view to the parent view。

So how we can do that， okay， we can use something called preference key。

now let's take a look at this couple block。This code block。 Okay。

 and I have a struggling invest title key。 You can get whatever you want。

 And this time you con to this preference key protocol。 Okay， to con to the preference key protocol。

 you have to provide this two thing。 First one is' called default value。 gonna be the value。

 You want to pass around。 Okay， in this case， it'm gonna pass a string because I want to change the string of the min view some title of the min view。

 okay。TheS ways。ARe second， second function。 the second thing require is a reduced function。 Okay。

 it's just going tell these。Tell the Smith UI to how to actually calculate。

The data passed from the child view。 Okay， in this case， this value。

 this in and out value actually refer to this default value。 Okay， so when you change this value。

 actually essentially changing this thing。Okay。And it also has this next value。

 but right now the next value actually is the function is a function。

Take nothing and returns the string right now I'm just going to call this function。

 It's going to return something okay。We' we're going to see some different example later。Okay。

 now move back to this thing。Okay， so's how we can actually pass the data。

Back from the child will to， you know， to the parent view。

 we can use something and something called preference。Dot preference， Okay。

 and indicate the key in this case going to be title key of self。

It's going to be type of the key okay， and what kind of value I want to pass I'm going to say。かいです。

放叉。Okay。By doing so， you're going to actually propagate all this， this data， okay。

 from this field to all all the way to all the part view。

So how actually receive this data from the parent view， okay， now let's go back to the parent view。

 this V stack。I can't apply nothing called on preference change， okay。

It takes two arguments first one still going be the key， you can observe on the title key okay。

The preference chain， preference key change on the title key。 Okay， so when the title key changes。

 you gonna do something gonna。Perform something。 Okay， in this time， I got name as value。

 And you take a look at this， you know。The code completion is a string。

So I can just change this title to this new value。That's how you achieve this。

This behavior by passing data。From the child to the to the parent， you not to resume this thing。Okay。

 you can see the title now is changed based on。What a value passed from the children view。Okay。Now。

 it looks like a little bit， you know。Ugly， so what I want to do something like min view title， okay。

 so we can do this thing so we can create an extension on view。Okay。

 extension on view and I define function in that mean view title。It takes a value。

This time gonna be the string， which has got a bit title。 We want to change。 Okay。

 and we return some。In this case， I'm going to apply preference itself。Okay。

 let me title key ourselves。And value gonna be the value we passed in。 Now。

 we have a function name as new mean view title。On the view so we can apply this directly okay let's resume this thing again you can see the behavior exactly the same as before。

Okay。Now， what if we have a additional？I'm trying to sit this thing so as it goes wrong here。

Now Harriserson goes as it's right， okay， so now what if？

We have one more view is nested view okay again。Another main view title here。

 let me actually reorder this thing a little bit。So we have a nested view and we also want to have this nested view after this thing。

Let's resume this same。Let me take a look。 Oh， sorry， I've got initializer。

 Let's take a look at this。Now this is nested， right？But there's something。It's not what we desired。

Now， you can see the title changes to this front nest view。Okay， it's not this front child view。Okay。

 because when this。Preference， okay。Pass some data from the child view。

 You always prioritize the inner most children bill。 Okay， this way， you only pass from this data。

Okay。You ask this reduced function from the outside to inside。

 so you're going to execute this child view first， then you're going to ask this nest view。

 so every time I going to res this new value to this value。Okay，And in the end。

 you know you scientists from nest of you， So what if I want to combine？

Two values from both child view and nest view。Okay， so I can actually do something。Like。Plus equal。

 so I'm going append this next value。Okay。Something like this。

 Now you can see we have a behavior we want， it says from child view space from nest view。Okay。

 actually， the preference key can be really handy when it comes to some advanced behavior which you want to count the。

Any but then maybe count the sub views inside some structure inside some view。

 or you may want to you know， get the get the frame size of all the sub views or individual sub views Okay。

 they can be really handy。And actually， that's all for today。



![](img/dc38de7defdf726ad9690d3edf071a71_21.png)

And。Yeah， and now let's take a look at all the other things in the Sw UI war in the swift depth development world。

 and he actually concludes to our。

![](img/dc38de7defdf726ad9690d3edf071a71_23.png)

啊。You know concludeludes to the end of this quarter Okay so as you can see。

 we touched the surface of the swift UI， the foundation okay and also there are tons of other things in the ours world okay for example。

 core motion。Combined framework is kind of important frameworking。

And this is kind of a corner storm for the stone， a cornerstone for the Sw UI world， Okay。

 for the Sw framework。 Okay， and also qua hatics a kind of give you a nice feedback when you touch something on your iPhone okay and。

Lying maybe core machine machine learning essentially can help you to train the machine learning model and apply this one。

 And if you are a developer for the Apple Watch， you can use the clock kit to develop the you know。

To have some。Nice element for your watch face， okay。Andign a lot of things， okay？

So I think that's all for today。And。So thank you guys for。For being here for the entire quarter。

 and I hope you guys actually learn some useful things and to actually inspire guys to explore more on the hour's development。



![](img/dc38de7defdf726ad9690d3edf071a71_25.png)

And see you guys。