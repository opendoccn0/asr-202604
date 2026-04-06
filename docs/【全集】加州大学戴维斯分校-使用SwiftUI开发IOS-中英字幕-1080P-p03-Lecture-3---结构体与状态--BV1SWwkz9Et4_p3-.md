# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p03-Lecture-3---结构体与状态--BV1SWwkz9Et4_p3-

![](img/6b14e3f8c7d837721a20006465460015_0.png)

How's doing， everyone。Good。Awesome， so welcome back and。Before we actually start， we have few things。

 few announcement。 First is how many people here are using CS SF M X。

So they add to additional RA to Mac3 and Mac 4， I believe。

 and also one thing is don't power off their machines because they need to be online to get updates。

 okay？So when you're trying to terminate your session。

 you just lock off the computer from your lock off from your account。 Okay。

 don't power off the machine， okay。Now， nothing thing is。

 so I invited Professor Samuel King to our to be one of our guest speaker， maybe in late April or。

Early next month， we haven't decided the details， but yeah， you are joining us。

And so Professor Samuel King is the professor who actually taught the old version of the Alices programming under a title of E S 1。

89 E。Okay。And now yeah， let's get started。 So today we're gonna talk about like swift type systems。

 which is quite intense。 I would say lots of topic to cover。 But before that， actually。

 we're gonna talk a little bit about computed variable and the order of view modifier。

 So we already know some view modifier before。Like， for example。

 like do ring is a remodifier to specify the frame of your。Views， right。

 and also you can apply like foreground color。And like paddings to your view。

 They are all view modifiers。 Okay， but the there's one。

Important thing is the order of how you apply view modifiers actually matters a lot。

 and were going get to that， okay。

![](img/6b14e3f8c7d837721a20006465460015_2.png)

First， let's take a look at a computer variable。Okay， I have the Xco playground here。

Is that big enough for you guys to see。O。对。So。There's one like。

Classic compute variable in the swift UI world， which is this thing。

 You guys have seen this a lot of times， I believe。

 which is the body variable in like literally every swift UI， every swift UI view， okay。

And this is a computer variable， and I did and indeed briefly talk about that before。

 So it is a variable。 It declares like a variable by using a Y， right。And this is the type of this。

Variable， and when we get the value from this variable。

 we actually run the functions inside this block to get some to do some calculation and return a view。

 okay。Now， let me show you actually how we actually can use the。Computed variable in the Sw。First。

 let me create3， like2。Dummy value。 Maybe I can go with。My name and。At the age。hi持啊。Of course。

 it's first is the name is the string time。 Okay， the age is。Integer， okay。

 the compiler gives the integer。And now， for example。

 you guys can already see there's a gring variable created by default by the templates。

Maybe I want to create a like customized greeting from here so I can do。A computer variable。

 Let's say great。And one thing to remember is when we define a computer variable。

 we have to specify the type。The compiler cannot do the type of inference for us。

 We have the specified type。 So in this case， I want the grade to be a string。Now。

To do a computer variable， we have to follow a。Cly brackets after the variable。

 which is a function were going to call every time we use this value。 Okay， In this case。

 I want to return a string with my name and say hello。I为 my name。So when you actually get the value。

 let say print great。I's surround this essentially。

It go inside this code block and around the code inside and return the string， okay。

And by doing that with the plus sign， we essentially just can two string together， okay？

And the one thing we briefly talk about before is the return keyword here in some cases we can just get rid of this return keyword。

 the reason is actually the policy or the rule is when the functions explicitly actually return something。

 but you only have one line code， you can just get rid of the return。For example like this。

And it's exactly same as before。 Now， there's annocing is we can。Trying， we can use another way to。

Con kind two string or like two different thing is using string interpolation。

So let me show actually you how to do that。 I can do some syntax like this。 Okay。

 with the back slash and the parametersesis inside preesis， we can put the variable we want to use。

 And in this case， by doing like that Swif doing the compilation。 You will replace the variable with。

The string representation of this value。In this case。

 it just replaced my name inside this expression。Okay， and if you run this again。

 it's exactly a thing as before。Okay， that's how we do string interpolation。

If you guys want to look up， it's costtrain inter Po， I believe。Okay， now。We can also even try to。

 like use the computer variable inside another computer variable。 For example， in this case。

 I want great with。For example great with age。 again， it return a string。Okay。Now， I can see。Maybe。

So， start with our great。And say。H。え。Here we go。Now， we can print this value。

You can see that's how we use compute variable。Important difference between the computer variable and normal variable that is computer variable can only to get value from there。

 you cannot set any value to a computer variable because it's computed， right。So， for example。

 I want to do something like maybe I want to assign a new string to the great computer variable。

 it's a new string。And you can see the compile actually actually gave some warning about that。

 it says grid is a get only property， okay。So all computer variable is gett only。

 you cannot set any matter to that。Okay。Any question so far？Okay， awesome。Now， let's see。

 That's about the compute variable。Next thing is the order of remodifier。

 Now let's go back to our Xco project。

![](img/6b14e3f8c7d837721a20006465460015_4.png)

Let's take a look at this thing。 We finished last time， okay。嗯。Let's first create a new preview。

 I can just copy paste this one and give another name， maybe。没有Moifier。Prevy。Co。Okay。

 I believe I mentioned it during the first lecture that。This thing， this code block。

Is a block which like the our X code actually picked up and generate the preview for us。 Okay。

 so if we want like one more preview， you just， you know， you can just copy paste。

 So everystruct that confirms what behaves like a preview provider is a preview。

 and X code X code can see that and generate the preview for us。 in this case。In this preview。

 I just give it a color。Again， I also mentioned like everything in Sw U is view。

 this is also the same case for the color， so color is also a view and can be used as a view。Now。

First， let me try to apply a frame View modifier on that I can maybe say and go with a rectangle。

Like this。 Okay， now let's also apply a border on that。 Maybe I'm gonna go with。Black。Me2。😔。

Is that visible？Okay， now let's show you the。The order of the remodifier。

So one viewmifier we used before is padding， okay。Now， give a pattern， you can see， essentially。

It runs in order first。Around this view modifier and then you give us a padding and then you give us a border and view modifier actually is a function call。

 and let's check out the document。Maybe for example， like frame。Okay。

 so here's a documentation for the frame。 So the frame essentially is a function。

 It takes a view and returns a view。 This is the return type of this function。 It returns a view。

So essentially， when you apply a view modifier， it takes the view before that view modifier， okay。

 then do some modification and return a new view。So in this case。

 we can see first it takes the red color right and apply a frame to make it a rectangle and return that。

Then again， we apply a padding around this， you know， the rectangle， red rectangle。 Okay。

 then it applies a border。 In this case， we can do some trick like maybe in this like this time。

 we can apply a。Background， maybe I can go with。啊，不5。You can see the blue fill of the padding space。

Now， I can do another padding。 And this time， I can go with。嗯，行。Green， you can see how the。

View modifier actually operates on view，Essential return different views after each operation。 Okay。

 so in this case， if I swap these two things and go with blue first and。

I can go with a green first and then blue。 you can see the result gonna be different。 Okay。

 so view modifier， the order of view modifier is really important in swift U I， okay。

Now let's comment at this out。

![](img/6b14e3f8c7d837721a20006465460015_6.png)

O。Now， let's get into the swift type systems， okay。

So there's several important type or type systems in Swift， firststruct lens class。N functions。

 So functions in swift can be used as variables because they do have type for each functions。 Okay。

 then is generic types。We also got Enam and Portic。

 but we're going to leave Yam Port like to maybe next lecture or next week。

 so today we're going to focus on the top four okay。Now， let's seestruct and class。 So first。

 first of all， there is some similarity between these two things。They have almost。

Similar or almost the same syntax。And like just check out the declaration way。

 the way of the declaration， you can see the only difference between these two is the keyword。

 so when you declarestruct you go withstruct right when you declare class you go you go with a class。

 that's a keyword okay， followed by keyword is the name of yourstruct or class okay。Now。

Another similarity is。For both structure and class， they can you can they can have stored variables。

 So by stored variables， it means essentially like， for example， in this case。

 the greeting is a stored variable， okay。And it can also contains compute variable。

 Comp variable is what I just mentioned before。 Okay， and then it can also contains constant lets。

 which is essentially， again， a variable， but declare with a let and it' a constant。

 So it's not essentially variable。 It's a constant。And also， they can have functions。

Inside bothstruct and class。 But the difference is。They have a little bit difference in the syntax。

 but we're gonna see that later。 Okay， so when we just use the properties inside the class orstruct the syntax exactly the same。

 Okay， But when we actually want to change the property inside class。

You're going to see the difference，Now they also can have initializer or say they must have initializer right and you can define your own initializer。

 Sometimes you may call that as constructor in different languages like you say plus plus we call constructor。

They're exactly the same， so by defining a initializer， we go with a keyword called in， okay。

That's how you actually create an initializer for bothstruct or class。 they got the syntax， okay。

Another similarity between these two things is both can conform to particless。

 and both can be extended。So。end extension is interesting in Swt。

And we're going to get to the detail later， but the syntax is just looked like this。

You go with extension， which is again， a keyword。And you want to extend on mystruct。

 which is what we just declared here。 right， You can add additional feature or additional variable。

 additional functions。Unto the。Oldstruct， okay。We going get to the detail later。

Now let's talk about difference。This is really important in swiftif。

Strt is passed or assigned by cop value， and we usually call thestruct as value type。

So what do I mean by past or assigned So past means when you actually pass thestruct around like different functions right you get passed or assigned means you just assign astruct to different variables right and when that happens。

 when that kind of operation happens。It gets copied。So take a look at the example below here。

So in this case， I essentially a new struct， called mystruct。

And assign that to a variable named asstruct A。 Okay And again。

 I assign astruct A to another variable course named asstruct B。But， they got copy。Okay。

 so there are two different。Varis to different instances， in this case。

So when you actually modify any properties insidestruct A， it won't get reflect uponstruct B。

 so they are two different things but the class is a different story okay。嗯。

When the class is passed or assigned， is got assigned or passed by reference， or you may say pointer。

 So you don't really see any reference or pointer。At is in this class。But like conceptually。

 you can think of it's kind of like pass by reference or pointer。 Okay。

 And we usually call this thing as reference type。Okay。

Now let's again take a look at the example here， so again right I assign the class A to class B。

 and they're exactly a single object， they points to a single object in the memory okay。

There's another optional material。For this week is copy on right policy。

 So why that kind of policy exists。 So， as I mentioned before。

 thestruct is assigned or passed by copies。In that sense。

There are gonna be lots of copies in Sw code， right。

 and it creates anefficiency right because since just got copied， copied， copied again。

 right So Sw has the policy which name as copy on right to trying to minimize that cost。

So when you actually write some code in your write some code to。

Assign different value or pass that value around into different functions。

 It won't get copied immediately。 just kind of delay that process。 Okay。

 when you actually change any properties。Inside thatstruct， then you get copy。So usually。

 you may just press things around and use some value。 You don't really change that thing。 It's okay。

 It won't actually have too much overhead， because it just。It's also kind of like copy by pointer。

But when you actually modify something， you can copy， okay。没意。 yeah， it's kind of， yeah。Yeah。

 so when you change something now， lets you get copy。If you don't change anything。

 essentially just again， like some kind of pass by reference or points by pointer。Now。

TheAnother difference isstruct can have inheritance。 Str doesn't have inheritance， but class have。

But in swiftt world。The class can have， but can only have one inheritance。

 You cannot get multiple inheritants in swiftif。So you might wonder like how we actually do polymorphism like efficiently or like elegantly。

 So actually in swift， we don't really useher inheritance a lot。 Actually。

 the particle can be used to achieve the polymorphism。 Okay， and we will get to the protocol later。

Now。They all have free initializer， What does that mean by free initializer。

 so take a look at the example two examples below， so we just declare to variable to properties insidestruct and class。

 but we don't actually define any initializer。So the compiler。

 this with the compiler actually going to generate some free initializer for us。

 we don't have to explicitly to write the initializer。

And thestruct have multiple free initializer that can help us to initialize all variables inside thestruct。



![](img/6b14e3f8c7d837721a20006465460015_8.png)

You guys may already see that actually， let mean check the code before。 so for example。

Let's take a look at the group card view here。 Okay。

 so we define three properties inside this group card view， but we don't have any initializer。

 at least we don't have explicitly write any initializer， right。But we actually decline。declare a。

Good card view here。 You can see the compiler or the X X code actually pro something。 You can。

 You can see this is a free neutralizer generated by Sw compiler。

 so you can neutralize different things within the thisstruct that comes for free， okay。😊。



![](img/6b14e3f8c7d837721a20006465460015_10.png)

Now， let's take a look at the class。 So class also have a free initializer。

 but I only have one initializer， one free initializer， and initialize actually no variables。

So in this case。This is my classus， this is a class named My class。

And you already have a variable that's got initialized。 Okay， initialized as world。

 And when you call upon this thing， you have a free initialized by initialize nothing。 Okay， so if。

You don't have the initial value for the graing。And。

You run this line with the empty initializer or empty constructor， you may say。Actually。

 compile gonna throw you some arrow because you have to initialize the greeting upon the instantiation。

 okay。That's the difference。And the last and the most important thing， actually。

 isstruct is immutable。 So as long as yourstruct is instantd。

All the property inside this structure is final。 You cannot change anything inside this。Okay。

The only way you can get around that is。You create a newstruct with a new value。Okay， but。

There sounds like a big limitation， right， So like lots of time doing programming。

 you want to modify the the structure of your code like the structure of your object， right。

Let's actually swift provide a handy way to do that。So。Take look at this example。

 you may want to change the graing variable， right to something else。

And you go with the mutating keyword before the function。 Again， thestruct is immutable。So。

Essentially， behind the scene， the compiler actually generate a newstruct with a new value for that greeting variable。

 Okay， and swap the location in the memory。 So you do the job for you。 Okay， but again， this。

 thestruct is immutable。 You cannot change。When it gets instantated， okay。Oh。

 one thing to mention is if you want to change some property inside the structure。

 you go with the mutating keyword before the function keyword。

 But if you don't actually need to change anything， the syntax is exactly the thing as the class。

 Okay， you just write the function and the name and the parameter and the body。 okay。Now。

Let's talk about functions。 So actually， you have seen a lot of function definition so far。

 I believe， Okay， and that's， that's our first time officially to take a look at this。

 The function starts with a keyword as funk。 okay， and followed by a name。

Then you go with preferences just as like usual language， and it comes with parameters。

And you may see the parameter is a little bit like。Complicated， it's okay。 We got， Well get to that。

 Now， let's first take a look at the return type。So when you want to specify or indicate the return type。

 it goes after a arrow key， an arrow symbol and can go with a dash and the arrow and int is the return type for this function okay。

Then you go with curly brackets to implement your function body。 And in this case。

 the return is our keyword to return something。 We already see lots of times。

 and it's essentially the thing as many other language。And in Swif。

 we use void as a return type to indicate it returns nothing。 But if like youre。

 you don't really return anything， you can just get rid of that part。 You can just say， you know。

 just and at the premise and don't put anything， it means return nothing。 okay。

 But if you want to be explicit。 You can just go with。The arrow sign and void here。 Okay。

 that's how do。How you indicate your， your function return nothing。

Now let's take a look at the parameters， okay？Here there are actually two names for each parameter okay in this case we have two parameters。

 first is this one and separate by a comma and next is this one。

 so we got two parameters here in this function。And the。Followed by a type。

 you can see both two both two parameters actually are integer， right。

 but they have actually two names。So I usually call the A here as or the B here as the external names。

So the apple actually called there calls them as。Label actually， labeling or label。

 And they also make sense。 So why I usually call that as external names。

 Because when the external names is used by external resource or say color of your function。

 So when you call the function。The syntax is looked like this。是的。

The name A is used as a name to the color。 you call the Add， you go with a and you go with B。

 That's external names。 Okay， now correspondingly， the left hand side LHs。

 the RHs is the internal names， so they are used internally in your functions。Okay。

Now that's a parameter type and it's pretty， you have seen that kind of syntax a lot of time so far okay。

And you can also om external name by using this underscore mark。So sometimes you may just。

 you don't want that external， So because。If you have a long external name。

 your call are gonna be like， they have to put lots of typing here， right。

 Sometimes you just want to save some space or save some typing。

 you can get rid of the external name by using on the score。And by using this。

When you call this function， you go with add1 and comma B and 2。 Okay。

 that's how you make external names。And you can also combine externally and internal name to the same name or to the same label。

 In this case， I just get rid of the external name。 I just go go by one name， which is LHS here。O。

And in this case， we're not call the function。I use LHS as external name and internal name at the same time。

Now， let's think about like， why Swif actually want to like have this feature。

 Like why they want to have externally and internally at the same time。

 The reason is the swift team wants to create a natural language flow flow when you call the functions or you。

 when your programmings。 So， for example， I can change the definition to this。 you can say。

For the first argument。I get rid of the externally， okay。And for the second arguments。

 for second parameter， I'm going to go with width as it external name。And when I call this function。

 I say add one with two， right， or I can go with maybe I can change the width to2， right。

 I can when I call this function， then it becomes add  one to2。 right。

 That's how swift make the language or the make the function call works as like you just reading some text or reading some English。

 okay。Now， that's why， that's the important thing about like why functions。

Can be used as a regular variable in the swift because every function have every function has its type。

 In this case， again， that's our add function we define before， right， And it has the type。

 So the type come with。 So the type annotation or the type when you。

 when you express the type right as like this。So。Inside this premise， you go with。Arguments type。

So in this case， I say the a takes two arguments and both arguments are integers and it returns the in。

 right， So I write as int and int。 it means it takes two integer。

 And after the error key or the error symbol is it's a return type。 again， it's the integer。

 That's the type of this function。 okay。Every function has a type and compiler gonna infer the type。

During the compilation。And you will assign this type to the function。Now， as I mentioned before。

 every function in Sw can be used as regular or normal variables。So， for example。I can see well。

 again， we have the add function just as before。 now we can define new variable and we give a type which is the same type as our add function。

 and we can assign the add function to our new ad， which is the variable we declare， right。Now。

 we can just use the new ad variable as a function call。

That's how you actually assign the function to a variable and use the variable as the old function。

 Okay， because they have the same type。 and compiler can do the job for you。Now。

 let's take a look at how we actually。Pass our function around into different functions。

So the add function is， again， the same as before。 Now， we have new function。

 which called calculator， cculator， okay， and it takes three arguments， three parameters。

First parameter is integer。Second parameter again， is the integer。 But third one is。It function。

 I should。So you name as op Thanks for operation。 Okay， and the type is。

Take two integer and return integer。 Okay， and inside this function call。

 we just like use the O P variable as a function， right， We call the function upon the O P variable。

 okay。Now let's take a look at how we actually call this。Function。

 so we can call calculate with one and 2 and again。

 pass into a pass the add function into the calculate function。 Okay， and we will get 3。

That's how you pass function around， okay。Now， there is an example of other possible function types。

 There are lots of different function types in the swift because well， you。

 you can define whatever function you want， right， But there's an example here。 For example。

 the first case。The function takes the integer as argument and returns nothing because we use void okay。

The second case， we takes nothing and returns nothing。Okay。

 this third case is we take nothing but return Booleion。Okay。You can also get lots of。

Different function type。If you won。Now， that's closure。 The next topic is closure。

 and the closure is。It's very， very important， the concept have being swift。

And that's kind of cornerstone of any functional programming language。O。And。Today。

 we're gonna give you a little bit like a brief introduction about closure。

 But we'll get into detail about closure， maybe in week 4 week 3 or next week。But anyway， so we。

 when we pass function around， we often inline these functions。

 And we call this in line function as closure in swift。Let's take a look at the code。And to see。

 what does that mean to like in line these functions。 Again。

 that's the calculated function we define before。 That's exactly same as before。Now， this time。

 I don't pass a add function inside this cal function instead。I inline this function here。Okay。

 that's the syntax here。 You go with a curly brackets。 Okay， inside this。

 the A and B is the parameter that function takes。And use the ink keyword to separate between the body of your function and the parameter of your function。

Okay， again， I use return to add this two thing up， okay。Again。

 we got a three because it's essentially just the add function， but we simplify lots of things。 Okay。

 we inline the add function into the calculate。Okay。Any questions so far。Anything。Okay， okay。Now。

 so if you are familiar with other language， you might also heard of some name like anonymous function。

 right， lambda function， right， you other language。But。So。Actually。

 there are some difference between。Anonymous， like normal anonymous function， or Li function。

The reason why we call this in line function as closure in swift， because。It capture environment。

It's kind of take a closure of the entire environment， and pass it around。And by， you know。

 by meaning capture environment， we gonna see the concrete example later。 Okay。

 and you can see the how powerful it is。Now， let's get to the generic types。

So what if when we actually define our function， for example， when we define the add function， right。

 we don't want to just add to integer。 we want to add function can add anything， right。

But we don't know that concrete type during the， you know。

 during the process of writing the your code， How are we supposed to do that Again。

 we use generic types。The syntax is like pretty like the other popular language。 Okay。

 it goes with angle bracket， and this is a virtual type。 So you don't know what kind of type it is。

 you just give a name Okay， it goes with， for example。

 I go with number okay and I replace all the type with this label。

 like I go with a number number and returns a number okay。

You can implement your a function in this way。 However， the a function actually won't work。

 in this case。 Theres some limitation or theres some constraint when you actually implement this function。

 But we're gonna talk about that later， which involves protocols。

 because you cannot just add two random things together， right， you can be dangerous， so。

The protocol thing is involved in this case， and well get to that。But for like conceptually。

 we want to define a generic functions。 You can go with generic type like this， okay。🤧嗯。Now。

 there's an example。So this code snippper is the exact declarationlaral definition from the standard library。

 Okay， so this is for array。 Okay， so array again takes a generic type and the apple gives virtually as a okay And when you define a pen function here。

You see， it takes the argument。 the external name got omit。 Okay， yeah。

 it doesn't have a external name， but it has in internal name It has new element。

 And the type is the element。 The element is just a label。 It got inferred during the compilation。

Okay。Now， there are some additional notess。 So you have。

 you may already seen this in the first lecture， right。

 So when you declare a array or like you do some type inference type annotation for your compiler。

 You go with the like scrap bracket， right and put that in inside this。

 It means the array takes integer。 And during the compilation。 So it's a synthetic sugar。

 So during the compilation， this is actually gonna swap this thing with this thing。So。

This thing is actually the real， like definition or real type for your for your array。 Okay。

 this is done during the compilation。 You can also go with array angle back in angle back， right。

 during the like when you write your code。 It's exactly the same thing。Okay， now。

Let's get back to our code S code to see how we actually can dynamically change things。 So。

 for example， in this case， take a look at this preview here。 So， for example， like。

 I want that user to be able to。

![](img/6b14e3f8c7d837721a20006465460015_12.png)

![](img/6b14e3f8c7d837721a20006465460015_13.png)

Maybe change the color for the label。Like for now I have blue。And red for the group label color。

 right， How about like， I want that user to change this。Okay。

 so first thing we're gonna do is add a button because， if user want to change anything。

 I have to provide a。Like a way to interact with the user interface。

So maybe I'm going to add a button。Like on the left of this。Icon， okay。

 now it's a new thing like how to actually create a button in Sw U I。 We go with button。

And it takes a string as label of this button。 I can go with change color。And you follow by a。方形靠。

And this thing you have actually， you also again see lots of times like， for example。

 like edgedge stack right here and v stack， all the thing， it's a closure actually。

 So you pass into the for example， here， the button。

So you press in pass the closure into the buttons in initializer and do something later。

So in this cool block is the function or the action we want to define for the button。

 So when user click on the button， what kind of action， what kind of behavior we want to achieve。

 In this case， it can change the color。 I want to change the color， right， So I can see if。

Let see what name we give it， it's a group label color，If。Group label color。Okay。

 equal to maybe what's original How is's blue， right， if equals to blue。

And we're going to change the group label color to maybe green。Else。

We're going to well change it back。To blue。 Okay， let's try to run this code。

You can see the build actually failed。So give the compative， okay， here we go。We can see。

There is some arrow here is。Self is immutable。 Okay， one important thing is self。 What。

 what kind So what self So what。What is self？Okay， so when you use the group label color， right。

 it comes from thestruct， right， and you may。See the。Similar things in our language like inpl+。

 you can use this， right， believe。And in this case， you actually have a cell。

Use the group label color from this class， you go with self。Okay。

 and the Sw is like it's smart enough to infer that you're actually using the value using the variable from the structure itself so you can just get rid of the self。

 but I personally do prefer to be explicit， okay。And why the arrow is。

So why the arrow say the self is immutable。 Okay， that's a very important thing。

 I mentioned lots of times。 thestruct is immutable， okay。Now， hope we actually。You know。

 solve this problem because structure it's immutable。One thing the Apple provides for us is called。

Let me show you。You write like this at state。So this thing is called property wrapper。

 And we're gonna actually to see the details about this thing later， maybe week 7。week 8。

 but essentially， it gives some additional feature。

And the feature is achieved by compiler during compilation。 So in this case。

It's kind of similar like the mutating keyword。 So it tells compiler when you actually change the variable。

 do some special things， like create a new group Car view， which isstruct， right。

 create a new group of card view and swap a location to a new one， okay。That's how you like。

 change the。Variable inside astruct。 you give it a S state before that variable you want to change。

 Okay， now let's take a look at this。Okay， let's resume the preview。And one thing to mention is。

When you have some elements that can be interact interact， you cannot。Give me a second。

 What's going on。So the preview is static。So if you have any elements can be interacted。

 you have you cannot actually interact with the element right inside the preview。

 you have to run it first。 So there's a play button here。

 you can run your simulator inside your X code。Okay。Now it started。

 let's trying to change the color here， you can see now it gets it becomes to green because well we call the specify will kind of be here you has。

 right？嗯。Now there's another thing about this thing， this block， the if else。

When you write your code， you don't want to like sometimes you don't want to so many lines because。

It adds lots of typing， right？And there's new thing we can use in Swift。

It's called Terernary operator。Anyone heard of that before？Y， customer with Colin。 Okay。

 let me first show you the the syntax。So， we go with if。This thing o。ですて。一口。5。いや。你 goい。

What's that green。Howse we go with。Let's hope this thing。Lets get screen a little bit。Here we go。

 So this is syntax of。Turing operator。 So how we do that， how we actually。Understand this syntax。

So first， we're going around this。Code， and we first check the boolean value of this expression。

So this time I say if our group level color is equal to a blue one， right， so if it is true。

 we're gonna go with this one。 If it's not true， if it's a false。

 we are to go with the next one okay and。It returns a value。 In this case。

 it either returns the green color or it returns a blue color。And again。

 you can assign this color to this。Variable， which is our group label color。

 Now you have exactly the thing。Behavior if you want to test it out。Okay， now as you can see。

They're exactly a thing。 Okay， So if sometimes you want to。You know， minimize some code or。

Gues some fancy way to do if L statement。 You can do this way， okay。It's called。I don't know。

 Actually， how to spell that。Tinnary。Operator。Yes， think so。Yeah。Any question？Anything， okay。Awesome。

 man I think that's all for today。 And thank you for being here。😊，All right， see you guys Thursday。



![](img/6b14e3f8c7d837721a20006465460015_15.png)

会系星期五日。