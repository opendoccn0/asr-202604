# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p19-Lecture-19---用户界面与用户体验设计入门--BV1ToXHBuEhw_p19-

All right， everyone， Apologies for the delay。 Welcome back to Com 426， modernern web programming。

 This is lecture 19。 So we'll give everyone a second to settle down， and then we can get started。

 Allright。😊，Perfect。So we'll get started with some announcements here to start off the week。😡，So。

 again， good job on the on the midterm。 that we had that on Thursday。 So I have。

 we're working through grading it。 There are some makeups。

 That's why I was slightly late today how to get the makeup exam set up。

 So that should once the makeups are done， well we'll go through those and then publish them as soon as we can。

 But I think that from what I've seen so far， people have done， have done a good， good work。 So。😊。

Keep doing the good work。Again， before we continue on announcements， please make sure that keep your。

voiceices down in the back。Thank you。😊，So another， another exciting note。

 we have three full weeks left， I believe。 So this week， two weeks。

 And then we have kind of two islands of two day， two day weeks。 So we're nearing already the end。

 which is very exciting。 This is there's seven lectures left of 426。

 So we're we're racing toward the end。 So great work so far keeping up with everything。

 I know that this week and the week before there's been a lot of stuff in this class。

 It's kind of converged because of the way that fall breaks。

 And our Thanksgiving break is kind of constricted our schedule a little bit。 So great work there。😊。

So just some reminders， I'll note。 So a 0，7， that's not right。 If it gets' 6。 So a 6。

 which I'll note here， a 6， that is due on Sunday， the 9th。 So you all already have your teams there。

 I'm going to send out the API keys by tonight。 So thank you for filling out the。

 the c the kind of the form to agree to the terms there。😊，And then there's another thing。

 there is a preread， as it kind of mentioned， I believe in the announcement that's on grade scope。

 So a lot of you have been working on that already。

 This is the same type of situation where the prereading is going to be part of the actual assignment grades。

 There's not a reading grade。 It's kind part of the assignment。

 The main idea behind this is alias is a very big assignment。

 There's a lot going on in order to make discord recreation， there's a lot of different pieces。

 And so even though you're working on a rather narrow part， which is the real time functionality。

 It's good to have a good context of the rest of the codeb in the assignment。

 And so that is what kind of that particular reading is formed。

 There's also a lot of interesting of things in there that is related to web programming。

 So optimizations debouncing for example， with search。 that's a very common construction that we use。

 So that's kind of talked about there。 There's other things。

 more memorization techniques and various thing。 So that will be。😊，And also caching。

 etctera to make things very efficient。 So I recommend reading that and kind of putting a good。

 good effort into it。 I think that'll help with the rest of the assignment and also for final projects as well once we start ramping that up。

😊，And then finally， as you all saw， apologies for the maybe slightly messy release of final project groups。

 the people who filled out the form， your groups did not change for those who didn't because it was it was we had to assign the groups manually。

 one of the I think one of the rosters that was used ended up being a previous semesters roster and that messed up some group。

 So everything's been fixed and it was fixed by the time that second announcement was set out so you can feel free to contact your groups and and kind of get started。

 there is a rather accelerated timeline here for kind of coming up with the project idea submission。

 So there is nothing that's going to be graded here。

 The entire thing is just coming up with an idea for the project。

 and I will then look at it and approve it by Friday morning。

 So if you submit it by Thursday night by Friday morning。

 I will have gone through all of them given comments if there are any things that you may have to look out for want to adjust the scope a little bit so that it's either more reasonable to do in a short amount of time。

 etc ce or or vice ver。😊，So all of that will be done and will be given to you on Friday so you can get started with the next part of the final project。

And I think that in that， in that vein here， we should probably talk about a little bit more about the details for the final project。

 because we did not get a chance to really do that last semester。 or sorry， last week。

 not last semester。 So if I go to the course website here。On the course website。

 you should see this particular assignment。 So assignments for the final project are kind of listed in purple here。

 And this is for details regarding the idea submission。 If you click on this。

 you will see and something that date does not look correct here。 So I will。

Fix whatever is going on to the dates， but。It actually might be because of if you notice daylight savings time may have moved my hours back by one。

 So we'll have to fix that。 Anyway， there is a link here in the details。

 And if you click on this link， it should take you to the full document regarding all of the details for the final project。

 This is what I kind of alluded to on the last Tuesday when we did that particular lecture at the end of talking about AI。

 So there are some details here， and some of these dates have changed。

 So I will update this one Thursday， November 6。 The reason why some of these dates have changed slightly so that we give you more time to actually work because we are kind of running towards Thanksgiving break。

😊，So the idea submission is what you're already kind of working on。 It does not have to be very。

 It's not very intensive。 The key idea is just thinking about what is the type of app or type of project that I want to build。

 What are some features that I want to include。 And then how are the different pieces how it actually maybe think about beginning to implement those features。

 Will we use like database or storage or real time or AI to do so。

 and then just kind of do a little bit of thinking on that。 So again。

 there's no actual like points associated with this。

 This is just for me to be able to review the project ideas and everything should be good from there。

Alright， so again， this has all been So instead of Monday， it's Friday when I'll give back feedback。

And then the next part of this is going to be the first main part of just prototyping。

 So we're actually going to be talking a little bit about prototypes today because we're starting our new module on design。

 which I think will be a nice change of pace from kind of a lot of the more technical stuff we've been talking about recently。

 And I think there's a lot of great concepts there。

 Design is one of those things which is not necessarily taught in the core computer science curriculum。

 But it is so， so important because all the apps that we use end up if design is a core ten to whether or not people are going to use an app that you build。

 And in general， is very good practice to learn about。 So luckily in this course。

 well be able to talk about We have a good opportunity to really talk about design as part of that。

 So in the prototyping phase before you actually touch the code of your project。

 You're going to begin to think about this as to how do I want to design the app both in terms of how to I want to design maybe the backend or there's database tables and I need to create for the app。

 How would I go about doing that as well。😊，As how would you actually maybe think about what will this app actually look like once it's done once we're done creating it right So if you have kind of a plan and an idea beforehand before you get started。

 it's a lot easier to to actually implement features that you've already kind of thought about if you have a design。

 So the prototyping piece will be next。 And once once Friday comes in and your idea is approved。

 you can go ahead and start working on that。 And so the updated due dates because again。

 this one is as well might be slightly off。 So I will send I will fix that by tonight and you'll have details there。

RightAnd then another thing here， which you may have seen and we're working out the detail。 So again。

 if there's dates here that are in there， I wouldn't write them down until after tonight because there's some things that have to change But the idea is that once you create your prototype。

 you will have the chance to well have the chance that will it's kind of part of the assignment grade to present that prototype to me and one of maybe some of the course staff So one of the Ts etc。

 The idea behind this is not supposed to be stressful。

 there might be like a 10 or 15 minute time slot on one of these days， whether it's Monday。

 Tuesday or Friday， Monday to see you will have the chance to show your prototype。

 you can ask questions directly to me or to any of the course staff that are there before you get started your project。

 And we did this last semester。 this semester we have double the students So it's going to be we'll see how scheduling and all of this goes。

 But what I think is really great about this is the fact that you kind of get realtime feedback and you have the chance。

😊，To ask questions directly to us about your project before you get started。

 And a lot of students last semester appreciated that because they may have been in their prototype。

 They may have thought about a design， or they may have thought about a feature that actually。

 in the end， if they tried to implement it， they may have run into problems。

 And so this is a good opportunity for that， yeah。😊，啊。

So this schedule will be posted probably by tomorrow。 I'll make an announcement to sign up for when。

 for when that is。 And we'll try and make sure based on the sign up that every team。

 there's about 50 teams that we have to schedule that everybody in the team is kind of available at these different times。

 So we'll have some sort of form again to put down availability。

 And then we will work through will work through that。

 And there will be more details probably either tomorrow or on Thursday by the lecture， so。😊。

Any questions with with any of this so far。Yeah。对，在这个大家。Good。Thank you for mentioning this。

 So I actually wanted to talk about this。 If you get an email saying that Superbase is going to pause your project。

 please make sure that it is unpaused。 So either there's a few ways to do this。

 One is you can just add like posts or whatever to just some interaction with the database。

 This is for oriole。 because what happens sometimes this is an unfortunate thing with Superbase is that if there is on the free tier。

 if there's no activity at all in the project， meaning there's no database rights， no authentication。

 nothing， no one's using it to save resources on their side， they will pause the project。

 And if the project is paused， the app will start will stop working。

 So make sure that it's unpaused so that we can grade properly。 If for whatever reason。

 we see that it's paused and we have errors we will email you directly。

 we're not just going to give you a zero or anything like that。

 we'll let you know so you can unpause it and then we'll continue grading。

 So thank you for mentioning that。😊，Alright， And then the other note here is just so there's more details。

 But all these details we'm going to talk about later because that's still quite far away。

 What I will note is that there is kind of a breakdown。

 So you can kind of see how these different parts of the project are kind of going to be graded。

 Right， So again， idea submission， There's no points associated with that。

 The prototyping are 10 points。 There's details about what all of the different grading criteria are here。

 exactly what you'll be graded on。 And then we'll be talking about kind of actual coding process later。

 And then lastly， one thing that you may have already read further down。 is on the final。😊。

On the final exam day， we're actually going to be having a final project showcase。

 And so how this is going to work。 And there's going to be some more details associated with it soon。

 But the idea is that you will the entire class we will go towards the bottom。

 I think the bottom area of citizen and people will be able to present their projects to each other as well as to other people。

 I'm going to invite there are going to be some people from industry。

 We're going to invite some professors and others to be able to see the projects that you work on。

 So this is a very good chance to present what you worked on。

 And I think also see what other students have been working on。 So we will show more details。

 Therell be more details about this later。 I not anything to be stressed out about。

 But I think it'll be a good way to kind of end and close out the semester， yeah。😊，Correct， yeah。

 so there is no actual final exam。 This will be the final exam grade。 Like， it's kind of， this is we。

 what we're using the final exam time for。 Yep， yeah。Okay。Good question。

 So A06 is kind of the final programming intensive lab。

 There's gonna be one more assignment after called the design lab。 It's much less intensive。

 The idea is just kind of getting used to using some of the kind of components and things that we'll be working with for U I design purposes。

 So that one will be much， much shorter， yeah。😊，嗯，好。嗯。😊。

It can be like  qualified to like finalize or is there a chance to be like？Yes， good question。

 So the， the date on that as well may be so。125 is F like L doc， correct， or okay， So the video。

 you'll have more time after L doc as well to continue working on things like the video and that。

 So again， the， the main thing with dates here， if there are any dates that seem a bit。😊，So， yeah。

 here we have like 125s。 So this is Friday。 So I think three days after L doc。

 these days will be adjusted a little bit and willll find， will be finalized later， later today， yep。

😊，Any other questions with this。Amazing， alright， so I'm very excited to see。

 I think there's already been like two submissions for for kind of project ideas。

 Very excited to see what you all are I thinking about to working on last semester。

 We saw some really， really cool projects。 And I think that this semester of a larger class。 I。

 and I think that you all will also do a really， really good job。 And so I'm excited to see that。😊。

Allright， so that is all four announcements。 So we're going to get started talking about design today and kind of our。

 our new modules， so。😊，I want to start off with an open question， which I think。I would like。

 if there is any volunteer to maybe， to maybe give your thoughts on this。

 What does it mean if I say that an app has good design， What does that mean to you。

 Maybe it's a personal thing。 What is good design kind of。What does that inspire。

 what does that a mean？Yeah。😊，觉觉得题。Yeah。我白。Yeah， great。 It is。 So it feels intuitive to use。 it。

 it's like， if you go to the site maybe for the first time using it， you don't really。

 you're not really confused by how things are laid out。 right Any other， any thoughts。😊，Yeah。

What's the best。Yes， yeah。 exactly。 seamless and fast。 So using it again， as you're using it。

 clicking around， it's。😊，It's things load quickly。 And you kind of， it's， it's nice。

 nice to use in that sense。 Very good。😊，你那个傻子。😊，Great， yeah， very， very important。 right。

 So a lot of the apps that we use。 And even if you think about ones that that you go to regularly。

 there is a target audience associated with that site。 And so。

 if you're a developer and you're designing， for example。

 if I'm designing a a website that students in this class will use， right， it should be。

 it should be approachable to that particular demographic， Very good。 Any other thoughts， yeah。😊。

应该就是这句就。Yeah， yeah， exactly so。That that's another thing that we'll be kind of talking about and thinking about is this idea of。

 if you have。If you're designing a site， it should be something that maybe this structure in the layout is familiar across different pages。

 One thing I'll note here is that we didn't necessarily hear a lot about things like just colors and placement and text。

 right， when I ask this question about what does good design mean In the end。

 a lot of you ended up pointing to things about like actual usability。

 How do we design it so that our users have a good experience using using our site。

 And so design as a term is an extremely overloaded term。

 We use it to describe a lot of things in kind of the world of software engineering and well as with full stack development。

 And so because this term of design is broad， We end up splitting this particular concept into two distinct categories to be able to better identify when we say design。

 what do we mean when we say that right The first one is this is this idea of user interface or U I design。

 And this is maybe what you would more。😊，Inventally， think of when you think of the word design。

 things like， for example， visual elements。 that might include colors。

 It might include things like layout， right， overall aesthetics， font choices， etc ceter。

 because that is， of course， a very， very important part of design。 You could have design that is。

 for example， very fast to run。 You could have something that's very nicely like using it very intuitive。

 But the colors and the visuals are so horrendous that it's hard to。 It's hard to use， right。

 So this is also a very important part of design。😊，And then， of course， as。

 as you have all kind of mentioned， we talked about this is this idea of user experience U X design。

 So you can kind of see this differentiation where user experience design is focusing on how we actually design and and kind of architect our app so that the user experience。

 the experience of the users using this app is really good。

 and people want to actually use the apps that you build。😊，Right， so these two key parts of design。

 you often see them together， even in the title at U I U X design。

 But these are kind of two distinct categories。 and we can evaluate websites and we can evaluate designs using principles for both。

So what I would like you to do for， let's say， a couple of minutes。

 maybe two or three minutes is and this is not actually truly anymore more。

 I believe my days were slightly wrong。 It probably already happened， course registration。

 there might be the second wave if they still do kind of the wave system。

 So maybe it's still happening。 Connect Carolina has been a tool that you all have used for many years at this point for various things searching for classes registration。

 for example， when you're sitting there， clicking the buttons to register for classes， etc。

 And so what I' looking to do is to try and you know。

 maybe with the person near you for the next two or three minutes。

 go to Connect Carolina and try to do some of these tasks that you might expect is is common for students to do find a current schedule find maybe a gened course that might be interesting that fulfills a requirement for next semester and also try to find the history of the courses that you've taken。

 So spend a few minutes on this and then willll come back together and discuss。😊，All right， everyone。

Ssan， yeah。Great， so。I'm curious。 you， you went through some of these。 Now。

 what I understand is there is on Connect Carolina。 They've added a new link for class search。

 which is。Which is admittedly better than than the version they're all used to。

 So this particular example was based on the assumption that you use the Connect of Carolina version。

 But if you use that one too， then you can ignore at least this particular part right here。

 The second item， but still the other two。 you had to use Connect Carolina， right， And so。😊，i。

Want you to think about you know， raise your hand overall。

 if you think that Connect Carolina is designed well for your use case as a student right。

 So we have we have a few。 and then how many think no， it's not well designed。 Yeah。

 So this is one of those things， which is a really fascinating you hear as UNC students。

 we are always complaining about Connect Carolina， the fact that finding what seems to be basic things is very difficult。

 right， as a user。 And so the question though， is kind of why do we all think。

 like especially I've done this poll now last semester or two。 and I did it even before。

 And we have the same results nearly every time。 And so the thing is is that we all kind of seem to agree that the design of Connect Carolina isn't that good。

 But how are we actually coming to that conclusion。 right。

 we have a pretty good intuitive feel as a user， whether or not something is designed well or not designed well。

 I guess the key question is what actually me。😊，A good design versus a bad design。 right。

 And so the way that we can think about this is we can begin to think of a framework on how we can actually judge design。

 which is a very qualitative thing in a way that might also be more quantifiable。😊，Before that。

 though， there is another example。 And I have some， for some reason， this particular。My。

 my typical by paragraphgraph animation thing here is not working， which is fine。

 But what I would like you to do is if you have the slides open， go to this link。 It's，s。

 it's a very interesting website。 I would want you to go through it。 It's kind of like a game。

 and spend a few minutes on this。 The idea is， I believe that you have to， I。

 I think it's like maybe you have to log in or you have to do something。 in order to get through it。

 So spend a few minutes playing this。 And then let me know how， how it goes。😊，Alright， everyone。

 So you had some， you had some chance of playing around with this。 Did anyone make it。

 Did anyone make it to， to near the， near the end。😊，I think nice。 So we， we got， we， we got a few。

 It's very， It takes a very long time。 It takes a very long time to get there。

 And I think even once you get there， I don't actually know if there's any way。

 I think it's just an infinitely destructive screen at the end。 This is a very。

 very interesting website。 How did that， How did that go， right， design， design Well， anyone。😊，Right。

 so this is one of those things where it's a very， this is like playing with the extreme， of design。

 where every single interaction that you have is just， you know。

 not anything of what you would expect right And so if you go here， actually。

 I believe there is some detail， this particular website is actually buy a by a design。

 I forget if it's a design firm or design kind of group。 And so it's a very。

 it's a very fascinating example of of how a design can how design plays a role in in how we actually use use different websites because everything that you do in this particular you can see here。

 we start off with a no button which is green， click here to go to the next page to press here in order to get there。

 And so everything that happens is not what we would expect to happen。 And that's a very。😊。



![](img/b1a53b99c4b00c3bb01dd0a4c70f8832_1.png)

Very important thing to， to kind of think about。 right。 And so， again。

 we have a intuitive feel for what makes good design and bad design。 The question is。

 what actually goes into into this。 And so。😊。

![](img/b1a53b99c4b00c3bb01dd0a4c70f8832_3.png)

There are kind of four main pillars of design that we're going to continue to return to in this particular module。

 The four key pillars of design。 The first one that we start out with is this idea of simplicity。

 So there is。😊，Some of you actually mentioned， mentioned something similar to this in the beginning when we were。

 when I was asking you about design， right and。So I'm going turn that on there we go。

 And so when we talk about simplicity， it's not just kind of this idea of we want to have absolutely nothing on the page。

 right when we talk about simplicity， we want the user experience to be simple。

 We want it to be very painless to use to navigate， for example， between different features。

 as you all， have already mentioned。 And the idea is we want to only include what we need to include right So there's a lot of times where we can have a bunch of features and we can maybe get carried away with what we what we put into one particular experience。

 However， it's very important in order for our design principle of simplicity to be met。

 that we that we really only include what is needed for critical functionality for the users that we're targeting。

 and that our page ultimately is not too cluttered。😊，Another one， which is very， very important。

 We're gonna be coming back to this as well throughout throughout the module is this idea of consistency。

 So we start out with simplicity and then consistency。

 So the design of user interface should be consistent across different， for example。

 pages in your application So if you're on one page。

 let's say a settings page and then you go to another options page。

 using those two features should not be wildly different from each other， right。

 This is all part part of the same app。 And so we want to have visual and functional consistency across all of these different features。

 and not just features within our app， but also consistency with standard design practices across many apps。

 So this is， for example， in the in this user interface do com that you were just on this is what main principle of design is being violated。

 There are a lot of things， for example， a large green button right that according to。😊。

Kd of our general sense of design practices， that means you know go or to move to the next page。

 for example， and so having consistency and keeping the features in your app and the design of your app similar to what the experience are in other apps that a user might have is very。

 very important for maintaining a good design。And as as was mentioned already， user centricity， very。

 very important key aspect of design。 The app that we build and that we end up designing should have the users' goals and needs in mind。

 So if you taken a class like comp 423 or any software engineering class like 523。

 you may have heard of this terminology called user stories。

 And the idea is we want to think about what are the users who are actually using our app。

 What are their needs。 What features do they want。 And then from there。

 we will design our application and the features around those requirements。

 So there are many cases where you may have an idea for a feature that you think is personally really cool and would be great to include。

 However， it might end up attracttracting from kind of the experience of the actual users we were trying to design the app for。

 So this is all this is all extremely important to think about when were when we're considering general design。

😊，And then the final principle， which is very， very important as well。

 And we'll actually be talking about this later in the module， Accessibility。

 Accessibility is kind of our last core principle of design。How do nontraditional users。

 which ends up being encompasses a lot of different， lot of different things， and maybe， for example。

 visual impairments， maybe other things。 How are those people able to interact with your app。

 you may not have any sort of either disabilities or anything that makes you be categorized into this group。

 And so as you're designing your app， it works for you， which is which is great。 However。

 there are many， many users who might be using your app。

 who would benefit from your apps design being more accessible。

 And in a lot of applications that are out there， especially at larger larger companies that are being used right by millions of people。

 Accessibility is extremely， extremely important。 And there's a lot of work that even even studies are going in。

 how do we make our applications more accessible。 And so these are the four kind of key pillars of of design。

😊，Are there any questions here so far。Great， all right。

So now another thing that I would like you all to do is a bit of an experiment。 And the。

 the cool thing about this， about this module is there's a lot of stuff that you can actually experiment with and see in the real world。

 And so you'll probably never hear this another time in this class or another class。

 I want you to take out your phones and。😊，Some of you may have already had it out。 That's okay。

 But we have ios and Android users。 So there's two main groups here。

 And what I'd like you to do is to think about within your operating system。

 So if you have an iPhone， go into for example， the mail app， go into the messages app and Safari。

 etc。 If you're in if you have an Android device， go into a gmail and and you know。

 Google calendar and and play around switch between these different apps。

 try using them and what I want you to pay attention to is the kind of design of these apps in terms of layout in terms of maybe colors。

 the different elements or buttons， for example， that are on the page and compare them within the operating system。

 And then if you know if you see someone around you who's like on Android and you're on I。😊。

Compare between the two。 So we'll spend a few minutes on this， and then we'll， we'll talk about it。

All right， everyone。So a slightly dangerous game I'm playing by letting you all take out your phone。

 so I do ask that you put them back to where how we started， but。

For those of you who are on either have， have a phone here today， Ios， Android。

 and you kind of were switching between different apps。

 I there anything that you may have noticed between them。

That or any patterns that you may have come across。对呀好。Letmh。Exactly， yeah， so yeah， exactly。

 So with ios。 and if all of you are， if you've updated right to the latest ios。

 you've seen that they had a very big change recently。 So but yes。

 buttons are are very similar in style， fonts are the same。 Colors are often also the same。

 like blue， for example， used in different places is often the same。

 and you'll see this as well in Android too。 So if you're on the Android world。

 you probably will see buttons that are have a similar setup， your icons also are similar。

 if you see an icon in one app， like a star， it'll be the same icon in another app， etc。😊。

And then another thing is that if you compare between operating systems。

 you kind of see that division there where in one operating system， everything is very similar。 I。

 it's very similar。 Android is very similar。 But then between the two。

 there are some major differences between the design elements。And so this is what is known as a。

One extra slide。 There we go。 What is known as a design system。

 So a design system is essentially this category of common。For example， UI components， colors， fonts。

 So when you say typography， we're talking about fonts and layout elements that are used across a common system or maybe a common suite of apps right So for example。

 an ios， as you saw， liquid glasses， their new design system。

 everything all the apps that are system apps， look very similar and have similar elements on Android。

 you also have between all of your system apps， you have the same type of fonts， same buttons， etc。

 And so this is what's known as a design system。 And it's very key to， for example。

 promoting the principle of consistency， right So all of the apps， for example。

 in your operating system， all the pages within the same app， use the same colors， toppography。

 layout standards and components， then you will you will have a consistent experience across the different apps。

 and users will kind of begin to begin an intuition into what is used。😊，And so for mobile devices。

 the operating system and the company who designs these operating systems provide this design system and to developers。

 for example， to use in their apps。 And also they use in their own apps。 So any of you， by chance。

 took Sam's 433 last semester。 I'm curious。 Yeah， we have some。

 So I'm not sure if he has talked about。 if you're an app team。

 you probably probably have seen this before。 This is Apple's human interface guidelines or Higg is what it's kind of is abbreviated as。

 And this is kind of all of the details relating to Apple's design system。

 So they talk about kind of their core principles。 They talk about these things like colors and layout and icons。

 They also talk about different elements like toolbar and menus and search fields， right。

 So these are all this is all part of Apple's core design system。

 And they have a lot of really cool a lot of really cool detail about all of the different parts。😊。

Of their design system。 And they put a lot of work into， into kind of writing all of these details。

 because as a developer， you want to make sure that you are conforming to Apple's design standards。

 And so you will read this and， and kind of design your apps around these things。

And then if you' so that's the ios version。 whoops， go back here。

 And then Google has what's known as the material design standard。 So if you use an Android device。

 you will your phone is likely using material， If you also as a bit of a side note。

 if you took Chris Jordan's 5，90 or 4，23 last semester。

 we have also designed this Excel site to follow this design standard。

 So if you go to the material design website right。

 you can see and actually they have a new update to material called M3 expressive。

 which is interesting。 But they have all these details about how different elements， for example。

 what are things like a button and details about how a button actually works。

 If you go in here to components and then press in buttons and all buttons。

 right you can see that they show all these different types of buttons that are used standard across the Android system。

 So you go to different apps， you'll likely see these buttons used in various places。

 They talk about things of like how which button should you use in a given situation，😊。



![](img/b1a53b99c4b00c3bb01dd0a4c70f8832_5.png)

![](img/b1a53b99c4b00c3bb01dd0a4c70f8832_6.png)

This is detail about how how to use these different things。

 There's an installed style tab here with with colors。

 So details about how colors should work together， according to Google's design standard。

And they even have this thing called color roles， where。Right。

 they have different types of colors that are used in different situations。 So this is a really deep。

 There's a lot of investigation you can do in reading these different design standard details。

 But the key idea here is that all of the apps， for example， on Android。

 especially designed by Google， will follow material design standards and on ios。

 a lot of apps will follow Apple's design standard。

 And so these design standards are a great way of you know not also you know。

 when you're thinking about design taking a bit of the guess work out of it。

 because the people who are at these companies who design these design systems， they have。

 you know a lot of experience in the world of Uiu design and and human computer interaction， etctera。

 they do a lot of research， a lot of the things that they actually right about and what ends up in these design systems is based on actual studies and research that is done。

 And so then as a developer， you do not have to worry about that。 If you follow the design system。

 you're able to design apps that will ultimately conform。😊，To good design standards。Now。

 there's one issue here， which is that for the web。

 there isn't necessarily one company that kind of governs the platform， right， like Ios。

 you have Apple controls the entire system with Android。 You， you have Google。

 which controls the entire system they make design frameworks right and these design systems but design systems on the web are a bit different。

 because there's not just one design system that all of the web apps are ultimately trying to conform to。

 And so because of this， there are， there is a lot more choice that we have as developers as to what design system do we want to use and what we want to adopt。

Any questions here before I。Okay。So the design system that we will be using in this class is one called Shad C N。

 So there is a lot of different options relating to different design systems in。

 in the world of the web。 However， this is one， especially recently。

 that has become extremely extremely popular with react and next apps。

 And there's so many reasons why。 But essentially what Shad C N does。

 is it provides us with a library of these prebuilt U I components that makes it very easy for us to add one by one。

😊，They are all simply react components。 so you can drop them in place in your react components that you already have and make it very easy to。

 to use these different features。 In addition， these components are extremely high quality。

 A lot of work goes into them， including a building with good accessibility and various other things。

😊，And so it's entirely also open source， which is great。 It doesn't cost anything to use。

 And there is a lot of work that has been done on this particular design system that makes it very nice for us to use as developers。

😊，Right， so as you can see here， this is the home page。 And you'll notice here on Github。

 It is one of I believe， the most prevalent react next design systems is nearly 10000 stars at this point。

 It is very easy to use。 You can see here they have all these different types of components。

 So things like buttons， for example， they have these prebuilt very nice buttons to use。

 They are different styles of how we can design different buttons， for example， sizes。

 you have things like your default button， which is a darker color， secondary buttons， ghost buttons。

 destructive buttons， because when you're have a action， example。

 that a user has to take that potentially might delete some data， which is impossible to recover。

 you might want to make that more prominent to the user。

 And so there's all these different types of components。

 which we make our design really easy easy to work with。

 We can spend more time thinking about what we want on the page rather than having to essentially create all of these ourselves。

 And if you've noticed。😊，Have you kept up with， and you might see some similarities here。A 0，5。

 Oro and A 0 6 Alias have been designed using this design system already。

 So you can actually go into those code bases and see all these different components are being used there。

 There's also some great。 if you go to like。😊，You can see different examples， of clickers。

 And if we go to blocks， entire pages that are designed using Sha C M components， which is very。

 very nice。 Things like the calendar component that they added recently。 And the entire thing is。

 is that this makes it easy for us as developers。 We use the design system that is provided。

 We can always tweak it a little bit。 But we start off with a really good foundation。

 and we're able to not have to worry about kind of building all this stuff from scratch。😊。

Any any questions here？Great。All right， so。And yes， so another note here， the final assignment。

 this kind of what I was referencing is this A07。 It's called the design lab。

 So all it will be is just putting around with these different components and getting familiar with using them to build user interfaces that way。

 when you're working on the final project， you'll be able to use Shad Siam。😊，Alright。

 so another thing that's very important in core to design is this idea of wire framing or creating prototypes。

 right， You can kind of see a connection here。 We already talked a little bit about what the next final project milestone。

 right， is， which is a prototype。 And it's always a very good idea to kind of think about your design first and to create some sort of prototype before you actually start developing。

 right？ And so。😊，For the answers of time， I will give these answers here， right。

 There are many reasons why something like this would be beneficial， For example， right。

 as we kind of already mentioned， creating a guiding direction for the project。

 thinking about what are the types of features that I want to include。 what might it look like。

 It makes it very easy for us then as we're going through and actually designing to to kind of already have a concept and to work towards design。

 to building that design， rather than writing a bunch of code。

 realizing you know like the design and then having to delete a lot of code right at the same time。

 It allows you to essentially work on building up a good design before you ever actually start having to code it up。

 right。😊，And so。What I would like you to do is close your computers if you have them open。

 close them。 And I want you to think about just with pencil and and paper。

I want you to think about an application designing a website for writing notes in computer science classes。

 Alright， that's the only prompt that you have。 And I want you to think about maybe with a partner。

 people around you， think about how would I or what would I draw out a design what that design might look like。

And so we have these write ups here。 We have kind of these papers。

 And so what everyone will do here is they will write。 you have your name and P I D。

 and it'll just write these in that way。 it'll be easy for me to scan。

 And you will also draw out a design。 right， The idea here is you don't have to make something necessarily perfect。

 But want you to think about what goes into actually coming up with the design from scratch。

 So the Ts are going to help me hand this out。 And when we're done with the class。

 youll also hand it to them in person。 So there's no grade scopepe submission today。

 you will hand them directly to the T As。😊，All right， everyone。 So great work here so far。 Now。

 what I would like you to do， you spent some time， of course， if you're not near complete。

 that's totally fine。 This is just an exercise。😊，To think about how you would start designing。

And so what I'd like you to do next is you may have already started this。

 but there are people around you。 And so I'd like you to do。

 And T As will also walk around and listen in to these projects。

 Just discuss briefly like why you chose your design， what features you added。

 What did you find important to include in your initial overall design here， so。😊，Well。

 we'll do this for a few minutes， and we'll come back together。 Ts will walk around。

 and I'll also be walking around to， to view as well。All right， everyone so come back。

 can come back together here。We saw some really， really great， great designs。

 some funny designs as well and。😊，So we will be， well be collecting these on the way out。

 but they'll be scanned into great scopepe manually by us。 So you will still have it。

 if you want to ever use it， for example， in the future， like future project， final project。

 whatever， you're free to continue iterating on the idea if you'd like。😊，But。What we just did here。

 drawing physically on paper is a very， very foundational step in our design and prototyping process。

 In fact， there's a word for it。 and it's called low fidelity prototyping。

 So what you all just did with just by drawing on paper with a pencil is known as a low fidelity prototyping。

 right And so all usually these type of prototypes R。

 is there just usually a rough sketch of maybe the Ui or some notes about a feature at a very high level。

 And it's often just done like it can be done on whiteboards。

 it can be done in physical pieces of paper can even be done on literally like a napkin， anything。

 right that's that's kind of that's available that allows you to draw in a free form way。

 And oftentimes most of the time actually， this is done in a way that's not digital。

 It's done physically on some sort of a paper or something like that。😊，And there's a term。

 term here that you may， you may hear again that low fidelity prototypes are what we kind of call inexpensive。

I'm curious what， what you may think or what do you think that I mean when I say that they're inexpensive。

 yeah。Yes。Thatest I am a person。exactly， yeah，'s perfectly stated， right。

 The idea is that these are something that it doesn't take a lot of time investment to make。

 And so that allows us that if we want to， for example。

 try a new design or to change something right we can very easily discard it and go to something new。

 we don't have to worry about all this time that was invested to create a。

 to create this prototype and then feeling that because we spend so much time on it， you know。

 either we have to stick with what we have or that it's very difficult to kind of go through the brainstorming process。

 exactly， right So low fidelity prototyping is always often the first step that we do because it is relatively easy to do and very quick to iterate on。

😊，And that is in contrast to something like high fidelity prototyping。

 which is kind of the next step， right So high fidelity prototyping is actually creating a more detailed mockup in some sort of a computer software。

 So ultimately， the design that you have in a high fidelity prototype looks a lot more realistic to what your site will actually look like when you're done implementing it。

 right So the idea behind this is once you kind of do a lot of brainstorming and iteration in your low fidelity prototype。

 then once you have kind of a final version on paper。

 then you can go to actually creating a much more detailed， more industrial version of that design。

 right because we don't start we don't want to start with something like a software tool to build a very nice design。

 because again， that takes a lot of time to create。 And so if you don't like your design after that。

 starting over and kind of trying new things and trying new designs can be difficult to do。😊。

And so the tool that is very popular for creating these type of prototypes。

 Some of you may have heard of this before used it before iss called Figma。

 So Figma is a very popular prototyping tool。 It's free。

 It's used in industry by a numerous amount of companies for creating high fidelity prototypes。

 These prototypes that look a lot more like the software that you'll actually end up creating。😊。

And so oftentimes， in a real job， you may have U I U X designers who will create a design in Figma and then hand it off to the developers to actually go and implement。

 right， So this is， this is used very commonly。The cool thing with something like Figma is that there's also templates that you can use。

 and oftentimes， different design systems will have templates that allow you to use the different components。

 etctera。 that are part of that design system。😊，So， for example。If I open this template link。

 this is the Figma template for a Sha C。 This is a free one。 It's very， very nice to use。

 So I'm gonna make this a little bit bigger。 Some of you may already， I see some difference。😊。

Different cursors around， right。 And so where I am right now， I believe， is just one page。

So if you go to the sidebar here， you can see， and this is a little bit small。

 See if I can make this a little bit larger here。Great， it's not letting。 That's fine。

 so on the side， you have all of these different types of elements。 So， for example。

 you have things like we， we talked about buttons earlier。 And so if you can click on buttons。

 you see all these different types of buttons。 And there's details about， for example， the size。

 M D versus S M， you have details about like the different style and colors that are associated with these buttons。

 And so the idea is， as you're making a high fidelity prototype。

 you can copy these elements off of this template and then put it into your own applications and their design。

😊，So， Figma or this。Sd Sien template is not the only template that exists for something like Figma。

 Material has one。 If you if you're designing ios apps。

 Apple makes a Figma template that you can use to design ios apps。 And so using Figma is a very。

 it's a very good skill， especially as someone， know as a developer who might be designing full features for their own projects you as you all may do and will do in the final project。

 using something like Figma is really， really nice to get a good sense of what your design is going to look like so that when you go ready to start developing and actually。

 writing code， you can write code to make a design based on what you have already drawn up。

 You don't have to kind of worry about designing and writing code at the same time。😊。

Are there any questions here。All right。So， in the end。With this in the final projects。

 part of your and that last note after your idea gets approved， you're free， though。

 to start if you already want， because most most project ideas will be reasonable。 But the idea is。

 as part of that prototype and what you'll end up presenting to us。

 you will create a Figma prototype。 You'll have the chance to work with Figma to use the Figma kind of components that we already showed to create a full mockup。

 a design of what you're going to try to build beforehand right So you can start off I highly recommend starting off with something like a low fidelity prototype first on paper and then work to working in a Figma after that to work on your design。

😊，哎。That is all I have， so once you as you are heading out。

 make sure that you hand your paper to the TA and we'll continue our design module here on Thursday。

😡，好。

![](img/b1a53b99c4b00c3bb01dd0a4c70f8832_8.png)