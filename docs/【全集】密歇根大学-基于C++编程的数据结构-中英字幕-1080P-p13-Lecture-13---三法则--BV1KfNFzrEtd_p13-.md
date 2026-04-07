# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p13-Lecture-13---三法则--BV1KfNFzrEtd_p13-

Hey folks， sorry， I'm going to miss you today。 So I'm going to do a video here on copy constructors。

 copy assignment operators and destructors。 So we were looking at classes that allocate new memory。

 Note this is the wrong。 Now this this one's in here。 right So we allocate new memory here。



![](img/586d1fa08fa376ba0e83c8126a027753_1.png)

So。The problem comes to be when classes use dynamic memory。 So we're going to add a new class here。

 Let's add a new header file for。 let's just do assignment。

 We're going to start with a basic one here。And this my class assignment is just going to have like the name of the assignment and then the score here so the private section。

And little public section。So we'll have an int for max score。 We'll have an int for score。

 and then we'll have a strengthening。Okay， here' our namespace。Andder。Cool， includes string， sure。

Clude。Allright， now we get that。 So we need some sets and getss for these。 Now， again。

 I'm feeling rather lazy。 So we'll just ask the chatbot to do it for us。



![](img/586d1fa08fa376ba0e83c8126a027753_3.png)

And that's fine， we can cite our source。generate。Something get。Functions for this class。



![](img/586d1fa08fa376ba0e83c8126a027753_5.png)

And see we get here， that was our prompt， right， so we'll cite in here。UMGPT。Please generate。

 set and get functions for this class， and you know we copy pasted the rest here。

 but that should be fine。

![](img/586d1fa08fa376ba0e83c8126a027753_7.png)

That's he gets's thinking about it I'll copy it all here， might as well。



![](img/586d1fa08fa376ba0e83c8126a027753_9.png)

And we've got to comment all of that， there we go。All right， so there's a prompt and here we go。

 here sets and gets。

![](img/586d1fa08fa376ba0e83c8126a027753_11.png)

I don't want have to write those myself here。 and those comments are ridiculous。 Like yes。

 I know that's together。 I know that's the ce。 they irritate me， so I'm going to take them out here。

 It's fine if you want to leave a man。 It's not going to hurt anything， but sure。



![](img/586d1fa08fa376ba0e83c8126a027753_13.png)

All right， so we can get scores。This is a pretty basic class。

 but then what we want to do is we want to have a grade book then that has a list of assignments here。

 So let's add a new header file。Okay， this will be our well let's， let's make this student， right。

 we'll start with one here。 So we'll have student then so the class for student namespace。Standard。

 and we want to include strings。's only so fun。Sting。So class for student then。

Has a private section and has a public section。What student has then is I want a dynamic array of assignments so I want an assignment pointer for my assignments here。

So we got to include assignments。これ that。Ssignment。

I want some dynamic list of assignments that I can go add to I don't want to have say hey。

 there's always going to be 50 and this LK50 this can essentially add as I need them here and then we will have a string for name。

Really， that's probably it right， so then public， oh sorry， void get name， note set name。

To a string name。Well， this one's probably fine enough with his name。Es the name， again。

 this is our pointer right to the instance here， that's why we use this arrow notation again here。

 and then a string forget name。Turns name。 Now， get assignments and set assignments is not really something we want to do here。

 Right， Maybe we want to get the list of assignments。

That might be something we want to do here so maybe we have an assignment pointer， get assignments。

And maybe that returns the assignment pointer。 Sure， we could do that。

 but we don't really want to set。 really， what we want to do is have an add assignment here。

Given some assignment。And really， we just need the reference to that assignment if we wanted the whole copy。

 you can make a whole copy， depends on how you want to handle this here。

 it might be nice to make a copy。 It might you know if we don't want it to be modified after we want to make a new copy so that we have access to it if you just give me the reference and I store that reference。

 then you can go change that some other time in memory here， we might run into some trouble。

 and then we also need our constructor， right we need to initialize this memory here。

 so we're going to make a constructor for student。Maybe we take the string for name。

 Maybe not doesn't super matter too much here， but our construct then says， hey。

 let's make assignments is a new。Assignment array of size。 What。 And， you know。

 maybe we start with 5 or something。 You know， we can， we can come up with。

Whatever size we want to have here。 So if we know how many we have。

 we probably should be keeping track of that here。 right， So if we have room for5。

 I should know which one we have or how many we have here。 So it' current。Number of assignments。

And then rate our construct's job is to give our attributes values， we'll set that to zero。

 and they'll set name to nothing to start。So we set our values for our attributes in our constructor and we initialize this memory。

So this will create and allocate new memory here on the heap。

 So one of the things we said is when I delete this student object。

 I want to make sure I go free it up to free up that space so if we don't free it up we're going to be leaking some memory here。

 let's just crank this up to like 5000 for a second here and we'll go back to our main class and we'll go do some silly things and make some students right So let's go include student。

Here。And I will go make some students， I don't know， so for student。

The zero student is less than 500。Student plus plus。And then we'll make a new student。

 So when we make an instance of student， it allocates that memory here。

 So we're going to say students。Student。We don know we need the parentheses right to create our student。

嗯。Oh she declared in loop， maybe that read。Oh， again， I can't use that one here， so this is our。

Student how about student number？There we go， student number， goodness as bad copy paste。Alright。

 now I can make a new student here。 So as we're going here， I I put this in debug mode。

 we should see it's going to start。Allocating more memory and using more memory every time here。

So right now our memory usage is at what does it hear？开到门？Is it not cooperating right now？

What's a do， reset。AndRe。I don't know。 Let's see。 Let's continue。 Go to the next one。 Ay。

 there we go。 Okay， now we see it was moving a little bit here。Being cranky with us。 Why。

 why you being so cranky here。All right， reset， come on。And continue。 There we go。

 So we see it's jumping up as we go， right， So using so much memory， using so much memory。

Going on and on and on， our memory is increasing。

![](img/586d1fa08fa376ba0e83c8126a027753_15.png)

Give me one second here。

![](img/586d1fa08fa376ba0e83c8126a027753_17.png)

Alright， and we're back。 So we're just see we're memory use is climbing and climbing and climbing as we make more and more of these students here。

 It's just gonna to keep on going up and up and up and up。 you know。

 we're not allocating huge amounts of memory at 500。 But it's gonna go up here。 So want to stop that。

 So for that to clear what we need to do is add a destructor。

 That says what do we do when we're done with the student when we want a garbage collected here。

 So it's the tilde character， which is the shift accent， which is fun。

 and it goes in front of the name of the class here。 That's the destructor here。😊。

So what do we do in here， what to clear this up， we just want to delete the array of assignments。



![](img/586d1fa08fa376ba0e83c8126a027753_19.png)

And then we shouldn't have that memory leak anymore。



![](img/586d1fa08fa376ba0e83c8126a027753_21.png)

And then when we run it， we shouldn't be leaking memory anymore because we're taking care of that when this student object goes out of scope。

 we'll go and take care of it， and it's going to work out really nice for us here。



![](img/586d1fa08fa376ba0e83c8126a027753_23.png)

So let we continue and run this on a bunch and we're not leaking memory so we're not increasing。

 increasing， increasing increasing because it goes out of scope it gets cleaned up here for us。

 which is nice。And then if we wanted to specifically make a pointer of that one and delete that one。

 the distract would also run， which is fun So if we go through and say， hey。

 you know my student pointer student equals a new student。Allocating our own memory here。

 then we can do whatever we want here， and then we can delete that student pointer here。

Student and if we put a break point at the delete point here and run it。

 we'll see when we step into our code here that it goes to the deor。 So when you delete。

 it calls this deor method here。 So we can see that one happening， which is fun。

 So that's the delete。 right This one's important。 if we're allocating memory to free it up when we're done。

 The next thing we need to do is figure out how we make copies of these things here。

 So if I go and make a student again， I want actually want 500 of them here。

 So we'll just make a student。 And before I delete it here， we'll leave that。

If I wanted to make another student here。 So here I will say student， how about like set name。

To Eric， so we have one student， and I'll make another student， student pointer。

 another student equals a new student。So if I wanted to make a copy of this one here， if I said， hey。

 this student is equal to this student。My student pointer equals another student point。

 I'm going to have two pointers pointed at the same location that's not actually going to make a copy of this one here。

Or if we were just dealing with our regular objects before we dealt with all the pointer nonsense here。

 or we can say， hey， my student pointer equals a new student here。Again。

 this gets a little silly with our pointers here， but also， hey， they de referenceenced。

Another student。So the value there equals my de reference to value。An studentent。

He change the value to this value here we're not going to get the copy we want to get here because。

Their。Internal arrays are going to be the same。 So if we went and added some assignment， right。

 so oh we never finished the ad assignment here， Do for student。

We get added in our number of assignments。 if we have to do anything here。 So first we want to check。

 Hey， if my number of assignments， current number of assignments。Is less than。

our max was what we'll put that back to something more reasonable here， like five here。

 or maybe we make this a value here like int。Max number of assignments。Assignments here。

 and then we can use that。That one will equal five， these are maximum number of assignments。

So as long as we have room here， again， we haven't figured out the resizing bit。

 but we can tackle that after。 Then I'll say my assignments。

Aray that is a dynamic array index of my current number of assignments equals the assignment。

So store the value at that location and then take my current number of assignments plus plus。

 technically， you can put that in here。 I just think it's ugly。 Some people really like that。

 but that's okay。And we'll add one to that assignment right。

That's it so now we can go add that assignment in here。 so if we go。

 let's see we had a get assignments for're returning that。Now we want to say， okay。

 so before we make that copy here， So we'll make the student we'll say a student dot a assignment or arrow a assignment。

 and we need to give it an assignment here。 So let's give it an assignment。Signment。

But we should make an sorry。 We should make an assignment for So assignment。Assignment。

And then assignment dot， I don't know what set name here to test assignment。

 We don't really need to do whole lots of interesting things here。

 So we'll probably leave that and then we'll give it。 Here's your assignment。

So we'll add the assignment here， we just made just a test assignment and we get it back out。

Then we'll need to make sure we can get that pointer of assignment， so an assignment。

APoiner for assignments is going to equal my student。Arrow。Get assignments。

So I've got that pointer and I can loop through a really the first one here then so if I just want to see out my assignments at0。

 right， index0。Get name， I'm sorry， assignments get name。Here， add an endline。

We should get back out the test assignment。 we made an assignment， added it。

 we got the assignments back。 We got the pointer， said， hey， give me the first one， get name here。

So we be able to go and get our test assignment。 So we got our test assignment back out。

That's working well so far。 Now， we wanted to make this other student and make a copy here， right。

 So say， hey， I want another student to equal this one here。

 So let's go and let's just move it down here。 down here。 Okay。

 I want another student equals a new student。Sure， I don't really want another one though。

 but what I really want is to be a copy of this student here。Right。

 and that that could be a little bit annoying。 Maybe we， how would we say student。嗯。Yeah。

 we would just assign a student， right？Match a student。 And you see right away。

 if we have two pointers pointed at the same location。

 we got issues because they're going to match here。

 So now if I go do another student and get the assignment。And we want to。Soll beops assignments。

 there we go， assignment pointer。This's going to be my another student。

 get assignments and then grab the first one and get the name back out。



![](img/586d1fa08fa376ba0e83c8126a027753_25.png)

It is test assignment， looks like we have a copy。

![](img/586d1fa08fa376ba0e83c8126a027753_27.png)

But we don't actually have a copy here because we change one。

 we're going to change both of them here。 So it's not really going to do what we want it to do with two being pointed。

 two pointers pointed at the same location。Is just not going to work for us。

 So what we can do is we can add these new things， and I don't know if you saw when we make a student here students。

Student。And you set hitch of parentheses here， you get two options we get the default constructor and we get this。

Other student reference here。 So this is known as the copy construct。

 So there's a default copy construct that says， hey。

 I want to make a copy of this other student so we can make a copy of that student here。

Then given my student reference， I remember a pointer is a reference so we can give it that student reference here。



![](img/586d1fa08fa376ba0e83c8126a027753_29.png)

I' was going to make a copy。

![](img/586d1fa08fa376ba0e83c8126a027753_31.png)

Cool， so now let's see if we did we set name。 now， I should be able to do another student。

Set name to test。And then we'll print out their name as well， so we'll get their assignments。

 we'll get their name。Another student。Good name。And line here。 So this is our test student。嗯。

Another student name。It's this one and then we'll see out for the student name as well。

Let's just do the regular student name and see， did we get a new string value here。

 So here's my student get name。Right， so student should be Eric。 We made a copy。

 So it should have started as Eric。 But then we went to change the new one as test here。

 Let's see if we get。

![](img/586d1fa08fa376ba0e83c8126a027753_33.png)

E a contest。So the student's name is Test， another student's name is Test at oh。When we change one。

 it changed both。 right， We didn't actually get a。Copy we have what we know what we call a shallow copy。

 right， two items pointed at the same location here。 It's not working well for us。

 didn't actually do anything。 We don't have any code here that says this is what you do。

 So over insidebook has's got this nice little section here called the rule of three So really anytime we're doing a destructor。

 we also want a copy constructor and a copy assignment operator。

 How do we make copies when we're dealing with dynamic memory here。

 because we get these default ones here。 But all it does is copy the value。

 Remember the value of pointer is its memory address。

 So if we just copy a pointer by value to make a new new object。

 We now have two pointers pointed at the same location。 It's not going to work for us here。

 So in same idea with this default assignment operator or copy assignment operator it's not going to work for us So we need to add these couple functions for in our code。

 which is nice the deor， the copy of the copy。

![](img/586d1fa08fa376ba0e83c8126a027753_35.png)

![](img/586d1fa08fa376ba0e83c8126a027753_36.png)

Constructor and the assignment operator， copy assignment operator。



![](img/586d1fa08fa376ba0e83c8126a027753_38.png)

We're going to add them all in here。 So we're going to go over to our student class。

 We're going to add those in。 So then our student constructor。

That takes a constant student reference。I don't know， student or something。

What do we do for this one， Well， if I want to become a copy of this one。

 I need to make my new assignments， right， I do all my same things here。

But then I need to go through and copy off the student once here from the other student。 So for。

This is going to be。Or we need the assignment。So assignments to copy is going to be my pointer。

 So an assignment to pointer， assignment pointer of。Ssignments to copy。

He's going to be that student reference we were given got assignments。Pointer。

assignment it would be nice if I could spell these things right here。Assignment。

 so an assignment pointer， we're going to call it assignments to copy will equal this one。

 So we're going to start looping through their assignments here， right？

 So then I can say for in index 0。Index is less than。I max number of assignments。Index plus plus。

 and then we'll take my array and assign the value from their array。 right， so my assignments。

At the index。Will equal the assignment to copy。Signments to copy at the index。Go through。

 take theirs， copy it to mine， take theirs， copy it to mine， take theirs， copy it to mine。

 take theirs， copy it to mine right so this is how I can make a copy of those values here。

 Now I probably also want the right the same current number of assignments as well right so this will be my student dot。

Current number of assignments。 So you pass me the student。

 I'll copy its current number of assignments， you pass me the name and I'll take its name。

So we can go and get the copy of these out here now。



![](img/586d1fa08fa376ba0e83c8126a027753_40.png)

![](img/586d1fa08fa376ba0e83c8126a027753_41.png)

Let's see。 So now it should didn't do it when we。It might be because we're using a pointer and gets really obnoxious was the easier no student。

So that's going to be the de referenceenced value of student right should be another student。

 And if that's not a pointer， it's I'll just dot notation here。DotIs this going to do it for us。

s try。Gets really obnoxious here。There we go okay so using the non pointer notation worked that way。

 I think if we want to use the pointer notation， I can go back and say hey。

 this is a student pointer， we would use the new notation equals a new student given the student a copy here。

Then I can use my arrow notation again。Here and this should work out for us here。

And we want to get in the habit of using pointers。 it's a good habit， good practice to get into。

But I need the de referenceenced value of this student here right， there we go。



![](img/586d1fa08fa376ba0e83c8126a027753_43.png)

I'll try that again。And we get error contest。 So now we have two we have an actual copy here with this because we made the copy constructor。



![](img/586d1fa08fa376ba0e83c8126a027753_45.png)

So we're gonna go with the copying instructor in our project。

 we have to go through and do it this way。 Again， this one's not variable at this point。 it can be。

 you can just go off your current number of assignments and size it to its current size。

 we have to distract some other values。 And then the last one we want to do here is the copy assignment operator。

 So when we use that equal sign we say hey， this one equals this one。

 we don't want to make that shallow copy and say hey all my values are going to match。

 we want to go through and make a deep copy。 This says okay make a new instance if dynamic memory here。

 allocate some new dynamic memory and copy them over to the new one here。

 So the syntax is a little funny It returns a reference to an object。



![](img/586d1fa08fa376ba0e83c8126a027753_47.png)

![](img/586d1fa08fa376ba0e83c8126a027753_48.png)

Given a constant reference to the other object。So it's the reference to a student。

For operator equals， given a constant student reference。What does it not make here。

 the same name of its classped I screwed up here。 Oh， that's backwards。

 There we go student reference there。Using the operator equals given a constant other student reference。

 So the only thing we want to be careful with these ones is that we're not trying to copy ourselvess。

 we want to make sure that were the student you gave me is not the current one here。

 So most of the time when you do these here， there's a quick little check we're gonna to do here that says。

 hey， I am not that one。 Oh， it's not in the rule of3。 Let's go back to the copy assignment operator。

 I'll just go shamelessly copy paste their code here。 So we go and check to see， hey。

 if we're not theirs If this is not the object to copy here。



![](img/586d1fa08fa376ba0e83c8126a027753_50.png)

Then we want to go through and do that， right， So if。



![](img/586d1fa08fa376ba0e83c8126a027753_52.png)

Remember， this is a pointer， does not equal the student。



![](img/586d1fa08fa376ba0e83c8126a027753_54.png)

And then we need the。Reference here， right， the object copy reference。

 So if this pointer doesn't match。

![](img/586d1fa08fa376ba0e83c8126a027753_56.png)

What this value is right， where is this memory reference because my pointer。

 all the value it is is a memory reference。 So if that memory reference doesn't match this memory reference。

 then we want to go ahead and copy Otherwise it gets where you're trying to make a copy of a copy and funky stuff is going to happen。

And what's interesting with this one is when we're done， we're going to return a student reference。

 right， which really is just your pointer， the de referenceenced pointer here。

 So we are going to go and change our current value。 So if we're going to make a copy。

 We first need to go and delete our assignments because we were a student or we were we were an instance of student。

 we had already run our constructor right because this one existed So I need to go delete this memory for it up here。

 then I can go take my。

![](img/586d1fa08fa376ba0e83c8126a027753_58.png)

![](img/586d1fa08fa376ba0e83c8126a027753_59.png)

Number of assignments， current number of assignments。

umb of assignments is equal to the student current number of assignments。

We can take my name is the student that name。Then we need to go through and loop and do the same thing again here。

 right， so make our assignments to copy。So but before we copy them right。

 we need to go allocate that new memory。 right， We deleted this one here。

 so we need to go make new memory for us here because we wanted to free what used to be there and get rid of anything that was there before。

 then my assignments。Equals a new assignment array size of my max number assignments。

Then I can go through copy them over here。 So this way I can use my assignment operator。

 So we'll go back to our little code here。 So instead of it equals a new student using the constructor。

 now I can say， hey， I have one more student。 So a student。Pointer third student。

Equals a new student。 we'll just make an empty one。 and then I can say。

 or I think we can even assign it here。 So third student equals another student。嗯。

that I think that'll do the assignment operator，'s try and see。

 let's see if this goes into our assignment operator code。Let's run into the demon wheel and step in。

Did not step into shoot。 Okay， so they gave us the same is at the same pointer then。Yeah。

 we wanted the。De referenceenced value of this one。 I'll shoot the reference of this one。

 It's really annoying。 What is the。

![](img/586d1fa08fa376ba0e83c8126a027753_61.png)

Yeah， just equals， okay。Copy using the copy sign an operator。



![](img/586d1fa08fa376ba0e83c8126a027753_63.png)

When we start using pointers， it gets confused sometimes here。 So let's。

 let's skip that then we'll say， hey， student student equals。

And this will be the dereenced value of another student that went on to do it。 Let's try that。

So we step into now we get our。Here's a copy constructor。 Let's see。 Let's keep going。

Tppping over assignments， come on。And stepped into， oh， this one ran the copy constructor。

 That's interesting。 It didn't run the copy assignment。 Oh， because we didn't make it first。

 So we make it first， student student。

![](img/586d1fa08fa376ba0e83c8126a027753_65.png)

![](img/586d1fa08fa376ba0e83c8126a027753_66.png)

Then third student equals another student。 Let's try that one。

The order in which we do this is annoying。 Oops， student。 Oh， we'd never returned this。 There we go。

 So it's that's weird didn even compile。 I think it because it crashed here。

 So then we're going to return to dereence this。 I mentioned that and then forgot to do it。

So return the dereence this。Now， when we step into our code here。

 now we get the operator equals code because we're saying， hey。

 this one that already exists equals this oh that's the wrong button equals this new value。

And it gets a little wonky， It's a little weird thinking about which one runs what？But it's okay。

 it just takes a little bit of time， we'll get through it， but as student that exists。

 we want to give it a new value right versus making a new instance kind of in line here。

 that's awesome。

![](img/586d1fa08fa376ba0e83c8126a027753_68.png)

That's lots of fun。 We're gonna practice of these。 Don't forget。

 We want to do the dynamic sizing here。 So when we're looking at。😊，Changing it here right。

 how do we add more room to it dynamically allocating our changing the size of our dynamically allocated array so we' want to work on for the project so as we go through call Can again here。

And look at that because we make our trainer and the trainer has that dynamic list of fighting pets。

They'll pull up the assignment。So we're not going to automatically go and make more room。

 but we want to be able to add more storage when we want to。

 again probably related to some sort of leveling up， but again。

 that gets to be more complex than we really need to at this point here。

When we need to make more room， then we just need to increase our size right。

 And then we do the copy of all of those into the previous array， making sure we deleted。

 I'm sorry into the new array， making sure we delete the previous one once we've copied out of it here。

 right， there's some steps you can follow through。 So if you have any questions， thoughts， concerns。

 let me know。 So I wasn't able to see you today。 but I'll see you on Tuesday and we'll have a lot of fun。

 take care of folks。

![](img/586d1fa08fa376ba0e83c8126a027753_70.png)