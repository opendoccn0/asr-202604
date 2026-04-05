# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p29-P29-提取已修复问题--BV1bjAgzAEAg_p29-

Hello， all students。 How are you。Good people in the room today。

 we will learn how we can extract problems or fixed bugs。In a versioning type with git itself。

So let's see here， In practice， it is very good for us to confirm when we are going to fix a type of bug。

 write a commit， a confirmation message saying that that type of problem， that bug in short。

 that was reported。By someone， it has been fixed， this is really nice to keep everything more standard。

And good practices。What we say we say we fix a bug， we always use the string fixed bug colon。

This is a standard message is a good practice that we use followed by a bug identifier。

A number of that bug。In the last part of our configuration， we can see how this works in practice。



![](img/72195a261954e049c99466601c6b7b8c_1.png)

We are going to use a program that uses Git， which is eclipse。It's a very good eye。

 it's completely free， open source， and only serves to help you develop projects。Cs in short。

 all types of programming programs， or at least the vast majority of them are reserved， okay。

 they have several projects that use eclipse for us to use。It is very equivalent to visual。Studio。

 so it's more or less a competitor。And I is very good。And obviously。

 in its configuration section it uses Git， among many other projects。

He also uses Git to be able to maintain or work on his programs there。

So here are all the eclipse git repositories with all the configurations。And versions are here。

And we will use it so we can study in this class here， not only in this class。

 but in the next classes as well， we will come here to open our terminal of our Linux Let's extract Shall we give away a clone kit。

 so let's extract this project so we can view it here。



![](img/72195a261954e049c99466601c6b7b8c_3.png)

It will create a directory here called DJ Kitt， here's our little project。It might be a little heavy。

It depends on your internet， but we will clone it here in our repository so we can view it。

Our setup here， so once that's done， we've done our download。If you want to try it out， we can reset。

 for example， our output on our master branch。Let's go into the directory here in J。J Git here。

 we have all our repositories， all our configurations， and even the folder。Main one。

 which is where we are going to work a lot。Then we will be able to if you want to do a reset。

 you can do a reset in your master directory， then you can do that。

You can set your radio or your header here with a commit， a different one here from Snapshot。

And we are ready。We could search the log for commit messages， for example。

Let's limit the log so we can examine the history since the last tag。So。

 in order for us to find the last tag， we have to use the Describe command。So with our describe。

 we can discover the last tag we have。We have a lot of information here， one of them， for example。

This version here goes up to R。It would basically be the latest version， version 3。102 and so on。

We also have the number 96 here， which would be the number of confirmations since the tag。

 so here's the number 96。And here we have the current commit。In short， it would be OB14A93971 OK。

 so you can view， for example， this type of bug log。So we can find out how many bugs were fixed。

So how can we use it， let's take a look at our logs， obviously。So we can use GrP， but with Grs G。

 we can filter。So with the Git Lo command， we can locate our logs in our GrP file here。

And the word bug。With this we can see all types of bugs， including their identification。

What has been fixed here Over time you can see that it was several things。

 press enterter on your keyboard。You will see several types of bugs。

 including the author who made the fix， date， and time， and everything else。

So all our food here for us to see。If you want to view， for example， a bug with all our tags。

 for example。So you can view it using our headheader and its ID。

So you can do that too so we can get out of here。Be able to view。And also， if we want， for example。

 to print a command using a bug option。But like this， prettier， let's say。

 we can use this command here using several options such as PrettyW。The format is easier。

 the visualization with the time。And we have other percentages here。

Since this would be the first line of the message， we have the H。

 which would be followed by a separator。We have here with our separator， here we have an N and the B。

 which would be a new line in the body body。There is a bug in the lineup。We can filter by the wordB。

 that is， everything that contains the line。The line's only the word bug here being found。

We also have seed right after here at Paposed。All of this basically replaces so that we can locate the hass and the problems already corrected。

The bug's already fixed。It would be much easier。Because we really filter what we want。For example。

 the ID。What was done in the bug fix？That identification of that correction of that bug。Here too。

 the same thing Here we have that correction and a brief description of that correction。

And that identification of that bug So with this we can， although it is a little long。

 but we can extract everything。That really matters to us。In this case here， for example。

 if we want to extract only the ID of that bug from the messages。And we could， for example。

 use GrP after the Gitlog command， limiting only the last tag。Then it would be a little simpler。

 for example， quit log， let's use it in the logs。Get our latest tag here PipeGp bugug Co you can filter only our bugs with your ID。

It was simpler， very similar to regular expression classes。

We did it very similarly because many rules apply here， and here it's not very different either。

So guys， that's it， send it so we can extract it。And finally。

 one more very important tip here if we want， for example， only the。Commit IDs and their subjects。

 their information， but not the actual bugheads。So we can use the online command with our catalog still there with our tag。

Here's the secret， here's the version of the bug and with that we only have the part that really interests us。



![](img/72195a261954e049c99466601c6b7b8c_5.png)

What was fixed， what was corrected， what was implemented or what was updated， removed。

Placed finally So here are all of our messages in case you want to filter them that way too。

So basically here is the use of GrP， the regular expressions here allow us to filter our messages in our log in a vary。

More consistent。So guys， that's it， let's go to our next class in our course。

