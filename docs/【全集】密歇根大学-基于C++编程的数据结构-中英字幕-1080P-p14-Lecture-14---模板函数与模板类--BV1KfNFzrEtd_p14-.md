# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p14-Lecture-14---模板函数与模板类--BV1KfNFzrEtd_p14-

![](img/203e680e368e4730d31709dd3b8a58be_0.png)

Okay， happy Thursday we're going to move on to templates。

 there's not a lot in this chapter of ZBooks but it sets the stage for what we're going to do with linked lists and stacks and Qes。

So we're not going to do a ton with it today， which is why it's okay we got a little bit behind a little more time to work on the recursion project we got break next week go come you'll be lonely I else be here the week after that we'll get into linked lists which is a bit of a tough topic it's a unique way of looking at data and storing data and working with data so we're going to spend the whole week on that one。

We'll go over the Project two solution and then our last project here will be based on not necessarily linked lists but the idea of linking objects together and keeping pointers to objects think gets to be a lot of fun on the week after that we'll do the midterm review and the midterm so the 13th I'll give you last semester last time I taught this class it was last year's midterm because I have to rewrite them anyway。

 not that you folks would but some people will post those on coursehero。

com which is a violation of active integrity policy anyway but at that point people have gone too far after our course hero and then we'll go over the answers on the 18th should be fine if we have anything extra from linked list we might have a little bit more of linked lists to do on the 18th。

And then the 30th midterm will open at 330 and it will be due 330 on the 25th it's untimed open open book open notes open internet not open neighbor this is your individual effort its not meant to be hard this is hey we've gone through most of the rest of the topics here so you've kind of gotten the rest of CS2 then we're gonna shift gears and move into some data structures stuff I'll check in on that and then move on to stacks and queuees more data structures talk about project three we'll start our group project ideally this is pairs group is a bit no there's just not enough work to do。

We're not going to give you a big you know 200 hour project that you need a group to work on This is something you can do with the pair we do need to work in partners with this we can't do this one individually so if we need to maybe we can do one group with three if we got not number were here and then searching and sorting out of Zybooks streams out of Zybooks and then ethics is just a separate thing with notes This is part of our accreditation process to be in an accredited computer science degree engineering degree we have to talk about ethics which is good we should be talking about ethics so you'll hear it in several classes from here on out not necessarily just its own class but kind of incorporatedrating that into what we're doing sets the groundwork for that and then the last week here of April of class time is set aside just for you to work with your partner on the group project I can answer questions we'll have all that time set aside we will need to do the lab on the 15th so we can get through ethics but that's like a 20 minute lab so it's not going to take a lot of time so you can have most of lab time to work on that final project。

Again ideally， if you're done by the 17th life is good right then you can actually worry about your other finals where people expect you to memorize crap because that's tough and I get it so if're done by the 17ths fantastic all we have to do is worry about showing up and running your program answering a couple questions about your code here there。

It's going to feel high pressure because it's worth a lot of points and you're presenting it。

 but this is something we're going to do all the time in industry and you're going to write some code and show your team。

All your peers， hey， this is what I worked on here， I need some feedback。That sort of thing。

 but this will be silly because we're all doing the exact same project there's not really as much opportunity for feedback but gets us started there so that's the plan for the rest of March and April as we look forward to the first fall spring winter coming again having another fall spring getting a snow in April you know all that fun weather stuff but thankfully the sun's out a little bit later at night and we'll be moving back to daylight savings time which you should just keep forever。



![](img/203e680e368e4730d31709dd3b8a58be_2.png)

All right， so let's talk about templates and let mes make a new project here。这好。

So as we create templates。

![](img/203e680e368e4730d31709dd3b8a58be_4.png)

And the Zybooks just has two sections here， so the first one looks at template functions here and the next one looks at class templates so。



![](img/203e680e368e4730d31709dd3b8a58be_6.png)

Most of the time what we're going to be doing is class templates here。

 occasionally you might want a function template， they're fun and interesting but that's the stage for this。



![](img/203e680e368e4730d31709dd3b8a58be_8.png)

The idea with templates is we can use different types and we've been doing this the whole time we're just not really knowing that that's what a template is at our namespace standard and we're going to include vector so when we make a vector here we say hey。

 I want a vector of and then in these greater than less than brackets braces signs I forget what we call them here we say hey this is a type in here this is my numbers so vector is a template class we're saying hey vector this instance a vector uses integers。

So we're telling this template here what type we're going to be using。So we write template functions。

We do that same idea where it's generic， and it doesn't need to know specifically what type it is here。

It'll still operate on whatever we want to do here so I can say hey I'm going to do the avoid function here and we'll just call I don't know print three times kind of boringing here given what well I need to be given something here and now we could be like hey I want an object doesn't work very well here。

If I want to be able to give it anything to print here。



![](img/203e680e368e4730d31709dd3b8a58be_10.png)

I'm going to use a template and say hey I will tell you what type you are here so we add this little template declaration here to the top of our function and I hate calling it the type most of the time we use T so type name and then T now represents whatever type they're giving us here because it's going to be consistent so when you use this function this T will always be the same type like in this vector of integers the t is int it will always be integers we're working with integers here so here's the T I don't know value and then I can see out the value and then line and maybe's put a little loop in here so for int I't know。



![](img/203e680e368e4730d31709dd3b8a58be_12.png)

。Number zero， numbers less than three。😔，Number plus plus。对楚。

And we can go and print this thing three times of whatever the type is here。

 So B then represents whatever type I'm giving at here is the parameter。

For my print three times value here and I work for any given type so I can call my print three times function print three times I can give it hey。

 the number 10。Working call print three times three。Time， then give it a string test。Right。

 so in this case。This constant character array is the type in this case the type here is an integer right I could even give it other things too right if I wanted to write a class。

I don'Some class。And it doesn't even really need to do anything interesting here， I can give it。

One of those of some class。Some class。And I can call print three times。Given some class。Right。

Whatever we pass it is going to be represented by this T in here。

 so it's generic at this point here so I can run it。Oh goodness nope， I broke it here。Oh yeah， yeah。

 I didn't specify that one shoot。Is it just the sunclass one that broke it。

 might just be the sun classs？

![](img/203e680e368e4730d31709dd3b8a58be_14.png)

Yeah。So it breaks on some class because it says it doesn't know how to print it here。



![](img/203e680e368e4730d31709dd3b8a58be_16.png)

you have a bill error no output stream operator found which takes a righthand type of T so it won't compile at this point because it doesn't know how to output this thing here so with some class we can define that output parameter here I should even forget how to do that I'm just going to go well that's the chatbot here because that's fine right？

So here's my subclass。We should probably add like an attribute here right so private string for。

Let's have an info number here。That's all we need just to have something in here。

 I will go ask chap out here。

![](img/203e680e368e4730d31709dd3b8a58be_18.png)

How can you see out？This class maybe they'll figure that out here that's not the best prompt not really proud of that one。

 but let's see what we get。Here we go。With that， we have to overload the operator for it here。

Generally， what you'll do is you'll say this is a friend function which gives you access to the private attributes here。

C Plus is a big fan of friend with friends with benefits if you're a friend you have access to their private attributes。

 I didn't come up with it here， it just always amuseses me and that's how I remember apologize so we're going to declare this function here as a friend type here。



![](img/203e680e368e4730d31709dd3b8a58be_20.png)

And these get kind of messy， it's okay， we're just going to copy paste in here and we can cite our source。

 right？

![](img/203e680e368e4730d31709dd3b8a58be_22.png)

![](img/203e680e368e4730d31709dd3b8a58be_23.png)

This was UMGPT。GPT， here was our prompt。Here， something like that。So okay。

 how do we go and do this so the values that you give this get to be a little bit funny looking here so。

This output stream reference is what we're going to be returning。

And what it accepts is an output stream reference。And an instance of this class here。

And I like my inline declarations。 that's kind of messy here， I'm sorry。

 but it's just easier that way here。

![](img/203e680e368e4730d31709dd3b8a58be_25.png)

![](img/203e680e368e4730d31709dd3b8a58be_26.png)

And then to actually do that then。We go and take our output stream。And then we insert。

This into the output stream here。And this is the object number。

 right that's the number after we have public， we have private access to it because we were declared as a friend here。

And then we return the outputlet Street。The reason why we need to return the output stream is so you can chain it together here so when we go output with this thing。

 we're also then outputting the end line kind of this one goes into this one goes into this one and with our order of operations。

 we've got see out and then value first， if it returns the output stream we can just keep on going and not have to do it on a separate line here and just makes that life a little bit easier for us here。

So now this one should compile。No， did it not。I didn't give it the。If give it a reference。

 is what I have to do。The reference here。Some class， oh， we never initialized it here。 Okay。

 so let's go and make a public。Some class。And set number equal animal zero。

So I can to be happier now。

![](img/203e680e368e4730d31709dd3b8a58be_28.png)

Hey there we go， and now we get the sumclass number was zero and it outputs。



![](img/203e680e368e4730d31709dd3b8a58be_30.png)

A lot of work to make this so we can output here。This template type， if we're going to output it。

 needs to be outputable， it needs to know how to work with the CAP thing here。

So you can use this for lots of things， they don't always have to make a lot of sense here so there's another example they give you I think it's like add find the sum of three things so if we say hey on want a template type name I think at this it doesn't have to be t it doesn't have to be the type it can be ABCD it's essentially like a variable here we're just going to use it so most people use T。

And this will be a void or no， it'll be a T， we'll call the the largest here of T first。

 T second and T third。So if you give me three T's， first， second， and third， I'll give you back a T。

 which is the largest one of those Ts。My first is greater than the second。

Right and first is greater than the third because this is going to be a little bit messy here。

 that's okay， so first is greater than the second。If first is greater than the third。

We going return first if it's not， then else we can return the third。嗯。No。

 we can't even do that kindly。 then we have to check。And。Comparing three things as massac ago。

 you have to have six comparisons。I feel like you need to have a lot of comparisons here。Yeah。

Because oh no， it's only true if first is greater than second。

But I don't know if third is greater than that or not。Actually， we have to check I guess so and if。是。

Yeah。This is dumb here， sorry， and first is greater than third。

I'll just do it this way here we can return first。Just look。

Just combining you this way and having three yeah。The Intel here is really obnoxious here。

 it wants you to give sample templates here。A of annoying。

And then if my second is greater than the first。And then the second integrated greater than the third。

Yeah。Iturn in the seconds。And if it's not the first and it's not the second。

 it's got to be the third right second as the turn third here。

 should you need just do with two checks。I think。Let's try it and z so we'll see out。

Largest of about two， seven and five。Unline， make sure that one works。

So you should go back to seven if you did it right， we got back to seven。

 and if we put in the other order。We still get a seven？

We still get a seven cool now if we want to see out the largest of some class。

 some class and some class here， do think this one's going to work。

Can I compare is this one greater than this one or greater than this one？No。

 it doesn't even build for me， it says hey it doesn't have the operator so by using templates here we get this cool compile time checking。

 it's not even going to run a crash on me it just won't even build。

One need to try and run because it recognizes， hey， you can't do this thing with that given tea。

ItDoes't work。So we could， we can go ahead in here if we want。

 right we can go override that operator here so I can say Boole operator greater than。

Given a constant some class reference。Is it。Just other， I don't know， what do we call this one here。

 other？And I'm going to return number greater than other dot number。If I'm greater， great or greater。

 let's see if we can do that one now。No， no billairs shoot。Count access private member。然后。

Have you call this one a friend one too， really？So what have to do， no， that's not right。Rer。Yeah。

You can make a public function here and that seems annoying。That's my error I can't get。

Private member。Eperator。Oh my goodness， I wrote that in the private section here。

That should be in the public section。

![](img/203e680e368e4730d31709dd3b8a58be_32.png)

That was my error。Not the number itself but that one okay。

 and then we can see which one's greater you know it's all the same one here it's not very interesting so maybe we want to be able to set that for number。



![](img/203e680e368e4730d31709dd3b8a58be_34.png)

And number equals zero the default and then this number can equal the number。This number。

so I shouldn't be able to make one that's bigger so some class。

That one's a zero and then a bigger class。And a smaller class。

So I don't know like negative five should be smaller and bigger can be like 10。

And then we got some class， bigger class and smaller class。



![](img/203e680e368e4730d31709dd3b8a58be_36.png)

So let we show you out author 10。Hey， we got the1 out。



![](img/203e680e368e4730d31709dd3b8a58be_38.png)

Yeah it's a little bit silly， these examples are not super useful most of the time here。

 but it gets us introduced to the idea of templates here。

 or I' got some type that will be constant in the rest of the function here。

Excuse me now vector is actually a template class not a template function right so when we declare the class it's a given type here so thats what we're going to see next so we can write our own template classes here。

Second of a class for， I don't know， if we want to call this one， they do like triple。

 triple is kind of annoying， but that's okay。Call this one a pair。

Actually we already did a pair right， we used the pair in our last lab here。Shouldn't do pair。

How we have， I don't know。😔，Associations went up。And then we'll make this a template。

Type name T here。

![](img/203e680e368e4730d31709dd3b8a58be_40.png)

So in class for associations that we have to add in， there's another line we have to add here。

 what does that lie look like？You have to add in。😔。



![](img/203e680e368e4730d31709dd3b8a58be_42.png)

Oh that was it， okay， we don't have to have it more。

So now anywhere in this class I can have T be a given type。

 so I might have a private section in the public section right we'll have hey， here's a T for。啊。

Here's the word and be for the definition。Or something。

I don't know these isn't really great being templates here， but that's okay， we're just practicing。

And then we can make a associations function here。And we want to take a T for word and a T for definition in their constructor。

 set this word。It was the word and a this definition。It's a definition。We can set these things here。

 so we'll give it two。How do we call it key in value like that that's what like when we do our maps here that we do keys and values we'll do that we'll do key。

Ply and I'll rename this one to value here。Okay， so now we got keys and values and rename those ones shoot。

Key value。😔，P and value。All right， so now I can make an instance of this one here it's not super helpful right we probably want a way to get these things back out so like a gi key。

Turns the key， NT get value。Tns the value so I can go set and get these things here now right and the return type is whatever this template is whatever you want to call this one here so I can go and make one of those here and do it up at the top maybe。

Here's my associations。What type is it just like an in vectoror of a given type here will say hey。

 this is a type string， I guess we should use string。Inlu string。Okay。

 so all of associations type string here， and this is my dictionary。嗯。I need parenthesesis， okay。

 cool。And then oh， we never gave it， we have to give it some values here， right， so we might have。

C++ and then the associated value with C++ is annoying。Proming language。对。

and then I can do things right I can get my sea out。😊，Dictionary dots get key right。

 and an in line and a dictionary get value。It value we're just holding like。

 here's two pieces of information here， but they're both of type string here。Right？We should we。

So yeah when you're using it you say I will use it and here is the type I'm going to be using it as in the class definition it doesn't know what type it's going to be it's just some kind of type here so keys and values are fun but having them to be the same type is kind of obnoxious here so if you want more than one you can have more than one we just common separate so type name now we can't use T again because we to use T so a lot of times people do k and V for key and value or T1 and T2 or whatever you want here right it doesn't really matter here and I'll have。

He wanted T2， he wanted T2。Here so I can store two different types here。

RightAnd you can have a bunch of these I think there's a limit somewhere somewhere around 16 maybe I forget what it happens to be but you probably aren't going to need that many here so one。

 two， maybe three depending on how fancy you want to get here but now we can have two different types trying to go create it now it doesn't like it says oh what's the other type here well it's string comma it could also be string but it couldn maybe the integer right I will say hey this one relates to I don't know whether do we have 14 now I forget what。



![](img/203e680e368e4730d31709dd3b8a58be_44.png)

21 version of C plus is current。

![](img/203e680e368e4730d31709dd3b8a58be_46.png)

23， there we go， okay， we're on 23。

![](img/203e680e368e4730d31709dd3b8a58be_48.png)

It's been a little while guess since I looked it up here。But again， it still works here。



![](img/203e680e368e4730d31709dd3b8a58be_50.png)

Fine， we can do these things， so C1 and 23， we get our key， we get our value。

 It works the same regardless of what types we give it as long as we can do those things So for it just to get and set。

 we don't need have sets or we just have gis。It's not going to matter what the type is here。

We're not trying to output anything， we're not trying to check greater than or less than so you can give me any type you want here。



![](img/203e680e368e4730d31709dd3b8a58be_52.png)

For these types。So they did， hey you've got three things of it， you can get all of them。

 you can get the minimum item， similar idea here which one is the smallest。There we go， sure。

And then hey， this one is a bunch of integers， this one is a bunch of shorts short。

 you can do all of those ones here。So that's our class template。Is there another section？

How does that not show。Oh does。 it is here。 Okay， the math values， okay。Someone used。

This is a building your own map right when we did our own section with the standard Tt library。

The containers here right it has a map type already built in right you say hey。

 I want a map here's the type of string here's the type of it we've done these already right now we're learning how to build them ourselves。

Which again is not super interesting for most of the cases here。

 but once we start talking about linked list and building our own containers that store things yeah I want to be able to store anything right I don't want to limit the user to only be able to store integers or strings or floats and have to worry about doing all that other stuff myself here so。

If you want to write your own class templates here is super helpful if you want to be flexible on what you're storing here and again it works if those things have those correct operators right so you have to be able to compare less thans or greater thans or whatever we're doing here so if we just wanted to flip around our。



![](img/203e680e368e4730d31709dd3b8a58be_54.png)

larrggest here to be smallest right we'd have to go and implement the other less than operator right because right now it's only checking for the greater then so it's really cool you get the compile time checking is hey you gave it this type but does it really fit here。

 which is cool。So I think that same idea like we could sort dictionaries and things there's a function for that in the algorithms library。

 it's not going to let you sort things unless you can actually compare them greater than or less then right I think we do we look at that one when we looked at our vectors。

 do we look at sorting or do we not yet？

![](img/203e680e368e4730d31709dd3b8a58be_56.png)

Somewhere in here， sort。明啱冇。Yeah， the comparisons hover from chapter 6， we did sort。

Because I love this search feature it's nice， so if you include algorithmite。

 you can store it from a given endpoint here。As long as those things are sortable right so this vector of review only works if you've added in this one here。

Oh look at they did it constant at the left and a right hand side， Okay， sure。

 and then bother with that， I just had the one。嗯。so they actually were able to define find this outside of the class。



![](img/203e680e368e4730d31709dd3b8a58be_58.png)

But。Either way seems to work okay。Al， we got。Template types。For functions。

 template typess for classes。It's about all we need to do with them right now when we come back on Tuesday。

 we'll actually build our own linked list， which is a template type。



![](img/203e680e368e4730d31709dd3b8a58be_60.png)

Sort of like a vector you can add and remove things from it， it's nice and friendly。

 but it'll be a template class and we'll have out all of spring break to forget about it here。Just。

You know， sure。We can do a little refresher if we need to on the 11th。

 but I think that's about all we need to cover today we've hold you too long。

Making sense or at least not okay cool so we'll come back to that don't forget the checkers project we're working on our recursion project。

We have that one's due coming up on the 13th so if you got questions let me know if you want to forget about a fall the break that's okay actually take some time off it's good for you come back we can talk about it more on the 11 talk about it in the lab that sort of thing is fine just don't wait till the morning of 313 for questions please okay that doesn't go well for people。

Great， awesome folks take care and I will see you in two weeks。



![](img/203e680e368e4730d31709dd3b8a58be_62.png)

She。