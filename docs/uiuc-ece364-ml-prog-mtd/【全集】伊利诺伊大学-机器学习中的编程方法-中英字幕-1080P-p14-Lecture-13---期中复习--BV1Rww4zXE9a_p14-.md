# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p14-Lecture-13---期中复习--BV1Rww4zXE9a_p14-

Okay。Okay， all right。All right。What should we do today？Today， we have。Today， I mean。

 I could start on something new， but you， I think everyone would rather we do a little bit of a review for the midterm。

And then。My apologies for this isn't uploaded through website yet it's the websites being finicky again。

 for some reason， GitHub， the old the old adds for Jekyel that I was using are no longer supported。

And GitHub is starting to have a problem with it， so I'm going to fix that hopefully over to break。

Oh， to be old and realize all the libraries that you you learn to use are now deprecated。 very sad。

 say。 but I mean， that might be benefit that might be a beneficial thing because， you know。

 we could all be present looking at the questions interview on the lecture。

 So today we're just gonna go over some sample questions。I posted the sample midterm。

 a sample midterm on。On on the website on Tuesday and the skill set。

 So the midterm will cover everything。Up to， and including。The lecture last time， Tuesday's lecture。

 So， you know， and and on the homeworks， of course。 So it shouldn't be too difficult。 I'm really。

 I really don't want to make this midterm difficult。 I just want to ensure， you know。

 everyone's kept up。And you know， kept up with the homework， kept up with the lectures。

 that sort of thing。 honestly I have no problem giving everyone A' if everyone actually like you know came to every lecture or absorbed material like there's there's no reason why not But you know we have to go through this song and dance because if I don't if we don't hold exams then of course you wouldn like of course none of us would like do the class right we just sort of focus on other priorities。

 you know， so exams， the homeworks on all these are just commitment devices that's how I view them。

 So really all I want is for us to have a basic understanding of the material and then we could。

We could。 We would have learned something， and we could move on。So today's lecture is just。

 we're just gonna go over a couple sample questions that are different than the sample that I posted online。

 And then so that sample， So you have so between today's lecture and the sample online。

 You have two sample sets of questions， you'll have the homeworks and you have the lectures。

 So plenty of material， plenty of sample questions。

 plenty of sample stuff to go over and prepare you for the actual thing on Tuesday。 sound good。So。

We're gonna focus more， at least in this， in this particular slide deck。

 I focus a bit more on the earlier stuff simply because， you know， it's farther away。 So， you know。

 the stuff on torch N， N data set the optimizeizer。 Hopefully that's very fresh in your mind。

 you don't need too much too much。Re too much， whats this too much recapping。 There you go。

 Too much recapping on that。We will'll just focus more on the stuff we did in the beginning of the course。

 so if we remember in the beginning of the course， we started out with tensors。

 you know tensors storage memory， how tensors are stored in memory。

 how they' slice all that good stuff if you remember strides that you you could copy a tensor and either you could slice it up and depending on how you slice it。

 you could either allocate a whole new piece of data to it， or you could reallocate。

 you could change around the indexing scheme so that you don't have tolocate any new memory。

 you just change around sort of the strides in size of each dimension to get what you want。

RightSo that's what we'll do today。So that's the idea behind creating， a view of a tensor and。

There are other important factors that we had to consider， for instance。

 major one was operators with the underscore the underscore next to them imply a in place operation。

And do not allocate new memory。 That's a pretty big one。 That's especially important。 For instance。

 when we're doing gradients， right， when we're calculating。

 when we were doing gradient descent and wanting to calculate the gradients of。

Parameter with respect to the loss function。 If we said， for instance， WGD equals WGD。Times。

 you know， step size， times gradients。That's bad， right。

 because it reallocates a new tensor and it reals a new tensor and assigns WGD to be a new tensor that doesn't have require gradient equal to true。

 right， So these in place operations are essential because we want to maintain the properties of the tensor。

 We don't want to reallocate a tensor every time we go through a training loop， right。

 So that's why to in operations exist in Ptorch to allow us to sort of define a model be able to do operations on parameters without having to reallocate the tensor。

And of course， again， I said Tensor views could share the same memory， tensor arrays and of course。

 we talked about tensor slash array slicing as an efficient way to collect an index variables。

 pretty much anything that you could do with NI， you could do with torch。Barring a few edge cases。

 but。Most of the slicing， most of the slicing ideas with tenss with the with the torch library are taken from nuy directly。

 Okay， so pretty much anything that you've done previously with nu。Same same thing with T。嗯。

And of course， you could use Boolean operators as truth arrays to separate elements based on a condition so。

Let's go to that。 Let's try to find examples of that， and。On the exam， I'm gonna mostly focus on。错。

Actually， I'm not gonna Im haven't decided that yet。 Okay， I'll leave， I'll leave that thought。

 But let's have a particular。Let's see a particular data points。 So we have。

This we have this piece did we have this code segment。And so。What do we want to know。

 We want to know， does B share the same pointer as。Pencer a。This tensor B。

Share the same pointer as Tensor A。 What is Tensor A， by the way。Let's just start off with that。

What's the shape of tsse。No， please tell。Yeah，3 by two tensor is0。 So whats the， how many rows is it。

 Is it three or two。3， yeah。 So threearrows， two columns， all zeros。 Okay， so that's a。 so B。

Is equal to a that cosine underscore。cosine underscore。What do we think。

 Does B share the same data point， Does B share the same pointer as a。Is does B And A share the same。

 Yeah， does B And A share the same data pointer。 We we knew with with Tensor is stas。

That a tensor itself is a struct， right， A tensor itself is a struct that contains basically a lot of information about the tensor contains a lot of attributes。

 So， for instance， require gradient is one of the attribute a tensor could have。

 Usually it's set by default to no。The stride， the stride or size of each dimension also attributes in the tense tensor that allows you to adjust that allows you to adjust that allows you to slice the tensor without allocating new memory。

 and arguably the most important attribute in a tensor is the data pointer。

 which is specifically a pointer to a physical block of data。

 a physical block of memory in your computer。Right， and so depending on what we do。

 either pi towards will choose to keep the data pointer the same and just change around the attributes to create the new tensor。

 or it'll change the data point， basically allocate a new block of data。And then that。

 and then that new， the address of that new block of data becomes the pointer to the。

 it becomes the pointer， becomes the new tensorors data pointer。So sorry。

 that was a bit of a tangent but。Does B share the same pointer as a show hands。

 who thinks B does shared the same pointer as a？Okay， nearly everyone。

 Does anyone think B does not share the same pointer as a。No， okay， well， let's test that。

So we have our little helper function as usual。And。I should go back and run this， there we go。

And so if we run this， we are simply asking if the store if the10。

 if the a data pointer is equal to the B data pointer and what's nice about this equality is that it's overloaded。

 So even if there is a offset， it'll still give you truth or false。And it gives you a true。 And。

 of course。Type storage is deprecated。Everything I use is dedicated。 So type sources。 And so yeah。

 they do share the same data pointer。 Good， good， good， good。 I'm happy about that。

 So does C share the same data， does she C share the same data pointer as B， show of hands。

 Who thinks she C does share the same data pointer as B。😊，Who does not think she'd see。Okay。

 nearly everyone。 Why not。Yeah， please Ben。You are right。Although。

I'm trying to think of a counter example， because I think there is a counter example to this。

 but I'm not sure。 actually， no， you're not。're Yeah， I think you're right。 Yeah， let's go with that。

 Yeah， I don't。 I can't think of an example where the ad operator would cause it if you used ad。

 it would leave a， it would leave a。It would leave the thing in place， yeah。You're good。 Yeah。

 So if we do our little helper function， we don't need to define it again。

 And so they're not the same pointer。 So the way I would phrase this。😊。

And there's I don't think I don't think your explanation is necessarily wrong。

 But the way I would sort of phrase this is that C has different data values to A And B， right。

 The C is pretty much just multiplying C is pretty much just adding A and B together。

 So C does not contain the same data as A。 And C does not contain the same data as B。

 It's just totally new data。 So because of that， you have to allocate new memory because。😊。

It is a new memory。 It is a new thing。Alright。嗯。But， yeah， but I think。

 I think you could you could go with that rule that if you're using the ad operation and you're not doing anything in place。

 then it's almost like you'll never have the same data pointer as well。

I'm trying to think if there is a。There is a dot sum you could use with_。Yeah， there is， if you。

 if it's a scalar， if you add in like a scalar or something。 that's so yeah， that's。

 that's what I'm thinking。 So if you， yeah， if you add a scalar， but yeah。

 you would have to do the in place operation。Yeah， this is a good question。

 I'm gonna have to think about this a bit more。 But I think you， I think I think Ben is right。

 I'm pretty sure Ben is right。 That's the hard thing about these libraries is that there。

 there's always a counter example with Pythonons。😊，Oh， man， I dont really don't。 I feel like。

My voice is too loud。All right， hopefully that helps。Okay， good。

 so C and B do not share the same data pointer， mainly because the actual data values in C are going to be different than A and B。

 and we don't want to necessarily destroy the data in A and B yet because we might need it later on right Who knows？

P portion is is scripting language， so you have to be able to keep these so you could reassign them so you could process them out and apply。

Okay， so。What would we be printed if we printed each of A， B， and C。Who wants to try this。

It's going to require me to zoom out a bit。It's okay。Basically。

 we're just asking what the values of A， B and C are going to be。I could tell you right now。

 print it， if we say print a bunch of tensors， they'll just say tensor。

Like wrote print actual tensor values， tensor print actual tensor values， and so on。So， so really。

 the question is what are going to be the values of A， B， and C？Yep， please。Okay。Okay。

 so A is3 by two， all zeros。 B is3 by two of all ones， and C is 3 by two of one plus zeros， right。

So what do we think， happyappy with this or no， no， Dominic， please。Yeah。

So there is a hint actually in previous in the previous parts of the problem is that A and B are and B right so they can't be different so but but the idea is that A do cosine when you do an in place operation。

 that's literally what you're doing， you're doing the operation on the memory of that data。

 So even if you didn't have B equals there。 if you just said a cosine stuff。

 it would change everything to all ones still right so because of that。

 you have a is equal to3 by two of all ones B is equal to 3 by two of all ones and C。

 what do we think。😊，Where you once？Ts， yeah， itll be all twos， so we could just check ourselves。别了吗。

We could check ourselves and see， in fact， yep， A， B， and C are all。哎。A and B are all ones。

 C is a all twos。 Okay， there's gonna be a question like this on the。

 there's gonna be a very similar question to this on the exam。 It's gonna be a trap。 Don't fall。嗯。

Good。Okay。呃。What else do we want to do right o。Soom out。嗯。

So let's consider a code snippet below that creates。A 10 by 10 tensor。

Of randomand instegers between 99， between negative 99 and9 positive 99。嗯。Makes sense。And actually。

 let me run that。Just to make sure we have it。 Yep， there we go。

So10 by 10 tensor positive between negative and 99 and positive 99。And then。We would like。

Ds who contain the top right quadrants of a。Top right。 So these values here。What should。

 What should we basically change this expression to to accomplish this， And， in fact， I am going to。

There we go。 I'm going to say D is equal to。A something。So what should we。

 how how should we slice AF to get the top right quadrant of。嗯。

How should we slice A up to get its top rate quadrant？Yes， please only。I think you'd have to do5。

You would have to do yes。 So you would have to do。's， let's do it，5 to 10，5 to 10。ぱい。5 to 10，0，2，5。

 Let's see。0，2。5。Let's just print that。 Let's see。 What do we get， We get 86 to 25。

 So we get this one。You get this kind requirement。 What happened， Downing fix it， fix it。

 I know you could。Yeah， I did。Yeah， yeah。's it's zero to Yeah， I do that all the time， too。

 But you're right， I mean， your fundamental question， does the five get included and that's， yeah。

 it doesn't get included。 Of course， with a range。嗯。Switch other ones to five then， oh， top rate。

Ppperright， I was thinking hot left， yes。There we go。Yeah。Easy， easy， easy。What is。Ma， at least。

What if。What if we didn't know it was， what if we knew it was two dimensional。

 but we didn't know the size of each dimension， but we still wanted the top rate quadrant。O。

So basically， I don't want to include。These numbers， the actual numbers， I wanna basically make it。

More generalizable。So that if a was a like 42 by 23 a 42 by。I don't know， something even。52。

42 by 52 matrix。 we could still get the top a quadrant with the same with the same expression。

 How would we do that。 Yeah， please， Patrick。😊，Yeah。Yeah。Yeah， so a A。Let's say0 over2。And then。

A good thing to do is this will。 this will definitely give you an error。 Well， we could try it。

 I could show you guys。So this gives you an error because this will return the divide by two returns a flow。

 so we can just do int。So that still works。Is that correct。 Yeah， oh， sorry。

 I had had a weird promonition。 So yeah， we just use a dash。 that's the major。Okay， good。嗯。Everyone。

So。Let's say we want H to contain all the multiples of four。In the third column of a。Exite。

What should EG and I be to accomplish that？So， actually。Make a new code cell。Hello， I'll copy this。

So we could experiments。And then。Oops， well of course that didn't work。Pris。Nope， no。

 print E print H。So I mean， we don't have to stick to this format very firmly。

It's probably not a bad thing too。To do that。So。How should we get only the values that are divisible by four and by third column。

 we are keeping it。To this。And actually， do we have any values as visible by four？Well。

 we in this case， we'll just say the third column is the column number 3。Itll just in fact。

 I'll just change that。 we would like to。In in column 3。And how。There we go， good。That improves it。嗯。

Yes， okay。So what do we think， how do we accomplish this？Yeah， please。Okay。Okay， so。How。This。

It likeで。0。Yeah， yeah， count 0，1，2，3。Okay， let's just see if that first part works。 Let's see。

 this is column 3。Yes。Yes， this is column3， Also there is no multiples of fours there here， nope。

 here， let's just regenerate this real quick。Damn you。It got 60。 Yes， okay， good， good call。Okay。

 so we got， we got cut。 we got a divisible by 4。 So we should at least get negative 6。 Allright。

 so how do we， how do we。😊，How do we get only negative 60？Oh， come on。Yes， sorry。上登录一看到。

And then wait。 So we're， okay， say going。Okay， so。Let me see。I'm going to keep this here。

keep this here， I'm going to or E something。Something。

So you're saying just have a four loop  four eye in a range。When。1议。Then。え。If E I。Mouluous。

4 is equal to 0。What H doend， maybe。E i。The i。Yes， that。Okay。

 and we got to initialize H toV something empty。All right， let's see。Yeah， seems to work。

Seems to work。 I will give you this。 It does work。 And honestly， if you put this on the exam。

 I won't the market wrong。 It's it's correct。 I'm not one of those people that's like， oh。

 your code has to all be like I'm not like one of those pythons。

 That's like everything has to be done in a single line。It's， it's a little absurd。

 There's a simpler solution。就这有。Yeah， please，Okay， in here or in here， okay。O。异议。Like this。Oh。

 beautiful， oh， beautiful。 Okay， so we do that。 That doesn't。 And you。

 and your explanation is dead on。 So let's let me break this down into a little bit of two parts so we could view exactly what's going on。

😊，There you go。H do EI。 And then so if we print EI。No come on。There we go。

 What does it do when we have， when we have this。Expression on a vector。

 it gives you a new vector of false true and falses。 so as we'll notice， it gives you false false。

 true。 This is corresponds to false， not not divisible by 4， not divisible by4， divisible by4。

 and the rest are I guess not divisible by4。 and then you just put those true vector true and falses in there。

Then everything just sort of works out。 And then you that's， and then you。

The true and falses basically means I want this element， I don't want this element。

 I want this element， I don't want this element。 and so when you do all that。

You get a vector of only the indices that were true。Yeah， that's a very Python specific thing。

 but it is beautifully compact。 So I guess that's one of the reasons people like， again。

 one of the reasons people like Python because there are tricks like this that make things sort of beautiful。

😊，Yeah， please Dan。So you're saying because a is 2D。 Why isn't E 2D or。Oh。

 E E is one dimension all right。 so we could see that here。Yeah， E is one dimensional。

 but I do see what you' I do see what you're saying that it feels like a is one dimension A is two dimensional。

 So at the very least like you should E should also be two dimensional。

 even though this dimension or this dimension will just reduce to one right it will be a size of one Python takes care that sort of I I think it's implicit in when you do slicing that it basically runs sort of a squeeze that reduce that gets rid of the dimensions of size one。

And actually， I should。 I mean， that's， that's what。Remember， the squeeze。

 the squeeze function gets rid of dimensions of size 1。

 The unsqueezed function lets you add in a dimension of size 1 somewhere else in the in the。

Somewhere in the matrix and the tensor， right， that was a kind of a。I don't think that's specific。

 I don't think that's specific to torch， but it is。Used a lot as short， I should say。Yeah。

 makes sense。Is all this coming back to everyone？All right。Allright， so。Then you're algebra。

Vinear algebra， we have。A bunch of stuff。嗯。We have。 So linear algebra was mostly devoted to。

Matrix calculus， whoa， we talked about solving systems of linear equations with pitorch that was pretty selfexplanatory and I don't think I'm going to test you guys on how to solve a system of linear equations with pitorrch because I mean it it's。

Trivial， so。So。That homework problem is probably staying in homework， but。Again。

 we talked about how we could represent。Vectctor is of functions and derive and basically take the derivative of vectors of functions with respect to another vector。

 So a lot of the linear algebra part of the course， part of the lecture was on matrix calculus。

So there will be at least one matrix calculus question on the exam。

 study the examples from the sample， from lecture， from homework。

 and I think you'll be pleasantly happy with what you see on the exam。Let's go through an example。

Let's go through a sample problem。 And actually， I'm going to jump onto my。IPad。

I'm going to jump onto my iPad。And I got it。No worries。On notability or not。Right there。O啊。

Why isn't this working。Okay。And let's。There we go。There we go。 All right， so。嗯。Let's the problem。

s let's sample linear sample sample， what is a matrix calculus problem that let's go through is。

The derivative of the partial derivative of F with respect to x。Where。我也。There we go。N x is equal to。

One half。AX。Squared， square。And squared least means squared and x is a vector。 y， is a vector。

F size N and a。Is a matrix。Of size， N times M。Yes， okay。嗯。OK。

Does that make sense So it's ax1 a squared。And we want to take the partial derivative with respect to x。

 where x is a vector， a is a matrix， and so the function F of x is1 a yep， that all makes sense。

Any questions here， yes， please。Oh， perfect。 That's what I was gonna just ask。

 So literally the sub sort of two is the mean is the mean square distance。

 I think mean square distance。 If I'm remembering this term right。 So literally。

 when you have a matrix or if you have a vector， I should say。

 if you have a vector and I want to write this as a is a。😊，Vor。嗯。Of size。Yeah， of size that。

A is of vector size n， then this then。This would be equal to the absolute value。 Well。

 you don't need absolute value， but。This。Is equal to the square roots。Of the sum from of。I equals 0。

2， n。us1 of a squared。Of a， Yeah， of AI。Okay， so basically。

 it's literally calculating the magnitude of the vector。 That's all that means。

 So all this means is calculate， you're calculating the the size of the vector。

 And then this term right here is literally superscripts。

 So what this does is that you're basically getting rid of the square root。😊，So this。

 you'll see a lot in。This you'll see a lot in， I mean， this is literally the loss function here。

 right， That's why you see this a lot in machine learning。

You want to get but you have to get rid of the square root， which is why the two is here。

 But this whole thing is the vector the vector magnitude。 So that's all that means。Makes sense。Okay。

 I wanted to be sure I introduced it because I don't know if I use it into lectures。

 I don't remember using it lectures， but it is very common in books and stuff。

 so I wanted to make sure you guys knew what that was。嗯。OK嗯。So， knowing that。

Knowing that literally all this is is basically。Yeah， the double， basically this。Is A X。

Transpose times a X。Right。嗯。So that's all that， that's all that amounts to。 So how do we handle。

How do we handle the derivative In this case， What is。

 what is the shape of the derivative going to be， Oh， please， Oh， sorry， question， yes。Sa it大 again。

Yeah， yeah。 Yeah。 So it's going to be a vector size N。This is just， this is just an example。

 This is separate。This is a se。Oh， this shapes won't work well。Oh， oh， well， I mean， oh。

 I see what you're saying。 Yeah， okay， let's do that。 Let's do that。 Let's just make sure。

One by and is that worth？And by one。And by。of N times。So， you have。Oh， did I do this wrong way。

 I have N。I have an indices， wait。I have x。So， this is N。This is N length。 And then I have a matrix。

 that is。Oh， I see。Oh， oh， oh， oh， yes， yes， yes。 Okay， Got it。 Got it， Got it， got it。 Okay。

 so it should be。Or it should be M times N， right？ Well， there's a couple different ways to do this。

 Let's keep it like this。 Then we could just。An tiean， right？Does that work？Yes， yes， okay， okay。

 sorry about that。 Yeah， you're right， You're right。Oh man， matrix， not， man。Okay， so okay， so。

That makes sense okay， thank you guys for correcting that。And。Get rid of this。

 So what should we do in this case？Any thoughts on how to， Any thoughts on how to。

Handle this problem。You know， we could simplify this a bit。We need to calculate DFDX。

But we haven't seen this before。A X， but。What if I ruined that。

What if we say y is equal to a times x。Then。Then we could say， F of。X is equal to one。Why。Squared。

So this is just like。One half y transpose y。Yeah， that makes sense。But then what does F。

 what does D FD X equal。Oh yeah， you absolutely have trainroll matrixtri。And matrix calculus yeah。

Right， yeah， yeah。I do。So so， okay， so so you're a couple has stepss ahead of me。

 But you're not wrong。 But so what would D F the X is equal to since we have chain rule。

 what we have。You would have the derivative of y transpose times y。Yeah。Yeah， Cha， right。Yeah， yeah。

 So， so okay， So I think I think you guys are， you guys are right。

 But I just want to write this explicitly。 So so DFD X will simply be equal to DFDY times D Y， D X。

 right， So I know that's really you guys already got that。 But I I want to write that explicitly。

 so in this case， what is DFDY。😊，And you said it multiple times， right， you said。Yeah。

1 half y transpose because this multiplied times y。 I mean， it's literally like normal calculus。

 Y transpose。 then what is D Y， D X。D， Y， D X。D，Y， D， X， Y is equal to A X， So D A X。

Times the derivative of x， what that equal to？ yeah。A。So。So。Yeah， that makes sense。

And then we could write So the D FD X。Is equal to one half y transpose， which is simply。

A X transpose。Times a。And if you stop here， that's absolutely correct。嗯。It's absolutely correct。

 But you， if you， for instance， another way to write this is taking the transpose of all。

 if you take the transpose of DFD X。You would get the transpose of this。

And so one half comes out of there， you would have to reverse the matrices。

 so you would get a transpose。A X。And typically with matrix calculus。

 you don't necessarily care if you get DFDX or DFDX transpose， you could write it either way。

 people usually call it and people usually accept it either way。

 because it really depends on even that value there， it depends on how you define the dimensions。嗯。

So， yeah。Does that make sense？So not too hard。 don't forget the chain rule。 but again。

 one of the things that one of the things that you just should be careful of is， I mean。

 it's just matrix calculation。 matrix calculus， I'm just gonna ask you a very simple matrix calculus question and your reasoning behind it。

 So please give some reasoning behind it。 look at how look at you have to get some reasoning behind it。

 Okay， I know even though even though the solution will be obvious。

 just make sure you're able to understand the logic behind it。😊，What else， what。

 what else do I want to， Well， maybe， maybe I'll give you a difference。Do I want to do that？

 I'll I'll write out because I don't want to spend all all day on。

 I want to get to the compensation graph question。 But another way to compute the partial derivative is simply to say。

诶。X two equal a one half。えエ。Squared squared。 This is equal to。One half。AX transpose Ax， we said that。

 so now Df。D， X is equal to one half。Di。A X。Transpose。Dx。

Just to transpose just the derivative of this。嗯。AX。Plus。AX transpose D A X。Dx。

So we do the product rule， right， product rule still works and matrix calculus。

 and then we do one half。We just simplifyified it a bit， so we reverse these two。

 we reverse these two， we reverse the order of these two by using that transpoposed property。

 we simply say DX。D x。T A X is equal to。 We reverse these two by saying it is oh， plus。D， A X， D， X。

Transpose A X。Oh， I caught myself， oh， weve made a mistake， but we'll come back to it。Is equal to。嗯。

Well， it's both derivative is transpoposed because we're reversing the order of the operations here。

 So it works out to be the same thing X transpose I mean， x transpose like a transpose B。

 a transpose A transpose times B is equivalent to B into B transpose times a。

 So we could so that's like a neat little matrix identity。 and then。You simply say。Oh， that's why。

 Okay， we simply don't need to。We don't need to， bring this out of parentheses。 and we simply say。

This gets negated because we have two of this term and DA X。Dx。Transpose A X。Is equal to。equals this。

 And then this equals。A transpose Ax。So。We missed we're missing one half。

I will tell you that this solution is correct。This solution is correct。

I I miss I missed the air last time。 but theres but the one half shouldn't be here。

Where did we make the safe？anyone does anyone know？Yeah， please。Y， yeah。 I wasn't paying attention。

 but yes， the FDY right here。This this is equivalent too。Another way to think about this is。

One is one half x squared， right， So the derivative of this。

 you would have to carry out the two and cancel this out。 So so D FDY should just be equal to。

Why transpose， and then you would get rid of that one half。That'， I wasn't paying attention you。

Shame on me， yeah， but hopefully that makes sense。We learn more from our errors， right？嗯。O。

And if you do， I mean， I encourage you just do out the summation of this。

 just do out the summation of this term， and then you'll see why that is。Make sense。



![](img/f856d67ad97d9a16753bdf18d548fa14_1.png)

Okay， so last thing we're running short on time。

![](img/f856d67ad97d9a16753bdf18d548fa14_3.png)

So I want to get to a computation graph question。And in fact。Let me jump quickly back for。Yeah吗。

There we go。嗯。There we go。 So if we remember computation graphs。

We're incredibly important for calculating gradients， of complex functions so。

We have this thing called back propagation。 and it works by basically for every step。

 we calculate the gradients and then multiply it by particular learning and by a particular learning rate and then adjusting the step size so。

The important thing to do， the important thing to note is that a lot of our earlier functions。

 we calculated the gradient directly using the chain rule right。

 So remember to train chain rule is very important。So it's very important。

 There will be there will be a question on calculating the gradient for a complex example where you'll have to use a chain rule on the exam。

 So that is important calculating a gradient directly。 But the other important。

 But the other thing is that we talked the other thing we talked about is that occasionally。

 we don't necessarily want to always have to calculate the gradient by hand。 We maybe a lot of times。

The actual function， the objective function will be super complex， right。

 It'll be something like this， right， So calculating gradient by hand， while not impossible。

 it's just very tedious。 So that's where computation graphs come into play。

So we had a computation graph question and we had a computation graph example in lecture。

 you guys did a computation graph example in homework。

 there's another example in the sample midterm and let's go through a computation example right now。

So。What we want to do with this computation graph。Its simply to be able to calculate the gradients。

But before we could calculate the gradients。We need to represent the。

 We need to be able to represent the graph。 We need to be able to represent the function using the graph。

 right。I didn't include the values of each node。 I think I think we the I mean。

 the idea behind the first thing we could do is。2。Well， what we do。 Well。

 the first thing we could do， we could hand calculate the partial derivative。 Yeah。

 let's we could start off without hand calculating a partial derivative。

 Then we'll try to calculate the partial derivative using computation graphs。

 And hopefully that will close out our。😊，Our discussion。Okay， so let's go back to the iPad。

Real quick。Let's go back to the iPad。I want you。Okay， so first thing。Calculates。Oh。

 I'm not a big fan of the bright blue。Let's just keep it black。Calculates。第呃。The X。And the。D。Why。

And in fact， I will copy this down。Happy to keep everything on one screen， come on。妈逼。

Okay there we go。So。So。I think a lot of you are already ahead of me。What is DFDX。

Anyone want to just wing it？You guys just chain rule it basically。

 but I don't think this one is too bad to just sort of you don't need to write down too many intermediate steps for this particular one。

嗯。Yeah， please。For。Cosine。X， Y， O， X， Y， Yes， times。Negative sine of X， Y， good。Times。W。Yes， yep。

And then， plus。Why。Okay， so yeah， I put that negative there。 Oh， actually， let me。

Maybe to keep our sanity， y times negative sign。X， Y。Over what。Cosine， X， Y， yep。Yep。

 pretty much bang on。 And just just to we reorganize this a little bit negative4 cosine X， Y。

Sine of X， Y。Negative for y of x， y is times plus or minus。Minus。Yeah， minus。Y， sine， X， Y over。

Cosine。X， Y。Just cleaned up with bit。 All right， Who wants to do DFDY， very similar。Daniel。

 you know that？Yeah。😊，Yeah， negative 4 x， cosine， X， Y， sine。X， Y。Minus。I over cosine。X。Okay。

 brilliant。 Alright， you guys got this。 Okay， so we've established you guys， we've established。

 you really know the chain rule。 fantastic。 Alright， so。😊，Let me copy this a little lower。Copy。

 can we do this。Yes， can we do this pace， Yes， oh， thank you， notability。All right。So。Right now。

 and let me， oh well。Maybe I can move this in closer。😔，Yeah。There we go。Okay， so。We want。

This computation graph， specifically。To represent。This function。H。Now， in reality。

 there are multiple computation graphs that could represent the same function。 So I won't be， so。

 you know。Is this fair yes or no。 I mean， the question like。

The question is more about how do we fit a function to a computation graph。

 But but I will see that there are multiple different computation graphs that could fit to a particular function。

That being said， this is a fun little exercise to try to get a particular computation graph working。

And I could tell you， there is a set of values that will be able to represent this function using this computation graph。

So we want to assign W1， W2。W 3。W4。We want to assign functions to W1，W2，W3，W4。W5。W5。6。W7。NW8s。W8s。

Such that。This computation graph here。We'll represent this function， okay。

So it's basically like to fill in the blank challenge。

Fill in the functions for each of the W's to get a particular computation graph going。Let's actually。

 I'm gonna fill it out on the graph itself。I mean， I could do that， right， yep。And I'll do it， in。

Yeah， I'll do it in black。 It forward pass。 So what should the values of W 1， W2 W 3， W 4。

All the rest of them be。 What should those functions be in order to get the F of x to match the F of x we desire。

Does anyone want to give it a shot， Yeah， Ben。Okay。Yep。Yep。Yep。Okay。4 W 5，4 W 7， Wait from7 to， yeah。

Okay， okay， LN of W7。That's good。Bye。And then。And then， two times W6。你一。Yep。Dying on the money。

All right， I have no complaints。Does anyone else have complaint？No， are ever happy with that。Alright。

 good。 So the forward pass this seems to work because if we go through the forward pass。

 then we have。And I'm going to write this in green if we go the forward Pass or blue， bye。Yeah， blue。

This W3 would output X， Y， W， then W4 would output cosine。Of x Y at W5。

 the output would be cosine squared X Y at W7， the output would be。Natural log， cosine。Of X， Y。

And then at W， the output of W 6 would be two times the cosine squared of X， Y。

 And then W at the output of W 8 would be two cosine。Of X， Y， is cosine squared of X， Y。Plus。

 natural log of cosine of X， Y。Which is what we wanted。That matches， that matches， we're all happy。

 right？Okay， so。So what do we do now？This notes is going to get very crowded in a second。嗯。

So now we want to calculate the partial derivatives。 We want to calculate the partial derivative of。

D F， with respect to DW8s。We want to calculate the partial， So that's this way。

And then we want to calculate the partial derivative of。D。W。7even。With respect to。DW 8 with DW。

With respect to DW8 with respect to DW7， W8s yes。EW 7。Going， is this going correctly， Yep， okay， Yep。

 And then we want to so on calculate the partial derivative of D W 7 with respect to W 4。This is DW。

Eight with respect to W6 and so on。So let's just fill out those partial derivatives。

Let's fill out the partial derivatives and let's just fill it out on the graph itself。Because。

Why not？ It will make It will make things more visually interesting。So what's the partial derivative。

 D F， DWA， What's partial derivative here？Yep， one， good。1。What's the partial derivative from DW DW6？

Derivative with respect for， with respect to。W6。It's just the W derivative of W8 with respect to W6 is1。

Divative of WAs with respect because WA is this function， don't get confused。 WA is this function。

 and so the derivative of this function with respect to W6 is one good。

 the derivative of WA with respect to W7。1， good。The derivative of W8， we're going from here。 I mean。

 the derivative of W6 with respect to W。W 6 with respect to W。To be5。Yes， yeah， okay， y， okay。

 just making sure the derivative of W6 with respect to W5。Two， yep。The derivative of W 6。

 with respect to。W。With am I。Yeah， yeah。Zach， let me see， I might have a mistaken mind。36 with。

W 6 equals 2 W 5。 W 6 equals 2。 W 5。 Yes， there we go。 Why don't I put W 6 equals 2 W 5 here， yeah。

2 W 5。 Yeah， that's it。 Okay， I was wondering about that。 Yeah， like why is W6 there， Okay。

 and W 5 squared， I think I W 5， this would be W 4。 That's where。😊，I went wrong。 There we go， God。

 okay， okay。The derivative of W 6 with respect to W 5 is， of course，2。

 Does that make sense to everyone。 Sorry， Okay， yeah， thank you。 Sorry about that。 Okay。

 so respect of W 7 with respect to W 4， What is that equal to。Yeah， one over W4。

W7 with respect respect to W4， yep going over W4。The derivative of W5 with respect to W4。2W4。

 I heard it， yep。And then。The derivative of W4 with respect to W3， what's that？Yeah。

 negative sign W3。Llln of W yes， yes， thank you。I lost my mind somewhere around there and started in lost count。

 Thank you， yeah。嗯。And then W3， the derivative of W3 with respect to W1。Wass that equal too。W2。

 exactly。W2 derivative of W3 with respect to W2。W1， okay， perfect。All right。All right。

 so we calculated the。We calculated the partial derivatives for each。Noode for each successor node。

 Okay， so that's simply the reverse location。 And so。Now we need to calculate the ad joints， Okay。

 basically the running。The running， the running derivatives。Okay。So。你。

Derivative of W8 with respect- I mean， the derivative of F with respect to W8。Is what？One， good。

 And let me put it in three。1。Every we go。Sa I。Yes， the notation is W8 bar。 Yep。

 this is I should put the notation here。' this is what's called the a jointins， right， So W7 bar。嗯。

Yeah。W7 bar， what's that equal to？1， yep。W5 bar。W6 bar is also equal to1。26。B。Equal to one。

 And then I'm going to stop doing the WW bars just for a sake of time。 So what's the W5 bar。Two，Yep。

 what's W。4 bar。Yeah， so one over W4 plus。What was it。 Yeah， plus for。Was it 4W4？Yes， okay， yep。

 times two， yep， W4， W4。2W。 so it's just。2 times 2。 So if we just wrote it in parts4 W4 and1 over W4。

That makes sense， and then so we got a total thing here。And then what's W bar3？Now it gets tedious。

It's just multiplied。 It's just the multiplication of negative signine W3 times these。

 So's a negative sign。W3 over。Then I assign W3 over W4。Negative signine W3 over W4。Yep， minus。嗯。

Minus。Notability， yeah。Minus4， W4。Side。W。3。The correct yep。These scam calls have gotten nuts。

And then W2 bar is simply negative， W 1。Sine or number yeah， no， negative。 I mean。

 W1 bar is equal to negative W2 times。Sign。W3。Over W4 minus。4 W2， W4 sign of W 3。Okay。And then。

 of course。X bar。 Well， do we need to calculate X bar。 Oh， maybe you could。It's the same thing， yeah。

So just to make sure， just for our sanity。Let's get this and let's do the substitutions。

 copy this somewhere here。There we go。Pate this loop。Okay， so let's bring this down here。

Let's just say down here。 So what is W2 equal to， It's x times the sine of W 3， which is X Y。X， Y。

 oh， should it be Y， yeah， yeah。W2， yep， it should be a Y。 Ys， thank you。 negative Y over W 4。

 which is what is W4。It's negative sign。I should have left that up。 Yeah， it's negative sine X， Y。

 no。W4 is equal to。Yeah， cosine X， Y， Yeah， why am， Why am I pausing， Yeah， cosine X Y。Posine X y。

 then minus4 times W2， which is y times W4。Which is cosine X， Y。Times。Times sine of Xy。Sine of xy。

D f。The x。Or otherwise known there'll be one bar。And so does this match what we had previously？Yeah。

And we do the same thing for DFDY。So everything works out。Okay， all right， so literal Tious。

 but hopefully that all made sense。 I will post the rest of the the rest of the the rest of the lecture。

 but it wasn't， I didn't really have any more problems。 It was just basically a recap of the stuff。

 We have we have addressed so far。Graient disent back propagation， linear regression。

 linear classification and。And I think probably for the cheatche。

 I think I'm just going to include one sample of the torch do n N plus data set code。

 I think that's all you need。 I don't want I don't want to put too much stuff into the cheat sheet because then I got to make the problems more complex if I don't put in a lot of identities and stuff into t sheet。

 I could just test on those identities， which would be nice right So I'm just gonna put in like a sample piece of code for the cheat。

 And so you could like know the syntax， but otherwise you shouldn't need any complex function。

 you shouldn't need to have any complex functions that arise and stuff like that。

So hopefully that makes sense。 I will see you guys on Tuesday。 Have a good weekend。

 Home 6 is still due Monday and study for the midterm。 And yeah。😊，Have a good weekend。Hey。我れ在す。

It's in lecture 230。Sure。Y D x with respect to x is equal to a。Well， the function is just AX， right？

Yeah， so if it's just A X then the derivative of that function， it should be just a。I mean， yeah。

 the partial derivative with respect to x should be just a。

 It should be it's like a is a constant in that case， right。Yeah。A white。よしいでバイ。The and I either do。

Contrat this one and the。If I in2 second， I got this。You get pretty much the same steps， yeah。Yeah。

 I mean， so so this is one of those things in matrix calculus。

 you don't necessarily care about like flipping the flipping the。The way we're using it。

 I should say， the way we're using a lot of matrix out calculus is's very loose。

 So you don't necessarily care if you flip the rows and columns a little bit。 I mean。

 as long as sort of the dimensions are consistent， then it should give you the same result。

OhSo this one is over。 Yeah， yeah。

![](img/f856d67ad97d9a16753bdf18d548fa14_5.png)