# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p18-Lecture-18---生成式人工智能系统--BV1ToXHBuEhw_p18-

Alright， everyone， welcomecom back to another lecture of Com 4，26， modern web programming。

 This is lecture 18。 Gla to have you all here on this rainy day。

 I know it probably took a little bit more effort today to， to get here。 So appreciate it。

 We're going to get started with some announcements， so。😊，If my。If this will connect and if not。

 that's fine。Let's see。Nothing is clicking anymore。There we go。Alright， so the first announcement。

 apologies。 So if you noticed if you're looking for a lecture video for last week。

 what actually happened is about 15 or 20 minutes in。 the mic died。

 So there is pretty much 55 minutes worth of no audio at all， which I don't think is very useful。

 So what I did do is I linked here last semester's lecture video。 It's approximately the same。

 There are a few differences in how we manage the database。

 But you can kind of the main content regarding web sockets and real time is still the same。

 So I would look at that， if you need to， you can disregard any differences you may see。

 And so hopefully from here on out， all of these， all of the devices I've tested should be connected so that we don't have this issue again。

😊，Another note is midterm is next class， which you all have already seen the information regarding that has been out on the website。

 There were practice questions already there for the Web up architecture section。

 another practice assignment in grade scope for react。

 and then also some details about kind of the motivation questions and etc that are good to practice there so。

Keynote here。 do not stress。 I know I've found out throughout this week。

 how much has been going on in other classes。 I think we're hitting the point。

 We're hitting the pain point of the semester where everybody is kind of doing things at the same time。

 which is very unfortunate。 So I'll say here the exams really 10% of the grade。 right。

 You have a lot of the resources already to study for it。 And also in this class for example， a 0，1。

 a 0，3， a0，4， the final project and probably even a 0，6， there's been some form of extra credit。

 right on the assignments。 So all of that you know， will help to balance this out。

 So I wouldn't I wouldn't worry about it too much there。 So next Thursday， we have that。

 It's the same format kind of as the previous one。s you have the full 75 minutes to take it。

 You may not have to use it， though。 So we'll see。😊，And then some notes here。

 So or we always do Friday。 Also， I want to clarify because someone asked a good question about this the late period。

 When I say there's a three free late drops。 It's not just 72 hours， it is literally three full。

 So you can submit three assignments two days late and that will be all dropped。

 So it's not just 72 hours， it's kind of the full late period。

 you're allowed to use And so that is all there， the late period is still here。

 So feel free to use it。 if you would， if you wish for this particular assignment given the way that the schedules working。

 We'll be talking about final projects as well actually at the end of class and what that will look like。

 given kind of the way that everything is is moving in this semester。

 it would be very hard to kind of move this due date along because it will truncate the time for remaining assignments and make that one more difficult。

 So we're kind of trying to balance it all out here。 this assignments been open for two weeks。

 a bit longer。 I think six days longer than last semester。 So yeah question。😊，挂了。

I am David will be here。It should be。 I will。 I will double check their details。 I。

 I'll show the details afterwards， yep。Great， and then another note here， just for those。

 So to kind of help out here， there was a dozen or so missing preread submissions。

 I've just gone ahead and reopened it。 So if you didn't submit yet。

 please go ahead and do so that way don't have to worry about those five points。

 Any other questions here so far。😊，Great， al right。 So again。

 thank you for your good work so far throughout the semester。 I know it's been a lot。

 but we're we're getting to a point where we're being able to build really exciting。

 largescale applications down in this class。 We've done。 We're doing Or。 Our next assignment。

 we will see the same thing and we'll be building up to final projects。

 which will be really cool to see。😊，All right， so again。

And kind of I already already mentioned that as well。 Remember about the late drops。 So again。

 we are this is the last day kind of of the backend module before the exam。 I will note， though。

 today's content is not like it's not on the exam that was already， I think mentioned last week。

 but just to just to be just to be sure there。 So we're rounding out the module。

 And we have been discussing kind of a lot about infrastructure features， right。

 backend infrastructure that helps us to power our web applications。

 We started talking about databases。 Datas help us to store actual data for our applications。

 have that data persist between， for example， different times of user logs in or on different devices that were're able to access this shared resource of data all in the database。

 we also kind of talked about Oms and how we can interact with a database using a tool like that。😊。

Authentication， we talked about keeping track of users， right。

 making sure that maybe if certain resources or certain API routes are protected。

 there is authentication as a layer， which， which allows to make sure that only those that you want or those who have signed in are able to access their own resources。

We talked about storage。 So how do we actually keep track of user uploaded files， for example。

 images or even other types of files as well。 You're using this in Orle for uploading profile images as well as post images。

 So we've talked about storage。 And then finally， we have talked about real time。

 So using web sockets， that's what we did last lecture to essentially enable these realtime updates in our applications。

 So， for example， remember， there are three main types of real time that we talked about last time with Superbase。

 One is just broadcasting a message to everybody。 another listening to a database change。

 And so in real time， if a row in a database changes， it's streamed down to the different clients。

 And then finally， presence。 who is all online at the same time。 So with that。

 we just have a bunch of different devices connecting to the server with a web socket that allows us to keep track of who is actually online currently and who is not。

😊，Any questions here so far？Perfect。And so familiarity with all of these classes of tools is very。

 very important。 And it is used in all of these a large scale production web applications， right。

 So both in maybe personal projects that you might want to work on， but also in industry as well。

 if you go and work for a company， you will see a lot of these。

 if not all of these things in in large scale applications。😊，Now， more recently speaking。

 this is kind of in the last three ish years at this point， maybe a little bit more。

 but around there， another class of technology has become very prevalent。

 and a lot of developers are having to end up using this type of backend tool in order to power certain features in their applications。

 And that is， of course， generative AI is AI systems。 So generative AI has been， again。

 something that a lot of different applications are trying to implement in some way。

 maybe some features that help the user etc ceter。 And so it is unlocked a large set of new possible features for applications。

 a lot of textbased operations before would have been very difficult require a lot of advanced natural language processing machine learning models that developers would have to build。

 But now with these general purpose， generative AI tools working with text data is has become very easy。

😊，And the possibilities of what you can do with that type of data is endless。

And so companies across all different sectors not just the tech industry， other industries as well。

 have been racing to use and adopt these particular features in applications that they use So it's not just we think of kind of the most common。

 maybe bots and chatbots that we see or maybe certain apps like I would assume Zillow， for example。

 which is a house shopping real estate app， they have generative AI now。

 there's a lot of different features， but also other applications， for example。

 internal applications used for inventory management in large companies or perhaps agricultural applications。

 there's a lot of these software that they're building in various sectors。

 all of them are being are utilizing these systems。

 And so it's important to understand how to how to use these。In addition， another key thing。

 if you talk to career services in our department， they have stressed this as well to a lot of us as instructors is that companies are。

 know for better or worse， right， they are expecting a lot of their new hires to have some sort of experience or some sort of knowledge using these tools because a lot of the features that they're implementing currently and that they're hiring for。

 often use some of these some of these systems， and so it is important for curriculums like 426 and others to kind of introduce this in a way that makes sense so that you all have real-w practice with these tools。

RightAnd so in 426， we have a unique opportunity to show how we can actually integrate these particular systems as features in our applications and because we've been building these false stack applications。

 we've been talking about using these different backend infrastructure systems。

 like databases and storage and web sockets and generative AI is just another category in in that bucket。

😊，But it's also important for us， right， to stress important considerations and pitfalls when using technology like this。

 It's new technology。 And there are a lot of cases where you may have very unexpected results when you're working with something like this。

 And we'll see kind of what that all means， and how， in a moment。And also。

 it's very important to develop a bit of an understanding of how these tools actually work。

 because we think of these， we think of generative AI oftentimes as something that is kind of this magical。

 allknow entity that， you know， you ask a question， it spits out the correct answer。

 But that kind of loses a bit of understanding of how these things behind the scenes actually work。

 and what you should expect when you get some results from， from that。😊，Questions so far。Great。

So generative AI will start with a bit of a definition here， Right， So it is just any system。

 It generates new content， right， So that's the generative word here。 We are generating new content。

 whether that be text， some cases， images and even video recently， right based off of some user。

 some user prompt， some input into the system。😊，You have some sort of model。

Which I'm representing here as kind of a box。 This model is what takes our input， the user input。

 which is maybe this prompt， and then generates some new content as output。 right。

 So we have some input prompt。 Maybe that's a question If you're asking Gemini or ChatT a question。

 and then what it ends up spitting out to you at the other side。

 I this new content that was based on the prompt that was already already provided。And so。

A lot of times。RightWe often treat generative AI tools as kind of this black box。

 right It's like this magical tool that just does these does these things。

 And we don't really have to think about what goes on inside。

 And that oftentimes ends up reinforcing a lot of misconceptions on how these tools actually work and what they're really doing behind the scenes when you ask a question。

 for example， and then it prints out some response to you。

 And so this as I've already mentioned before， it leads to also incorrect expectations。

 So if you're not really familiar with how these tools work。

 what you may expect as an output and what you may expect from this model may end up being a bit different than what you actually end up getting。

😊，And so the key， the key thing here is， of course， generative AI is not magic， right， Otherwise。

 it wouldn't， it wouldn't exist。 and we wouldn't have， we wouldn't have these systems in place。

 And so modern generative AI tools like Chaty BT utilize these models called large language models。

 something you have definitely heard of at this point stands for L L or it's acronymmed as L LM to generate responses and create new content based on some input。

 some input prompt。😊，And so all an LL M is is another kind of a definition here。

 It's just an algorithm。 right， So it's an algorithm that performs a large variety of these natural language processing tasks。

 right， because we're working with language， real language as input and output， right。

 So we're working with natural language。 And it allows us to do different things， recognize。

 maybe translate and predict and generate， of course， new text based on some provided prompt。😊。

The word large here is emphasized because these models。

 this algorithm has been built around and trained on very large， astronomically large data sets。

 when I say astronomically large， literally all almost all of the text data on the internet in books in physical media have all been inputted in to these models to try and train them to give the best output for。

 for a prompt。 and these algorithms simply extract meaning from some sequence of text by understanding the relationship between words and phrases within that particular within that particular input。

 as we're using just we're using algorithms to figure out kind of， these relationships。

LLMs are not the only thing。 We also have things like LVMs， large vision models。

 There's various other things as well。 models that are work with kind of generative。

 generating different types of content， not just text。 You have images， you have videos。 For example。

 I think Sora was what was recently。 There is some release of that。

 people making AI generated videos， that is also an algorithm， except the output there is not text。

 It's actually some video。😊，喂。Any questions so far。Yeah。Fear that Mr future doesn't use in API。えた。

Good question。It's very common that so you're saying like the main providers。

 right that we have like open AI。 most of the companies are using those models because those models are trained on the most amount of data。

 There are some cases internally， some companies may try to train their own model。

 meaning use their own specific input or they might kind of pass their input into a maybe enterprise version of for example。

 open AIs model or anthrops model。 But I would say a lot of the apps end up using those main providers。

 Yeah， it's kind of the same situation， with AWS。 and with Azure and other things。

 And we talked about we end up having a very small amount of a very of tools with a lot of usage because these particular companies have done a very good job with training these things。

😊，So what I want to talk about here is how LOMs actually work and what happens behind the scenes when you ask a question。

 because what it ends up doing every single time is a bit maybe。

 maybe a little bit surprising to think about all the the main kind of what ultimately LLMs are doing is we take some number of tokens。

're going to talk about what a token is in a moment。We pass it in to the language model algorithm。

 and we simply generate another token。RightSo what we're doing。

 we're taking in a sequence of tokens and we're generating one new one that we're predicting is going to be the most likely next token。

What is a token is a good is a good question to start with here。

 So all a token is it is just a unit or chunk of text that is used by these type of models。

 They're usually typically so short words， for example， for example， here。

 is so cool or often their own tokens。 larger words maybe be split up into multiple tokens。

 depending on meaning。 So typically these tokens are maybe similar in linguistics to like aium right So it's a unit of a meaning。

 oftentimes punctuation is also used as its own as its own token right。😊。

So there's a link here that I think would be interesting。 So if you have this link。

 you can click on it。 This is a token visualizer。 And what it allows us to do is see how text is often split up into different tokens。

 This website is a little bit old or， as you can see， because we do not have kind of G 5 and Gemini。

 But if I use G's4 model， I can type in some text in here， like hello world。😊。



![](img/5d4779235a46849d89f8090599b372c7_1.png)

![](img/5d4779235a46849d89f8090599b372c7_2.png)

Welcome to Com 426。And you can see here what is， I'm， I'm not sure why there's a。Why that's there。

 but you can kind of see that our text that we type in is ultimately split up into into these tokens。

So you can see here that 33 characters of text was split into nine tokens。

These tokens are a kind of our base building block or base measurement of text when it comes to a large language model you'll often see and we'll talk about later as well。

 they sometimes charge based on number of tokens generated and so token is kind of that key it's like that's a unit of measurement that a lot of these companies end up using when it comes to kind of quantifying input and output to a model So you can see here we have where every single word was a own token but again。

 if I do something like generative AI is so cool。😊，Right。

 we end up splitting one word into multiple tokens。 So it is possible。 And this is based off of。

 again， some meaning， length， etc cetera。 that ends up determining how this is separated。

 You can also press show example。 And here's a very long example and showing how these this particular paragraph here split into 96 individual individual tokens。

Okay， so you can see here， there's also some description， right。

 a token piece of text that a model reads at once， all right。Questions so far about tokens， yes。

Right。based on the amount of the stage and they with the answer yes。Like really like long answers。

Is there any motivation for them to give you like to precise？Good information。Good question。 I do。

 I do suppose that could be exploited。 I think though a lot of times， though。

 when you have not only is it pricing， the reason also they charge is because there's a lot of computational loads。

 So even if， if they're generating a really long responses， then it might prevent them。

 It ends up increasing the amount of energy that they're using。

 and end up maybe preventing other people from using it and， of course。

 the entire thing of competition， ifs， if one provider is not doing it another is。

 everyone would go and use the provider that gives that says better pricing。

 And so it's kind of all of those things come to play to kind of keep it level。 But good question。

 yeah。😊，Do they algorithmically decide when a word open up or is that a？Yeah。

 so this is all algorithm this is all done algorithmically。 I believe。

 And actually a good thing to note here is depending on the model。

 So models may have different ways of doing this。 So you can see that by switching to Lama。

 for example， we our tokens。 it went from 96 to 105 because they they provide other things。

 like you can see the word tokens was split into two with this Lama model with G。

 it was one single token。 So it really depends on the model and the methodology that they use。😊。

Good questions。All right。So that is kind of the， that helps us to describe what。

 what tokens ultimately are， right， So they're just these units， units of text。And。There we go。

 And so again， when we talk about this idea of how large language models work。

 text generation happens simply by we take a certain number of input tokens here。

 And our model will then predict what should be the most likely next token to follow the input。

 So if we have for as input， the model is going to figure out what should be the fifth token based on what has been provided before it。

 So a visualization of this that might be helpful is something like this。

 So you can see here that let's say we have the sentence right。

 keep common carry on as as kind of our baseline。 we pass in。

 keep common carry for different tokens into our model the model is going to produce something like this。

 where we have some sort of probability to a list of tokens。 So in this case。

 this is artificially done。 So this is not based on any particular model。

 this is just something I've kind of drawn as an example。 But you can see that we'd have。😊。

HaveProbabilities associated with next tokens， and the model will choose one of the most likely tokens that should be the next one。

 So here you can see in this case， I've said that maybe there's a 72% or yeah。

72% chance probability that on is the correct next token。 And that's the one that we should return。

 And the model will select that token。And simply generate one one token back。Right， now。

 you're probably wondering。That， you know， well， our responses a lot longer。

 It's not like gene models just give you back one single token， right， And so how this works。

 This is an iterative process。 So the way that the models end up creating a long response is simply performing this over and over again。

 We start with one token， we generate the next one。 Then we take the input and output。

 we cancatenate it together。 We pass it through the algorithm。 we get back a next token。

 And we repeat this all the way until at the end， it would output some end token。

 which says that this should be the end。 We're not going to continue generating more。

 And then what you're left with at the end is a stream of tokens that is your response。 right。

 So for example， when you type something into chatgBT and you press enter right。

 It's it's kind of writing out as it's going。 This is what it's doing。

 it's calculating what the next token should be at every step。 And then at the end。

 you have a completed。 you have a completed response。😊，After。The model is done running。Right， yes。

Good question。 So this would be based on， and I should have included it here。

 There would be some prompt。 So the user would maybe ask a question。

 and then that would be used as kind of our the first many tokens。 And then from there。

 would generate more， yep。😊，Good question。Any。Other questions here。All right。So again。

 large language models。 And when I say large language of models here， this is the standard models。

 So you might be thinking of reasoning models， which perform ultimately the same thing。

 but it does it a little bit differently where those are like。

 I think G 5 or I think there's like0 one or something。

 I forget what the terminology is one of those are what they call reasoning models where it kind of is spinning its thinking in quotes right before it ends up producing a response。

 and all that does is is actually just behind the scenes。

 creating a bunch of notes to itself before it ends up giving in answer。

 So it's essentially giving more tokens as input so that it kind of gets it works。

 it tries to work through the answer。 you might have multiple of these running before it chooses what the best stream would be So reasoning models are a lot more sophisticated than our traditional kind of regular fast AI models that we use。

 But there's a lot of proprietary algorithm that end up going into that， right。😊。

And so LLMs generate text token by token every time they are determining what the probability should be of the or what what token has the highest probability of ultimately showing up next。

 And that's the one that it ends up choosing。And so these probability distributions， where。

 for example， we have four tokens as an input。 We have some distribution。

 where we have all these probabilities next to tokens。 This is the unique property of the model。

 So this is why asking different models， different questions will maybe get different responses。

 because these models are trained differently。 So these probabilities that we kind of mentioned here。

 these probabilities are determined based on the training that the model ends up going through。 So。

 for example， there's been a long running and I haven't looked at any benchmarks recently。

 but the long running assumption for example， has been that the cloud AI model has been better as been the best at coding and programming。

 And that is possibly because when they were training this model。

 they ended up passing more potentially programming more code into the training。

 they may have spent more。 they may have weighted it slightly more to that input。 And therefore。

 the probability model that it got back， ended up being more correct。😊。

RightAnd so this is all dependent on how specific models are trained by whoever trains the model。

 right。Let's go back here。Another thing to note， which you might be wondering is， okay， right， Jay。

 if we have something like this， and I'm saying that we have some top probability of that we have that we have generated。

 Well， then why are when why do I， if I ask the exact same question to the AI model。

 why do I get different responses every time， right。

 Because if we're just choosing the best probability every time。

 why are our in outputs different right， and vary。And there's an internal kind of。

Metric here or parameter called temperature that these models have。

 And temperature essentially is what is kind of denoting maybe what the word we would say here is creativity。

 right， or how much variation can we have with different runs of the exact same prompt。 right。

 So what will end up happening is maybe the top rank token is not chosen every time It might choose one if maybe the top 10。

 top 5， E cetera。 every time to get some variation into the actual response。😊。

And so there's a great link， I highly recommend opening this up， it's called this Google AI Studio。😊。

And if you open this particular link， there is a good amount of there's a good amount of information here。

 I don't know what nano bananaana is， but maybe that's， that's an image。 image generation model。

 This， This looks new from the last time I opened this。 But there you go。

 So that's another model play around with。 You'll see on the side that we have actually a temperature knob here。

 The AI studio is very nice because we can ask different questions。 And。

 and we can kind of see what our output is right， So， for example， I'm going to ask a question here。

 in one sentence。😊，Explain server side rendering。Right， and I run this model。So this is using。

 I believe this is set to。I'm not sure what model is this。 Well， let's see。 We'll run it。 right。

 So we get some response from all model， right， So it says is a technique that renders a client side javascript application on the server and sends a fully rendered page to the browser。

 right So this is something we talked about。😊，If I were to ask this exact same question again。

 though。Right， so let me paste this in， right？Actually， here， here， we're getting the exact same。

 getting the exact same thing。 I believe。 I if I maybe made like three sentences。 So in。

Three sentences explain service side rendering。I ended up with something larger here。

 And let me see if I copy and paste this again。 if I get a different response。

 because typically you would。So let's run this。Unless there's some seed that's set。

 but this should be。I think this website is， wow， okay。

 I think we're having some technical difficulties here with pasting this in。But there we go。Right。

 so these， these actually do look the same to me。 So it's possible that when they set this。

 typically what you do and what this example would show is we and this worked before。

 But you would set your temperature to 0 and you would run these particular questions and you would get completely。

 you'd always get the same result back。 it's very possible， though。

 that given this particular set up here， they may have some sort of seed set。

 So if you it's essentially using the same randomized it's' using the same。Settings every time。

 I would recommend though playing around with this， typically this temperature ranking。

 as you can kind of see here when you highlight it over they call it creativity allowed in responses when your temperature is set to0 every time。

 And if we tried this with a different model。 It probably work。

 you should get the exact same output every single time。 with your temperature much higher。

 like set more towards one you should ultimately get kind of the same or you'd get different responses every time。

 So during the break that will have coming up， I'll see if I can get a proper example working here with Google's AI studio。

 But I recommend trying this out as well。 And you can use。

 I believe even open AI may have certain kind of settings that you can play around with。

 I'll see if I can show that later。 But again， Google's AI studio and other tools like this or a great way to play around with different metrics So if you can see there's even advanced settings here you can see here。

 Here's another。😊，One right where we have probability threshold。

 so this might be saying that what is what are the tokens right we have probability of what the next token should be。

 let's select a certain range of which tokens to allow and so this is a nice a pretty nice tool to use。

😡，Any questions。Here， so far。All right。So one thing that I'd like you to。

 to spend some time on here is to think about what might happen or what problems may arise if。

Assuming now， now that we know how these models actually work。

 where they are generating just one token at a time every single time。

 maybe we're choosing a kind of a random token from a top certain range of best tokens。 Well。

 what problem may arise with this particular approach when it comes to the output that we end up receiving。

 So we'll spend a few minutes on this， and then we'll come back together and， and discuss。All right。

 everyone， thoughts on this particular question here。Got very， very quiet all of a sudden any。Yeah。

Be wrong purpose， because I guess temperature。But to make it difference something。Yeah， exactly。

 yeah so。That is the main， main thing there。 You could choose the wrong token。

 And then if you choose the wrong token， your response would be incorrect。 You wanted to add， yeah。

I feel like really small。PPS。Another， other smaller than than's not。Exactly， yep， so all of these。

 the problem here， right is kind of this idea that one wrong mistake somewhere can propagate and become a much larger。

 It can。 we can have a very， very large divergence from what the correct answer should be。

 If anywhere along the line， one token is chosen incorrectly。 or， for example， we， we。

Maybe if our temperature is too small and then we get kind of pigeonhole into an answer that is not actually correct。

 right So this is where this terminology of， which you've probably also heard of in the age of AI or this idea of hallucinations。

 So LLMs can very easily and very confidently might I add。

 This is a very important thing to be aware of。 hallucinate the idea and whenever hallucination。

 this terminology is essentially just describing when an LLM chooses the wrong next token somewhere in this in your output generation right So the LLM's prediction for what the next best token should be ends up being wrong。

 and this can throw off right an entire response， because if just one next token is chosen incorrectly。

 that wrong next token is then used as input for the next token and the next token like so， yeah。😊。

Yes， so this is how。A majority of our kind of the regular models， the regular models work。

 those reasoning models， as I was mentioning， the ones that kind of stop and think through。

 there's more iterations and more things that happens behind the scenes， y。So this can be visualized。

 something like this。 So let's say that I'm trying to generate you probably know what I'm trying to generate here。

 right the classic the quick brown fox jobsbs over the lazy dog。

 Let's say somewhere along the line like right here we ended up choosing the wrong token Once we choose that wrong token。

 that wrong token is then added as input for the next generation and this may generate a new token that is is now based on the wrong input token and we just continue adding more and more incorrect tokens so it takes any of these tokens anywhere along the line in your response for one token to be chosen incorrectly。

 may end up causing a very big deviation， right we didn't just get something like the quick brown fox bot the lazy dog we didn't get that。

 we ended up generating something that fits more bought the new video game fits a lot more with that word bot because that was a token that was used as input。

😊，See a very big divergence from what we may have expected as the correct answer。Right。

 so one incorrect token can essentially corrupt the rest of the response and cause it to what we call hallucinate。

 right， where it just produces the wrong answer。And you can see here what that difference might end up looking like。

 Now， it's very important to note here because， and actually， I have this on the next。Next slide。

 most of these models cannot detect， right when they have hallucininated。

 There are some cases where you may ask certain more autonomous AI， for example。

 they called these agents， which are just like the self-running AI systems where they might look at the previous response that they generated and then run that through。

 like was this correct。 And then they may say， whoop， sorry， I said something wrong。

 Most of the time， though， there's never kind of like this。

 it never when you ask a question in chat BT。 and it produces a response。

 you don't often get a correction response after the fact saying actually。

 what it generated was wrong。 So they cannot often detect or alert the user when they have a hallucininated。

 And so the ultimate kind of the ultimate t jar of this is that models will behave as though they are very confidently correct。

 because they just they output and answer， when you talk to a human。

 you may be able to get some intuition right， if somebody is。

Doesn't know what they're talking about or is kind of saying the wrong thing， right。

 a human may kind of stutter a bit。 may I'm not fully sure， but cetera。

 That's kind of what a human does。 A model has just answer answer the question and move on without any regard for whether it's correct or not So and that is。

 again， because of the way that it works where we're just generating All of these things ultimately just come down generating the next token every single time。

 And so whenever you are using AI tools or models or anything， you cannot just directly trust。

 always what it is saying。 There have been many cases where in the past， especially in the beginning。

 where there can actually be very dangerous implications for something like this where people rely on models。

 for example， for medical device or sorry， medical advice cases where people rely on these models for。

 for example， there's been cases where people are using it。

Kind of for therapy and advice for social settings and interaction， right。

 And these are just not necessarily things that you may want to trust。

 an AI model's word on how to you know on what it says you may not want to trust that。

 right So this is， again， even though these models seem like they are always kind of this clairvoyant thing that is that is giving you the right answer。

 all that's happening behind the scenes is just it's choosing tokens based on probabilities based on an algorithm。

 And so that if it if that model is either trained poorly or it's not seen something of that before。

 it could very easily select the wrong thing。 And so it's very important to kind of be aware of that when using these type of things。

😊，Any questions here？Oh， yeah。😊，Do you like temperature relative。

Not think like the most proable best。It。Increasing over policelic in Asia are increasing more not exactly。

It could， and it could do both。 So it's very possible， right。

 And I could actually kind of draw because this is what believe someone in the front row was was talking about this is where let me grab。

 right， let's say if we have some sort of graph。And this is a very poor visualization。

 So I apologize here。But you can imagine that if we have some graph and then maybe green is like。

 what hour。You know what our correct answer would be， maybe based on some probability。

 What could very well happen is if you're constantly choosing the best， the best tokens。

 you may end up getting somewhere。 And I'm not really sure how I'm going to visualize this too well。

 But if you're choosing maybe all of the best tokens all the time。

 you may end up kind of pigeon holding yourself into whatever it thinks was the best or whatever the best probability was。

 It's very possible， because when you have no temperature right， there's no variation。

 it's always going to select the same thing。 But if that same thing that it produces is incorrect。

 then it will， then you actually may have more hallucination。

 because if the range of correct answers。 like， let's say maybe a better way of describing this here than how I've drawn。

 whoops is like。 let me erase。A racese， era race。 There we go。

 Maybe we have some range of correct answers， which looks something like this。

RightWe have some range and the best answer where you choose with a temperature， maybe of 0。

 where it chooses the same answer all the time， could be like up here where it's not actually in the range。

 And so if you choose something with， maybe we don't choose the best token every time。

 Maybe some is like we choose 90% probability or like unless。

 maybe we end up somewhere in the correct range。 right。

 So it's kind of you can pigeonhole yourself if you don't have any variation。 And again。

 if you have too much variation， then you could also kind of get out of that range。

 So these are all things that are very important to kind of。Kind of consider。 and different。

 different models。 That's the reason why models have variation in them。 like this temperature value。

 Some people can， can kind of tune that depending on maybe a type of question that they are。

 they're trying to answer。 Yep， very good。Question。Any other questions here？All right。

There are many models， and many of you have probably tried。

Many of these throughout your time recently， right So many different models to complete different tasks。

 you have G， which is openaiIs model。 This is the one that that really brought this to everybody's kind of minds recently Gemini from Google Gemini is very good because we'll talk about they have a pretty good。

 they have a pretty good free kind of free tier。 and they have very good pricing。

 Also probably because Google is an extremely large company where they can afford to undercut and try and maybe even lose money just to beat the competition。

 right So that's the reason why Google's models are pretty cheap。 And then Claude。

 which is one from anthropic， very popular models， especially amongst developers because Claude has been is pretty good it's typically in the past。

 at least according to benchmarks has been the best for actual generating code。

 And I will say anecdotally whenever I work in programming languages or ask a question。😊。

Language that's not necessarily mainstream。 So， for example， Python， Typescript， jascript。

 very mainstream， most of the models do a very good job with it。 But if you are。

 and if any of you're an app team， you might know， Swift for ios is one where actually a lot of times and you ask G or Gemini。

 it will give you it's more likely， at least in my experience to give you the wrong answer than something like Claude。

 know if maybe aixir， for example， in real time， if you're working with that。

 definitely you may experience some issues So also the quality depends on how much code has been publicly scraped by these companies。

 and there's so much open source， free Python Tyscript projects that it can read and use to train the models。

 But a lot of apps are close source。 And so maybe the Swif language there aren't as many examples out there。

 therefore it's less confident on getting those answers right。 But again。

 that's a bit of digression there's all these different models that we can choose from。

 And kind of as。😊，Was mentioned on the left hand side here at some point companies， these companies。

 Google， Open AI Anthropic allow developers to use their models to generate a content。

 you can call an API and you can pass some input into the model and then you get some or you get some output back kind of in the same API type format where you you would make a request to the。

 let's say open AI server， that server would have the model running on it。

 it would generate a response and then send it back as a response So kind of a similar model to what we have talked about before。

And。Again， as I mentioned at some point， this is typically expensive。

 If you're building an application that is used by thousands of people and thousands of people are using this AI feature。

 all of those requests are going through these servers and it ends up amassing to a very large amount of usage right And so they they will charge these companies will charge based off of usage。

 often by number of generated tokens， right So tokens are kind of that building block that that unit that they use to measure。

Good news is for you all through and big courtesy to UNC。

 which has spent a lot of they have an entire part of IT S now that is dedicated to essentially giving tokens out。

 you will have free access for features in this class to the open AI to these open AI servers to generate responses for features in your project。

 So in your final project， you'll have a chance to use this。 So courtesy of UNC。

 everyone will have access to this。 and there'll be more details about how to use it。

 But that is something that you won't have to worry about in this class kind of usage。

 you will be able to at least that's what they've told me。 it maybe if somebody over overshoots。

 they'll send me an email。 but I don't think anyone reach that point where you overuse these So you'll be able to use these in your projects and actually use these models in for features。

😊，Now， the question I have is， how does this work in the context， right of our diagram。A very。

 very famous diagram， this point that all of you if you've been maybe reviewing for the exam you've seen。

 right， we have three different parts of this is our three tier architecture that we've been talking about。

 We have the client side over here， the front end， we have the server side， the back end here。

 And then you also have some data server。 So for your projects， this is the setup for example。

 with Orle。 This is what it looks like。 You have you have your next step that runs whenever a user goes to your page。

 You have some server here。 You also have drizzle right。

 which is sitting on this side for querying the database that you have seen。

 And then we have superbase， which provides us a database， and it provides us cloud object storage。

 So you can have uploaded files in there。 so。😊，I we can now add another example， right， Again。

 all of these things that we're working with。 These are all servers。

 and we are all communicating between these different servers and and clients whenever we're building these types of apps。

 right So maybe here we have open AI open AI server where G 5。

 let's say this the current model is running。 And we can then make requests to this model。

 that when a user。😊，You know， let's say there's a chatbot feature in your website when they ask a question。

 that question can be sent over to open AI， and then open AI can give a response。

My question that I want you to think about for the next three or so minutes is which part of this diagram of these three options here here and here ends up actually connecting to the open AI server。

 So if I were to draw an arrow like I have two arrows already。

 where would I draw the third arrow between what two boxes here to connect to the open AI server。

 So spend two to three minutes on this and then we'll come and discuss discuss it from here。

 think about this。Okay。All right， everyone， I think we're people have gotten a bit quieter now any。

Any。Thoughts， actually， let's do it because I think fishing for one volunteer will be difficult。

 So raise of hands， if you think the client would connect directly。Alright。

 Ra of hands meeting think the server would connect directly。 great。 then Superbase。 Allright， great。

 So you all are correct。 The arrow would end up going。

 right between the server side here and open AI， like so。😊，The reason is because， again。

 just like with our database， it's the same problem is that whenever we're given kind of whenever we contact open AI's server。

 we have some sort of， they give us some sort of API key。

 some essentially password to be able to use that service。

 and if we had the client directly contacting the server， well， that particular。

 the ability to contact the open AI server would be leaked as part of that jascript that ultimately ends up on the client side right So when we fetch all the jascript down if if。

 okay， so the arrow here I'm drawing as a hypothetical。If we had some sort of arrow like。

 so that means that sitting on the client， there's some jascript code that's able to access this server。

 which could be abused， right， If someone found that out。

 they can just hijack and copy that code and use essentially your， your payment plan to。

 to do whatever they want， which is not good right， So very good question， a very good thing here。

 Now， one thing I will note And this is not something that we're necessarily going to。

 at least I don't think so， but we'll see in the next assignment。Maybe。

 but one thing I want you to think about is。You know， in an app， like open like Chaty BT。

 you see tokens appearing one by one。Right， so as you talk， it's like writing it out line by line。

 It's not just you ask a question。 you wait a few seconds。

 and then the entire text blob appears there。 right？ So how do you think we might be able。

 if we wanted to， let's say， recreate chat GBT。 How might we be able to have that text kind of streaming in as it is as it is generated。

I know you said it。 I want to say whatever Web socket。 exactly。

 So this is an example of a connection to what we talked about last time。

 right So if we have a connection and thank you， by the way， I appreciate it。

 So we have some sort of arrow from here to here。 And let's say we make a request。

 our clients makes a request。 that here is my prompt or here is my message。

 generate some prompt based on this。 we can have an open web socket connection from here to here。

 and we can then stream as tokens are generated， and we can just put it down the socket so that we end up getting a response nicely streaming in kind of word by word So I don't know if that's going to be in the next assignment or not I guess we'll find out together by the end of this week。

 But that is something that these are how these these applications work。

 There are also other techniques that are used for the streaming that certain apps may adopt use。

 but using what we learned great connection to what we already talked about and how Web sockets and why。

😊，They're so useful。Great， so again， correct， there's an arrow here for the same reason， right。

 our server will， will connect directly to open AI。 We don't want to expose our API key。

 So perfect there。😊，Now， another note here is how do we structure our requests。

 So there's this terminology that's been used recently to kind of describe what all this is。

 right So whenever you communicate with GT， even from our server。

 So if our server is making our request to GT， we have to provide along with it。

 what's called a prompt。 a prompt is just that text， it's that input that you pass into the model。

 before we get some output back。Right， these responses are。Text based and I think here。Yes。

 I think this should say the prompt is textbased。 not the response。 I'll update this， right。

 The prompt is textbased。 And so it is up to the developer ultimately。

 right as we pass in different prompts， depending on how we write that prompt。

 we may get different responses back。 And so if we want to have kind of a response that fits in a structure that we expect as a developer。

 then it is up to us to write a good prompt to the model so that the model gives us a structured output that we want。

 And so there's this terminology， who knows if it'll stick around。

 This is the terminology that I think is currently floating around， prompt engineering。

 that's the fancy term for this， this is essentially just describing。

 how do we write a good prompt to a model so that we get a kind of a reasonable expected responses back。

😊，Writing good prompts is essential。 And in fact， the trade secret， frankly。

 of a lot of these AI wrappper type of apps that are out there today。

 is literally just writing this prompt to this prompt in itself。

 because you can technically replicate a lot of the AI apps that exist out there today。

 The only thing that they have， they may have data， and then they also have some prompt right。

 This is a prompt that is their secret prompt that they use to kind of power their application。

 because ultimately again， every time we send something to this AI model。

 we're just sending along a prompt。 And so good prompts can lead to good results。

 And a lot of the apps that you use right under the hood， they claim that these are all， you know。

 AI is you know where AI powered AI app。 a lot of times that just means calling me as as somebody was mentioning。

 right calling a API to one of these models with some prompt with your data in it。

 And then it comes back with a result。😊，That is ultimately what a lot of this ends up， ends up being。

 It's nothing too special under the hood。 right These prompts， though。

 need to be written well in order to， in order for these things to work reliably。And so there's a。

 there's a link here that I， that I think is good to maybe reference is kind of from on open AI's website。

 They have details about kind of how or what are good models or good things to kind of keep in mind of when writing prompts for the model。

 right， for example。

![](img/5d4779235a46849d89f8090599b372c7_4.png)

Put instructions right at the beginning of the prompt and use， for example， these triple quotes。

 Sometimes you see triple back ticks to separate like some content right from an instruction。

 So for example， instead of just saying， you know， here is my and and I and I hope that this is not happening too widely。

 But here is， you know， here is my app， I'm working on I'm working on this in 426。

 I'm having trouble right， And then you copy paste your code in there。 Well。

 if you want a better response from the model， you might want to format it where you have and I'm not sure why I'm giving instructions for this because this is this is not what we want。

 But you know， you might want to separate that that code with some sort of delimiter。

 right like some quotes or some back tick so that the model knows， well， code is started。

 It's not just talking about， it's not just your instructions anymore right So that's something that might be important。



![](img/5d4779235a46849d89f8090599b372c7_6.png)

![](img/5d4779235a46849d89f8090599b372c7_7.png)

![](img/5d4779235a46849d89f8090599b372c7_8.png)

Adding more details about what you want as a result， what the format should be。

 how long a format should be， the style right So for example， this， right， desired format。

 So extract the entities mention the text below。 maybe this is trying to get details about a company and sub people at a company。

 That's maybe an example of the bad prompt。 And then here's an example of a good prompt or we have a prompt。

 And then we write here desired format。 And then we supply a format to actually that the model will will use to kind of follow right。



![](img/5d4779235a46849d89f8090599b372c7_10.png)

![](img/5d4779235a46849d89f8090599b372c7_11.png)

![](img/5d4779235a46849d89f8090599b372c7_12.png)

And let's see there's some other things here。

![](img/5d4779235a46849d89f8090599b372c7_14.png)

Reduce fluffy， fluffy and imprecise descriptions。So， for example， instead instead of just saying。

 right， should be fairly short， fewew sentences， not too much more。

 actually use a real like 3 to 5 sentences。 Write that out， right and so。



![](img/5d4779235a46849d89f8090599b372c7_16.png)

There's also a。This is actually interesting。 I did not know。 So， for example， codegen。

 so use leading words to nudge the model toward a particular pattern。

 So you'll notice here that it's recommending us to actually start our Python code with a word like import。

 And then it will because， again， remember， we're generating new tokens based on the input。

 So if we pass in import。 or we start writing Python code in our input to the model。

 Then it's more likely the next tokens that will be chosen is actual Python code。

 So this is another thing that we can use。😊。

![](img/5d4779235a46849d89f8090599b372c7_18.png)

Any questions here？And here's another note about temperature， right。

 So a measure of how often the model outputs are less likely token， right。

 So the higher the temperature， the more creative。😊，Not the same as truthfulness。

 That goes back to kind of that point， right， is that selecting a temperature of 0 does not mean what it's saying is necessarily more truthful。

There are some cases in these monos。 You might want to set the temperature to 0。

It looks like Zoom's not connecting anymore， but I have I'll be recording another video。

 I'll stitch them together。Does anyone have a prompt that they might want to share that is better than the one that maybe the one that we provided？

😡，Here。I'm sure that you would， I'm sure that whatever you wrote is better than what's on the board。

 So don't feel too。是。Anyone， yes， you。O。Pro。Lrry。reasonably。very perfect， Yeah， exactly。 that's。

 and that's， that's perfect。 There's various different ways of going about this。 So amazing work。

 Anything like that is good。 I'll show you what I have here。😊。

I hit it this time so that you didn't have access something like this， right。

 So here is my essay draft noted within triple backtics。 you have essay。 you have your delimiter。

 And it says do the following 1， improve grammar and clarity 2 expand each paragraph by two to three sentences。

3， adjust the tone to be moderately formal， like an academic essay for high school。

 very specific for return the revised essay as a full text， right。

 is the output of what it should be。 So this is an example of maybe one way that you might write a better prompt。

 But there's various ways of doing so。 Okay， so make sure you have some submission on grade scope for that。

 And it should be fixed now should should be able to submit both things。😊。

I forgot about this real quick。 They are all also details。 So one thing you might。

 you might wonder is if I ask a question to an AI model in my code。

 how do I make sure that let's say I want to produce， let's say it's like。

 I want to generate flashcards based off of some， some input that a user puts in like some slides。

I want my output to be a array of flashcard objects。 right。

 How do I kind of bridge that gap between the text based output of an LLM and an actual object in our code。

 There are ways to go about doing this。 And there's actually， I believe there is something in here。

If I remember。In this， in this example that I， that I linked here。But I'm trying to find it。

 We have prompted structured outputs。 This is what it is。 So you can， for example。

 do something like this where our， we have a model here that we've provided。 So this is a。

 this is using a package called pedantic。 So all it is is just creating some sort of like representation of an object for a calendar event。

 And then we can supply it in here as the format of what we expect at the end。

 And we can parse the output。 And in the end， your， your output event object in， for example。

 Python here would actually be a object。 So this is a nice way。

 And there's various programming languages have something like this。 Allright。

 so before we get two carried away of three minutes left。 I want to go over some details here。 so。😊。

Final project details。 We have around four weeks left now。 And know it's hard to believe。

 but we're racing towards the end of the semester。 I I'm having a hard time with this as well with believing that。

 but it's there。 can check the calendar we're getting there。 right So what we have right now。

 I will say ahead of time。 There's two more coding assignments one is large than the other。

 So A0 6 alias。 that's going to be recreating， essentially discord using all of the tools that we have used or like Slack with web sockets。

 etc。 Thatll be that assignment。 And then A07 is smaller。 It's just a design lab。

 So you'll be playing around a building nice user interfaces， no more readings。

 Everyone's very happy about that。 I'm sure And then two modules left after the midterm。

 Our design module and kind of a expanded technologies module at the end there。 And then note here。

 So I will say that there will be teams of four for final projects。

 we are going to have a form that we're going to send out。

 So if you already have a team or you have people you want to work with totally good。

 if not also fine。 you can。😊，Mmit information about kind of there's information about your working style。

 availability， maybe an interest in a project。 And I will do my best to match together all of these various factors to create teams that hopefully will work out well。

 So I think giving that we a one minute left。 I think it'll be best to maybe continue this part after the midterm。

 But there is a document here with different information about what the project will end up looking like the grading criteria。

 De， all of that。 So we'll talk about this next time。 See you all later。 best best of luck。

 don't stress on the midterm。 And if you have any questions， let me know， we'll see you on Thursday。

😊。

![](img/5d4779235a46849d89f8090599b372c7_20.png)

![](img/5d4779235a46849d89f8090599b372c7_21.png)