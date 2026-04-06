# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p147-P147-创建用户--BV1bjAgzAEAg_p147-

Hello to all students。Guys， another class where we're going to show you how we can create a。

New user for our database， so we're already moving forward here in the administrative part。

 and in this class we will learn how to create a user。

 username and password so we can log in Don't just use Sasaddmin there we have it。

 but create other banks， other users to manage other databases。Manage tables。

 so user is a very easy and basic part too so we can finally divide the。

Access to our instances of our Oracle database。So your syntax is pre straightforward。

 it is basically almost the same as other databases， it won't change much just to see how it works。

So here you have createreate Username， you put the name identifydent password here。

 there are some optional ones here。

![](img/d72f08e2f16a4886cb8e1b337943a415_1.png)

That we have to have。The default space， in case you want to specify which space it will work in。

Size quota What will be the size of the quota if he can use the space completely， if he can't。

 anyway， there is？Here is a part that you can make the limitation or not。

So leave a limit or you put the size limit on it。Here in the profile we have a profile， so to speak。

 that limits the database resources or。The password he can exceed。You can assign a profile。

We will create that， then we'll take a look later， but by default it will do it。

It will use the default profile password experience。It will expire the password， for example。

 you create a user for a new employee。Finally， you create a new user for 011Ba。

 a new administrator who will manage it in UP。O password expert。

 so let's go and give the guy your login and your password is this。When he enters the platform。

 it will automatically ask him to create a new one A。New password Okay。

 this part here is quite interesting。Finally， we have count lock unlocked to unlock access or block access that it has correctly。

So let's get here， let's start our creation here。So let's use a Create user here。

But before we can create it， I'm an SYS admin。So in the administrator user， we use Alter session。

Let's change our session Oracle Sc Tru is a hidden parameter that is where we define it so we can create a user。

From the user ID， otherwise it will give an error。Use this command here before we can create the Al session Now yes。

 let's create a new user here， for example， create userr Vor。The username id I。e with password A， B。

 password。All done， it was created let's now list our users that are working。

Run this command here that is available for you to do the copy and paste。It will list all the users。

 profiles and usernames that we have here。Default space here right， some users's profile。

 username De。

![](img/d72f08e2f16a4886cb8e1b337943a415_3.png)

The space is our username that we have here。

![](img/d72f08e2f16a4886cb8e1b337943a415_5.png)

Look， here's Vor， do you see here？

![](img/d72f08e2f16a4886cb8e1b337943a415_7.png)

So this here is our user that was created。Then you can see all the user lists。If Vor was here。

 he automatically capitalized it correctly， now we can try to log in， but it will give an error。

 we'll show you why。Let's give a host here， let's enter the SQL command。This is on Linux。

 I went back to the Linux terminal， I'm going to run the SQL+ command， that's it， nothing more。

 he will ask for the name Vor and the password， which is ABC。Password， AB， C password。

He won't be able to get in This is standard， that is， you need to give the C station privilege。

 that is， you need。Create or release access in the Oracle shell。

 because by default everything is blocked。So what do we have to do。

 let's come back here to you and let's create。

![](img/d72f08e2f16a4886cb8e1b337943a415_9.png)

We'll have to change。Our session here only gives grant permission。



![](img/d72f08e2f16a4886cb8e1b337943a415_11.png)

So we can do our configuration。Then we will study about Grant。

which is basically giving permission grant permission and revealed that he will revoke it。

 so let's give him the concession that he opens， that he can open a new session， that is。

 that he can。Log into the terminal Just that， the Gr createate session is the username Nothing else。

Let's run again only Command SQL+， and the name Victor A，B password。All right。

 I connected it correctly。So this is the setup， let's use a password， wait and see how it works。

We'll have other classes about users， but let's go with the basics。



![](img/d72f08e2f16a4886cb8e1b337943a415_13.png)

Here I will create one。Remember to use Alder session。

 we can change it here in our session called VorR2 with the password。Wait， for example。

 you call a new employee there， a new collaborator， then change the password。

Any password for him to later change when he logs in。So create userr VDorR2 is like this。

The same password is use the optional password， Wait。So we can see。

 obviously we're going to give the grade one R great。If not， it will give an error， obviously。

 and we will view it in the select command to see if it really is； Our user was created here。



![](img/d72f08e2f16a4886cb8e1b337943a415_15.png)

Why doesn't he appear here？Because he didn't perform the operation， he won't be able to authenticate。

If he doesn't， if he doesn't authenticate， if I don't change the password by default。

 then we're going to exit here。

![](img/d72f08e2f16a4886cb8e1b337943a415_17.png)

Let's run SQL+ and VDor2 correctly。This is our new username and password A B， password。Look how cool。

 I'll say it's not a mistake。It would be another warning because the password has expired。

 he logged in， now he asks you to change it， then he asks you to change your password 1，2，3。

Let's give here a BCA password， ABC password。All done。

I have successfully changed my password and now I can log in。Let me see here。Victor 2 ABC password。

All done。I logged in successfully。Now we can go back to the DBA and run the same select command to see if it。



![](img/d72f08e2f16a4886cb8e1b337943a415_19.png)

Is or is not on our list。Look here。Do you see here。So this here is our new user， VDor2。So that's it。

 I hope you enjoyed it。It's just a basic part of creating users that we have here in our Oracle database。



![](img/d72f08e2f16a4886cb8e1b337943a415_21.png)

So that's it hence the basis for everyone。

![](img/d72f08e2f16a4886cb8e1b337943a415_23.png)