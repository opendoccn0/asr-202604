# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p134-P134-使用工作区--BV1bjAgzAEAg_p134-

Hello to all students。 How are you all？Well， continuing our class here。

 we work with our remote backend working with Bing。But we still have one more method for us to work。

 which is our isolation， so every time we use terraform for the first time。

 we need to leave our file isolated。So we can work in a slightly safer way。Why。

 because this gives us greater security when working with our infrastructure， as I said。

 he can manage a lot of things， he can raise servers， destroy servers。

And it can also do many other things。So how can we protect ourselves against corruption of some state archive or some kind of？

Of bug。That we have in our infrastructure。And that this does not affect our production。

 so that is our problem； In other words， we have separate environments and they are isolated from each other so that if there is。

Some kind of problem， when you are going to launch a new infrastructure， a new type of system。

 a new type of file， an update， any change that was made does not affect the， let's say。

The infrastructure and production， the one that is being used constantly， being used by。Your user。

 so it would basically be a comparison to a ship。Those huge cruise ships have bulkheads。

With barriers to prevent any type of leak from invading other parts of our ship。So our terraform。

 it has this type of concept that we use to protect our。Infrastructure So， for example。

 we have an infrastructure here that is being used in production。

It is an infrastructure that is being used for testing， write beta testing。

 and other types of environments you want to define。We call this a disjoint set。

So leave everything separate in an isolated way， completely isolated， so that if there is any。

 problem do not affect other parts of our infrastructure。So this is very important。

 this is much more than just a setup。This is security for your business environment。So。

 this is something you have to pay close attention to interraform， we have two midfielders。

 one is to work with workspaces， which is what I recommend。

We work with file layouts that are much more boring， a little more complex。

In this class here we will work with workspaces， how can we work with workspaces here in isolation and isolate our infrastructure through？

Workspaces？So we can store our terraform state in multiple spaces。As the name suggests。

 workspaces that we name。When we work by default in our terraform。

 we have already done it several times， he usually calls our workspace default or standard。

And whenever we go to work， he will work with this type of workspace。

So we will also create a new job， a new workspace。And we'll alternate between them。



![](img/69ad5b39f0177e26f50d1b94eabb635f_1.png)

And here in our bucket， we will use our bucket。Okay， obviously inside it， it's empty here， okay。

 I left it empty here for you to see。Let's create each environment we're going to work in。

A new type of insect folder instance is created。Here in our bucket。

 so that if there is any kind of problem in our infrastructure， some。Type of problem in our code。

 we can revert to a previous version and they all go。Be completely isolated。So it's quite simple。

Let's create another folder here from scratch， let's create a new folder so as not to interfere。

Terraform 2 create a new folder and a new file main TTF file。



![](img/69ad5b39f0177e26f50d1b94eabb635f_3.png)

Let me see here for you to see，terraform a file from scratch。So it's going to be a clean file here。

 open it， open it through your eye。So it's going to be a very simple file。

 I'm only going to work on getting a single instance up， so it's going to be pretty simple code。

 I'm not going to talk about the entire code again， because we've already used them。

 so I guess I won't need to explain everything again。😡，Here is our AWS provider。

And that we will only upload a single instance and a picture here， Uuntu Ser， that's the name。

Example server。And here a tag is very simple。We just need to upload one， a single instance。

 the focus of this class is working with our workspaces and how workspaces work。

Then upload the files star bucket。So that's it。First， our main code， let's see our terminal here。



![](img/69ad5b39f0177e26f50d1b94eabb635f_5.png)

It has form2， just our file。Well， okay， so let's call our terraform in it。It's very simple。

 let's just go up here， and in an instance can give the apply。Okay， here comes the init， then apply。

Sure， so far， nothing new， what we're going to do now is look at our workspace。😡，When we work。

 a workspace is already created。We haven't talked about this until now because it's something that's already。

 let's say， hidden between quotation marks， it is not shown to you。

 but we will show you how it works。So， every time you create a project here in Terraform。

 a workspace is also created， automatically and it always uses the default name， which is standard。

We can work here in our system by creating it here， by launching an instance。

And the cool thing is that when we switch between workspaces， a different instance will be created。

For each， for each workspace。So that's why it leaves our environment completely isolated。

So that's the advantage， as I said， it's a protection。



![](img/69ad5b39f0177e26f50d1b94eabb635f_7.png)

For our sight， hear the cork oakked， hear a single instance。Okay， let's go back to our bucket。

But that's not what's important， what's important is what happens afterwards。



![](img/69ad5b39f0177e26f50d1b94eabb635f_9.png)

Let's now look at our workspace。Here comes the new thing about this terraform class。

The Workspace command。Workspace show。O default So when we worked on our terraform。

 we had already worked on it， we are already working with Workspace。

 but the default workspace then it will store our state exactly in the location specified by。

Our key Let's create a new workspace， another workspace。

Then the  Terraform Workspace command right new new。Then you put whatever name you want。For example。

 test 1。We created a new workspace， the new workspace。Now， notice if we're going to execute our plan。

 we're going to see the show here first， I created it and I've already changed it。

So when creating a new workspace， we switched to it。Let's do a terraform apply again。

 we will be able to visualize it。Here we will give a yes。

The same file we will upload exactly the same file， but let's go up another one， another instance。

You can see it here， we have a new workspace。

![](img/69ad5b39f0177e26f50d1b94eabb635f_11.png)

So another workspace。It will not be changed。Let me see here for ours。We raised two instances。See。

 so these are two different instances。So if you change one in your test workspace。

 you won't change the other。

![](img/69ad5b39f0177e26f50d1b94eabb635f_13.png)

I'm going to use our terraform destroytro here。We are not going to destroy our default workspace。

 just the test one， for example。If there is a problem， let's say only test1 will be removed。

 test 2 will be the default。

![](img/69ad5b39f0177e26f50d1b94eabb635f_15.png)

Sorry， the default workspace will remain， let's watch O20 keep turning off what I just created。

The other instance that is in the default workspace will not be changed。



![](img/69ad5b39f0177e26f50d1b94eabb635f_17.png)

It's already being destroyed， we are now closing our instance。Did you understand。

Let's go to our workspace， I'm still on test1。So the default， it is intact。So we can view it here。

 and every time you create it here， it will be change。For example， Workspace text2。

Let's create another one， another workspace text too， do you see here？😡。

It's from and run the apply command again。Let's create an instance in Workspace textex 2。



![](img/69ad5b39f0177e26f50d1b94eabb635f_19.png)

Update here。See， let's upload another instance here， look。



![](img/69ad5b39f0177e26f50d1b94eabb635f_21.png)

In test 2， this one here。四。😊，And if we change the environment， we change the workspace。

Let's see here。I'm on Test2 and we're going to go back to our default here， go back to our default。

How does it work， we use the command。So we can switch the select Terraform Workspace select。Let's go。

 let's list it Actually First， let's list， so we have the default， which is what is already created。

 the test and Test2。The asterisk shows where you are in the test too。

 if we want to go back to our test1， we use theterraform Workspace select Test1 command we change。

Of workspace C。It's the Run the list。So we are in a test environment1。



![](img/69ad5b39f0177e26f50d1b94eabb635f_23.png)

If we run the apply command again， it will bring up another instance， which would be this one。



![](img/69ad5b39f0177e26f50d1b94eabb635f_25.png)

Y， we're done。

![](img/69ad5b39f0177e26f50d1b94eabb635f_27.png)

So folks， that's it， okay， working on our backend with our S3， our bucket。Let's go Dar bucket。

Let's now work with our isolated state files。

![](img/69ad5b39f0177e26f50d1b94eabb635f_29.png)

So here we go， so let's go back here to our main file。And let's add this code at the end。Very simple。

Just this code here that our backend meets the name。It goes by the name Terraform 1993S3。

 which is the name of our bucket， No， you create your own。



![](img/69ad5b39f0177e26f50d1b94eabb635f_31.png)

And we go and go to our default。So we can come back here， so we can。

So we can initializeterraform in it。It ended up with a back end。We can play then。

So how do we have our workspaces here， which one will we work with by default let's work on our default for now that's it。

Then we will alternate。So let's give the list here， look。We are at default， are you seeing default？

And now let's apply Terraform to upload our state TA bucket。All set， how is it。

 how is Rs already created？And what about our instance， then nothing has changed。

But we can change it here， let's go to our test one。I don't think it exists。It was created。

 let me create a new one here。Test1 and applyly。You can see that every time you create here。

 when switching workspaces， a new one will be created。

Folder there on R S3 Let me see that this has already been created here， look。



![](img/69ad5b39f0177e26f50d1b94eabb635f_33.png)

Come in here， see here。The Test 1 test 2 folder has already been created， see。What about global。

 this one is the default。Here we also have the ENV which is the environment。

 the test Workspace and Test 2。See， each one has its own state file。Are you seeing it？



![](img/69ad5b39f0177e26f50d1b94eabb635f_35.png)

Did you understand， so that's how it works， so if you're going to have separate environments here in your bucket。



![](img/69ad5b39f0177e26f50d1b94eabb635f_37.png)

So you will have separate files with folders with different names， the name。

 the name of these folders and the name of your workspace that you created。So guys， that's it。

 so it's really cool for us to be able to learn how to create our workspace。

And here we will have all our workspace types， which is what I recommend working with。

This way you can have separate environments。And if you are going to destroy， for example。

 a virtual machine by accident do not affect the other instances。

So you can see that SEM was created here。

![](img/69ad5b39f0177e26f50d1b94eabb635f_39.png)

One changes the other。If you are going to run the destroyy command。It has the destroy form。

 then our instance will be destroyed。But it will be the instance of your workspace。

Is that of other environments， not of other workspaces？It will remain； there is none。

 no type of problem will remain and will not cause any type of problem。



![](img/69ad5b39f0177e26f50d1b94eabb635f_41.png)

So that's it， So this is a cool class to be able to work with isolation。

It is a security that terraform provides you so that you have different environments。

 production environments， environments， test to test， beta， alpha test anyway。

 so that's it they are separate and isolated environments。In your terraform。

 so that there is no problem。

![](img/69ad5b39f0177e26f50d1b94eabb635f_43.png)

So I'm going to update it here， I've already destroyed another one， you understand。



![](img/69ad5b39f0177e26f50d1b94eabb635f_45.png)

So guys that's it， so I hope you enjoyed it， if you have any questions， ask them here。

 you can take our course and the file is there for you to do the download。

 simpleple file doesn't have any big news。

![](img/69ad5b39f0177e26f50d1b94eabb635f_47.png)

![](img/69ad5b39f0177e26f50d1b94eabb635f_48.png)

Only terraform workspace was the new thing in this class， so that's even more。



![](img/69ad5b39f0177e26f50d1b94eabb635f_50.png)