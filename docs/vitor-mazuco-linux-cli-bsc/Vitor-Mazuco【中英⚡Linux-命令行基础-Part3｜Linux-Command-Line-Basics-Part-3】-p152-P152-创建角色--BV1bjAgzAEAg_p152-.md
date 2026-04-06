# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p152-P152-创建角色--BV1bjAgzAEAg_p152-

Hello， all students。In this class， we will show you how we can create a new role， a new role herein。

Our Oracle database， it's that kind of role， it's basically a function， so to speak， a paper。

This makes it much easier when granting privileges， we see this a little in previous classes。

But in this class we will see in more detail what our command would be like。

Our C role syntax is the name， this role here we can translate as role or function。Anyway。

 it's basically a way to make your permissions easier。

So instead of giving specific permissions to each user， you create a role that only wants one。

Roll and with it， you can do all the permissions。If you want to revoke some type of permission。

 and then you assign that permission to the user directly。

And automatically all the permissions that were given to that role will be given to the user This makes everyday life much easier；

 for example， you have many employees， several employees。

 you have some kind of privilege level or access so you can create an administrative role。

 you can create a more basic role without creating a role just to access a certain type of bank。

Of data or access a certain type of table in a specific user。

So you can do all of this to make your authorization much more interesting。We also have。

 if you want to identify by password， it is also not used very much， but you can do it。That's it。

 and also use the NotIdent function， which is also not used very often。

 it is a function that authorized by the database that received this function does not need a password。

 to enable this function， which I think is the most interesting。

 because the person already has the password。It already creates automatically。

 so let's come back here to the practical part。Let's go back to the system。

 let's create a new user and assign a new role to it。Let's create one here。Roole test。

Or any other you want to create？So create a test role so we can create it。And let me clean ours here。

Screen here Let's create Let's give our grant so what can you do with it？Give specific select。

 insertt， updatedate， some type of table from some other user。So for example。

 here I'm going to create a slightly different way， all GiveGant。

 I will give permission here for the select， insert。

 update or delete commands in the table one from the other。User User1 So look how interesting。

 so I'm going to assign the test role， not a specific user。

Then I will assign all these permissions here to a user， and they only apply to this table。Here。😡。

From this user here， that's all。So I gave all these permissions to this role。

 and then what do we have to do？We have to create our user and assign this role to this user。

Otherwise it will have no effect， so let's do the test here， shall we？

Let's create a new user here User does。You can put whatever name you want here。Let's put a password。

 normally A BC， password， any password you want to give and let's go。

 give the user the session so he can create a session so he can go so he can log in。In our system。

If you can't log in， we'll log out here。Let's now test this is to use 10。The BC password。

Now let's try to query our database now that we have managed not to give any type of function。

Select from Its 001a table1 of user 1。You can see it does not exist。But I know it exists。

I will run this same command on the system， so let's get out of here， let's go back to the system。

Our administrative user is let's run the same command。Let's run select Use table1 here。Exactly。

 so it exists， how it is， as I said， it's just not a sign to our user。

So to solve this is very simple， we will use the Gr command。The name of our role for us test user。

 which was the one we created for our user。10。😡，Are you successful Excellent， let's run it。

 let's even copy the same command here。Let's go out here。

 let's go back to user 10 and user 10ABC password and run the same command， OK。

Now we have the permissions。We can also see our role and we can also do our select role test here。

 that is。

![](img/afa93a6dde9b94dfcf6a9b75419be62d_1.png)

My user that I am logged in with at the moment is user 10 and belongs to role test。



![](img/afa93a6dde9b94dfcf6a9b75419be62d_3.png)

![](img/afa93a6dde9b94dfcf6a9b75419be62d_4.png)

To the test paper and everything you do to configure the rock Gr to be rolled will be automatically。

Affected for that user automatically。Exactly。So guys， that's it。

 so it's just one more class so we can learn how some other classes about this work。

But it's very interesting， very important in the administrative part for us to know about this。

 so that's it， let's move on to our next class。

![](img/afa93a6dde9b94dfcf6a9b75419be62d_6.png)