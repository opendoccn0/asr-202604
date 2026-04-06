# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p51-Lecture-51---提示词工程入门--BV1iyPDzFENA_p51-

In the world of generative AI， prompt engineering is a very important topic。In this module。

 we are going to look at prompt engineering。 So here you can see the parts that make this up。

 We're going to go through the intro to prompt engineering in this part。

 And then we're going to look specifically at patterns。

 We're going to look at two very important patterns such as few shot and。A chain of thought。

 And then we're going to look at a whole bunch of different patterns。 Pattters are just templates。

 sort of for these prompts that you are using。 These are very much the form that the input data going in for training was in。

 So if you。If you match sort of the format that training data is in that the large language model is trained on in the first place。

 then you're going to probably get better results。 So prompt engineering。

 this is really dealing with making the best prompt possible and this is very much an iterative process。

 this entire module of the course， there are really no coding examples。

 So when what we're going to look at to make use of it is I suggest you go to just a large language model in particular。

The G models that we're focusing on this course。 But if you go to platform， open AI， this。

 I use this a lot。 This basically gives you a place where you can put your system prompt in。

 you can control some of the key capabilities here。 and then you can also。

 you can just basically put your prompt in。 So we'll be using that。 You can certainly， if you like。

 just go to the more。😊。

![](img/9c4aaabf67d737ff4c1195adb34fd7f7_1.png)

This is more the programmer entrance to to open AI。

 and this is more the consumer or the the end user one。

 So these are some specific suggestions that I give you for how to。



![](img/9c4aaabf67d737ff4c1195adb34fd7f7_3.png)

Create effective prompts。 First of all， provide specific and complete information。

If you're not giving it complete enough information， the bias is going to show through。

 and I'll show you some harmless examples of bias。

![](img/9c4aaabf67d737ff4c1195adb34fd7f7_5.png)

If I tell it write a program， so if I tell it write a program that asks you to guess a number between 10 and1 and then gives you clues until you guess it。

 I'm not telling it a lot here。 Do I want an Android app do I want what what do I want Well。

 I'm going to tell it and's just going to guess and look at that。 It writes it in Python。

So and you'll also notice too， when you run this in the chat playground you get no formatting and believe me。

 this is actually awesome because sometimes when I am having it format something for me。

 I want to just copy and paste this markdown code directly into where it's going so this is actually a feature in in my book。

 but notice I wrote it in Python， this is a very common beginner program。

 this is probably one of the first programs I ever wrote。Back in the 80s， ym old。

 but I wrote it in Commodore 64 basic。 And what amazes me is Commodore 64 is an ancient computer。

 but it can write it。 No， right this。😊，In Commodore 64， basic， basic Guner is all purpose。

 symbolic instruction code。And。Amazingly。I mean， this is like it speaks ancient languages。

That's literally what it looked like。Uh line number， line number basic， gotta to love it。

So give it specific information if you if you don't tell it what to do。

 it it's just going to make it up。 and each time you go through， it's going to make it up different。

 So when you're having to generate code， always tell it the name of the function。

 tell it the name of the parameters， these things， we talked about this a little bit when we were going through code generation。

😡。

![](img/9c4aaabf67d737ff4c1195adb34fd7f7_7.png)

This is important。If you're having to extract data， do things for you。

Always explain what to do in an exception situation if it can't find something。

It will interpolate it。 It'll guess it。 It'll make something up。 It'll hallucinate。 So always。

 always， always tell it what to do。 So here I tell it， and by the way。

 I work for the life insurance industry。 So a lot of my examples will be life insurance related。

 list the top five life insurance providers in the United States based on customer satisfaction。

 if current data is unavailable， please provide the most recent statistics。

 So you're telling it what to do。 Like if you have this big unstructured block of data and you want to extract a birth date from it。

 If you don't tell it what to do， it's going to look at all the other information there。Like。

 for example， if you are telling it to program in Commodore 64 basic。

 that says something sadly about your about your age。But seriously， that's what it'll do。

 it'll look at other information。And try to guess what。What the age is。

 And then we get all madted and say you're hallucinating。 But that's what models did for years。

 They would interpolate data。 We wanted it to make things up。 This is another one that I。

 I use a lot。 You can always ask for suggestions on your prompt。 This is how you say， okay， chat E T。

 help me to help you。So I have here a basic prompt， so if I do this。

And you put that last part on there， do you have any suggestions？And you can。

 you can take this and put it right into the playground， always like clear first so that it's not。



![](img/9c4aaabf67d737ff4c1195adb34fd7f7_9.png)

Just from a cognitive load standpoint， I don't want to thinking about what I was doing before。

So I'm going to run this。And it says certainly to draft a more detailed and persuasive image so it。

It tells you how to refine this refined prompt will help you generate more comprehensive。

I would say the key thing on these are always just specify as much as you can if you're having it write an email for you。

 specify what your reply is， specify who you are， specify what the company is。

 all these things specify， specify， specify and certainly concerns of bias just like I said。



![](img/9c4aaabf67d737ff4c1195adb34fd7f7_11.png)

Any time you have it summarize， so if you give it this big block of text and you say summarize this down。

 it's going to throw away information， that is very much bias。

 how does it know what how does it know what is unimportant。

So that is certainly something for bias there。

![](img/9c4aaabf67d737ff4c1195adb34fd7f7_13.png)

Caty Bt， it's often made of。Bias here， where I say。Square image of a doctor。

 And it's going to give me a square image of a doctor will see the the thing that they always make a big deal out of is what race does it choose for the doctor。

 So this is that is。That is textbook example of a。呃 bit。Believe that's a Caucasian。

 so it's going to basically do what the most of its training data did。

 I could say you can get more precise middle， aged， Indian， female。I mean， so you specify the race。

 you specify the gender， you specify exactly what you want。

And then its biases are not going to show through。And there you have it。 So this is。

So this is the introduction to prompt engineering。 We're going to certainly go a lot further。

 We're going to look at patterns and we're going to look at chain of thought and few shot。

 not flu shot， but few shot。 So thank you for watching the video。

 And please subscribe to the channel so that you don't miss any。



![](img/9c4aaabf67d737ff4c1195adb34fd7f7_15.png)

Of this class or other projects that I am working on with artificial intelligence。

 thank you very much。