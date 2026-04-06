# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p17-P17-使用绑定的权限--BV1bjAgzAEAg_p17-

Hello to all students。This time we will work with permissions。More precisely with bind。So。

 as we said before， our roles are clustered； roles are just permission definitions。

 they are profiles that we create。But these definitions that we created in the last class need to be applied to users through。

Of other objects that we call role bindings。It's the cluster role blindd。

Bines are the permissions defined on rolls and their clusters。

The cluster rolls for the objects and groups。Okay， so in our case。

 we have some groups that we created。But we also have some users that we created back then。

In the last classes we created just one user， but you can create other users that。No problem at all。

And in addition， we can guarantee access to a series of accounts。

 so the difference between the two are basically the same。

 the difference between a role bind in the cluster world blind and goal of the role and the cluster role。

So while role blind， it can be applied in one。Roll only the cluster roll and it should be applied only in a cluster roll bind。

So that's the logic here。And also regarding the namespace， the cluster role bind。

 the cluster role are not either。No， it is not defined， the table namespace is general。

 so you have access to the entire cluster。So the first thing we're going to do here is create a new file。

 a new manifest。Let's create our first bind， so let's look at our user and create a role bind so we can do it here。

So let's see here， I'm going to call itDevelop rolebind because that's what we created in the last class。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_1.png)

Our developer has the same structure as the other manifestos， so it won't be that different。

So the CAA part will be roll bind and not just role。So we already saw this in the last class。

Then you put your name and your project。The name may be the same， regarding the role。

 but since it is a roll bind， then obviously it will not generate conflict because it is another type。

So it's a different thing。Here we haveDeveloper and our namespace， which is Project1。

So let's see our project here， our subjects that we create。

We can create the client with group name device and our API groups， which is important。

We always have to leave our blind and World Cup configuration in our configuration。

 which is of the bind type。The name of our role is our developer， which we created。

 our API group that we created。So here we basically create a world bind that will be applied to all the subjects we have。

Here in R。In the subject， we have groups here。And our deficit is that in this case。

 he may have several clients。It is not mandatory to have only one client。

 so you can have a client with user with group， with rule with account。

 then you can have multiple types。Furthermore， we have a key with our role which has the name of the role that we are going to apply to this。

In this case， it's our developer that we already created in the last class。

And basically here we are saying that we want to create a developer call， whether applied in。

 subject our client a group， that is， a group of users and we will call this group of ours。

Verb deficitit users。You can call the example name DBA， which is a database name。

So you can create whatever name you want here， and this will be the same structure that we will follow。

In our other manifestos。So save it here， save it here， and let's apply it。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_3.png)

It's true that CTL apply。Speaking lesss F is the name of the file that is the developer role bindd。

We can create Let me see here there was an error here in the client。

 there is no dash here in the role Death。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_5.png)

![](img/b58a5b15ecaa0d16818932d93d1e67cc_6.png)

Now he will just update it here for you。So it was created correctly。We can see the details。

 give a get。That you tell get， roll， roll bind。Space here in this case。

 there is a namespace because it is a Project1。Right。So our bind has already been created。

You can useDescribe。To get more information。Give a describe here。Describe， then do a CTL，DeBd。

Then you have to enter the name， which is the developer。So you have to specify the name here。

 let me copy and paste to save time， so we found the name and we're going to define it here。

Let's see， in truth， so here we have the name or label that has not defined any annotations。So far。

 role developer in the subject。We have a group of 10， but it's just one group。

 so you can create other groups if you want。Now let's create another one for our other group。

Let's create another one， another one and another world bind， but it will be read only。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_8.png)

So let's call it read only。To get better。So let's call it read only here。

And it will be the same structure。The important part is the RBC authorization。

Metadata will also be the same thing。Roll bind。Our namespace name will be intelligent。

 which is the by that we call subjects。We will have a client group here， let's call it the buy group。

The name is group。It will always be the same， okay， that's it。

Something we have already seen in past classes in our RE。

Let's call our roll card roll and what is red only？I remember that we created it in the last class。

 so we will name it。So that's where you'll give permissions。No read only。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_10.png)

All right， let's save it here and then we'll create the cluster。But for now。

 let's just go with the role for now， same thing as CTL apply minus F。Read only double bindd。Exactly。

Let's visualize， let's take another direct crime again。I will not create。

I'm not going to take the gate， in this case here， what is the name again？



![](img/b58a5b15ecaa0d16818932d93d1e67cc_12.png)

Intelligent。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_14.png)

Our manifesto always see the manifesto， that's why it's important to create a manifesto。

 a special name indeed。Project1 right， right。So don't come in here， look， we created another group。

 byG。It is associated with the read only role that was created in。In the last class。

 we will create a bind， a specific bind for a user。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_16.png)

Let's move away from the subject group part and apply a specific user。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_18.png)

The user we created a few classes ago， called Victor。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_20.png)

So let's apply this permission here calledDevelop Admin Bnd。He will have powers。By developer。

Subject project Project aDevelop amin。We have a user here called VTOorR。What is our name？

We created it and it's a user， right， that we created too。

So now you will be applying our developer here and we will define which role we will。

Take as reference， he's a developer admin， who has access to everything。Let's take the name here。

 developer admin and apply it。So he has here the profile applying to the user VorR。

 the right profile， the URL developer admin， the。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_22.png)

We've already seen him。Let's see that CTL again。Describe。Roll。Namespace。Project deploy a project。

Acer， right here。So he has it all； he is an administrator， he has access to everything。

Developer amin， so we created this profile， according to this profile， he has access to everything。

 all resources， all nouns， all verbs， which are our actions。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_24.png)

So it's everything we create a user profile。User administrator， Anyway。

 let's create another one here， make three，3， three dashes here， and let's apply it。

Another permission will be basically the same。But we will apply it in the Project2 namespace。

 that's the only difference in practice， doing everything the same。

We create the namespace right number two， so it will be the same thing。

It's only going to change here look， now do you see the namespace project number two？😡。

But it's just going to change， so when you put more than one namespace， you put it here。

 but you are not required to put it here。😡，Remembering is not。

 you are not required to put the same type of profile。You can put another profile in that namespace。

 do you remember that， so it's highly personalized？So you create。Object。Then you create a user here。

So follow the same logic of user， the username that we created at the beginning there。Victor。

Any other name？Then if you want to put a read only one， you can， feel free。

Kid Ro the name we created developer admin。And put the API group here， but you can get another one。

Com on， let's go back here so we can see。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_26.png)

They get here so we can see。Just roll。We have developer， admin and Read only。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_28.png)

Weed shows， Let me save my file here。We chose。ODevelop amin。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_30.png)

Let's see here， the developer admin put this one here。

 but if you want to apply another developer role again。You can either read only or read only as well。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_32.png)

So here the profile you want applies。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_34.png)

It's in the Gamespace 2 project， remember？Here's space too。There's only one， actually。

 then it's okay， but if it was another project or another namespace。

Then you could put another one here。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_36.png)

No problem at all， so this would be the configuration logic normally。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_38.png)

Let's save it here， let's apply it。Let me speed up here so it doesn't get too long。

Both were created just right。Now you can even get the get， the get and the De for Project1。

 Project 2 Look here。It was added successfully。All right。

 now let's create our last two neighborhoods。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_40.png)

We created the cluster。The logic is exactly the same， it won't change， okay。

 the manifesto is also exactly the same， it just won't have the namespace Let's create another file calledRead Only。

Here it is the same， the same logic。It's the same syntax。APpiI Award。Cluster， roll， bind。Metadata。

Name read only subjects。User Vdoor。In this case， we apply it directly。

APpiI Group We can use the same thing here that we used and if you want， you can apply a T cluster。

In the other role。In this case it has to be the cluster， obviously， we will use clusterlu。

 what did we create in Read only？The same logic is saved。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_42.png)

So as there is no namespace， we apply it directly to our cluster here。

Let's run it and you can apply the same command normally without creating our cluster。

In case you want to see the same thing。Now let's create one for cluster operator。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_44.png)

You can create as many cluster operators as you want and one more。Another profile here。

So we can create。Creating the same logic here。Cluster operator， the same manifesto， practically。

But here there will be another user that we didn't create。But it could have also created John。

 for example， or the two user III。Then you apply another user here that you want and create the cluster operation so we can see it。

If he has it， it's a cluster。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_46.png)

Otherwise， it will give an error， I mean， it won't give an error， how is it not going to be applied。

 because it doesn't exist。But let's apply creating。Let's get a get here。So we can see it clearly。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_48.png)

So guys that's it， okay， so we managed to apply our permissions， we managed to apply our bind。

In case you want to know， here are some more examples for us to visualize。

Then you can use the get command so you can test it。Get the get， put the API namespace here。

 if you want to replace it with space， put the name here。Of the pod and the log， for example。

 so you can test it。And here are other types of account bind for you to view。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_50.png)

Finally， we have other types of configurations， okay， so that's it， it was applied， it was created。

 we created it by role， we created the bind and we created the bind。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_52.png)

And we created it for the cluster as well， so in case you want to list everything。

 I'll leave you with a command。It's a little big， but it works like a big command so you can see everything you've created。

Cluster roll bind everything that is a giant command here。World birdird cluster Bird of all spaces。

 organized here by kind metadata by service。If you have the server account。

 it can be a little confusing， but it will list everything for you kind。First。

 then we have the namespace and name and services if a service was created。

What are these that we created here？Project 1 is Project 2。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_54.png)

There is also here。The cluster Project1 and2 the cluster。It has no namespace。

 remembering again and here is business intelligence。



![](img/b58a5b15ecaa0d16818932d93d1e67cc_56.png)

We haveDevelop developer admin Project 1， Project 2。

The ID1 that we created also has it and there are others that the system itself already creates。

 or when you install Kubernetes it already creates it for you。

 so these are things that come automatically so guys， that's it。I hope you liked it。

 remember that these commands are available for you to follow correctly。

This is any kind of problem in creating the manifesto， like Kubernetes again， it changes a lot。

Just follow the nomenclature here， sometimes version1 changes to another nomenclature。Anyway。

 it's normal that they change constantly。Kubernetes is always under constant development。

 so it doesn't have a long stable release， so to speak， like this。

 so if anything happens I'll update the files， I'll update the settings I can。

See if the update will work。But that's it， always follow the files which are important for documentation too。

That's why I always leave the references for you to view。So that's it。

 I hope you enjoyed it and let's continue our course here。Let's go to our next class， that's it。

 hugs to everyone。

![](img/b58a5b15ecaa0d16818932d93d1e67cc_58.png)