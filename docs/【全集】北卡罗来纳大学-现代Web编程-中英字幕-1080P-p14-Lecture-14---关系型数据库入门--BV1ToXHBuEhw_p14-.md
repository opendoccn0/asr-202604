# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p14-Lecture-14---关系型数据库入门--BV1ToXHBuEhw_p14-

Alright， everyone， welcome back and welcome to another lecture for 4，26 modern web programming。

 We are now on lecture 14。 So it's， it's been a week since we last met。

 So we're going to be starting a new module today。 This module is going to really begin to expand the type of functionality that we can add to our web applications。

 It ties in really nicely to some of the things that we talked about last lecture with data loading both on the client side and the server side。

 And so we're going to be starting that discussion today。😊，But first。

 we're going to go over some announcements。 So again， a0，4 Poex is due on Monday。

 I've already seen a few people submit it。 They've done a great job。

 and people have been working on it a lot。 So looking forward to seeing all of your final final projects。

 I know that this particular assignment is a little bit more openended。

 The training bill are kind of coming off a little bit。

 We're giving a lot more freedom in how you can implement your website。

 So I think that it'll be a very good。 I think it is a very good practice using react。

 using tailwind， the styling combining all the things that we have talked about up until this point。

 I highly recommend looking at， for example， some of the other things like connections and Wordle。

 And to kind of maybe also get some ideas for styling。

 how to use tailwind if you need that as a reference。 And later either today or tomorrow。

 I plan on also posting some external or some resources to kind of help with practice there as well with how。

😊，We can use tailwind to make different types of websites and also how we can use N Gs as well。

Make sure to stop by office hours if you have any questions on getting this set up。

 the T As are available。 We've had good questions so far。

 And so they're a very good resource for you。 And also， in addition。

 there's been a note that some people have asked me about。

 And if you've been working on the assignment， you may have seen this。

 And so I wanted to say it here in class。The most of the Pokemon that you load in on the Poex page totally fine for the first many pages until you start getting near the end where you have Pokemon that are essentially the special forms。

 or it's like one species dash something else。 And clicking on that。

 there is no species data associated with it。 And so it would cause an error。 In this case。

 you are free to essentially ignore these and not include them on your home page。

 The way you can do this is just determine what index point。 Like there's a list of， let's say。

 1000 Pokemon， maybe at like 970 is where those start and you can just cut off those results that would be fine。

 we will not take off points if you leave them on and nothing and they just don't go anywhere。

 because I'm saying this a little bit late。 But if you want to clean it up。

 that would be the way to go about that。 I also believe a naive check to check if the title has a dash in it will also work。

 So if it has a dash， you can hide it。 if it doesn't have a dash， then show it still。

 And that'll be fine too。😊，So that's， that's a question that came up。 So it is there。

 Another note that I have is， again， this is also， if you scroll all the way down at the end of the assignment。

 there's like this FAQ section with two little notes there。

 Some people have still been experiencing issues on Windows computers with the dev container being very slow。

 We're going to be working on trying to fix that for the next assignment in the meantime， though。

 you're free to work outside of the dev container。 So instead of opening the project in the dev container。

 you can just run MPM install and try running your project from outside of the container。

 The instructions to for how to do that are on the website there。 Any questions with a 0，4。😊，Great。

 okay， and then the other thing here， we are going to be introducing a new tool that we're going to be using for the rest of the semester。

 And so there's going to be a reading on this。 It's open now。

 and it will be due on Wednesday read for break。 So the intention is that there is nothing that you have to do over break。

 There's going to be more details about this。 This reading is a bit shorter。

 There's two components to it。 There is like four or five questions that you have to answer on grade scopepe。

 which is the standard type of questions。 And most of them you can find those answers in the small blurb that's in there。

 And then the other part is a small some coding exercises to get you used to using this tool。

 And so itll when you're done， you'll essentially create a text file and you'll upload that text file。

 All the instructions are in in there。 So it should hopefully not be it's not like a coding assignment。

 We have to make an entire website， do all of this。 It's very structure。

 just running just following the instructions and running through different things。

 There's like a few challenges。😊，Three different levels。 And so that will be due on Wednesday。

 And I write here more more details of the end of lecture， but I will mention this now。

 just in case that slide we start running too low on time。 is that I will keep it open。

 So without a late penalty all the way until the end of break。 So if you need to work on it。

 you can My main intention here。 So officially the due date is Sunday。 at the end of break。

 but I want everyone to try and finish by Wednesday。

 So you don't have to do anything over fall break。 The assignment is hopefully not large enough that in the next six days。

 there should be time you spend maybe an hour or so should be able to should be able to work on it and hopefully get it done well before you start getting towards fall break。

 Allright， Any questions there。😊，All right， great。 So another thing that I want to note here is we've been covering a lot of material over the last three lectures all with next JS。

 this idea of MPs and SPA server side rendering we also talked about kind of data fetching on the client and server。

 right as in our last lecture。 and so。😊，I will note that I will be posting probably by tomorrow some practice questions associated with all these things with answers so that you have the ability to kind of practice through some of the conceptual things。

 especially looking forward to midterm， which is， I think， well， after break。 But just keep。

 to keep that there， there will be practice。 And so。😊，Given that， though。

 I still want to see if anyone had any pressing questions。

 especially going into the weekend with working on the assignment that I could potentially answer now。

 So give everyone a minute， if you have any。Questions， feel free to。Raise your hand and let me know。

 Yeah， Yes I'll like explain that。Yeah， sure。 So with get serverside props， and I can。

 let's see if I have my example here real quick。

![](img/99f6f71a2ce3fade6434fad046b355d3_1.png)

That can pull in。So it's going to blank my page for a moment so I try to find it。Y。Let's see。

I think it is。See， where is it？Yes， code。

![](img/99f6f71a2ce3fade6434fad046b355d3_3.png)

There we go， okay。So the main idea。 and I think we've you've also have had the chance maybe to begin to see how。

 how this is set up in the assignment。 The idea， though。

 with get serverside props is we are essentially trying to perform some data fetching on the server side before the server creates the H TM L file that the client receives。

 And so the way that this works is we essentially export this a function called get serverside props。

 And what it returns is it returns an object like so that includes properties。

 So you can see this object here has a properties field。 I can make this a little bit bigger as well。

 So it can make this bigger here。😊，There we go。 It returns this object， and it has props as a field。

What happens is that when next J S is going to be rendering this particular component for the client to have access to and have that HD。

 the props that are generated here are going to be passed in as the properties of the component function So you can see here my organization's page。

 This is from last time， takes in a list of organizations。

 And this list of organizations is going to be shown on the screen。 You can see in lines。

 I think 9 through 13 there。 right And so what happens is is that this particular function。

 we are going to first， whoops， we will first fetch our。😊，Organizations using an API request like so。

 So you run fetch， and then we return an object that ultimately will look something like this。

 So we have an object， which has props。RightAnd this props property is also an object。

Which contains a list of organizations。 So it says organizations。

And then this list of organizations will include all of the organizations on from our API。

 This could include things like app team。CSSG。Et cetera， like so。And once it generates this。

 it's just going to take these properties。 So this list of organizations and pass it in here like so into this list of organizations。

 So that list is then provided。These items of app team， CSSG， etctera。

 are provided in this variable up here。Which is then used beneath to show all of the organizations。

 so what they're saying passing props what we're essentially doing is the server is getting some data。

 and then it's telling it's telling react that this is the data that you need。 We're passing it in。

 and then it can do something with it after the fact。 Does that。Kind of helper。Yeah， yeah。

 I guess like it was slightly。I have context and to those yes they following。Got it， so I think。Okay。

 I think I seriously。 So like in this， this part here， there's a parameter called context。

 I that correct。 Okay， so this， we have context， which I think is get server side props context like this。

 Okay， good question。 So this context， whenever the server is running this particular function it is it's dispatsing this code to be run。

 But sometimes it needs to know information about what's going on around it。 So， for example。

 what this context provides is what route as the user trying to load because that is important。

 if we have a dynamic route where we're loading， for example。

 this course route over here where we're loading multiple different things。

 We need to know what the user asked for or what page they want to load so that we can load the correct information associated with it。

 So with context and I believe here。😊，If I write context。

 you can see there's all these different properties， right。

 So there's the request that the user made。 there is parameters。

 So parameters includes like the route parameters that the user passes in。 And so with this context。

 we can then， instead of just loading like all of our data。

 we can load data for a specific thing that the user requested for。

 So it's essentially just giving us more information about the user's request that they made to the server。

 And does that perfect。 Okay。Any other， any questions on， on this part。哎。

So I believe that this is part of the in the assignment when you're loading。

 I believe individual Pokemon pages using serverside data fetching。

 you may have to use this context parameter in order to get from your route。

 which might look something like this。 So it might be like slash Pokemon。

 and then we'll just choose bulbbastore here as an example。

 you might need to access the Pokemon selected to load that data in。

 And so you can do that using using this context parameter。😊，Right。Any questions on。

Either get serverside props or any of the other content listed here。Allright， so again， with this。

 there will be some practice， questions and more on the conceptual side of these things。

 And as you work on， on a 0 4， you'll have the chance to see a lot of these pieces in action as you develop it。

 alright。😊，Perfect， so today， we're starting a new module， which is the back end， so。😊。

We have been working， though， up until this point on kind of what we call the front end of our application。

 which is just code that ultimately runs on the client or in the browser。

 right it's developing the web application that the user sees for the most part。

 And we've also been storing data associated with our application， in the client aside as well。

 So for example， in react states whenever a user is say playing Wordle in the last assignment that you had you had a state in your project that kept track of the current guess and all the previous guesses that the user had made or in connections you had a state that managed all of this information in a02 even in your Pix art maker you had like this 2D array in your Typescript project or on the client side that stored the drawing that you were working on。

 And now even in a04。 So if you're working on the extra credit part of making favorite。😊，Pokemon。

 that's an extra credit option。 If you do that， those favorites are also stored in the browser。

 in the client side。So react state one way that you did this。We also had another way。

 And if you did the if you're working on the favoriteing feature in Poex， you might have to use this。

 This was also used， though， implicitly in a02。 So we did not necessarily tell you to implement this。

 But there's this feature in your browser called local storage。

 All local storage is it's just essentially a small memory bank in the browser that you can put information into and then retrieve them later。

 So when you， for example， we're drawing in Pixar maker and you can even open it up to check and make sure that this work for you。

 if you go into your project， try drawing something， close it out， and then reopen the tab。

 you should see drawing still there。 And that is because every time your drawing is being saved into this memory bank in your browser。

 And then when you reopen it， we are fetching that data back and populating it on the screen。

 And so there are these two functions get and set。 which allow us to put data into this browser memory bank and also get data out。

 And so we use this。😊，erm sessionession here， session is used to describe essentially the duration that a user is currently like on some website。

 So with local storage， you can close the tab and then reopen it and get your data back。

 which means that we can essentially preserve data between two different sessions or two different periods of time that the user is actually on your website。

Now。This has served us well for for what we have been working on so far。

 which is drawing app Wordle and connections。 And also with if you're doing the Po X feature as well。

 it's worked out pretty well。 except there are some downsides to these approaches。

 And so I'd like you to think about what these downsides might be of using either one of the other or just both in general between storing data in your react states。

 for example， in Wordle or storing data in local storage using like how we did in Pixar maker。

 So it'll give everyone around three or so minutes to discuss this。

 And then we'll come back and talk about it。😊，All right。

 anyone have thoughts on this question here downsides of these two potential approaches for storing our data。

Any， any volunteers？Yeah we have no way to get exactly yes， right So very important here。

 local storage is stored in the browser， but that's just one one browser。

 if you're on your computer using safari， your data stored in there。

 but if you on the same computer open it in Chrome or you go to your phone and try to open it。

 it will not be there。 So that is a very big problem here with with kind of the local storage approach。

 And I think along with that goes with with react state as well because it's all all within within the browser。

😊，And I think also， in addition， what you kind of mentioned about this thing of having data that's that's personal to you is also something that is a problem here。

 For example， you could have one shared computer that you that everyone is using。

 let's say in a computer lab and students are are know。

 cycling through using that computer to draw art in the Pix art maker， right， every single。

 that's still one browser that all of the students are using the students might want some way to be able to store their own their own drawing without having to essentially just store in the browser that everyone would have access to right They want personal data that they get only maybe when they log in。

 So perfect。 any other， any other thoughts here。😊，对呀。Like if your app is collecting a ton of data。

Exactly， yeah， this is a very big problem。 Local storage is not meant。

 It's meant for small amounts of data。 It isn't meant for very large amounts of data。

 So that could slow down your browser in general， also， it's not very persistent。

 meaning that if you， for example， clear it in some way。 in your browser， you could lose your data。

 It's not necessarily guaranteed to be there all the time。 So perfect， I think that between。

 between those two， that pretty much actually mentions everything here。 That's important。 again。

Reloading， so I guess with react states this is more of a particular problem for react state every time you refresh hard refresh using command or control R on your computer。

 that is going to completely like that's sending a new network request for the server。

 you get a brand new page and so you will lose all of your states。 So if you are doing like。

 for example， in Wordle and you can go back and try it is you're playing your Wordle game and then halfway through。

 you refreshed you will lose the current all the progress that you made on that game and you get a brand new game right So thats that's a problem with the approach that we used in a03。

😊，And then again， perfectly already mentioned here with。

 with our local storage is that data stored in one browser is not accessible on the other。😊。

And so I want us to kind of remind ourselves about what we're doing in a04 and think about ways that we can potentially solve this problem with our loading loading of data and start storing our data。

 So you can see here， we can load data here， using regular requests and responses using some API。 So。

 for example， in Poex， you would make a request for some Pokemon data and then you would get it back Well。

 in addition to that， we can use this idea of servers and we can say that servers can actually store data for us。

 where we can make a request to some server to store data and then we can request data from that server as well。

 So this is a bit of a different approach or instead of just storing our data purely in our browser。

 we can actually store it externally somewhere。 And so then no matter which computer where we're trying to access it from。

 we can still access our data。😊，And。And so if we want our data， though。

 to be to persist long term and to be essentially reliably accessible。

 where we're not worried if our data is just going to randomly get deleted or disappeared or something to go wrong。

 we need to put it in a place that is reliable。 And so that type of place is called a database。

 So all the database is， iss just a structured collection of data and it's used to store information。

 we can get information out of a database as well。We can also。

 the nice thing about databases is that we can organize our data and by organizing our data。

 we can it makes it easier for us to find it， but we can also store related pieces of information and fetch them as we need from this database。

And then finally， the main thing to note here is that your database itself is managed by a server。

 So what I mean by that is we'd have some server here that looks like this。

 That's a database server and our database is going to be sitting here on that server。

 So just like how we had our even all the way back to a 01， where sorry， not a 01， lecture 1。

 where you make a request with server。 you ask for some resource and then you get some resource back。

 That's our basic model with clients and servers we can bring that here as well。

 where we can have a database here in our server， And we can ask for some data and then get it back in the same type of way that we're talking with servers and and getting and retrieving information。

 Lex so。😊，And in particular， the types of operations that we can perform on a database are abbreviated。

 usually with with this acronym Crud。 So it's like crud operations。 What this stands for， though。

 it's an acronym for these four main operations。 creating new data C， reading data。

 getting data out of our database， seeing what's in theirs are updating existing data right。

 So maybe you have data that's there already。 you want to change it that would be updating is you。

 And then， of course， the last one is deleting。 So these four operations make up the types of things that we can do with a database。

😊，And。Questions so far。All right。There are many different types of databases that you can choose from。

 So it's not just one， it's not just one type of database。 There are dozens of them。

 There might even be hundreds。 There are a few， though。

 that are extremely popular and very reliable providers。 we say provider。

 this is just a type of type of database。 So you can see there's many， there's like Postgres SqL。

 MysqL， SQL light。 there's all these different types of databases。 In this class。

 we'll be using PostgresqL。 It's also known as Postgres。

 right So this is just one of the many types of databases。 If you're out in the real world。

 you might have to use another type of database。 but the concepts are still essentially the same。

 its the still， same type of operations， still same type of storing of data as we'll see。

 even though we're using Postgres， This is widely applicable to various other types of databases that exist。

😊，Al right。And so another thing to note here is that because our databases are sitting on a server。

Just like regular servers， databases are accessible on the network， right through the Internet。

 all all of our communication we've been doing thus far。

 even between our server with next on it and our server and our client that is happening over the Internet in the same way。

 we have server that stores our database and we will need to access that database on the network。

 right And so we use a URL just like when you use a URL to go to a website。

 we also have a URL that allows us to connect to our database。 Now。

 the format for this may be slightly different， depending on the type of database that you are interacting with。

 So in this case， since we're using Postgres。 We have a Postgres specific URL that we can use to access our database。

 And and I apologize if this is a little below。 hopefully the screen tilt is is fine。

 It looks something like this。 So you'll notice here in the front。

 we have Postgres Postgres and actually。😊，Now， if I think about it， this may be slightly incorrect。

 So we have to check this。 I believe it's just Postgres without the Q L here。 So it's Postgres。

 And then you have colon and two slashes。 And this looks very familiar to our regular URLs。

 So with our URLs， we have something like H T T P S colon slash slash。

 and then we have something after that。 Remember， by all the way back from our first lecture that this particular part of our URL right here is known as a protocol So this is a protocol。

😊，And all a protocol is telling us is what is the format of the way or what is the way that we are going to be communicating with some server。

 right， So H T Tps is the way that we use for for loading our websites and doing our server communication thus far。

 But when we're talking to a a server database。 We'll be using the specific protocol for that type of database。

 So in this case， we have Postgres。 Okay And then we need more information about this database about the database to connect to it。

 The first thing is。😊，What user are we going to connect to our database with。 So with databases。

 you can have different types of different users can connect to the database。

 typically when you create a database for the first time。

 there is one user that kind of comes with the database that user has full admin permission over the database And so whenever you're making a request。

 you need to authenticate yourself as that user if we didn't have this and we didn't have a username and password。

 Well， then anyone could connect to our database and do anything they want on our database。

 create new records， delete records， change records this could be really， really bad。

 if you are storing， for example， I know this is an extreme case。

 but so security numbers or credit card numbers in your database and you don't have any sort of authentication。

 Well， anybody can find that database connect to it and get all that information out of the database So you wouldn't want that For that reason。

 we have to provide a username and password。😊，Word with the database。

 And this is typically given to you when you set up your database。 So when you set it up。

 there's a username and password that's associated with it。

 And that password you want to keep safe so that it doesn't get leaked out， okay。

And then here you have some sort of host， host is very similar to it's like an IP address most of the time。

 so similar to how in our regular websites， when you make a request to， for example， Apple。com。

 that Apple。com domain is associated with some IP address for where that server is located and so that is this host here。

And then you have port。 port is like a specific。 it's a specific channel within that within that server。

 So one server can have many different connection points。

 And so all the port is is just a specific connection point to the server。

 wherever the database is listening for connections。 again， all of this stuff， though。

 is typically provided to you。 So when you create a database。

 you'll be given where is the database located， what what user you have to authenticate as in order to access the database and then also whatever the name of that database is。

 So but this most of this is given to you。 But this structure here is what you will need to to be able to connect to a database that is on the network。

😊，Alright， any questions here so far。All right， perfect。Last by。All right。Now。

 we're going to talk a little bit about how databases actually represent and store our data。 Okay。

 so the way that we store data inside of our databases， they are stored in tables。

 So you can see here， this is an example table。 All of the data in our databases are stored in this tabular format。

what that means is， and unfortunately， again， because the colors here and the way the lighting is。

 there's， there's a highlight there。 it's kind of hard to see。 So I apologize。

 But you can see here that individual pieces of data or also known as records here。

 these are stored in rows。 right So， for example， if I'm trying to store a bunch of users of my website。

 for example， in a database， every single row would be a new user。 Okay。😊，We also have columns。

 which you can see here going down and columns are used to store a specific piece of information associated with a record。

 So you can see here we have first name， we have last name， we have email， etc。

 is this is particular information that we're trying to store in this table for every user Another thing to note here is that each of these tables have an associated data type with them so this is similar to in a regular programming language you have an object that you have a bunch of fields。

 those fields have some data type associated with them。

 ringing a bell for maybe comp210 or 301 just like that in a database。

 there is a specific data type associated with each column。 So for example， here， first name。

 last name and email might be a string or a text， text data type。 But then for example。

 I or let's say。😊，Howd a column for age， right， That might be a numerical type or some sort of number。

 You might even have like a birthday， which might be a date data type， right。

 So you can have data types for and each of your columns can be a different different data type。

 right。Now， of course， and this goes without saying。

 but all of the items in a column then should share the same data type。 However， in a row， right。

 you can have multiple different pieces of information with different types in them。Yeahep。

Questions so far here。All right。Another thing that's very important to note here is that every single table in your database will have a unique column called a primary key column。

 The entire point of the primary key column is to contain some information that uniquely identifies a piece or a row in your in your table。

 So， for example， here， I have a column called I D And the idea is that every single user here in my table will have a unique I D。

 which means that if I want to uniquely identify a user， I can just use that information。

 right So for example， user1 is me user 6 right is K and P， for example。

 It's a unique piece of information。😊，You'll notice then a lot of times this primary key column in sort of data representations or in diagrams will often be denoted by like a star or an asterisk。

 that's just a convention that identifies that this is the primary key column so every table should have a primary key column。

Questions so far。All right。Now， it would be it would be slightly。

 it would be a little bit bad right if we could only store one one type of table in our database。

 And so factors we can store many of these tables。 You can store， in fact， hundreds。

 if not thousands well into hundreds of thousands of different tables。

 if you really needed to of data in your in your database。

 So the idea is that each table contains some related piece of information。 For example， here。

 this particular table contains my all of the users of my application。

 But then maybe I have another table that is used to keep like to do list items。

s say my website is a to do list item， Well， I can store those in another table。

 So within your one database， you can have multiple tables inside of it。

 And so these tables are given names that differentiate them。 So for example。

 if I wanted to load user data， I would try to load data from the table named user。

 But if I wanted to。😊，load to do list items。 I would have to load data from the to do list table。哎。

Questions so far。All right。Now， this is where the power of databases。

 especially databases in this particular format come in。

 which is the fact that we can actually relate different pieces of information together。 And so。

 for example， here， I might have a table for my users。

 And then I also have a table for all of my to do list items that users create。

 So you can see here I have two tables right user and to do list item。😊。

The cool thing with these type of databases， these relational databases， as they are called。

 is that we can essentially connect。😊，Different records across different tables。 So， for example。

 do laundry and bake cookies might be things that I need to do。

 And so I can relate to those two to do list items to the row in my user table。

 We do this using a type of column called foreign a foreign key column。

 So the idea is that in a column， which in this case is this one。

 we are going to store a reference to the primary key。Column in another table。 because remember。

 we said that the piece that uniquely identifies information。In， in our。

 in our table is a primary key。 So， for example， there's only one user with that user I D1。

 So that uniquely identifies me as a user， which means that then over in this table in my to do table。

 I can say that。The first to do list item and second to do list item are associated with the user with the I D of one。

 And so what we're essentially doing is we are referencing another。

 we're referencing a row in another table like so， right。 So， for example。

 user I D1 here is referencing。The user with I D1 in my user table。Okay。😊，And so again。

 these columns， we had primary keys over here， right， which uniquely identify rows。

 And then we have foreign keys， which I essentially point to another item in another table。

It is by convention that we often use arrows to differentiate or kind of mark for in key columns。

 I say in my diagram here， I have a a star for my primary key。

 That's my unique identifier for my item。 And then here I have an arrow。

 which is saying that this is a column that is storing information referencing items in another column like so。

Okay。What we end up with then， if you kind of draw more arrows here。Right is and Ill。

 I'll go back to the， to the notes is something that ends up looking like this， right。

 you can see that in my to do list table， I have two items that are associated with me as a user。😊。

Then I have another item here。 This is my toululess item 3。 Well that is for the user with I D2。

 which happens to be Chris over there。And then I have this item win game。

 which is associated with the user Ramss。 And then here I have two items， a 10 meeting in grade 4，26。

 associated with another user here。 Audrey， who is a former T A for this class。

 So you can see that like so， we essentially are able to connect different tables together using these foreign foreign key columns。

😊，And so again， here， this note may help。 foreign keys are columns that store the Is of records in another column。

Or I think in another table is a better way to say it to link data together。So this here。

I will provide a correction， this should say。Table。给。😊，And so in this case， the user I D column here。

User I D， it has a foreign key relationship with the I D column in my user table。

 So any record that is in my user I D column here is going to be referencing an item in the user column。

User table， Any questions here so far， yeah。You said that the foreigny。Its a reference。 yes。

 under or is the number。 and then the system connects。 Good question。 is the latter。

 So it's what we store is just a number。 But because we establish。 So when we create these tables。

 we will tell the database that that particular column is a foreign key。

 And so then the system will know that these two things are connected， yep。😊，Yeah诶好。て。Yes， so yeah。

 it is， it is the case here that even though I say user describe I D， it can be named anything。 So。

 for example， if I wanted to name it author I D instead or like， I don't know。

 person I D totally fine。 So the name is not indicative of the relationship that we're creating。

 It is anything we want。 But when we actually go and create a database table。

 that is where we will explicitly set that particular relationship。

 And we're gonna to see an example in a moment。 Well。

 in a little bit that actually shows a real database and you'll be able to see this connection in kind of more visually。

 okay。😊，Any questions？On this。Great， okay。Yeah。这个。Now。

 there are different types of relationships that ultimately get created when we use these foreign key relationships or when we use foreign keys right。

 So we could have the case where one item like like my to do list item here， is referencing one user。

 you could have the case where one to do list item is referencing many users。 So， for example。

 if you had if you maybe had like multiple people attached to the same to do list item。

 if you had that feature in your app maybe you'd have a setup like that。

 or you might have this one to one where there's only one to do list item for one user。

 But you can notice here in this example， what we end up having is what we call this one to many relationship。

 which means that for one particular user， let's say my user up there with I D1， there are many。😊。

To do list items associated with that one record。Right， so in this case。

 the way that I've set up my database is that every to doless item can only have one user associated with it。

So it is a in this way， you can see that I'm pointing to one user with my foreign key。

 meaning that I cannot have， for example， do laundry cannot be connected to multiple users at once。

 It's only， I can only reference one item here in this foreign key column。 However。

 if we look at it in the reverse way。 you can see that I， though。

 have multiple to do list items associated with my one user。

RightBecause there are multiple rows in my to do list table that reference my user。

 And so this is what's known as a one to many relationship。はい。Perfect， I wasn't sure I saw a hand。

Now， we can arrange the way that these relationships are set up。

Is going to be based on how we set up these foreign key columns。 So typically speaking。

I'm going to kind of draw this in a more abstract way， here。Right， if I have a table for my users。

So let's say that I have users is stored in one table。

 and then I have another table here that stores to do。Right。

 and I'm saying that I want to establish a one， too many relationship。Between these two tables。

 where for one user， whoops。So I'm going draw a little line here， and I'll say that for one user。

I want to have many to do list items。Right， like so。 so you can have any number of items。 Well。

 then the way that we design our database tables would be that the foreign key would need to go on the side wherever we have this many relationship。

So I would have a four key column here in my to do list table。Called user， for example， user I D。

 that references my user table，This may seem a little bit unintuitive at first。

 but when you start to， when you start to kind of draw this out。

 it begins to make more sense because I can have then many to do list items on this side that point to the same user。

Right so I can have for user one， I can have multiple rows with a user I of one， right。

 So I can have right， user I1 here。😊，And then another row， user I D 1， user I I 1。

 So there are many to do list items for one user。On in my user table。However。

 we cannot do it in the reverse way。So the reverse of this would be if I had a column。

In my user table， that was like to do list I D， right？ So to do list。To do list I。

If we had an arrangement this way， then for every user in my table， I can relate it to。

 like I can say for user 1。 and maybe I'll do this in the in here。

 because I think it might make a little bit more sense concretely。 So instead of whoops。😊。



![](img/99f6f71a2ce3fade6434fad046b355d3_5.png)

I think I press refresh by accident。 There we go。 We'll go back。 So instead of， whoops，s slideshow。😊。



![](img/99f6f71a2ce3fade6434fad046b355d3_7.png)

And then there we go。 So instead of this user I D column here， I had a column that was like to do Id。

In my user table， right， Well， here， I can only store one value。

 So if I wanted to relate to both to do item 1 and to do item 2， well， I can only put one item in my。

 in my in my cell there。 I cannot put multiple items。

 So most databases do not allow having kind of a list like so。Right。

 so having a list of items that are being related to is not allowed。And therefore， the。

 the only number， the highest number of to do list items we'd be able to represent in this arrangement would be only one。

 right， which is not practical for the app that we're trying to build。And so that's why typically。

 whenever we are designing these database tables， you will find that if we are trying to relate one to many items。

 the foreign key column will be placed on the table on the many side of that relationship。😡，Okay。

 you'll have the chance to practice this in a moment。 But are there any questions so far。All right。

There might be one， though， that maybe you， you could be thinking of。

 but perhaps are too afraid to ask。Which is that， and also I have here again， a note。

4 key columns placed on the many side because rows cannot hold lists or columns cannot hold lists。

Which is what about handling many too many relationships， Because if the。

 if we're only able to put our we're able to only reference right， one item from these columns。

 how would we then relate kind of many items to many items。 So what if I had， for example。

 a to do list app where I could assign multiple people to one to do list item。 But also， right。

 those people can be assigned to many different items。😊，So in this case。

 if we have a relationship like this， where we need a many， many users to， for example。

 many do list items， we would introduce a third table like so。And so this way。

 we are able to have a third table。That essentially matches up all of our related items。

Are related users and are related related to dos。 like， so， you can see。

 I have a third table here called to do user。 It could also be called user to dos。

 Anything works here in terms of the name where you can see one to do item。

Can be related to many users。 So for to do list item 1。

 I have where one to list item is associated with user 4。

 and that to do list item is also referencing user 2。So you can see here that I'm connecting。

 essentially matching together different rows and different tables。On the other side。

 you also have a situation where the same user user  too。

 can be associated with two different to do list items。So we're essentially。

Organizing our data in a way that we are using this third table to kind of hold all of our mappings to hold which items are associated with what other items in another table。

So you'll notice here then that my foreign keys are put as to do I D and user I D。

 So to do it to the to do I D column is pointing to this I D column here。

 and then user I D is pointing to this column here。Right。And in the system。

 this is really nice because we are then able to filter and grab data based off of our foreign keys。

 which we'll see in a little bit。😊，Are there any questions so far？A wait， yes， sorry。Yes。

Ask bracket than play。喂。You have to consider that。Good question。 So with larger databases。

 this is actually where the power of these type of databases shine。

 There are these there are these things under the hood。

 And if you're taking like a databases class like 421， they might go into this called indexes。

 where essentially you are when you create this database and when you add items。

 there are things that happen behind the scenes to make this look up extremely fast like all of one。

 So whenever you're grabbing data then and kind of connecting these things。

 it's very easy to identify your information and can kind of think of this like a dictionary or hash mapap data structure。

 like， for example， if you look at this to do list， right if I have this to do list of item 5。

 I wouldn't want to have to iterate through every single row to find it instead。

 if I make this an index column， then I can immediately just jump straight to this and grab that piece of data。

 So it's very， very fast。 And this scales up surprisingly well to tens of millions of rows and hundreds of tables。

 So large enterprise applications used。😊，These type of databases。

 And due to indexing and other optimizations behind the scenes there， this makes this is really fast。

 Yeah， very good question。😊，Any other questions。All right。So。I will note here that。

 so I also have a note that this type of table is called an association table because just this associates two different items from different tables together。

 So when you have this third table from many to many relationship。 You have this association table。

 And also another side note here， which maybe is going a little bit too much into the weeds。

 you could have just any old foreign key column。 So you could just have a foreign key sorry。

 a primary key column called like I D here。And then have like 1，2 and3。 That's totally fine。

 There's also an optimization where you can have what's known as a composite primary key where two different。

 where the combination of two different columns makes the unique identifier for a row。

 you don't need to know this in particular because if if you had to do something like this。

 it'll be far later， This is just a note here that's used in many database systems。

 if you were in a also in a class like 423， we're working on the Excel website。

 the database behind that uses this particular approach。 But as you're designing your databases。

 it is technically up to you and how you want to set it up。

 And so you have that freedom to change that here。😊，Right。

 so when you have this composite primary key situation。

 a row would be kind of like uniquely identified it， uniquely identified by a tuple。 So like 3，2。

 for example。There。All right， any questions here？Eric。And so。There are a lot of。

This particular concepts with database relationships is something that's going to take a while to get used to and to practice with。

 So it's not something， even though we introduce it today。

 because we kind of need this knowledge is a prerequisite to get into some of the things that we talked about。

 it is included here。 But this is something that we're going to build on as you work with different projects as you interact with databases throughout the rest of the semester。

 So if this doesn't seem like if it doesn't click the first time， totally fine， we will get a chance。

 especially in the reading to practice this a little bit。 But the idea。

 the reason why we care to do this and to set up these foreign keys and to relate related records。

 is because it makes retrieving related items really， really nice。 So， for example。

 if I wanted to load， you know， in my to do list example。

 I can go ahead instead of having to manually like search all these due list items and who it's associated with。

 I can just。😊，For example， querying my user and also get all the related to this item to do list items with it。

 And there's different approaches that you can use to really utilize these features more concretely。

 and it makes loading data， managing data very， very very， very easier to work with。Now。

 there is something that we， that maybe we have been hinting at here。 This is this idea of SQL。

 So SQL， we're going to be talking about in a moment。

 It is essentially a small little programming language that's used to interact with a database and to get data out。

 And so there are a lot of features in that language that makes interacting with this better。😊。

Right so one thing that's common is we often have these type of tables。 sorry。

 these types of diagrams that we use to essentially map out our tables。

 And so I have here a representation of what my table looks like。

 So you can see that these representations do not include the data。

 but they more include the structure of my table。 So you can see here， this is my user table。

 It is three columns， I D first name and last name。 But then here I can represent that same thing。

 where I just have my user table。 And then I write in the three different columns that I have Id。

 it's an integer， first names， a string。 Last name is a string。

 And this is also I think the more correct terminology in the SQL world would be text and text。

 instead of string and imagine text written here as the data type。😊。

And relationships are also nicely drawn out where foreign keys。

 you typically draw an arrow from one item to another in these diagrams。 And this is。

 this helps us to conceptualize how all of our tables are connected to each other。哎。

And so what we're going to do here， we have we have slightly less time that I would have hoped。

 but we have some paper。 and so the Ts are going to come down。 going to hand this out。

 And this activity is today using kind of the same model to do in user。

 I would like you to think about how you might create a database representation for Spotify。

 So there are two different tables I want you to create， right， one for a song and one for artists。😊。

And'd like you to think about how you might design to database tables。

 What information you might need to store， what relationship you might need to have to get this done。

 So you can assume to start out with that every song only has at most one artist And then as a bit of an extension。

 you can try to expand upon that and see if you're able to design it such that a song may have many artists。

 Okay， so spend about 6ish，6 to 7 minutes on this。 And then we'll come back together。 Here you go。

 Yeah， thank you。😊，All right， everyone。 make sure that you can continue working if you still are。

 and then make sure to submit the photo to grade Sc for attendance。

 I just wanted to make sure that we all are able to write this down since we are in the last 10 minutes or so of class。

 so。😊，Any thoughts on what we might want to， what columns we might include in in these two tables。

 So I had song and artist here， something like Spotify， any。

 any ideas on what we should add to these tables so we could add。This is very open ended。

 so I don't think there really will be a wrong answer here。给你。😊，Yes， the ID。还有在我。Thank you friend。

Perfect， yeah， so we can have an Id right。 So by default。

 we should have remember primary key columns。 So on all of our tables。

 so I can add I to both of these。 and our Id should be some sort of primary key。

 So I will mark this with a star so that we can identify this as a primary key And then the data type for this could be anything。

 right， So an int works。 I can destroy integer。 whoops。😊，It could be text as well。

 And then you had said title for the song， perfect。😊，And this might be some sort of text based。Entry。

 perfect。Any other， any other thoughts here。It's a great start。Yes。嗯哼。😊，Alright， so let's。

 let's think about this。 So saying song can have a artist I D。Yes， so artist ID。

That makes a lot of sense。 I heard this correctly， right， So you said perfect。 Okay， artist I D。

Right， so artist Id here， right， The idea is that for every song， we have an artist。

 And so we would want to reference that artist from my song table so I can create a foreign key column。

 So artist I D like so as a foreign key column， which then points to。😊，This particular artist table。

 like so。The data type will match。 So the data type here is an integer。

 So the data type here should be an integer。 And we can also add other things。 So for our artist。

 right， you can have a name。You could have maybe like a， like a home。Hometown or something。

 etc cetera。 So any type of information we want to store about the song and our artist。

 we can do so like this。 The main things again here to keep in mind that you should look at are just the primary key and the foreign key column。

 Right， we have Is on both very important。 And then we also have our artist I D foreign key column right。

 Remember that we cannot， we cannot do this the reverse way。 If I were to write here song Id， right。

 What we're essentially saying is that for one artist， right， we're associating a song with。😊。

With that artist。 And so one artist then could not sing many songs。Which would not be good，Perfect。

 let let me erase this。And then did anyone get to think about the challenge part， which is。

Kind of our。Our our the idea where many， our song can be sung by many artists。

 So maybe a collab or something。 any， any thoughts here， if not。 Oh， yeah， perfect。😊，大M。

just the artist ID and the song ID。食所嘅。HaveI think。这个。刚才他。Exactly， yep， so perfect。

 So the way that we would do this is we would have our same type of。

 So we have we'd have an I D here Id here to save time or'll draw right。

 This is related information that we had before。 The only difference is the way that we set up our foreign keys。

 So in order to set up right many too many relationship， we need a third association table。

 And so my association table is just going to associate together one row from song table。

 one row from the artist table。 So this particular table can have a song Id。😊，And an artist ID。

Like so， and these are foreign keys。And so artist ID would point to the artist table。

 and the song ID would point to the song Id table， right。Questions， questions here， maybe。

 And we'll see， we'll see more， you'll see more examples as we go through different assignments and classes。

 yes。Very beautiful spring。Good question。 So like as yeah。should be normalOh， yes， yes， aum。 Yes。

 So enum， like enum types you can put in in there and you can represent those。

 what they ultimately get stored as is you can essentially define an enum within your database。

 and then you can use it， yep。😊，Yeah， good， good question。All right。

So what I want to really quickly briefly go off of here in the last few minutes is just to note here that in order to interact with a database。

 typically we're going to use something called SQL。

 So SQL is a whats known as a little language iss a programming language but with a very distinct。

 small narrow focus， which is meant for just working with data in our database performing those four Cr operations of create read。

 update and delete。 And so you have some SQL like so this is an example where I'm selecting information from a song table And the main thing。

 though， that I want to note here and what our reading is going to be talking about is the fact that a SQL on its own is something that we interact with typically by running SQL scripts except that might not be the best way to directly interact with databases from the context of an application And so the reading is going to be talking about how you there's a new tool a new classification of tool and how we're going to use that tool to interact with a。

😊，Based from within any type script application。The only thing I want to show here real quick。

 in my last two minutes is what a database actually looks like maybe from a user interface perspective。

 So these databases are kind of abstract this process running on a server。

 But we can use certain applications to allow us to see into this database。

 So there is an app that I will recommend in the reading called table plus。

 which I'm going to use here， which essentially allows us to connect to a database。

 and then view its contents。 So you can see here， I have my， I have a database connection。

 where I put in all this information， right， the user name， the password， the database name。

 the port， the host， all the things that are needed for that database URL。😊，And again。

 there'll be more details in the reading， and I can then connect to the database。

 And it's very hard to see here。 But you'll notice that I can have two different tables in here。

 One for artists。 you can see name and origin。 And then we have song。 And then you can see in here。

 and again， unfortunately。😊，I don't believe that there is a Zoom feature in in this app。

 So it's going to make it a little bit hard to see。Maybe I can。There we go。😊，You'll notice， though。

 here that I have a artist I D column。 So I've done kind of the same setup that we that you all worked on in your。

 in your。Attendance check。And in the structure， there's the structure column here where you can see the actual structure of your database tables。

 and you can see that this artist ID has a foreign key relationship with this artist' ID table。

 And so we can load data using and we can interact with our data using SQL if we wanted to。

 So for example， I can run a script on this to select all the songs。Like select all from songs。

 You do not need to know the syntax。 this class will not be。 you will not have to write real SQL。

 but the entire point of this is to show you。 And I think name this wrong song song table。

 And you can see that this gives me back data。 So the goal here is just to know that SQL is the typical way that we interface with the database。

 And you will be interacting and using tools to essentially perform these operations from a more familiar context。

 So you can get started with the reading and then have if you have any questions。

 definitely let us know over in office hours， and we'll see you all on Tuesday。😊。



![](img/99f6f71a2ce3fade6434fad046b355d3_9.png)