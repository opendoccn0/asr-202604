# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p14-P14-实施访问控制列表（ACL）--BV1QMAgzBE2F_p14-

Hello to all students Well， in our class today， we are going to talk a little more advanced than CH Mo and so we can move forward。

A little more， we will also have to work with the so called ACL。Okay， guys。

 it does the more advanced control of the files in the directories。From your Linux， So， for example。

 if you want to work with permissions for an owner type and a group。Of a specific file。

 we can create permissions for any type of user。However。

 user groups are groups of all users that are not in a specific user group。ACLs can be done as well。

 so if you want to， let's say separate。For example， which user， even if belonging to the same group。

 can access the file type or not？So you can better divide these two types of permissions。

 these types of file access。Or to a specific directory type。

 so if we want to know whether our ACL is activated or not。

 because it is already installed by default。This， you can get it here。

ACL is the name of any file so you can see whether it is enabled or not， so， for example。

 here we have our file here。The test we worked on in the last class。

So just run this command here along with the file name to see if it's working。So look here。

 so here we have the name of the file or directory。You can use the directory name as well。

There we have your owner， your group。And the user， group and other permissions that we also worked on。

Then the user has full access， can read， write and execute。The group can only read and execute。

Root group and others can only read this type of file。Nothing more， all is well then。

 our ACL type is already activated and fully functional。

Now that it is properly installed and fully operational， let's try to understand it a little bit。

 but what would be ACL？And let's test its functionality properly。Well， guys， to do this。

 we will have to create three new users in our system and just one group for this。

So we can tell the difference well， so let's take it here。

 remembering that these commands are on our website。Okay， just follow it step by step。

 so let's add the user here。Let's put a password here。

No password here is user 1 let's create a 002 here， which would be our user2， right？

And from User Use to PWDD user2， so we can create a user without a password as the user。

Usesr3 so we can work。With three users at the same time， we can remove your password here too。

And let's create a group。Let's create the name group 1 or group1。Group 1。And our group has its ID。

 which is the group identifier。And 1006 is our Linux。Now that we have created user1，2 and or3。

 let's put these three users user1。Two in user 3 in Group 1。In other words。

 they all have to belong to the same group， so you'll use0， minus the group name。

 and then the username。User Mo Group A user。A group。One user two and finally group1。User 3。

So we have three users with only one group belonging to them， which would be our group one。All good。

In case you want to know how you can test user ownership， let's create a type here。

A file or a directory called example， and we will give a user。An example。

 we can change its ownership， we can even add an LSL here for you to see。

The directory is actually owned by Use1。So you can see here the owner or the user。

 and actually the user， the example directory， okay？Now guys。

 let's log in as user1 and after that we'll change to the TMP directory and inside。

From it we will create a directory with any type of name， such as accounts。

Let's do a SU user and let's change to the TMP directory。Now let's create a directory called counts。

McDra accounts。Now user1 let's give right permission to Use 2 this logged in as user1 still。

All right just in the accountscount directory， which was this directory that we created here so we could。

Create the user， a user should set right permission on groups， not just on the user， but also。

Give permission to the user32， so if we give permission to the group to group1。

So automatically Group 3 is also user 3 and will also have access to this type of directory。

And that's not what we want。We just want Use2 to have right permission on this directory user1 obviously。

Is user 2 user  III not even belonging to one， even if he is belonging to the same group？

So we will use ACLs to be able to grant permission for this type of recording in this directory。

So how do we do it here？Let's use the ACL user1 accounts and let's give the7 ACL to user2。

Accounts directory， accounts and directory to be a file type， and we will remove for others we。

Being able to not give permission to others。Then we can see how it's going。

 how the directory turned out，O get ACL accounts。Here is the file that would actually be a directory in an accounts directory。

It belongs to Use1。That's okay， because he was the creator， so he is automatically the owner。

The group is the group belonging to user1， and we have here the users that are in it， right？

So the user that can use it as user1 can read， write and execute， correct？It's the user。

 who can read， write and execute。That's okay， others can't here look。

 the permission is completely void， you can neither read nor write。

 much less execute anything within this directory。All right， so user3 is completely off our list。

Okay， now we can test it。Let's make an edit here， let's give a Se user too so we can log in。

Let's go to the TMP Audorium。Herear the accountscounts directory let's see if we can create or change something in this accounts directory。

So let's create here the let's change inside the accounts directory the。So it is already accessible。

 remembering that I am in User2， and we are going to create a directory here MKDIR1。For example。

 giveA LSLSL here user2 belongs to MKDIR。Now， if we try to log in as user 3 and just try to enter this directory here。

 accounts。You can see that it will soon give an error Want to see， let's go out here。

 go back to the root user， so user space 3 let's go inside the directory of。TMP we can do it Okay。

 if we try to enter the accounts directory here， we won't even be able to enter。Permission denied， W。

 because we can't even read what is written inside this directory。"，So， guys。

 this is a very practical way for you to use the so called ACLs on your Linux。

So if you want to create a folder with passwords， some， some directory with some type of information。

Confidential that only for example the rootot user or the user's group can have access in some。

Users do not， so ACL is very good for that， so you can do these types of configurations in a much more interesting way。

All right， guys。If you want to back up your files's permissions， this is permission backup， not。

Is a backup of the file itself。So if you want to follow this permission backup。

What type of user can have permission type of user cannot have permission。

 we can create files called aL permissionmissions。It is this that will give us the backup of file or directory permission settings。

So how can we do this， let's do a CD here so we can enter the Linux Ro directory。

And let's take the getE and gett FAACLR， which is the TMP Directory permissionmissions ACL。

So let me get our content here。Check it out。Shall we use Root user？

So let's run the command get FAACLR。Recursive mode。

TMP is the name of the file we are going to generate。😡，Then he will come here。It will create a file。

 you can give a LS， here is the file， so this file guyss。

 it contains all the permissions and settings for the directory。

 so if you give a VIm permissions ACL， it will give you all the configuration information here。

User owner groups， permissions in short， hear the TMP directory user group others。

If they belong to the root user。Here TMP accounts remembers that it was the directory that we created and it belongs to Use1。

Correct， so here is the owner user a group user1， but user 1 and user 2 can have access。

Except for others， user 3 cannot。And accounts one that only user two can have access to that directory。

And directories within a directory， but they have different permissions， as you may have seen here。

 All right， so you've made a backup of your directories or files permission settings。Oh。

 if you want to restore permissions， for example， if you want to do this type of restoration。

Just save this file here。Okay， it's just one file and then give the command set FAACL restorestore。

 and the name of the file is okay。So if you want to save it here。

 run the command set restorestore dash， dash， restore equal to the name。From the file。

 it is always interesting to work with the rude partition of your Linux。

 because then there will be no ambiguity。Whether it is a local directory or whether it is A。

 let's say global directory， whether it is a Linux directory or a directory。

 of that specific user type， in short of that directory within that other directory。

So you work with the Ro partition， which already creates all the permissions for everything。So。

 not only from TMP， but from home， from C， fromOt， in short， from the directory you want to modify。

All right guys， so this is an interesting class， this is an important lesson for you to learn how to modify your Linux permissions in a way。

Much more efficient and much more detailed than the change mode itself that we worked on in class。

Past So guys that's it， I hope you enjoyed it and ask questions in the course forum。

 and let's move on to the next class。

![](img/155dc4deb900e4bb0ce6b83c14d12ed0_1.png)

![](img/155dc4deb900e4bb0ce6b83c14d12ed0_2.png)