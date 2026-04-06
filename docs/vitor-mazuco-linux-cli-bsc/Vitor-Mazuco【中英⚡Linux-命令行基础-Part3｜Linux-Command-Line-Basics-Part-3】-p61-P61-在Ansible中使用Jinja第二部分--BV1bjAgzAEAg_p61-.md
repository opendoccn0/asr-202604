# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p61-P61-在Ansible中使用Jinja第二部分--BV1bjAgzAEAg_p61-

Hello to all students。Today another class here， this time we are still going to talk about our module。

 our Ginja。And now let's do the copy and paste part of a file itself。But let's update some things。

 because our MTD2 MTDJ2 file has this format here。From the start date and end date of a date and time and even the format itself。

We can change that， we can replace， for example， the local variables that are here。

 which are our variables， date start date and end time， start and end time by more。

 let's say external variables。So how do we do this？We can change our file here。Delete here。

 leaving only the start time and the end time so we can get our file in a way。

Remote from another file。Here you can keep basically the same thing。It won't change at all。

 and here it is ours。You can also put it too。This way we will also get the DN and the IPV4 address。

 but here we。Can change， and what do you mean？Can we observe our local variables and leave our variables in our file？

So let's change our update MTD file here。Let's use our variables here instead of leaving them here。

 because imagine you keep changing them。Here and moving。

 just by moving here you can already change all our files So what would it be like here below we will place our vs that we have already placed in previous classes。

 which are the。R variables。So look here， varrs the variables date start time and time。

 and our UTC parameter would be our time zone。Time of the country， you are here。

You can leave it exactly as it is； you are using the source template。They take it away。

 the file here for you can create it and the privileges can also be maintained。

So basically we change our variable， leave it here and put it here。With this。

 what can we do make our variables much more interesting？

We can create our files and now what are we going to do？Let's do it。

 creating a host template hostst file。In the last class one said that we can copy the host's file just like we did at the beginning。



![](img/04520b774ad766d9716844e9c658de6b_1.png)

We had to enter each IP address and name of each machine。

We can use Ping or even use SSH directly without needing to enter an IP address。Well， let's go。

 let's do this， let's keep it all automated， copy all the IP addresses in your name， obviously。

 and paste in。All our machines on all our hosts。We have few hosts here， basically four hosts。

 but imagine if we have 50 hosts or 100 hosts， so 100- 100 machines managing this。



![](img/04520b774ad766d9716844e9c658de6b_3.png)

So it's a lot of work， so let's create a model here。Let's go to our template。

 which is called J2 Hosts。So let's come here and create a file calledHosts J22 and then it will create our files。

Let's leave a warning that it is an auto general file。It will be an automatically created file。

No problem。We will always leave our local IP address。This is not a good thing to change。

 because otherwise I can't ping or use local hosts。So this is mandatory in all。The host files。

And what are we going to do here， Let's do a loop， remember the eye we used in Shell script。

We use this in other things here too。The eye is an interaction。

Let's take all our faces from any group。This group of ours is this one， look， Al and everyone。

So let's get all of our groups here， you can change the group here if you want。😡，For example。

 I want the database， if you come here and put database there。

 it will only interact on these two machines。Here is Dbug and DB2， for example。Right。

 or just on specific servers。You can。Exactly。So this is our interaction here。Let's get it here。

 let's use an IF host here， so we'll get the name of each one， our host name for each one。

And here we go with our facts。Let's leave it within our facts。

 Let's also get our IPV4 address from each one， from each host。And finishing our end if loop here。

And our end for。So we can change the settings here。So this is basically a loop that we do。

 all of this is there in our documentation。So you can interact with each line。

Take each one and copy so basically we take a loop here。

 we take IP addresses from all over the world， we take the host name。

 from everyone and we created a complete file。With this type of comment file here。

 with this type of IP address， they all have to have。A local host address。

And let's put all the IP addresses here of all our hosts。So that would basically be it。

This will be our source， it would be our template。We have to create our file here we create the updated MTD file。

Now let's create another file called Update Hosts。Would it be our file？

So let's create our updatedHost file here。And let's add。And update the host's file hosts。

Here the same thing is from our other update， so nothing new。We call it a template here。

Our template source is destination。Remembering that all our others already have this file。

 so we are going to overwride it。So you have to be careful to see if there is anything important in these files before overr。

Otherwise， it will give an error， otherwise it may give an error， you。

 or at least you can erase something that isn't。So， very important。

 so you have to be a little careful here when writing files。So that's basically it。

 let's update all of our hosts， grabbing all of our host names and IP addresses from each one。

So it's going to be really cool， really interesting。And now， let's remember to save our files。

We made several edits here。Sure， save them all。

![](img/04520b774ad766d9716844e9c658de6b_5.png)

Now let's run a playbook playbook。Update hosts。PressEnter， Let's give some facts here。All done。

It seems like it was quick， but it was just the creation of a file。Now let's do the test。

 let's see what our hosts file looks like。So to remember， our file in our notebook is like this。

And let's put it here and let's see the hosts。Our web host host1。Look how it turned out。

It looked like this here， that's why I left it here in a comment。

 because in the She files it's like that。You have to leave it like that。But look here， 127001。

 which is the local host address， perfect local host web and the addresses of each one's kisses。

Look how interesting I'm on Web1。So I'll put the other three that are left。

 which are Web2Dbug and DB2， which are all here automatically。

So look how cool it is that Web2 wants to view the file。It will also have the same result。

Here's Web2 That is， I will get the WebA debug and DB2 with all the IP addresses。

Imagine if the IP addresses were changed too。For example， I change the IPV4 address， for example。

 another important scenario here， so imagine if， for example， DB1 changed address is no longer 103。

104 for example， I'll have to go to each machine and change this。It's very tiring。

 so with this I can change everything in a very practical and quick way。Now。

 if you really want to make sure everything is okay， let's do it。Let's log into it。

 let's SSH into Web， web 1 and let's ping Db2 here so we can see it。Look how cool， see。Is it working？

So I'm not on my web machine one。And in R D be a ping。If I'm going to give a cat。

 I really want to visualize how it turned out。Look here at our file。So our change， our copy paste。

 was successfully made。We managed to make the change and they are all working now， Web1， our Web 22。

Let's take our Web2 web here， a right Ping DVDB2。All of them working。Let's CAT hear successfully too。

Then you ask me， but sometimes the formatting of a file is different。



![](img/04520b774ad766d9716844e9c658de6b_7.png)

Red Hat， Uuntu， Debian files， Then you come here。Since we have already created the file。

 you put it here for our hosts or for the specific host for the。

Uubuntu hosts per Midwest or Red Hat host。You can also make personalized changes here。



![](img/04520b774ad766d9716844e9c658de6b_9.png)

If you want， is that okay， as it applies to all types of Linux systems。

 there will be no problem here。In this case， right here， so guys， that's it。I hope you enjoyed it。

 if you have any questions， just ask you can do it on our course forum。



![](img/04520b774ad766d9716844e9c658de6b_11.png)

Remembering that all these files that we used here are all available for you to do。



![](img/04520b774ad766d9716844e9c658de6b_13.png)

The download there for you to follow step by step， so that's it， hugs everyone and see you later。



![](img/04520b774ad766d9716844e9c658de6b_15.png)