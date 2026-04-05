# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p18-Lecture-17---主成分分析--BV1Rww4zXE9a_p18-

诶应在。Okay。Sorry about that， guys。 My computer literally crashed。Right， as I started up the lecture so。

That's hope。 That's hope。Just something else that went wrong。嗯。Okay， so18th lecture。And today， we。

 we spent what three。How many lectures has it been since we came back from break。

 it was three lectures。 So we spent three lectures talking about unsupervised learning。

 basically training， all sorts of complex， deep neural networks。

 So now we're going talk a little bit about unsupervised machine learning techniques and the techniques that we need to implement those techniques。

 So first thing first， is that we are going start off by discussing。

This thing called principal component analysis。 Okay。

 so we'll we'll introduce it methods to methods to arrive the principal components and just the usages of principal component analysis。

 And that'll be that for today。 So nice， nice light。 Well， it's not light， well。T thing。So。

Let's start off with the motivation。 So the motivation behind PCA is simply dimensionality reduction。

 So we， if we have a given data point that has n dimensions。

 we would like sometimes to reduce it to something far， far less。Then， or I should say， D dimensions。

 We would like to reduce it to something far， far less than D dimensions。So， for instance。

 the M this data sets that we use so frequently。 it's a 28 by， it's a 28 by 28 image。 It has。

Constantly get this wrong，700。784 pixels， I think。 So the dimensionality of those images are 7，8，4。

 so。You know， that's okay。 Like， there's nothing wrong with it。 But， you know。

 it would be nice if there were， if we， if we had the， if the the images。

 if the inputs were less complex， right。I mean， we would like you do we really need 7 and 184 quote unqu dimensions to represent。

A handwritten。继续。Maybe， yes， maybe no， so。So there is this huge motivation behind trying to get complex data that has。

D dimensions and try to reduce it to。Data that has。You know， D over two dimensions。

10% of these dimensions。And so。A big So there are multiple motivations behind this。

 First is first is the。Often named curse as dimensionality。

 which is simply that if your data is two dimensional。

Then it can make learning tasks more difficult because as the number of features increases。

 the available data becomes sparse， which means a distance between data points。

Whi means a distance between data points。Is less meaningful， which can harm a lot of algorithms。Oh。

 I'm gonna stop。 I'm gonna stop correcting this， but。You you guys should correct me。

 Maybe I should put that as extra credit on something。So， you know， that's， so， I mean， what's the。

What's the highest dimension， What's the highest dimension， Let's say we have， we， we want to encode。

we want to encode the English outfit。English alphabet， English alphabet and only lower case letters。

 Let's ignore extended ASI and all of that。Capital capital letters and all of that。

 only lowercase letters。 How many， what's the reasonable。

 reasonable maximum number of dimensions we need to represent。ToRe the English alphabet。

What's the maximum vector size。 That's within reason。 I mean， of course， we could add。

 we can make the vector size infinite and be like， oh， the last infinite minus so on。

 dimensions are all zeros and stuff like that。 I mean， there's， there's a trivial。

 But what's the maximum dimension size that's not trivial that we can use to represent a alpha。Yeah。

 please， Ben。Yeah，26， right，26 letters。 And then we could just say each one of the dimensions in the。

In each one of the dimensions in in the vector represents a particular character。 right。

 So that's fine。Right， that's fine。But there is a drawback。 And the drawback is that， because you're。

Because your dimensions of a particular feature。 In this case。

 the dimensions of the character is so large compared to the possible values of the character。

Basically， the model will know nothing about the relationship between the two characters。

It will consider basically A and Z to have the same distance apart from each other。

 Itll consider A and Z to be the same distance apart as the distance between A and E。Now。

 is that necessarily correct。I would say no， like A and E have things in common。 There are both。

 there are both vowels compared to a vel and a consonant。

 A A and E are you much used much more than Z， so。That seems like。

 it doesn't seem like a logical embedding to have those things。

 It doesn't seem like ideal embedding to have those two letters basically be the same distance apart as。

As the other two。By。It is， but it is， It is useful in certain cases， right， So now extend this idea。

Up to， you know， an image， right， where instead of representing each pixel。

 where instead of representing a image as a collection of pixels。

 you literally represent an image as a permutation of pixels。 Every single image。

 every single space in the vector represents a separate permutation of pixels。

 And so every single space in the vector is basically a one hot encoding of a particular image。Now。

 would that be useful。Probably not。 Probably A A， it would be impossible to。

 It would be impossible to run on on any machine， but also， the machine will pretty much just see。

 okay， there's one image here。 even if two images are of one， just slightly differently。

 the machine will still see those two images as the same， same distance apart as image of。

Of a handwriting of one versus image of handwriting。

So that's what they that's what people refer to as the curses of dimensionality。

 If there's too many dimensions in your network。If the your network is too wide。

 if if your embeddings are too much compared to the complexity of your data。

 then it could actually harm the model。 then the model， again， the model's trying to cheat。

 it' trying to get the lowest possible loss possible。

 And so if you have too much of too much of a feature space。 it'll just be like， okay。

 all the ones go into these feature spaces， all the twos to go into these feature spaces。

 all the threes go into these feature spaces， it'll separate them out too much and not even bother to look for similarities。

You know， the model only forces itself to really learn or understand something when it's constrained。

 if it's not constrained。It'll just phone it in。 It'll be like， well。

 I have brute force available to me。 Why bother。And， you know， it's not unreasonable。

 That's not an unreasonable thing。 If you have an infinite amount of money like Elon Musk， you' are。

 of course， not gonna clip coupons and go to Meer， right， But also， that's not what we want。

 We want the， we want the， we want the machine learning model to actually learn something。

 So we need that constraint。 So you can't just make the variables too wide。

 We can't make layers too wide。 We can't make embeddings too wide。

 We have to constrain them in some way。 So that's， so that's the basic idea behind the cursive dimensionality just。

In the idea， the simple way to put it is giving resources to a computer。

 if it exceeds the complexity of the data could often harm the computer。Rather than help it。Other。

 other reasons for reducing the number of dimensions in your data， avoid overfitting。Very。

 very similar tocurive dimensionality。嗯。And we've discussed that many times before。

 improved computation efficiency。 again， like one hot encoding for all possible images。

 and then this is computationally infeasible。 So， yeah， so you have to reduce。

 So reducing the number of dimensions for data of course， reduces， of course。

 improves your improves the reduces the resources needed to compute。😊，To run a near laboratory。

And noise reduction is a big one。 Basically， if you reduce the number of dimensions， again。

 you're forcing the computer to just learn to just keep all the salient features of a particular data。

 right， You're basically forcing the computer to just keep if it's looking at， for instance。

 a digit of one。 You'recing and you're reducing dimensions。

 you're forcing the computer to simply say， okay， I want to make sure I preserve that line。

 That's the first thing， ideally， that I want to preserve The rest of it。

 let's say it's in a noisy background。 There's a lot of static。😊，It's not gonna bother。 Hopefully。

 it's not gonna bother preserving。 So you reduce the number of dimensions。Get the image down。

 shrink the image， get that get the digit。 And then you could， of course。

 upscale the image later and make it so that the noises and make it so that it's it's the same size as the original。

 only in this case。 Once you downki and then upscale。

 it basically helps eliminate a lot of the noise。嗯。And the other。But the most important， like I mean。

 not the most important， but the most common reason you'll see for dimensionality reduction is visualization。

 you see this a lot PC， TSN E plots， if you've seen those before。

 this is simply an idea that you want to reduce a complex data into a two dimensionmenal pain to make it easy to view to make you sort of the relationships。

 the distances between the different types of data easy to view so there's actually a kind of famous famous example here where Andd Carpathy trained trained a convolutional neural network。



![](img/e062ba0866f84dc702f244f9ecd41c80_1.png)

Traed a convolutional neural network to get to embed images as some dimension。

 I forgot some dimensional embedding。 And then I think it was。

I wanna say it it was around on the order 1 thousand0。But I， I don't remember it completely。

 but he got some dimensional embedding。 And then he reduced that number of dimensions to two dimensions and then pasted the picture。



![](img/e062ba0866f84dc702f244f9ecd41c80_3.png)

So， if you see。You past a picture。 put past a picture on the point that that two dimensional dimension represented。

 right， So if you see， if you go through this this collage。His， his madness。There you go。

If you go through a collage， you can see thats actually。Doing this。

 reducing the number of dimensions to get sort of the point where you should paste the images results in similar images getting pasted very close together。

 So， for instance， the images with black dogs are pasted very close together。

Some marine life images get pastd close together。You could spend days in this whole thing。

 pictures of ships get pictures ships get paced closer together。



![](img/e062ba0866f84dc702f244f9ecd41c80_5.png)

Fitness gave pace closer together， children， etc cea。Kind of a neat thing。 This。

 this got him a lot of fame back in the day。 I think he's， I think he's。



![](img/e062ba0866f84dc702f244f9ecd41c80_7.png)

The director of AI。And at Tesla now。So。So， yeah， so that's another reason for。Dimenssality reduction。

 You just want to be able to visualize the data。 You want to be able to see， okay。

 what data points if I do embed the data as two dimensional in， in a particular vector。

Are the data are the pieces of data that look similar getting have be are the pieces of data that look similar closest together。

And so it's a nice way。 in， So that you see this a lot when you actually want to create embeddings for your for your machine。

 You want to create machine learning among。😊，You want to create machine learning models that actually embed complex data as n dimensionmenional vectors。

 I mean， you could do a whole sort of distance analysis， get one example。

 see what the closest vectors to that distance to that example are and so on and so forth or you could paste a bunch of examples on a 2D plane。

And see， if the， if the examples that are most similar get pa close together and if the examples that are very dissimilar get pa closer。

And。It works roughly well。

![](img/e062ba0866f84dc702f244f9ecd41c80_9.png)

So that's the idea behind dimensionality reduction。

 We just want to get to a point where we could reduce the number of dimensions in the data。

 but we want to keep sort of the salient information。Okay， of course。

 we could reduce the number of dimensions by just picking two picking the first two dimensions and calling it here today。

 right， But probably that wouldn't preserve a lot of the important。

 salient information that makes the data the data， right， So we still want to keep sort of that。😊。

We want to keep those features， the thing that keeps the data， the data that makes the data the data。

 but。But we also just want to be able to compress those features in a smaller feature space。

So question is， how do we do that。嗯。So， let's。Look， let's first construct a artificial example。え。Yep。

 okay， so this this just creates， this just gives us an artificial example here。 And if we plot it。

Actually。O， and this is just sort of a plot function。And if we。S it。So。

Let's look at our artificial example。 Mainly， we want to， we want to find ways to project。We want to。

 we want to find ways to project a data of dimension D onto。诶。onto to a it as as a projection of。

Dimenssion D-1。 So what does this mean， Let's say we have some data。You have some data here。

And as you notice。This is artificial， this is artificially created data。

 We have two major clusters that I plotted here， just a cluster centered around2 negative 2 and on a cluster center around 2。

2 with a covariance， with a covariance along the X Y line。So we have the。

 we have the data under blue lines。 And so we want to， So this data is two dimensional， right。

 Every piece of data here has two values associated with X 1 and X。Okay， now we want to。

Make this data one dimensional。We want to reduce the number of dimensions。So how do we do that？Well。

 if we remember from Leer algebra。Two dimensions is a plane。One dimension is a line。Right。

 so what we're saying is when we want to reduce the data from 2 to one dimension is that we wanna。

 we want to basically take all the points that are on a plane。

And then we want to represent them as points on a single line。Okay， so。

If we choose the line correctly。This might not be too bad， right？

 So the most important thing about this data is that there are two clusters here。Okay。

 so let's say we choose a line like so。That runs through the data。 The line is 1，1。And so at every。

 for every data point， we just project this data point。ですは。So if we do that for all the points here。

 we are left。With something like this。We are left with something like this， which is the same。

 which is the representation of the two dimensional data。As a one dimensional allowed。

 as one dimensional allowed。Okay。And。It seems to work。This seems to， this seems to work。

 mainly because。It seems to work in this sense that the major feature of the data was that there were two clusters。

 And even though we got rid of some， some， some aspects of the data， I mean， we。

 if we wanted to reconstruct that， we wouldn't be able to get back these little red lines。But。

We do still maintain the information that there are two clusters in this data。

That's the salient feature of the data set。 So choosing a line correctly that goes through the data set that we project all our data points onto。

Keeps that information there。那是个对。Now， on the another hand， what if we chose our data point badly？

What if。What if we chose the data point badly and reduce the data points。

In reducing the day load points。It eliminated some crucial information。 Well。

 let's just go with that。 Let's choose a bad， let's choose quote un， a bad， a bad。

Bad vector to project the data points onto。And let's just choose the perpendicular vector。

2 to one we had before， basically one negative one。嗯。And so we do the same process as before。

 We take each data point。 We project this data points onto the vector， onto points on the vector。

 and we are left with a particular distribution。We are left with a distribution here。

And we are left with a histogram。So。Which vector is better。To me。

 it seems like the first vector is better because this vector， we chose this vector。 And right now。

 this vector is representing the data as basically。Roughly gaussan curve。Sed around。Right。

 but that's definitely not the data when we look at it from the two dimensional plane。

 from the two dimensional plane， the data is。The data is has two clusters， two peaks， right。

 So it makes more sense。To represents the data。Using。This factor， because at least with this vector。

 this gives us the。This gives us two peaks。 and it still gives us， it still gives us information。

 a big piece of information about the， about the data set， namely。

 that the data point is it has two clusters。So。That's what we want to do。

We want to basically be able to reduce the number of dimensions。

 And what we in order to reduce the number of dimensions， we need to choose。

A vector or a matrix that when you project the data onto that vector or a matrix。

 you preserve as much information about the data set as possible。

As much characteristic information about the data set as possible。Now， the question is。

 how do we do that？I mean， besides looking at the data， because， I mean。Where we have。

 we have things to do。It would take us millennia to look at all the data sets and try to come up with the vectors vectors that allow us to reduce the reduce the dimensionality of any given data set。

So。Question is， how do we do that， Well， if we look at， if we look at the。Two day2。

 if we look at the two1D distributions here。Okay， this 1 D distribution of projector points has a variance of 4。

56。And this 1 D distribution。Has a variance of 00。1 is。Okay， so the variance of this data point。

 the variance of this data is the variance of this projected data is much smaller than the variance of this other projected data set。

 So what does that mean。Well。It means that really， what we want is to maximize the variance of the projected data set。

Not just the variance。 we want to maximize the variance of the projected data set。

 And so when we do that。There's a pretty good chance that we are gonna preserve essential information about the data set。

So the variance of the maximum variance occurs when all the data is spread out as much as possible along along a lesser dimension。

So that's what principle component analysis is。没白吗？Principle component analysis is。

Its simply the idea。 It's simply the。Back， the central idea behind that principal component analysis is that we want to reduce or we want to maximize the variance of the reduced points。

There's a second interpretation of principal component analysis that we won't get to that which is that we want to preserve as much information as possible to make the reconstruction of the original data easier。

This， these two interpretations are， are pretty much equivalent。 And if you。

 if you want to look there， I， I put references for。

Div deriving PCA for the second interpretation ended a note。啊。

But we're just going to focus on the first interpretation and try to derive how we do PCA by simply maximizing the variance of the reduced points。

嗯。Okay， so central mass skills will need to basically derive PCA。 First is matrix calculus。

 which we've covered extensively。 The two big ones are。

The derivative of X the derivative of x transpo x， where x is a vector is equal to 2 x。

 We've seen that before。 And then also the vector sum reduction。

 which is simply that the derivative of the sum of x is simply equal to1。

This is tangentially related， but not necessarily directly， directly appears the in the derivation。

 but this。It does help under certain interpretations。Other ma skillss that we need。put these on。

Of course。Other mass skillss we need eigenvalues and eigenvectors。 Basically。

 most of you have probably gone through this have definitely gone through this before。 eigenvalues。

 you'll never get away from them。 It'll just，ll just curse your life from。

Today is from your college days onward。But just as a refresher。

 the eigen eigenvalues and eigenvectors， we say that vector V is an eigenve。

 if for matrix A A dot V is equal to some scalar value dot V。😊，So the。

So the idea behind the eye in vector is that V is a special matrix so that when you transform V with using A。

It I mean， when A， yeah， when you transform V using A， it only scales V by a factor of lambda。

 it doesn't change its direction。嗯。And then eigenvalues are found by。

 And then so you find eigenvalues by solving the characteristic equation， namely。A minus lambda I。

 the determinant A minus lambda I is equal to 0， where I is the identity。

So you guys have probably seen this in linear algebra brought lots。 this comes up and again again。

Luckiily we have pie torch and nu pie and all these things to give us the eigenvalues and eigenvectors for us。

 but it is still important you guys remember like conceptually what is what eigenvalues and eigenvectors are I highly。

 highly recommend a YouTube channel by YouTube channel name three blue one Brown。

 the best math YouTubeber I think I've ever seen and。😊，He he has， he has a great video on。

 on interpretations of eigenvalues and eigenvectors。

 I I personally watch it every now and then just to refresh my conceptual understanding。Okay。

 so eigenvalues， eigenvectors we need to know。 And then laggrange multipliers。

 So Larange multipliers。I'm not sure if we've gone I'm not sure if you guys have seen this before。

 but just as just as a brief intro to therange multipliers。

 therange multipls that are used when you want to find， when you want to optimize a function。

 but you have some constraints that you need to adhere to。

So remember in the beginning of this course， we had lots of complex functions that， you know。

 we just put through gradient descent。 and then we。Alimize it， right， We minimize it， whatever。

 We minimize it。 If we wanted to maximize it， we just multiply the function by negative， whatever。

Right。But the thing is， we didn't have any constraints。 If the。

 what if the constraints is one of the values needs to be equal to， well。

 one of the values needs to be。What if the constraint is two of the inputs need to always be in the inverse of one another。

 something like that， or whether two of the inputs always needs to be equal。 No。

 that doesn't make sense。I always， oh， what， yeah， what if。

 what if the idea was that two of the inputs always need to have a normal。

 always have to be unit normal。 That's a good one。Right， so。

If we have those types of complex constraints。It becomes very hard to optimize a function and then constantly check to make sure it it isn't violating constraint。

 right， That sort of logic doesn't work very well。 You have to do both things both things concurrently。

 If you want to have a chance of it working。 You either solve it symbolically or you try to make both things work。

 so。La Laangian Lagrian multipliers or Laangian multiplies are simply the concepts that you could basically put both the function you want to optimize and its constraint inside a single。

 inside a single loss function。 and then optimize that。 That's the idea。 Okay。

 So so you put so basically with the multipliers。 You develop this loss function that's simply the function that you want to optimize minus。

Lambda， this is a around multiplier。 This is a multiplier times。The constraints。 Okay。

 so in the case of。So in the case of x plus y have to be equal to one。

 the constraints is simply x plus y -1 is equal to 0， right。

 The constraint has to always be something is equal to 0。

 So you would the total function would simply be the function you're trying to optimize。

Minus the multiplier times the constraint。Okay， so once you have this loss function。Well。

 how does that help you？ Well， it helps you Because if you optimize this function with respect to X and Y。

 you optimize this function and you optimize this function here。

 You optimize this whole thing together。 If you optimize this function with respect to lambmbda。

Then you optimize for the constraint here。Okay， so you're effectively turning a variable。

 You're turning a function that you need to optimize a continuous function and a constraint that could be continuous。

 could be discrete， could be whatever。 You're turning that into a single function that is optimizable。

😊，Okay， so that's the idea behind La multiifiers。 That's all you really need to know for the moment。

 If you want to know more， there's， again， casual science is a pretty good YouTubeber that covers some more advanced mathematics。

 So highly recommend， I mean， well， I recommend his videos also。😊。

The Wikipedia entry for Larange multipliers isn't bad either。 But Lagrange multipliers， I mean。

 the major reason we didn't go over is that it's often used in dual optimization。

 So many other in many other data in many other machine learning courses。

 If you go over dual optimization。 You'll get exposed to little optimizes。

 Then we didn't go over dual optimization for the sake of time。 So you're just gonna have to。

You're just going to have to be okay with this vague vague conceptual understanding and then study on your own if you want to know more。

嗯。Yeah。Okay， good。 So those three things that we need to know。 matrix calculus， eigenvalues。

 eigenvectors and lagrange multipliers。 So let's go and try to derive principal component analysis。

 So principal component analysis。Let's talk about projections and the notations we will use。

 We want to project a data point That is of dimension D onto a new point of dimension。

 which is of dimension M。 Okay， so， for instance。I'm going to make you bigger。How about that， yeah。

And I want to make you bigger。Yeah， good。So for instance， up here， similar graph。

 although this is this is well not hand drawn， This is like computer drawn versus the graph graph generated by Python。

 but some a similar thing just to get some ideas。We have a couple data points。

 These blue points are the data， the datum。And so the screen point is our vector。

And so we simply want to project。The data on vector。On to a new point of the vector of dimension M。

 where M is less than D。 So， for instance， two dimensional data gets projected onto one dimensional one dimensional space。

Okay， so。Let's define M projection vectors。 Okay， so to so to define this new space。

 we need a series of vectors。 So a two dimensional space is defined by two vectors。

 A one dimensional space is defined by one vector。 A three dimensional space is defined by three vectors。

 right， So let's define a new M dimensional space by having M vectors。😊，Okay。

And each of these vectors are of dimension D。And so because these vectors are of dimension D。

 it'll allow us to go from a D dimensional space to a m dimensional space。

Hope hopefully this is sort of bringing up some of your linear algebra knowledge。

That you've tried to keep repressed for so long。So let's say the vector， So let's。

 let's assume two other things about the vectors， namely that the vectors are of unit length and the vectors are orthogonal。

 Basically， that multiplying the two vectors together will give you 0。 All the vectors。

 we're just assuming are 90 degrees are separated 90 degrees from each other。Which is reasonable。

 I think so。嗯。Using a projection。Using the projection vectors。

 we know that the data points XN can be projected onto the n dimension of Z。

 we'll call this projected point Z。And we know that using the data using projection vectors。

 we know that the data point can be projected onto the n dimension of Z using the corresponding projection vector transpose multiplied by the data point。

Makes sense。Same thing as you did linear algebra。' we're just changing the space of the space of the data。

So by doing this for every for every dimension， we get a new vector， which is Z， which is Z。 Okay。

 By the way， this parentheses n is simply the n data point。 Okay， so first data point。

 second data point， third。454 data。5，6，7， and a。So that so in this case，8 will be and will be 8。嗯。

Okay， so。That gives us so project So doing this for every。

 So doing this for each of the M M M dimensions gives us a new data point。 Z gives us a new。 Yeah。

 it gives us a new projector point， Z。Okay， everyone with me so far。 This is a lot of notation。

 but I'm sure I promise itll come together very soon。

So we have a way to go from X to Z using M project M project M and projection vector。O。So。

We could simplify this a bit。 We could write this as matrices。 Basically。

 we simply say each of the components of Z is equal to W。 the projection vector times x。Not X， C。Why。

 why is the sea there。Because I copied and wasn't paying attention。Dad。Okay， so。So each of the。

 each of the components of Z is equal to the projection vector there times x。

 Or another way to write this is simply that we could have。The。

 we could have the projection of vectors as rows in the， as rows in the， in a matrix。

And then we could have X simply be a。Simply be the vector right， A D vector of size D。

 So order to get so in order to get the the projection point Z， we simply multiply it by this matrix。

 the transpose of this matrix W times x。Okay， so this， when we do this。

 this row gets multiplied by this。 gives us C Z of1。 This row gets multiplied by this。

 It gives us C2， etc。Make sense for all that。And so another way to write this。

 So this is the transpose， another way to write W， basically the projected space， the transformation。

 the transformation matrix is where every column represents a new projection。

 a new projection vector。This is just to keep things consistent with， with the pie torch。

 with the pie torch。Livery we'll use for PCA later on doesn't really make a difference if you use rows or columns。

 you just have to make things work。Okay。So。A note on reconstruction。So。What are we doing。

 So this projection， we use that， we use that matrix W， or we use， we project。This data point。

 we project these data points onto a lower dimension of dimension of size 1。

 using the matrix W transpose。Then in order to quote unquote， reconstruct the data。

 we could use that matrix W to simply multiply matrix W by the projected point Z to get a reconstruction of the original data。

 Now the original now， the reconstruction won't have all the information as the original。 I mean。

 this is a lawsuit process。 There's no way to keep that information because you're reducing the amount of information to one。

 So something has to disappear。 namely these red bars disappear。So these red bars disappear。

 So when you go back， basically all the points will be on the vector。 but you know。

 it'll be close by。 So in the 2D space， it'll still have some of the characteristics that you were looking for before。

 And in fact， as you as you go to higher dimensions。

 say you were reducing from a dimension of you reduced from a dimension of like 1000 to a dimensions of 500。

 and then you reconstructed the image。 it actually works pretty well。 the reconstruction。

At least for a lot of visual tasks。Yeah。So that's how we reconstruct the data that that could be useful later。

 That will be useful later， so。Let's， so now let's talk about principle component analysis。

So we want to find the projection vectors， right？ We can't choose them manually。

 It's too much effort。 So and it's not programmable if we choose them manually。

 So we want to find the projection vectors。 But what should the criteria be。

 And Well the criteria we're going go with is that it seems like the projection vectors are best。

 when the variance is maximized。 So let's try to focus on that。

 Let's try to find the projection vectors where the variance of the where the variance of the projected points are maximized。

So how we do that， we simply calculate the variance of the projected points。

This is this is a common formula。 Again， linearonar Alsbough never， it's never leaving you。

So we get the variance， we get the variance formulation and simply that we assume that the data has been normalized。

That's， that's a pretty common thing you do with most data。

 You normalize the data so that every dimension has a  zero mean， so。

The projected points should also have a0 mean。So in this case， we know that this disappears。

 and so we get simply the projected points， which is equal to W transpose x。嗯。So then we go from。

So then the， the variance is simply one over n for the sum of W transpose x squared。

 We could simply rewrite this as W transpose x times W transpose X。 And then transpose。

 And then all we need to do is simply we could optimize this a little more。

 We could take the transpose of this。😊，You can take the transpose of the inside。嗯。哎。Yes oh。

 it's right here。W1。There。That's， that's what I want to。 Okay， there we go。 I was like。

 where is the W1， All right。So we could just simply rewrite this。

 We we the W X squared is simply can be written into W X times W X transpose。

 So then we simply take the transpose of this。 When we take the transpose of the multiplication of two vectors。

 What happens， We reverse the we reverse the order of those two vectors and take the transpose of each of those vectors themselves。

 So we take W1 transpose， we put it to the outside here， we take x transpose。

 we put it on the inside， and we take the transpose of that。 Then we have x times x transpose。😊。

And so。We get this little formulation here。This little formulation here。

 and this little formulation is the covariance of the matrix， the covariance of x。

 the original data points， assuming that the original data points had were normalized and had a zero mean。

Okay， if they weren't normalized and how does zero mean。

 theres there's a minus minus mu term that goes in here in a normal covariance calculation。

 but we're still assuming that weize the we normalize the data points。

 So this whole thing here is simply the covariance matrix of the original data points。

And we denote that using the symbol sigma。And。That is upsetting to me on so many levels because it makes me so much more confusing。

 I'm sorry。 But this is like what people typically use just use。

 they use sigma to denote the covariance matrix。 So we're gonna， I'm gonna I'm gonna。

I'm gonna stay with。 I'm gonna stay true to， you know。

I'm gonna I'm gonna bow to peer pressure and keep that notation alive。 But you have to remember。

 this is a covariance matrix。 This is a summ ancient symbol。Yeah。That's， that's upsetting。

 but it's it is what it is。 Okay， so the whole thing together。😊，The covariance。

 So what does this all mean， The covariance of the projector points is simply equal to the covariance of the projector points along each dimension is simply equal to that dimensions projective vector transpo times the covariance of the original data times the again。

 the projection vector corresponding to that particular dimension。 Okay， pretty interesting。

 pretty interesting result， Basically， you're transforming the covariance of the covariance of the projector points can be easily calculated from the covariance of the original data points。

 So how does that help us Well。😊，Alright， Well， it helps us because we we can use lagrange multipliers。

 Why do we need lagrange multipliers， We need them， Because we need to make sure the unit vector of。

 the unit vector of the projected vectors stays equal to one。Okay， if we didn't have this。

 then maximizing or minimizing。The maximizing or minimizing this function here becomes trivial。

 right， minimizing， minimizing or maximizing the variance。

 if the projected vectors could don't have to be equal to one。

 Let just make the projected vectors like infinitely long。

 And it just creates and it maximizes the covariance that way， right。

 So we need that additional constraint that the projection vectors are equal our unit length。

But we also want to maximize the covariance of the projector points。 So what do we do。

 We write a laggrange equation and simply because everything。

 because we do everything in because we write these functions。

 we use pi towards to and pi towards automatically assume we're minimizing things。

 So instead of saying we want to maximize the covariance。

 we say we want to minimize the negative of the covariance。😊，Same thing。

 ends up to be the same thing。 Then we add in the laggrange multiplier for the constraint。

 namely that vector， that that the vector times itself has to be equal to one or also known。 Yeah。

 the vector times itself has to be equal to one。意思es。

Then we also get our results from the previous slide to simply say that the covariance of the projected of the。

Of the vector is simply equal to w times w the W I times T times the sum。 I mean。

 times the covariance matrix。 Oh， see， I see that this is why this is why it's upsetting。

I knew I knew I missed I missed it somewhere times a covariance matrix plus plus lambda。

 And then if we minimize the function， and then we simply have the lagrrange equation。

 we could simply minimize the function with respect to the projection vector and doing so gives us that that the covariance matrix times of projection vector is equal to lambda times times of projection vector。

😊，Okay， so what does this mean。This means right here， that's。

This is hearkenening back to our to our two eigenvectors， right。

 that a matrix times of vector is equal to some scalar times of vector。

So reorgan reorganizing things a little bit， multiplying both the left handss of both sides by the transpose of the projection vector gives us that the covariance of the projected points is equal to lambda。

 the eigenvalue when。When， I mean， the oh yeah， the the maximum covariance occurs when the covariance of the。

 the， yeah， the covariance。The maximum of the， the maximum of the sorry， I lost ni trilon。

 the variance is maximized when the projection vectorctors correspond to the eigenvectors of the covariance matrix。

Okay， so。So。So when we want to find a projection vectors。

 we just need to find the eigenvectors with the largest， with the largest eigenvalues。So， then。

Let's do that。嗯。Let's do that。 namely， let's do some。 let's， let's， let's do that。

 And so what does that， let's go through the actual process of principle component analysis using everything we've learned。

 First， we need to normalize the data。 right， We need to make sure the mean of the data across every dimension is equal to 0。

 This is， this is。Simple to do， just， I mean， well， it's simple to do using four loops。

 but nuy or even torch gives you a nice mean option whereas it allows you to calculate the mean across for a particular dimension。

And so。Easy， calculate the mean of the， the the of the data and you can apply it here。

 It doesn't change a lot， especially because I generated two clusters。 One was around negative to，2。

 and one was center around 2，2。 I mean， that't So the mean of them is gonna， of course。

 be equal something close to 0，0。 But but， you know， stochasticity。 It's not perfect。

 So you still have to calculate。 We still have to normalize the data this way。Okay， so first step。

 normalize data。Second step， calculate the sample covariance matrix and all。

 and all we need to do there。It's simply。Yeah， all we need to do there to calculate this covariance matrix。

 the standard linear algebra equation， we just take the sum of all the data points。

 multiply them by their own transpose and then add them together I mean we could do this a matrix form。

 just take all the data points in as a matrix as a matrix multiply the transpose by itself then we should get a D by D matrix and divide that all by n to normalize it but thankfully Python gives us a nice little function to do that easily well。

 we could do it manually， I mean we could do matrix math manually or we could just call NP dot covariance or torch that covariance calculate the covariance that way either way assign up to you。

So we calculate the， we calculate the sample covariance matrix， then we find。D eigen， eigenve Pariss。

Okay， so we need to find the D the D eigenvectors that are correspond to the largest eigenvalues， so。

We could do this by hand。 Do you guys want me to sit down and calculate eigenvalues and eigenvectors by hand。

 We are you guys forced to calculate eigenvectors and eigenvalues by hand。 I care， Yes， okay。

 so so you've been traumatized enough。 And we don't have to do that。 we could just call， I mean。

 both torch again， nuy and torch are pretty much very similar。

 They they have most of the same functions， including the eigen eigen vectorvalue function so we could just calllinal ig on the covariance metrics matrix and get the eigenvectors there。

And the eigenvectors we do get。 we have for a eigenvalue of0 like 02。

 We get for one eigenvector the eigenvalue is 0。2。 and the eigenvector is basically negative 。7。

 positive 。7 and other eigen the other eigenvalue is 9。2 and the eigenvector is negative 。7。

 negative 。7。 Okay， so unit vector X Y unit vector versus x negative y unit vector。

 Those are the same two vectors that we saw in the earlier in the lecture， right。😊，So， hence hence。

 so。If we choose， we choose the M eigen we and choose the M eigenvectors corresponding to the highest soigenvalues。

 again， remember， M is the is the dimension we wanna， we want to reduce to， right。

 So M is is some number less than the originals， the original number of dimensions in the data point。

 So M in our case is one。 So we just need to find the one eigen vector that has the highest。

That has the highest dimensions。one eigenvector that has the highest eigenvalue。 sorry， So again。

 arg max just choose that eigenvector using agon max。

 and then we project the data onto lower dimensional space。

 same graphing function I use in the beginning of the lecture。 And yeah， seems to work pretty well。

 It's basically X Y， right， doesn't matter if it's negative x negative y or positive x positive Y。

 the negatives just sort of even out。 And you get the exact same graph that we saw and a variance of a roughly 4。

5。😊，Okay， so it seems to work pretty well。Or， you know， we can just use Pitorrch。

 save save ourselves a lot of hassle。 We could just， there's。

 there's a pie torch function called torch that PCA low rank。That gives us。

 gives us a lot of information。 But this V matrix gives us the actual eigenvectors that you could select from to get that you could select from to get the principal components。

 So by the way， when we do this analysis， the largest eigenvectors， we call those。

 the principal components of it。 So that's why， that's why it's called principal component analysis。

So we could do things this way。 Again， it's， it's very， very， very， very easy。Yeah， so this。

 this whole function makes things much easier。 You get the same exact value as doing things。

Semi manually， so that works。So。Yeah， on a side note that you'll notice that the torrsshop PCA low rank outputs outputs several vectors UN V this it outputs all these values simply because simply because there is a technique called the singular value decomposition in linear algebra that allows you to that reduces a matrix into a rotation。

That reduces a matrix into a rotation scaling and reflection matrix。

 Have you guys did you guys do singular value to the composition。 Oh， so you got this all in lot。

 All right， so you guys all know what US and VR。 if you don't highly recommend and you look at Wi computer actually has a good article on it。

 Also the reason the reason it comes up in PCA is not too difficult you could look at I'm not going to go over it。

 but you could look at Herman Kemper's excellent PCA lecture。

 you'll go over the relationship between PC and the SVD algorithm。 Okay， so last thing。

 I know that that was a lot。 but now hopefully you understand how PC works。

 all it's doing is finding basically lines in the data sets that maximize a variance that basically get that get features that you know。

 that contains some special information about about the data。😊。

And basically every aiginve is orthogonal to each other。

 so every ove contains a different piece of data or different feature it's measuring for。

 And then you combine a bunch of those aiginvectors together to get the original data point to get sort of represents to get a projection of the data that is that is a reduced number of dimensions than the original data itself。

So going over what data is， what PCA is good for。You know， I mean， at the beginning of the。

 at the beginning of the lectures， we saw Carpathy's massive image collage。

Image collage that is beautiful， basically just sort of using PCA to find two dimensional points for every image。

 reducing the number of dimensions for every image down to two。

 and then pasting those images across a 2D plane and is seeing if the similar images come closer together。

We could do the same thing。 We could。We could do the same thing here， which is simply。

Take the Mni data set。We'll take our M data set。 We won't。 We won't contain like all 80。

80000 examples。 Let's just get 50 examples from each class and then just， you know。

 average out the images， sorry。Yeah， we get the number of samples。 Oh yeah。

 we average out the images。 We go through that process。 But more importantly。

 we just call To PC A low rank。嗯。And we ask it for the two largest principal components。

And then we transform that we transform those images。 We plots。

We plot each of those images according to those principal components。

 and then if we plot it's on a 2D scale， we see that just running PCA on the data itself right on the data itself。

 no computation involved allows us to see that。A lot of the similar images are groups close together。

 which I think is kind of cool。 This is， this is literally no machine learning。

 This is all sort of analytical math like analytical math。

 We're just sort of segmenting the images by how they look。😊，And how the yeah。

 by the how they look what their what their pixel representation is like。 And you see， for instance。

 you know one is group ones are group closer ones are group together。

 zeros are groups closer close together， Six is are group close together。

8s are groups sort of in the middle。 threes are groups basically in disperse with eight that sort of makes sense。

 three sort of has the same shapes as eight。 So。That that all looks pretty cool。

 So what's important here， the one difference that between what we did， what I did。In carpathies。

Carpathhi's Carpathy's image is Carpathhi first ran through first trained trained a convolutional neural network and then took。

The last hidden state， I want to say， and then did PC A on the last hidden state。

 And then he got that big collage。 Okay， so that's that's still doing a lot of computation。

 But what you're doing， basically， you're training a network to sort of differentiate images。

 extract And then you're extracting those features。

 Then you're running the PC and lowering the dimensionality even more。 and then getting that。

 This is way， way more basic。 This is so much more basic is that we're just basically taking the images。

😊，Taking the pixels， just reducing the dimensionality directly and just plotting that。

 So if we wanted to make this even better， we could possibly initialize initialize a random linear matrix。

 and then。😊，You know， do PCA on one of the hidden states on the output the last hidden state and see what happens。

That's what a lot of people do。 That's how embeddings work。 So， so kind of cool。😊，Also。

 one other thing I wanted to show。Kind of a famous example。So why not show it。 Come on。

 How are we doing， alright。One thing that one thing that's kind of neat to show is what eigenvectors are actually doing。

 Actually， let me just exit out。 It'll be easier。 Yeah， there we go。So。

We're doing the exact same thing as above， except I'm only taking a couple of the classes。

 and for each of these different classes。I'm taking all the， all the images of four。

 all the images of 5， all the images of 8。 I'm just going to calculate the mean and then run PCA on all the four images on all the five images on all the eight images。

 So when we do that， we get the principal components。 and then I'm。

Reconstructing the quote unquote principle components you just be viewed as an image。

 I'm just laying it out。 it's like a vector。 It's a vector of 780 some odd numbers。

 but I'm reconstructing it as an image， same way as to match to match the input images to match the dimensions of the input images。

 And when we do that， we see that the projection vectorctors。

 the eigenvectors with the largest with the largest eigenvalues。 they are pretty cool。

 They actually have they bear a lot of the they're looking for features of the commonly handwritten of commonly handwritten digits。

 So we see the biggest eigenvector is all the digits written almost exactly like properly upright and all of that。

 then we have other projection vectorctors that account for slants。

 and then we have other projection images that account for all sorts of other weirdness。😊，So。第二。It's。

 it's kind of cool。 It's kind of cool that you could view like， I mean。

 eigenvector is and eigenvalue seem like this sort of nebulous， you know。

 just mathematical construct with no real practicality。 But it's doing a very real physical thing。

 It's just looking for patterns in the inputs。 and it's looking for and the first， the largest。

 the largest eigenvalue。 This vector is looking for the most common pattern。

 This vector is looking for the second， most common pattern。

 This vector is looking for a third most common pattern， etc cetera， etca okay。😊，But， of course。

 we segmented the data so that we only looked at PCA for five。 we。

 so we only did PCA on all the fives and PC on all the fours and PC on all the8s。

 if we didn't segment the data， if we ran it on the entire Mni data set and then looked at all the iiginvectors。

We see that the biggest a in vector looks lot， a lot like a0。

 And so if we look back at our graph at our scatter plot。

 we see how nicely0 is segmented from the rest of the graph， I mean。😊。

That's a pretty good that's a pretty cool indication。 Basically what what we're seeing is that。

 you know， using PC analysis， it's a lot easier to recognize a zero compared to any of the other numbers than then we use this second amalgamation that looks that sort of looks like a too。

 It has components。😊，Of all sorts of numbers as components of 7， as components of 2。

 And if we look at。The second vector。We see that2。 Where is 2。We see 2 is inpersed here。

 We see 7 is all here。 So we see that。The digits that look most like these eigenvectors， basically。

 are。The information， their， their features are maintained best。Which is， you know， I mean。

 it it it's it's， it's， I mean， that's what we've been doing， right。

 That's literally that whole mathematical thing。 That's where what we wanted to do。

 But it's nice to see it。 That's nice to see it visually。😊，Yeah， so。

 so thanks to the pattern recognition book for giving me this idea anyway。Okay。

 so I think I think we've all had enough of sort of mathematical derivations。

 So we could end it here next week。 we're gonna discuss Ka's clustering。 Home 7 and Zoom Monday。

 homework 8 will be posted tomorrow。 The project I promise I know I keep saying this。

 but it it's coming this weekend。 There's like one of one out of the three topics is's just giving me problems。

 And I don't want to abandon it。 but's it's been way too long。

 So either I'm gonna abandon it or post whatever I have by Saturday。 We'll see。

 but it will come this weekend。 And it's just gonna be like slightly longer homework。

 So it's not gonna be， too intensive。😊，But you'll see then。Allright， thank you， guys。 How。

 have a good weekend。Oh。See， I forgot one。Most。Oh man。

 this is what he get for writing lectures at 3 in the morning， al right。还 will给问。

So where you post a lecture recording of what the？Oh， yeah。 I， I will。 The lecture recordings。

 I think on the on the site， it's just the link that's missing。

 But the lecture recordings are on the Media space channel。 So on this site。

 there is a link to the Media space channel。 Well， yeah， I， I'll post the。

 I'll post the links to the actual table also。也可以。

![](img/e062ba0866f84dc702f244f9ecd41c80_11.png)