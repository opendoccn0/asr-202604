# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p15-P15-角色--BV1bjAgzAEAg_p15-

Hello to all students。Okay， one more lesson， this time we're going to go into detail about our role。

So we created our users in the last class， Let's understand more about the role or more specifically about the RB hack。

So Kubernetes supports several types of authorization methods， it's more used， it's theirs。

 and the RB hackCC means role based access control， that is， it would be an access。

 an access control。Roll based that is based on a configuration type and a role type， a user type。

In short， a type of profile that we can translate， so what RBHACC does is basically limit access to cluster resources through resources。

That we have to study later Ro the cluster， role， and we also have others too。

 which is our cluster roles and ours is the cluster。Roll binds。

 so there are four types of access that we have here in our Kubernetes。So let's get started。

 basically our role is to access based on profiles。We talk about a profile as a role。

 let's say it allows you to share these roles with several other users that we。

Created therein in the last class， the user Vor， so we have to want to add a role for him and a profile for him。

 because we only create a user by itself。And we can distribute permissions throughout our cluster so that it has correct access。

And not being allowed access to certain things that he should not do。So a basic model is to allow。

 for example， that it manages some areas， for example， of the。Our namespace， namespace。

This is what you can create， so it's always good to create a new namespace， a private namespace。

 so to speak。That type of user， for that type of roles。And here in our Kubernetes， Kubernetes。

 however you want to call it，  we use this one of ours here， this one of ours。

Authorization which is RBR back authorization OSI。This means you can create and configure these policies dynamically through an API。

Of our Kubernetes and users。Here within our RBAC， they are called Subject。So， of objects。

 let's say of subjects or objects， in short the APIs and the resources that they users may or may not have access to our called resources。

Okay， so users are subjects and their resources are called resources。

The resources they may or may not have access to。So that's the nomenclature。

And we also have another name also called verbs， which you can see here。

 on the official page itself we have verbs， which are verb actions and operations。

It would be a translation of action。In other words， what can or cannot he do。

 what he can or cannot execute on a resource by a certain subject subject as a user that is。

What can he do through a resource and by whom？So that would basically be our nomenclature。

 and as I said， we have the roll cluster too。In the same way that roles are access rules for one or more resources。

However， when the role object is limited to its own namespace， we will also create a namespace。

Single， the cluster is broader， not being applied to the entire cluster。

 being applied to the entire cluster。No matter what namespace it will do。

So you can see that in the next classes。When we create a cluster today。

 we won't even configure a namespace。So that would basically be our logic。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_1.png)

So let's start by creating the basics here， let's create a role here in R&R system here。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_3.png)

So I'm going to call it a project。You can create a file here calledDeveloper if you want。Developer。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_5.png)

We can configure our file here in our markers here so we can configure it。

So the first thing you're going to have to do， let me put one here。A flashy one here。

 not an index here。Now let's create the documentation。It's not difficult。

Here we have our API version， in other words， that's what we talked about in the last class。

 the metadata naming type， the name developer is defined。It's the namespace that is。

 it will be there， right， that we will create， it will be inside the project。

 namespace in this case Project1。Then all permissions will be restricted to that namespace only。

Then we will show you how to create it。And he is， our namespace is correct。

Now let's create the others。The other rules are rules to enter into translation。In other words。

 we have here our API group Auto scalinging API Network KS。We also have verbs here。

 that is actions What will he be able to do， a get he will be able to list， he will be able to get。

 he will be able to search， he will be able to list， he will be able to create。

 he will be able to watch， he will make an update， he will keep the resources。

In case you want to use an asterisk and everything。So it's a kind of generic configuration。

 so to speak， so let's save it here。So we created a role here， but it was not applied。

 nor developer and project namespace。U， we don't have this space theme。

What are we going to have to do， we will have to create it here in our Kubernetes。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_7.png)

Then save the file here。Let's open our beloved terminal here， so how does it work？

Shall we give it a CTL C let's create a new namespace name。Spaccing。Spaccing Project 1。

In other words， let's create our namespace。Then we will apply it。Then give one。Apply May knows F。

Name of the developer file we created。Great， we created a role， now let's visualize it。

Here comes the difference。Well， we already did it in the last class， anyway， or in other classes。

It was common for us to execute the CTL command and that's why。But we have a new commander。

 we need to enlist our namespace that needs to have roles。Therefore。

 I think the namespace works for me and for you， just use Z， it's the same as Project1。

In other words， we said that if you don't specify a namespace， it will always be created by default。

 but obviously it is not interesting to leave everything in the same workspace。

 because that way we can create our roles so we can create our users in short。

 configure our settings。We also have the OCC De CTL De so we can discover more things。

Roole developer。Namespace Project1。I find this one more interesting。

 because we have the name and level of our soil here。We can also apply labels。

 it's important for us to be able to filter， but let's break it down here with notes and our rules policies。

So I find this to be the most interesting part。You will create a URL that will give access to all resources。

All features in the following APIs。Here we have our auto scaling and network apps。

We will have the get list， create command， create command。For example， this one is a Cate command；

 this is an example command。Watch Y update。So we have here some small restricted commands that we have here and that we can use。

And we also did the same in the configuration。

![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_9.png)

If you see it here， go back to our file and our manifest， we have this void here。What does this mean。

 It means that the string of our Kubernetes when we do not use any type of CDN before R。Bar。

 when we create a new workload， for example， they can be part of this API。Okay。

 so we always use it in our configuration。We also have our scalinging。

 which is a group that controls scalability， application scalability。As horizontal。

They are part of this type of group， then in the documentation itself。

 I will show you what this would be， the nomenclatures here we have the app。

 which is the deployment group， we have sets that we have already seen among other network。

 which is a group of English people。That's all， folks。

 If you want to know more about these types of nomenclature。

 they are here in our beloved documentation。

![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_11.png)

Here is the link for you to access。No problem at all。Look here， we have our apps group here。

You can see here auto scaling patchch certification Core extensionsions。Our workflows here。

 in order for you to view it， you need to view the documentation itself。

Just keep listing them all here， I'll be here for hours showing you。

So it is important to always access the official page where all the documentation is located。

And what does each group mean？We have here listing the groups and here are the groups。For example。

 Co what does it do， the Boolean fields， status container， and so on？

So here's our cassette that we made anyway。So that's it。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_13.png)

Our groups。So we can also use the app Resource's white CTL API。We have the resources。

This is more for you to view TA resources。Except white。And what we saw there in our documentation。

It's quite a lot and you can filter it too， no problem。Oops， and then maybe use the bind command。

Ocommando create componentent statusus， get List endpoint namespace node。Well。

 I think it's a little broader， you can create our pods， secret account services here。Anyway。

 these are things that we have already seen throughout our classes。

 past or things we haven't seen yet。We have the job in the English。So finally。

 there is the documentation part。In case you want to see beyond that。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_15.png)

We can create a read only role。What do you think we can do this， so let's come back here， so。

 for example， I want to create a role。A role profile Read only paper So what are we going to do。

 let's basically copy this from here and create another profile， but I will create another manifesto。

😡，The developer and read only。To avoid making it more didactic， I'll save it here。

 basically the same。The same code as the other manifest， OK。

 so here in the rules part here that changes。Obviously the name also changes。

 but the project is the same， it has a namespace， so how would it be read only？

Our API group will be all asterisks， the verbs will be here。They are the verbs。

 these are the actions， so he will just be able to pick and list nothing else。

EOS resources from everyone too。So it's just a profile。A role， let's say， just to list and pick up。

 right？So this role is more， let's say， for management， let's say。Just to be able to visualize。

 so to speak， but if you want to create something a little deeper， we have other commands。Okay。

 but this is more for you to be able to visualize and for you to be able to monitor， manage， etc。

 so you have this kind of project here， our project1 namespace。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_17.png)

Let's see， let's apply that CTL。Apply lesss F developer， read only read only。There you go。

 we were created。Now let's visualize it again， let's do a get rolls here。

The Namespace has already run this command Get Ros Naspace Project 1 weR。

We are working on the namespace environment。Look here at the developer Read only。Okay。

 we can even see it here。Read only。Do you see here？He can see everything。

 but he only uses the get and list commands， nothing else。It's very limited here。



![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_19.png)

Now let's create aDevelop admin， let's create a slightly more sophisticated administration role。

Let's call developer admin， shall we？One more important thing， maybe a little bit here。

 another developer Admin Manifesto。Let's create our own file here。You will be the same too。

But he will have a project， he will have powers， superpowers， what do you mean by superpowers。

 just leave everything as an asterisk with asterisk G groups， asterisk， verbs。

 asterisk and resources， asterisk or a minisus。Because it is only restricted to one project， one。

 remember this too。Let's create another role too。So let's not just stop at that。

He will be a superus not only in the name space， but in another namespace。Why not？

We have no limitations。We will use here metadata kind role the same code as here。Metadata。

 same data name developer amin。Here's where the project namespace2 changes。In other words。

 he is the super user of both Project1 and Project2。So here's where the big difference lies。

He manages both of these projects， so he's a general manager， so to speak。And the same rules。

 the same rules apply groups， verbs and resources。

![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_21.png)

Let's save it here。All done， this is our entire manifesto with our applications。So he is。

 let's say a super user， but we don't have our project to namespace， so let's go back here。

 let's create another namespace and another working project Naspace project2。

Let's apply the same thing we did again。Okay， I'll go。

 I'm going to copy the command to speed things up because you already know how to do it， it's an app。

 let's apply。Two types of roles and two types of profiles were created。

And let's list a namespace Project1。We have the admin user here。And project number two。

 we only have one that we created， actually in namespace2。And if you want to see the details too。

 same thing， let's go back here。Let's give a describe in theDevelop admin Namespace Project one has everything else but without any kind of。

Restriction。And in Naspace project number two as well。Well guys， that's it， it's very simple。

 we just created profiles； remembering that we did not associate this profile with any user。

 we're just creating a profile， access profile， resource profile， usage policy profile。Didn't index。

 so to speak， this profile and no users at the moment， Okay， we're just creating a profile。

 we are creating a highly personalized form， then we will apply it to a user that we created at the beginning in the other class。

So guys， that's it， I think you liked it。

![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_23.png)

Take a look at the documentation I always say this so you can understand better。

 because there are several other types of resources， several other types of profiles。

 so this is the basics， so we can understand。

![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_25.png)

![](img/2f5ad9a5c7c01628c96aaf1797cebbc3_26.png)

So let's move on to our next class。