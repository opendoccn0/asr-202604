# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p149-P149-撤销权限--BV1bjAgzAEAg_p149-

Hello to all students。How are you guys？This time we are going to tell you about how to revoke the privileges that were once given to the command。

Revoke， which is this command here just for you， even the syntax is the same as Grant。

We can revoke it， take away the license that was given。

Here you have the privileges and objects of some type of user。That's the parameter。

So it's basically the same logic that was done that was given。



![](img/62b68c845c3a35d2b39484f6237ed60a_1.png)

So， for example， if you want to revoke user privileges or revoke all of them， you use the。

Revooke privileges command， revoke all privileges given to a user。

Then he practically goes back to square1， then you will have to do the grant later if you want to give it。

 including during construction。Of sessionsession so that he can log into the system。

So first thing I have to do is let's do a test here。

Let's create a new user and change the Revocation section。

Let me do an alter session here so we can create a new user。Create user 3。

 it is without the same password。Continuing here with the same logic that we did in the last class。

 we will give him some grants。Create session。Let's also give him a grant of permission。

A C table construct， creatingating tables， then we will give another one two。

 which is so he can do the commands。The objects in this case select， insertt， update and delete。

 which would be the search query the insertion。Place items in tables。

Update you change something is removal in which。In each other user's table。

That I am already theoretically invading the space of the other and of user one and his table one。

Okay， so this is table1 Okay， aren't all the tables correct for our user？3， so user 3。

 he has these kinds of powers here。In these， in these， in this table here of this specific user。

So now the user can do a lot of things and can create his own tables， log in and edit them。

Other people's tables。Shall we do a test， let's log in hear from ours。

User3 wheel there in the SQL+ command their Use 3 ABC password。And you can log in。

 we've already done that too。We can do a create table。It even gives a select here on user1， table 1。



![](img/62b68c845c3a35d2b39484f6237ed60a_3.png)

Look， how cool。So here I am with the power to view other people's tables。

Created there by other systems。

![](img/62b68c845c3a35d2b39484f6237ed60a_5.png)

But let's did it here， let's give it a touch up， let's start here。

 so I have the permissions very explicit here。Shall we go back to DBA？Let's take a look here。

So what is it， it's pretty much the same thing。You use the same select insert。

 updatedate Dele user1 commands as user 3。Okay， it's the same thing， Just swap Grant for his rival。

But logic， the concept is the same。From our commandGant， Sho， let's go back here to our user。

3 let's get out of here from DBA。Let's use here Use 3ABC password。

And if we give that command on the select side， it will give an error。

From the user table one that we made， then it will give an error。It shows you here the name。

 the error code that worked correctly。

![](img/62b68c845c3a35d2b39484f6237ed60a_7.png)

Then we will revoke the tables issue as well； let's go back here。

 let's get back to you the same thing。There is a difference here we use the container or if there is more than one。

 globally。So we will explain later what this would be。But just so you're aware。

 you have to run this command here， because it's a kind of configuration。That global， let's say。

 so you have to do the total revocation correctly。That's the difference it makes for our customer。

 Let's put it this way。The biggest difference， but the rest of it back here is exactly the same as do it。

So it won't change much exactly。So I played createreate Table if we go back to user3 again。

 user 3 ABC password。If we try to create a new table。It does not give。

What was expected that privileges are insufficient is fashion？This was missing our other focus。

 which is your place。Why not， let's revoke it here。

 let's take away his permission to create session to log in user 3。Keep the container all。

Let's see here if it really was， I won't even be able to log in anymore。

A BC user password is correct and the password is also correct。

 but it will not be possible to log in。So that's it All right guys， so it's pretty easy。

 it's very simple， it's the same as our command grant。But you will remove the acquired rights。

 total removal with arrival or in a way。Specific to what you want。All right， so that's it。

 I hope you enjoyed it， we will continue here in the next class。



![](img/62b68c845c3a35d2b39484f6237ed60a_9.png)