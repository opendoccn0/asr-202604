# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p10-Lecture-10---数据库入门--BV1zVAazyExs_p10-

All right yeah， I probably can't play that YouTube video and not get my YouTube video taken down so we'll just skip that part。

 but we watched the Steve BalmerDevelop video lots of I'll post the link in Discord because it's worth watching it and it's just humorous。

 but they did a very good job of。

![](img/c8122350050d57cde087020f74dbc8e1_1.png)

![](img/c8122350050d57cde087020f74dbc8e1_2.png)

Making tools that developers would use to build software that ran on Windows to make people want to buy Windows。

I think that really was like their philosophy here if we make it easy for developers to write software that people want。

If they want that software， they have to also buy Windows because that runs on Windows。

If you think about it， so the key was making an ecosystem that developers would use。

 and that's why they invest so much money in their tools。

And the C sharp language and all these things to get people to write programs that people want to use on their operating system。

 And now done that is actually cross platform， which is really cool。

 They're working on making it work on other operating systems because they realize。😊。

Most end users aren't going to use Linux there's not a big shift of people buying them now some people have bought Chromebooks and things。

 but those are generally garbage and you can't do a lot with them。still buy Chromebooks。

 they're not worth it。But。If there's software that people want to use they want to use it easily and they're not technical folks。

 they're probably going to be running Windows anyway。

 this has been the default operating system for long enough now。

 but they still want to invest in the tooling so people will write software that does cool stuff。

All right。So all that being said so we're moving on to new stuff now now this doesn't have stuff out of the textbook so we've finished the players guide for C sharpp here and again always looking for feedback on that I think he does a great job on putting together a pretty easy to read and follow book if you like doing the activities and checking off the boxes here making it kind of gamified that's super fun and I'm a giant nerd he seems like he's a giant nerd and he answers my questions and discord an over email so I was like that doesn't usually happen with other people so if you don't like it tell me it's totally changeable if you thought it was a waste of your time but if you thought it was worth 30 bucks then also worth knowing。

So we're going to move on to database programming and dealing with databases。

So because our database course is not a requirement for everyone。

 we need to spend a little bit of time talking about what a database is， what it does。

 how it stores data before we can actually go and then。Use our database in code。

So we'll spend some time doing that。 I mentioned， I think during the break。

 I don't know if there's time to get into the project today that I wanted to do for databases。

 So we'll do a shortened version of the database project here just to say you've done something。

 It's not going be super fancy or anything I'll give you like the first part of it and you can just copy off of mine and then just you'll do the next part So I'll show you how it works for one of them and I'll ask you to go do the other one or the other two or three whatever it works out to be here So I'll sort of take you through that way unless you're not building it from scratch。

 you don't have to do anything like that it should work out relatively well for us I think go in that way。

Now， tons of different ways about going about databases。

 but essentially everything in the world nowadays is stored in the database somewhere。

Every application is going to get data from some databases somewhere。

 There's still good use for local files and having a file just on your computer。Still useful。

 but being able to get data from a database， interact with the database。

 run ques against the database， get information out of the database。

 and do something with it in your program is going to be huge。

Because that's where all of our data lives。 So our focus is specifically on relational databases。

 which is the I'll call it traditional database style。

 a transactional database style that still almost everyone uses There are newer fancier kind of databases you hear about things like NosQL or document databases。

 things like MongoDb， other cool hot technologies that are not relational databases we're not gonna to get into those。

 we just don't have the time right now， sorry， but transaction databases are still used everywhere So it's not like they're going away。

 There're just adding new capabilities with the new database tech that we just don't have time to get into。

 but you can do fun stuff with that too。

![](img/c8122350050d57cde087020f74dbc8e1_4.png)

So essentially， if you like Excel， this is kind of a quick easy way to think about a database table。

 so in databases， you store information in tables。

![](img/c8122350050d57cde087020f74dbc8e1_6.png)

So every table you can kind of think of like as an Excel sheet and what you have is you have columns so each column has a specific type of information so I'm going to say this is an ID field here's the first name field。

 here's a last name field， here's a major field right so this might be storing information so I might call this table like student。

This would be my student table so students would have an ID number which is going to be my unique identifier unique identifiers are critically important in relation databases you want to have a unique identifier because this is what uniquely identifies you and then we start talking about relations in a amendment in a little bit this will identify you in someone else's table so they know who you are so we might say hey one。

 here's Eric Ternsky and my major was the deengineering program before I had to drop out。Cool。

 so this is an entry。 So a row then is an entry in the table。 It's a value for each of these fields。

 each of these columns， right， So I can have this is。

 and if we think about this from like an object oriented approach。

 my class defines here my attributes。😊，The row here would be an instance of that class。

 It's an object。So we're going to look at how we relate these concepts back to code because we're actually going to see。

 there's a cool library in donet we can use that does this for us automatically and's super fun。

So we'll put rows in our table here。 Now， the reason why we want unique identifiers。

 and a lot of times you like integers。 If you think back to way back when we said integers are relatively small in terms of memory usage。

 right， I think it's 4 bys for most integers。4 bytes is not very much right when we have billions of byte in our computer。

 So4 bytes is really nice and for storing it in a file somewhere somewhere in a storage system that's relatively small where each character in a string is two Btes for our general Unicode stuff depending on how you encode it So like Eric is going to be two times4 ti is going to be 9 times2 So like 18 bytes for that8 byte bigger than an integer that sort of thing。

 So integers compact really nicely store really nicely。

 So most of our relational database management systems we'll use integers as our identifiers。

 We've got a fun technical term for this。 I should zoom that inside This is going to be our primary key。

 that's our fun technical word for this。 we'll call this a primary key。

The primary key just means this is the main， the primary unique identifier。

 so key is just a unique identifier。So you can have more than one key in your database if you want。

 its as you start getting the fun database theory， sorts of things here， names make really bad keys。

Chsky' is actually relatively unique。 There are not very many Chskys out there。

 and I think I know all of them。There's just not that many that's my great grandfather got out of Ukraine during the Holdemore。

 the last time Russia tried to screw Ukraine over， so there's only so many of us。So。Not too bad。

 but for John Smith。Not good。 right。 So names are bad。

 So some sort of system generated unique identifier is really nice and easy。

 If you look at your U M cards， they all have a student I D number。

 That's your unique identifier in the U M system。Right it's system generated that's seven。

 eight digits whatever happen to be right， and then just the big number， sure， the lower the number。

 the older you are， the longer you've been here generally， right？However that works out sure fine。

 so now what we can do is I can use this unique identifier to reference Eric。

So I don't need to have a copy of all this information， so if I was going to say， hey。

 let's say that let's make a we'll do it。Section the first here。

 so a section table right so information about a section。

 we might have an ID and basically every table I make will have an ID field。 This is a habit of mine。

 I like this approach， not everyone does。That's fine just you know smile a nod。

 so we'll have a course here and then we'll have a semester and then we'll have a meeting day and a meeting time or something like that Sure。

 you know some sort of information here。To track the section。

 so section 91 might be CIS 297 for winter 2024。 it meets Thursday 6 PM。

Or you know any way you want to store this information right。

 but now how do I track who's teaching it so I might have an instructor。

Section here Now what I don't want to do is have to copy Eric Chessky and all my information and I don't want to have to have all of this information here stored in section for the instructor or maybe I should have named about the profit table。

 my bad whatever I don't want to have to store all that again So what I'm going do is I'm going to reference my value here so let me actually rename this one sorry let me call this one faculty。

And I'll just skip the major table。 That's fine。 Maybe I have a department or something。

Put it myself in the CIS。Sure。Okay so for the instructor then this will be the instructor's ID。

 so instead of having to say Eric Schnesky from CIS。

 I just say one and your relational database management system says， okay。

 let me go find in the instructor table the ID of one that should be I guess faculty right I called it。

Fult your idea1。Now， database systems are designed to maintain their integrity When we talk about designing objects and object or programming。

 we encapsulate all of our details， and we say objects should maintain their integrity。

 Dataabase systems do the same thing。 If you say faculty I D number one is teaching this class。

Or if let's say 7， and it goes to the faculty table and doesn't find a 7。

 It's going to puke on you and say， no， you can't do this。

 You can't add this information because it's invalid。Now。

 we know that as a was a foreign key violation。 You' get some sort of interesting error here。

 So when you use a key in a different table， it's known as a foreign key。

 So that's just our technical term。 This is a foreign key。 So it's a key value from a foreign table。

 another table。That's a foreign key。 So you can specify these when you build databases and say this matches over here and the database says。

 okay， I got you， I won't let you put in bad data。 So it protects itself from doing that。

 which is really handy。 So if someone like who's doing data entry。

 who doesn't get paid enough to care types the wrong number in when they're entering who's teaching it will puke on them and say。

 no that doesn't exist， please pick a real person。That sort of thing is good。

 We want these protections in place so people don't give me bad data。

 There's a good rule of thumb when we work at databases， it's garbage in garbage out。

And I think that actually works for everywhere， but it's even worse for databases if you get garbage data。

You're going to get absolute dumpster fire on the way out because you have no idea what's happening。

 right You need good data to go in to get good data， good information to come out。

Super important so these foreign keys make sure we have some sort of good data and then this cuts down on the storage needed to store that information you don't need to have Eric Chski listed every time you teach a class you just say hey I7 I'll be number seven I like the number7 it's a good number right and then we add how about number like 23 we'll add Dr。

 Ba。So maybe he'll teach a class。 So maybe now we'll have a section for this will be number 2 Cs 4。

18，412 So like in the mobile class。 I forget what it is，2024。 He also teaches Thursday night。

 I think he's across the hall。 I need to go bother him at some point。

 And he's number 23 or something。 So we'll say， okay， go find this faculty number 23。

RightNow the problem here with section is， well I've got a course number。

 but there's also like a course description， there's a number of credits。

 there's all sorts of other information that I probably want here。

I don't want to have to repeat that every time。 So next winter。 if I want to say to at C I S 297。

 winter 2025 Thursday at 6 PM fort Eric is going to teach that one， too。

 I don't have to repeat the course description。 I don't have to repeat the number of credits， right。

 All that information， if it belongs to course。Should belong in course。

 so when we do object oriented design， we say， hey。

 all the attributes of this class belong in that class。That can be its own class。

 so we can reference that so we would build another table here and say this is a course table。

So again， we'll have an ID field right as our primary key， we might have a department here。

 we might have a number， we might have a name， a description， and a number of credits。

 something like that。Right， so now course number one， CIS 297， C sharpp programming description。

 yada， yada， yada， we want to hear three credits。没。Cool， so now I can say in section now。

 this will be the course I D。This is course， I D1。 This is one's course， I D 1。 Okay。

 we go add another course。 So  I D2， C I S 418， mobile development or something like that。

 I forget what it was。 Three credits。so now Dr。 Bach can teach course ID2。

 so redundant data is reduced with relational database management systems。

Anytime we have redundant data， we should feel bad about ourselves。

 Just like if you do the same code twice， you feel bad about yourself。 If you have redundant data。

 you should feel bad about yourself。 you've done more working than you needed and the people who get paid the least who don't care at all any time they have to enter redundant data。

 they're more likely to typeple it。I can barely type a sentence without any typos the first time if you asked me to type it three times。

 there's going to be a typo there， let's just be honest， right？That's just going to happen。

 So we want to reduce the amount of redundant data。

 So the more we can pull out into their own entities， their own tables， right their own objects。

 classes。Kin of think of these all similar here entity is the technical term for table。

 I don't know who came up with it， I will just call it a table， but it's an entity。

We want to reduce the redundant data that'll be useful for us。

This is all then one course or one section relates to one course。Now， course， though。

 if I look at Cchar programming has multiple sections where like Cs 200 or Cs 150。

 you're going to have multiple sections， that's okay。 This relationship is in one direction。

So course actually knows nothing about section， but section knows about course。

RightSo in my database， a course will have many sections， but each section will have one course。

 so when we talk about relationships， we get more fancy technical terms。

 we talk about relationships as in a one to one one course has one instructor but one instructor has many course or many sections。

 so that is not one to one， right we might say maybe department might be its own table here。

 this might be a good one here so we can have a department table。Here。Right。

 so we might say here's an ID number， here is a。don't know namee。Building or something like that。

 And maybe chairperson， faculty chair。Thank you chairir。

So the department then is going to have an IDE we might have CIS for the CIS building sure why not。

 I mean， engineering all gets stuck in ELB and IVS but and then their faculty chair might be number 13 or something。

 Ill be Dr。 Zou for us。So a department will have one faculty member as the chair。

And one faculty member can only be the chair of one department。

So we can have something like that if you want， so can you can have one to one relationships most of the time with our databases。

 though you have one to many， a relationship between two tables is one of these things has many of the other thing that's the most common that we have right one course has many sections。

Now we start getting into trouble when we start having many and many。That starts to be hard to do。

 So if we wanted to say section， maybe I had a list for students。ID。

Now we could do this one of two ways， we could say this is student one ID and we could say this is student。

To I D。And this is student 3 ID。And quickly， hopefully， you're going be screaming and saying。

 this is awful。 Don't do this， right， I don't want to have a bunch of columns for N number of students that that's not a great way to do this now。

Going further down database theory， you can get into this sort of thing eventually。

 but that's not a great way to do it。Students will take many sections and sections will have many students。

 we say that's a many to many relationship。So to solve that。

 because we can't do that in database land easily， to solve a many to many relationship。

 we need another table。 We need a joining table that creates a one to many relationship between both sides。

 So what we're going to do is we're going to add an enrollment table。

So we're going to have enrollment。So enrollment， again， we'll have an ID， it'll have a section ID。

 it'll have a student ID。And then you probably even have like a grade。

As we know what grade you got in this class here， so section number one for student number one right and we I don't know if you got an A and C sharp。

 reach out， do you have an A now？And then enrollment number two is section number one。

 student number two， maybe they got a B in C sharpp student enrollment number three。

 section number one， or maybe how we say this is section number two。

 student number one is in another class they're in Dr。 Boss class。

 so we'll see that one section has one student and one I I' say one enrollment has one student and one enrollment has one section。

But a student can have many enrollments， and a section can have many enrollments。

 So we take the many to many relationship， and we add another table there in between。

If you like pictures， when you can draw these things out。

 they're called entity relationship diagrams。

![](img/c8122350050d57cde087020f74dbc8e1_8.png)

I'm weirdly fond of them， but that's okay。 So we might draw this as a picture like you've done a little bit of UML class diagrams。

 those sorts of things here， so we say this is student。And this is section。Now。

 when you draw things with entity relationship diagrams。

 there's a couple different ways you can draw them because why not have multiple ways to do the same thing We're developers So generally we will call this crows foot notation。

 It looks like a crows foot for many relationship here as just three little pauses here。走。

One section， if you follow this relationship， will have many students。And one student。

 if you follow this relationship， will have many sections， that's the many to many relationship here。

Right， that's no good many。To many。Can't do that So what we're going to do then is we're going to add that other table。

 So we're going to make a different table instead here。 This will be the enrollment。

This is the money table， right， this is where we get your money。

This is the business office's favorite table， so one student will have many enrollments。

 but one enrollment will have one student。 So for some reason， we came up with two lines for one。

I don't know why。 that's okay。 Iops sorry。 Fe that way and one this way。

 So if you follow the direction of these arrows， right。

 section into enrollment is one section to many enrollments， one student to many enrollments。

 But if you follow the arrows out the other way， you see one enrollment to one student right and so one because you have two lines。

 That means one。 It。 I didn't make it up。 I apologize。 and one enrollment to one section。

 So this is the joining table to solve that many of the many relationships。 These are super common。

And for some reason， probably because the day based class isn't required。

 no one knows how to do this out of school when I would interview for entry level developers I ask them about database stuff because we ran a health information exchange with databases。

 to store the data somewhere， people were clueless， and I was really sad。That's okay。

 You guys won't be clueless。 You folks are awesome。 So back in our table then right we have。



![](img/c8122350050d57cde087020f74dbc8e1_10.png)

1 student， one section， one enrollment。 And then we can even store things like your grade。

 or you can store whatever other sorts of information we wanted here。 I don't else we store。

 but probably grade is enough here。 That's probably fine。

 right So we can start filling up all of this data here into these tables and relating them to one another。

 That's the relational database piece here。 one table relates to another table And we make sure we have the referential integrity。

 It's our fancy word for making sure when you have a foreign key that it exists。

 It references something with integrity， you can't have an invalid reference。

 The database's job is to make sure if you say this is faculty idea number number 7。

 that faculty idea number 7 exists。😊，The other cool thing databases do for you is if you want to go delete something and say。

 oh， okay， we fired Eric he's gone here， if you try and delete my row in the table。

 it will puke on you too you'll say you can't delete this because it's referenced by another table。

That would make these sections invalid。You have to go take me out of these first or there's all sorts of other ways to do this here。

Some different approaches essentially just never delete data。

 They will say like yo every table would have a field for active or inactive。And you say， okay。

 if they're inactive， you mark them inactive， and that's essentially like the delete lots of different approaches。

 Again， take a database theory course of all sorts of fun things there。

 but you don't want someone to delete a value that's referenced。 that I think that does make sense。

 right？ Please don't get rid of the sections just because I got fired。

 you would all be really sad if you got deenrolled from a section because if the section got deleted。

 your enrollment gets deleted。Because there's no section for that enrollment to reference。

 you all be really sad， you paid a lot of money for nothing， right？That sort of thing。

 hopefully you don't think like that so far， right， it's been fun right。

So this is the idea of building out tables so what we're going to do and there's lots of different approaches for doing this let me start up a new project real quick here。

 me do I'm just going to start on this and then we'll call it a night probably so sea sharp I want to do。



![](img/c8122350050d57cde087020f74dbc8e1_12.png)

Form app。Sure， we'll call this database。ない全ポ。Excus me。No。In my project。

The way I'm going to go about this is I'm going to add a database file。

 which is not how real databases work， but it makes it really easy for us to play with as a developer without having to do extra other stuff。

In the real world， we would probably have a database server somewhere like when we have here on campus that you would connect to and you would connect to its test to database somewhere。

 It wouldn't let you connect to the real one， but a test launch。

 we'll let people play with that sort of thing。Adding networking on top of this where you have to be using a database we have it just gets complicated。

 so we're going to take the cheap approach and say you'll just have a copy of the database as a single file。

 so a SQL compact database。It's okay， we generally don't use them everywhere。

Having an actual file for that's not a database management system server that's backed up somewhere is bad news right？

So all sorts of other database up here。 So I'm going to go to my project。 and I'm going to go add。

A new item。And I think I have it in here。 maybe actually， I don't remember。 yeah， data。 here we go。

 So I want a。No， I don't want the SQL database shoot， I forgot to look at this first online。Oh crap。

I just want a SQL file。Nope， oh man， where did they go， I forgot to look at this before class。



![](img/c8122350050d57cde087020f74dbc8e1_14.png)

I got distracted。哎红红。To use sharp。Project， what's Google。 I have no shame， no shame at all。

As SQLfil resources。

![](img/c8122350050d57cde087020f74dbc8e1_16.png)

This one maybe created database add table to not have a favor。Using visual Studio？Service database。

Data source。AnOkay， okay， so the data。Sours window。Let's try that。

So I don't only do a data sources and look at that so if you don't have it go to Windows。

 other window view， other Windows data a bunch of different links for the shirt。



![](img/c8122350050d57cde087020f74dbc8e1_18.png)

And we want to。Oh， I did the wrong project， that's why。



![](img/c8122350050d57cde087020f74dbc8e1_20.png)

I think I need this to be the older Windows version。The way they changed in the new donnet。

I'm still not used to my apologies。Let's try okay， let me go make a new project then。

 let's try it again， new project。Can I make a dotnet framework one， that's old， but it's fine。

 we'll try this database example， try again。Now can I do data Okay， now I can get to my data sources。

So。If we're not doing the。Weird version of have our own file here， we can still use the new stuff。

My apologies， but I promise this to be a little bit easier to just have a file here than to have a whole database and seven different approaches to do it。

 I'm partial of this one here。 right， So I'm going to make a new database。

 So I went to my data sources。 I clicked on new on a new database on a new data， sure。New connection。

 And I want a。SQL Ser， Microsoft SQL Server database file， says it're going to use SQL Express。

Maybe nice SQL file here， great。And missing some packet， please install it。Okay， sure。

Data sources for SQLport install。ちな。😀Yeah。😊，There's that one comic there's like someone pointing it。

A weaponap at the back of someone's head， I'm not supposed to say that online am I and there's an next person pointing to them and there's a sniper like way far back and like it's always been this。

It's always been a demo， the whole thing's a demo， the world runs on demos。

Yeah so Scott Hanselman who he's my man crushsh， I love the guy he's awesome and like a super nice person best everyone has ever said that I can tell was doing a demo and like did a little YouTube video about my computer froze during my demo so he got up and like talked all the cool cloud of infrastructure Microsoft has and he was like talking it all because he sells it right that's his job he's like oh yeah I just was able to walk to their computer connect to the cloud service here and hit run and it worked again didn't panic。

And he could tell it he just panicked a little bit。

 but like he did a good job of it and he's talking about how cool it is to use their cloud services。

 but it's like yeah， that's nice like you catch your setup。

 you got the other setup here you just walking on over。

 he's like there's no big deal in the middle of a live demo to like you know 60 different people。

Sure。Don't panic。All right， you on database。We're getting there。If this doesn't go well。

 we can just do it next week and I'll make sure it actually does work。

 but I think this ought to be enough we can get started。Across my fingers。Okay。Data source。

 new data source， new database， new data set。New SQL server database file for SQL Ser Express database name。

 Here we go， let's do let's do college。For you， yeah， cool then。Browse okay。

 so put this in my Github。The wrong documents folder on it。 I have two documents folders。

 thanks OneDrive。给他。Here up 297， and then this is my database example。 Where did I go？真的。

They put the wrong folder。 Where did they put my super project。Daabase things table will try again。

 not in here。I put it in 2023。No。I put it in C 200。

 didn't I Yep I will move this in a little bit here。 but database example try again。 Great。

 So I want to put my database file in my project folder so Github will find it that put it in your in your folder。

 It just it makes you browse the long way。 Windows off is better。Great， easy。

All sorts of other cool things you can do with that're can take a day of this class for database security。

 SQL off is generally frowned upon。 That's okay。 Okay， you the file， please。🎼Next and。

Copy to your project， modify connection yes， copy to the project Yeah， sure， why not？

College connection St cool。College Gen said finished sure， gives me all sorts of other stuff。

Now in my data sources， do I have my。College M DF file。 Here we go。 So here's my database file。

 the college M DF。So this is actually so once I see it in the project view。

 I can double click on it and it opens up in server Explorer。

 not the data sources Doing this stuff and data sources is a you can follow this older approach to do cool data binding stuff。

 really awesome fun things。This should be fine。 We just want the file。

 We're just going to go add some tables here now。 So in the server Explorer for the tables。

 I can go add a table。 and I want to say， okay， this is going to be now the design view for this is a little weird。

 a little slow。 sometimes that's okay。I'm going to change the name。

 So there's not like a good place to change the name here。 You come down。 So you get a split view。

 This is the designer view。 This is the SQL view。 So if you like SQLs code。

 if you've taken a database class before， this might look familiar。

If it doesn't look familiar me at all， don't care。 It's okay。

 Just ignore it except for putting a name here。 So this will make faculty。 So I'll have an I D。 Now。

 columns have specific data types。 This is how databases work here。

 So all of the pieces of information， just like an attribute in a class is of the specific data type。

 So we had strings。 We had floats。 We have integers， those sorts of things。

 databases are a little bit different， but still very similar。 So I'll have first name Now。

 Nchar is a character type here with no more than 10 varchar variable number characters。

 There's a difference here。 And honestly， I don't remember what it is。

 I'm just gonna pick varar 50 and 50 characters is probably enough。Not optimized， but that's okay。

 right， Our goal is not optimization right now。 So and then last name， varchar for 50。

 I'll do that as well。 And I'm unchecking these allow null boxes because I hate nullles。

Just like we can make code knowable or not。I don't want nulls， likenolls are bad。

 you probably have a first name and last name， that's fair for middle name。

 maybe that one should be optional。Sure， right， now everyone's got middle names or probably we going to do that right。

 And then I think we said what department bar chart now that's probably not 50， but I don't care。

 I'm just going make it 50 anyway。 that's okay。 And now' notice there's this tiny， tiny。

 tiny little key icon up here。That means it's the primary key， it shows up down here。

What I want to do now is I'm going to take this column and I'm going to add it so over in the right hand side of my properties view。

 just like when we're doing our UI programming properties says all sorts of other cool stuff right when you click down it here。

 so I'm going to come down in here in this identity specification I'm to come down here and change it from false to true。

And it says， okay， I will increment every one， and I'm going to start at one。 I will seat it at one。

 and I will go up by one every time you add a new one。 Now I can all of a sudden。

 it will give me the next available number。 The database can track that for me。

 So I don't need to when I make a new faculty member， come up with an I D number。 I can say database。

 tell me what the next number is。Which is lovely， right I love when the database can do that because I don't need to worry about it on the application side。

 right， but you have to go and check it and it adds in。It added in an identity， or other defaults。

 I think kept fine， so identity fact y true， cool。So that's good。 So now I'm going to go say update。

So I when it updates， it says， okay， I'm going to go run this script and gets ready to run it here I' going say okay。

 my database。And it goes and does a bunch of stuff here。

 usually it works every often and it doesn't work。You just try again。

 usually it works the second time。二。It's almost sad that was true again。

 we're doing the cheap and easy developer approach here。

 this is not how you build a real production database， right？😊。

This is just for our demo test purposes here。 in the real world。

 someone who has a database server would' telling you what to go connect to。

 Well we don't need to bother than any of that。 Now， all of this stuff。

 then when I made that connection here in my app config。I get this thing called a connection string。

 The connection string tells your program how to connect to this database for local files。

 It's an MS SQL local Db attached the Db file name of college MF in their same directory。

 like relative directory College MDF here， Inrated security is true。

 That means that I'm using my Windows authentication。

 there's no SQL logins here And after 30 seconds， I'll give up this stuff just shows up here。

 We don't need to worry about any of that， though， but it's all out here。

 So if you'd connect to a real database， you would give it instead of this local Db， MysQL local Db。

 you'd give it the server name。This could be either actually service providers out there that lets you host databases on the cloud。

 you've just given their IP address。Or network name whatever they're going to do here right all sorts of fun ways to host databases it doesn't have to be local。

 This is just local for our testing purposes， but now I can see table and I can see faculty So if I go to the faculty table and I want to say show table data I right click on and say show table data I get the table view now it looks a lot like Excel right so I don't need to put anything in the ID field because I will auto increment and now I can add Eric Chsky for C。

When I tab off of the row， it goes and saves， so notice it was read for a little bit here saying。

 hey， we're not ready to save。Data in this cell has changed， not been committed to the database。

 R value was null press the escaped river， It's giving you some warnings here。Sure， so I'll add Dr。

 Ba， CIS once I tab off it adds the next one here， so these are committed to my database so like we do commits in GitthHub。

I guess not even like commits， but same idea when you add data to database you have to commit the data。

 there's a whole process here that's transaction management and databases here to make sure that bad stuff doesn't happen。

 so things happen in commits in blocks。That's about the message we care about。

 You can learn about a concurrency control leader Sure so I have my faculty table so I can go through and add all of my tables here once I have all my tables and I can start adding the relationships。

 So lets go add another table here。 let's add course。 So when we call this the course。Table here。

 of course， again， has IDd。 I want that to be the identity specification here。So if that' the true。

 then we said course had a faculty ID。いアディ。That's an int， right， So the types need to match here。

 So these are important as we go。 And then what else we have we had a semester。

It was a vchar 50s probably fine， and we had a day。Bararch our 50s probably fine。 Again。

 we're not optimizing anything elses okay in time。are 50， there's also date and time。

 but that's a specific date and time like March 1st is a date and time or March 1st， 6 pm。

 so general day and time is。Probably why we want to store these separately right and if you had them in the same field。

 if you had a field that said day and time， it gets harder to get data back out so when you go to register for classes you say hey show me all the Thursday classes。

I have to look through all these fields that say Thursday，10 AM， Thursday noon， Thursday， 2 PMm。

 Thursday，6 PMm。 it gets a little trickier。 still doable。 but then you say hey。

 show me all the evening classes because I worked during the day。

 Well now I have to go through and like split that field up and find the ones that are it gets ugly right versus hey。

 want all the 6 PM classes， you can just search the time field。

 So separating your data out into individual pieces here is a good database design。

 there's a whole process of making sure each field。 Each column should be for one piece of data。

 you don't want multiple pieces of data in each field。 That's all So a lot of stuff here， sorry。

 So now foreign key I want to add a foreign key。 So I'm going to write click foreign keys over here。

 I want to add a foreign key。 And it says， okay， Of course to something。

 So we're gonna go down to our where is it in here。あ。Data comparisons on， and I'll shoot where to go。

Description。I thought I could over here。 You have data Okay， the foreign key is to what。

 So this is going to be to。Change that here， come on。Let me change in here。あ。No。

Where can't I change it here。 That's a annoying。 All right。

 so we can change it here that the foreign key is going to be。My。Faculty ID。

 this is the field in my table references what table， what references the faculty table， what column。

 the ID column。way and then the red lines go away， I thought there was a way to do that in design mode。

是。Harperies。I don't know。 But we can type it in here if we need to。

 I'll look for the shortcut next week for you。 But now we can add that relation。

 This foreign key forces the referential integrity。 If you have the foreign key。

 you can't add a bad value here。 If you don't have it， it looks like it's there。

 But I can put garbage in the field。 So these are important when we design our tables to actually make them here。

 I can go ahead and update my table。 I have course， It says， okay， let's go ahead and update。

And it should just work。Again， usually， usually this works and updates my file。 Now。

 one thing we're going to see， I put in the wrongs stop let me close visual Studio real quick and go move that because I was in my CIS 200 folderder。

 which was bad。Datase example， the first one was garbage， the tri again was the right one here。

 so 297。Okay。あ。Oh， yeah， safe。T it。All right， so now I got it all here。 So I have my。MDF file。

 there's also this LDF file。 The LDF is the log。It's important we want to have this file around。

 so the way databases work is they log everything that happens in case you need to undo something。

Daabases are pretty good at that sort of thing so they keep a log around all sorts of other fun stuff you can do with backups and fun things like that。

 but my MDf and my LDF are my database files， the database file master database file and the log database file and think guess what those are Stan for。

 but if I come check Gitthub now。Here， notice there's no MDF file in here， and it's sad。Generally。

 you don't put these things in source control because it's not source code。

And every time you touch the database， this file will change。

So it's going to have a lot of churn here。 Now I'm going to cheat because I want this file。

 right I want to put this in here for source control， because I want to keep it with my project。

 It's a little bit improper， but it'll make my life easier So if you want to work on this with a partner or even like a group of three or something。

 you want to all have the exact same file you're working with so to do that。

 we need to go up to our Github repository folder and find this little Git ignore file。

 The Git ignore files job is to say， don't add these things to source control。

 So I'm going to go find the MDf file。 And I'm just going to whack these。And say， okay。

 please stop ignoring them。And now back in Gitthub， I'll see， hey， there is a MDF file。

 there's an LDF file， life is good， I can find them。Again， bad practice， we're just doing the quick。

 easy， dirty thing so we can play with databases and have some fun， okay。

As long as we acknowledge that， I think we're okay。 so this is our database example started。

Mample started。Let me commit and push that？So next week I'll finish building this out and I'll show you how we can program in code to interact with our database I'll do the first table and I'll build a whole UI where you can interact with the table and then you'll go do the next table essentially so when we talk about databases there's four main things you do you can create。

 you can read， you can update and you can delete we say the Crd operations。I like Ch。

 it's a funny thing to remember to create data with inserting data into the table reading data is reading data out selecting data。

 updating updating data and the deleting data， deleting data。

So we will be able to do those operations in code。It was super fun so next week we'll tackle that so I got nothing for you to do today I know you have a quiz because we haven't even finished all of our database concepts yet so I'm sure you have lives。

 enjoy your life for a week before you have more work for me that so good。



![](img/c8122350050d57cde087020f74dbc8e1_22.png)

Thanks everybody， it's been fun， I will see you next week。

