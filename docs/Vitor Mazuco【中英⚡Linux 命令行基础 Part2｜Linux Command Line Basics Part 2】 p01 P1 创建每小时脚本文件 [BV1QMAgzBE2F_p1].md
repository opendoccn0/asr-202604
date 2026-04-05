# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p01 P1 创建每小时脚本文件 [BV1QMAgzBE2F_p1]

Hello all students Well guys， this time here we are going to work with our backup script。

 we are going to work by。Our， that is， we will want to automate our backup file every hour。

It will record our backups in a predetermined manner with date and time。So。

 instead of being able to create a single file and put it straight into our files directory。

Right that we created， we will divide it into folders and within each folder the day of the month and the day and time and。

Configure everything in a very separate way so let's do it。

 let's create one more directory here within our files directory for now we will obviously。

Give all groups permissions to this type of configuration for this type of directory。

See here our directory is configured in respecting permissions。

Let's finish with a 775 to be able to leave it in executable mode for all permissions。Reading。

 writing and execution。This directory is very complete。

 in case you want to move our backup files as well， which？These are our files that we made。

 do you remember our configuration？You can give a CA command here so you can view it。

 you can move them within the directory。So we can move the file we are going to within our directory。

 within our folder。Select here so we can configure it if you want to， obviously。

 also change our files， just come here and change the file。And your directories。

 as you wish here are the directories， in short， all the paths that you。Please make the change。

The previous files you can remove。For us to be able to。

 there is no problem here in already configuring it very correctly here。



![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_1.png)

Now let's start creating our file here。Let's open our script here。

Let's create another script that is basically the same as the other one。

 except for the introductory part。

![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_3.png)

The beginning of it will be different， so we're going to put our best here， our traditional best。

And let's define our file here。So let's start here with our variable， which would be our variable。

 our Linux path。So it would be the full path， such backup file。

 which would be our file that we moved。

![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_5.png)

Okay， so you can check it out here。Our path is clear。



![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_7.png)

It has to be here， our complete path。Now let's define the location of our backup files。

So this was our configuration file， where we defined which directories will be chosen。

So in the file that is a directory behind this one。Now let's do A let's check the day of the month。

 the day， the month and the current time of our machine。



![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_9.png)

So remember to use the date command here to see how it's configured。



![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_11.png)

Through this configuration， the date and time will be implemented here。

And then we'll create a destination directory for each day of the month and for each day of the month and month of the year。

So everything is configured， everything is separated through our variables here。

Do you see here variableable day variableable， which is monthth is our base。

 which would be our main file， our directory？Main of our backups in our destination。

Our destination will basically be the same directory。But with the name and team this time。

 so our team would be the full date here。Well， obviously it's our strongest compression。

Where it has a better result and our script does exactly the same thing as the last class。

 so there won't be any changes。Here， so it's going to be exactly the same thing。

 our main script will have all of our statements。It will make sure whether that configuration file exists or not。

Then it will read line by line until our configuration file， it will read our record and loop again。

Our while loop from what we've already seen will read line by line， directory by directory。

 file by file。File and will compress all of them。Initial file are tar。

Here it is important to note that it is the greatest compression and that's it。

And our destination is configured as the destination here， which would be our variable here。

There you have already changed our destination to a variable of other variables。Basically。

 this would be our day， month is our base。It would be our base directory， so to speak。Well。

 said that would be our main change from here on out。

Here is the new configuration so we can leave it running。



![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_13.png)

Okay， let's do our tests here， let's see if it really works， let me go back here to our directory。

Let me find our file here。Sish， it is already executed。Executable， but let's pretend he's not。

So let's use the command H mod or+ X Let's see here our date date， our date on。

Here in the exact month so we can configure it。And let's leave it here executing our configuration。

We can see how it will turn out Well， it'll take a little while。

 depending on the amount of files you have。But we are already creating our files and backups here。

It worked here， now let's view the finished backup。Our resulting file。

 it shows the full path of our file today is the 18th day of the  eighth month。Exactly， August 18。

So the date was perfect， this is created automatically。

 you don't need to manually create directories for every month， every day。

It is not created automatically。And our file here configured its time。At 4 pm， he started the backup。

It's 4。41 pm since it started。The backup is then configured correctly at the hour and one minute。

So it's here， separated nicely。And since the name is the same。It's the initial name。

So when you go to Give it， it will list it exactly by hour， by hour。Okay。

 so our backup is configured correctly。Let's visualize here， let's go inside our directory。

The key here is 008。A directory was created 0838 right day 18 day 18 and here are files。

 so it will be created back up every hour， then you。You can put it in a Chron tabab， for example。

 then you can put this script in a Chron tab so that it runs hourly。This script is now ready。

 configured and ready for our use。So guys， that's it， I hope you liked it， just to the tests there。

 any type of。You can ask any questions or doubts directly on our course forum okay， hugs to everyone。

😡。

![](img/cebad5303f1c0b30fd0e2eac5d5bd3fa_15.png)