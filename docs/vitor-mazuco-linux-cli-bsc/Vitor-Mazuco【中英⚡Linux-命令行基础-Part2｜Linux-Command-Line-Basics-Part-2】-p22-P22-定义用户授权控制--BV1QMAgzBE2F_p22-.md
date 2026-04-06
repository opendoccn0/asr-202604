# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p22-P22-定义用户授权控制--BV1QMAgzBE2F_p22-

Hello to all students。Well， our class is an interesting class；

 let's cover common user authorization controls on our server type。Okay， so there we have it。

 mainly how can we define and control what type of activity each type of user does？

May or may not run on your account type。So we can， since the root Ac has all the privileges。

 we can do practically everything。Ordinary users don't。

But you can define and give some kind of control or some kind of program command， some kind。

Specific command that only the root user can have。Or even a type of user， let's say。

 who can change some things of another user that only。Root user can do this。So we are， let's say。

 delegating tasks and distributing some specific types of powers。

Obviously for certain types of users on our system， on our Linux。So here we have our two machines。



![](img/f988eda3343e4b19eef00b939be6b335_1.png)

Accentor Uuntu will not change anything if it is run in one command or another。

So far it's all the same， but let's suppose that we have our three users here， user I。

 user 2 and also user 3 Who。Was created in past classes。

 so we will work with them here in our system。If you don't have these three users。

 you can create them with Add user as done in the previous classes。Well guys。

 here we have our Uuntu and for example， if you want to run or enter a type。Of user after and after。

Within this common user make some kind of modification or run some kind of command as if it were。

Another user， Linux itself will will blocklock will prohibit。This type of execution， for example。

 we have our root user here。Let's show it to the common user， too。So far so good。

 he can even see here the power to see user too。Now let's run a simple command。

 which would be the PS command， which would be this one here in user one， right？And not user2。

 so it would be more or less like this pseudo minus the user a spacePS。

 it will ask you for the user password。Two， he will forbid you。

It will say that user2 is not on file and this incident will be reported。

The same will be done when using Rocky Linux。We can both。Okay。

 just run the command there that we did in Uuntu Su minus the user and a PS space。

Then he will tell you that there are certain rules， that you respect other people's privacy。

 think about it。Before typing Anyway， the famous Spiderman phrase is not the Spiderman movie one that they even put。

Also on Linux， with great power comes great responsibility。

 so you ask userr2 for his password and he will give you。Bar， right。

 are you going to say that user2 is not in the file， this incident will be reported？So guys。

 it's not the same thing with Santos fedora。Anyway， Linux out there。So if you want， for example。

 to allow Use2 to run the PS command on user1。Specifically， we need to edit this in our source file。

And since we edit this type of file， we have to go to Su， which is a command。

Let's go back to the root user， let's edit the pseudo file。If you edit the C file directly， it won't。

We will not allow this type of change。Do you want to take a test here， look？Can't edit。Okay。

 it's a read only file。However， to edit this file， you can use the visual。Simple as that。

 then you will be able to edit it by default it is the TMP file P。😡。

And you will use the nano editoritor would be the easiest of all。So。

 for us to be able to allow that type of user to execute。PS right。

 so you come here to the end of the line and we're going to put the command that's on our user2 slide。

To execute in user user 1， so it would be like this， user1 would be one， let's say。

A subuser of User 2， Why can Use 2 run commands？About User 1， you delegate the task， so to speak。

For the root user。So， for example， you can not only run the PS binary command。

 but also run the command。Binary any type of binary command or even to change your password。

 for example。So this type of scheme would be interesting here。

 so it would be an interesting security， Sohuh。PS to save on Na， press X and S for yes。

Then you can press Enter。Now， if we do the execution again， it will work。

I am user2 now let's edit the file pseudo minus user1space PS enter the password for user2。Quiet。

The password was entered and the PS command was run smoothly。

Then you ask me if I don't want this password， I want it to go straight。

I don't want to put any password， then you can come back here in the pseudo file。Press enter。

 go down to where we modified our user here。Then you will put a simple command in PSWD Col and WD Co。

So there it is user when using2 to user 1 and PSDB and the name of the binary。

 the path of the binary。PS given an X letter S and enter。

But it will run the command again so you can see your user too。

Now the Sudo U user command is a PS directly。Did you see there without a password， without anything。

 so guys， this type of execution here is very interesting for us to see。Now， guys。

 if we want to make Su always ask for the password for the user account user1。In the system。

 we will have to edit again and put the default user at timestamp。Timeout Ze We can always do pseudo。

 always ask for the password for this type of account。

 so let's go back Leaf remembering that these commands work for both Uuntu and Santos and fedora。

It's here and they are completely identical， analogous things。So let's come back here。So。

 for example， if we want user1 to always ask for the password， then we will put the default command。

It's the Use One command so we can already allow everything。

So here we're going to press controll X and pressentter。Now to do the tests。

 just do it like this I'm zero so we can enter the user。1001 is here， so I'm here。

User1 let's use the command pseudoPSI from PS， so it will ask you for the password or 01。Beauty。

 it's already time to get here。We are in charge of ours Let's suppose， I'll even come back here。

 another configuration possibility， let's suppose we want to give you the bill。

 user 1 the privilege of changing to user 2 belongs to user 3。

That would be quite interesting because you will， let's say， delegate power to the root user。

For these two common users on your Linux system。Let's go back here to the pseudo command。

Then we will make some kind of user settings， which would be this one。

So let's do a simple setup here。Let's take this o out here。So as not to make it so broad。

 let's specify what we want。Use WD， which is the command for us to change passwords。User 2 that is。

 Use cannot change Use2's password and user1 can also change the password。Of user 3 OK。

 so this is the code we're going to enter。Remembering that all these codes are on our slide。

Press control X enter。Only this so we can save now do the tests there。Let's give a user one。

Now let's give a WD user too。Then he will say that you do not have permission to change it。However。

 if you use the pseudo command to invoke the user command。

 it will ask you for your password so you can enter it。123，456， 123，456 all done。

 the same scenario in the south of the country。WD userr 3 Asenddo 001123456-123456 all done has been changed and also user 2。

It's that simple， right people， so whenever you want to delegate tasks to a common user type other than just the root user。

Would have this power， you just have to run or find the binary path of that specific command and do it there。

Determining the type of user you want。You can enter the password， it may ask for the password or not。

So then it's up to you， the administrator to decide。So guys， that's it。

 I hope you enjoyed our class there。How to handle common user permissions in Linux？



![](img/f988eda3343e4b19eef00b939be6b335_3.png)

So I hug you all。