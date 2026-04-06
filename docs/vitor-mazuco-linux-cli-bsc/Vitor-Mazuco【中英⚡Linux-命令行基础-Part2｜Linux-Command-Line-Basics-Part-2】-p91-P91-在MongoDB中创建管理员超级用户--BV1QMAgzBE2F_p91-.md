# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p91-P91-在MongoDB中创建管理员超级用户--BV1QMAgzBE2F_p91-

Hello， everybody。

![](img/b9b8803e719875b71d7234c8523d310c_1.png)

Well our class for today， Intering， very important。

 let's work with users and permissions and authentications。In our Mongo DB， So guys。

 we know that by default， guys， any type of user can enter our database。

MonggoDB data without any type of restriction， without any type of authentication or verification。

 Pass verification is just the person entering the access key in MongoDB itself， and that's it。

 they can now。Fully access all data databases， collections， documents， everything。

So if you go here to enter the MongoDB key， you already have access to all the data。

Documents and everything else however，Gy our class today is in the next class。

 we will work more with access restrictions。What can or can each user do？

So let's work with authentication。We will also work with authorization in addition to authentication。

 which is a simple username and password。Each user will have to have a usage restriction。

 what they will do， what they will be able to manipulate。

Which databases it will be able to manipulate or not， it will only be able to read。

 write and execute， update。So that's all folks By default， MongoDB comes with zero security。

 it comes completely open， it doesn't have it by default。When you install MongoDB。

 there is no authentication or authorization required。So everything can do everything。

So all users who log into your MongoDB can do everything without any kind of restriction or some kind of authorization。

 but in our class today we are going to reverse this whole situation。

 we're going to make MongoDB much more secure and much more， let's say。

 reliableable for you to use in your day-to-day life。

 even more so in this internet world where all the security in the world is still not enough。

So let's work here， let's work on MongoDB。If we want a security mechanism， the documentation itself。

In the DB Bank， it is called a standard。What is what MongoDB。

 which is what we will work with authentication， so let's also work with authorization So these are the two words we are going to work with。

 so guys， first of all， our class today， let's create an administrator user who would be the root user。

 a super powerful user who can do everything in everyone。This is important。

 all databases must have at least minus one type of this type of user and other users。

With lesser powers， that is the security standard among all databases。

And that's what we're going to create in our class today， in our MongoDB， so， guys。

 our class today is in the next class we will create an administrator user。

 so an admin user and then we will create secondary users for applications and systems for your customers。

Systems and that these must be accessed in a very restricted manner。So for example， you have there。

 so we will create an admin user with all powers， and let's create other users with lesser powers or limited only to that client's databases。

Specifically， for example， let's create a user for an e-commerce website for example。

 so this is quite interesting， but guys， before we can start。

 we have to keep in mind here the let out。Here we have to keep in mind that when we are going to work with security by default people in this field。

Here security is disabled。Lno Mongo Db Mongo DB Conference。So what would this be？If you guys。

 leave a comment。Here in your。In this file here， that part of the security。

 no type of security will be implemented。No type of authorization or authentication will be performed on your MongoDB。

 even if you try to create it， so guys what， which one is ideal， we start。

 you comment on these two parameters here。Then when we create the admin user。

When we create the entire admin user， we come here and return to this one。

File type and comments so you can enable the security that we will do from now on。How are you guys。

 so by default we go， if you have disconnected， please comment these parts here， saveve and exit。

And restart your MongoDB Then you run System CTL reload MongoDB to restart your service。

So let's do a system， CTL， restart， MongoDB， and now what can we do。

 let's create a DB directory in MKDIR。If you haven't created what we're going to create here。

 let's create MKDIRDB here and let's authenticate。The path Mongo is like this。

All these commands are in our file， okay， so we have our PID files here。

The port that is running the debate 64 B host Mongo1。We have them all here。

Our Mongo DB initialization exits automatically。He leaves here， he finishes it。

Now let's get into our Mongo DB。And let's do the creation here。Now we can run other commands here。

We can， for example， view the existing databases in our MongoDB， for example。

Use the showDBS command to start seeing all the existing databases。So we have some here。

 we have some types of databases here， the show DB admin， which is already created。

It already comes created by default Config also that has already been created， local test。

 so all of these are databases already created by default in MongoDB。

 since none of them have any kind of considerable volume。

 even for you considerable volume now will do what？

We will use the admin database here so we can work with admin users。Then use admin。

Let's view all users with the show Use's command so you can view the users。

If there is any type of user， you can see that it does not exist or you give show users。

 nothing returns to us this is where we will create a specific user。

Let's create a variable first here， variable var variable the name you want to use。

User username admin and password 12，3456。But you can obviously change to a much stronger。

 much better password， and here's the secret， the roles。

 functions that will be given to this user can be more or less restrictive。

RestrictiveHere we have the word role， which would be paper or function in Portuguese。

What would it basically be， what can the user do within his Mongo Db， what can he to hear？In short。

 if you read it in English and translate it， you will be able to get a good interpretation。

User admin in database that is， the name itself says it is an administrator user who can have。

The function to manage any types of other accounts。

So he can do what he can manage any type of user and delete， delete， modify。

Or even mess with the privileges and authorizations of any other types of users in any。

Database types within that MongoDB， so he's very interesting for that reason because he has a real power like。

Very comprehensive。So that's why the admin user for him is equivalent to the MySQL rootot user for the Postgres user。

From Postgress to the root user of Linux itself。So he is the super user， but we have to create it。

 Nothing comes everything， nothing comes ready。DB， unlike the other types of databases out there。

 here is the name of the admin database。Then you press enterter here。

Now we have to do create the user even if it is not saved yet。DB create Use user variable。

This one hit center。Add user， so we have successfully added our user here。

Remembering people that this role here we have several types of roles。We can see， okay。

 this is here in our link。We'll see later。We have several types of roles。

 several types of functions for you to provide to a type of user。So this one is the most complete。

 but still people， our admin user cannot read or write any type of data in databases。

It can only manage users in your database in your MongoDB。But we can do that， we will do that。

 in fact， in the next class， in addition to having the power to manipulate any type of user or creation。

 he can also create。Delete and manipulate any types of users from your MongoDB。

 we will also give the power to the admin user here so that he can erase， delete write。



![](img/b9b8803e719875b71d7234c8523d310c_3.png)

Update any data types in MongoDB collections or documents， making it vary。

More comprehensive and much more super powerful， but remember， people， this is an option；

 I am not obliged to do this； MongoDB gives you this high level of flexibility to do whatever you want。

But guys， it's a safety tip that we're working on in our class， right guys？

We will continue in the next class， but just to let you know。

 we leave here all the commands that I worked on in， our class and our supplementary file。

 including the reference links for this and the next class。

So I suggest you read the reference links as well so you can get a better idea and a better understanding。

Knowledge of what you are working on in class today。So let's go to the next class。

