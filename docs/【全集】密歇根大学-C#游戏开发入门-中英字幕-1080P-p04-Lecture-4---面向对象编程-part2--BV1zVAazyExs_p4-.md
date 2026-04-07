# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p04-Lecture-4---面向对象编程-part2--BV1zVAazyExs_p4-

![](img/7a43f0ea5d1f0e428d902fcc24a56886_0.png)

All right， welcomecome back。 So I was just checking the book here。

 We've got lots of chapters we want to go through here in part two。

 so we got a little while to do it So if you have object oriented concepts we' talked a little bit about enums and tuples are fun。

 I don't want to spend too much time on them you can check those out but classes is really the crux of it here and us's using classes we're gonna to get into that So classes information hiding and properties is the super fun stuff we're gonna to look at and then I also want to show you testing because I think any code worth writing is worth testing if you don't care if it works or not don't bother writing it。

But if you care it works or not， you should test it， they're pretty fair。Hopefully。

 when you do programming homework， you run it and make sure it works and does what it's supposed to do before you turn it in。

 you know what just。So to code out and be like， it's probably good。 right， I hope not。

 So although sometimes I wonder when I look at stuff I have to grade。

 whether not people actually ever ram it or not。 So anyway， that's a different story。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_2.png)

So looking at our class， right， we've got our private attributes， we've got public functions。

 now we get more shortcuts。Because again， we're lazy。

 we want to do things with less typing and having these sort of attributes with gis and sets is super common。

 right。There's a nicer way for us to do this here， works out a little bit better for us。

 we can start taking advantage of something called properties。

 so I'm going to just add another class in here。Let's go add a new。Right them here。

I's had a new class， I'm going to steal his example here， and that's I'm sure it's okay， right。

 me go rename this one。Let's do a circle。Frerickle circle。Every we name it to circle so circles。

Have a radius。Pretty， pretty easy one for us to define。 So if I want to have an attribute。

But I don't want to write my own gis and sets here。 I can say， public int radius。YesYes。

And actually I think that's a capR， I think it might be capitalilla R here。No， whered to go。

 radius and I wanted to get some sets。And yes。There it goes， get some sense。

So if you give it a set of curly braces and say get and set。Now I can go use this as a property。

I can get the value out and I can set the value。Directly， again。

 we haven't we haven't done the sanitity checking bit here。

 but we can go and figure out what I do with a circle here。 I don't know。

 let's just make another circle somewhere in here。Circle， circle equals a new circle。

And I guess they circle dots and they get radius。So Raius says gett。Semicolon， set， semicolon。

I don't know if you noticed when we looked at that numbers array， so of numbers。Equals near int。

No size2 sure whatever。 And I said numbers dot length。 When you look at length， it just says get。

Here this is our clue。 You can't set this value。 It's a read only value。 You can get it。

 which you can't set it。 When you look at radius， we can get it and we can set it。

So we see these things coming up here。 This is how they're designed。

 and how we see that syntax show up for us here。So I can say hey radius is 10。

 or I can do let's go set our label somewhere， let's just add another label to our program somewhere。

微波。Label， label。one of the label， I mean the label， there it goes。So here's circle radius。

And this is our circle。没波。Okay， so I can take my circle label， circle label。

And say you know radius is。Dollar on of this side。Circle that radius。

And this will get the value back out。so I can get and set from this property。

So we'll get a quick run。Probably it'll work here and see。Yeah。

 radius is 10 okay now it's telling me hey， I don't need to initialize it this way。

 if we use properties， we can simplify how we create circles。Which is really fun。 So yeah。

 let's what the suggestion here。If you have properties。

 you can use a set of curly braces instead of parentheses， and you can give values to the properties。

This is super fun。We're skipping the constructor and just using the properties here。没。

Was it upset right here？New expression be， I can simplify even more。Let's go。Actually， let's use new。

Look at that we can skip the word circle because we already told it just a circle。

We saved six more characters， don't you feel good？Yeah， like every every letter counts， right。

 you have to pay by keystroke。I don't know。But。Takes things out and saves little time for us。

 So if other things about circle， maybe circle had a public。Public string or color。Get some sets。

Capital， sorry， capital C。A color。 So maybe circle as a color。 So now we can come to our form here。

 we say， okay， radius is 10。 comma color is blue。Why not。No semicolon there， sorry。

The syntax gets a little weird because you don't use semicolon and Yu comma separate values and that always confuses me。

 but that's okay。So here's our syntax。 and we make a new circle color here， and then radius。Circle。

Rdius is this and color is。Circle that color。Okay。So now we get our circle out。

 we get a size 10 blue circle， very exciting。Other fun things we can do。

 right with those expression backed properties， I can have a public in probably a double here at this point。

 right。Radius might't even want to be a double too because who knows what sort of numbers you're going to set that to？

Why is the sound like color？Must contain a non null value。

 so it's upset that color could be not because strings are technically references， not primitives。

So they could be null， so the other thing you can do is give it a default value you here like string。

 empty。Now that goes away， so it's a default value if you don't go set it。

No thing I don't know if you saw it was warning you about the constructor。干嘛。Oh goodness。Since。

When exiting constructor， but there's no constructor。

So the default constructor that gets generated for you， just I can C++。

 you get default constructors if you don't give them yourself。

These properties are instantiated in the constructor with this qui like syntactical sugar。

 My favorite term for this is just syntax shortcuts for us doing this。But again。

 we can give it a nice little default here that way it doesn't complain here。

So radius then probably a double for radius that's fine， and then how about an area？

So area is going to equal an expression back to property。

 so it's radius times radius times math dot pi。I don't know why I wanted to vi by two。

 That's not right。 It's a weird suggestion。I don't know， hi R squared。

 should I do that in the other order， hi。Squared。Do you ever wonder why they don't make pie dishes in square shapes because pi are squared？

Oh， that was so bad。I couldn't even get it out， I'm sorry。Anyway， so we got area。

What I double for have a perimeter or a perimeter。Permit of a circle， so that's pi D， right。

 so not pi squared。Radius times2 for diameter high， cool。

 or we could even get fun right in public double this will be our。Oops， public。Double4。Diameter。Is。

Radius times 2。And then in here， I can use my diameter。You can use your own attributes。

 your own properties， everywhere else in the code， it looks just like an attribute。

But it's a property and it's computed on demand。Which is really fun。 Now。

 some of the crazy things that we get into is this gets calculated every single time。😊。

Depending on our application， this makes lots of sense， or it's a waste of computations。

 So if we're going to get the diameter and get the diameter and get the diameter and get the diameter over and over and over and over and over and over again。

 we probably actually want to save the value and store it instead of calculating it every single time。

So there's the trade off there， if we compute the value， it's more computationally expensive。

 the more often we use it。But it's faster because every time we change radius。

 we only have to change one value instead of changing two values。

So if radius is going to change tons and tons and tons and tons of times。

It might not be worth changing radius and diameter every time radius changes。

Just up to you right it's just a different trade off。 So depending on what you're going to do here。

 when you start getting into like the CaD software， this sort of stuff is crazy。

 Did I say about my brother， His friend， got an entire master's degree in drawing curves。Like okay。

 sure， I guess it's computationally expensive to do those and do them right and it turns out people who like design engines and cars and things really want their curves to be right。

When they， when they model stuff。 So I didn't know is that important。

 that apparently you blow up engines if you don't do it right， so。It says why it's not amazing to us。

 but I feel like it should be amazing that we drive around miniature explosive machines。

 or internal combustion engines。 We just drive these every day， like。contain a budget of explosives。

 I don't know， it amazes me。So all of my shortcuts here， right。

 so I can get at all of these attributes， get all these properties with writing less code。

 I don't have to have public void public this， public void that public this get get methods， right。

 I just get to use all of them as properties， which is really fun。 Okay， So some shortcuts。

 So that's sort of the idea here with。😊。

![](img/7a43f0ea5d1f0e428d902fcc24a56886_4.png)

Our properties that you can set these I stole his circle idea here， this is shameless here。

 there's a rectangle， other fun things you can do， you can set values as read only if the value never changes。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_6.png)

So this one's kind of fun。 So let's write a one more class， and then we'll test it here。

 So let's go out and write a new class。 We'll call this one a。I really， am I missing the name。

 I'm missing the name somewhere of this is vehicle。And redo that。 yep， So now I have a vehicle class。

 So things about vehicle， right， you have a make， you have a model， you have a color。

 you have so many miles per gallon， or really， it should be kilometers per liter because our measurement system of measurements awful。

 I posted that joke in discord。 I don't know how people follow the strange planet guy He's really funny。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_8.png)

I makes strange planet。See if I can find it here。Is it the comic？



![](img/7a43f0ea5d1f0e428d902fcc24a56886_10.png)

I don't know where it is， I'll find it later， it's in the discord， I can go pull it up later。

You will laugh， it's certainly funny， I promise。Arts so evil。Veicles have strings for make。No。

How often does the make of a vehicle change， right？Does that ever change？No。

 so we probably don't actually want to have a public set method for this。

 So what I can do is I can say， hey， I want a private set。Method for make。

So there's not a public way to set this。 Now， I can change it inside my class if I want to。

 because it's a private attribute， not a public attribute。 and the same with the model。

 right once you have not name， do model。Why is it upset here。

 not oh nonknowable sure now defaults here are kind of risky because if I say it's a private set。

 I can't change it anywhere else so I don't want to give it a blank value to start。Right。

So we'll come back to this in a second， so I got to make， I got a model now color。Can change， right。

 I'm pretty sure you can paint your car。Right。So it doesn't really make sense for color to have a private set because that should be able to change here。

 It's just expensive to go paint your car， right？So we've got those things make model color。

 and maybe we have a double four。 we have kilometers。Her leader。Or we do a per kilowat hour。

 you going to do an electric vehicle。We're going to do a gas internal question engine vehicle。

 Drive around an explosive device gas， okay， we'll stick to gas。 that's easy。

 So kilometers per liter gets some sets now。In the real world。

 this does change depending on driving conditions and how you drive and things for our purposes。

 it probably won't change very often。 we'll say this is your average MPG。

 according to the EPA and we'll assume that the manufacturers didn't cheat and put in detection devices that determine when the car is being tested and then change how the engine works when they're being tested versus real world power and then get sued for billions of dollars like Volkswagen did。

That was a great part on their engineers， really， really high class there， very ethical。

So but they pass the tests， so that's all that matters right all you got to do is get the letter grade and pass the test and you're done。

 get out of here。That was， pretty crappy。Okay， all right， anyway。It's like old news now， wasn' it。

 But I think they just got a big fine。 I think it just got settled， didn't it。

I they cheating the emissions testing。Anys？No， okay。We can go Google that later。

 so kilometers for leaderer and a double four we have how about liters or tank。Capacity in leaders。

Now， this one definitely doesn't change。 I don't know anyone who's ever changed their gas tank。

 prettyretty sure that's not a thing people do。 You pull out your gas tank。

 put in the new gas tank to change how much gas you can have in your car。 Now。

 I did have to replace mine when I had a bus。 I had a little smart bus， which was awesome。

 There's so much room in that thing。 but it got like 6 miles a gallon。 And thats sucked。😊。

We did have to replace the gas tank as it rusted out because it was a bus from Michigan and Michigan roads are bad and if you never wash these things they're like spray off the bottom of them。

 turns out the salt's really bad for it。Cities don't wash their buses， no one cares， so anyway。

 so our take capacity and then probably a double for how about liters in the tank。Now。

 I don't want you to go and just change this value， so I'd like this to be private because。

When you go to the gas station， you don't have to say， hey， put。Now， Negatic has 15 liters in it。

There's no like magic number。 You add gas to it。little bit by little bit by little bit。

 and you hopefully don't overflowly your tank。Because that's no fun。

 So we're not going to let you change this value directly。

 We're going to use public methods to make sure we have integrity in our class here。

so gets some sets for that perfectly fine。It's a little upset still， right。

 because we have these values now， doubles or primitive types get defaults。

 Thank you for closing that。Our strings don't， so they might be normal。

 And that's probably no good here。 So we can still write a constructor here in the right public vehicle。

 And we want to take a oops， where you go。look at that， it's suggesting all this coming from me。

 I love it。Now leaders and tank I don't want here， I don't want that as an argument。

 we're just going to say every new vehicle starts with an empty tank。

Because that probably makes sense， right？I don't think you can fabricate tanks with gas inside of them。

I probably wouldn't want to assemble a vehicle with gas in the tank as I'm assembling it。

 it feels like a bad idea an ocean would probably be upset with this， right？Okay。

 so we're going to say all new vehicles start with no gas Sure， so you tell me the make。

 you tell me the model， you tell me the color， you tell me your polymer liter。

 your tank capacity liters， you leaders in the tank okay。Now。

 I don't need to write any get methods because these are all properties。

 I don't need to write any set methods yet here because you can set the color。

 make a model we're not going to change。 Now， tank capacity is not going to change。

 kilometersmer per liter is okay if it changes， we probably want some sanity checking around this。

 though because if someone goes to change this and they give me a really weird number or like a negative number。

 that's no good， right。

![](img/7a43f0ea5d1f0e428d902fcc24a56886_12.png)

So we've got some syntax for that， and I have to go copy paste here because I can never remember what that looks like。

Where did it go？Gets and sets。I implemented。OhGoodness， where is it in here？don't want it that way。

Yeah， here we go， so you can give it。Different syntax here。So our gi is perfectly fine。

 but our set we want to change here， so our set method then gets its own set of cur races on how we want to do sets。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_14.png)

Get。goodness。

![](img/7a43f0ea5d1f0e428d902fcc24a56886_16.png)

It's its own set of curly braces too then， right？

![](img/7a43f0ea5d1f0e428d902fcc24a56886_18.png)

I need that。Tm per tu。This might work falling off this example really badly here。

 but we go to set now。We're going to say， hey， if the value is。Rer than， oh yeah。

 here we go less than zero， set it to zero。curly braces， curly braces are good for you here。

 and then we'll say a kilo lit equals the value。So a quick little sanity check to say， hey。

 if it's less than zero， don't go negative。Your vehicle can get no kilometers per liter， sure。

I don't know the drive shaft isn't attached or something。Vehicle part names。It's a thing， right。

I know there was a problem when they had to tow the bus because they had to disconnect the thing and the poor guy had to take the whole thing off。

That was one getting a toad。He need the special tow truck tow bus。 You probably knew that。

I didn't realize that when I called the tow company， like hey， I needed you to tow my vehicle。

 the first tow truck that showed up was like， I can't tow that。そう。Yeah that was fun anyway。

 so we're going to return the value you for and our set was just do a quick little sal check here。

 make sure that we are something more than zero， at least zero， zero or more， right？

So I can make some vehicles。So that one's good now our leaders in tank set capacity tank set。

 those are okay。Probably want to check those here as well。

 like if you've set my 10 capacity to negative and I never ever change again。

 weird stuff is going to happen。Right， so might be worth doing some to checking here。

 So if my tank capacity lit is。Less than 0。1 capacity lit equals zero， Sure， and then set it。 Sure。

 we can do other things later， but that one's probably okay。

 liters will start at zero kilometers per liter。 We can go change later if they can be a bad value。

 right。You could probably do these。 Theyll look okay。All right。

 so now we got vehicle now ways that you interact with vehicle。

 these gi methods and set methods are really boring， I'm sorry。

 you just shout at me here in my own little world。I'm a confused on like where the value would take。

So this value variable is magic， it's because this is a property。

 when you go and do something with it， you get a value by default。

 so we don't say you have to pass a value， it's implied that when you go use this parameter。

 you're giving it a value for set。So it's just magic。Yeah， yeah， it's just。

 it's just there like the this pointer is just kind of there。

You have value in a set because set has to set something。那走。ItJust fun magic pieces。谢。

DoesDo not assign property within its setter， so we'll call an infinite recursion O。

Did a bad thing here。What do we want？I。I don't think that's what we want here。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_20.png)

That's unfortunate， All right， so we can give it a private attribute。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_22.png)

And back the property with the private attribute， that's probably how we're supposed to do it here。

So we might have a private double Now， the convention for private values is an underscore。

When we're looking at our list of values， all the underscores all the private things get dropped to one section。

 right， absolutely we can have kilometers。Her leader。Here。

Then we can return that value and set that value。This is probably the proper way。

Backed with a private attribute。So private。Property。A little bit extra typing here。

 but now we get the sanity checking here without having to do public gets and public sets and everything looks like a property when I'm going to use my vehicle so if we wanted to make a vehicle。

一狗。car equals a new vehicle。What kind of vehicles should we make？主。Jeep。

What kind of model is it the commander？I think those are the little truck ones， right？Mo不。56。Okay。

 what kind of Jeeep， is the commander， okay， is that a thing？滚。The wangler？All right， arangler color。

 what color is it？I heard red， sorry， all right， how many kilometers per liter does a Jeep anglerangler get。

 The number doesn't actually matter， when me say 10。And the tank capacity of leaders。

 those are probably pretty big， right， probably。25。13 times 0。6。16 plus。AllThat's a bunch。

 we'll call it 25。So now we get a new vehicle。It's like， okay， I can use just the new keyword。

 and I can get rid of that part， sure。Now we got a car。We don't need that。

 that suggestion is not helpful here to rename this to underscore。Not a great suggestion。

And then car dot， this whole thing all to get this。 So now I have kilometers per liter。

 I have tank mass liters。 I have color。 I have liters in tank。I have my attributes here。

 We these the five we set up？T capacity is a private set。Model is a private set。

 make is a private set， these and tanks a private set， kilometers for liter， icon set。

This is the only one I can go change directly here。Right， so if we want to go set that。

 say to negative 5。When we're done， it should stop at zero， right？So we add another label。

 but' just I'll do a circle label。textex。Let were going just run into the debug mode too right。

 I think we can do that。 Let's just run into debug mode。🎼That's fun， too。

 Let don if I set more labels。 Al right， so I'm going to step into。嗯。

I' might step over a property or operator。Yes， I want to be notified。 I wanted to step into。

 it didn't let me step into。 that's unfortunate。I think has been a big one。Maybe。Let's see。

 So that was our set here。Let's try it again。I wanted the to。 Okay， there we go。 Yep。

 so we see values 10。 Oh， this is for the constructor。 right， when my value is 10。

Because when the constructor was setting it， he was calling it here。 right。

 we can see on the call stack。 This was the vehicle constructor from this line right from form here。

 right， you see your call。 let's set the 10。Great， everything good for that constructor。

 Now we're going to set the kilometers here。 valueue is less than 0。 So we're set it to 0。

 set our kilometers per liter to 0， and length is good。 So now if I look at my car class。

In debug mode， right， I see all these values here。 They look like values I can see because they're properties。

 which is nice， right， And I do see the private backed attribute here。 Yeah。

 so on the error checking， is it like an implied else statement。

Because it you have a negative number。WeCo here。是。Nope。

 so we're changing the value of the argument here to 0。

 So I've erased your negative here and Ive replaced it with a 0。

 and it only changes if it's less than 0。 So positive number， nothing happens。

 We just set it to your positive number，Allright， good so far。

 So now my vehicle now let's actually do something。

 So things we do with vehicle other public methods， these are when we're designing classes。

 these are the things you're vehicle of the verbs， the things that they do right。

 the attributes its attributes are the things about it right So things you do with vehicle you probably have a bull here for drive。

And if you're going to drive， you need a probably double kilometers to drive。

So tell me how many kilometers you want to drive。嗯。Oh yeah， okay， so we didn't have the boot yet。

 that's fine and we'll tell you yes or no， true or false。

 you can drive that far or not because eventually you'll run out of gas。

So if I know how many kilometers I want to drive， I need to check and see， hey。

 if the leader is in the tank。Times my kilometers。For leader。Heres。

Greater than or equal to my kilometers to drive。Then I can do it， right？

See which is in the tank multiply by how many kilometers it get per liter。

If that is greater than or equal to my car drive， yes， this is going to work。

Now we need to take gas out of the tank right as we're using my object。

 things will change in it here so we can go take some liters out of the tank。

 We'll take my liters in tank minus。By kilometers to drive divided by the kilometers per liter。

Litterters per liter right so if I wanted to drive 10 kilometers and I get 10 kilometers per liter。

 I will take one liter out of the tank。Some pretty quick arithmetic。

And then I'm going to return true。Hey， this worked， everything was good。Otherwise。

 I'm going to return false。Now I don't need an else here because when you hit a return。

 remember your methods's done， functionss done。So an else here is just redundant。

 you've done more typing you need to， doesn't hurt anything， but most of the time you won't see it。

 It's sort of a good goal here to reduce the number of tabs that you have the least tabbbping if possible is usually preferred is like if you have seven or eight levels of indentation。

 it just gets really hard to see So avoiding indentation is a good goal。All right， so let's drive。

 right， and then we need a add gas， of a gr add gas。So we have a double for liters to add。

And anytime you're dealing with。Measurements add your units。

 make sure the units' in this variable name here， right we should know that's in lit。

 not gallons and if everyone works with the same unit of measuring system，We don't blow our rockets。

Because one time with one of the international collaborations。

 someone forgot that we're supposed to use the metric system because the rest of the civilized world uses the metric system。

 and they used a system and measurement and we blew up a rocket。bad news。

 you don't want to do that because that's really expensive。Nobody got hurt thankfully。

 it was like a supply rocket or something like that。

 but terrible practice And the reason why the US should switch to metric system because it's a superior system and everyone else in the world uses it。

 but they don't let me make public policy。 Who knew， I guess I'd have to run for election。

 Don't vote for me。 It would not go well。All， so add and gas， similarity here。We're going to see。

 can I add this amount of gas to the tank， So pretty quick here， that I have my leaders in tank。

If that， I don't know， plus the leaders to add is less than or equal to。I take capacity in leaders。

Then life is good， I can add it， so we'll take the lit in the tank。Meters in the tank。Plus。

 people fully understand。And it will return true。 Life is good。 Otherwise， return false。

You can't do that this too many sort of thing we'll get to exceptions later。

 that would be the right thing to do for an now it's returning true and false and hoping someone pays attention later we'll crash the program on them and make them feel bad about themselves with exceptions okay。

But now we can add gas， so we can add gas， we can drive， life is pretty good。

 as we're driving it might be fun to have an odometer value， right？

And that'd be fun to have like track how many miles we've gone everyone likes watching theirerodometer right。

 so if they public in， is that a double， they have like tenth0s of them， let's just do an integer。

I wish you do double everything else to double。 So we'll have odometer。Dometer reading in kilometers。

It's a little bit terribly long， but that's okay， so I' would get and probably private set。

You can't change this outside of the code， but I want to be able to change it inside the code。

Now with make model， I can actually even get rid of the private set here。Right。I can just。

Have it happen in the constructor and it's okay， it's not going to yell at me yet。

As I'm setting in the constructor， I won't go to set it anywhere else。

 but now it's essentially read only， we said you can set it once in the constructor never again。

 anywhere else， so that's an option。See。don't need to generate any okay， so if adometer reading。

 when we drive， then if Drive was successful， we'll take our odometer reading。

And we'll add two of the kilometers to drive。Otherwise， that not reading doesn't change。

 so just some fun stuff there。哎。Now。How do we know it works？Oh。

 I can go and put a bunch of code in here and look at the code and run debug and test stuff。

Do you think that's very effective？No， have you ever written in an English paper and had like the same word in their twice and you didn't notice when you were proofreading it because you know what it' was supposed to say？

Humans are bad at this sort of thing。 You know what's good at this sort of thing。Pce。

They're really good at saying， hey， does5 equal five be able to tell you yes or no every single time？

And it's really good at it， so we can make code to test our code。It is super fun。

 so we're going to do that。 So I'm going to go and add， let's see， can I do it right here。

 I don't know if I can do it right here or not。😊，Say。Create unit test ce。 We got a shortcut。

 I'm going to create unit tests。 So a unit test is testing one small unit of code。

 usually one function at a time。🤧。Public class， so we got to change this from internal。

 let's do public class vehicle。Let's try it now， create going a test， hey， it's going to work。

So there's a test framework。There's lots of different test frameworks out here。

 Visual Studio has this one， it's fantastic， works out really well for us。

 we don't need to output anything， most of the defaults are pretty good here and we'll say okay。

Let's see what we get。🤧。It generated a brand new project inside of my solution。Projects。

 solutions are one or more projects。 The reason why this is nice is eventually when we want to ship this code and give it to a customer or give it to someone for them to use。

When we build it for release， we don't include test projects。

 So only the code that is released is the actual code。 All the testing stuff stays with us。

So that's why there's this option here when you go to debug right we're debugging。

 there's also in the build menu you can package。You can package it differently for releasing。

 you can do all sorts of fun stuff here， we don't have time to get in all the cool things that it does but that's okay。

So we get a couple things here。 There's this fund。 These square braces are annotations。

 So we see this is a test glass vehicle test。 We see a test method called vehicle test， drive test。

 add gas test。So we get some fun method names here， okay。Right now they're failing assert fail。

 which feels bad， but that's okay。 So if you go to the test Explorer， if you don't have it。

 you can go to view， go to test Explorer here。And we want to run all the tests。No。

 they're all going to fail for now。 but that's okay。

 We're just going to go find our test and see what it looks like here。 So I get a bunch of red X's。

 They get test failed。 Test failed。 Test failed。 aer failed。 aer failed， a assert failed。

They're supposed to fail， that's okay， so this is the start。

The computer can run the test and tell me whether or not they passed。

Because it will compare values that I tell it to compare and will tell me if it worked or not。

 So when we do our tests， I'm going to skip the vehicle test for right now。 we's look at add gas。

 and that's probably the first one we want to test here。

 So we're going to follow this AAA convention。Just to convention， you don't have to do it this way。

 but you're going to assert I'm're going to arrange。 So we're going to set up the variables we need。

你 for testing。And then we're going to act， this is called the code for testing。You can get values。

And we're going to assert。这不见。Did we get what we expected？Okay。

 that's the exact same thing we do when we manually test our code， you set something up。

 you make one of these things， you call the code you're testing， and then you look at the output。

 did it give me what I wanted。Same exact thing。 We're just following this convention here in our code。

 So to test the vehicle add gas。We're going to have， well。

 I'm going to have a double4 expected liters in the tank， we'll say how about 4。2。

 so at the end of my test I expect there to be 4。2 liters in the tank。I just picking a random number。

 Don something。 Here's the value I expected to be。 Now， I need a vehicle to test with。

 So I'm going to say my vehicle。 No， not vector vehicle。Vehicle equals a new vehicle。 Now。

 I don't care about the make。 I don't care about the model。 So， you know， empty quotes are fine here。

 I don't about the model。 I don't care about the color。

 I don't really care about the kilometers per liter either。 I do care about the tank capacity。

 So it needs to be at least 4。2。 if I'm going to add 4。2 liters， right？ I'll just say5 for now。

So I've set up the variables I need for testing， I have what I expect it to be and I have a vehicle。

now I'm actually going to call the code， so let's say vehicle add gas and let's add the expected liters in the tank。

 Let's try and add 4。2 liters to a tank。Now we need to get the value back out。

 What is the actual value， So I'll have an actual。Meters in tank。Is my vehicle dot here in tank。

All right， vehicle， tell me how many liters you have in the tank now？ we got the value back out。

 Now we're going to assert。 So this is assert。A equal my expected。Am I actual。

So I expect these two to match。 I expect them to be equal。 Whatever they happen to be here。

 I should be 4。2， It's going to check this 4。2 equal。

 whatever vehicle told me what lit and tank was should be 4。2 if we wrote the code right。

 so we can run our test。 I right click run test， you can go back to test Explorer。

 Get lots of options。 And now you notice this changes to green check mark。 It passed。 It's happy。😊。

Which is super fun。 So what's up， what's cool here， though， if I I hard code this in as a5。

 which is not a good practice here。 But I want to run my test here again and show you what it looks like when it fails。

😊，They had failed here and go to my test explorer。 It says， hey， it expected5。 It actually was 4。2。

So giving those values here， we can see them come up in our test message here in the test Explorer。

 which is awesome， so we put that back to expected lit of tank。Okay， so。

I've tested a little bit here， but I'm not actually testing all of the code yet。 right。

 Other things were supposed to happen。 It was supposed to tell me true。

 I didn't do anything with that。 So code is running that I haven't checked to see if it worked。

 So I should also then test test a result。 So on a booolean result is add gas。

 And that this should be true。 So I can say assert。That is true。A result。

So I should get a true result back， a Boing back， and I should get leaders in tank here。

 So I'm going to change this a gas we'll call this successful。

And then I'm going copy this whole thing again here。And we'll say unsuccessful。但是。

I want to make sure that all of my code runs when I test it。

 If I don't test where adding is unsuccessful when I get a false result。

I don't have any confidence that it worked。So the idea here there's a technical term called code coverage。

How much of the code that you're testing is covered by your tests， How much of it is running。

 If I never test that I return false， I don't have 100 per cent code coverage。

 I don't know if it's going to work。 right？ Any code we wrote is worth testing。

It's a pretty good rule of thumb。 Now when it comes to the business world and the real world when you get a paycheck。

 it costs money and time costs time， which costs money usually you get unlimited over time as a salaried employee。

 The downside is you don't get paid for it。So that was the joke for everyone who's done hourly work。

 so typically programmer jobs are salaried jobs you don't get by the hour you get here's your pay。

 do your job。It's got train offs。 There's all sorts of labor law things you can get into， yada， yada。

 yada， whatever， But at some point， someone might say it's not worth your time to write all of these tests。

 and I would always argue if you want the code to work that you told me to write。

I want to make sure it works on the right tests for it。But。

As code gets more and more and more and more complex。

 it's harder and harder and harder to test every little tiny piece of it， right as you can imagine。

 these are tiny examples here as we start like Microsoft Word。It has gazillions of things。

 Are you going to test every single gazillion thing， I hope they would， But maybe at some point。

 they're like， okay， maybe I don't care if it does this piece。

I don't need to spend the time to write the test for it。 That's just a business decision。

 And whoever signss your paycheck。 you just smile at nod。 we tried。 right， It's not mission pna。

 No one's going to die If Microsoft Word doesn't properly bowl something We're okay。

 If we're designing rocket software or， you know， software for my insulin pump and someone says。

 you don't need to test it， you should quit。We had a whole talk about software ethics。

 These sorts of things。 don't do that sort of thing， right， don't don't risk people's lives。

 Just know， cheap out on things。 So that's a whole other story。

But we want to get to 100% code coverage That's the goal。 that's an ideal。

 we don't always get there and with anything there's diminishing return on your investment So getting to like 50% code coverage from zero is huge return on investment getting from 50 to 90% you're probably not getting as much back and you're having to spend more time to get all these little tiny edge cases so at some point it's a tradeoff we can be realistic。

 but in our Raows and unorn world we do 100% code coverage every line of code will run every line of code will be tested and we feel good about it here。

Anyway， so if it's unsuccessful， right， I'm going to say it should be zero here and we'll say tanks。

 I don't know。And we'll just leave it at 0， I guess， and we'll just add5。It should not work。

 so this should be is false。Right， a false result。 and my ships still have zero liters in the tank。

Right if I try and add five。I feel a little bad having magic numbers here， but it not that important。

 So we'll run this test。And we'll see if it works。 So unsuccessful worked and we can run this one。

 or we can just run them all again， right， You got some wrong options here。

And we get two there passing life is good and in the vehicle class。

 we get this cool little code lens that says， hey。Two of two tests are passings that use this function。

Good news， your tests are passing， It's pretty fun。So same idea for drive。

 things will change if it's successful， things will not change if it's unsuccessful。

 so we can test two different versions of drive。Now it's pretty much the same thing here now， right？

So we're going to set up the things we need。 So I don't have an expected lit。 Actually。

 I will have an expected liters in tank。 when I drive。

 the liters in tank should go down from a value。 So if I add 5 lit and I drive。

 something should happen。 So some of our values get to be important here。

So I'm going to leave this decimal place because that sounds like fun here and we'll， hey。

 the1 capacity is5。 now the kilometers per liter is kind of important here。

 so we'll say we get 10 kilometers per liter。Right。Now we're not testing add gas。

 so I'm just going to move my add gas here。Up to the arrange section because we're not testing this piece in this unit test。

It's just a style preference here， right， So we'll， hey， let's go add all five liters here。

OkayNow we'll get a vehicle。 drive vehicle vehicle drive。

 I'm going to drive So if we expect to get to 4。2 here and we get 10 kilometers per liter。

 if we drive 8 kilometers that should take off 0。8 liters， right？I think that math checks out。

 We'll try it and see， right， Maybe it'll fail。 So we get the booleying result。

 and then we'll have an actual here， so a double actual odometer。Reading， I'm sorry expected。

Expected。Modometer。Value， I don't know，dometer kilometers。Something here will say is 8。There we go。

 There we can drive that， now I don't have to use it a magic number。

And then we'll get the actual lit in the tank。So my expected leaders should match this。

 I should have got back a true result， and I can insert is true or is are equal。

My expected odometer in kilometers， and then I need to get the actual here。

 so I'll have a double four actual kilometers or odometer kilometers。Modometer reading in kilometers。

 there we go。I feel a little bad that it doesn't exactly match， but that's okay。

Usually I like when things match。So we're going to assert three things then， right？That。

The amount of gas in the tank changes。We got back a true result。

 and now our dominant reading matches what we expected to be。

 So three different things should change on our code runs here when it's successful。

 This a drive test successful。Let let's give him the run， let's see it works across my fingers。

It passed。That's pretty exciting。And let's do it again for an unsuccessful run here。So unsuccessful。

 again， because we want to make sure that all of the code we wrote works here。

 so I should have no leaders in the tank， my odometer reading should be zero。

If I just don't add any gas。Right we'll save still， I get 10 k per liter。 I have a 5 liter tank。

 go for it。 But when I call drive， I should get back false。

 there should be no liters in the tank because we didn't use any， right。

 And then my kilometer reading should still be 0。So let's give this one run。

So a a little bit of it copy pasting。 it's not too bad but now what we're doing is we're writing code to test our code。

 which is super fun。 Now， just because we have unit tests， though， doesn't mean it's perfect。

We could still have issues and errors and bugs in our code。

 especially if we told it to do the wrong thing。 That's probably the most common thing。

 We just have a logic error that I didn't tell it to do the right thing。

 It's doing what I told it to do。 But what I told it to do is wrong。Those are common bugs， right。

 We just have a logic error。 We screwed up as we misunderstood or whatever I was told to do was wrong。

 lots of things can happen here。 But you're much more likely to have bug free code if you have unit tests than without unit tests。

 yeah。So if you add a function and。なぜビ客し話。No， you'd have to go and add it。Yeah。

 so you'd have to go and so if you look at create unit tests， you could go and make more tests。

 I think you would probably add them in here， I don't remember or you could just do it by hand。

 just go add you know copy paste another method here。Y， we got a couple options。All。

 so this is testing， the next cool thing we can do is if we have unit tests。

We can connect those to our source control tool。 this is a very common thing。

 So unit tests are pretty quick to run here。 But all I'm doing is running just my vehicle test。

 as my project gets larger and larger and larger and larger。

 what we're testing here is does all the software work。 So unit test tests small little bits here。

 You can get bigger tests like integration tests or system tests or end to end tests。

 take the software engineering class。 talk all about that here。 The tests get bigger。

 The bigger the test is， the longer it takes， Probably。

And you probably don't want to pay people to sit there and hit the run button and wait for 10 minutes to see if it works or not。

Paying people to sit around is kind of boringing and a waste of money， usually for businesses。

 So what would be cool is to make someone else's computer run those tests。😊。

Well I get to keep being productive， like Vis Studio was like， hey。

 you can keep working while the designers loading。Okay， thanks， sure。

 So what we can do is we can hook it into source control。 So Github is not the only one。

 It just happens to be one of them here。 So if you look at Microsoft's V S code。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_24.png)

Repository V S code is an open source tool that they wrote， and we can see of the 118001 commits。

 That's a fun number。Every time a commit happens， we see how many tests passed。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_26.png)

Let's see， okay，33 out of 40 tests passed here。 Some of them are still running because these take a little while sometimes。

 right， This one took 38 minutes， Holyly cow。That's a long just for compiling。Okay， I don't know。

 I didn't write these。But we can see what's happening。😊。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_28.png)

So if your tests pass， you feel pretty good that your code still at work。

 all the code that you changed didn't break something else。

Ca other pieces of the software might rely on your class that you're changing。 Remember。

 most of our software lives in maintenance mode。 You spend a bunch of money to write it。

 and then you want to keep it around as long as possible and keep it updated as cheaply as possible so you can get as much return on investment on it。

So if tests don't pass。You're like， oh， maybe I broke something。

 I have to go look and see what happened。Ideally， that means the code stopped working sometimes that your tests。

 weird things can happen。 and that's a whole other issue here， but ideally tests pass。

 it looks like a bunch of them failed in the row。 I don't know what it was here。 but we see， hey。

 this time this one worked and this one worked and this one worked and this one worked。

Adding a Just into endgame notebook。What is this？They changed the notebook。My end gameme Github。Okay。

 no one did the tests passed。 all they did was change this little Gitthub issues file。 Sure。

 but this sort of thing， So if you can continually run your tests when code is integrated。

 you have continuous integration testing as code gets committed to your repository。

 you run the tests。And generate it's frown upon to make the tests not work or break the tests。

 then you have to go fix it。So the testing process is a step to make sure that our software does what it's supposed to do。

Depending on your software and what it is and all sorts of fun stuff here。

 the step after that is if you think your tests are good enough and cover all the things you want to cover。

 you can have continuous deployment。If the test pass。

 you can write software that automates the deployment process really easy for web applications。

 I made a change to my code。 All the tests passed， go update my web application。

 It will actually go and deploy the code to your production servers。Yeah。

So usually every time you can commit like all the tests that previously are going to get tested you can make it do that there are tools that will do so GitHub is a tool that can do that and there's lots of these continuous integration engines。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_30.png)

すみます。Sation。I think it's engine or something like that or tool or。

All sorts of people will let you do these things here。S of four whatever， so you got options for it。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_32.png)

So if we have all that going and we set it up for a continuous so they're called pipelines。

 I don't know who came up with the idea。 you just imagine stuff flowing through if it all passes it deploys eventually so I've got friends who now work at Khan Academy their website for Khan Academy。

 which is fantastic by the way， especially if you need to refresh our math willll update dozens of times a day as their software engineers work on their software on their website and it's all automated so the shorter amount of time you can get from I write some code to it's in my end user hands usually the better。

Because then you can get faster feedback to know， hey。

 is this a feature that works is doing what you expected to do， Is it good。

 these sorts of fun things， And it works for all sorts of software。

 So the Github desktop client updates itself all the time。 Every often it's like， hey。

 there's an update you need to restart。It's happened more than once a day。

 So I imagine it's hooked into some sort of pipeline as well。 They don't open source that one。

 but that's okay。 So you can see that。The faster you can get your software deployed。

 the easier it is to make changes， the easier it is to be flexible and change quickly for your end users。

 And generally， that's a business advantage。 the faster you can get software out。

 working software out， the faster you can change things for your end users， the better。

That's where we， that's where we drive our value。 So all sorts of fun stuff there。 So this is test。看。



![](img/7a43f0ea5d1f0e428d902fcc24a56886_34.png)

So tests are fun。They're good stuff。Should we talk about the project？



![](img/7a43f0ea5d1f0e428d902fcc24a56886_36.png)

Would you want to take a break？Project， All right， let's go。 first person to shout winds。

 We get logged in here。 come on， Cans。

![](img/7a43f0ea5d1f0e428d902fcc24a56886_38.png)

There we go。I'm going to do a shameless copy paste here from last time because I really enjoy this project。

Super fun。There we go， come and log in。There we go。きま？You go back。There it goes， okay。

So I need to set up a new repo for you real quick。So this will be project two。

 this one I'll have two weeks to work on， so not slightly the know immediately go out and play with something。

 but it's a little bit bigger。97。Itter 2024。Project two private repositories， great。Template。

 there we go。And great。All right， so let me add this assignment。2。We're going to make yats。

 you guys are play Ytsi。Not enough of you are saying yes， it's really sad， El's a fantastic game。

I think this was about 15 points。 It'll be worth a little more than the other ones because it's a little bit more involved。

the。一会儿啊。I loveve your repository。And a quick little copy paste here shamelessly。NotCom on。填了。

But not that URL in here don't like that one so if you'd like work with a partner。

 it's a good chance to get to know someone if you haven't yet。More than two is not cool。

 there's just not that much work， but it's a good chance to start getting to know someone because the final project is a group project you can't do it by yourself it's real sad。

Why is that link to an external site of notches here。

 So we're going to build a little version of Yatsi Now this one has Bill。

 we're not making Bill because Bill is the computer who knows how to play。

 making a computer play yatsi while it's doable for us is more than we want to bite off。

 So we're just going to make two player yatszi where both players are the person in the seat。

I don't know， you're probably not old enough to remember having the hot seat computer games。

 we had to take turns sitting in the chair。So two player game。

 but just one person drives right or take turns driving that sort of thing。

 so when you play Ytzi you have five dice for those of you've never played before and you get to roll them。

You can roll as many of the five as you want up to three times。

 And the goal is to get the highest score。 So there's two parts of your score card。

 There's the upper section and there's the lower section。

 The upper section is the sum of that number that shows。 So it's your total value of ones。

 So I have one，1。 I have one，3。 So it's the sum of all the threes。 I have2，5。

 So the sum of all my fives is 10。 I have one，6， the sum of all my six is is 6。

So that's how these are calculated If you want to not reroll the dice。

 you can click on them we don't need to do all the graphics here ours can be much more basic。

 I'll get to that in a minute here， but I'll say， okay。

 I want to not roll these ones I want to roll the other ones here。

Okay well I got three sixs that's pretty good， so the bottom section is much more interesting pieces here so a three of a kind means if you have three of the same number。

 you get the sum of all of your dice if you have a four of a kind。

 four of the same number you get the sum of all of your dice。

 if you have a full house which is a three of a kind and a pair or two of a kind you get 25 points。

 the small straight is four numbers in a row，12，34，2，345，34，56。

The large straight is five numbers on row，1，2，3，45， or 2，3456。

Chance is just the sum of all of your dice and yatzi is all five numbers being the same is worth 50 points。

 You can go look it up， you don't have to memorize any of this stuff。

 you can find the rules for yatszi， it's not hard And as long as you're not selling it。

 we're probably okay calling it Yatszi but that is a trademark name here so just don't go sell this。

Then we'll get in trouble here。So eventually， just for fun here。

 I'm going to keep the sixs and roll again here， now I'm out of roles。Fummer。

 so I have to now score this here。 So up to three rolls。

 and then you have to score it in one of these sections。 The trick here is once you've scored it。

 you can't score in that section again。 So once I say， hey， that's my score for three of a kind。

 I'm lockeded in。 I can't go reco that。 So there's 13 turns for each player。

 And then the game is over。 You see how has the highest score。 Now。

 we don't need to do the computer thing。 but he got a large straight。 Good for Bill。

So we're going to roll again。Okay， so  one，2， three， four， I have a small street already。Right。

 I'll see if I can get a 5。 I didn't get 5。 Okay， I'll score my small straight。 Sure。

 this sort of thing。 So that's the yatzi game。 Okay， so what we're going to do then。Is。

We need to show the possible scores and let them scoring the scorecard in a graphical user interface program。

Okay， we need to see what the possible scores are for that set of five dice， we can roll players。

Roll。As many。They dice as they want up to three times for three。是不下走。

Not each dogggage rolled three times， but three times of clicking the button to roll。

 does that make sense？It's a little awkward sometimes so I can't like reroll this one die three times and then this die three times and this die three times right so allll you know as many as you want to roll at a time and then after the game is over。

 ready to let them play again， reset the scores and rolls。Okay。So we'll turn in a URL here for this。

 weve got two weeks for this one， so it'll be February 8th。 we come back。

 make a little graphical user interface program now。

Figuring out how the scores work is not the hard part of this。

 You're welcome to do that if you like those sorts of things。 ChayBT is pretty good at it。

The downside， though， is if you ask Cha ET to do it and it does it wrong。You gave me bad stuff。

Right so what we're going to do is we're going to write unit tests We're going to test to see does my class calculate the scores properly。

 So we're going to have a couple pieces here Oh 20 points， yeah I'll make 20 points。

 I like that 2 points is even better。That's worth as much as the last two combined。

 so publish this and I can add the rubric。Okay。So this is project 2 here。 So for 10 points。

 we're going to have our。Object oriented design。Here。The copy pastte are so weird。

I think that's probably the next DC here， right？Object going to design。

So we're going to have classes for business logic that the UI interacts with。

The U I's job is to call the class and show the results。

 The business logic should happen in the class。 so I can test it。

 If you put all the yatti logic into a U I， it's really， really， really hard to test that。

 There's ways to test U I code。 It's messy。 You don't want to do it。

 So we want to have a class for the yatti game where the yatti dies to the yatti logic or the scorecard something here that will handle all the logic that is independent of how it's used。

Because this yatzi game is going to be so fun。 You want to turn into a web application next。

 We're gonna to skip web stuff but we could。 or maybe want to turn into a mobile application with a dot and Mauui stuff。

 The class itself shouldn't care how it's used， right， It just has methods。

 So things you do with the yatzi class or your dice。 You can roll the dice。

 You can mark the dice to roll or not。 right， You can figure out what your scores are。

 All of that doesn't care how it's being used。 That's the the core business logic there。

 The U I says， okay， hey， they picked these three dice to roll。

 tell them to roll these three dice and tell me what all the scores are。

 and I'll fill out my U I with all the possible scores。 I'll give them button to click on to say。

 hey， save this score。😊，We got lots of options for it， okay。

Then five points for it actually being correct again。

 this is not you know the worst thing in the world here。Correct。So。If you have it up and running。

 but it does it wrong， we don't get all the five points here。😡，Again。

 the goal is not that you can solve with the puzzle of how do you calculate Yaty scores that's really easy to do here but making sure you do it and do it right is good and then five more points for testing。

So even if you get all that stuff from ChattBT， we're still going to test it then and see did it do what it was supposed to do so I can say。

 hey， for this given set of five dice， I expect to get this score on my full house。

 I expect to get this score on the small straight， I expect to get this score in the large day I expect to get。

 and I'm going to go through and test all of my scores。Can I do this？

Does it work if I have these five values here， does the part makes sense？

So if we separate out our logic， business logic from the UI， we can test just the business logic。

 Here's the values of my five dice。Here's the scores I should get back out。Right。

I've rolled three times。 I can't roll again。 Sure， something like that， right。

 You don't need to necessarily get 100% code coverage and there's tools that you can pay for visual the premium version of visuals studio will measure that for you if you get the like the license you can get as a student。

 it's not really worth it， we're just gonna eyeball it and we'll say if you got most of it tested。

 we're happy。 we being me， because I'm royal apparentlypparently， I'm sorry it's bad habit it。

 That's the idea with Ytszi。Okay， so when I demo this， it takes me about an hour。

 I expect it takes you folks like maybe 3 to 6 hours or so。

 If it's taking you more than that stop and talk to me， Okay， don't sink 10，12，15 hours into this。

 it should not take that long。 Okay， something's going wrong。 If was's taking that long。

 And we need to touch base。 Okay， is that fair。Again。

 these are just exercises right and you guys can code you've passed your first coding classes。

 I'm just showing you you can do cool stuff and C sharpp， and now we have a chance to do something。

 Yeah， it's kind of fun。 Yassy's a fun game。 I find it entertaining。😊，So later on if you want。

 we can write a UI for it or an AI for it so the computer can play and optimize its possible scores and you could all sort of fun stuff with it if you want。

 that sort of thing， that's really interesting。Other notes real quick， if you've played Yatzi before。

 there's a way to get a bonus score for getting another yatszi， forget about it。

 it's not worth the hassle。It's not that important right。

 but technically in the game you'd get 100 points for getting a second yatszi and you could score it somewhere else。

 and it's got all sorts of interesting logic there。

 So don't worry about that Okay just once theyve picked that score of yatszi just they can't get it again。

 we don't need anything bonuses okay。So if you want to work with a partner。

 I need one of you to accept the assignment and I need both of your username。

 I can give both of you access to that repository so you can both make commits to it so you can push and pull from it。

If you're working with the partner， make sure you pull down their changes first。

 make your changes and push them。 If you both change the same file and you both try and push get get get get。

Get， gets confused， gets confused。For somebody may say ease like eyes here in Michigan or something。

 it can always help you undo it if you get stuck with get commits and pushes。

 I'll get John stuck if you're stuck on it here。We can go from there， okay， can call the。

 end it early， take our break and just not come back。All right， sounds good。

 I'll see you folks next week then。

![](img/7a43f0ea5d1f0e428d902fcc24a56886_40.png)