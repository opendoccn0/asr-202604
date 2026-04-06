# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p123-P123-AWS准备--BV1bjAgzAEAg_p123-

Hello to all students， so let's create it here。The first step is to create an account on our AWS RAWS instance OK。

 I'll give you the link so you can access the AWS server。And create an account there with your email。

 your password， and maybe AWS。Also ask for a credit card for future payments if you plan to use one。

Then you can use it。But initially， as far as I know， they don't charge anything。

Some services are free and some are paid services， but only if you greatly exceed your usage of the。

Your free limit。But you can quickly create your account for the rest with just a few clicks and a few steps。

You can create your AWS account， your instance， so it's very simple， okay， then let's go。

After you create your account， I will give you a link on how to create an AWS account。

It's not difficult， just manage， have an email， a password， manage2 factor authentication。

Which is important to increase security。He also asks， as I said。

 for confirmation of a credit card registration。Okay。

 I created a virtual credit card and I left it blocked so that no one comes。Type of cost。

 but here are all the costs they provide。Then， after that， you enter your platform。

 log in and land here on the homepage of our AWS console。Okay。

 it may be that depending on the weather， our course may be a little different。Some。

 some parts there。But it's very simple， AWS is not difficult to understand。

 it's very easy and it's very easy to use， move and， as I said， it is the most used。

All over the world， So is there enough there？It is quite easy for us to understand。In today's class。

 we won't go on for too long。We will create a user in this class that we will create our user here in our AWS。

When you create a user the first time you log in， you always work with the root user。

 let's say it's the user who has superpowers and that's not what we're going to work on。

We will have to create a user that has certain usage restrictions。

These are users that we are going to work with here。And we will also later index them to heaven。

The sky， your credentials， are terraform。Because it is important that he has limits， common user。

 so to speak， so it's the same as our Linux server。We have our root user。

 which is the server where we can do practically everything。

And we have our users with very limited powers who can do some predetermined things。

So here in our Owez， it's the same thing。The logic is the same， we have our rootot user。

 and then we can create new users。Common users for testing， users with well。

 with very restricted powers。All right， so let's drop down here to our consolesole homepage。

When you log into AWS， you will be taken to this page here。Okay。

 let's see here in the search section which is easier and let's look for the word I am how I am。

It is our user who has our restrictions。It is the user who has identity access management restrictions。

 which is a specific service to be able to。Manage， manage our user accounts as well as their permissions。

User groups， how will it be accessed remotely？So let's see here， in the search part， right I am。

All right and quickly Okay， you can see here it even has the new features here。

Which is a matter of user permissions here？Politics and everything else， It's easy， easy。

He already does ours here， our direction for our own account here， for the creation of。

Our panel here。Our user group uses political roles。And here we will create our users。

And we're going to index a restriction policy on it。

So you can click hereUse or you can click here as well。Whatever， OK users。

And here we don't have any users created。Everything is free here。And let's create a new user。

Then you can put his name here， so here is a rule only uppercase letters， lowercase letters。

 numbers and some types of characters。Special characters such as a period， and its sign。

 a positive equal sign。It has the hyphen。How to test？Then you put whatever name you want。

 putterraform， put whatever name you want， Okay， come here next。She will ask for permissions。

 the permissions， let's choose the policies directly here。About a WS。

 he has several types of policies ready here。We don't need to create from scratch because it's very boring。

 so let's look here at attaching policies directly。We have a lot of policies here。

The bunch of policies， OK， several， several and several， there are more than 1000 here。

 so that's a lot， no need to worry， What do we need here？

Our policy or its name is administrator access。So he writes here administratorist。

What about the first Access administrator？So we can select it here。You can even click。

And what are his permissions？What are the permissions， what can he do？Full access， the resources， OK。

 the political versions， so you can analyze and see all of this beforehand this is what we are going to use。

So you come here and select it。We even have our Lio demas here， the Jason version。

 he has a Jason version here to see what our policy is liked。How is it here look。

 so you come here and click on it。😡，It's here。As R Jason says， our version， and that's it。

 let's just go to him。Initially， only himself。Here below， click on Next。If it's in English and Read。

 here's the user。He will have this permission here。

So that's what we need to do is create a user or create user in English， and that's it。

 it's already been created。Our user with these limitations with these access policies here。

 what's missing now is to create access。That would be our login ID and key。Okay。

 there's no point in accessing my key because right after creating this class。

 I'm going to delete it。So there's no point in not being able to do it。

Then click here on the user again。Here you have a brief summary of our user。

 the date and time it was created， its permissions in。Policies， groups， tags， in short。

 everything else。And now we need to create a type of access here， the access key。Okay。

 we need to create an access key， which is a code， it's like a token。

 it is through them that we will access our terraform through our login， so to speak。

So it would be a login and password， it's in quotes here and be careful。Save him。

 Save it in a safe place on your machine。Okay， save it somewhere that is not accessible and is very safe。

You have to be very careful because if there is any improper access and it uses the resources。

From AWS， you will have to pay the bills， so be very careful。

So this is a kind of warning that I give you。It is very important。

 so we will have to create an access key， we have several types of keys that we are going to place。

 you have a third party application service running outside of AWS。A local code is a CLI。

 which is a command in the interface， among others。

We're going to use a local code here so we can use it as an access key。Which is a local development？

We will develop our  Terraform file on RP PC。On our computer or on your laptop。

 and access will be local to remote。So let's see here local code and click on ours。And wow。

 in the risks that it can provide。Description value。

 then you can put a value that you will use to be remembered。For example， terraform。

 that's what we're going to use it for， obviously。So let's go here and create our key Okay， so guys。

 be careful with that key。Here is a key code and an access key。ClickShow so you can view it。

There are several codes and as I said， be careful。Be careful with your access key。

There are not all the best practices here。All warnings and respect these warnings， okay， people。

Take care No， it never stores it without formatting。😡，Take care。

Do not leave these types of codes exposed， the exposed key must be left in a very secure manner。

 there are applications that store this。Some applications that store passwords securely。

So be careful with that， that's fine， you can also download the file to Excel。CSV。

 it is also possible。And you can show and copy， it is only shown once。You can't get it back later。

If you need to create another access key， then be careful， don't lose it。

You can create another access key， he concluded。He warned， I didn't visualize it。

 I kind of lost the user。And here it is， look， the created user already has a key。

It has never been used， an access key， if you lose， you have to create another one， so guys。

 that's it Okay， here's our user。There's even one here， our DNA， which is our access。

Everything is fine here， these codes are important。

 we will use them in the next classes when we work with our terraform。So our access key。

 our user code and everything is ready。So guys， that's it， if you liked it， it's very simple。

 let's move on to our next step。Class now， our terraform and with our configurations and installation。



![](img/bc7fbc86fe4e91296edb6c96ec5ad452_1.png)

So that's it and see you later。

![](img/bc7fbc86fe4e91296edb6c96ec5ad452_3.png)