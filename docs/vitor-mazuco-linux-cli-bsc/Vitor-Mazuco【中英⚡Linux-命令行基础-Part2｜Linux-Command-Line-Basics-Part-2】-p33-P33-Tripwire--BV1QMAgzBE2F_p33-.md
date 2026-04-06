# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p33-P33-Tripwire--BV1QMAgzBE2F_p33-

Hello everybody Well， in our class today， we are going to talk about a fantastic tool called Tripwire。

 which actually。Is the name of a company， it has several interesting security solutions for Linux and we will use the free version of it。

In its open source version， which basically serves people to monitor any type of changes。

Unauthorized access to files are directories in Linux。So， first of all， guys。

 it creates a base of all the files on your Linux in a file type。Enncrypted。

So encryption protects against manipulation by malicious programs。

And then it starts monitoring all the files directories for possible changes including。

Permissions made by some type of user， internal and file changes， etc。And several other things。

 the simple creation of a file already points to the report that is generated in it。

You can even see it here on the official website。It is a company that has several types of security solutions。

It's quite interesting too， so you can see it here。

It has various types of problems and solutions for companies。Not just the open source part。

You can see it here， cloud computing has it too。Anyway。

 we're going to work more on this issue of file integrity。

But you can see that he has all kinds of interesting programs here。Some are paid。

 most of them are not paid， but you can ask for a demo if you want to get in。



![](img/f491dba5d666da5137b4e38a98ce1fa7_1.png)

![](img/f491dba5d666da5137b4e38a98ce1fa7_2.png)

In contact。But we will work on the open source version in our class today。

Just to give you an idea of how cool this tool is that they make available to the community。Okay。

 so let's come here and open our Uuntu terminal。

![](img/f491dba5d666da5137b4e38a98ce1fa7_4.png)

Let's see here so， first， let's go。If you haven't installed EPL from your repositories。

 install it there。Okay， I'll just leave these commands on the slide。

Let's install it so we can run it here。Do the installation here。

Once the installation is done on your Stos fedora or finally Red Hat。

 let's do a setup up here so we can。Create a password。

So this password will be an encrypted key for greater security。So let's put it here。

 the password here。Any password there， OK， but preferably a long password。

Preferably with uppercase characters。Tiny， so we can see each configuration there。



![](img/f491dba5d666da5137b4e38a98ce1fa7_6.png)

Different from a password。So here the password was set。Now we have to do it here at the beginning。

From our archive， from our database。So let's edit it。Easy， easy， in it。

 it will ask you for the password you created earlier so give it to you here。To begin with， in fact。

 his database so we can view all the files， make the settings here。

It even checks for files that your Linux may not have。So that's why it gives you an error here。

 quoted file or directory not found。So he's going to do a full check here。



![](img/f491dba5d666da5137b4e38a98ce1fa7_8.png)

From yours。From your Linux。That's it， guys， you can see it from now on。Let's do a test， for example。

 he sees he did the command line。We initialize， now， from now on。

 any type of change made to your Linux， whether in any。Type of directory distribution。

 whether it is the home folder directory， the root directory， etc。Any directory creation。

 delete a file， change permission。Everything will be highlighted in this program。

 then he will give you a complete report with all the changes made to your Linux system。

So for example， let's say we don't have any files here。Let's create a new file。For example， testing。

Any file can trigger a touch， including so we can see if the chip will pick up。

This change is a simple change。Let's run the Check interactiveactive command。

 which is a command to be able to perform the audit。So he can see if any type of file was created。

 deleted， removed， if any type of permission。Was changed too。Then he will do a full check。



![](img/f491dba5d666da5137b4e38a98ce1fa7_10.png)

Oh， here， he generated the report for you here。So all of this here is a report。

So he can see here the name of the machine， the IP address， etc， so if you go down here remembering。

Which is a file， we have the whole thing here， a complete table。What was changed， what was it？

What has been changed or removed or added？So you can see here we have a complete summary of the files here。

 you can see here。What was added？The name of the file that was added here as well。Guys， looked。

 we added the file。Type testing and who modified it It was the root user Look here at the root user that was created here。

 a， the root user's directory。Here the change was made。

Then he says that all the permission changes you can see that all of this is encrypted with。

Hash MD5 So it works with MD5 hash， so everything here is change。Everything modified here。

And the files he didn't find either。So you can see here all the files it found。And that's it， folks。

 the report is over。You can leave， then it will ask you for the password to enter the exit。All done。

And that's it， folks， then it generates a complete report of all changes。

 permissions of all your files。This procedure is both end Debian。These commands are the same。

 and guys， you can use this automatically。Then you can generate these reports automatically。

 at least once a day。Once a week， ultimately， it depends on how much your system is used。

So you can come here in Chron tabab and create a change in your file here。For example。

 you can generate your verification file here in your Crron tabab。Then you can come here。

Let me insert it here with you。Then you can look at your Chron tab and generate this kind of report。

Every day at 6amm， for example， you can come here and run the check command。You can check。

 including if you have a post fix configured， send an email， right？

Your email about this daily report that was created on your。Linux。

 you can even list it with a crronab L to see if it was done here。So every day at 6amm。

 a full report check is done here on your Linux system。All right guys。

 so this is an interesting way for you to check if there is or if there was。Some kind of change。

 if there was any kind of change。So it is always very important to use proactive monitoring on your system。

 on your Linux。So that's it。

![](img/f491dba5d666da5137b4e38a98ce1fa7_12.png)

Hugs stall。