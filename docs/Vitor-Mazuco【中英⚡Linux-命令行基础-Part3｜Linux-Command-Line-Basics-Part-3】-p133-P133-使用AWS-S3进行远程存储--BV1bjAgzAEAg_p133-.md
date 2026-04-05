# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p133-P133-使用AWS-S3进行远程存储--BV1bjAgzAEAg_p133-

Hello， all students。Well， in another class today， we are going to talk about how we can store our files。

Remote mode status。Instead of using Git as we have already studied。

 using S3 on Amazon is a much better option to be able to。Manage our state files。

 especially if it is obviously a large team。If there are two or three people。

 then it is better to use our S3， which is our storage system。

Amazon AWS and it's very easy for us to find， he can come here in the search field and type S3 and it will enter here and it will fall on the main Natalia。

Herear the bucket Mo or buckets， so you come here， click on bucket。

This is where we will create our bucket。That we will store our files。

In it we will create our folders and place our entertainment files， our state files。

Which we call our terraform， so this is much better than working with Gis simply because there will be blocking。

 there will be access in short will all be stored remotely。There will be storage。

 there will be encryption。What is that， is it important， it's a blockage。

 so these resources are important for us to be able to work with our state archive。Okay。

 so let's go here to our little folder。We were working on ourterraform page。

But let's create a new folder from scratch， so let's create a new folder here in Linux。

In sound on your local Ma，terraform I will create。

![](img/22c3bcb3fcb393117e439e679c04522a_1.png)

And here I am。I will create here。Terraform and here I will create a new main。

So let's create from scratchratch here。Here， right here。

Commented so here we are going to create a new file Okay guys， this new file of ours。

 it will be a file let's start from scratch and we'll work only with our S3 bucket from our Amazon。

So it's a specific file for that， we will do the state storage tests。

 check the versions if it really matches。Among other things， okay， so it's a simple file。

 but you need to pay attention。These modules， these codes that we are going to use here。

 are all there in the terraform documentation itself。Okay， no。

 there's no difficulty in getting it online。I will obviously leave our files with our codes。

 but it is not difficult to。It's not difficult to understand because on the Terraform website。

 everything is very well documented。Or commented， so the first thing we are going to do is manage our provider and region；

 Let's choose the Sao Paulo region； they are nothing new。

And now let's create our S3 bucket using our AWS bucket S3 resource。

 you can find all of this here in our website。

![](img/22c3bcb3fcb393117e439e679c04522a_3.png)

By terraform itself， here it is。AWSS3 bucket is all code， tests and optionals are all here。Okay。

 I'll show you， including the link to these documents so you can see them。



![](img/22c3bcb3fcb393117e439e679c04522a_5.png)

So the first thing is to create our bucket with a life cycle to prevent its destruction。

The name Terraform 1993S3 matches the name of our bucket。It has certain restrictions。

 it cannot have uppercase numbers， it cannot have any type of special character， dash， asterisk。

 underline， that kind of thing， it's just numbers， letters， okay， so it's pretty restricted。

So there has to be a name here so we can use our name here。



![](img/22c3bcb3fcb393117e439e679c04522a_7.png)

Bucket Where will it appear， oops， there's nothing here， but it will appear here。



![](img/22c3bcb3fcb393117e439e679c04522a_9.png)

Well， that's it， what we have already studied is very simple。To prevent our destruction by accident。

So this setup。Now let's configure a versioning resource。

We will use our AWSS3 bucket version resource to enable version control。

Fun in our S3 bucket so that updating our file actually creates a new version of our file。

We'll show you later， and this allows you to see the older versions in。If necessary。

 revert at any time。So this is a， let's say it would be a useful backup if something goes wrong。

So this is the。This is the function of our WS3 pocket version。Let me copy it here。

The code is this one。It's very simple， the code， that code is also there too。

 I'll show you all of this here， it's all there in the documentation itself。



![](img/22c3bcb3fcb393117e439e679c04522a_11.png)

Google is easier。

![](img/22c3bcb3fcb393117e439e679c04522a_13.png)

So it's all here for you to see。Now let's use our resource， another one。

 which is a WSS3 bucket server side encryption， so we can activate our server side encryption。

By default， it is not， so we have to activate this because it ensures that our files。

 or if there is some kind of。Secret or sensitive information can be encrypted and transported over the network through your。

Computer to the cloud securely。So that's important too。So I'll leave a comment here。

This is also important， enable our server side encryption。This is also very important。

So continuing here， we also have to use another type of resource， which is to be able to block。

Public Access T bucket。No， no， it should not be public， restricted access。Sure， so。

 as they are private buffets by default， they have to be closed。So it can't be public。

So let's use another resource here so we can block our buffets that are not public。

And this is the code here too this code is all there too， so you can search the documentation。

So there is no secret， there's the BlackBlock Public ACL here。

 the police are here so we can block everything。Only those who have RAWS credentials have access。

Only him， but he will be able to access it； otherwise no one will be able to access it at all。

 so it's more of a security。Now we need to create a table called DB。

This database is a key value store created by Amazon AWS。

So it supports strongly consistent conditional reads and writes， so that's pretty cool。

It's a feature that AWS created and is used a lot for this type of file。

An important file is a state file， we need to keep it。

 so it is possible to use it on the free account。I was able to use it on the free account。

Oz has no problem whatsoever， Our Dynamo dynamo DB， which we call it uses a lock called lock ID。

There is no problem whatsoever in being able to block our files here。😡，So here's the dynamo。

Tara terraform hooks，  Terraform three locks。Our name is here， billing mode。And our hash。

 which is the ID？So this is a file type here。It is a type of primary key called a login。

Then it creates a table with DynamoDB for our terraform lock。So we can execute it with a block。

If someone wants to change it， they won't be able to。So guys， that's it。

 then we end up with our file。We still have some more code to show。

 but this way it's not hard to understand。So the first thing is our， our regional provider。

Then we enter here with our terraform state。

![](img/22c3bcb3fcb393117e439e679c04522a_15.png)

Our bucket name。This little name here is what will be shown here。



![](img/22c3bcb3fcb393117e439e679c04522a_17.png)

There is already a link to prevent the destruction。

With that terraform destroy command that we used which is terrible。It ends everything。

So this has to be done in advance and prevented， you can't continue the same things from versioning onwards。

Allow versions to configure server site encryption or both 256 is best。Option you have okay。

 so you don't even need to worry about that。Our public access block。Let's use our MDB table。

 so it's very simple to understand， okay， it's not difficult。

 let's save our file and let's run our init command。



![](img/22c3bcb3fcb393117e439e679c04522a_19.png)

A terraform in it Well， let's go to the right folder， right terraform。I created a new folder。Sure。

 not him， he has nothing， you can see， you can see that there are no hidden files of any kind。

 what is important about this， also terraform in it to be able to initialize。As there is nothing。

 so he's going to create everything here from scratch， those hidden files， state files， too。Anyway。

 everything will be created， everything automatically， including our log file。

 a log file will also be created。Okay， now let's run Terraform applyly。

So after everything is correct， let's create our bucket with Dynamo DB table。Give a yes。

 here are all the settings， right？Fun that will be changed to give a yes。There's nothing new here。

So let's create a table like Dynamo DB with DynamoDB。Let me see here。

 I think I already have a Dynamo DB table， let me check here， let me erase it here。

 I had created it before this class， but I have already deleted it。Turn it off now。

Now let's create this， the name is the same； you could have changed your name， there's no problem。

Let's create our dating table and create our other settings。But after everything is finished。

 we will have an S3 bucket。It was already created here， I'll show you where I was。

 It was already created。Already finished， so we created an S3 bucket here in an MDB table。

 but the file is not there yet。The file is still locally。

 but we will show you our AWS here in the table。

![](img/22c3bcb3fcb393117e439e679c04522a_21.png)

Here， look， it was created。Can you see it here， our bucket， even updating is important。

 it's kind of slow here， a， the AWS dashboard needs to update。

 force an update on the already updated one， but it doesn't have it。Nothing inside。

 there is no folder or anything。But since our right bucket is here and our dynamo is here too。

 the dynamo dynamo has also been created。The tables and tables here with the ID were also created。

 but they are disabled， right guys？No， we just created it， but we are not using it。

So let me go back here to RS3。 So what do we have to do？

We have to throw our state file there to our Amazon S3 because it is locally。



![](img/22c3bcb3fcb393117e439e679c04522a_23.png)

Yet， let me show you here。LSR， look at him here。

![](img/22c3bcb3fcb393117e439e679c04522a_25.png)

And it has and has content of it。Let me show you the hidden file。Let me see if it's here。



![](img/22c3bcb3fcb393117e439e679c04522a_27.png)

Is  Terraform seeing？Here is our file。So he is still locally。

So we need to throw it there to our S3 and configure it。So we have to take it out of here。

 take it out locally。

![](img/22c3bcb3fcb393117e439e679c04522a_29.png)

So we need another code called backend。Let's go back here to our PDF file here。At the end。

 we will put one more， let's create some more code。Here is the backend。Okay， so this is our file。

This is the name of our folder that we are going to create Global S3。

 you can put whatever name you want。

![](img/22c3bcb3fcb393117e439e679c04522a_31.png)

He will be raised， here we will show you。

![](img/22c3bcb3fcb393117e439e679c04522a_33.png)

I'll be here soon， Opa。Global S3 The name of our file， which is our terraform state of state file。

 which is the state region here。In Sao Paulo。Our Dynamo table has to be the same。

 the table that was created is here。Let me see。This Dynamo table。Oh there， so you will create here。

A new table here， So our Dynamos table。All good。😊，So let's go then。

 I'm going to take the link to this code here， where can I find it？



![](img/22c3bcb3fcb393117e439e679c04522a_35.png)

This part of Dnamo ADB is really cool。

![](img/22c3bcb3fcb393117e439e679c04522a_37.png)

Here it is， it has several configurations。Billing， there's a lot of stuff here。

All good So is RS3 configured there the key do region， it has dynamo， it has our encrypt。

 which is configured as a photograph。As I said， it's important to set up。

 but since we have already enabled it by default， then you don't need to worry too much。



![](img/22c3bcb3fcb393117e439e679c04522a_39.png)

Let's save this here now and let's run our in command again。But there is a problem。

 if you run the innate command it will cause a problem， it will cause a lock。是。

So we need to bypass this lock because it is protected by default。

So here we go in a dash lock equal to false。Oops， the same as the same false line。A simple dash。

 the word lock equals false。Okay， so now we're going to store our file on our S3。

He speaks to you here， read it， it's important。In short， let's go DA file。

Our local file from our local machine， and we will throw it there to our S3 bucket there， our AWS。

And let's get to know each other。So it will actually copy it and put it in our file。

So now our banquet is set。

![](img/22c3bcb3fcb393117e439e679c04522a_41.png)

You can check it out now here， Let's go back here to RWS。

Let's update hereImportant now has been created updated here。Let me see here。

It's a bit of a hassle here。But it's normal， come here。

 updatedate the global Do you see that it's the name of our folder here， OG S3terraform State。

 Global S3terraform state？Here is our file。It even has permissions and versions here。Look。

 we only sent one version。So ourrb Kent is already enabled。

Our terraform will always automatically pull the latest state from our bucket into R。

S3 bucket fileile Before executing a command， it will automatically send the latest state file。Okay。

 so this is how it works。If you want to see the output of this， you can also visualize it。



![](img/22c3bcb3fcb393117e439e679c04522a_43.png)

So let's go back here to RTF。We have two types of output to be able to visualize our bucket and our dynamo。

Just so we can visualize the RNA。Dynamo DB Well， then these are variables that will print the name of our Arrn and our bucket。



![](img/22c3bcb3fcb393117e439e679c04522a_45.png)

Let's now visualize。Let's use the apply command， including LogFal。

Does this hold apply Pass is equal to false？Now our terraform is acquiring a lock。

 so it will always be， this blockage has been bypassed。So from here， press yes again and it's here。

 look， we take our Dynamo DB in our bucket。

![](img/22c3bcb3fcb393117e439e679c04522a_47.png)

Just the name。We need it。Now you can view our file now， let's see here。

Let's go back here to Terraform Global S3 Terraform State， and we have two versions。

So every time you go to your file and modify it and throw our state file R。

Terraform is configured correctly here， and our dev dynamo is also configured correctly。Also。

Tables and is already activated。Okay， so there's an index here too。Global Ts backup okay。

 so it's already set up here too。But the most important thing here is RS3。These are our files。

 here is Terraform Global S3 Terraform State。So here it is。

Our versions So it's much better than working with Git in short。

 it's a safer way to work with versions this way than working with Git。In short， that's it。

 so I hope you enjoyed it。So feel free to copy， make some modifications， actions， but Rs。



![](img/22c3bcb3fcb393117e439e679c04522a_49.png)

Our class today I hope you liked it remembering that this entire file is available for you to download and follow step by step。

 so guys， that's it， Hope you enjoyed it and see you later。



![](img/22c3bcb3fcb393117e439e679c04522a_51.png)

![](img/22c3bcb3fcb393117e439e679c04522a_52.png)