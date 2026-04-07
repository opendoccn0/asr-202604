# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p05-Lecture-5---继承与多态--BV1zVAazyExs_p5-

All right， let's pick it back up here where we left off。 so we had to。Polygon。

 we can make a couple polygons， but Yes， oh man。 thank you。 It didn't take two minutes this time。

 You're able to catch me like 10 seconds in。I knew I had the button too。

So triangle is a polygon he knows how to do area， but all by itself polygons can't really do area。

 so if we were to make a polygon just a generic polygon， let's just add another button here， why not？

This is the best UI ever。We'llCall this one add polygon。We'll make this and we'll take our polygons。

We'll add a new。ThePogon with I don't know。 number of sides。 How about。Random do。A new random。T next。

Let's do between one and。Max value exclusive of the upper bound。Sure， how about 10。

 so we'll get one to9 for a random number。And then the name of it here， then we'll just call。

Generic polygon。We'll add the polygon and then we'll call our update polygon label code。

So she got to add a random polygon。But no our code crashes here because we have a not implemented exception。

We don't know how to compute area of a random polygon。

So we could either figure out how to skip it in our two string。Right， or？

We can change how this is marked here。And we can say this is abstract。

 that was the other option we got here。Now with area。

 you can't have a body if you'd mark it as abstract， so works the same way。 Did you do these in C++。

You didn' okay， we didn't get to upset， that's all right。嗯。There we go， no。There。

Why is it upset with me again。Come on。So if you have that abstract function， you have to tell it。

 say the class now is also abstract。So we go back up and say， hey， this is an abstract class polygon。

Now everything's fine， oops， no it's not。If you mark a classs abstract。

 you can't make an instance of it。Says， hey， I've got some part of my definition。Some stuff works。

 some stuff doesn't。BecauseI don't know how it's supposed to work。

 so now I can't make a new polygon if I've marked it as abstract。All， so once。Market as abstract。

えどうぞぞ。Now， what's fun with this。 If I go make another shape here， let's go make say。他 about的。

Trapazoid， is that the one that has？The two different parallel lengths， okay， so trapezoid。Trappioid。

 that's the fun word too。 If we say， hey， trapezoid is a polygon no。We get some other stuff。

The first one right is the constructor， sure we need that。

 so we know it has four sides for trapezoids， that's okay。可以。

The other thing that it has to do is it has to implement the abstract class。

So because we've marked this method as abstract， any class that inherits from it has to implement it。

That's part of the rule。 part of the contract here。

 So the easy way to implement it is to throw and not implement it。 That's a little bit cheesy。

 but that's what we were doing before， right， with polygon essentially saying。

 I don't know how to do this。Now there's a way to do this right， trapezoid area。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_1.png)

A plus B times height divided by2 length。On the parallel sides。

 each is the perpendicular distance between the parallel。ハリケット入った。How do you compute oh。

 you make a triangle， du， we can make a triangle， okay？We can math this， we know math。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_3.png)

All right， so。Get side length， set side length isn't really going to work well for us。Because。

We're going to run into some trouble because these sides， what you want to call them one and three。

It has to be the same， but then you can have different lengths for0 and2。Will probably work。

 So we can add a。O。Our override。Set side length。So usually we just set side length。

 but if my side index。Is equal to one。I will say mod too。Equals one。Then we have to set them both。

Otherwise we just set。As you can set zero or two， the top or the bottom， independently。

 but one in three， we're going to they have to match。什F。We are odd， we' set the odds。

 otherwise you can set them independently。喂。So if this gets a little funny and how do they know that we're counting zero is like the base。

 I don't know。We could probably come up with some way to tell them that。

It's okay for right now or maybe we maybe we add some stuff。 let's add a public static。

Int base side index。Is zero。And then a public static int。Top side index。You zero。

Or two right and public static in。Sides， right。Side side。 Oh my goodness， side。

It's a really side left and right。And right。Index， side index。

Equals what maybe we'll call that the left。Side index， and then we'll also have a right side index。

 there we go。Why not， So now we've got some nice little static values people can reference here。

I think we can say these are read only to write static read only。It's like saying they're constant。

 they get set once。So instead of Consant。Can read only？Okay， think you actually。

 can you use constant。I can use it doesn't like cons now。Yeah， okay， if you suggesting to read only。

They don't use constant， we still a say read only， they get set once and stuck。All。

 so now we can say， hey， if it equals the left side index， that's a little bit prettier here。

Or equals left side index or。You say more？Side index is equal to the right side index。Now。

 our code is pretier。We didn't change the functionality， but we have pretier looking code。

That's pretty right？All right， God， I'm glad you agree。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_5.png)

Okay， so for area。Let's go to Maland， so a plus B times the height divided by 2。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_7.png)

Al， so we need to get the height then。 So I'll have a double for height is going to be， so the。

Length of one will be the hypotenuse。So a squared plus b squared equals c squared。

 so we need c squared minus。A squared will equal b squared。 C squared。

 let's just pause for a second here and do this。A squared plus B squared。Equal c squared。

 so then that follows that c squared。Minus a squared。Equals b squared。So then B， which is the height。

喂。So when B is equal to the square root of。C squared minus a squared。All。I think we did it right。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_9.png)

Yeah， height time divided by two。 Yeah， well， we can either do that now or later in the formula I think。

 right？

![](img/8f63bde97dd5b09be17f3d6ac3f25454_11.png)

So height is the square root。Math up square root。Of so c squared。Was going to be。

C squared is the length， right， but how do we get？

![](img/8f63bde97dd5b09be17f3d6ac3f25454_13.png)

The a distance。But it should be half of the length minus this length。If the longer length。

 minus the shorter length， take half of that should be the distance of the one triangle。

For trapreezoid。Right。I think。This is like geometry guys， we should really know this。All right。

 hangang on， hang on， let's do GT， let's just cheat here。Actually， let's see if it works， I guess。

 I don't know if should get good code here or not。Calculate the area of a trapezoid。In sea sharpp。

A list of side linkss。Where's side zero and two。Or the top and bottom。看到我有。Cls。I got of info。

We'll try and see。If it works， I'll be happy。First base， second base one of the sides。C squared。

A plus b times a minus b divided by4。That's。That's the height divided by divided by4。また追たた中減。Yeah。

 but why。So this is oh， Okay， hand。 So the difference in。So a plus B is the lengths。On the top。

 so we add them and then we subtract them。Sure， this is probably right， I don't know is that。Anybody。

 math majors， no， not at this point。Ys。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_15.png)

All right， well let's try it， see if it works for us here。中。C。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_17.png)

，What was C。One of the sides， okay， sure。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_19.png)

Slide length。All right， we'll have a gi side length。Of zero。Get side length。So。RB。

It side length of two。And var C。Get side length of one。And then you'd say Chad GbT gave this to me。

看吧。第。M no。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_21.png)

Right。And what do we ask it here？

![](img/8f63bde97dd5b09be17f3d6ac3f25454_23.png)

喂。Is that oh， yeah， divided by  two divided by two because that's the average length？

So the average length。Right。And divide by two。That's not every square。是呀？

That's8 plus b times a minus B。ations， right？A squared plus tiny time a times B is。A。

Subtracting a plus AB， which givess you enough hanging so it's just be spare。Aace where， right？是那个。

Is that like foiled I？I think it's。Wow， that's fancy math， so you do the foil。

 it's been a long time since it took a math class。啊边。Well， but so like we could foil it。

 right if we wanted tod。Yeah， but so you can do this。Is that the commuter's property？Yeah。

 but it does the same thing。We're going to try this。s I think' aboves thank。

 so if A equals2 and B equals 3， right we。A squared minus b squared。Great， we'd have。4 minus9。

Or we could have two plus three。Times 2 minus-3。So that would， if we filed it be two times 2。Plus。

M-6， right？At the first then the outers。And then the inners plus six。Minus then the outs nine。Right。

The first。Yeah，4 minus9。That's fancy foil。It's been a life for math。All right。Sure。

 so a squared minus b squared。Here。So， we get。And那种。All of that。Divided by four。

Is that's divided by  two divided by  two for some reason？没事儿。C squared。Minus so that divided by4。

Sure， it's got to work。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_25.png)

We'll see if it works。So we get a height。 right Now we have the height。 Now we'll go back to。

The height is one half， oh here we go， the area。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_27.png)

We'll call that H then， right？A， B and C and H， I hate these variable names here。 These are terrible。

 right， So let's rename that。 So here's bottom。There's top。

If you have to have a comment that tells you what it is， your variable name is bad， right。

 so we can yell at chat UT for naming these terrible。Top inside。And then H is terrible too height。

Okay。Will you turn the area？Give it a little format here， what do you think， do we do it okay？

She tried it out。And we have trapezoid， so maybe our button here then。

All the way back to our fore now， we can't make new polygons。 Maybe this makes a pump trapezoid。

So we'll take our polygons。We'll add new trapezoid。Given， I don't know， trapezoid。Treppezoi。Oh。

 but we need to be able to set the lengths on this， right？Trapezoid equals that。

And we can call sidelink。は。Valent length for trappioid， I have no idea about four for zero。Oh。

 let's make it a rectangle， right， because then the mass should work。

Because we know what the lengths of a rectangle are， right？

Does that work out if it is a perfect rectangle？A squared minus b squared。

That's how we can check the formula right。As the a rectangle is to triangle。Well。

 so the bottom of time the top， right it'll be zero。So it's zero divided by4 nothing。

 and you have sidei time side， the square root of that。For the height。But should be right， you know。

 so if the side is exactly the height， the square root of side squared is okay， the math checks out。

 I think it's going to work。All right， so then we just need the length of where our code go here。

You didn't know we do this much math in this class， did you？All right， and then set the side length。

make we'll make it a square， right， Why not？Squares are fun。And three。Oh， thank you。

So adding a polygon， we get a trapezoidie here。A of 16 perimeter 16。 it's a square。All right。

 I think it checks out。So now we have an abstract class here。

 the whole point of an abstract class is they share some pieces。Here。

 but the rest of the functionality that I really want， I don't have yet。

 and I'll implement it in the child classes so we can force someone to do that by mark it as abstract。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_29.png)

So let's the deal with abstract classes。嗯。We did two strings， we did base classes。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_31.png)

You can cast things for fun if you want， we can force them to be certain types。

So we haven't done anything new yet in any of these， right。

 that we haven't added any new features or functionality。But some of these。

 we might want to add new things， I don't know why。Let's say we want it to。 So for trapezoid。

 maybe when I add a new function。Like void。嗯。Oh let's return a straight。How about。Get。Trapazoid。

 I don't know， I'm running out of ideas here， but if you want to get a trapezoid。In turn。

 I'm a trapsoid。So as we're looping through。Because we're treating them as the polygon type。Right。

Here in my polygon。There is no git trapezoid。Because it doesn't exist in the polygon class。

Because I'm treating them as their parent type， I only have the functionality that is defined in the parent class。

Because I don't know what subclass it is currently at compile time。 Now， at run time。

 when it's running， we can go and do some cool stuff So I can say， hey， I want a to trapezoid。Tpioid。

And I can try and cast the polygon as a trapies。It's been too long a day。As a trapezoid。

So this will force it or try and cast it。So you trapezoid。Here。

And I can say if my trapezoid is not null。Then we'll go and take my text and add。Trapazoid done。

 get trapezoid。Because we wrote out a method。That exists in the trapezoid class。

 so if I'm treating it as a trapezoid， I can go use the trapezoid methods。But when I try and cast it。

 it might be known。So if I add some triangles。哎哦哦。Unable to cast it。Well can't cast。Your triangle。

And as the trapezoid type。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_33.png)

That one crashes on me。O。Crashes on me。We can check the type of， first。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_35.png)

So' say hey， if the。Holygon get type。Is equal to trapezoid。Nope， let's not。Tpe， type of。

Type of the trapoid。 Here it go。If it is one of those things。So they can say， hey。

 while it's running。Figure out what type it is。So look at the polygons type here。See what type it is。

 if it matches the type of the trapezoid class， let's go do something。

So we get this really cool runtime polymorphic behavior， so if we had a triangle by polygon。

 we know is a triangle。It knows it's the polygon here。Is the triangle class？All right。

 so that one is not true。Doesn't work。 That's not we can continue on。

 But now if we want to go add a actual trapezoid， right， the first one's nothing。

 but the next polygon now。It is a trapezoid。The type of this one matches the type of the trapezoid class。

So while the program's running， we can interrogate the actual class of something。Which is super fun。

So now we can get that behavior that we want， we'll we keep forgetting the new line right and this says。

 hey， I'm a trapezoid。We should add in some new lines， certainly。Plus environment new line。

 there we go。So if I have polygons， let me take out the right point here。You get。Tezzos。

More trapezoids， we should do more new lines， I guess。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_37.png)

So I can add trapezoids or I can add triangles， and as it loops through。

 it's looking at it at runtime。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_39.png)

This was really neat。You can also try then the ask keyword because that's kind of annoying， right？



![](img/8f63bde97dd5b09be17f3d6ac3f25454_41.png)

So it's say， hey， as instead of all this mess。That's what we were trying to do the first time so we can say。

 hey， I。Or trapezoid。As。嗯。Coly on melt trapezoid。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_43.png)

Com my on， nope， hang on， what's my。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_45.png)

あ。EqualsThere we go， polygon。And as a trapezoid。And if my trapezoid is not null。没有。Yeah。

 we can just do this line。So again， what we're saving here is one set of indentation essentially。

Because we hate indentation。If you have to tap the in， it makes us sad， right？

We've already used trapezoid。Sure， trap is only too。Celoid 2。

So either syntax here should work for us。Just little syntax shortcuts。Yeah， rectangles。

 they still work。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_47.png)

Okay。So。Other things you might have noticed， we don't have access to polygon's attributes。

 right if we mark this thing as private， we can't get it side length。

If you want your child classes to have direct access to it， we can mark this as protected here。

And then at polygon， we can go in now we can go or other classes， we can go and access side lengths。

Protected。Child classes。Have access。Does a protected access modify ringbell can we used that one in 200？

No， we're doing a bad job in 200 then。That's okay。So in rectangle。

 that instead of calling set side length every single time because it's kind of annoying。喂。I mean。

 I could do that， but now I'll have access and I can just say my side lengths。What at the side index。

 so at zero。Equals side length， we can just do it directly here。Right。Access。The protected modifier。

Fire， yeah，s there's an eye there， right。Either way works， we can still use the public functions。

But now we also have direct access because we said， hey， this has protected， me and my subclasses。

 my child classes， my base classes or drive classes have access。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_49.png)

So we can use that modifier if we want to give them access to it， and then of course。

 because you can do that， you can also prevent yourself from being inherited， you can add a sealed。

Modify to your class and say this class cannot be inherited from， so it's really obnoxious。

 but some people do this。嗯。A lot of the library classes have this for， I don't know why。

 but you can't inherit from them。That's okay。 that's a lot。How are you feeling？

Let's see we talk more about classes， we do classes， I'm trying to design。Heritance。

 we didn'theritance， our base classes。あ。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_51.png)

Let's see。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_53.png)

I think we're pretty good。 What do you think， let's see， I think because that leaves us。

Interfaces and the rest as we go for next week， yeah， polymorphism。That the last little piece。

 this virtual， the override keyword， abstract， we did those。Is the book still doing okay。

 anybodys still reading it？It's worth 30 bucks， right？It not a bad book， it's not a $200 textbook。

Okay， cool。think the last。Pieace here using the new keyword is really ugly。

 Don't do new instead of override。 So sometimes it suggests you want new， you almost never， never。

 never want new。 new is like the opposite of overriding and saying。

 I want new behavior I don't want to override the old behavior。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_55.png)

It's super weird and confusing， so just don't use it。



![](img/8f63bde97dd5b09be17f3d6ac3f25454_57.png)

It's probably the easiest that way。All right， I think we can actually call it a day then so we'll have a little bit of time we could work on Yatti if you did partner。

 I got a couple partners， so I got shared GitHub repository access。

A couple things when you're using GitHub。If you both change the same file and try and commit。

 it will get a little confused。Because I won't know which version to keep Usually you can fix it Vis Studio actually has some tools for that。

 I'll say， hey。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_59.png)

Which versions do you want to keep and you can tell which versions you want to keep or which lines sometimes it gets confusing though so send me a message ormi you know call me if it comes up we can do a little screen share and figure it out。

But once you have a commit， your snapshot， you can basically always go back to it。

 So if it gets super weird and you're like， hey， I lost half of it because I'd had a commit and then they had a commit。

 and then I did a dumb thing， we can go back to it。 won't be the end of the world。 Okay。

 but reach out sooner rather than later。 the longer it takes to go back and fix it。

The more issues we might have with it。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_61.png)

Should be pretty good there。 So we got the yats to do next week。

 So we'll finish up this last little bit of object oriented programming。

 and then I'll go over my Yatszi solution that takes me about an hour to build again。

 most of it to be dragging buttons around the screen and labels， which is really tedious。

 So if I actually come with that prebuilt。 I that okay I won't show you how to drag all the buttons around。

 I'll steal that from last time。 And then we'll just write the rest of the code for it。

 That's the interesting piece okay。We can go from there。All right， so while we work on the project。

 I've got the quiz out there for classes in unit testing。Already I'm finally maybe catching up now。

 now that it's February， we'll just pretend it didn't happen here， and we'll go from there， okay？



![](img/8f63bde97dd5b09be17f3d6ac3f25454_63.png)

All right， awesome thanks folks。

![](img/8f63bde97dd5b09be17f3d6ac3f25454_65.png)