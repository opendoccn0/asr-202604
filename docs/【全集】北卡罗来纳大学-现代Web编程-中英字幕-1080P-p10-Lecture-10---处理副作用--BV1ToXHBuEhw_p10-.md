# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p10-Lecture-10---处理副作用--BV1ToXHBuEhw_p10-

All right， everyone。 It is now half past three， which means it's time for us to get started。

 Welcome backcom 426 Moern web programming。 We're now at lecture。 This is lecture 10。

 So give everyone a chance to settle down so that we can get started with some announcements。

 Great so our first set of announcements， great job on the two readings。

 We're going to be going through the process of grading those。 I know that it was it was long。

 but we don't have a reading now for a while。 So you don't have to worry we really just want you to kind of get a good kind of foundation for how a react create how we specify Ui and react as well as how we manage state and react so that when're working on more advanced projects and assignments。

 You'll be able to have a good foundation for that。 And speaking of assignments。

 If you all saw the notification that popped up this morning。 we have released the next assignment。

 which is a0，3 New York Times games。 and it will be do next Wednesday currently。

 that's that's the due date。😊，That we set at 1159。 So this is going to be。

 I think hopefully a fun assignments。 You're going to be creating both Wordle and connections and you'll have a working version of the game deployed by the time you're done。

 you can share it with others。 it loads in real previous puzzles from Wordle and connections。

 So I think will be pretty cool and just to kind of show what this might look like and what your final result will kind of look like。

 I do have here this is what you will see when you're done So you can see New York Times games you have a little thing at the bottom for your partners and you can play Wordtle。

 So Wordortle shows up。 you have a keyboard on the screen that you can type to make your guesses。

 I think there's an extra credit as well for adding a keyboard So like typing in a typing in a guess like so and you can keep guessing until you get a correct you get it correct and then it shows congratulations。

 etc。😊，And then there's also connections， which loads in a game。

 You can click on different tiles to see if you have something if you have something correct。

 I will not be able to do this， I think off of the top of my head。

 but I can click some random ones and you'll see that when you press submit if it's wrong。

 it'll shake。 And if you do get it correct and you go through it。

 you'll end up having all the colors show up and you'll win。

 So if you haven't played these games already。 I know they're pretty。

 especially world is very famous last few years， definitely check it out。

 I would go on the New York Times site and play these just that you know how these games work。

 And then you'll have the chance to go through this assignment。 All right。

 So I think it'll be hopefully， even though it's a longer assignment。

 I think the final result will be rewarding to have once you're ready。

 So kind of in that note here because this assignment is a little bit longer。

 it is a it is a pair assignment， you can work with somebody else。

 if you already know someone you can feel free to partner with them and get started。

 if you would like a partner because again， you want someone to work because it's longer assignment。

 but you don。😊，No， anyone， totally fine。 There is a link in the canvas announcement that takes you to a Google form。

 can fill out the Google form。 There's also some questions about like your general availability and your working style。

 And I'm going to try to match those well so that you kind of have someone with a similar maybe similar availability。

 know， similar kind of style of work。 And I'm going to release that either like either like really late this evening or tomorrow very early morning。

 So that you have the full amount of time to work with your partner。 Okay。

 one thing I'll note because I think it did come up。 there was， I think early on。

 there was a bug in in the thing where I made you like select a checkmark for every single row。

 So I have gone ahead and turn that off So it should not should be fine though。 All right。

 any questions there。😊，Great， okay， and then the last thing here， there's a quick note。

 So a02 is graded。 Everyone did an amazing work there。 There was one thing。

 There was some submissions that were counting correct because of the verll link that was submitted。

 And so one thing that I want to note here is that in ver cell， they give you two options。

 They have a first link， which kind of has it's not in the exact format that we say in in the rubric。

 So that's kind of your way of checking what is correct and what is not。

 because when you click on that， that brings you to the verll dot com like page for your project rather than the actual project itself。

 And so if you submit that link， we're not going to be able to access the project。

 because it will be we won't be able to see it。 So going forward。

 make sure that you submit the correct link， otherwise in this time。

 if you got a point deduction for a broken deployment， but it was because of that。

 you can create a regrade request， if you already created one。

 and it got decline for whatever reason， recreate it again because I didn't。😊。

Go through it myself so I'm kind of overr here if anyone's regrade request got denied submit it again and I will go ahead and count it correct this time。

 but after this make sure that you that you have the correct link submitted and there instructions on the new write up phrase03 how to check for this just go into an incognito tab and paste that link in if it fails and you know the wrong link if you paste it in and it takes you to your project and you know the right link Any questions there。

All right。 and re grades are open， I think for the assignment。

 so you can feel free to do it at any time。Allright， so with that。

 let's get started with our content。 So today we're going to kind of be rounding out our portion of talking about core react features。

 We first started out by talking about creating react components。

 this idea that we encapsulate UI and state together in these building blocks where for our applications as components。

 we talked about that on Tuesday。 And then on Thursday。

 we talked specifically about how we manage state using react U state hook。

 And this was kind of the main part of reading 5 and what it was really talking about。

 how using you state whenever we change a state in our in our app。

 maybe through an event handler or something like that pressing on a button。

 it renders our view so that it shows automatically our Ui changing based on the state so we don't have to set up manual kind of how we did in a02 where we have this controller section。

 the event handlers and syncing don't have to do any of that。😊，So。

 and then also we kind of talked about this briefly， this is kind of the same thing。

 right whenever a state changes， we're triggering a new render and once we rerender， right。

 we have a component function for our react component。 we rerun that function。

 It produces a new UI and then react will modify the dom to match our new UI right。

 so we we kind of concluded with that on Thursday。And so in total。

 we end up with this kind of relationship where we have UI and we have state and in react。

 whenever we change our state， it ends up automatically updating the UI。

 so we only really have to worry about that one direction and in this label one。

 we don't have to worry about the reverse because react handles that for us。Any questions so far？

Amazing， all right。So what I would like you to kind of think about now。

 we're going to be extending extending this model a little bit， which is that in a 0。

3 New York Times gamess， we are going to be loading data from an external API or from an external resource So in order to create a new connections game you're going to request for a new game and it's going to give you kind of what the answer is that you can then the game can be played or in Wordle。

 whenever we are trying to load a new word or when we load a new game right we should get a five letter word back that says this is what is the answer that the user is trying to solve for。

😊，And so if you remember back， this is kind of what we use。

 this is back in the asynchronous Tpescript lecture。

 this is the tool that we use to actually load external data right we use this fetch a call and fetch returns a promise and so we have to use the dot then functions to once a network request which might take a long time to kind of give an answer back once we get an answer back。

 we will convert it to JON and then do something with it。😊。

And so I would like to do here is open up this example。 and you can follow along as well。

 You can go to this link。 go dot uC dot EDu slash 4，26 L 10。 Or if you have the slide open。

 you can click on it。😊，And this will take us to stack blitz here。 and in stack Blitz。

 hopefully stack Blitz is working today properly。 So it's going to take a minute to kind of get us set up。

 There we go。 So we have our app。

![](img/c428a28c3278f1e53710d28db478088c_1.png)

And the way that I've set this up is I've actually connected to the API that you'll be using for Wordle。

 So you can see here there's this URL Https comp 426 Apis do verll do app slash API slash wordle slash random word。

 that's kind of the route。 Once you make your request this route。

 it gives us back a random five letter word that this game is going to be for。

 And if you notice in my code here that I have that I have kind of written there is this block for in here。

 this then block where we show an alert to the user。 So you can see here that I loaded my data。

 And now I end up with this alert showing this word。😊，Right， now。

I want to also show you here that I have a state that I have created called counter。😡。



![](img/c428a28c3278f1e53710d28db478088c_3.png)

And I have this counter state。 I also have a button that says add one to counter。

 And whenever I press this button， I want my counter to update right。

 This is a standard state kind of like what we talked about on Thursday。 And so I want to show you。

 though， that here when I press this button， add one to counter， right。



![](img/c428a28c3278f1e53710d28db478088c_5.png)

You'll notice that not only did my counter change， but also I got a new alert。

 I ended up getting a new word back from my API。 You can imagine that this might be a problem。

 So in Wordle， for example， if I if I have a puzzle that my users trying to solve and they make a guess。

 I want to update my， you know the grid to show them what their guests result was。

 I don't want to get a new word and then end up of restarting the game somehow。

 And so this is we've seen something like this before in last lecture。

 And so this is maybe a little bit of a warm up question。

 But I'd like you to discuss with the people around you for a few minutes。

 why do you think that this shows up every time that we change our that we change our counter。

 Why do we get a new alert， why do we get a new word。 So that's question one。

 the second question then that I want you to follow up with is what happens or what do you think would happen if we。



![](img/c428a28c3278f1e53710d28db478088c_7.png)

Added a state for the word。And when we load our data。We set the state to be that word。

 What would happen in that case。 So what this would look like。

 and I'll kind of write it out here might be something like con。wordor。And then set word。

Equals you state。And maybe this is just a empty string to start。 and then I use my fetch call。

 so I fetch。And then I'm going to kind of abstract all this out。

 you can assume that there's a URL there that we convert it to JSON so we get some result back。

Results。And I call set word。With the result。Do you think that this will solve the problem what will happen in this case。

 So I'd like you to think about both of these things。

 I'll leave the code up here and spend 35 minutes on this。

 then we'll come back and talk about it together。😡，All right， everyone。Sorry， Mike's not on。

 There we go。 Alright， everyone。 I had a chance to discuss this。

 So does anyone have thoughts on at least the first bullet point only。

 So why does the alert show up every single time based on the code that we had that the button was pressed。

 Any， any thoughts here。Yeah。😊，exactlyactly， up。 So this is kind of what we talked about last time on Thursday。

 which is this idea that remember every single time that we change a state。

 we rerun the body of the component function。 right， So if I go back here to my， let's see if I can。

😊，There we go。You can see here that this fetch call right is it's not in any state。

 which means that every single time that we we change our counter。

 we rerun this function from top to bottom and therefore we call fetch every single time that we do so So correct right Any thoughts then on the second version。

 and I know I apologize， I deleted it。 But if anyone remembers。

 we create a state and then we use the fetch and then we set the state Any thoughts on on if that would maybe be a valid solution to fix this problem。

Doesn't have to be correct and he thought there was some good discussion。

 so I know that some people have it。Okay， yeah， yes， yes。Yeah。好的，嗯哼。

Se word but then while saying the word going recall function again exactlyact， yes， perfect。

 So the problem with that again， we say that we run our function。 every single time。

 our function body when a state changes。 And so because this is a synchronous and we have a promise。

 our set our set set word function is going to be called every single time that we render and calling set word is going to cause another render。

 So I'm going to show you this。 So if I say con word set word equals use state with an empty string。

 And let's say that I now just。😊，I'll do window alert word， which is our state。And then actually。

 how do I， I'm trying to think， what is， what is the right way to go about this。

 I think I'll I'll window alert， and then I'll set the word。 So set word。Set word。Word like this。

Okay， and I should do JSON Dot word。And then do this。

So I'm trying to make sure that this doesn't air out。 Okay， I think， I think this is fine。Yeah。

 this is fine。 We'll just not use this variable。 I think it should be fine here。

 And so if I refresh my page， what should happen here， and I might have to refresh stacklets again。

 because stacklets sometimes I've noticed when I， when I readrun these things。

 it doesn't actually do anything。😊，Let's boot up。Installing。



![](img/c428a28c3278f1e53710d28db478088c_9.png)

There we go。 So you can see we have vague。 And if I press clothes， we have shear。

 and if we press clothes， we have fros。 and it just is an infinite loop over and over again。

 right because again， we're calling set word which triggers a render and we just have this infinite process。

 right So there must be a way then we kind of we know these two things we know that we have states in our toolbox and we have these components。

 And there should be a way that we can load data in。 And then keep that data there。

 but we don't want to keep fetching it every single time that some rerender actually ends up occurring So again。

 the problem here and this is going be difficult for me to there we go。😊。



![](img/c428a28c3278f1e53710d28db478088c_11.png)

Close that。So again， the problem is that every single time a rerender occurs。😡，The function reruns。

 And so any statement that we have， any functionality that we have in our component just gets rerun every single time。

 which which might not be the correct what we want in in many cases。Right。

 and I think this is what I said， right， So when we， yeah。

 if we want to load some data from an external system， for example。

 when our component loads and then have it persist on future re rendernders。

 So I don't have to keep duplicating it。 We， we do not have a solution for that right now。

And so what this is known as in this type of problem that we have and this is widespread in the web web community。

 So it's not just in react。 There's also other frameworks。

 other tools that refer to the same thing because this is often something that comes up。

 might be called an effect sometimes just called a side effect。 So in this case。

 what we have here is known as a side effect。 So definition for a side effect is just any any action that our component takes。

 that is not part of this loop of changing a state and then updating the UI。

 we want something to occur outside of that re rendering process that is known as a side effect。

 So you can see here， we have our component。 we have our we have our two arrows for updating our state and changing Ui。

 but loading data， if we want to load data and save it。

 We don't necessarily want that to trigger a side effect or sorry， trigger a render。

 We just want it to happen once。And there are three main cases where something like this we might end up being triggered or that we want something like this to be triggered。

😡，The first one is kind of the case that we already have。

 So most of the time we do not need a special case for this。

 This can just be done in our in the way that we have been working with the state。

 which is every time a component renders， we want some action to happen So there's nothing。

 There's no real special case here。 That's kind of what we already have。

 We want to try and prevent that。 the second situation is the one that we are after。

 which is that we might want some code or some functionality run， the first time a component renders。

 But then on subsequent renders， we do not want that functionality to repeat。And then。

 the third case。Is maybe we want some code to run only when specific states。

Out of all of the states that we have in our component change。😡，An example of this might be with。

 for example， Amazon dot com or any product listing。

 So maybe I have a search bar or I have some filters that whenever I change the filter。

 I want to or like type into the search bar， I want to change the results of what what the user actually sees So maybe we load some product list to begin with using a fetch。

 but then later on， if I have some user interaction and I select a filter。

 I want to rerun that fetch。 But only when the filter changes So if the user has any other interaction such as adding something to the cart or doing anything else。

 we don't want we don't want to reload our data， we only want to reload it when a filter changes。

 So that's kind of our third case。 is that we want to run some functionality when only maybe a few states or one state in our in our component changes。

 but none of the other ones。😊，And so in react， there is a very nice tool that allows us to do this。

 which is known as the use effect hook。 It looks like this。 You have a function called use effect。

 And inside of use effect。 you pass in a avoid function。 So a function that doesn't return anything。

 And that， well， yeah， I think we'll violate that in in a moment。 But for now。

 you can just think it's just a function。 It does some， It does something right。

 maybe fetching some data。😊，We put it in there。 And that is how our use effect works。 it doesn't。

 We don't save it necessarily， to anything。And we can handle the nice thing with use effect is that we can use use effect for the three different cases of I'm handling a side effect that we mentioned。

 The first one， we want to run some code every time a read render happens。 The second one。

 the most common one that you'll probably see is we want to run some functionality only once。

 And then the third time when we want to， maybe we want to run it only when some states change。

And so you'll see that it ends up looking like this。 These are three different cases。

 We have the first one here running on every re rendernder where we just have our basic use effect hook。

 we have our function。 Our second case here， we not just only have our function as a parameter to use effect。

 but we also have an empty array， we'll get to this in a moment。 And then the third one。

 when we when we want our code to run when certain states change。 We have an array。

 but the states that we want our code to be dependent on are passed in into that array。

 And so this array here in case 2 and3 is what's known as the dependency array。

 The idea is basically saying that well， in our base case here with use effect。

 we're going to run that function that we pass in every single time a read render happens or we can supply a array。

 and anything only when the things inside of that array change。

 do we want to run this code So in the case over here， only when this one。😊，State changes。

 Do we want to rerun our code。 And then the case that we have an array will we pass nothing into it。

 we're basically saying that no matter what other states change， we don't want this to rerun。

 It's just going to run once。 And then it's not going to run again after that。Right。

 are there any questions so far here， we're going to see some examples of this soon。😡，Greaten， okay。

So I think let's go back to our example in stocklets to kind of see this work here。😡，So。

 let me go to。My same link that I had and I hope that it didn't save the infinite loop version because that might be a bit of a problem breaking out of that Okay。

 good， we're back in our original version here。And so let's use use effect to try and load our word just once。

 When we load our component， we want our game to load the word。 And then after that， we。

 whenever we change our counter， we don't want our word to rerun， right So given that scenario。😡。



![](img/c428a28c3278f1e53710d28db478088c_13.png)

![](img/c428a28c3278f1e53710d28db478088c_14.png)

What type or which use effect do I want to use， I want to use a use effect with no dependency array。

 one with an empty one or one with something in it。 Any， anyone have thoughts on this， yeah。😡。

Empty exactly， right， because we will want this to load the first time that our component renders。

 but not other times。 So I can use just by typing in use effect here。

 And I will first add in a function。 This is a function that contains the functionality that we want to run only once。

😊，And so my entire fetch call here， I can take this and move it into the use effect like so。😡。

And then the second thing here is， yes， I need to also add in my dependency array。

 but it's empty because we only want this to run on our first render。

And so now if I and unfortunately， because I think this is broken again from what I can tell， yeah。

 I should probably figure out I think the problem is is that it's it's slightly unreliable in safari。

 so maybe at some point in the semester， I'll learned my lesson and not open this in Safari so。



![](img/c428a28c3278f1e53710d28db478088c_16.png)

That we don't wait around for stack blitz。 There we go。

 So you can see the first time we load our page。 It shows a word here。😊，And then I press close。

 And then every single time now that I， I add to my counter， it does not end up changing。



![](img/c428a28c3278f1e53710d28db478088c_18.png)

All right， I'm going to now extend this example to create another state here for our。

 let's say counter two。😡，And I'm going to add a button for add one to counter two。

Just to show you how we can limit this to only run when we change a certain state。

 So let's say in this case， that I don't want my and actually I should put counter and counter2 here。

😡，There we go。 save。 and unfortunately， think we're broken again。 Anyway。

 So let's say that I want to right， run this particular alert and refresh my data only when the second counter changes。

 but not the first one。 How would I modify my current use effect to， to make that functionality work。

 Any thoughts。Anyone want to。Yeah。Yeah。Exactly， yep。

 because this array again tells us it's the list of items that says when anything in here changes。

 this is going to trigger our code， and so we want to just put encounter two in here。😡。

So I'm going to save and I'm going to refresh my page here。嗯。Also， I want to say last semester。

 this did not happen。 So it it must be a newer thing because I feel like I used。

 I used fact blitz and we didn't have any bugs， but this semester we're having some issues。 Okay。

 there we go。 So we have proud show up here and notice that when I change counter one。

 nothing happens But when I press change counter2， we end up running this Okay。

 so this is a way to kind of have code run conditionally as states in our program change。😊。



![](img/c428a28c3278f1e53710d28db478088c_20.png)

Are there any questions here？All right， perfect。 So want to make sure we never missing see anyone。

 nice， Okay， so we've introduced use effect。 and we've particularly used use effect with fetching data。

 right， because this is one of the core use cases of use effect。

 especially in your game in worldle and connections。

 We don't want to be reloading a new game while users are playing。

 So we want to make sure that we limited to only load once when our page loads。 And so therefore。

 we need a use effect hook。 And there are many cases where wed want something like that to happen in a lot of websites that we load some data。

😊。

![](img/c428a28c3278f1e53710d28db478088c_22.png)

And so let's jump forward here。Fettching data is our main example of where our side effects or use effects are useful。

 Another one is setting up global event handlers。 So you already saw in the reading and also in in our last lecture。

 that we can in TSX directly apply event handlers to components。

 So instead of having to manually create an event handler on a button I can simply have something like button and then on click like this。

 and then pass in some function into this， So that works， except there's a special case。

 because there's some type of events that happen on the global window， For example， keyboard。

 clicking on the keyboard is one because when you click on a keyboard。

 it's not specific necessarily to any particular component is' just a global event that happens。

 another one scrolling。 So if you have some animation depending on when when you're scrolling。

 that's not dependent on any particular component， that's like a global event handler。

 And so if you're setting up a。😊，Global event handler。

 where you need to do something like window dot a event listener as your code。

 you might want to do that in an effect。😡，And again。

 the reason here is because we want to create an event handler once。

 but we don't want to have and keep adding know redundant event handlers every single time a state changes。

 we could end up with hundreds of event handlers then which are can slow down our site。😡。

And also that's a bit of a hint because again， one of the extra credit parts of the assignment for Wordortle is actually getting the keyboard to work。

 so a little bit of a hint there in terms of what you might have to look at to get that working。😊。

And again， already said this without use effect， you'd end up adding a new event handler every single time you rerender。

 Another one is storing and loading data。 One thing we didn't necessarily talk about yet。

 and it might and actually I think that this is in this was implicitly in your pixel art make assignment。

 even though I didn't necessarily say it out right。

 which is that your browser and we kind of maybe very briefly mention this in the browser lecture。

 browsers have an internal storage called local storage， which can store things in as you need them。

 So in a02， we saved your every time you made a change to your canvas。

 we saved it in the browsers if you went to the website again we could retrieve it from storage and continue working on it Well。

 if we're trying to load a new we're trying to load a previous drawing that we made we don't want to load the drawing every single time we paint a new pixel because then we're never going to be able to draw anything news。

 just's going to keep resetting our puzzle back to the previous。😊。

So this is another example where we don't want maybe loading and saving data to be happening every re render。

 we only want it to happen in specific cases。Setting timeouts so if you had set time out。

 if you want some delay to happen like you want something to happen 2000 milliseconds in the future。

 every single time that you rerender you won't want to create a new timeout sometimes so youll use you can use a use effect for that。

Any questions here？All right。So another important note here with U Eect。

 and this is why I corrected myself because U E't actually doesn't have to return void。😡。

If you have a return statement in your use effect， it will return what's known as a cleanup cleanup function or cleanup hand。

 And essentially what's going to happen is that function is going to run when your component gets destroyed in some way。

 So for example， if your component。 we call it unmounts。

 That's kind of the terminology they use in the documentation。

 All that's saying is we're removing it off of our screen。 So maybe we switch to another page。

 we don't use the component anymore。 And this is really useful to prevent various problems like either memory leaks or maybe。

 for example， we set up an event handler for the keyboard on one page。

 But then we go to another page。 we don't want that event handler to stick around。

 We want to make sure it's gone。 And so we can add a function here that we return from within use effect。

 And that function will specify the behavior of what we want to run when our component disappears。

 So in this case， you can see I set up event handler for scrolling。

 But then when I maybe change my page， I want to。😊，Move it， and I'll put that in here。

 So this is sometimes the best practice。 You don't need it all the time。

 It's only in specific cases where maybe again， like event handlers or you're doing something that you want to clean up after yourself。

 You have the ability to do so。Any。Any questions so far？All right。Now。

 there is a very big caveat with this particular lecture。

 and if anyone has worked with reactact before or maybe worked on a project like this。

 you might know what I'm going to be referring to here。

 which is that you do not need to use an effect use an effect for everything。😡。

And what you find in a lot of projects， especially that projects。

 the documentation isn't necessarily the clearest on what a side effect is。 people use。

 therefore then side effects or sorry， the use effect hook and a lot of places where they probably don't need it and it ends up creating a lot of bloat and a lot of problems in projects because in order to really understand use effect and you have to understand the re rendering cycle。

 the fact that we rerun our component every time a state changes all that kind of stuff。

 And if you are not aware of that or you kind of rush to use an effect。

 your project can end up in a bad state of many maybe months in the future as you keep adding and you have dozens of unnecessary use effects。

 And then in industry， this has been a problem， which is why in the update of the react docs。

 they added a dedicated page for all the reasons why you should not default to using a use effect so use effect is a very useful tool for the things that we talked about like loading data。

😊，Go back to our list， right， These things very good for using use effect。

 But there are other cases where it is not so useful。 And so we're going to explore that。 Im here。

The main one to note， you do not need to use effects to compute properties based on state。

 Let me show you what I mean by that， because the docs。

 and I recommend you read this is not part of the reading or anything， but it's a very good read。

 If you want to learn a little bit more with react and if you're working in react in industry。

 this is definitely a page you should read。Which is this case here。😡，Right。

 so let's say that we had two states， first name and last name。

 and we wanted to figure out the full name， right， the concatenation of the first name and the last name。

 Well， we could， in theory， create a new state for the full name and every single time the first name or last name changes。

 we rerender and we change our full name to be the concateation of the first and last name。

 right This is valid and it works because you do have a first name now， and every time the sorry。

 you have the full name now， every single time first name first name or last name changes。

 we generate a new full name we can do this And it' and it works in theory， the app does work。

 but we've added unnecessary handling here。 We do not need a state and use effect to do this It remember。

 and we talked about this a little bit last time is that you can create calculated values just by creating。

😊，regular variables right because again， remember every time that my first name and last name changes。

 I'm going to ultimately be I'm going to ultimately right be rerendering anyway and so we can just instead do full name equals first name and last name。

 this will do the same thing because if either of those names change。

 we rerun our function and we calculate a new full name。😡。

The problem with this version right is that we end up creating this by calling set full name here。

 right， we end up triggering an unnecessary rerender because we re rendernder when first name or last name changes。

 that's our first render and then we set full name， which has a second unintended re rendernder。

 And in our version here， if either these change， we only end up with one rerender because it re rendernders and then we calculate。

 we don't do anything else And so there are various tools and maybe if you've seen online。

 I know that there's been some talk about this and you can probably find videos of people using。

 there's like benchmarks that you can run onreact and it will tell you if there's like unnecessary rerenders or when your sites re renderndering for sites that use react。

 and there are some even big apps， that exist out there where you open a page and there's like hundreds of re rendernders happening all the time because again。

 somebody somewhere when they're developing this use too many kind of use effects in use states。

Alright， so this is just something as an optimization thing。

 It's very important to kind of keep in mind。Are there any questions here？Perfect。

We're moving a lot faster today， I think than I than I assume。 so that's that's pretty。Pretty cool。

 So that means that we have more time， I think for this， for this example。

 which I think will be helpful so。😊，This is our attendance check for the day。

 So you can work on this。 I in pairs。 I have a component here。

 and this component is going to show me a list of songs。 You can imagine maybe I've been Spotify。

 I have a list of songs。 I pass in those songs as a parameter。 So we have a prop in。😊。

And then on the second line there， we have this line for cons curatedated songs。

 and we essentially run this function called filter and sort songs。

 You can see you define this somewhere。That takes our songs。

 Maybe I'll run some algorithm to figure out what we want to listen to。

 or maybe it's a shuffle or something。 And it gives us our songs in a list。😊，Now。

 I've made a comment here to assume that this is a particularly maybe slow algorithm。

 So maybe it's O and cubed， maybe it's even worse。 Maybe it's like some power like an exponential function。

 like O of two to the end。 Again， this is just for demoing purposes that I'm saying that this is very。

 very inefficient。And then you notice here that I have a list for selected for for my， sorry。

 not a list。 I a state that's keeping track of my selected song。 And so every time I click on a song。

 I select it。 So maybe I have a list， I click on a song。

 and we're just saying that I change and render my component So that selected changes， right。😊。

And so in my scenario， let's say that I'm a very indecisive listener。 I'm clicking on new songs very。

 I'm just like flicking through them。 I don't know which one I'm listening to。

 I'm just clicking around。 And when I'm doing so， I'm noticing that my sight feels very choppy and very slow。

 And things are kind of flickering around and a bit sluggish。😊。

I want you to think about why that is the case and for the next three minutes。

 and then we'll talk about it， and then we'll figure out maybe how we can improve this so that we remove that problem as we in a refactor。

 So give around three minutes for this and then we'll come back together。All right， Ran。

 make sure that you have something written down in great scope for this submission and while you all submit does anyone didn't have any thoughts on this？

It's a lot of good discussion。Maybe someone someone new as well would be。Yeah， yeah。好的。I。啊。

Every that Yes， exactly， right。 So in case you didn't hear she was saying was that this function here。

 this filter and sort songs is a very expensive operation in the sense that it has a very high time complexity So it might it might take a while to run and every single time I change the song that I've selected。

 I change my state and changing the state trigger is a render， we rerun this function。

 and therefore every time we change our song。 we end up having to rerun this expensive filter operation over and over right so。

😊，Using kind of what we learn， we can think about。 okay， we have this scenario。

 This is a real life scenario that could happen when you are developing applications where you have some operation takes that's slow to do or you have like an algorithm。

 we have to run and maybe something you learn from like 550。

 and hopefully if you're if you pass 550 or not writing algorithms that are of M cubed。

 but who knows it can happen right So in this case， how how might we be able to solve it。 Well。

 the first thing that we might think about is well， again， using our toolkit。

 we know of use state and we know of use effect。 Well。

 whenever I use use state And I set the value of my state。

 I don't end up having to every time it renders that value is persisted So I could try to solve this using as just a state hook like so where I have a state and then I pass into it as as kind of the initial value。

 the result of this function。😊，So it runs once， it's an expensive operation， but then afterwards。

 because that state doesn't change， we don't end up ever recalculating。Right， so in this case。

 now curated songs and not calculated every re。There is a problem here， though。

 that this does not necessarily include and that problem is， well， what if our input。

 our list of songs ends up changing， what happens in that case。

 So you can imagine maybe this list or a songlist component is inside of like a playlist component。

 user can add or remove songs from their playlist and when they do so。

 this might end up needing to change Because if we add a new song in this case， well。

 that song is never going to appear in our in our curated results because it doesn't end up getting rerun。

And so kind of this is an example of what we might look like or what this might look like。

 We have a playlist component。 We have our playlist。 and we pass that in。

 and maybe our playlist changes。 So what knowing now what we have kind of learned here with。😊。

With our two different tools， how might we make it so that we change that state and we change our list of curated songs when our input changes here。

 Any thoughts。Yeah。Exactly， yep， we can use， remember。

 use effect is this tool that we can use to run code either the first time data component renders or when states change。

 And so in this case， if our input songs changes， then we want to rerun our filter。😊。

And this works in this particular case， the reason if you might be wondering， well。

 wouldn't this be infinite， it's not an infinite loop here because remember。

 we have set our dependency array rate of songs and what we're changing is curated songs。

 not songs right so changing curated songs does not retrigg this use effect only changing our input list ends up triggering it。

😡，So the combination， you can see here， the combination of both of our tools。

 both the state and an effect， both together， allows us to essentially perform some expensive operation。

 keep it there， and then only when we need to rerun it will we rerun it whenever our songs changes。

And this is a very core actually foundational software engineering problem that comes up。

So the idea of kind of preserving or caching out the result of some operation that might take a long time to run。

😡，You know， every single time we rerender or maybe something changes。

 We don't want to recalculate it， but we only want to recalculate it when we need to。

 That is known as memmoorization。so memorization is this idea again。

 where if we have some some function， we only want to run that when we need to run it， this case。

 whenever our playlist maybe or our song changes right if we select though， a new song。

 we don't need to rerun this because ultimately we're not changing our list of songs when we do so。

RightAnd so this is a very common pattern and in fact。

 once we're in later in the class and we have some more advanced assignments。

 you will see this come up because there are operations that we need to perform and we can make it more efficient by memmalizing a result and then react and react also makes this easier because you notice here we need to different hooks we need to use state hook and we need to use effect in order for this to work one to store our cache result and the other to trigger a change in that result right we need both of those tools well with react。

There is a special hook that they also provide called。 and this is a bonus here。

 because you can do this without it。 But this is a nice shorthand called use memo。

 So the use memo hook is a combination of our state and our effect hook。

 and it allows us to essentially do what we wanted。

 with in terms of memmalizing our value by combining both of these So what happens here is we have instead。

 remember the use effect to we go back right use effect didn't return any value。

 It just ran some it just ransom code right So there wasn't like con curated songs equals use effect right。

 That wasn't the thing。😊，So here we actually have a value that's being set for curated songs。

 and the result of it is that we want to run that function， right， filter and sort songs。

 and we only then want this value to change whenever my songs changes。

 So it still has the dependency array from use effect and it looks very similar to a use effect。

 The only difference here is that it is actually returning and storing a value and that value does not get recalculated unless one of the values in our dependency array ends up changing。

Are there any questions with this？All right， So there's also's there's more even more advanced stuff that react has to try and make things more efficient。

 You will see that later， though， we're going to kind of just use use state， use effect。

 and then you might use memo for now。 But there are so many different tools in react that because react is used to build really big and really complex applications。

 So there's all these different cases that they need to consider。 And so efficiency in this aspect。

 know， we talk about efficiency in a lot of classes like 2 10 and 550。

 But this is kind of a real world example where efficiency actually has a effect on the user。

 And so we need to make sure that we handle cases like this in a way that doesn't hinder our users user experience because maybe they will not use our website anymore and use competitors or etc。

 So this is very， very important。😊，So this is a rare。

 a rare feat here that we actually finished a bit early。 So if you have。

 if you do not have a partner yet and you want to find one for a 3。

 you can feel free to use the time to do so。 You can also get started on A3， if you like。

 or you know， if you want to fill out the form， you have the time to do so。 But otherwise。

 that is all。 We'll see you on Thursday to continue our discussion on building websites with react。😊。



![](img/c428a28c3278f1e53710d28db478088c_24.png)