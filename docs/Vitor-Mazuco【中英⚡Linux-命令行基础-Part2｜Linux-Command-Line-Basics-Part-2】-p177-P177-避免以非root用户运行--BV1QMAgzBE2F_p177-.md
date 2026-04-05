# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p177-P177-避免以非root用户运行--BV1QMAgzBE2F_p177-

Hello to all students How are you all Well， this is when we are going to work with Docker so that we can avoid running a doc。

From a container as a nonroot user。In other words， it is important to define the privileges of how Docker is executed。

 including when。We treat them like common users， whether they have the proper permissions or not。

The appropriate permissions， a common user can use Docker and Run commands or run some certain types of applications。

Programs that do not and did not originally belong at root level。

So we have to do this to avoid problems and avoid certain types of disorders。Or even what can we do？

Allow the execution of a type of application or a program， a file， etc， to be filtered。

Only for that user running Docker。So basically we're going to look at execution permissions in this class。

Let's start here， so we will have a common user here， user VDor。

And remember that this user must be part of the Docker group for it to work correctly。

Then you can give the command Super user Mo Docker and include the common user VDorR to the Docker group。

For Docker to be able to run the root user normally。So if you haven't done this， do it。

Execute permissions。Add the Docker group， the regular user， log out and log back in。

It can be via SSH or via terminal。No， there is no problem whatsoever。

 and now let's enter rootot mode。So I'm from the South。

 remembering that this user has to be there in the Supers files， so， for those who don't know。

 go back to our group and user permissions where we talk about。Details so here's a user。

Let's create a normal file in it and we'll modify the permissions on that file。

So me as the root user at the moment， let's create a file。A file with simple content， for example。

 you cannot see this TXT file。And let's give it a mod。

Let's change its permissions to only the route user and group。Ell Stone。

So our file here is just for user as Ro Group。So we managed to restrict it as much as possible。

 can't see， can't access， can't execute， can't remove， can't do anything。

 this file if you are not a root user。Okay， let's get out of here。

Let's go back to the common user Victor and let's do a cast just so we can visualize it。

You can see that it won'， we won't be able to， obviously it will give permission here， denied，Okay。

 but we can try to get around this from here。So， for example， you have a file that is secret。

Be restricted to rootot user only we can run this as a Docker and you know。

 bypass these rules and run the file anyway。So how can we do it， let's create a Docker file。

User Victor himself。Stay tuned here user as I will work and create the files。

So let's create a Docker file user Victor with simple content。Okay。

 let's use Uuntu itself okay even using another system， there's no problem at all。

 Uuntu here let's copy it our top secret。Let's play a secret directory and we'll give the same command。

 which is the CA command so we can view。So let's save， let's exit。

 let's log back in as the root user and let's create a build。Let's build our Docker。

As rootot user OK， so Docker image build， let's create how his image will be image。



![](img/16ed58bd543865bc421831b68357072e_1.png)

![](img/16ed58bd543865bc421831b68357072e_2.png)

Okay， let's go out。Let's go back to the common user。



![](img/16ed58bd543865bc421831b68357072e_4.png)

Remembering that we now have two files， a Docker file that has the user permissions that VorR is trying to use。

User VDR in the group Victor， and we have a top secret file that we cannot view。

It has root user and root group permissions； Let's run our container。

Let's run a node with our only A Rs through our Docker file。

You can see that it lubricated the access， that it is， we were able to view our file end。

Even running as user Victor， and this is not good。We are basically circumventing the privilege rules of our Linux。

This cannot happen。So what are we going to do， let's change our Docker file so that we can create a unique group and permission for this。



![](img/16ed58bd543865bc421831b68357072e_6.png)

![](img/16ed58bd543865bc421831b68357072e_7.png)

In other words， we will create a group just for executing our Docker。



![](img/16ed58bd543865bc421831b68357072e_9.png)

![](img/16ed58bd543865bc421831b68357072e_10.png)

So create a group here with the name of 3000 with the name of group。

The name you can give it is whatever name you want to give it， our group here on our Linux。

 let's add it and add our user。Our user。Let's add user and user and add him to the demo group with 3000 user with ID 4000。

And let's try to simulate our restricted file usage。



![](img/16ed58bd543865bc421831b68357072e_12.png)

So let's change it to a common user， user Vor。And then we will rebuild again as Ro user。

Let's go south from south。Let's do a build image building again。



![](img/16ed58bd543865bc421831b68357072e_14.png)

All done， so we run our group ad， create our user， execute the user user， and that's it。



![](img/16ed58bd543865bc421831b68357072e_16.png)

![](img/16ed58bd543865bc421831b68357072e_17.png)

Now let's exit our root user from here and return to the Common user or Victor user。

Now let's run our Docker here。Now yes， now only the user。

 which in this case is user and the user that we created。Only he can actually view the file。

Any type of user。Regular users will not be able to access our file because it was a privileged file。

For rootot user only All right then， Gu， so you can do this。

 this helps a lot with the security part regarding Docker， not just users like Root user。

But regular users can also view other regular users。If you do not give proper permission for use。

So all of this here are the good security practices that we do in our Docker。So guys， that's it。

I hope you enjoyed it and let's move on to our next class。



![](img/16ed58bd543865bc421831b68357072e_19.png)