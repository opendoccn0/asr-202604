# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p62-P62-使用Ansible-Galaxy角色--BV1bjAgzAEAg_p62-

Hello to all students Guys， Another class this time I'm going to talk about Ansible。

How can we use it together with our repository called Ansible Galaxy？It is a repository。

 actually a public library with many different functionalities。Okay， he's amazing。

 there are many things that we can help configure our applications much faster。

Our machines via Ansible， so we have many specific libraries， for example， for web， for networks。

 for Cloud 4。Database for monitoring， among many other things。

Then access the website and Galaxy with all of them are public。You can use all of them。

 so for example， here for database for example， so it's a way for you to speed up。

 let's say the installation of a certain type of program。For example， Postgress here。

This one is from community， so it is a library， let's say， official in quotes。

And there are several other authors You can come here and install Postgress on all your machines。

 for example。So here we have the version that we can use。We have our Readme。

 if you want to see in more detail which version will be installed and on which operating systems。

Is compatible， So for example， in the Midwest Red Hat。

 fedora and Uuntu and all the modules and that's all。The libraries that will be installed。

So here you have all the general information about a program。So this is amazing。

 Galaxy has a large library referring to ours。Well， we will use it in the next classes。

 let's keep working still。But let's now see how the basics work here in our system。OWS do Kubernetes。

 O8S。Among many others， so it is public and open to all authors who are responsible for creating or maintaining it。

Program。So if you want to access the site， go there with TW， so it's a site with lots of cool stuff。

So we can， then study step by step。

![](img/91dc46ec08aece9974304e9286915ec4_1.png)

So guys， let's go back here and how can we do it？Let's make user creation much faster。

We're going to use a library from our friends so we can create users in a very simple way。Faster。

 create a user， we already did that， but we will use it via Galaxy。

Galaxy so we can configure it here， so the first thing we have to do is remove all these files here that we。



![](img/91dc46ec08aece9974304e9286915ec4_3.png)

Has for a file separated by a separate folder， for example。0ero2 let's get all these files here。

 except for hosts and here we don't need it in Config。And let's move everything Gar folder here。

 so only the USB folder will remain here in our route。CfGEO hosts CFG。



![](img/91dc46ec08aece9974304e9286915ec4_5.png)

You can even give a true here。As how it will look so our directory will only have these two files here。

 USB and the host everything else。

![](img/91dc46ec08aece9974304e9286915ec4_7.png)

I left everything in other folders in the template as well。So these two folders， two files here。

 and we're going to edit the CFG file to be able to edit them。In its default section。

 we will configure our type。

![](img/91dc46ec08aece9974304e9286915ec4_9.png)

Let me change my marker here。So it ended up like this here， Well。

 let's put our patch right here below the inventory so we can configure where you。

Installed our galaxyaxy。When we execute the command， where will it be done？

It will be done here in the Ansible directory itself， our route directory。

 so to speak of our project。So just add this line here later， then we do our installation。



![](img/91dc46ec08aece9974304e9286915ec4_11.png)

Then once this is done， you can even give it an electron to see how it turned out。So that's it。

 and now we're going to use our Galaxy remote。We are going to use a specific command。

 which is Galaxy， and we're going to use our Cre user so we can create all the folders。

 directories and files in our。Create User We create users we will give our Galaxy command。That is。

 it will pull all the libraries from the init repository。Let's Start Cre。Users create users。

It is basically a library so we can create all our files。We can manage all our functions。

 manage all our executions， and even it。There is a folder called Test folder so we can test。

 for example， some type of application。Then run this command here in your Galaxy In users to be able to create it automatically。

It already creates automatically if we do an LS again here， a create user folder was created。



![](img/91dc46ec08aece9974304e9286915ec4_13.png)

Let's go back here to our directory update here。Here the。

 a folder was created where users were created and several other files were created within it。

Var test file templates， tasks， among many others。They all have a function， for example。

The default directory here is the default variables for each function。We also have files here。

 which are static files that are referenced in a task。Of function。We have our handlers here。

 it has only one single file which is main。It basically serves as the handlers that are used by the function and that are manipulated。

By tasks， by other tasks。So there's even a doc if you want to see how our playbook handlers worked。

So let me open it here。Doc about our handlers， it's here。

Here is a link for you with more details on how it works。So here you have all the documentation。

 it's important that you read it later， that's right。We have our rhythm here。

Which is a file that you already know is the file that speaks。

 what does that function say and how do you use it？A brief doc， let's say we have the meta。

It also only has a single main file。You can view， it explains the purpose of that function and how to use it。

We have our tests， that is， our tasks that are performed by our role。Templates， as the name suggests。

 are our models， the model files that we use。Test as the name itself says。

 these are test files so we can test whether that function really is that。Works are not。Is it a vase。

 vrs are the variables used internally for that function。What about our variables？

They must not be altered or replaced。Okay， so the variables serve to make it more， let's say static。

And if you want to change it， you can change it here in the variables and not change it in other things。

 in other files。So it makes things a lot easier， here our variables already use this。

In some configurations about several， but we do not create a specific folder。

Here we already have one specifically for that。But so we can reinforce this。

 we will create two files here on our blog。Fileles， passwords and users。

Something that we have already basically created in previous classes。

 then we will copy them here in our test。But basically， how does it work？We come here。

 create our files here。And do and run the command。Then we can come here for testing and put them all here。

 if necessary。Exactly。So let's come here and create our passwords files W and YML in the user's file which are R。

User and password Ls。We will basically create users and passwords on our hosts。But this way。

 with Galaxy， we can do the creation。

![](img/91dc46ec08aece9974304e9286915ec4_15.png)

So with that， let's open up our files here。Let me see here， Ruod Bar。Passwords。

 Let's open our password list here。Basically the same list we created in previous classes。

And the users too。Here users， so here we have a list of users， and a list of passwords。

Just right here， nothing major。Now let's create another user called Create Users。

This file will basically be very similar to the one we created in previous classes。

It will be the file that will be created by our users。And we will call it our vs。

So here we will call our two variables， which are our two files that we used。

Let me leave the correct identification here， right。

So Use's file is our user's file and ML is Pass fileile， which is the Passs file。Exactly。

Then we have our tasks that we will use。What are we going to do。

 we're going to use the same thing we did last year， let's load the users。

Something we have already done is to load the passwords through the password file and then we will create them。

Of the password， awe creation of accounts with the password that we created there with that hashper。

Anyway， so that's basically what we're going to do when creating。So let's create the load users here。

Which is basically what we'll call our user file here。

 which we'll call this variable and we'll call it here。Users YMl。Okay， now let's call our load here。

Let's load our passwords here and then we'll create our accounts in a loop。

Something we've already done， like you're right here， the indentation。

So here are three tasks one is to load the users， load the file we created， load。

The passwordwords too， which is the file we created with the password and then create the accounts here with the。

Our loop our user lists， which is pulling all users from T user list Test admin and Test dev。

And with these passwords here we have to change each one1，2，3。Everyone is equal All right。

 so we've basically adjusted our loop here。We call our user lists here instead of web user。

 which we created in previous classes and everything else。Here it remains。

 we only call our two variables users， files and users passwords here。That's basically it， right。

 nothing too special。We created it。Now what are we going to do。

 let's get our files there in our Cate user。What do we have to do here， call our default main？

Let's open our default main C users here。

![](img/91dc46ec08aece9974304e9286915ec4_17.png)

So here's createreate users。It was in the directory where we created these。

 these have already been created。Let's open our default main here。



![](img/91dc46ec08aece9974304e9286915ec4_19.png)

And let's change this file of ours here， which is this file of ours here。

You can open it and this one will be there， let's delete and let's copy this content here default。

It's important to leave the name so we can know what file it is in users' files and passwords files。

 right？So we can leave it here， everything is already lined up， so to speak。Our tests are our tools。

There is also a main file as well， so just copy and paste our file which will basically be the same code as our file。

Create users Look here。So if you notice， we're keeping everything separate。

Instead of creating a single file， you are leaving everything separate。

 a folder or file with all our tasks， a file with all our variables。Default come here anyway。

 so everything is there， everything is separated with our file， and let's create ours。Pasta test。

TestesHere we will create two files， one which is the correct test， the test itself。

 which is what has already been created。Let's delete everything and leave this one。

 this file of ours。Exactly， here you have our users and passwords variables。Let's not edit it yet。

But let's just leave it right there and let's create a new file called Test 2 insideside the。

Tests folder OK， so let's see here create a file inside the folder tests one test two how many files can there be。

You want， is it okay for testing？So look at the defense from one to the other。

 one has hosts all in ours would be our Create Use folder。

There we have our name createreate users include Create users， and we have all our variables here。

So basically we have two configuration options here， two testing options here。

So we can do our execution here。Now we can test， remembering to copy the users and passwords files into the test folder OK so we created users and passwords。

 you can leave them here inside the Test folder。

![](img/91dc46ec08aece9974304e9286915ec4_21.png)

Then copy these two files， and here we are now， what are we going to do？Shall we do it now， the test。

 let's run the test file first and see how it is， how it will work internally here。



![](img/91dc46ec08aece9974304e9286915ec4_23.png)

Our files， which is the main one which is this one here， our other main which is our tests。



![](img/91dc46ec08aece9974304e9286915ec4_25.png)

So let's see how it will work。Now let's come here to the terminal and let's call an Ansible playbook。

Let's call our directory hereCreate Use Remembering this， Create Use Test， YML Test。

So that's our command。Remembering that all these commands are available for you to follow step by step。

Now we just have to carry out our task and wait for our result。Then this will appear here， DB2。

Then it will load the users。Then it will load the passwords， the password file。



![](img/91dc46ec08aece9974304e9286915ec4_27.png)

Then he will create the users。Look here。Of all of them。Drink 1 DB，1 web， 1 DB。

1 web 1 and from all users test user test Use test admin test dev。

In all of them you can see it clearly。So this is an interesting creation。

 already using Galaxy in a separate way， all the files。Herear in the test correctly。

Remembering that the files， passwords and users are here。So be careful not to make a mistake here。

 the two files， password and users must be in the test folder。

 inside our test folder now let's try running Test2， which will basically be the same thing。



![](img/91dc46ec08aece9974304e9286915ec4_29.png)

Basically， it will be the same， the same result。If we call it here are test 2， test 1 is test 2。

And executed， it will also be the same result。Just to test if those tasks and the same code will actually work。

 right？Just the name itself says it。For testing purposes， let's wait for it to load here。

But that's it， folks， it already worked， as you can see， everything went well。And that's it， here。

 all are changers。It's here， then we have our recap to see if there was any error or any kind of problem。

So guys that's it， I hope you enjoyed it， so let's have some more lessons about the galaxy。

How does it work， let's test some other programs like this。

 some other tools for you to visualize how it works in more depth about this。

So that's it If you have any doubts， questions or errors。

 you can report them directly to our course forum。

![](img/91dc46ec08aece9974304e9286915ec4_31.png)

So take that and see you later。