# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p11-Lecture-11---路由与Web应用架构--BV1ToXHBuEhw_p11-

Al right， everyone， it is a time for us to get started。 Welcome back to another lecture for Com 4。

26 modern web programming。 This is lecture 11。 So today， coincidentally。

 we're actually going to be starting a new module。 But this module is really going to be tying into the one that we have been working on with react。

 We're still， and for the rest of the semester， we're going to be using react。

 So we're still going be talking about react today。

 But we're going to be kind of expanding upon it to go from just react for building kind of in managing Ui to a more general framework for building web applications。

 All， so。😊，The first and only announcement that I have for today is that。这个是。There we go。A3， again。

 was open on last time。 And so it will be due on Wednesday。

 A lot of people have already started from what I've seen。 So great great work there。 Remember。

 we have office hours on Friday on Monday on Tuesday and on Wednesday。

 So make sure that if you have any questions because I know it's a larger assignment。

 definitely feel free to check it out and looking forward to seeing your final implementations。

 Another thing that's not on here， but I will mention again。

 is if you're interested in attending hack and see。

 I believe the registration form is closing sometime around October 3。 So sometime next week。

 So highly recommend if you have not been to hack and see before or maybe you have done other hackaththons。

 but we're unsure highly recommend that you register is gonna be a lot of things。

 you can work on a project， maybe even use some of the stuff that you've been learning in 426。

 and you will have the chance to probably get free food and mergech all the other stuff。

 So highly recommend it's a great way to。😊，People to build some apps and maybe in the end。

 have something to put on your portfolio， All right。

So we're going to be starting off this section here by kind of rounding out what we've been talking about with react。

The last three lectures， we've talked about react。 We talked about making our UI with T S X。

 We talked about managing states。 and then last time side effects throughout that entire time。

 we've talking about that rendering process of how we update our state and the state change changes our UI and react manages that for us。

 So react has added a lot of incredible things to our developer toolkit for building web applications。

 One of the main ones is composing our app and composing UI， in these things called components。

 components essentially encapsulate the Ui and all the functionality for a specific part of your app。

 it include makes it far easier to， for example， N components。

 reuse things and just build larger and larger apps。😊，It also， again， as we've been talking about。

 it simplifies the workflow of how do we manage data in our application and how do we kind of maintain the reactivity。

 where if we change this data that we have our UI reflect our U I to re to reflect that change。

 So with react， we've been able to do this and react handles a lot of the hard work and heavy lifting for us。

 Remember back when you're doing a 0，2 in the fundamentals module。

 we've had to use things like event handlers， etc cea， to do that。 And here。

 it's all managed by react。😊，Again， this just helps to help us to ensure that our UI and our data remain in sync。

 And then finally， we also talked about tailwind a bit。 and you're maybe with with a 03。

 you're getting some practice using tailwind again will be having a lot more practice throughout the semester with it。

 So it's something that we'll be building up over time。

 But tailwind is great because it helps us to essentially reduce our this idea of creating UI using HTML and CS and also Tyscript。

 everything can be combined into one component file so that all concerns regarding a specific piece of UI are defined in one place。

😊，Any questions so far？Amazing。What I want to highlight now with some diagrams is just kind of bringing us back to this idea of our client and our server and how react kind of works in this particular model that we saw in the beginning。

 So when we're in our fundamentals module， we talked about this where we have our client。

 We have some server。 And then maybe we have our project at the top right And this is the project that we're working on and VS code or any Id of your choice。

 So the first thing that we do is we develop our project， we write our code。

 And then the next step is we actually go ahead and build our project。

 Build is this process of getting our code that we've written ready to be deployed right onto the server right you can see here that we can deploy using a tool like verll。

 when we deploy using verll ver runs the MPm run build command and it will build our app using something like Vet So Veet has been building for us。

 And what this does is it takes all of our Typescript code。😊，It converts it into ja， right。

 If we maybe had some tailwind， it will write a CS file for us so that ultimately。

 even though we're using all these very nice tools， when we're developing our app in the end。

 our app is still H TM L CS， S S and ja once it gets to the server。😊，Al， so you can see here again。

 Tawind mix1 C S file。And this particular jascript code。

 it's kind of important to think about what ends up actually being part of this jascript。

 So in something like a02， when you all took a screenshot of this when you submitted your app。

 you saw the event handlers， maybe some of the things that you coded up。

 that was in your final jascript file that you got from the server。 But also in this case。

 since we're dealing with react Now， we have all these other pieces might seem a little bit strange here kind of feels a bit abstract now。

 But in the end， all of the stuff we're using all of our components， all of the Tpescript code。

 all node modules that we import for react， everything ends up in the jascript files that get placed on the server。

 So even though we have all these things that we're working with in our app in the end。

 what goes on the server is still just jascript。😊，And it's important to note here is that the H TM L file that we have ends up pointing to using in the metadata using head or script tags to our C S and our ja。

 so that when we get the HM L file， we'll be able to also make a request for the CS S S and ja。😊。

Questions so far。All right。So after this build process， we end up with H TM L。

 CsS and jascript on our server， right， So this could either be in our local dev server， right。

 So using our local host 3000 or 426，0， whatever URL you get in local host。

 if you're using if you're developing locally。 Or if you put this on the web。

 it is on on the Internet using Verll， right， So this is like with a 0，2， Once you deployed。

 there is a verll server， Versell has many servers。 and one of those servers had your project on it。

 And then whenever you went to it with a URL， you were able to access these files。😊。

So now that we built our project， I'm going to just。Remove that part。

 So now we're just left with our client and our server。 right。

 This is the same foundational model we introduced all the way on the first lecture。😊。

And so what happens then when we load， I use local hostst here， but it could be a real URL as well。

 What happens when we request our homepage on this site， right。

 So we make a request to this URL and we get back， Well， we get back indexed on HM from the server。

 the same process that we had even at the beginning when we used our just a basic a0 a01 or a0，2。

 right， you make a request and you get an HM file back。 same process。😊。

So now after we load the H TM L file， it shows up here on in our， in our client side。

 And once it's here in our browser， once our browser retrieves this H TM L file。

 we then start rendering our， our。😊，Our the H that we get。 So what that means is， right。

 we have the H file。 We then need to show it to the user。 And so our dom begins to be filled out。Now。

 what you'll notice， and if you open a 0，3 and you go to the index HTML L file and if you also kind of go back to our first react lecture。

 we know that we have our Hm now is kind of like an empty shell。 right。

 We have like one div inside of it that's empty and then react will go in and render the remaining components in that space。

 right， So really here， the H， we get back is empty。

 So our dom tree doesn't really look like anything at this point。

 It is basically just an empty shell waiting for react to fill in the missing pieces。 right。

 So at this stage， nothing， our user sees nothing。 It's an empty page because that is all the Hm that we got。

Does that part ring a bell make sense？Perfect。😊，Right and so again， again。

 wrote up there mostly empty because react will render this in later。And so at this point。

 while we also are starting to render， we are going to fetch the CSS and ja files that we need for our site to work。

 So that index HTML file has some metadata。 It has a head tag。 It has a link tag that point to sorry。

 a blink tag or a script tag that point to H CSS and JavaScript respectively。

 And so we're going to then fetch for those resources。

 and the server will then respond with these files。😡，Again。

 same setup of how we had in our first module when we just had HTML CSS and JavaScript， right？

So now we get our CSS and our JavaScript， our client has these because we fetched for it。😡。

And at this point， we can then begin running our jascript code right from top to bottom。

 just like how we did before。 Now， this jascript code that's here is been generated through this build process。

 And so react has a bunch of functionality that it is going to start running at this point because when we create our project with react and we have our our Typescript file and it all gets converted to jascript。

 we're going to start running that from top to bottom。

 And you'll see here what happens is is that I'm kind of using this box to kind of pretend that we have like some react process running in our browser。

 You can imagine here， even though I don't have it explicitly written， we still have our stack。

 we still have our heap， everything still happening and all all that we're doing。

 we're just running our code from top to bottom。 But while doing so， we kind of set up。

 react and everything that react needs to make our app work as expected。😊，So at this point。Again。

 we've gone through the process。 We have our H T M L。

 our C S S and our jascript file on the client side。 We start running our react functionality。

And at this point， react is blank to render the components on the screen So this is like in the original。

 and that lecture， we had something like a create root。

 And then it was like root dot render and then a component。 We are just all we're doing here。

 We're filling in our blank H TM L page with some react component that represents our page right。

 So we go from nothing on our site。 user sees nothing to react filling it in。

 And now we have a website that the user sees because they see the component that's been rendered。😊。

And， of course， when we update the Dom treee， when react does that， the browser screen changes。

 So from the user's point of view， they see the website as expected。Any questions here so far？

All right。And so then what happens is later down the road， right， our site now has loaded。

 So everything that we needed to do， it， it has been done here。

 and our website is now ready to be used by our user。What happens， though， is， again。

 at some point down the road， our user might interact with this website。 And when that happens。

RightYou can see here some user interaction， maybe by clicking a button running some function。

 or we update a state， we have that here as an arrow。 So you can see we have a user interaction。

 a state change react notices that that happens and then react will automatically update and re rendernder components when when that state changes and that will update the what the user sees So in our same model here。

 that you can kind of remember back， right， we have our UI。

 which is kind of like this part that is extremely pixelated， apologize UI right。

 and then maybe in our react functionality here， we have our state And so whenever we update whenever we change our state。

 maybe from Ui， we change our state our state ends up and react ends up rerendering our UI So that same type of diagram where we had UI and we had state。

 same thing is happening here。 It's just that we're kind of now putting this in the context of。😊。

A browser diagram rather than a more abstract model。Questions so far。All right。So again。

 what when we say react that we're building websites with react， really what react is。

 is it's just a tool。 that is a library that allows us to essentially compartmentalize your U to components。

 we can render those components on our screen and then react will update those components when some data changes。

 That is all that react is doing。However， react is in itself not all encompassing。

 It is just a library that does those core things。There are limitations to react on its own。

 And even though reactor is great， allows us to do all these things， there are。

 there are certain things that react is missing that we will end up noticing as we build larger apps。

The key idea here。 and this particular statement is is memed upon a lot because you know there's this pedantic fight between what is a framework and what is a library and you know。

 somebody will always say， oh， react as a framework。 And then someone is like， you know， well。

 actually no， it's a library。 And really the difference here for our purposes。

 this distinction ends up meaning something as we build larger apps。

 libraries are specific tools that we tap into and that we use。

 But frameworks are kind of like a complete system for building applications that incorporate all of the tools that we might need to build an app kind of in one toolkit。

 So you can think of it like a framework is like a toolbox。

 a library is like a specific tool in that toolbox。

 That's kind of the type of analogy that we use when we describe libraries versus frameworks。 Again。

 wording wise。 it's not， it's not that serious， but it is kind of a differentiating。😊。

Thing where we talk about this to be aware of that， Well， react is just one tool。

 but it's not a complete package。 What do we mean by that， Well， we're going to get into that now。

 right， react。Does not have a built in way to be able to change。Pages in an easy manner。

What that means is， for example， if I'm on the home page and I switch to the about page。

 we end up and we'll see this in a moment。 We end up making a new request to the server。

 We get a new HM L file and we restart from scratch and react will rerender the component。

 React is not just take the current active component and swap it out with a new one when we change pages。

😊，We're going to see this in a moment， But this does have very important implications for user experience。

What I mean， and let's see an example of this here。So I'm going to open up stack blitz。

 I'm going to try to open in a new tab。 So hopefully this does not break。 We actually。

 there's a specific feature of safari。 I will be using later， which is why I'm using Safari today。

 So let's go into it。And connect to our project。 So you can open this link up。

 and you'll see that this is a website here。 It's a very。

 very simple website that just says two pages with different colors。 We have a a blue page here。

 That's our home page， and we have a link to an about page。😊。



![](img/573716040acb59ac3814fc6eef78a7a3_1.png)

And when I press on the about page here。Right we end up loading the about page and it's and it's red。

 and we have a link for our homep page。 But it's very simple。 There's just two different pages。

 And when I click like so， we end up just switching between our between our pages， right。😊。



![](img/573716040acb59ac3814fc6eef78a7a3_3.png)

![](img/573716040acb59ac3814fc6eef78a7a3_4.png)

And so what I would like you to think about now， given this model。

 And I guess I should also show my code a little bit so that it maybe makes this more contextualized。

 So we have index or H TM L here。 And just like I was saying before， right， index or H L is a。



![](img/573716040acb59ac3814fc6eef78a7a3_6.png)

It's an H file that just contains a div， right， one single empty container。 And to this。

 we link this index main dot T S X file。 And in here。

 we just take that div and render a component inside of it。That is the process that's happening here。

There's also an about dot HTML page for our about page。😡，It has the exact same thing。

 except it renders the about component instead of the home component。

 Notice that these are two separate H TM L files that I have。

 And also that I have two separate kind of main dot T S X files that are loaded in that render these pages individually。

Now， just looking at my particular diagram here， you can kind of think of this as our client and our server。

😡，What's on the， what's on the depth server， you know， and what is on our client。

 You think you can kind of clear this out and I'll maybe draw a blank diagram。And。

 what I would like you to do is to think about based on this diagram。

 What do you think happens if we're on our homep page and we're loading our about page。

 We press on that about page link。 What happens， right。

 Would the client need to make any requests to the server。 What ends up。

 what ends up happening with these with these files。

 So I would like you to write down your thoughts said you don't have to。

 if you have like a toddler something， you'd like to draw it， feel free。

 But you can also just write it since I don't have paper today。

 a bit of a recap here just for our diagram， we have like a diagram that has。Two parts。

We have the server。We have the clients。On the client side， we have the。

 we have like the pay of like what the user sees。 So like the browser screen。

 And then we have the dom。 right， So these are kind of our different there are different pieces of our diagram。

 So the next five minutes， try thinking about this。

 And then we'll come back together and discuss the intended check should be open to submit。

 there there might be a secret word today。 And in fact。

 there is So the secret word is going to be it's going to be， let's see， what should I do here。

 We'll do。We'll do a router today in all caps。So this will be our secret word。All right， everyone。

 I think there were some good discussions， make sure that you submit your final thoughts to gradecope for the attendance。

 make sure to also include the secret word for today。Any thoughts on first。

 I would like to ask this the question that's on the second next to the second bullet here。

 would the client need to make any request to the server right we're on the homep page we're trying to load the about page。

Is there any request that has to be made here？Thoughts， you could either shout it out。

 you can raise your hand。 Someone can。Anyone， yeah。Yes。

 it what would we ultimately or what request or request might we have to make？That process嗯。2。

Exactly perfect。 So， yeah， in this case， right， we have on the client side。

 we have the index dot Ht page， But in order to load the about page。

 we need to load the about dot Htl page Once we load that in。

 then we'd also need to reload all the C S S jascript associated with that page， et cetera。 perfect。

 So let's see this in a diagram。 And this， you can kind of begin to check to see based on what youre thinking in terms of the mental model with what is really going on here。

😊，So。Let's got this to reconnect here。Oh wait， that's why okay。There we go， okay so。Again， here。

 I have modified my diagram to kind of represent what this might look like。 We have index do Htl。

 We have about Htm。 We have Css， and then we have some jascript That is the result of our build step。

 And so when we loaded our index or Ht right， Again， This is just showing recapping that process。

 We fetch the indexed HTMLtml。 All that crazy stuff happens where we grab the Cs。

 we grab the jascript。 We start loading react and then react renders and we have our homep page on the screen。

 right， That is the starting process。😊，What happens when we load the about page？Well。

 we're going to make a request for about that HTML。And when we make this request。

 what ends up happening is everything that is currently in our browser is completely erased。

 So the dom is reset。 All of the files that we downloaded are discarded and what the what the user sees as well。

 turns blank。 right We have kind of a white blank screen because everything has been erased。

Then we restart with our about our HNL file。We have to then go through the entire process again where we refe our CS。

 We refe the jascript。 We set up react a second time。

 and then react willll render our about page on the screen， right So again。

 very important here to note that throughout this process， everything。 all CS。

 all ja is all loaded again。 and entirely new react instance is spun up again in our browser。

 So everything， all of reacts functionality， we reset it up And because of this process。

 the user will see kind of a flash， right and of a white page on their screen。

 while they wait for the new page to load， right， because everything has been wiped and we have to restart from the beginning。

😊，Right， now what I want to do again here is I want to go back to my。



![](img/573716040acb59ac3814fc6eef78a7a3_8.png)

To my example。 and notice， you can just look， there's a reason why there's a color here on the background。

 you can see that as I switch between pages， right it's a fast process here because there's only two components。

 but we have a like right when I press this link and you can watch the loading bar as it goes from left to right。

 right when I press it， we have a white blank screen And then after we load we have our actual page show up here So this process of restarting everything from scratch and restart spinning up our process is what our current model ends up using。

 we fetch a separate HTML file every single time for each new page。😊。



![](img/573716040acb59ac3814fc6eef78a7a3_10.png)

![](img/573716040acb59ac3814fc6eef78a7a3_11.png)

![](img/573716040acb59ac3814fc6eef78a7a3_12.png)

This particular process of and this particular architecture。

 of a web application is what we call a multi page application。

 This is often abbreviated as an MP multip application。 So every single time。

 all an MP is every single time we navigate to a new page。

 We will request a brand new H T M L file that should say file not page。Essentially， blowing up。

 deleting everything that was currently running in the browser and starting again from scratch。

 And so that is the MP models。😊，There is a alternative way， though， to do this。

 because our model here with our MP。 and by blowing up all of our processes。

 we end up adding this extra white screen。 Our page becomes our loading is slower because we have to restart。

 We have to Re up all of react， know，et up all of running our jascript， building out everything。

 And so and the downloading process， of downloading these files can be slow as well。

 And so that ends up adding kind of this this， this delay for the user and user experience gets a bit worse。

 And so there's an alternative way to think about this。 where we can avoid that from happen。😊。

And that is by using something called a router。A router is a library。 So again。

 just like Ras library， a router is a library， or it is a tool， you know。

 same synon synonyms here that hijacks this traditional process of us loading a page。

 So typically in the browser， whenever we navigate to a new URL。

 we will go and make a request for a file an H file at that at that route。

 right right When I switch between my home page and about page， I request a new H file。

 Or if I go between Apple and Google do com， I end up making separate requests for different H files。

 What a router does is that instead of using the builtin H M L a tag。

 which is used to know make links。 So when you press on it， it makes a request。😊。

It will have its own link component that allows it to essentially modify that process。

 So we prevent the the idea behind that is that we use an internal process。

 We start up an internal process to change our page rather than actually create a new or create a new request。

 That's the first thing。 The second thing is when we press that router link。 So again。

 not the a tag anymore。 We're pressing the router link component。The router will clear the dom， like。

 in a sense， remove the， the react component that's on the screen and immediately replaces it with another one。

And then the router will go to the URL that is currently active on our browser。

 so it might say like localho 3000 slash， and it will modify that in place to change to local host 3000 slash about。

😡，We never actually really make a new request。 It is essentially just changing what the user sees on the browser in terms of what route is active。

😡，And it uses particular browser APIs to override the browser behavior。

 So we never end up completely clearing all of the jascript code that we run。

 So make more sense in a diagram。 So I'm going to show that next， right， so。Can imagine here。

 we're going to have our same type of react app， but using this tool called a router this time。

So I load my home page as before。 Nothing changes in this process。 I load my C S S and Javascript。

 I start up react。 But this time， in addition， as part of my jascript， I don't just have react。

 but I also have a router as well。So you can see here， we have react and we have route。😊。

And then react to a render our component like normal， there we go。😡。

So our site has loaded successfully。 The only thing now that changes is by the process by which we change the active page that that's on our screen。

 right， So what if we try to navigate to the about page。😊，So instead of pressing on an a tag link。

 So I might draw this out to make it a little bit more clear， right before we had something like。

We had something like a， H F equals， and then about。This is what we may have had before。 This time。

 we're going to use some some link component that has been provided by the router library。

 and it might have something like Hf equals about。😡，Or it might be called path。

 It might have a different property name， but essentially we're replacing our standard links with this new link component。

😡，And so now when we change the about page， we're going to click on this particular component。

 not an a component。And what happens then when we， when we do that is。Let's see here if we。

There we go。 So we press on the link and then the router instead of making。

 instead of us making a new request for the index dot HTML page。

 the router is simply going to instruct react。😡，To swap out the current component that is in the doll。

Because the idea here is that all of the components in our project。

 because all of it is Typescript and all of it is ultimately in our jascript bundle here。

 even though only the home page is being shown， all of our components are kind of living in these files。

 So instead of making a new request to go and to restart the process。

 Let's just use the component that's already in our bundle。 It's already in the jascript。

 let react just render it。 And so what happens here is the router instructs react to instantly replace the currently active component with the one for the about page。

 like so。😊，And then at this point， so we've changed our page。😡，Right，We've swapped it in place。

 but notice that our URL is still just our home page because we never actually made a new request to the above page。

 We never really changed our URL。 And so the router will then after the fact， go in。

 It's hijacks the browser's process and just changes in place the URL that the user sees。

 So we don't actually make a new request。 You don't really load a new page。

 we're just the router is just making it look as though we have changed our route。😊。

Any questions so far？Yeah。H。when they get to do， are they getting all the separate files or all the different pages。

 Yes， typically， yes， so all of these， all the all the files that are in our types of code， it gets。

 it gets built so。There's a minimization process that happens。 So it， you know， shortens names。

 It tries to make it as small as possible。 And then everything gets shipped in the final jascript。

 Yep， so when we end up getting our main J S， most of the time。

 all of our components will be part of that， part of that bundle， yep。Any other questions， yeah。

对经驳回了。😊，Good question。 So we're， we're going， we're getting into this。 So the main。

 the main difference here is that in this process of using a router。

 the react instance and all of our jascript code and everything， we never have to re reload it。

 So the same jascript that we had before， is in our is still loaded by our client。

 We never have to make another network request， which is a slow process。 right。

 usually going to the network request。 It might take 300，500 milliseconds。 It might be slow。😊。

When we do this method， we never have to make a new request to the server at all。

 because all of our components are already downloaded。

 So we don't ever have to go to the network again to essentially get all these files。

 restart our react process， run everything from top to bottom and then show the new page。

 All we do here is we say that in our initial load。 So when we load for the first time right here。

When we load our jascript and C S S for the first time。

 everything we need for the entire app is in there， including all the pages。

 So it is kind of loaded at once。 And then after that。

 we'd never have to talk to the server like after that point。

 unless we're like trying to load something else。 But for loading pages。

 we don't have to talk to the server， we just use what we already downloaded。😊，Does that kind of。

Perfect， yeah。对。Good question。 Yes， so it， it is different。 the main difference here is the link。

 So the one from the router is usually starts with the capital L because it's a component。

 So it's kind of a react component itself that has the routing functionality in it。😊。

The link tag that's used in the metadata is lowercase。 that's built in H TM L。

 So it's kind of an H TM L。 Yeah， good question。Yeah。Very那。It good question。 So it， it takes。

 it removes the it removes what's in the dom and then immediately replaces it。 So， yes。

 we do clear the dom， except it's a much faster process because if you imagine right the dom in the end is just a tree data structure。

 If we have the reference to the head， we just can immediately swap of the child node。

 and that's like an O of O of one operation。 if we render the component。 So it's a very。

 very fast process。 But what we do eliminate is the process of having to go to the server。

 request new files， rerun our entire react instance， which takes a lot of time。😊，Good questions。

Let me catch ourselves back up here。 So again， the main the main thing here that makes this good is that we don't have to go to the server for a new page load。

 It essentially from the user's point of view， page changes happen nearly instantly where we just take a current page that's rendered and we immediately swap it out for a new one we never have to wait hundreds of milliseconds up to a second for for the network request to be made to the server to get the new files。

 reet up， react in our browser and go from there。Yeah。Again， the key thing here with this。

 and this is highlighted here and we've talked about right the key reason or the key thing that makes us all work is the fact that this JavaScript here contains all of our react components。

 not just only the one that was loaded all of them and that's what makes this process possible because we have all of them all of our components。

 both our home component and our about component are sitting here downloaded。

 so we can just instead of making a request to get the about component。

 we can just switch to the about component， immediately。Questions， questions here。Yeah。

when we designing another page yes file。PS file。It's a good question。

 So in that the process that react uses and that V uses to build it。

 the final javascript you get out doesn't it's not a one to one。 So it will。

 it might rearrange files it might add things to certain files It will greenme variables。

 try to minimize it as much as it's possible。 So basically the amount of bytes that that file really is is is reduced。

 So the idea is to like make the network， the network a latency go down。 if they're smaller。 Yeah。

 so you will， if there's some things like strings， for example， those will still be in there。

 like if you have a string as a title， you'll fail to find it in there。

 It just everything else around it， kind of our code structure， things would be changed。 Yeah。

 great questions。😊，This particular approach that we're using now with a router。

 where we essentially download the entire app， all of the necessary functionality at once。

 And then we use a router to kind of hot swap。 whatever our active component is。

 this type of app is known as and for some reason。

![](img/573716040acb59ac3814fc6eef78a7a3_14.png)

There we go。

![](img/573716040acb59ac3814fc6eef78a7a3_16.png)

There we go。 This is known as a single page application， or an S。Very common abbreviation。

 And unfortunately， in this module， there are a few abbreviations that get， you know。

 So it might be a little bit hard to think of it。 You can use the full name if you prefer， right。

 we have MPs。 and now Ss， multip app， single page app。 And the idea， again。

 with a single page app kind of summarized here is that the entire app load loads once on the client。

 Everything you need is downloaded。 And then the routing actions just change whatever component is active。

 We never have to make another request to download more files because we have everything at once。😊。

Right，And so then when we're building applications， we can choose a combination of tools。

 combination of libraries to make an S possible。 In this case， we have react for our U I。

 and then we add some router。 These are all tools， individual tools that we can combine together to make an S application。

😊，However， we can also choose a framework。 Remember。

 framework is like a toolbox that has everything included。

 And so we can just start developing using this framework。

 and it will have everything that we need combined together。

 And that is what we're going to be doing as we， as we go forward。😊。

Because most of the time frameworks come with their own router so that it we can make this process work。

😡，By a show of hands， who were in who here was in Chris Jordan's like 5，90，4，23 class。Perfect。

 so connection to that class。 If you're in that class， Angular is an S framework。

 So Angular has a router， it is changing the active page that is that is that is shown using a router。

 And even though it's not using react to specify UI。 It has its own angular know， way of doing it。

 it's still as a router。 And therefore， it is an S application。

 And we're going to see in a moment we'll have a angular app open。 and you'll be able to see this。

 this work。😊，Any questions with this？はい。So based on this lecture。

 based on my tone and how this is going， you're probably assuming that okay， an S superior to an MP。

 because that is， you know， that's how I'm presenting it so far as that it it's superior for a user experience。

But can we think of any ways that that are actually worse here than an S？So in particular。

What I want to note here is how do users when navigating the Internet actually find new web pages。

 right， they use some， well， up until this point， Who knows itll happen with AI。

 But we've been using search engines， right， like like Google。Using Google。

 we can find some web page on the Internet that is relevant to what we're searching。

 and then we can access it。😊，How does this actually work？ Well。

 search engines typically have these little programs or crawlers as they're known。

 that load millions and millions， not billions of all the different web pages on the Internet。

 And it looks at what loads so that it is able to categorize that content， right， And so。

 for example， if you go to， if it loads a Cs， UNC at ED website。 It notices that， okay。

 this is about UNC， it's about computer science。 So if someone searches UNC computer science。

 it'll show that web page， right。😊，The main key problem， though。

 with this is that many crawlers cannot run jascript at all。 So it essentially loads your website。

 It sees the Hm that's loaded。 It might have the metadata as well that you put in in the head tag of your Hm that it might use that to categorize the site。

 But if it can't run jascript， then nothing that requires jascript to work will actually appear for the browser。

And so the problem here is that in an S app， if there's only one index or HTML file that we have and we use jascript to load all of our pages in our app because we do not have individual HTML files their home page and about page are just loaded by react when we have one index HTML file。

 Well then a a crawler for a web browser or sorry， a web a search engine is never going to know that both of those are two separate pages that exist and that our you know and they would not index these differently。

😡，RightAnd so if you have something with a blog where you have hundreds of pages that are not necessarily related。

 they all have different unique content。Then using something like this in its current form might be bad because all of your blog pages are not like your browser is not seeing all of them and it's just seeing your one index or page。

 and that's it。 Or if you have an ecommerce-commerce site where you have a lot of different products that you want to search that you want users to be able to search on Google。

 for example， Well， if they're all on different pages， and you're using this type of framework and S。

 then you will not have your pages， your individual pages be viewable by a search engine。

And so what I would like you to， I wrote in this slide and I was trying to remember how to do this。

 so you can watch me do it because I think in Chrome， they changed。

 I think where this is located in Safari， it's very easy to find。

 So I'm going to do it in safari just to kind show you， But I think if so if you have Safari。

 you can try this if you are on Windows， you can follow along。

 and I know there's a way to do it in Chrome， but I wasn't able to I wasn't able to reliably find it。

 But there's a way in our browser to actually turn off jascript so that you can essentially simulate what the search engine or what some crawler would see。

 because if the crawler cannot load jascript， well。

 what will our page looked like we can check that out by essentially disabling jascript on our browser so that it never ends up running it。

And so I have both of my pages here where I have my home page and I have my about page on my individuals and on my original site。

 and I'm going to go in and I'm going to disable JavaScript。 So to do that。

 I'm going to go to inspect。😡，And then if you're on， if you're on Mac again。

 there's this button here for a device on the left hand side。

 And there's a very nice check mark for disabled jascript。

 So you'll notice what happens when I press this here。 And if I refresh my page。😊，喂。😊。

You'll see nothing shows up because react is responsible for rendering our site。

 And so without javascript， nothing shows up here。 But we can also look in our in our in our Hm directly to see if there's any data。

 You'll notice here that we do have metadata in here。 And in this metadata。

 there is a title for our homeage。 So that is some discernible information for a web browser。

 You can also put other important information in this metadata section。

 And so your browser will be able to see that like a website description or something else。

 And so that's useful。😊，And if I were to change and I go to my about page by doing about。😡。

You'll see that it loads a new page。 And in this page here。

 we have a separate title for our about page。 So we end up seeing in our Hm different。

 even though there's nothing on here yet， because we're using react in our metadata。

 there's differences between our home page and our about page， which are。

 which a search engine crawler can use to index these pages。

Now I want to go to an example of a pure SPA site， which coincidentally is the CSX website you use。

 so we go over to CSx。unc。edu。There is a new bug， by the way。

 I think in the new in the new Mac O version that stretches this image。

 So hopefully we'll fix that later if you noticed it。 I'm going to disable jascript here。😊。

And I'm going to refresh my page right and so you'll see that again we have nothing nothing actually is visible to the user and we also have nothing as well really in our in our body。

😡，So you can see here we have no title。 We have nothing else because we're on our homepage。

And if you compare this Hm to all the H for all the various pages。

 like if I went to the about page of the Excel website， So I changed from welcome to about。Right。

 we end up loading the exact same H M L。 Nothing changes between these pages。

 I can even go to the organizations page here for the list of all the C S organizations。

And nothing changes。 We have the exact same H amount。 I realized a head was closed。

 but you'll see here that there's also nothing discernible in here。

 The title is still the same of the homeage， which says CS experienceience Las at UNC， right so。

Even though we have an SPA app like the CSX website。

 when it comes to search engines and kind of making our page more accessible to people on search engines。

 this particular approach ends up being slightly worse because if the HTML file for every single page on our site is the same。

😡，A search engine that cannot run jascript will have no way of discerning what your website。

 what's on your website， what it's about， what different pages exist on your website。

 It just only sees the home page， and that's it。Questions so far。看。

What we're talking about here in particular and what we are optimizing is a very important。

Very important important consideration for web engineers and for full stack developers。

 It's called Seo in particular， search engine optimization is this idea of how do we engineer our site in a way that makes our site more accessible to more people on on search engines like Google right the idea is that we want to make our site appear more often to users when they type in something on something in Google so that people end up going to our site And so if we end up kind of having this model with an S where we have very good user experience。

 we don't have this choppiiness and we're reusing our HTML page so users don't see this white flash every time they change pages and we don't have to reload everything and have all this inefficiency that's great。

 however， by doing so。😊，So we heard the ability for new users to be able to find our site。

And so ultimately， for SEOo， this multi page app approach ends up being better than the S approach。

But for everything else， user experience， interactivity， for speed， for everything else。

 Ss are better than MPs， because， again， every time we change our pages。

 we don't need to reload and essentially restart our website from scratch every time。😊。

Questions here。All right。So。What we're going to be moving to what we're going to start introducing next week is a framework that essentially。

Provides us a router， just like our SPA approach。 However。

 this framework has a lot of modern approaches that essentially ends up being in hybrid of both our MP and our S approach This。

 it is the goal of of this framework is to provide the best of both worlds， where you have the UX。

 You have the speed。 You have the interactivity of an S。

 but you also do not sacrifice search engine optimization。😊。

When it comes when it comes to how our pages load。And so this particular framework is called the next J S。

 Next J S， I believe， is， is a relatively， it's been around now for， for many years。

 It's been widely adopted。 It is the， and I think I might have a I might have a。😊。

I don't have a slide on this。 I think I have a slide next next lecture。

 but is one is a most widely used react web frameworks， right， So when I say that。

 what I'm saying is that it is a framework that uses react to build user interfaces and it uses components and everything like we have like we have done in something like a 03。

 but it also includes a router that allows us to handle changing our pages。

It also uses tailwind and Typescript for for better developer experience for dealing with styling。

 as well as for type checking。 So all of the tools we've used， Typescript， react。

 tailwind and now a router are all included inside of next J。 So when you build the next Js project。

 you will be using react， You'll be using tailwind。

 you'll be using all the things that we have learned。

 but it's going to be managing a lot of the architectural side for us in particular。

 the architecture， Next JS uses， again， is a hybrid of the MP and SP approach。

 And the goal is to not just have what we had before where we kind of have a tradeoff that we have to choose We want to get everything in in one package。

😊，How this is particularly accomplished uses a very。

 very essential technique in the Web world that if you read， especially the。😊。

As new frameworks are being developed and as people are building in large large projects and even even building frameworks。

 this particular approach is a foundational part of how web apps are architected these days And it's called server side rendering。

s abbreviated as SSR。 So that's our third abbreviation。 what we talk about next time。

 but even frameworks like Angular are beginning to adopt this model because again。

 we're trying to get somewhere in the middle where we have something like an S where we don't have to go to the server every time to load a new page。

 but we also have we have what we receive from the server the first time is very good for Seo and is different for our different pages。

 And so we're going to be talking about this。 And how next works and SSR and all the stuff next time。

 in the meantime， though， I want you to play around with a0，3 as you develop it。 a03 uses the。

approachly talked about。 So as you switch， for example， between Wordle and connections。

 I would even encourage going into the browser network tab and see that you're loading jascript every single time that you are making these requests because understanding how this stuff works behind the scenes ends up making it makes your knowledge of building web applications more well around it and in industry。

 where things like user experience speed， search engine observation， all these things are important。

 you will have the tools and the knowledge to be able to discern and to optimize all these different things So I think we're also going to be finishing a little bit early today。

 So you can go and if you're don't have a Friday class and enjoy your weekend if you have any questions。

 feel free to let me know， we'll see you all on Tuesday。😊。



![](img/573716040acb59ac3814fc6eef78a7a3_18.png)