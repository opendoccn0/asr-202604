# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p07 P7 自动化备份 [BV1QMAgzBE2F_p7]

Hello to all students。Well guys， starting another class here， our news section。

Let's start creating script files here in a more useful way， that is， things that we will。

Actually use in our daily lives。Fileles， automation and everything else with our Shell script。Well。

 to start here we are going to work with a backup file， an automated full backup。

We know that backup is a very important thing and this really prevents data loss in our system。

So knowing how to backup， knowing how to create backup files is a very important thing for any type of of Linux Systems administrator。

So this time it won't be any different。Let's use the TAR command again for this。

 then the TA command will be responsible for us being able to make our backup file。

And let's give a brief recap of what our command is； we've worked with this before。

We've already studied it。So， for example， if we are going to use our command TA。

 the name of our file is the directory。And our targets file。In this case， it's MZ2。

Then we can have a backup file very quickly and easily。If we had an LS。Here's his size；

 it is even one of them。One of the options for us to use。We have several options as well。

And even throw it to a null directory。Redirect all error files to Nll。It is also an optional one too。

We can avoid all error files and we can save diskspace too。

It is something very important because it will save space， save HD； Furthermore。

 we can achieve much better compression。So by using the less option。

 we can see a very big difference。If we are going to use the GZ option。

 which is the most used or by minus one of the most used types of compactors。That we have there。

 that in the Linux universe， you can see here the difference in understanding data， you see。

So it really makes a big difference， it is a type of file that is a type of command that makes a lot of difference in our daily lives。

 because we。Can significantly reduce disk space。So let's start here， so let's basically create this。

These are good practices， let's create a single， exclusive directory for all backups。

This directory can be an external HD that you come here to save in a more dedicated way， anyway。

Any type of place within your system？I'll save at our file。Okay。

 it will be this type of configuration file here that we will save and we will do here。

Let's MKDIR it Gu， let's create a file called backup。This file of ours here。How will it work on it？

Here you will list all your directories， files， and short， all the places you want。

Download your files in a much more practical way。So instead of changing this in our shell script。

 we will use it。This file of Rs is over here， you can do all your configuration and management of directories or places that you want to do。

Our file is fine。Continuing here we have that， if you also want to make it accessible to a common user。

On your Linux and the user so he can have access。But he now has unique and exclusive access to this directory here in our archive。

So by default， I'm working as Ro user。We can change this to grant special permissions to regular users。

So in that same scheme， how does it work， let's create a group。We create a group called Archivver。

I don't know a group you want。Let's give access permissions。Our command group is ours。

The group of our name。The responsible directory here。Oops， show remove here。

And this can give you a less LD for you to see here。Do you see here the responsible group。

 and we need to change the permissions here。In fact， if you want。

 you can obviously add the common user to the responsible group。

So that it is quickly accessible and use a mod to later change our command。Now。

 our group is executable to read， write and execute。

It wasn't there before Now all users belonging to the Archives group can make all the configurations。

Possible within this directory here on our Linux。

![](img/6f5a85e37448ac16632dd2300905eb98_1.png)

So once that's done， let's now create our file， our Shell script。I'll give it as a name， as a backup。

So let's rename here Sish backup name。

![](img/6f5a85e37448ac16632dd2300905eb98_3.png)

This will be the name of our backup file。Sish Let's create a brief here， a brief header。

 and let's set our current date so we can collect。And set as a single file。

This also helps a lot Let's define the name of our file， which is GZ， which is the name of our file。

He is actually a GZ， because our command let's use this nomenclature and configure where they will be saved。

Let's define where the configuration files and the destination file will be saved。

Remember at the beginning when we created our backup？

So instead of changing here within our script which files our directories will be。



![](img/6f5a85e37448ac16632dd2300905eb98_5.png)

Saaved， we just have to go there and change it。I came here to change our file and that's it。



![](img/6f5a85e37448ac16632dd2300905eb98_7.png)

Moving here it automatically changes here in a much more practical way。

 so that's the best configuration practices here Okay now let's continue with our script。

 let's put an IF block so we can make sure that our backup file exists or not。So it's basically one。

A check。Obviously， it doesn't exist。Because we are going to create it in a unique and singular way。

 and if it doesn't exist， it will output our file and continue our script。

There it is Now what are we going to do， let's do a check， create some settings for our file here。

Not here。So we have some optional variables here。There goesIt will always start by reading line 1 from our configuration file。

 was our configuration file， this one is everything okay， this is our backup file。



![](img/6f5a85e37448ac16632dd2300905eb98_9.png)

![](img/6f5a85e37448ac16632dd2300905eb98_10.png)

Correct， here， the first line is this one。Then he will always start reading from the first line。

After that， it will do a redirect here to the standard input for our name in R。Configuration file。

 which is our Config file name。This one here is the configuration type of our file name。

And then we have our red command here。This red command。

 it finds a new configuration file record for us to read and it will return。

Zero output value for success and one value， some other type of value or other type of result otherwise。

 may have some kind of failure， so this is our configuration logic。And after that。

 we have here a wild block of damage that we will create a list of files for backups。

And inside it we will put another IF instruction so we can do all our reading here。Our file。

Let me see here if。Here so， our entire configuration block。Then it will read file by file；

 if the file exists， it will add its name to the tallest。If it doesn't exist。

 it will issue a warning here， which is obvious。So that's why it will include file by file in our configuration。

And with a record of our archive， we test its existence。Using here the minus F and minus D option。

 so this very important part， OK， it's the least option we have here。

It allows us in addition to the existence of our file or directory to return a status here。

Nonze said that we can use our entire if statement as true。So that's basically what was done。

 our configuration is to obviously provide some help， so to speak。We use our file variable in。

It is added so we can tell exactly what the line number is in our configuration file。

That contains an incorrect or missing file or directory。There it is， he will then read our file。

The next record， and finally it ends our wild block here。

And now we have our last configuration block， which is basically our file。In fact。

 our tar command minus and minus size of， which would be ours。



![](img/6f5a85e37448ac16632dd2300905eb98_12.png)

What was our file here that we made？In this configuration you can see that the comparison was actually much smaller；

 here， the size here was really much easier。

![](img/6f5a85e37448ac16632dd2300905eb98_14.png)

And in this configuration， okay， here we have our destination Would this be our variable here where it will be saved？

And our Sp， list the name of our file that will be used with this nomenclature here with the date included that it was。

Printing on the spot。So guys， this is our configuration file so we can now do our tests。



![](img/6f5a85e37448ac16632dd2300905eb98_16.png)

Now let's make our file executable。If it is not executable， then in that case。

 it is already executable。It might be green here。If you don't have it。

 you can run a command CH mod OX and run it here。Then it will create our initial configuration file here and will' make all our backups。

It really can take a while。If you have some type of directory that does not exist。

 it will throw you some type of error here。Or some kind of alert。

And now just wait for our script to work and copy one by one。

And after a while you generate our backup file here。Once our complete file is finished。

 here you can see that it is basically the same logic as backup。



![](img/6f5a85e37448ac16632dd2300905eb98_18.png)

![](img/6f5a85e37448ac16632dd2300905eb98_19.png)

Finished and shows our file in destination which consequently our destination is。

In our archive directory， so if you are going to give an LS command。Our file。

There's one thing missing here， the size of our file。

 directory and everything else that's already configured。Okay。

 obviously it depends a bit on the size of the file or the size of your directory and that。

Can directly or indirectly impact the time and size of your backup。



![](img/6f5a85e37448ac16632dd2300905eb98_21.png)

All right， so that's it， you liked it and let's move on to our next class。

