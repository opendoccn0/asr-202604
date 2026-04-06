# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p92-P92-为电商系统创建用户--BV1QMAgzBE2F_p92-

Hello， all students。

![](img/121c52d45c33a0dd746af7a44a873ed0_1.png)

Well， our class today is a continuation of the last class， we will continue working with users。

 passwords， authentications and authorizations， and our MongoDB， however。

 in our class we will create new users for， for example， an application called E-commerce。



![](img/121c52d45c33a0dd746af7a44a873ed0_3.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_4.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_5.png)

Let's create a user for our client who uses E-commerce， which will be the database。



![](img/121c52d45c33a0dd746af7a44a873ed0_7.png)

Responsible for that e-commerce site will be a MongoDB， so， look how cool。

 let's start here with the safety margin so we can continue in the next sessions。

 but let's go since we have already created the admin user here。

 what do we need to do we need to go back to the security field in MongoDB so we can now enable security。



![](img/121c52d45c33a0dd746af7a44a873ed0_9.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_10.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_11.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_12.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_13.png)

We now need to implement security restrictions， authentications and authorizations。



![](img/121c52d45c33a0dd746af7a44a873ed0_15.png)

So let's see here in Mongo。conference。Let's comment on these two fields here。



![](img/121c52d45c33a0dd746af7a44a873ed0_17.png)

So we can enable our Mongo DB in the authentication and restrictstriction security section。

Let's save and exit， then restart our MongoDB。

![](img/121c52d45c33a0dd746af7a44a873ed0_19.png)

System CTL restart MongoDB， So guys that's it。

![](img/121c52d45c33a0dd746af7a44a873ed0_21.png)

Now what are we going to do， shall we log in with the admin user？



![](img/121c52d45c33a0dd746af7a44a873ed0_23.png)

Admin admin。Because the password is 1，2，3，4，5，6， all done， we enter our chat。

 our MongoDB with the admin user。

![](img/121c52d45c33a0dd746af7a44a873ed0_25.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_26.png)

Remembering that the admin user can manipulate， create and do any type of things with users， right。

 so what are we going to do， let's create an e-commerce here。



![](img/121c52d45c33a0dd746af7a44a873ed0_28.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_29.png)

Here we will create a database actually E-commerce。

 which will be a database for that specific client we can even use the DBS show。

 but it won't show anything because it doesn't have any type of content。

 no type of collection or document of this type of database， so he won't show anything。



![](img/121c52d45c33a0dd746af7a44a873ed0_31.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_32.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_33.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_34.png)

You can see， but when we create this type of collection or document。

 it will already appear in the show。

![](img/121c52d45c33a0dd746af7a44a873ed0_36.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_37.png)

DBS， so what are we going to do， let's create a user here。



![](img/121c52d45c33a0dd746af7a44a873ed0_39.png)

For this e-commerce， it will actually be our user as our customer。



![](img/121c52d45c33a0dd746af7a44a873ed0_41.png)

So let's put the user， the website， and a random name here。



![](img/121c52d45c33a0dd746af7a44a873ed0_43.png)

Password you can set any type of password you prefer Here is our main function。

 the role role will be what he will be able to read and write fluently。



![](img/121c52d45c33a0dd746af7a44a873ed0_45.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_46.png)

Update any types of collections and documents only in the Ecommerce database。



![](img/121c52d45c33a0dd746af7a44a873ed0_48.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_49.png)

Then he will only be able to manipulate， read and write to the E-commerce database。



![](img/121c52d45c33a0dd746af7a44a873ed0_51.png)

Okay， so we specify what that user can or cannot do， including creating。



![](img/121c52d45c33a0dd746af7a44a873ed0_53.png)

Here for him a username and a password for him here， then press enter and we don't create users。

 we just create， create a variable and finally we finish。



![](img/121c52d45c33a0dd746af7a44a873ed0_55.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_56.png)

With DB createreate Use， semicolon。

![](img/121c52d45c33a0dd746af7a44a873ed0_58.png)

Remember the semicolon， he's going to give a little photo of success here。

So this Read and W writerite role user was successfully added to the E-Commerce database。

So now we can Now this website user here can read and write only in the E-commerce database we change。



![](img/121c52d45c33a0dd746af7a44a873ed0_60.png)

From here we can log out and then log in with this user so we can see。Hello。

 let's go here to the website user that we created。



![](img/121c52d45c33a0dd746af7a44a873ed0_62.png)

So Mongo Ecommerce Le website Le P As soon as we created it， it's the same kill1，2，34，5，6， obviously。

 use strong passwords， use passwords that are difficult to crack， then tap。



![](img/121c52d45c33a0dd746af7a44a873ed0_64.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_65.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_66.png)

Guys， we've entered the key， he can see it here in the E-commerce database。Now what can we do。

 let's insert some content。

![](img/121c52d45c33a0dd746af7a44a873ed0_68.png)

DB Products Insts Let's create a products collection here and insert our document here。



![](img/121c52d45c33a0dd746af7a44a873ed0_70.png)

Document title MongoDB in Action Right Re。One was inserted， we can use the fine command。

 and here has already been written。

![](img/121c52d45c33a0dd746af7a44a873ed0_72.png)

We can give an update or removal， is that okay？DB Product updatedate。

 let's put some more fields here。Let's make a change here。

 let's add another field to this document that we'll show at the end。Here for you the update So guys。

 here's just a test we're going to work with document and collection manipulations in。Next classes。

 but it's just so you know that if you want to change any type of other bank。Of data。

 it is not possible， take the test and you will see an error there。That Db won't let。

You cannot manipulate any type of database other than your E-commerce。

We did it in past classes Now let's create another really cool type of user here。

That is a user only who can read data。

![](img/121c52d45c33a0dd746af7a44a873ed0_74.png)

It will be able to read any type of database， but just reading it will not be able to change anything。



![](img/121c52d45c33a0dd746af7a44a873ed0_76.png)

So let's go back to the admin user command 12，3456。



![](img/121c52d45c33a0dd746af7a44a873ed0_78.png)

Let's create a user here that will actually only be used to read things；

 Its VAR uses a user variable user user reporting password same 123456。Roole play his role。

Its role in our MongoDB will be to read any databases， so it will only read databases。



![](img/121c52d45c33a0dd746af7a44a873ed0_80.png)

Our data， so this is his function here， this user here。Then press enter here。

 we create the user variable。Let's save it now here， create。If it is a user。

 we can even use Show userer。Here show users you can see that here we have what we have。

 the report is the admin。The other， guys， the website is on E-commerce。



![](img/121c52d45c33a0dd746af7a44a873ed0_82.png)

S if you use the Ecommerce Show user here， it will only be an E-commerce， so be careful。

Do not confuse one thing with the other， each database has its own specific user。

I created an admin user because it is more comprehensive。

Let's log out here and let's log back in as the admin user here。



![](img/121c52d45c33a0dd746af7a44a873ed0_84.png)

Let's now enter the user Let's find out， let's go into the report user that we created a little while ago。



![](img/121c52d45c33a0dd746af7a44a873ed0_86.png)

Monggo admin minus the reporting。LessP1，23456 Now let's see we can see everything Just see， show DBS。

 all databases and E-commerce。

![](img/121c52d45c33a0dd746af7a44a873ed0_88.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_89.png)

We can use the fine command。

![](img/121c52d45c33a0dd746af7a44a873ed0_91.png)

Let's see the Product collection。We can view but we cannot input anything。

Let me clean up here the screen you can see it here if we also try to insert insert products。

 any type of thing， any type of document title。

![](img/121c52d45c33a0dd746af7a44a873ed0_93.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_94.png)

It will give an error Oh not authorization C， it is not authorized。

 you are not authorized to make a type of modification。



![](img/121c52d45c33a0dd746af7a44a873ed0_96.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_97.png)

So it's always important for you to view permissions errors。



![](img/121c52d45c33a0dd746af7a44a873ed0_99.png)

Even show it to you。That he is not authorized。This user here is playing the white type。



![](img/121c52d45c33a0dd746af7a44a873ed0_101.png)

In other words， writing things is not possible， so this error will occur。

 it's the same error that will appear for any type of non-authorization， for any type of action。



![](img/121c52d45c33a0dd746af7a44a873ed0_103.png)

Unauthorized。This is MongoDb， so this is a good security that they provide there， and now guys。

 let's go back here to our admin user。

![](img/121c52d45c33a0dd746af7a44a873ed0_105.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_106.png)

Remember that in the last class we created an admin user just to manipulate users and not read or write。

 no data type in any database type Well， let's make the admin user even more powerful。



![](img/121c52d45c33a0dd746af7a44a873ed0_108.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_109.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_110.png)

Let's go back to the admin user。Let's go back to the admin user and give him a grant roles。



![](img/121c52d45c33a0dd746af7a44a873ed0_112.png)

In other words， let's give him a concession。From modifications。

 reading and writing any types of data in any types of database。



![](img/121c52d45c33a0dd746af7a44a873ed0_114.png)

Let's see here come out。

![](img/121c52d45c33a0dd746af7a44a873ed0_116.png)

Let's give a Mongo amin P。

![](img/121c52d45c33a0dd746af7a44a873ed0_118.png)

Here。😡，Let's enter the password here 1，2，3，4，5，6。And let's give a DB grant to user。

 which is a pretty cool command。Here we will secure the papers。

Let's give a concession to the admin role。Let's give what kind of paper。

 in addition to what was already ran Read and W write， that is， read and write any type of database。

End user。So it's a much more comprehensive type。So let's make our user much more super powerful。

 so now guys， Rs， if you run the DB get user command to get his information。

 what is user it is and everything else。You can see that we have two roles or two functions。

 which is to read and write any。Database type and handle any types of users here in our database。

Take a DB， then he is a super powerful user， it can do pretty much everything。

 mess with users and mess with data too。Now our admin user can do any kind of thing。Okay。

 let's create a user here。Can we enter any type of data？There you go， you can feel free。

 you can play freely， you can do whatever you want。What admin user can do everything。

 mess with things and people with data and users？It's okay， we can do anything and people， finally。

 we have another very cool and very cool feature that is used in the name of security。That is。

 so that we can provide several functions to a single user， for example， a user。

We can give all permission in an e-commerce database and that user can read the collection。

For example， employees from the HR database， for example， that we just created here。

So it is a user who can have functions， have powers to move and manipulate two types of databases。

Different data This is really cool， so how can we do this here， Let's continue with the admin user。

We will use the admin database and we will create a user that will have these two roles。



![](img/121c52d45c33a0dd746af7a44a873ed0_120.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_121.png)

So let's see the var here Ro a variable role website role， which is the name we created here。

 here it is， you can change it。Whatever name you want and here are its privileges。

 what is to do what？

![](img/121c52d45c33a0dd746af7a44a873ed0_123.png)

In the command， in the HR database， we can change the。



![](img/121c52d45c33a0dd746af7a44a873ed0_125.png)

We can actually change anything in the HR database in the employee's collection。

And in the E-commerce database， we can read and write any kind of things。In our database。

 so this is the cool thing here we can create， then we come here， press enter。

 save this role and let's create a user。

![](img/121c52d45c33a0dd746af7a44a873ed0_127.png)

Let's create any user here user user Master 12，3456。



![](img/121c52d45c33a0dd746af7a44a873ed0_129.png)

So what did we do with this role？We create a role， a function can have any type of name。In this case。

 we created a website role here。So we created a role。

 we don't necessarily use the ones that already exist in our MongoDB， so what is this role。

 or what does that function or role？

![](img/121c52d45c33a0dd746af7a44a873ed0_131.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_132.png)

And do all this here， edit the HR database by changing the employee collections。

 it's just a matter of changing things here on our website。

 that is making changes to the E-commerce database。



![](img/121c52d45c33a0dd746af7a44a873ed0_134.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_135.png)

![](img/121c52d45c33a0dd746af7a44a873ed0_136.png)

Completely so what are we going to do， create a master user and any password with the website。

 manage role function so that he can。

![](img/121c52d45c33a0dd746af7a44a873ed0_138.png)

Manipulate this database here， Ecommerce in full。

![](img/121c52d45c33a0dd746af7a44a873ed0_140.png)

And write and read here。The find year from the employee's collection of the HR database。So guys。

 you can create a bunch of roles， a bunch of functions of your choice， so it is highly flexible。



![](img/121c52d45c33a0dd746af7a44a873ed0_142.png)

MonggoDB is highly flexible and you can create any type of user there that you prefer with。

Any type of function， also highly manipulable to finish。

 do a DB createreate User to create the user master variable。



![](img/121c52d45c33a0dd746af7a44a873ed0_144.png)

And that's it， folks now as homework， you can work on the databases that were assigned。



![](img/121c52d45c33a0dd746af7a44a873ed0_146.png)

To them。

![](img/121c52d45c33a0dd746af7a44a873ed0_148.png)

Exit here and log in as Master admin master minus P123456。



![](img/121c52d45c33a0dd746af7a44a873ed0_150.png)

Hey guys， it's up to you， do it there， do the tests and if errors appear。

 see what type of permission error appeared。So you can see your MongoDB security in action。

So this is a super important class。It is important for you to know the authorization restrictions for each user。

All is well then， I hope you enjoyed it， doubts， questions only on our course forum at our school。

Hugt。