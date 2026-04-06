# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p17-Lecture-17---身份验证与云存储--BV1ToXHBuEhw_p17-

Alright， everyone， is now half past  three。 so we can get started。

 Welcome back to another lecture for Com 4，26， modern web programming。 This is lecture 16。

 So hope you all had a great fall break。 We're going to be continuing building up our tool set in terms of our back end for our applications。

 okay。😊，I'm gonna to get started here with some announcements。 So the first main announcement。

 which I kind of alluded to on the canvas post last night， is that the next assignment has been open。

 This is a05。 It's called Oriole。 It will be do at the end of the month in the end of October。

 and you will be implementing the full backend functionality for a social media app。

 So you will have a full working social media app by the end of the assignment。

 You will be able to have different feeds。 you will be posting profiles can follow other profiles。

 You can like posts。 They'll be signing in， which will be talking about today with authentication。

 And then finally， also uploading images and etc。 You will also learn a very important technique for loading data called infinite scrolling。

 If you notice in an app like Twitter。 you can just keep scrolling forever。

 and data just continues to fill in same with Instagram right in a 0，4 Poex。

 You use the different arrows for next in previous page。😊，But in this case。

 you're going to learn how you can just scroll， and it will basically load infinitely。

 And so that is a very， very common data loading technique。

 And so we'll have the chance to explore that in this assignment。😊，In addition。

 the UI has already been given to use。 so you don't have to worry so much about worrying about the UI。

 You'll mainly be implementing kind of the backend functionality and interacting， for example。

 with the database， etc。 I do recommend as always I always recommend this。 but I will again。

 this time to start this one early。 It is a little bit of a larger assignment。

 not necessarily in the to do's， but just there is a lot of code to make all this work。

 because this is a full it's a much larger application than what you have had to work with in the past to also help with introducing some of the new tools that are used in this assignment。

 there is a short preread。 This is just essentially part of the assignment grade。

 So it's not a separate reading grade。 it's all 95 points out of 100 for the assignment are the actual assignment and then five out of those 100 points are for this prereading。

 So this is going to be this Friday， just to make sure that you are kind of pacing yourself correctly。

 and that you have taken a look at this before。😊，It only like three questions。

 And so all of this has been posted already to the website who should be able to access it there。

Any questions。All right， perfect。 again， also， as I noted in the announcement。

 due to the AW S outage， a lot of different sites， including Can。 I believe gradescope as well。

 We're down at some point yesterday。 And so for that， we extended the reading again one more day。

 So you had， if you lost any time。 you couldn't work on it because， because the websites were down。

 you now had the extra day。 So that is tonight now。 And great work on that and great work on Pocaex。

 already started to look at them。 They're looking really good。

 So we're going to be working on grading that this week。😊，All right。Now， again。

 I think because this is so relevant to what we have been talking about in class。

 I think it to be a good digression to take for a few for a few minutes to kind of talk about what actually went wrong yesterday。

 As you know， many major sites， including Amazon Canvas the one you used Venmo Duolingo， I believe。

 which is kind of funny， I think， Fortnite as well。

 all of these different applications went down for a very long time yesterday。

 due to an outage with AWS， which is stands for Amazon Web services， and it is estimated。

 although it is not currently， they'll have to figure this out， is that there is a massive。

 massive economic impact of this， I believe， also with different airlines， for example， Delta United。

 were also affected by this outage as well。😊，And again。

 you all got an extra day on the reading because of it， too。 And so we。

 I would like to kind of talk a little bit about what actually went wrong here。

 And this relates really well to what we've been talking about。 actually。

 And you then can kind of see how the different things we've been talking about are related to even large scale production systems like AW S okay。

😊，So in the past few lectures， we have been talking about this idea of these backend servers right here。

 So in our applications， this is where our next server functionality is living。

 That's where our As are run。 And then we also have the data server。

 which is storing our database because our database is some process that's running on the network。

 So this is the same type of three tier architecture diagram that we showed in the last few lectures。

 And AWS is an infrastructure tool， in fact， is the largest， I believe。

 by market share that provides this infrastructure for very large scale applications。

 right So AWS is responsible for setting up and maintaining and managing these servers and a lot of different companies rely on AWSs infrastructure to work correctly。

😊，In particular， Amazon has this dynamo DB service， which is kind of their database platform。

 They have multiple。 but this is one of their database platforms that powers a lot of apps。

 And so the data server here might， the database that we're talking about might be one of these AWS dynamo DB databases。

And then there's also E C 2， which is another AWS tool， which helps run API and server functionality。

 So you can kind of see in our diagram here。 This is where these two services correspond to And our data server section and our backend server section。

 So even though we're using different tools in this class， right。

 we're using a superb and Postgres database instead of dynamo DB。

 And we're using verll to host our functionality rather than like E C 2 or something like that。

 It is still analogous。 So the diagram still applies here。😊。

And so remember from our last few lectures that all databases are accessible on the network that allows us to be able to communicate and perform operations on our database。

 In particular， right all databases have some sort of URL。

 So with AWS AWS might have some sort of host name like this。

 where it's like dynamo DB and then dot is like some region。 So in this case。

 US East1 is the Eastho AWS do com。 That's kind of the host of where the database is located。

 you might have some larger， you might have some larger URL， right that this host is a part of。

 but this is part of that URL。 And that allows us to access this database on the network。😊。

And remember also that as we talked about all the way back from lecture1。

 all the way at the beginning of the semester， all of these host names or domain names。

 whether it be Apple dot com， Google do com right， the Com 426 website。 or in this case。

 this Amazon AWS dot com。 These are all these domains。

 But they actually are referring to some I address， some physical address for a server somewhere。

 And that is how we communicate across the network and across the web。

 right So one computer wants to communicate with another。

 it will it'll make a request based on the I P address。😊。

And so if you want to rack your mind and try to remember， remember this。

 Does anyone remember from lecture1， what is responsible for converting this host name to an I address。

 Any， anyone remember a volunteer， yeah。DN S， exactly。 So stands for right domain name system。

 This is what we talked about all the way at the beginning。

 We haven't actually really visited it again since lecture 1。 So yeah， DN S。

 that is what is that is what is responsible for taking some sort of URL like this like this dynamo D B。

 you know， East Amazon AWS dot com website and actually converting it into some I P address on the network。

😊，And it turns out that Amazon maintains their own internal DN S system for converting these dynamo DB URLs into actual I P addresses so that all of the server functionality for all these apps。

 like， for example， Duolingo or canvasva， etc。 can find the database and then perform operations on it。

 just like how we've been talking about。😊，And what actually happened here。

 And what went wrong is that this DNS system is what broke yesterday。

 And so what that meant is that for these host names like something like this。

 that we kind of talked about here， this host name。

 it was not actually getting converted to the correct I address。

 So when these servers were trying to access the database。 the database didn't get deleted。

 it was still there somewhere on the network， but these servers could not find the database。

 And so for example， in canvas， if you're trying to load announcements or load your homepage it would try to look in the database for the information。

 except that it could not find the database anywhere because the I address was invalid that the internal DNS system was actually kind of returning。

 And so ultimately， we severed the connection here between the data server and the backend server。

 And so all of the apps ended up breaking because they were not able to communicate with the。いるベーす。



![](img/875426ea82aa38882fb3021af471f419_1.png)

And you can actually go here to the link。 And this link， if you kind of read maybe on the news。

 you may have seen some， some links to this。 This is the official AW S kind of website for information about this issue。

 This is very dense and hard to read。 But I will kind of point to where this information is so that if you're ever。

 you know， in the future， you might be able to make some connections here， right。



![](img/875426ea82aa38882fb3021af471f419_3.png)

If you scroll down here， you can kind of see， whoops。



![](img/875426ea82aa38882fb3021af471f419_5.png)

Right， this particular note at I believe it was this started at 2 AM Pacific time。

 you can see that we have identified a potential root cause for these errors。

 The issue appears to be related to DNS resolution of the dynamo DBN point。

 All that resolution is talking about resolution is just taking the host name and turning it into an I address。

 So you can see here that just that one small thing that went wrong。

 ended up causing a significant amount of issues。 We rely oftentimes on these systems when we're building these applications。

 but there are people in the back， in this case， AWS that's actually managing all of this infrastructure。

 And when it breaks， then major major outages can happen。 And in fact。

 this was only this is kind of only scoped to the East Coast servers。 So in the US East section。

 West Coast was fine。 but it still caused a lot of issues overall。😊。

And and ultimately then what ended up happening with this is that once they resolved this D N S issue。

 that caused more issues as you know， as you know， as you're developing this happens。

 And so it took a while for the AWS engineers to fix all of these loose ends and for the fix to kind of propagate throughout all the apps。

 That's why canvass only came， I believe back online last night。

 a few minutes before I said that announcement， I was checking that page periodically to see if it would ever come back up。

 So hopefully this is kind of a this might be interesting to you is it kind of relates to what we're talking about pretty well。

 And hopefully through learning some of these things as we have in this class。

 you'll be able to pick up on when something like this happens。

 you might be able to figure out what it actually means in context。😊，Any questions here。Yeah， oh。

 great everyone， yeah。😊，that broke it wasn't like actually parts of the server that people were using specifically the like。

It maybe I'munder like how were they able to fix some of the more like like things over others like United obviously their Yes like how they able to It's like a greater issue not It's a good question it's very possible and I haven't looked into that case in particular。

 I think it's very possible that the initial fix went through and they were able to fix it and then these larger servers that run these particular so these EC2 instances for these certain companies like united or Delta whatever they may have had to have some manual either restart or they may have had to do some fixes for these really really large servers in order to get those working so because this is kind of we had there were multiple issues that happened kind of in succession。

 the DNS issues started it and then once they fixed it。

 they had to go through and manually do a lot of changes to make sure everything was working Yeah good question。

And。Yes it's like what caused so I have not checked thats that's the main that was the main issue that happened and I believe there may have been some more information that was posted for example last night I think you can see that they they had some maybe some investigation I'm sure there'll be more investigation as to what actually broke the DNS system and that'll be what the engineers will have to work on and hopefully then fix so it does not happen again。



![](img/875426ea82aa38882fb3021af471f419_7.png)

![](img/875426ea82aa38882fb3021af471f419_8.png)

Other questions， yeah。对嗯。Yes。嗯哼。😊，那可。This kind of issues， how do you prevent this？Yeah， it's a very。

 it's a very challenging。 It's a very challenging thing， because。

A lot of that mitigation has to come from the provider。

 So whether that is AWS or if you're using Azure， which is Microsoft or one of the others。

 they're often the ones who have to do it。 You could。

 if you wanted to and you have the resources as a company could try and scale to multiple different providers and kind of have things running in different places。

 so that if one goes down， you can use some other instance， and using a different provider。

 The only problem with that again， is like the database。 you'd want to make sure。

 and this gets into more， more advanced things or distributed systems and databases。

 But databases themselves in order to have all the data。

 you could duplicate the data in the databases in different places。 So that if one went offline。

 you'd have access to it。 But again， keeping all of that kind of in sync is something that is a bit of a challenge。

 So that's why even large companies like Netflix and Venmo and even Versll。

 everything went down and they all had to figure out。And， basically wait for AWS to fix it。

 right So it is a little bit of a scary thought that a lot of these things that run our world today are often only relying on kind of these very few number of providers。

 And so if something does go wrong。 For example， I believe there was， it was， I think Cloudflare。

 there was an issue a few years ago。 And， and there's me been issues that have caused you know。

 major disruptions。 And so it's something that the engineers at these places have to kind of always keep。

 keep on their toes to try and prevent。 y。😊，Any other questions？Great， alright。

 so I think this is a bit of a， it's an interesting aside。 And。

 and I think there are a lot of cases like this。 Oftentimes。

 DN S is coincide that a cause for issues。 But there are others as well。

 And so if you ever hear about something to the future。

 I highly recommend looking into it and seeing maybe what what might be going wrong。

 you can even ask if there's online， there might be resources。

 you can even ask you can like paste this change log into AI and ask because it's a good learning experience。

 you get to learn a little bit about how these systems are actually working under the hood when something like this goes wrong and you can get a good explanation。

😊，All right。So now we're going to get started with the content for today。

 and we're going to be expanding what we have been working on with kind of this back end and databases。

Right so we have talked about storing data in kind of in a database and you have worked with a06 with actually interacting with a database using an RM。

 right So database is just a structured collection of data storing information that we've talked about in tables。

 columns and we can have relationship that connect tables together that you'll also have seen now in in the reading。

 like， for example， with states to cities， I believe， like California， for example。

 the California cities that's a relationship between these two pieces of data。

 you'll also see that a lot in Orole， because again。

 we have multiple database tables that are potentially related to each other。😊，And then again。

 as we kind of reapppped already in our， in our aside on the AW S issue， right。

 these database instances are managed by some data server。 right。

 So databases are like a running process that's running on a server。

 and that you can access somewhere on the network。So again。

 last time we saw something like this where we have kind of our client side。

 We have our backend here。 and then we have our data server。

 And all of these pieces are communicating in order to power the functionality for our applications。

 right， So， for example， we said that if， for example， we want to make some database change。

 Our client would make a request to the server。 The server would then interact with the database using the R M。

 So， kind of like。😊，This way here。 And then the O， R M through drizzle will interact with the database。

 And then finally， we get some result back。 And we use APIs， as we talked about last time。

 and as you'll see in the assignment to manage of this data flow。😊，哎。In particular。

 we also talked a little bit about this idea of bass providers or backend as a service。

 And all this means is just some sort of company or some provider。

 right that manages the data server for you。 And so a lot of companies。

 instead of kind of managing their own server and spinning up a database on it。

 they will rely on some other some other service to do it for them。

 This often leads to faster development， meaning because if you're like a solo developer。

 or small team， you don't have to worry about all the infrastructure， managing it， downtime errors。

 etca。 You can just let some other service do it for you。

 And it's also more reliable because there are people at these companies and who managing these services who are actually like their main job。

 their full job is to make sure that these databases are running。

 right So it's not something that you have to really worry about and often makes your app more reliable。

 unless， of course， some crazy thing happens with it like AW。😊，With like the AW S issue， right。

 And so not only do these providers oftentimes help us manage just databases。

 they also can help us manage other things and other features that are very important in our applications。

 For example， authentication， which we're going to be talking about today， file storage。

 also something we're going to be talking about today。 real time updating and more。

 All of this we see as the as we kind of go through this module。😊，We introduced at the end Superbase。

 which is the provider we are going to use。 So Superbase is responsible for kind of keeping our database。

 And so we can then use superbase to access our data。Superbase is great。 It's extremely reliable。

 It has many of the same features as very popular other services like Firebase or AWS。

 It integrates very well as well across different tech stacks。

 So whether you are working in your Typescript web app。

 or maybe you want to make a mobile app too that uses the same data。

 There are all of these tools in all these languages that make this very easy to access your data。

 There's a very generous freeter as well， which helps for this class。

 There's unlimited reads and write。 The only limit that you have is on I believe like actual storage。

 But you will not hit that reasonably unless your app grows really， really large。😊。

Another good thing about this is that because Superbase is open source。

 if we ever decided that we do not want Superbase to manage this stuff。

 we want to actually run our own server。 It's very easy to just essentially replicate what Superbase is doing。

 But instead of using their server， we can use our own。 So it makes it easy。

 if we don't want to pay them later down the road。 We want to just run ourselves。

 we have that ability to do so。 So vendor lock in here is not a problem。😊。

Any questions with any of this with the kind of our suit review from last time。Great， allright。

 So another issue here。 So we've learned about storing data in a database， except there's often many。

 many cases that I'm sure you can think about where we may want specific pieces of data to be locked or protected right。

 so that only specific users are able to actually access that data。😊，For example， in Instagram。

 right， if we want to make a new post ideally， only the user should be able to make a post for themselves。

 right， I shouldn't be able to go and make a post for any of you or vice versa。

 Maybe if you're thinking about a bank right， you wouldn't want just anybody to be able to access your balance。

 only you should be able to access your balance。 And so it's important to be able to essentially identify a user and to verify that that user is actually who we say that they are。

 And so that's the entire point of authentication。Right， so there we go。

 We enable this behavior with some sort of authentication system。

 When we talk about this terminology of authentication， all we're really saying here。

 right in very simple terms of what you're used to with many apps。

 Aation is just this idea that users are able to log in to your account。

 create a new account and sign out， etc cetera。 right， that verifies that that is their own。

 I guess that is themselves。😊，So when you're logged in。

 the idea that users should be able to manipulate data that pertains to them。 However。

 when they're logged out， then they should not have any access to that data。

 So whether that is writing data or also， for example， accessing in any form。

 So reading data as well。Right。Now。When users log in。

 they often have to provide right some sort of username and password。

 That is kind of the standard login method that we have had for a very long time。 However。

 there are even more ways that users can't authenticate。

 I'm sure you all have seen right the Google sign in button where you can just press sign in with Google。

 and it links your Google account and there you go， you're signed in。 Also。

 if you use any of the kind of UNC related websites， Connect Carolina， C X， etc cetera。

 you will use this UNC， Onion sign in where it'll redirect you。 It'll ask you to sign in with UNC。

 And then bring you back to the app And then you are signed in at that point。

 So all of that set up is is is there。 And typically， we call these methods。😊，Of authentication。

 we often call these authentication providers。 So Google could be a provider right。

 where Google is providing us a way to authenticate with our apps。 U NC could be one as well， E cea。

 And standard email and password also works very well。

 And then you don't have to worry about connecting with any external system。😊，Any questions so far。

All right。So now the question is， how does authentication actually work。

 There are two main there are two main opposing methods or types of ways that we can implement authentication in our apps。

 We have this idea of session based authentication。

 And then we also have this idea of token based authentication。

 We're going to kind of talk about what each of these are at a very high level。

 and then we'll go through kind of some examples to explain how this works under the hood， right。😊。

So the first one again is this session based authentication。 And with session based authentication。

 what we're saying is that whenever a user logs in。

 we are going to create a new session for that user。😊，And save it to the database。

 So this session is just referring to saying that kind of the time period that a user is。

 is logged in， right， for example， when you say like a gaming session Right when you're ever sitting playing a game。

 it's kind of the same idea。 Session is just a period of time。 you're using something。

 And so the idea here is that you essentially have your database。 Keep track of a table。

 So you have a table。Oops， I， I'm running the space here。 There we go。

 You have a table that's called like maybe sessions。And then every time a new user will。Sign in。

 you create a new row for a session。 And it has some sort of I。 So let's just I'll just say Id。

 And maybe this is just me， my name saying that I am the one who is signed in there。

 And so the idea then is that this unique I is going to reflect me being signed in with this app。

 And then I'm going to take this I。 And this I will be given to kind of the client the client's browser。

 And it will be stored in this place called cookies。 So you probably heard of cookies。

 But cookies is just kind of this data store。 It's a key value store in your in your browser that is associated with a specific website。

 So we're just taking this I and restoring it in our browser。😊，For later use。

And then what happens is every time that the user performs some action。

 the request that is made to the server will contain this cookie。

 So it will contain this session I D and the database and the server that you have developed。

 Is just going to check to see， does this session。 Is it valid。 Does it still exist in the database。

 So go to the database check if there is a session with that I D。

 make sure that it is still valid and then it will let you。

 itll let you proceed and maybe give you some sort of data， etc。😊，Yep。Now。

 the main problem with this particular approach and the reason why， So in this class， what we。

 what we will be implementing is not using this type of approach。 The main， the main problems here。

Oops， is that the database has to store a table for sessions。

 right So every single time that we want to perform any operation that we want to essentially keep as protected or maybe only a specific user is supposed to access it。

 for example， checking your bank balance。 every single time our backend is going to have to check the database to see does a session exist if it exists。

 allows it to proceed if not we're going to like throw an error and say you're not allowed to do that。

 And so that can lead， if you're having thousands of users at once that are trying to perform all these operations。

 and every single time you need to check the database to see if the session is valid or not。

 that can lead to some sort of issues down the road latency issues because you're having to essentially perform these read operations on the database every single time to see if if a user is successfully logged in。

 This is also particularly a problem。With kind of distributed databases。

 something that we haven't talked about。 But there are many issues that can arise from this particular approach。

 It's not bad at all。 And a lot of apps use it。 But these are kind of the problems。

That we that we face with it。 So this is kind of a very high level overview because we're not going to using this method。

 The main thing to note here is that with session based authentication。

 there is a database table keeping track of who's logged in at any given time。 And every single time。

 we want to perform some sort of operation on our database。

 we will check to see if that session is still valid。😊，Are there any questions so far here， yeah。

D demand repeat。你大对。Good question。 Actually， we， we do。

 So let me actually think that because there is not a diagram for this one。 I'm gonna draw it out。

 I think that'll be helpful。 So you can imagine that we have kind of the client side。😊。

The backend server and then our database so。This is our database here。

This is like our vercell next backend。And then this is our client side。 Okay。

 So what happens when we first sign in to this， to this type of app， we're using session based off。

 we will make some sort of sign in request。 So there'll be some sort of request to sign in。

 So I'll kind of mark that here。Ohoops。Right， so sign in。

And then what's going to happen is in our next back， we're going to create a new session row。

 So we're going to add a new session。😊，Add a new session。To a session table。

Like so so somewhere in our database， there is a table， so in here。There's a table called Session。

Like that。 And I apologize for the for the handwriting here。 this pen is acting a little bit。

s there's a bit of a lag on it。 So I apologize。 And so here， whenever we create a new session。

 whenever we're signing in， we'll add a new row to this table。 So we'll add a row。

 let's just give this session I D1 and we'll say that the user is me right So I've signed in with myself。

 maybe somewhere in this check， I need to make sure that the email and password is valid， etc。

And then finally。This I D here， this one， this session I D will be stored in the client size cookies。

 So we will get some sort of result。All the way back that in the cookies will kind of store this。

We'll store this session。 I D of one。So that's the first step。 This is just signing in。

 So the entire point of signing in is we're just creating a session。

 saying that this user is now signed in and we're going to give that session I D to the client so that we're basically saying that this is the current login that you are this is the current session that you're in。

😊，Then from here， let's say， so this is step one。 does this kind of is， does this make sense。

 perfectf。 So this is kind of， I think a diagram here would have been helpful。 So again， idea。

 when we first sign in， we just get this particular session I D and it's stored in our browser。

And then after that， so I'm going to kind of erase these arrows。

So that I can show the next step so that there's space。 So we'll just。Whatops。There we go。Graace。

 all of。These things。As well as I can。I are very small。 Okay， there we go。 This is good enough。

 So that is step 1 signing in。 Now， the second step is。

 let's say I want to perform some operation to say， see my bank account balance， right。

 So I'm going to make a request for that。😊，So I'm asking now maybe some API request。

 So we're saying get balance。 So API。Balance。And along with this request。

 I'm going to pass along my session， I D。So this particular session I D that's stored in my browser。

 This one is going to be passed along with this particular request here。

And so then what's going to happen is the server here needs to see that， okay。

 in order for this particular person to access this balance， are they logged in。

 Are they who we say that they are。 So then the server will need to do a check。

And query the database。 This is the piece that is the expensive part where we every single time we need to check for the database。

 We're going to ask the database， I there， right， Is there a session with the I D1。

 And is that person who we say they are。 So maybe along with this。

 I'm saying that I want to check the balance for， you know， A Jay's account。

 And I'm checking the session， It says that I'm signed in right now， And and I'm signed in as a J。

 Once we confirm that this particular thing is true and that a session is existing。

 we will then go ahead and actually check the balance。Get the balance back。

 so maybe we this is check balance。We get some value back， right？

 Let's say that I only have $2 to my name。 and that $2 will then eventually make it back。

To the client side for some， maybe for some UI or something。So again。

 the idea here is just that we have to do。 and this is the key thing with this session based approach and what is kind of whoops what is mentioned here。

Is that we need to perform this particular check。Right so you can see here that every single time a user logs in。

 we change this table and also every single request we have to check。

The session table to see if the user is successfully logged in。

 So that requires us going to the database， asking for the data coming back， right。

 all this over the network。 So it takes some time to do。Does that sense？All right。

 Any questions on this particular。Approach here。第二。对嗯哼。

There are some benefits of having there are some benefits of having the sessionbased approach that are not really mentioned here。

 one of which is you can store because you have a database table that stores the session。

 You can store more information about the session。 So if you want more specific things about maybe data for while that user is only is logged in or you want to keep track of when a user like signs in and signs out all of that is available in a database table。

 So it makes it very nice to check。 if we didn't have a database table Then it would be kind of we wouldn't be able to store this extra data。

 And so there's some apps where that is more important。 Then， for example。

 the latency issues that you might get。 And so then they would use a session based approach。 Yeah。

 great question。😊，Any other questions here？All right， perfect。So again。

 the key thing here that you just want to make sure is， and， when you see the other example。

 I think there the other type of authentication， you'll be able to compare the fact that we don't ever have to actually ask the database every single time for some sort of check to make sure that the user assigned it。

 right， That's really the only issue here。Allright。Every if I clear this particular diagram。Great。

 okay。So the other type of authentication， which is actually the one that we will be using in this class。

 the one that Superbase uses and also other sites like the CS SX， for example。

 if you all either workeded on that or have used it， these all use JWT based authentication。😊。

The idea here is that instead of using sections which are stored into database to keep track of whether a user is signed in or not。

 we are instead going to implement off using what leadersers called JWT tokens。

 Or this is kind of a this in itself。 JWT stands for Json Web tokens。

And so maybe just saying JWT is fine because otherwise you might be， saying Json Web tokens， tokens。

 But this is， it's used in it's said in different ways， right。

 But JWT is essentially the acronym that we use to describe these things called tokens。😊，And。

All tokens are in， in this case， JWTs， they are a secure way of sharing information kind of between clients and server using some sort of Json format。

 which we'll see in a little bit。JWT tokens or these particular tokens are made up of three parts。

 There are three parts in this token。One is a header。

All the header is saying is just describing what type of token it is and what maybe more information on that part after。

 But what kind of different algorithm maybe this token is using。 We'll talk about that in a bit。

And then there's a payload section， the actual data that is stored in the token。

 This might be information about the user， for example。 So if I'm signing in as myself。

 maybe my token will say that this is the information about the user that's currently signed in。

 So that would be put here in the payload。And then the most important part here is that there is a signature that is also part of this token。

The signature verifies that the token has essentially not been forged by anybody else。

 So the signature is signed by the server， when a user signs in。

 which is just verifying it's saying that I， the server know that， for example， any user signed in。

 And when they come back to make another request。 I can look at the signature and say if。

 if I signed it， that means that they're good to go， I already check them， they're good。 If not。

 then they either maybe forged this signature or it was a invalid login and they would be denied access you can kind of think of this and we'll actually will have a in-person example here in a moment where you can kind of see this actually work with kind of some roleplay。

 But you are essentially the person， if the server is just maybe giving like free access passes。

 And then whenever you know a person comes back with access pass， look at it and say。

 did I signed this If so， then you're good to go。 And that's kind of the idea here of these tokens。😊。

And so the main difference and as you'll see in a moment of how this works is that with this type of authentication。

 the server never ends up storing kind of data about sessions。

 There are no database table that we have to query。 Everything is done using just this of this token。

 which we'll see here in a moment。But ultimately， this just makes this type of authentication more scalable。

 It also reduces kind of the load on databases。 You don't have thousands of database requests that are dedicated to just checking session data。

😊，So this one conveniently， I do have a diagram for。 And this might be a little bit more helpful。

 So you can see here， I have my client side。 I've added a little section for my cookies there。

 So it's easier to see。 And then on the right hand side， I have my server。

 My data server here that is and actually， I believe the way that this diagram is laid out as a kind of condensed these things you can ignore the fact that there's a database here。

 because the database， we're not actually going to be talking to。

 But we have some sort of server code。😊，So what happens is is that our client will make some sort of authentication request to the server。

 So this could either be our server。 It could be Superbase the server。

 which is why here we have data server written。So we make some sort of。

 And whenever we say authentication request， this is just me saying that I like click a sign in button or a sign up button。

 That's all I'm， I'm trying to just authenticate myself。

And what will happen is the server here will generate a token that is based off of me as the user。

Right，This token is cryptographically。 It's signed by the server code。

 So what this is saying is the server is verifying that I have， I see that you're trying to sign in。

 right， I know that your， for example， maybe I check your email password。 You're good to go。

 I will sign off on the fact that you have authenticated。 and I'll take that signature。

 I'll put it in the token。 And then this token is then going to be placed in the cookies in the user's browser。

😊，So you can see this particular flow here。And then our cookie is placed in this in the client。

 right， So this cookie， remember， contains a signature。

 The signature is the signature created by the server that's just verifying。

 saying that this is this user。 I it like I am verifying that this user is good。

 They're authenticated。 I'm signing it。 I'm signing them off。😊，OK。😊，And then what happens。

 just like kind of before。Whenever then we make some sort of request。😡，To the server。

 let's say to check for some bank information， something like that or a balance。

 We will just take this particular token and send it back to the server。

 So this is the same the token that the server sign for us。

 We're just going to give it back to the server and the server can then check and see， did did I。

 the server actually signed this token。 right If I did。

 it means that this person is correctly authenticated。 If I did not sign it。

 then it means that this person either forged some sort of token or is trying to gain unauthorized access。

 And so we will not give them the data they request so if the token is authentic and it's good。

 it was made by the server， we continue on with our request otherwise an error is shown like so。

Questions so far。All right， I'm going to show now as part of this particular arrangement this diagram how this signing works so you can follow along on a high level。

 I know that people have different levels of maybe experience based on classes they've taken in security so there's no there's no if you haven't taken any class like that。

 don't worry about it'm trying to do as simple as possible I'll also know that these details are not something that you need to stress about for the midterm I wrote it as well at the end。

 but I think it's important to talk about because this class is one of those that really relates to all of the different classes that you could take in the major and this is just another example of a class of courses that that 426 is related to。

So let's， let's get started with this kind of here。 So again。

 we said that JWT is made up of three parts， right， You have the header。 You have the payload。

 and then you have the signature。 These are three parts in this token。

Right the first thing here is the server will assign some sort of payload。

 So this is actual data that's stored inside of this token。 This could be， for example。

 a user I D or a user name or some information about the user so that。It's stored。

 And whenever we get this token back， we know that this is the user who's making the request。

 So it's good to have this information here。😊，看。😊，And then after this。

 the signature or of the server will produce some sort of signature for this token to verify that the server checked off and knows that this person is legitimate。

 and that after the fact， we can just look at the signature to determine whether or not this user is authentic。

And so how this signature actually goes about or how the server actually goes about producing this particular signature。

 is there some algorithm。 So if you've taken a cryptography fast， you may have heard of this。

 or if you've taken some other class。 right There is this idea of this message authentication code algorithm。

 there's various different ways of doing this and but the kind of idea here is that we have some sort of function。

 And we we pass in a message or the payload into this function and out will produce a signature。 now。

 the difference here is that in order to make sure that this signature is essentially unique to the server。

 So only this server can produce this particular signature that way no one else can forge it。

 This particular algorithm or this particular function also takes in some sort of secret key。

 So this key is usually some 256 B string。 And it is used to to create new signature。😊。

Based on any input message。 So the idea is that every server that is running authentication。

 every server will have some different secret key associated with a server。

 which means that then they all have some unique function where when you pass in the message。

 you'll get a signature out。 And so that way， if I， for example， I'm trying to sign in on Google。

 I sign in successfully。 But then I take my token and try to give it to Apple dot com。

 It's not going to work because they have different functions with a different secret key。 right。

 So that's kind of the。😊，That's standard of the idea there as to why this is unique to different applications。

The final token will then contain both the message。

 which is the payload and the signature all attached in there。So what this might look like。

Something like this， right， Our very generic token has a payload and a signature。

But in no more concrete terminology。You might have something like this where you have payload。

 You have my user。 This is user Oj。 And then we also have a signature。

And the signature was created based off of this， based off of this payload using this particular cryptographic tool。

喂。Questions so far with this。Yeah， yeah， yeah。keyword like does is a key not the goal part about the key good question。

 Yes， so the， the key is only known by the server。 The reason why is because if this particular key。

 it needs to be secret， if this key was public， then anybody could create signatures like anyone could forge signatures。

 that would make our authentication invalid， right， So if we have like a server here。

Which is giving is doing our authentication。And let's say we have some other device here。

 and then we have some malicious user。 if this， if the key here is also shared by like some malicious user。

 this malicious user could create the exact same signature and essentially pretend to be to be the server right So because these keys are the same the function ultimately here。

 this， in this case， Hm K， that is the same。 And so for the same M， we would get the same signature。

 and therefore somebody could get them like get themselves in to the into our app and have access to our data。

😊，Is that kind of， okay， perfect yep。See yeah， the key is secret， very important here。All right。

And so again， the idea of this， we already kind of talked about this step， just showing it again。

 This is what's happening in this particular like loop arrow here， right。

 So we are taking our secret key that we have。 We're taking some sort of payload。

 which is the user who's trying to who's trying to authenticate。

 And we're running this all through this function。 and we get some signature back。

 and all of these pieces are combined into this token in place here。😊，The idea， then。

Is that you can see here， the token contains our message and our signature。

And then on subsequent requests， for example， I'm trying to get some sort of bank data again。

 I will pass this token back to the server。And now a server has to verify that。

 is the person who's making this request actually authenticated。

And the way that they'll do that is it'll just take。Incoming token。

Which contains both the payload and the signature， right， So in this case， I have。

 I've kind of marked this here as M prime and S prime to denote that these are like the new token that's coming in。

 There's a message in the signature in this token that we can see。😊。

If we run this particular function again on this new message that is incoming。

And it computes to the signature that also is incoming。 right。

 Then we know that the server was the one that signed the token。 We know that because， again。

 this particular function right here with this Hmac K and this secret key is only known to the server。

 So the only way that we， if we take the same message and we get the same signature out。

 if all these things match， then we know that we that the user was authenticated using our servers algorithm to do so。

The entire idea here behind this is that we can use math essentially。

 to verify whether a user is signed in。 We don't need to query a database。

 and we don't need to worry about managing sessions。All right。Any questions here so far。Yeah。

Or is it anything signature forever？Good question。 It is unique to every user。

 The reason why is because usually the user data is passed in is M。

 So the signature that we get out will be unique。 Yep， very good question。😊，All right。

I know that that's a lot。 I know no one expected math or cryptography in this class。

 but this is ultimately what is powering all of the security and the authentication behind the applications that you use every day。

And so again， this is our same diagram that we had before。

And so I think to make this a little bit more concrete。

 we're going to have an in class demonstration。 And I'm going to cold call my two of my Ts down here。



![](img/875426ea82aa38882fb3021af471f419_10.png)