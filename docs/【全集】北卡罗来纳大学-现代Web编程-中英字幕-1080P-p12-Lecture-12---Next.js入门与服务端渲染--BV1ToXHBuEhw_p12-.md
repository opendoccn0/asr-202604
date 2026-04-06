# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p12-Lecture-12---Next.js入门与服务端渲染--BV1ToXHBuEhw_p12-

Al right， everyone， Happ Tuesday and welcome back to Com 426， Mod web programming。

 This is lecture 12。 So I'm going to give everyone a chance to settle down so we can get started with some announcements。

😊，All right， so。Allright， should be good。 Thank you。 So again。

 this is hope you all are having a good week。 So we started off last week with a 0，3 being released。

 So it is due tomorrow on Wednesday at alum 59， same time， seeing great progress。

 I've been watching on Github to kind of see how people are going along。 is's looking great。

 So a a lot of people are made it through world working on connections。 So amazing work there。

 I will note as well that， you know， because I was I've been talking to some students this time of year as always。

 there's a lot going on when it comes to， for example。

 maybe interviewing other exams and other classes。 So I just want to remind everyone about our kind of late drop policy。

 right So we have a late late period， it's two days However， we give throughout the course 3。

3 late drops， which means that for three of the readings and assignments together。 you can drop Yeah。

 you can drop three of their late penalties。 you can submit two days late and there's no impact at all。

😊，On the grade。 So if this is something， if you're kind of there's a lot going on right now and you're like。

 you know what， I think might be a good idea。 let me use that。 you're free to do so。

 we give three of them。 So no worries there at all。

 And also just to maybe help you out with some math because I know some people are asking like， okay。

 well should I use it， how many assignments are coming up。

 So there are six kind of more total things that you would be able to drop。

 there's two readings and four assignments remaining。

 at least that's my tentative plan right now in terms of the assignments。

 So that's just for your own math to think about And I'll also note here that we'll always drop we'll always drop the late penalties on assignments first。

 So out of three items。 let's say you submitted two readings and two assignments late。

 we drop two late penalties on the assignment and then one on the reading。

 The reason is because assignments are weighted more。 And so there's a greater impact。

 that late penalties is greater impact on assignments。

 So we prioritize assignments when we calculate the final drops over readings。😊，To help you all out。

 right， Are there any questions with the announcements。Terrific， al right。 And again， remember， here。

 we have office hours tomorrow as well for most of the day。

 So if you have any questions about the assignment， you're free to go there as well。

 And the Ts would be happy to help you。😊。

![](img/493ca5626ac965db42cd554084d2a462_1.png)

Two other announcements。 So this is from the Cs department。

 There is a career panel happening tomorrow at 6，30 and S N 14。

 A lot of different company representatives from， for example。

 Genesis ask Vanguard Pendo Fidelity will I'll be there So highly recommend。

 I think you you may have to I don't know if you have sign if you have to sign up there's a QR code here that you can scan to register cohosted by a few organizations here。

 I highly recommend attending these things the career team here does a lot of good work and creating these different events。

 So I highly recommend this if you're interested again， S N 14 at 630。 And then also another。

 and I believe the final note here that will have for hack and C。

 So I believe registration if I remember correctly。

 And if someone from hack and C wants or correct me if I'm wrong。

 I believe October 3 is is the final date to sign up。

 So please do so if you haven't already you can sign up by scanning QR code highly。😊。



![](img/493ca5626ac965db42cd554084d2a462_3.png)

Ha and see every year is a great， great opportunity to maybe work at some projects。

 There's always usually free food and different things and good chance to meet people。 And overall。

 a very， usually a fun weekend。 So highly recommend checking it out。

 And I suppose if you need this as well， there's C LV credit this， this time too。😊，All right。

With that out of the way。 And also， I have to， I have to figure out。

 I'm gonna ask the hack and see team this afterwards how they got animated。

 animated like things in their image because I swear this is a J Jpeg file and not a。

 So I'm not sure how that works。 But again， there's a lot of great。

 great work that goes into this hackon。 So highly recommended。😊。



![](img/493ca5626ac965db42cd554084d2a462_5.png)

Alright， so to kind of kind of build up here from last lecture。

 I know that it's been it's been a while， right， Last time we met was on Thursday。

 So just to recap where we were， we were beginning to talk about web app architectures in particular。

 we were discussing kind of the differences between two types of architectures。

 the multipage application or MP and a single page application S。

 So just to kind of recap the main differences here and we'll go through the diagram again。

 But an MP， the idea is that every time you load a new page on your website， you end up。😊，Sorry。

 when I make sure this mics actually even on。 I feel like so whenever you load a new web page。

 you get a new HM L file from the server So every single time we change your page。

 we are making a request to a server and the server responds with some H TM L。 That is a MP。

 And then the S approach， a single page application adds as this thing called a router。

 And what the router does is it hijacks the traditional browser processes of loading new pages。

 And instead of making a new network request to the server to get an H page back。

 we're simply going to render a new react component on the screen that will correspond with a page that we're trying to load the main benefit of this is that we remove that network request that we have to make。

 which is usually a very slow operation。 So changing pages is really。

 really fast from the user's perspective。😊，哎。So let's let's review by kind of going through the diagrams again。

 because I think that helps to kind of conceptualize where we are。

 And we're gonna to be building on this diagram kind of as we go through the lecture today and introduce some new concepts。

 So our base setup looks something like this， right we have the development server， which has our HM。

 CS and jascript just like before。 And then we have our client side here。

 which is the which is the user who's trying to load our website。

 So we have a browser and we have a server。 And whenever we load a page， for example。

 I'm going to load the homepage， we make a request to the server。

 And the server is going to respond with the corresponding Hm file。 So in this case。

 we are loading the home page。 And so we are going to get back index HM。

 and that is what the client will receive。😊，Then once that file appears here in the browser。

 we will first start rendering the page by filling in the Dom with what the Hm file specifies。

 So remember for react project。 We talked about this quite a bit in in the different examples we had in last time。

 And even if you open a 0，3， you'd see this as well。

 is that the H TM L file that we get back with a react project is essentially empty。 There's one div。

 it's kind of this container。 and then react is responsible for filling in that empty container with the Ui that is necessary。

 So the first thing that appears here in this dom is maybe just one div。

 or there's really nothing that's rendered because we essentially have a blank page。😊。

And then of course， nothing appears on the screen at this point。

 we then make a request for the CSS and JavaScript right So remember the links to the CSS and JavaScript file are part of the head section is metadata in the HTML。

 and so we're going to make a request for those two types of files。

And so the server will then respond with it。 We get CS and JavaScript back。 And at this point。

 we have everything that we need downloaded here on the client。

 and we can start running the HTML that we downloaded。Any questions here so far？Alright， perfect。

 And so now this is where we kind of get right into the different the differences between an MP and an SPA。

 So in our traditional MP or multip application approach right And in in fact， both of these。

 once you get the H or once you get the jascript file。

 we end up running our react instance in our browser。 So all of the react code。

 every all of our functionality for our site is in these javascript files And so we start running these jascript files and the browser。

 this will set up our all of the react functionality that we need for our application to work。

 And at this point， and also a little note here， remember in an MP。

 we have separate H files for each of our different pages。

 this case homepage and about our separate HM files。😊，And then react will render and update the dom。

 right， So the idea here is that all of our UI， right， These are all react components。

 all of our react functionality is inside of this jascript bundle。

 And so after we get the jascript downloaded， we can then go ahead and render that page to the user。

 We run the jascript and that makes things appear on our page。 Okay， Que so far。😊，All right。

And so at this point， it appears that our first page is loaded successfully right So this is just loading the home page。

 And so now remember， the main difference here with an S and an MP is kind of how we manage a loading subsequent pages right So at this point let's say that we want this is still our MP multipage application example。

 you can tell because we have two separate HTML files for different pages that maybe now this point our the user wants to change to the about page on our site。

 So what's going to happen here， Well， we're going to make a request for the about page because again。

 in the MP example when we change pages， we make a request to the server as the key distinction in an MP。

 we make a request for the server on every page change with an S we don't So this case we make a request we get back the HTML page for or the HTML file for the about page So about our Hm is what we receive from the server at this point。

😊，Remember at this point then what happens everything in our entire browser setup is erased。

reing retreating as if we're loading a brand new page。 So all the jascript we downloaded is deleted。

 the CSS is deleted。 the Dom is cleared right we have a blank white page and now on our screen at this point And now that we have our new brand new HTML file。

 We are going to restart this loading process all over again。So we will render a blank div。

 download CS and Java， set up our react functionality。 And then at this point。

 we will end up or rendering our our about page。Right， so you can see at this point。

 we now have an about page appearing。Questions so far with this， yeah。嗯嗯。😊，But in react， yeah。

Page for not attached How does our client Okay， this is actually the Yes， good question。 So。

 and I think this is maybe a piece of also the confusion last time when it when it came to this a little bit is so when we load the about page。

 The about page has a link a script a script tag to a， to a Typescript file。

 And that Typescript file then chooses the react component to render。 So for example， and actually。

 I have a， I have an example open for this。 So we can kind of jump to it， Let me。😊。



![](img/493ca5626ac965db42cd554084d2a462_7.png)

My mouse is there it is， okay， so this is the this is kind of the example that we have that's say just a regular react page and you'll notice that so we have like two separate files here。

So already have index dot HTML and about HTML right and then in our about HTML。

 we have this link to this about main file。And the about main file has this code to render the about page。

 So what's happening is is that every page has its own， it's running its own Typescript file。

 which chooses what component to render。 Yep， Any other questions。 Good question。



![](img/493ca5626ac965db42cd554084d2a462_9.png)

All right。So'll go back here。Perfect， and so again， another thing to note here， right。

 is when we use this MP approach， we are rerunning our javascript and we're setting up react every single time that we load our page。

 So all this is very slow。 right making another request to the server， downloading all the jascript。

 rerunning the jascript， setting react up again。 All of this takes a lot of time， which ultimately。

 the user in a larger app can see， And they might have like a flash of like a white page。

 the loading might take longer， etc cetera。 So this is something that is noticeable to the user。😊。

All right。Now we talked about this， we mentioned the fact that this is a user UI and UX problem。

 a user experience problem for the user。 So to kind of fix this。

 we introduced this model of thinking about how our page loads with a S or single page application。

A way to think of this again with the multip single page。

 you can kind of think of this as like multiple H L files， right for， for every page。

 single page is like there's only one H L file that we load all the time。😊。

What this means is here you can see that on our website， we have two different pages。

 We have an about page， and we have a home page。 But in the SA model。

 we have only one H M L ultimately on our server。And when we load a page。

 we fetch this particular file。 So in this case， I'm loading my home page。 I fetch index H L。

And the same type of setup here happens where we have an empty HTML L file。

 So the dom is kind of empty。 We just have one empty div。 We fetch the CS and the Javascript。

 But the main difference here now is that in addition to setting up react on our first on our first setup。

 we also include this piece called a router。 And so all in SPA is is our traditional approach。

 But with a router instead。Of having nothing。And so we load our first page， for example。

 our home page because react renders that particular component。

And then if we want to change our page， for example， navigate to the about page， well。

 instead of making a request to this server again， which is what we did in the MP approach。😡。

In the SPA approach， the router is going to intercept that request。 So we click on， let's say。

 a link to the about page。 And that instructs the router to simply tellreact to change the active page that is appearing on the site at the current point in time。

 So the idea here is， again， we are never making another request here to this server。

 So switching pages is really， really fast。 We do not have to download new files。

 We don't have to set up everything again。 We're just using what we already have and change our page。

In place。Questions here。All right。And then another thing here is that the router will then change the active URL in the browser just to show that the page has actually changed。

 So it's， it's that's kind of the last step here。 So it looks as though we're on the about page now because the router changes the URL。

And again， just， I already said this before， just a note here right， with very important thing。

 This is the main thing to remember with SH。 we do not make another request to the server for new pages。

And so when we add a router again， this is called a single page application and when we are building applications。

 we can choose frameworks to help build our applications with we had this kind of thought process last time I think the analogy of a toolbox and an individual tools right so libraries like react react is mainly for managing state and building UI interfaces that's the entire point of react。

 it's one tool。 the router is another tool and so we are combining these tools together to make our websites work。

 And so when we use a framework， a framework is kind of like a toolbox that includes everything in one package so it's really easy to use everything and all of our tools are nicely integrated and work well together。

 So when we build applications and we want to， for example。

 with an S where we need a router we need some UI library we're able to just use one framework。😊。

And all those pieces are included。also again we did a show of hands on Thursday of who was in or who was in Chris Jordanan's comp 590 or 423 and in that class。

 Angular is an example of such a framework。 So an Angular Angular had a router。

 Angular had other UI kind of they also had this idea of UI components and things like that and so Angular if you worked on that or if you were in that class。

 you were working with a standard SP single page app and all the things that we talked about here and you can even try and download maybe your old project in that class and see how the router and sort reactor of Angular how everything works together Yes。

 sorry。😊，啊。啊嗯呃哎。对。Good question。 So most of the time， yes。

 and this is where we're actually going into today is to kind of even further refine the S model because。

 yes， the S model is very good for user experience and， and so most of these larger。

 very dynamic apps like Google， where， you know， if you're using Google， you're changing pages a lot。

 like， you know， very often。 And so Google doesn't want a very choppy experience。

 So an S would be the perfect thing to use， yeah。😊，嗯。It could be。

 It could be that That could be an example。 I'm not too sure how， how it。

 how that particular website works。 I think， though。Blogs， for example。

 a lot of those type of pages might be MPs。 And the reason is because like every single page is a piece of content。

 And so if it's like very static and you're just loading like like written content。

 then a lot of those are MPs。 Yeah， great， great questions， yeah。😊，对，822。嗯，对。

Some screens can be searched often those are accessible for yes。Yes， ever access termion。 Yes。

 so the search。The search engine， especially if kind of uses the traditional search engine like a scraping model。

 the search engines will often yeah， only see the one page because there's only one HTML file that's ever downloaded from the server。

 and so you will pretty much only the only page I will get index will be that first page。

 Yep and we're going to again， today we'll be expanding on that a little bit to try and solve both both problems at once。

 So we're getting into it So great questions so far。

 Any other questions on kind of the review from last time。😊，All right。So one other sorry。

 key piece of terminology that I want to mention here。 and I apologize these lectures。

 So the lecture in this section， there's a lot of acronyms。 So I apologize about it。

 It's just the way even if you look online in the wegent world。

 They use a lot of three letter acronyms。 Here's another one。 So this is CR or client side rendering。

 The idea is basically everything that we've been doing up until this point with the MP approach or the S approach in both approach。

 we start off with essentially an empty H file and then react， which is running in the browser。

 is responsible for rendering that particular page and filling in the rest of the page to actually have content。

 So this particular approach where our page being rendered on by the browser by react running the browser that is known as client side rendering So our react components are being rendered and turned in HMl on the client side here。

 That is client side render。😊，Abbreviated is CSR。Any questions with that？All right。So again。

 we kind of ended with this。 And there's a lot of good questions mentioning this as well regarding the tradeoffs between the MP approach and the S approach。

 a lot of the lecture on Thursday was talking about how Ss are very good and the framing and the way that I was talking made it seem as the clear。

 obvious choice for these websites， why use an MP Ss better in these metrics。 Well。

 the only caveat to that。 And this is what we kind of closed with on Thursday is this idea of， again。

 search engine optimization， Seos， the idea of how well will our website be able to be indexed and searched by these search engine crawlers that are out there trying to you know。

 determine the content of your page for its page rank algorithm and so。😊，We。

 we talked about the fact that Ss are better in user experience and interactivity and speed because of changing pages is really fluid。

 except the problem with Se is that if you have only one H page。

 search engines will only see that one page because it downloads it and it tries to look at it。

 And because the search engine crawlers do not run jascript， it can't get anywhere after that。

 you just have your one page and that's it。😊，Right。

 any questions with kind of this piece from Matt's time？Perfect。

And so what we're going to be introducing to kind of solve this problem in the framework that we're going to be using in this class is called Next JS。

 Next Js is one of the largest， if not， I believe it still is the most prevalent react flow web framework that is used。

 You can see that on Gitthub， it's one of the largest Github repositories by stars。

 It is over 130000 stars。 It's managed by a company called Verll coincidentally。

 the same company that we use to host your websites currently， Versll also manages Next JS。😊。

And nextshas is a full framework。 So it is like what were what we are talking about。

 is like a full toolkit， a full toolbox。 It has a lot of things included。 in particular。

 reactact is included for building our UI tailwind is included for making styling those components easier Typescript is included for proper static typing and all the benefits that Typescript brings over Javascript A Next J also has its own router that makes switching between pages very easy。

 So from that standpoint， because nextshas has its own router。

 It's more similar to the S model based on what we've only talked about so far compared compared to the two because it has a router。

 it falls more into the S camp than the MP camp。😊，Except ultimately。

 what next JS is architecture is is it's a little bit of a hybrid of both approaches。

 It brings a unique， kind of this unique technique that， well。

 I guess I shouldn't say unique because other frameworks use it too。

 But it brings a very useful technique that helps to bridge the gap and make essentially have the best of both worlds where you have a really good user experience from the SPA。

 but you also have very good Se from the from kind of the MP MP world。😊。

 and so the key thing here with N JS and that we're going to be interacting。

 which makes this possible to have better SEO is the fact that when you build a N JS project and you deploy the project。

😡，There is also code generated from next shares that runs on the server。

 So I'm going to show this here in a diagram。 What this means is you can see。

 imagine that we're developing a next shares project。

 And we build the project ready to deploy it somewhere。

 kind of just like how we have been doing with Verll all this time。

 and right our Tyscript converted jascript。 We generate a Cs file from tailin。

 all that same stuff happens。 So you can see we build our project。

 And what's ultimately given back is this what's like this dot next folder。

 That's what ultimately is the output of our build step。

 It includes all of the things that you would expect。 So includes Hml。

 It includes a whole bunch of jascript。 and it it includes some Css as well。

 So kind of the same setup that we've had next next generates that， too。😊。

But the key note here that's very important is that when we deploy our application to the server。

 there is actually code running that nextius create the next year has generated over here。

 in the actual server。 So this is a bit of a difference。

 because in our previous models So if I kind of jump backwards a little bit to yeah。

 our models like this。 We just had files essentially sitting on the server as resources that we requested。

 there wasn't like actually any program running on this side。

 The files just existed there and we just fetch them when necessary。 Now with the nextxius approach。

 we have actual functionality， actual code running on the server side。😊，Okay。This is all possible。

 and this is a bit of a connection back to our lecture on node。

 This is all possible because remember the entire idea of node was to be able to run ja outside of the browser。

 And so this server， remember， servers are just computers right so this server is running your code using node So it's able to run ja outside of the browser environment。

 as you can imagine we have a program here that's running constantly on the server that next Js creates。

😊，Any questions so far？We're going to get to why this like how this is actually used next， right。

So again， we have functionality here on the server that's running。

So now what happens when we try and load a page using DexJS so imagine that I'm trying to load the home page in the same type of way that I have in my other two approaches。

 which means I make a request to my server for the homep page right now there's code running here and so our server functionality is going to see that request and it's going to do something。

What actually happens though， here is the key distinction。

 which is that when we get this request for the home page。

 the next JS server is going to try and generate the full HTML file for the page that we request。😡。

So using react， we have our react components because we have code running here。

 It's going to try and render our react component。Over here on the server side and output an H TM L file that actually looks like the page。

The key difference here is that in our previous approach with MP and SPAs。

 right in our in our base model， we just got back a blank HTMLM L file that didn't have anything in it。

 right， It was the job of the react running here in the browser to actually render our component。

 So the difference here is that instead of the browser doing it。

 the server is going to do it when we request the page。 So the final HTMLM L file we get。

 actually looks exactly like the page that we are trying to load。 It's not an empty shell。 Allright。

😊，And so then what that means then is that when we get this H file back on the client side and we load it into the Doer the first time。

 the entire page will appear because that HTML has already been written for you。 So immediately。

 the browser will see the text， any of the elements that are nest on that page， it will all appear。

 And so the home page you can see here that text will appear on my screen immediately。All right。

 this approach。In in comparison to this client side rendering approach that we saw。

 this approach where the server uses react to render the component and then gives back the HTML page。

 This is what's known as server side rendering abbreviated as SSR。

 this particular technique in itself is the main way that react is going to overcome this Seo a shortcoming of an SPA。

 We're going to talk about and we're going to round that out in a moment。

And so what I would like you to do， there's been a good amount of of discussion here so far。

 And so we're going to take a moment。 You can talk to the people around you。

 digestest maybe also what's going on。 And in addition to that， there's a greatco question。

 And I' would like you to think about what's happened so far， We have this H L page。

 We have something appearing on our screen。 The question is， is our page interactive at this point。

 So， for example， if I have buttons on the page。 I click on them， will things happen。

 That is the question that I have。 So spend maybe three minutes。

 let's go five minutes to discuss this and then we'll come back together and talk about talk about it。

😊，All right， everyone， make sure again to complete the grade scope submission for this today。

 you can write your thoughts down， show of hands two things， yes， the page is interactive。Okay。

 and then no， show up hands。 nice。 So you are， you are all for the most part， correct。 It is。

 It is not interactive。Why is our page here not interactive。 Well。

 remember that in order for pages to do things on in our browser。

 in order for functionality to happen， we still need jascript Javascript is a language that specifies this behavior and react know。

 in terms of even though react components， they may have event handlers or maybe there some you know。

 different things that are set up， states， whatever。

 all of that is in that's all specified in jascript。 And so even though we have a Hm file here。

 this is just like a static H file， all the way back from like what you did in a01 personal portfolio。

 It has the content， but there's nothing else， no functionality attached to it at this point So this is called sometimes a nert static all different synonyms for the same thing。

 So buttons will not work on our page， states will not hold data。

 there won't be anything going on here。 no。And so we still need the jascript code from our server in order for this page to become interactive。

So what happens is is that just like before when we fetch our HTML page， once we fetch it。

 we then make another request for the CSS and JavaScript files associated with my HTML page so you can see at this point we from our HTML we're going to fetch the CSS and the JavaScript necessary for our page to become interactive。

😡，And we are then going to run all that javascript。

 And what's left on the server or sorry on the client here is our next Js functionality。

 So that includes react that includes the router。 Everything is now downloaded and it's running in the browser So the key thing here to note is that even though really the only thing that changes in our in our SSR approach is this initial page。

 the initial HMl we get from the server that is complete， it's no longer blank。

 everything else after that point is the exact same is the exact same as the S approach because we download everything we need we download react。

 we have a router here。 So future page changes will happen locally。

 we don't have to make a request for them。 And so this is giving us all of the benefits of an S because we can change pages really quickly。

 The only thing that changes is that the HM we get is a fully。😊，Flashed out a shm out page， yeah。嗯哼好。

啊河 sorry。Good question。 So I think that is always。 So that's a risk， always。

 regardless of whether we're using next Js， S SPA MP， it's always a risk。

 because we're always from the server， getting some javascript back。

 That jascript may not be hopefully the developer makes sure that this jascript is going to work with the browsers that are most common。

 So this is always a problem。 because in the end， we're still getting the same javascript files back。

 It's just the only thing that's changed here is we get a different Hl file。 So that is a good。

 good point。 It is a problem that may happen。 But that's more of up to the developer。😊。

And so now another thing to note here， which you might think is a little bit strange， is like， okay。

 in our original version with our S and our MP， where we。

 where we created our react components on the client side。 Well。

 all of the everything that was necessary to kind of hook those components up like event handlers。

 that's all managed by react。😊，And so in this case， we have HTML that we got from the server。😡。

From this H M L file。 and the react functionality that we load in here is being loaded in separately。

 right， Our first page is not being rendered by react。And so we need to then reconcile the fact that。

 okay， we have this， the static HTML page we got from the server。

React here is telling me that this page has functionality because we said originally that HTML does not a functionality。

 We need to somehow add the functionality in to the HTMLm that already exists。

 And so this process here where next toS will look at the Hm that was generated and it will fill in itll connect that HTML to any event handlers。

 any functionality that we specified after the fact this process is known as hydration。

 you may have heard this term before。 All this is a saying we have functionality we specified in our app。

 We need to now make the page that we got interactive。

 So let's add in the functionality where we where we need to。So， for example。

 if a button on my page had an event handler right back in this back here when I loaded the Hl for the first time。

 there was a button on my page。 it didn't have any event handler attached to it。

 It was just completely nothing worked。 And so once we download the jascript。

 we then need to go back and add that functionality to the button that was there。 the analogy。

 and I think the terminology hydration， you can kind of think of this like a shrivelled plant。

 right So you know， you have some plant that's kind of shriveed up， it's in a pot， you know。

 it looks like the plant that's there。 It's the plant exists。

 But then when you add water to after the fact right， it springs back to life。

 That's kind of the same idea。 where we have a websites like like the plant the Hm。

 then we add in we add in all the stuff necessary to make make the page actually become alive and become interactive。

😊，Questions here。All right， perfect， sorry the light is blinding me today。Perfect。And so again。

 keyn here is that after this point after we get this HTML file， after we perform hydration。

 we will have our app running just like it was before and we can continue now to treat it as an S because we have everything we need。

 We have a page， We have a page that's interactive。 We have react running。 We have a router running。

And so now， if I want to load， for example， the about page， I can simply。

I don't have an animationation for it。 So I'll draw it。If we want to load the about page here。

From my browser。We will simply our browser will make a request write to the router and the router will tell reactact to swap out the page with my new about page。

 So I never have to go back to the server after this point is the same idea as an S。 So again。

 when we have this SSR approach。 the only thing that's different between this and a regular S is the fact that the HTML we get from the server actually looks like the website。

 and that is not blank。 That's the only difference practically in these approaches。😡。

Any questions here？All right。And so now I want to maybe illustrate this a bit better。

 and we're actually going to see an example in the browser too。😡，Why is SSR better for SEO。

 I'm going to compare our traditional SPA approach and we're going to compare our next JS approach which uses SSR from the perspective of a search engine crawler remember search engine crawlers cannot run JavaScript so we're going to pretend in this case and both of our examples。

 We're going to make a request for a page。 We can't run JavaScript and go let's see what happens。😡。

So let's say that we're trying to load the about page here。😡，We use this term index。

 right indexing is just this idea of let's read this page。

 figure out what this page is about and then rank it in some way so that later on。

 if someone searches something in Google， we can determine that that page is relevant。

 So I apologize that the term index is a bit overloaded between index HTML and just indexing。

 This is indexing in the terms of the search engine， okay。So both in both cases。

 we load the about page， we make a request to our server on the top for an about page on the bottom。

 we make a request for the about page。😡，And in this case， and you can see at the top。

 we return a blank HTML page that has nothing in it， but in the SSR approach。

 the server functionality for an NS generates that HTML。😡。

And so here the difference is now is that between the HTML with our SSR approach and our regular HTML。

 one is blank and one actually looks like my page。 The SSR1 actually says about page and the top one is still blank。

The next step here is to load the JavaScript from the server and so we may load it here and then notice that since crawlers cannot run JavaScript。

 it stops here and that this point is when it's going to read the website because JavaScript cannot run there's nothing more for the crawler to do and so that's why you can see between both of these versions。

 the SSR approach because it pregenerated our page for us we actually have something to read here as the search engine in our top approach though our HTML pages blank and so there is nothing to read and therefore there's really nothing for the search engine crawler to go off of。

😡，哎。And so， and I think I already said all of this。Key thing to note is， yes， in our case。

 our next day is page here is not interactive， but that doesn't matter because the search engine is just reading the page to determine what's on it。

 It's not like clicking buttons or anything anyway。 So that is not really an issue here。

And so the key thing here is that when you use SSR in a framework like NextJS。

 you get all the benefits of an SPAA， you have the router， so loading pages is really， really fast。

 very performant and also you have very good SEO because the HTML that's generated is exactly what the page should look like and so the search engine is able to read the entire content of the page index it properly。

 and so if somebody searched something that match what's on my page on Google。

 they would see the page here。😡，And so I have both examples to kind of show you from the perspective of a search engine between our regular CSR approach and our next JS approach。

 I found out how to disable JavaScript and Chrome and so if you're on Chrome today we'll be doing it in Chrome because I know that if we try in Safari this is going to break so。



![](img/493ca5626ac965db42cd554084d2a462_11.png)

![](img/493ca5626ac965db42cd554084d2a462_12.png)

Here is my page with client side rendering。 And actually， I apologize。

 there's no actual written out link here。 So if you go to the slides， find this slide。

 and then click on it。 it should take you there。 I forgot to write out the actual Go dot UC link。

 But we have both of these in stack blitz。And so this is our traditional non。



![](img/493ca5626ac965db42cd554084d2a462_14.png)

SSR approach。 we have these separate pages and we load， we load these in。

 And so when we are on our home page here， right， if I refresh， we see our page， it's fine。

 But if I disable jascript。 So if you go to。😊。

![](img/493ca5626ac965db42cd554084d2a462_16.png)

If you open your developer tools in Chrome。And you press on the settings button here on the right hand side。

😡，RightSo if you press on that settings button。And then scroll down to where it says debugger。😡。

You'll see that there's a check mark for disabled JavaScriptscript。

And so I will disable JavaScript now。And then I'm going to refresh my page。

And you'll see that when I refresh my page。Here。I have a completely blank H TM L page that comes back。

 right， So this， if the search engine was loading my page， this is what it would see， right。

 There's nothing on it at all。And so now this page here uses N JS。

 And so I'm not going to show the code just yet。 We'll do that in a moment。

 but just this is our page using SSR。😡，I'm going to do the same thing。

Where I'm going to disable jascript， and then I'm going to refresh my page。

 and you will see that what we get back from the server is the content of our page。

 It is the full Hml is generated。 There's no there's no CS right because we we're just loading HTMLml here。

 which is why there's no color right we load HTMLml first， then we fetch。

 And so because there is nothing to run。 There's no jascript。

 we just get our we get our HTMLl back because we're using serverside rendering。

And so this is great now， because I have a search engine right my job is trying to figure out。

 what does this page say。 Well， I can read it right there。

 and I can run whatever natural language processing algorithms or whatever I need to run on this because there's actual content here。

 right， So when you're developing a site， maybe you're running a company。

 you're working at a company， you're developing a site and people visiting your site is important to you in some metric。

 whether it's because you're trying to make money or you know， you want people to see your site。

 Well， you can now see in in very clear terms that， I didn't mean to close that。 So hopefully。😊，Well。

 well， I think， I think the point， I think the point was clear， right， you kind of。

 you have both of these options。 and so you want to end up choosing。

 and most of people in industry will choose the， the stack and the technologies that enable better Se。

😊。

![](img/493ca5626ac965db42cd554084d2a462_18.png)

Any questions here so far？Great。

![](img/493ca5626ac965db42cd554084d2a462_20.png)

So I'm going to now jump into， and I think I have， let's see， yes。

Because we actually have a bit of time left。 I'm going to talk about how we actually create a next JS app and we're going to do a very brief kind of interaction with。

 with with this tool。 you can learn a little bit about how how this all works。

 And then we'll we'll dive even more into it on Thursday。😊。

Now that we kind of understand the concepts behind it。So。What I'm going to do is because stack bs。

 especially with N Js。 and this is where unfortunately， stack bs is great。

 but next Js is usually a bit more computationally。

 there's usually things more there's a lot more things going on。

 There's a lot of things that has to be installed Stalets is a bit more buggy with next Js。

 And so instead， I'm going to just show you how to do this on your computer。 And that way。

 even when you're later in the course。 You want to make a episode from scratch。

 You'll see the steps that are required to set up a next Js project。

 There's a really nice helper function。 called create nextt that you can just run in your brow in your terminal using node and it will create a next Js app for you。

 can kind of think of this like a helper script。 And so。😊，There are installation instructions。

 So I recommend going to this URL， and there is some detail here。

 You can see here that you only need these two things。 One is you need node Js installed。

 I believe and hopefully I'm not wrong on this。 I believe that through doing the things in this class that you've had to do And just because I think a lot of these operating systems these days。

 include this， you should have note installed。 If you don't。

 you can work with somebody near you to to install it， of course。

 you can also install it yourself just by clicking here on theres no Js 18。18。

 And then there's is get no Js button that you can download again， though。😊，It should be there。

 So we'll see， we'll see what happens。But when you have node installed。

 all you have to run is this MPX create next app。 And then the latest is the version of next Js you want to use。

 So where you want to use the latest version， you run that。

 and it will generate a next Js project for you in your directory。😊，So I'm going to show this here。

 I'll keep this on one side and we'll open up the terminal。

 let me move the terminal to a page that's actually visible here。There we go。Make this really big。

 So I'm in a developer folder， and I'm going to create a new next Js app。 So the setup here is。

 we'll just run MPX。😊，Create next app at latest。And we'll now have some setup questions。

 What is your project named， I will just call this comp 4，26 live example。

You can name this anything that you like as long as it's not the name of a folder that's already that already exists。

And now we have questions about what tools do we want to include in our next G S configuration。

 First question here， Do we want to use Typescript？ Yes， we do。 So we'll just press enter for yes。

And then we haven't talked aboutlins yet。 Lis are a set of tools that essentially allows us to auto format our code whenever we press save。

 So we'll just stick with the S Li here。 This is the default。Do we want to use tailwind， Of course。

 tailwind is great。 So'll say yes。 Do you want your code inside a source directory default is no。

 So we'll press no。😊，The only thing here that's very important for this class is this question。

Do would you like to use app router。 And it says recommended。 And there's a yes and no option。

 Make sure to select no。 So there are two different routing approaches that next Js has。

 The pages router is the one that we're going to be using。

 it's far more intuitive and it makes it's using technology。

 it's using SSR and everything that we already know。 the app router is a much more cutting edge。

 extremely complicated way of rendering that tries to make even more optimizations。

 but it's more optimizations than we need。 And ultimately。

 the setup is too complicated for this class。 So we're going to stick with no here。

 So if you have this option， make sure that no is selected by default that will' ask you to say yes。

 but the answer here that you should choose is no。😊，If you did say yes by accident。

 you can always go， you can always change it once you created the project。

 but this is a little bit helpful here。Turbopack doesn't really matter。 I'll say no。

 but this is just a so Turbopack is a build tool。 So like you know with V we we build using V that generates all of our server files。

 Turoppack is just another faster version of that， so。😡，Depends。 It doesn't really matter。

 And so we'll just now press enter and finish up our setup。

 And you'll see notice what happens We're installing no dependencies。 Sore installing react。

 We're installing next。 We're installing Tyscript。 Were installing tailwind。

 All the stuff that we need is being installed。 right， So remember， frameworks are like a toolbox。

 They're getting everything in one here， and it's installed for us by default。😊。

And so we'll run through this and you can try if you didn't get an error running MPX。

 then you have node installed。 And so this should work on your computer。And then once it's done。

 you'll see that it says success created this particular。嗯。Yeah， created the the project here。

 And now we can open it。 I will also note that the next setup here。

We'll also create a Git repository for you so you can push your changes to GitHub if you wish。

And so I am going to go into this particular folder here。 whoop I have a lot of。There we go。

 So I've seeed into my new project here， and we can open this in V S code。 So I will just run。😊。

Code dot， which should if you have everything configured right， VS code will open。

 but you can also just go into VS code and just open this folder too， it should all be the same。😡。



![](img/493ca5626ac965db42cd554084d2a462_22.png)

There we go。And I am going to， and I know for the， for the haters of light mode， I apologize。

 I'm going to switch light mode because this is， I think， way too hard to see in the back。

 So let me go ahead and。Do that theme， color theme， light modern。 There we go。 Nice and bright。😊。



![](img/493ca5626ac965db42cd554084d2a462_24.png)

The， I know it's polarizing， but we have a good。 We have stuff here。

 So the main thing that I want to note is when we go into when we open our project。

 you see this particular setup up here。 We have three folders that are created by default。

 We have public。 We have pages。 and then we have styles。

 The way that next J S works is all of our pages of our app go in the pages folder。😊。

And if I open the pages folder。You will see that we have this particular file here called index dot T S X。

 This is going to be the home page of our， of our website。 Okay， so I can click on this。

And you'll see there's a lot of stuff in here， but you should recognize the fact that this is a react component。

And so every single page is defined as a reaction component in our project。

And so what I'm going to do here to simplify this all is first。

 there's this API folder I'm going to delete。We don't need it。

 And I'm also going to erase everything in here and just create a very。

 very simple react component that makes， makes this a little bit easier to read。

 So I will delete everything。 And in index T S X， I'll just write here， export。😊，Default function。

 and then home。And I will just return a。Paragraph。That says hellello world。Very simple。

 So the idea with next Js is that the page or the the specific URL that's used to open your page is is the same file directory that you're ultimately going to have in your pages folder。

 What I mean by that is that this everything inside of this pages folder。😡。

Where the page is located in this folder is the exact same as the route that the page is associated with。

😡，For example， I'm going to start up this project here。😡，To start it。

 you will run the exact same command as you have always done。 It's MM run Dev。

And you'll see that it's going to run this next step function。

 we create a project that I can open on this particular URL， Localho 3000。

And you'll see that my page says hellello world。😡，Okay so index dot T S X is associated with index dot HTMLtml my homep page。

 If I want to create an about page on my site， I will simply create a new file called about dot T S X。

 That'll be the component associated with the about page。😊。

And I'm going to paste a new component in here called about。And we'll say about page。

So now if I go back to my page here。😡，This says hellello world， if I navigate to the about URL。😡。

It should show me my about page。Which is really， really nice。

 So where my or where my component is located is directly analogous to the route that you can access it as。

😊，Here is another example。 So say that I want to have a route that is like my domain dot com or local 3000 slash courses。

 slash co 426。 That is the route that I want my page to load at。 Well。

 how will we do that here in this pages folder。 Again， our our file directory is matching。

 It should match the exact same structure as the route。 So in pages。

 we would create a new folder called courses。😊，And then inside of the folder。

 I will create a page called Com 426。Dot TSx。Like so。And let me copy my component over and call this。

 there we go， Com4 26 page。给。😊，So now what we're saying is that when we navigate to courses slash 426。

 it is going to show this particular component on the page。So if I go back。And I write here。Courses。

Comm 426。It will show like Com4 26 page。 So this is this is a very nice system that Next has。

 It is also used by some other frameworks as well。 It's called file based routing。

 I believe so the idea is that the routing like how we change pages and where pages are defined is the file directory of that is what will determine what is the path in in the browser that would have to use to access that page。

😡，So in this case， again， you can just look， you can imagine pages is like your first slash。

 and then in order to look comp426， I have to do slash courses slash con426 to access that particular page。

AreAre there any questions so far， yeah？Yeah。😊，Good， good question。 So you're saying like。

 if I want a courses page and a con perfect。 Let's， let's actually show this here。 And then actually。

 in addition， we'll show linking。 So this this will be this is a great example。

 So how this will work in this particular case is we can treat index dot T S X kind of as like a blank。

 a blank path in a route。 So if I want to have a courses page and a courses slash con426 page。

 I can have this structured looking something like this。😊，Where I create a new index T S X file。

 So what this means is index on T S X will be the page that loads at the courses route。

 and then the Com426 page will load at the courses Com 36 route。 So， for example。😊。

Export default function courses page。And then， I will。Let's return a div this time that has a title。

Sorry， I meant to do this correctly here H1 courses and then。

We'll just have a paragraph for Comt 26 for now。And so if I go back here to my browser and I were to just remove comp 26 and go to localhost slash courses。

 I should see my courses page appear here。 so you can see that this is a very nice system because if I'm ever at a certain route and I'm trying to find what component runs that route。

 I can just go into my file directory and find it very easily。

 There's not all these separate files that you have to manage to connect a component to a specific route in next JS。

The final thing that I want to kind of emphasize and actually maybe this is a good connection back to our slides here。

 if I were to jump to my SPA example， I and actually I mentioned this last lecture，😡。

So I'm going to jump to this。 I mentioned briefly that in。Rooutr part。

I I mentioned here that instead of using an a tag， whenever we use a router。

 there is usually a provided link component that we use that runs our router functionality that does exist here in next JS。

 So instead of using an a tag to link to my page。I will instead use something called link。

And you can see that link is in this package， next dot link。And so I can write in here。

 Wops needs to be capitalized。Here。And if you highlight over， it tells you。 So H F， I believe。

 is the。Is that correct here？Import， there we go have。We have all this AI auto completion。

 which is wrong。 So I don't think。 so in here。I guess we could accept this suggestion now。

 So now that everything's imported right in Hf， I will write in the link to my website。 And now。

 when I go here。To my page。And I press on go to this， this is my link。 so me remove my other。

 there we go。Perfect。😊，And I press on this。 It will take me directly to my courses page and notice how fast that loading was。

 right， I pressed， and it immediately appeared。 This is the benefit of using an S because you can just immediately switch your pages。

 If I were to make my page here a different color。 So let's say I do class name equals B， G。😊。

We'll just choose a yellow。And apologies， I'm， I'm kind of rushing through this part。

 This is just getting a this is not really gonna to work。

 make this a div just to show you like a full page。So if I go back here， there we go。

 we have a yellow page and then in my home page here， let's make this a blue page。W 4 H screen。

There we go。And if I go back here to my courses route， right， you'll see that switching。

 see how you don't see pretty much any， you don't see any white kind of blank page appear at all。

 because again， we're just switching using the next JS or sorry。

 using the react functionality built in。And to make this a little bit clear here。

 I will add one final link that goes back。 So link。There we go back to courses。 So they go back。

 right， switching here， you can see it's basically instant。

 And this is why user experience using SPAs SSR is so good。😊，All right， everyone。

 that is all that I have for this。 Are there any questions before before we head out？Great， al right。

 so we'll see you then on Thursday。 make sure that you keep working on A03。

 If you have any questions， you can come to office hours and'd be happy to help you。😊。



![](img/493ca5626ac965db42cd554084d2a462_26.png)