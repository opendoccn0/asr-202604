# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p01-Lecture-0---课程介绍与PyTorch基础--BV1Rww4zXE9a_p1-

![](img/ffb70a26d9a8a82306786af243ee9c4e_0.png)

![](img/ffb70a26d9a8a82306786af243ee9c4e_1.png)

All right。Can you guys hear me？Is the mic working？if someone could do me a favor。 if you。

 if my voice ever stops， please let me know as soon as possible because then if you don't let me。

 I mean， I know like you guys don't need like my voice carries pretty far。

 but we need it for the recording。 So if ever。

![](img/ffb70a26d9a8a82306786af243ee9c4e_3.png)

![](img/ffb70a26d9a8a82306786af243ee9c4e_4.png)

The sound disappears， please， please tell me。One sec， all right。All right， so。Welcome back。

 thank you for braving the cold today。 I know all of you are eager to get back into this s of things。

So hopefully you guys had a good day and this is ECE 364。Programming methods for machine learning。

I'm the instructor this semester， my name is Nikash Connie。

Some of you may know me before I've taught 374 a long time， I taught a couple of other courses。

 so this is the first time I'm teaching this course， hopefully。Hopefully itll be fun for everyone。

And yeah。嗯。So today， what we're going to do， go over， go over the concepts of the course， go over。

Go over what we intend to do。 And then we're going to start in right away on on investigating tensors and how tensor is work。

 So real begin So first thing， this course covers fundamental machine learning topics， including。

Automatic regression and auto gradients， the fundamentals of pietorrch and several other advanced machine learning topics。

 including deep networks and large language model basics and usage。 So this last part。

My cursor is there。 This last part I'm adding in for。My own sanity。

 I'm adding in like this is specific to this semester。

A lot of the other stuff is common between semesters， but。

I do do some machine learning research as much as I can and for better or worse。

 the state of machine learning， at least for some task currently。

 is basically throw as as big a computer out of problem as possible and get better accuracy。

 The race will have to eventually end but for now we are in that sort of critical point where compute power is infinite and not very costly so the core so the core of machine learning right now is sort of getting those models as big as possible。

 running large large models as much。 So I thought it was important to basically towards the end of the course。

 we'll talk about large language models， how they work and how you could load them and use them but you won't be able to train them because we don't have access to our own supercomputers will have to some of you will have to inter at Google and I'll come and ask you for back doors into their server。

And so。The big idea of this course is well there's just an infinite number of machine learning courses。

 Every college has their own machine learning course。

 Every college has multiple of their own machine learning courses。

 but including this one theres I think there's literally another course 365。

 that is also a machine learning course。 So there's no shortage of machine learning courses。

 but what I'm hoping to do with this course is basically teach machine learning through application。

 again， if you' taken class with me in before， theory is great， but。from my perspective。

 the difference between engineering and let's say a hard science is that engineers are concerned with applications and hard sciences are concerned with theoretical ideas。

 so I am very comfortable being an engineer。 That was never a great theorist。

 I don't really care about theories。 You could talk all you want about what should be。

 But but what really what matters is what you could do。 So from that standpoint。

 we're gonna learn machine learning， but we're gonna learn it from the standpoint of actually trying to build our own models and build and actually code。

 and hopefully that'll be a fun experience for everyone。

 And also I feel like the pietorrch and Tensorflow。

 although we'll see if it still exists in a couple years。 Pitorrch is just another。

Type of programming language。 You have general purpose languages like C C plus plus Java。

 you have scripting languages， Python， you have functional languages， like Ocal。

 and you now have machine learning。Fraworks like hightorch， right。

 so it's always nice to learn different frameworks from that point of view。U。Okay， so， well。

 so it's gonna be。It's going to be a full courses not but hopefully we could go through the basic concepts。

 hopefully we'll learn enough so that by the end of the course you could get through a machine learning interview without too many questions。

All right， so course website， most of you have seen this by now。

 but in case you haven't set up a course website again this is like a backend I used for pretty much my group's website and other courses it's at ECMl。

com nice short URL mostly for my own sanity because I have to type the URL like a thousand times a semester so I try to just buy short URL and make my life easier that way。

And yeah， so course has several parts。 There are the lectures today。 There's the lecture schedule。

You have the slides I'll share the slides consist of， by the way。

 slides which we're seeing right here。 This is actually a Jupiter notebook。

 so this is a Jupiter notebook that has add on that has some rise extension add on so it just renders the notebook as slides so I'll upload this I'll upload the slides to the website before before the course as much as I possibly can don't don't hate me if I make mistakes someday so there will be a recording which I hope is going on right now again these things aren't guaranteed。

 but I'll do my best to make sure they're there there will be 10 homeworks over the course of the semester the homeworks will be in Prairie learn most of the problems will be autograded some won't be some will be manually graded will do our best to return the grades as soon as possible。

And a lot of the， a lot of the problems， even if they're auto graded。

 they require you submitting your work。 So first homework will be assigned Friday。

 and then it will be due。The Monday after the Monday， it was assigned so you'll have a full 10 days。

 if that makes sense。Did do homework。嗯。And it's assigned weekly。

 So 10 and 10 homework over the course of the week。Let's see exams， two midterms， two midterm exams。

 each two midterm exams， and then there's no final there's no final but we will use the final period as a conflict as a place to do your conflict exams so exams will be in the class in in the classroom where yeah。

 the final will be I mean the midterms will be in in lecture the first midterm is like right before spring break and then I scheduled that so if you guys could enjoy spring break that would be terrible if I made it right after。

So。First， the midterm is right is right before spring break。 Second midterm is。Think the third。

 the last Thursday of the semester。 So I think two lectures before the end of the semester。

 you could view it here。So this is spring break。This is where the first midterm is。

 there's an old lecture here so you could leave for spring break early and then the second midterm is。

 that Thursday， and then this is a reading day。The exams so there are two midterms and then there are conflicts and so if you're not able to take an exam for whatever reason。

 then you have to take a conflict and the conflict will happen during the final exam period whenever the registrar schedules that for us and I can't tell you when that final exam period is because literally they don't tell me like I find out by looking at course Expr just the same as you guys they don't tell it's when the finals are scheduled so that's TBD。

 but but yeah， so ideally you'll take the midterms。

 you won't have to stay or stay around for the final。But you know， if something happens， then。

Then take take the conflict as far as taking a conflict。I hate conflict exams。 like I totally get。

 I don't like the way professors do conflicts these days。 I don't。Here's the thing I don't know。

When you're in an emergency， the last thing I want， the last thing you should be thinking is gee。

 I need to tell I need to like email my professor because because I need to get out of this exam that's something perverse and I don't think professors should be the arbiters of what is or isn't a a valid emergency is being sick at a valid emergency。

 how sick is a slight sniffle， a valid reason to miss a final or is like hacking a blood。

 a valid reason to miss a test like these sorts of philosophical things I I just don't enjoy this discussion。

Or like， you know， if you have a serious job interview， is that a valid reason to miss a exam。

 Some professors will say yes， Some professors will say no。

 I just don't want to be the arbiter of what is or isn't valid a valid excuse。

 So if you need to use the conflict by all means， just skip， if you can't make them midterm。

 then don't make the midterm and to take the conflict。Simple as that。

 but I would really encourage you to take the midterm。

 I've been doing this for a while and in general like in general， the conflicts are。

 I'm going to try my absolute best to make the difficulty the same， but。

Conflicts are more satorcchastic because there's fewer people taking。Midterms are more stable。

That's the whole thing。So but again， if you need to miss a midterm， by all means， miss the midterm。

 take the conflict during the final， if you need to miss both midterms。

 then I guess you'll have to take both midterms during the final okay each midterm is hour and 15 minutes long finals are three hours。

 you should have plenty of time so。So that's that makes sense。Reasonable。All right。 the project。

 So previous semesters， I know Farzaad and Cory。And Alex had sort of extra credit projects going on。

I I like projects。 I think I think people learn a lot during projects。 So this semester。

 I'm gonna make sort of a mandatory projects， and we haven't sort of ironed out all the details yet。

 but discussing it with the Ts， the idea is that we'll have maybe three project topics like three data sets。

 And the idea will be that you have to just build your build deepnet and。

Probably you build a deep net and just see how well you could accomplish the task of whatever the data set task is positioned towards so。

So we're gonna make it we're gonna set set up a leaderboard。

 which I'm not exactly sure the infrastructure I'll go into it， but but we have ideas。

 So we're gonna set up a leaderboard and there's gonna be like three distinct topics and like the people that scored a top of the leader board。

 maybe we'll make like the top of the leaderboard， like automatic A with the project or like the best and therell be a report。

 probably two three page report and we'll probably say the best report will get also another price like automatic a you know a letter grade or two letter grades up on your final up on your final grade。

 something like that。 So we're gonna have some fun with it。They will be either individual or grouped。

 either individual or groups。mean pretty standard， same as you get in other courses。 so yeah。

 so projects will count towards 25% of your so as far as the grading goes or as the grading。

As far as grading goes， projects will count as 25%， each exam will count 25%。

 so exams will count as 50% and homework will count as 25% in total。And homeworks are all graded。

are all weight at the same。Homework， oh。If homeworks are。Homeworks。So homework。

 or ideal late policy ideally will be1 one point off per hour you're late。

 So if you do like if there is a technical issue， if there is a technical issue。

 please don't email me。 It's only one point。 if you missed the deadline for the homework。

 just take the one point loss and just email and just submit it later。 I mean。

 it's a praie learn assignment。 So you should it's grading on like progressively， but anyway。

And there's one homework drop also， just， you know， if you need it。 Okay， so yeah， homeworks 25%。

 each exam 25% project 25%。 And yeah， it should be that should be end up well， oh， office hours， I。

There will be off so， although not to day。There will be off hours primarily Wednesday。

 Thursday Friday and I haven't gotten and assigned the room hasn't been assigned for the off hours yet。

 but I think it'll be assigned either later today or early tomorrow so when it gets assigned it'll appear here。

 check back maybe tomorrow morning。And there will be offs hours and by the way。

 I forgot to mention the most important part is that I'm the professor， but also there are two TAs。

 Niraj and Suion and two undergraduate teaching assistants， Fche and Jeff。

 so any any joy you get from this course。We are all equally responsible。

 any despair you get from of the horse is solely on me。

 so there's been a huge help and they're continuing to be a huge help developing。

Assignments and infrastructure and stuff。So be sure to thank them if you。

 if you're enjoying the course。嗯。Oh， and as far as oh， so as far as form goes， oh I'm not allowed。

 Well， whatever questions， questions， answers， asynchronous could be done on piazza。



![](img/ffb70a26d9a8a82306786af243ee9c4e_6.png)

![](img/ffb70a26d9a8a82306786af243ee9c4e_7.png)

I know Piazza is old， but that's the beauty of it。 No jascript。 I hate jascript so much。

 So so piazza is so piazza is good for we're gonna use Piazza for course discussions if you have a question post on there。

 Homeworks are gonna be all on Prairie learn exams will be in person on pen and paper。

 So we'll upload them to great scope and then you could view you could view the。😊。

View the grades or view the grading through grade scope。

 gradeco hass the best sort of grading UI of any of the of any of the infrastructures。

 And then finally， the gradebook， I'm going periodically。

 but most likely just at the end of semester， I'm going load all the grades onto canvas and then the grade and then it will do the grade calculation and you could see exactly what you get。

 So again， I know I'm using a lot of different technologies。

 it would be nicer if I use one corere technology admittedly， but。But I like to pick and choose。Yeah。

 and there's no， yeah， I you shouldn't like。Like you shouldn't sort of be。A carudgen and be like， oh。

 I'm only going to use one technology。 You should use the best technology for the purpose。

 And In this case， we have four purposes for technology。Okay， so that's that any questions？All right。

U。Oh， and if you see errors on the website， this is a Github website， by the way。

 So you could go to the Github repo and。And。Submit an issue。Har to how those issues。

 code pull requests。the， where is it。Oh， it has to sign in。 Oh， darn。 Okay， I don't。

 Why am I not signed in， okay。That'll be a Miss Sri La for later。U。ok。So yeah。

 if you see errors with the website， please tell me if， if you。

 if like someone gets like a lot of a lot of errors or like a lot of significant errors， Ill。

 I'll make it worth your while。 So I， I will recipro， I will show my appreciation。So。Yeah。

 makes sense。Everything that。 Yeah， okay， course staff， homework exams projects。 Okay。

 I think I got all that。 Okay， so lecture plan today， we're in to in to pietorch。

Some sample pitorrch code， some tensor basics， and tensor operations。

 So let's start off with an introduction to Pitorrch。嗯。

Pietorrch is a open source machine learning library。Used for various tasks， not just deep models。

 but it's used for any tasks that requires sort of auto differentiation or optimization。

 even even even if you only need sort of data set loading。

 the data loader is actually pretty pretty nice。 So even if you don't require any sort of deep learning。

 but you just need to process a lot of data， I've seen people just use that part of hightorch。

 anyway， so it's originally developed by meta。But and it's now part of the Linux Foundation。

 so that's why I mean that's a big plus and the only trustworthy person left in computing is Linus so it's maintained by the Linux Foundation。

 it's developed in conjunction， it was developed in conjunction with Cafe2， who here remembers Cafe2。

Ha heard。 Yeah， Okay， good。 Oh， that's good。 Yeah， so Cafe  too was。😊。

Oversimplification is effectively， put Pi Toch library for C and then there was a whole thing because around 2017。

 so that would be around eight years ago。 around 2017 there were a lot of machine learning frameworks。

 but all the models between the frameworks were incompatible。

 So then then you had companies getting together and building in building conversion software to convert between one framework to the other。

 that's fun。 So you had you had basically the open neural network exchange ons for converting machine learning models between between frameworks。

 and then you know as certain frameworks got more compatible as certain things as time went on。

 things just start emerging。 So Pi Toch merge with Cafe to Tensorflowlow merge with Ks that's why you always see careas and Tensorflow together。

 they were separate at one point。 and。😊，Pi to H 2， which is。Which is wow。

 which is actually fairly new I feel like it's been out like to me。

 it feels like it's been out since like I was born， but like yeah， it's only two years old right now。

 Pythtorrch2 was released in 2023 and it was a sort of a huge speed bump over。

 especially over Tensorflow。 So that's sort of cemented its dominance in the ML community there are other there are other benefits。

 simplicity， a lot Python integration is pretty much key nowadays， like everyone uses Python。

 So whatever framework you want to build pretty much has to go with you have to make it inable with the winner and the tensor。

 which we'll discuss today is。Almost perfect。 It's almost a perfect data type。

 and we're going to discuss more why that is。And also the Cafe2 integration。

 C++ gave it C+ muscle compile compiler， C， believe it or not， C and C++ are still very relevant。

 even though most people don't code in them directly today， NumpPI is coded almost entirely。

I want to say C， but I got a feeling that they might have started adding C++ recently。

 so C and C++ are important because C is by far the most perfect programming language ever invented and it's the fastest。

 but you know it doesn't have as many libraries as Python， so that's why everyone uses its Python。

Also dealing with strengths and sea as a nightmare。Anyway， so。

Let let's just go into some pietorrch code as far as installing Pitorrch。You could I don't。

 I don't really want to get into installation instructions。

 just follow everyone here has hopefully used everyone here has hopefully used Conda or PP。

 if you haven't， please post on Piazza and I can write something up real quick and post it on through the website。

 but the link， the Pi Torch link is。This is like everything's so stable by now that you shouldn't have any issues。

So。All you need to do import nup， import torch， and then you have all the pi torch functions at your fingertips as far as data sets go。

 nice thing about one nice thing about modern pi torch。

Is that a lot of libraries are pre programmed into pie torch？And。Back when like， like。

 I think even two years ago， when I was using pie torch for this。

 the Sar library was a part of the pie Torch library。

 This is the Inet library that Alex famously conquered We。😊，Not way back just less than a decade ago。

 So this was originally part of Piy Toch Library。 There seems to have been some copyright issues。

 so now it's separate， but you could still download it fairly easily。So。If you want。

 this is just a little bit of sample code。 So all I'm doing right now is basically loading the Pi Torch library from Sar and。

Just taking each of the images and then displaying an image。And then displaying some sample images。

 in this case， I wanted all the images of the car。The car images are right there。嗯。那嘛。But yeah。

 so the image that night library， which was one of the， one of the big proponents of deep learning。

 This library contains about。This library contains。How many。10 classes， yeah。10 classes， so car。

 airplane， bird， cat， deer， dog， all those things，10 classes。

 and the idea behind this data set was to build a deep neural network that could differentiate between these 10 classes。

So。You had。 so back in。Did did give a year， I want to say this is about 15 years old。No。

 So back in the day。That this was a data set and it consisted of all those images and how were those images and how did they build a data。

 they manually did it， It was a bunch of people just sitting down and manually labeling a bunch of images。

 What a nightmare and and when when the challenge first started the top systems would only manage to get around。

 I think in the in the high tens， low 20s。 I think was the top systems that were able to classify this data set。

 But then。😊，Alex comes around。And basically blows everyone out of water by using a deep convolutional neural network。

 So what is the convolutional neural network， We'll learn about it more。

 But it's basically the idea where you take blocks of data and you。

And you perform lots and lots of matrix matrix multiplications on them to extract some semantic information from the image eventually yielding a probability distribution of what the image actually is。

 And so as far as Alexnet is concerned， you could look at the original paper。

 what made Alexnet what made Alexnet possible was Kuta was the advent of GPU programming。

How many of you have actually programmed directly in Kuta and C？Okay， less than I thought。 Okay。

 I mean， more than I thought。 sorry。 Oh， that's pretty good。 Yeah I so。😊，So what made this possible。

 really， I mean， well。Not not to take anything away from him。

 the idea of the convolution or deep net， I mean， it had existed before。

 but definitely his implementation was superior than what was seen before。

 but really the novelty of Alex that was knowing how it was programming this complex system in in Kuta in a way that you could paralyze all the operations。

I have。 So as far as running this， I can't run it in the in person。 And I was， I ran into some。

Technical issues last night。 So I wasn't able to get it fully coding。

 but just to give you an idea of each kind how the code works， how you would do this in pietorch。

 you would simply。Import all the torch libraries。 You would load the data sets。

 So all of this all of this information is just options for loading the data from the data sets from cpher data sets。

 you would then build the model。 This is an important thing。 you build the model。 So between this。

 this model right here。This complex model right here， that would require so many matrix operations。

 The beauty of pitorrch is that you could compress it down into roughly 10 lines of code。I mean。

 how nuts is that， right， and it does all those matrix operations for you。

And then you have the forward and back layers。 And then you have sort of the training that you basically have the auto gradients。

 auto differentiation and。And accuracy measurement。Okay， so。59%， Oh， we did finish 1，85， okay。Yeah。

 so。What's nuts about Piy toch is that you could break down a complex neural network into just a simple series of layers that are connected to one another。

By knowing and knowing how to toggle these different options， and knowing how to set up each layer。

 that's the major important point，All machine learning is is basically a bunch of matrices。

 multiply with a bunch of other matrices， multiply with a bunch of other matrices。

 and so on and so forth。Right， so that's what we're going to start off with。

 I think that's a good place to start off with。Is we were going to start off with tensors。Real quick。

 before I， before I forget， I'm gonna make this available， but。

I like to personally run everything locally。 I know most of you are probably the same。

 but also not everyone has a GPU computer at home。 Even this laptop doesn't have a Nvi card to has some Intel crappy Intel chipset in it。

 So if you need to if you need to run something and you don't have local resources。

 there's a bunch of different resources available for you as part as as students in UIEC。

 there's a bunch of。There is just a bunch of super theres just a bunch of computing resources everywhere。

 I think the campus cluster has a program for students if you need if you want to run if you want to run code。

On a server side there。 but Google Collab is a good option for running。Why do I do that。

I don't know why I did。 Google Co Lab is a very good option for running Python code and machine learning code。

 And the nice thing is that if you。😊，If you。Once。To want a GPU。

 you could you could just change the runtime type and you could actually ask it for a GPU。

 which you'll hopefully get if there are resources available and run things faster on a GPU when you might not have any yourself so。

So I'm just putting that down out there。 If you need computing resources， coab is a good option。

 Otherwise， you could run it locally or。Run it locally， or。Some other resource on campus。Okay。

Makes sense。Okay， so。Now， on the。Learning part of our course。 So the actual parts that we need to。

Like the baseline of what we need to know in order to build pietor models。 And that is tensors。

Everything has matrix， and especially tensorors are matrices。So。

Let's talk about vectors and matrices and how we would use and initialize them。 We know。In Python。

 we could initialize a vector directly。 We could initialize it as a list。So this is list。

We could initialize a vector as a numpy object as a nuy array， same thing， or is it。

Is it the same thing， Any ideas why we use nu P If Python has has arrays in matrices anyway。

Why should you use nuie。Yes。So that's part of it。 theumpre arrays have more operations。

I'm1 on agreeing with you on that because you could do that you could do most of those operations in in Python also。

 And plus， even if you're not doing any advanced operations。

 people generally use anump arrays anyway。Why would you want to use a nupy array。

 even if you don't need any sort， even if you were just do vanilla matrix operations constantly。

 like element wise additions and and multiplications and stuff， yes。It's faster。 Yes， yeah。

 and you're right for the reason exactly。 So， so， for instance， if your arrays are very big。

There we go。And you want to sum to， this is just summing two arrays of size a million together。

 You would get a pure Python running time of 0。26， Not terrible。Not amazing either。

 but it's not terrible， he wouldn' have noticed it。On the other hand。

 if you do the same thing for a nuy array， the operation is a order of magnitude smaller。

 So why is that it's the basic idea is that nuy arrays have many have many optimizations that Python arrays don't have。

 and the big the big benefit of the big advantage a nupy arrays is that it's literally into the name。

 nuumpy arrays nuy knows that if you initialize a nuy array。

 it knows all the data in the end the array is a number。

 So that piece of knowledge itself gives you a whole bunch of algorithmic advantages that in a normal python list where a python list has to assume that the objects inside the list are anything。

😊，Right， so because because Python has to be more general， it's handicaps。

 It can't do as many good operate。 It can do as it can do as many optimizations as nu P could do， so。

So。Yeah， so that leads to a big slowdown。Other thing。

 Why does the other thing So one thing that I've always liked is that when you so building off this。

And this this isnt a completely true。 This isnt completely true。

 But one thing I've noticed by dealing with many different programming languages over the years is that typically when you have something display with commas。

 the implication is that you could have multiple different data types in there versus if you have no commas。

The implication is that you pretty much assume numbers that all the digits have to be right next to each other。

 multiple the commas basically give you a separate give you a separator so something is in there like astruct。

 then if thestruct will print out something with spaces。

 therefore you need the commas to delimit between them。Numbers， you don't get that。

The other big thing。 So we're going to come back to why nuy is so。So the other big thing with Nmp。

 it is programmed in C。 And one thing about being programmed in C is that。What。

 what does an array have to be if you're programmed in C？ Well， I mean， not have to be。

 It depends on implementation。 But generally， what do you assume about all arrays that are programmed in C。

Yes。They all have the same data type。 And like just building off that a little bit。

 all the memory is contiguous。 So with Python， the memory between the memory doesn't have to be contiguous。

 In fact， it's probably not contiguous。 In this case。

 it's probably contiguous because that didn't do anything。 But you know， Python list。

 you could append pretty much anything through the list。

 it implements everything as I think a length list。 So again， it's a array slowdown。 N array。

 all the memory has to be contiguous。 So again， faster。

 it's a huge speed up in terms of time when you're dealing with caching and stuff。😊，Okay， so tensors。

 vectors are 1 D arrays， minusature Cs are two D arrays。

 and tensors are n dimensional arrays of various sizes。So you will be so。

There are two types of tensors that。That exists as a computer engineer that you're gonna run into。

 This is one of the hard things about computer science。

 One of the things I don't like about computer science is how they redefine terms all the time。

 And this is true of tensors because tensors are there's something very。

 tensors are something distinct in mathematics。There's it's a distinct abstraction of linear algebra。

 There's a thing called multilinear algebra， which talks about tensors all the time。

 so but those tensors that you deal with mathematics are very different than tensors that we're going to discuss in computer science okay so I want to make that clear。

 especially because have I have to talk to mathematicians a lot for different projects。

 So the language， the language needs to be precise。

 but in in the case of the tensors we're going to be talking about。

 it's safe to assume that they's simply ndimensional arrays of various sizes and we're going to perform very basic。

😊，Matrix operations on it。Okay， very， very basic。嗯。

Without getting too much into the theory of what each of those operations。Okay。

 so how do we create a torch tensor， Sam as we create in。A Python or nupy array。 For instance。

 if we want to create a Python array， this is a。PyPython array， we have a 2D array。

 2D matrix of size 2，3。Yeah。A size two， three and。We could create a nuy array by using just a nuy convert。

 or we could create a torch。Tenssor， same thing。And again。Again。

 torch sensoror is almost the same thing commas。Again。

 torch commentss see that's why I said it's not a hard and fast rule because some people use commas。

 some people don't。 I don't think they should use commentss here。

 but I don't have enough credit in the torch community to rewrite their SDR function。

 SR out function， so。But same idea， right， It's almost the same thing as as nuy except that instead of saying。

And MP do array， you have torch that。Easy as that， right？

And you could convert directly from a nuy array。By saying， torch that from Numpy now。Now。

Some useful initializations you'll run into。You can see my。Okay， yeah。

 you can see my cursor Okay useful initializations。 imagine you want a tensor of shape2，3，4。

 you would just you could randomize you could randomly initialize it。

 you could initialize it to be all ones you can initialize it to be all zeros and then you could of course。

 if you want to change the net ones， you could just say de people's end。😊。

And that'll change the data type also。嗯。Yeah， so that should， that should make sense。

 All of you have used anumpmpy。 torch， basically， it sticks as close toumpy as possible。

 And we're going talk about why， why that is in a moment。 But before that。

 some different attributes we initialize a random torch tensor。

 We could determine the shape of the tensor by simply asking a shape。So 3，4， this is a matrix that's。

3 rows by four columns。 same thing Make sense。 The data type of the tensor。

 where the tensor is stored on it's stored on the CPU。 So again。

 one of the beauty beautiful things about torch is that it simplifies a lot of GPU programming。

 So in this case， right now， I'm running it locally on my machine。

 I have to have to store everything on the CPU。 but。😊。

If you were in Google Colll Lab and you were running it on that device His stored it on the GPU。

 And well next lecture， we'll talk about。Transferring between one and other。嗯。Come on。Yeah on， yeah。

 there we go。So tensors could be indexed by like nonpyre rays again。We have。

You have a following sensor A， and for instance。If we want a slice of a。

 if we want everything in column 1， remember。We want everything column one， so we have。This column。

 we have  one，4， and we get and we get a vector now。Con say is the element 14， right。嗯。And again。

 if you want to index actual value。1，0， so value 3。 So the element at 10 is value 。Okay。

 so let's imagine。So， supposing we had a。Matrix A， A。That is some size。

Could anyone tell me the value， the index of the value 78。This is an alertness chat。

I'm going to write this。Yeah， oh， I written read it。 Okay。

 I learned in this chat to see if you guys are still with me。So I'm not telling you， well。

 I could tell you， what， what would you do if you want the actual。

 is there any more information you would like。Yeah。0，2，2。 Oh， let's see。0。Oh， we know it's 0，0，0。2。

Qiu。Yeah。How did you know？Yeah。Yeah。Yep， you got to， you're right on the money。What did I do。Oh。

 no parentheses。I always have， I was coding in another thing， okay， anyway。

It's so hard to keep syntaxes straight， by the way， if you guys do a lot of different synaxes。

 there's a website called Rosetta code， I don't know if any of you use it。

's pretty it basically has a lot of basic programs that are in every conceivable programming language that you could imagine like the Rosetta stone it helps you translate between different programming language。

I highly recommend it， it helps you figure out things like this， thank you。😊，Anyway， but yeah。

 that's， that's exactly it。 I mean， I put this on。 I put this right here because so personally。

 I just hate the way Python prints out prints out matrices。 I know why it does it。

 It prints out matrices in a rehesive fashion。 So it prints out the last。😊。

It prints out the last dimension first， then the second to last dimension and then so on。

But I always like， in my head， I always think， like。X 2。0。Like0 or something like that。

 I always flip their dimensions when I try to look at when I try to look at the print output。

I was thinking that you guys might have the same sort of mental。Mental confusion as me。

 But you don't。 good， good for you。 Yeah， so good。😊，So indexing is the same as， oh， it's right there。

Indexing is the same as nu。Same tensor operations。This is just。Initializing a whole bunch of tensors。

 And then you can multiply two tensors together。And this is。Yeah。

So you start off with tensors that are2 by  three and you multiply them together and you get tensors that are2 by 3。

 So what is this， This is a elements wise multi。嗯。Of course， if you want a difference multiplication。

 if you want the true matrix multiplication， instead of mall， you do matrix mallpl。

 or there's a special symbol， the little at symbol you can use to get a matrix multiplication。So。

 for instance，2 by 3 multiply by。3 by two gives you a3 by three array。 That makes sense， right。

YeahSo exact almost same exact idea as with NP， same it's a very similar syntax。

transpose is also very similar if you have a original tensor， 2 by3 tensor。

 you could say transpose that T， and you get a3 by t tensor。Or。This is a shorthand for transpose。

 We're going to come back to this guy later。 You could specifically specify the dimensions you would like to transpose also。

So since we are only two dimensions here， you specify dimension 0 and dimension 1， flip it。

 you get a transpose。Right， makes sense。All right。你要嘛。All right， so。Oh。Why is there。

 Why is there a dim 0 and dim 1 option in tensor transpose。And tensor transfer， yeah。

What do you guys think？Yeah。Yeah， yeah。 if you have， you can have very large tensors。

 So like let's imagine， for instance。嗯。A tensor that is three dimensions。Is this three dimensions？

 Yes， okay，2，3，4， so。H on， Oh yeah。 Oh， the shape。 Yeah，2，3，4。 So if you have a tensor of size 2，3。

4 and something of that， something that looks like that。

 maybe you want to transpose it along a different dimension。So， let's say we want to。

Change x to B a matrix of size instead of 2，3，4，4，3，2。 How do we transpose it。Mhm。

I think I gave away the answer， but well， how should we set dim zero on dim1？

I meant to clear that output， damn， okay。Any ideas？Actually， was let's go in here？

If I want to transpose this vector right here。It's right now a size 2，3，4 array。

 but now I want to transpose it and make it a size。2，3。I want to make it a size 432 array。

 what should I do？How should I set dim 0 and dim1。Yeah， exactly。Oops。So。So if we wanted to。

 for instance， transferse this to be 4，3，2， we could just set dim 0，0 and dim 1，2。

 and then it should give us。Something that goes from this。To this。Right， and that makes sense。

Because sorry， I just got to make sure my computer isn't done。

And that makes sense because right here， the pie torch is telling us。

 is telling us that the transpose of。X of x。On dimension 0 and 2， we give you a new vector。 That's 4。

3，2。 But it would also tell you that if the last dimension is of index 1。Then you get all once。

 And that is what we see if we actually play around with the object physically。So， good。Okay， good。

 So， and so major thing here is that when you， when you do a transpose， you just basically。

Flipping two dimensions。 Okay， so if you're transposing a matrix。Of if you're transposing a 2D array。

 you know which may you know which dimensions are you're flipping， right。

 X goes to Y and Y goes to 0，0 goes to 1 and1 goes to 0。

If you're flipping a more than one dimensional array， you just set the dimensions you want to flip。

 For instance， we wanted to go from 2，3，4 to 4，3，2。 So we got to flip dimension 0 with dimension2。

And it works in reverse too。We do this。You get exactly the same Valley。Does that make sense。

 So all the transpose is you're just changing two dimension indices。嗯。What if we do this shorthand。

 X of T。It flips。0 and 2。Now。Is that correct？It does exactly what we wanted to do， previously。

Like this。Here。Does exactly this。 We're just flipping the the first and last dimension。

Is that what transpose is， Like， is that， mean， it's not what all transposes are right。

 because we could literally flip， we could set it So it flips to 0 the first and second dimension or whatever。

But。In theory， why is it doing that。Any ideas？It is a default behavior。

 And the reason I'm bringing this up is that it is a default behavior。

 but it's not really a correct behavior。This is just one of those things。

 It's a deprecated function that's eventually gonna leave pie torch。

 But I just wanted to bring this up because there are a lot of these functions of pie torch。

 They get deprecated。 U versions come out， and they just have some， some weird behavior。

 They just some weird behavior that you don't necessarily expect。 And so。

My main thing I want to tell you， if you get some behavior you don't expect go to the documentation for the love of God。

 read the manual okay and this is my this is just a sort of way to sort of demonstrate that for you X dots t doesn't mean anything in more than two dimensions It's literally in in older documentation they have they literally say only use this function in two dimensions。

 So in any more than two dimensions， it doesn't mean anything it's just going to do some random craft so。

It's on you to sort of make sure that whatever it does， it makes sense。Makes sense。All right。U。

All right， so same as same as nu pie， you got a bunch of element wise。Operations， so cosine， signine。

 exponential log。 These are all element wise operations。I mean， that makes sense， right。

 there are some of the some some some of these element wise operations does have some。

Different meaning in some parts of mathematics。 But for the most part， I mean， what you。

 what is the cosine of an entire matrix， I mean， there's really only one reasonable interpretation。

 which is cosine of each element， right。嗯。There are a whole bunch of in place operations for。

For for pie torch to make things easier。 This is mostly operations that get。

Used frequently building in deep nets。 So copy， transpose， exponential， those sorts of things。

 If you don't want to create an entirely new sensoror， you just want to change the tensor。

 that's right there。You basically those in place operations are denoted with the underscore。

 the underscore means in place。U。Okay， so。So one thing。

 there's a reason I started this lecture by first loading a nuumpy and then loading the torch Iiv。

 It's because nuumpy and torch are basically meant for each other。

 there's a lot of interaction with the nuy array。 The tensor is effectively a extension of nuumpy。So。

 for instance。We could convert from a torch array to a numpy array。

 We could convert from a nuumpy array to a torch array That all makes sense。 to a tensor， sorry。

But one interesting thing is that。The nupy array changes will then be reflected in the tensor。 So。

 for instance， if we add one。To all the elements in the nuy array。

 Then if we go to print out the tor array。Then。One has been added to all those elements。

We didn't add anything to theil。 We didn't add anything to the tensor。

 We didn't do anything to the tensor。 Besidess， previously， say， tensor equals from nu N。But。

We added one to all the elements in nuy， and then somehow it gets reflected into the tensor。Why。

Because both of these things。Points to the same contiguous block in memory。Okay， so this is this is。

This is very different than other， like than Python lists， for instance。

 that you might be used to when you convert from a。

 when you convert from a when you convert from a nupy array to a torture array。

You are literally tell you， all you're doing is saying whatever the block of memory that the nuump is pointing to。

 you take a new torch rapper。In that torch wrappper， you point it also to that nupy right。

 You put it， it also to that block of memory。So。So this is what we call a view。

 This is different than creating a new object。 This is creating a new view of object。So。

 let's talk about what。view is。Let's say， we want to。Access a part of a tensor。

 or we want to permute rows or columns or whatever。The idea here。

 the idea that deep learning scientists ask themselves is or nuy array when they first built nuy。

 The idea is， do we really need to allocate a new piece of memory every time we want to create a new view of a chunk of memory。

Right， do we really， we have a whole big block of memory。 and then。Let's say。

 let's say it's just a million like a million images， right？

 And we want some of those images to go to machine A and some of those machine images to go to machine B。

 I mean， it is really the best thing we could do to basically copy half the data to one object。

 copy another， half the data to another object and all of that。😊。

These copy operations take a long time， and they're memory intensive。

For those of you that have learned that learned that learned coding through Python。

 Python abstracts away a lot of the memory Python。Python abstracts away most of the memory。

 the memory allocation part of coding， but it becomes important。Right， it becomes important。

 which is why C is pretty much half memory allocation。 So over here， we're trying to save memory。

We're trying to save memory， and we're saving memory by simply saying， okay。

 when we want to view a piece of data in a new way， we don't necessarily need to copy the data。

We just keep the data where it is。And then instead of copying it， we' just have a different wrapper。

 And then， instead of， for instance， saying this data represents a。A bunchun of floats。

 We'll just say this data represents a bunch of integers。 Let'll just cast it。

 You don't really need to change the data。 The data is gonna stay the same。

 We're just gonna have a new wrapper that instead of saying the data type is type flow。

 We'll just have the wrappper say the data type is type integer。

And the computer will figure out how to interpret the data after fact。So for instance。

Let's say we want to change the dimensions of a tensor。We have a。We have a tensor A。

 That's a 4 by 4 matrix from 0 to 15。 Yeah，16 elements。 that makes sense。

 And now we want a new matrix that。Is a 2 by 8 matrix。

 So we have the same number of elements in the array。 We're just changing the shape of the。

 we're just changing the shape of the tensor now。Is there anything in the actual data that is different between these two？

Not really， right？These two are effectively the same thing。 All we're doing。Is。

Let's look at how much memory they both consume。And if you do， the sort of system get size of。

By the way， this is a very useful function， remember to assists library。嗯。

If we're doing this system gets sized off， we see， okay， both of these are the same size， 88 bytes。

 right？Which makes sense， right， They both have the same number of elements。Now on， there you go。

 that makes sense。 Now， let's say we have a new array。C。And this C is an array of size 100 and 100。

 and we get the size of C。It saysys the size of C is 100。Now something's wrong。

How the hell is the size of C that's 100 by 100， the same as the size of A and B。

 which both have only 16 elements as well。And it's because。No， that impose me more now。

And it's because the data inside the tensor is a separate thing than the tensor itself。

The tensor itself， the tensor object， is simply a bunch of attributes。It is。The data type。

 it is the dimensions。 It is the strides that we'll talk about in a little bit。

 And it is a data pointer。 It is a single pointer to a contiguous block of memory。

And so that single pointer has the same size。 It's， it's， its size like8，8，8 by， right。

 if it's a 64 B machine。So。So that， so that so that pointer has the same size。

 But the data that that thing points to， that's not the same size。 And。

 and so if you want to know how big that data is， you have to know how many elements are represented by the tensor and how how big is each element size。

And those two think together will give you the size of the data that this sensor represents。

But it's not the tensor itself。 The tensor itself is just allocating memory somewhere in the system and then keeping track of this memory is an in。

 This memory it represents represents something that is 2 by 3 by 4。

 This memory This memory is indexed this one。😊，Alright， that's all tensors are doing。

 And that's the same idea behind behind nuy， right， This isn't a new concept。

 literally Numpy has been doing this。 Literally， everyone that has you C has been doing this forever。

Right you have， if you want to represent something complex， you need to allocate memory。

 you need to store a bunch of attributes of that memory， and then you need。

 and then you put basically a whole bunch of helper functions that manipulate that memory based on the attributes that you've stored。

But。The important thing here to remember is that the actual tensor object is not the memory itself。

Okay， the actual tensor object is just a list of attributes。And that's why when you say cis size of。

 it tells you the size of the tensor object is 88 bytes because。There's some。

 that's how many bytes you need to store all those attributes。 It actually used to be 80。

 I don't know where the X8 bytes came from。 but I think in slightly like two or three months ago。

 it was 80。 anyway， that's not that important。Okay， makes sense。Oops。

 so one way to check if the two tensors share。If two tenors share the same data is simply to check if their data pointers are equal。

And if their data pointers are equal， as in A and B。

Then we know that then we can say that they do share the same storage。

If their data pointers are not equal as an A and C。

 then we know that they don't share the same storage。Makes sense。U。O。Is that horse dead？

You guys think okay， that's okay。Just one more beating。So。It's not。

 It's not totally easy to know when a new view is created and when a new copy is created of a tensor in by default。

Unless you unless you really force it， unless it really has to Pytor tries to create a new view instead of a new tensor。

 and that's because deep deep nets are memory intensive。 you want to save memory wherever possible。

 So if the user if you don't specify oh， this needs to be a new copy of the data。

 then of course Pytorch is going say let's save some memory。

 let's just create a new view So if you could create a new view where it reshapes of tensor。

 which extracts a subset of the tensor， which transpose as the tensor permutees squeezes like it changes the number of dimensions whatsoever。

 that's all the same。 But there are times when you want to actually separate the data right So in those times you have to pretty much be explicit and say。

 clone， you would have to say a equals the tensor clone or you would have to detach。

 create a create a new tensor detach from the computational graph will go into computational graph in a moment。

 sorry for。Oh， not in a moment in next next week。 or we copy or we copy the data from the from the CPU to the GP。

 So notice that it creates a copy pretty much when it has no choice。

 It creates a copy when you move the data from the CPU to GPU because like you can't do anything else。

 right， the GPU can't access CPU data and vice versa。And so。Makes sense。Okay。

So along with that same data。 So just thinking about how。Along the same line point。

 think about how view works。How we reshape the tensor。Again， this is a， this is a nu concept。

 I don't know if。I don't know if it's implemented exactly the same way in a nuy。

 but this is a very but this is a nu concept where we describe the tensor and how to access the data in terms of strides。

 okay so。Let's say。There we go。So we said that a tensor has many properties。

 This is the block of data represents。 And so the tensor attribute will store attributes such as sizes。

 such as types， such as where the actual tensor is CPU or GPU such as the layout And the layout。

 at least for our case， is almost always strided。 So what does it mean to be a stride。

 a stride is simply how we access。EHow， how many memory。

 how many memory places we need to jump for each index position。Okay， so let's off。

 let's look at an example。Right here。There we go。So we have this logical interpretation of tensor as 0。

0 is 1，0，12，1，0，3， 1，1，4。 and we we know it maps to a particular block of memory。

 a continuous block of memory and in all memory is just。A long vector， right。

 So we know that days  four values map to this computer conuous block of memory。

 So we know the data pointer points to。0 x 1，0。Okay， but。How do we know that。

If we want to access two， we got to jump up one memory space but if we want to access if we want to access 0。

1， we got to jump up one memory space。 but if we want to access 10。

 we got to jump up two memory spaces。How do we do that， The idea is strides In strides。

 we simply keep the number of memory spaces that we need to jump in order to for every。Every。

Digit every， every increment of a particular index blade index space。 So in the case of。So。

 in the case of。The element add index 10。We know the stride， oh， I reverse indices。 O oh well。

 you guys are with me。We know that in the case of the index at 10。

 the stride is 2 and we know the stride at the zero dimension is 2。 so we know we jump up two spaces。

And we know the stride at the second dimension is one， so we jump up one space。

And when we multiply that by the data type size and then we when we add that to the coiner。

 So we gets something along the lines of。So we get what were that memory value is。So。

By manipulating these strides。So when we change the actual dimensional layout。

 if we transpose this matrix， all we need to do is say stride is equal to 1，2。

And the math will work out that way。So we don't really need to do anything special。

 We don't really need to manipulate the memory。 We We don't need to manipulate the memory。

 We just need to manipulate the indexing scheme。Makes sense。Kind of a neat little， simple。

 simple optimization。嗯。So we could con concatenate tensors。 I mean， these are all other。

 other operations that you guys probably will figure out on your own。 But， you know。

 I'm adding them into the notebook for the sake of。Completeness， we could concatenate tensors。

 So if we have a tensor of size 2，3 and when we concatenate it on top of each other at dimension 0。

 we gets a tensor of size 6，3。 So we literally。Place it on top of each other。

We could also concatenate across this second dimension。We stack it。I can't grow。

So we stack it across the second dimension。 So instead of the second dimension having size。3。

 it now has size 9。You know，3。The tensor is stacked three times across the second bench。

I think that's reasonable。嗯。Oh， good alertness。 Do A And B share the same storage。

 What do you guys think。After we just talked about strides and how tensors operate intuition。

 do you think A and B， So B is literally this concatenation， the concatenation of three of these。

Do you think they share the same storage？Would you be able to implement something that keeps in the same storage。

Yeah。Yeah。So basically， Kacannet would just like expand the storage。

 maybe like add on to the end of it。 That would be a great。 that would be a great thing to do。

 And actually， you're not completely wrong。 So， so it's a bit of a trick question。 Yes and no。

 So there are advanced tensors that so。😊，The standard answer is that， no。

 they don't share the same same storage。 So we could check that just with a bit of code。

 They don't share same storage because as you， as you pointed out， it's two different size memories。

 right， So two different size memories。 The original a has。6，6， what，6 floats，6 float size memory。

 the now B has。18 size，18 float size memory， so。You cant。

 you can't shove 18 elements into into six phases， right。

 So you would need to do some memory reallocation。 And basically。

 if you need to do some memory reallocation， you pretty much have to do it completely。

 except for there are some advanced techniques which allow there are some tensors there are some noncontiguous tensors that I think are in beta that you wouldn't necessarily need to do reallocation。

 but the baseline model， tensors need to have contiguous data。

 So you would have to reallocate So it would not share the same。 It would not share the same be。

 But again， there are there are people that think just like you that are like maybe we could optimize this a bit more add a bit more advanced feature。

 So a a bit of both。 Yeah， but again， so again， this was just to say be careful between views and new tensors and basically this comes down to intuition when determining which which which you get versus view or new tensor。

😊，You could stack tensors along a new dimension。I think all that makes sense。

 You could add dimensions。 So squeeze and unsqueeze， I think our nuy。A nu arrays。 And， of course。

 you could convert tensors from one data type to another。

 So this becomes incredibly important if you're， if you're， if you're struggling for space。

 if your model won't fit on your GPU， this is the first thing you try， everything becomes an in 16。

 Who cares so。So， yeah。It's mostly to save space。 Okay， so that's it for today's lecture。 Wow。

 that worked out well。 So that's it for today's lecture。

 Next time we'll discuss storage in the existing data types and functions。 Any。

 Any last minute questions。😊，All right， have a good day guys， stay warm。



![](img/ffb70a26d9a8a82306786af243ee9c4e_9.png)

![](img/ffb70a26d9a8a82306786af243ee9c4e_10.png)