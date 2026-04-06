# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p04-Lecture-3---线性代数-part2--BV1Rww4zXE9a_p4-

Alright。All right， so why don't we begin。All right， so today。

We're gonna raisese the fourth lecture in this in this section of， oh， no， oh man。

 I'm so used to teaching 3，74 and two sections。 Like I have that whole thing memory。😊。

Today is a fourth lecture in our in 364 in our course。

 and today we're going to be talking about linear algebra， but just not linear algebra。😊。

A whole bunch more。 I'll change。A bunch more， including more matrix operations。

 solving systems of linear Earth equations。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_1.png)

And。No， I actually got rid of eig decomposition。 We're going to be basically introduction to matrixtri algebra。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_3.png)

Introduction。Matrix calculus。Okay。All right， so。Those are。

 those are the big three we want to get through。 And once we get through these once we get through these things。

 we'll have enough background knowledge to start on auto differentiation next week。

 which is the big machine。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_5.png)

So。Let's start off。An easy one。 Last time we talked about matrix matrix operations。

 Well we ended on matrix operations， simpleple matrix operations， matrix multiplication。

 stuff like that。 So let's talk， let's kind of finish that off。

 And let's just go a little deeper into slicing。😊，嗯。Which we did last week。

 but we're just going to refresh our memory and talk about some more tensor slice operations and touch a bit on broadcasting。

So。Let's imagine we have a particular tensor。 again， as we know。

 a way to define a tensor of some predeterant values is just to say torch tensor and write out the actual array right。

So supposing we have the tensor。What is the shape of this sensor。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_7.png)

Let's just get our minds rolling real quick。What's the actual shape of this tensor。2，2，8， Oh perfect。

 Yeah， so 2，2，8 because。From left to right， you have。These， you have two。Marices here。 Well。

 let's just look at it from right to left。 The last dimension is 8。

The second two last dimension is 2， and the third two last dimension is。2 also。 Okay， that's good。

 I'm glad you guys are doing that。 I don't know why。 But for some reason。

 my mind always defaults to looking at these two and like having them to be the first two dimensions。

😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_9.png)

So always my instinct is to say that the dimensions are 2，8。Something，2，8，2， but that's good。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_11.png)

It doesn't confuse you， excellent。嗯。Okay， so。2，2，8。Ohpe， not there。Ha，That' would be funny。

I forgot had to run that again。Yep。There we go，2，2，8。Okay， so。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_13.png)

Some fun slicing。 Lets， let's go over some slicing chat slicing problems。 We are， again。

 have the same。😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_15.png)

Same matrix， same tensor，2，2，8 met tensor。 How would we slice。This。

 how will we slice this sensorsor up in order to。嗯。In order to display every other value。

In this first row。 So we will want to have， if we want to slice this up in a way that basically we take。

One basically， we're ended up with a tensor that is 1，3，5， and 7。 Okay。

 every other value on the first row。Any ideas。We would have to。那个呢。Area。

So remembering what we did with matrix slicing， we need to slice up each dimension in some way。

How should we do it。对。Good。Excellent。ok退睡咗啦， sorry。Colon A O， let's see。

 So colon colon2 would that work。 Yeah， that works。 What was the other option。Colon 8， colon，2。

I think that works also。Yes。Yeah， that worked off。嗯。YeahPerfect。Yeah。

 so what's the shape of this sensoror？How many dimensions does this sensor add。

 let me phrase it that way。あで話。好。Yeah， the new one， yeah， the slice， sorry。I probably sounded sure。

Yeah， please go right， Yeah， it's three。Exactly。Here in fact， I'll agree with you。Grands。诶对。Oh，那 a。

Oh， then I have to， okay， let's say。He equals。Yeah， very we go。Okay， good。Allrry。That's。Ting。

Let's see， hoops。Oh， what will the code Let's say， let's， let's look at the inverse problem。

 I sliced up the tensor in some manner。 What， what's the code below gonna display。3。

It'll display every third element。Okay， until the third make good for which values。 So which values。

 just say it out loud1，2，3，1011。Yeah， I think that's reasonable。 Let's see。Allright， good。

 You have the same tensor。What will this code be display？What were the code below display。Please。

 yeah。The second row in each copy。 Okay， the second row。 So what number is basically。Okay，10 for 17。

 to 81 through 88。How many dimensions will this have？Before I， before I hit enter。等下。Great。

 all right， let's see。Does this have three dimension three dimensions。Let's a print。

And that do B equals。Only has two dimensions， why？这也不意思。Slicing and。Oh， that's an interesting。

 That's an interesting argument。Oh， I don't know how the software。

 So the comment for everyone in recording is thatre not。

 it does it count as a slice if you only pass in a scalar instead of a back。

I don't know the answer to that。 I mean， this seems this。

 this is like enters like this sort of goes from， goes from sort of technical definitions to almost a philosophical argument。

 But I will say that the spirit of the answer， I agree with you。Basically。

 if you're taking a pass a scalar for one of the dimensions， you're not really slicing back there。

 Well， you are。 You're taking a portion of that dimension。I would still count it as a slice。

 But I think， I think the bigger thing is that when you pass it in a scalar。

 you're basically eliminating that dimension， right。

 you're basically saying that you're compressing that dimension into nothing。 So a dimension。

 you a dimension sort of represents a range of values。 So when you pass in a scalar。

re not you only't need to represent a range of values。A single value in that dimension。

So in that case， what the program does is that you basically eliminate that particular dimension and that's why you compress it。

 So one of the things just working our way back to one of your earlier examples over here if we wanted to actually。

 for instance， we had these four values and you didn't want it as a 3 dimensional vector。

 one of the things as a 3D tensor， sorry， one of the things to do is sort of eliminate the semicolonons and。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_17.png)

That would eliminate the extraneous。That makes sense。So every time you。

 every time you slice with an array， would， let's， let's phrase the rule like this。

 Every time you slice with an array， the dimension is preserved。 you still have the dimension。

 even if the array is one element long。 But when you slice with a scalar。

 you sort of eliminate that dimension。And everything。Makes sense。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_19.png)

I thought I I thought that was kind of neat。It's the type of stupid interview questions people interviewers love asking。

 right， So now you。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_21.png)

Okay， so everyone's familiar with slicing。 That's good。

 So slicing's counterpart in Python is broadcasting。 Show hands。

 How many how many of you have dealt with broadcasting before。 You know what broadcasting is。😊，Okay。

 good， good， good， good。 Then I'm glad I'm going over it because to be perfectly honest。😊。

I had no idea what broadcasting was。 It's not， it's not a classic operation until。

I was doing something in Python。 I couldn't understand the behavior。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_23.png)

So， let's go over。Broadcasting， so click diversion。I have。 I create。2 vector，2 tensors。

 on my apologies， and one is a2 by one tensor，2 rows by one， and another is a one by two tensor。

 and in fact。Instead of doing this before I don't want to spoil the question， but I will。Prince a。

Prince be。Okay， make sense。Right， they both have two dimensions。 The One is along the。X axis。

 one is along the zero dimension， and the other has two values along the y axis along the。

Along the one dimension。So。Question is。What will the sum of these two tensors be。对是。

You'll throw an air。 That is a good intuition。 Let's see。Nowhere。 And in fact。

 something kind of unusual， right。It doesn't throw an air。 And in fact， you get。

 you get sort of a pseudo Haamard product。Of two so the question is， is this a torch behavior？Nope。

This is anumppii behavior。Nump， so since everything。

 since toch basically derives its its its existence from Nump。

We could analyze nuumpy arrays and tor arrays in this case。

 and so broadcasting is an element of nuumpy， so the question is what's going on？What's going on？

And so。While everyone's familiar with nump and torch slicing， Numpie also known as torch slicing。

 Broadcasting is less used， but it does come up in machine learning and especially。What's going on？

Oh， I got a really weird。Voice feedback and going。 Okay， so especially， especially。

Especially since sort of dealing with large matrices， adding them together， adding， multiplying them。

 all of that。 it will， it's useful to go over it because。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_25.png)

I got， I'm not a huge because you'll see in a moment why。 let's go。 So when we add an array。

When we add。An array to a and a scalar。 We know we want to add。

A single we want to add that scalar to every single element in the array。

But another way to look at it。So， so code wise， we have an array。 It has a couple values in it。

 We say we want we say B equals that array plus scalar。 We add that scalar to every single value。😊。

Okay，The way we think of it， the way I think of it， at least， is that simply， you know。

 you the Python sort of figures that plus one， you're just that plus one。

 it sort of it figures out what you mean。 I mean it figures out that you want to add plus one to each element of the vector。

 right。But really， if we think that， if we think of it sense that a scalar is simply。

A one dimensional value。 And vector is， well， a vector is a one dimensional value。

 and a scalar is a zero dimensional value。Then。This should throw an error， too， right。

Because if we're arguing that two uncompatible matrices。Should throw an error。

 two matrices of different dimensions to show throw an error。

 Then this is basically two two matrices of different dimensions。 And they should throw an error。

 But also， there's a， but also the thinking is we don't want it to， right， We don't。

 even though it's not technically correct， we're not。

 even though if this wouldn't be technically correct in a math textbook。

 we don't want this to throw it throw a value。 So how's what's the alternate way to think about this。

Well。In Python。Let's go on。 Okay， and Python， another way to look at this is that B， that scalar。Oh。

 not the dimension of B， the dimension of。The scalr。Is being stretched。

So you start off with a vector， and then you're adding a scalar。

 But Python is looking at that scalar and saying， I want to add that scalar to each element。

 I want to add these two things， but they're not the same dimensions。

 So maybe I could force it to be the same dimension。

 Maybe I could stretch the scalar so that the dimensions of the two beings match And then I could add them the way I would add any other two vector。

😊，Right， so this is what's known as broadcasting。This is what's known as broadcasting。

 simply the idea that you have a opera， you have one opera。

 You have two operas that don't necessarily have the same dimensions， but。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_27.png)

Some of their dimensions are the same。 In this case， they have the same x dimension， right。

 Both cases， the dimension along x is just a single value。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_29.png)

So。What could you do in this case， Well， you could stretch the other dimension and make the two match。

 And then you would， and then you'd be able to add like normal。哎。

It works with matrix and matrix operations， too。 So， for instance， I have a。

 I defined a matrix that was four rows by three columns right here。😊。

And then I defined another matrix that was only three columns。Right there。And so。

What happens in this case？We have this matrix。Can I zoom in？ Yes， I can。So I have this matrix。

And then I have the second opera that doesn't have the same dimensions。

 But we know the dimension along Y is the same for both。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_31.png)

Right， so if we simply stretch the x dimension for the second opera， we could get two matrices。

That are the same， are the same that have the same dimensions。

 And then we multiply them in this case， as normal。Makes sense。So， again。

 this is known as broadcasting。 But all broadcasting means is that you're stretching one or more dimensions。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_33.png)

In well， usually you're only stretching one dimension in a operaan so that you make the so that you make two operaans match dimensions so that you could perform an operation。

Okay， and so is this technically a part of math， Is this in the Princ of Mathematica， No。

 I'm pretty sure Gerdel never never defined the rules of broadcast casting， but。

But this this is very useful for a variety of machine learning paths。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_35.png)

So。The general broadcasting rule is that。And nu come or nu or tensor or torch。 Sorry。

 nuumpy or in this or torch， as we're gonna commonly use。

 compares the shape of two of two of two arrays。Eleement wise from right to left and tries to find two dimensions that are either a equal。

 or one of them is size 1， right， So the dimension that is of size 1。

 and then the other opera has a dimension of size  n。

 It will then stretch that dimension so that the arrays match。And that the two。

 and the other more major thing is that the two arrays don't need to have the same number of dimensions。

In broadcasting， youll you'll add a dimension。 you could add an extra dimension to make the number of dimensions the same。

 You could basically instead of an array that instead of a one dimensional array。

 you could have a two dimensional array that it simply has all the values along X and just an extra dimension along Y。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_37.png)

But the resulting array will have the same number of dimensions equal to the input。

 equal to the input array with the largest number of dimensions。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_39.png)

So。Knowing that。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_41.png)

kind of knowing the general rules of broadcasting。What does this？This produce。

 What do you guys think。Any intuition behind this scope of it。o。Should it produce anything？Yeah。

 please。反正认。Another two。Yes， that would be my intuition， too。Fortunately， our intuition is are wrong。

 if we actually do this， we actually get a runtime error。 So why do we get a runtime error。

 It's because none of the dimensions match in this case。 and none of the the dimension。

 There is one dimension along x。 That's a1。 So we could stretch this we could stretch the zero dimension here。

😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_43.png)

We could stretch it to make it too。 But then this dimension 3， doesn't match this dimension 4。Okay。

 so this is a nuance here。 And this is why I'm not a huge fan fan of broadcasting。

 It's because it almost seems like magic。 and it's very easy to fall into a track where it the computer where Python interprets it where Python does something you don't intend it to。

 right， So you have to be very， very careful， but。😊。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_45.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_46.png)

It is useful， in a sense， to。Produce tensor， produce tensors。 That would be fairly difficult to。

 fairly difficult to define normally。 So， for instance， let's say I wanted to。Make this bigger。

 Let's say I wanted to define a tensor， a four dimensional tensor， where。Each。Value。

Each element in the tensor corresponds to the value that where each dimension corresponds to a particular digit right and each。

And the value of each element corresponds to the number ABC， D， Okay。

 where ABC D are digits of a number。 So normally， how will we do this。

 We could do this using a for loop。We would have to define we would define a torture array that we could just define a to array of zeros。

Yeah， torto is zeros， do a four loop and change the value of each element。 That's okay。

 But we could do something much more。Much more pretty， which is simply define a。

Tense we define a tensor of 10 values along each dimension。And then we multiply， for instance。

 to a tensor by 1000 to denote that this A corresponds to the fourth the fourth digit in the number。

Yeah， the fourth digit in the number。 And then we just add them all together。 So what's it doing。

 basically the program is going through And in this case here。

 when it's trying to add A and B together， it's saying okay， A is a 10 by one by one by one。

Tensor and B is a one by 10 by one by one tensor。 So if we add those two together。

 we're gonna get a 10 by 10 by  one by one tensor。 In fact， let's do that。Current， A plus B。

Let's just do shape。That。Ex flash shape。Okay， so when we add a plus B that's gonna stretch both A and B。

 It's gonna stretch a along the。Second dimension long dimension1。 And it's gonna stretch B。

 a long dimension。It's gonna stretch a long dimension 1。 Yep。

 and it's gonna stretch B along dimension 0， resulting in a 10 by 10 by one by one tensor。

 And then we're gonna add。X。Plus。X plus C。Pents。X plus。Oh， friends why。Shape。

We're gonna add that together。 So again。A， again， x was stretched along the second along dimension 2。

 and y was and C was stretched along dimensions 0 and1。And then we we add them all together。

 We add the to get。A actual。X tensor to get an actual。Let's call it C。To get Z， oh， what did I do。Oh。

 that's。Supposed to be。There we go。To get basically a 4D tensor that has each that has for a 4D tensor where every element is equal to ABCD。

 where ABCD are the digits and the actual numerical value。😊，Does that make sense？Okay， good。Good。

 good， good， so。Interesting， interesting little bit of Python trivia there。嗯。Yeah， apparently。

 this comes up in interviews。God， I don't know what I do if I have。 Well， I mean。

Interviewing in this day and age。Sos， allright， so， okay， everyone， get with broadcasting。

 That's the basic idea。 We're not gonna do， we're not gonna do it too heavily。 But it is。

 But the most important thing is to make sure you do realize it is there because。A。

 it could be useful for you。 It could be useful for you if you're careful， but also B。

 if you're not careful， it could。Do like you could have a， you could。

 you could mistakenly add to two matrices which thought were the same shape。

 but they're not the same shape。 But Python was like， wait， I could make this work。

 And then you go down and it keeps going and keeps going。

 And then you finally hit an error somewhere way down in the code。

 And you don't understand why all your tensor shapes are messed up。This is why okay， so Python。

 one of the beauties of Python is it'll try to help you， try to interpret what you do， what you mean。

 but also one of the terrible things about Python is it'll try to interpret what you mean。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_48.png)

Which， you know。Depends on how much you trust computers in that。Okay， so okay。

 now that we're done with broadcasting， let's go on to systems of linear equations。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_50.png)

For obvious reasons， right， linear equations are pretty much everywhere in machine learning。

 So it's a good thing to be able to solve systems with linear equations because that will become very relevant when we do back proag。

😊，When we do back proagation to train a system right so what is a linear equation is a collection of two or more a system of linear equations is a collection of two or more linear equations involving the same set of variables。

😊，So we have n variables， and we have。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_52.png)

We have n variables， and then we have a bunch of coefficients to each of those variables， and。

They add up to be some sum beef。Okay，So so this is the general form of a linear system。But。

So how do we solve for this。We could do the grade school method right。

 we could simply try to solve for it directly by combining by adding different by adding different equations together to eliminate one or more to eliminate one or more coefficients and do that iteratively until we're left with X of something is equal to something and then we solve backwards right that's what we do。

 that's how when we first when we first learned of linear equations。

 that was how I'm sure all of us learned how to solve them and that works great if there are only like three or four three or four variables。

😊，If there are 100 variables。That won't be great。 That won't be great to sit there and try to figure out。

 right， So what do we do in this case。 Well， we have to。😊，Figure out。

We have to find some alternate notation， so。One way to simplify the notation is simply to combine all of these。

Coefs and simply say this vector times x 1。 this this yeah， this vector times x 1 plus this。

 all the coefficients plus x 2 plus all the coefficients that that is equal to this possible vector。

That makes sense。 a vector equation。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_54.png)

Very a combination。 We would take the vector equation a step further。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_56.png)

Knowing our matrix multiplication rules， we could take that vector equation a step further and simply say this system of linear equations is representable by a coefficient matrix。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_58.png)

Times。The vector that represents all the variables。 And that these two together would be equal to B。

Som sure you guys have seen this before。 So doing things this way。

 defining things this way allows us to write in a very compact form。

 the system of linear equation is simply A X plus B。

 where a represents all the possible coefficients。😊，And B is the results， the sum of all the。

 of each。Linear equation。So writing things this way allows it。

To solve for x by simply taking the inverse of a and multiplying it by B。

 We know all the values of a。 We know all the values of B。 So as long as a is invertible， then。

We can multiply it by B and get a solution for all the variables。Grow through xm 1。Or x1 through X1。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_60.png)

Makes sense。So。We could do this by hand。 Let's start off with an example。We could。

We have this following system of linear equations here， 2 x1 plus x2 plus x3 is equal to4。

X1 is plus 3 x2 plus 2 x 3 equal equal to 5， and x 1 is equal to 6。

 This is not actually kind of nice because this actually takes care of one of one of the variables right off the bat。

So we could definitely solve this by hand， but afford a sake of arguments。

 let's just do things the matrix way and simply define the coefficient matrix A。

 simply as each of these coefficients here，2 and the first this is a coefficient the first row is a coefficients of the first linear equation。

 So we got the coefficient of x1 is 2。 the coefficient x2 is1。 the coefficient of x3 is1。

 and all of this is equal to4。 and so we do the same thing for the others。 if there is no x2 or x3。

 the coefficient becomes 0， of course， so we define the coefficient matrix and we define the solution。

 the sum。😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_62.png)

The end sum vector。And then we solve for x by simply。

Taking the inverse of this matrix and multiplying it by B， so。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_64.png)

The inverse of this matrix。If you find the so the one thing is youve got to know how to find the inverse of this matrix。

 which Im sure all of you know how to do from 257， so。Find the inverse of you inverse of a。

 which is this value， this matrix right here，0，0，0， negative 2，1，3。3， negative one to5。

And then you multiply it by B。This matrix， so。You multiply by B， so you get the following solution。

Actually， I think I made an error here。Did I make an error here？Because this will be0， right？

Say it right again。Yeah， I think it should be 0，0，1。 let me check yep， it should be 0，0，1。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_66.png)

Oh， sorry。Well，Can I fix this， Yes， I can。Yeah， that was weird。

 I'm surprised because I remember checking it against the against the code last night。 I was like。

 oh， everything was is the same。 Oh well， yeah， yeah， so so it should be 0，0，1。 Anyway。

 So we multiply these two matrices together。 And we get we get some solution looks great。

 But the wonderful thing about pi torch is that you could do this with pi torch。

 It's very simple to get the inverse of a matrix。 This is actually the same and the same syntaxide you would get for。

😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_68.png)

this is the same syntax as nuy。 So same idea。You have， you define the coefficient matrix A。

And you and one thing is， remember， I've done this so many times by now。 one thing by the way。

 is that if you don't actually write D type float， this will define a tensor of integers。

 And then when you try to do some some calculations， it'll throw an error。

 So if you're getting an error and you can't understand why definitely put in the D type float。

That might come in relevant that might come in handy for your homework too。

 that's been a common error with homework too， at least someone with the Ts。So。

 so we define the coefficient matrix， we define B and we simply take the inverse of a and we multiply。

 we matrix multiply the two together to get the final results to get x， which is 6，15 negative 23。

 which is the same as here。😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_70.png)

哎。Okay。对。Yeah， okay。嗯。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_72.png)

So。That's wonderful。 But one of the nice things about using pi torch as usual is that there's a function for it。

 So with torch， you could use the function there's a linear algebra set up。

 there's a function in the linear algebra module。 and you could use linear algebra solve。

 So you could do the whole thing with literally one line of code。

 You simply say torch that linear linear algebra that solve。 A you give it the coefficient matrix。

 You give give the sum B matrix。 and you just ask you to solve。

 and it will solve the linear equations for you。😊，Makes sense。This doesn't seem like a huge speed up。

 right， mean。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_74.png)

How much effort could it have been， really just to write a dot inverse times B？



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_76.png)

Right。Why is this。Why does this exist？Yeah， please。Yeah。Maybe have。Yeah， yeah。

 it's pretty much exactly just the optimization thing again。 So there are faster ways to solve。 Well。

 there are a couple reasons， but it's mostly performance， But I'm gonna write。

 I'm gonna list all the reasons。 So a big one。 people will say is numerical stability。

 which is actually a valid point。😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_78.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_79.png)

That's。That certain that certain methods are numerically stable， are numerically stable。

 especially when finding the inverse matrix。 So there is a sense where Ly algebra that solve uses methods that are more numerically stable。

 especially like L U decomposition， things like that。😊。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_81.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_82.png)

And also the big thing is， again， the performance。 I think using using using efficient methods。

 again， value the composition， it makes a big difference。 And in order to show that。

 we could write a literal test code again。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_84.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_85.png)

We have a little test code here where we have a coefficient matrix of some random variables。Yeah。

 coefficient matrix N by N， Oh，1000 by thousand00 coefficient matrix。 We have some。

 we have some solutions to the system of numerical equations。

 We make sure a is invertible by multiplying it by the by its transpose and adding some。Some。

Some values to the diagonal and by adding a large scalar and then we simply test。

 and then I'm simply doing the start time of lineal de solve and doing the testing the time it takes to get the inverse and then doing the inverse time B and in effect。

What we get is approximately a 25% reduction in speed。

 that's been fairly consistent regardless of the value of n I've chosen。

 I've made like n stupid big stupid big last night at home and it's still roughly around 25% speed reduction。

It won't give you an order of magnitude speed up， but it will give you something。Right。

Does that make sense？ please。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_87.png)

Oh， good question， is the Leage solve always a tight flow？I yes， I think so。

 That's the only way it works for me through an era where， when I， when I tried to give it an inure。

 So I think it always takes I think it always takes in a vote。 It's also possible， yeah。😊。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_89.png)

I would assume that like I'm actually kind of surprised that some a lot of these torch functions don't just cast the matrix as a different。

As a different data type。 like， that's what I would assume most of these functionss would do。 I mean。

 given that torch does pre， I mean， the Python tries to do everything else for you。

 I'm surprised it doesn't just try to cast your memory as a particular type for you， but。It doesn't。

 So it doesn't like messing with the， it doesn't like messing with the data type of the tensor。

Which I could understand。 But if you like。But if you don't want to， like， if you have that rule。

 like it's， it's a weird line to draw， right， I won't mess。 I won't。

 I won't mess with the data type of your tensor， but I will like broadcast it to all sorts of different dimensions。

 That's just a weird sort of philosophical line， anyway。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_91.png)

That's my right。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_93.png)

Systems of linear equations。😊，I don't think so。 One thing as though。So usually I had like。

 I was debating between going over sort of L U。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_95.png)

L U， L U decomposition and like eigen like eigen， Oh， eigenvalue decomposition。

 like methods to solve linear equations， but also。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_97.png)

I don't want to go into them too deeply right now because I don't think they will be used in the near future。

 and I want to make this class a little a little tight as possible。

 I don't want to like add in too much superfluous information that's kind to the point of of course。

 you guys aren't coming here for me to breathe knowledge into you。 you guys have the internet。

 you're coming here so I could sort of edit the knowledge down into a more easily digestible format。

 right so we're gonna leave the linear algebra solvers。

 And I think a better use of our time before the weekend will be to begin matrix calculus。

 And then once we once I give you guys a taste of matrix calculus。

 you could go home chew on it for a while and then next week when we discuss auto regression auto differentiation。

 then we could go into a lot more matrix calculus。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_99.png)

But it's good to have a slow。 It's good to dip our toes into the water first。

 So that's what we're gonna do。 We're gonna discuss matrix calculus and just。😊，Just。

Introduction to matrixtri calsculus。 Okay， and then the more advanced。

 and then the more advanced stuff we're going to discuss next week。嗯。With auto differentiation。

 with back pro。Okay， so。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_101.png)

Derivatives。They've returned。 So last week， we discussed derivatives and how to take the derivation of a function with one variable。

 Remember， that was a whole thing。 Oh， even last lecture， we did that。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_103.png)

With。With the composite function， with the X to y function。

What was a sign of log of x square plus one。But in our deep nets。

 most of the functions will have multiple variables。

 So we need to figure out how to take the derivative of activation functions when they have multiple variables。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_105.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_106.png)

So for example， let's assume that we have the function A X， is's equal to X， Y。

What is the derivation of a。It depends on if we're。It depends on。

Well the derivative is simply the the idea of a derivative is how much will the value of the output change if we change one of the inputs。

 right， So if we have a function that has two inputs。

Then the derivative depends on if we're changing X or Y。So， for this。

We have to go from simple derivatives， and we have to go into working with partial derivatives and how do we represent large networks of partial derivative derivatives。

So， for instance。We have a slightly more complex equation。 F of X， Y is equal to 3 x squared y。

And then if we have this function， then we know the derivative。

 the partial derivative of this function is simply。The partial derivative。

 which with respect to each of these variables。And if we organize it as a vector。

We could say that the part， we could organize this we could organize Nala Nala as a vector， where。

The row represents the partial derivative of the function。

 and the column represents what you are what variable you' you're taking the derivative with respect to。

 So in this case we have one row， one function， and we have two columns。 We have two variables。

 we need to take the derivative with respect to。And so we could organizing it like thus。

 We get that the partial derivative of F F X is equal to 6 X， Y。Coma3 x square。 Okay。

 it is simply equal to the vector containing the partial derivative with respect to the first variable and the partial derivative with respect to the second variable。

Okay，Make sense。 We're just organizing data。 Okay， we could do this by hand。

 We could have written down this line by line D of F of d X and is equal to 6 X Y。 D F of X， Y。

 D Y is equal to 3 x squared。 All that is fine。 But we're just trying to compress the amount of we're just trying to compress the amount of information we have in a more digestible format。

 So we're just putting it together in a F。😊，Okay， so we could do this for other functions， too。

 right， we could define another function。 G of X Y is equal to 2 x plus y to the eighth。

 And so the part， the derivative of G of X， Y is simply equal to the vector where the first element is D of G with respect to X。

 And the second element is d of G with respect to Y。 And in this case。

 the derivative is very simple to C。 It's simply the vector containing2 comma8 Y to the seventh。😊。

Okay， so。What do we do next？Well。We have we have two functions。

So what did we do with the system of linear equations。When we have systems of equations。

You just stack them on top of each other， right。That's all we're doing right here。

 So we have two equations that， we have two equations， so。

That we had two equations where the partial derivatives form a vector so we could sack those vectors on top of each other and get a matrix。

So if， in essence， the。This matrix is simply the derivative of x stacked on top of the derivative of G。

 It is a matrix where we're taking the derivative of every function。And then expanding it out。

 we're saying that each row is each row。E row the row represents the numerator of the derivative。

 where we're taking the derivative of some function。

 So each row So row 0 represents the derivative of F row。One represents the derivative of G。

And the columns represent the variable that the derivative is taken with respect。So column0。

 we're taking the derivative with respect to x。Column 1。

 or taking the derivative with respect to why。Okay， in combining these all together。

 we get a matrix that represents the partial derivative of。

All these functions of this system of equations。Okay， and this is called the Jacobian matrix。

This is literally what a Jacobbian mat is。 All of you have seen Jacobia matrices before， right。

 this is a well known physics thing。So， I mean， not a physics thing。 This is math。

 but it's used in physics a lot so。So this is how we get to a Jacobian matrix。

 All we're doing we all we're doing with a Jacobian matrix is representing the derivative of a system of equations。

Okay。So。嗯。Maybe oh。Okay， I'， I'll squeeze out in a bit。 So for a function。

 So the literal definition is that if we have a function， F of X。

Which takes in a vector of variables and produces a vector y。that is a bunch of real numbers。

 Then the Jacobia matrix J is defined as the first order。 and this is important。

 defined as the first order partial derivatives of each component of x with respect to each component of oh。

 each component F with respect to each component of x。 that's hard to say。 So， for instance， again。

 what we did。 We have the system of equations This is a column vector where we have all the system of equations that consists of n possible variable that use n possible variables。

And we have those n possible variables。 So if we multiply that together。

Then we get these equations back again， right。So again， this is the coefficient matrix again。

Except now the coefficients are not only numbers， they could be more than numbers。

They could be any of the variables could appear in any of these spots。So the Jacobia matrixtri。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_108.png)

There you go。The Jacobian matrix is a M by N matrix where we have。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_110.png)

M functions。 and N variables。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_112.png)

Okay。And one important thing to note is that hopefully this is a layout you guys are used used to。

 But oh， actually。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_114.png)

Yeah， hopefully this is the layout that you guys are used to。

 but this layout is called de numerator layout。 There is also a analog to this。

 which is the denominator layout where each row represents a difference variable that you take the derivative with respect to and then each column represents a different function。

 It's basically this matrix transpose。😊。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_116.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_117.png)

嗯。So。Depending on the layout you're choosing， the。Depending on the layout you're choosing。

 the derivatives of matric， the derivatives of Jacobians and matrices， it does change some answers。

 Okay， so if you're ever， if you're ever getting an answer that that isn't matching solution online。

 It's all and you're very sure you're doing something correctly。

 then I would check what layout if they're using the numerator dominator layout because people switch between these two a lot and it's kind of annoying。

 but it's life。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_119.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_120.png)

So。Okay， so。Pie torch allows us to calculate the Jacobbian matrix as well。 So let's go back to our。

Let's go back to our。System of equations again， I just rewrite some variables instead of x Y。

 we're just going to write x0 x1， and we're just going to rewrite the equations instead of3 x squared y。

 we're going to rer it as3 x0 squared x1 and similarly。

 we do the same thing for G where we define G instead of G， we write it as F1。

 and we say F1 is equal to2 x0 x1 to 8。Okay， so we say the Jacobian for this matrix。

We know that Jacobbian for this matrix is f0 on top of F1。

 which is d of f0 with respect to d of x0 plus d of f0 with respect to x1 plus d of F1 with respect to x0 plus d of F1 with respect to x1。

 and we know the analytic solution to this is 6 x0， x1，3 x0 squared2，8 x12 to7。😊，哎。So。

S so one one sort of issue is that torch doesn't actually give us the symbolic Jacobian。

 which just kind of sucks if you want this some。If you want a symbolic。

 we want the symbolic solution to a system of equations， pretty much Mamatica as your。

 is your safe bet， I would say you use Simp， but Simpi has。Syimpai is unstable。 So。

 so if you wanted this symbolic solution to this system， pretty much。

 you'll have to learn mathematica。 isn't too bad， but。No， not necessarily， but。We do。

 But the good news is that we don't always need an analytic solution to this， right。

 We don't always need an anatic solution。 And in fact。

 when we're doing our auto differentiation next week， we'll only want the the Jacobian。

 the value of the Jacobbian for a particular input。 So let's just in this case。

 assume that the input x X0 x1 is 1，1。 And we get a Jacobian that is equal to 6，3，2，8。 Okay。

 so that's what we know analytically。😊，Okay， so the point of all of this is that I wanted to show you guys that you could do this。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_122.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_123.png)

Okay， we'll just zoom in a bit。 There we go。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_125.png)

Okay， or well zoom out。 Okay， we could do this with pie torch。 Literally， what's required， though。

 is that we have to format。And actually。We don't need these functions anymore。

 These are just helper functions。You have to format the actual function correctly。 And in this case。

 I simply form I simply said that。If we get the， the function， F。Remember。

 we have a function where these two stacked on top of each other。

 The function F is simply equal to 3。X 0 squared times x1。Plus comma 2 x 0， x 1 today。 Okay。

 all I'm doing is defining the function， I any derivative。 Those are， that's the original function。

 Okay， so。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_127.png)

I define a torch tensor that represents x again like before， like like in the text。

 I'm just saying x is equal to 11， and I simply use the torch autograd functional thatt Jacobbian function。

 I give it the actual functions F。 I give it X， and it gives us a tensor of the Jacobbian at a particular。

X x0， x1 is equal to 11。Makes sense。Okay， so that's how you do it simply。

 and this is how you do it with pieytororch。 Okay so the most important thing is that you understand what's happening with both。

 understand how you're doing it by hand and then how you can do it with pietorrch okay just because Pytororch could do everything for you doesn't mean you get out of understanding what exactly is going on。

Intuition is important because that's how you'll catch errors。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_129.png)

Does that make sense to everyone？

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_131.png)

OK。嗯。Okay， so you could， you could take the， you could you could calculate the partial derivative of any system of equations fairly easily using the Jacobian。

 and the Jacobbian will make its will make its reappearance next week。

 when we discuss auto auto differentiation。 auto regression。 And then。😊。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_133.png)

Finally， I just wanted to end the lecture， maybe on some brain teasers。

 just thinking of some important derivatives， important how seeing if we understand what's going is some of these things and two important derivatives。

 Let's say we have a particular matrix A。 Oh， let's say we want to take the derivative of a matrix。

 a coefficient matrix。 that is a times x with respect to X。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_135.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_136.png)

Okay， we want to take the， So this is literally what we were doing。 For instance。

 in the system of linear equations， we were taking the。We are multiplying these two things together。

 We have a coefficient matrix， and we have X。 And now we just want to take the derivative of that。

Of that multiplication。So the results of that derivative。Is equal to a。Now， why is that？ Well。

 intuitively， it makes sort of sense if we take any variable， if we take any variable。

 a coefficient of any variable， let's say2 x， and we take it， if we take if we have the function 2 x。

 and we take it with respect to x。 then the derivative of that is 2， right So it makes sense。

 functionally， it makes sense， it follows sort of natural what we know of mathematics naturally。😊。

But a way to think about this。It's simply。The product of A X is a linear transformation。

 and each entry in the resulting vector is a linear combination of the components of X。

 So what we're doing when we multiply A X together。

For a particular when we multiply A X together is that the resulting value。

The I value of this vector。 When we multiply A X together， we get a vector。

And so for each element of this vector， I， what is that equal to， It's equal to。

The row of the coefficient vector times。X。Right。The sum of these things， so。

So we know that this so we know that this， so we know that this is what we're doing， right。

 This is this is physically the calculation。 Okay， so the derivative。

 So to compute the derivative in this case。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_138.png)

Why is this going？So to compute the derivative， we just compute the derivative of this with respect to X。

All we're doing is trying to figure out for each position in the matrix。

In a new matrix for each position， if we vary X 1 by a certain amount， how will that change X， Y。还。

And to do that。s that。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_140.png)

Yeah。I'm going to delete this part。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_142.png)

That was from a earlier thing。So to do that， we simply take the derivative of this function。

And so if we take the derivative of each element X J of this， then。Logically， it makes sense that。

The change in a particular value of x with respect to x of J is equal to that value in the original coefficient matrix。

O。And the major thing is that if we're assuming denominator format， we would flip the indices。

 and that is simply because。If you work out the actual matrix， the reason。

 if you if you use a different format， it makes sense。 We flip the indices。

 and the result would be x of A T， actually。

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_144.png)

I'm gonna。I don't remember why， okay， I'm going to fix this writing in a bit。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_146.png)

That's not the my best word。 Okay， the other major。

 the other important derivative I wanted to go over is that if you're transposing a vector with itself。

There you go。 A very， a much simpler derivative。 If you're。

 if you're taking the multiplication of a vector with its own， a vector transpose with itself。

Then the derivative of this whole thing is simply equal to 2 x。And why is that？It's simply because。

X transform is x is simply equal to a scalar value that is simply the sum of x 0 squared plus x1 squared plus x 2 squared。

 et cea， et cetera， so。We want to measure the derivative when we take the derivative of that whole thing。

 we want to measure the effect each X， Y value has on the end sum。Okay。

 every time we change x 0 a little bit， we want to measure the effect it has on this whole sum。Okay。

 and in order to measure that effect and the the effect。In this case is simple。

 If we take the derivative with respect to x0， then we simply all these values disappear and we're simply left with2 x0。

 So we're left with 2 x0。 If we take the derivative with respect to x1。

 all the all the other values except x1 square disappeared and we take the derivative of x1 squared。

 which is 2 x1。 So the derivative a z of x。These variables is simply。2 XN。

And so the result of this is simply2 x of the original vector。 Okay， And even that makes sense。

 right， We're taking x squared。 We're multiplying it by itself。Right， so effectively。

 we're taking x we're multiplying itself。 We're effectively getting x squared。

 So the derivative of x squared is still equal to 2 x， right， So it makes intuitive sense。😊。

So with the matrix derivative， we're still trying to keep the rules of calculus。Conistent。

That's the most important thing。 We want to keep these derivative rules consistent。

But just the intuition， it requires a little bit of time to build up the intuition。

 So we're gonna go over some more derivatives next week。 But for now， I just wanted to introduce it。

嗯。I just wanted to introduce it and introduce Matrix calculus in preparation for the lectures next week。

 but otherwise， have a good weekend。 Home is zoom Monday。

 And the next week is on auto differentiation， where we'll use a lot of matrix calculus。

 So we're gonna go over over it more。 So don't worry if you don't completely get it today。😊。

All right， thanks guys。That's this part out。Yeah， that that was for。



![](img/2ba0ec5db4d39a31adeeb56dd3be867a_148.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_149.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_150.png)

![](img/2ba0ec5db4d39a31adeeb56dd3be867a_151.png)