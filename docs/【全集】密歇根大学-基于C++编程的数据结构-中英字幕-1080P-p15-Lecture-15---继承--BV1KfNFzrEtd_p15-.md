# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p15-Lecture-15---继承--BV1KfNFzrEtd_p15-

![](img/67b299d44f971e497bba75eb16b39af6_0.png)

WellAllrighty， happy Tuesday。Project zero today awesome hopefully that went pretty well and practicing the dynamic memory using these dynamic arrays our copy instructor copy assignment operator and destructor that big rule of three so you got that today and then we're going to get into our。

Inheritance for the next project for project B， or project 1 to be a project on inheritance we'll continue on with this idea here。

should go relatively quickly， we'll have some time to get started on aheritance and I'll intro the project and then we'll finish this up on Thursday for the inheritance section here okay。

 how's the reading going in Zy bookss you're all reading right？

Fantastic good to hear again just another point of reference， the more often you see this stuff。

 the more different ways you see it。The more likely it is it's going to stick right if you only ever watch me do it。

It's not so good right you want more examples you want to practice in this we got our labs we're going to work on。

 so we'll do a lab on inheritance help to get you go in for chairs the worst to the project we'll practice that tonight。

And we should have a lot of fun， so we our visual studio。We'll go pull up project zero。

And let's see if we can do some fighting paths， right？



![](img/67b299d44f971e497bba75eb16b39af6_2.png)

是。So let's do a new project and if you put the project in your repository folder， life is good。

 you don't have to do anything else， so we'll call this project zero。S。嗯。

Now we don't actually need anything in Maine here but we're going to want to use it and test it and make sure we did things right if we make a copy do we actually have a deep copy。

 not two objects with the same dynamic memory。Right these sorts of things so if I go and add a fighting pet to somebody make sure it doesn't show up for someone else those sorts of things here or change their values or do whatever we wanted to do here so we add a header file we'll start with the easy one。

 which is the fighting pet here。So make an H file。最ing that。嗯。Using namespace。

Standard and we've got to include string。If only of strings for these things here。Writing again。

 you don't have to do one per file， I like doing it one profile。

That's just what I like I think it makes the Gi history really nice and cleanm sure it's no of our private section public section。

 so finding pets with the basic one right they've got name number。

 combat power sets gets constructors as appropriate here now。



![](img/67b299d44f971e497bba75eb16b39af6_4.png)

Depending on if you think something should change， it means we should have a set。

 so if your name can change， you should have a set for that if your number should change you should have a set for that if your combat power can change you should have a set for that。

Right。As farar as I know when it comes to Pokemon their number never I mean fighting pets their numbers never change So if I don't have a set for that that's fine。

 if you don't have a set for it you have to take that argument in a construct because there's no other way to give it a value so either way you went here perfectly fine I'm not going mark you down one way or the other for this here you just have to have ways to set those values whatever you think makes sense for your solution is perfectly fine so I think this is pretty quick and easy can have a string for name you can have an in for number。



![](img/67b299d44f971e497bba75eb16b39af6_6.png)

And probably an int for combat power。Something like that again we'd have more attributes here and there。

 but that's perfectly fine。

![](img/67b299d44f971e497bba75eb16b39af6_8.png)

And I'm going to be kind of lazy here so we'll add this in we'll go to you GPptT and have a write the sets and gets for us here because I don't want to have to do that myself here so hes right set and get functions for this class。



![](img/67b299d44f971e497bba75eb16b39af6_10.png)

And we paste it in and if we're using the tool， we're going to ci our source， we'll say， okay。

 here here's I use view sorry slash slash。UGPT， and my prompt was。This thing here。

 having here's all ugly my apologies。Okay。ちち。We'll throw on our prompts that all should get commented here to control slash as if quickly for that oh good enough Now whichever ones we want here right we can go and copy。



![](img/67b299d44f971e497bba75eb16b39af6_12.png)

![](img/67b299d44f971e497bba75eb16b39af6_13.png)

So here sets and gets， pretty easy。And these are not very interesting to do it this way here and we don't need the standard stuff。

And I would get rid of these nonsense comments as well because why why just to tell me these are set functions when I can see their set functions right that's not a helpful comment here so if you wanted number to change leave a at if you don't want it to change we'll then take it out right you don't have to have that maybe your name changes。

I don't know sure maybe your combat power changes I don't know whatever you want to do here， right。

 so if we don't have a set for that we have to have it in the constructor so you'll have a fighting pet constructor here but takes a inch for number。

Great， and then it would set this number。People's the number。Number， there we go。Right。

Look at new combat power， okay， sure not。And we could also take in the other variables if we wanted to be able to pass in a name pass in this however you wanted to set it up it's not a wrong way right there's just who we wanted to go about it so we got fighting that that was the pretty basic one now we're going to add trainer' had a class for trainer。

Well why did I get a green line here， what is it not like？What's the green line？Really。

It's not telling me how there it goes it's uninitialized a so I warning you here hey you've got variables you didn't set values for this is a helpful warning right the construct's job is to give values to your attributes and you don't want strings to be nu because you're going get all sorts of weird issues here so maybe we say name is nothing to start。

Right， sure， and combat power is zero to start and get some defaults。

Or maybe we take them as optional arguments， right maybe we have a string for name equals a default here and a combat power in for combat power。

Equs zero。You can do that way。That's probably the cleanest way here。

 right I'll say name and then we have to add our this arrows， this pointers。

Sure that's nice and now hopefully that yep now that goes away because we've initialized all our attributes。

 good job， we did the right thing with the constructors。Trainer then using namespace standard。



![](img/67b299d44f971e497bba75eb16b39af6_15.png)

Fute， string。Here。So trainer had a bunch of other attributes right a name level experience points max number fighting pets and the dynamic array of type fighting pet。

 a pointer of type fighting pet we will initialize to be an array here。

 whatever construct or copy de copy construct or copies on an operator。

 and then we need public methods for set and get for name， max number of fighting pets。

That seems like a weird the attributes。I don't know what I did there probably just a bad copy paste。

 my apologies and then get methods for level and experience points we're not setting those things directly right a method for add experience points and this one can change your level right this method。

 this public function here can go and change our attributes but we're going to control how that works here。

 add fighting pet and then add more fighting pet storage。All right， so name level experience points。

 dynamic array， so let's probably put that down here in our class trainer。



![](img/67b299d44f971e497bba75eb16b39af6_17.png)

Private and public。There's a private section， sure。So string for name。

Only an in level that seems like a full number of thing here。An in for experience points。

and for max number of fighting pets， which is changeable or just whatever our current max is。

 the dynamic array of tape fighting that， okay so this is a fighting that pointer。

Writing thats or something sure and it's like， oh I don't know what this is we got to add or include add the include tell do that。

 it's going to type it for me， I love it。Sometimes the light bulbs are good。

 sometimes they're garbage， you know， that's okay。

![](img/67b299d44f971e497bba75eb16b39af6_19.png)

All right， so we've got that。Now we needed we'll get to these in a little bit。

 those are the hard ones get and set for name and change your name if you want so sure these it's just two we can write these ourselves here so avoid set name given a string for name。



![](img/67b299d44f971e497bba75eb16b39af6_21.png)

This name is the name。And a string forget name。Just return the same。



![](img/67b299d44f971e497bba75eb16b39af6_23.png)

Okay， getting set for name， good enough， getting set for max number of finding pets。



![](img/67b299d44f971e497bba75eb16b39af6_25.png)

Sure。Voidness set max number of fighting pets。Take some max number of fighting pets。

This max number of fighting cuts equals the max number of fighting cuts these are like these are why they're boring to right here。

 but sure and then an end get max number of fighting cuts。

Terms the max number of fighting pets makes you probably capitalize this one so it's pretty right sure get and cents and they're not the hardest thing in the world to write they're just terribly dull right I like when the chatbo does work for me Okay get methods for just level experience points sure and get level。



![](img/67b299d44f971e497bba75eb16b39af6_27.png)

![](img/67b299d44f971e497bba75eb16b39af6_28.png)

Returns level。And get experience points。Returns agreement points。



![](img/67b299d44f971e497bba75eb16b39af6_30.png)

Okay， got those ones add experience points sure so it probably avoid function we didn't say it has to return anything here so experience points。



![](img/67b299d44f971e497bba75eb16b39af6_32.png)

Yess points。

![](img/67b299d44f971e497bba75eb16b39af6_34.png)

So what this， if your experience points goes over your level time is 10， increase your level。

 reset points to zero。

![](img/67b299d44f971e497bba75eb16b39af6_36.png)

Okay， sure， so take our experience points。This experience points plus equal to the experience points you just gave me。

Why sure， we'll just copy based。Okay， and then if my this experience points。

 right make sure we're getting the current one here is greater than。Level times 1000。

Level plus plus and then experience points。Equals zero。

Right you don't get to keep your remainder yeah so because I still have this argument here。

 I want to make sure that I'm using my variable like class level attributes here。

 and I just add it to。 if you name something different like XP， you don't have to worry about that。

 I'm fond of making these match。It's just my style。

 I think that makes it easier when you look at the Intel sense when you're going to use the class。

 oh you want experience points not XP。we probably know what Xp means。

 but I'm inclined to make these things long and match。That's all and if it doesn't。

 nothing else has to happen， right that's it。We don't have to do anything easy enough I don't think we need any parentheses for operations because you don't have true times  a thousand0 you know we'll make sure this works okay here I think that one works well for experience points and then add fighting pet we have to take care of here so if we need to know the next open slots。



![](img/67b299d44f971e497bba75eb16b39af6_38.png)

![](img/67b299d44f971e497bba75eb16b39af6_39.png)

![](img/67b299d44f971e497bba75eb16b39af6_40.png)

It means I have another piece of information I need to know it wasn't included in this list of attributes here。

 but if you need to know what the next open slot is， we need to know how many we currently have。

So we probably want an attribute for a current number of fighting cuts right I didn't explicitlyly say it here。

 but that's the sort of thing， oh， I need to track that。



![](img/67b299d44f971e497bba75eb16b39af6_42.png)

LikeOne of those aha moments， hopefully so we can go at that right so we need an int for current。

Number of fighting pets right， and you probably even want to make that a again。

 right and get current number of fighting pets。Meining thoughtss。Sure。

 you don't have to it's not necessary， but it makes sense right if you've got an attribute。

 you might want to expose that here。So to add a fighting part， right， So add。Fighting pet。

 given a fighting pet reference called the pet or fighting pet sure。7。

Now we could either make copies or whatever like the default copy here should be fine because we're not doing anything with dynamic memory the default copy will give me copies of these life is good we're not super concerned we don't have to do a lot of extra work to that but passing the reference means they don't have to pass me a copy and i'm just going to make a copy of a copy'll be a little bit faster this way one of my friends told me。

The way he likes to explain pointers of references is if you're going to your friend's house。

 you don't get a copy of their house， right you go to where their house is that's your reference to their house you're just passing them the address。

Not a copy of the house， I thought that was fun。嗯。Right， so to funding that， we need to check。

 do we have room for it， right？

![](img/67b299d44f971e497bba75eb16b39af6_44.png)

If we don't have room， then we have to raise an exception。

 so if my current number of fighting pets is equal to a max number of fighting pets。



![](img/67b299d44f971e497bba75eb16b39af6_46.png)

Then I'm going to throw， we have to include that stupid exception library。

Ilude standard exception okay， I should not know that。

 but that's okay an invalid argument or something。Yes。ll it arguments。你是哦嗯。Yeah。Can't have more bets。

 I don't know some thinking it doesn't really matter what you get it here to get some message is nice here or already at max or I don't know。

Go level up。 Go get good。Whateverever you want here and if it throws function stops we don't need an else here the else is redundant so that's why usually we'll do our checks at the top and if and then we discontinu on another code and it save one level of indentation makes it little easier on your eyes here so if we do have room sorry is that a question so shouldn't it be more than max number points so so if I currently have five am I array only size5 there's not room to add a six。

嗯好。So I think checking to see if I'm at the max is the correct one here right because if I have four and I have room for five when I put something at index four。

 that's my fifth thing。It should work out pretty well。

 I think so again what we haven't done yet is the constructor right we need the constructor。

 so we'll have our this is our trainer class here。No functions that don't have sets need a way to pass something in but level maybe starts off at one。

 I don't know experience points at zero maximum number fighting cuts we could default to something if we wanted。

 so maybe we don't even need anything here， you might not need any arguments here。

We'll just say name is nothing until you tell me otherwise level was one experience points is zero variance。

Points of zero max number of fighting pets， I don't know whether' going to instead to that bottom to started or something I don't know and then current number of fighting pets is zero and now we create the default array or the dynamic array so we're going to initialize fighting pets。

The an array of fighting pet with a new syntax， new fighting pet。

Ray of size one will size max number fighting cuts start off at five because that's our max number here。

No default constructor exists for classifying cut oh shoot yeah we ran into that so we have to go add a default constructor I forgot。

 so how about we default number to zero。Now we get a default constructor。Oh， we can't change number。

All right， well me go ahead of that number then， I guess avoid that number。Ent number。this number。

Equs a number。Not really a good way to get around that if we want to use our arrays here because without us all instructors it's just going to be really upset and we need a way to be able to change it here so。

Okay， sure。No biggie so I'll have a new array of fighting pets size to maximum number fighting pets now I have a place to put it here。

 so if I have room then I'll take my fighting pet at index of current number fighting pets。

And I'll assign it， a fighting that you pass me， you give me the reference。

 I'll stick it into my array。Doesn't match built in parameter。😔，Oh， not fighting pet， fighting pets。

 there we go with the S， right to get my dynamic array， there we go。

Because I use the singular ma the argument here right so we'll sign up that value then I can take my current number of fighting bes and add one to it some people like to put it in here and think they're clever。

I hate that because it's really easy to miss that's all you can put it in there because remember that post edition adds after you use the value just make sure you don't do the pre editionition which somebody told me faster and I don't understand how but okay sure。

So I always do it in the next line， I don't， you know， if you like in the same line。

 go for it doesn't really matter here。Okay， so if you have room， one't at it。

 that would it for finding that or we didn't have room， raise an exception。



![](img/67b299d44f971e497bba75eb16b39af6_48.png)

OkayThe slightly harder bit here is the addor fighting pet storage。

 makes the an array with a larger size， copies fighting pets in a new array delete to the previous array。

 we're dealing with allocating new memory， copying things over， and then releasing the old memory。

 saving the new one， the new array。

![](img/67b299d44f971e497bba75eb16b39af6_50.png)

So avoid add more fighting Me storage。If we wanted we can take a number if we just want to double we can double I don't you know there's not a specific way we had to do it here if you just want to add one you could go ahead and add one but that's going to be really slow but we got lots of options here so let's go make an new one so we'll have a fighting pets。

Ray called new fighting pets。Equals a new array of type fighting pets here and thes size this as maximum of fighting pets times two。

 we'll just double right， we'll make our leg easy。Okay。

 then we'll take our or maybe we even do it here， we do max number of fighting cuts。

Times two and then we can just use that value how about that so we'll double our max。

We'll create a new array for the max and then four indexes zero indexes less than。Oh。

 we have to do this after a shoot， but I don't want to copy a bunch and os。Butam。

We'll go back into the arithmetic here at times to because we want to go off of the number of fighting pets we had here。

Index plus plus is that we were only going to copy the previous ones right out of the old one here。

 make sure we're the right size。So I'll take my new fighting pets。

At the index and assign at the value of the fighting paths at the index right take what was there copy it to the new array take what was there copy it to the new array yeah one they like the current number of like that's。

Yeah， we could go off of current， I guess I'm assuming we wouldn't use this until we're maxed out。

 but maybe not to maybe going off of current makes more sense。Yeah。

 we can do all of that right so our many we do have copy offices Okay。

 and then we can multiply first， right， here we go。I like that that saves us one line of code。

Or I guess some are arithmetic， sure。All， so go off the old one， copy， go off the old one。

 copy the new one， and then we can delete。With the array notation right because we're deleting a dynamic array of fighting pets that essentially sets this to null pointer here。

 then I can say， hey， that pointer now you point to this new fighting pets pointer here。

 right point to this new location。So we've delocated the memory we're not using， moved over。

 stored this as our current array we're working with for finding pets， here we go。

 and should we go to go。Notch your copy， add more funding pet storage。I think we're pretty good。

 So now what we're missing is the destructor。 how do we free up memory what we're done with trainer right so that's the Tilda character which is really fun trainer You to destruct this。

 we just need to。😊，Ete fighting Fs。 go for that up。That was pretty quick。

The copy constructor and copy assignment operator are the slightly harder ones we're essentially going to copy like we did here。

 but from the other one to this one。Slightly different as we go through it here， but similar idea。

So we'll have a trainer that takes a constant reference to a trainer， trainer， I don't know， other。

 I don't know trainer。Constant reference or cons， where do we put the constant over here？

Probably over here and this is just telling us we're not going to change the thing you give me we're telling you we're going to leave it as a constant value So these other things we can copy pretty quickly here right so I。

Name equals the trainer。Whether it's a reference change， I got Gi name。Do I have a get name in here？

If did not how a get name， I thought we had a get trainer not。

Oh we're just all right sure we'll just get their attributes directly that's fine to train or down level。

Chainer experience points。Grience points。A trainer do max number fighting pets。And atrainer。current。

Current number of fighting cuts right then we need to make a new array for myself。

 so my fighting pets fighting pets array equal to new。Fighting pet array of size。

 current number of fighting pets right I already copied that off the other one here。

 so whatever they had it， size it to that or actually we probably size it to max right because that we have room to add more。

Right so oversizing here but whatever we currently have we'll copy off that many。Oops， bad to based。

Nope。There we go， Oh my goodness。 and the double click usually works to highlight a whole word。

Is this zoomed in too far， is that a little better， no I' not still visible， okay？

So make the new array and then we're going to copy so for index zero。嗯。

Index is less than my current number of fighting pets， index++。Take my fighting petsray。

Pa the index and assign it， whatever was in the trainer do fighting pets at index。 go to theirs。

 copy it to mine， go to theirs， copy to mine， go to theirs， copy it to mine， go to theirs。

 copy it to mine， okay。Now we've made a copy of this other trader。

 weve allocated new dynamic memory and we've copied the values over。

So we're not going to have two pointers pointed at the same location。

 remember we won't both have the same list of fighting bes， the same dynamic array of fighting bes。

And then the last one， which is again almost the same here as the copy assignment operator and I have to go just go look at our GitHub here for that because I can never remember the syntax for that one。



![](img/67b299d44f971e497bba75eb16b39af6_52.png)

Here we go。So we had that one in sections and pointers。

You that in student right for copy assignment operator yeah student reference operator equals given a constant one of those things so it's going to return a reference right which actually is going to return our this pointer because we're an existing object and we're assigning a new a copy of this other one to my existing object here right so and then we do a little check to make sure we're not ourself here as we go now this is trainer。



![](img/67b299d44f971e497bba75eb16b39af6_54.png)

Give it a trainer。Trainer if for not the trainer。And then eventually we'll return。

But dereference to this pointer because that is a reference here the thing we're pointed at is the reference to the trainer reaches ourse so as long as we're not trying to copy off of ourselves it just saves us a hassle here and copyping off yourself and then deleting that dynamic array breaks things because you've deleted your own dynamic array when trying to free up space so just make sure we don't delete ourselves delete our list of pets here everyone would be sad so essentially this is the same here right actually all of that I think is the same in here。

Copy their values from the trainer reference to ours。

 then allocate new before we allocate new memories because we're existing。

 the one extra step we have to do is delete that so we say hey， delete our fighting pets array。

 free up whatever space we were using， get rid of it。

Make a new one of whatever size it should be here。😡，Then go out。



![](img/67b299d44f971e497bba75eb16b39af6_56.png)

When we're done， we can return to this reference here。deletelete， copied over。



![](img/67b299d44f971e497bba75eb16b39af6_58.png)

New copy over， Okay， I think that's all fine here。How's that look okay？

Now we should try it see if it actually works right Okay， so now we can go to a main file here again。

 there's no points for having your main file here， but if anything you've gotten you know hopefully any code worth writing is worth testing。

Make sure that your code does what it's supposed to do just because you wrote it。

Doesn't mean it's going to work right it happens to me all the time I mean I do it on purpose so that you can see that every all the code you written now it just happens right that's okay that's why we test our code right so we're going go try a bunch of these things we got to include trainer H。

And that should automatically include fighting pet because we're including that one。

 which includes that one。 So I think we're okay here， but we'll try and see so let's make a trainer。

Crainer trainer and then leave the arguments here and then trainer do。T。Mean or not。Oh goodness。

 am I doing a arrive here， I don't need my arrow。Why is it so mad at me here right？

It's just like intelligencetel is not working here trainer， lowercase T trainer。

 do I not need the parentheses， is that what I'm been or wrong？There we go okay。

Because we didn't use the new notation， okay， sure。So what are we going to do。

 well we want to set the name， sure。Here's the first trainer， letll make another trainer， trainer。

 trainer two。Trainer two do set name。We'll set up the job。And we should add some fighting pets。

Make a copy C works right so let's go make a fighting pet fighting pets because we're including trainer trainer includes fighting pet so you like and this is one of the reasons putting everything in H files is's kind of bad because now like there's a copy of that file inside of a copy of that file inside of a copy of this file。

Everything we're doing is so small we could care less in big projects this is really bad practice i'm just very lazy and it makes testing easier is that right we're acknowledging that fact and i'm happy to admit it it's okay it this makes our life easiers not good。

But we're fine， right if someone else ask you to do the right way to smile a not。

 you can take a couple extra steps。I don't want to bother， that's all。So fighting Pat。

RightAnd then although this one we can pass the arguments if we want it， right。

 we can give it a number number one。W fire your pet。

we can't use copyrighted names here right and then comment power of 10 on it sure we had a pet and then trainer do add fighting pet here given my pet。

Why at the put？So let's add a different pet for job like a fighting pet。Pet other pet， I don't know。

 other pet， I will call this one number two， this is the water pet。

And combat Power 20 or something here and trainer two。Doet don add fighting pets。Given any other pet？

So now we each have a pet here now we can go and make some copies。

 see if we get some copies or work with a third trainer， so trainer。

Trainer three is a copy of painter。Right？Now it should make a new instance here with new dynamic memory。

 so if I add a fighting pet to Traer three， it shouldn't affect trainer， shouldn't affect me。Right。

Now we don't really have a good way to get all of these out yet right。

 probably want to add something like that to see if we can get these things out。

Returning your pointer。Is a little bit risky because once you return that then go modify it if you want to great go for it maybe we have a get fighting pet and you give it an index and we'll return a fighting pet at that index that might be a little safer we got options right we got lots of things we can go do with that but let's see so we made a copy and then'll make another fighting pet。

Pet more pet don I'm running out of things here， this is the grass pet here。

And then we'll take trainer three。We'll add the fighting paths of more pet。

I guess we could have gone with the name here on that's okay。

 so let's go now and we'll fix that up so in trainer then maybe we have another function maybe we have aops what is it I like about this。

Reading invalid data from fighting pets。Really。😮，Tur it out finding cuts， any invalid data。

I don't know what invalidator we're reading。That's interesting。And the current number fighting cuts。

I don't know why it thinks that。Okay， anyway， I got distract track。 is doing it here too， Inter。

 Maybe I have a bug， we'll find out。All right， come down here， we'll have a。Fighting pet reference。

 I don't get pet。Get fighting put。Give it an index。

And then we can check do a little samemonity check here so if my index is less than zero or my index is greater than or equal to my current number of fighting cuts。

Raise an invalid index or index out of bound， what the index。I don't know invalidve arguments。

 it's fine， everything made invalidve arguments。No index， otherwise we can return my fighting pets。

That's at the index， return that reference。Now we should be able to get some fighting cut out。

So Eric should have one fighting pet。Trainer three。Other Eric。

 I don't know if I guess we should change the name again here then write Traer3。

That name for other Eric or Eric Cobby。Eric copy should have two fighting pets。Okay。

 and we can go and see if they work right so I don't know for。

And index is zero and this is kind of annoying here right I kind of want to write a function for it。

Those randomoid function here。Boid print pets， given a trainer reference。

Traer so if you give me the trainer I can go print all their paths right so for index is zero index is less than。

Trainer not get current number of fighting cut as we added that function end here right index plus plus and then we'll see out the。

Trainer。gis trainer。 Git fightinging pet at the index。get name。

 we'll just get the name of the fighting cut out here。

Right so for every pet you have go get the one out that index here hopefully should work for us here and then we can print patents okay so we'll do that for each of these so we'll say print fighting cuts。

It just prints。Print pets for trainer。Trent pads for Traer two。And print pets for Traer three。Yes。

 maybe then we we should just do this， I guess at the start here before see how。Printing pets for。

Trainer。 gett name。And then line， we'll make this pretty， right？If I'm going to do more than once。

 might as well turn it into a function right， you have the same code twice you should feel out about yourself I can roll a thumb。

I don't actually want you guys feeling bad about yourself， but just that's your motivation， right？



![](img/67b299d44f971e497bba75eb16b39af6_60.png)

Let's see if it works over crashes。We're trying the copy assignment operator or the copy constructor here。

 so we get pets for Eric is a fire pet pets for Jeb is the water pet。

 pets for Eric Co is Fire pett and grassP。

![](img/67b299d44f971e497bba75eb16b39af6_62.png)

IThink that worked out and now let's print trainer again， make sure that one didn't get changed here。

 one last check to make sure that I changed the copy， did it change my original。



![](img/67b299d44f971e497bba75eb16b39af6_64.png)

And no it didn't， you just have the fighterpe， so it feel pretty good that our copy constructors is working。



![](img/67b299d44f971e497bba75eb16b39af6_66.png)

Right， now we can try the。Copy assignment operator okay well that's fine now how do we change trainer two to equal Traer three see out。

Sign。Trainer three to trainer two here。So trainer two equals trainer three。

This is assigning to this one， take this value， copy from this one。

 assign everything to here with an actual copy， and then we'll print out trainer two and trainer three。

And then we go modify them here， so then we'll take trainer two。Go add a fighting pet。

 let's go add we'll do that beforehand， right？See how add electric pet to trainer two。

Trainer2 oh we got， make a fighting pat fighting pat。Pet， goodness， electricpe， Sure， electric pet。

And then this is， I don't know， ID number five， I forget where we left off here that's like an electric pet。

And combat power 50 I don't know just make a up numbers here it doesn't really matter andll have the electric pet and then we'll go print out trainer two and trainer three。

So's see if the copy assignment operator Work here。



![](img/67b299d44f971e497bba75eb16b39af6_68.png)

So we added。Here and we have the electric pad， so printing。The ERabbe is。Fire pet， grass pet。

 electric pet。That's trainer two。Right。And then trainer3。Fire pet grass Pat。

 we never changed the name back right， I guess we should have changed the name back so that's a copy of a copy。



![](img/67b299d44f971e497bba75eb16b39af6_70.png)

Right， so after we assign it here， maybe we can go change that then trainer2 dot set name。copy， copy。

because three was a copy of zero。And now choose a copy of copy。I think that makes sense。



![](img/67b299d44f971e497bba75eb16b39af6_72.png)

Maybe it starts to get a little awkward here， so pets for ER copy copy was two。

 fire pet graph electro pet， ER copy， firing bats。

![](img/67b299d44f971e497bba75eb16b39af6_74.png)

Seems like it's working。佢。😊，Thoughts， questions， concerns， just playing with dynamic memory。

Dynamic memory is one of the reasons why our National Institute for Standards and Technology or some whatever NISC standss saying。

 please don't C++ anymore， or at least maybe think about not using it because having to manage your own memory。

Is error probe。Not that we're going to make mistakes。

It's easy to make a mistake and if we make mistakes that introduces possible vulnerabilities into our software。

 which gives malicious actors more opportunities to do bad things with the cool toys we build， right？

We just want to build cool toys and make software that does cool stuff。

Because it can do cool stuff malicious actors can be like oh how can I abuse that cool thing and this is why you can have a bad print driver that takes over windows or you used to these sorts of things here you get all sorts of weird issues so。

You know， there's ways to be better about it here and then there's this whole thing I' we don't even get into it in books or I think it mentions it here so it's a smart pointer。



![](img/67b299d44f971e497bba75eb16b39af6_76.png)

![](img/67b299d44f971e497bba75eb16b39af6_77.png)

![](img/67b299d44f971e497bba75eb16b39af6_78.png)

So smart pointers help manage dynamic memory and resource allocation。

 ensuring they're properly released when they're no longer needed。

 they're part of the standard template library in the memory header file so you can use unique pointer。

This includes AI generated content we go geek for geeks so they're probably AI generated those website too I don't trust their content anymore that being nonsense。

 but let's see what do we get here？Or you can use a shared pointer。

 multiple pointers can share ownership of it。It deletes。

When the last shared pointer owning it's destroying so if you're using these pointers。

 they'll get cleared up eventually here so you can make these shared pointers of type rectangle we didn't get to know what templates are so it doesn't make a lot of sense yet。

 but you make a new rectangle using that new syntax and then you can do things with it and then when you're done with it here it goes in themes up here right we' assigned to it。

 it's going to clean up pointer one whenever we're done with it which is cool。And then weak pointers。

Doesn't even count it at all sure it's whatever but these make it a little bit better so they're adding new features to C++ to help us avoid these sorts of issues。

 but we still need to know how the old stuff works before we just use the new magic stuff obviously we typically don't even get into these later classes but they're super cool and help us avoid some of those issues。

Fcial part of modern C++ programming finding a robust and efficient way to manage dynamic memory and resources we make sure we don't forget。

Right， which is cool。All right， let's see look into the groupr great we have private attributes and Gi methods。

 weve got a constructor， copy constructor， copy assignment operator or deor， add experience points。

 add fighting pet， and more fighting pet storage and private attributes public for fighting pet class。

Well， I think we hit everything on the rubric。Awesome。All right， move on to new stuff， ya new stuff。

 okay， so let's talk about inheritance。

![](img/67b299d44f971e497bba75eb16b39af6_80.png)

Now， ideally， you talked about this a little bit last semester， right？Little bit， okay， good。

 little bit， little bit， none， okay。Thatles my mind how that happens， but okay， sure。

 let me start a new project。Os。And why we need to do pointers first is we get some cool magic that happens when we use pointers here that we don't get when we're not using pointers so you'll see some of the cool stuff so this is big5 inheritance。

2。嗯。嗯。Using namespace。Standard cos were lazy。Okay， so I'm going go ahead and header file。Yeah。

It's called oh， I didn't want to call header， let's call this one。What recectangle。

So well the class recangle， class rectangle。That's a private section。And a public section here。

Now rectangles are pretty easy， they have a height and a width， right height。Anyway a week。咁咩。

I need more coffee or possibly less coffee at this point， this is cup seven。但是。

The answer is always more than the right。So to make a rectangle。

 you probably know what the height and width are or maybe want to set it totally up to us either way we want to go about it here's fine。

 I like having a constructor because I think that makes life easy for us here so we'll have an int for height and an int for width。

I will tell my this height。Thatarrow。People with my height and a this whip。

Look at that suggesting what equals the。Okay， so we can make a rectangle and then we'll have an in for height。

Returns height。And in for。Returns the it。Okay， super boring other things rectangles can do right we can have an ink for gi perimeter。

Prameter， right， we're going to return。What height plus width？Times  two。

Or two times that plus two times that whatever you want to do it here。

 right whatever arithmetic you want here is fine in an forget area。The returns height。Times width。

Right， that all seems reasonable now maybe people can change the size of the rectangle Sure。

 that's fine， you know， if we want to allow them to。

 we can do that so we can have a void per set height。Here takes a height。

And will take my an int here for height。This height sets it to the height。 Actually， this line here。

 right， we'll do this one。 Now if we want to get fancy here。

 we can check and make sure this will obey the laws of。Physics。

 is it physics it says rectangles have to have a positive。Number here， I guess zero is technical。

 but you can have a one dimensional shape， I don't know how that works in real real life。

 but you can pretend here so we'll say hey if my height is less than zero we'll throw let me go include our。

Standard exceptions here in a valid argument。Invalid。Really。Argument。Can't be negative。😔。

Did I include that？Using namespace standard。Yes， the standard namespace， okay。Now that one's happier。

 Okay， so if we've got this here， we probably want to use our set height， right set height function。

Because we don't have to the same sanity check code twice and we'll do the same for width here。

 just rename it width everywhere。So it with。Just that word here and that word and that word and that word and that word the capital W。

I you got all the width， you're right can't be negative， correct， so you can set the height。

 you can set the width probably use set width again here。Great。

 we do our sanity checking in the constructor， great sets and values here we've got a basic class here。

 not super interesting， but we got some features here so we can set them。

The next thing we can do is we can make a class that inherits from rectangle。

 they can do all the things rectangle does but be special inheritance creates an is a relationship。

 it is a rectangle but it's a special kind of rectangle and you can change the behavior you know what makes you special you can add new functionality you can change the behavior of your parent class or super class or base class。

 I don't know you have three different terms for it。

 but you've got parent class and child class you've got base class and derived class or you've got superclass and subclass。

Sure， whatever people want to call it here but we love our names for things here so let's go add another header here。

 we'll call this one square squares or rectangles right so we're going to include rectangle do H here over class or square。

No parentheses there， private section， a public section。

Now square doesn't need in any extra attributes right because we already have width。

 we already have height。Nothing new square is going to add here for us。

 but what's going to change is our constructor。we don't need a width and a height， right。

 we just need our width。or length and width for whatever we call them here， so we just have a width。

 right you give me the width of your rectangle。Okay。Now。

 what we're not doing yet is we haven't pulled the oh I'm sorry we have to inherit it here。

 So in the parentheses here， now we say we're a rectangle or no colon。

Rectangle there we go never remember the syntax there we go。

 So we use this coal in to say hey I'm going to inherit from this class I am a one of these a square is a rectangle here and now it's warning us there's no default constructor for rectangle we can't create a rectangle。

Without giving it some arguments here， so we have to say coal in and we say base width and width。

 I think， the base the rectangle square。Rectangle。With the问，O。

Sax is always weird so say hey my constructor takes this one here when my constructor gets called call my parent classes。

 my base classes， my super classes constructor and for its length of width give it my width。Here。

We're want to do this thing with this value instead。

 so you can create a square with a single value for width and we just pass width for both of those。

Okay， the next thing we need to do is we have to change the behavior we need to do something special here because。

My rectangle class has a set width and set height。If you are able to set the width of a square and not set the height of a square。

 you're no longer a square， we've done a bad thing。

One of those ideas with object related programming is we've encapsulated all of our details together and we can protect the integrity of our class we don't let people do bad things to our class if a square says you can't have a different width than height。

 don't let them make them to be different so to do that we just override the behavior we're going to add another function here or set width here that matches our parent class here that takes an in for width。

And we'll have avo for set height。Clear and in for height。

So by having our own functions when this one gets called it'll use our version here Well what do we ought to do I want to call my parent classes version here so we'll call is it rectangle oh a super。

Oh okay， I have to go， I guess we can open up the Zybos right， is that okay？



![](img/67b299d44f971e497bba75eb16b39af6_82.png)

Because I don't remember off the top of my head。Go to inheritance and look at that。嗯。Sh。Yes。

 so we need to override it。So we're going to override its behavior here by adding in this functionality here Okay。

 so yeah superclass colon colon so you get that scope here so it be。



![](img/67b299d44f971e497bba75eb16b39af6_84.png)

Rectangle colon， colon set height given the width。And rectangle colon。

 colon set width give the width， so if you set one， I'll set both。Using my parent class feature。

And if you want to set the other one， I'll just repeat it again here， but now for hike， sure。

So we still have the functions， but we've changed the behavior to make sure that we stay square and if you want to change one I'm going to change both。

 go to my parent class， do this thing， go to my parent class do this thing。



![](img/67b299d44f971e497bba75eb16b39af6_86.png)

Okay， so we've marked this as doing， hey， we're going to make sure we take care of that。

Now that's good， I think what it takes care of it here。So that one。



![](img/67b299d44f971e497bba75eb16b39af6_88.png)

Okay。So now we can be a square here， so let's go make some squares here， so let's go include。Square。

Swear。Scrd on H。Okay。😊，And we can even ask the user if we don't care to。

 they don't particularly care to， so but we could if we wanted square square， small square。

And then we'll say， hey， this one is I don't know five。And then a rectangle。Large rectangle。

 I don't know is's 10 by 20 or something here。And it'd be nice if I could go in。

Get these values out right and they get the area of these things out with another function right。

 if I can have here's a void aid。I don't know print rectangle details or something here that takes a rectangle reference that one here rectangle。

S。Right now we to settings see out。Area and rectangle area。And an end line and the sea out perimeter。

Rmeter。Rectangled， I get perimeter。And an then line。

 so we can go and print our rectangle details for the large rectangle。是。

And if we got to print our rectangle details for the small square。It doesn't work， and now we're sad。

Because small square is not a rectangle。Does doesn't work for us。不是。Is a rectangle。

squares our rectangles， this should work for us， so now we get to do some fun things here。



![](img/67b299d44f971e497bba75eb16b39af6_90.png)

So instead of taking a rectangled reference， let me go make sure I'm doing this right here。

 we do our polymorphism， there we go。So you get compile time polymorphism or run time polymorphism。

 This is the really fun one here。 So at run time。We're going to figure out which is the right version to use。

 not when we can get compiled， which is really neat， so when we override things。

 we can do fun behavior here。So we say if we use pointers here。We can go and say。

 I'm going to give you a pointer to this particular thing， or is it our pointer？

So you take a business pointer。They can take a business or a restaurant restaurants are businesses here is just a special type thats the section we skipped up above so if I take a pointer to a rectangle here and then this is what arrow get area now and arrow get Dmeter now。



![](img/67b299d44f971e497bba75eb16b39af6_92.png)

Now， again， these aren't pointers right now， so I need to say， hey， small square。Scrt pointer。

 small square equal to new small square。New square given that and then rectangle pointer。

 large rectangle equal the new rectangle right so we're using that new syntax here。

Now we can pass small square and large rectangle as pointers， no， it's still not。



![](img/67b299d44f971e497bba75eb16b39af6_94.png)

Giving me the pointer here to de referenceference， no， I should take a pointer。If you it wrong。

 business pointer。Win your get description。

![](img/67b299d44f971e497bba75eb16b39af6_96.png)

是。Do that right， said why is it being cranky here， small square？

I shouldn't be conversion inaccessible no。Some should work。Persion not allowed。Syntax error。

Thats a weird error。But inaccessible。Conversion from square recangle exists， but it's inaccessible。

Version to inaccessible base class rectangles not allowed。



![](img/67b299d44f971e497bba75eb16b39af6_98.png)

What do me do wrong here。是。I have to go look at their example again。Business oh。

 public we missed the public keywords here， so in rectangle， you have to say public rectangle。

 is that it？

![](img/67b299d44f971e497bba75eb16b39af6_100.png)

![](img/67b299d44f971e497bba75eb16b39af6_101.png)

No。What do we miss class restaurant public rectangle？



![](img/67b299d44f971e497bba75eb16b39af6_103.png)

business oh no not here， that's why this one up here。Now， is that happier？

Yeah okay now it's happier so we missed the piece saying hey we're the public everything of rectangle rather than just the rectangle I don't know why that's so important but sure。

Now this work's going run really。Back to the semicolon， where am I missing a semicolon？

At the end of our class。Really？Oh， I did have one here。 Wow， friends。

 I don't remember anything any more。Definitely need more coffee。But now we get our rectangle。Yay。

 so we get squares。There is 25， right， five squared perimeter 20，5 times four。Rectangle。

Area 200 perimeter looks good。If we use pointers， this works， this is polymorphism。

 it's treating something as another type right where you to say you can treat a subclass as its parent class type because it has all the same functions。

 it has a get area it has a gi peri， it has those functions here。



![](img/67b299d44f971e497bba75eb16b39af6_105.png)

No。What we need to do。Is add in a keyword， so we're missing a little piece here this is。

's base class that was in the next section that's right so we have to add in the keyword with this virtual keyword here so when we create our class here。

We're going to say hey， this is a virtual function， which means I'm planning to override it。

 I wanted to be able to be overridden here so when we do one of these things here and we go let's go you know just for fun we'd say rectangle dot set width or height I don't know to one。



![](img/67b299d44f971e497bba75eb16b39af6_107.png)

Just as screw with these shapes here if we set it to one。



![](img/67b299d44f971e497bba75eb16b39af6_109.png)

Here。I get 42。And 12。

![](img/67b299d44f971e497bba75eb16b39af6_111.png)

Well， 42 makes sense， right because we were a 10 by 20 or a1 by 20。



![](img/67b299d44f971e497bba75eb16b39af6_113.png)

So that one makes sense right where did my output and there's the output window right。

 but there is five， but I set it to one， it should have set both， but it didn't。

So we're getting polymorphic behavior。

![](img/67b299d44f971e497bba75eb16b39af6_115.png)

Except for those functions， right what I called set width now it didn't do what it expected it to do because it ran the rectangle version here。

So I'm going to put a break point in and if we run in the de row we're going to see uses the rectangle version。

 so if I step into we get this is the set height for rectangle。Right。

Even though are this here on this one is the rectangle。

 so that's good So we're setting it for rectangle and then printing the details。

 go to the next one right now for the square let's step into when I step into rectangle set height。

 I still get。The rectangle version。Right，ll give that in a second， okay now I see I' five by five。

But I'm about to change just one of them here， the height。And now no longer swear。

 bad things happened。Because we use the rectangle version， we said hey， this is a rectangle。

 so we got the rectangle version if we add that keyword here， we have the virtual keyword here。

We'll say， hey， I'm planning to override this at some point。

I want this class to be able to be inherited from， and I want these things to change。

Right so we have to add a keyword here then in the square version here we have to add the override keyword and say hey。

 do we not in override shoot wait I thought we did。



![](img/67b299d44f971e497bba75eb16b39af6_117.png)

Oh goodness， do we not？We had it at the end。

![](img/67b299d44f971e497bba75eb16b39af6_119.png)

I know we add one at the start and one at the end here sure over'ride but at the end of the function was。

Reasons， so now we're going say， okay， I want to override my parent class's virtual function here。

And if we don't have that， it should yell at us right if I remember right。

 so if we don't have that one here， now was going to yell at us and say， hey。

You'd said this is override， but it's not overriding something， something didn't match here。

 you have to have it be declared virtual so that you can override it so they kind of these go in pairs here。

I also put virtual back no overr works。Now what happens is we get polymorphic magic。

So not only can we treat this class as a rectangle here， but at runtime。

 let's go over the rectangle one， let's go back to this one here。

 so at runtime while the program's running， I've said hey， this is a rectangle pointer。

 call set height， but when I step in now I get square set height。

Because we mark that as a virtual function that's being overwrittendden， while it's running。

 C++ says， oh， go do the thing that you actually are。Because it knows it's a square pointer。

 but it happens to fit in a rectangle pointer shape because it is a rectangle。

But now we're going to get the correct behavior and we turn we'll keep ourselves square shaped here now my height and width are both one as we changed one of them right and now my areaan perimeter should all be pretty happy here。



![](img/67b299d44f971e497bba75eb16b39af6_121.png)

Areas one and perimeter four。Pretty cool magic so that's polymorphism feels like a lot of magic but it only works with pointers we don't get this behavior for just using references so this is one of the reasons why we use pointers because we want this gl polymorphic behavior where I'm going to define it once and if you want to go change it go for it make it special and then I'll do the special thing at runtime right I can treat them all as rectangles call the functions of existing rectangle the wallet it's running it'll go do your special thing。



![](img/67b299d44f971e497bba75eb16b39af6_123.png)

Right without that life gets a lot harder and then we'll see this works really well when we get into the next advanced topic we start talking about containers and our ADTs and all sorts of fun things here so this is a core functionality here where we get the correct version。

And we're looking for because we're using pointers。all thanks to that magic， which is pretty cool。



![](img/67b299d44f971e497bba75eb16b39af6_125.png)

All right， I think that's probably pretty good for now。

 let's see how far else do we get here with these？Yeah， so we didn't get to abstract。

 we'll talk about abstract on Thursday。One thing I want to caution you on is once we've done inheritance。

 for some reason， y'all like to think inheritance is the only tool you have and that everything should be inheritance and that's definitely not the case。

 right？Okay， whent we do like a little example with a grade book？

A grade book is not a grade and a grade is not a grade book。

 but a grade book has a lot of grades right so there an is a if it actually is one of those things。

 otherwise it's just a has a， my gradebook will have a lot of grades。There's no inheritance。

 you don't need inheritance there。Because they're different concepts but if you think of like hierarchies like the Kingdom Finlum class Order family genina species of biology。

 just still in my head 20 years later because I don't know why， but sure， right all mammals right。

That's the high level， that's our border。Kingdom I forget whatever it is Kingdom mamalia that sounds right right we all share common traits。

 but then we what it makes us special right cats are not humans。

're both mammals right so that could be an isA relationship whatever is shared is the isA and then you make those special subclasses what makes us different here so there's lots of things you can use inheritance for but it's not the only tool you have okay I'm to talk more about that and then we'll look at UML is a great way to draw pictures of these things here having a picture really is worth a thousand words when you're collaborating when you're just getting your ideas now we can draw a nice little picture or something we can tackle that on Thursday and that sound good。

Right， the next yeah， so in the main file， I've seen you include the square file header file。



![](img/67b299d44f971e497bba75eb16b39af6_127.png)

Yep， so the same idea because square。Imports rectangle or includes rectangle it's doing that for me already yep so it essentially when you include it in H it copy pastes it so it's saying what what is in that H file put right here and one of the things that has is it include for the rectangle so it said oh now copy paste rectangle so you get this it's messy but it works well for us。

All right， we' going to talk about the last project here or I'm say the next project here。

 so we'll go。

![](img/67b299d44f971e497bba75eb16b39af6_129.png)

Project one。嗯。one。Heritance and polymorphism， look at that it even knows how cool is that？

So two weeks from today，  Three， 30 pm。Goodness， why can you not figure out what I mean？

People say like computers are going to take over the world。

 and I can't get a date time picker to understand what 330 PMm is。

I don't know I just don't buy it yet that's okay so we'll call this one probably 15 points we' got more things we're going to do here with this one I'm going to start going over it at 330。

Right the first thing in class。Itd probably take me more than half an hour to solve this one probably like 41 minutes for this one it's a little bit bigger but like once I start over with the solution I can't take it so please submit the URL of your。

Project folder。He in your repository。Okay， and we're going to go。

 let me go shamelessly copy paste here real quick andd like to canvas other classes。No。

 what am I doing here this one？Here we go。Yeah。😊，即。

So we're just pretending here we're going to build some classes for our game so and also add your self assessment use the rubric score yourself so we're going to write our classes and then we're going to also test this one as we go I didn't show you tests yet I got to show you that on Thursday remind me to show you the testing on Thursday some classes and I can't where did my cursor go。

That's really weird I lost theor cursor in the box Canvas is weird here okay。删到。Is it。

 you don't see on my laptop。 That's crazy。Wow， I've never seen that before right we were doing this in Python so。

Version is a little different here just our terms of this。

This is going to be annoying that's okays strange position Okay。

 so we're building out the classes for a game here。

 but we're not actually writing the game itself right when we you're working on large software projects you break things up into pieces so all of that you're tasked with for this exercise is right in the classes here。

嗯。Move tech hour so we're going to write a couple of classes for our game here and we're going to use inheritance for these。

Power points， there we go。Can I just fix some of these up here， sorry。

 we use snake casing instead of camel casing。Okay。All right。

 so four classes for our pretend game the first class here is units so everything will be a unit we're going to inherit from unit that's our base class everything is a unit here so units have a attack power as an integer they have hit points oh my goodness。

 I can't spell points here。Hit points， nope no print。

 hit points as an integer when this changes we want to make sure it stays between zero and max so you can't go less than zero for your hit points。

 you can't go above the max with your hit points。This is probably not something we're setting directly it's probably there's going to be another function that changes it and that one keeps it within balance here we'll have a range we're going to default our range to square root of2 so that's actually probably a double here then right if we've got the square root of  two probably not an integer my mistake here and then we'reagining we're playing the scan on some sort of two dimensional grid so you've got an x position you have a Y position if it was actually in space you'd have a Z but that's just a lot of work here I don't understand how to do distances in 3D。

That's okay we could look it up but we don't need to here and then we're going to have a a team so you're going to be out of a given team here so that's just a string value here and then we'll have an is alive。

This is an attribute， it could even be a function if you're alive or not I don't know if you need to keep it as an attribute that's just a booleing value of yes you have hit points so if you have zero hit points you're not alive if you have hit points you are alive。

Here， and then we're going to have some functions so you can attack target here now this needs to be a pointer right a unit pointer target。

This way if it's a pointer， polymorphism will work for us if we're using pointers so magic will happen here if we're using pointers so we can attack a given target so you have to find out if that unit is within range。

 I said triangle theory I guess this is the distance between two points right distance。

Between two points right here， x different squared plus y different squared is the total distance squared。

Right make a triangle lot of them okay and then see if you your team is someone that should attack that target so the us team fights the them team and the chaotic team right so we've got three different teams either us them are chaotic。

Team them fights us and chaotic and then team chaotic just fights everybody。

 they're nobody's friend here because they're just sad and lonely。嗯。Okay。So。

If they're within range and they're not your team and also can' how we wanted to figure that out here right a couple things we're checking here we'll go attack them when you attack you reduce their hit points by your attack power right I guess that should be。

Let me go grab that here。So that's what attackT does。Right when unifieds attacks you when it's。Tack。

Reduce the target hit points by the attacker's attack power， right？

Then we also have a move function so move we'll move along our X Y coordinates here right and you might need some arguments here。

 you might not need some arguments here， we've got lots of ways we can go about it here。

So attack should definitely be a virtual function here virtual function here move will be better if you make yeah should be virtual again there's some ways to go about here but whichever option you want to go with is fine right and we have infantry right so infantry is a unit right extends inherits from。

Extends unit it has an attack power of5 so all infantry have a set attack power they all have a set hit points here an infantry move。

 they can move either x or y five units or less so positive x positive negative x positive Y negative y as long as it's five or less you can move that far right they move along are two dimensional space but only x isn't only y's so they're kind of like roots right they can't go in diagonals here okay and then we have an artillery class extends unit。

Here they have a bigger range that ranges1 to attack power tank。

 but they only have one hit point and they only move one x and y at a time， they move slow。

 but they have a longer range they can attack and have Calvary， which extend unit。Here。

 range is five， attack cars5， hit points is 10， and they move 10 at a time here。Okay。

 then the last one here is， captain extends。The infantry so captain is an infantry Inry is a unit right so you can have this multiple levels of inheritance as we go they have an attack power。

 they have hit points。 but what's different about them is their attack function rallies a friendly unit which restores all their hit points。

 So if it's a friendly unit so us will rally us， them will rally them。

There just won't be any chaotics because they hate everybody so we just don't know if they're chaotic here you just restore all their hit points like。

 hey， I'm here to help I'm the captain and everyone's like， yeahy。

 I feel better now I can keep fighting。Okay， so we're just writing the classes and the unit tests so i'll show you unit tests on Thursday。

 so unit testing is a better way of not having to write a main function and look at our output。

 so I'll spend some time doing that on Thursday as well okay。All right。

 I'll starting to run over a little bit here so we got lab tonight we'll practice lab on inheritance and。

Also finish up last weeks lab if you haven't finished that yet， we can go from there， okay？



![](img/67b299d44f971e497bba75eb16b39af6_131.png)

Thanks folks， I'll see you in a little while。