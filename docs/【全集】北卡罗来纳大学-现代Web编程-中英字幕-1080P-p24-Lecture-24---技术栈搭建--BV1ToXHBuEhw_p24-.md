# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p24-Lecture-24---技术栈搭建--BV1ToXHBuEhw_p24-

All right， everyone， it is now half past three， which means it' time for us to get started。

 Welcome back to Com 426 Moern web programming。 This is lecture 24。

 Before I continue with any of the announcements， I'll let everyone settle down。All right。

And hopefully the mic volume has been adjusted correctly now。 All right， great。

 So getting started here with some of our announcements。 There we go。 So again。

 as I mentioned last time， F02， which is our first development sprint for the final project is due next Tuesday。

 right before kind of thanksgiving break begins。 So remember for this。

 all of the details regarding the expectations for the sprint。

 including the rubric have all been posted on the website。

 So you can go and check and make sure ahead of time what all of the requirements are。

 what is what is supposed to be submitted there， including， for example。

 making significant progress and having these three features out of your5 that you have written down deployed That is that is part of the expectation there as well as making sure that all of the team members are contributing So you can see all of that on the website。

 we will also be remember having office hours all the way through then until Tuesday。😊。

includingncluding Tuesday before break。 So if you have any questions。

 definitely make sure to come to office hours， and we would be happy to help you there。 And again。

 as I noted right so it is due on Tuesday at 1159 by the end of day， Wednesday。

 you will have your grade and also feedback for the project from me。 So if you have any， for example。

 if there's anything that I noticed that you may have to kind of fix or any suggestions that will all be provided to you in a timely manner so that you can continue on with the next part of the assignment。

😊，Alright， any questions about kind of the final project so far。Great， okay。

 and also the the submission form for this will be on great scope。

 and that will be publicized probably tomorrow。 So you'll have access to that。 Make sure again。

 that you have one submission will be written in there。

 make sure you have one submission per team so that everyone's can be kind of graded together at the same time。

 okay。😊，And then the second thing here， again， remember， as I mentioned last time。

 right UNC teaching evaluations are now open， so it would be it would be extremely helpful if you filled out the teaching evaluations for this class and also all of your classes。

 but definitely this class if you want a course like this taught again filling out the evaluation will be extremely helpful in making that happen。

 So this will be open until the end of the semester and as I mentioned last time。

 if we get over a 80% response rate on the teaching evaluations。

 there may be extra credit added to everybody's total grade。 So I think make sure to get that in。

 as we approach the due date for this for the evaluations。

 also send out an announcement to keep track of kind of our response rate as we as we go， All right。

😊，And then another announcement， which I think a lot of people will be excited about is we will not be meeting here on Tuesday。

 So Tuesday right it is 330 to 4，45 PMm class before Thanksgiving break I am pretty aware that I'm sure a lot of people will want to use their free absence on that day and kind of head out early or start traveling wherever you need to go And in addition。

 the lecture date corresponds with the due date for sprint one Sprint one is due Tuesday night And so instead of lecture I think it will be more beneficial for you all to be able to meet with your teams continue working during that time330 to 445。

 That is kind of time that everybody should be free to work on the project because that is time that we are usually together as you can meet in some capacity either in person or virtually or however your team would like to do so and I think that will be good for you all to submit everything on time。

 And again， even though the lecture itself we will not meet the office hours will still be available。

😊，On Tuesday， so you're able to come and ask any questions if you would like。 And again。

 I'll note here， I forgot to do it on this slide here。

 but as you kind of saw for the idea submission and for the prototyping submission the late days are not they do not apply toward final project deadlines So these deadlines are you make sure that you get it in by the time that is that is mentioned and then lastly。

 what we were planning on talking about was kind of expanding on this idea of how do we structure our repositories and kind also expanding on how can we use Typescript beyond web applications and actually maybe go and develop mobile applications with Typescript and so I will be posting all of these materials to the website including some kind of example repositories So if you're interested in still looking at that all of the content will be available there。

😊，Any questions with this？All right， so we'll have this lecture and then there'll be one final meeting right on the last week of class on that Tuesday。

 make sure you come to that because there'll be a lot of details there regarding final project and final project presentations。



![](img/90bf57b5c8402667b807d207a71a4e63_1.png)

And then the last piece of kind of announcements that I have is this so every single year the end at the end of the academic year right the department honors an excellent TA and LAs in our department one of the kind of unique and really really special things about our department is the fact that we have such a large and healthy undergraduate TA kind of system and program。

 we have so many of your peers who help to contribute to all of the various classes that we have and so you this particular these particular awards that we have are always really their really special time to honor this commitment to each other and to our department right so we have we have awards in our department for spectacular graduate teaching assistant right every year and we also have for two undergraduate teaching assistants or LAs and so if you had。

Really， really good experience， for example， in our class with any of our team and T or T18 team for 426 or any other class comp class that you're in。

 make sure to scan this Q code at some point by the end of the semester and fill out nominations for these awards。

 Okay， so it means means a lot to our to the Ts。 And it's always。

 it's always great to see all the great work that the community is doing。 Alright， so slide is here。

 you can scan this at any time。 fill any time。 And I think the department also send out an email about this too。

😊，Any questions regarding any of this？

![](img/90bf57b5c8402667b807d207a71a4e63_3.png)

Excellent， so we're going to then jump in to the content that we're going to be talking about today。

 We're really going to kind of be rounding out all the things that we have been talking about for the entire semester and begin to kind of look at it at more of a more of a top level view。

 right， looking down at all of the different pieces。

 all the different tools and technologies that we've introduced and begin to think about this a little bit more holistically。

😊，Right， so you probably heard this term before。 And this lecture is titled。

 right Build a tech stack。 So what actually is a tech stack， right， So all the tech stack is。

 is just a combination of different tools and technologies， maybe frameworks， you know。

 programming languages， etc cea。 that that are put together to build a application。So in 426。

 in this course， we have used a specific combination of these tools We have used Next JS。

 We have used reactactor for building our user interfaces。

 We've used Superbase for setting up our backends and having a database and authentication in various things。

 a react query for loading data。 If you remember right。

 we started that in Pocodeex TRPC for kind of this API layer。😊。

Connecting our front end to the actual backend that we create Shad C N， for example。

 as our design design system and many， many more， So we have been introducing all of these pieces throughout the course and kind of layering them on top of each other and using the combination of all these things。

 You are now able to create a full scale， web application， for example， for your final project。

 which is the combination of all of these things。 Remember that we have kind of we talked a lot in this class about this idea of libraries and frameworks right。

 So framework is like a toolbox。 You have all these different pieces right inside of it。

 that's what we have been building， right we have been building kind of our our shed。

 our arsenal of all of our tools， and now that you have all of these and you understand how all of these things are used。

 You're able to build a full application with them。😊，And so again。

 so far right you will you know when you're working on your own projects in the future in this course。

 we have given you a set of tools， which are again， are really really great。

 and you'll be able to build many great things with them however。

 when you're on your own in the future working on your own projects you will be needing to come up with yourself with kind of the combination of tools that should be used in order to create any sort of application that you want to build in the future。

 And in addition， companies as well。 all there's so many different companies all these companies use a different combination of tools。

 And they use maybe things that you've never heard of， things with fancy names。

 other programming languages etc。 And so it's not just going to always be a next JS application with Superbase and all these things you'll be using a large variety of things to do so。

 And so what is important for you to be able to understand leaving this class and going out there into the future is not just。

😊，Remember， right the specific tools that we use， but thinking about kind of what do these tools do。

 What are the overall kind of classification of all these tools in the future。

 if I wanted to build my own application， What are the different pieces that I need to add together in order to make something like that work。

 How do we build this tech stack that we can then develop with。And so in this lecture。

 we're going to be building up the different parts of a tech stack to build a full stack application like we've been doing in this class and like you'll do in the future。

😊，Any questions so far here？Excellent。So。What I want you to recall。

 this goes back right all the way to kind of our backend our backend module。

 where we talked a lot about in all these different parts of our application。

 recall that these applications， especially the ones that we have been building。

 typically consists right of three different layers。

 We start off with this kind of idea of our frontend layer。

 or we often call this the client side of our application。

 This is the code that is essentially dictating what the user is going to ultimately see when they load the website in your browser。

 know， what are they going to be able to access and actually work with and use So that is kind of the front end or the client side layer。

😊，And then on the other side here， we have the data layer and the data layer is something that we introduced in the backend part of the course where really talked about right what is how do we keep。

 for example， persistent data， how do we keep all these different pieces of our app that manage a lot of the core functionality right so again。

 things like databases， object storage we talked about in our backend module we talked about。😡。

We talked about authentication， real time， all these other things right so that all sits kind of in this data layer。

😡，And then between the front end and the data layer right we have our third piece。

 which is our backend or it's sometimes called the server layer this is code that that's actually running on the server where you every time a user is requesting an app requesting some website。

 remember right they make a request to a server。😡，This particular。

 the code that sits here is the code that's actually running on that server right So we it's essentially the bridge between the front end that we're building and the data layer that is powering our applications。

 So we can put a lot of things in here typically APIs like you've been doing throughout the course。

 right remember in your next G project you have that server folder， right。

 all of that is kind of what is being being talked about here。

Any questions about these three layers at the core。

 remember if you remember back from our last kind of lecture in the database section or sorry in our backend section。

 we referred to this as the three tier architecture is the same idea here。😡。

And so what actually we know that we have the front end and the back end of the data layer。

 but what are the pieces that actually sit in all these layers and how do these layers right connect with each other。

 We have been talking about different tools like Superbase and TRPC and NJS。

 right these are specific tools， but what are the ultimate categories of these tools。😡。

And so when you're building a tech stack， you'll often end up with something that looks like this。

 right So instead of here writing out specific tools。

 I have kind of described classification of tools。 You can see here all of these things correspond to something that we have used already in class。

 and it spans all three of these tiers in our architecture。All right。

We start off all the way here on the lefthand side with this idea of kind of our web framework。

 right So this is specifically targeting the client side application。 What the user sees。

 how do we describe the UI and what the user directly interacts with So we have your web framework。

 And remember， we kind of talked about this in our next Js section。

 But a framework is this entire package that we can use to build our applications。

 It includes things such as how do we describe and kind of render the UI on the screen。

 how can we manage routing， switching between different pages。

 That's something that was very important that we talked about And we also kind of have these three subsections in here that we have that have specifically mentioned One of them is the UI library。

 This is kind of what how do we actually define the UI and our applications。

 How do we define our pages or specific elements， UI elements。😊。

We also have this idea of a styling library so a lot of times we have some sort of tool that helps to essentially augment what pure basic CSS can do。

 making it easier for us to style our websites as a developer right improving the developer experience overall。

 that's our styling library。😡，And then finally， one thing that we have been talking about right in our design module is this idea of a design system。

 so kind of maybe a set of rules or a set of components or maybe even more perhaps like colors。

 layouts， etc ceter， aclive system that dictates how our application should actually be styled and how we can conform to those four key design principles that we talked about in class throughout that module。

😡，So this kind of is our entire。A web framework that defines what our user ends up seeing。

There's more though in this layer So we have just these things and this is really user facing what the user is actually ultimately seeing。

 it taste that。 But there's more。 So another one here is this idea of a data fetching library right So we often need tools that help us to manage how do we actually load data in our applications maybe deal with things like caching because of course。

 sometimes we don't wantan to just have to make repeated network requests that can take time。

 It'd be expensive。 So we might want to cache that data So we're using that data in multiple places。

 we don't have to make network requests dozens and dozens of times for that data So we might have some sort of tool that helps cache it and just make in general。

 our various problems like race conditions and all the other problems you can have with fetching data。

 make it easier for us as developers。😊，Another thing here that we end up running through a lot of times is this idea of data validation。

 So a lot of times we're working with data in our applications。 Sometimes user generated data。

 So the user is typing something， let's say into a form。 or let's say， you know， the user is。

 you know， providing some information， or maybe we're getting some data from some external source。

 Well， we need to make sure that this data is shaped the way that we want it to be shaped。 So。

 for example， if we are asking a user， maybe this is very kind of。😊。

B example you've seen right with passwords a lot of times。

 Maybe a password is supposed to be a certain length。

 or maybe it's supposed to have a certain number of characters。

 We want to validate and make sure that what the user inputs is actually what we're expecting。

 or for example， you're fetching some data from an external library， like Pokemon data。

 as you all remember， from kind of the Podex assignment。

 maybe you have data about individual Pokemon species。

 And we want to make sure that the data that we're getting is shaped the way that we expected and the way that we're using it in our applications。

 So if for whatever reason， the Pokemon API updates and completely changes the way that the data is shaped。

 we're actually we get an error on our side and we're told that this data is not matching the right format。

😊，And so we have used this this particular library though。

 and we I'll be racking your brains a second on what this has been。

 you've seen it except we haven't necessarily had a lecture on this particular part yet。

But everything else， it's essentially right kind of this layer between the data fetching library and what comes next。

So before I start moving into the backend layer， does anyone have any questions regarding the front part。

 the first layer of our text stack？😡，Excellent， all right， so moving on， right。

 So now we have developed this entire frontend application。

 but our frontend application oftentimes relies on some sort of data。

 It needs to communicate with a server。 right， So either that is getting data。

 maybe that is updating mutating data that we have stored in our database， for example。

 We need a way to communicate between the front end and the backend。

 And that is what this box here is describing。 And you can see that this box are serving。

 it is a bridge between these two pieces。 The front end and the backend of our application。

 This is what is actually defining， for example， our APIs that we're working with or how we end up interacting with the server。

 So it is something that you'll see right， we use maybe on the front end。 We access on the front end。

 but we also define it maybe from the backend。 So this is a bridge of how we communicate between these two pieces。

😊，And then once we're in the back end， right， So we've， we're communicating。

 The front end is now talking to our back end。We then have I have a little orange bar here and that orange bar is actually the same thing here that we have already noted as data validation whoops。

 so sometimes we have validation that happens on the front end。

 but then we also have some sort of data validation here on the back end and so sometimes you see that so we've added a small little bar here because you may encounter this at some point。

 particularly because as we're talking between our API and maybe our database， for example。

 we want to make sure the same type of data concerns that we had are addressed and that things are formatted in the correct way。

😊，All right。😊，And then going up here， we have the OM。 So this is something right we did talk about。

 and we spent a lot of time on this。 You all did the reading right for drizzle and and you've been using this all this time for Oriole alias and you'll be using it for the final projects as well。

 And what OMs help us to do is actually communicate with our database So we have some sort of server here。

 our server needs to communicate with the database to get data or to mutate data， etc。

 And a lot of times we also define， maybe our schema。 What do our tables actually look like。

 how should our database structured。 that is also done right in the OM。

 So a lot of you who have been working right on， for example。

 setting up your backends and your databases in your final projects。

 you've been using the OM to do this specify what table should be in our database and then you push that schema up and it's all that's in your database And then another thing here。

 I've noted is this idea of the data。😊，Client， right， So sometimes we have other services， right。

 like object storage， uploading， downloading images or authentication。

 where we have some other external package that helps us do those things。

 And so that's why we kind of have this。😊，And dotted light around it because sometimes we use this。

 Other times we don't。Et cetera。Any questions here in our？Back end layer。All right。

I don't have colors for the data layer， but we， we have the data layer。

 which is the last thing here in our diagram。 And this is actually， right some other server。

 It might be something that we own。 It might be something that another service， right。

 like Superbase provides for us。 This is where our actual data is stored and persisted。

 So things like our actual Postgres database。😊，Cloud object storage for uploading files。

 maybe authentication is here。 We might say like real time or AI features are also placed here。

 et cetera。 right， So these are all kind of different parts of this data layer。

 And we use these things like our O R M and the data layer client to actually communicate with our data layer。

 right， So these are kind of these arrows here that we have between the OM and the database and the data layer。

 And， for example。😊，The data layer client and the object storage。Any questions with this particular？

Diagram here so far。Excellent， right， so this particular diagram is a much more abstracted version of the type of tech stack that we have been working with。

 So the applications that you build follow the same， the same structure。

 It has all of these tools in it。 However， instead of just name dropping tools， right。

 where actually can now think about what are these tools。

 What role do they play in building our full applications。😊。

And so what now you'd like you to do is to think about， okay we have this particular diagram here。

 we have all these pieces that supposedly build our tech stack。

 Let's relate this now directly with what we have been doing in this class and what you're using in your final projects and so we have some diagrams here that the Ts are going to help hand out and we'll spend a few minutes on this what I'd like you to do is we essentially have a blank version of this diagram like this and you will fill in these different pieces using kind of the tools that we have learned and I'll say that all of these boxes in here can be filled out and so Id like you to think through this for five to sevenishh minutes and then we'll come back and kind of go over this together。

😊，All right， everyone。 So we had good， I think， extremely good discussion on this。

 and I think that this is a good way to kind of contextualize a lot of the different pieces of the stackt that we have been working with。

 And so knowing all of these things now I would like。😊，To kind of。Talk with you all。

 We'll build this up together。 Our full， our full diagram here。 We're going to go one at a time。

 So I'll say one thing。 I'll ask for a volunteer。 and then you'll tell me what it is。

 And we'll fill out this entire table， And so again， as I will know， because some people are asking。

 So all of these things， all these boxes can be filled out。

 maybe with the exception maybe with the exception of this one。 But even that one， technically can。

 I think based on the way that we've set things up can be filled out。 So we'll get started with。😊。

Our web framework， which is the first one。 And this may be a bit of an easier question compared to some of the other ones。

 because we've been using this a lot。 But any volunteers for。😊，For that， no， nope。Yes。Close。

 so react is part of it， react is part of it， but the overall framework， yeah。Next share yes。

 exactly， right， So react， yes， react is kind of the main thing that we use to build our user interfaces。

But our web framework here would be next。😡，So I'll write this in。All right everyone， next。

 so UI library。Any volunteers， yes。React， yes， so very close there， right。

 React is is a very big part is how we've been building all of our pages， but it is kind of within。

 right， we use react within next Js。 So react here。😊，React。All right， and then styling library， yes。

 tailwind exactly， ys， so we have tailwind here。Right。

 so we use tailwind instead of CSS tailwind augment CS functionality makes it easier for us to kind of style our components and then design system。

 anyone for design system， yeah。😊，Shad C N， exactly。 Yep， So we've been using Shad C N， right。

 and Shad Cn components。 Remember， our design system is what specifies right。

 kind of our our design language， what things and different components might look like。 So good。

 So Shad C N。😊，Excellent。We choose a color that's going to work with this， I think， yeah。

 we'll do this one。Data fetching library next。 Any thoughts， yes。Ract query， Yes， so remember， right。

 our data fetching library， if we go back， and I know that some of these now may be a bit harder。

 So I'll reload。 Remember， right， helping us load data from， for example， external APIs。

 managing caching and optimistic updating all these different things。 Yes， it would be react query。

 So react。😊，Query。Right here， amazing。I think the hardest one now of all of them。

Data validation library， Anyone recognize or remember this one， Yes， all the way。Zad， exactly。

 this is something that we have been using except， you know， again。

 this may have been easy to miss because Zd is something that maybe。

 especially if you're working on the final project， you have been defining these。

 And I'm actually going to take a little bit of a very short， short deep tour here to kind of。

 to be very briefly talk about this right， So remember in your TRPC code。 So I'm going to go here to。

 I'm just going to。😊，I don't want to put all of， let's put GitHub here。And jump to the final project。

Actually， we'll do the a06， I think， template。 This should be good。 All right， let's get this on。

There we go。 So this is kind of your， this is like your starter code for。For Alias。

 I'm going to kind of just hide， you know， I have my text on here。

 I don't want to delete it immediately。 so in your server folder。

 if you remember going into your API folder here and let's say routes。

 And let me just choose one like messages。 right， So this was kind of our API endpoint for actually defining。

Thank you。 defining our endpoints for actually right loading data。 And if you're remembering here。

We have these two lines in a lot of our in a lot of our API calls for kind of the input and output types。

 And so we put in here a specific type object or a data validation object。

 which is basically saying that， for example， any input into this particular API。

 it should match the shape of that particular object pageaginated messages request and my output should be an array of messages And you'll notice here that。

 for example， with messages dot array， this is not direct kind of Tscript syntax。

 right because those you'd have like messages， and then you have write two brackets to indicate that it's a list。

 this is slightly different， And that's because if we look at something like this right。

 so we kind of click here on messages， you'll see that messages is imported。From。From here。

 this particular folder， server models and then responses。 So I'm going to jump over to that folder。

 So server。Models， responses。And you'll notice now that we have all of these objects that we have defined。

 This is not defining， like we're not just defining a type or an interface。

 we actually create an object， right， Ex cons， for example， server equals Z dot object。😡。

And we add all these different things in here。 So for example， a server should have a string ID。

 a string name， a nullable string server image， etc ceter。 And all of these things。

 including this this kind of magical Z that's in our code here comes comes from Z And so what Z does is it creates an object。

 for example， like a channel object or a server object and theres a whenever you want to parse you use like the model。

 for example， dot parse， where you have like server dot parse and then you pass in sub objectject and Zod will go through all of these particular fields and make sure that they match exactly to the specification that we have defined here。

 And the cool thing by using Zd and using data validation objects rather than just types is that we can actually specify even more validation then just types。

 So for example， if you want it to specify that the name should be less。😊。

And10 characters there are actually functions。 or theres kind of， in addition to just dot string。

 you can actually specify， for example， the length of the string or arrange for a date or arrange for for numbers。

 etc cetera， using Z。 And so if I kind of pull up here， Z documentation。😊。

RightYou can see here Zd right is a data validation library， and I can go to like basic usage。😊。

And let me see if there's an example where they have a nice， let's see defining schemas。

 They probably have some examples， right， So this is maybe how right， you create some sort of object。

 and then you end up parsing that and will'll turn it into and make sure that it's all valid。

 There's various other things， though。 And I want to see if I can find one of them。

This is actually probably a good one， right， So like email。

 So you can specify that a specific field rather than just being a string。 It is an actual email。

 and you can put， for example， a specific reexx pattern。

 So regular expressions if you took right 455， you can put a pattern in here。

 And it's actually going to make sure that the text that was inputted matches that pattern。

 And if it doesn't will actually are out。 And so this is a really， really useful library。

 because there's a lot of different times where you want to be more specific about types than about inputs than just what type it is right because we can have a lot of things that are strings。

 except we want to maybe make sure that we have different different validation， right。

 here's numbers。 So I can specify that a number should be greater than five or less than 5 or positive or negative。

 etc。 So there's extra kind of validation that can be done on top of just。😊，Data types。Any questions？

There。Alright， so again， youve， you've used Zd this there are a few people。

 I think who had the name recognition。 Maybe some some of you had to look in your code for that。

 because， again， this is maybe the least familiar of all the things in terms of direct name recognition。

 But it is a very important part of our stack。 Great API layer， any。😊，Anyone。Yeah。😊，Exactly TRPC。

 So TRPC is what we used right to define our APIs。 So TRPC。

 as well as access our APIs from the front end。 So perfect we have TRPC there。

Now I'm going to jump to ORM。😡，Anyone for OrM？Yeah， drizzle exactly right so drizzle we've used。

The drizzle。Amazing， and then let's do this section here first， this data layer。 So data layer。😊。

Database， what do we use to set up our database， yeah。Superbase， exactly。 Yep。

 if you put Postgres here， that's also fine because it's a Postgres database。 But yeah。

 our databases is ultimately sitting on a superb server。 So we can say superbase。😊，Cerase Db。

And then object storage。What do we use for object storage？嗯，变了。Okay， don' worries。Any idea。Yes。

 more super bassase。 and。 I think you' were saying but buckets， right， Yes， it is true， right。

 We put in superb object storage buckets。 So perfect， you， you all。

 you all were right with that one says Superb right， Super base storage。 It's put in buckets in。

 in the server。 Great off。 What do we use for off。😊，Superbase， exactly。 we had right。

 So you'll notice here that in our data layer， pretty much everything was superb。

 because we use what we call a backend as a service， right， It handled all these things for us。

 So Superbase， now， if I were to have， for example， like an AI box for an AI model。

 maybe you would have said， you know， open AI or Gemini or whatever is used。😊，And then finally。

 data layer clients。😡，Any thoughts on， any thoughts on this one。

I think this and Zd were the two that had the most amount of questions when we were walking around。

Anyone， anyone get there。Let's see， yes。Also， superbase。 Yes。

 so this is the thing that you may be forgetting here， right， So Superbase is a platform。

 and we have all these different parts in our data layer。 That's our platform。

 But then we also have Superbase as a javascript library that we import。 And then， for example。

 we did await Superbase dot off dot sign in or Superbase dot， I think storage dot upload。

 I download or Superbase dot realtime， right， So we're using the superbase javascript libraries。

 This is called like Superbase Js。😊，So Superbase JS。

 and that allows us to communicate between our back end and， for example。

 object storage off and real time。Just like that。So perfect， there you go。

 So these are all of the different tools that you've used。

 right've you've gotten very good at using these and you've been doing them in projects and your final project。

 you've been using them， right， But ultimately， all these tools。

 they fit in to the greater puzzle that is our overall tech stack and it is very important to know what these pieces are because if you're developing your own stack。

 Well， all of these things are technically interchangeable So for example。

 if I didn't want to use drizzle as my orm。 and I want to do something called Prisma instead。

 which is another orM， I can just swap that out and and everything will still work it can just use Prisma instead。

 But by knowing these different categories， it becomes very easy then to kind of conceptualize that as you're building up your stack。

 if I were to delete drizzle and I wanted to place it what does drizzle actually do。

 where does it fit in and what are the other tools that may fit in the exact same category that kind of defines what it does。

 So great。😊，Yeah this is all correct here again， so when everyone is heading out at the end of class。

 we can hand that in， and I also have here。the answer key， which is basically what we have here。

 and accidentally left data layer client missing on my model。Great， so。Wait， we have been again。

 this is our stack that we've used。 We used things like Next JS， but again。

 everything that is in here， we can completely substitute it for something else and we can still build an app with it。

 So if any of you were in comp 423 or 590 with Chris Jordan you built a full web application in the end。

 but it was using a completely different set of tools which if you're in that class you can see is here So for example。

 instead of nextGs use angular instead of tailwind。

 use something called Saas or Ss or sorry Sa it might be SCSS that's the file extension anyway use angular material is your design system。

 and in fact， in that class， your backend was an entirely different language was in Python not Typescript So you use fast API for your API layer。

 use pyedantic as your data validation library SQL alchemy for your orM and then ultimately your database was actually put in UNC's cloud and you have UNC authentic that。

😊，all hooked up。 right， So again， completely different stack。

 But you notice how this diagram still fills out。 We still needed all these tools。

 We just used a different combination of tools to， to build our application， yeah。Yes， yeah， exactly。

 So， if you looked any of these things up， like data validation library。

 data fetch library design system， it would be， yes， this following industry industry standards。😊。

Perfect so again， creating a stack so you've been exposed to many different tools and technologies。

 And again， the entire idea here is that you can mix and match tools。

 And as you become a more seasoned developer you'll begin to get a better sense of what tools are good good to go together what can make a nice stack to work with and and honestly。

 this is one of the more fun parts of developing is learning about these tools trying new things out because again。

 there are a lot of developers also like you who might be working on something like Next yes or they're working on a database and they like you know this is all great。

 but I don't really like this， I want to make my own library or my own framework。

 And so there are many tools。 a lot of these things are just developed like what's in our in our diagram here back here we're developed because subdeveloper out there said that all right the existing tool I have it fits this use case was not that good。

 I'm going to make another one。 That's how react query came out。 in fact， that。😊，Lipper。

 I believe his name is Tanner， maybe Tzor Lindsay something like that。

 He is the one who developed react query， and he is also currently developing a new web framework called10 stackax start。

 which is using a whole bunch of different tools and he is developing it because he is looking at XJS and thinks this can be done better。

 I'm going try to make it better And so he's actually he's the creative react query and so many other frameworks he is spending a lot of his time working on this framework。

 and is' currently in I believe in Alpha And so maybe a few years down the line。

 if this course is taught again， maybe it will be using1 stack start instead of an XJS But again。

 the core concepts are still the same。 even though we might be using entirely different tools。

 all the concepts that we have been developing still apply across all of these tools。😊。

Questions here。Excellent， so with the remaining time。

 we are going to also kind of survey a few other tools。

 so I've mentioned one right angular with with the Excel tech stack and also this10 stack start。

 but there's many web frameworks out there and but I want you to pay attention to actually how even though these are different things that you've probably not heard of。

 there are a lot of similarities between what you are familiar with and maybe these other tools as well。

😡，So again， so far， we have been using react to X yearS， but as we've been talking about。

 there are many other tools and we can replace these tools with other things and still build web applications。

😡，Right，So Angular， for example， is a web framework that I'm sure if you've used it。

 right you've had some some experience。 This actually made by Google。

 So react and react is technically managed by meta。 Next Js and managed by verll。

 Angular is managed by Google originally actually Angular is older。 then react。

 So Angular Js came out you can see in 2010， it's three years older than react。 And it was rewritten。

 So Angular Js became angular， it adopted Typescript and all that stuff in 2016。

 And so Angular is a full framework。 So when I say framework， I'm talking about web framework。

 you know， based on the diagram that it is analogous to next Js， not necessarily just react。

 but next Js， It's a full framework。 It handles everything like routing。😊，Et cetera。

And so just like react， Angular breaks UI into components。

 We use components as our building block of our UI， we build these components by combining HTML。

 CSS and Typescript。😡，There's various syntactic sugar things that are added to augment standard HTML。

 so in angular you have these things called directives where you can have like if statements and for loops within your within your template。

😡，So I have a little link here， just I'll open real quick。

This is not pointing to where I wanted to go。 Let's see if there's a。Control flow。 Yeah。

 there you go that also。I wanted to see an actual， okay。

 maybe this is a better example because it's actual HTMLl in here， right。

 you can see maybe like in react， right， you used list dot map to iterate over items and kind of display a list in Angular。

 You can use an actual for loop using at4， etc cetera。😊，And。

So these directives help us to specify and kind of build up our UIs。Now。

 something that's interesting to note is that angular components are actually defined using classes。

 So in， in react， we use functions， right， to define our components in angular。

 you end up using classes， And there is state management， except instead of calling it a state。

 they call it a signal。 So you have the signals， They very similar idea of the states。😊。

And you can see this is what an example of an angular component might look like。

 So you have a class instead of a function， right， you have some decorator at the top。

 which you probably have heard of right from 301 at component。

 And then we have links to an H T L file and a C S file。 So an angular。

 instead of just having everything in one nice file like a dot T S X file。

 we have three different files that ultimately together make a component。😊。

And so here here is a side by side but what angular would look like on the left hand side and then react on the right hand side and so you can see same thing they do the same thing where you have a counter and you have a button that increments the counter and you display the counter and you can see the difference so this is a separate file we use I think this should say the my state。

 I think that should be renamed。 So if it says my state up there， that should say counter。So， I will。

And of note， right， this would say counter here。Counter。

And then you have a button that updates the state in a very similar way to how you had a set count function。

😡，Questions。All right。So again， different ways of doing it， but ultimately two different。

 entirely different frameworks can do the same thing as you see。😡，Another note here。

 which is interesting is that Angular is a SPAA application by default it does not use SSR。

So that is one optimization that NextCSS has and Angular hasn't， however。

 recently Angular has been in beta and various updates trying to integrate SSR because of how useful it is。

 again for all the reasons we talked about， and so you can see here it is an experimental phase。

 you can see server rendering， all this kind of stuff they're working on。😡，All right。

 let's let's keep going。 So we have a few more。I want to show here。Another one is view。

 If you have heard of view。 So there's actually there's one former student of this class who is messaging me。

s she's with Chris Jordan and study abroad， and she's mentioning that I mean she's using view right now in in her everyday work。

 And so view again is another popular popular framework for building interfaces and this is actually developed by a developing and see here。

 Evan， he's actually the one who made Vt as well。 So again。

 there's all there's all these engineers out there who are developing these things which is pretty cool to know。

 and you can be one of them in the future。 if you if you would like。 So view is open source。 however。

 view is a UI framework or a UI library。 It's more kind of analogous to react rather than an X Js。

 So it's made for building user interfaces。😊，You organize components in a special dot view file and you have everything like your CSS。

 your HTML and your logic altogether。😡，View handle states using something called refs and watch。

 handle side effects so again， like we've been saying， you'll notice that even another framework。

 we have the same type of problems that we need to solve like state management， right side effects。

 all these things。 And there's a special way to do them in each of these frameworks。😊。

Here's an example of what viewcode looks like。 you can see here that we have three different parts again。

 right， completely maybe a foreign way of looking at it where we have a separate script section and then a separate template section。

 which is our UI and then a separate style section like so。😡，Again， though this does the same thing。

 we have a ref which is essentially like our state。

 we have a function where we can do like counter dot value and then increment it and that works and you can see again side by side between react and view what this would look like and you can always feel free to look more closely in this on our slides as well。

😊，There's something called N JS， which I think is fascinating。

I was I was searching the longest time when I was looking at this because I could have sworn that Nux was created by the same people that created N because it sounds exactly the same。

 but no， these are different projects， but since view right is a Ui is just a UI library。

 you have a larger framework that whoends everything else like SSR and like what is what is it routing So you can see here there's Nux Js which is a fully featured framework。

 you can see there's all these docs here like Seo state management views， routing。

 I'm sure is somewhere in here there it is routing right So you can see here that routers it uses it uses its own maybe this might be filebased routing as well。

😊。

![](img/90bf57b5c8402667b807d207a71a4e63_5.png)

![](img/90bf57b5c8402667b807d207a71a4e63_6.png)

Sorry， I know their website is pretty dark， let me see if I can， there we go。

 so you can see that here。So again， though， we have a framework。

 but remember this framework has the same type of things that next has as SSR it as routing。

 even though we're using a completely different framework。

 the core kind of problems that we needed to solve like state management and routing and you for example。

 SEO with serverside rendering all these things are。

 still problems have to be solved in any framework and so we have a potential solution here。

There's one more in the front end side to mentions called Selt， and I believe。

 and I hope I'm not wrong on this。 I believe from what I remember if any of you are related to comp 110 trailhead is built。

 I believe using Selt if I remember correctly。 So traililhead is kind of this learning platform for Python for 110 students it's built with Selt again。

 if I remember correctly S is another UI framework。

 you can see this one was released in 2016 like view and react， it's just a UI framework。

 So it is not necessarily a full web framework the wording here。 probably if I wrote UI library。

 it might been better to use but that's what it does。

Seelth has a very high developer satisfaction rate。

 You can according to our last year's developer survey by Stack Overflow。

 likes 73% developers who wanted， who you ended up using it， wanted to keep using it。

 So it's one of the more popular and loved frameworks in the community。😊，And。

Here's some technical details。 but Selt actually modifies the Dom directly。

 So there's kind of this layer。 If you read in the react reading。

 there's something called the virtual Dom and react has kind of a separate Dom tree that that it performs operations on。

 and then it kind of commits the changes and then changes the Dom to render， for example。

 Selt just modifies it directly。 And it actually ends up leading to slightly better performance。

 it may introduce some problems that as a developer， you have to be aware of。 But remember。

 that's the entire point of of engineering。 there's different ways to solve a problem。

 There's different tradeoffs that people choose。 And so the developers of S decided。

 let's just let's just modify the dom， let's not manage some virtual Dom again。😊。

Trade offs may better performance， but you might introduce some issues in other places， right。

 That's just the nature of development。And also， another design decision with Selt is that there's no such thing as a basically every variable is a state variable。

 So just by defining a variable， if you mutate it， it's just going to rerender。Right directly。

 And so that's， you don't have to have this difference between state variables and regular variables。

 They're just， it's all any change just mutates。Right so here here's some example code separates your three different parts right your HTMLCSS and functionality with Tyscript kind of in a similar way that viewed did。

 So we have style and then main and then we have a script but you'll notice that we don't have any state variable right so we essentially just have a we just have a variable here counter and then when we increment counter。

 we don't use any sort of like creating a steed and then a state mutator function。

 none of that happens， we just use it directly and that is Fels approach。😊，And so again。

 side by side， you can see the same component in selt and in react。😡，All right。Wonderful。

 and then there is something called Selt Ki， which is the full framework that has routing service side rendering。

 everything。 right， So again， like we've been talking about， right， we have react。😊。

And then we have right which is our library， then we have a framework next toS。

 or we have a library view， and then we have the framework next。 We have a。

 you know UI library feltelt and then we have feltelt kitt， which is our full full framework。😡。

As you can click on this， right， there's some details here about St kits。

 There's like a there's an interactive tutorial。 They even have a Discord chat room， I guess， for。

We're answering any questions people have。All right。I ran through that very fast because again。

 with our interest in time， but what I hope that you were able to get out of this particular part is the idea that even though there are so many web frameworks out there。

 There's so many ways to design our UI set up routing all this kind of stuff our frontend of our app。

 there are some key concepts that stick out， which is used across all of them。

 this idea right of composable UI with components， right Angular has this idea of components。

 view does react does， they all have this idea of composing our UI and making UI composable。😡。

State management and kind of re renderndering our UI when some sort of variable changes， right。

 remember， again， back in your first or one of your first assignments。

 which was your pixel art make right UI to manually write all this do manipulation code。

 So whenever someone like pressed a tile， it would change the color and all that would have to be done manually。

 all of these frameworks have some sort of automatic re renderndering when a state changes。

So you can see here some right you stated in next signal in angular Refin view。😊。

Site effects and things like data loading。 So we have use effect in in react， effect in angular。

 and then watch and view， right， So we have the same type of。

We have the same type of problem here with managing side effects。

 and we have different ways of doing it in these different frameworks。

And then architectural concerns， So routing Ss versus MPs versus SSR right that's the reason why I know it was maybe painful to go through that exercise of learning it。

 but it's so important to learn it because it is it helps you really figure out how these frameworks actually work and when you're trying to choose one you can now look at the architecture and be able to say。

 oh， this one has right SSR that's good for SEO， maybe I should use this right that's why it's important to talk about。

😡，And so again， one of the key design goals of this course that we talked about in the beginning is that we want people to be able to gain not only just familiarity with specific tools。

 you all can now make next stepss and use reactact which is great。

 but also learning the fundamentals underneath that so if you were to go into another context working on another project another stack。

 you'll be able to notice these patterns and you'll be able to pick up these new things much more quickly。

😡，All right， any questions before I go over just a few more things to last five more minutes here？

Yeah。对。嗯。😊，Yes， so in that case， right， but in the end。

 we're still kind of our UI is still reacting to some value changing right So even with Selt right。

 if we had a counter， we mutate the variable， our UI does change to reflect it。

 We don't have to kind of manually manually settle it up Selt just kind of takes and says。

 you know what， there's no differentiation， Basically everything is a state。

 And every time you change a value is just going to rerender's that's essentially spelts。

And then backend services right so again， we've used Superbase for everything in the real world。

 you might not use Superbase。 You might use other things。

 and it's important to note that there are so many services out there that and not even you can also just if if you want to set this up on manually to you can do so using a server so again。

 databases there are so many different database providers that we can use we have superbase。

 but there's also other popular ones。 So like neon for example。

 that's an open source Postgres provider and it's a pretty good free tier。

 a lot of people use it for personal projects and it is a Postgres database And so just like how you connect your orM to superbase using a database URL you can connect your drizzle orM to a database in neon with a database URL these are interchangeable things。

😊，There's also something called Planet scale， which is a MysqL instead of a Postgresql。

 Mysql database。 It's a different type of database， but it is a very， very popular one。

 It's extremely performant。 If you're building a really。

 really kind of huge application used by millions of people So like even services like cash app。

 my fitness pal and other things， I think Etsy uses planet scale as their database And there's many others。

 Verll， I think now has their own database。 Prisma has its own database。

 There's so many different database providers out there But it's again。

 important to know that you can use any of them。 and you should look and compare， right。

 what are the tradeoffs between these different databases But ultimately。

 you can still connect to all of them using an OM and your stack these are all interchangeable things again。

😊，And you can also self host your own database。 So if you were in， for example。

 Comp 590 with Chris Jordan or 4023， you actually went in。

 There were some instructions where you use Carolina Cloud apps。

 So Carolina Cloud apps is essentially a server that that UNC manages ITS manages and you could go in and actually spin up your own database inside of UNC server。

 So instead of using like Superbase to manage your server， you actually。😊。

Set up your own database on your UNC server， and then you connect it to it。 So you can。

 if you owned a server or had access to something like cloud apps， you can set up your own database。

 It's called selfhoing， right， This is a term that's used a lot in industry。 The idea that， well。

 I want to just set my own backend up。 I will manage it myself。 And so that's this self hosting。

Idea it may cost some money right to actually set up a server is not necessarily cheap。

 but if you're lucky， for example， if you're a UNC student。

 you get a free server that you can technically access as a student， right？Authentation as well。

 right， so Superb we've used for authentication， you can technically do your own authentication。😡。

Right we kind of touched on this idea of assigning right JWTs。

 right we talked about this symmetric encryption or sorry， this signature signing with， for example。

 right this secret and you used right you generated a signature we had kind of that we had that demo in class of teaser here and we were kind of demonstrating what that would look like right signing and verifying signatures。

 you can do all this manually if you want and then it would actually cost you。😊。

Not really anything because you can do your own authentication。

 but other things such as all these other off providers right if you want sign in with Google。

 sign in with Github， sign in with Microsoft， all these different things sometimes using another provider is helpful to do that。

 And so here are some others that you can always take a look at in your own time right next off Cl there's other ones to like Google I know has one that you could potentially use for your own authentication。

 And so all this does is it keeps track of your users it gives your users some sort of token to identify some user I。

 and then you can use that user's user I placed in cookies to determine who they are。

 So the same type of thing that you can do with superbaseof you can do with any other off provider。😊。

All right， and then I also have here a note on。Realtime is actually trickier because realtime in order for real time to work well。

 it actually needs to really integrate with your database and with other things because you can't just set up your own realtime if you're using like some external database because you might your database needs to essentially notify the real-time service whenever some maybe change happens in a table and so it's harder to set it up。

 you can， though there's other things like socket IO to set up web sockets and realtime you can set up your own real-time server if you're kind of self-hosting everything and that's why Superbase is quite nice because it has a real-time feature integrated into it but that's kind of a note here you can look at this。

 but it depends really on your use case And so there's a lot of research if you do want really good real-time functionality more research might have to be done to deal with that。

😡，And then finally here we have deployment， so we've been using Verll as our cloud deployment platform。

 right， however there's many others。 we kind of talked about this wait within our lecture on Tuesday right like Netlify。

 Gittub pages， there's all these different ways that we can get your app deployed Carolina Cloud apps where you can throw your app into a server and host it that way as well。

 this idea of getting your app actually loaded on the Internet。

Are there any questions with any of the back end， any of these backend things here？😡。

All right everyone， again， you can see here as I mentioned there's so many different tools you can use various tools to make a different site and so if you have any questions on any of these you can let me know otherwise I hope you have a great Thanksgiving break and if you have any questions make sure to come to office hours and we'll help you。



![](img/90bf57b5c8402667b807d207a71a4e63_8.png)