# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p173-P173-为Node应用进行集成测试--BV1QMAgzBE2F_p173-

Hello to all students Well， in the room where we will learn how we can integrate with nodes using an API。

With our Docker and inside our Docker using a PostrescuL。

So you can do a complete test of a complete integration structure， shall we use a node。

 we will use Docker together with a postresQL for our database。

We will also use a specific volume so that we can connect our Docker and our Postgress。

And we will continue using node JS for this， okay， it's going to be a simple test。

Let's work with a PI and database testing， and remember that we have a very complete course on nodes。

 in case you want to understand a little more。How it works。

 we have a very interesting and complete course with this type of content。

But let's start here's start here。Let's create our root project that will have ours。

We will call our files integration Test node so we can do the integration herein。

Within this directory， we will create three other directories called a PI Test， which would be。

Our API it is our database that would be our database。So let's go into our database， our database。

Remembering that it will run Docker with Postgress2， we have it there too。

 if you want to understand a little more about Postgres， we have a complete Postgres course too。

For that， so here is our course。Our directory， our database is。

 let's create an initialization file in SQL file， we can call it animate script SQL for us。

Be able to boot here。Basically it is an insertion and a creation of a database of a table。In fact。

 it is not a question of a hobbs table， and within it there are some types of hobbies。

Some kind of fun， like playing， dancing， swimming， cooking， gambling， etc。

And here we have our friend， who is our hobby？We create the value， automatically create our Postgres。

 and here is our data in SQL。So let's save， let's exit。

Remembering that this type of file depends on a database。In this case。

 we will use a Docker with Postgress again， we will create a Docker volume where the database will store our files。

So right here inside our database directory， we're going to do a Docker volume， create big data。

The name of our volume that we want to create， so now it's time for us to run our container。

 so let's go back to our directory。Root theyre in the directory here。

 where three other directories are listed， we will create them here。Let's run our Docker。

 our container。I'm going to run Postgress version 11。5 here， but you can change that。

And if there is any kind of problem， I will leave it updated in our file for you to do。Oh download。

 so here we have our port 5432， which is basically the default port for Postgress。

 so we're going to reuse it right here。Here is our PWD， our current directory which is this one。

 but it is more right， adding our directory。Database We made it and determined that it is our database directory。

 so it will be here。Our enterprise in DB， that is， it will be the initialization， our database。

 our volume， date that we created as well。In the previous commands here。

 we will reuse it as our volume， so we don't lose the data。If our docker is removed。

And here we also have our users。So for those who don't know。

 we have a user and database in our Postgres， which is the DB user is our database。

 we created a database here with the simple name DB。So this here will be our creation。

Remembering that you can change， shall we use it， let's run our Postgress on top of our Alpine。

 which is our Linux here。We're still using it now Once this is done。

 let's test to see if it was actually created successfully。

Then you can run the Docker containertain logs command so we can see the logs。

Then our Postgres and see that it was actually worked successfully。He calls our file。

 he created the table in our initialization file。So he created our table and inserted that data successfully。

Then we have other log files。He gave it here， database and it's ready for us to run。

So it's running here successfully。Our database is ready。

It's listening on port 5432 here on our Docker， remembering that this is the default port。

 and it goes to IPV4 to IPV6 as well， so it's running here on standard ports 54，32。

 then everything is fine， everything working so far。Okay， now what are we going to do？

Let's create our API， Let's get it ready so we can do the tests。So let's go to the API directory。

 which is what we created A here。Let's create a simple API；

 Our nodes have a simple API to perform NPM in at integration tests。

Let's initialize a new node project here， he will ask you several questions so you just press enterOkay。

 you don't need to change anything。PressEnter Did you see what our file will look like。

 here in our package， Jason， pressentter again and that's it。Give it LS， we create our JSON。

 which is our file inside it。If you look at it， here we have our script。Here we don't have our start。

Okay， let's create our start script。We call our file indexex JS。

 which is our main file for our project。Let me put it here in a more organized way。

So it's going to look like this here。Scrip， okay， I'll leave it to you there too。

Do you have any questions if you download successfully。

 so start We call Start or NPM start and it will be running。Actually， this command here。

 which is the nodede indexdex JS that we have to create as well。

 which is our initialization file for our API， a simple API that we will create here。

 which will run on Port 3000 and we'll call a simple text， so let's save here， let's exit。

So let's install our Express so we can speed things up here。

And what about our nodes then NPM Express Safe？To create the lock。So we can create here。

Our modules have also been installed and now we have to create our indexex， which is our file。

What's missing for us to be able to run our API， right？We will use our VIm indexdex text editor here。

 JS。The name has to be that。And let's run our command here。Index it goes to Port 3000。

 your simple API。Simple API that we have here。He will walk on Do 300， so this is a simple API。

 there is an API that will work on Port 3000 that will have our get here。So when we call our file。

 it will call here。Our Gt will run our API mainly。And this is very simple。With help from Express。

 it makes this a lot easier too in our node JS course he can make things a lot easier anyway you can shorten a lot of code here。

So let's save， let's exit。So this is a simple API if you run the NPM Start command here。

 you can see that it will run here in our script file。Here in our index， our nodes is our file。

So here， right， hear the， it gave an error， but an error on my machine。

 but everything is fine here now this image will appear here correctly。

So our application is running on port 3000 of our system here。So now if you want to do a test。

 open another terminal on your Linux， do the same machine。

And run the command killll Local hosts 300 do you know that it will run here in the message without API。

 so this is the message that will be shown here in our API。

Now we are ready to create our test environment， leaving our API open。To leave it here。

 open and listening。It's here， in our other terminal， we opened it。

We're going to use a type of application， a package called Jasmine Mini， which is available to you。



![](img/80ef03d7eec152b8a0e1bc7fbca63706_1.png)

Go down there， you can log into the Notees website here。It's a very interesting module。

 help with node JS Project。So you can see here how it works anyway。

 here are all the details and all the documentation。



![](img/80ef03d7eec152b8a0e1bc7fbca63706_3.png)

Okay， let's go in the directory we go to the directory so we can view the test directory。

And let's do an NPm in it before that。So let's go to the Test directory， let's do an NPM in it。

Let's create another package Jason file because one was from the API and this time it will be from our development。

 so the same thing， press enter on all of them。The questions he will ask。

Press enter so we can create our JSO file here and within it we will do our NPM install。

Let's download our library here。NPM installed to download correctly。The version we're using， okay？

And installed here 121 packages， you can see that we managed to do quite a bit here in our installation。

You can see that the nodede modules directory was created here in our package。

 Jason was also created OK， so let's initialize our project from our init。

So inside our Test directory， run this command here so that node modules can create。

A file with this file of Rs in the spec。Do you see here。

 so it creates a directory there and spec support and inside that directory we have a J file。

Which is our default file？Okay， let's change this file completely。

Let's change some types of patterns。Let's edit it so give me some wine， Jasmine。Jason。

 let's delete everything， you're going to do a lot of things here， I'll delete everything。

 remembering again that these codes， all of them， are available there for you to download。

Let me clean up here。Let me leave it here with the correct identification。This one here I think。

 was the most important part， because the false random was true， so this。

Here it was basically change。Okay， so it's going to stay like this here。Let's save， let's get out。

And now let's go to our Jason file。Let's go toA Test file。

Our test file there and are in our directory。People can view here。

So here inside we will edit our package， J file so we can edit it and we will create。Also here。

 what the script this time is calledT。Let's see here in the script part， let's call it test here。

You can delete this one， which is the same thing， if you want to delete it， you can。Okay。

 so here's our test file， our test script。We call the command NPM test。

 it will basically be calling analogously to our Jasmine， which is our package that we。

Just installed。Okay， now we need a client library。We have a server library here with our API。

 which is here。Being executed now we need a client。

 where you will listen to our requests and we have a project for that called Request。Okay。

 so here inside our standard directory here in our test， we're going to install another library。

Here from NPM installs Request， which is another type of standard library widely used here。

It is an API client so we can run our app and our file。So if you want to see it here。

 don't miss the Jason point so we can see it here。Do you see here。

 so here it is successfully installed Now let's create a spec API call inside our spec folder here so we can run a。

File right here so we can create， and it will contain all of our inspection files to see whether or not our system is actually running API in our system。

So just copying the complete file here is a little bit long， so it will basically listen to R。

Base that our Port 3000 our local host that is already running here and it will give a describe。

So he's going to view it， he's going to get it， he's going to get it。Our state has to be 200。

 in other words， it has to be working successfully， then it will show that everything is correct。

 if not， there will be some kind of error。What kind of error is this， if the phrase if our expect。

 that is， if our body is not our test API？Whenever we created it at the beginning of our archive。

 then hear any type of other。Then you come here， delete it。

It has to be exactly the same thing that was created without TA API and says it will check。

So our return description right， in other words， based on our information。

 you will see whether or not the API is working correctly。So this is our base。

 otherwise it will give an error。You will be able to run it until you try to get a get。

 but it will give an error。So this is basically where we are testing our API。So guys， that's it。

 so now we need to do our tests。So let's go back to our NPM。 What tests？So once that's done。

 remember that our API is still running。This is important， let's give our command here。

I'm going to clean up NPpM test here so we can； everything is running perfectly now。All done。

Executed here， OK， so you will see that our information here our Jasmine。

It started and didn't give any kind of error； that is。

 everything went well here Rs our API was successful as we did not have any type of failure。

So before we can continue， let's stop here， our API is here。She's in the directory。

 she's in our API directory， let's remove our container， our Postgres container here。

 so we can remove it then。Give a container。So we can delete it and we're going to create an API for that。

So we tested an API， we tested it if it is actually working and it is working。

Now let's put all this into Docker， he will do everything automatically without our testing here。

 so inside our folder， our API directory here in our project， we will create a file。

Call a Docker file OK， so let's see a Docker file here and inside it we will have all our configuration parameters。

Like our alpine node。Let's basically copy RJSON， let's copy the exact same requirements into our NPM install Port file on Port 3000。

Our start command will be NPpM start。Anyway， all of our commands that we have already executed here throughout this class will be exactly。

 the same thing inside our Docker。So let's save， let's exit。

 let's create another Docker file also in the Test directory。Okay。

 so let's go to the Test directory you can see that there isn't any， we don't have any。

 so let's also create a Docker file here so that everything runs via Docker Okay。

 let's create another Docker file here with the same types of content like from WorkGar。Anyway。

 our directory is the same thing。In Alpine， we will copy our J package。

Here we will also copy that we will run our NPM install command and finally the test will be the test。

And the other will be the start， which was basically the same thing we did here in our course。

Let's go， let's go out and now we're ready to run our three containers in the right sequence。

But a correct sequence is necessary for this。So， for us to be able to help with this configuration。

 we can do it。Let's go back one directory， one directory earlier。Here we go to ourA test node。

Which is where the three directories are listed。Here is our database test app。

Test and let's create a file， let's create a bash here so we can automate。Let's give it a test。

 Shiish and let's put all our commands to make it easier。R RAP。So let's go to you guys。

 here we have our Docker build image， so let's create our build here。Let's create two builds。

 our app and our tests， which would be a reference to our directory R。

APpiI and another referring to our Test directory Let's create a network here。

 we can create a testNe network， another network， another network here and here on our Linux。

Then we will execute the same command that we executed at the beginning of our class， which is doed。

Container run， so it will create our name Postgress here。

 same volume we have already created the user previously。

Kises in database and the version here is correct and let's run it。

So in addition to being able to create it， we will run it on Port 3000。

 which is the port of our API that already is working properly， so there is an order here。

Wait for five halves， which is more than enough to avoid any kind of error。

And then it will run our Docker container here， which is the container， and we will run our API。

At Doorf 3000， this API here will be replaced by our local host。So no problem。

 it won't be our local host。On Port 3000 here is R， our machine， All right。

And the result will be the same as what we already showed in our course。It worked perfectly。

 there were no errors whatsoever， when we test our API， that's fine， so that's basically it， okay。

 we're going to want to do it。😡，Let's save， let's go out and let's call the famous Rs。So let's go。

 you don't need to upload anything， you don't need to install anything。

Just run our test command in TSH and it will make all our configurations。

It will install our Alpine node in the latest version。We didn't do any kind of configuration here。

In fact， the node we created there in our JSO will also do the entire installation of our Postgress。

From our CoI， our API will be uploaded here， NPM Test will find it on Port 3000 and then it will run。

Our command here in our requests。That is， if you look at the result， it was exactly the same。

Look here。So it was exactly the same as what we ran at the beginning of our class there。

We could test our Portuguese。Sorry， so everything is working。

 everything is automated and interconnected。So we are connecting node with Docker。

 node with node with a PI， everything working correctly。Here in our containers。So guys that's it。

 so if you want to remove it， for example， you can create another script。

 if you want to clean up your Docker， then what would it look like here。

 you can run the commandEm Postgres API can give aEM test。Need and Im to remove the volume。

Did you really delete everything， so guys， that's it。

I hope you liked it and remember that I will leave all of our files and commands for you。

That we used in this class is available for you to download。

Remembering that questions and doubts should only be asked on our course forum， hugs to everyone。



![](img/80ef03d7eec152b8a0e1bc7fbca63706_5.png)