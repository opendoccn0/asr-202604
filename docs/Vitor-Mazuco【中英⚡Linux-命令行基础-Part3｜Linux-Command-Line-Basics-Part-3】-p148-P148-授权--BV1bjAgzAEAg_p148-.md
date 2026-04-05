# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p148-P148-授权--BV1bjAgzAEAg_p148-

Hello， all students。This time we're going to show you how to use the gradient command that we used in the last lesson。

So Grant， which is our command here， which is a command just so we can grant and give access。

To something， for some user access to log into the system， some type of access to view。

To set something up， so it's a concession and a permission， right， that we're giving here to our In。

 too。

![](img/eaf466c8de794aea8cf3d7d5bfafef50_1.png)

Our users within our system。And we have two， two main groups。One is that the commands he can use。

 for example， createate session， he can log createreate tableable。Can create tables， create view。

 can create views， our DBA procedure is sizeip， so I'll leave these two for last。Okay。

 but these are the main ones used by common users， so these are privileges that are given。

Also we have some objects objects， these are insert， update， index removal and execution commands。

So we have a few types of objects that we can provide。In other words。

 if we were to basically look at what its syntax would be， it would be more or less like this。

So you give the grant command， you put some kind of system privileges that would be one that would be。

One of these here too， you can later place some type of object here that may be specific when giving it away。

A grant。Then you put hereUse， any user， any user of your system with the admin option as well。

Is an administration option？Basically， you want to be able to perform some kind of configuration。

For example， you allow him to give Gr a rock that he will study later for some other user。

Write or change some type of privilege or authorization required to be able to access a certain thing or remove some。

Type of privilege so it would be just another administrative task， okay。

 so this is pretty interesting。

![](img/eaf466c8de794aea8cf3d7d5bfafef50_3.png)

We'll show you how we can do it here in our terminal。Let's create users。

 let's give them some permissions， let's see what they can see and let's see。

Let's see the errors that will appear here in the system。So let's start here。

 let's create a new user so we can do our user1 tests。Any name you want to provide。

Let's change our Oracle script session here， we brought something we did in the last class and we're going to。

Create a new user， Cate user， there is no password。And let's give that one to him。

Now our first grant is the session， right， to be able to log into the system。

 to be able to log into the system。Successfully and then we'll log in to user1 and see what he's capable of doing。

Let's do it step by step。And obviously， when we create it， we give it all the permissions directly。

So we gave an edit， let's give SQL+ and user 1ABC password correctly。

And now let's do a command that he doesn't have permission to do， for example。

 create table to create a table。Here， you can see it here， there was an error。

 there is no such privilege。We can even see what kind of privilege we have。

You can run this command here， look。You can see that I'm logged in as user1 and he has the privilege to only access the system called。

From createreate sessionession， then I can log into the system。That's it， nothing more。

 so we have to go back into the system again and give him more privileges。In this case。

 the Cate T command Que of tables。Let's go out here again， let's go into the DBA correctly。

And let's roll another grant for him。That grant will be thatGant Cate Table。

 let's give him permission to create tables for the user， a certain user that we have。Here。😡，Come on。

 let's get out of here at West， and now let's do in Sequel again。User 01ABC password。

We can go in here and now， yes， we will run the command we gave previously。Create table table。

 any table。Just a test really， and it was created successfully， our table okay。

 so let's look at privileges again。Give a select here。

Previous you now have two privileges one is where Create Table。So these are the two we have。

So if we want， for example， we don't have access to an insert。

So you have to give another kind of privilege again。We only have these here。

 but we are not allowed to make inserts。So we'll have to go back again and make our Alar user right to change R。

Account of our tables。So we'll have to go back there again。

And we will have to use the Alar user's command to let it use the unlimited quota。

You can set a quota， but generally no one uses a specific quota。Now we're going here again。

 User 1ABC password and now we will insert it into the table。It's just any insertion。Okay。

 it doesn't have to be anything。Now yes， now I can run our insert again and do our insertion correctly。

Now let's go let's go， let's do what we're going to use， do a test， and create a user with options。

Administration with admin。So what were going do， let's go back to the system。

 let's create a new user here， and let's create a new user called userr2 or whatever you name it。

Wants it to be given。Let's run Al sessions and let's go from here to create User2。

There is a password here a BC password quota at the limit。

Then we're going to give our createate session user2 here。Exactly。

So and then we're basically going to grant the screen clearing privilege here。

Let's grant the Create Table user system privilegevige here。Let's basically give user one here。

Let's give user1， which is what we already have user2。Okay。

 but I'm going to switch to user1 so he can do the settings for user2 and he。Go。

 he will be able to grant privileges in this case I didn't create table。

 I only created session user2， so I'm going to change the。My user1。

 I'm going to set it up as admin options and then I'm going to log in as user1 and give the concessions to0。

One user2。Exactly。Now let's go out again here。Let's get into SQL+ user1。

Let's play as user won the password。And let's give a Gr options command here。

Grant table user2 look here the。So now userr1， he already has a certain kind of power here。

Basic power obviously， administrative power only， of course。

 a system level at a much lower level here， but it is already。Something。

So this is a way for us to see how it works。Let's go look at Select there to see what your permissions are。

Nothing has changed； the privilege is the session E OT。

 but we know that there is admin options in our table。Now let's go back to our user。2。

User 2 ABC password。And let's create a create Create Table table2 command。

You can see that it was successfully completed here。Well guys， so that we can finish here。

 there is one more option that I want to pass on to you， which？Is the command that is a privilege。

 a grant here called selectlect and Table， which allows users。That select data from any table。

 from any database schema， including others。Users Okay， so it's one。

A permission that allows you to view other users tables， other people's tables。

From other companies anyway， so you can do it too。So， for example。

 let's log in as user 2 and select as table 1。Usesr1， it will give an error。

Let me see if I'm already on user2， I'm already on user2。So just run this command here。

 select asterisk from an user1。Table 1 is what we created at the beginning of our class。

You can see we don't have our permission。It will give an error， so what do we have to do？

Get out of here， let's go back to the bar again。Let's do a select end table to user 2。

We can grant permission to all tables in the system。

Let's go again as user 2 ABC password and I'll give the same command again。

 which is the select command。Now I can see the contents inside it。So guys， that's it。

 I'm glad you liked it。So this is a basic grant setup。These are the concessions you make。

 we also have the Revol option， which we will study in the next class， which is the opposite。

 which is the option to revoke the option of you taking away the concession。

 taking away the permission that we will see， so that's it down with everyone。



![](img/eaf466c8de794aea8cf3d7d5bfafef50_5.png)