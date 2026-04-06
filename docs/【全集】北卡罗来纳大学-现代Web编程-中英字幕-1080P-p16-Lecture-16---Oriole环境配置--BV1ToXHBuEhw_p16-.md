# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p16-Lecture-16---Oriole环境配置--BV1ToXHBuEhw_p16-

All right， everyone。 In this video， I'm going to show you how to set up a05 Oriole in Subbase and how to connect your project to Superbase。

 Okay so the first thing here that you'll want to do is make sure that you have an organization created。

 So you can see I have an organization in the top left。

 This will be the steps before this video in the assignment right up。

 The main thing you want to make sure here is that your plan is set to the free tier that way you are using all of the free tier features and you don't have to worry about any sort of payment。

 The free tier is perfectly sufficient for the types of projects we would be doing in this class。

 including even up to intermediate scale projects。 So even if you wanted to work on your own project in the future。

 The free tier is very generous and you'll be able to make or cover a lot of ground with that。😊。

So once you have your organization configured， you will probably see a page for creating a new project or you may not have any projects in here at all。

 So I already have a project。 This one project was set up for a class demo。

 which you would have seen in lecture 16。 but we're going to create a new project for a Orle by creating a new project。

 this project will contain our database it will contain authentication and storage features。

 everything we need for our app to work。 So I will press here this new project button make sure that your free organization is selected。

 and then in project name you can type in anything。

 So here I'm just going to type in a05 Oriole and that should be totally fine。

 you can name this anything though that you would like。😊。

And then here you want to set a database password。 It is very important that you remember save copy write down。

 etc。 Whatever database password you type in here because we're going to need this in a future step and you cannot find it after you create it。

 You can always create a new one if you have to but you can never recover the existing one right so you can either type in a strong password here or you can just press this generate a password and then press on this copy button so this will copy the database password it generated to the clipboard and then we can use this in the future。

The final step here is setting your region So as you can see here it says on the bottom。

 select the region closest to your users for the best performance。

 So what essentially happens when you create a Superbase project is Superbase is going to spin up the server that has the database and all of the other features on it and that is the server we're going to use for our data server it is very important that where the server is geographically located is the closest to us because that will reduce the latency required all of the network requests going back and forth to the server will end up performing better if it is closer to our users and so under our dropdown you have the smart region selected which which is actually new I've not seen this before and there's also all regions here so I would either recommend you can either just select the default here Americas or you should select either North Virginia which is the closest to us so this is probably recommended or East。

Ohio okay， I would discourage selecting Northern California because that is quite far as well as any of the other options so for now I'll just keep the smart selection on in the past though in previous semesters we have used this North Virginia server so you can choose which one you would prefer here。

So we'll select Americas and then you will not need to mess anything mess with anything in these two categories。

 so now press on create new project。And when you create this project。

 you will see that after a bit of loading time， we get a new screen here that says。

 welcomelcom to your new project， we have this section about getting started with our database。

 and then we have other Superbase features that we can use。Allright。

 so the next thing that we're going to do here is we're going to connect our project to this particular of Superbase project that we have created and so what you'll need to do here is have your cloned GitHub repository for this particular project on your computer so make sure to accept the gradecope assignment clone the repository and then you should have it in VS code like so so this is what it should look like in VS code you can see here it says for me A0 5 Oral and then my name so this is the starter code for the assignment。



![](img/1b5416ee00a1515d390a907bada384c9_1.png)

What I would like you to do is to navigate over to the file here that's called dotemv。

ex and click on this particular file。You will see here that there is some documentation about this。

 but essentially this dot emv dot example file is an example of what our dot emv file should look like。

 So remember we kind of talked a little bit about these dot EMv files before。

 and this is in the in the reading。 It's very important that we use the dot emv file to store essentially our database URL and other important。

😊，Other important secrets that we have right and so the good thing with these dot emv files is because we have a Gi ignore file in our repository right here and dot emv is listed in this Gi ignore file whenever we create a dot emv file it is essentially not saved and not tracked by Git And so the idea is that whenever we will then create new Gi commits and push to our Gitthub repository。

 all of the contents of that file， In fact that entire file itself will never be pushed onto Github。

 which is very good because then our secrets are not revealed accidentally which could lead to a security breach。

 somebody would be able to access our database and so on so what we'll do here is we are going to take a look here at this emv file example you can see here it says this is the example of what our do emv file should look like and so what we're going to do is we're just going to create a new dot emv file like so and we will take the contents of。

😊，This of this example in EMV file and just paste it into our new EMV file and you'll notice here that on the side this particular file is now grayed out because this has not been changed in get these changes are not being tracked at all I could type in here Gi status into my into my terminal you can see that it says no changes we don't have to worry about anything getting leaked so what we're going to do here first is we're going to fill out our database URL and we're also going to fill out our Superbase URL and what's the superbase publishable key So these two particular variables are used for authentication and so if you go back to your web browser over to your project overview on the home page you will see that these two items the project URL and your essentially publishable key are all located right here and so you can just press copy here for for your project URL and paste。



![](img/1b5416ee00a1515d390a907bada384c9_3.png)

![](img/1b5416ee00a1515d390a907bada384c9_4.png)

In right here to the Superbase URL like that it should have a dotsbase。

 co extension and then you will copy this API key right here into the spot for the Anon key or this publishable key just like that And so those are the first two pieces and then the next piece here is going to be this database URL So in order to connect to our database we're going to need to use a database URL kind of in a similar format to that we showed in class And so if you go back to Superbase and there's actually this button right up here that says connect。



![](img/1b5416ee00a1515d390a907bada384c9_6.png)

![](img/1b5416ee00a1515d390a907bada384c9_7.png)

![](img/1b5416ee00a1515d390a907bada384c9_8.png)

Press on this connect button and you will see different tabs here you want to select ORMs and then change your tool drop down to drizzle because remember we're using drizzle as an ORM to connect to our database。

And when you do all of this， you will see a Data URL like so that we are going to just copy and paste into our EMV file。

 so you'll just take this and paste it like so。

![](img/1b5416ee00a1515d390a907bada384c9_10.png)

The final thing to note here is that your password here needs to be replaced up to essentially the database password that you set when you created the project。

 so I went ahead and actually copied this here into a sticky note and so I will just paste that right over here so let me go back。

And just paste whoops I'm having some issues here， paste and save。

 And so that is all we need to do here for our AMV file setup。 And again。

 you can confirm running Git status that none of this has been committed at all and so or none of this essentially is tracked by Git So even if we make commits or do Git a dot。

 for example， this particular file will not get added except this allows us to connect to Subbase and to our database from within our project So that is the first main thing that you want to do which is perfect。

The next step is that you want to essentially configure Superbase authentication。

 there's only one thing you have to do for this， so if you go to the sidebar here under the authentication tab。

 press on authentication。

![](img/1b5416ee00a1515d390a907bada384c9_12.png)

And then you'll want to press on sign in providers。

 you will see that the email sign inO provider is already configured。

 but the main thing that you want to do is to turn off this confirm email checkmark。

And the reason that you want to turn this off is because with this on then essentially we're saying that the email that the users have to go into their email to verify their account before signing in。

 that adds a lot of overhead。 we're going to turn this off and make sure to also press save because otherwise it will not persist that checkmark option。

 You can see it says we've successfully updated our settings and now the final thing that we need to do is to configure our Superbased storage buckets。

 So if you go over here to the storage tab， you will see that we have no buckets available。 However。

 we're going to need two storage buckets to store our two types of assets that we're going to be working with in this particular project。

 one of which is the images that users are going to post as part of their social media posts and the other are the avatar images So they're essentially profile photos And so we're going to create two buckets for this So first we will create a images bucket。

😊，Make sure to call it image。 It is important that the name is correct here。

 We will turn on public bucket and then press create。Like sell。And then finally。

 we will create another bucket for avatars。Make sure that the name is correct like so and make sure that the bucket is public。

So now you can see here we have two empty buckets which we're going to use in our projects so when a user。

 for example， uploads a profile image for profile， it will go in this avatars bucket。

Then the last thing we need to do here is to go to our policies tab and we essentially need to allow anybody to be able to create。

 read， update or delete images this is not necessarily best practice。

 however doing so here is going to make our lives easier in this first assignment if you're working on a real project you'd want to make sure these that the essentially security policies for your bucket are a little bit more defined。

So first under images， click create new policy and then click on for full customization。

And what we're essentially going to do is you can just name this， for example， images policy。

And you want to right here， select insertt， update and delete。

 so make sure all four of these are checkmarked， and then we're just going to press on review and then save。

So this is allowing anybody to essentially have select power， update power， delete。

 and insert power in this bucket。We're going to do the same thing for the avatar's bucket。

 so press on new policy for full customization， I can just mean this avatars policy。

And then select all for check marks。And then press review， and then press save。Perfect。

 so now with this， all of our setup is complete。 Again。

 you want to confirm to make sure when you're checking that one you have created the Superbase project。

2， you have correctly configured your database URL。

 your Superbase URL and your publishable key in a dot N V file like so you want to make sure that under authentication。

 you have this confirm email unchecked and then under storage。

 you want to make sure that you have two buckets and that our policies have set for anybody to allow updating。

 selecting， deleting and inserting from these buckets。😊。



![](img/1b5416ee00a1515d390a907bada384c9_14.png)

![](img/1b5416ee00a1515d390a907bada384c9_15.png)

Alright， so that should be all of the setup。 You can now continue to explore the assignment and get started。

 Remember， if you have any questions， whether it's setup or working。

 please come to office hours and we would be happy to help you。

 Hope you all have fun with this assignment See you all later。😊。



![](img/1b5416ee00a1515d390a907bada384c9_17.png)