# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p05-Lecture-5---函数式编程--BV1ToXHBuEhw_p5-

All right， everyone， it is now half past three， which means it'll be time to get started。

 Welcome back to another lecture of Com 426， modern web programming。 This is lecture5。

 So I'm going to give everyone a second to to settle down so that we can continue and go through announcements。

😊，Thank you。 Alright。 So hopefully you all had a great long weekend。 maybe erase the。

 the memory of our game yesterday out of your mind to get started for the week。

 So I'm going to get started with， with our announcement slides if I can get my。😊，Pointer to work。

 There we go。 So great work on a01， the personal portfolio assignment。 I know that was due on Sunday。

 and I already had the chance to look through a few of the submission just to see what people came up with and so terrific terrific work great job there well probably have grading done later at some point next week Now in addition。

 on top of this， we have released another supplement page on our website called s02 and this supplement is。

 I believe called going from a01 to a real web page。

 if you go to our website you'll see down here that there is a new supplement。

 and you'll notice that the website that you all created and deployed using verll has a URL like a01 personal portfolio your name verll app And so what these instructions show you is an optionally if you ever wanted to use this as your real website and use a real domain like your name co this particular。

😊。

![](img/2448d019eef57d191f04ec5a90f3c9bc_1.png)

showshow you how to do that， how to get a domain set up and how to connect it to your website。

 Okay so personal websites are a great way to showcase yourself and your skills online。

 It's also good for an employer sometimes。 So if you'd like to kind of continue on。

 feel free to do so， Not a requirement for this class。

 but I wanted to make sure that you all had the resources to do so。😊。



![](img/2448d019eef57d191f04ec5a90f3c9bc_3.png)

All right。In addition， if you have not already reading three higher order functions is Dubai tonight。

 I believe over 75% of the class already submitted it。 So it's great if you have not。

 you still have an extra day to do so。 And if you have any questions into that， of course。

 feel free to let us know。😊，And then in addition， we have a new assignment dropping called Pixel Art maker。

 So that is released today。 It will be due next week on Tuesday。

 This is your first Typescript assignment。 You will have the ability to and drop the assignment。

 you will be building a drawing tool， A Pix art drawing tool。 So you will be you know。

 using some of the things that you learn with Tyscript and the types of readings。

 You will be setting up event handlers to make this app function function。

 And so we'll have the entire week to do so。 I will also note here because it's written in the instructions。

 You are allowed to have up to one other partner to work on this。

 So you can either work by yourself or you can work in pairs。 We do not allow more than pairs。

 So pairs is a hard requirement。 I recommend checking it out。 So there's also a demos。

 You can see exactly what the final product is going to look like how you can draw a race。

 fill the canvas download art， etc。 So definitely recommend checking that out over the next few days。

 And then lastly， no new reading。😊，We'll be assigned this week。

 I know that we had quite a few of them in the first few weeks。 So that's going to even out now。

 We're not going to have any readings。 You can just focus on a 0，2。Are there any questions so far？

Amazing， all right。So now what we're going to do is we're going to kind of recap what we landed class last Thursday on。

 which is memory diagrams。 The reason why we're going to be doing this is because memory diagrams are the main vehicle through which we're going to be explaining a core concept in web programming and in Tscript as we go throughout the lecture。

 So I know that we had some time to do this， but it was a little bit rushed。

 So I want to make sure that we do it again， and this will serve as a good prerequisite for some of the things that we'll be going through today So this was the same script that we had last time in the example near the end of class where we have essentially a number we have a function that have that number。

 And then we run that function by passing in that number as input So you can see here we have our script on the left。

 And then in our memory diagram， we have two columns。

 We have the stack and we have the heap So this is the same convention that you use。😊。

In comp 110 and in 210 when working with memory diagrams。 So remember。

 the stack is responsible for keeping track of our variable definitions。

 as well as the functions that we' are currently calling。

 right's every time we call the new function， we add a new frame onto our stack。

 And then the heap is responsible for storing objects or function definitions that we create along the way。

 And then if we need to reference one of those items on the heap， we can point to it from our stack。

 And we're going see an example of that here。😊，so you can see， and it's maybe a little bit hard。

 hard here because of the way that the lighting in this classroom is。

 You can see there that we are on line 1 right now。

 What I'm going to do is I'm going to run through this program that you're going to see how the stack and he change every through every line that we execute。

😊，So the first thing that we always start off with on our on our stack is the frame for our globals for our globals context。

 All， so as we start our program， we will have one frame for globals， all of our global variables。

 everything as such will go here。 So you can see here that if I'm defining a variable。

 or in this case， a constant name numb。 We're assigning it a value of 426。

 we will add that entry as a variable onto our stack frame。

 because we're defining the function we're defining the numb variable from our our globals context here。

😊，Right， so you can see here， global variables are placed in our global stack frame like so。😊。

A there any questions so far？Allright， So that's line 1。 And then after we're done with line1。

 we're going to continue executing our script。 Remember this just like Python Javascript typepescript code is executed top to bottom。

 So our next line here is going to be line 3。 And in line 3， we are creating a function definition。

 So remember from from the typescript reading and reading2。 You saw that you can create functions。

 two ways we can use our function keyword， or we can define arrow functions like so。

 So we have con have have as the name of our function。

 And then we are assigning to it a arrow function like so。 where we take in a parameter X。

 which is a number。 And then we return half of that number。😊。

Right so you can see here that whenever I am creating function definitions。

 function definitions go on the heap。 this should this should have been also you may have seen this in or should have seen it。

 I think in comb 110。 And so you can see here that because we have a function definition。

 we place it on the heap。 And every item on the heap has an I associated with it， right。

 we add an I as we add items to the heap。 So you can see here。 And again。

 it's hard to see because of the lighting， should have maybe made the box a little bit darker。

 but that is one item on the heap。 It's a function lines 4 through 6 is where it's defined。

 And then we have an I of 0。😊，And then in addition， we add this other item on here。

 which if you're in 110， you may or may not have seen， which is the parent frame。

 So the parent frame here is just keeping track of what frame was active on our call stack when we created this item。

 So when we created this function。 because we are within our global stack frame right there。

 which has an idea of F 0。 You can see because it says globals parentheses F 0。

 We will add our parent frame here as F 0。😊，喂。Any questions so far？Perfect， so again。

 remember that what we put on the heap are object definitions and or any reference types that we have or function definitions。

 Another common misconception here， which we'll see later in as an example， So's going to say it now。

 is also strings， even though this type， string in Tscript is lowercase。

 they still end up being reference type。 So strings are also placed on the heap instead of instead of just a value on the stack okay。

😊，So now that we have defined our function on the heap。 We've given it an I D。

 Now we can assign a variable have， which is the name of our function that we that we said on line 3。

 And its value instead of just being something hard code in there。

 it's going to be the Id to the item on the heap。😊。

RightSo're essentially pointing to the item on the heap and saying that that is the item that is being that we can refer to now as have。

Any questions so far？Amazing， alright， so now we've gone through two different types of definitions。

 one variable， one function。 And now finally， we're going to run our function。

 So you can see here we're on line 8， and we're calling have and we're passing in the parameter nu。

 So what happens here is whenever we call a new function。

 We are going to end up adding a new stack frame onto our stack。😊。

So you can see here that now that we are calling the have function。

 I'm going to add a new frame called have。 we're going to give it a new ID。

 So in this case it has F1 and we also have a parent and the parent frame is going to be the frame from which that function was originally defined and see here our function was defined on the side here。

 and I guess I can highlight it。 So our function was defined。

 Its parent frame is F0 and so the parent frame here on our stack is going to be F0。😊，Okay。😊。

Any questions so far？Okay， and then lastly on here， we have two other items， R and RV。

 So what R keeps track of is that is essentially the line in our code that we are going to return to once we return from this function。

 So in this case， R， once we're done to the function， we're going to go back to line 8。

 So we're going to put 8 as our return address R。 And then RV is reserved for the value that we're going to return from this function once we are done executing it。

 which is blank in this case。 and I've also added x our parameter of 400 of 426。😊，And so now。

 now that I'm calling this function， remember， my， my current line that I'm executing is going to jump into the function。

 So now my current line that I'm on is line 5， because I'm starting to run this function。😊。

And so as we go through， well， 426 divided by 2 is 213， and that is the value that I'm returning。

 so I will put that here in the return value slot。Questions so far。Alright， And then finally。

 now that we're done and we're going to return out of this function， what is going to happen。 Well。

 we're now back here on line 8， and we are taking our variable or sorry。

 our the return of our function， which is 2 13。 And we want to save it to this variable result。😊。

Because we're returning the result and saving it。 So our return value is going to be placed as the value for this。

 for this variable here。 So now result is 213。哎呀。And then finally。

 now that we are done with using our half function， we're now back onto our globals stack frame。

 we can pop off have from the stack。 are there any， any questions us here？All right。

 so this is a this is one example。 This is the one that we went over last time。

 And just to kind of get you all practicing with this again。

 because I know it's been a long time since you all have done this。

 I'm going to have an example that we are going to work through。 So here's a short warm up。

 We're going to have 5 to 10 minutes to work on this。 And I have some paper as well。 of course。

 I will note from last time that because I think some people had iPads。

 you're free to work on your iPad as well。 So if you want to do that instead of taking this。

 no problem。 But I still want to hand out paper just in case everyone can has this。

 So the Ts will come for that。 So spend 5 to 10 minutes on this。

 try to try to diagram this out and then we'll come back and discuss。😊，All right， everyone。

 It's been around 8 to 10 minutes or so。 So we're going to come back together。

 If you're still drawing it out。 do not worry。 We're going to be doing this as an example now together so you can see what the result of this would be。

 And so that we can kind of build more familiarity with working with these diagrams。😊，Perfect。

 alright， so this is， we're going， I'm going to draw this out here。 So you have a good， kind of a。

 a good thing to go off of and see how this works。 We're going to also kind of talk through this together。

 So the first thing that we're going to start off with， what is。

 and I can kind of open this up to everybody。 What is the thing that we usually always start off with and in our。

 in our stack when we start our program。😊，Exactly， I heard it。 Global， the globals frame。

 So I'm going to add that here。 So I'm going to draw this in。😊，And I'm going to write globals。

And our frame I here is going to be at  zero and our parent I since there is no parent。

 this is kind of the start of our program， we can just say nothing。

 either leave it blank or sometimes you'll see drawing kind of like a blank symbol。

 I'll just leave a blank for now that' that's the first thing that happens and then we are now going to start our program on line 1 So you can kind of see here line1 right here and on line one we're defining a constant X and we're giving it a value of 12 So we can add that in here So we can just say X。

 and then however you would like to do it。 I can just do equals and then 12 into our stack frame。

And then we're going to move on to the next line。 So our next line here is going to be line three where we're defining our multip multiply function。

 so remember that as we have talked about before， these function definitions are put on the heap right So if I have here I will draw a new entry onto my heap oops。

😡，So let me there we go and I can just write in here an ID so every time we add a new item our to our heap。

 we add an ID so I can say ID0 and then the parent frame here， what would the parent frame breed。

Feel free to shout it out to， if you want。Exactly F0 because F0 is the frame from which this was defined so I can write F0ops。

Apo my cursor has disappeared so I'm kind of trying my best here okay F0 and then in here I can just write that this is a function and let's say that this is a function from lines4 to six if you said three to six that's totally fine to either of them work。

 I don't think that there's any any wrong wrong answer so three or three to six or four to six is okay。

So that's line three now remember we defined our function。

 but we did not actually oh and I also need to add it to my stack now right so let's do that here。So。

Hide this and switch over so multiply。And remember here。

 multiplied because we're we're saving it to this constant is going to be the item in our heap at Id0。

 right， so in another class， maybe you just drew an arrow。 that might be that's fine， too。

 I think in 110 you drew arrows。 And here， the convention that I'm just using is just writing out the Is。

 okay。And now we have defined our multi by function。 We have not run it yet。 right。

 So now we'll move on to our next line， which is line 8。😡，And line 8。

 we're going to do the same thing。 right， we're defining a function and this function goes from lines 8 through 10。

 So when we define a new function， we need to add it to our heap。 So I'm going to do that here。

 So I will draw another rectangle on my screen in the heap section。😊，I'll give this an idea of one。

And then our parent frame here is going to still be F0， right。

 because we're within our global frame when we define this function。 So I'll write here F 0。Okay。

 this is a function from lines8 through 10。Lines 8 through 10。

 and I think I forgot to write lines here， so I'll just write that lines。Okay。😊。

And now we have done that and now we're going to be on line 12。 so we're now here。😡。

So what happens on line 12， what would I need to do to my diagram？Any mean。Yes， new frame， perfect。

 Sorry， I heard， I heard it in different places。 wanted to make sure。 Okay， so new frame。

 we're going to add a new frame because we are calling now this square function。

 So because we're calling a new function， we need to add a new a stack frame。

 And our functioning here is just square。 like write square。😊。

And I'm going to give this a frame idea of one。Now there's a good question as we're walking around is that。

 you know are these， can these Is be anything for the most part， Yeah， as long as they're unique。

 the convention that we typically use is we just start at  zero and increment up。

 So since we already created an F0 now our next one will be F1。

 that's just the convention here and then。An interesting question， which is actually kind of a core。

 This is a core observation that's going to inform the main part of this lecture today。 What is。

 which which seems a bit strange， but' we'll get to there in a moment。

 What would the parent frame be of our。Actually， I jumped a little bit ahead， but we'll say。

 what is a parent frame for this。0ero， correct。Now， one thing that I'll will'll actually see a more。

 a more concrete one in the next function call， but I might as well say it now。

 since I've already started。 So the thing to remember here is that whenever we're adding items onto our stack frame。

 a lot of and what is commonly assumed from the beginning is that the parent frame is pointing to the stack frame above it or the stack frame that was active when we called the function。

 except this is actually not the case， the parent frame that we mark here is actually going to be the parent frame of the function definition。

 So if we look our square And I realize that I need to。😊，嗯。Nobody stopped me。

 but I have to write square up here and say ID1。😡，So if you missed that， I apologize， so there we go。

This square function is defined with this item on the on the heap， right， lines 8 through 10。

 and the parent frame of that item on the heap is F 0。

 And so that is what our parent frame is going to be。 It's not going to be the frame that called it。

 in this case， they're the same。 But we'll see in the next example， They're not the same。

 So the parent frame is going to be the parent frame of the item on the heap。

 not a previous stack frame。Are there any questions with that？

We'll see this more concretely in a second。 All right， so we call square。And we have two items。

 We have a return address， and we have a return value。 In this case。

 we don't have any return value because we have not run our function yet。

 And where are we going to return to when this function is done， it's going to be line 12。

 So once we're done running square。We're going to go back to line 12， so our return address is 12。

Okay。😊，And then we pass in as a parameter， so you'll notice here our parameter name is a for this function。

 so we're going to write a equals and then the value we're passing into a is 12。😡。

So this will be 12 here。All right， any， any questions so far？All right。

 and now that we're calling the square function， the current line that we're going to be executing now is going to be line 9。

 We've jumped into that function。And so then the next thing is we are we are on line nine and we're going to be。

Calling this function multiply A A right So for the sake of time as you。

 as we discussed before and as you all correctly noted with our square function。

 when we call the new function， we add a new frame onto our call stack。

 So we're going to add a new frame here。😊，And I'm going to name it。 I'll just say multiply。

We'll give this an idea of two。 And our parent frame。 and this is where this becomes important。

 right？ So we are calling this multiply function from within our square function。

 So you might assume that the parent frame is F1， because that is where we called it。

 but that is not the case。 The parent frame， remember。

 is going to be based off of the parent frame of where the function was defined from rather than where it was called from。

 So we defined the multiply function when we were in our global scope。RightAnd so for that reason。

 we are going to be writing here our parent frame as F 0。So this is probably the most common thing。

 if anything that was missed， and we'll see in a little bit here why this becomes very important。

Right， and then finally， what do we do。 So I'll kind of right here a return address。 Well。

 when we're done running our multi function， we're going to return to line 9。 So this will be line 9。

😊，We have no return value yet。 And what are our inputs。 So we have A And B。

 those are the parameters of our multiply function。

 And what are the values that we pass into A And B。Anyone。12，12 exactly。 so a equals 12， B equals 12。

 right， pretty standard。A racese， there we go。 and now we're going to be on line five。

Well what is line 5。 We're just returning 12 times 12。

 So the return now value for our multiply function， because we're done。 We're returning 12 times 12。

 which is 144。 So 144 is our return value here。Any questions so far？All right。

And so now we're a because we're returning this back。Right， we're going to go back to see， Okay。

 well， we return to line 9。 So let's look at line 9 and on line 9。

 we return the result of our multiplication call right， So we return 144 from this。

 So this became 144。And so now we need to return 1，44 out of our square function。

So a return value here becomes 144。喂。And now we are returning out of this function。

 And so we look at our return address， which is 12。 and we're going to return to line 12。

 So square x。😊，Computes to 144。So then finally， the last thing we'll do here。

 and I'll kind of in whatever space I have， I'll say a result。

Equals 144 because this function or this function is being returned。

 and then that value gets stored as that variable。Right， are there any questions here？Yes。

Sure that's the result can same anyway， but like reason why you didn't define it when is the reason why you like write the result after everything kind big question that was mainly just because you could write it first leave it blank and then once you're done and you can fill in the value So that would be fine this is just it's just part of part of the diagramming in the end'll they'll show the same way and the way that the computer might do it depending on the language is is it will create it'll create space right and then we assign a value and and fills that space afterwards Yeah。

 good question。Any other questions？Amazing， alright， so again， this is going to be on the video。

 So I will， you'll be able to come back to this if。

 if you want to continue your check or if you want to come back to it as well。

 since this is written on my screen。😊，All right。Perfect。

 so that is a memory diagram using two function calls this time back to back。😊。

And so now this is a another question。 So for those of you。

 according to the statistics of the submissions for R 0，3。

 which is our higher order functions reading。 And based on the pre course survey in terms of courses you have taken。

 I think it was fair。 we were able to get into this。 So if you did not do the reading， that's okay。😊。

Probabilically， that's a word。 The person next to you did or may have looked at this before。

 So you guys can pair together and work on this。 We're going， this is a line of code。

 You do not have to draw a memory diagram for this。

 I would just like you to think about what the output of this function maybe。 when I say output here。

 What is this result variable say what value saved to the result variable。

 Since I don't have a console log statement。 So take around 3 to 5 minutes to discuss this。

 and we'll come back together and talk about it。All right， everyone， we had a good。

I heard some good discussions on this one， so let's come back and talk about this one。

This this may have thrown some of you into into the deep end a little bit here。

 This is a more looking at code like this， especially in Typescript witharrow functions and whatever can sometimes be really mindbending just because it seemed there's a lot going on。

 we're going to try to break it down though and you'll hopefully be able to see some of some patterns and get used to this as we go through the semester。

 So what this particular this particular example has a lot of or what are known as higher order functions。

 So if you completed the reading or if you've heard about this before from a classic 301。

 apparently one of the two11s back in the day。 I don't know if it still does they kind of went into this a little bit。

 So not I'm not sure there's some classes cover it some don't the idea of higher order functions is that if you look at any of our arrow functions like for example。

 the one here are operation factory this is a function because you can see it's con operation factory equals in anarrow function。

😊，Typically， we define functions using the function keyword。

 But the syntax or arrow functions is that we have a function and we're saving it to a variable like we would any other value。

 right Like you have at the we're on the other one， you have like x equals 4，26 or name equals。

 something like that。 We're just assigning a variable here。

 we are assigning a function to a variable as a value And so what that allows us to do is then do things similar to how we treat values everywhere else in our code。

 meaning that we can have functions that like functions returning values。

 we can have functions that return other functions。

 where we can pass functions in as a parameter to other functions。

 it's a very it seems a bit mind bendending。 if you think of a function just like any other value in our program like a number like a string。

 etc ceter， it might begin to help a little bit conceptually， All right， so。😊。

What we're going to do here。 I know if some of you had an answer written on the boards。

 We're going to kind of go through this little bit here。We define two functions。

 and I'm going to kind of。I'm going to kind of go through the pieces here that might be the most challenging。

 So the first one with our mystery function， it takes two parameters。 One is called nus。

 which is a list of numbers。And then we also take in a input called F N。

So typically remember that in our function， in our functions， whenever we have an input。

 we can add a type annotation to describe what type that input is。 So you can see here， for example。

 this nus variable has the type annotation of number or a list of numbers。😊，However。

 our function here， our function input has this type annotation。

RightSo if you remember from our Tyscript reading we can create function function types in this in this syntax。

 So this is describing the type here is describing a function that takes in an input X。

 which is a number and then returns a number So you can see here that that right here。

 that is describing the type of a function。😊，And so that means that then F N。

 which is our input that is going to accept as input a function with this shape where we take in one number。

 a parameter， and we return another number。 All， So F N here， this FN is a function。 So this FN。

 and it's aptly named， but this is a function。Which means that from within my within mystery here。

 I can call it just like any other function that we would call where wed say FN。

 that's the name of our function。 And we're going to call it and pass in some parameters。

 So that is kind of what is going on here。Right， so this particular function。

 you can see that we have our list of numbers。 We iterate over that using a for loop and our result array or our result list that is located right here。

😊，Every time we are adding the result of running FN with the number as an input here。😡。

And so essentially， we're iterating over our list of numbers and we're running this function on each of these numbers。

Does anyone have any questions for the first function？Allright。

 And then we have another function at the bottom。And this function is called operation factory。

 It takes in a number input called factor。 And then you can notice what it returns here。

 So what we return， which is marked here in turn， in itself is also a arrow function。

 So this is a function that is producing another function， once we， once we run it。😊。

So what we return is we return a function that takes in a number and then multiplies that number by our factor input。

Right， any questions there？So then let's think about what happens when we actually run this。

 So say that I am now on this line right here。 and I want to run my operation。

My my operation factory very a function。 right， So let's say here that I'm passing in three in is in is input。

 So my， I can kind of substitute here。 I can say factor is equal to 3。

 because that's how I'm passing it in。😊，And so then here in my code， I can replace factor with three。

 right。And now we can see what then would operation factory return， well。

 it's going to return a function that takes in x as a number and returns three times that number。😡。

So the result here。We look something like this。 So operation is going to equal to a function that takes in x as a number。

And then returns three times the number x。Times three。はい。So now our operation variable here。😡。

The operation variable is assigned to， or this function here is assigned to the operation variable。

Any， any questions here？Yes。Yes， exactly。 this is just this is kind of me just saying what。

 what operation factory ends up being。 So I can actually。

 what I'll do to make this little bit clear is I will。😊，Kind of。

Erase this here and say that this is now equal to。It's being replaced with that function。

 So you can think that this is our function。 And now this function is the value of operation。😊，Yeah。

😊，Let's the something further tighten。Coects， yes， the type annotation so。I can write this。

 They're different kind of ways of writing these arrow functions。 So this is the most compact syntax。

 Another syntax， which might be more， which so I'll write here。

 This is equivalent to might be more familiar is X number。And then oops sweetmic。Equals。Return。

X times 3。Like that。 So these are equivalent statements in Typescript， you can write a function。

 if we're just returning we have like a one line function where we just return immediately。

 This is shorthand where you can just write X number arrow， X times 3。

 And that's equivalent to writing out the full with braces return X times 3， right。😊。

Any other questions？All right， so。Now operation then， so now we're going to be calling mystery。😡。

And mystery takes in a list where we have 1，2 and 3。 And then our other parameter here is operation。

 which is the function that we have now assigned。 So this operation is pointing to this function。😊。

Right， like this operation where when we pass an operation， operation is， is this entire thing。

 So then what happens is is in our function here， we pass in F N。

 FN is referring to this function because we're passing that function in as a parameter。OK。😊。

And so then what happens here is that on every single iteration。 So I'm iterating over my list。

 So my list here is equal to 1，2，3。 And then my function is this function for every single number in my list I am running。

That function passing in the number as an input。So my first iteration， when numb is one。

 my result list is going to get， so I'll write up here like a result。😡。

Equals my first item is going to be the result of FN1。哎。And so F N。

 F N is this function where we take in a number and we triple it。

 And so the first item in our result list is going to be one times 3， which is 3。😊。

Looking good so far。All right。Now we are going to be running it where nu is equal to  two。

 our second item in our list， which is FN2。😡，Which is going to be six because it's two times three。

And then finally， we have F N 3， which is going to be three times 3， which is 9。😊，So ultimately。

 our final result of running this and what will be stored in our result variable is a list 3，6，9。😊。

You can kind of think of this if you are maybe if you've taken more math classes， you know。

 you have like this idea of function composition in math where you can have like。

 if you have two functions let's write here， like if you have two functions， F of X and G of X。

 you can have something like F of G of X。 that's kind of the same type of idea where G of X in this case would be like our operation。

 F of X is our mystery function， we're just kind of composing them like so。😊，Any questions？All right。

Perfect so。Again， result here is 3，6，9。 If you were copying that down， I apologize just clear it。

 but it will be on the video as well so。To be there， O。So in reading3， you learned about。

 or if you're doing it currently， that's fine。 You're。

 you've been learning about higher order functions。 We talked about what higher order functions are。

 They're either functions that either produce another function when you run them or they take in a function as an input as a parameter。

😊，And so higher order functions unlocks an entirely new what we call paradigm of programming。

 so I'm going to go a little bit into this here。 When we talk about paradigm。

 paradigm is essentially referring to a way of thinking about how we model problems or how we model data in our programs in comp 1。

102 10，301， the main paradigm that you all have been learning has been objectoriented programming。

 where we model data as objects and we define those objects using classes。

 that is a way of thinking about how we will model problems and how we model data in our in our programming languages However。

 higher order functions in in programming languages like TypeSscript allow us to think of other ways that we can actually model our data and model our information。

We're going to get to that， in a moment。And so I have this question here。

 I'm going to spend maybe two to three minutes on this。

 I want to make sure that we are able to push through here。😡。

So this is another interesting question using our kind of higher order function stuff or how functions。

 We returning another function。 I would like you to think about you can feel free to like。

 sketch or draw like a very， very minimal memory diagram if you'd like。

 I't have to be too detailed or anything。 This isn't an attendance check。

 But what would the output of our program be here。 We have an update or function。

 and then we run update， update update。 So let's spend around 3 to5 minutes on this。

 And then we'll come back together and discuss。😊，哎。All right， everyone， let's come back together now。

 We're approaching 4 30。 So I'd like to go over this one。 What does everyone。

 What does everyone think They didn't have any。Any idea what this might be？Yes。One，2， three。

 How many of you think it's  one，2，3， are hands？All right， we have， we have some。

 Does anyone have any alternative。Item that they may have gotten。All right。

 so I will say that actually one， two， three is correct。So this is what we end up with。

And this is very， especially in the beginning。 If you haven't really seen this up before。

 this seems really， really surprising， right， because。I mean， just by looking at it， like how would？

How would this number increase， it it would seem maybe by， by default， maybe we would just get 1，1，1。

 because we're running update every time We had start out at 0。

 and every time we increase by one and then console it out。And so。

What we end up with here is you can see that we think about what our update method actually look or update function actually looks like once we call update。

 right， we generate a function。 So update returns a function here。

 And that is going to be right here。 So update returns this function。 And this function。

 you can see here in my diagram has been highlighted。😊。

But you'll notice it seems a little bit weird because the function that we give back。

Has just counter plus equals one in there。 And so it seems a bit。

 it seems a bit strange as to how this function where it's defined here。

 We call it from the global scope。 And the counter variable is within the scope of that update function。

 How is it that we're able to modify that variable。😊。

And so this entire idea here of what we're doing。Right， again。

 where counter is referencing this this variable here， this out of scope。

 this is what's known as a closure。We're going to be we're going to be showing some examples of this。

 but a closure and closures in general are foundational to this idea of functional programming。

 We're going to build this up here， right So the reason why we why we spend so much time potentially boring you all with memory diagrams。

 both on Thursday and Tuesday， is because if you know how memory diagrams work and and how to do them。

 it'll make sense as to why this is the case。 And this is also the reason why we go through the potentially painful process of drawing these diagrams out。

 Because when you get to strange examples like this。

 the diagram helps to explain why this is actually happening。😊，RightSo I have say animation here。

 but don't worry。 you will not have to read my bad handwriting。 We have an animation for this one。

 So you can see we start off here with a globals frame like we always do。

 And the first thing we do is we're defining a function right this update function from lines like。

 say one through 8 right We are defining that function。 So you can see here I've added update。

 It's pointing I D02， my function lines 1 through 8 on the heap。

 So that is all we do for our first line。 We're just defining a function。 We haven't called it yet。😊。

Right， and then we get to line 10。 and on line 10， we're actually going to be calling this function that we need。

 that we need。You can see here updater。 So because we're calling update。

 we need to add a new stack frame。 And see we have a stack frame。 We've given it an idea of F1。

 It has a parent frame Act 0。 Our return address is up here at line 10。

 and we don't have a return value yet。喂。😊，So now we move into this function。

 We're going to start executing this function， starting at lines 2。So what happens， Well。

 we define a counter variable on line 2。 So we set counter equal to 0 here。

 and then we return this function。This is a function that says counter plus equals 1 and console log counter。

 That's from lines 4 to 7。 And then notice here that I have defined my function in parent frame or in in frame F1。

 So the parent frame of this function is going to be F1。😊，RightSo because I' I'm here。

 I defined my function from in F1。 The parent frame is going to be F1 like that。Any questions so far？

All right。什么人。Okay， good。 I want to make sure I missed anything。

 So now we're returning this function。 So because we're returning the function。

 our return value is just going to be the idea of the item on the heap as we're saying that we're returning that function back。

 And where does this end up going。 Well， we we're saving that function then to an update variable。

 So have a variable update。 And now that is pointing to the function on the heap with I D 1 right。

 lines 4 through 7。😊，So then what happens once we get to line 12。Where we call update。

So we are going to now create our new frame on our stack。

But this is the key thing that I want to point out。

 and the reason why we emphasize this during our first part of the diagram。

 Remember that when we create a frame on our stack for a function call。

 the parent frame is not the frame from which we're in when we call that function。If it were。

 in this case， the parent frame of update would be F 0。 It would be the global frame。

 because we're currently in globals when we're running this function。

Except this function was defined from within the frame F1， right。

 So that is this updateator frame right above it。 So the parent frame here instead it being F0。

 it's going to be F1 because we define the update function within the frame F1。😡，Any questions here？

All， what this enables then。Is because our parent frame is F1 instead of F 0。

 we now have access to the variable that is inside of this parent frame。Right。

 so just like if you had a any， any function and you had some variable outside of it， right。

 let's say， do we had just a regular program like this。 This is our Python program。 We have or sorry。

 typepescript， like， let's say。😊，Like we have const。X equals 2， and then we define some function。

 So this is like some function here。And we said like x plus3。

We can access this particular variable because within that scope。

we can access all the variables that is kind of in our in our hierarchy of， of our parent frames。

 right， if my parent frame here was at 0， then I would not have access to my counter variable。哎。

Any questions with that？Yeah。啊。嗯哼。😊，Okay， let me。 So I think itre says you're saying if we had like constant update  one equals and then updater。

Okay， so in that case is a good question。 I'm going to write out just to make sure that I'm hearing or that I'm hearing this right。

 So we're saying is like， if we had con。Update 2。Equals update。Is that what I'm okay， perfect。

 So in this case， what would happen is because we are calling the update function again。

 we would have a second update frame。😊，So there would be like another frame below this。

 which is like update， maybe F 3。 And that would have its own counter variable defined in it。

 so we created this biggest counters created from within that update method。

 So if we had two of these where we had update and then update 2。😊，And let's say， I called like。

 update。And then。I'm going to abbreviate this update too。啊不对。Update 2。Like this。

 the result would be one。1。😡，To two， because the because they're pointing to the ultimately the counter variable that we're pointing to are within different frames。

 so they're independent。Any other thats a great question。 By the way， is there any other questions。

So far。All right。So again， this idea where we have a where it seems like even though we're out here in our we're all the way。

 we're indented all the way to the left。 We're working in our global frame we called Up。Well。

 because my function， this update function is actually。 the parent frames actually F1。

 We have access to the variables inside of the F1 frame。 And that is called a closure。😊，All right。

 any questions here？Allright， And then finally， you can see we count it。 we console log1。And so then。

 if we were to run the second one， the same thing would happen。 We would create a new frame here。

 updateate F 3 parent frame still F1。 And because the parent frame are both are F1。

 then we're going to be adjusting the same counter variable。All right。

 so then it would be one and then two and then three。

And so this construction that we have created here is our， we're able to。😊。

Extrapolate from this and create an entirely new different paradigm of how we can think about modeling data。

 because if you think about this， what we've essentially done by calling this update or function is now。

 even though we're calling update， we have some counter variable that's being stored。

 and we are updating it just like you update like a field in an object or like in a， you know。

 in a class。😊，And so again， in a class like Com 1，10， Com 2，10， Com 3，01。

 you've learned object oriented programming， which is this idea of writing classes that define objects。

 And then， you know， you can have fields， you can have methods， you have constructors。

 all that kind of stuff。 That is how we model data in a language like Java。😊。

Except functional programming is this idea that we can do all of the same things that we would do in an object oriented language。

 But just instead of using classes， we can accomplish everything just by using functions。😊。

So you don't need to ever use a class at all。 We ultimately can just have functions。

 and we well get the exact same effect。Okay。So here's an example。

 I have and also I believe that this is incorrect。 Well， actually， no， that is Typescript。 Okay。

 so I have a typeypescript example on the left where I use a class called person。 We have a name。

 and then we have a and what it does is it takes in a first name and last name。

 we assign a field name， name， and then we have greet。

 where we return some return a high plus name plus exclamation point。

 You create an object by using the new keyword。 This is like Java new person。 and then we use here。

 AJ doc greet。😊，Well， the same we can accomplish the exact same thing without using a class at all and just by using a function。

😊，So you can see here， I have a function called person。

It takes in two parameters just like the constructor would， which is for a stain and last name。

We then define a， we define a variable name inside of this function。

And then what we ultimately return is an object using our object literal syntax that returns a name。

 and we provide an arrow function for greet where we use the value of that name variable。😡。

And the same type of thing where we have a variable in this case called name。

 And then our function is returning an object。 And I'll kind of highlight this here。

In case you do not see this from our， from our reading。

 you can create objects just by using a literal like curly braces in in Typescript。

 So you can see that's like a， that's a collection of fields and values in Typescript。And。

We are using here a closure because we're defining a function that has access to our internal our internal variable。

 So even though down here at our global scope， we call A J dot greet。😡。

This particular function call still has access to that name variable。😡，Just like in a class。

 you have a field。So these two are directly equivalent and they function in the exact same way。



![](img/2448d019eef57d191f04ec5a90f3c9bc_5.png)

That might seem a bit surprising。 I'm going to show you with。

 with some real proof here that this is true。 So I'm opened up a stack blitz。

This is my class example， so you can see I have a class， does the exact same thing。

 and I have a little interface。 So when I press run， it's going to return the result of B。😡。

Right so you can see I did all great。 And so when I run the class base version， it works。 It says hi。

 and then my name。😊，And then here I have my function example。Which returns an object。

 We declare let name in here， and then we have this greet function。And if I run this。

We get the exact same thing。So even though these， even though we've defined a person just by using a function。

 we don't have any class syntax， we still have the exact same effect。All right。

The good news is for you all is due to where we are in time。

 you will get to avoid this potentially a monstrosity of a memory diagram。 However， the good news is。

 is if you're interested in seeing how this works。 The solution is here that you can work through。

 right， So there's two things before everyone leaves that I want to get to here real quick。

 we still have two minutes。 So you can see this is what our memory diagram will look like。

 but it should proves that this works。😊。

![](img/2448d019eef57d191f04ec5a90f3c9bc_7.png)

Now another thing that you may have thought is what about kind of getter and setters you can do that too in Typescript and so there's an example here。

😡，But the main thing that I want to emphasize is that none of this。

 this entire idea that we can use functions to define as very similar thing。

 the objects would not be possible without closures。 And， in fact， in older versions of jascript。

 classes did not exist at all。 This was the only way to create objects。

 You could class the word class and all of this actually came to jascript later。

 when Javascript who initially created the only thing you really had were functions。喂。😊。

And in web programming， we heavily rely on functional programming。

 You saw event handlers where we're using high functions or passing in functions。

 One thing you'll see as we get to the next module is that we end up modeling a lot of things。

 user interface， functionality， everything using functions， which is why we want to talk about this。

😊，Alright， and the last thing I want to mention here is that。In grade scope， you should see。

 and I'm going to extend this real quick until 5，30。 So you have time to or 5 5。

 So you have time to submit。 you can just submit the image of what you worked on instead of this second example。

 which just the first memory diagram on your paper that you drew。 you can submit。

 I'm going to extend that real quick。 And after that， I don't want to take more of your time。

 If you have any questions。 feel free to ask me and we'll see you all on Thursday。😊。



![](img/2448d019eef57d191f04ec5a90f3c9bc_9.png)

![](img/2448d019eef57d191f04ec5a90f3c9bc_10.png)