# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p16-P16-ClusterRoles--BV1bjAgzAEAg_p16-

Hello， all students。This time we will continue。Are we going to work with clusterlu or do we work in the last class with role only in this class we will give？

Continuity。So we already talked about it in past classes for it to be applied。

 we have to allow her to read and list any。Resource type in a namespace。R cluster。

That was tricky if you want to apply another common role， let's say。So with that the cluster roll。

It is used so that it can be applied automatically。So you can do it， but Grant。

 you already give permissions to the other roles， so it manages this from here。

So here we have some settings that we can use and configure。Let's start with the basics。

 let's create a manifesto so we can understand。

![](img/afce98a99f8c5b1f32814c02a571da0f_1.png)

I'll just call it read only， just so we can understand another manifesto。Called Ra call， i。e。

 Read only。And there is no manifesto。Since it has no namespace。

 then it is automatically applied to all our resources。So let's go to our API here。

We configure it here。Our metadata， our data。Be careful when copying， so you don't break the line。

 the line spacing only in our rules will be just。For reading。

 it will be basically the same thing we did in the last class， Okay guys， there's not much。

 not much new， just divide it up so it doesn't get too tiring or too boring。But it's the same thing。

 the API groups total get Get leasts watch and resources are also general。

The important thing is the actions， so here is our restriction， and here is also our difference。

Cluster roll you can see that we don't have a namespace。As I said， this type of permission。

It will create an object， that is， the user that will be given to a specific user， for example。

 Vitoror， who we created， John， finally， the user you created in the last class is the producer of our cluster。

How did we create it in the last class user VTor， is he the operator of our cluster？That we created。

So you need to have full access to all resources from all namespaces。

So we created just one for just one for reading。So let's create one for operator。

I'm going to call it， I'm going to create another manifest here。

 I'm going to call it clusterster operator。So let's create one more。

 we created this one just for reading， it's very weak。

Let me comment it out so it can't be read by our code。So the same thing with perversion。

 Our client will be our metadata cluster， that is our data。Will it be our data？Will they be our name。

Cluster operator。And here are our rules， so， like I said， it's going to be general。

 so it's going to have all the asterisk accesses on everything， the。

APpiI groups and verbs in their actions。E knows resources。Okay， so it will be general。

Remembering that I am not applying to any user， I am just creating a profile for our cluster。Total。

 that is， it is， he is one。A general profile for all namespaces within our cluster that we will apply later。



![](img/afce98a99f8c5b1f32814c02a571da0f_3.png)

After that， let's see here our beloved KIBCL apply Ter。Cluster operator We created another role here。

 in this case it was a cluster roll cross。Then we will apply our permissions with bind， okay。

 we will see that in the next class， it's well separated。



![](img/afce98a99f8c5b1f32814c02a571da0f_5.png)

So that you can understand the differences， it's all here in the documentation itself。

Then you read it and what kind of profiles can we have？For example。

 here in the documentation he created an APII groups with the resources in quotes " here only with secret。

"，So you will work with secret， which we have already seen in previous classes， it's secret。

 it's inside secret， he will only be able to pick up， view or read one secret reader。

He will just read，  Oh secret， that's all， so it's a profile that we create that he's just a reader。

 secret。Then again， we apply these profiles to our users that we created。So folks。

 that's it I hope you liked it， a very simple class， and let's move on to our next class。



![](img/afce98a99f8c5b1f32814c02a571da0f_7.png)