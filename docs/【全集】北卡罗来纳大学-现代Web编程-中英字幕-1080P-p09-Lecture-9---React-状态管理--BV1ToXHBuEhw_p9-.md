# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p09-Lecture-9---React-状态管理--BV1ToXHBuEhw_p9-

All right， everyone。 It is now half past three， which means it's time for us to get started。

 Welcome back to Com 4，26。 Mo web programming。 This is lecture 9。

 We're going to get started with some announcements。 So first off， again， great work on midterm1。

 the grades were released， the average and median were both A's。

 amazing work regrades are due tonight， if you have any and again， just another note。

 appreciate the patience for kind of that that extra credit regrading that that happens a little bit messy。

 So I apologize， the grade should be finalized now。 overall。

 though after before and after that grading change， the median and mean were still the same。

 if not it increased by a little bit。 So should be good there。😊。

And then reading 4 and 5 are both due Friday and Sunday respectively， but they're released。

 You can feel free to just finish them all by Friday。

 And that we have nothing to do over the weekend。 if you like。

 This is our first kind of readings getting you familiar with the react documentation。

 And I think it helps to set up a lot of kind of our core concepts with react。

 which will be helpful as we move through。 And it also gives you a chance to become familiar with how the official documentation is set up that way。

 it's easy to kind of refer to that if you have any questions。 okay。😊，And then the last note。

 I believe I got an email about this。 So in reading for a question 1。10。

 I believe there was a syntax error in there。 So if you already submitted it， no worries。

 I'm going to be that question will be exempt anyway。 But if you want to think about。

 if you just want to think about it for yourself。 see what the right answer is。

 The correct answer is not false， There's like two truths and one false。 So it's not false。

 It's one of the true two true options。 So I'd recommend just looking over that。

 just to kind of know what how the syntax works and react。 But again， if you' already submitted it。

 no need to resubmit， it's going to be exempt anyway。 All right， are there any questions here。

All right， so let's let's get started。 We were kind of picking up of where we left off on Tuesday。

 So again， on Tuesday， we interact we introduced the reactact library。

 We said that reactact is a library that was developed by people at Meta for developing user interfaces and also managing data in our application。

 which we're going to be talking about today。 It is one of the largest projects on Gitthub。

 It is a huge open source project。 The meta helps to maintain it。

 as well as other developers over 200000 stars on Gitthub。 And so it's a very。

 very big project and it's used by thousands and thousands of websites。 in like that are on the web。

😊，So the main goals of react are two of them。 The first one is that react allows us to make user interfaces composable。

 right， So in our pixel art maker， we kind of we saw yes or we saw on Tuesday。

 The fact that there are it was a 16 by 16 grade， for example， of tiles。

 those are 256 individual tiles， right， that we had to 256 individual divs that we had to add。

 And there's no real way with vanilla Hm and CS to essentially create our own Hm elements that allow us to reuse them and to build this in a composable way。

 And so react， the power of react components allows us to be able to to create custom UI elements Those UI elements are contained。

 And then we can compose them in different ways。😊，And the other thing that we mentioned。

 also just gonna。Perfect， thank you。 So the second thing here was managing state and UI updates。

 So we kind of talked about the fact in last lecture how you have a UI for a grid。

 like with pixelix art maker， right， which shows every time you draw a new color that color should appear on the grid。

 But there is also in the engine， a 2D array that stores this data。

 And we had event handlers that essentially say， well， when I click on a specific cell。

 it's going to change that array in the engine， But then we also need to update the UI based on that new that new engine data。

 and we had to do that manually， right， because just by changing that that 2D array。

 it didn't actually change the Ui， we have to manually go through that process。😊，And so again。

 last time we talked about making UI user interfaces composable using react components。

 You also will be reading through this a lot in the first part end of the react reading。

 So're reading four。 But today， we're really going to focus in on this second part。

 And the second part is what really makes react a magical tool and really。

 really useful for web programming。😊，All right， so。You've seen me use this word quite a bit。

 It' also the title， right。 If today's lecture react state management。

 we're saying that we want to better manage state and U I updates when state changes。

 So what do I mean when I say state。 So state is one of those overloaded words kind of in computer science。

 So you see it a lot in various different context。 So， for example， in comp 455。

 if any of you are in that， you often have you probably have been working with this idea of finite state machines。

 right， Dfas， Nfas， etc cetera。 And each of those little circles right in in those machines or those diagrams are different states。

 And you can transition between states in this machine。 So you've seen states in that context。😊。

And in comp 2 11， you've also seen states kind of used to to motivate Git a little bit， right。

 So every time you make a new Git commit in a project。

 you are essentially codifying or saving this current states that a project is in as you are developing right So we。

 we've used this term state in a few different places。

And in the context of our class and in web program。

 we can kind of our definition of state is very similar to the definition of state in these other two contexts。

 which is that it essentially refers to a configuration of our data and presentation in our app so in 455 again。

 if you've looked at those machines， aren' you transition between states and those states might have some meaning as to what is maybe the data that you're working with and when we're talking about state in the web context。

 we're talking about what data is powering our UI and what does our UI look like based on that data that is being stored so that kind of is all encompassed in state。

And so let's again， remember back to A02， Pix ArtMaker' kind of the assignment that we did last and what we've been using to motivate。

 react quite a bit。And let's try and remind ourselves of the underlying kind of architecture of our application。

😡，Right so I have this diagram here。 I know it's maybe a mirror of what the diagram was last time。

 but on the left hand side here， we have our our index start HTML file right This specified the UI of our application。

 So all of the individual 256， you know grid cells on my grid that was specified in the Hm。

 So was the toolbar for changing the selected tool or the download button or the color picker right。

 etc ce。 Those are all specified here in the Hm。Then we have main dot T S in which was our second our second file。

 And this was the file that specified our event handlers。 right， So we created an engine object。

 Then we configured a bunch of event handlers that connected， say。

 a certain cell to maybe the paint cell function in our engine， right。😊。

And then our third file at the end here is engine dot yes。

 and the engine is what actually stored the functionality of our app and stored the data that is that powered the app。

 right So the canvas， for example， which is a 2D array that's stored for every position。

 a certain color that is the data underlying the app that was stored in the engine， in addition。

 the functionality of painting a cell or changing the tool or clearing the canvas or downloading an image。

 Those are all that's all functionality that was also specified in that engine object。😊。

And so I'd like you to kind of think back now， to。Other courses that you've taken mainly Com 301 in Com 301。

 You know， the entire point of Com 301 is to learn about how you can essentially organize your projects and how do we kind of。

You know， how how do we architect applications with maybe a UI and how do we keep track of data。

 et cea。And one of the main architectural models that you have encountered in 301 is the or most most likely recently was the MVC architecture。

 right， Model view controller。 That is a architectural model that was used in comp 301。

 And I believe in the final project that that maybe came into play there。

And so we can attach those three elements of model view and controller to the different parts of our pixelix art maker app。

 where on the left hand side， you have the view， which is dedicated to just specifying the UI as a kind of as an entire part of our app。

 So that is like the front end。 That's the that's the grid and the toolbar， etctera。😊。

And then on the right hand side， we have the model。

 which actually stores the data that the app relies on to use。

 So we have the view and we have the model， and then the controller in the middle connects these two things and says that when some action happens on my view。

 I want to update the model in some way。 So， for example， if I click on a cell。

 I want to update the model to change the color in a cell or change the active tool or the or the selected color。

 etc。Any questions here so far？All right。So again， reviewing this traditional MVC architecture that you might have that you should have seen in Comp 301。

 we kind of have this layer， right we have the view at the bottom。

 we have the model and then the middle we have the controller and every time some event happens in our site。

 we kind of go through this we go through this process here where the view sends the view triggers some action in the controller。

 the controller updates the model， and then the controller if needed updates the UI to kind of reflect the new state of our model。

😡，はい。So again， I kind of already talked about this， right， View shows the UI model stores the data。

 and then the controller manipulates the data and can update the view if needed， okay。

And so I have this question here， which is that state refers to in the context of 4026， right。

 kind of a current snapshot of our project at a certain given time。😡。

This includes the data of our app， and it includes the presentation that is resultant from that data。

 So， for example， I might have my 2D array。 Maybe the first row is all green， right。

 That is data that's in that's stored here in my model。

 But then also the physical presentation where on where what the user sees is a green bar on the top of their canvas right。

 That's also a part of that。 And that's specified as so。And so for the attendance check today。

 it's a little bit early， it's going to be on great scopecope。

 I would like you to think about where in this diagram of view controller and model would our state。

 given this definition here。😡，Right， given this definition of our app data in this presentation。

 where would the state live。 So you have a few minutes to think about this。

 and then we'll come back together and discuss。All right， so oh， this is not on Okay。

 no should beyond。 All right， everyone。 So had a chance to discuss it。

 lot of good lot of good discussion from what I've heard Again remember。

 you can submit something a great scope。 Does anyone have any thoughts on this of what part maybe parts of our layer or of our diagram here。

😊，Represent our the state of our app at any time， any thoughts？嗯。Yeah。Yes， good， good observation。

 right， So we， we're saying here that our state includes the data。 So again。

 we'll kind of highlight here， right， It includes the。😊，App data。

 and also it can also refer to the presentation like this current。

 the current state of our UI at any given time is based off of what is in the model。

 but it's also represented in that view part， right。

 The view is what is showing the current or it's affected by maybe the change of our model， so。Again。

 perfect。 in the sense that the model， if you just said model， you're probably 80% there。

 because this is truly where all of our data， which is the main part of our state is being stored。

 The reason why we may include the view here as well， is because the view again。

 is representative of of a current snapshot of our project during a given a point in time。

 So if you load the web page， you do something， but you kind of pausesit right there。

 you have your data in the engine， and then you have the current UI associated with it as well。

 For example， you may have aser as a selected tool， and that's stored in the engine， But on the UI。

 you might have a gray outline underneath that tool right， And so that kind of indicates our state。

 So again， state of our model， the data underlying it。 and that can affect the UI。😊，And so。

 ultimately。We can take a look at this particular， I guess， interaction between these two pieces。

 the model and our UI。And also I say here right state changes can cause the UI to change What if we examine this as its own architectural model。

 So instead of looking at just MVC where we have a model。

 we have a view and a controller what if we just abstract out the state of our project and the UI as two pieces that kind of look like this right So the UI part is kind of one to one with a view。

 but not entirely it's exactly just what the user sees in the end of the day。

 and then underlying that we have some state and we can interact with the UI and and by interacting with the Ui。

 we change the underlying state and when we change the state。

 what the user sees also changes so we can kind of see it that instead of before where we have three pieces here。

 if we go if we go all the way back we have three different pieces here， we have data。

 we have what the user sees in the view and then we have the controller， which is kind of。

Manualally changing our data and then changing the UI。

 we can look at this in a much more simplified way by just saying that， well， we have data。

 and then we have the UI that's associated with it。 and the UI can change that state。

 and then the state when it changes will immediately reflect in our new UI。So for example here。

 if a user clicks on the eraser tool right that changes the active tool in the state。

 so in the engine we have that active tool variable changes to the eraser。

 but then on the UI you would have that gray circle maybe that's underlying that particular tool right so those are the two pieces there that interact。

😡，看。😊，And so when we think about react as a way of building applications。

 react relies on this architectural model where we consider a UI。

 and then we consider state those are kind of our two main components。

 the state is mostly what the model was in our project and maybe a little bit of the UI of the view。

 and then the view the UI part is most of what the actual user sees in the HTML。

And so this particular model and this simplification means that we're leaving out that one layer in our original architecture。

 right we're leaving out the controller So before again， if we go back to this。

 we have a view and we have the controller like so。😡。

That and the model and the controller is in the middle of the view and the model。

 And so whenever we maybe interact with the view， the controller determines what。

 how to change the model right to reflect， to reflect what we're trying to do in the app。

 So if we click， for example， on a tile， the controller will say we need to paint a cell and it will fire that function off。

 right。So when we're using react and we're saying that we only have these two things。

 that middle piece that we had to manually set up。 that is actually removed from our equation and react will handle that for us。

 So if we interact with the U I， it will it'll update the state and the state， when it updates。

 it will reflect in the U I。 We do not have to manually set up that syncing process that we had to before。

 We'll see， we'll see this we'll see this in a moment。😊。

So the way that this works is we use this this convention in react called hooks。

 We're going to see this in a lot of a lot more detail today and also on Tuesday。Specifically。

 we use this function call called use state to manage a state or data in our application。

So you can see here that this is the syntax for that where we have a state。

 We create a state by writing use state， and we pass in the initial value as a parameter here。 So。

 for example， in our canvas， if we started off with a blank canvas。

 we would say use state and then say that our initial value for our canvas is empty， right。

 it's completely， it's completely blank。And then what we say we call that function here。

 and then we set it equal to this kind of destructured array here with two items of a state where this is a immutable variable that essentially is a reference to the current data that is stored so we can use this as kind of like a constant we can treat it like a constant and every time we use that variable it is referring to the data in our state that we're storing。

😡，And then a separate set function that we can use to set our state if we want to change it。 So。

 for example， again， if we were trying to store the data for our canvas， we would have。

 and I can kind of write this out to maybe make it a little bit more。Concrete。

 what this would look like。You' would have const， maybe Can。And then， set cannabis。

Equals youth state。And then in here would be whatever our initial canvas was。

 like maybe some blank canvas that we set。Like so。So this is the syntax for how we store data in our react component。

 I'm going to show this， but I think it'll make a lot more sense when you actually see it in the context of a component so we can hold on to this and。

And move on to an example here。So this is a simple example of how this might look。

 So we have one component， which is a piece remember of our， of our U I， and it encapsulates the U I。

 And it now also encapsulates the related state。 So the data that is associated with this piece of my app。

😊，In this case， I create a state called counter。 So you can see here I use my U state hook。

 This is saying that I'm trying to store some data in my component。😊，Its initial value is 0。

 And we're going to use this value by using this variable counter。 So counter is， again。

 our reference to our data。 You can see that here。 So in my paragraph， I am。

I am essentially putting the value of counter on my screen。

And then I also have a second function that I'm provided here called set counter。

That I can use to modify the value of my state。😡，So you can see here on the third line。

 I have a plus function， which essentially just takes my counter and sets it to one more than its previous value。

 And I have hooked up this button right here to call this function when we press。

So what this looks like。And again， I have some highlights here。

 So we can see we created a state to store the counter。 Our variable shows the value of the counter。

😊，And then we have a button that we can press to modify that value。😡。

And so my UI might look something like this where my initial value for this data is 0。

 for this state。And right now， my U I looks like this。 I have 0 here in my paragraph。

 because that's the current value that is being set because that was our initial value。

 And then I also have a button I can press that will change this value。

So what happens here if I were to press this button？😡，So if I press this button。

 what's going to happen is we call this plus function。😡。

Because we set on click to be this plus function， so we run the plus function and our current value right of our counter here is zero because that is our initial value。

 So what we're saying is we're going to set our counter state to be10 plus one as we're increasing the value by one。

So again， when you press this button， the state's value should go from 0 to 1， like so。

Then the amazing thing here about react is that automatically any any us any UI that relies on that state value will automatically change to reflect its new value。

😊，So here I just， you can see my only code was that I called set counter and counter plus one， right。

 there was no， there was no event theres no like kind of there's no sync function where I'm modifying the Dom to change the value of my paragraph or anything like that。

 I just press this button and when my state value changes which it does using the set counter function。

 So does my UI。😡，It'll immediately update to reflect the new value，So again。

 what's happening here is instead of having three different tiers where before we add our UI。

 then we add our model， which may store a counter， and then we have this controller layer where we have like maybe an event handler and we say in the event handler。

 we're going to increase our counter and then we're also going to update our UI so that it uses our new value。

😡，All of this is done by react。 We use a state。 and whenever we use the set the set function provided with the state。

 it will update the state's value and also update the UI that is relying on that value。Yeah。

Are there any questions so far？We're going to see some examples in stock notes as well in a moment。

All right。And when I say in a moment， I mean right now。

 So I'm going to open this up here and you should follow along so you can have the。

 if you have the slide， I would definitely open this because this will help。

 This is the exact same code that's on the slides。 You can you know you don't just have to take my word for it that this works。

 You can actually see it in action。

![](img/3706eb233fe7fdd62f323570d4e3a93a_1.png)

![](img/3706eb233fe7fdd62f323570d4e3a93a_2.png)

And so you can see right here， here is my code。For my app where I have my。

 this is just a react component called app， that's what I'm rendering on my screen。

I create a state here where I have a counter， its initial value is0。 I have a function called plus。

 which whenever that function runs， it increases my value of the counter by one。

 and then I have my UI。And you can see that when I press on this increased count button。

My UI immediately updates to reflect the value that is being stored in my state， right。

 You didn't need to have any sinking。 There's no event handlers， no controller here。

 React takes care of this for us。 It knows that when we render or that when we create a state。

 that is going to be what our UI relies on。 And whenever we change the state。

 the UI will update to match the the new value of our state。Questions so far。All right。

And if I go back， there's another link here that I provided to show the exact same example without react。

 So you can kind of see how we would have done this before， right。

 So how we would have done this is we have here different files like we have here index on H TM L。

 We have a paragraph with I D count。 and then we have a button with I D increment。😊。

And in our app dots file here， we create some variable for our counter。

We would set the initial value manually。And then you'll notice here in our event handler。

 we have to do two steps。 We have to change the state value。

 and then we also have to update the UI to match my new value。

 I had to do that manually right So if I press my button here， you can see that it works。😡。

But if I just。Chaanged the value of counter， and I did not also update my UI。😡。

I can press this button and nothing is going to happen。

 We have to manually go in and actually update all of our HTML elements to use the new value because we just increase it by one。

 but that's Typescript and HTML is is separate。 so we'd have to manually update it using Dom commands。

😡，But again， in our react example here。We do not have to do that because react if we use a state value like counter in our in our UI。

 updating our state will also change our UI automatically。😡，Any questions so far？Yeah。好了。嗯。

F in react， have a stayed with it。 Do you have my both states Great question。 Yes。

 and we'll actually see examples of this， too。 So here， I just have one state。

 but I could have multiple。 So， for example， let's say I kind of。



![](img/3706eb233fe7fdd62f323570d4e3a93a_4.png)

I continue on with this and I say counter two， set counter2。



![](img/3706eb233fe7fdd62f323570d4e3a93a_6.png)

And I kind of just duplicate this that we have two separate counters。

So let me add another paragraph for counter2， and then I add another button。



![](img/3706eb233fe7fdd62f323570d4e3a93a_8.png)

For increase count two。

![](img/3706eb233fe7fdd62f323570d4e3a93a_10.png)

And I need to close my。 it would be good to close this paragraph here。 and I save right。

 I now have two separate states that my UI is relying on。

 I'm relying on both the counter state and the counter two state。 andop let me fix that。 Here we go。

So now， if I press on this button， it updates my UI。 If I press on the other button。

 it updates my UI。 And also， I realized here I need to set this to counter2 plus one。

Because otherwise， it's using the other value instead。 So if we save that， there we go。

 this increases， and I compress press my other button， and it also increases。

 So our UI can rely on multiple different state variables and it will update when any when any of them change。

 So it doesn't just have to be all of them， any of them change。 it will re rendernder on the screen。

😊，Great question。 Any other。Questions here。All right。Let's go back here。So ultimately， again。

 what this shows is this very simple relationship instead of having three different pieces where I have to manually keep the UI and my data in sync。

 react and handle this for us and all we have to worry about is just using our state so we can either change our state and when we change our state。

 it's going to update our UI automatically。😡，What's happening under the hood here is that when we actually run our project and we build our project。

 react is going to manually go in and add event handlers and add all the things that it needs to for this to work。

 But from our point of view， we do not have to worry about that because react takes care of it for us So this is a layer of abstraction in the end of the day。

 event handlers are still being used under the hood and that's why again it's part of a fundamentals unit because still used。

 but react is doing that manually。 and it has its own algorithm and its own way of keeping track of it。

 which is extremely refined and very efficient to make sure that it manages and updates our UI in a way that's not too slow or expensive。

Questions here。All right。I use this word a few seconds ago， rerenders。 What does this mean， right。

 So I'm saying here that react is， and this is maybe part of part of where this name came from。

 why it's called react。 we're making our app， our Ui react to state changes。

 whenever I change my state， the U I gets updated。 And we use this terminology a lot called re rendering。

 So react is re renderndering the U I right So rendering to begin with is just you know。

 taking that JS X and putting it on our screen， That's the render process。

 re renderndering is changing our Ui based off of maybe a new state a variable one of our state variables changes。

 We need to update our Ui。 And so we're re renderndering it， right。😊，Now。

 the good thing with react is that react knows because， again。

 of how it is constructed and how these rack APIs work is that it only really rerenders components that it needs to。

 So every single time， a state changes。 We're not essentially completely creating a brand new dormm tree of all these new elements。

 it knows which elements have changed， for example， in my previous example。

 maybe the paragraph that shows my counter that's the only element that really needs to be rerendered because it's the only one that relies on that state。

 And so it will rerender just that， but it will not rerender everything。

 It's only going to rerender what was affected by the state change。 So it's very， very efficient。

 This is again， why react is so powerful because we're not just rerawing or Ui every single time。

 we're able to know that okay， let's say in a Ui like this only this particular variable or sorry。

 this particular paragraph is。Needs to be re renderndered if I press my button。

 because it's the only piece of UI that actually changes。

 and it will handle that for us in a very nice way。Right， what's。Questions here。

So reactact kind of does this in a process and this is actually from the official react docs。

 it shows this process here。😡，We have something called a trigger that starts off with。

 which we're saying that， okay， something has happened in my app that that is basically setting off a re rendernder。

 right， saying that we need to change our UI now。 So， for example， changing a state value。

 That is a trigger。 It triggers a new re rendernder because when we change the state value。

 we need to make sure that UI is updated to match it。 So you have a trigger。

And then the render part is react。 will， you know， will run our function for our component and say that this is what the new UI should look like。

 So， for example， my counter has gone from 0 to 1。 So it， it looks and says， okay。

 we need to change from 00 to 1。And then the last step is commit where it actually modifies the dom to make that change。

 So it's a three step process。😡，So for example， again here， just to visually。

 you can see here this is my kind of a very abbreviated dom tree of what I was looking at I the div inside the div。

 I had a paragraph and I had a button。😡，And this paragraph relies on this state counter， right。

 is showing that value。And so if I change my counter variable using the set counter function。

It is going to look at our our Dom tree， figure out which components rely on this counter variable。

 and then it will re rendernder it。 So in this case， it says， well， this paragraph relied on counter。

 we have a new value for counter。 So we're going to re rendernder that paragraph。

So this is now what it looks like， maybe our value here was0 and then our value here was one after we changed our counter and so this is the right this is the trigger step。

 then we have our render step and then finally we commit by modifying our dom to show our new change。

😡，So that's kind of our three step process here。And react is doing this very quickly behind the scenes Every time we make a state change。

 So you saw in the other example that I had， in fact， we had two states， which was great。

 There's two different two different counters。 And when I press that button。

 react is doing this three step process。 sees a state was changed。 It re rendernders our paragraph。

 And then it updates the dom to show that new value。😊，Questions here。All right。Now。

There's a warning here that's very， very important to note。So if we remember， when we create a state。

 we have two values that come out of that， right， we have counter， and then we have set counter。

 One is our reference to the state's value。 And then is another is a function that mutates our state。

You must， when you change the value of your state， you must use that function。

 the setter function that is provided。😡，RightIf you were to just manually change the。

 the value in this case， counter like plus equals one。 and you didn't use set counter。 Well。

 this does not。 this does not trigger a reending。This is because react react re rendernder triggers when you use react function。

 right， It gave you this set function to use。 and that is from react。 And you have to use that。

 If you manually change it， react does not know that that value was， was changed。

 I'm going to show an example here。So if I go back to my。If I go back to my stock blitz。

And I'm actually going to undo here my。Just we kind of go back to our original example。So again。

 right now this works because we use our set counter function。

But what if instead of using set counter， I just ran something like counter plus equals1。



![](img/3706eb233fe7fdd62f323570d4e3a93a_12.png)

![](img/3706eb233fe7fdd62f323570d4e3a93a_13.png)

Like this。So I'm not using set counter anymore， I'm just directly mutating this particular reference。

😡，Well， I'm going to refresh so my value goes  to 0。 And as I press my button。

 you can see nothing happens。😊，Okay， so again， react triggers re rendernders when you use its own set set value function。

Manualally mutating this is not telling react that we need to do any re。

Another fascinating thing here that maybe you can think about as I am writing this。



![](img/3706eb233fe7fdd62f323570d4e3a93a_15.png)

Is this code here， So if。Counter。

![](img/3706eb233fe7fdd62f323570d4e3a93a_17.png)

Mod 2 is equal to 0。What I'm doing here is I am basically incrementing my counter manually using plus equals  one。

 But every time it is even， I'm going to use set counter。Like so。

AllWhat do you think would happen in this case， so I'm manually changing the value。

But then I only call set counter like every two， every two editions， right。

 So what happens is watch as I， as I press here so I can press increase count once， Nothing happens。

 But when I press at the second time， we jump to two。I press again， nothing happens。I press again。

 edit updates to4， right， And the reason is， is because， again。

 only the only time re rendernders are happening is when we use this set counter function。Right here。

So when I use it， which is every two， every two clicks， then it will rerender。

But it's not going to rerender every time I just directly。Mutate this reference here。

I can make this even more like I can say on four refresh and you'll see that will only update every four values so again。

 key takeaway here， make sure that when you're mutating your state。

 you use the provided set function because that's the only thing that react looks at to decide whether or not a rerender should occur。

Any questions here？All right， perfect。Let's go back okay。And so again。

 this then introduces the same problem that we had before。 if we don't use our set counter function。

 then we will our UI and our state will become out of sync， which we don't want。

 We want these to be directly in sync， which is why we just use set counter okay。

And a little bit more now detail as to how this is actually working。 because again。

 I want you to really and you'll have a lot of chances when you're reading through also part two of the reading and we start our assignment next next week。

 which which will， I think hopefully be a lot of fun。

 if I didn't already say in the announcement is going to be recreating either one or two of the New York Times games。

 maybe worldll maybe connection， something like that， you'll have a working working game in the end。

 you'll build that using react。 So when you're working on that。

 you'll also get a chance to kind of explore this。 But when react re rendernders a component。

 remember that here our components are defined as functions。

 And so what react does is whenever we rerender a component， we're just going to rerun the function。

 And what it returns should be the new UI that that should ultimately be shown。😊。

And so you'll see this a lot if you read online about react and you watch videos。

 this is kind of one of the core ideas of react ultimately is that in react the view。

 which is what the user sees is just a function of the application state。

 So what that means is we have some function F， which creates a component like we have here app component that is a function。

😡，We pass in to that function what our state values are。 So in this case， our counter。

 that is our value。 and what comes out is going to be the UI when counter is equal to a certain things。

 So， for example， if I say counter is equal to two。 Well。

 my function is going to give me the UI for when counter is equal to two。

 right So our function is just generating a UI based on the state values that we provide。

This is kind of， again， if you think about this in the way of a pixel art maker， you can say that。

 well， maybe my canvas， right， that is a state。 And so if I have， for example。

 all reds in my top row， Well， that should produce me a grid with the top rows of being read。

 There's this mapping from my data to what the UI shows。 That's the same type of mapping here。

And so this particular form， this is a， you know， this formula is not necessarily like important to。

 you know， I wouldn't get too hung up on the notation here。 This is， again。

 just saying that for every component， we pass in state values and we'll get some different resulting view in the end。

It's also important to note that this should be a one to one thing。 So， for example。

 if my counter is set to two， I should never have two different outputs for the same state。 right。

 in this case， if my counter is 2， I'm always gonna get a Ui with a paragraph where a counter is 2 and my button is going to be there So you're not gonna get like two different outputs for the same for the same input。

 So like if counter is 2， I shouldn't expect a UI with counter big3 or something， right。

 It's one to one thing。And so， I think。Yeah， there's some different colors here。

 but there's some surprising implications with， with this type of setup。So what I want to do here。

 and because， again， what I'm saying is that every time I'm re renderndering。

 I'm rerunning my function to generate a new piece of U I。So what happens if say， let's go back here。

And I'm going to simplify this again。 So we're going to go back to our working version where we just have plus is increasing our counter。

Right， so I I'm pressing my button here。 Everything's good。 What if I added just a alert statement。

That was just， like， alert。Current。

![](img/3706eb233fe7fdd62f323570d4e3a93a_19.png)

You， you'll see there's already something。 Actually。

 what I'm going to do here to make this a little bit better is if I comment this out and then type it。

 So parent。😊。

![](img/3706eb233fe7fdd62f323570d4e3a93a_21.png)

Counter value。counter。And if I un it once， I will not have errors every single time。 Okay。

 there we go。

![](img/3706eb233fe7fdd62f323570d4e3a93a_23.png)

And so if I refresh my page here， you'll see on my first render。

 I get an alert because my function ran to produce this UI。😊，When I press my button again。😡，Right。

 lookss， I didn't press that。 I press it。 You'll see that I get this alert to pop up。Right。

 so I'm going to close。 You'll see we change to one。 If I press it again。

 I get another alert to show up。 The reason this is happening is because every time we are re renderndering our UI。

 we are running this function again。 And since alert is a line in our function。

 every time we rerun this function， we are going to run that that alert statement。😊。



![](img/3706eb233fe7fdd62f323570d4e3a93a_25.png)

So when my counter increases using this set counter， we trigger a render。

 our function runs from top to bottom to produce our new UI。

 and that alert statement is going to be hit。哎。Any questions here？Yeah。飞对。稍稍一等，大家啊。

Good question So will and I'm not sure I have a slide on this on， I will I will mention it here。😡。

So typically， because of the way states are defined， right states are defined within one component。

 we can pass a state value as a property into a child component。And let me actually， let me。

 let me try doing this here。 So I'm going to create another。😊，Sorry， a function。Sample component。

That takes an counter syntax here。 you can ignore。 I'm just setting up the setting up the situation so that this is like in kind of demo this。

 return a paragraph。That just shows this counter。Okay。

 so all this component does is it takes an counter， which is a number。

 and it displays a paragraph for it。 If I were to replace this paragraph here with my component。

 so I say sample component here。And I pass in counter as a property。

And I'm going to comment out alerts so we don't have it going crazy again， there we go。

Looks like stack blitz， I think， broke again。 for some reason， this happened also yesterday。

 So I'm going to see if I refresh my page。This is my fault for using the safari but。There we go。

 let's boot this up。Maybe I have to export it， that might be the problem，'ll just try export。

There we go。 Okay， it's working。 So you'll see here that even though I have a component here and I pass a state in as a property。

Whenever I update my state value here in the parent component。

 it gets sent down to the children components。😡，What this would look like in our diagram like kind of how I had with the with the dom with that dom tree is we have a div。

 right， So there's some div here。This divb has this sample component。

 which ultimately is rendering to be a paragraph。So this is a paragraph again。

This paragraph relies on the counter state。 So this uses the counter state in its U I generation。

And then here， I have a button。which updates the state and so what'll happen is when I change my counter。

 we are passing that new value gets passed in and the same type of system will happen。

 we're going to explore the dormitory， see which variables are affected in this case it's a child component and then it will render it。

😡，The challenge is going upwards。 So like if we define a state in sample component。

 it's a lot harder to go in the reverse direction。 There are ways to do it。

 We're not going to talk about it yet， But typically you end up with this downward。

 you can essentially it's called prop drilling where you're where you have a state and you kind of pass it in into lower and lower child components。

 which is fine。 going backwards is tougher and uses more advanced rap features。

 So we will not cover that for now。 Y the good， good question there。Any other questions？All right。

Perfect， let's see where were we here？Yes， so again， core idea。

 this function runs every single time we trigger a render。

 and that can lead to some interesting results。So， for example。Oologies again about this mic。Oh yeah。

 And then another note here， which you might be wondering is， okay。

 you're saying that I rerun this function every time I do a re render。

 wouldnn't that just reset my state， right， You're probably wondering about that， because otherwise。

 how would our counter increase。 Well， states and hooks in general。

 this is a react feature outlive the re renderndering process。 So when we use U state。😊。

React will hold on to the previous value of that state in the new rerunning of that function。

 So if my counter was 2 and I updated to 3， when I rerun my function top to bottom。

 it's going to use 3。 It's not going to use 0。So it reruns regular variable declarations。

 but it does not reset states。 This is the reason why we can't just say like let counter equal zero and just use a regular variable。

 we have to use a state to do this。😡，Questions with that。Yeah。嗯。😊，Yes。Good question。Yes。

 so if you refresh， this is a good question as well。 What happens if we refresh our page。

 So when we refresh， actually， what the browser does is it goes and refreshes from the server。

 the H the HTML again。 And so when you refresh your page。

 And this is why in a lot of maybe online guides， it says something is not working。

 do a hard refresh， because what happens is we get rid of all of this stuff out of our stack our heap。

 everything gets cleared away， and we re downloadload the website from the from the start。

 and we refresh up， react and we reset up everything。 So yeah， our state value。

 if we refresh the page will disappear。 because we're starting again from scratch。

 Does that sense perfect。😊，So great question。 We'll see that as well kind of later in this class too。

Questions here。We'll see， let's see an example of this in some detail here。

 So actually before I do that， I'd like you to think about this question because this is this will help you kind of conceptualize what we're talking about with these states and you know how how our values change and get stored over time。

 So here is an example。 I have a component called sample component。

 I have two states just like we did in our in that previous example for first name and last name。

 We set an initial value of our first name to be John and our last name， initial value is dough。

 we have then a variable declaration， a regular one。 Kant's name equals first name plus last name。😊。

And we have a button that when we press the button。

 it sets our first name to be Jane instead of John。 My question to you is， after I press this button。

 what will display on my screen， Will it be John Doe， Jane Doe or would maybe some error happen。

 Think about this for around two to three minutes， Talk with your neighbors。

 and then we'll come back together to discuss。All right， everyone。

 we had some time to talk about there。 you had some time to talk about this。

What are your thoughts as to what our user might see here after we press this button？😡。

Not a not necessarily an easy question， but I'm curious to see kind of what your thought process is and we'll then walk through it together but any any volunteers。

 yeah。Good， okay， that's a good thought。 So we say here。

 because name is a constant would our value actually， would it change。 So a good。

 a good thing to consider。 Are there any other。😊，Thoughts on， yeah。Sure， yeah， and if it was， why？

's off like going spend so then first be and then render。So theyre got be。Yes， all right。 So I。

 that's a very that that makes a lot of sense to me。 So let let's， let's look at this Again。

 I'm actually curious before we continue on， Ra of hands。 How many say John。😊，No， okay。

 and then Jane。Okay， error。Okay， good， so pretty， pretty good split here。

I will say that Jane is correct and we'll see why seems a bit strange。 Again。

 things like the constant might make this feel strange。

 You're also probably wondering that this isn't a state。 So how is it。

 how is it really changing Well what happens here is let's think about this in terms of our renders。

 So our first render happens。 Our initial render right We first set the initial values for our states Because this is our first time we're running this creating this UI。

 So first name here is John last name here is do。Then remember。

 we're running our function from top to bottom。 So now our name constant is set to John Doe。

 and our U I is calculated and returned。 So we end up with a view that looks something like this。

 where you have John Doe。 and then we have this change for a name button。😊。

What happens when we press this button， right？ So you can see here button pressed。Well。

 we run this on clickick handler。So we change the name or we change the value of our first name state to be Jane。

Now， whenever we change a state， remember， we trigger a new re。

 meaning that we're going to run this function from top to bottom and create a new U I for my combination of states。

 In this case， first name and last name are the two states I have。

 So I'm going to rerun this function with those two states as my values。😊。

Remember that our states persist。 so they do not reset here When we run this function a second time。

 we don't change our values。 They stay as Jane and Doe。But here。

 the most critical part is that our step two is that our value for the name variable is recalculated because you can think of this。

 like we are running this function from scratch from top to bottom。

 We have our two inputs of our first name and our last name But for those two inputs right thus the only thing that was constant。

 and then we rerun this function again。 And so our name variable is going to be recalculated from scratch。

 and it's going to change to Jane Doe。 Okay， again。

 we're rerunning our function every time a state changes。

 And so the only values that stick around are our states。

 everything else is calculatedulated again from scratch， including all variable declarations。

 Remember that alert function right that we had， every time we change our state alert reran same thing here。

 our name of our name value is being recalculated。 and。😊。

We will create a new UI with this name Jane Doe。Any questions here？All right， so again。

 this is something that is a very fascinating。 It's a very fascinating part of react to think about because again。

😊，States are the only things that are dictating like those are the things that stick around every time we are rerunning this function。

 And so that's a very， that's a very important insight in the way the react works。

 We're going to see an example on Tuesday where we run an operation that is maybe a function we run inside of our code that might be like oh of M cubed in time complexity。

 And so you can think about it that on every single re rendernder。 if we're rerunning a。

 we're rerunning our code， we need to be careful about the types of functions and the type of things we do in our in our function here。

 because if we're not careful if we're doing very intensive operations each re rendernder。

 every single time a state changes。 We're going to be rerunning that from the top right So here。

 let's say that I had。😊，An example here that might actually be good is let's say you have like you're filtering a list of students in a roster。

 and a state maybe is keeping track of what you're typing in。 So let's say I'm starting。

 I'm typing anstein filtering for let's say one of my T is David， you start typing right D A V I D。

 Every single time I add a new character。 I am changing that state。

 And I'm re renderndering the Ui every single time。 And so if my filter functionality is very slow。

 Then that's going to cause our UI to kind of stutter of it。

 So thats these are all things to think about。 And in particular。😊。

We can create these calculated values based off of states just by using regular variables。

 Some people kind of make the maybe wrong assumption that， okay。

 if I have like a first name state in a last name state。

 if I want to represent the full name or it's first name plus last name。

 I need to create a new state for it。 That's not true because you can use these calculated values based off of our state values。

 because again， our functions running every single time， So we can recalculate every single time。

 our name and that's okay to do。 we do not need to have a separate state to store our full name。

 it can just be a variable and that's calculated every single time。Any questions here？

This is probably one of the more confusing parts of of react and managing these states。

 knowing what changes and what doesn't as you go through the reading。 So in reading 5， I believe。

 So thiss the second part2。 The one just on Sunday。 There's a lot of examples of this。

 I think this example or something similar to this comes up。

 There might even be a question about it in the reading。 And so the react docs are really nice。

 They updated them like a year or two ago。 So like graphics are and explanations are better。

 There is a lot of。😊，Embbedded kind of code in there that you can run and you can play around with the UI。

 You know， I know that when you're doing readings a lot of the time。

 I'm guilty of this two for other classes， right， you look at a question first。

 and then you try to go to the documentation， do command that find the answer and move on we've all been there。

 I know。 but it's important to try and read it read it in its entirety because there are a lot of good examples in there that really help to to conceptualize these things in different context and different examples。

 So the react docs are one of the best ones that we assign in terms of in terms of the way it's written。

 So I highly recommend putting in kind of the extra time to actually read through the pages and try and build a good understanding。

 again， as we go through on Tuesday and you'll have assignment for this。

 you'll really get to play around with it， but it's good to kind of help to build not only the knowledge for react。

 but also just the skill of reading through and parsing through documentation because let's say you are。

😊，A job。 And you had to use another tool that's not react。

 You'd have to be doing the same thing of reading and digesting。 And So it's a good skill to gain。

Did I say this， I did not One last thing that I want to mention here before before we go is the fact that if we have multiple state changes in one operation。

 let's say a function like this where we're setting our first name to Jane and our last name to Gordon and we're doing that in one in one action。

😡，Only one rerender will occur here。 So what'll happen is react will take both of these。

 It'll cue them， and it'll say that once we're done running this function from top to bottom。

 we're going to change our state values。 The reason why we do this is because we change our state。

 we trigger a rerender in the middle， like on this line right here。

 Then we're going to lose our spot in our function。 So we run the entire thing first。

 Then we change our values。 and then the view rerenders。😡。

And that's really the only thing to note on this piece。 So you may see in even in the， in the future。

 if you have multiple states， let's say you ran that same thing where you have like that alert show up and you change your state five times in one call。

 you'd only see the alert one time。 And maybe you know what， since we have， let me， let me just show。

 let me， let me kind of show that here。 if I'm able to。So again。

 bear with me here as I duplicate what I had， counter2， set counter2 plus2。Counter two set counter2。

 we have an alert and we have this。Another example here， we're using a component， right， so counter2。

Co to apologize here for not having this prewritten。 There we go。 And if I un， if I unblock。Actually。

 what I want to do instead， I'll have one button。That。Well， let's test actually this out。

 I'm going to have let like some of the counters。Equals counter plus counter plus2。

That way we can kind of show that same type of thing where we're calculating something on the fly and then in my function here。

 I'm just going to increase both of these by two。 So set counter two will be counter two plus one。

And then we have alert。And we call plus。Like this。There we go。Is this the right？Yeah， this is。

 this is correct。 Okay， we save this。 I refresh my page。 and again。

 stack buts is broken because of the browser I'm using， unfortunately， let's refresh our page。😊。



![](img/3706eb233fe7fdd62f323570d4e3a93a_27.png)

And。I really want to switch to Chrome， but also the new。

 the new U I and the new Mac update is pretty nice。 So， all right， here we go。 We have。😊。



![](img/3706eb233fe7fdd62f323570d4e3a93a_29.png)

CounCurrent sum counter write is 0。 That alert shows once。 If I press my button。

 you see only one alert appears。 We do not have two alerts that that happen because we only rerender one time。

 even though we adjust two states。 Okay， that's the main thing I wanted to show here。

 that these things are kind of batched together and only run once。



![](img/3706eb233fe7fdd62f323570d4e3a93a_31.png)

![](img/3706eb233fe7fdd62f323570d4e3a93a_32.png)

Any questions here。Yes。Yeah。Good quite， like two， two back to back。Good question。

 I believe that they should show two different ones。 Let's test it， just to be。Because why not。

 so counter2 and。I think two should show up， let's see。And again。Stacklist is broken。

 let me refresh here。There we go。Almost there。

![](img/3706eb233fe7fdd62f323570d4e3a93a_34.png)

Perfect， so yeah， two different counters show up here。



![](img/3706eb233fe7fdd62f323570d4e3a93a_36.png)

Yep， or sorry， two different alerts show up there， perfectfect。 Any other questions。All right。

 well we're done a bit early， have a good rest of your week if you have any questions we still have office hours tomorrow and we'll see you all on Tuesday。



![](img/3706eb233fe7fdd62f323570d4e3a93a_38.png)