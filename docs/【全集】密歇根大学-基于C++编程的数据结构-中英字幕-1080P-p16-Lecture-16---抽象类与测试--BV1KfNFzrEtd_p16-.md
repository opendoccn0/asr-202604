# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p16-Lecture-16---抽象类与测试--BV1KfNFzrEtd_p16-

![](img/ab4e85c9dc37672370be7f130bebb445_0.png)

Alread。Happy Thursday， we're going to finish our topic on inheritance here。

More pieces to look at more advanced stuff， so i'm hopeful you might have heard a little bit before I'm not going to go into some of those other topics here and pull up that Zybooks。

So a couple pieces that we didn't get into yet here with inheritance， this idea of an abstract class。

And this is actually really cool to be able to have an abstract class here lets me have base functionality not that one here。

 sorry I do I didn't open a visual studio that's what I'm looking for。ち。She。

So we did our rectangle and square， which were not very interesting here with those right。

 but we saved a little bit of time here。

![](img/ab4e85c9dc37672370be7f130bebb445_2.png)

But it'd be nice if we could do another level here right because when we deal with shapes there's a lot of different shapes I think back to math class math teachers love shapes we can like shapes too let's add another class here how do we just call it polygon so I have just a polygon header。

Here oh， this little be too big， so we're going to using namespace standard。

And we're going include vector。And includes string， I think。I forget if you need that one or not。

 a to class for polygon。So with squares and rectangles， right， we had height and width。

That was it here we knew what those values were now for polygons， they're insided。Right。

Some number of size。 That's what makes it the polygon here。 So for us to track that。

 we probably need a way to store some number of。Sidelights， but we could use vector， you know。

 why don't we do dynamic memory for fun just。Sure， that should be entertaining here。

 soll have our private section， we'll have our public section here。

Now our lengths probably need to be doubles here， I mean， we could say they could only be integers。

 but。I don't know they might be double， so let's have a double pointer here for side lengths。

And then we'll have a int for number of sides， so we need to know how many sides and then we're going to track all of the length of those sides here。

Okay， so to create a polygon we're going to make polygon constructor that takes an int for a number of sides。

 so if you tell me how many signs you have we can go create this polygon here。

Like this number of sides equals a number of sides and then my side lengths can equal a new array of doubles here of number of sides so we'll size that to how many sides you told me so we can use this dynamic memory here we could use a vector。

 but again we're just going to practice this one for fun。And if we're using dynamic memory。

 we need to make sure we're cleaning up after ourselves。

 so we should be able to write a destructor for polygon。Which goes and frees up that memory here。

 so we just delete our array of side lengths。Make sure when we're done with it。

 just get rid of it here。Now probably should also add our copy Conor and copy Simon operator。

Is it okay if we just don't right what we'll say to you add copy constructor？

Your copy assignment operator。Just like we have to have all three if you're doing one you should do all three right because we're dealing with the dynamic memory the defaults just don't work right if we do it this way because remember if you if you copy the value of something when it's a pointer the value is where it points at so the default copy for me will give me two polygons with the same set of sides。

So it's not what we want here so we'll pretend like we're going to do it because we've done it before the sake of the exercise。

 we don't need to do it again here。Right， so then other things we can do with polygon。

 we should be able to go and get a given side length here called a double4 gi side length。

Given a in for a site index。And then we should say and you check this。

 so let's include our exceptions here， so we're going to include our standard exception。

And if my side length。Our site index is less than zero。Or my site index is greater than。

Or equal to my number of sides。Then we're going to throw in valid arguments here。Inval index。

This is no good， you can't do that。But if it's a valid number。

 then then I'm going to return my side lengths at the site index。Great， I'll give you the value back。

 So if you give me a good index value， I'll give it to you now with vector。

 we wouldn't have to do the sameity checking。Because we knew it would crash with the at notation when we give it an index it'll crash on us。

 this one we have to be a little bit more careful because we're using dynamic memory。

Just be a little careful and then we probably need a way to set a side length or side length here so if you say need for a side index。

And then the double for the side link。We can go and set that one again we're going to s an check。

 So if I have the same encode more than the ones， I should know bad about myself。

 So let's right click here and do a。嗯啊。Wherehy is it here where it go？Quick actions of refactoring。

 where we want to extract the function， I want to turn this into function。Because I don't know。

 check index here， sure。So we can call check index given the side index and we'll do that mean that for me right maybe way we don't have to do it more than once right and again you can just copy paste or cut and paste I like when the tool doesn it for me I think that's fun that's all now this。

Check index probably should be private though right because no one else needs that function outside of my class the public pieces should be what we want people to use hey here's a public function you can use this one。

You don't need to check an index and that's not anything you need to do here。

So once we've checked our index， then then we can go and set our site index。

Side lengths of the side and next to the side length。Sure。

 we'll go take that value if it's good right now we could also check the side length。

 make sure that's valid so if my side length。Is less than or equal to 0， maybe less than 0。

 I guess0 might be okay。 You can have like。I don't know what dimensional shapes and two dimensionals。

 if I don't know how any of that works here， so that's fine， we'll throw a invalid argument。来。

Cannot be negative。Right，Sure， again， just thinking about things that people could give us here when we're writing our class。

 we ought to protect the integrity of our class， if there's an invalid value， don't take it。

And we could go crazy here with checking all sorts of things here。

 not super concerns and just thinking about things and trying to be proactive。

know we probably also need a way to get the number of sides right we don't have a function for that。

 so we'll have a number of sides。Turns the number of sites again chatbot could write that for us。

 but it's more work to ask chatbot to write one function notice this it just write that one if I've got seven attributes it saves me a lot of time here。

Oh excuse me， so you can get side lengths， we can set side lengths now if we know this class should be inheritable。

If I want to take polygon and they make special kinds of polygons here because I'm planning for inheritance。

 I need to mark these functions as virtual that should do something different here So turns out set side length is probably the one that needs to be different occasionally because weird things will happen so imagine if rectangles are polygons but you can go and change an individual side length。

 you can make something that's not a rectangle anymore。

Because you've changed your length so they don't match the width。

 they don't match right so we need to plan for this to be over writtend so we' also mark this as a virtual function here。

Other things we can do then， we can have a gi perimeter right so if we have a double core gi perimeter permeterter。

Right。We should be able to compute that now assuming they close the shape I can't guarantee that I don't even know if there's math for that sort of thing here that's fine we don't we don't particularly care we're just going to sum that list here so we'll have a double for perimeter。

Starts at zero and then four。Double value in。Side lengths。Shooting nope。

I'm going to go by index the week for index equals zero。Yeah。Index is less than number of sides。

Index plus plus and then we'll take our perimeter and we'll add to it。I side lengths。同啦。

Plus equals side lengths half the index here。go ahead them all up or though we can return rent。

meanJust looping through looping through array nothing interesting here although we couldn't use that quick I thought there's a way to use that quick note maybe if I dereenced it I forget or we could use pointer we got options here right I think index is easy we're familiar with that one。

没。All， so we can get perimeter。This is all fun right now what if we want to be able to compute an area？

RightFor a general polygon， we don't know， but if I want anything that inherents from polygon to be able to give you an area。

 we've got an option for that。 And that's where we get into this idea of abstract classes。

 So an abstract class is a pure virtual function。 That's our technical term for it。 It means。



![](img/ab4e85c9dc37672370be7f130bebb445_4.png)

We've not defined it， I said it should exist， and I said it doesn't exist here。

 so only classes that inherit from this class， this base class。We'll implement it。

 but there is no implementation here it's purely virtual so most virtual functions right we've got an implementation。

 you can set aside like there it's not purely virtual。

 we're saying you can overwrite it if you want to， but you don't have to if we had a pure virtual functions we say virtual double gi area equals zero or something is that the notation how do we do？



![](img/ab4e85c9dc37672370be7f130bebb445_6.png)

Cons equals zero， there we go。What equals zero。Now we've got a pure virtual function。

 so this doesn't have an implementation。The means is I can't make a polygong。

Because there's code that doesn't exist here that we're telling the compileilr should exist。

So when we go inherit from。Polygon， then is's going to tell us， oh。

 you have to implement this pure virtual function。So if we go back to rectangle and we say， hey。

 I want rectangle then to extend polygon， and we've got to include。Oliggon， no clarity， polyliggon。

There we go， if I want to extend polygon polygon。P， right， so extend the public polygon bit here。

And first thing iss telling is there's no default constructor， okay。

 well we can fix that so let's go add our default constructor so we're going to call then polygon and we're going to give it for the I of four sides I know how many sides the rectangle heads。

That was's pretty easy， okay？So we can call that we'll set our with we'll set our height now what we want to do now is is warning us let's see。

 does it give us this no they missed something。That's a weird error。Yeah。

I know what match polygon it does， what am I missing something here？Let me just go build real quick。

And she give me the error。There it goes， square or rectangle could not instantiate an abstract class。

Oh goodness。We're missing this piece here of Git area。So something is， you can't make this。

Because you don't have gut area， right？Pure virtualual function Ga has no overrider。

So that's our error message here， there was a pure virtual function and you didn't implement it。

You can't do that， So we're going to go back to rectangle and we have to go implement that function right。

 so we're going to have a double for get area。Now， this one。

Can't offer load functions that's yeah no this so in this class we're going to market as override we' say hey we're overriding this one here oh i'm sorry shoot yep we need to get rid of that one here that's why it's upset with us。

T like timess width。It's not override all because it needs to be constant， sure。

We got of the constant， so if it's a constant return value， that's fine。So now we have good area。

 so now it's a little bit happier with us。we got this one here did our lines go away。

 I think our lines went away， yep our red lines went away so it should build because we have an implementation for it。

But it's not really correct here because now we're doing a lot of extra work right because I've got a height and a width stored separately and I'm not using that side length array。

Or yeah dynamic array so we can actually get rid of length and width here。

 which is nice because I don't need to track them separately what I need to do then is I need to set my polygons side length to certain values。

Right？So I can say I want to set side length。Of what side index so widths。

 maybe it will be zero and two to the width。So when you go to set the width。

 I'm going to set both index zero and two to the width。And when you go to set height， I'll set both。

0ero， or I'm sorry one and three to the height。So I'm going to do that one for you。

Right and then so then height me said was one and three so I can return。Get side length of one。

And with is get sideline。Of zero。And the perimeter， then we have to go get those side lengths。

 so get side length。zero。Plus get side length of one。Add it together times2 get my perimeter。

 but actually we don't even need that， right because we we know what perimeter is from our parent class。

 we can do that So then get area there we go。 So now we can get side length of0。

Times get by length of one， but this one we can change here。WhatPlygon。Kit side length。嗯。

Why is it unhappy？Object as type quaifiers are not compatible with the member function at side lengths。

My zoom is too high， I can't even see what that is。😔，Object type is constant。

I'm just going to get rid of constant because we don't need that， that's obnoxious。

That'll make my life easier because we don't need to like these would have to be constants and we could make those it's okay it's not worth changing everything now here but we can override our get area we can implement it here it's no longer purely virtual because we have a a way to get the area。

And this one works the same now the other piece we're missing now is what do we do with these set side lengths？

So I want to have a void set side length。Given an infrside index。Given a double four side length。

Here， and it says an override。So I want to change the behavior of this one here to make sure that I'm doing the right thing here。

 so for set side lengths。Excuse me， we want to， if it's zero or two do both if it's one or three。

 we want to do both so if my site index is equal to zero or site index is equal to three。

I'm sorry two， right zero or two， we're going to now I need to use my parent classes version。

 so let's where going to use that scope notation so I want the polygon colon colon set side length of zero to the side length。

Right and then do it again with two。Here， and then otherwise， whoops， do this。

Let's set one and three right because if you're not zero two， you've got to be a one in three。

For a rectangle right and this one is going to crash if give you a bad index anyway， right？

Maybe this one makes sense， so we're going to use my parent classes' version here。

 so if they try and do it on one that is a rectangle。

 I'll properly set them both so you can't put me into an invalid state。Now。

 it feels like a lot of work to have to add this in here。

But eventually this will be nice because we can have polygon our base class and if we use pointers。

 I can have a collection of those pointers。And they will all do the right thing。

Because of polymorphism so at runtime it'll run the correct version that's that's the whole goal here we have the right thing to happen at runtime so that I can have a collection of that highest type here and get the area of all of them。

But。Okay， so we've got this now。Setting side length here is actually going to call mine here。

 so doing this twice is actually double work now。So I don't need to do it twice。

I just need to do it one time because when I call my version， then I'm going to set them both anyway。

So if I go to the definition， it's going to call polygon to do both here for me。

This is going to run my version of it。So we can save one more line of code here。Excuse me。

 so our rectangle， you can set the width， you can set the height to give them some nice easy functions to use or they can go and set individual side lengths。

😊，By index， if they want。It doesn't seem super friendly in both ways we're to make sure that the lengths stay the same and the width stay the same we're protecting the integrity of our class。

 making sure we stay in a proper rectangle form。That should be the only change we need so if I run it now。

 should get back out of everything we had before。

![](img/ab4e85c9dc37672370be7f130bebb445_8.png)

Yeah， we get stuff back out like we expected， I think。



![](img/ab4e85c9dc37672370be7f130bebb445_10.png)

Carry a perimeter。No。They didn't really gain a whole lot， but now if we had another class， right。

 let's add one more here， let's add a triangle。Because triangles are polygons， right。

 so let's go using image space。Standard， we'll write our class for triangle。

Which extends the public polygon。Polygon oh we' got to include polygon。W polygon。

 why even is that polygon。t H？Cot polygon。Okay， so triangles we know they have size three right so we have a private section we have a public section。

 we don't even really need any private attributes here there's nothing really interesting we're doing here we're going to add our triangle constructor。

一。Really we don't need anything， and I guess if you want to give me your length one。

 length two length three， we could or we can just make this a default instructor and just call polygon and say。

 hey， I have three sides。Great， that's all it needs to do。Set side length works the same。

 you can set index 0 to a value， index one to a value， index 2 to a value。

 I don't need to change its behavior。what I do need is I need to implement that function。

 that pure virtual function so that I can get the area out。So we're going to write a double get area。

Now gi area for a triangle and learned this last time I did this example。

 you don't need to know the base and the height。Do ever know that？



![](img/ab4e85c9dc37672370be7f130bebb445_12.png)

I thought this was really cool， so area may triangle without basin height。

 but there's a formula for it。It is。Heon's formula。So A。

 B and C are the lengths of the sides and S is a half perimeter。The semi periimeter。

So you get the square root of the semiparmeter times the semi parametermeter minus length A times the semi parametermeter minus b times the semi parametermeter minus c。

 and it gives you the area。I thought that was super cool， I don't know how any of that works。

 but Drgg has kind of neat stuff here so we can do that right？I think this one gives us a better。

Look at it here yep， so the square root。Of S times these values here， does that look great？嗯。Yeah。

 square root of。Now that's I just want to make sure so those are all getting multiplied before the square root yep so it's square root of that whole thing that the notation here is ugly because some people don't like to use parentheses and that drives me crazy because I feel like exponents should happen first based on our order of operations。

But they didn't do that here and they're doing bad things because math teachers are lazy。

You can tell your math features that， that's okay， Tommy said it。Just use some notation here anyway。

 so to get the area right， we need the semi perimeter right so our double semi parametermeter is equal to a gi perimeter。



![](img/ab4e85c9dc37672370be7f130bebb445_14.png)

Divided by two。That's our semi perimeter。Easy， then we're going to return math。 square root。

 right so we got to include math。B now。And then math that square or is it now just I can do square root。

 there we go square root of any the semi periimeter。Times the semi perimeter minus gi side length。

Of0。And I need order of operations here because we're not going to be lazy math teachers。

You put that in， so there's side of zero。Hes。Side of one we to pump all these down。

 I guess here we'll just make it， I like when they're sort of all the same。Side of one。

 side of two and all of these need some closing parentheses to force that order of operations。

 all of that then gets square rooted。Any people can turn that value。

The square root of this times that times that times that should give us。

The area of a triangle here right let we know a  three，4。

 five triangle is a pretty standard right angle triangle， So the height is four， the base is  three。

 so one half base times height should be 6 so we can test it out right we can make a triangle here so let's go include triangle。

Triangle， let's go make a triangle。Triangle。Triangle equals a new triangle。

 sorry I need a triangle pointer here， equals a new triangle given nothing here and then triangle dot set side length。

0 was set to three， I'll make this a  three45。One will be four。And two will be five。

And then we should be able to get the area out， so area of our tri35 triangle is and we can do triangle that area。

And in that mind， it should be six， right， let's see the math checked out here。



![](img/ab4e85c9dc37672370be7f130bebb445_16.png)

Six it works that's very exciting right and our triangles are polygons right so if we have some sort of function this can be a polygon pointer now right？



![](img/ab4e85c9dc37672370be7f130bebb445_18.png)

Probably gone pointer。嗯。Oh， but now we don't have set height， okay， that's fine。

We can set side length of。One to one sure wow。If we're a polygon。

 I can call that polygon so if you go to rename something。

 if I change it to here I have to rename it other places。

 you guys know you can right click and go rename， call it polygon and'll rename it everywhere for you。

Visual Studio is fantastic I don't know what you guys do on Xcode I'm sorry I just don't own a Mac I don't plan to。

Unless the college appliess home for me， then I guess I'll play with it。唱一个歌。喂自。I'm sorry， yeah。嗯。

Yeah， no that's all I got sorry but now we can add oh we can have area right we can still do get area。

 it still works with polygon because we added that get area function fantastic kit perimeter get area。

😊，Let's give it a run， oh it's telling us here Get area doesn't have implementation。

Which is kind of cool right when you hover over it， it's like oh。It's not implemented。

 so hopefully one of your pointers are actually implement the thing。嗯。No， that shouldn't。

Have worked as we set the side length to one。That should have changed our triangle， right？Oh。

 we never did it for triangle， okay， nevertheless， we never did print triangle in the rectangle details。

 that's why。

![](img/ab4e85c9dc37672370be7f130bebb445_20.png)

I was afraid we broke it。 Okay， so that's working nice。 So if we pass out a triangle。



![](img/ab4e85c9dc37672370be7f130bebb445_22.png)

It'll screw it up here。 So if instead of doing our own sea out here， we can do。

It's a print rectangle details of the triangle you know it gets a little funny here how do we rename this one that's a right click rename。

Print polygon details。There we go。And give that a run now it's going to screw up our triangle。

 but that's okay， right it's able to change all。

![](img/ab4e85c9dc37672370be7f130bebb445_24.png)

![](img/ab4e85c9dc37672370be7f130bebb445_25.png)

Aa is negative， not a number。I think we screwed something up with this one here。



![](img/ab4e85c9dc37672370be7f130bebb445_27.png)

Being a negative number。Right with a one。So if we change that side， I feel like。

If it's not a good triangle， like you can't make a three one， five triangle and actually close it。

I think it's okay that this breaks。Because you can't do that so if any of your sides are negative。

 is that going to happen all the time？You could have one negative。

S and one of the parentheses it comes and I'm going when we do one minus yeah if you've got a small one right got oh no it's the semi I'm backwards here。

 it's the semi parametermeter minus that I do a backwards in triangle。



![](img/ab4e85c9dc37672370be7f130bebb445_29.png)

No。So if the side is longer than half the length， so with a triangle。

 like a niceosce triangle that has two really long sides on one short side， you'd have two negatives。

Because the two really long ones will both be negative and then we'll get back to positive numbers。

Probably makes sense that this only works if whose sides are negative or no sides are negative。

Go ask a math teacher， I guess they're kind of smart people。U嗯。

So I think it's okay that that breaks right because we did a weird thing。

 we didn't actually make it work as a valid triangle and we don't know really how to verify that so that's okay exciting these sides is not the end of the world。



![](img/ab4e85c9dc37672370be7f130bebb445_31.png)

Right， so that was our abstract class here here so we can have that pure virtual function so you can't instantiate it here。

So if it's not abstract， we'll call it concrete， you can implement it here。

So those are two new terms we're looking at here。Before we added that pure virtual function。

 we could make an instance of it here once you have a pure virtual function。

 you can't is no longer concrete。there's pure virtual。

 the other fun thing you can do with these is you can make a purely virtual class that has no implementations at all。



![](img/ab4e85c9dc37672370be7f130bebb445_33.png)

And seems a little bit silly， but what it lets you do is say， hey。

 here's all of the functions that this will have and anything that inherits from me will implement those。

 we'll go figure it out later。So it gives you the shape of what it looks like and then it's up to you to how to implement it later and we're going to start doing some crazy stuff like that eventually when we get into some of these later things looking at abstract data types。



![](img/ab4e85c9dc37672370be7f130bebb445_35.png)

系。We'll be able to do some of that weird crazy thing where we can say it'll have these functions but I don't know how to implement it yet because we can implement it in multiple ways and if depending on which way we implement it。

 it will run different speeds some implementations are faster some implementations are slower we don't really care how you implement it we just need to know it looks like a given shape here right when you've got a vector you know you can add to the end here and we could do some things that their iters but you don't really care how it's implemented so using this idea of it being an abstract class is' part of these abstract data types these ADTs you don't necessarily need to know the details here and if you think back to the fundamentals of object range programming we say one of them was abstraction。

I'm going to hide away all the details here when I encapsulate my class。

 the only thing you need to know are what my public functions are。

If I've got a public function that says get area， you can expect to get the area out。

You don't need to know how I calculate it right and most of the code we work with in libraries and other things like that our standard template library and other things。

 we don't need to know the implementation details we just know hey vector does what it says it's going to do string does what it says it's going to do right we've got all this stuff here we don't need the details。

So hiding things away like that is a relatively common practice here。

And we can make pure virtual classes that are only virtual functions。

Depending on what we want to do right we've got lots of options here the other thing we haven't gotten into yet now is there's another level of access here so where is that one in here is that even covered。

I guess I should search it right， can I search did？Should see what's been in here there we go。

 oh yeah， access memory。Right now when we've done private attributes and public functions。

That's our good practice here， occasionally you might want your subclass to have access to your attributes。

And not have to go through functions because maybe I don't want a public function to change your name maybe the name needs to change depending on what the subclass does so we've added a protected access level so you can say hey。

 this value is protected I can access it and my derived classes can access it This one's private only my class can access it and this is public everyone can access it here So like adding in this other level of protection or access we' saying hey。

 wouldn't it be nice like for them to just go set these values themselves right So instead of polygon saying。



![](img/ab4e85c9dc37672370be7f130bebb445_37.png)

Hey， I'm only going to have private access and number of sides。

 maybe I can make that protected and they can go change it themselves if that's something we wanted them to be able to do or maybe we want them to have access to side lengths。

 we can make it protected here。We've got some options and polygon not super exciting。

 but some of these things here right we can go and change particular values as we go。



![](img/ab4e85c9dc37672370be7f130bebb445_39.png)

Depending on what we're doing with these ones， so private is only in your class protected as your class and derived classes and public is everyone here。

嗯。Good。Yeah。 okay。And then the overriding we did that one and we're doing good knowing that I think we got all of these pieces here then right for inheritance derived overriding polymorphism virtual abstract。

 abstract is and he oh you will out， that was the other piece we wanted to talk about right？

Drawing a picture。Really is worth  a thousand words here。

 so a UML class diagram is just a rectangle with three parts the top part is the name of your class。

 the middle part is your attributes， and the bottom part is your functions。

We have a little bit of extra notation， so it starts to look a little weird you'll get used to it after you do it enough here。

 but that's okay so minus is indicating private plus is indicating public so you can have public attributes again。

 we just frown on it but you could or you could have。

Private functions instead of public function right we did a private helper function for some of these things right the insurer side index or check site index right we made that one a private function so。

Attributes functions and what this lets you do is just get a quick little snapshot of this is what the class looks like here's the name of the functions and with just that you probably have an idea of what the class is going to do right if you know its name you know its attributes you know its functions。

That's probably enough to get an idea of what it's going to do。

 we don't need to know all the details yet。So if something inherents from another class we point at it with an arrow and there's all sorts of rules around these drawings because they're not super super exciting。

 but they're good to know so a circle is a shape right it has an is a relationship。

 not a has a so circle is a shape， it can compute area。😊，You can compute the area of a circle。

 So I'm guessing this is probably pure virtual here because for any given shape。

 you have no idea how to get the area。 But if you're a circle， right。Are circles polygons。

 are they like one sided polygons？No， I want to Google， let say circle poly dot。Not a polygon， bmer。

 okay。I guess the internet has spoken。So sure， So this is a shape， not a polygon。

 but you can compute the area of a shape Why not these sorts of things here。

 So looking at classes and inheritance here， you can go nuts with inheritance。

 You don't have to all the time though right We want to do what makes sense here。

 So maybe we've got a bunch of grocery items here。RightProuce is a grocery item。

 dry goods are grocery items。That's fine carrot is a specific type of produce。

 which is a type of grocery item， cereal is a type of dry good， which is a type of grocery item。没。

The use of italics here，oo with italics， so if it's italicized。Is an abstract class。

 and it's functioned， so it's really hard to notice here。Sure。

 but we've added some additional information by using itals here so they're abstract right I said I thought Comp area was I was a good guesser and not a good reader here it's been a while since I read this。

Okay。So this would let you have like essentially a shopping cart that has a list of grocery items。

We don't need to know what specific types they are here as long as we have a grocery item pointer。

 we can use the function for whatever grocery item does like get the price or whatever it happens to be right that's kind of what were doing for our lab right？

But we didn't call it grocery items。We had our perishable item。

 we had our taxable item and our regular item。They're all type of item we can always get the price off of all of them our grocery items are going to be our produce was going to be free if it's past the expiration date because technically you're not allowed to sell it or something I don't know how it all works here and in a world that makes sense grocery stores would give that food away for free instead of throwing it out but for some reason they have to throw it out and waste a lot of food which drives me crazy but sure that's a different issue。

Yes。All， so does that make more sense what we were doing in our lab exercise then。

 because everyone is always working on the most current lab exercise all the time right and not getting behind working on last week's lab。

We've got our class item， private attributes。Virtual function taxable item has an additional thing what makes it special and we add the tax rate to it for total price and the perishable item has a date there's a standard library for date you don't need to do a whole lot of work for this you can set up a date and see if one date is greater than another date really easily we don't need to reinvent the wheel here if you're bored go for it reinvent the wheel but dates and times are one of the hardest things to do in computer science because you'd think it's easy and like every day has 24 hours except it doesn't because daylight savings time sucks so some days have 23 hours and some days have 25 hours。

That's awful and that's just not a lot of fun effort to account for and some months have 28 days。

 sometimes they have 29 days。Again， really obnoxious right have to track all that stuff。

 so use the library makes this a lot easier for you。 So our vector of item pointers。Just hey。

 have a bunch of those pointers so that I can always get total price and it will give me the correct total price if it's a virtual function that's been over written it。

So I can have regular items， this doesn't need to be abstract， right I can have a regular item。

 I doesn't that is not taxable， I can have taxable items and then I can have perishable items right all distinct from each other here。

That part makes sense so far。So for the project then。

 right when we're doing our inheritance and our pointers。Here。

Oh we're going to talk about test classes， that's right。

 that the last piece we had to talk about was testing because we didn't get into that yet I'm sorry I wanted't get into that。

So writing the classes and then testing them here is the important piece。

 so we've got unit is the base class so everything is a unit here and then we've got infantry is a unit artillery is a unit。

 Calvary is a unit， captain is an infantry which is a unit。So we got， you know。

 you can have levels and levels and levels and levels of inheritance if you want you can go nuts here。



![](img/ab4e85c9dc37672370be7f130bebb445_41.png)

So for testing here， this is the important piece， so we talked about it's。



![](img/ab4e85c9dc37672370be7f130bebb445_43.png)

Fine， but error prone for me to run this to be like， oh。

 does this number make sense and mean have me look at the output right？As I'm going to make mistakes。

 I do it all the time， guaranteed to happen and。Every time I run it。

 the more likely I am to miss it like， oh， I didn't notice the output was bad。

 how long did I spend with the last example where I was like removing something from the list and I thought it didn't remove from the list because I already printed it like people are error prone。



![](img/ab4e85c9dc37672370be7f130bebb445_45.png)

That's okay， that's normal， who's really good at doing our task over and over and over and over again。

 computers。Right they're not going to get tired they're not going to miss it because they're good at it。

 So what we can do is let's go make a test for triangle so instead of outputting it to the screen let's go write some tests here so i'm going to go to triangle and say。

Oh my goodness， what was it here， go to where doesn't it go here？I lost it。No。None of these really。

 I thought I had a go to option， no， I don't。No。All right， we can do the hard way， that's all right。

Now we get do some fun stuff， so up until this point。

 you've probably only ever done one solution with one project。And one file that has a main here。

 right， this got the main function， this one runs。Solutions can have more than one project right so what I can do I can come to my solution I right click on and say I want to add a new project。

And I'm going to add a test project here， I'm going go find it where to go here。

 test native unit test project。This only works with。The Microsoft CPP unit Test framework。

 it's not going to work in MacL， I'll show you how we can do it in MacLand and we'll just be sad。

But it's okay， this is the nice way。 and then I'll show you the cheey way in a minute here。

 So I'm going to say， hey， I'm going to make a new unit test project here。 we can call it unit test2。

 The name doesn't particularly matter here。 It's going to put it in the folder。

 Now it's not really where I want it here。 It's going to be a little messy。

 So I do want it in the other folder here。 Where's my。😊，This is week five inheritance。

 I want it in this folder here， so it all belongs together。

That's the one downside when you check the box that says I want the solution and the project in the same folder。

Now your project is in the same folder and adding other projects to it's a little bit messy。

 but it's okay， we'll make it because I want it in this because it belongs to the same project。

And now we get a bunch of starter code we get something here， we're using some namespace。

 we get a test class， whatever that means here， it doesn't really look like class。

 but it's got this public thing， it's okay， we'll get to it So what this lets me do now is run some code here So if I go to my test menu and go to test Explorer I get a new pane over here。

Says， hey， I can run tests for you， so when you run tests。嗯。啊。Go's try that one so we got to run it。

I thinking about it。Okay I found a test， and the test asked， which is kind of weird。 but that's okay。

 This is the unit test。嗯。Project unit test namespace unit test class test method one。

 it's a little bit redundant here， but eventually we'll break it up and because it's a little bit nicer so the name that shows up here shows up in your test Expr so we're going to test triangle area right just given a nice name for what the test is doing here right so naming。

We have other function。To what it's testing this makes the test Explorr much cleaner here。

 you don't have to， you can have test one， test two， test three test four。But again。

 putting a nice name to something is super useful， so now I need to go include my triangle。

Now because it's not in the same folder， what I have to do about dot triangle there we go so dot dot means go up a directory I think back to when we did a Uni that was so much fun so go up a directory to the triangle folder。

So if I open the solution at exploreer。嗯好。We've got here's the week five inheritance project here's all my H files inside of that is this unit test folder so this is where the unit test code is so it has to go up a folder to get back to this one to go find those H files that's all we can include that so that I can make a triangle here so what we're going to do there's a convention not a rule you don't have to do with this way but a lot of people like this we're going to arrange。

We're going to act and we're going to assert。So a range means we're going to set up all the variables we need for testing。

And then act is test the code or call the code for testing。Testing and then assert is。

 did we get what we expected？Right， so to arrange this， right， I need。

The expected area right if I give it a  three，4，5 five triangle I should get back a six。

 so I'll have a double for expected area is six right and then I need a triangle because I'm going to make a triangle triangle triangle。

And then triangle。set side length of zero to three， right we can go set up this triangle here。

 set all its attributes。One and four and two and five。😔。

here's my 345 triangle and then we're going to call some code let's go test this function here so this is all just the setup here so I'll be double for the actual area is my triangle。

t area。Go get the area back out。And then did begin we expected。

 so now we have a assert equals is it assert colon colon oh goodness。

 I hate the syntax assert colon colon there we go assert colon colon so this assert namespace right essentially your class the R equal function and let's check the expected area and the actual area。

Okay so it's going to check to see are they equal right so let's give that an eig back to our test explorer and let's run our test again。

And it should give us something here， let's see if it works。He a passed。

That's nice so just to show you what happens if it doesn't work if I give it a different number here。

 5。0 so it's a double there we go when it wasn't a double it complained here because it's like I can't compare a double to a float or an int。

So now we run it， it's going to fail and it's going to tell us exactly what went wrong very nice and cleanly。

 it's like assert fail， expected five， actual six at your line 27 here。Which is really nice。

 we can pinpoint exactly where it went wrong。 And then with this code， we can even debug it here。

 I can debug my tests here。 So if we go my test Expr， I can go to this one and debug the test。

 and then itll pause here， and I can watch and see what's happening behind the scenes And now I can step in let's go see what's happening in your code for area at  semi perimeter is whatever It's 6。

6 times。😊，Whatever， whatever， whatever worked out is returning a six here。

 life is good and then will's are equals but you know we can stop because we changed it here。

 this should be the expected area。So I can check， does it give me what I expect？

Now it doesn't seem super exciting here， but what we can do is run any and all tests that exist anytime we're changing code。

So if we're writing a large project that does a bunch of things here and we're changing pieces here。

 I can run the tests to make sure that the behavior that I expected didn't change。

This could be really important as code spends the majority of his life being used if you think of this entire process we call it the software development lifecycl。

 someone comes up with the idea and then you start writing it。

And then you test to make sure it works and then you give it to people to use right so you've got all like planning and development here that happen。

 but then it's in use and most of the time that software exists。

 it's in use it doesn't make sense to spend months of effort writing a piece of software to only use it for a week and then throw it away。

That's why our unemployment systems are still using coalbal systems。

Because the states spend lots of money on those systems years and years and years and and years ago。

 and they still work， so they're not going to throw it away those sorts of things， so go on Colbal。

 you can make decentel money if you want to be bored and Coball's not super boring。

 but it's a little bit boring。So。Software that exists usually has to be maintained right it's rare that it just works constantly all the time because things change right or maybe want to add some features to it other companies like oh hey it'd be nice if they did this instead or hey you know the tax laws change and now we have to change a bunch of numbers here we're changing our tax rate whatever it happens to be we're going to change it so when I go change my software if I don't have tests。

It's kind of scary to go change things because we don't know if we broke something with our changes。

 I think I changed what I was supposed to， but what if something else in my software needed that to work a certain way I changed this behavior So having tests let me make sure that it's doing what it's expected So we're encoding it in here and then the computer is not going to miss does6 equals 6 where I could look at the output and miss it and bere like oh。

Maybe it doesn't actually give me a six because I screwed something up here where I miss my parentheses in my order of operations right so we get testing the other cool thing is once you have code that runs tests we can get to this idea of continuous integration testing so as code gets integrated into our environment with some sort of source control tool like Git we can run tests on automatically so if you take a look at Microsoft's VS code repository it's an open source tool。

😊。

![](img/ab4e85c9dc37672370be7f130bebb445_47.png)

You can see every one of these 129438 commits tests are run So if you click on them it so GitHub does this because it's another cool thing it's one of the cool selling features of GitHub is it lets you hook into this so when the code changes it goes runs tests it's like oh hey some tests started family there's 15 out of 18 past here let's go find one that was successful hey718 out of 18 past here look at that so all of these tests then you can figure this in GitHub and do all sorts of fun things here past。

With that， we feel pretty good about that。 But this change， Oh， three of them failed here。

 Something is weird with this here so we can make someone else's computer run those tests and you test can be complex。

 So what we're focused on is really like what we'll call a unit test。

 a very small unit of code that we're testing really doing one function at a time。 I want to test。

 you can get bigger and bigger and bigger tests here， test the integration between your system。

 test the entire end to end suite all sorts of fun things here。

 you can autoinate and run tests for which is fun。 But it gives you a good feel for hey。

 it didn't really break anything。 So if our software can do that。

 the next cool thing we can do is we can do continuous deployment。 So if all of the tests pass。

 we feel good that we should be able to ship this out to our users and go and update our software。

 So something like Spotify can go and update itself。😊。



![](img/ab4e85c9dc37672370be7f130bebb445_49.png)

![](img/ab4e85c9dc37672370be7f130bebb445_50.png)

Right it likes to update itself all the time， Discord updates itself all the time。

 lots of tools say like， hey， I' got a new update。Rightい。Generally。

 the faster developers can get their changes in the hands of end users。

 the more productive they can be if you have to wait three months for it to get packaged up and deployed in a whole process at your customer site by the time you wrote it and the time they go use it and give you some feedback。

 you forgot what you did。Because it was three months ago right you've been busy working on other things so shortening that cycle time between I made a change and how people are actually using it makes us more productive so having tests that we can run and continuously integrate our tests here makes us feel more confident that we can deploy those changes to our customers not all software works that well and it has issues here was a wasn't cloud there was a security。



![](img/ab4e85c9dc37672370be7f130bebb445_52.png)

Software company。

![](img/ab4e85c9dc37672370be7f130bebb445_54.png)

Cricks and those computers almost says they we were just in the news， right？

Now yeah crowdstrike here， this one here， so crowdrowstrike did this sort of thing and they automatically updated their software on all their customers' computers and broke 8。

5 million Windows devices across the globe。Because they did a bad thing。

It's not perfect right they still could happen and this they didn't follow good engineering practices and ideally only deploy your change to a small group of users first and make sure they don't screen before you roll out globally。

No one knows why they didn't do that because they're just stupid that sort of thing and you know。

 those sorts of tooling features are a little bit hard， but this was 2024 so last year。Nope。

So if you had their software installed， it would auto update itself and it just。

Lots of computers had to you could go fix it quickly， but you had to physically touch every computer。

Which is really hard for like kiosk machines and like airports that run like computers that show a bunch of things that it was a big mess here that was an unhappy weekend for a lot of my friends in I。

嗯。But。

![](img/ab4e85c9dc37672370be7f130bebb445_56.png)

So ideally you get continuous integration， continuous deployment that that's a good thing as long as you don't screw it up and do bad stuff so I've got friends who work at Khan Academy and their Khan Academymy。

com site gets updated dozens of times a day。Because you can they can make a change。

 push it out and it gets into the hands of users to use right away。

 so it makes them more productive and faster able to get better feedback。

 those sorts of things rather than hey， every week we're going to update our website。

It's gonna to be slower And hey you worked on something on Monday。

 you forgot what happened by the time you get around next week like what do they work on what feedback that I get So it lets you do cool stuff which is really fun So having tests is fantastic this is a very nice way of going about it here so we're gonna to have tests for our code because we don't actually have a running program for Project one right there's no you have to be able to enter this value you're not asking the user for anything like this All we've done is write the classes So we want to do is make sure the classes do what they're supposed to do So you could write a main function So that's error prone but in Macland you're going to have to So what we would do in Macland then is。



![](img/ab4e85c9dc37672370be7f130bebb445_58.png)

![](img/ab4e85c9dc37672370be7f130bebb445_59.png)

![](img/ab4e85c9dc37672370be7f130bebb445_60.png)

So instead of outputting everything， we could do the same idea here， let's go back here to。This is。

Arangee。Acts。And assert right， so you would set up your triangle here and then we'd have a double four expected area。

Equals six and then act right we don't actually need the see part that's okay。

 we'll say a double4 actual area is equal to my triangle dot get area。Here， and Ill assert。

 So in the assert here now， we just have to say like if。Expected。Area does not equal the actual area。

I will see out。Test failed。There we are。Doesn't match。Or something like this， right？

And this is really ugly here， but if we don't have the unit test framework because're on Xcode call area doesn't oh yeah。

 we broke it right we changed the area so then we see， hey， my test failed。



![](img/ab4e85c9dc37672370be7f130bebb445_62.png)

![](img/ab4e85c9dc37672370be7f130bebb445_63.png)

It doesn't do that but we don't get a nice test explorer。

 we don't get this nice tooling here and then we add more tests we can run them all at once make it really nice and easy any test that's in there we could go run all at once with one click here which is really cool be able to do that that's what we're going to do with testing so let me put the rubric up here for this we had。



![](img/ab4e85c9dc37672370be7f130bebb445_65.png)

Here'sP one。Through the unit class and tests。It'sThree points。Infantry class。Tests， three points。

Calvaary class and tests， three points。You get the idea here， this is really boring here， artillery。

illary path and tests， three points， and then the cap mass。是。Fath and tests here。Three points。

We'll use that for graing。So essentially three points per class and the test。

 so the tests are're going to be half the points here。

 having the class itself is the other half so like one and a half for the class。

 one and a half of the tests， I just don't have to type out a bunch of things， is that okay？

So we're going to write it and then we'll make sure does the code do what it's supposed to do。

 so we'll have to set some things up， call the functions， hey， does attack actually do something？

Is it going to do the right amount of damage here， is it going to work if they' was a range or not？

If they're not within range， attack shouldn't do anything， if they're on the same team。

 attack shouldn't do anything。So one of the things we get to eventually and people love their metrics and measuring things and all sorts of stuff。

 you can buy software， I think the better version of visuals Studio hasn't integrated it's been a little while since I looked here。

 but there's this idea of something called code coverage。

 how much of your code runs when your unit tests run。



![](img/ab4e85c9dc37672370be7f130bebb445_67.png)

For triangle， all of it's running because it only has get area。

 that's the only thing that's happening here right if we were to go and test rectangle。

If the only test I try is a set side length function call。

 but I don't try my set length and set width here， I'm not going to have。Good。

 I'm not going to have 100% code coverage。Because I didn't run these when my test ran and then if I don't give it a width that's negative。

 this line of code never runs。So testing feels like a bit of a drag here。

 but really any code that's worth writing is worth testing because why would you check if it works and throws an error why would you write this if you're not going to bother seeing if it actually works so we would have two tests for setway one to make sure it throws an error and one to make sure it actually does what it's supposed to do right so we can have a lot of tests out here so we we can go include。

Our dot dot rectangle here。We're going to have a bunch of tests and that's okay。

 right we just copy paste this test method and thing here。And we'll go， this is test rectangle。

Set with negative rows you can get， you know it' crazy yout with these errors here。

 so we don't particularly care what's happening here， but we're going to make a rectangle。Rectangle。

And then opening we need to give it the length of width so pen and4 something。

 I don't the numbers don't particularly matter here， the code that we're testing。

Right is should cause an exception， so essentially we're going to say we want to try block we're going to try。

Rectangle set width here to negative five。And then we're going to catch。I don't know。

 invalid argument， EX。Sure， so we're going to catch that exception and then we kind of put our assert inside of this block or you could have a string for errors。

 starts as nothing here。And then if we get an error， we can set error。Equal to my EX。 what。

And then if we assert our equal， it's our expected error。This is our actual error。There you go。

And a string for an expected error。I didn' error。With a negative or something。

 I forget what our message was but that's fine we'll check in and see Mike exp。Goodness。

 expected error and the actual error。we'll check did those work because if we didn't catch if we didn't throw an exception here。

 actual error still zero blank， right， just go run our tests。系。We get， oh。

 it didn't match expected with can be negative and with oh， just can't be negative sops。

Can't be negative right Okay， so that was we just set up the test wrong here。

So let's paste that in here and now let's given a run again。

 os not run sorry give the tests a run so you can come up and like hey I want to run this test because is fun or you can go to testing there's like three ways to do anything right。

Let's go run our and now past， right we get a nice little green check mark here so we see hey。

 this test worked now so the negative throws an exception。

Wwhichch is good right and then maybe another test we you do right is the other version right so now when we're talking about code coverage right I know that this line of code is running when I'm testing。

Right， so I'm getting closer to 100% code coverage。 That's a nice pie in the sky goal。

 I would love if everyone had 100% code coverage all the time。

At some point the people who pay us decide， you know what enough is， you know， 75% is enough。

 50% is enough right and at some point that makes sense， right。

 the amount of game we're going to get for getting from no code coverage and having no tests at all to like half of our code tested is huge。

We're going to feel so much better about our code doing what it's supposed to do than to go from like 50% to 90% is a lot of effort and we're not going to gain quite as much we'll feel better。

 but maybe you know we're testing all these little small little edge cases here which get to be a little bit time consuming。

Sure， and then to go from like 90% to 100% code coverage we have to find every little tiny piece of every if and else block and test it you can imagine that gets a little tedious you know it's good and we should be testing it。

 but you know if they're paying us $60 an hour maybe they don't want us to test every single one of them。

Again， I argue if you want me to write the code， I want to make sure it does what it's supposed to do right and this is my preferred method having to do stuff in the console and look at the output sucks。

Right I really like my green check marks they make me very happy right you start with redxs you get green check marks and you you feel like you're checking stuff off the list。

 which is a lot of fun right so anyway， so we're going to repeat that test again here then and this will be our。

😊，Set width sets both。Science sure， something like that right so we don't have an expected error here so we have 10 and four and then we'll have a。

Double for expected width is， I don't know how about five。

So we call set width given the expected width here。

 we don't need a try block here because it shouldn't crash if it does bad stuff happen anyway here。

And then we'll have a。Double now with where it was。

Oh my goodness I don't remember widths were one and three right for widths where to go。

With that's length width， yeah， so oh no width for0 into。 So we're going get0 into。 So a actual。

Slide zero is rectangle do。Getit side length of zero and a double for actual side two is a rectangle on gi side length。

Rectangle its side length of two。And then we can have two asserts here， right。

 so we're going to assert the expected width and the actual side zero and again。

For the actual side too， we can compare both。Let's give that test to run。不是。

So now we're feeling pretty good about set width， the exception part happens and we set both lengths and widths。

 both whatever sides that we're here， right？It's a bit of copy basede。

So that's okay right it's fine we want to make sure our code does what it's supposed to do so that's how we're going to test it here with that test class or if you're on MacL。

 your main function will just be this arrange act and assert stuff here with all your tests。Right。

 you could also output test past I feel like that clutters up the output if you have to look for fails。

 but again， it's not too big with do one way or the other。



![](img/ab4e85c9dc37672370be7f130bebb445_69.png)

Does that part make sense for what we're looking for for tests？Awesome， so。

That's all we got next week， we're moving on to new stuff and。We're just cruising， right。

 this is week five already。My goodness。So we've got。😔，Right weekek six， one， two， three， four， five。

 six， seven more weeks of new content， so we're close to halfway。

Next week will be the halfway point for new content。Because not doing anything new in midterm week。

 we're not doing anything new for a group project worktime week。

So we're almost halfway done with a glass， believe it or not。Right。

 hopefully you go to the SI sessions and they're helpful， if not， let me know right。

Center for engineeringing Su whatever their new letters are if you get what they're called always wants feedback about SiI sessions so we pushed hard to get it because lots of people fail 200 and if you don't get through 200 you like can't do anything else in your major which really sucks so。

If you're having any questions at all definitely recommend you go it's worth your time going i'm always happy to answer questions too but i've got 120 of you this semester and only like six office hours every week not a one hour study session twice a week for this class so definitely a good resource but i'm happy to help as well let me know what I can do for you。



![](img/ab4e85c9dc37672370be7f130bebb445_71.png)