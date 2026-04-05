# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p96-P96-按数据库分离目录--BV1QMAgzBE2F_p96-

Hello students。Well， it's another lesson here， let's work with configuring databases separated by directories in our MongoDB。

So how does this work， that's very interesting why because in certain system and application scenarios。

 ultimately the workloads in our database data if it is too high。

 consider storing it in a database or on disks and volumes。Separated why。

 because the ideal is to always have it physically separated or by raid。Anyway， on separate disks。

 because we can guarantee this or we can greatly increase our ours。

Input output of the disk and that it does not overload。So this will make things a lot easier。

 so this is a redundancy technique， a technique to avoid congesting your discs。

So this is really interesting， even if you separate between disks and don't overload the reading。

End writing。Additionally， it also helps to separate against fault domains。

 so it's also very interesting for us to do this separately， so each record。

Bea database or each directory or split。Leave a more or less balanced amount of database divided between your disks。

Server This is also a very important tip too。So assuming you are going to create separate directories between disks like we did in the previous classes。

Configuration。So assuming here， for example， we're going to create a specific directory here for this McDur DataDB。

This DB here will be our disk that we will configure for a single and specific database only。For him。

 so let's see here， let's do it， let's create a MongoDB instance of the DB。

 and let's connect to this instance here so we can see。So let's create one here。

Let's create a database， right？And let's make a brief insertion here。Let's go out here so we can see。

 remembering that he has to be here， it has to be in an instance， it has to be working。All right。

 let's give our data an L and an LS minus L。Okay， right？Look here。

You can see all of our Mongo DB configurations here。So if you want to separate， you can separate。

 so here is all of our index collections data。四。It's all here， including the journal too。

 they are here too， then， for example， we will create another directory for another specific database。

 Let's give MKDIR here。The new DB date， for example。Then we will move up one more directory here。

Then， Mongo DB Pa the new DB directory path。Let's keep everything separate here， oops。

 there was an error here。Okay， let's end this instance here。Let's go up again so we can see all done。

So come up here， look， just so you can see that we're going to use it。We are using the same port。

 so it will give an error， but anyway， just finish the other one and now， let's connect again。

So we can see， let's go there， use my DB， and let's insert again。Give a command。

Let's take a look at the new DB data。

![](img/20c7b6d5f7b49f6502af898e22876192_1.png)

![](img/20c7b6d5f7b49f6502af898e22876192_2.png)

Look here， so we created another one， another database and another configuration。

 and it was already configured。

![](img/20c7b6d5f7b49f6502af898e22876192_4.png)

You can see it' separated by directory and by database。



![](img/20c7b6d5f7b49f6502af898e22876192_6.png)

Look here at the admin database， Config database or local database and our database。



![](img/20c7b6d5f7b49f6502af898e22876192_8.png)

DB data， let's take a look here， but。Hey， Db， look here。So here are our collections， our index。



![](img/20c7b6d5f7b49f6502af898e22876192_10.png)

See， so everything is separate， everything is organized。



![](img/20c7b6d5f7b49f6502af898e22876192_12.png)

This is very interesting， so you have another option to configure your databases in different directories。

And consequently， consequently， and on different disks。



![](img/20c7b6d5f7b49f6502af898e22876192_14.png)

Here in your Mongo D there is another， another interesting configuration。Let's come back here。

 in case you want， are curious and want to see the correlation between files and your database。

You can do what we are going to create here。Let's use DB， let's enter our database。

Let's create a VAR variable here， but DB stats。Let's visualize here so we can see， for example。

Our MIB database， it has collection 787 anyway， this whole number here。What does this mean。

 It means that this part here of our string。This collection here corresponds to a file in our directory there in data。

So if we go and see here， we'll go out here so we can see here。



![](img/20c7b6d5f7b49f6502af898e22876192_16.png)

Do you see here， then this is our database here。Do you see this little file here。

 it's the same as this one， look， see。So this is ours。

Are you a little curious to see exactly which is which？So guys that's it。

 Hope you guys liked our setup。It's simple， but it helps a lot in this case you have a very large database that you have to separate as much as possible。

 so divide it。The load is always very important for you to have an efficient database there in your company and in your。

Business， how are you guys， so that's it， Hus tall。



![](img/20c7b6d5f7b49f6502af898e22876192_18.png)