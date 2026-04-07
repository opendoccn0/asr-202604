# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p05-Lecture-5---向量--BV1KfNFzrEtd_p5-

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_0.png)

All right。 Hy Thursday。 We are finishing up array rays and vectors。

We had lots of fun doing two dimensional vectors， my favorite here。

 we want to look a little bit more at iterating over vectors and some of the ways we can manipulate vectors a little bit more practice with that。

 which is fun。Up until now， probably the only thing you've done is like add stuff to vectors。

 just push back and push back and push back and push back， which is great。

 But now also we can take things out of vectors as well as we go， which is pretty cool。

 So we'll look at that。 and then probably won't take the whole time today of a little bit time to finish up whatever you're working on with Project0。

 Hopefully that's going well。 And we got that one coming up。😊，What does that one do？

The fourth at 330， so the fourth is Tuesday at 330 so。

First thing we'll do in class is we'll go over my solution to the project。so get it in， get it done。

If something comes up。Get it to me somehow right I get GitHub doesn't sometimes weird stuff happens。

 That's okay， but if you don't get it to me by 330 and I go over the solution at 330。

 I can't take it late。Like， I had my just earlier class。 someone came up after class。 I like， oh。

 I couldn't get it submitted。 Can you help me submit it， It's like。

 I just did the solution in front of everybody。 I'm not accusing you of copying off of me， Of course。

 But， you know， it's not fair to everyone else that。You might have done that， I that that okay。

 so I'm not a jerk， but just getting in if get doesn't just email to me， I hate email。

 but that's fine， like we've got a record of it。 We'll get it working Okay。

 it's not the end of the world。Get it in my hands by 330 okay。

 so it's not fair to anybody to take things late after I've gone over solutions。Alright。

And that should be a lot of fun， let's see so。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_2.png)

We fire up our raises and vectors chapter， did anybody get through the lab and finish their Connect4 or is everyone behind a week now and like didn't actually get started on it happens one of these years I might not let you turn in labs the week after but it's not worth it right now it's okay it's not the end of the world。

So similar totic ta toe， but more loops， more practice playing with two dimensional vectors rows and columns。

 that's sort of the exercise that we're doing here。

 How do we go from this one and look at this one and look at this one and look at this one and look at this one。

 right When you look at your connect forwardboard。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_4.png)

4。Here， right it's seven by six。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_6.png)

Or6 by seven， I forget the right， how do you term here， there's a good one here， right？Yeah。6 rows。

 seven columns。 So in order to see if you have four in a row， I'm going to look at。Some row。

 or I'm going to look at some column and column plus1， column plus 2， column plus3。

That's four in a row， right？You can only get that from the first couple rows or the first couple columns。

 right， So as I'm looping， I'm going to say for every row。And then for every column between0 and 4。

Less than 4， right It's a loop there。 that I can say， okay。

 starting at 0 does 0 plus 1 does 0 match 0 plus 1 Does 0 match 0 plus 2 does 0 match 0 plus 3。

Does not go to the next one。 Okay， does one match 1 plus 1。

 Does one match 1 plus 2 does one match 1 plus 3。 I know。 Okay， go to the next one。

 Does two match 2 plus 1，2 plus 2，2 plus3。Oh no3 does 3 match 3 plus 1，3 plus 2 plus 3 plus3。

 If we never go beyond 3， we'll never go out of bounds of our array or a vector。

 because I know 3 plus 3 is 6。 I have an index 6。Right。Plus for checking by that。 right。

 same idea with checking for column matches， right， Okay， starting at row 0， row plus 1。

 row plus 2 row plus 3， but I can't go any further than the third row because there there aren't。

 There is no plus 3 after that。Right， same for the diagonals， right。

 But now we're just combining the two of them。 So I only really have this box here of 12。

At this top left here from there， I'm going to go down a row down a column， down a row。

 down a column， down a row down a column。 I can't go lower than rows 3 index 2。

 and I can't go further than column 3， index 3。 because there is no four there。

 So going diagonal down and then see with going diagonal up。 Now we're going to start at the bottom。

 right， start at row index 5。Does it match -1，-2 -3。If you go above row 3。

 you can't do more than 3-3。 There's nothing beyond 0。

 So we're just limiting where we're ranging from when we look at these here。

 So lots of practice doing loops with loops with loops with loops。

So it's just a loop inside of a loop，ticctic toe was a little bit easier， right。

 we just had one loop。So it a little simpler。 So that's the idea with that one here for saying if you've got connect 4 by row。

 connect 4 by column， connect 4 by diagonal up， connect4 by diagonal down。 Okay。

 break into the small pieces。 tackle it here， see if that works for you。 that make sense。

And then dropping pieces。And since that's probably the last one right。

 all you need to know is the column。And then you just start at the bottom。 Hey， is row index 5 open。

 I the6 row open， If it is， piece goes there。 If it's not， go up1， If it's not， go up one。

 it's not go up one， if you get past 0 and you didn't put a piece in。

 you should raise an exception because it's no good， right， It's full or you could start checking。

 Hey， is the row 0 at that column full， if it is raised an exception either way works。

Whichever you'd like to check for first， perfectly fine。Generally， we check for exceptions first。

 and then we do the normal stuff， but again not really the end of the world to have to check all six rows for our purposes。

 it's not going to make any difference to be six more operations。It's connect for。

 it's not like we're doing this at zillion times or anything like that。

So that's some plus for Connect4。Ideally， you get it done before the next lab。

 So when we start lab next Tuesday on new stuff， you can work on the new stuff。 But again， I get it。

 by happens， whatever we'll make it work here， All right。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_8.png)

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_9.png)

That all good。不。So looking at vectors， then let's go back to here。

 So we did our littletictk toe game。 We got some fun with vectors。

 Let's do some other fun stuff with vectors here。We'll just leave T over later so we said， hey。

 I want a vector of type， I don't know， we can do a vector of string here like and we can do classes and we can assign it right away。

We don't have to push back if we know the initial values here。

 So what are some classes you folks are in here。 So're in CIS 200。What else？C。306， 306 is that。

Let great。Scret two， okay。And what else one of my classes？275， let's discrete one， right， okay。

 what else？You're all probably in a math class。Or did you finish your calculus already？后面的。DN机关。ENT。

往上呢。I don't even know what that is。Entrepreneur EN T， okay， neat。Is that any fun？Okay， yeah， sure。

All right， so there's a couple classes right， you know， that's fine。

 we can go and add in here so if we wanted to， we could get a random class out of the list。

by picking a random index。Right， we do random numbers。 We like random numbers。

 So we say a int for random index。Index is， we have RA， right？And then random gives us。

 what is this one， is this the between zero and1 or is this the one that's like any number？

never remember。Maybe you have to do modulus right so modulus by what？Or to multiply it my goodness。

 I don't even remember here。You guys are making me look here。 Okay， we'll just check it。

 We'll just see out random。See what we get here。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_11.png)

As nobody else remembers off the top of their head， that's okay， we don't have to remember。

 all right。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_13.png)

Well it looks like a positive number。 So we just modulus， Take up modulus by whatever we want here。

 So the most it should be is well， we have got 1，2，3，4， but there is no index 4。

 We don't want to get a 4 But Mob 4 works out because we'll never get 4。 We'll get 0。

 No remainder remainder 1， remainder 2 remainder 3。 We'll get any one of our valid indexes here。

 right， So we can say， hey， I want classes。 oh goodness。 classes dot size。

 We can use this size function here。 let's actually store that here。 So。😊，Andandom index。Is。

Around the number， modulus by these size of classes。 How many items is in classes here。

 So I'm guaranteed to get a valid index。 So I'm going to give between 0 and up to。

 but not including the size。 And there is no index at size， because we always start counting in 0。

 like all normal people do。 You teach your kids 0，1，2，3，4 foot when they start counting。

People look at me funny when I do that to my kids。 That's like I'm mean or something。Alright。

 so we get a random index， and then we can just spinit it out here。 So hey， your class。

 random class today。Today is。My classes and then either the app notation， random index。

Oh my goodness。 Where's my random index。 There it is here。

Or we can use the square based notation I'm partial to the square square based notation。

 I did double check， I found it in Zybooks here。 they did tell me which was nice here。

 the arrays versus vectors here。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_15.png)

This one。C plus S allows vectors to be accessed using the braces， but square braces brackets。

 I guess brackets。Involved no range checking， but we tested it and it did crash on us。

 So I think it's optional depending on what version of C plus plus。That's my best guess right now。

Honestly， I don't recall。 So at is probably best， but it seems like it works okay with this in modern C plus plus。

 So I wouldn't sweat it too much when you go get a job somewhere and they say， just always use that。

 Just smile it on。 Okay， I'll just always use app。 No biggie。 It's not any harder。 right。

 It's just difference index。 So add an index。 Spit it out。 we get that。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_17.png)

Right。We'll be wanted to remove something from our list here。Can we remove an item？Yeah， we can。

 so we can take our classes and we can pop back so pop back removes the last item Now it's not removing an item at a specific index。

 it's only removing the last one， but like pushback only adds to the back right we can take off the last one here。

Get rid of it。 And then when we run this again。We won't have that item。 We don't even need to。

 so now we'll pick a different random number， but because it's based off the size。

 we've removed something from it here， it's going to work。so we'll get two classes here。 Yeah。

 can you pop out index There are ways to do it， but it's a small pan。 We'll get to that in a second。

 Yeah，'re removing at a given index here。 And obviously。

 I'll just go ask the chatbot because I don't recall off the top of my head。 we'll do it。

 it'll be a good demo。 So this is gonna be nice and flexible。

 And now instead of just having some sort of fixed list where I has to where I had to ask you folks。

 we can let the user build a list here。 like okay， so you know， some string for class。

 I don't know input。Is blank to start and while inputs。

Its not equal I don I like using like quit or something here。

 we got lots of options here if it starts a blank it doesn't equal quit so we're going to start so we'll see out enter a class。

Class or quit here。And line。And then we'll see in our input。

And then now we have to kind of double check this， which is a little bit ob notoxious。

 But otherwise you have to do the prompt outside again， some people like prompting outside。

 I like only prompting once。 It's okay。 If my input does not equal quit。

Then I'll take my classes and I'll push back the input。Right。

So for as many classes as you want until you type in quit。

 I'm just going to keep adding to your list， we can go through the whole catalog if we want to right if you're terribly bored here。

 I don't know。I found it a little odd that they encourage you to take more than 12 credits by giving them to you for free。

Which sounds really cool on the surface。But then I get people who like， take 18 credits。

And they basically always drop or fail one of those classes because 18 is a lot of work。

I guess if you're in the freebie class， you don't have to do a lot of work for it here。

 but generally classes should be a decent amount of work， right？But somehow it works out well。

 But then if you have a life outside of school and you can't take more classes because you don't want to fail one of your classes。

 then you only take 12 and。The whole system's a little bit screwy， I think the premise was good。

 encourage people to take classes and pass。You know， the implementation kind of falls a little。

 little awkward on that。 So， but yeah， you know， hey， I've got six classes this semester。 Good luck。

Hope you don't have a life。 But sure。 En all in here。 We can pick a random based on size。

 This is why vectors are super nice and flexible here， right， because we can get the size out。

 We don't have to do any sort of tracking。 We could do a dynamic array based in memory and ask them。

 hey， how many classes do you have and then go size it at that amount if we wanted to。😊，Sure。

 that's also a lot of work， right It's just a little easier to just push back every time we want here。

 it goes relatively quickly for us here， So we'll get a random class。

 figure out a random class from remove one here。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_19.png)

He said， oh， you， you probably drop one week and then we'll go drop that one here。

 So interesting classes， we got 200。Oh CNN's going to break if I have spaces here， isn't it。

 I'm going to pretend I did the gi line instead of CNNs so we could do spaces。

 but we just volunteer so let 275 and CIS 307 I'll forget what your numbers were here。E T 400。

 I thought there was like an engineering class that was like a freebie， but that's okay。

 and then quit。And hey， we picked a random class， we got rid of one， we picked on the random class。

 seemed to work okay so far， right？

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_21.png)

Let me close that， oh， I crashed it by closing it， my bed。So it's only so good， though。

 because ideally， you want to like。Pick a specific class to drop。 not。

 I'm just going to take the last one you registered for and get rid of that for you。

It might work okay。 But， you know， in general， I think you'd be a little upset if the system did that for you。

 So let's see how we can remove a specific one。 And before we get to that。

 we got to look at one more thing here， we have to look at iterating over a vector。

 So to print them all out here， right， we could say， you know， for string。Class， or I don't know。

 course because the word class is reserved， I can't use that right it shows up blue and then the yells this here in classes here right you can see out the course。

And then line， so this is our basic enhanced for loop for every one of these items。

 give me something here， right you could also loop through by index for index is zero。Index。

Semiccolon index is less than。Cllas is top size。Index++， and then see out the courses classes。

App the index here。喂。Now， this one is good for read only。 this one is great if we want to modify。

 because you can't modify course and have it be modified in your array。Here。

 which you can modify the things stored at this index and have it be modified。

slight differences here， right so this is essentially read only。嗯。Until we get to classes。

 if you put an array of classes or a vector of classes， then。You can interact with it。

 but you can't like full wholesale replacement it。 it gets a little bit awkward here。

 but we'll get there eventually， and this is you know， can modify。storeded at the given index。

HereDoes that all make sense？The next way we get to go about it here is using something known as an iterator and using the iterator we can start messing with our vectors in place。

 so an iterator is a little bit awkward， but it's okay so let me just go it again here。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_23.png)

It iterator。 I don't remember the syntax here。 It's not worth keeping in your head。 I love like。

 this just takes so long。 and it costs the money every time I do this。 But like on every query now。

 they're doing it。Or just like， I'm just going to go to stack over Lo because it's faster。

 So it's a type of vector， colon， colon iterator。 So it's the scope vector of string。

 scope iterator here that I can work with。 So I know my vector is a vector strings。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_25.png)

Right， so I'm going to say hey， my vector of type string。Colon iterator here。

 so this is the iterator object here。This looks really awkward and crazy， but that's okay。

 and we'll just call this the it shirt， why not it？And then we can assign it， my classes dot。

Beginning is the beginning location here。It's an iterator here。Looks a little weird， but that's okay。

 so begin， I believe that's a function call， okay。So we start at the beginning and then I can loop through。

 I can say for。O actually， usually we would put that in here， I guess right， so let's do it this way。

Put it in my for loop here。 So my iterator starts at the beginning here while my iterator is not equal to my classes do end。

As long as it's not the end here， I want to take my iterator， I think it's plus plus。

 that sounds right。So you can sort of think of an iterator as like a pointer。

we dealt with pointers and we had dynamic arrays， they said， hey。

 here's a pointer which really was just here's where it starts in memory and then I could add one to the pointer to get the next thing。

 I could add two to the pointer to get two more things。

 I could add three to the pointer to get three more things。

The iterator is essentially the same thing Here is pointing at a specific location in our vector。 So。

 and the end is the specific ending point， which is beyond the last item， which is super cool。

 So eventually you get to the end。Which is you've read everything right。

 So it's like you don't have to go as long as your lesson are equal to the impact。

 you just go until you're not the end。 Yeah， until you're not the end。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_27.png)

Itterator plus plus。80万。We can go through and print things out here。

 So then to go get the particular item， though， it's a little bit weird。 we de referenceence。

This is essentially a pointer。Thanks for saying， hey， what does that thing point at here？



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_29.png)

So， then we see out。The dereferenced iterator at an end line here。

 so we should get our list of classes and list of classes our list of classes。

 and then we'll go and do this in a second here， so we should get three in a row。

 right the read only version， by index version and then the iterator version here as we go。

 Let's give it a try。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_31.png)

So CIS 200， CIS 275， CIS 305， whatever here， and we'll just quit。 we don't need to ton of them here。

 So we get the three， you get the three again， we get the three again， we get a random one。

 we get a random one。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_33.png)

Life is good so far， it seems to work。Okay， so。It's a pointer， right， The iterator is a pointer。

But it's a pointer using vectors， which is fine。 So now we're combining the two here so we can have a pointer for our vector gets to be a little bit awkward。

 but that's okay。 And then if you don't like typing， which nobody likes typing right。

 we want to be lazy here。 The other thing you can do。

 Let me just comment that whole thing out here for a second。And copy that。

Is have you seen the auto keyword before and C++， do I going to show you that？You can say， hey。

 this is auto。Which is saying， hey， please automatically assign the type based on whatever is on the right hand side。

Excuse me。If the thing on the right hand side is a vector of type string iterator。

Then my type from IT is a vector of type string iterator。

See us can figure it out here and you can use auto for any sort of thing here， we can say， hey。

 auto for input is quotes here。Oh， could not。 Now， we can't see in on it。 Oh， shootot。 Okay。

 maybe that one didn't work my bad like auto。Number is 42， and C+ us is like， oh， sure。

 number an int。You don't have to tell me that because I know the thing on the right is an int。

 That sort of thing。 So auto is becoming more and more common。

And's just easier to type for some of these really long。 Like。

 this is actually more letters than int here to have to type this。

 but to not have to type vector of type string colon and colon iterator。It's kind of nice here。

 So you'll see this a lot when you see more modern code， people do this a lot。在快去。Yeah。

 so do you have to always different be reference it at single time where it's only that time？

So we're dereferencing it every time in the loop here。 So we're increasing it by one every time。

W says go to the next item。 It's a size of this。 go to the next item based on the size。

 It's the next I， go to this based on the。 go to this based on the size。

 And every time we're dereferencing it。 because all it is， So if we don't dereence it。

 we just get the pointer notation。Oh， yeah， it's not letting us do it here。 It's like， no。

 that doesn't work， right， It does we know what to do with that。

 So right like appear inside the loop right， Yeah， and you do the exact same thing they did。

On line 42， do you have to do the star？Like if you just copy and paste from  line42 and then you just add it below it。

If I want like what are you trying to do with but just print it out print？入住。

So it's still a pointer here， so you still need to say if you want the thing it's pointed at。

 we have to dereference it to interact with it。O有。Next， we can see how。 Now with this one。

 we should be able to。 let's see。 So if I take my。De referenceference iterator。

 we should be able to assign to it here test。Let's see what we get here。

So let's put a bunch of tests in， right？

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_35.png)

CIS 200， I guess the other numbers don't matter here， right？Sure， I quit。We get out tests。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_37.png)

So you can assign to it while you're looping through right it's not a read only here like these ones were so just you can。

Can't assign to it。嗯。Value pointed at the iter， pointed by the iterator。

Just like we could with our pointers， you can assign to， hey。

 the thing you're pointed at changed its value。We can do that。

🤧Which is fun you can also go backwards right you could start at the end and go until you hit the beginning going minus minus you got some fun options here for doing however you want with iterators right working through them here gets to be kind of fun Now that we have that iterators here we can start removing items at a given location once we have the iterator here。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_39.png)

You beginning getting an end， be referencing it and incrementing it。it， there we go。

 That's see equal vector move。其他。は変だ。Sure， let's see what we get here。How do erase an element？We get。

Or ase saying which one do you want to there's an ase function here。 So if you looked at vectors。

 you're like， oh， hey， classes。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_41.png)

Classesses do erase， you're like， oh， hey， I should be able to erase something here， right？Well。

 what do you have to erase， Well， it wants an iterator。And before we looked at these iterator things。

 you're probably like， I don't know what this is。I still barely understand what it is。 that's okay。

 don't worry about it we're practicing right， So what do you want to erase right？



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_43.png)

So you can erase， hey， where are we erasing right so this is。

The thing that comes after the beginning， if you want。

 where you can go fine so we can loop through to get our iterator pointed at a given location here。

 So what we're going to do is we're going to ask them， hey， what class are you dropping， So'll。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_45.png)

Let me just comment this out because that's not really all but interesting here。

So asking what class do you want to draw， to。That do you want to drop。And an end line。

And then we'll see in input right so I have a class here now we're going to loop through right so I want to do this same iterator thing here again。

 but now I don't want to output， I want to say， hey。

 if my input is equal to whatever the iterator is pointing at here。

Now we need to save this location so I can erase it。Right。嗯。anyway， let's just try and erase。

 Let's see we can erase it here。 So we'll say my classes dot erase。不是。Given the itertor。

Let's remove it， we found a match， right？And then maybe we just want to break the loop， right。

 I don't know if you want to erase all of them that match。

 like if you register for Cs 200 twice by mistake， do you want to get rid of both of them or one of them。

 I don't know。 we got some options here。 Let's see if this one works for us here So we've erased it And then one more time。

 let's go through and print it all out again。 We'll do the quick， easy one here for fun。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_47.png)

And see if it erased。It's only we give it Cs 200， Cs 275， Cs 305。And then we'll quit here。

 That's probably enough for now。 Right， So here's the list， here's the list， here's the list。

 which class we want to drop。'm going drop this one，200。Oh， failed。

Can't increment invalidated vector iterator。So when we go delete that， we erase it。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_49.png)

It's no longer valid。Once you erase this one， this iterator。You， we're garbage collecting。

 we're picking up。 it's gone here。 I can't go add one to it anymore because it's dead。 It's gone。

RightSo we can't erase it directly here。 So we have to wait to erase it until we're done here。

 So we don't want to erase it immediately。 right， We need to go and store this thing here。

 So this is why it might be nice here to say， hey， let's go do this thing outside here。

You don't technically need anything here。 This part's optional。 I don't know if you notice that。

 I mean， technically all of it's optional。 You just have an infinite infinite loop。

 right It's like a wild true loop If you don't put anything in here。

 But all the parts are optional here， But we don't want to erase it。 We want to say。Now。

🤧It is another。A it's to erase or something， I don't know， erase。And then we can assign it here。

Equs the iterator。Oh good I'm sorry， I can't use auto here then shoot。

I don't want to start at the beginning one。I guess we can't auto we'll just say vector type string。

Iterator。So once we find it here， we'll hang onto it， our loop will finish。

 and then we can call classes。 a race。It to a racese。I feel that iterator are so noxious to type。

 that's okay， iterator to erase。I'll be better。 I always complain to you guys if you don't use good variable names right shouldn't know it myself now we should be able to erase it because we're not in the loop so it's not going to break my loop here I guess we can put this back in then right if we don't need that。

 we can put it back in here。I don't know if that's any better or not。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_51.png)

Let's give that a try。You the I 200， C 275， C is 30306，305， get what it was here。 quit。

 Which one you want to drop。 We drop in C 200 again。You have a board， we'll drop it。哦。

Still here my list。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_53.png)

Didn't erase。嗯。You have to do that next。TheThe next should have been the next one。

 This is like a range here。I't think we want the next one。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_55.png)

Maybe we do， I don't know， let's try it race。Next this one。

I don't think that's what we want to do classes a race。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_57.png)

It should have got rid in here， 200 US 275， CS 306 quit。So that's 200。Nothing。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_59.png)

Are we。哦。So remember when you set a pointer equals to another pointer。

I kind of screwed it up because then they both pointed the same thing。

And then when this one increments， the next one increments and the next one increments and increments。

And need to not do that here。That's why I see。Sious to more or twice。

So it never actually erased it here。 So like if if we put a breakpoint in over here and we run it。

 it's running of the Neba mode。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_61.png)

Yes， 200s。IS 306， quit， see us 200 drop so we get here。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_63.png)

And we've got our iterator to era this pointed to this one oh it is pointed to that one， okay。

 that's good。He did remember the right one。 That's good。 I thought it wouldn't。

We've got our classes here， 200275306。Rser iterator。Oh， what when did it remove？Oh。

 because we did next。 It shouldn't have done next time。 We did want next。

 It looks like it was going work。 What is going on here。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_65.png)

Then I just missed it and it did work last time， I just thought it didn't， so 275 306。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_67.png)

Quit， there 200。All right， so we got our iterator through oh， now it's null， though。

How did I type it wrong， I did C 200。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_69.png)

Yes guys。I need more coffee。 I need more coffee， guys 275， guys 306， quit CIS 200。 there we go。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_71.png)

All right， so now we get an iterator to erase it 200。 what we're point of that。

 we're going to call a race on our classes vector here， 200275306。We've erased 200。

Right so now classes only has two things here， we print als that one， we print out that one。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_73.png)

Nothing left。It was working the whole time， friends。That's what I inputted here at this line。😀诶嘿。

All right， should we be done？Time'm just skill up， all right。

 it was working I'm just dumb because my output here so I get for garbage output and input here。

 it works。

![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_75.png)

So you can erase from a vector using an iterator。That's the whole story here， very exciting。

 You'll remember be looking like an idiot for a long time now， congratulations。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_77.png)

For memory unlocked。That's our vectors right， I think that's about all we did with these here。 then。

 right we had a little more vector iterator reversing is not saying resizing vectors。

 Sure the loop modify copy or compare。 So when you go assign。A vector to another vector。

 I it heaven in here， y。It's the vector copy operation。

We're not going to get a pointer and another pointer pointed at the same thing because the fine folks who wrote our library in C++ said。

 hey， we're going to override the equals operator here。

 I'm not going to say they both pointed the same thing。 I'm going to go through and do a actual copy。

 We did our copy assignment operator， our assignment assignment。

 copy operator We wrote that for the project or you are about to write it for the project。

 They did that for vector right。So they know， okay， here's how we go and set。

 I'm going to make copies of all the items here。 so you can get a copy of your vector and have an actual copy here。

 which is nice。 So that's kind of built in with it here。How do you feel about vectors， You love them。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_79.png)

Much better than a raise， I promise， you can't erase things in a raise without going through a whole bunch of headaches。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_81.png)

Definitely， definitely， we'll get to some of those headaches though， should we be so lucky here？

Let we go do our own。 So we're going get to。Inheritance next week is our next project to be on inheritance。

Next week， so we'll go over the solution， we'll start inheritance， we'll start the project。

 and then containers and abstract data types。Lots of when we start getting into doing our own things and how these abstract data types work。

 It's a great library out there。 We'll get into recursion。

 That'll be the project tool beyond recursion。 we'll get into templates。 Once we've done templates。

 then we can start writing our own stuff here。 We'll get into linked lists。

 we'll write at our linked list based project。ll take some time off in the midterm again。

Not meant to be hard。 Open book， open notes。 I don't expect you to memorize anything。

 but you have to know enough to go find the answer。Right。If you just。Don't ever know anything。一直。

Probably unlikely， someone who's not taken the class can show up and pass them intern。

Because they just won't even know what to Google They might find some hits that sort of thing， right。

 but know where to go find more information， right， ideally， you're reading the Zbooks as we go。

 It's here a good reference。 I'm trying to not give you exactly what they give you that way you can see in my way。

 You can see the books way。 you can practice it in lab。

 You can practice it in your projects You can repeat and repeat and repeat。

 repeat eventually you do something enough times It get stuck in your head or enough in your head that you can recall it。

 you know， and have a little bit of success there。 do the midterm。

 and then we'll come back Project 3， and we'll start our final project。 hopefully on the 24th。

 we got a whole month to work on it here。 We'll do some stacks and cues。

 So we'll use some stacks and cues I think in the final project。 if I remember， right Its been。

I'm not that far ahead。 I'm lucky to be like the same day， maybe looking at the next day。

 I know what I'm doing tomorrow because we're playing Dunngeon the dragonagons that I've got in my head。

Right， and then searching and sorting willll get into some basics of searching and sorting and won't take the whole time。

 we'll have more time for the group project at the end of each class Sts and ethics。

 won't take the whole time。 we'll have some more time at the end of each class for those。

 And then the last week is just group project work time here。

So I think because of the way this falls out， we'll probably still have lab ethics lab。

 but it will take like 10 minutes and most of the lab time you can use for your group project that night as well。

 and ideally you're done by the 16th。If you can get done before finalnals week。

 you can focus on your other finals that people like to see if you can memorize crap。

I don't care if you can memorize anything， that's not the goal I care if you can write working code。

That's my ultimate goal the end of the class you can write working code doesn't even have to be pretty code。

 to be honest， like working is the baseline pretty is， you know， that's ideal。

 but we get to working here and then our final exam slot will present our group projects right。Yeah。

TwoYeah， pairs， it's not really enough work at this point。If I gave you something that large。

 it would just be a giant headache。B。No。No， no so。Use the library。

So stuff that's interesting on a resume is something you've put time energy and effort into that's not something you do in every class。

Like every time I got a resume from a fresh graduate， they're like。

 I did the travelling salesman problem。 I'm like， that's garbage。

 Everybody does the travelling sales problem in 350。 I don't care。 Like， I know you took the class。

 Why are you telling， Like， this is not an interesting thing。

 So if you're going above me on doing something interesting with the project。

 that's a good thing to put on your resume， because it's something you can talk about that's。😊。

Unique to you that， you know， the thousand people who got their degree didn't all do that sort of thing。

 So anything like that'll be fun。 Like your senior design project is designed for that。

 Like here's a unique project that you guys put 2000 hours into to get off the ground across two semesters。

 like that's a really cool thing you can talk about your your stuff for that。

 Like even things you do in 350。 it is boring because everybody does them in 350 right it's basically standard across all this maybe not all the schools。

 but like。Everybody does these puzzles， that sort of thing。Yeah， I mean。

 if you want to have a working Connect4 game， maybe it's not not the most interesting thing here。

 but you know， maybe with Connect4be like hey look， I built a connect4 game and you can play it。Yeah。

 I don't know how many people do that one， but you could talk about it。Again。

 I wouldn't have hired someone because they wrote Connect for you know。

 if you go publish an app on your own that does connect for and you' like that hey。

 I've taken it across the finish line to get an app published， that's kind of cool。

 I don't know if I mentioned we hired a guy。 He had published an app for guitar tuning。

Like his had nothing to do with his background。 he was a programme。

 but like he wanted to figure out how to do all this stuff。 he never worked with mobile。

 his company didn't do mobile， and he just wanted to go do it out。

 So it showed some initiative that he's able to go across， you know。

 it wasn't an amazing app or anything like that。 But it was cool to see he was curious enough to go do the whole process。

 that sort of thing so。All， awesomely folks take care， I will see you Tuesday then。



![](img/0b1fc2c8dbc4dd9e9c6cc85820740939_83.png)