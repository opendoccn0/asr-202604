# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p14-Lecture-14---大语言模型文本分类--BV1iyPDzFENA_p14-

Alright， let's continue on with our exploration of large language models。

 We've looked at text generation and text summarization。

 Now we're going to deal with text classification。 So you've got text and how do you classify it。😊。

You can do the usual sort of zero or multiple shots at this。

 we're going to do mostly zero shot in here so we're not going to really give it examples。

 we're just going to say hey， take this email letter to a hypothetical professor and tell me what sort it is。

 we do give it at least the categories that we want to break it into。

We could do a few shot or one shot where we give it additional examples of letters， but for this。

 it really does quite well even with no examples just relying on what its foundation model actually knows So here I start this one actually I'm in GiHub。

 let me open this in collab。

![](img/1c84a62c4b4655be0100ff5fc06c5b99_1.png)

![](img/1c84a62c4b4655be0100ff5fc06c5b99_2.png)

There we go so I start here like I usually do where we have to get the open AI key and if you're using coab that should be in your secrets area。

 if not set the environmental variable on your own and it will get that be very careful about putting credentials inside of source code because。

You might accidentally upload this somewhere and then you're funding somebody else's use of。Of AI。

 All right， text classification， so。Large language models have really revolutionized this field。

 I remember you've seen many， many spam classification examples using a variety of techniques now this is this is really pretty。

Pretty advanced。 So I have here a couple of emails that。

I have stored here where they're just the typical types of email that an instructor at a university might receive。

And this code just basically loads them and you can see a sample one the first email。

 De Professor Larsson， I am Alex Shan leader of a T Nova in the data challengeenge spring science。

 by the way， these were all generated with JenAI so basically these these are just kind of some requests that a student might send you or others。

 I mean。Instructors get lots of lots of emails so here are。Um， basically。

 I just quickly sort of categorized them into the four。

 at least the four most common ones that I get。Sam， just marketing， they want to sell me something。

What get tons of those faculty so faculty announcements oh we're having。

We're having a happy hour somewhere or here is some new procedure that we really want you to follow。

Different things like that help students basically asking for help on assignments。

And then letters of recommendation， these four are really kind of the lion's share of my request。

And then other， I tell it other if it just can't figure it out。So here。

You can see that it is going through all of these emails and I think I have 10 of them and it's classifying them well。

 the first one was spam then other。And things like that this is slightly out of date。

 I do need to fix that is using GP4 turbo before the semester starts。

 I'm going to go through and make sure everything is using GP 40。

40 mini this one wouldn't be too expensive， but G40 mini is smarter and it's less money。

 which is an awesome combination。 And here basically is what I'm giving for my prompt。

 Classify the following emails either spam。😊，And I I define each of these or other so this is kind of one shot ish because I'm giving it some information if I didn't tell it I could tell it just spam faculty help or letters or recommendation and it would figure it out as best it could or I could not even give that。

But then I wouldn't know how many classes I want these these kind of things and then I basically say here here is the。

And then I also tell it if if you are given an email where it's a student asking about assignment。

 give me。Try to tell me what what assignment they're asking for so here I go through all 10 of these and I use that second prompt when I find an assignment so if it is an assignment then I find out which assignment number that actually was and here you can see it goes through all of these it says email one is a letter recommendation email2 is a question about assignment 7 email6 is something else entirely。

And email 10 is something else entirely。 And this is another one that I put together， which is。

 which is kind of often you'll want to classify， you'll want to pick out names in this and often。

If you look at this is an interesting movement， this is the， I am not a not a typo。 So certain names。

 If Microsoft or Google doesn't particularly recognize it。

 Your name will show up as a typo with the little red underline。 and that is kind of annoying。

 It's like， okay， I am not a typo。And it they show you some of the。

 they used to have it right on the front page， but they used to have some of the most common names that there are a decent number of people with with this name。

But， it just can't figure。That out for whatever reason。So I used a bunch of these in here。

 SMma and Zara have been friends since college after graduation。

 they interviewed with Priti for a job at and I made up so I made up a lot of names and here both of companies and I was kind of mean I some of the people I didn't give them a last name and I intentionally made a mistake there and did not capitalize it。

 so I wanted to see okay for this type of thing can the large language model figure out using context which of these are names and which of them are not。

And you'll notice it picks out all of those names and it gives them to me even though these are not real common names。

 thank you for watching this video and definitely like and subscribe if this was helpful to you so that you don't miss other things from this course and other AI projects that I like to take on thank you for watching。



![](img/1c84a62c4b4655be0100ff5fc06c5b99_4.png)