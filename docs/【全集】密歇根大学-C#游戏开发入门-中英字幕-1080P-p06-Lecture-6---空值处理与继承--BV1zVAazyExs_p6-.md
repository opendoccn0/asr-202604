# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p06-Lecture-6---空值处理与继承--BV1zVAazyExs_p6-

![](img/6fd630df18ef8be921ebbea0afd081fa_0.png)

All right， happy Thursday again。We've got a fun filled night tonight， no new project， right。

 hopefully had a chance to start working on Yatzi。Lot of fun。

 just a couple notes from talking to a couple of you。

 it does not need to look exactly like the website。



![](img/6fd630df18ef8be921ebbea0afd081fa_2.png)

Okay， that is one UI。It's not the only one， so let me show you what mine looks like。



![](img/6fd630df18ef8be921ebbea0afd081fa_4.png)

It doesn't have to look your mine either。 This is just an idea here， if you want ideas。系。

So this is one I built last time around。I am not a UI designer， please don't laugh at me。

It's functional。 Okay， it's all wing it is functional。This is what I got。I got numbers。

 I got checkboxes， I got buttons。那是。This is perfectly fine， I would get myself 100%， of course。

If you's this prettier， even better， go for it， you can make it look pretty。

 you don't have to make it look pretty though。Okay， so as much fun as you want to have with it。

 go for it。So I liked having just one set of scores showing at a time rather than the columns。

I thought that was easier and this way you can really have like n number of players。

Right so if I wanted to have five different players。

 I would need a way to start with five players again。

 but you know the next FU score goes to the next player and we can just keep on recycling player。

 player， player player you know put a bunch players in a list and now I can go for a number of players if I want。

Ytse actually gets really boring when I play with all of my kids。 the little guy doesn't play。

 But you know， if there's seven of us are playing， you spend a lot of time just sitting around waiting unless you have lots of dice。

 and I happen to have lots of dice because I play D And D。 So we can all be playing at the same time。

 And then it's not really as much fun because it feels like you're just playing against yourself。

 So there's like a sweet spot in there。 Probably like， you know，3 to four people。

 It's pretty good for yatzi。😊，Okay， again you don't need the bonuses' that's more stuff than we need to do if you want to do it。

 go for it， the hard part should not be figuring out how to score this stuff go the chat bot。

RightThat's perfectly fine。 Just like your source right， drop in a code comment and be like。

 hey Chay BT， I asked how do I find a full whatever， you know， come up with something like that。

 That's okay。

![](img/6fd630df18ef8be921ebbea0afd081fa_6.png)

You're still going to have to wire it up for the UI anyway。All right。

 so if you look at the scorecard here。The rubric， That that's what it's called the rubric。

 I was just Beatzi's core card。 Thats what I was thinking here。 right。

 We've got classes for the business logic that the UI interacts with。

 So if the game should be playable， any U I I want。 I could build a Web app。

 I could build a mobile app。 I could build a console based app。

 I could build a graphical user interface app。 Gooy is a fun word to say right， build a gooy app。😊。

Sure， it's the exact same class。 It doesn't care what's calling it。

 And you can do all of those in C sharpp because Microsoft is fun like that。

 right we could build a new Maui to make it a mobile app。 We could build it web app。

 I wish we have time to do Web apps。 there's a whole other class for apps。

 so we don't do Web apps here。That sort of thing。 And then like it actually doing the right thing here is only five points out of the 20。

 and then we're going to unit test it because you probably got this stuff from chatbot。

It will make stuff up all the time。 right， The large English models are designed to be prose machines。

 They're designed to imitate what it thinks is。What it looks like an answer。It's really bad at math。

 and it will like ask it to like check its own math and it'll give you this whole proof of y 7 plus2 is4。

it's pretty good up to like three digit numbers after that because it just looks like answers。

 it just starts making crap up， which is fun like that。

 So we're going to write the unit test and say okay， if I have a 1，2，3。

4 and 5 on my dice and maybe mix up the order a little bit here just for fun like a2，3，1，5，4 right。

 I that a full is that a large straight。And we can test that sort of thing。

So I'm going to write the unit test for it for five more points， okay。

This shouldn't take more than like 10 hours or so， right， idealally。

 you're spending two hours outside of class for every hour in class。 this is three credits。

 so it's like six hours a week worth of homework。Right includingncluding your reading and your studying and the quizzes。

 which I did post early。 So the quiz for tonight and yes last week， I posted already。

 is's due next week。So hopefully I'll stay on track with that here and keep the quizzes going。嗯。Yeah。

 does that make sense。 Quesions about this， Weve feel okay so far。 Again， if it。

 if it's taken more than 10 hours， please。if you feel like it's gonna take you more than 10。

 like reach out to me， you know， halfway through even less than that。

 So I generally ask you to bang your head against the wall for a good hour before you come and ask for help。

 like if you get stuck in something after that， you're just gonna feel bad about yourself if you're gonna feel bad not me you're gonna feel bad about C sharp and we want none with that Elmo says wants to check it on you see how you're doing the whole se street gangs there for your mental health plus we got the caps program like actual professionals not Elmo and puppets。

 although puppet therapy might be good for some of us。I don't mean to make light it I apologize。

 that's a serious topic。Sorry。Okay， new stuff。こ。

![](img/6fd630df18ef8be921ebbea0afd081fa_8.png)

Let me pull a visual studio， Ill close that。It this open new thing。 So this is going to be。



![](img/6fd630df18ef8be921ebbea0afd081fa_10.png)

What week are we in here？This week five， four。4 week 5。Can't count。What。Theorists。



![](img/6fd630df18ef8be921ebbea0afd081fa_12.png)

Yeah， week four， okay， week four。Make a project for week four。Should we do a graphical app。

 let's do another graphic app， why not？For more object oriented。Orient。

That's probably spell close to right。It I got to grab the book real quick because I want to make sure we're sort of following along of those chapters。

嗯。Let didn't put it in here。

![](img/6fd630df18ef8be921ebbea0afd081fa_14.png)

Yes， so we made it through properties or so right， we didn't get too static or no references or anything。

Did properties。です。Like computed things or。We do properties。If we not do properties。

 how far do we get？何でか。Information hiding properties， okay。

 you got these like expression backed properties， right？

So you could have something that looked like a property for area， but it was not readable。

 you can make private values if you want this area。Okay， a couple of people are shaking their heads。

 we're good。All right， so static things here。Works the same way it did in C++。

 so static things belong at the class level and defined once for the class。

 and they're shared among all instances of the class。



![](img/6fd630df18ef8be921ebbea0afd081fa_16.png)

If you wanted。 So if we wanted to write a， let's do a new class in here。 So for the project。

 I'm going go add a new class。Everyone loves the student class， right， it's relatable。

 you like to use examples that are relatable， right？So class for student， So properties of student。

 things attributes that you students have， right， you probably have an in as an ID number。

We can do get and sets， probably a private set on that right。

 I don't think you ever really change your ID number once you get assigned one。

We probably have a string for name over us。Trink for name with a get。 Now， that one is changeable。

 right？没。Ex。I'm confused。 I think it just needs a second。He's probably confused。はい。So ID number。

 we get name， what of the things do we know about student？Do you like an address？Maybe phone number。

 yeah， so stream floor。哦了。我没。gets and sets Str for。你没有。Yeah， that's fun。So if your ID D number is。

Not set here， but we want to like have some sort of way to track I D numbers among students。

 so you don't get the same one。 We could have a static。

Attribute for ID number that gets incremented every time we make a new student in memory。

That's a pretty common thing we can have a static。This is our what our next ID number， Oh， in， sorry。

 end。Next ID number。Wed probably start that off at one or so， right。

 there's probably no student zero or maybe you know。

 because you all get seven digit numbers or something。You can throw it underscore here。

Digit separators are amazing。So when we make a new student。I all right。

 that's going to bother me here。 Is it Viity just being dumb， I's just being dumb。Right。It is， okay。

Nope， I was wait for a second。Maybe they'll figure it out here。

So you to make a constructor for students。You probably need a string for name， no。For name。

Coming you string for your phone， Str for your email。

And maybe we could default those to nothing because if we don't know otherwise。

 right because everyone loves having blank data in your database。No set name is name， phone is phone。

 email is email， and then your ID number be equal to the next ID number， plus plus。

It's just fun to do it all online， right， take the number and then add one to it。

 take the number and add one to it。Each student will have a attribute of the ID number。

That's what it's missing。Is this a private ID number？Is that happy now。Now， why is it upset？

That's going to drive me crazy。Acccess must be more restrictive than the property or index or studently。

Private。Public。啊。You have to。I got it， I got it， so by default。

We're getting things that are not public。It have to specify its public here。

Then we can have our private set。So we can make students right so if I wanted to have a button in my form。

 those we love buttons。That button。And。We added maybe a text box。Text box， there we go。And a label。

We'll say name here。It doesn't even have to line up。 that's okay。 So when you click the button。

 we'll do something here， So let's make a student。 So maybe my form here then might have a list of students。

 I might have a list of type student。All my students， look at that， great suggestion。

I take a students， and I can add。A new instance of the student class， given now I need a name。

 well name should be my name text box， which I forgot to name here， so go back and give this a name。

This is the name text box。Fox。Name text box， where is he？Name text box， dot text。

We added the student to the list。And then maybe we want to spit out a bunch of stuff about students on my right。

 so this will be， you can call this like a student。studentent。Now。

 don we have blanks so far for phone number and email address， we can come back to those later。

 right？Maybe we'll set up a label。Let's do order。Label。And we'll call this students。

Here's our student label。label。Okay， so we have the student label， so I want to click add student。

We'll make a student。Given the name， add it to the list here。

 probably want to clear out that text box so you can't like click three times and add a bunch of Erics or like if your mouse or your cat steps on your mouse。

 it's the wrong animal， and it doesn't add a bunch here， so I'll take my name text box。

Dot text and set it empty。There we go。 We could do that。 And we could even check in here。 right， Hey。

 if my。Name text box。Thatt text does not equal。Bring that empty。If it's not empty。

 let's go do this stuff right if it is empty， I just ignore your click。

Because I'm not going to add a no named student that doesn't make a whole lot of sense here。

We can add some sanity checks if you want and blank it out here， and we'll take the students。

Label and we'll set the text right to something。 I think it started off as students， right。

 so students。And then we want to add in an environment， new line。That's the fun way to do this。

 right， and we probably only need to change that label if something happens too， and we can say for。

Student student， student or in students serial in students。And do a little loop for each。

We can take our student label。That text， and we want to append to it。The student。Plus。

 the environment new line。Take the student as the string， append it in。

So she's going to add a bunch of students。here's test， oh wait。We get garbage here。 right。

 This is it doesn't know how to represent a student as text yet。

 And we don't have a two string method。 So we could write a two string method Con student class。

So public string。Two string。At the overide override。Strering two string。 Eventually。

 we need to return a string so we can return our。Formentted string as。Name。Or what ID number？

D number。Cohen name。I don't know， we don't have phone email anyway， but we could eventually write。

So phone represent a student。Now here I get the ID number in their name。

Now when we have something here， we see test， we get student 1 million， test2， student 1 million1。

 test 3。有。I should have hooked that up so I can hit the anarch on here。 That'd be nicer right。

We could do that。I think we did that2， two weeks ago。 we did UI stuff。

 I'd have to go Google it again because I don't remember， but that's okay。

 So this seem to make sense。 We just keep on going。 So that's a static。Attribute of the class。

I know every time I hit run， it's going to start back in a million。

 So this is not really how we do it with a database and we'll get to database work in a couple more weeks where we'll actually store this stuff in a database。

 which is the right place to store these sorts of things。 but we could have static class attributes。

 They're useful things like this。 things that belong once to the class。For it。

 not every single instance。 So you knew a couple fun things with it， too。

 with these static attributes。

![](img/6fd630df18ef8be921ebbea0afd081fa_18.png)

All right， so static。I'm sorry。

![](img/6fd630df18ef8be921ebbea0afd081fa_20.png)

Our plus plus here， so we're saying use the number and then plus plus add one to it。

So we're like grabbing the number and updating all in one with this little plus plus thing。

It's one of the fun uses of this without having to update it separately。



![](img/6fd630df18ef8be921ebbea0afd081fa_22.png)

All right， so static。points sure。Other cool things you can do is static if your methods don't need access to your attributes。



![](img/6fd630df18ef8be921ebbea0afd081fa_24.png)

Here， no。De dependspends on what we're just like the math library。

Like math dot power or something your math dot cosine。

It doesn't need an instance of math to figure out the cosine of an angle。

RightYou don't need to have a new math around。 So that's the other thing we can do。

 We can have static methods。That just do something in a library。

 we don't need to have an instance of know student probably doesn't make a lot of sense for this。

 but other examples their math libraries is a really good one right dont you don't need the instance to do any of these functions so depending on the codebra writing we could write static functions。

And it'll actually suggest it to you if you're not using any of the attributes in a function。

 itll suggest you can make it static。 It's one of the nice helpful things it suggests sometimes。嗯。

Yeah， students's not a great one。Here hand like a public。It。Charge tuition。When I return。

Was it 675 a credit or something for credit？Some of the ridiculous right。

 so we can charge a bunch per credit。 It doesn't need an instance of student。

 It doesn't matter which student you are。嗯。Technically， this this is true right。

 but then you get charged extra for upper level classes because we have the tuition extras because。

They wanted to advertise one flat rate， but it's not actually one flat rate。Right。

So there's a bit of more interesting stuff that goes into it， but essentially it's the same thing。

 and I is it suggesting no？There it goes。Mix static， like， we this could be static。

It's suggesting we could do。Because it doesn't use your attributes as a student。

 so let' could be a static method here。I is the same。



![](img/6fd630df18ef8be921ebbea0afd081fa_26.png)

Technically the same。We would add in the extras after， of course。All right。Noll reference stuff。

KNolls are the vein of our existence， right because they crash our programs when you try and do stuff onnolls。

 right， So if we weren't careful here。

![](img/6fd630df18ef8be921ebbea0afd081fa_28.png)

We said that's our form class here。This is technically a little bit ugly and initializing a value here where we're declaring it。

 it's not super proper， it'd be better to put this in the constructor because the construct's job is to give your attributes values。

 right？This is the construct's job。But if we forget to do this。

If you forget to give an attribute values here， and come this out。

Let we go to use our student class here。Now it crashes。

Object reference not set to an instance of an object。These are no fun here。

Stuff could be known if we're not careful。

![](img/6fd630df18ef8be921ebbea0afd081fa_30.png)

So some of the cool things we can do is we can check for null before we do something because we don't want to crash here so and depending on our code。

 we can do all sorts of fun things， but we can say hey students， question mark dot。



![](img/6fd630df18ef8be921ebbea0afd081fa_32.png)

Add， so the question mark here says if it's not null， keep on going。If it is null。

 please stop so it won't crash here。哎，是否法言。Oh okay， that's crashing my for each loop。

 but the ad line doesn't crash， I think my  forage loop crashes because this one's null。

We could add one more check。If。Students is not know。

 look at that even suggesting if students is not null。I love it。😊，I cut I cut。P。

Now we can get it to not crash on us， right？So it just does nothing here。Probably not very useful。

 right？But when you're working with objects and they're coming from other places。

 if you're not responsible for this student's argument here， we might have another class like， hey。

 I might have a class for class and that class might have a list of students。

Because then I know who I'm teaching， maybe that class isn't giving me back a list。

 maybe it's returning null because you can do fun stuff like that right So if you have another class here。

Maybe we call it section section， I think makes more sense， right？So section is going to have a。

List of type students。Students。It'll have a I don't know， string for the instructor。

It'll have a string for。Course code。Get some sets， yeah， get some sets。No。

Getits on lists are a little bit。Weird， right we were passing lists around or vectors around you're probably more familiar with vectors。

 you got to be careful because they're modifiable。 So if we make this a public gi。People will。

Be able to change the contents of the list。 Just like you could change the contents of a vector。

 They can't reassign it somewhere， but they can go and take students out， add students in。

 do all sorts of funny things。 So if I want， if I make it a public hit。

 I have to be a little bit careful。 And I probably don't want that to be a public set either。

 make that private。Right。So we can have students， instructor， of course code。

 so then to make a section， you probably need to tell it a string for instructor。

And a string for course code。So we can say the instructor。Is the instructor。

Now let's capitalize instructor。 There we go， my property instructor。

And the course code equals the course code， and then I'll say my students equals a new list of student。

 it's empty for now。Maybe in here we get out the method for a students。I love it。

 keep suggesting things for me。And maybe if student is not null。Let's go add the students。

Because anytime we're taking something that's the reference type。Which is。

Everything but our primitives。 So basically， everything with the capital letter。

 This is all of our classes。 So ins and doubles and floats and jars。Are considered primitives。

They just here's your value here， anything that's a capitalize out of these classes here are going to be reference types。

So what you passed is the memory address， where does this thing live in memory and we don't have to make copies of things all the time。

A memory address could be known。 I could give you nothing。

So we can check for that and say he if you gave me nothing here。Don't do anything。

 otherwise go add it， because otherwise I would add a bunch of holess and that's no fun。

So we can add student here。Let's see。 So within then yeah， public gi。 So then our form。

 then maybe instead of having a list of students， maybe it now has a course or a section。Right。

 so we have a section。No？Section section。And then in our constructor。

 we can say section equals a new section。Given what is it。That's me and the CIS 297。

So when you want to add a student then， instead of adding it to our own list here。

 we can add it to the section。had student。Make a new student here。And then if my section is not null。

We'm going to go through for each section students。That came out weird。

 that should have been lowercase。Uppercase。And fix that one。I shouldn't use the rename。

 have you seen the rename， you've seen that right？You can right click can say rename。

 and they it'll rename it everywhere。In all the places and across your solution。

That's a great shortcut。So I can get these list of students out here。

But because this has the public hit， If I wanted to screw around with this list here。

 I can go do funny things to the list。And go add more students or remove students。

 or you might not want that to happen， so this might not make sense to be a property here。Right。

You could instead。Write a method for this。Right。Or I think， I think we can specify。

 We can specify the gi in here， right。 We can do git。What is that weird syntax we can specify？

I have to go copy it from last time I always forget。Let me just get rid of that。Let's do。

Primary list of students。And then we can add a method public list of type student。Get students。

And we can assure my students do， you know students。呃。Here's my copy。Oh。Student start。

Where are this here， I've got one of these will give me a copy。There's too many options here。No。

Wheres it here。We missing copy？て？I don't think。I don't want to copy to a new list。



![](img/6fd630df18ef8be921ebbea0afd081fa_34.png)

それでは？ありがいます。I'll just Google it here。And'm not a list clone。Really， that's gross。Okay。

 I guess we do copy too。None of those are fun。

![](img/6fd630df18ef8be921ebbea0afd081fa_36.png)

New list。 Oh， here we go。 Is this a new。List of type students。Here。

So we should have an override in here。It takes a collection of students。That's what we want。

 so the list class has a way to copy from another list。

That's what we want to do so I can give it my students list year。

So this will make a new list given the old list。So now if they try and modify it。

 they're not going to change my list， only the section class can change the section the list to students。

If that's what our code should do to make sure that when I give people this list to students they can't change it。

 we can protect it。That's one of the goals you want to make sure we're protecting our attributes。

Who knows what someone's going to do once they get the list because they have full access to add and remove things if we give them the original list？

If that works， if that makes sense for us， we do it and it's not students here now get students。

That should have been uppercase， the right rename although that gets do。

The naming convention gets weird sometimes。So now we should go to go and add students。Test。Ts 2。

 test 3。It doesn't really look any different than before。

 but now the section class has the list of students。可以。But again。

 we might run into null issues if we screwed this one up here。And。Get students returns null。Well。

 now I might not be able to loop over anything so if we just go and cheat here。

Let me comment this out for a second and return noll。This is valid code， not good code。

 valid code it compiles。But when you expect to get something back and you give someone a null。

 you've done a weird thing， right？It's probably no good。

And now we crash because get students returns to allll。And we're sad。So。We couldn， if we wanted them。

 have to null check everything。And before anytime we get back a reference site， we can check， hey。

 if my section gets students。Is not equal to null， then go do some code。嗯。

And now I feel that because I have get students twice and so maybe I have our students。

And this is where var comes in handy。Because I don't care what the type is。Right。Im going to say。

 hey， whatever type I get back from my method here， save it， and I don't have to type it out。

And it knows what type it is， because when you wrote the method， you said I returned this type。

 the compiler knows。We don't have to write it down。

This's why people like the not strongly type languages。

Because the clientr usually knows what type it is， your client is a lot smarter than we are。

So we can do null checks if we want。Then we're back to where we were。You won't crash on us。

Probably would want to have some sort of error message or you know。Hey。

 something unexpected has happened， go to contact your system administrator。

The course says admin doesn't care。Which is。ItTs me crazy。 The E dot。

 it's just and the Alexa system that Amazon has they're this huge company。

 and I guess it makes sense they don't want people calling when they're Edot， you know。

 their grandma can't work the E dot。 but when I can't work the E dot， it's got to be a bug。

When grandma can't work with the Ecuadt， she's just not doing it right， obviously。But they're like。

 hey， if you're experiencing problems， go give feedback in the Alexa app。Feedback is not help。

I'm sure that feedback goes into an empty bucket somewhere that the little round filing can that people keep under their desk。

Okay。So we can null check。

![](img/6fd630df18ef8be921ebbea0afd081fa_38.png)

No check great。So。Giving you can also say， hey， my values could be null。

This is where it gets super crazy。 So not only can reference types be knowable， but now we can have。



![](img/6fd630df18ef8be921ebbea0afd081fa_40.png)

Essentially， primitive tape be normal。So I can say， hey， in my student class。

My string phone number might be null， and my email might be null by adding a question mark here。

Mes might be no。So when I go and use student。So here in my form code。

 then if I wanted to add more interesting information right， so I might have my student dot。

Phone number。Oh where is it here， student do？I can to make those things public， sorry。

Public string name， there we go。Phone public。嗯。Yeah。ThereTo reformat。

 there's all sorts of shortcuts but your advanced format documents in here somewhere it's like control K and then control D。

Raise it in here？It's somewhere in here。 So it'll like do all the tapping stuff for you。

 don't You don't have the tap stuff by hand。Why is' not yeah， format E and D， okay。

 E and D will format your whole document。Like if it's tab funny。It'll fix it for you with E&D。

so now I can go get at my student right so student dot and now I get email and maybe I want to do something with it。

You we take the。Studentlabel text。你名有。So maybe we add this before the new line。

 or maybe do a new line at the end here。No， student label。Text， I can't spell student label。带我。Plus。

 the email。Were send the cardss。But they might not have an email。 It might be noll。

 So if you've made this， the knowable type， we can check and say， hey， if my student email。

What is it here， dot？value。た？It's not no。can add an email addresses。

 This is kind of silly because if we had email， we probably should add it to the shoes string。

 but we can add all sorts of checking to it if it's a old property。And we know at this point。

 even the suggestion here。It's telling when I hover over that email is not null here。

Because it knows it's inside of a check to see if it's null or you could say not equals null。

Whatever you like here。It knows it's not null if you go to else。I go to student email。

 it's going to know that it is null here。I hover over it， it may be no here。

It's a very helpful suggestion。So you can add in sort of checking here on all of your types。



![](img/6fd630df18ef8be921ebbea0afd081fa_42.png)

Its to be a little bit fun。So we can mark them essentially as might be null when we go into these things。

You can disable nu checks if you want。Here。There's some ways to do that。Generally。

 we don't do that because it's nice to know that it's normal。So when we're dealing with。

Things that might be g noly in that question mark。Lets us go and do something with it。

If it's null or if it's not null。 So you can sort of chain all these things together here。

 So if my student。

![](img/6fd630df18ef8be921ebbea0afd081fa_44.png)

Students is not null。So students does not equal null， and then maybe I want to get。Index。

 which was it？Find， yeah， I can find a student， so I have to give it a match of a student or。

Gt is it gift first？Oh， I can't work lists anymore。That's sad。Index of。Sot。

 we haven't done a lot of these ones yet， we'll get to those ones later。Is it that？I that。Add search。

Clear。There's too many of these。Find。Index of。Senate index of。It's not even。All right。

 it it's not all， right， we would get the student out。 we can use fine， but。

That's not what I want to do， hang。Sorry。Students， let me to give students。I want add。神ing功。

This is not great。没没死。Little list disturb students。



![](img/6fd630df18ef8be921ebbea0afd081fa_46.png)

I really shouldn't have to Google this。

![](img/6fd630df18ef8be921ebbea0afd081fa_48.png)

Oh， just use the index notation， okay。Sorry， students， square races index of zero。

I wanted the method here， like the at method like vectors。Ive not had enough coffee today I'm sorry。

 So if it's not null， get the thing of the first index。 If that's not null。

 then go do something else so you can like chain these not nulls together instead of having a bunch of ifs。

Right， because if you could do something on 7 lines， why not do it on one line。

 That's sort of the whole idea。 So if it's not nu， then I would maybe get my。Email。

 and if that's not nu， then I can go do something with it here。

See if that contains the character at sign。If it has an out sign。

 then it's probably a valid email address。嗯。Email address of the first student。Have an outside。

Some sort of weird something or other。All sorts of chaining this together because it's just shortcuts A lot of what we see here is just ways to make this faster if you remember the crazy syntax。

 So if you see all these chains of question marks， question marks， question marks。

 question marks right because the students list could be null， the student could be null。

 the email address could be null and we don't want to have to indent and indent and indent and indent and indent a bunch of times at some point if we keep on tapping in for null checks when you have like。

A student might have a list of classes that might have had the。The list of assignments in here。

 and that list of assignments might have had scores in here。 Like if you're 7 tabs in。

 it just gets really hard to read。 So one of the goals is to have the least amount of tabs。



![](img/6fd630df18ef8be921ebbea0afd081fa_50.png)

Here。And give rid to that one。All right， so nobles， right， So big， long， ugly lines， as we go。

 you could also use the null classing operator。 That's a fun word here。 So if it's null。

 give it something that's kind of like that ternary expression。 So if it's null， return something。



![](img/6fd630df18ef8be921ebbea0afd081fa_52.png)

So we can say， hey。If my。Sections are no。 So maybe I would say， hey， if sections null。Here。嗯。

I could a list of students。Students equals my section。 I give students。And if that one's null。

 then maybe make a new empty list， so I don't have to deal with null ever else on my code。

If I wanted。Now I can't do this far thing down here， but so this can check to see if it's null。

It gets back。の？A new M list。Wow， you see that's state colored。

 I think our visual studio is really upset。Okay。More shortcuts， right。

 This is instead of saying if it's null， do this。Els do this。Just like the ternary operator。

 if you say assign a this value， if this is true， else its false assigned of this value。

 just a shortcut。

![](img/6fd630df18ef8be921ebbea0afd081fa_54.png)

嗯。Noll forgiving operator。This is fun。You can add in your exclamation mark and your compiler warning goes away。

Because the compiler usually warns， hey， these things might be null。Just don't no， that's fine。

Generally， it's a little weird to have in here， so you just might see it。O。

moving on to more fun things。 So object going to design stuff。

 So we'll get through inheritance and polymorphism probably tonight。

 and then I think we'll probably leave interfaces and generics and records for next week。

 and that'll close out this section so。When I say polymorphism， you don't have nightmares of 200。

 right， see guys have 200。You got through that， okay。

You can treat the child class as the parent class。And then at runtime， the right method gets called。

 which is kind of magical if you think of it， like how do I have a list of polygons and somehow I get the right area out if it knows it's a triangle or rectangle。

Because you don't know how to compute the area of a polygon。

 the rectangles and triangles know how to write that， do you do that fun example。

 is that worth doing？Okay， it is worth doing they don shouldn't， okay， we'll make it。



![](img/6fd630df18ef8be921ebbea0afd081fa_56.png)

Lets have a new glass， so let's make class for polygon。

So polygon probably has a list of integers here for I don't know side lengths。And again。

 we probably don't want the gis and sets here。It's okay。It might not matter。

 but we'll save this one over here and we'll have a string for name。It gets some setss。

Let's picked out a public string for name， so be my private list for ins。

And then we'll make a class for polygon that has an integer for a number of sides。Ass an argument。

So I can make side lengths equal a new list of int given number of sides as the size there。

So you can tell it how many， you'll have this one of the overloads of list， so when you make a list。

 you can tell it。Empty will be an empty list or you can give it an initial capacity。

 And we're just using one of those overloads by number of sides。Now。

 it's probably going to start off with all zeros because integers are pretty nice like that。

 but we could go through and loop and set a bunch of zeros if we wanted。So number size。

 we probably also want to string for the name then as well， right？So we can set my name as name。

And then we need a way to set the side length and a way to get the side length。 So public in for。

Set side length， set side length。Given an note for the side link。And let the in for the site index。

Which side is this one at？And I can take my side lengths。At that index。The site index， right。

 side index。Is the side length？Let's be boring， sorry。So we'll go set it here。No， that's a。

Side length。There we go， here's my S。And then we can go get a side length。So get side length。

Given an in for the site index。Return my side lengths at the side index。Sure， so I can get in set。

 Now this will crash if you give me bad indexes。 that's probably fine。

 I I could have other special handling around it if I wanted。

 or I can just crash if you ask for the wrong index。 Either way， I'll be okay。 Na or properties。

 that one's easy there。 And now I don't even give you a way to get the entire list。

 I just say here there's one at a time。Okay， it's probably fine here。

Then if I wanted to make a new class right that inherits from this class。

 oh I'm sorry we got to do a public in get perimeter。Or we can just call perimeter， right perimeter。

 this is just a computed function here， maybe we give it a little arrow notation。

It was the sum of the side lengths。嗯。Some is it outside lengths。That's some。Some the sidelines。

So it looks like it's the property， but we're only ever getting values back out again。

 we saved two clearly races。Very exciting。So I can get that one out and then I don't really know how Git area works。

 right， but I might be able to have an area。 so maybe we'll call it area。

We can throw a not implemented exception。It's all sorts of un builtil in exceptions in C sharpp。

 so not implemented。Mean it has not been implemented yet。When you try and use it on a polygon。

 we can't do that， right？Because we don't know what kind of polygon it is necessarily。Okay，Now。

 if we want to inherit from here。We'd go and add a new item like I don't how about rectangle。

We say rectangle then colon。Is going to be a polygon。And now right off the bat。

 it's upset with us because this is no argument given that corresponds to the required parameter。

 number of sides of polygon to polygon in string。My polygon class has a constructor that needs the number of sides and a name。

You can't make a polygon without calling this constructor， we don't have a default constructor。

 we don't have one of those no argument constructors。

So we can't make one until we call this constructor。

 so we need to go and do that so we don't want to generate yeah。

 we want to generate the constructor here， I think both of those are the same suggestion。

So we're going to make a constructor for rectangle that we don't need the number of sides because we know how many sides the rectangle has。

 right？Any always have four signs。Okay， so we can just say， hey。Give me a string for the name here。

 Like I'm a small rectangle。 I'm a purple rectangle。 I'm a desk。

 I don't know whatever you want to call it， right， And then to call the superclass construct。

 we say base， the base class。 I don't know why they keep switching terms around here。

 but you have base class and drives class。Is one of the terms here or child class and parent class。

 or super class and subclass。I don't know who count up all the terms。

 but so our base class is the polygon class。So we'll call the base class constructor and it knows。

 hey， that's polygon number of sides in string for name。Great， so we have rectangle。

 Now we can add a override for the in for get area。Now Gi area then is going to return。

 not return four， that's weird。I was it just called area， sorry， it's just area。Area。

 and this will return。 So this is length times width。 right。 So when we， that's our。

 is it our side lengths。Get side length， sure of zero。Times skip side length of one。

But now it's still upset， says it can't override it because it's not marked as virtual。

 abstract or override。So in the language， if you want something to be overwrittendden， right。

 we have to mark it as a virtual function。So in polygon， I can say hey， this is a virtual function。

I want this to be overrid later。 If you don't add this in， you can't overwride it later。

 it won't even compile。Which is kind of cool， we can protect given functions here so we can't override it。

Now Ari is happy， we had a nice little cue here that， hey， this is overriding something else here。

Now the other problem we have is set side length。If our class is supposed to protect its integrity。

 this idea of encapsulation here。If I can go set side length 0 to a value that's different than side length 2。

 you're no longer a rectangle， right？Because then your lengths that don't match right or side length one and side length three。

 then your widths don't match。Okay， so we need to change the behavior of sidelights。

 So we're going to say public void or override。Wid。Set side link。Given a hint for side length。

And made for site index。And it's going to complain again here that it's not marked as virtual。

You can't do that unless we go market as virtual here。 Okay， so let's go mark this as virtual。

Se that down on to site virtual， now I can go change the behavior。So to keep them the same。

 then I need to go call my superclass。And you go call my polygon， was it polygon？This starts set。

Slide length。I think its is it super？Thanks。There we go。So we're going to set the side length。And。

Well， we only have four， right， So maybe we say， hey， if side length is。Modulus 2 is zero。

 those are the even ones。A lot of different ways we could check in here。Now if it's an even number。

 will' set the。0 and 2， oh， no， leave the length， The index is  zero and 2。

Otherwise we'll set indexes one and three。This keeps making sure that we set them in pairs。

So if you want to set either lengths， we'll set them both， if you want to set either widths。

 we'll set them both。So we can change the behavior of our parent class to make sure that as a rectangle。

 we're a valid polygon still。Which is super fun， and then this constructor is pretty much empty because we descend name up to base class。

But we know we have four sides。 So when now we can get area。

 we actually know how to implement this by length times by width。And if we wanted。

 we could also have our constructor take a length and width。

 we can have a infrar length and for width in for width。Or we could give those defaults。

 maybe default them to zero。If you don't tell me otherwise。And then we can call set side length。

Given length and 0。Oh man， too many there and set side length given width。And0 and one。Right。

Index 0 for the length。 index 1 for the widths。If you give me you give me zeros。

 I just send them into zero， so that's fine， it's not going to hurt anything。

 but now I have an easy way to make a rectangle if you want to give me a length and width。Here。

And then triangle is obviously a little bit different here on how it computes that。

So maybe have a class for triangle。So triangle then is a polygon。And triangle。

 we know how many sides triangles have。They have three sides， still might have a name， sure。No。

Do we want like basin height for triangle doesn't really set our side lengths。

 but we if we know basin height， we can compute the area。

There's a way to do that right without triangle。

![](img/6fd630df18ef8be921ebbea0afd081fa_58.png)

There we go， with。This one。The semi perimeter of the triangle。

 this is the coolest thing trigonometry is super interesting， this one hurts my head though。Yeah。是。



![](img/6fd630df18ef8be921ebbea0afd081fa_60.png)

So the semi parametermeter is going to be half of that。 So sure。

 if you want to take length 1 and 2 and 3 or。羊龙。You just call triangle， just leave it here。

So we want to have an override。For get for area， right？We don't want base area。We want。

The square root of。We need so we'll have our。Semi periimeter。Parameter。Is Git perimeter？

It's just right perimeter。Perimeter。It divideded by two。Thats said group went？Perimeter。Really。

あの里面から。Function we did。I made it a function。Sorry。그니다。Here we go。From by by2， and then we can return。

Math that square root of。

![](img/6fd630df18ef8be921ebbea0afd081fa_62.png)

The semi perimeter minus a times of 7 perimeter is b times a 70 perimeter minus c。



![](img/6fd630df18ef8be921ebbea0afd081fa_64.png)

Sure， it probably works。So semi perimeter。Minus get side length。Of zero。Times the semi periimeter。

Minus the gi side length of one。This is getting a little long here， but that's okay。

The semi parametermeter minus gi side length of two。喂。Why is that not like that？

It's upset because we have a double and we total it's an end。

Right definitelyite not going to get a whole number out of this formula or you're probably not going to get a whole number out of this formula。

 so if we want to change this to type double。Now， this one's happy。But now it doesn't match。 right。

 We can't override。 All right， that's fine。 So let's go of changing in the polygon。

 Sa this will probably be a double for area。They were fine。Now we can do a triangle area。

So I can make a list of shapes and I can get all their values out polymorphically。

And let's go back to our form， so we got students and students probably have shapes for some reason。

 you probably carry a bunch of shapes in your backpack。Why not we're making things up here as we go。

 so let's add I going to do some buttons。So let's do text box。Yeah text box。And some labels。Wow。

 copy paste， I forgot copy paste is really slow， shows the drag to label in。Allold this one length。

Oh， now there was a fast copy paste， we'll call this one width。This will be my length text box。

It'll be the width text box。Andそれ。Add rectangle。when you click this， we want to add a rectangle。

 so my class here then might have a list of polygons。For my polygons。And again。

 the constructor should set that， right， polygons is a new。List of type Pogon。

So when I click that button， I can take my polygons。Polygons。And I can add a new rectangle。No。

 I need the length and width or name here， I don't know。Suret rectangle。And then it says in the in。

 right ink parse。Given the length of text box， dot text。And in that parse。with the text box。

 not text。Text box。OkaySo we had a new rectangle。呃。Nope， my parentheses are wrong， there we go。

Now we match。All right， we can at that。Then we can add a。Another set of buttons， labels。

button we'll just add a regular triangle here。So's be add triangle。When you click add triangle。

 we'll just take our polygons。Add a new triangle。Oh， I don't know。 Triangle。

But now I have to set those lengths， though they're gonna to be 0 by default。 Oh。

 So that's probably not what I want to do。 So maybe。双人工。

You can find your triangle and then go set the lengths。Triangle that set side length。Of。嗯。

How big should our triangle be？One， two， and three。Might not actually be a legit triangle。

 but that's probably okay， right？But three，4 and five， I know it's a triangle。

 we can do a right angle triangle， I know that one's true。And that should be a height of four。

And a base of three or either way around， so the area should be six right one half of the base times the height。

So the semi perimeter。Is going to be。12 divided by 2 is6， the summary program of6。6ix minus5 is one。

 four minus。6 minus4 is 2 and6 minus3 is 3， so three times 2 times 1 is6， so square root to six。

 I me that。我 man。Assesessing rate。I can't do the math in my head right now。That's fine。

 and then we'll make a label and we'll print out all of our polygons。We want polygon。

Now the text box， I want to label。Those will be our polygons label。Polygons。

and anytime we add a button， we want to go update our polygon label。

 so maybe we add a function for it。Avoid update polygon label。I polygon label。That's that text。然这。

Text。Tt。Holygons。And then four。I can say what power polygon。In polygons。For each。

 there we go for each。Now the polygon， well， that's not going to work unless I add a two string。

 right， so we can add a two string。To public。Override。String two string。We'm going to return。

I don't know what the name。And the area。Here we are。And。Oh， sorry。Or perimeter？Permeterter。Primeter。

That it。Permetermeter。I don't know if we need this。Yeah， okay， I did need those， there we go。

 I wanted those。My man。He throw in there。是没事。Name of the capital。Al right。

 so we get the name of our shape， the area of the perimeter。

 But area is not going to work for a regular polygon。But somehow when we add the shapes。

 and mean the list is tight polygon to the magic of polymorphism。

 we'll treat them as their child class type， all this for a little bit of magic。

Let's see if it works。And build errors。Right area。Oh， this is not double。There we go。I forgot。

 it didn't change the other one。All right， so now we can add rectangle。Oh。

 I forgot to add text in the text boxes。All right， so three by four for a rectangle？哦。

Index is out of bounds。When we set the site length。Let's see。 So our side length3 side index is one。

This side length is zero。 What happened to our side lengths。It did not create the number percent。

 Okay， so some must happen in our constructor。 Let's go back。Let's take a look at our constructor。

At a rectangle4 by three。So this。Yes， oh it's zero。 Did't we give it the number of lengths？Four。

Let's check polygon。Let's try that again。4our by three。Had a rectangle。

 so now we said we have four sides and our string is rectangle。 So a new list for a number of sides。

Now we have like side length， why is the count zero？Oh。All right。

 so the capacity didn't give me to default， I'm sorry。Please still have to loop through some。T is 0。

Next is less than number of sides and x plus plus。And 0， sure。Laad in the zeros， that's a over。

 but it's preci so we won't have to do some resizing。不帅 that。There，' now four by three。

We can take out our breakpoints。Oh， I didn't call my method here yet。It's actually。

Use the update polygon label。All right， now we should be able to update our label and get a new rectangle。

4 by three。All right， here is 12 Permeter 14。 Great。 We're trying to always we forgot our new lines。

There is not a number。That seems like a bad computation， so let'll put a breakpoint in。Good area。

Let's try that again， give us triangle。The 70 perimeter。the six， okay， so we get side length of zero。

It should just be a double rate， is it not？Debugging this isn an annoying sometimes， sorry。

 so let's do。そ。Is this？I want to see what the value is。Interm results。what is the result。

 Why is it not a number。I get side length fail？不行。What is my this side length， three， four and five？

It should have worked， right？How did that not work？



![](img/6fd630df18ef8be921ebbea0afd081fa_66.png)

Get side length。So I mess up the formula， might I messed up the formula。那 it。Oh， S times that value。

The square root of s times that。Now what it is。

![](img/6fd630df18ef8be921ebbea0afd081fa_68.png)

Yeah， okay。I blame math people so my semi perimeter。Times。That one， times the next one。

 times the next one。Oh no， I didn't do order of operations folks。I been a whole， like。

5 minutes complaining about it。 And I didn't do my own parentheses。

You're supposed to catch that when I do dumb things。 You get bonus pointed。

 you catch me doing dumb things。All right， so do the arithmetic。

The subtractions before the multiplications。Otherwise we're having gi side length times the semi perimeter。

Before right and then that minus because the way I have my multiplications in here。All right。

Let's try it， let out' triangle go， we'll see the computes now。As a result of real number， ay。

 result of six， it worked now， and this was quite I then I have to stop and start and notice I just changed the code and I' like。

You ran the new version。That's super fun。All right， so now we get our。Perimeter of our polygons。

And we get 6。 again， there are always six because that's what it was。You guys look bored。

 it's after seven， should we take break？All right， let's take 10， I'll come back in a little bit。



![](img/6fd630df18ef8be921ebbea0afd081fa_70.png)