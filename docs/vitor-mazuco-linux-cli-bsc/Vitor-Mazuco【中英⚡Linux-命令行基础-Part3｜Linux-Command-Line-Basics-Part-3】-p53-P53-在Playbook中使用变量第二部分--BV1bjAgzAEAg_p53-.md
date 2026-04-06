# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p53-P53-在Playbook中使用变量第二部分--BV1bjAgzAEAg_p53-

Hello， everybody。How are you guys Well， another class this time we're going to talk about variables here in our ensemble。

And we're going to talk about a much easier way for us to work with variables in a。More， let's say。

 separate and make our codes leaner。So one of those ways or ways to do it is to create an exclusive group。

 create an exclusive directory。Within our ensemble and within it create another file in which we put all our variables。

Inside， this makes it much easier to create and edit all other files and if necessary。

Also increasing the number of tasks， increasing the number of variables。

 everything becomes much easier。

![](img/94d20d9b74ee42daead616a00fd29f53_1.png)

So let's start here。What do we actually need to do。

 we need to create a unique directory and create our file inside it。So that's our structure so far。

 we have here a file， create a user or another host removal file， the test file that we。

Did what will we have to do， create a directory， a specific name for it which is called Group Vrs？

It's not just any name； you cannot change this in the documentation itself。

 which I will show you here。Or after leaving you the link。

 you can't change it because that's something that already。Preconfigured，Well。

 here it has exactly the same name。Here Group Vrs is host Vr。

These are the names that Ansible accepts OK， so you can't change this in the documentation itself。



![](img/94d20d9b74ee42daead616a00fd29f53_3.png)

We can know， so once that's done， let's create it here。

 allll create it through the terminal itself to make it a little easier。

Make sure you are actually in the directory。Give me a PWD， so you need to create this folder。

 so to speak。😡，This directory inside the Ansible directory here so we can execute it， just run。

The MKDIR Group vrs Command。We can do it here without the bar。

Hear the verses if it was created here successfully。With that， we created ours here。Our folder。

 and let's see here our try gives the tri command here， which is a tree command for us。

Be able to view。So， starting from our Ansible directory， we have the right file here。

 createreate User。An empty directory has nothing inside it and no other files here。

Now inside this directory， we will create a new file called Webservvers。Format So right。

 so let's see here。Then one on Touch which is the To group vars web servers and run the T command again to be able to view。

See if you have this structure Look， this exact same structure appeared for you。

There's a varrs group here， there's a little arrow here one。

A redirection of our web server's file that is， this file is inside our directory。

Group Vrs It's important that you know how to do it exactly like it is here。

So I have a directory and six files here， as you can see。So this is very important。

Now what are we going to do， let's edit this file here。

 which is empty and put our code and our code inside it。😡。



![](img/94d20d9b74ee42daead616a00fd29f53_5.png)

Variable。So let's see here。

![](img/94d20d9b74ee42daead616a00fd29f53_7.png)

Let me do the editing here。

![](img/94d20d9b74ee42daead616a00fd29f53_9.png)

Here Web Server， let me open it here in my text file。Then open it in your eye。

The file and the web servers and put the code very simple， just three lines which is the name。

So we can put the user name， which is the name of our variable。So this is also important。

 you put the word you want to use in this case it is the web user that we created in previous classes。

That's all， just these three lines here， don't forget the three points of the three dashes here。

 sorry， important， there must be three lines here。So it's exactly like this here。

 let's go back to the file， create the user and then in the node removal。

 and what are we going to do？Well， this is how our file looks so far。Shall we make the changes。

 let's do the varrs removal here。What we created in the classroom last class？

So this time we're going to do the removal， because we don't need it anymore， why。

 because it's in the hierarchy， we have a hierarchy， it's ours。



![](img/94d20d9b74ee42daead616a00fd29f53_11.png)

So our web server， it is， let's say， above our file。Create a user， so。

 as Ansible itself already defines this name as group varrs。So what is he going to do。

 it's already a bigger variable， let's say。So a local variable here so we can do our creation。



![](img/94d20d9b74ee42daead616a00fd29f53_13.png)

The overall would be wow， we'll have lunch later， but later。

So the web server has here and removes here in our Cate user that part of our VAR。We have it。

 so it will stay that way， here it is with the name hosts became tasks or our tasks。

The name here is again。Here you keep the user and the name is state。Only this saves。

The removal part is also the same thing。Okay， go here to the Removeve Use section of the file and remove these two lines。

Here we have it like this， it's good here。Remembering that all the codes are there。Okay guys。

 so you can follow step by step。So we create a local variable。

 we no longer need to leave it declared in a summarized way and you， you can run our example。

It will give the same result。

![](img/94d20d9b74ee42daead616a00fd29f53_15.png)

Here you will try to have the same result as the last class or the best dev。

So if there is any kind of error， it will let you know。

So run the Create Use Playbook here in our file。If you get any kind of error。

 go back and see if you created the wrong directory name。So be careful not to create the wrong name。

So this is it， look， it worked out。Web1 and Web2 are just the web user files of the web servers。

WebWeb2 and WebWeb user have been changed， it's here C， so we manage to catch it anyway。

 there is the variable in the username through the Web server's file in the group Vrs directory。



![](img/94d20d9b74ee42daead616a00fd29f53_17.png)

![](img/94d20d9b74ee42daead616a00fd29f53_18.png)

So from removal it's the same thing， it has to work too， so if you want to test。

 just run the removal command， which will obviously work too。It should work here。

Got the variable here too。That's it All right， now let's see what we're going to do。

 creating a user with a password。So how is it going to work here？

We need to add it to our file and create user。

![](img/94d20d9b74ee42daead616a00fd29f53_20.png)

What are we going to do， Let's create our password here。We just create the user for now。

 so we can't do any login， remote login。So what do you have to do， let's do the creation。

 add just two lines。It's here in the part below the nameline。

 the below user username to these two lines here leave exactly。This way here， the passwords。

AO updated password always， you see here， but where are we going to put this password？

Not only to what will be created like this， but where is the password， what are we going to do。

 let's put it in our web servers file， which is where all our variables are。😡。

So we created a specific file for this。Save here， let's go back to our web file。

 web servers are down here。Let's put our password variable。So change 12，3exlamation mark。

 let me take out the exclamation mark， it's easier this way， so change 123。

 this will be our password。So our variable here is web user。Our password is here， change 1，2，3。

 let's go back here to our create user file and that's it。

Here is our password and always is the same command as the same code we used in the creation class。

Usesrname with password。So it's the same thing here， nothing will change。

 we're just creating variables， saving here we will run the C Use file again。



![](img/94d20d9b74ee42daead616a00fd29f53_22.png)

Then run this same command here in the Create Use Playbook and it will automatically create the password。

Of the user who did not have it until then。So let's go back again。

Let's run the user again and then we'll test it via SSH。Look how cool， so let's go then， SSH there。

Sure， so I'll even copy it here， so there's no mistake at Web1 webb1 web2。😡，Whatever。

 what's the password， change1，2，3， sure。He came in。Look how cool。

 so it already worked We are already connected here， in my case it's a Ubuuntu server。

 I'm going to go out here， let's test it on Web 2。Change1，2，3。He also entered calmly。

So that's working perfectly。Our connectivity or logo login will also work， obviously。

 because we manage to do， which is to create a file here with all our connection parameters and from there remove。



![](img/94d20d9b74ee42daead616a00fd29f53_24.png)

![](img/94d20d9b74ee42daead616a00fd29f53_25.png)

It's also the same thing， from removal， it will also work。Obviously， we haven't changed anything。

 but we are already starting a different type of configuration。You can also do what。

 test on the direct variable in the command so you don't need to create the file because you just want to do a test。

Imagine you dev Ops there， it's there， I just want to do a quick test。

 I don't want to spend too much time creating the files。So what can you do？

Use the Z option The parameter is not less than Z for editing and inside it we put all of your variables that we。

We'll edit， so what would it be like， you put the Ansible Playbook command here。

Less that's for sure this is the minus code， it is strange that it is the extra variables that they overlap with the variables that are already the variables。

Local or global， okay， so it kind of overlaps。It's precisely said that we can do the tests we need。

So here you will copy the same code that you did， that you put there in the file' name， user。

Web admin。E password， Change1，2，3 to leave in brackets is in quotes。Simple， between brackets。

 it is here， between double quotes， it is separated by commas。Okay， so this is the syntax we use。

So it's the same thing we did to see the code。It's the same password change 1，2，3。

 remove the question mark， and here is the admin Web user。

 let's create another user here so we can do the test better。And let's call the file here。

Create the right user so here we are testing the variable。The value of the variable itself。

 nothing more， let's press enter to see if it will work。Here our tasks are working。

Let's see one team was successful， another team was also successful， excellent， then perfectly。

 so let's do the test。Web admin Chdo。So SSH We admin at Web1 right。Let's put the password。

I'll even copy it here for you to see。Necklace， did it come in then？Perfect。

 you can see that this variable here， this variable addition here overrides the others。

The other variables here are for you to test。Whatnot， in the fileile edit， save， go back。

 test the command。Here you can already save time。Something faster and to do the removal。

 you don't exactly need to set the password， just set the username。Playbook Z name， userr admin。

You don't need the password。It is the file remove the user that will do the removal calmly。

Also just waiting here for us to see。And if we do the test， it won't work。Obviously， the Web admin。

Change 1，2，3， you can see that it won't work。You can do the tests and change1， two or3。

 it won't work。So that's it Okay， it's working and see you later。

 Gu In the next class we will continue working with our football course， see you soon。



![](img/94d20d9b74ee42daead616a00fd29f53_27.png)