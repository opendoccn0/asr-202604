# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p150-P150-修改用户--BV1bjAgzAEAg_p150-

Hello to all students。How are you guys well， one more class this time it will show how we can make changes here for our users。

In our system， in our database， so let's get started。

 let's basically learn how to use the After Data user command and the Al user command。

It allows you to change， for example， the authentication of your users or their characteristics。

 of that user's resources； it will be in our database， for example。

 you can change its privilege system the。System that he will make his， his access， his powers。

 so to speak within our system。So let's start here doing it。

Here we will create a new user called Use 4 we can work here with a new user。

So let's create here Alter session to be able to create a new user， create user user 4， and the same。

ABC， password， semicolon and let's give him， for example， are big ones so he can access。



![](img/51a94501d579c01b07bcaae56ceddb1b_1.png)

Who our sequel？Here is our login power with our altar instruction。We can， for example。

 change the user's password， so what would it be like in this case。

 here the command is exactly the same， it only removes create Use Al user， but the rest is the same。

So it's very simple here in Oracle to alter user， then you put your username here。In this case。

 it's user4 or any other name identified by， that is identified by and put your password here。

All done so already changed， very simple， shallll we take the test， let's log in here。

Let's get out of here。Let's take our SQL+ here。User 4ABC password we can log in here。

I think I wrote it wrong。04 and 04 ABC password now gone。So then all set。

 this is a way for us to log in and change our password。Just a single example。

 we also have another option of leaving it as a lock， that is， leaving it as our user。En blocked。So。

 with this， for us to be able to log in， it will give an error。

 and unlike the Gr session which he cannot access， in this case it is blocked， he。Can access。

 but because of the block he can't， he can't anymore。So if the command alter user username。

Same thing as the name account lock。Leave it blocked， remembering to do this with the system。

 obviously。So with this our user will not be able to access or it will appear that he will be blocked。

Let's do a test here， let's go out here and give the SQL+ user 4 ABC password。

It gives you the message account is blocked。So with this Week can Block Access T our user。

It's a different error， the blocked account is not from grand section。

 and therefore we are unable to access the system。And to do that， to be able to reverse this。

 we have to enter the system again，6 DBA and change the word lock to one lock。

The command is the same altar user。Your username is the account unlock command。With this。

 we will be able to make our change here， our login。Quietly user4ABC password yes。

Run the tests on your system so you can check it correctly。Well， we have another type of change here。

 which I have already done in previous classes， but I。

I will repeat for questions that I find very interesting。

 which is the author or the password so it can expire。So for example。

 you have created the user password and everything。But when do you use it。

When you use this type of command， when that user tries to log in again， it goes too。You can log in。

 but it will ask you to change your password right away， so Use 4ABC password My password is correct。

 but it says the password has expired。

![](img/51a94501d579c01b07bcaae56ceddb1b_3.png)

So you have to create a new password for it and the person who will create it will be the user。

 obviously。AB， Pass A B Pass That's what's interesting when there is a change of employee or finally。

 when there is some type of change of department。You don't need to remove the user， just say so。

Just use another user， right， guys。And then the user goes there and changes it later。

So I find this part of the Oracle system very interesting。Well guys， we have that too。

I will also define this later， but just to get ahead， we have the so called profiles。

Here in our database system that defines a profile， so to speak， we create a user。

In our Oracle system， it creates a profile called the standard or default Pro。

It will return a default profile。So if we log in， for example， to the system。

 there in the system and run this command here。Let's see the user we created。

User 4 but you can see other users too No problem at all， let's run this command here。

What is this here？4our， we can see your profile on your profile。

You can see that it always uses the default profile。But we can change that。

Remembering that these profiles of studying further ahead are the focus of this class。

 and how can we use Alar userer？How can we change our profile and not focus on the profile itself？

So what would it be like， in this case， we will create a new profile so that we can change it later。



![](img/51a94501d579c01b07bcaae56ceddb1b_5.png)

Remembering that we will review this later。So let's create a new profile here called Test。

Here it is OK， I'm going to put this code here which is C， which is2 sharps or T Tactau。Anyway。

 it's C。2 hashtag is the name you want， in this case it is a test to be able to demarcate here， okay。

Then create profilefile。Let's create a new test mode here。

 later we will look more deeply into profile。This part here doesn't interest me。

 then we will study this from here。What matters is changing the profile？So coming back here。

 let's create a new profile， profile， text and profile created。Okay。

 now we have to assign this new profile。We created our user 4， so our new user that we just created。

So in this case， this command here profile puts here the name you created along with the C with2。

Hashtags。This will always remain。What changes is here， Test， test a profile。One profile2。

 whatever name you want。This has to be there， this part here must always be maintained。

Including for removal as well， we'll see later。So let's change our user here。

Let's change our profile。User test has been changed。

Let's preview that select command again so we can see if it really was。Or not exchange。

 give the command select user 4 look here， we change default which is the standard that the system uses for。

This test here， we just created it。That's how it works。This is how our setup works。

You give a select Sessions command as well。Here you can see there how。



![](img/51a94501d579c01b07bcaae56ceddb1b_7.png)

User 4ABC password。We do not have any exceptions to this command here。So how can you do this。

 you can create a new function for it， a new role。So what would it be like here we go there。

 create a new role and grant a user。Rolls2 we'll talk more about that later they would be papers too here in our post we are going to talk about profiles。

 and about roles， OK， but further on the focus here again is to use the Al user command。

How can we change our user's default profiles？

![](img/51a94501d579c01b07bcaae56ceddb1b_9.png)

So let's get out of here， let's go back to the DBA。Let's create a new role。It follows the same。

 the same concept， you have to use C for access， tags as the name。

And let's give it some permissions here， like createreate Table， Create View， among other things。

For our profile here， for our role， we will create， remembering that it is not a user。

 it is a role that we will see later on and then we。

What are you going to do then we will grant this profile this role， so to speak to our user user4。😡。

Which is what we just created， the command is very simple， this is it， Grant puts his full name here。

OC21，114， which is the user we created。If you want to do the evoke， same thing。

Swa a grant for the rival， who can give you an S here。Let's give SQL+ here。

Let's go as user 4ABC password correctly。Now let's see。

 let's change that same select command that nothing appeared now。



![](img/51a94501d579c01b07bcaae56ceddb1b_11.png)

Now I'm doing my role right， which is what we created。



![](img/51a94501d579c01b07bcaae56ceddb1b_13.png)

We can also create other roles， other super roles that we will see later。Don't worry。

 we'll study this later， which is calledS。It's super。Let's give him all the privileges。

 great privileges， and the privileges we studied。

![](img/51a94501d579c01b07bcaae56ceddb1b_15.png)

And then we'll give him this role here， which is our super。Exactly。What are we going to do next。

 let's define a default function， let's take him out of our pattern， we created it there。

 let's leave the default pattern here which I think is more interesting。



![](img/51a94501d579c01b07bcaae56ceddb1b_17.png)

![](img/51a94501d579c01b07bcaae56ceddb1b_18.png)

Let's log out， let's log in again as Use 4ABC password and the scene that I created and let's give here the。

Our select command。

![](img/51a94501d579c01b07bcaae56ceddb1b_20.png)

Here， now， yes， I have superpowers here。So guys， remembering。

 recapitulating that our class was just so we could learn how to use the Alar user command。



![](img/51a94501d579c01b07bcaae56ceddb1b_22.png)

Later we will look at other things properly， but with it we can grant roles， take away roles。



![](img/51a94501d579c01b07bcaae56ceddb1b_24.png)

We can grant a profile， remove a profile， among other things。

 this makes it much easier to work on a day to day basis when creating Gnt permissions。



![](img/51a94501d579c01b07bcaae56ceddb1b_26.png)

Instead of creating a large one all the time， one for each person， create a profile。

 a role with the that you want， and then assign it to the user。This saves a lot of time。

 we'll see that later， but it helps a lot and makes everyday life much easier。

 but you have to manage multiple users at the same time from multiple companies， multiple sectors。

 so this is extremely essential。So that's it， you liked it。

 if you have any questions ask them on the course forum。

 our commands are available there for you to copy and paste。

Be careful with copy paste so that it can help you in your learning。So that's it。

 I hope you enjoyed it and see you later。

![](img/51a94501d579c01b07bcaae56ceddb1b_28.png)