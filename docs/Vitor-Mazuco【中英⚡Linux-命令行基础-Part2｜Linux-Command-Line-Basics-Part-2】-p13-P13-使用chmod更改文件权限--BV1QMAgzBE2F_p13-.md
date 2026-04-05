# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p13-P13-使用chmod更改文件权限--BV1QMAgzBE2F_p13-

Hello to all students How are you guys Well， our class today is an interesting one。

 we are going to talk about how you can change file permissions on your Linux using the command。

Chma or the acronym change Mo。Okay， folks， it's a command in Linux that's also widely used to change access permissions。

And reading your files and directories。Okay guys， it is an obligation of any type of Linux system administrator to keep your data safe。

And adequately organized according to their type of criticality。

The most important directories should only be accessible to root users。Now。

 common files and directories there can be accessed by any type of user。All right。

 so this is an important part of us being able to look at the different types of commands。Okay。

 but first let's do the theoretical part here， how does this type of command work？So guys。

 for you to be able to recognize， we have three types of users in our Linux so we can。

Make the permissions1 is the letter U， which is used for the user or owner of that file。

G is used for a group of users。So we even created a type of group in the last classes to which all groups belong in。

It is for other users； In other words， any type of user can have access to reading， executing， etc。

 that type of directory or file。So these are our letters that we will use a lot in today's class。

And we also have different permissions for our directories and files。

The letter R stands for ReadW written and comes from right， right and right。

The letter R is read and write and execution of the letter X。So just one reading。

You can read the file or read the directory by writing。

You can modify that type of directory or file and execute。You can run that kind of program。

That kind of file。So these are the three different types of permissions given to the three different types of users。

That we have in our Linux， All right， there we have our number。In Otal。

 then we have R which is the letter R with the number 4， which is the reading number。

We also have here the letter W， which would be the number 2 that is written and the letter X。

 which would be the number。One that would be for execution；

 then we can mess with one or the other and add up each of these times so we can。

Know if that type of directory is suitable for reading， writing and execution， or a combination。

Of these three values as execution in writing， read only and execute only。Execute only， read only。

 write only。Anyway， so that's it， you're the one who will configure the files。So， for example。

 we have here a permission RDash XYZ。OR here would be 04， the dash would be 0， that is， nothing is X。

The letter the number1， so 4+ 0+ 1 equals 5。5 that is， it is only for reading and executing X。

5 then5 you can also use it for other types of sums。So now full permission for read。

 write and execute would be the letters R。Writes W for Writing， modifying an X for execution。

Whether you can run that type of file or directory。So 4+ 2+ 1 equals 7。That is。

 it is fully granted to that type of user or group， or to everyone。

Then you have to add these types of letters to your users。

So you need to do this kind of modification， so now here we have one more read only。

So here we have R， which would be 4+ 0+ 0。The two zeros here they are equivalent to these two dashes here。

So for example， if you want to create this file here。

 I have already created the text here previously。

![](img/21a96b475669620273c5222986cd39c3_1.png)

![](img/21a96b475669620273c5222986cd39c3_2.png)

So if we want to work on its permissions for set， that is full execution reading。

And writing of its owner。Five read， execute only and others read only， so it can be。

So you can combine these three value types。The set would be the owner。

5 here the second one is the second number would be for that user's group and the last number here would be for others。

Users following the order here of our here， our user type。So the first number is always you。

The second is always Z and the third and last is always the letter O。How are you， guys。

 so this is our nomenclature so we can work with file and directory permissions。



![](img/21a96b475669620273c5222986cd39c3_4.png)

No Linux， let's take our example here。So if we want to get this file here。

 if you don't have this file， just run。The Touch touch test command。TXT OK This is the file here。

 the To。Just run this command here and the file is created automatically。

So if we want to give a permission， a single permission to users， owners。Groups and others。

 we can use the command the symbol right， plus the addition symbol， right， to be able to。

Actate the permissions so we can use the command like this CH mod0+ X and the file name O+ X。

So user here of your of your file plus X， that is execution。Now you can give an LSL。

So here it is for your group here， the owner has everything your group here， the owner。

RWX group read only and others read only two。Okay， here is the user and group belonging to rootot user。

 group route， the date and time created。And the file name here too。

So this command will also add the execute permission for the owner of the file。Herear Orwick's read。

 writerite and execute for ownerwn， which is Ru owner。Read only group and others also read only。

 iss that okay？Now， if we want to set multiple permissions。

 we can create this through a single command。Then you can use the command and that comma X group。

 then we can execute the group。And for others， too。

Execution is then a more comprehensive type of file， so if we do an LSL， we can see here。

Then others can。Other users i。e。 any type of user can read this file and execute this file。

But cannot make the modification。The group is the rootot group。

 which is also created automatically when you create the root user it。

Already comes by default in your system， it can do reading and execution， except writing。

Look at the little dash here in the first three here in full reading。

 writing an execution to its owner。From that file that would be the root user， right guys？

If we want to remove a permission， just use the command and use the plus sign here。We used it。

We use the minus sign， so it is a simple logic for us to be able to know。So for example。

 if the other user is our Linux minus X， that is， we will remove the permission。

Execution of other users。In this file here， give an LS so we can see。Look here， you lost it。

 you are seeing the before and other users。That is， all Linux users could read and execute this file。

Now even that is no longer allowed， it is only for reading and execution is prohibited。

But all other parameters are maintained。Both reading and execution， except writing for groups。

The user is the owner， Root can do everything reading， writing and executing。Now， guys， if we want。

 for example， to add or remove a permission for all Use， owner， groups and others。

 we can do this through a single command using the。

Option A This means that everyone for all users to have to tolerate this type of permission。

 we will run。This command herekmo A， that is， it would be Syria owner groups and others is our Linux。

What kind of reading permission are we going to give R Read hit Enter， Hi LS here。

 then they can all read here。The3 over one belongs to the owner and the three in the middle belong to the reading group。

 which is allowed and the execution is4。Others are only reading R of Read。Okay， it's that simple。

So there is a good logic for us to understand and comprehend if we want to work with directories。

We work with files， you just have to run the command。R so let me clear here C H， mod or other X。

 that is to be able to execute R。That is， it is recursive mode。

 then it will give permission to all other users and all files inside that directory。

The TMP directory， the execution permission。So if we give an LS。Ell is our directory。

You can see that he is also like the。This type of permission then gives an LS here the TMP。

Look here what the the three over one， the three in the middle and the three in the last， right？

So all users can execute the files inside that directory， that's fine。So guys。

 it's a more comprehensive thing， I suggest you never use it。A used in a well controlled manner。

These others here are fine， as much as the awe， OK。

 because it is something more comprehensive and more permissive for any type of user that may have access to that type of directory or file。

And guys， Ro will always have full access to everything Okay， he's something。

 let's say indestructible， all right， then guys， what if you also want to copy the permissions of a specific one？

File to another file type， you can use the Refs command。So how does it work here。

 just copy our command from our slides so we can see the Chamat here。References file 1 to file 2。

So guys， you're going to give all the permissions and all the permissions of a file that you've already created。

For the second file。For example， let's run the LS command。Let's create the touch command here。

 the name of another type of file。Here we will create textex file2， just so we can create here。

 do an LS test file。A test file to LSL， you can see that both have different permissions than RW。RWR。

 dash dash R dash。Dash RWRX is RR dash。Dash。Now let's run the Refs command here。Text file。

Our first file is another file。Two correct。It will give an LS。

They all have exactly the same permission。Look here the owner is everything for the group。

 just for execution and reading。Is for others， read only。Then， simple as that。

 does this work with both directory or files Okay， so you copy a permission from one to another OK。

 always in that order。Origin first and D second。So that's it。Here is our class for today。

 it is a basic class， however， if you are not careful， you may suffer attacks。

If some type of common user can have access to highly complex directories， important directories。

They can actually wipe out your entire system， it can stop a type of service anyway。

 so be very careful about that Okay， sure。Download our slides so you can access all these commands for you to study later。

How are you guys， so that's it， Hus to all。

![](img/21a96b475669620273c5222986cd39c3_6.png)