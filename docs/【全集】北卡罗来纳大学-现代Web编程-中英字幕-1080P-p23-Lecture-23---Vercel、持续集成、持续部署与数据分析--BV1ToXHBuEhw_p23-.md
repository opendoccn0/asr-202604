# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p23-Lecture-23---Vercel、持续集成、持续部署与数据分析--BV1ToXHBuEhw_p23-

Al right， everyone， we have 3，30。 So it's time to get started。 Welcome back to Com 4，26。

 Mo web programming。 This is lecture 23。😊，All right， so we'll give everyone a chance to settle down。

 then we'll get started with announcements。Allright， so good news。 So happy happy Tuesday。

 this is our last full week of class of the semester， which is very， very exciting。 So again。

 all the assignments for this class at this point have been completed。 you've submitted A0 7。

 the design lab， you also finish kind of the F1 presentations on Friday last week and some of you you know on either Monday or Thursday。

 So amazing work there。 it was great to see all of your prototypes and your ideas。

 And so I think that the final projects once you get around to the final project showcase will be really。

 really exciting to look at everything。 There's some really really good ideas， great designs as well。

😊，So I will note here that again， everything has kind of been submitted。

 We're working on a05 I believe a05 grades went out。 We're working on a06。

 we apologize for the delay here because these are more complex projects especially Orioole grading as well as getting all the deployment issues fixed。

 took some time。 So thank you for your patients。 If you notice anything glaring or anything looks correct with with that with a05 grading。

 please let me know I think some people have emailed so I'll try and respond as soon as I can to those。

😊，And then so the only thing that's left now that projects are are kind of our coding assignments are done。

 and of course， readings are done now is for until the end of the semester is really just focusing on final projects。

 So the only thing that you have to do for this class over the next week and a half will be working on kind of your first main part of development。

 So this development sprint there are details on the website about what is expected for this in general。

 this is going to be around kind of working through three of your five features and having them deployed and and working on verll。

 And so we will look through these， I will look through these kind of right after you' all submitted。

 then by the end of the next day after it's due on Wednesday goal is that you should all have some sort of feedback given if there's anything that is glaring that needs to be fixed there'll be a comment there in greatcope。

 you should have feedback within 24 hours of your submission。 And so again。

 this is due on our first chunk of this is due that Tuesday。

 So this is right before Thanksgiving break starts on Wednesday。😊，So you have the full。

 the full time to work。 And then you also have a lot of time after this to kind of finish your last two features。

 Polish things up， etc cetera。 And so more details about kind of what happens after will be。

 we'll talk about that on Thursday。 So next lecture。

 kind of more details as to what happens after spring one。😊，And then the last note here that I have。

 I believe that UNC teaching evaluations have opened， which means that for all of your classes。

 probably got an email asking you to fill out a survey about the course and how the course has been taught and so this will be open until the end of the semester I would greatly appreciate if you all filled this out for this course it would be extremely extremely helpful especially if we want to teach a course like this again。

 those evaluations will help for that to happen so if and also there's kind of a bit of an incentive here so if we kind of get over an 80% participation rate then we we can add some extra credit to the overall grade I believe last semester we did hit this number。

 so I think that it is doable as well， so you have a long time to work on this please fill this out greatly would appreciate it are there any questions with any of the announcements here。

😊，Amazing， so what we're going to be talking about today。

 we've kind of finished up with our design module last time talking about accessibility。

 And so we have a few slots left in our schedule。 And so what we're going to use today to talk about and also will be expanding a little bit on Thursday is kind of the periphery other miscellaneous technologies and things that are very useful for us to know as developers。

 especially for building out these web applications that we've been working on in particular。

 what we're going to be talking about today will be really helpful as well for kind of you working through your final projects。

 And so all of the details that we kind of go over the goal is today。

 what you see you should be able to directly kind of use as you're working on final projects。

 And there's some really nice things that kind of verll and our deployment tools offer that we're going to be discussing。

😊，And so again， I've introduced this concept of deployment actually， really early on。

 you all have been since a01 all the way back。 remember I know that you all have done a lot since then。

 working on your base H C just H and CSS website or your personal portfolio that you used Versell to get online So getting it on the web so that somebody can actually access it using a real URL。

 And so we've been doing this from the beginning。 even though the technology that we we have been using to build our applications in our websites has become more sophisticated this has been something that we have been doing all this time。

 And so again， just to recap what we have been doing when we use something like Verll。

 we are deploying our application to the web。 that is the terminology that we use in particular。

 when I say deployment， all this is is just getting your project that you might be running locally。

 all the code， H， onto a server so that other people can。😊，Access what you've been working on。 right。

 That is the entire idea behind deployment。And there are various tools that you can use to do this。

 So in this class， we've been using verll to do this。 However， there are many other tools。

 Some some may have heard of Netlify F dot Io is another one。 You can deploy using Github in fact。

 right Github pages。 And I know that some in fact， if you go to our course website right。

 It's comp 426，25 do Github do Io or other courses might have website like that。

 And so those are websites that are deployed using Github。In particular， though， what again。

 we've been using in class is versll。 And versll is just this entire complete what we call cloud deployment platform。

 right， So the idea is it is a system or a service that allows us to deploy our applications in a very easy manner。

 We don't have to manually access some server， right and and kind of put our files into the server。

 We can use this nice system to do it for us。😊，And in particular， Versll。

 which is the company right that is helping us with our deployment。

 They are also the team behind Next JS。 So the framework that you've been using。

 developers at Versll are the ones who are helping to develop。

 maintain and continue to augment features in N JS。

And so when we talk about deployment platforms like Verll right。

 the first point here is pretty a standard。 This is what we have been doing， right。

 deploying our projects to the web。 That is the main purpose of something like Verll。

 but there are also other things as well that come that come along with this。

 namely the second one here， setting up and connecting projects to domains。 So the terminology here。

 domains， just the URL right that your site is accessible from。 So for example。

 if your name you know， if you're。😊，I don't know if your name was John Doe， for example。

 you might have a 0，7 right design labjodo or verel app That is a domain that you can use that when you go to that URL。

 your website appears。 all of you have many of these now from a1 all the way to a 7。

 This is just an example of a domain。 And so verel creates that domain for you。

 right it sets up everything that's needed， for example。

 in DNS to say that this is your when someone accesses this domain go to this server and then you're going to get your website So all of this is managed And in fact。

 if you wanted， there are many services。 And I believe that we released a supplement all the way back many months ago。

 and essentially taking your personal portfolio and getting it kind of as a real website and using your own custom domain。

 you can through ver cell or through other platforms like， for example， nameche by your own domain。

 So for example， you， in my case。😊，ComThat's my domain I own。

 And then I can set that up in verll so that my verll deployment is accessible using that domain instead of a dot versll dot app domain。

 So managing domains is a very important part of getting our websites up and running， right。

 Most of the production apps that you use， do not have， for example。

 a dot verll dot app kind of extension， right， you either own your own domain or you。

 you pay probably monthly or something for this。 And so that is a very important thing that is managed by verll。

😊，And then the last thing here is analytics。 This is something that we're going to come back to near the end of lecture。

 there's a huge amount of things that you can do with analytics in your project。

 and that is something that's also because these cloud platforms are taking network requests in when someone request your website it goes to Verll server for example。

 to go and get that data out well then since that server is responsible for getting all these network requests。

 it can then track them and essentially perform analytics on it so that you are able to learn different things。

 for example， where your users are from， maybe what time of day they access your site and even many other things what types of pages like what specific pages they're loading and more so we'll be talking a little bit about this。

Any questions here so far？Amazing。😊，Another piece of terminology here that I want to introduce today。

 because this is really going to be helpful for your final projects。

 and this is also really helpful in the real world as you're working on projects and an industry is this term called CCD has anyone heard of or kind heard of this before。

 Yeah， so we have a few this acronym has been used quite a bit maybe some classes like Com423 might briefly touch on this。

 but it's still very important， especially for our class。

 and CCD is essentially two different acronyms you have C and then you have Cd。

 These are two related things， but they are also slightly different。

 kind of like U I UX right in design。 So we have another another pair here， acronyms。😊。

And so the first one is this idea of continuous integration， which is this idea that well。

 as you are developing your project， you're constantly making changes to your codebase for example。

 making new commits， etc ceter。 as we are iterating and building on our project。

 we want to make sure that the changes that we make， for example。

 do not break our entire site or you know we want to make sure that they build correctly that they would be able to be deployed if needed。

 and just to make sure that along the way， as we're developing。

 we do not introduce a bunch of bugs into our project。

 So that is this entire idea of C continuous integration。😊，And then we also have C。

 continuous delivery。 And the idea here is that， well。

 as you are developing your project and you are releasing new features， right， for example。

 let's say I add a new page to my site or I add some new， I don't know， I add a new feature。

 Well I want users who are currently using the site to be able to see the changes live。

 So when I go and for example， finish this particular feature and I merge it in right。

 I'm done with that branch， I put it into the main branch。

 I want that to actually be deployed so that everybody can essentially use that new feature And so those are kind of our two our two pieces here of CCD。

😊，And Vercll helps us to manage CIDC for us， and there's many。

 many great features that Versll has that makes developing projects easier and kind of help us to catch and prevent errors kind of before they make it to production。

 where a user might encounter it。And so。What I would like to kind of talk about here and this helps us。

 this idea here helps us with kind of connecting this idea of deployments to the CICD and what Versll allows is that whenever you make a push so you push a change to a repository connected to Versll。

 so for example， in your a6 or a7 assignment right that is something you deploy to Versll。

 so these are connected， Versell knows that that's the repository it's looking at。

And so whenever I make a change or push to the repository。

 Versll is actually going to build the project， and it's going to try and create a deployment for it。

😡，And this will allow us， to essentially catch errors that may happen。

 because if it tries to build your project and there's an error when that happens。

 it can alert you as the developer that， hey， what you just did ended up breaking the website。

 You need to go and look into that And so that's kind of the main thing that happens there。😡。

And so Versll manages and creates multiple deployments of your project， right。

 So essentially putting different or putting your project on their servers at different stages of the project。

 So for example， before I make I make a feature， as I am working on the feature。 And then also。

 once I release the feature。 And so we're going to be seeing this in a live example。

 and well some diagrams。 But Versll essentially keeps track of two different types of deployments。😊。

The first one is a production deployment， which is essentially just what your ultimate user will end up seeing。

 This is the deployment that is going to be visible at the domain that you have set。 So， for example。

 if my website is at a URL like example ver do app。Well。

 that particular domain will be pointing to a production deployment。

And so that kind of follows that there is only one production deployment that is attached to a domain at a time。

 Because when you go to a website， youll only see one version of the website。

 So you cannot have kind of multiple different versions of your project loading right at your URL。

 You want just one。 And so that's why we have one production deployment。The cool thing， though。

 and this might be， it's a little bit shocking to think about。

 but we're going to see examples of this is that actually。

 in addition to just these production deployments， Verssll also creates these private preview deployments。

 So every single time that， for example， you make a change to your project。

 You push a new change to a branch。 It will actually go and try and deploy that particular version of your project on the web。

 It's not going to be at the domain that you set right because this is a private deployment。

 But the idea is it's going to try and build the project， right， Does the project even build。

 Did I introduce any errors。 And then afterward， it gives you a URL that you can then go look and see。

 oh， I just made this change， Let me see what this would look like in production。

 And then you can click that link and you can see the version kind of that project live。😊。

Any questions so far？All right。I'm going to show first a， a quick diagram。

 and then we're going to go and see a live example on Versll's website。😊。

And so for those of you who took either Com 423 or comp211 with CC。

 you've probably seen these Git diagrams or in Com 290 with MiA N NoAA a while ago right so this is something thats again if we just try to familiarize ourselves this is kind of the Git commit history for a project we have a label here for main that's a branch and so you can see that in my project so far。

 I have made three commits I have added one a login page。

 I have added a sign up page and then I added a home page so these are three different things that I've committed and my main branch is currently pointing to my current my latest commit and into history。

😊，And so what happens here is。When you make a commit。

 So let's say that I made this at home page commit。

 and my main branch is what Verll is tracking to be。 This is what I want users to see。

 So anything on the main branch， this is what should be deployed to everyone who has your URL。

 It will create a production deployment。 So you can see here。

 this icon of a circle that's that's red。 And then we have a production label here。

 This is a production deployment。 And so Vercll will create a build。😊，Right。

 it's going to run through。 Remember， we talked about all the way back in A in lecture 3。

 that build step， right， We build our project。 We create all these javascript files that we have to put on the server。

 right， Remember that。 So when you make a commit， Verll is going to do this automatically。

 It's going to build your project。 And then it's going to take that。

 take those files and put it on the server and make it visible to anyone with your URL。😊。

So this is my production deployment。And then， remember。What we had said earlier。

 which is that we have one single production deployment that is attached to our domain at any given time。

 So you can see here if I have a website like example ver app， well。

 currently that particular domain is pointing to my to that particular deployment。

 the deployment that is labeled there with Prod And so whenever anyone goes to that domain。

 they're going to see the project at the state after I added the homeage so that particular commit。

 the files that are in there， that is what is on the server and that is what the user will ultimately see。

Any questions with this base diagram here so far？Amazing。😊，So now what if I want to。

 let's say I'm a developer and let's say that I have like 1000 users。

 I know this website doesn't have anything on it。 but let's just imagine right for the sake of argument。

 we have 1000 users who are sitting on a home page right now， they're doing whatever。

 And I want to develop a profile page。 So I want users to be able to see their profile。

 maybe change their avatar image， etc。And so how I might go about doing this if you're following kind of Git Gi help best practices right would be to create a new branch。

 So I'm going to create a branch。 In this case， I've named it Fe profile page。

 So oftentimes it a good good practice to kind of have the type of what you're working on first。

 like a feature Fe slash and then the name of the feature。 This is a best practice with Git。

 So we have here feature for my profile page。😊，And I'm going to work on this branch。

 so I'm going to kind of work on the profile page while on this branch。

 and I'm not going to essentially modify main directly。😡，Why should I not。

 this is an open question anyone can answer， why should I not kind of just make commits to my main branch。

At this， at this point。 So like if I'm working on the profile feature， let's say I add a button。

And maybe I'm currently working on it。 I go， I commit my changes。 I go for a coffee break。 right。

 Why would that not be a good idea to essentially push that directly to the main， main branch。Yeah。😊。

你好。Exactly， yep， so remember right our deployment right now。

 our domain is kind of attached to this main branch and it's tracking this main branch。

 So if I were to create a new commit on my main branch and say I'm like here's work in progress working on this feature。

 Well， that is going to eventually be built and that's what's going to appear to users because we're going to create a new production build and our domain will then point to our kind of unfinished feature and so it's best practice to work on a new branch do not affect what users see until you're fully ready to kind of emerge that feature in and get it working。

😊，And so you can see here that let's say that I am developing this feature and I am creating the page。

 let's say I just created a blank profile page right now in XJS， and I make a commit。😊。

RightSo you can see here I have a new commit and that， that branch name。

 that feet profile page follows， right this new commit。😊，Ma has not changed。

 My domain and my production deployment has not changed because that's the main branch is what users are going to see。

We're on a brand new branch here。The good thing， though。

 and the cool thing with Vercll is that once I make this commit。😊，Versll is notified。

 right So Verll sees every time we make a new commit to our repository and Versll is going to create this preview build for this particular commit。

 So remember， there's this difference between our production build and our preview builds。

 Product build is what is attached to our domain。 Preview builds are just Verll is creating a version of our project。

 putting it online so that we can see it and we can make sure that everything's working。

 but this is not the version， right， not the version that the user ends up seeing。😊。

As you can see here that Vercell will create a preview build at this point。

And so the developer is then notified that， hey， if this build failed。

 let's say that I have a syntax error in my new page that I created and I try pushing this up。😡。

Vcll is going to try and build this and create a running version of the site at this point。

 And it'll say， wait， there's a syntax error here。 The build failed。 I'm going to send you an email。

 I'm going to alert you and say that this did not work。

 You introduced a bug here in your project that you need to go and fix。

 So that is kind of the benefit of having this particular preview build here。

And the great thing is is that it will give you a domain so I can actually see the version of my project at this point。

 which is a different URL than what all my users see。😡，Again。

 we'll see an example of this in a moment on a real deployment。Again。

 though the note here is that my domain， which is exampleled at vercela app。

 that is what all my thousands of users are viewing。

 they are not seeing the project at this point in my history。

 they're seeing the version that's still our production bill。

 the one that actually works and the one that is on our main bridge。😡，Okay。Any。

 any questions with this， yes。喂。Good question。 So it will be it will create a preview build every time。

 Yeah， so it's even if you have multiple branches，10 people working on it。

 it' will create preview builds yeah。😊，It's for， it should be for commits。 Yeah。

 it should be four commits on a branch that Verel can see。 Y。

 and we'll see an example of when you when you kind of merge in your branch。

 I'll also get to see that there。 Yep， good question。So now I have a question for you。

 you can talk one minute， talk about this for a minute with your people around you， is this CI。

 so continuous integration or CD， continuous delivery， and so if it helps。

 kind of I have a recap on what these things are， and so we'll take a minute and you can talk about it and then we'll come back together。

All right， everyone， any thoughts on this， maybe we'll do。To do this is probably a better way。

 raise your hands for C I， maybe Okay， and then C D， your hand。 good。 So it is。

 it is C I continuous integration。 And maybe what was in parentheses kind of gave it away a little bit。

 right， So automatically building your code as soon as a new or building your project as soon as a commit is made。

 That is what we're doing here。 these preview builds， right。

 We're not necessarily deploying and making a new version of the project visible to actualual users。

 maybe to us， right， we're making it visible to us as a developer， but not to our users。😊，So perfect。

 right。 So C I here is correct。 And now I'm going to show a quick demo of just this particular part here。

 So I'm going to go in here and。😊，See if I can get my oops。That's not， right。There we go。

I'm going to try and get this open real quick in VS code。



![](img/4967718b27b905ed4fe11439e7a39711_1.png)

![](img/4967718b27b905ed4fe11439e7a39711_2.png)

There we go， let me turn this back on。

![](img/4967718b27b905ed4fe11439e7a39711_4.png)

Let's see。

![](img/4967718b27b905ed4fe11439e7a39711_6.png)

There we go。 So open this up in V S code here。 I have this example。 And actually。

 you can see this example as well。 It's public onmni class repository。

 Sorry on the class organization in Gitthub。 We're not going to be doing anything necessarily groundbreaking here。

 We're just going to be kind of going through and。😊，Seeing this process。

 So I think what will also help with this is I have this particular project here right now deployed live online。

 So you can go to， for example， Versll， C ICD example dot verll do app。

 And you'll see this project is currently running。 So this is my domain。 right。

 Verll C ICD example dot verll do app。 Here is my website。😊。

And the code for this is that not that big， it's just one single H1 tag。

 and if we open up my terminal here，There we go， you can see I'm currently on the main branch right on my Git repository。

😡，And so say that I want to create a new branch and I want to， sorry， create a new feature。 right。

 So I'm going to go here， and I'm going to try and create a new branch for that。 So I can say。

 for example。Get switch， create。 So this is switching to a new branch and creating it along the way。

 And then I'll just right here Fe for feature in class example。😊，Right。

 so you can see I have created now and switched to this branch。

 And so now all I'm going to do is I'm going to change this text a little bit。

 So I'm going to change it from hello world to hello 4，26。😊，Like that， I'm going to save my code。

 And now I'm just going to commit this change and push it to Gitthub。Right， so I'm going to go here。

And remember， this is standard Gi commands here。 We're just going to add this change。

 We'll make a commit。Change text as our commit name。That's not correct syntax。

And then we're going to push， so get push origin and then feet in class example。Is there？

Did that just start？Okay， well， then this， this example is probably not going to work。

 So thank you for。Thank you for that。 I know that different things like I think some AI apps went down earlier today because of Cloudflare。

So， well， Github is working here， but I suppose that maybe this particular change is not working。

 I'm going to try real quick to do this manually in Github dot com and see if this works。

 So we'll ignore this。 will'll kill this command。And I'm going to try and create a new branch。

 You should never develop like this， by the way。 But， you know， we'll see， we'll see what we can do。

 So new branch。😊，Feet in class example。We'll create a branch。There we go， we have a branch。

And then on this branch， I will then make a change。 So I'll go to pages。Index out TSX。Edit manually。

And hello 426。Commit changes， feet， change text， and we'll commit to this branch。

I'm surprised that that worked， but luckily we have a change here。 So now we have a new branch。

 we have our change right and so if I go now to verll and I'm hoping that this works。

 you'll notice down here， we now have a new item here for our active branches and we see that in class example has now been it's now appearing on verll and you'll also see here that we have a preview button associated with this and we also have kind of a little icon that's yellow and we have some hash here。

😊，If I click on this branch。You'll actually see that it's currently building this particular change that we just made。

 right， So we're currently working on it。 And you'll see on the right- hand side。

 we have this environment here。 it says preview， right。

 So this is a preview build and you can see we're building if I go to logs。

 you can see that we're currently running all of this and this is where I think that we may have a failure if if if Github is not working because this cloning might not work。

 So let's see if it takes some time if it does。We'll have to。Let's see if it works here。Yeah， okay。

 so it's looking like this probably going to hang because Github is still down。

 But essentially what's happening。 you can kind of say at least getting started。 So this is helpful。

 right， This idea that we're essentially creating a new， a new deployment and this deployment URL。

 you see is different then the verll Cicd example ver dot app we have this brand new URL that if we clicked on。

 you' would actually see the text hello426 and that is different then verd example ver do app And so。

 of course， this is going to。😊，Take a very long time， but。

You can also see here in my list of deployments in Versll。

 we have our main deployment here which you can see is production， you see it says production there。

 we also have we have a little blue arrow saying that this is currently what is live online right at our URL。

 and then you'll notice here that we have a separate preview build that we can create and look at once everything is running。

😡，And of course， when GitthHub is actually。Working and online， I feel like this semester has been。

 we've had we've had AW S go down。 We had cloud。 had Cloudflare today go down。 We had， I think other。

 I think Microsoft， Azure went down as well。 So the entire Internet is crumbling as we are。

 as we're going through the semester， which is very unfortunate。

 But we'll work with what we have today。😊，So thank you for your patience on that。

 you can take my word for it， and maybe if it works， if it turns back on by the end of lecture。

 you actually see all these deployments will end up working。So again， if it was working。

 preview deployments are helpful because they run， write a full build。 They run your code。

 They build it， allowing you to see any errors that might happen， catch any issues。

 And then if there are any build errors， you can go and fix those。

 And it's always a good idea as you're developing as you're working on new features to constantly check your preview deployment。

 So you can you can see， is my project currently working， did I introduce any bugs。

 you can kind of test it in the production environment and see is this like looking pretty good once I get this up and running。

 Would users be able to use it， These are all good things you can check。😊，And again。

 we'll talk about the last point in a second， we can also kind of add to other tools into our build process that help us to notify us of other errors that may happen or errors that we can essentially create for whatever purposes we have。

 we'll talk about that in a bit。😡，All right and so as we continue on here right， for example。

 if I make， let's say that I add a profile editor so now you can change the right details in your profile and I commit that Verll will create another preview deployment for that and I can see my project at this point I can even look at both of these preview deployments because let's say that I commit this and I don't get any the errors but then when I'm using it。

 something feels off or something looks like it changed。

 I can look at both of these two deployments and side by side and see what are the differences between these two different versions on my site and this is a good way of debugging。

And so then finally， once you are typically ready to get your feature like your feature is done。

 you want to merge your feature right into the main branch so that everybody can access this new feature。

 you typically create a GiHub pull request right so you can see here。

 let's say that I've now made my profile page， I want this to be accessible to all my users。

 well this is then the next step I'll go and create a PR。😡。

And the cool thing with Verll as well is that when I create a when I create a PR。

 we also get a new preview build。 So we get a preview build whenever we create AP PR as well。

 which is really helpful for us to test and make sure that our project is looking good before we go and actually emerge this into the main。

😊，I'm going to show this here briefly。 And again， I doubt that the actual。

Deployment is going to work， but I it might get at least kicked off。

 So you can see the deployment get started。So if we go to pull requests。

And let's say I create a new pull request。 I'm trying to merge right in class example here in domain main。

 And again， this it's fascinating to me that the website for Github is working。

 but everything else is broken。 So I'm not really sure what's going on there。😊。

But if I create a PR here， right， I'm trying to merge this in the main。

 you'll notice that Versll right here has these is added these steps into this Github process。

 And what it's actually doing is you can see here， Versll is now running a deployment for my app。😡。

Once I created this PR， and then it's also going to essentially。Show me that in a comment。

 which you can see right here。 So Verll has this bot that added a comment into my PR saying right here is the latest version of your project。

 We're deploying it。 And there's also a preview that you can go and look at。 Of course， right now。

 because everything's down。 This will not turn green。 It'll be stuck on this deployment step。

 But this is great because you can now just click directly from this PR。

 Let me see the state of my project at this time。 Let's say that I make another change on this branch。

 It will then show me create a new preview。 And so this is a great way before I go and say。

 all right， I'm ready to launch this feature。 I can look at it one more time。

 make sure everything is working as expected。😊，Any questions here？Great， all right。

And so now say that you're ready to merge， right this PR in the main。

 meaning that I want to create a new merge commit here。😡。

You can see that this would be the equivalent。 So once I'm done with this feature。

 I want to merge this in into main。 I'll create a new merge commit here。😊，In this case。

 this diagram is slightly misleading because if you know gi quite well。

 Maine would probably point to this particular commit because there's no other like main has not branched off anywhere。

 but this is just for sake of diagramming。 So we have some sort of merge commit and you'll see here that now I have a new commit on main。

 So main is pointing to a new commit。😡，And so well， now that mainine has moved。

 we have a new commit on the main branch， Verll will create a production build。

 right so instead of this preview build， it's going to create a full production build and our domain is then going to move over to this new production build。

So once I'm ready to launch my profile feature， we create a new build and Versll is going to move the domain and I'll point to the version of my project that includes this new feature and if I go to now example Verscell。

 app here， you'll see it live on the main domain。And so。Open question。

 We already kind of talked about this， right， So this C I or C D， Anyone could just shout it out。

Louder， people are saying it correctly， but they're whispering it louder。Great， okay。

 that was still a whisper， but we'll take it。 CD， correct， right， This is CD because we are。

 you know， we've deployed our project or we're， yeah， we've added a new feature。

 we've deployed this live and now users can actually see this working。😊，Again。

 a very broken demo here， I'm going to show what this would look like again。

 deployments are not working， but if I go ahead and go back to GitHub here and I were to just merge this into Ma。

😡，So I merged this PR。😡，Directly。In Verll in deployments。

 you now see that we have queued a new production build。 So we have production build。

 It' it's waiting because， of course， the other one is still， you know not working。

 But we have a new production build。 And this current label here， once it builds successfully。

 would jump up to the new new production build。 So this is what your users will actually end up seeing。

😊，Any questions on this part here？Amazing。😊，So again， if this was actually working。

 this would be a little bit better to， to show off。 What I will say， though。

 is maybe I'll send an announcement because this should。Once GitHub comes back online。

 this should work。 And actually if you go to their repository in the PR tab。

 you should see the preview build actually show up and the production build actually work。

 So this is something that you all may have seen in your projects on your forks that you have been using。

 but if you go right to GiHub。And go to kind of this page。

 You'll see that we have like a deployment section here on the right hand side。

 Verll adds this for you。 And so if you have a preview of build working。

 you'd see production and you'd see preview。 So， for example， if I went to my course。

 the course website， which I think would be a good example here。 So。😊，Let's just go to the website。

Which is down here。Right， so this is the course website's repository。 Actually。

 this one's not gonna to work because this is a Github pages thing。

 But I guess this is a good thing to show off， right， So if I use another provider like Github。

 you can see that this still shows up here in this deployment section。😊。

I'm trying to think of what might be a reasonable。Maybe if I jump to like a private repository here。

For like the solution to A03。So if I jump into this， is this deployed。

 this might not be deployed either。 Well， again， once everything is on up and running。

 you'll see these links working。 I was trying to find an example。

 Maybe if I find one later that has everything deployed。 I don't think I deployed this one。

 So there be an example。 I don't want to show a 6 and a 7 because there are。

 there are still people who are working on that。 So we'll， we'll hide that there。All right。

So there's other things that I want to kind of talk about here。

 which is this idea of essentially other tools that we can add to our build process that。

That help us to do various things and these two this main type of tool here that I want to kind of show off here is what's known as alin。

 So if you noticed in your project， whenever you save your project if you' in the dev container everything your code kind of automatically formats if you have I think in a7 and a6 if you type tawin styles and save。

 it gets reordered nicely into the correct order， there's all this formatting that is done on save and this is because we've set up these tools and these tools are great because they allow us to essentially conform two different style conventions So this is called a L and there's two different tools here that we kind of use one is prettier and so this is actually what does the like whenever you save for example。

 it reorders formats it uses prettier to do so because prettier is essentially saying that we have some style guide some convention that we want to follow and we're just going to take your project can format it to follow that convention。

And that yes， Lint here is a tool that will essentially throw errors when your style guide or your best practices are not followed。

 So if you've ever done any of our assignments for example and you try deploying to versll and then you get red text。

😡，And it says like you have a variable that is unused that you defined or your import is unused。

 That's not defined Those errors are all happening because we have set up linting in your project。

 So it's saying that we have a style guide that we want to enforce this style guide includes that you do not have you do not just define variables that are unused or import things that are unused not allowed to do that。

 And so it happens is when we build the project if we see like if the Liter here。

 this E Li sees that you have that your project。 It's going to cause an error that breaks the build and says that build air couldn't build。

 you need to go back and fix this And so many of you have probably been caught up on that at some point throughout the semester because you that it's very easy to forget that and it happens but that is an example of this particular tool being installed in your build process。

This is extremely extremely good for various reasons。

 but I have a question that I want you to think about why。

 so talk with the people around you threeish minutes and then we'll come back together as to why we'd want to go through the trouble of setting this up in our repositories。

😡，嗯。All right， everyone， any thoughts on this， some benefits of having a setup like this with Lnting？

Yeah。Exactly， this is such a important such an important point right you all are working now on final projects in groups and well everyone has a different way sometimes of writing code or different opinions about how code should be structured。

 for example， maybe in Java a Typescript it doesn't really it's not really the same thing。

 but you know in Java you have this idea of sometimes right you have an if statement。

 let me see if I can write this out here。Because I know there's a lot of debate over this。

If my tablet will turn on。And yep， there we go。 So， you know， sometimes you have like。

 if some condition。And then you have like your braces like， so， some people do if。

Condition and then braces like so right people have different opinions on how things should be structured。

 And the problem is is that if you have a code base should with a lot of people and everyone is writing code in a different way。

 things can become really messy。 So the entire idea of this is say， you know what。

 we do not care about what your personal preference is。

 we are going to follow a guide that has been universally kind of approved by most people oftentimes you're following like a style guide created by Google。

 sometimes created by the person who made the programming language itself and to say that。

 you know what， your opinion， maybe， maybe great。 But for this project。

 everyone's gonna to use the same thing。 And we're going to force that every time that you essentially save your project or you go and build it。

 then you should conform to our our standards。😊，Any other any other points here that anyone has yeah。

系。Everyone have to read the same way， but you can write off want。Yeah， great point。

 So that adds on even to what we are talking about， right， I that， well。

 even if people had different ways of preferences of writing the code， Well。

 once you go and save it and push it up， right， it automatically reformats。

 So if somebody is not used to doing things in a particular way。

 it doesn't really slow them down because they can code in the way they're used to。

 And then once they save， it'll just reformat or it'll tell you if something is un formatatted。

 And then the last thing here that I want to point to is kind of this idea of。😊，You know。

 they call this sometimes I know this terminology is used in various ways。 It's like techd。

 right this idea that as you're developing and as time goes on， if you kind of either take shortcuts。

 you write things in a way that's not optimal for example。

 leave a bunch of variables that are unused in in your codebase for example。

 as time goes on and as that keeps happening and as various people keep doing that it starts adding more and more and more kind of junk into the code。

 And you eventually get to a point where the project becomes， for example。

 bloat it or hard to read or all these unnecessary things in there。 And so the great thing is。

 is that if you have alin， for example， that's telling you right when you do it that there's an error and you go and delete it。

 well then it never makes into the code base and it can never kind of compound on top of each other。

 So all of these tools are very， very important。 And I believe in your final project in kind of the repo that we set up。

 we have all of this already provide it for you。 But it's very， very important。

 and this goes beyond just。😊，Type script， there's Ls in nearly every language and formattters in every language。

 and so it's very important this is a key software engineering tool that is used especially in larger projects。

And then the last thing here that I want to kind of go through is this idea of analytics right So we talked about this kind of in the beginning is one of our key features of these deployment platforms。

 And Versll， for example， in other platforms to provide really helpful analytics for our project。

 So for example， I'm going open up this doc here。 and they provide some examples on how to kind of get all of this set up。

 but essentially， let me search up here， Verll。😊，Analytics。Web analytics。 There we go。

 So you can see there's various things that Verll can keep track of。 For example。

 visitors on your page views of different pages。 So for example， if you scroll down。

 they have like details of what are the different pages， for example。

 that people are actually visiting。 We have other other analytics， such as things like refers。

 So refers is referring to as， well， where was the person maybe previously。

 before they went to your site， right， So that's something that is very useful to know， For example。

 here， you can see a lot of people found this example site on Google。

 A lot of people also found it through Github， maybe through Bing， you know， for example。😊。

And you can see other information， for example， about countries of where people are coming accessing the site from the type of device that the user is using Windows or Mac operating system And so all of these analytics。

 This is just scratching the surface of what analytics can do。

 This is just tracking kind of user user behavior in terms of how are they visiting the site through what type of device or opening system or method are they viewing the site etc cea。

 etc ce。And analytics can be extended even further than that。

 and you can really keep track of really granular things in your project。 In fact， if you。

 for example， if you're an engineer， I'm sure at Me， for example。

 every single user interaction that you do on Instagram and Facebook is being tracked and they're performing analytics on it。

 everything from like how long you see a post to how you're scrolling， everything is tracked。

 And so how how is this actually done。 Well， you can essentially create what are known as these custom events that you can keep track of。

 So for example， if I am working on Orle and I am I want to keep track of how many time somebody presses the follow button or every time that somebody creates a new post these are events that are happening and we can essentially create these custom events in our analytics tool。

😊，And then。You can see here that you can use a framework， for example， here ver cell analytics。

 to track that event。 So for example， when a user clicks on a button to sign up。

 you can just right here， track， sign up。 And that particular string。

 that's like the name of the event。 and then in your analytics console whenever someone presses this。

 they'll say who， there was somebody who pressed that button。Right， so for example， here。

 in your on click for a button， you can add a track and track analytics for this particular action。

You can even keep track of data associated with an action。 So for example， sign up right。

 Maybe they a user pressed the sign up button， but you want to know where did they press the sign up button。

 maybe had a sign a button in your head or in your foot or somewhere in your page。

 you want to keep track of exactly what button they pressed Well。

 you can keep track of that with providing like another object with more information。 or。

 for example， making a purchase。 if somebody purchased right shoes， for example。

 you can pass that information along with the purchase event。

 And this allows you to do very fine grain analytics on these events。 you can， for example。

 take your signups and figure out right What is the most likely way or what is kind of the most common way that people sign up on my site。

 What is the most like， for example， views on a on a purchased item or like on a shopping item。

 So maybe they don't purchase it， but they click on it a lot of times you can keep track of how many page visits or like how many times somebody clicked on something or。

Maybe again， in a social media app， you can you can go as far as to track when somebody starts looking at a post and when they stop looking at the post based on whether that particular。

 for example， UI component for a post appear is on the screen or is not on the screen And so when it' when you scroll interview view。

 you can have a track start looking at post， here's a timestamp， here's the post， here's the user。

 and then when you scroll away。 you can track that they stopped looking at the post again。

 post timestamp user， etc。 So this is how companies。

 especially ones like very large companies that collect a lot of data again。

 Me is the example that I and I'm sure a lot of people use for this。

 they are keeping track of all of that information。 for example。

 just even how long you look at posts， maybe how many times you scroll on a post all of this is extremely valuable information to them because if they are able to take that and do something with it and try and know。

Be even， you know， do some research into it。 They can try and extract the most amount of time out of you that you're on that particular page。

 So all this analytics， you'll find that a lot of companies find this analytics extremely important。

 And， of course， user data， the more you collective user data。

The more you can essentially either capitalize on it。

 you can see maybe if there's like something going wrong or like a common issue that users have that you can find their analytics and you can fix it easier。

 And so a lot of companies end up tracking all of these different things。

And so you can implement a of lot of this type of stuff in your own projects using these different track calls and again。

 for better or for worse， this is something that is done and analytics again is a very important thing it can be used in ways for example。

 that are ultimately harmful to users as some companies like a lot of social media companies do。

 but there are also some cases where they can be used to further improve your application in different ways so this is a tool how you use it of course。

 can be used in different ways， but it is still very important to talk about because most largescale deployed applications have some sort of analytics attached to it。

😊，Any questions here？All right。And again， there's some information here on the dashboard of how you can see analytics。

 So I will actually try。 I don't think in my case， in my project， I have any。Analytics here。

Because I don't think I have done it recently， but you can see here there's like a。

 like if I press on the C ICD example， there's an analytics tab， right。

 I don't have analytics setup up。 You can kind of see that this is where you would find all of this information in your projects。

For example， maybe one example of where analytics could be used well is for example。

 on Connect Carolina， every time somebody enters something into the cart or searches up a course。

 you can essentially use that information determine what are the courses that are the most kind of sought after by students and therefore maybe assign more professors to teach those courses。

 create more sections for those courses etc cetera， so that's maybe a positive use of analytics。

Allright， and there are many other providers。 So Google Analytics， for example。

 I know posttg is another one。 I'm sure Netlify and other Web other services all provide analytics。

 Verll is easy in this case， because it's all kind of built in with what you're using。

 So that's why we are showing this off。😊，Here。And then another thing that kind of is maybe somewhat related to analytics because it can be used as well in conjunction with analytics a lot of times to kind of figure out information and collect kind of usage data is this idea of feature flags and so feature flags are something where essentially you want to determine right the key idea is。

😡，There are times and certain cases where maybe you want to have some sort of feature appear on the site。

Where you want to just be able to turn it on。 So for example， a page appear。

 you want to just turn that on and then maybe turn it off。

 So maybe if you're doing something experimental。 for example。

 maybe you are working on a new UI update。 So for example。

 I know Instagram has done this recently where they've kind of organize tabs and whatnot on their page they might say that well。

 I want to test out this new UI So we're going to essentially use a feature flag to turn that feature on and then maybe we'll collect analytics on it and then turn the feature off and then connect collect analytics and then determine which one ends up which one ends up having higher engagement for example。

 or which one do users end up either preferring or using more。

 And so you can use this very quick toggling of features without having to like constantly redeploy like publish a page and then create a commit that essentially hides the page and then create a new commit that shows the page instead we can use feature flags to make。

ItVery easy to turn on and off these features。And so you can set this up in various ways like Versll has kind of examples of this here and I think that there are some tools like this flags SDK。

 which you know there's some details on and a lot of this again。

 there's post hog that we talked about there's a lot of these different providers at this point that can help you do this but。

Besides implementation you don't have to do this for final projects of course。

 and it's overkill a lot of times for smaller apps。

 but it's very useful to really know this exists because you can then use that later on in projects that you might need to need to set it up for。

😡，Questions， questions with that。Terrific， so one last thing here。

Is that we will be requiring that all the teams at least set up ver cell analytics on their project。

 We don't， You don't need to go crazy and track a bunch of things。

 We just want you to at least be able to keep track of， for example， page views and things like that。

 And the details for how to do so。 are actually on this page， so。😊。

If you go back to your docs page up here。😡，Sorry， which slide is this， Let's try and get。

Lost my cursor。Where。AllOne second here。 I have lost my。 There we go。

 My pointer was gone for a second。 So if you go back all the way to， I believe。The analytics slide。

 which is this one right here， slide 24， there is this particular link Vercell。

com docs analyticslytics quickstar and so if you go into your go into this website。

 you want to make sure that whenever it says install commands。

 make sure you select NPM right we're using NPm as our package manager we're not using PMPM or B or yarn in this class so。

Use MPM， and you can essentially run through these steps。 installs this package。

You can click this nice button to go directly to web analytics and turn it on。😡，Install this package。

 then all you have to do is just add the analytics component into your project。

 And that's all you have to do to get this set up。 So it's essentially it's important to set up in a lot of projects。

 And so we're asking you to set it up in in your final project it's kind of free points though because of course。

 the set up here is free standard， one thing you'll notice is that you'll need to change So this drop down here。

 it says next Js app make sure to select here next year pages。

 which is the second option that's where we're using in this class。

 and then you'll see you just go to app Tsx and you just paste in this component directly into the project。

 So everyone know right where the link is， it is again in the slide deck on slide 24 this particularc sorry this blue docs page And what I would like you to do is with your team。

 if you're saying if you're sitting near them if not you can try to one of you can try to at least get this get this up and running。

 we want you to add this to your project。And then you will submit a screenshot of this to Grcope。

 And so we'll use the next 10 to 15 minutes to do this。 In addition。

 as part of the greatcope submission， you'll need to submit a selfie of you being in this classroom Hays Art Center。

 So as well， take a photo today， do not use an old photo because it will not be counted and must be taken today。

😊，With today's timest。 So take it today， upload it， and that'll count as attendance。

 The Ts will be helping。 willll be walking around to help you get deploy get your versll analytics set up as you know。

😊，As needed here。All right， everyone。 So sorry， it took me a while to get this to get this and Mike turned on because the battery died as as it has been as it's been made aware to me。

 some of you have not cloned your project yet because Github and because GitHub is down。

 you can't clone it。 So if you have it locally and commands are working like on any any one person in your team has it。

 you can try to get it to work if it does not though， because， for example。

 Versll is not Versll is not set up。 you should be able to create。I'm。

 I'm assuming and maybe this is the wrong assumption in Ver cell。

 you should be able to create at least the project without having to have it deployed。

 So you should be able to link it to a Github project， if that fails， though。

 then you can write in the box saying that Github is down。

 And as long as you have the screenshot of your sorry of your selfie。

 then that'll be fine for attendance。 But just make sure that at some point before the final submission。

 you make sure to setup analytics。 And once you submit on gradecope。

 you are also free to free to leave for today。 and we'll see you all on Thursday。



![](img/4967718b27b905ed4fe11439e7a39711_8.png)