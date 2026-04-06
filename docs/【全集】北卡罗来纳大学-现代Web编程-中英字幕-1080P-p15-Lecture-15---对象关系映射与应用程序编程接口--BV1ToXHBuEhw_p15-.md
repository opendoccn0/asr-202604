# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p15-Lecture-15---对象关系映射与应用程序编程接口--BV1ToXHBuEhw_p15-

All right， everyone， it is now half past three。 so we can get started。

 Welcome back to another lecture for 426 modern web programming。 This is lecture 15。

 So hope you all had a great weekend。 we're going to get started with some announcements like like usual So you all probably saw my message last night。

 So a0，4 Po X was extended two more days。 So that allows you all to be able to ask more questions office hours if you need it。

 And also I know there's a lot of things that are happening Monday。

 Tuesday of this week in terms of midterms for other classes and assignments。

 So I wanted to give the extra time。 So in total， though， with that extra time。

 the assignment should have been open for just under two weeks。 So hopefully that should be helpful。

 And then also the reading reading 6， which is talking about some of the things that will actually kind of be discussing in class today。

 that is due on Wednesday。 And I remember， officially， it's due at Sunday at the end of break。

 You have extra time to work on it， but also。😊，That has been open and for around for about six to seven days。

 so a week。 So hopefully， you know if you have some time in the next few days， you can submit it。

 so you have nothing to do over break。 Allright in addition。

 for those of you who went to hack and see over the weekend。

 amazing work there were amazing projects there from a lot of different people。

 I believe some of which were in this class， I was unable to kind of compile the list。

 But if I have it for next week， a list of the different projects， I'll definitely shout you out。

 And in addition， though who I can shout out。 So thank you very much to a few of your classmates actually helped run the event on the kind of as part of the leadership of hack and see。

 you all did an amazing job。 So big congratulations。

 it's a very big accomplishment to be able to host such a large event student run here on campus。

 So terrific， terrific job there。 All right。😊，With that being said。

 we can get started with the content for today。 So again。

 as a little bit of a recap from last Thursday when we， when we last met。

 we introduced this idea of databases， particularly relational databases which are used to essentially store information that store information for our。

 for our project。😊，In addition， we kind of left off by talking about this idea that this database where it stores our data in tables。

 and we can perform different operations on this database。

 such as reading data out of it and also modifying data。 We typically abbreviate this as crud。

 So crud operations creating new entries in a table， reading items in a table。

 updating existing items and also deleting items。 So you can see that this is the relationship that we're going to be working towards in as we continue building up our tool set in this class and go toward future assignments。

 where your application will be able to interact with the database so that data can be stored long term and you can access it。

 for example， on different devices and share data between different users etc。

 One other thing that we mentioned last time， although very， very briefly。

 we we didn't really get too much into it。 was this idea of SQL。 So SQL its。😊。

Abbreviated right S QL stands for structured query language。 SQL is a what we call a little language。

 So a little language is just any programming language that is kind of made for just one very narrow specific purpose。

 unlike Python or C or jascript where you can do many things with it。

 these little language is typically have only one task。 In this case， SQLs。

 one task is to be able to interact with a database。 So you can see here。

 I have an example of a SQL script。 And of course， in this class and something we're going to be working to。

 We're not going to be teaching pure SQL because that is something that you might learn in a databases class。

 And it's also there's a lot of different considerations there that that you end up working with。

 although it's helpful to know what SQL can do So for example， this this is a sample SQL script。

 So the idea is that you'd write some SQL， which would be text like so。

 and then you give it to a database and it。😊，Perform some operation on that database in particular。

 what this particular snippet does is we are selecting three columns from a song table。

 So you can imagine that we'd have some sort of song table like so。

 And you'd have maybe three columns， single I title and duration。

 And we are just selecting those three columns。 And we're also applying a filter here。

 So we're saying maybe we duration is greater than 20， not sure maybe this 20 minutes。

 I don't know if there's many songs that are 20 minutes long。

 but this would give us back then the three columns containing the songs that have a duration of greater than 20。

 say，20 minutes。 So the idea of this， as you can see that SQL can be used for filtering data。

 selecting specific pieces of information that we need。

 And we can do this across many different tables。 You also not shown here。

 can have the ability using SQL to。😊，Or insert new rows， update existing rows。

 All of those cru operations can be performed using SQL scripts。Right， any。

 any questions so far with kind of our high level idea of databases， crowd operations and SQL here。

Great， okay， again， the point is， I'm not asking you to learn what this is saying。

 This is just an example of one of many potential SQL scripts that you can have。

 But I want you to kind of pay attention to the fact that this is right。

 kind of like a programming language script。 It is written out as textbased。

 So this is a text snippet that we've passed to our database。😊，诶。And of course， this。

 this presents us a problem when the context of working in our projects。

 right So SQL is a language dedicated to just interacting with databases。

 right except as I mentioned in the previous slide。

 right these SQL scripts are just its just text right。

 It's just a string And so you can imagine that from， you know。

 let's say that we're trying to interact with a database from within our Tscript project if we want to interact with a database。

 we would have to run a SQL script on that database。 And essentially。

 we would have to pass in just a raw SQL string in order for that operation to happen something very vaguely pseudocode like right。

 might be Db dot execute。😊，And then you have some string， like select。All from some table， right。

 So you can kind of see here that our， what the actual what our operation we're doing on our database is。

 this is literally just a raw string。 There is no benefits of things like syntax checking or。

 you know， making sure that your statements are valid。 none of that。

 because it's literally just a string in this case。 And so we lose that。

 kind of lose that functionality and that help as a developer there。😊。

And then another thing that's important to note here， and。

 you'll actually have a chance to see this in the reading， because in the reading。

 there's an example of this where if you run a SQL script on a database， Well。

 what you also get out is just a string format of the items in your database。

 So you literally get a string back that might look kind of formatted nicely like a table that has a few rows in it or maybe has one row。

 But that ultimately is just a string。 And so if we wanted to do something then with this data in our typescript projects。

 we might have some issues because we then have to read this string， manually parse it。

 get the right information out， etc cetera， which can be a challenging process to do on its own。😊，嗯。

So again， kind of visualized here can see that from our project with just pure SQL。

 we would be providing along a string， and I kind of should have maybe put quotations around this to further prove。

 right， That's a string。 This gets sent to our database。

 And then the database will respond back with also some string of some data So， for example。

 one thing that I might actually show here real quick， which I will do is。😊。

Because I don't have it on the slide， but I want you to also see it。Is here。

So if you do see the actual reading， I have an example of what this string output might look like。

 right， So you can see that from a SQL database， you would get just a a string with a bunch of formatting that shows your data。

 right， This is not in any format that's easy for us as a typescript developer to use。



![](img/fb350d433c5df2f92083dc38c0d5ed41_1.png)

Okay。😊。

![](img/fb350d433c5df2f92083dc38c0d5ed41_3.png)

Any questions so far with this？Right， so again， the entire idea here is that we want to be able to use our database to store information。

 but we want to be able to do it in a way that's easy for us to do as a TypeSscript developer so that we're not kind of forced to work with and parse a bunch of raw strings out。

We need a tool then in order to be able to interact with a database from within our Typescript project so that it feels native to the programming language that we're using。

 In this case， Typescript， except this class of tools also exist for other programming languages as well。

 because maybe from if you're working on， for example， an Ios app。

 which uses the Swift programming language， you might also need some tool to be able to interact with a database。

 right So even though we are building web applications and Typescript。

 this particular problem is applicable very widely to other types of applications as well。😊。

And so this is where we introduce a special class of tools called an OM OM。 and again。

 I apologize throughout the last few weeks， there's been a lot of three letter acronyms for some reason。

 I think it computer scientists， we really like it， but object relational Maper is the official name。

 except most people just call it by OM。 So if you hear OM。

 that is the classification of tools that we're talking about， and all OMs are。

 they are tools that allow us to interact with the database。

 but kind of within the native context of our programming language。

 So what that means is instead of having to write pure， for example， just SQL scripts。

 which are in a text format， we can actually just call functions likeand like regular functions that we would in Tpescript and that would help us to perform these same operations。

😊，So ultimately， O RMs are the bridge between the applications that we develop in our programming language of choice like Typescript and the SQL database on the other side that we're ultimately using to store data in。

And so the key point here and the main functionality of an OM is that it helps us to convert between what we're doing in a TypeSscriptt project and what maybe a SQL database expects in one direction and then in the other direction。

 you know our database gives us back some stringified table of our data。 Well， we want to work with。

 for example， objects in our TypeSscript programming language。

 and so the OM will automatically do that conversion for us。😡，So again。

 our this is kind of our approach with just SQL， where you have a string going in。

 that's our SQL script and a string coming out， which is some data back or some result from our database。

😡，And then with an OM， you essentially are just calling Typescript functions and you receive back Typescript objects right So as a developer。

 the only thing you really have to worry about are these two pieces。

 calling the correct functions to interact with our database and then also handling the Typescript objects that we get back from the database。

 The OM is responsible for all of this stuff。 So this is stuff that you do not have to do manually。

 the O RM does， which is taking your Typescript functions， converting it into SQL。

 and then taking that raw text from the database and actually converting it into nice objects that you can use in your programming language。

😊，Are there any questions so far， we're going to see a more concrete example in a moment。Al right。

So OMs are a very， very powerful tool。 And no matter when what type of application you are building。

 whether it's a web app， whether it's a mobile app， you will often。

 if you want to interact with some database， you often will encounter or end up using some sort of O RM to make this process easier。

In this class， we are going to be using a R R M called drizzle。

 So dizzle is an extremely popular R RM。 It's written in Typescript。

 and it's for the Typescript ecosystem。 so the idea is that it allows us， again。

 to interact with a database from our Typescript projects very easily。

 We can just call Typescript functions and get back Typescript objects using drizzle。😊，Drizzle is a。

 it's again very popular。 There's over 30000 stars on GitHub' it's been up and coming over the last few years and there's been a lot of development going into it。

 The reason why we're using drizzle in this class is it's one very performant。

 so it's extremely extremely fast it does the conversions back and forth in a very efficient way and also it's very easy to use the APIs and the documentation are are pretty clear and that makes it very nice for us to use。

Now， if any of you have kind of done anything with web development before。

 you may have heard of Prisma， which is another orM。 The main difference though here。

 And this is just for those who are interested because if you look online for a type orM。

 you'll hear these two names And the question often comes up is which one should I choose right So in this class and you can use this logic kind of even no matter what type of applications you're building as you're choosing what tools to use but Prisma uses a more proprietary way to have their own Prisma files that you have to manage here with drizzle。

 everything is in Typescript。 So it's the learning curve。

 especially if for a class like this is pretty nice。

And so we'll go here to the website for drizzle so you can see it and you'll see that this is the homep page once you get there。

 you can see it says orM， right That's what we're talking about。

 you can see that it's for jascript and Typescript and there's a lot of details in here that are pretty nice you can see performance is extremely good In fact。

 here they have a comparison between drizzle and and it's some competitor。

 you can also another thing that's very useful to know here， is that even though in this class。

 we are using a PostgressQL database， there are many different flavors of databases out there as you can see。

 for example， my SQL SQL light right So OMs can connect to multiple different types of databases。

 So this is it's a wide umbrella。 So no matter what you're using if you're in another project using another type of database。

 well， you can still use this class of tools as an OM。😊，And then in addition。

 I think there might be some details here， maybe in the documentation section， right。

 you can see that I am in order to essentially perform operations such as selecting all of the rows from the country's table。

 You do that using Typescript functions right， You have a Db object。

 and then you have dot select which selects columns dot from it's a certain database table。

 which makes a very， very nice very， very nice to use。😊。

Trying to see here if there's another another example， but ultimately。You do not then have to write。

Pure SQL in a string， right， You can use actual Tyscript functions。

 There are really nice features as well because we're using Typescript。

 which is a statically typed language。 right， We have type type annotations for all these things。

 So this particular a query here， If you run this， you'll get a result。

 that is a Tyscript object and you know what that type actually is。

 you get to see what are the fields， you know， what are the different properties， et cetera。

 What are the data types associated， So this is really， really nice。

 If you were just using a pure SQL string， Like， for example， up here。

 you would just get back a string， And you would have to be。

 you would have to be responsible for figuring out what that string actually represents。

 But using an OM and a tool like drizzle， This is all nicely typed。

 And so we take advantage of Typescripts type type system very， very nicely。😊，Any questions so far？

So if you have not already started the reading reading 6 reading 6 does help。

 and also let me jump to the slide that we were on here。 there we go。 So in R06。

 you are probably learning about drizzle， you' had the chance maybe to play around with it a little bit calling these functions。

 So the point of the reading is just to get you a bit familiar and just practice using these different functions that exist in drizzle because again。

 using these type of tools a lot of a lot of ways the best way to to kind of get more familiar with it is to practice and not just reading reading the documentation but actually using it。

 and so this particular reading， there's a section where you're just going through these challenges like it'll ask you maybe grab like if you have a table of cities。

 grab the city of California from the database， etc。

 So it's just interacting with the database using drizzle。

And this is going to be a tool that we will be using throughout the rest of the class to build much larger and more feature rich applications。

对人。Questions so far。All right。So again， just this is a little bit of a reminder from last time。

 I know there was a lot in last lecture with databases。 So you know。

 we're trying to pick pick different pieces from there as we know as we go along。

 but I do want you to remember right that just like regular servers databases are hosted on some server somewhere on the network right databases are accessible on the network。

 which is how applications are able to interact with them。Remember that in on Thursday。

 kind of mentioned this idea of this database URL， which you can see here in this string。

 the database URL is just the way that we are able to connect to a database on the network somewhere。

 And so it typically has and I believe that this is still， I copied this slightly incorrectly。

 So this QL is not supposed to be in there。 but it would look something like this。

 So we have Postgres。 and then we have the username and password for our database。

 and then where the database is located， which is this host and port， it's an IP address。

 and then the name of the database。 So using this URL。

 we're able to connect to the database and then perform operations on it。😊。

And so when we're using an OM like drizzle drizzle needs to connect to the database so that it can perform the operations that we request of it。

 and so you can see that actually with drizzle just one line of code here。

 DB equals drizzle and then we pass in the database URL。

 this is enough to get started to have a reference to our database for us to perform operations on and so you can even see in the in reading 6。

 you will have the ability to see this where you take a database URL pass it into drizzle and then from there you can perform different operations。

哎。Questions so far。Great， so really， all this is， again， this is just showing you that， well。

 we have drizzle here。 We need we need to be able to connect to the database somehow。

 And so to do that， we give it the database URL so that it's able to perform these operations。😊。

All right。There is a very big problem with this， though。 And this is kind of hidden。

 maybe in this diagram， something that ends up actually being an extremely。

 extremely severe critical issue with our setup And so what I would like you to do。

 This is also the attendance check for today is to and we we'll give more than two minutes。

 We'll give around five minutes。 I want you to really think about where there might be an issue here So we'll start off with two minutes。

 And then I'm going to kind of give a hint as to what you should be looking at。

 I just want you to kind of I want you to really think about this deeply as to where this could be a critical issue with this particular diagram。

 I'm going start you off with very little to work with for one to two minutes。

 Then I will then I'll kind of mention what you maybe should be thinking about and then we'll give another three minutes。

 and then we will come back together and discuss。All right， so again， here the hint。

 I want you to think about I want you to think about the security of this particular arrangement and what security implications might come out with with our diagram kind of set up this way。

 So we' we'll give another two minutes to continue to think about this。

 but I will provide the secret word now， which will be maple all caps。Like so。All right， everyone。

 So I think it's been a decent amount of time。 Defitely put your thoughts in。 remember。

 there's no correct answers on the or there's no incorrect answers。

 So rather on the attendance check。 So my main， this。

 this question is mainly just to get you really thinking about what's going on here。

 Does anyone have any thoughts about what might be looking incorrect， Yeah。哦。好。

Cer science and approach where okay。Aswords for the database through username if they like to look through it's pretty easy to do yes so you don't want to give them like admin or whatever like special access to your proprietary database yeah。

不是你 but。Exactly， yeah。 So there is， There is some exposure here regarding kind of connecting to our database because we have this database string here。

 Does anyone want to add or does anyone have any ideas on how to add on to that in particular。

So I think that is， that's definitely on the right track。Yeah。😊，好。儿吗。I that her accessible。Right。

 so and why wouldn't we want it to be or why， why would it be a problem if it's on the client side。哦。

好系。Like aheadYep。A。Yes， exactly。 So I want to show this in the context of the diagram。

 because I think this will help understand what the issue is here， right。

 because if we released an app like this， there is a severe vulnerability。

 such that somebody would be able to hack in and have direct access to your database and be able to perform any operation on the database right。

 Why is that the case。 Let me hide this。 There we go。 right So remember how we load our websites。

 This is going back all the way again back to the lectures with these diagrams of loading HTML and ja。

 right， So we have here， like this is our server that stores our web files。

 We have our client side here， we just have a third kind of server， which is our data server。

 this is our database。😊，And so whenever we request a website right from the client side。

 the server responds ultimately with some combination of HTMLtml CSsS and jascript。

 right That is the standard approach。 And so you can see here that then on the client side。

 we have all of those files， H Tl CSS and jascript and what would happen here。

 I that all of our jascript functionality， all of our jascript code will run。

 which causes all of our functionality get started。 So this is react。

 the router and next Jf stuff and also drizzle。 So you can see everything is now running here on the client side。

 and drizzle can then connect to the database with the provided database URL that we have。

 So this allows us to right perform operations on the database。😊，The problem is though。

 is where is that database URL actually stored And the problem here is that because we are using drizzle。

 we have that code to connect drizzle to our server。

 all of that information including the database URL is now sitting in the files that have been downloaded by your browser So if you're able to look at the jascript files。

 for example， in the network tab， as you said， in your browser dev tools。

 you would actually be able to find the database URL for your project just sitting in there in that code。

 And so if somebody was able， if they wanted to try to hack into your database and then you happen to architect your app this way。

 they can look through this jascript code here， find that database URL and then just use it as they wish to perform any operation。

 read any table， change information， etc So it is true that because of the way that we had。

where drizzle is running along with our code here， we have a severe vulnerability that happens with and exposes our database to malicious actors。

哎。And so again， this is catching up down to what I was saying， right。

 There's the direct URL to access the database is sitting in that bundle。

 And so anyone would be able to then have access to our database， right， which is not good。

 And so ultimately， we need to modify our setup so that we protect the direct access to our database and there's no way that the client can just look through their code and find this database URL and then perform different actions on it right。

😊，Any questions so far of just identifying the problem here？And so again。

 this is one of those things where this required， especially that question。 if you。

 if you did a think through it and got an answer， required you to really have an understanding of how all of these things work。

 So no worries if you weren't able to get there。 It's just one of those things where as you're developing applications。

 these are things that you do have to think about， especially security in larger apps， right。So。

Remember， right that Next JS is capable of running some code and some functionality on the server。😡。

We know that this is possible because of things like server side or rendering， right。

 where our next project here in the server renders our HTML。 It's running some jascript。

 Typescript functionality。 And so we can take advantage of this where our server is able to perform operations and run code whenever we make a request for example。

 when we request a website， we do some operations and then we give an output back。

 we can take advantage of this and move and kind of make this even more even more powerful。😊。

What if the server here is responsible for performing these database operations so the idea is that we move drizzle out。

 we move kind of our direct connection from our client out here to the server so that whenever we download our website and or whenever we make a request for our website。

 we do not have a direct connection anymore in our client side JavaScript bundle so there's no security issue。

😡，Everything would run any database operations you wanted to perform could just be run by the server。

So how would this happen？Right， you can see here， the idea is that the server is then given the database URL and the server is something that you own or it's kind of run by you or a trusted source。

 So it's not going to get leaked out anywhere。 It's not any that any random person can just get the website and see it。

 right it's protected behind the server。And so then that database URL。

 which allows this direct connection， is not ever going to be exposed to the client。

 as the database URL would live somewhere over here。

 And so you'd only be able to connect back and forth like this。

 and your code here would not have that database URL。

 And so there's no way that someone would be able to recover your access。

 your direct access to the database。😡，And so remember that now if we're doing it this way where we're saying that let our server handle these operations。

 well， we need some way for the client to be able to initiate right one of these operations。

 For example， if I am creating a to do list item on my in my app。

 I want to be able to then tell the server， hey， I want you to create a to do list item and run this database operation。

 so we need a way to tell the server that this is something that we want to do。😊。

And we can do this using this idea of APIs， okay。Where basically the client code so our client project will make a request。

 just like how in the past we've made requests for different resources。

 we can just make a request to the server and say I want you to do some sort of operation。😡。

Then the server can take that request。Do that operation， right， for example。

 perform some operation on the database， and then it can respond back with whatever was requested。

 So， for example， if my website， I'm requesting a list of all of the products。 Maybe on my。

 on my site。 Maybe I'm a seller of some， something。 Let's say， I don't know， water bottles。

 There's selling water bottles， I have a table for it。 Well， I can make a request for it。

The server will find that information by performing an operation of the database。

 and then it will respond with data， that data being the products that I am selling。哎。

And so whenever we perform these H T TP requests or whenever we perform network requests， right。

 we can， we can actually provide more information about the type of operation that we're trying to perform。

 There are four different ones， right， So we have get。Post， put and delete。

 This's the typical lingo that we use to describe these things。

 But they correspond directly with these four different crud operations that we would do on our database。

 right， So get。Is equivalent to reading data， right， I'm trying to， for example， get a product list。

 I will read my database for product information， and then display it。

Posting is the same as creating right this may seem unintuitive。

 but if you think about it in the sense of like a social media app where I make I make a new post it you know。

 creates a new post that's kind of the that's the same terminology there okay。Putting new data。

 So up， so putting is the one that always confuses people a little bit。

 But putting is just updating an existing record。 So， for example。

 if I have a product listing and I want to discount the price。

 I might make a put request to modify that item。And then delete is just deleting。

 So that one is relatively self explanatory here。Now。

 you have been doing this in your different exercises， perhaps without really knowing it per se。 But。

 for example， what you're doing right now， whenever you make a request to get Pokemon data。

 that request is going to some server。 That server is reading a database。

 and then it gives you back Pokemon data right， So you have been doing this already of making a request for some data。

 you just haven't been able to see what's on the other side， right， But this is the same idea。

You also did this in a 0，3 New York Times Games， for example。

 in generating a random wordle word or a connections game。

 that was a request you made to a server to， to get that data back。

 And the server gave you that data in Json format。 right， So it's the same type of idea。 yeah。😊，好一下。

Thiss a server just server to log in through the database every single time but have like。

connection establishedGood question。 So yeah， there are ways to make it。

 There are ways to optimize it。 So we haven't necessarily gotten here yet。

 but there is kind of the idea of， for example， like in 301 with a singleton where you pretty much have only one instance at a time。

 So when you， when your server starts running， you might create one open connection to the database and then just keep it there。

 And then every request would use that one connection。 Yep， very good question。

Any other questions so far？Right。There are more that you have done already with getting information again。

 with connections， etc cetera as the same idea。 We're just making， But instead。

 right with these where you've got Pokemon， you got Wordle。

 You just made the request and got some data back。 You didn't actually handle the other side。

 what the server actually did。 You didn't write that code someone else did， right。

 But now we can begin to think about how we might be able to actually respond on the server side to requests。

😊，And again， I have a note here right so you've been doing this already with the fetchch function making these requests and we can now define what the server actually does when it gets one of these types of requests。

 and so this is what you'll be able to begin seeing after fall break once we get started with the next next assignment on the other side of break okay。

Questions here。All right。So we have these three levels now。

 we have kind of our client side that makes requests to some code running on the server。

 and then the server is interacting with some database right And so this particular diagram here is a very important diagram for kind of building full stack applications and in general software engineering。

We can begin to simplify this down where we just have these three levels。

 And now terminology that you have maybe heard quite a bit before comes in where the code that typically runs here on the client side is often called the front end of the application。

 So client side and front end kind of go together。Code running here on the server is typically called the backend。

 So you have server side code， backend code。 These are synonyms。

 So your front end can make requests to your server code to your back end。

 The back end can then respond to the front end like so。And then finally。

 the third piece of this of this diagram is what we know what's known as the data layer。

 So the data layer is just referring to maybe any databases or other storage information or maybe some other server that we need to access to store data related to our application。

Right so these three pieces frontend backend and data layer。

 this is known as the three tier architecture， right so with software engineering。

 this is one of the this is kind of one of the most fundamental concepts of how we architect our applications。

 And the truth is， is that there are entire jobs and entire careers dedicated to just these different parts。

 you could be an engineer working on mostly frontend things。

 you could be an engineer working on just code running on the server side。

 you might even be you know one of the engineers working on that database layer。

 And so in the real world of software engineering， these are really big these are very big very big pieces。

 very big careers themselves， each of these。 And so it's when someone says， for example。

 frontend engineer， backend engineer， you can kind of begin to relate that to what they might actually be working on or what they might be doing。

Right。Any， any questions here。All right。And so the next assignment， after break。

 you will actually be writing server side codes。 So you'll be writing code here thatll run on the server。

 In particular， you' actually will be recreating a social media application like like what Twitter may be used to be or something like that。

 We can make post， post images， follow accounts， post know different things。

 So that'll be what will work on the kind of next， next part after break。

 And so you'll begin to use drizzle。 You'll begin to explore this idea of making requests and responding to requests from the from the backend side on the server。

😊，哎。Now。We've kind of talked about these two things already where right。

 our client side is just code running。 That's next J， right， Next J code。

And we've mentioned that right our client is essentially right the browser。

And then here your development server is typically running on verll。

 That's what we've been using so far。 Versll is what's responsible for running your project。

 And so the question now is， well how do we actually set up this third piece because the third piece。

 like our actual database we've not talked about yet of how do we actually set up a database and be able to then connect to that database。

And so there are different ways to approach setting up a data server。

You could do it manually and basically run everything on its own and on a server somewhere。

 and that's totally fine。 A lot of applications do that。

 There are also those special providers called backend as a service。

 Ba providers that help manage the data platform for you so that it essentially gives you access to a database that you can connect to。

 etca。And so many large projects may outsource such management to one of these providers and there are good reasons too it can lead to。

 for example， faster development， you do not have to worry about kind of managing all of that workload yourself and setting up a server。

 getting a database running and all of that type of infrastructure in addition。

 oftentimes if you're one person doing it， you might be prone to making a mistake and making it break in some way。

 but if you rely on a provider which is wellknow and is able much more reliable。

 then it helps your application because then you don't have to worry about things going down because of a mistake you made。

😡，And so this is very good because again， as a developer。

 especially if you're working on a project on your own as like a more solo developer， a smaller team。

 this makes you， it makes it easier to be able to build applications with features that， for example。

 use a database， etcter， in a way that is much easier than doing everything manually and it can result in you being able to build your application faster and make it scale it at a quicker rate。

😊，In addition， not just databases， but BaS providers often include many other services that make it really nice to be able to perform different operations。

 So for example， authentication， this is something very important how do you actually sign in to your app and manage user data that will be talking about after break things like file storage for example。

 on a social media app if somebody posts a picture or a meme or something you need to store that picture somewhere in order to be able to in order to be able to access it right a storing files is a very important thing real-time updates are a big one。

 So for example， if you are in a chat room and you're sending a message to somebody Well。

 you might want you might want kind of a new message when a user sends a message to show up on your device very quickly and so that's another thing that kind of real-time communication multiplayer apps or if two people are on the same maybe artboard or Google doc。

This is a good example of two people are typing at the same time。

 Man all that back and forth is also a very important thing to manage and database providers or sorry。

 Ba providers can do that。And so there are many popular ones that might come up。

 Firebases one that you may have heard of。 And I believe that some clubs here at UNC use Firebase behind some of their apps。

 Firebase is pretty good。 It's managed by Google。 It's pretty reliable。

 There's a lot of different integrations that it works with。

 So it can work with a web app with Typescript。 It can work with an ios app with Swift or a Kotland Android app。

 etc。The drawback though here， the main one with Firebase is that the database that Firebase gives is a documentbased database。

 meaning that it's essentially storing a bunch of objects in in these different pages and in different folders。

 which is not the same structure as a relational database that we've been talking about with tables and all that kind of stuff and ultimately having a relational database is a very very powerful and useful thing to have。

 which we'll see as we go throughout the course and rate limits also the slightly more restrictive in the sense that they number of read rights is something that they track and if you hit a certain amount than they will not let you do anything unless you pay them the typical model of the business right also there's other ones like AWS has some I believe that this particular one AWs amplify also has a similar setup to Firebase that doesn't use a relational database AWS though has options。

You can have a full on Postbre database as an option。

 but it's something that does cost quite a bit of money to get set up。

And so the one that we're going to be using in this class is called Superbase。

 and Superbase is actually really， really nice。 It is very reliable and has a lot of the same features that Firebase from Google does except actually uses Postgres as the underlying database。

 So it's really nice。 It gives you a full Postgres database。 You have full access over it。

 In addition， free tiier is very generous， there's actually unlimited reads and writes。

 which is great for an academic environment like this one。 If someone writes a runaway for。

 for example， by accident。 and they won't use all of their all of their limit in one day。

 which is nice。 The only limit they have is like gigabytes of space， but most cases。

 two gigabytes for a database， theres well more than enough。 it can store millions of records。

 So it's not a problem。😊，And it's also open source。

 which is really nice because if we wanted to ever say。

 you know what Superbase is costing me too much money， I want to just run this myself。 Well。

 Superbase is open source。 You can run it anywhere you want and you don't have to just use their own platform。

 So there's no vendor lockin， which is really， really nice here。😊，哎。

And so what I would like to do here is show just to show around the website a little bit here。Of。

 of superbase to kind of show you what features they have。 So I'm gonna to open this up。

 And you can see they have a lot of different things， right， Postgres database。

 And let me see if I can fix the because I believe this is going to be too hard to see because it is dark mode here。



![](img/fb350d433c5df2f92083dc38c0d5ed41_5.png)

So， let's see if I can。Fix that。Well， I believem I am on white mode。

 So that's that's just the way that it will it will be。

 I'll try and zoom in here a little bit because it's pretty bad。 Let me see if actually。

 this drop down。Let's refresh here。Okay。Well， the text is white。 So maybe it's all right。

 So you can see here， right， things like database， authentication， storing media。

 these realtime event broadcasting that we talked about are all things that Superbase provides for us。

 And we're going to be able to utilize all of these things to build very complex applications over the course of this class。

 If you click on things like the database。😊，Right， you can see just Postgres，'s a Postgres database。

 You have full access over it。 I'm going to show an example of it in a second。



![](img/fb350d433c5df2f92083dc38c0d5ed41_7.png)

And also， though， one thing that's really nice is if you go to the documentation。

 which this is in light mode， so easier to see。 you can see that it works with a whole bunch of programming languages。

 So JavaScriptscript Typescript， which is what we'll be using。

 But if you're building like a Python app， you can use， you can interact with this for using Python。

 Swift， Cotlin， etctera， which is very， very nice。😊。

I want to show an example of an actual database or sorry， an actual super based project。

So the way that this works is you would create a superb project and that project will contain。

 for example， database， user authentication， all of the things that you'd need。

 and so as you can see here， if I go to the side， you see that you have access to， for example。

 a tab for database and in my example project here， I've actually created two tables。😡。

And so what's really nice is that you can actually see when you create your tables。

 a very nice diagram， very similar to the one that you all were drawing out by hand last Thursday。

 right So you can see I have a songs table and an artist table。

 You can even see that I have a relationship between the two So I have a foreign key from artist I to my I So this is kind of the same setup that we had last time。

😊，It's also very nice because you can click on table editor and actually see your data。

 So you can see in my artist table， I have two two rows there。 And then in my songs， right。

 I have a row for Cson blues is the name of a song。

 and you can click even to see what artist I am related to。

 So you can click right here and you can see that it looks like I was the one who released this song。

 right， So it's really nice because you have a visual， you know。

 a way to visually edit your database to see what's going on， which is， which is quite nice。😊。

And in addition here。This， I will be， I will be deleting this project later。

 So even though I'm about to reveal some secret information。

 no one will be able to exploit in any way， there is a link here to actually be able to。

 and actually， maybe it's fine because the password is is hidden。

 You can actually see the database URL to be able to connect to your database。

 So you'll notice here that we have these different tabs。 And so if you press on the O RM tab。

 it actually gives you。 And so we have different tools like Prisma and drizzle。

 So we're using drizzle。 and you can actually see right here。😊。

That it gives me the database URL to access this database so I can take this URL。

 put it into drizzle， and then I can interact with my database using the orM right And you can see it has all of the same type of thing。

 We have Postgres and actually this one uses Postgres SqL。 So maybe my slide was correct。

 we have the name or sorry， we have the user for the database。

 the password for the user a host which is this superbase dot com and then a port and then the name of the database So all of these things are here。

 and it makes it very easy for us to interact with our database。😊，For example。

 they actually have right a a some example code with some more advanced things in here。

 Like we've moved a progress up our connection string out。 We pass it in。 And then ultimately。

 you can see just like that， we can then interact with the database using these database commands。

 So that makes it very， very nice。😊，Are there any questions here at all？All right。

 so Superbase is something that you will be able to will be playing around with quite a bit in the next。

 again， in the next assignment， so。😊，I just recommend right looking through kind of that drizzle。

 the drizzle reading， kind of getting a bit familiar with those database operations。

 And then from there， as we move into the new content after a break。

 itll be very easy for us to take this superbase database， use this database URL。

 connect to our project and then interact with our database to do some pretty cool things in our apps。

 All right， Any final questions。😊，All right， so with that， I hope you all had a great break。

 We can finish 15 minutes early。 if you have any questions。

 we still have office hours also tomorrow on Wednesday。

 so definitely feel free to come to that and we'll see you all next Tuesday。😊。

In here Hays Art Center。

![](img/fb350d433c5df2f92083dc38c0d5ed41_9.png)