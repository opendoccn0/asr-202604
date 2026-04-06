# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p08-Lecture-8---React-入门--BV1ToXHBuEhw_p8-

Al right， everyone， It is now half past three， which means it's time for us to get started。

 Welcome back to another lecture of Com 4，26， Modern web programming。 This is lecture 8。

 Soll give everyone a chance to settle down so we can get started with announcements， please。😊。

Thank you， all right， so to get started here with our announcements if my tool connects。

 if not that's fine。So， again， great job on on the midterm。 We had that on Thursday。

 already graded them。 The average was above an A。 So amazing work for everybody。

 grades should be out later either today or tomorrow。

 We have some makeup exams that are happening right now for those who are sick or absent。

 So great work there。 and kind of on top of that。 So today， we're gonna to be starting a new module。

 we're going to be working and jumping first into react。

 And we're going to be working with this tool now for the rest of the semester。

 So to kind of support this this week， there are two supplemental， not supplemental。

 They're assigned readings。 And so reading4 and reading 5。 They're open on great scope。

 One is due Friday。 The next is do Sunday。 But both are open now。

 So you can go ahead and complete those if you want that way you have no work over the weekend。

 This will be a very good kind of。😊，This will help to discuss a lot of things and build upon what we'll be talking about in lecture。

 and it will be helpful for future assignments as well。All， any questions here？And then another note。

 I do not have a graphic for， unfortunately。 but this weekend is the Carolina data challenge。

 which is our data science hackathon as part of our department。 And， you know。

 there's a lot of development there， as well as with the School of data science。

 So if you're interested in attending that， learning more about data science， I believe。😊。

If you go to the course， if you go to the UN NC website， the C S website。

 there should be information there。 if you're， if you want to register。

 I think it'll be a great event。 So highly recommend it。All right。

So to kind of recap here what we were talking about over the last module the first kind of three weeks of the class。

 we talked about developing web applications using these tools right so HTML and CSS we're developing our user interface Typescript and in addition。

 just JavaScript in general as we perform our conversion there for functionality making sure that our site can actually do things。

 respond to events， load data etc。 and then we connect these two things we connect our functionality and our UI using event handlers so that way we can interact with the UI and we can run some code add some functionality to our site and then maybe that would also in turn affect the UI as well。

😊，RightAnd so this is historically back in the day as the web was emerging。

 this has been the way that websites have been developed using these three fundamental tools。

 and they really are the building blocks of the web even though these days we use a lot more modern tools。

 ultimately what is sent to the browser is just HTML CSS and ja right And so for smaller websites you can still develop websites this way where you just use HTML files。

 CS for styling and then have some jascript or TypeSscript code that connects some functionality to our UI。

😡，There are a few challenges， though， with this approach， especially as we scale up。

I would like you to consider Pix art maker， which is your second assignment that you all worked on。

 you set up a lot of event handlers right to get a drawing on a canvas to work and admittedly this assignment was probably somewhat tedious because you had to set up all of these event handlers you had to make sure that they were connected to the right UI elements that the functionality that you're running ends up ends up correctly running when some event happens on your page。

And this can really be broken down into a few major two major challenges that are kind of all the challenges you may have thought about were're working on Pixart maker kind of fits into these two categories the first one is this idea of keeping the state State is a term that we use a lot in computer science。

 But in this case and kind of think of it like the data behind your app So keeping your the data of the app and the Ui in sync was a was an involved process。

 right every time that you update a or you clicked on a cell， for example。

 you had to update some you had to update， know， there's a 2D array in the back for the canvas that stored all of your colors。

 you'd have to update that。 and then somehow you'd have to also reupate the Ui to match what that array would represent。

 So this was a bit of a challenge。And so I want to show this in a diagram。 If you have a02。

 feel free to open it up or go to Github and pull up the code because I think this will help you to kind of put in context here what you all kind of did。

 So it's been maybe a week or two since we've worked on this So you can see here in my in my kind of graphic。

 that's like my grid， that's the grid that you saw in Pixart maker。

 except this time it's 8 by 8 instead of 16 by 16 just for diagramming purposes。 And so this。

 what you see is the UI， or sometimes this is known as the view。

 This is what the user actually sees when they use the site。 And this was defined using HTML and CSS。

 So that is our UI And if you remember that as you worked on this project。

 there were two main typescript files that you worked in。😊，The first one。

 and I know the text is a little bit hard there to see， but that is your main dot T S file。

 So you can go in there。 you can pull it up and you'll see that it is there。

 This particular file included things like event handlers。

 which is the top box in case you can't see it。 I know for some reason today I feel like the projector's colors are a little bit more muted than usual。

 So it says event handlers。 and then you also had a function in there called sync canvas。

 If you go to main dot Ts， it might have been called officially in the assignment like sync canvas with engine might be the full name of the function。

 but I just abbreviated it here。😊，And then underneath the main dot TS file， you had this engine。

 the engine dot TS file， and this engine code was responsible for storing your actual canvas data。

 so you had a 2D array here for a canvas that stored all your colors and then you had some paint functionality paint took in a row in a column and that is what updated our canvas。

So what happened here is imagine that we wanted to paint on a cell。 So I click。

 maybe I have green selected as my color， and I paint on one of these cells。 right。

 So let's say that that is the cell。 I think it's column 2 row 3 that I wanted to paint on。 right。

 What happened here。 Well， when you click on this cell。😊，We end up triggering an event handler。

 right， So there's some event handler and main dot T。

 S that you created that connected each individual cell to some paint functionality。 So over here。

 an event handler is triggered。RightAnd then from here。

 the event handler would call in the engine our paint functionality。 So in our engine。

 it would say paint cell， it would take the row in the column that you clicked on and pass that in as R and C。

And then our paint cell function would then update the canvas。

 So I know it's kind of hard to see there。 But there's a little green dot Now。

 It's kind of represents a green color being put in our 2D array representation of our canvas。

I want to pause here， though， right now， you notice that when we made this change and our canvas array updated our our view。

 what the user actually sees has not yet updated All we have done is we have drilled down through the stack of files。

 We have changed the color in our engine for that cell。

 yet our UI has not yet updated right So the data underlying our app and the actual UI here are out of sync。

 They are like changing my canvas does not automatically change my UI。

So what I have to do now is I have to do one more step and you all implemented this in pixelix art maker。

 right So that function， that paint function would return back to the event handler。

 the event inside of the event handler， you called paint cell that returns。

 And then we call this sync canvas method， or it might be called again， sync canvas with engine。

What happens here then is this particular function call， we'll check our canvas。

 which is our 2D array representation in our engine。

 and then it's going to go through all of the tiles and recolor them to match our canvas 2D array so it will go through all of the in this case。

 64 squares and update it so that it matches what we stored in our canvas。

You can see that after all that long process， we got a point。

 We got a situation where we now have a green tile that has been painted on my， on my screen。

 right You can see that that process was pretty involved。

 and we had to make sure that we manually went ahead and synced our canvas afterward。

 If you forgot that sync canvas with engine call， your U I would essentially never change。

 even though the canvas， like 2D array and the engine would。😊，And so again。

 the underlying idea here is that we needed to manually update the dom to reflect the new state or the new version or new representation of our data in our canvas。

Any questions here？All right。So again， this was our first challenge。

 this idea of keeping the data under our app and our actual UI in sync This we were able to do in Pixel Art Makere。

 but you can imagine a really large app you know， maybe an app even with with more pixels or maybe you're thinking of some app like Amazon's website or maybe maybe some game that you have the web game that keeping track of and keeping and managing our data and keeping our UI and sync with that data can be a challenge manually using the approaches that we know。

😊，And in addition， if you happen to go into the HML， which you may have done。

 the H was pretty cluttered。 right Our grid was 16 by 16。

 which means that we had 256 individual diff components that were added in our HM L。 So again。

 to show you what this looked like。 if I went in here。

 And I don't know if this link will work for you。 if this is a in might because this is repository as part of our class1。

 we'll see。

![](img/198a1b839e272df7f4c576fa6ec7fe1f_1.png)

Right， you can see here that we have。And this is very hard to see。

 so let me see if I can go ahead and fix my appearance here。Well， let's see。

 I guess changing to light mode did not do anything anyway。

 I'll zoom in so that it's maybe a little bit more clear， right， And again。

 apologies for the lighting。 But you can see that we have。Hundred， like over 100 individual divs。

 Each of them have some I D。 That's like R。 And then the row underscore C and then the column。 right。

 So that is pretty， pretty unwieldly。 And that's just for a 16 by 16 grid。



![](img/198a1b839e272df7f4c576fa6ec7fe1f_3.png)

系。

![](img/198a1b839e272df7f4c576fa6ec7fe1f_5.png)

So you can imagine that if we were to build larger websites with hundreds or thousands of elements on them。

 which a lot of websites we use do， this would be really， really challenging。

 the biggest problem here is is this idea of composability。

 We cannot really create custom H elements that we can then repeat。

 This is a very common abstraction that we use in computer science in a class like 301 where you abstract functionality out instead of repeating functionality。

 maybe we use a loop， or maybe we create some object and then repeat that There's a very core idea to computer science to essentially reduce this duplication But the way that HTML is set up is there's no way right now to create these custom elements。

 And so therefore you're ending up duplicating a huge amount of H code。Questions here。Allright。

 so imagine now thinking about just the tools that we've learned using pure Tpescript event handling this type of setup。

 just HTML CSS to create really large applications on the scale of something like Instagram。

 maybe Twitter， Disc， Netflix， etc ce。 all the many different types of apps that are out there that you use that are really complicated twitchitch or any live streaming site as well。

 right， You can imagine how complicated that would be to do just using the tools that we know。

 right you can imagine there are hundreds， if not thousands of event handlers per page with thousands of HTML elements and a lot of CSS styles。

 right that becomes really， really hard to maintain and very unwieldly。😊，And so this is why。

 if you were to go into the into industry today， maybe as an internship。

 I know when I was walking in some people were talking about interviews。

 So you're probably going through the process， maybe you're looking at some jobs in the web development world。

 if you did frontend， even as an internship or full stack。

 you probably will not come across a team that's using just just writing pure HM CSS and jascript because again。

 for these large apps， it is not a reasonable solution for building large scale apps And so it's not really preferred an industry on smaller websites like maybe a course website or a blog or something like that。

 it's reasonable because there's not that much going on。

 but on larger scale apps that's definitely very unfeasible。And so over the years， as you know。

 and this is not only with the web world with any any software engineering， but especially with web。

 over time as problems begin to exist with current solutions。

 such as the ones that we have we will begin to develop new tools。

 new libraries or new frameworks to try and bridge the gap and to make development of these large scale apps easier to improve something we call the developer experience。

 sometimes abbreviated as DX。 that's a very important part of of what we're doing。

And so one such solution was developed by software engineers at Facebook。

 Now Meta and it's called reactact。 right So reactact is a library。

 It is a set of tools for developing user interfaces which is part one and also second managing state or the data underneath our UI as part2 you can kind of see that this is correlating with the two main problems that we highlighted with our current setup for something like A02 Now react is a huge。

 huge tool。 It has over in this particular number has not been updated。

 so it might even be higher over 200000 stars on Gitthub。

 It is one of the largest projects on the entirety of Github's website。 It is very。

 very very big and very mainstream in industry and it continues to be maintained by Me。

 There's a team meta that's focused on react。 and there's a lot of also it's open source。

 So a lot of people can contribute to it as well and the main goals of react are these two key pieces。

😊，wo key pieces that we highlighted in the beginning。

 which are to make UI composable so that we can essentially create custom UI and reuse things。

 so we don't have to just write out a whole bunch of HTML and also to better manage the syncing of our data and our UI in our applications。

😡，喂。Questions so far。Alright， so the first one is what we're really going to drill into today。

 which is this idea of composable Ui。 And so the main goal of that we're trying to achieve with react is to make Ui composable And so react accomplishes this using something called components。

 So a react component is just a UI element in react。 right So just like how with HM L。

 we had Hml elements as our kind of fundamental building block of Uis in react。

 you can think of a react component in the same way。 It is the fundamental building block of our UI。

 So to make a user interface， we take a bunch of components and we will add them together， right。😊。

And so the way that these components are defined is they are actually defined from within our TypeSscript code。

 not from within HTML and how this works is we will create a function and that function will return the UI that's associated with that component。

 We'll see an example in a moment but in particular。

 what our function will return is something called JSX。

 So JSX is essentially a syntax extension to JavaScriptscript and there's also TSX for Typescript that enables us to essentially write markup similar to HTML。

 but within our JavaScriptscript or Typescript code。😡，Again， see an example in a moment。

 it'll be much more clear visually。But the really， the great thing about this is that it enables us to combine our markup。

 like our HM with our functionality， our Typescript into one file。

 So that one file combines associated UI and its associated functionality into one file。😊。

So let's see what this looks like So this is an example of what this might look like。

 So you can see on the left we have a function。 And again。

 this is why now you might be seeing because we're going to be working with these throughout the semester。

 This is why functional programming and talking about functions is really important because we're modeling everything in our react projects like functions So you can see here that we have a function and then we return something that looks kind of like HTMLm。

 but not really it's similar right So that is what's known as JSX。

 You can see here that our component。 this piece of Ui in this case called a video listing。

 It is defined by a function。 and that function returns this markup called JSX。

 which is essentially going to specify the UI for that element。😊。

We can also pass in data into our components， which makes it really nice because we can pass in variables kind of like how you pass in props in HTMLm right so in a link。

 maybe you use the Hf property in a image， maybe use the source property right that passes in some data into our UI In this case。

 we can pass in more data into a element。 and the good thing with this is that we can pass in any type of Typescript object in here。

 So it becomes really， really versatile and powerful。😊，The great part is。

 as you can see here is we can also then be kind of interweave Typescript and Tscript objects into our markup。

 So you can see here that my what I am trying to produce here from the left。

 this particular component is of like kind of what you see on the right hand side here It's a video listing So I can take in a video as a property。

 and then I want to display maybe the thumbnail， the title。

 the description and a like button on there。 So that's my Ui associated with a video listing。

 And so I can take in a video object as a property。 And then in my markup， I can say， for example。

 H3 andP is something that looks familiar。 So I can pass in the name of the video to my header or the description of my video into my paragraph like so and this will correctly render my video listing with the data interweaaved。

😊，Another cool thing here is that you'll notice that we can actually nest components inside of other components。

 So maybe in another file， I created a like button component。 Well。

 I could use that like button component inside of the markup of another component。 This is really。

 really useful because it allows us to nest elements and kind of create this component and hierarchy。

 This is， again， really useful for reusing our UI。 So instead of having to， for example。

 recreate a like button every time I want to use it from my site。

 I can just make it into a component and then reuse it wherever I want to use it。😊。

Any questions here so far？Yeses，对。哎好。对。没。这个好的。You， you could so。

 you could create a using using the dom。 Yeah， you could create a div using the same dom dot create element by I D or sorry。

 create element， div passing data。 but we'll see here in a moment that and as we work through this that this particular way of creating our elements ends up。

Being， being better for different ways， in particular， passing， passing in data。

 keeping our UI and our functionality in the same， in the same file， reusability， et cetera。

 So you could， in theory， yeah， this is not something that's necessarily completely brand new。

 It's just abstracting that functionality to a different way。 And this is ultimately， again。

 when I say， and this is good for everyone as well。 like in the end of the day， Javascript， H Tml。

 CS is what powers all sites。 And so really， that is our baseline。

 these tools are just using those things and creating abstractions。 So it's easier to manage。😊。

A good question。All right， again， I already mentioned it enables composability。All right。

This is an example of a component。 We again， we have a function。 It has some input。

 We return this markup for our UI。And so the question is that if we have all of these components。

 right， these are all functions。 like video listing might be a function， maybe a page itself。

 like my entire video list page is is a function， then how do we load a react component to begin with into our page。

😊，Right， because right now， we're just saying the reactor a bunch of functions。

 How do we actually get itch to， to show up。And so how this works would be something like。

 something like this。So we would have some initial HTML file except our HTML file is essentially an empty shell。

 So there's nothing really in it。 it's just there because again。

 every time that we request a website from a server， we get back some HTML file。

 we have to do that right so we get some HTML back But then when we load our initial our initial ja code our ja code will grab some blank container element and then fill in our a react component in there that's kind of our starting point and then everywhere else we can just use our react component as our as our page。

😡，So again， here you can see at the top in blue， I have a rack component。 This is our starting point。

 It says app。 And for right now， it just is one single right。

 It's not really much not really much in terms of functionality。

 just a paragraph that says hello world。 and then my code underneath I would create like a root for a react or react app。

 and we would then render inside of that container our element。And from there。

We will see our react component rendered on the screen。And again。

 our react component up here in blue can contain many other react components。

 so even though here I just have one component there， I could have many。

 many components that are kind of within that component and we can mix and match and it would still all render correct。

Any questions here？Allright， and so through this step， I also have a note， react。

 will manage the dom for us and update our UI to essentially match how our component specification。

 So react take takes care of this for us。 So instead of having to go in。

 manually modify the dom to create elements， react will do it for us。 And also in the next lecture。

 when we kind of begin to expand upon reacts functionality and how it makes it easier to modify and use data。

 this becomes even more powerful。😊，So there's a link here that feel free to open if you would like。

 this is go dot unC toeddu slash 426 L08。 So this is another stack blitz that actually has a essentially blank version of react set up。

 And so we'm going to show you kind of how this works and we'll hook up our our react component to our UI。

😊。

![](img/198a1b839e272df7f4c576fa6ec7fe1f_7.png)

Together。

![](img/198a1b839e272df7f4c576fa6ec7fe1f_9.png)

All right， so open this up here。And again， if I go back to my slide just to。So you remember。

 this is our link， it's just 426 L08。Wait a minute that way。Anyone who is still typing it can get it。

All right， so。Once we are here， you'll see something like this。

And you should see on the right hand side nothing shows up because there's nothing in our HM right now。

 But what I want to point your attention to is our， let's see here if I can。

Kind of make this a bit smaller。 There we go。 You should see the source file on the lefthand side in the file Expr。

 And so if you open source， you will see three files in here。

 we have our component app do tsx which is mapping very similar to the one that we have on the slide and then we'll ignore student listing for now and we also have main dot tsx。

 And so main dot tsx is our initial file that loads when we load our site。

 This is what is connected to our Hml， So you can notice here that in index Html。

 I have a script tag so probably be in the header， but this is what the template gave me。

 So it's kind of sitting in the body but placement is not too important。

 you'll notice that that gives us our source。 So this is what connects our Hml with our type script。

 and you' also notice here that in our body。 we just have an empty div。

 So there's nothing in here right now。 and what we want to do is within this did。

 we want to render a react。Component？So how do we do that？So in Maine。

 we want to first render our app component， which should just say hello world。

 and so we will use the same steps that we specified in our slides over here。

 so in our slides we had these two main steps where we create our root and then we will render our app in here。

So we use create root and create rootot is a function that should be built into react。

 so if I type in create root。And let me see if I need to have to import this。Okay。

 so I have here in my in my official docs I have the import statement for some reason when I was testing this out。

 I think if you do this in VS code it will autocomplete for some reason stackpls did not want to so I'll copy this over It is our import statement from react that allows us to to do this step so。

I'll go back here， you'll see it in our code。So I'll kind of increase my。My size here bring this。

Let's see what's happening。Okay， there we go， so I'll import。Create root。

 And so now what what do we pass into crate root， Well， we will pass in our container。

 You could even see here。 it says that we need to pass in a container element。

And so our container element here is going to be that empty div in our index R HTMLm。

 which is linked right here。 We have this divb Id root。So using the Dom。

 what we talked about our last module， we can select this by writing document。

 right dot get elementement by ID member get element by ID allows us to grab an element from our site and use it as a reference in our HM or in our Tscript。

So I'll type in root here， and I need to now save this somewhere。

 so I'll just write const root equals so I'm essentially saving my reference to my root here。😡。

And you'll highlight over， you'll see that the type of this variable this constant here is root。

 So this comes from the react library。And then finally。

 I will write here root do render and in render， I will then pass in a react component。

 And so the cool thing with this is that I can use the same JSX syntax in here and just write app like so as if this was a as if this was a regular kind of just like how we write an HTML where we have our tag。

 I'm using a tag for my react component called app。😊，All right。

The only other thing here note is that this needs to be imported。

 so I will import this file from from here。 So this is just， again。

 a relative import import app from my app dot T SX file。

 And you'll see here on the right hand side now that I have my UI rendering on my screen。

 so is a very basic example where I have my single component。 I render it， and now it is available。

Questions so far。All right， another thing that I can do here is I can continue to add on to this。

 So let's say I want this to be a div instead。Wops。Close right。 So again。

 this is some syntax that you'll might have to kind of get used to because it's a little bit strange in them in the beginning。

 but we are again， just dropping in and mark down very or sorry， markup。

 very similar to HTML directly into my into my component here。Or sorry into my， yeah。

 as in in my return statement， so I can paste in， for example， again， hello world in here。

And it will render hellello world。 I can add other elements in here， too， like a paragraph。

 this is a test， and you'll see that we begin adding on to our component。So this is pretty。

 pretty cool Any questions so far？Now， what I want to highlight is kind of expanding on this idea and going to where we we can start adding in some props or some properties。

 So in my student listing dot T S X example here， you'll notice that I have a similar。

 I have a similar setup， I have a function。 So again， with all of our react components。

 they are functions。 And you can see here that I've created a function called student listing。😊。

And student listing takes in two properties。 It takes in a name， which is a string。

 and it takes in a major， which is a string。you can see that right here。 I have my type props。

 that can be anything I want。 I can add on more properties to this。

 And then I just have a very simple div that places our name and our major as paragraphs。

So the cool thing is that this is a react component now， and so from my other component， app dot TSX。

 I can use my component from the other file in in this particular component here so that I can nest components that way。

😊，So I can write in here student listing and the way that this will work is student listing will require me to pass in those properties just like we would pass in props into regular HTML。

 So if I highlight over this， you'll see that it says we're missing name and major so I can type in name and the syntax for this is that we will use these curly curly braces to pass in some ja here and I' just going to pass in a string so let's say I pass in my name here。

And we need major as well。Which can be here computer science。RightSo right here。

 you can see that I have used a component from my other file in this component and it renders on my screen。

And the good thing about this is that I can now reuse this。

 So if I want to have many student listings like so。

 it will work and it will display all of them directly just by copy and pasting that component。

So if I were to have had done this without react， I would have needed to have an individual divb and an individual paragraph for every single name and major combination。

 and so I would have probably in this case， let me count here six individual divs and 12 paragraphs in my original HTML but now with react I can reuse this particular element。

😡，哎。😊，Another great thing about this is that I can， I can also。Iterate over a collection。

 So in this particular case， I'm going to demo this where instead of just copy pasting。

 because I have JS X， which is this kind of hybrid between H T M L and jascript。

 I can made a Klude and create a list of students by iterating over a list。😊，So in my component。

 I can write in here like cons names。Let's say I have my name。

 I'll add some of my Ts who are here today。Like so。 So these are three individual names。

 And then I can iterate over this in my H T M L。 or sorry， in my GS X。

 So I can write here in the syntax again， you will read the syntax in the reading。

 So it may seem a little bit wonky， But youll， you'll see it。 You'll see it again。

 I can write names here。 dot for each。😊，This takes in a higher order function that has name here as a input。

 And so then I can just take this student listing。 I'm going to delete all these。Paste it in here。

And I believe I need parentheses， which again， you'll see why later。And I then should be able to。

Take my name and replace it with name here。Like so， and I believe I have a syntax issues。

 I'm just checking to see might where this might be here。Let me see if I just。Do something like this。

 this might be fine。My， let's see if I'm forgetting something， I think。

I can also try something like this。 It's not necessary， but。Well， I forget the exact syntax here。

 So I'm making I'm making a bit of a mistake， but ultimately this type of syntax will work。

 I'm going to， when we do our example， I'm going to double check exactly what I'm doing wrong。

 I think I'm blanking on one thing here。 But again。

 the cool thing is and you'll see this again that you should be able to do something very similar to this where you can iterate over a collection and then you can display a bunch of components based on that based on that iteration。

 Okay so I'm going to comment this， We'll come back to this so that I remind myself what I'm doing wrong because I think I'm very close。

 But its when my suspicion is something with my parentheses so I will get back to that。😊。

Another thing here though， that I want to highlight， which I think is really useful。

 is the fact that we can also essentially do what we would do with event handlers。

 but do it just by passing in a function directly into a react component。So instead here。

 if I go back to my name here。😡，And I were to instead。Right so this is just。

 I'm expanding the south is a little bit easier to read。In react， we can use something called the on。

 actually， I'm going to do it inside of here， so it's easier。On click。

And on click is an example of setting up an event handler very easily using react。

 So the way it react works is you have a prefix on， and then you have a bunch of H dom events。

 So like on click。 and we can pass into on click a function that we want to run when we press on our element。

 So this essentially allows us to combine a event handler with our with our UI in one file without having to set it up separately。

 So I can create here like a function。😊，Called action。Which just says alert。

 and let's just say that we alert our name here， and I could just pass in my function action。

So now if I press on my name， you'll see that it pops up an alert that says my name here。😡，Right。

 so luckily， that demo， that demo worked。 So this is an example， again， of。Using event handling。

 But within our component and in JS X。 So that way， we don't have to create a separate file。

 manage all these event handlers separate from our H TMl。

 where we kind of have all these references using like a documental element by I D。

 And then we hook it up。 We can just do it directly on our element here。

 So there is really no confusion in how we go about setting。Setting that up。

 And as we manage it with larger and larger and larger apps， it becomes easier to work with。

Are there any questions here？All right。Perfect。The main thing here that I want to highlight and as as we begin to learn about react。

 you'll see this is that component-based UI in the way that we have set it up helps us to transform the way we think about user interfaces。

 We go from thinking about UI as the statictic predefined A HM file into kind of this into different pieces into components where we take UI and related functionality。

 we wrap it together in components， and then we can use them， reuse them， compose them。

 etc cea as as we wish。It makes refactoring much easier。

 We could refactor our code just like we would in a classic 301。

 where you refactor to get rid of repetition， to use composition。 We can do that here。

 as well with our U I。😊，And so we can also then begin to conceptualize our UI in the terms of a component hierarchy where we essentially have a bunch of smaller elements that might be inside of other elements。

 So it creates like a hierarchy of UI。So what I'd like you to kind of think about here is with with a partner。

 So in the last three to five in three to five minutes， there's also a gradecope submission for this。

 Think about this is a sample page if anyone recognizes this page， This is Ikea's website。

 And I would like you to think about how we might be able to break this page up into individual reusable components。

 So I want look at this， maybe see what is reused what might we be able to to separate off into components。

 and we'll talk about this and in a few minutes， you can also submit your thoughts to Grcope for attendance。

 We'll give three to five minutes for this。 and we'll talk together。😊，We'll begin to wrap up here。

 does anyone have any thoughts on this， how we might be able to conceptualize this UI as different components。

😡，And你， yeah。Yeah。嗯。他的还有。Exactly， yep， so the first thing you might notice off the bat here is that again。

 we're thinking about this idea of reusability， right， And so as was mentioned。

 it's perfect that we end up reusing these list items right over and over again。

 So each of these list items might be able to just be one react component。

 maybe something like cart item。 And then that cart item can just be reused multiple times instead of us having to duplicate our QI。

😊，Any other thoughts？I think that's the main one， but。第二。😡，So doesn have events exactlyactly， yeah。

 great， great point。 So this is one Also I I believe I selected。

 which is these these little steppers here。 So this might be a great component because again。

 it has UI and functionality attached to it。 In addition， other parts of our site。

 maybe outside of the card might use this like we might use this in an actual in actual page listing。

 maybe we use it somewhere somewhere else for like coupons or something I'm not sure。

 So exactly that is a perfect thing to reuse。 So those are great， those are great examples。

 Some might also say like the icons。 like maybe each of these icons are the same component。

 but we just pass in a different image into it。 So that could be that could be an option as well。😊。

Ultimately， no。 So again， that's exactly what we highlighted。 In fact， here。

 there's some other ones like a header。 So we have header。 And then we have shopping cart。

 And then inside of shopping cart， we have three different cardt items and inside that Web steppers。

 yeah。😊，Yes， exactly。 Yeah。 So on in addition to this。

 there might be another global component this large。 That's for the entire page。 correct。

 So ultimately， though， you'll see that， and again。

 the main idea that I wanted to bring up here is the fact that we can create these component hierarchies where components can be nested and we kind of create this and maybe well I give it away here。

😊，I might have a blur。 I'll just say it creates a tree， right， It's a data structure of our。

 of our UI。And again， in addition， this is directly in this directly relates to what you learn in Comp30 1 with composition。

 And this is a major， major part of software engineering。And also， in addition here。

 I believe that after this is I thought about this， I think I have the solution。

 So this is actually something that you all may come come with， come up with as well。

 I completely forgot about this， because I， I typically。I I typically do this。

 Its I just completely escape my mind probably because I'm lecturing it。

 So very small technicality here。 the for each function doesn't actually return what's inside of it。

 right， just runs it like a loop。 a map is a function that actually goes over every element and then returns。

 So in this case， I'm trying to return a react component every time。 So if I change this to map。

 it should probably work。 And there we go。 So now map works。 And you can see here that if I。

 I think I need to rerun my page here because it is。😊，Let's see， is there something？

I'm going to copy。卖。This should actually not be any error with the actual code。

 I think this is just an error with the web container breaking。So let's see here can find module。

 yeah it's installing， let's see if it fixes itself。There we go。 Finally， Okay， so again。

 that was not narrow there。 That was just stackless breaking。

 So you can see here that we've looped over each of these each of these people。 It can add more。

 like David is here。 It can add him， And you'll see that it just adds a new element。

 So this allows us to duplicate using a loop， just like how we typically do our our U I for each individual element rather than having to create an individual one for each。

 Yeah。😊，Good question。 So actually， no， the reason why。 And this is what I forgot。

 So the thing is with， if we kind of think about this as its own， as its own statement， right。

 So what we put in here into these parentheses can or needs to essentially。😊。

Eate to a react component。 And so if you call for each for each。

 no matter what as a built in jascript function， it never returns。 So it'll always be void。

 for example， again， if I will go into names dot for each， I believe it should say， whoops。

Names dot for each。And if I highlight over this， you'll see that the return type of my function is void。

 Meanwhile， if I do a map instead and I bring this back。Mps return type is a in this case。

 it is a list of elements， yeah。4 each is is mainly used inside of just Typescript。 So like another。

 it's basically another way of writing a regular for loop that just repeats a certain block for every element。

 Yeah， so it's just another way of writing a for loop。 I just， I forgot about that nuance there。

All right。Perfect， so it does work。 You just have use map instead of for each。

 And that should be a teachable moment for you all as well to remember not to use for each for that reason。

😊，All right。Where is my。Well， I lost， I lost my tool， I think， oh no， here it is， okay， perfect。

So another example is on the official documentation so if you go to this thinking in a react。

 this is again part of the documentation that you will read as part of the reading。

 but you can see here again that it talks about breaking a UI into different components for example here I have a very similar idea it's a product list but I can have these individual product rows and then that is like iterated over in a product table etca。

 so that's kind of our same type of idea of breaking UI into individual components and then creating these components and then composing them together。

😊，哎。Perfect。So all in all， as we have kind of seen and we're going to see even more because right now。

 the only amount of functionality that I showed in this example was just a event handler。

 but we're going to be going more into this on Thursday and you'll see this in the reading as to why react components are so useful for for managing our data and functionality but you can kind of see that right now we have reduced our files。

 our number of files down from three we started out with three individual ones。

 one for our view or HTML one for styling CSS， one for a functionality typepescript and we have now we have now reduced this down to having one TSX or JSX file that is associated with a react component and that react component has both the UI and the functionality and then in addition。

 we also have a CSS file that's needed for our styling。

And the way that this would work is you just import the CSS file into a RA component just like you would with a regular import statement。

 so therell be import and then like dot slash styles。 CSsS like so。

And this has an ultimately a very positive effect on our developer experience。

 because now all of the functionality in UI for our piece of Ui is contained in one place。

 So we don't need to have to kind of go into all these different files go through， you know。

 as we saw in in a 02，3 different files just to figure out how， you know。

 a piece of of our views actually working。 You can just have one file for your component。

 You can have your your UI and your functionality in one place。😊。

But there's still one thing that would be nice to combine， which is also this step。

 our styling and our and our view and functionality because we have what we're saying is we've gone from having a separate HTML and CSS file to now just having a CSS file along with our react component and CSS and you probably have felt this as well as you're working with working with it over over time。

 maybe in another class， I know if you took 590 with Chris。

 I believe that project used Angular so that you saw a lot of HTML CSS as separate files right。😊。

There are are issues with it。 It it's annoying for different reasons in terms of our developer experience。

 The first one is having to switch between files a lot。

 So you know you're trying to edit a UI to make it look a certain way。

 you're constantly having to switch back and forth between your CSS and your HML， which is difficult。

 But more so you have to manage a bunch of these H or you have to manage a bunch of these random CSS classes these are CSS classes that you have made or you've given a bunch of elements of certain class。

 you have to then go and apply some styles to it and this scales very poorly because if you have thousands of HTML elements you might have hundreds and hundreds of CSS classes。

 if you try to go back after the fact to edit that project。

 it becomes very difficult to know what CS is really affecting what and the fact that you can have like CS from a higher like a top level。

Component affecting the styling of something inside of it。 And it just becomes really， really。

 really hard to see where what styles are being affected on what element So that is our。

 that is a fundamental issue， especially as we scale these applications。And so again。

 as we talked about in the beginning class today and as we will continue to talk about throughout the semester is that we add these different packages。

 these different libraries or frameworks into our environment to make certain things easier for us as developers。

 we added Typescript to make it easier for us to catch type errors as we develop our apps。

 we added react to better handle creating user interfaces and also managing state。

 which we'll see next time。 And so these frameworks that primarily been Typescriptbased where we are essentially augmenting jascript and Tpescript in some way to make it easier for us but we can also install tools and frameworks that affect other parts of our app as well。

 including CSS So just like we have been installing different things to to make coding and Typescript easier we can install things to make CSS easier。

😊，And this is where we're going to be introducing something where we go from our three files to two files and we can just go to one file where we combine our UI。

 our styling and our functionality all into one file， which makes it really。

 really easy and nice to work with。😊，And this is called tailwind， so tailwind is a CSS framework。

 and it provides a bunch of built in styling classes that we can apply directly to our markup。

 So in this case， HTML or types TSX。😡，We'll show some examples in a moment。

 but essentially it essentially allows us to just directly apply styles to our elements。

 We do not need to worry about maintaining hundreds of different CSS classes。

 We don't need to worry about all these different files and connecting everything。

 We can just apply the styles and then the element that we say that we add a style on that element will just get styled directly。

And it ultimately helps us to remove that extra CS file dependency。

 And we just go down to having one single file for our react component。

 and that will handle everything in one file。And so tailwind is one of the largest and most widely used CS frameworks out there。

 It's extremely， extremely powerful。 There's really not any downside to using it。

 as we'll see in a moment。 There are a lot of different companies that use it as well。

 So I know NASA is one open AI， I know uses it。 Google and many other companies use it because again。

 it helps to just improve the overall developer experience。😊，はい。So how it works。

 And I'm going to show a， I'm going to go in here to the website so you can kind of see what this will look like。

 So you'll see here that on the left， I have some styling or my component。

 And then the right I have my actual UI。 And you'll see that what this is like is that we add。

 And again， I know it's hard to see。 but unfortunately。

 there's no way to make this light on the website。 we add in into the class section a bunch of these predefined classes that match two different styles。

 And so it essentially allows us to just directly to an element add in styles。

 and it will then the style according to the specification。😊，And as we add those styles。

 they will change our UI。

![](img/198a1b839e272df7f4c576fa6ec7fe1f_11.png)

There's a huge library that are like a docs page that really discusses all of the different styles that tailwind as。

 right， There are a lot of different things and and they're nicely organized。

 So things like text right， So font size， font family， you can click on it。

 and it tells you a bunch of the different classes in the specification that's used to， for example。

 increase your font size。😊，For text SM， for small L G， for large Excel， for extra large， etc cetera。

There are a few benefits to this approach。 One of them is that a tailwind also is slightly opinionated regarding kind of different。

These， each of these individual values， like large， what's extra， large。

 What's small is dictated by tailwind style guide， right， So you're essentially going to be。

 and you can， you can go outside of this and use your own。

 So if you didn't want to use like text Excel and you wanted to use something that's like 19 pixels。

 Your style can be written as such。 So you could write something like text。Wops。

Text and then 19 pixels。 And this will also work。 So you can pass in directly values if you don't want to use their presets。

 but these presets are really good because they are they are standardized。

 So it helps to make your UI more consistent and improve your user experience。

 We'll be talking a lot about specific styling stuff in our design module。

 but this really helps helps us there。RightIn addition。

 another nice thing is that you'll notice as you begin using it because again。

 it seems very daunting at first。 you have all these different styles is typically there's a prefix that's associated with most of these classes of styles like text as a prefix background color would be like Bg that's like a prefix。

 And so everything that's associated with a background will start with Bg。

 And so even though it seems maybe daunting at first。 and of course。

 you're welcome to always use the documentation as we use this。

 it'll become a lot easier to pick up as as we go through and work with it。

 So you'll have a lot you have a lot of chances to work with this in your next assignment。

 which we'll be releasing next week。 And I think that'll be that'll also be a fun one。😊。



![](img/198a1b839e272df7f4c576fa6ec7fe1f_13.png)

Becauses you'll be， you'll be recreating one of the New York Times games。 So I think that'll be。

 that'll be a lot of fun， right now。😊。

![](img/198a1b839e272df7f4c576fa6ec7fe1f_15.png)

Some of you might be wondering if you're maybe because there are a lot of people as well that I that I talk to regularly who maybe are less convinced about tailwind。

 or especially when they see it， they're like， okay， well， this seems fine。

 but you also now have like these thousands of CSS classes。

 So doesn't that somehow make our app less， like doesn't it add a lot of bloat right to our app。

 if you have like thousand，2000 different classes， wouldn't that wouldn't that be a problem。

And the answer is no。 And in fact， using tailwind most of the time is more optimized than using regular CsS。

 The reason is because tailwind， when our app builds。 So remember。

 our build step is where we went from Typescript right to jascript。 we have that conversion。 Well。

 in that same process， we can also go from tailwind to CS That's part of our build process。

 And in that process， tailwind will only keep the styles that you use and none of the other styles。

 So ultimately， let's say you use text like large text and maybe background colored green。

 Those are the only two styles you use out of the thousands that they have。

 the CS that is created by tailwind will only include those two styles。😊。

TheAnother good thing with that is then you also have no duplication because any element on on your page that uses that text small。

 we're not duplicating that class over and over again。 It just ships one text SM class。

 and then all of your elements use it。😡，And so actually our bundle size that CSS that it ends up producing is really really small and oftentimes the one about as small as you can make it and so that really helps performance and make our app faster so actually tailwind does the opposite effect and you might think it makes your CSS often faster rather than slower。

😡，And again， I just want to highlight again what I mean by build right so again before we had our apps with HTML Typescript and CSS。

 we built our project to put it on verll or on a server and in that process our Typescript code gets converted into JavaScript code like sell right so that is part of our build step Vet is what does that for us that is a build tool。

And so then when we fetch that website， we'll get ja back。All right。So a tailwind。

And I'm going to go back to that slide。 how this works is we will build our project。

 You can see up there， I just have react component files and then our type script。

And just like before， V will convert all of our Typescript into JavaScript。😡，But also。

 tailwind will create a CSS file based on the tailwind classes that we used。

RightAnd so in our configuration， so there's this file here called V dotconfig。t ts。

 and in the next assignment you can open it up， we actually add in this tailwind plug in Vt so just alongside our normal Typescript build process。

 we also have this tailwind build process and so as we build our project we will generate CSS。

And there's a really nice animation on their website as well， like if I open this up。😡。

And I go back down。Here， right this is kind of an example。 So you can see that we add styles。

 And as we add those styles。 sorry again， this is a little bit hard to see because it's dark。

 we are adding only the used CS into our final CS file that we create。

 So we never have a duplication。 We don't need to worry about writing CS creating our own classes。

 Tawin handles it and Tailwind will create an ultimately ultimately very small CS file containing all the styles use in the project。

 And you can see here that Tailwind right removes all of use CsS when building。 And in fact。

 sometimes most of the time， your CSS is less than 10 Kb right it's a very， very， very small file。

 And that is really， really helpful for making our apps fast。😊，Are there any questions here？Yeah。有。

Yeah。Yeah。这问题怎么了啊。Yeah。😊，Great question。 So this is again， the other。

 So if people people who are skeptical of tailwind。

 that's one of the main concerns that they have is your ultimate styling or your ultimate file。

 what you end up with is you have a bunch of styles attached to each element。

 which kind look cluttered。 There are a few， there are a few ways， though， to to remedy this。

 So one is the more components that you and the more component what's the word component ties is not really the right。

 I guess the more compartmentalizer app is where you have a bunch of different components。

 you can have styling attached to your component。 And then instead of reusing the style。

 you can reuse the component right So then you don't have to reuse a lot of that CS。

 Another thing is which might just be hiding hiding the problem。

 It's like when you're cleaning your room， just stuff everything into a closet。

 is just use an extension that that can kind of minimize it。

 And then you can show it when you want to So that's another thing that people do。

 it's not necessarily the best solution to that。😊，But in general。

 I think the benefits of having your styles visible there end up outweighing the negative。

 because when you're developing， you can very easily see。

 especially you can imagine when you're developing。

 let's say you have a lot of divs and you're using a lot of flex boxes。

 maybe you have like column and then you have a row inside of the columnter。

 if you had like a regular CSss file， you might have three nested divs。

 But knowing which style is applied to which is harder is harder to know when you're developing。

 But if you have tailwind， even though your styles are listed out。

 it makes it then very easy to be able to quickly glance at your at your component and see exactly what component does what。

 So that's a very good very good question， one of the main concerns with tailwind in the end， again。

 it's up to also you as a developer， know people， some apps may not use tailwind they might do something else。

 But if you follow those things， good component architecture， maybe。😊，You know， reusing styles。

 you can also technically make if you have like a really long style that you repeat a lot。

 you can create custom styles and tailwind。 So it abbreviates it even more helpful。

 So using those things might help to remedy that problem， yeah。Any other questions？Alright。

Let's see here。 I think we。Yeah， so again， the lastarrow I forgot to show just then。

 even though we're using now react， we're using tailwind， again， key thing， ultimately， our user。

 when we load our website will get HTML， ja and CSS。

 even though we're adding all these layers of abstraction these tools to help us in the end what's happening under the hood。

 we're still getting those same three types of files， we're just building on different layers here。

Now one thing I'll note is that because so last semester is able to do a demo in class。

 but because our classes are 75 minutes long， having a one 75 minute long class dedicated to tailwind would not have filled up the space very well and so we introduced it here but what I'm going to do is I'm going to release a video showing you kind of a demo of me recreating some pages on the Excel site using tailwind and base reactact so you can see an example of how would somebody maybe go from traditional CSS or just looking at a page and actually writing tailwind to create those styles so with that video plus we'll have some other resources posted and kind of description in the next assignment you will all have the chance to really build this up I will say ahead of time because just to put this out there already on any future exam any future thing we're not gonna ask about tailwind in terms of tailwind styling so you don't you don't need to memorize it it's just something that again as a tool。

We're going to use。 And so it makes it easier for us to style。

 But I don't want you to get too hung up over like memorizing each of these individual classes，So。

 again。Back to where we kind of were， right， we talked about react。

 where we introduced react for making our UI composable next time on Thursday。

 And you also get to see this in the second part of the reading。

 you will learn about how we will better manage the data UI connection in our app using features of react。

 right So I think we can end a little bit early for once today。 So if you have any questions。

 feel free to ask me or can send me an email or come off hours。 We'll see you all on Thursday。😊。



![](img/198a1b839e272df7f4c576fa6ec7fe1f_17.png)