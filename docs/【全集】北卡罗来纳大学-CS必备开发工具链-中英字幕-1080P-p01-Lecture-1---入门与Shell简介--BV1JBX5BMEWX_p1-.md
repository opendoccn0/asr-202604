# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p01-Lecture-1---入门与Shell简介--BV1JBX5BMEWX_p1-

Hello friends Aja here and welcome to the first lecture recording for CO290 essential tools for computer science Before we jump in this is a quick disclaimer you may notice that the video quality is a little bit dark and the auto quality is slightly worse than the quality in some of my other videos and we do apologize for that unfortunately because we are delivering the lectures in person we have to use the technology that is provided to us in these rooms however we're going to work to try and improve these in future videos and of course in addition if you'd like to follow along let's hear not a student at UNC and would like to follow along with these lectures and with the course a reminder that in the description below will be a link to the course website so feel free to find out more information about the course assignments etc on the website so without further ado let's get started。

😊，All right。I'm glad to hear everybody meeting somebody there are more opportunities for this not only today but throughout the semester I'm going to be very brief here。

 I'm Chris Jordan and you'll see my name on the course listing that's just for a technicality of how courses have to be listed at UNC this is a special course that is actually being talked。

By the two gentlemen you see here at Jake Dcha and NoA Seth。

 who are all SARS in the CS community have served and worked with multiple classes as TAs and have been working to develop this course material with very modest。

 if not minimal oversight from me， but we've been collaborating and they've got a really exciting semester for you all I think。

Awesome to see undergraduates teaching undergraduates and leading a course like this as a senior sort of capstones style project。

 and let's give a warm welcome to your two lead instructors this semester。All right， hello everyone。

 welcome to Comp 290Essential Tools for Computer Science。

 we are very excited to have you all also hello on the video if you're watching the lecture recording after the fact。

 as we'll be talking about all of the lecture recordings will be available on our website so you don't feel that if if the slides are going by or something as we're talking and you miss something you will be able to access all of that online。

😊，But first off to introduce ourselves I'll get started so my name is Ajay I am a senior here at UNC and I major in computer science and a minor in data science some of the things I'm involved with here in the department I'm the LTA for comp 423。

 our foundations of Soware engineering class hopefully look forward to seeing you all there in a few future semesters。

 I also work as a developer for the CSX and hopefully you all will get to see that and use the CS Expience labs over the next few semesters。

 there'll be a lot of events as well that we'll be talking about in class thatll hopefully bring you all in and get to become more involved with the CS community。

Hi everyone， I'm NoAA， also former UTA for a few classes here。

 but Jane and I actually met when he taed 423 for me， so it' was cool。

 you'll see I don't know if any of you guys just used traililhead in 110 last semester potentially if anybody did can you raise your hand。

Okay， I see a few hands cool Okay， so I made that with Chris。

 I guess that's my claim to fame and also if you ever have docker issues。

 I guess I'm go to good for that。All right， so a little bit of an introduction as to where we are。

 along with some of the other computer science courses， just to kind of get a show of hands。

 how many people are currently enrolled in 210， come 210， great。

 how many of you are in 110 right now？Perfect， anyone in three in 211。Nice， all right。

 good to see you all here， I apologize because I know that the course the course time slot conflicted with 301 was unfortunate。

 that's the only time that we got， but it's great to see you all so as you can see this is the introductory computer science sequence as you all as you all progress through the major you'll get familiar with a lot of these courses and their course codes most of you are in either 110 or 210 right now which are introductory courses pre computer science of official major which you get admitted and Com 290 fits in kind of in this introductory introductory realm so whether you are a student past the introductory course Com 110 or if you are currently in it。

 this courses for you and we'll be teaching you a lot of tools that will hopefully help you all not only in your classes like 110 and 210 but also throughout your entire CS major career and hopefully in any job that you're working on as well。

So the first thing and Chris kind of already talked about this a little bit。

 one thing which you'll begin to realize as we move through this course is that this course is primarily more participation focusedcus and really getting you all engaged talking with others and kind of being an active learner in the content that we're talking about。

 we understand this is a onecr course so we don't want to overload you with a bunch of information we want you to kind of have to be a bit more relaxed and easy if you all to be an active participant in learning and you'll also find that as you're working in other courses as well as if you're working in a job in software engineering or something else。

 software engineering is of course a team sport you're going to be working with a lot of people and so I know that as computer science majors it's kind of the stereotype maybe be that everyone's like head down on their computers and in the basement of the building not talking to each other。

 but that is not how it is in the real world and so hopefully through this course you'll be able to kind of break the ice。

A bit and once you move to your upper classes you'll feel more willing to be a team player and to participate so to get started。

 we're going to just give you all time to introduce yourself to others I understand that you know there fun crazy icebreak questions can be a bit nerve wracking so if you join the course in the last few days and maybe here yesterday or Monday you got a link to an intro survey and this was one of the questions there so you already have a bit of time or you already had a bit of time to think about this so to the people next to you introduced yourself name major year why you're interested in computer science we'll do this around three minutes and then we'll all circle back。

Let see if we can bring it in here a little bit。Heard a lot of good conversation there so that was great。

 Also one thing that we want to highlight with the participation aspect of this course is also like it's not a big part of what's grade。

 but come talk to us about what you're interested in too know we're also doing our own project as well we're here you know to teach you too but also we're interested in what you're doing so you'll see a project is a big component of this course later on we'll get into that but you know it's very much a twoway street so I think also building off that feel free to call meOAA don't call me professor anything please yeah。

😊，Yes， so one of the other things that if you saw the announcements on canvas yes on Can in your email。

 you may have had a link to for an intro survey and this is really helpful for us because we get to see who is in our class what you're all interested in one of the questions that we asked was what are some of the goals that you had coming into this course and some of the things you wanted to learn so we took some of the common elements and created a little word cloud here so you can kind of see what people are interested in a lot of people just excited which is the spirit we're excited to hear it completing side projects that of course is a big component of the class that we have been talking about other tools such as Git and GiHub web development career path is also something that we would like to kind of introduce and talk about because that's often something that isn't really part of the main curriculum and so you will notice that we are going to focus on a lot of these things in the class and there are also other things which we may not get to however。

I'll be talking about the final project in a bit， but the final project will also give you the ability to explore some of these other things。

 even if it is not something that we lecture on， so we're trying to incorporate all of your feedback and all of your data into making this course I guess as exciting to as many people as we can。

😡，Yeah。Okay so yeah， here's some course goals that we have here。 like Jay said。

 we really want to get projects are gonna be a big part and sort of filling in the cracks that perhaps the normal CS curriculum won't always cover in other classes So some of that's gonna be essential software engineering tools like Github maybe other cloud stuff effective strategies for self-lear and that goes really well with creating software side projects because fundamentally you're gonna to have to learn how to sort of do a lot of stuff on your own that's a lot of what CS is so really being able to selfmotivate there and figure out I know one of the biggest things when I started was just not knowing like how to start something I had an idea for a project I thought this would be cool but getting started is really difficult So hopefully we can help you guys get over that home to a point that you're proficient enough to really dive into whatever you want to tackle that。

And yeah， just on the whole as well， greater exposure in the UNC compite community there's a lot of wonderful resources here。

 I know I didn't even know about some of them until like you know I was a few years in so hopefully getting you guys started early and getting you access to everything we have to offer。

All right， so here we don't really have an official schedule posted yet and probably one will come soon because we're still trying to tweak a few things to incorporate the feedback that you all gave however this is a lot of the content in terms of lecture that we'll be delivering and talking about and some of the projects and assignments you'll be working on will also be related to these things we're going to be starting off with talking about something called the command line in the shell and if you have no idea what that is don't worry you will hopefully have a bit of an understanding by the end of today we'll be talking a little bit about how to use programming in this case we'll use the Python language if you're in 110 right now you're probably just getting started with that and how we can control the computer and work with our hardware using these programming languages。

There's some other tools such as Docker， which is NOAA's expertise in claim to fame this is something which is really useful when you're trying to make side projects and being able to share them with others。

 put them on the Internet Docker is a very integral part to that get in GitHub as you may have heard in1 if it's kind of part of the assignments there this is really how you can keep track of your code and how you're able to collaborate with others in a team setting and share and share your code GitHub is a big thing even if you are a new CS major。

 you probably have heard of GitHub in some capacity and GitHub is a great place to share your code and to build a portfolio and so we're going be talking about that and one of the things that we'll be doing this classes you all will be working on building a portfolio and it will be something that you will hopefully have as a tangible thing at the end of the course which we will be excited to share and then there's some other things here that I listed I don't want to get two into the weeds on these things because we will be talking。

And explaining it， I don't want to lose you here， but if you have seen some of these terminologies before。

 then we will be covering this in our lectures。😡，Now Noah mentioned a final project and that is a decent component of this class。

 of course this is a one-crit class so we can't really give you know we only have a lecture once a week and you have an entire week to work on various things but throughout the entire semester when you be building up to this the final project is basically you will be developing an action plan for creating some sort of side project of your choice so whether that be an app。

 whether that be some AIPed website whatever and you will begin to learn how to research these different fields and how to kind of gain a understanding of the tools that you need what resources are available for you to learn those things where you can get started all of that and you'll also by the end of the course have a timeline to be able to follow actually when you're done with the course and hopefully work on this project so that is a tangible thing you'll have at the end of the class that you all will be able to have。

Another thing， as you can see here， I mentioned that once you're working on this project。

 you can also display it on your GitHub profile and your resume。

 personal portfolio so it'll be a great thing to show off。

Another key thing is as you may have heard throughout you there's so many programming languages out there。

 there's so many things you can do as you saw in the intro survey。

 there's that section where you said what are the things you're interested in and there's this long list right mobile web。

 AI stuff， cybersecurity theory there's so many things and with all of those things you may have different programming languages that you have to use different technologies etc and so one of the pieces of this final project is actually diving in in the language of your choice so you actually have you have the chance to really choose something that you are interested in and to be able to get your feet wet and actually begin to learn about it and that is something that we really wanted to add to this course because most of the time especially through the introductory sequence there's a lot of assignments that are given to you you may not necessarily you may just be finishing them to finish them you might not actually be interested。

Here is really if you get the chance to choose what you're interested in learning。

 not only will it increase your chances of actually getting started with your side project idea after the class。

 but it should also help you to remain engaged and to remain interested in the things you are learning。

😡，Here are a few。 this is a preview and we'll be updating this throughout。

 but we've already kind of started developing some of these and compiling resources。

 so some of the things you may be interested in in your final project would be iOSos development。

 Android development， web development， data science and AI I think on the form AI and machine learning project with something that a lot of people are interested in so you may have the chance to explore that as well as something which our department and in general computer science。

 is usually reserved to elective classes， which is game development So if you're interested in potentially making a game you will be able to do that here Now if you have another idea outside of this list。

 we will also work with you So if you contact us about an idea you have I no and I will take the time we will find the resources for you and create a custom plan so we really want you to feel like excited to kind of get started and have that self initiative。

したい？Yeah， okay， so this is just a little bit of logistics here。 But the course website。

 hopefully you guys saw this on the Canva announcement。

 that's where all of our lectures after they're done。

 all the information from the course is gonna go grade scope。

 I'm sure you guys hopefully use this already that's where your assignments will be at the moment the full assignment is on grade scope。

 So you'll see there's a participation for today， which don't worry about that right now。

 and there's also an assignment that will open up later。 those will all be the grade scope。

 So'll be your single place to and canvas for general Can especially grades and announcements。

 So make sure you have those on Yes， and I also tried syncing the gradecope this morning。

 So if you join the class before this morning at 10 AM。 hopefully will be in the gradecope。

 if you're not in the gradecope do not worry， I can add you in manually just come and see us afterwards and will be able to help you。

So I want to real quick tour the website a little bit， so this is the link。

 if you have your computers you probably do feel free to type this in and we can kind of explore this together。

 I'll pull it up here， it's just comp 290-24f。github。o。😡，You should see a website like this。

 I will go back so that you can see the link。All right。

 hass everyone everyone on on the site Any issues great all right so this is the website here。

 this is the homepage iss just some information about the class but the main two tabs that you will be probably the most interested in are these two lecture and syllabus so I'm going to get started here because this is the simplest this is the lecture page and so willll happen is every week there'll be a new block that that is added here and so this will include a synopsis of what we talk about kind of a summary there will be lecture slides that are posted the video is going to be posted as well now because there's some video editing that I have to do for this it'll probably be posted on Thursday and won't be posted right after class because I have to combine the different video sources and all of that so but since we only meet once a week it hopefully won't be it won't be too bad In addition any assignments that we have and will be talking about this in the。

😊，In the syllabus section and also extracurricular thing。

 so there's also many different events that are happening on campus that are geared specifically to you all as like introductory CS students and we really want to highlight this so that you have the chance to get involved with the CS community I will be updating this because I think the name is not CS Club showcase anymore I think it's like hello hello CS or something but we'll update that and any extra resources again。

 with the extra resources section you don't that's not do but it's just helpful if you're interested in learning more about something。

Sorry one fine point the assignments So anything you have to submit will be to great we'll see there's some other readings in here so actually yeah check this first but it don't like for the reading there's no right because it's on great and for some of the and we'll be talking about some syllabus too we understand again this is a one credit class you have many others one of the questions on the introform is how many credit hours are you in and theres some of you who are in 17 or 18 hours so we understand that you know a lot of reading like chapters of reading isn't something that even if we assigned it's not something that you' are likely to be too excited about so we really want these readings if we have them to be abbreviated or we' gonna to have short videos the idea of these is simply that before you come to lecture there's kind of even playing field amongst everybody there's everyone has kind of had the same introduction to the topic and so you know just look out for this and there will be announcements as well when things are important and things are due etc。

The first reading is written by our very own Chris Jordan in the back， so yes。All right。

 so for the syllabus we'll briefly go through this because you have the chance to read through this on your own there's some information here one thing I will highlight office hours right now are by appointment there isn't a specific time that we have set for them so if you're interested in meeting with us feel free to shoot us an email and'd be happy to meet with you when we are free I personally am well am as well is also free right after this class for like at least 3040 minutes so if you're interested in stopping by feel free to do so'd love to talk to you all。

One thing here kind of important the attendance policy so we are meeting in person every Wednesday。

 we only have 15 meetings so this is one out of 15 times we'll see each other throughout the semester and because we only meet once a week showing up here is important and every meeting we try to make it count as much as possible so attendance is required of course things come up and there's a policy here so。

If there's some issue， you're free to not attend one without any notification at all with us。

 if there's something that goes wrong， for example。

 if you're sick or whatever we're understanding we're not going to penalize you for things that are legitimate concerns。

 feel free to just email us before and we can help sort that out。😡，Grading grading scale。

 this is just the standard UNC grading scale， you know it shouldn't be too bad and also a breakdown of participation assignments and final project now as Noah mentioned。

 which I think is important every time in most classes that teachers go over the grading scale and great breakdown feel probably a little bit。

 you start to feel a bit stressed， do not worry again。

 if you make a good effort in the things that you're submitting you're going to do fine so there's nothing really to worry about。

 we're not here to we're not here to to make you too stressed out about this stuff right it's just keeping you account on all that we're not here to fail。

😊，Yeah， unless you unless you don't show up at all then you know but I think we'll contact you if that happens so it should be fine again。

 you can read through some of this just attending lecture is 20 out of the 30% in participation sorry 20% of the 100 you know two thirdds of the participation and participation in lectures and other thing so just talking to each other you know don't I don't know what people what people are doing but if you're on like TikTook or you know doing something in the back not paying attention or being distracting to others that may be the only case where。

knowThere could be something there， but again， we'd probably reach out to you if it was a problem。

Final project details for this will come out in due time， so don't worry about this again。

 all of this will be explained in much more detail later。

We are required to meet in person by UNC policy for final exams。

 we do not have a final exam and of course there are no quizzes。

 no tests in this class at the one creditedit class。

 so we will be meeting unfortunately and again I'm very sorry it's Friday at 8am。

 we apologize for that nothing we can do but it should be a pretty low stakes presentation and just kind of celebrating the work that you have been doing so I wouldn't worry too much about that。

And so that's it for the syllabus， again you can access this on the course website and it's on the homepage in Canvas if you need to look over it again。

quick shout out to Aj for making that so I think it looks a lot better than some of the other I had courses before。

 no comment。All right。So cool yeah， yeah， okay， so we'll hop into it。

I guess we'll start with basics in the shell today。 I first want to start off with a quick little。

 I guess， to frame it。 Who heres you heard of Xerox， the company Xerox。

Anyway can anyone just shout out what you know them for？axFaxing anyone yeah printers faxing。

 that's what most people know them for。 back in the day they were a really big player in the computer industry and there's a bit of a story with them that goes like when Apple was first coming out Steve Jobs。

 this was before that you could even buy their stock and Xeroxwa to invest them early so they invited Steve Jobs over to their campus and they said。

 oh come take a look what we're doing and so it goes there and the story goes。

 they're showing him around he's not interested， they show him a prototype computer and he gets hooked and the reason is that it's fundamentally different from how anybody's you know used a personal computer before there's a mouse for one there's a graphical user interface like everything you've come to know on your computer was sort of for the first time in this one and。

I think one really important part of that story is that's actually not true。

 but it is an interesting story because it illustrates。

 I think the reason it's gained so much popularity is because the way we interact with our computers is sort of it is very fundamental。

 We use these sort of graphic systems every day without thinking about it， but before that。

There was just a text based thing before that， the reason it was so fun fundamental is because there was no graphics。

 There was no thing like that。 There was only。Sorry。

 something like this where how many of you guys have been in your terminal already。

 hopefully a fair number of you。 I see some people with no hands up。 That's fine。😊。

But this is what it used to be when you interacted with the computer there was just a sort of textbased interface and you you could write some things in and you get something out when you send it and this can be a little scary at first because we're really used to you being able to have some sort of visual indicator of what we're doing but here it's all just textspace and we're going to get into this we're going to show you some interesting commands here and how to use it effectively。

 but the one thing that I really want you to think about is that with a lot of what we're about to show you there is sort of a one to one correlation with what you can do graphically so if you think about on your computer what do we use it for a lot of times moving files copying files around sending stuff deleting files files are really good and you you have a file explore a computer we could do all of that and so you know when you move copy stuff under the hood there is basically an equivalent command that can be run from the command line here So I found that when I first start learning the terminal。

What really helped me get comfortable was every single command I thought okay so what's sort of the analog in what I do graphically with my computer so that's something I hope you guys keep in mind here as we go through the motions and think and I'll try and mention it when I can of like okay so here it is in text。

 what's the graphical equivalent and then hopefully through that process you can get more comfortable with what's really going on here。

嗯，那 yes。やしみ？No worries something， something happened here。



![](img/92ba57c06946a732ad67da3dcc809404_1.png)

So many windows， probably， that's all right， all good。



![](img/92ba57c06946a732ad67da3dcc809404_3.png)

There we go。Okay， so you'll see it's called the Shell sometimes commandline interface terminal is another name for it。

 you'll see it's called Ter on Mac Power Shell on Windows。

 but it's the same thing well theyre not the same thing。

 but you just come and you enter text and it's a way to interact with your computer on a textual level before we before you move on to the next thing I also want to make sure that you will have access to this on your computer so please try if you're on Mac。

 you can go into your applications folder and look for the app on terminal another thing on Mac is if you can you can use the spotlight search feature by pressing the command spacebar which open a search and you can just type in terminal and press enter and it should open the app so if you're on Mac try and open and make sure you have the terminal and on Windows try and open power She。



![](img/92ba57c06946a732ad67da3dcc809404_5.png)

![](img/92ba57c06946a732ad67da3dcc809404_6.png)

Perfect， okay， cool。 So yeah， so。This is。So in your terminal。

 you're gonna to see basically when we want to enter commands。

 everything is going start off with a program name。 And so if you've gone through 110。

 you might have seen this already where you have a program like Python and you pass some stuff to it。

 So the program name is how the terminal knows like just what to run off the bat。

 The very first thing you give it， it's going to look for that program on your computer and it's gonna say。

 okay， where is this， Let me try and find it and let me run it。 And if it's not there， I mean。

 that's that'll be an error'll say you can't find the program。

And you'll see the second part is called arguments。

 anything that follows the program name after space。

And these are basically special bits of data that you want to send to your program and so if we just run Python we're going to get you can try it on your computer if you have a Python installed。

 you'll just like drop into a little interactive shell there and if you need to get out。

 you can hit control to your command on Mac but in this case we want to run Hello do P so we're telling it that here's our program name run that and that data just gets sort of sent to Python when the terminal starts it。

And you'll see there are also these sort of things here denoted with the dash。

 these are called flags， we'll look into those more later。

 but that's how you can sort of tell what bit of data you're sending to the main program。Examp。

All right， and yeah， so here we'll go ahead and do a little lot example here。Cool， thanks to Jay。

 Okay， so here we're gonna see there's a whole bunch of builtin programs that your computer just comes with。

 And the first one we're just gonna do the date off the rip here is date。

 If you just run on your computer， you're gonna see it gives you the date right out your computer。

 So that's a very basic one。 There's another one you might have seen in the screenshot earlier called echocho。

 And you'll notice。 So before I do that， you'll see date， we didn't pass anything along to it。

 we just call date。 and it's a very simple one。 It just returns to what the current date is。

 So let's try something where we can pass something through to it。 there's echo。

 and now let's say hello world。😊，So we do that it just spits out hellello world which makes sense for a program called Echo basically it takes anything that you pass through to it and just writes it right back out to you and this is I would also like to point out here that if you look through the example that was on the slide and me see if I have access to it still you'll see that we have these we have the program name and we have the arguments and so in our example here you'll notice that there are two different versions right we have one where we just wrote the program name is that was it the date program doesn't take in any arguments because it's only one job is to set out the date so that is what we ran and the second one however with echo because E it takes your input like whenever you input into it and sits it right back out to this terminal here we need to provide an input and so we provide the input as a string now if you're in110 there's a chance you may have not gotten got here yet。

we only would have been like the second day of 110 and strings are basically how we represent text in our computer you'll note that know we typed in date and we typed in echo。

 which is just you text and the computer needs to differentiate what is you the name of a program versus what is text that we're trying to input into it because let's say and No you can do this example。

 try typing echo date and see what happens。This will work here if you switch the order and it also will not work。

 yeah， actually this is do like echo， I don't know， let's echo data and something with this。Nice。

 I actually never I was thinking of an example， but it's actually working here was great。

 but basically the idea is that when you are passing something in it if you're working in a programming language。

 this is more clear the shell is a bit smart in how it manages these things because anything that you separate the spaces a new argument and what echo does is pretty much anything that you pass into it this way back out but it's very important and you'll see as we continue on in the future。

 especially when we're working with files and folders because when you're working in folders。

 you may have spaces in the names of your folders or in the names of your files and when you're trying to run commands on a file and it has a space in it。

 the program may take in different arguments or different inputs that are supposed to be in a specific order and so if you don't include quotes on either side。

 the program may not be able to differentiate what is what is。

So you're trying to type in versus what is a program or some other reserved reserve work E。

 it doesn't actually matter， but when you look at some other programs you see an example。

Cool and yeah， what a Jay was saying there's always sort of this concept between the terminal of files and folders wherever you are in the terminal。

 you're always actually in a folder and so that doesn't quite make sense right now but I'll show you what that means if we do PwD this means print working directory and we hit that we see okay we're actually currently in slash user slash a J then home folder and so this location right now it's basically if I went into finder we could see the exact same thing we can actually do that so to make this so finder if you're on internet Explorer I mean not Exp if you're on Windows you will have a file Expr on Mac there's this go and you can press on like home so you can see actually we'll do computer。

And in my computer， you see we have this， let me see， can I make this bigger， there we go？

We have a users folder and when I open users， I have。My folder， my folder and also shared。

 and when you open shared， this is all of the files that are related to my user in the computer and so when you open the terminal automatically it's placing you in this folder so if we run certain commands here and certain programs。

 we may be able to work with the files inside of the folder that we're in and so that's really important。

One thing which I'll actually go a little bit ahead on here is talking a little bit more about this and filepaths So what we talked about currently。

 this Mike is acting sorry is the current working directory right so a working directory is where your terminal currently is in your computer where in the file system it can have hundreds and thousands of folders。

 you could have different users on your computer where is your terminal currently kind of parked and what it allows you to use that is the current working directory and so we use the command or the program here。

 PwD， which is short for print working directory so it just shows your working directory right here。

嗯。This is very this is important terminology and you may see this also in future classes like if they talk about working directory。

 that is where your terminal currently is currently this now a program and you'll see this in both。

You'll see this in both like many tutorials in classes as well as here in the shell。

 there are two different ways that we can denote how file or like how we I guess access or where files are located on your computer if you live in a house or in an apartment or something this way if youve been something that you have to fill out to get your one card at UNC。

 you have to put a some sort of shipping address or some sort of address that you live in and so you have usually a house number you have or a apartment number。

 you have a road， you have a city state， whatever that's like a normal address that you all are used to well files on your computer also have have something similar and a address we call it a path right and so a path basically defines where in the computer a file is located just like how an address might indicate where you live in the world is very similar idea here。

AndThere are two different ways that we can represent these things。

 One is with what we call an absolute path。 So this is the entire long form of the of the address。

 basically of or the location of a file starting all the way at the front all the way， you know。

 as you saw when we went here to my files， which are。Here。Notice how this said this Macintosh agency。

 This is my computer。 I started all the way at the top and then had to open a bunch of files to get into my into my user folder。

 right， so I to go to users。 I had to go to them my name。 and then we had access here。

 So starting there all the way at the top。You know and then going through all the different folders that will eventually get you to a file。

 and that is the absolute path。 So you'll notice。 and this is terminology you probably have seen just by using your。

 you know computer， you may have seen file pass before and in some way slashes indicate you know different different level。

 So I start at this slash， which is my Macinto PhD folder on Windows it might be the C C driver something。

 And then you open that so that's a slash。 then you have a folder called users。

 And then there's a slash。 And then there is my know this name right here， my name。

 which is my user and then there may be a and you can see going all the way down opening the users folder mind folder developer Comp90 lecture sample eventually will reach some file。

 and that is the address that you can refer to that file with and I can actually show you。

 I hope that I still have this。 But if I go to all the way at the top I can open users。My folder。

 developer。Comp2 90 lecture 00 and sample。 TxT right so you can see that this is a real this is a real file and if you're on Mac and sorry I have this on Mac。

 I think on Windows it's the same process。If you right click and press get info。

There should be a way。Yeah， it's a slightly different format because of a Mac Mac tries to make things accessible to people and to kind of hide away some things。

 But you can see that is that is the same path I took right Start at the top when the users all the way down through all those folders mean here。

 And also if you I think there's a way to right click and if you hold down some button。 Yeah。

 if you hold down the option button， this is a a fun fact on Mac。

 if you right click and hold down the option button， you should see this copy as path name。

 if you press that and paste that somewhere， you can see that's the same absolute path。

 So there's no confusion in the computer as to where files are located。

 and if you need to locate a file， you can always rely on the absolute path。😊，I talking about， not。

 Yeah， sure。Okay so you'll notice right after that I have two mics on there's something called the relative path。

 So like Jay was saying with the absolute， that's like a perfect like address。

 you know exactly no matter where you are in the world you can pinpoint that exact address So similarly in your command line no matter what other director you happen to be in you know exactly where that file lives there's this other thing called the relative path which is effectively like shorthand。

 So instead if I was give me some of my address， I'd say you know I'm not going docs myself but I give them my address if I wanted to make it easier like maybe they're asking for my friend's address。

 I say oh just up the street and like turn right right that won't work from anywhere in the world。

 only work from where I am but that's called a relative path and that just means relative to where I am right now how do I get to this file and so you'll see there's a whole bunch of little delimiters here at the bottom not the little symbols here at the bottom we'll expand on those but what you can see here is。

😊，For example， from ajs right there， if we were already in the。m sorry， it'ss。

 So if we were already up in the。Lectures。Developer， okay， okay， so we're in developer。

And we see notice how this whole segment right here matches the end segment right here that saying。

Basically， let's say we're in the developer folder。It's saying from where you currently are。

 that's what the datata notes from the current directory， go to CO 290。Go to lecture00。

And then there's your file。 But notice how if we go up one more level， let's say。

Let's go up all the way to a J home folder， and now we tried following this。There， okay。

 there is a comp 2 90。 That's okay， but it's not the right comp 2 90， right。

 So that's where the difference between a relative and an absolute is。

 if I was given a relative here， it's， it won't work， but。If I was given the absolute。

 I could find that file。 So you might be thinking， okay。

 what's the point of a relative path And anything that you can do with the relative path。

 you can have an absolute path instead， you can substitute the full thing out。 But in practice。

 when we're writing things really quickly。 we want to interface with the file。

 It's like in our same directory。 It is really tedious to write out this entire path。

 So we came up with these really very helpful little shorthand things here to make it。 So just say。

 okay， relative to where I am go down a folder and find that path。 But yeah。

 I think the very important thing to remember is everything， at any time you're using relative。

 you can use an absolute relatives are just convenient。

And so going off of that similarly to how we were able to just see our all our files in our folder。

 let's take a look here， you'll notice I sort of do this by default， there's a command called clear。

 which is just it's very self-explanatory resets your terminal very useful once it gets a little messy but let's say so I'm in my folder right let's print our working directory I mean slash user slash a J and I want to see all the files that are in here Okay how do I list them well there's a very。

Convenient program called L S just lists all the files here。 And if I bring up the file Explorer。

 you're gonna notice， oh， okay， these are the exact same files。

 There's just a graphic representation。 There's a textual representation。 So comp 2，90s there。

 and aconda 3 is there。 Everything is right here。And so let's say for the sake of this， okay。

 I want to operate within comp 290 right there's some files in there that I want to get to How do I make it so that instead of my current working directory being slash user slashj。

 I want to get into this one。 So how do I do that Well， we want to change our directory。

 And so there's a very convenient command called CD for change directory and this one keep in mind takes an argument after it if you just tell it C。

 it's going to say， okay C where it won't do anything。But if you do CD。

 and now I say comp 290 because that exists。Okay， you'll also notice that this just changed。

 That says this whole front of it here。 plus comp 290。 What does that mean， Well， your terminal。

 most terminals are very helpful and they'll tell you sort of where you are right now。

 So you don't always have to PwD PwD always check where you are。 It's telling us， okay。

 we're in the comp 290 folder。 And after I've just PwD， you can actually see it's changed。

 So where it used to be slash user slash J andcha。 It is now that and we're in the comp290 subfold。

And so we can go ahead now this is sort of just。It feels very foreign at first。

 but these commands are like crucial。 there's just a few that you have to know at's CDdLs。

 that's how you interact with any file system。 So well Ls again because now we're in comp29。

 you want to see what files are in there hellello Txt that's cool So the show also in here if we were to open because you you're used to using the file Explorr so if you're in the file Expr and I open comp290 is very small but you can see the hello file is there it is matching up exactly with with the list of files that are inside my folder from the terminal is the same that is inside of my file Explorr now one thing that I do want to do real quick is I want to give you all the chance to play around this a little bit so open your terminal try typing Ls at first and just see where you are you can type PwD as well and I'm going give I think a few minutes just to just for you all to try and navigate to you know you' probably。

As some file today in one of your classes， see if you can try and find that file using just CDN LS we're going to be walking around with take maybe three or so minutes to do that and also if you have any questions about what anything that we talked about like Abent relative the path feel free to raise your hand and we can help you as well that may help the class too。

Yeah呀。I a question Okay we just got a question。 How do you go back to a previous directory And that is a great question。

 It's very common where you'll get into a directory you're like oops didn't mean to be here。

 I need to go up。 So let's look our current working directory again PWD okay so we're here in slash user s and let's say we want to get back up to Jays folder。

 So that's up one level basically and what I mean by that is you see each slash sort toote a level。

 So let's say I want to go， I don't want this to be a working directory I want to get back up。

 this is one of the special little shorthand symbols here that you've seen。

 and this is the double dot parent directory sorry if you can see it there。 just two periods。

 that's it。😊，So if I go to the terminal and say change directory， double dot。

And now let's print our working directory， we've just gone up a level back up to aJS Home folderer。



![](img/92ba57c06946a732ad67da3dcc809404_8.png)

And so you'll notice。It's interesting。 actually， if we have time at the end， I'll expand on that。

 But just keep in mind， anytime you need to get up a level， just use two。

 two periods and it'll get you up one level and you can sort of chain them together too。

 if I wanted to go all the way back to， let's say I want to go all the way back to the route。

 which is just the first slash I could do change your activity。



![](img/92ba57c06946a732ad67da3dcc809404_10.png)

Period period， and I'm in the parent one and then period period again。

 and this takes me up two levels。And now if I print my working directory。I'm in the room。

 The very lowest level possible。One thing that someone mentioned。

 which I think is also useful because you know both NoA and I are on a Mac。

 you probably notice this like percent sign here， if you're on a Windows computer it looks slightly different and you do not need to include this percent sign so if you're typing you can make sure just to type like anything after that symbol and it will and it will be equivalent on Windows into to what what we' doing on that。

Okay and。Actually， I'm going to switch here is actually a great time to show one other thing as well。

So you'll notice when we opened our terminal initially and actually I'll open one more here。

 oh shoot， that's very tiny， but okay， so I opened a new one， I haven't sent anything to it yet。

 let's see what the working directory is。Okay slash user slash a J that is our home folder that is the convention when you open a terminal it opens in whatever your home folder is。

 and so when you do on your computer on a Mac， you'll see it's slash user slash your username on Windows I'm not positive but there is the idea of a home folder and so。

When we're I'll switch back to this terminal now we're in the route。

 I want to really quickly get back to the home folder because that's where we operate a lot out of it's where all my files are。

 There's another nice shorthand symbol for this。 It's just Tilda。

 which is to the left of the one key on your keyboard if you see it。

And if I just do that that just takes me back to my home folder。

 this isn't super important like this is I mean it's very useful and you'll probably get used to it。

 but that's just a very good quick shorthand for getting back to where you want to operate from。

And also just to keep in mind a lot of the symbols and stuff that we're talking about。

 remember that all of the slides and everything will be posted so you don't have to feel I know there's a lot of especially when you're starting to work with this for the time there's a lot of symbols a lot of terminology don't have to feel like memorize anything at all these are just tools you kind want to show them that they're you're able to on video but if you're feeling a bit unsure and not too comfortable yet do not worry course we have the entire semester will be kind working with these type of things the resources will be available online as long as you're able to kind follow along and we're talking about don't worry about on memorizing absolutely and very quickly here before we move on I'm going to show one last little useful command this might not exist on Windows and I'm thinking about it on Mac you'll see it and for your assignment you'll be able to use it。

Well， but I just changed directlyy back into Co 290 and I listed my files we're looking at hello。txt。

 let's say I want to see the contents of a file， there's this very handy one called CA。

We just cat and then it's what do I want to cat Well， I have to tell it。

 So I'm going to tell it this file right here and actually， let's be very specific right。

 let's say let's give it a path because cat expects a path right？

 So let's say what's the shorthand for my current directory period。Slash。Hello dot T X T。

 and you'll see this a lot。 period slash， it just means where I am right now。

 So period slash hell dot T Xt。 And there we go。 There's our contents of our file printed out onto our screen。

 Yes， and I can show you all so that you can make they're not doing anything to a dev here。

 I can open the file and you'll see that the file has this text in it as well。 So， you know， that's。

 yeah。😊，You can say that's what kind of NOAA was talking about。

 which is something that you'll begin to learn throughout this class is how you're used to doing these on a computer with a mouse and clicking around through the what we call the graphical user interface。

 there's usually an equivalent that you can do especially when you're picking files on the terminal and you can do things in both places and it's very surprising。

 especially once you start reading more and learning more just how much you can do in the screen。

Cool， so we're going to move on here to in the same vein of paths before we move along。

 does anyone have any questions on kind of this slide and the difference between absoluteumb relativeellas of paths？

Great also， you know， I know especially since this is one of this could be one of your first few calm classes and this is a smaller class。

 if you are nervous for whatever reason about raising your hand and speaking in front of that class。

 that is all right if you have a specific concern you can also come to us afterwards and we'd be happy to answer。

 but we want to because this is a smaller class and we want to try and keep engagement in position no。

 do nott feel too shy about you know asking the question。

 even if you may think that it sounds simple yes。What if has like this。Yes。Great question。

 so you'll notice earlier， our very first example I don't know if you saw but。When I did echo。

 I passed through。Some text with a space in it right， and this isn't necessary for echo。

 but when you are dealing with files， it is convention if you have a space to put quotes around it because then it's passed basically is a string and it knows。

 okay， so this whole thing needs to be kept together。Yeah， let's create a file try and。Let's see。

 T edit。Just just to show this in action， you can actually see see it Yes， thank you for making that。

 So let's LS again， let's take a look at all the folder or all the files that are in here and great。

 Okay， now we have hello world do TXT and hello do TXD。 So this is a great example。 So let's say。

 okay， I want to see the contents of hello world TXT。 Okay， so if I just cat。

 let's try without quotes first。😊，Hello， world dot T X T。Okay。

 and you're seeing here no such file or directory， no such file or directory。 It basically。

 so cat here， this behavior was it took sort of each segment that was separated by the space。

 tried to open them and it said， oh， neither of these exist。 Sos to remedy this。

 we will pass it through as one value toote with quotes。And there we go。 So yeah。

 great question whenever you're dealing with anything。

 it's spaces that need to be preserved in the terminal， just wrap it in quotes。All right。

 so this is something that we will be doing every lecture this one。

We are not because some of you may not have graycope for whatever reason and you all are here this is not going to be counted officially towards the attendance towards the attendance score in future lectures it will be so anytime you see a blue exclamation point on the top left of your screen that will indicate that this is a attendance check there should also be text that says so and with these attendance checks。

 we're not looking for correctness so that's a very very important thing is that you can guess you can get it wrong that's okay。

 The main thing is that we want you to be able to submit something to show that you were here and that what you submit kind of is in line with something that would be on the slide so that we know that you are not you hanging out on Franklin Street with your computer and to trying to yo it right so we have four questions here and I want you to kind of think about what the absolute and relative path of these different files are in the structure Yes。

我认。Sorry。All right， we will fix that right we will fix that right now or know it will in the meantime。

 I just want to show this。 This is the file。 this is a hypothetical file structure。

 so imagine this is your computer。 you have a user folder。

 we have a documents folder and inside of document you kind of see these lines like indicate kind of the hierarchy is like indenting so like in user everything here。

 we have a documents in a photos folder inside of documents we have a school and an important folder we have our social security card don't do this in real life29 Comp 290 comp1 10 and let's imagine for the sake of this that if you typed Pwd you would have slash user slash documentslash school29 your current working directory is right here and so we're going to give you a few minutes to talk about this what is the absolute path of the hello world pi file and then the relative paths of sample。

😊，SS card and as a challenge this one down here Well do PNG So I'm going to it should be should be open right and it's fixed that first question should be different now great so feel free and feel free to turn to the people around you you also can discuss it maybe the cool about this classroom is that there are rows that are like four to five students each so like you all over here can kind of talk in your rows same thing over here and in the back So feel free to discuss and let's let's circle back。

And a few minutes。And。Sorry can we get a quick show of hands。

 thumbs up if you're really comfortable with this sort of the path idea， thumbs middle。

 if you're sort of still getting their thumbs down if it's still not making sense to you。Okay。

 seeing some thumbs up in thumbs middle。Good yeah， that's a good mix。 Hopefully。

 let's take a look at the answers， maybe and we'll see。 So we， let's talk through these。

 And of course。😊，Well， as we go through this， especially when we're teaching something for the first time。

 the idea is that if you're like in the middle that is okay。

 there's going to be a lot of time through that semester where we'll be working with this and frankly these things like these file paths。

 if you end up being a software engineer， you'll probably be working with this for decades to come so you know you'll have a lot of time to practice with it。

Unfortunately， there's no animation of the slides， all of these showed at that once。

 but try our best to kind of follow along here with us so absolute path remember when we're talking about an absolute path。

 this is like an address right in the real world it's not based off of you can be anywhere in the world and you can still get to a place if you have its real address that's the same idea with an absolute path so we start absolute path at the top and then we move into we move down into the folder yeah they have a question。

哦，For number one， okay， if it said that on gradeco， don't worry about it， I'll go through both。

 I'll talk about both。 Actually， I guess number three is the relative path one。

 So we will look at that。 But anyway， we can kind of think about this on the flyly。 So absolute path。

 remember， we start all the way at the top at the root directory and we work our way down。 So。

 we start off all the way out here。 We have your user。

 And we're trying to get to hellello World up Pi， which is down here。 So we have user。

 And then what's the next place to go to。😊，ItI mean， it's there， but we get some。

Documents great all right so user and documents in the future that'll be hidden so you know just try and simulate the engagement here then next next next next folder where do we go school then where。

😊，Yes，110 if you were going to sample it would have been 290， so once we're in the 110 folder。

 we have access to our file right there， so that is the absolute path。

Any questions on how we got that？Great。😊，Then relative path for sample do TxT。

 So remember with a relative path that is going to be based off of your current location。

 It's like Anoa said right it's like if I say that yeah FB7 is down the hall right over there。

 if you are somewhere in， I don't know like in Singapore and and you told someone FB7 is down the hall。

 you're not going to get any closer to your destination right so relative path is really based on where you currently are and it's based it's entirely you based off this current working directory So luckily we are in the comp 290 folder already and so all we have to do is just go into the folder and access the file So remember we use that dot remember dot is basically think of it almost like a place folder like a abbreviation of the path to the current working directory right when you turn PwD that print working directory it gives you a working directory this long thing。

 imagine that dot is just like a place。for that。 So you have the dot。

 which would give you like user documents school come to 90， and then we add a slash。

 and then we say sample dot TxT。Any questions on how we got this？Cool。Relative path for hello world。

 This may have been number one on your grade scope。 sorry about that if it was。

 So this one is a little bit more complicated because notice how we're trying to get to a folder that is we're trying to get to a file that's not directly in the folder we're in right if we try to go any further here and just like dotlash the only thing we have access to is sample dot txt we cannot there's nowhere else we can go the only other you way that we can go is up out of the folder。

 So we are trying to get to hello world dot pi and so we have two directions we can either go in or we can go out right And so since going in will not get us anywhere we have to go out of the folder And so that is where those two like dot dot slash comes from member do dot slash pretty much brings you to that parent what we call a parent directory think of like a family tree you have like a parent in a child that terminology is used a lot in comp to10 data structures as well。

😊，Parent and then you know you have a child in an E so the parent folder of CO 290 is school so we want to jump back to school and then once we're in school we can go to the comp 110 folder and then the hellello world dot Pi and that's where we get dot dot slash which brings us here and then comp 110 then hellello world dot Pi。

Any questions there？All right now the last one was a challenge because it kind of really extends all of the different things we've been talking about recall that as we talked about we have two directions right from we're asked for a relative to the path so we are starting at our current working directory we can either go in right and then look at the files and sign the folder or we can go out to the parent folder and so going in gets this no closer to our file so we have to go out so we have dot dot slash。

That brings us from 290 to our school folder。Now in the S folder。

 there this wel up PNG image anywhere in there。😡，No， correct， right。 So the only place。 again。

 we're at school。 we can't go in anymore is we still have to jump up。

 So we have a second dot dot slash and that'll bring us from， you know， from school to documents。

 Allright， so now our current working directory has moved up from Comp9 to school and now the documents。

 Now， is our image inside of the documents folder。No perfect yes。

 so it's not there so we can't go anymore in， we have to go up and out of the folder so that is where the third dot dot slash comes from so we went from 290 to school to documents and now to user is our image in the user folder like is it accessible from there yes right we can now now that we're at user we can jump to the photos folder using slash photos and then slash FDooc slash well。

 PG。And so that is the explanation for that weird looking relative path right there with three dot dot slashes。

 Any questions here， yes？Still dying。For the fourth。Yes。Yeah， so good question， so yeah。

 if you're assuming that our home directory is user in this case， yes。

 you're absolutely right and the question for those who couldn't hear it was instead of those three segments of dot dot/ dot dot/lash dot dot s。

 could we instead just use the little tilder character that we used earlier。

 the answer if hypothetically as your user is your home folderer， yes that would work。Yes。

 great catch by the way， which was that also the question in the front perfect。 Yeah。

 so this is this is doing it a little bit more in a difficult way。

 but you could imagine that if you have like， you know。

10 folders down and you're working somewhere in the middle， you'd have to get used to this。

 And we wanted to show these they kind of chain dot dot slashes that you can see how we can move between folders kind of the more difficult。

 difficult way。😊，All right， so thank you for filling that out in greatcope that just gives us attendance and what we're going to do is it's not graded today。

 but we are going to release so like officially in the book it's not going be kind we're still going to release the grade that way you can see to make sure that it worked so if if you get 100 on it that means that you did everything that needed to if you didn't that may mean that either something went wrong with great scopepe or submissioning happen incorrect and we will contact you to make sure that gets fixed that will not affect your question。

跟。What is next， Yeah， briefly。We have we have。So。Yeah。

 so theres these are some of the commands we talked about。 now MV and C we didn't get to today。

 we're going to remove that from the slides that are linked， they will be gone。

 so you don't have to worry。 we talked about date echo you know。

 Cd to move to a different folder Ls to see the contents of a folder， print working directory etc。

 something that we're going be talking about especially next week a little bit is thinking about。

 well， we are saying that these are programs right these are programs in our computer that we' running But where are they if you go to your applications folder on Mac or your program files folder on Windows you probably have never seen something called you know Ls just hanging out there right you can't you don't know where that is So where are these located and there's something pretty cool called environment variables。

 So if you're in210， you've already seen variables and110 have you heard like did they talk about variables yet in Python like yes。

 if you're in 110 no。That's fine。 You don't have to worry about it。

 Basically the idea is that a variable is you know you have some data and you just store it as something so think about like in math like how you have x equals 7 you're storing some data and you're giving it like a name you're giving it X as a name that's the idea of a variable and in our computers and in our shell we also have these variables and we call them environment variables and we can access them using the dollar sign as a prefix and so the cool thing is there's a variable called path with the capital PH and this is kind of a collection of a bunch of different paths in in your computer where these hidden files that you know are these programs are actually stored and so we have one or two minutes so I'm just going to very briefly print this out we're not really going to do anything with it if I type in echo remember E allows us to print just like took our text and just fit it right back out right like echo。

In a cave or somethingIf we type E and we were to write this dollar sign path right here。

 this data that we set is stored in our computer。Youll see youll see this。

 which is a a bit hard to read， but theres you know we have these colons which kind of separate and in between these colons you'll see these are a bunch of paths so you can see this is a path another very common one is I think this one user userlash bin and there's all these different hidden hidden files and if you kind of do some digging into your file Exper on both windows and Mac you will actually find that there are a bunch of programs that are hidden and sometimes on Mac I think especially just checkmark if to do to like show hidden files we'll be talking about that next week as well but it's really cool because all of the files all of these programs that we've been talking about they are real programs that are sitting on your computer and now since we talked about file paths you can know how to find those files these are the addresses where you can find the files and they're accessible here a quick add on to that if you want if you're curious about a very specific one let's say CD。

You could do a very hint。Quick command， which。 And then the file。 And it tells you， well that， okay。

 that works on other computers sometimes。 Yeah， usually it'll give you a path to， to tell you。

 I think a good example will be Python。's because yeah， there we go。

 So you can see where my Python program is actually located on the computer。

 So that's a cool thing to note and will be， you know， you don't have to worry about that too much。😊。

The last thing because we are now running out of time there is a first assignment now it may have already opened。

 however it's going to be delayed a little bit because we didn't cover those one of those two commands in class we are going to kind of rework things a little bit so you don't have to worry about that how assignments work is they are going to be submitted on Grcope and because we're running out of time here I'm going to send detailed instructions on Can through an announcement so you can access this usually you'll have one entire full week to work on it。

 it should be very， very light and that is all I had the only other thing is there's an event I believe on Tuesday Chris you may be able to confirm if I'm right there Tuesday there should be an event at like6 through 7 pm posteded by the CS department where a bunch of different clubs will come and talk about what they do so I'll be sending information out about that I highly recommend you check it out so you can get more involved in the CS community Thanks for coming today and see you all next week。

こ c嘅。

![](img/92ba57c06946a732ad67da3dcc809404_12.png)