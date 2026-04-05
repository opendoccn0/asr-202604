# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p03-P3-标签--BV1bjAgzAEAg_p3-

Hello to all students。Well， in this class today we will understand more about levels and translating into Portuguese about labels here in our Kubernetes。

 basically levels or labels， they are key value pairs very similar to JO formatting。

Here they are attached to our objects in our ports and with this we can specify our。

Identification We can give more attributes to objects that are meaningful and relevant to users。

So we can always place ourselves below our metadata in each。Container， which is actually them。

 the labels。They can be used to organize and select subsets of objects， making it easier。Thus。

 its location and filtering。And also our labels。They can be attached to objects at the time of creating our template or later。

 you。Can add， modify or even remove at any time。So that's also possible too we also have the notes right。

 which is another type of metadata that we usually put below or。Close to our lips。

It's also a way for us to be able to put some kind of note， some kind of relevant information。

This is relevant information only； it's here， in the documentation itself。

 they have a list of what would be relevant。Note when you place it。What kind of note is relevant？

Or generally what we use the most。Only one example is required to be placed。

 you are free to place whatever type of note you want。This is also important too。

So basically each object can have a set of key value labels， there you go。

 put it here and define key1。That key value，2， that value is each key。

It must be unique to a given object。😡，Cannot have identical keys。

And that kind of labels Our valid labels have two segments and optional prefix and its separate name。

 for example。By bart is the segment。It has a certain kind of syntax to be followed。

It has the characters to be used from uppercase A to uppercase Z0A91A to uppercase C。

We have the traits， the underlines have the dots and some alphanumeric characters between them。

So we need to respect this type of character limitation that we are going to use。

If any type of prefix is omitted， the label will be considered private to that user。Okay。

 this is also a type of request as well。So let's create our file here。We will create four files。

 which are four deployment type files。So for us to be able to work with some type of labels so we can visualize our focus。

It will be a labels， the rest at the moment will not interest us。Okay。

 so let's create a file here called Test。To keep everything documented， test deployment prod。

In other words， it is an application in production that is one of our tags that we will use here in R。



![](img/8625a55999d5bad38b15a7de15ef9d16_1.png)

Our file。So let me put the difference here in our file。The difference will be here on our lips。

As I said， the rest here doesn't really matter。The important thing is this tag of ours here。

 so we have our lips。Then you put whatever you want here。Here it is free。

 and for you to be able to use the parts here of your labels， they are free。



![](img/8625a55999d5bad38b15a7de15ef9d16_3.png)

It gives you in the documentation itself good practices， so to speak of what you can use。

 for example， stable release， release or canary。You are a candidate， your environment。

 if it is in development， if it is in production， then we have some here。

Some types these are examples of labels that are most used when creating。Also。

 it only gives one option， but as it is written here， feel free to create your own。

Own their own labels。

![](img/8625a55999d5bad38b15a7de15ef9d16_5.png)

You don't have to follow this from here， just one example， so in my example。

 I set the version of that application of Rs to version 1。If it is numeric。

 you put it in double quotes to avoid any problems。The name of our application is our environment。

It's in production， it's in testing， so you can put it in。You can add here and write here too。

It's another important part， which is the type of application。

 so our deployment is another type of application that we are going to use。So let's save it here。

 yeah， let's create it。

![](img/8625a55999d5bad38b15a7de15ef9d16_7.png)

So how do we create it， we use CTL applyly。And the name of our file here。

 which is the test we created。If I'm not mistaken， it's this one。And it was created。



![](img/8625a55999d5bad38b15a7de15ef9d16_9.png)

Now let's create other files， other apps with different labels， version 2， trial version 2。Anyway。

 so here you can create whatever type of file you want with labels。We're going to create four。

 so we can play around with filtering later， learn some commands for this here。

Let's create another file。This will be the Pro of production。The other will be the test test。No。

 I didn't create a very original name here， but the name of the application will be test。

It is the type of development and it would still be in a testing state。Version 2， the same app。

Test version。What about our environment， Our involvement with him is still in the testing phase。

Like I said， the rest doesn't matter for us， I just put this here so we don't run out。

Without anything， but the lips are the labels。And the most important part is OK。

 and the replicas How much is here， but the most important part is and here's version 2。

App Testest is an environment test that is different from the other one。

 which is the pro one that is already in production。Here we say。

 and let's save it here and let's apply it。

![](img/8625a55999d5bad38b15a7de15ef9d16_11.png)

Let's create our deployment here。So the same command， and applyly calls the name of our file。

Then another deployment was created， which is Test Prod and Test Test。



![](img/8625a55999d5bad38b15a7de15ef9d16_13.png)

Let's create two other files。Let's call it prod and staging。

 which is what is stagnant and the other that is in production。

Let's go Test 2 and another application Test2。So follow the same logic， only our labels change here。

 the rest remains the same。Here is labelbel's versionion 2 test 2 is another application。

 this is our Environment app in production。Let's apply it again， let's create it here。

 go back here to our terminal and create our file here。



![](img/8625a55999d5bad38b15a7de15ef9d16_15.png)

Remember to enter the exact file name to avoid any problems。

So another deployment was created in our last file， which is the string。

 which is the development stage。

![](img/8625a55999d5bad38b15a7de15ef9d16_17.png)

We also create the same logic here as the other file。

Deployment will only change our stage of evolution here。



![](img/8625a55999d5bad38b15a7de15ef9d16_19.png)

Now let's save it here。Give a CTL。Minus F。That apply less F。All done。

It was created so I created four types of applications in deployment， as you can see here。

Now let's make our settings here。Well， I created it now what are we going to do， let's filter。

 let's find it， so how do we find them？😡，What is the？Deployment。Therefore。

 I have created the information that we have already seen， but we can filter it by labels。

Which is the part that is important， now， show labels， which are our tags， right that we created。

So here's the text or Environment app。An introduction or is it in testing version 1 version 2？

Here also version 2。Here also version 2 anyway， so we have our labels and it's with these labels here。

As I said at the beginning of our class， it is important for us to be able to filter and find and identify better。

That kind of pose we created。Now we can change that from here， we can leave it in candidate mode。

 for example， as the documentation itself states，  we have it in a stable version in a release version。

 EO Canary。

![](img/8625a55999d5bad38b15a7de15ef9d16_21.png)

So let's leave it， let's change some of these labels， let's put them here， let's actually add them。



![](img/8625a55999d5bad38b15a7de15ef9d16_23.png)

So how does it work， let's use the Keep CTL deployment command call the name of one of them。

 for example， text text， I'm going to call this little guy here。

I put it here and our canary true applies it。In other words， we added one more label。

So let's review our command again。Run the same show label's command here that we ran。

 you can see that now we have added one more。Label on it that didn't exist before。

So here we have our canary Tru， which is true that it is Boolean。Is it true or false01 anyway。

 so here it is， look， a configuration are labels。We use that too。

We can also use the minus0 option so we can filter which ones have this type of tag。

But less option L Kennedy。Do you see Kennedy here？We have one with that kind of tag here or we can remove it。

We added here to remove the dash and the name of ours。The name of our key。

Let's put the value that will be removed。So you don't need to put it， just put a dash here。

 remember to correctly identify the name of that spot and the label that was changed。

Let's visualize it here in labels。Did it go back to how it was before？So this is what we add here。

We' viewed it and removed it successfully。There is another issue as well。

 which is our selector label， which we can still use selectors to filter。The Lis and our Kubernetes。

 it also uses the Boolean form and is also used a lot， for example。

 in the reapplying set that we saw in a class at the beginning， but we'll see more about that later。

So let's display all our pots， not our deployment， but our pots。



![](img/8625a55999d5bad38b15a7de15ef9d16_25.png)

As each one has two， in the replicas part。

![](img/8625a55999d5bad38b15a7de15ef9d16_27.png)

Everyone has two， as I said， so I'll have one， two，3，4，5，6，7，8。

So we have several of the same ones here， so here we have our APIs， which are our lips。



![](img/8625a55999d5bad38b15a7de15ef9d16_29.png)

So app test test test。Basically， these are what were created。We don't have our labels。No。

 we didn't put any new ones， so we just put one in our replicas section。So it's not here。

 there's only one， there's just we only have one label， but you can add others here if you want。

 there is version， for example。You can add the one below here。



![](img/8625a55999d5bad38b15a7de15ef9d16_31.png)

No problem at all， but that doesn't matter much。So here we have our labels on our jars as well。

Here we have our template， which is her identification。And we will see more later， regarding that。

 but most importantly， how can we list our pots too？

And we can also use the selector to be able to filter as well it's an optional one too so imagine yourself with several types of labels。

 do you want to filter this， then you use the selector command。

 then you put here the key value label that you want to search for。For example， app textex。

 which are these first ones。There are four。So there are four that I have， so  one，1，2，3，4， right。

So it's here and it will do our filtering correctly。We also have a set of values； for example。

 I want to filter the lips， the labels that have the test and the test to， which will go in。Show all。

 but it's important that we learn how to do this。Then you put the word app as the key。

The word and parentheses here is closed and the values inside， separated between commas。

So for example， test and test 2 What is this one， this is the one here that we're going to go。

 we're going to want to filter， press enter， then it will show us everything。

But this is also a way for us to filter as well。And also。

 if you want to filter some other type of labels， for example， arc canary， which does not。

We have none， okay， but it's here。In other words， none of them have the canary page enabled calledTrue。

 which I removed in this class。But we can use negation， so we use the same command。

But you use a question mark here in our selector and you can't use deployment。Okay。

 you can use the selector in the deployment itself and useNgation， that is， if you don't want it。

 we don't have any。So here there is no canary in all， so that's the logic。

 so if I searched here and none of them have this type of label。

 then the negative is the affirmation of everything。So look here。Okay， so I showed them all。

Since there isn't one， you put the question mark and the negative here。And for all of them。

 you can test for all of them， you can combine positive with positive and negative affirmations。

For example， I want our label to have the test label but not have any。R Kennedy is4。

Successfully filter our labels here Well， it's like I said， there's also our notes。



![](img/8625a55999d5bad38b15a7de15ef9d16_33.png)

For example， if you want to put our notes below， you will put them below the indentation。

From our metadata。So you put some kind of note。But they have to be the relevant ones。For example。

 some icon images where some type of icon image of our website is located or。



![](img/8625a55999d5bad38b15a7de15ef9d16_35.png)

Icon of our URL， among other things。How is it here in R， our examples？

And for you to be able to follow good practices， you need to create a quality file。

So here are the URLs。Anything important？Release ID Setting records。Our branch is also very important。

Among many other things， so follow along， then you read the documentation to see the examples that we can be using as。

Annotation What are the best practices that we can use and finally。

 let's learn how we clean all of this here。

![](img/8625a55999d5bad38b15a7de15ef9d16_37.png)

Remove all of this。So we can come here， we can put or filter some label only。For example。

 our De deployment Command。Use the selector to filter what you want to remove。

 so we use the selector to search。According to a filtering， but we can also use it to remove it。

Then delete app text We removed two just let's look at the show levels to see if it was really removed。

Let's go back to our show Las command here the test2 was successfully removed and what is left at the moment。

The test app has been completely removed， now to remove everything just use the optional dash dashash。

What are they all for？There we only have two。What is the prod EO standingd？Let's use show labelbels。

 which is the same command I just use。Nothing will be shown。So guys this idea。

 I hope you liked it remember that these commands are there for you to use and create the files carefully。



![](img/8625a55999d5bad38b15a7de15ef9d16_39.png)

In the indentation part。Be careful， use the space bar in the arrow， so that changes。

 so that there is no error here， then that's it。If you have any questions。

 just ask you can do it on our course forum， Hus to everyone。



![](img/8625a55999d5bad38b15a7de15ef9d16_41.png)