# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p05-Lecture-4---矩阵微积分与计算图--BV1Rww4zXE9a_p5-

All right。Sorry。Yeah， so hopefully everyone had a good weekend。嗯。And yeah。

 so we're going to continue our lectures in 364。 Today is the fifth lecture， lecture number four。

 if we're counting from zero。And today we're getting ever closer to。That white whale。

 that is gradient descent。 That is basically the core of。Learning algorithm everywhere。 So today。

 we're just going to。We're just going to brush up on the matrix calculus a little bit more。 We went。

 We started it last week， but。See some eyes plays over， so I want to just bring it home。

In this lecture， just to make sure everyone has that down。Will be important later on。And then。

We're going to go into we're going to revisit computation graphs。

 we're going to revisit how computation graphs interact with that matrix calculus。

And then we are going to end on some complex computation graphs that we will use next time。

For gradient at this end。 Does that make sense several。So。Let's， oh。And， of course。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_1.png)

I forgot to hit next。 Okay， one small note， the， the。

 the version of the slides that that I put on the website are slightly older than what I have right now。

 it has basically same content， but I just。The the front matter was was wared weirdly。

 and I changed it out the last minute， so I'm going to update it after the course。

 but you should be able to follow along even so。Okay， so。Let's recap matrix calculus。And let's see。

 let's see if you guys。Learned a lot from last week or if we knew what we need to go over so。

Let's say we have a scalar。A scr。That's one value。 that's single variable x。

And a vector of functions， F1 through Fn。What is DFDX？Yeah， I'm both looking for what's。

The shape of the FX。And what are the values inside the？Yes， please。Yeah， yeah。 So yeah。

 exactly on the money。 So the derivative of F with respect to x is simply be a vector where each element of the vector is one of the functions of F differentiated with respect to X X。

2。Nice little warm up。A little harder， given a vector X。And。

Given a vector x and a vector of functions。1 through FN。 What is the FDF。It's a Jacobian matrix。

 Yeah， so what， what does， what does the Jacobian matrix look like。Dirative。Okay。

 so let's let's say we're going to do en numerator format。 Actually。

 that this is going to be a whole thing to describe。

 So let's let's the derivative of F with respect to x。 and I don't know why I put that there。

Let me change that。Of F with respect to x。There we go。Is simply。The derivative。

With a gradient of each of the functions。And then。The gradient with the gradients of each of the functions。

 and then gradient each of the functions disd。Respect to x， and that should be capital X。

 I'll fix that later。Capital X right there。And so。The derivative with respect to x for the whole thing。

 So taking the derivative of a single function with respect to a vector gives you a vector， right。

 So we have we start off with a vector of functions。

 And then we take the derivative of each of these functions with respect to a vector。

 which means that each of these elements gets turned into a vector。

 So when we start off with a M size with a vector M size vector quickly turns into a。M by N matrix。

Right。Where each of the elements of their matrix。The columns correspond to the elements of x that we are taking the derivative with respect to and the。

Rose corresponds to the function that we are taking the derivative of。So that makes sense。

 and of course， as you correctly pointed out， that this is what's known as the Jacobbian。The Jacoban。

 which is simply the。The change of a vector of functions with respect to a vector of variables。Okay。

 good。 Yeah， I think that's good。That's good， good。All right， so。

Let's go over an important one that I that I didn't explain well last time。

 but I'm going to explain better this time。Consider a matrix A。

 You have an actual matrix A of size M by N， and a vector x。Of size n times 1。What is。A x。

I'm going to stop correcting this eventually。ForRight now， what is the derivative of A X times。

ItWas a derivative of A X with respect to that。So who remembers looked this place before。

And there's an important caveat here。A very important caveat， which is that。

A is not dependent on x itself。 A is independent of x。So。Who remembers what the value of this is。Yes。

Yeah， it's a。What's your name again， I'm gonna。Down there here， okay。I knew that。

 but then I was scared。 Okay， yeah， so Dominic， good。 It's a， but why is it A。

 So let's rewrite this a bit。Let's rewrite this a bit。 And let's just consider。The the。

The matrix A multiplied by the vector x。It's simply a vector that is。A the dimensions correct。

 matrix A by N and a vector size n by one。 Okay， okay。

 so vector so the matrix a times x it simply becomes a vector where each element of the vector is the column of the matrix multiplied by the vector。

 piece Y， summed up together。 Okay， step1。😊，So。You have this？And you can rewrite this。

 you can rewrite this another way to rewrite this as is that each element in this vector is the sum。

Of， again， the column。Or。Do I have that correct？Oh， sorry。 The row。 Yes， yep， the row of a。 Yes。

 the row of a times。Times the vector x J， the sum of all those elements， okay。

And so each element here。Would be simply equal to another way to write this vector is simply as the summation for as each element。

 each element of this vector， I is equal to the summation of a the row of a times elements of the row of a times the vector。

The L S。Okay， does that make sense。Nothing special。 You guys have done this 100 times before。

 You're multiplying a vector matrix and a vector together to get another vector。

 And all we're doing is being kind of coy with the。😊。

Cloy with the language and just rewriting it in a form that's very general。Okay。So。No。

We need to take the derivative of this whole thing。

 We need to basically take the derivative of this with respect to x。 Okay。

 so taking the derivative of this vector with respect to x。 What does that do。It serve a vector。

Into a matrix。Because for each value。For each value in A of X。

 we need to take the derivative with respect to。X 1。

And that we need to take the derivative with respect to X2。

 and that we need to take the derivative with respect to X1。

And we need to do that for every single value in A of X。So again。

 we're just taking the partial derivative， we're taking the partial derivative， we're writing out。

The matrix。Where we are multiplying the partial derivative by the vector A of x to get a matrix。

Where。Yep， to get an M by n matrix where。Each of these values is the partial derivative for。

The corresponding value of the vector Ax。With the partial derivative in x。And again。

 we're doing numerator layout。Rs correspond to the elements of AX。

 and columns correspond to the actual partial elements of the partial derivative。

 we're taking it with respect。So。Now， good。 So now when we look at when we look at this。Okay。

Let's really get in its face。Alright， when we're looking at this function here。

 the partial derivative with respect to X1。For n for js goes to one to n of a of 1 j。Times x of J。

Okay。So。If J is， for instance，2。If J is 2， then it would be a of 1，2 times x of 2。

 The partial derivative of that with respect to x of1 is what。If J is two or three。

What's the partial derivative of those values with respect to x of 1？0， right。

 because it's not a function of x of1。 It's effectively constant。 So we take the 0。

 So the only time this whole thing has any value is when J is equal to one。

And so when J is equal to one， we say a， we see a of 1，1。Times x of1。

 We take the partial derivative of that with respect to x of 1。 And what do we get there。

 We get this whole expression， simplifies to a of 1，1。And same thing here。

The derivative with respect to x2 for the summation from J1 to N of a1， J X J， for instance。

 so if a is equal is if j is equal to1， it becomes a of1，1， x times x of 1。

 that is not a function of x of 2。 so that becomes 0， but when J is equal to。2。Then we get a of 1。

2 times x of 2。 We take that derivative with respect to x of 2。 So what do we get， A of 1，2。Okay。

And we do the same thing over and over and over again。

 and we see finally that the resulting matrix is simply a of 1，1， a of 1，2， all the way to a of 1N。

With and the values of the rows will be a1，1。A of 2，1 all the way to a of M over one M1。

And so this is effectively just matrix A。So taking the derivative。

Of this matrix times x with respect to x gives you。Did that A again。Does that make sense？Good。

I wanted to really emphasize that。 He also， when I look online。A lot of most， most papers and texts。

 they give you this。 And they're like， well， you， you know this。 You。

 the resulting vector just becomes this， and therefore。It becomes a， which is absolutely true。

 It's absolutely true。 But sometimes it does， sometimes it does the so good to sort of write things out。

 write things out and convince yourself that。And convince yourself with a little bit of TDM at what someone is saying is actually true。

 Okay， when you're learning something the first time。

It's not a bad idea to just go through the TedDious process。嗯。Good。Okay， so。Oh。

 and one other thing I want to point out is that this makes sense。 So with matrix calculus， again。

 what we're trying to do with matrix calculus is we're trying to match。

matrixtri calculus with normal scalar calculus。 Okay。

 all mathematics is a bunch of is a bunch of old men trying to make all the all logic rules sort of match each other。

 And so when we're doing that。 So we have to come up with that intuition。

 So the intuition we behind matrix calculus should be。 well。

 if we have a scalar times a variable And we take the derivative with respect to that variable。

 What should we get， we should get the scalar again， that's how it works if it was one element。

 So ideally， that's how we should work when somethings a matrix。 when something's a different object。

 right， That's not always the case。 But that's what best' the aim with all the mathematics。😊，嗯。Yeah。

 okay， good。嗯。Alright， so a couple little minor ones。

 What is the derivative of a vector with respect to itself。

 So supposing the function is the function F of X is equal to x。 And we want to know what is。

What is D F of X。With respect to Dx， what should that be？This function is very simple。 Yes， do。Yeah。

 exactly。 should just be an identity matrix。 So we could do the tedious thing also same way as before we just。

 again， if we I don't know why I keep putting y there。 but we just have a vector of functions。

 we take it with respect to a vector with respect to the x vector we write it out this becomes a matrix because we have to take this function with respect to an entire vector from x1 to x n。

 So again， we have to write it out， we expand it out from a vector to a matrix and then after all of this we actually insert in what the actual function is。

 So f of1 is equal to x1 F of 2 is equal to x2 and so on and so and so so forth。

 And so what do we see when we get to this point， we see well。

 the derivative of x1 with respect to x1 that's1 the derivative of x1 with respect to x2。

 what is that0 and so on。😊，So we see that basically the only time the only parts of this matrix that have any value that isn't zero are along the diagonal where you have the derivative of a variable with respect to that same variable is equal to1 and so you get that id identity matrix and again。

 makes sense according to the rules of calculus because simply because if you take dx。

 mean if you take the derivative of x with respect to x， you should get1 and in matrices。

1 is simply the id identity matrix。可以。Okay，Wow， that picture came out small。No啊。

I'm going to make this bigger。There we。There we go。 So one other thing， as far as dimensions go。

 I wanted to emphasize this is that。As far as inventions go， they follow intuitive patterns。

 So if you're taking the。If you're taking basically the derivative of a function。

 that's a scalar with respect to another scalar。 You get what。 You get a scalar。

 That's a normal calculus。If you're taking the function derivative of a function that's a vector with respect to a scalar。

 what do you get， Well， you get a vector again， right。

 because you have a vector of functions and you take each each of those derivatives with respect to a single variable。

 that makes sense。And similarly， if you have a scalar。

 but you need to take the derivative with respect to a vector， what what do you get。

 you get another vector simply because you need to take the derivative of this function with respect to x1。

 then you need to take the derivative with respect to x2。

 then you need to take the derivative with respect to x3， et cetera， etc cetera。

 And then if you take the if you have a function， that's a vector。 and if you have a。

If you have a very， if you have a， yeah， if you're。

 the thing you're taking the the derivative with respect to is also a vector。

 then you would take after you have a matrix， right， because。You have one function， F1。

 and then you would need a vector to take the derivative of F1 respect to x 1。

 x 2 x 3 x4 that you need need to do the same for F F 2， Take the derivative with respect to X 1。

 x 2， X3， x4 and so on and so forth right， So when you take the so when you do when you do。嗯。

When you do matrix when you do matrix calculus， this is a good thing to be aware of。 Okay。

 just be aware of if if the function you're taking the derivative to is a vector scalar。And if the。

Vctor， if the thing you're taking with the derivative with respect to is a scalar or vector also。

 and you're going to see instances of all of these with most with deep with most deep learning models。

All of these will come up。So。Be aware of your dimensions。嗯。

IThink last lecture or to lecture before last， we had element wise， element wise operations， so。Yeah。

 so given two vectors。So given two vectors， W and X。We had this idea of a hadam mard product。

 which is simply the element multiplication of two objects。

 basically we have two matrices and every of the same dimensions and for every element of those matrices。

 instead of doing the matrix multiplication， we do the element wise multiplication， right？

Hopefully you guys remember that。That's also just just if you're MP torch， that's basically just。

The multipied symbol， right， That's a hot mark product。And also。

 I think it's torch that dot that does that， right？Anyway。嗯。So。What's the， oh。

 back to the actual question， geez， So what's the had Haamama products。

 What's the derivative of the Haamama products with respect to X。

How do our product between W and X with respect that。Yes， please。Yeah。Yeah。Mattri。やめたか。Oh。

 that's good。 That's， that's， that's how what's， what's your name again。Parick， yes， yeah， Okay，'。

 that's the logic。 So what's the logic here， It's that for every one of these elements。

Did I forget to put the indices of W， Yes， I did。 Oops， well， actually， no， I did。Yeah。

 no idea didn't， because it's it's outside the parentheses。 Yeah， so what we have。

 the had of our products of， of W X is simply you know， W1 times x 1， W W2 times x2， W3 times x 3。

 that sort of thing， right。😊，And then the， we have to take the derivative with respect to X 1， x 2。

 x 3。4 x。Right， so we get a matrix there， right， because w W dot X is a vector。

 And then you have a vector。 You're taking the partial derivative with respect to X。

 You're supposed to get a matrix out of it， right， So that much is clear。

 We have to end up with a matrix。So as Patrick pointed out。We have a we have a slight issue in that。

Well， not an issue。 But we have when w dot X is a product when w times x， when we have w1 times x 1。

 then we take the derivative with respect to X1， then what's derivative this， This becomes simply W1。

 right。And if we have。Oops and if we have， but in the cases where we have W1 times x1。

 we take the partial derivative with respect to X 2， what do we get。We get effectively。 we get0 here。

So the off diagonal components of this matrix are becomes 0。

 The on diagonal components become w1 times x1 with respect to x1。 So that becomes w1。

 W1 times x2 with respect to x2， that becomes W2 and so on until we get to W N， So it should be。

 what should this be。 This should be the identity matrix。Is there an error here？Yeah， what's there。

 What should this be。

![](img/ae63cd3c81d02420bcc07962fcc6ca42_3.png)

Yeah， yeah。 it should be just， well， yeah， it should just be idary science love you。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_5.png)

Maybe I did that intentionally。 and it wasn't at 3 AM。 And I was really tired。 Who knows。😊，But yeah。

 it should just be the size of you， okay。嗯。That makes sense。Okay， some interesting elements to。

 some interesting ones to consider。嗯。Sorry， some interesting element wise。Yes。

 just wanted to put in sort of a quick cheat sheet on interesting element wise derivatives to consider。

 So this was the Haer mar products。WRights here。 And another way to write identity times W is just simply say di W。

 That's sort of a mathematical notation。 Yes， please。Oh， yes。 Yeah。 You， you are absolutely right。

 I times of you is back。 Yup， Yeah， yeah have to do diagonal， yeah。😊，嗯h。Yep， yep。There we go。Oh。

 but then it's。No。Why did he go to the next。Whatever it's not that video video。I was like。

 it's gonna be over there。 anyway， that's always， it's always something with late with match that jack specifically。

 anyway， thank， thank you for that correction。 absolutelyolutely。 So yeah。

 that's I times is is a vector not matrix。 So we have to do， we have to have a special。

 special function， diagonal times of。 I was I always keep getting that one wrong。 I don't know why。😊。

嗯。What does I say。Wait， W times I is the diag， right。Yes， if I reverse it， that's correct， right。

I always get some dimensions so that。Let's think about that。No， it's not。 Okay， no， it's not。

 That's wrong。 Yeah， I'm， I'm trying to think， is there， is there a mathematical definition。

 other mathematical definition for this， but I'm not。I'm pretty sure it was。

 but I'm not thinking of it right now。 Anyway， this is fine。 Diagonal W is fine。 I don't know why I。

 I don't know why I'm like， becoming so。😊，Has medicine on it。 I'm trying to avoid it。 But anyway。

 so some use element wise identities anyway。 So if you add two vectors together and then you take the partial derivative with respect to one of the vectors。

 What do you get， You get the you get the。Identity matrix， Y。

 it's because same reason that if you have a function that's basically x plus some constant and you take the derivative with respect to x。

 then you get one， right。 So same deal here， you add a constant to， you add some。

 you add some value to a vector。 You take the derivative with respect to that vector。

 you get identity back。嗯。Samely here at deal here， W minus x。

 you take their derivative with respect to x， what should happen， this w goes to 0， this x。

 this negative one comes through， so you get negative1 times I matrix。Which makes sense。 Same。

 So we talked about that how to our products。 It becomes aagonal W and the derivative of W。

We won't go through I won't go through sort of the tedious writing out the whole matrix。

 but the derivative of the quotient， what should this happen， if x was just a normal variable。

 then it would be x then it would be W times x to the negative1， then the derivative of that。

 you bring the negative1 down。 it would be negative W X to the negative 2。

Which is exactly what you see here， right？So cal same rules of calculus that you've been following before。

 apply here also。Makes sense。嗯，O。And yeah， all of these functions come come into play。

I haven't seen quotient in long。 I haven't seen division。 can't think of where division is， but。

Most of these functions come into play。Okay。So。Taking， it's taking the taking。The derivative。

 with respect to。With respect to functions is with respect to functions that are functions that are targets of variables。

 it's largely the same。 So， for instance， and I didn't want to do this。 I wanted。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_7.png)

X， so for instance， let's say y is the sum of two functions that are。

 that are predicated on their own variables respectively， W and X。

So we have Y is some combination of some element Y combination of F and G。

What do you what do we get in this case Well， we get y is equal to F， some combination of G。

 I'm using this circle as just sort of a blank symbol， it could be plus it could be multiply。

 it could be it could be minus any of those element y functions。So。The the Jacobbian。

 with the respect to W， would be。It would be pretty straightforward。

 it would be the combinationmination of each of those functions with respect to W1， W2 WN。

 and for each of those functions in the vector， the Jacobian with respect to X would be the same thing except simply F of w with respect it's the same thing except with respect to X。

嗯。With respect to x 1， x2 x 3， x， N。And so。And so if we do it out。If we simplify this a bit。

 let's say。That we know F of one， oops， let's say we can simplify this a bit。

 And let's say in this case， we're gonna say that F of1 is only is only dependent on W1 and。

 and G of1 is only dependent on X of1。 Okay， We're just saying that functions themselves。

 The G F and G or element wise。 In that case。Then， we have。A。

Then we have a case where all the off diagonal components go to0。

 the all the on diagonal components are some value F combination with G and。Yeah。Makes sense。 Yeah。

 and like so。嗯。Okay， so， so the point of this slide is basically just to show you that the same sort of math that you did for the vectors themselves。

 it carries through with the functions themselves， okay。

And we're going to go over to chain rule in a moment。嗯。Other important calculus functions。Oh yeah。

 so other important and calculus identities。This one got messed up。看完。I don't know why。

The rendering is。Why is the rendering off？O。So other important calculus identities， for instance。

 scalar expansion as we went through F of F times x with respect to x is equal to F。

 that makes sense， assuming under one condition， what's that condition。When is this true。Yeah。

 please，Yeah， it's when F is not itself。 it doesn't use x， or not。 Yeah， it basically doesn't use x。

So this is a scar expansion， for instance， if you want to multiply everything by  two or if you want to multiply something by some some function。

 right， you want to have some polynomial multiplication of the of the vector。That's。

This is where this comes in handy。Also。So vector sum is kind of is kind of interesting simply from the standpoint that it's used very frequently。

Okay， this looks。Slaly better。So a easy way to do this。

 So vector sum is when you're just trying to compress dimensions as you do very frequently in many deep nets。

 So you want to turn a vector， that a vector that's and values into a single scalar value so taking the taking the taking the derivative with respect to x here。

Would be simply that you have to take the derivative of y4 with respect to x1。

 then with respect to x2， then with respect to x3， x4。

And so another way to write it out would simply be。

The derivative with respect to x1 of the sum of all the elements of x。For every value。

 then with respect to x2。Now， I'll fix this later。With respect to x2， with respect to X n， etc。

So what does this mean， So what happens here， Well。

 you have basically a function here that's x1 x plus x2 plus x 3 plus x4 plus x 5。

 And then you take the derivative with respect to x1。 What happens， X1， all those。

 all those elements except x1 go to 0 and the derivative of x1 with respect to x1 goes to 1。Right。

 so。All the elements that aren' in x1 here go to 0。

 Then you have to just take the derivative of x1 with respect to x1， Sam thing here。 x2。

 derivative x2 with respect to x2， derivative of x3， with respect to x3， etc ceter。

 So you get a vector of one。Okay， so I think that's interesting。 That's gonna come up。

That'll come up。In convolutional neural networks and maybe linear grading at thecent also。

 depending on the network。So that's kind of a common one also， just to be aware of。

So one of the reasons we're going through all of this is to basically beat this into your heads of like how matrix calculus works and that for any given function。

 we could take the derivative。Of that we could have the derivative of that function and sort of get a close form expression for what the derivative of that function should be。

 right， So when relating this back to pi torch， pi torch。

 literally for every single one of these functions， for every single one of these cases。Like this。

Pi Torch has a YaAl file that was pointed to in one of the previous lectures。

That literally has for every single function that you do on a tensor， Then the backward pass。

 the derivative of that function， you is。Some value。 Okay， is it some new function。 Okay。

 so that's what， so that's what's。Machine learning。

 a big part of machine learning is sort of getting the rules of the game。Set， okay。

 trying to understand the calculus， trying to understand how functions multiply together。

 how they interact， how you could go from a variable to an out input to an output and also how you could go from the output to the input using gradients。

Okay， makes sense。嗯。O。I think I've been in this horse， horse dead。

 Does everyone understand matrix calculus。right， right。😊。

you should all should be experts on linear algebra matrix calculus， no problems whatsoever。

 And now is time for your first exam。 No， okay， all right， fine。 We could talk about other things。

 Any questions before I move on。No， okay。Okay， so next one。 single variable chain rule。

 Let's review that because we haven't seen that in a couple lectures。

 And we're gonna expand on it a little bit。 So let's consider a network that we saw last lecture。

 And I'm gonna make you a slightly bigger。 I don't know。All right， that's fine。

So we have this function that is the composite of multiple other functions。And， basically。

G of x is a function x squared plus 1， H G， H。Of H is a function log。K is a function sign。

 and then you chain them all together。 You take the function of， you take K of H of G of x。

And you get the function of F of x is equal to the sine of the log of x squared plus 1。Yep。

 parent these these match。 sorry， I was looked a little away for me。 Okay， makes sense。

So we have this composite function。 And what do we want to do right now。

 We wanted to see how the input affects the output。That's really what we want。

 We want to know if we change your input a little bit， how much does it change the output。

RightThat's the whole point of all of this that we've been doing。

 but one thing that was bothering me about this function from previous lectures is that G itself is a complex function。

 it's not like that normal single operator function。

 it's plus and power and all of that so we should break that off。

 we should get more consistent with pitorrch。And keep our sanity。 So in this case。

 I'm simply making G A G equal to E plus 1。 And I'm making E equal to x square so that the results。

There we go。So that the results is。So the results is a G A G is still x square plus one。

 but we have this single。 we have this other little function in its place so that。You know。

 just makes things just makes things simpler。 Basically。

 now E is the power function and G is at addition。 Okay。

 before G was like this amalgammination of all sorts of things。 Now。

 we just want to keep each function sort of a primitive operate。开。So。That's fine， right。

 I didn't do anything there。 right， Everyone's with me。Yeah， so。Again， we take the derivative。

 We want to know how much changing X a little bit will change the output。Why。Or F。Yeah， sure。Well。

 I know how much changing the input a little bit will change the output。 So what do we do。

 We take the derivative。 We want to know D FD X and what do we how could we solve this in this case well。

F is equal simply equal to K。 So we say we could chain these derivatives together and to say we still first want to know the。

Derivative of K with respect to x， the derivative K。With respect to age。

And then times the derivative H with respect to G， times the derivative G with respect to E times the derivative E with respect to x。

Okay。Makes sense。So what we what do we do here， Well， Well， K is simply a sine H。

 So the derivative of K with respect to H is simply cosine of H。

Then we'll keep that in our back pocket before we move on。 And then we want the derivative of。Well。

 do is the okay， let's， let's well， yeah， let's expand it out to the fullest。

 So we want the derivative of K with respect to H。 So the K is sine H。

 So we know that the derivative of K with respect to H is cosine of H。

 Then we know H is simply what H is equal to log x squared plus1。 So we substitute that in。

 So we get the derivative of K with respect to H is cosine of log of x squared plus1。 right。

 that all makes sense。 Then we multiply that with the derivative of H with respect to G。

 So what is the derivative H with respect to G H is simply log of G。

So we take the derivative of the log function is1 over that。

 and so we take so the derivative H with respect to G becomes1 over。G of x。And G of x， as we know。

 as we have beaten， as I've said exhaustedively， is x S squared。

 So the derivative of H with respect to G is one over x squared。Right。

Then we take the derivative of G with respect to E。So what is the derivative G with respect to E。

 It's simply。It's simply the derivative of E plus  one。 So the derivative of E plus one becomes。1。

So since no E is in there， we don't need to， we don't need to。Add in E at all。

 So the derivative of G with respect to E is simply equal to one。

 And then we take the derivative of E with respect to X。

 What is that The derivative E with respect to X is simply。2 x。So in this case we just multiply。

 we just add into x。And so the derivative of F with respect to x is 2 x cosine of log of x squared plus1 over x squared plus one。

Makes sense。That seems that seems reasonable then we have。Then， we could。Evaluate this。

 It's always a good thing to double check your work with the computer。

 Both have a theoretical understanding and make sure your theory is correct。

 So assuming assuming x is equal to one， we could simply evaluate this derivative as。😊，7692。Remember。

 computers don't think in terms of symbolic notation， Comp。

 theres no computer Pytorch is simply taking。A small interval of a function and evaluating the derivative that way。

 It simply taking the slope of a small interval of a function and be like the derivative edge of。

Of F， with respect to X is。Whatever this measurement is。So we have to always do this。

 We have to assume a particular value for x。 And then we have to evaluate the derivative of that point。

 If we want to match it with pi torch。 Okay， so in this case。We could do， We could do the same thing。

 We could simply remember。Declare X to be a tensor。 declare， tell X to require the gradients。

And simply put X through the order through the operations that we did so before。And then。

We have our manual calculation。 Remember， this torch do no grad。 What does it do。

 It basically tells the tells pi torch don't include this in your computation。

 in your computation graph， graph。 This isn't part of the computation of。X， okay， I don't think it's。

 I don't think it's needed in this， in this instance， but it's good to put it there anyway。嗯。So。

 we take the。Graads with respect to X。 we say K backward。

 K backward just calculates the gradients of just just basically calculates the gradients of all at all the functions。

 And so the gradient of the gradients of K with respect to X becomes。Pull 0。7692。

 which is what we had calculated manually， right。Makes sense。Right。O。对。So。嗯。

I don't know what happened。 Okay， it was calculating again， okay， so。Makes sense。

So let's do this again。Let's do more examples。 Why not。Let's change your example， though。

 a little bit。And instead of saying G is equal to e plus 1， I'm going make G equal to x。Why not。

Right。G equal to E plus X。 sorry， G is now equal to E plus X。 And so the new function。

 F of x is equal to sine of log of x squared plus X。All right， should be doable。

 We could do the same thing that we did before。 We have a particular。We have a particular gradient。

 we have we need to calculate the gradient， but we run into a slight bit of an issue。 right。

 if we take a look， if we have this， if we take， if we want to calculate D FD X， again。

 what we get is what we need to know is D G， D E。Right， but。DG， E， D， E。We have multiple options。

Right， D GDE， we have。If we。D GDE is both comprised of multiple variables。 Now。

 it's comprised of E and X。 So， I mean。It has to do something with partial derivatives。 Now。

 she sort of sucks， not， not as simple， but we could either take the partial derivative with respect to E that way we get the partial derivative with respect to E of G G of D E。

EX is equal to1。O。Or the partial derivative。 Or we could take the partial derivative with respect to x。

And we get one again。 So seems to be consistent， although。Although weird， although it's unusual。But。

 whatever。U being us being good engineers。 We're not scientists。 We're engineers。 And as engineers。

 we don't necessarily care if one thing is correct or not as long as it works， right。

 So we're just gonna we're just gonna we're just gonna plow right through。

 could we could go through and ask our physics professors what's going on and what we should do。

 or we could just p right through。 we could try a whole bunch of crap and hope that hope that something works and just move on with our lives。

 learn a lesson that way， right， So let's do that。 if we want to take DFD X we could take it we could take DFD X and take D K DH times DH DG times D G D E take it take the derivative of G with respect to E。

 and then times the derivative E with respect to X， get DFD X that way。

 And so if we calculate DFD X that way， we get the same we get the same function that we had previously。

 basically2 x cosine log x squared plus1 over x squared plus1。😊，Or。We could。We could skip D， E。

 D X altogether。 We could simply take D， F D X， and then we can multiply that by D K， DH times DH。

 D G times D G，D X， and we get D FD X is equal to cosine log x square plus1 over x squared plus1。

Okay， so we got two different options for the for the gradient of F with respect to x。 Well。

 whatever， let's just go let's just， let's just see， let's just see what pi torch says。

 We have these two different options， and we just make x equal to1 again。

We'll just make x equal to1 again。 And so option 1， DFD X is equal to 0。7692。

 exactly the same as what we had before。 Op 2， DFD X is equal to 0。3846， What we had before。

And Pytorrch will solve all of this for us， right？And Py To says if we do all of this。

 change G if we change G and then calculated the gradient， again， we get。1。153 is9。

So it turns out we're wrong。Turns out we're wrong。好。So what happened。Where did I go wrong。

 What am I not seeing。P。That is true。 very， very pseudo dos， good。

 good good good math in your head skills。 So it does look like just just looking at these options。

 It does look like the sum of the two options is equal to what Pitorrch is saying。😊，So clearly。

 were taking， we were supposed to take we were， we were supposed to combine these two options。But。

But why。Why were we supposed to combine these two options？The errors in what I did previously。

There error here is simply that。If I take the derivative， with respect to x of G of E， X。

 G of E x is equal to e times x。It's not equal to one。Because the derivative of E。

With respect to x is not equal to zero， right？E is a function of x。right。

 so because E is E is a function of x， we can， we simply cannot exclude it and call it 0 and move on with our lives。

 We have to actually include it in our calculations。So what does that mean well。Oh。So。

We're literally getting a visualization。 So the reason I didn't include the computation graph before is because it would have hinted to a problem。

 And the problem is。E is not E is a function of X， and G is a function of X。 We have sort of fan out。

 or fan N。To deal with。 So the question is， how do we deal with fanin when we're calculating these gradients。

And the answer is really， really quite simple。 We have the total derivative rule。

 which simply states。That in order to compute。D G， D X， we need to sum up all possible contributions。

 So in this case， when we have a function that's two variables here， D of E。D of G。

 which is a function of E of x。 We need to take the partial derivative with respect to X。

 That's normal。 That's fine。But also， we need to。Take the take the derivative with respect to the other variable or variables。

 then take the the derivative of those variables with respect to x。Did I change the sign of thee？

So iss it right。Oh， the left hand， what do I need to do here。What do you mean change your sign？

Like you make it negative？The what side？Oh， I see。 Oh， So instead of instead of using this。

 like basically making it。Oh instead of using partial， just say total derivative D。呃。I want to say。

I think you are right。 I think you are right。 I will say that this is actually a very， I。

 I've looked this up。 This is actually sort of a contentious topic because mathematicians use partial and and D pretty much interchangeably。

 So I but you are technically correct。 Thank you。 You are。😊，Yes。

 I I'm pretty sure you're technically correct。 Just when you're reading papers， don't depend on that。

 trusting on that。 So yeah， yes， yeah， but you need to take the total derivative with respect to X。

 That's good。 This is actually a good way to say it。😊，Yeah， actually。

 I'm gonna be more careful with this for now on。 So so yeah。

 So in order to take the total derivative， you take the derivative with respect to X。 But then also。

 when you take the derivative with respect to X。 when you have another variable。

 you should take the derivative with respect to that variable。

 then take the derivative of that variable with respect to X。😊。

So let's say that variable is independent。 Let's say instead of E， this was y， right。This was why。

 And Y is its own input， not not dependent on X at all。 Then you would simply put D G。Y x。

With respect to D， Y， then D， Y， with respect to X。 So this will be 0， and this would all disappear。

Right， so that's how it works out。 We effectively， we always do this implicitly。

We always do this implicitly。 We were doing this implicitly when we were doing matrix calculus， but。

The issue is that。We were because we were doing it implicitly， it was something easy to overlook。

 right， So so in order to， so the point of a lecture is to make sure you guys see the things that are easy to overlook。

 And so the thing that were over we were overlooking is the total derivative rule。 Okay。

 so total derivative rule just means that in order to calculate the derivative with respect to a variable。

 you need to calculate all contributions from that variable into the derivative， not just the。😊。

Explicit， not that say explicit contributions， but the implicit contributions that as well make sense。

 So that's also why when we。When pi torch， when we did the calculation via pi torch。

Pytor here to be the sum of those two options， because literally， if we replace D G， if we replace。

D G， D E or D X with the sum of this。 then this right here。

 this whole derivative with of F with respect to X becomes the sum of both options。 right。

 And so if we do the， if we calculate out the entire derivative， we get the FD X is equal to 1。

1539 I。e， the sum of the other two options， which is consistent with pitorrch。 So that's a pretty。

 we have， that's a pretty good hint that。We're correct in that sense。Yeah。Okay。Total derivative rule。

 Alright， so total derivative rule gets us to computation graphs。

 So we're gonna end on computation graphs today， but。😊，They， they are important。

 So we're gonna sort of go to a complex computation graph。Not the simple one that we saw before。

 I mean， we had fan in。 We had we had fan in fan out before。 So really， the only。

 the only difference now is that we're just getting more complex。Right。So。What is。

 so let's say we have a computation graph as follows。 We have a computation graph。 that is the。

That is the function of two variables， x and Y。And each of those variables go through a bunch of different operations。

 Okay， so for instance， x goes through W1 and this value and the value rate here。

 W1 simply propagates the input。 Okay， so W1 is simply sending the input X out here。

 So basically this branch here becomes x and this branch here becomes x。嗯。W 2 does the same thing。

 And then W 4， iss a multiply function。Right， so basically， it takes in。W 1。

 the values of W1 and W 2 and multiplies them together。

 and output puts some multiplication of them together， W。2 or W3 is the power function。

So what does the power function do is simply takes in a value or not even power square function。

 So W3 is a square function。 It takes in a value， and then outputs the square of that value。

And then W 5 is the cosine function。 takes in a value。 outputputs the cosine of that value。

 W 6 is the multiplication function， takes in two values， multiplies them together。

 And W 7 is the plus is the increment function， takes in a value。 outputs。Outputs plus  one。 Okay。

 so this is， this is what's this is a computation graph， which you guys have seen before。

 So if we follow the logic here。We could simply see that at the that。At the outputs。We have。

That we have， basically。X goes to X， Y here。Cosine of X， Y times， cosine of X， Y times。X squared。

Plus， one。O， by just following the graph incrementally。

But this graph isn't really meant to be human readable。 It is meant for actual computations。 So。

 for instance， if we want to calculate the forward pass。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_9.png)

Let's say the forward pass， where is where。X is equal to 2， and y is equal to。Pi over two。

Then we use it to calculate the actual value at F of X， Y。 right， This isn't， again。

 this isn't a way to， this isn't a。What's the the， the format for， for mathematical equations， Oh。

 operator tree format。With normal expressions， the way to depict that expression is hierarchy of operations。

 And so you get basically a tree that represents a mathematical formula。 right， This isn't that。

 We're not representing a symbolic object。 We are representing not a symbolic equation。

 We are representing here a computation。 Okay， The computer doesn't care about the symbols。 What's X。

 what's y， What's C， doesn't couldn't care less。 It just wants to know I have some inputs here。

 These are what's known as leaf nodes。 you saw that when we looked at the computation graph using the torsus utility。

These are the leaf nodes。 How do you go from the leaf nodes。

 which are a certain value to the actual value at the output。 So literally all you do。

 x is equal to 2 Y is equal to pi over 2。 We propagate it so that x goes to22。

 these branches become 2。 and then at W4， we multiply pi over 2 with 2。 and we get pi。 Then at W。

Then， I W。The output of W5 becomes the cosine of W4， which becomes a cosine of pi。

 which is negative 1。 cosine of pi is negative 1。Same thing as the output of W3 is W1 squared W1。

 it was 2， so W， the output of W3 becomes4。W 5， the output of W 6 is simply the multiplication of four times negative1。

 which becomes negative 4 and output of。W 7 is simply equal to w output or W6 plus 1。

 which is negative 4 plus1 becomes negative 3。 F of x is equal to negative3。Okay。

 so all the all you need to do is basically carry out the numbers from one operation to another。

 You have nodes which represent operations， and you have numbers which represent actual values。

 So what the computer does， starts out at a leaf at the leaf nodes and literally all this process is calledneing。

 It starts it sets the value at the leaf nodes。 And then for every node that the leaf nodes are connected to。

 It makes it starts calculating what is the output of that node。

 So it goes through that graph multiple times。 And every time it starts and marks the outputs of more and more nodes until it gets to。

😊，The output nodes， the value of the output nodes， okay。

So if you have ever dealt with graphing all over those like shortest path。Exactly the same idea。

You're just going from。Some value you're just going from leaf nodes to from start nodes to end nodes。

 just following a computation， okay。In a efficient manner， also。

 what's important is that this is a very efficient manner。 As you guys can see。

 this is a linear time process。嗯。O。Does the forward pass make sense。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_11.png)

So。Yeah， we got time， okay。So backward paths。

![](img/ae63cd3c81d02420bcc07962fcc6ca42_13.png)

So the issue is now that we got to calculate the backward pass。 Okay， How do we go。

 How do we calculate the change in F， given the change in。嗯。Given the change in why， okay。

And to do that。We simply consider the operations of。The actual notes。 Okay， so the forward pass。

So for W4， the forward pass， the output is here。For W4， the backward pass。

 it reverses its direction from the input and goes this way。

So what is happening in this moment is that for every operations， as we said。

 Torch Torch has basically a huge library of operations and their and their derivatives。

 And so at every node， we。😊，We create a new edge。This will be a backward edge。

 And the actual function of that backward edge depends on the operation of this node。 So。

 for instance， W 7 was the increment operation。 It simply took in an input here and added one to it。

 Great， So what happens when what what's the derivative of W 7 with respect to its input。 W 6。 Well。

 it's the derivative of。W is the derivative of。W 6 plus one with respect to W6， which would be1。Okay。

W6 was theul supply operation。RightIt multiply two inputs together。

To get the multiplication of those two。So what do we have to do。

 We have to create backward edges for each of its inputs。

And take the derivative of W 6 with this first input， which is W3。So we take the derivative of。W3。

 W 5 times W 5 with respect to W 3。 And what do we get， We get W 5。

Same thing here is that we take the。Is that we take the derivative of W 6 with respect to W 5 and what is。

What is that while W6 is equal to W3 times over5。 So the derivative would be W3。Okay。

 so all we're doing with the backward edge is that we're creating new edges that go from output to input。

And we don't。 The user doesn't define anything。 The only the edges are defined by the functions。

That by the operations of the particular node。Makes sense。So we go through， for instance。

 W5 is the cosine function。 it takes the cosine of its input。 Now we want to go back。

 we to we want to send its input back， we want to take the derivative of W5 with respect to its input。

 so the derivative of cosine， which would be negative sine。With its with respect to its own。

And we do the same thing。 W 4 is simply the multiplication of two variables。

 So then we take them back。 so we take the derivative with respect to each of those inputs。

 We get W1 and W2 respectively， and W 1。W1 simply propagates the inputs。 So W1 is simply equal to x。

 We take the derivative of W1 with respect to x。 We get1 W。

 we take the derivative W2 with respect to Y。 we get one there， okay， but usually。

We don't add those variables in simply because it's implicit that the first node here would always be。

Proagation note。Okay。Makes sense。So。So， we could。No。We could use this。No， man， okay。

thought I formatted this differently。I was。Just working on this， okay。那。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_15.png)

So we could use this idea。 We could use the chain rule again， right， to get the derivative of。

So to get the derivative of， of of particular value with respect to any。

We could use the chain rule to get the， to accumulate the gradients and get the derivative of any of a value with respect to anything else。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_17.png)

So for instance， over here， we want the derivative of WF with respect to W7。 we go here， we look。

 and the derivative of WF with respect to W7 is one。And we get the derivative。 could。

 we could accumulate the gradients。 So we get the derivative with respect to W6 is simply one times1。

One times 1， which is1。And then we accumulate， we go。

 we find our accumulation backwards to get one times 1 times 5。Times。

 and if we have multiple edges coming into a node， we add them together。 So one times 1 times 5。

Times W1。 Oh， W1 is here。Oh， times two times W1，2 W1， okay。W3。1 times  one。One times one times one。

Let's see。 this11。I'm getting half the graph， yeah。1，1， W 3， W。3， yep， the W sign 4。NW2 W2， yep。Yep。

 so negative W2， W3， that that。 yep， so W5。Oh， this is a squared。 I'm looking at the reverse thing。

 Yep，2 W1。 Yep， there we go。 Yep， so yeah，1 times1 times5， then2 W1。 So we get W 1。

 the change in the gradient of W the D， FD X is equal to2， W 1， W 5 minus W 2， W 3 sine of W 4。

 And then we could follow the paths in the in the other direction to Y。

 simply going on to backward edges，1，1， W 3， negative W3 sine W 4。Negative W1， W3， sine W4。Okay。

 so all we're doing is the accumulation。 Okay， and again， this is the。

This is the symbolic expression for the actual value。

 We would have to plug in the actual values that we get from the forward pass， right。

 Because now these values are just simply from the forward pass， so。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_19.png)

![](img/ae63cd3c81d02420bcc07962fcc6ca42_20.png)

Going to the next layer。 There we go。

![](img/ae63cd3c81d02420bcc07962fcc6ca42_22.png)

This is where I correctly。 going to the next layer， we get a total DFDY of negative x 3。Oh， yeah。

We got a x is simply equal to W1 is equal to x。 So we substitute that out to get x here， W5。

Is equal to。Cosine of X， Y。 So we substitute that out to get x here。 And so suming those values out。

 we get D FD X is equal to 2 x cosine of x， Y minus x squared y sine of X， Y。

 And then we could do the same thing。 D FD D Y is equal to。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_24.png)

![](img/ae63cd3c81d02420bcc07962fcc6ca42_25.png)

Negative X Q sine of X， Y。

![](img/ae63cd3c81d02420bcc07962fcc6ca42_27.png)

Okay。So this is a symbolic expression， but if we actually。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_29.png)

Assign values， for instance， if we make x equal to negative 4， if we make y equal to pi over 3。

 we could calculate out the gradients without。We can calculate the gradients out without。

We can calculate the gradients without。with using torch and without using torch and what we get。

 those gradients at the。

![](img/ae63cd3c81d02420bcc07962fcc6ca42_31.png)

1， W1 and W2， which are equal to the gradients of x and Y， respectively， we get a manual calculation。

Which is equal to 。0931 in。And a pi torch calculation， which is equal to the same thing。

So that is how you could get go from， you could use a computation graph to calculate the gradient of an output with respect to a particular input。

With respect to a particular input without really knowing much about the function itself。

 right in this case。

![](img/ae63cd3c81d02420bcc07962fcc6ca42_33.png)

The hightorrch knows nothing about。The total function in the end。

 All Pi torch is doing is creating that computation graph。

And then creating the forward arrows so the forward arrows are created here by the user。

 and the backward  arrows are created by pitorch automatically。

 And then when you actually need to calculate the gradients。

 you simply follow the backward arrows you simply follow the backward arrows。

 getting the numerical value in obtaining the actual gradients here， actual numerical value here。😊。

For each input。Does that make sense？Okay， so we are going to go over to this computation graph and more next time。

And then thatll that'll give us the ability to go into gradient descent and what gradient descent actually entails actually means。

 So thanks for coming today and I'll see you on Thursday。



![](img/ae63cd3c81d02420bcc07962fcc6ca42_35.png)