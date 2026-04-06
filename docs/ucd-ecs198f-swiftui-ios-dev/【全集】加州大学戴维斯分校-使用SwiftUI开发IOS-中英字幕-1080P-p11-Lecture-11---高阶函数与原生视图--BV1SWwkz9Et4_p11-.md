# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p11-Lecture-11---高阶函数与原生视图--BV1SWwkz9Et4_p11-

![](img/92fece0b55ccda6c93be7a700d6849e4_0.png)

Okay。So first topic today is the R keyword。We actually I think， okay， the withdrawal。Okay。

 so take a look at the coat here。嗯。So first thing is I declare extension to extend the strings to conform to arrow。

 So in that case， I can just throw some string as a arrow。 So as you may see before， when I。

Talked about， like， how to。Define your ownarrow type。 Okay， you conform to the arrow protocol。

 and in this case， we can do something like that。 Okay。

 just conform to the conform the string to thearrow protocol in that case。In this line。

 we can just say throw wellow， some strings。 Okay， just some commion function。

And we define two functions， first one I'm going to throw off something and the second one just returned true。

And let's assume we have the third function。Which is called execute， which essentially just。

Take the function and execute the function and the signature looks like that。

 so is that clear like how we use this syntax here in the last function here？

So it takes a function and which going to throw？O， my through， O， and the entire function my through。

 because well you're gonna try。The function you pass in， which my throw， okay。

And if the function block executedd correctly， you're going to print the execution finished。Text。Now。

Let's focus on the usage of this execute function， sorry。

So let's say we want to call the XQ function by passing two different function。

 First one is the function gonna throw something。 Oh sorry。

 The first one on the left is the function that won't throw。 Just return the some booleion。 okay。

 and on the left， it's a function that will actually throw something。In this case。

 you have to be explicit。If I like to do the do try catch block。Okay， but the thing is。

Well and you can see， so the code on the left going to print the execution finish text。Okay。

But the code on the right， is going say bad things happen because well。

 it throws some exception and the execution can go to the catch block。Okay， is that clear？Okay。Now。

 take a look at this thing。And the。Left hand side， we have this two try catch block。

 but the thing is we already know this function won't throw anything because we pass the function that well definitely won't throw。

Okay the thing is you have to do the Dutri cash block。Cause。Well。

You mark the execute function as throw。So you have to do this error handling here。

But the thing is we don't need that one because well， we know you won't throw。So。

That's the place where we want to use this keyword， called res。Okay。

Instead of using mark the X function as throws， we replace that keyword with this wrist throws。Okay。

 by doing that， this Sw can you know， do some， do some stuff on you know， just figure out the。

Cold flow in our code。 So in that case， when we call the execute cube and pass the function that won't throw into the execute function。

You just， well， just call that， okay， you don't need to do try catch block here。Okay， otherwise。

 if you go with the throw keyword。After the eCO functioning， you have to do the doT catch block。

Otherwise， the compiler won't let you compile the code。Okay。That's where you're going to， well。

 that's where you may find the withdrawals keyword can be helpful， okay？Any question on that part？

Any。All right。So is that clear？Okay。

![](img/92fece0b55ccda6c93be7a700d6849e4_2.png)

Now let's move to today's topic。 So first thing is I do have some comments on the second assignments。



![](img/92fece0b55ccda6c93be7a700d6849e4_4.png)

Actually， let me show you the。Okay， so it's a kind of the solution version of the assignment2， okay？

Let's run this thing first。And there's actually a bug here， not really bug， like visually。

 there is something off here。So it happens here， so take a look at this thing。This button。

 you have been， wellow， you have programmed this view， right so。When I click on this button。

So what kind of behavior we expect？아니。啊。Yeah， it just changed the icon， right， and also meantime。

 we're going to expand this panel right to the full screen。

And this is kind of an mission you can see however。Pay attention to this one Okay。

 pay attention to this one， So the animation is applied to the entire panel。

 but the animation doesn't come with this one。Actually， let me slow this animation I'm image here。

Okay， so I click on this one。Okay， so you can see the S UI can infer what kind of well I mean I apply correct animation to that view。

 so S UI can infer so what kind of elements I need to animate right but the thing is。

This one doesn't well， at least with you I kind of， you know。

 just have some trouble to infer what kind of thing you have to animate。

 just generate a new icon and take a look at this code here。

So this is a code for the inspiration view， okay。Let me maximize my this。

And take a look at this block。So this is a button I defined to。This is the。I should similar here。

 Okay， so this is a definition of this declaration of this button here。 Okay， so this is。The button。

 when I according to the show more， which is a Boolean to condition and show two different views。

 okay。So spot any problem here。That's like why we have such trouble， such problem， you know where y。

 explicitly you don't do an explicit animation on the title。Yeah， that's。Yeah。You can't do that。

And essentially， what you're trying to do is。Kind of apply transition to different views to two different icons。

 right？That's why you want the explicit animation， but actually there's a well。More easier。

Fixed here。To think about the identity。And this icon， actually， we want to make it a well。

 just a single view。や。You make the。The question mark。The ternary offered right， yes， let's try that。

Okay。This here and I's say show more。Otherwise， I' gonna use this up icon。Let's comment this out。

 Okay， actually， that's wrong there。来咯。All right。Here we go， now let's take a look at this。Okay。

 now it animates with the view。 Okay， the reason is I mentioned maybe last week。

 So it's about identity。 Okay， essentially， just trying to make it like one icon， one view okay。

 with different。Well， symbol in that， but essentially just still one view。

so usually you want to use the terrainring operator on the initializer or on the view modifier by applying a view modifier essentially just you are still working on the same view。

 exactly the same view okay？But if you use the EFL， essentially you create two different views。Okay。

 and of course， you can apply the explicit animation to make the view transition。In this case。

 if you are using the EFL statement， it's also valid。

 but you might have some trouble to properly animate things。Okay。So usually you go this way。

 it's a more preferred way， okay。

![](img/92fece0b55ccda6c93be7a700d6849e4_6.png)

No， but。first check whether actually recording， yes。Okay， now。Let's talk about some。

So you are building views that you might need for the next assignment for the assignment3。

 and by the way， the assignment3 is released。And this， well。

 I personally think it's pretty straightforward， okay。

 so you can get it done maybe in three or four hours， but if you are expert in that kind of thing。

 I guess you can make it done like in one hour okay？All right， so you may need the sheet。

 the form and the section and text field in the73， so let's go over this concept。



![](img/92fece0b55ccda6c93be7a700d6849e4_8.png)

Alright， I don't need this one。Here we you go。So。First thing I need to do is。Locate the content view。

 Okay， just I go back to the Paris project we are working on。That's open up the preview。 Okay。

 actually， I'm going run that in a simulator。Animation。Okay， here we go。

 so previously we defined two navigation bar two bar items here， okay， let's assume like well。

What if I want to click on maybe， maybe this icon to pop up some view。

 let me actually show you what kind of view I want to。Display okay。

 so this is reference app okay and when we click on the settings page。

 it pops up a kind of this view is called sheet， okay。

And you can see you also apply default animation to animate the background view。Okay。

 this is all this actually is done by Sw UI itself。 Okay so it comes with Sw UI。

And let me show you how to open up this thing。And。In this case。

 let's first locate our tool ball item here， which is this one， okay。

So previously we just put some like print statement here。

 but right now maybe I want to toggle some state。Variable to open some view Okay so the first thing I need to do is go to the top。

And now I'm going to declare a at state。Vable。And name may be showki。Okay and variety for its false。

 So it's a bulloleion， okay。Now go back to this one。Toable item， and this is kind of the。

Tr trash can icon on the top。 Okay， I'm gonna see if I click on the item。Okay。

 I'm going to toggle this one。Okay， target the the Boolean variable。Okay。

And so when this show sheet is marked as true， okay， I want to show some， you know， new view。

 so you can easily apply this thing with something called do sheet。Okay and takes two things。

 first one is a binding and in this case， we're going to use the create the binding from this show sheet。

8多。Okay， and the content is the view we want to display。 Okay， for example。

 I just I can just make a simple one I me say hello is a text。AndComp this in and click on this icon。

 You can see it pops up sheet。Okay， and all that animation on the background is kind of done for you。

Okay。Now let's take a look at the form and section。Let's create a new view here。New file。

 will see your view as name as my form。Okay。So what is form。Now let's go back to Ref appp again。Okay。

 when that opened up the settings page。This thing， you can see there's some。

Nice header and grouping different things together， this is a form。Okay。And the intelcing is a form。

 and all the elements inside this form is called section。 For example。

 I have a section for general settings。Okay。Now， let's take a look at how we can create a form。

The syntax looks like that， well， it's named as form， okay， and inside this form。

 I can create a section view。And take a look at the initializers provided for the section。

So first thing is I can't create a。I can use this one， actually， not this one。This one。

So this initializer takes two things。 First is a string。

 which is a title you're gonna show on top of each section。 Okay， and next thing is T10。

 which is interview you want display。 Okay， so first thing maybe I can go with this is a demo section。

Okay， and content here just put the text and say hello。And we can take a look at the preview here。

All right， so this is kind of the full manifestation section created for you， okay。

 is that clear how you use these things？Okay。And we can take a look at another thing。

Let's see we create another section with a different neutralizer。 In this case。

 we're gonna use this one。 Okay so this time， the first arguments become the content contained in the section。

 And second， the second arguments gonna be the header， which is the title， we provide here。 Okay。

 But in this time， we can provide a like more customizable header。Okay。

So first one is the content again， I'm gonna put on maybe text。Say， hello。And for the header。

I can put a text， you can put a image， you can put a SF symbol。

But this time I'm going to introduce a new thing， it's called labelbel。Okay。

 label essentially just a kind of combination of。Image and well， S sub symbol and。Well the text。

 okay， actually， let me show you how to do that。So it takes a string， which。I like always。Maybe啊。

Demo section。With爱康。And the truth SF symbol will maybe just got the random one。

And take a look at the effect so this one is a header。

 exactly the same one as before where we provide a text。Here， okay， but this time。

 I got create a label and label comes with a text and also。The night come。

That' is how you use a label and that's well， how you can customize the header。Okay， of course。

 you can also like maybe apply a different color here。 Maybe you can go with red， you can see。

You got a rat Heather。Okay， you just can。 you can also just。

Try different initializer on the section and to see all the functionality you provides，No， let's see。

 The next thing is text view。 Okay， The text view is essentially just a view to help you to let user input on text。

Okay， let's create a new view， maybe this time I'm going to call that as my text。Over。Okay。So first。

 I'm going to create a state variable。Maybe job， maybe go with my string。Okay， and this time。

 we're gonna use a text field， okay。And text field takes two things again。

 first is a title just get a random new one， my field。second one is the text you are editing。

And it takes that binding。Now let's create a binding from this local variable。

 this local as state variable here and take a look at the effect。Okay， yes。Smaller。Is that visible？

Or is that too small？Anyway。I think we got it Okay so I'm running the preview here and this is a text field okay you can see all I provide here which is the title okay is kind of the placeholder provide for your text field and you can input it on text。

Okay， of course， you can also create a V step。And you have two things。So first one is a text field。

 and next thing is a text view to display。The string you're editing。 Okay， you can do that easily。

Take a look at this thing。 I can say my。My test， okay。Okay， you can see。

You at the same time of adding this text， you also get displayed。In a text view。All right。

 is all clear， S clear？

![](img/92fece0b55ccda6c93be7a700d6849e4_10.png)

All right， no， let's go back to today's。Mta pick here。



![](img/92fece0b55ccda6c93be7a700d6849e4_12.png)

High order functions。Okay， and we're gonna major focus on a Xco playground。Okay。

So let me first throw some concepts to you， so what I mean by higher order function。

 so a higher order functions are simply some functions that operate on other functions by either taking a function as an argument or returning a on other functions。

Okay。Essentially， well， that's kind of the core of functional programming。

if you know about the Hull other kind of。Pure functional programming language。 Well Li。

 you already know like the basic concept of that， okay， passing function around， actually， so far。

 you have been using a lot this concept Okay in Swift， you pass a lot of function around。

Now let's take a look at some commonly used and helpful functions here。

 today we're going to talk about Swted。The filter， the reduce function， the map。

 flatm and compact compact map。

![](img/92fece0b55ccda6c93be7a700d6849e4_14.png)

Now first thing is sorted function。

![](img/92fece0b55ccda6c93be7a700d6849e4_16.png)

Okay。And。Wheres my file。Nice one。So the playground file is upload to the GiHub repository I believe。

And I should be let me see。Y should be right here。 is named as higher order functions。O。

 you can open that one in the X code。Okay， now let's go back to the top。The first line。

 I just created a song。Well， some array， okay contains lots of different numbers。

 it's a quite simple case here。Now， first， let me show you how to use these sorted thing。 Okay。

 the sorted is a function defined on all collections。What I mean by collection essentially just。

 well， so collection is a protocol。And array。Conforms through the collection protocol。

And you may not know the string also conforms to a collection protocol。

 is' essentially just a collection of characters to form a string。And the sorted is defined on all。

Collections so as Anine suggested， I can just call the sorted on the nus variable。

 which is a collection， which is array， an array converts to collection。可。And I call sorted here。

Okay， you can take a look at the behavior well。 and then the name is。

Pretty clear answer just sorted the array。It returns a sorted array。Now， what if。

I want to achieve something different。So because by default。

 this sorted method actually return an array with increasing order。Okay， so what if I want？You know。

 maybe decreasing odor。Okay， okay， we can take a look at this sorted argument， actually， this one。

 this sorted function， which takes。A function。inside this function。

 you can do some extra logic to define how to order things。You can take a look at the signature。

 like what kind of function。This sort as function takes。

 it's a function which takes two integer and returns a boolean。In this function。

 essentially just you have to be explicit。To Sw， like how are you supposed to compare to different things。

 how you supposed to order different things？And well， it's a trading closure， still we that concept。

 so I can expand this thing to this form。And I can give two names for this two arguments passing into this col。

First， I can going go with like AB okay， in this case， I want to make it a decreasing order。Okay。

 I can see if。The value A is larger than value B。I you will put the A。In the front of the array。 O。

 not， not essentially in the front， just like。Order that scene。First。

 and we can take a look at this thing here。So now， you can see。This thing is。What is the。Anyway。

 but you got the idea right， so now you order things in decreasing order。Yeah。

Let's take a look at the shorthand closure， well， this concept actually is mentioned before。

And you can take a look at this thing。Okay。So essentially， I don't pass all this long。

Function into the sorted function。 Okay， first， I apply true enclo syntax。

 and I'm going use this dollar sign to represent the first and second arguments passed into the this closure。

And essentially this is single behavior as before， and makes things in decreasing order。Okay。

 is that clear or no， anything？Okay。No。Let's also take a look at this， see。

How about you some special functions inserted Again。

 we're going to call the sorted on the numbers on nus。呃。Aray， okay， I'm gonna use by by this time。

I'm going to use this thing。It looks weird， right？Well let's try to run this one。Okay， you can see。

In order it worth things in decreasing order。 And of course， you can do something like。This too。

 okay， and they take things in increasing order。 it might seem a little bit weird。

 but essentially when you look into the document actually in the define standard library。

 you can see this one。This comparison operator essentially is defined as a function name。

And in a standard library， it should be something like that。Okay。So the name of this function is。

The symbol， okay， this an operator and it takes two arguments and do some comparison and return a booleion。

This is some signature defined standard library。And。Yeah， and actually， well， just to mention。

 you can even put the use the emoji as the function in if you know， anyway。

 you can do something like that。I can， I can see print。Hello， anyway。Okay， let me call this one。

And考 face。You take a look at this one。喂。I mean， if you want， you can do this way。

 but we don't recommend， right。Anyway， so the Swies like fully supported the entire version of sorry In environment for Unicode so you can put any Unicode sported text into your code。

It's total valid。All right， now let's take a look at some more complicated situation where you can use this sorted thing。

Okay， first case we're going to see is we can use this sorted thing to separate even and odd numbers。

 Okay， it just sounds special use case。 Okay， Again， we're going to call these sorted on the nus。

We're can use this one。And this time， I'm still gonna call this with a。And the be。And in this case。

 I'm gonna say。If the first one。Mot 2 is 0。I gonna。First all the listing in the front。 in this case。

 if you run this thing， you can see it's kind of separated here。Okay， so the even number goes first。

 then or number follows。Okay， just on。Special use case usually don't do that because well。

 it it's kind of hard to read， okay， hard to reason about that， but you can do that if you want。

 And that there's one thing to mention is in this case。I just use the first value， just use a。

 I then I don't really need this B， okay。And you can mark that as an honest score。Okay。

 essentially means， well， it passed in some arguments， but I don't care。 and I don't use that。

Varable， you can market at least on the score。Okay。Now， it's。Take a look at next one。

So this is kind of more complicated。use case here。So in this case。

And not just separating even an old number。And I also make both like。

Even an old number sorted in a increasing order。Okay， again。

 usually you don't do things like that because it's really hard to reason about your code。 Okay。

 But anyway， so in this sorted function， I say okay if。Well， if both A and B are。Evenva number。Okay。

I'm going to lay out these things based on their value， okay。The smaller one goes first。Okay。

 and what if they both are all number again， small one goes first。 In other case， I'm just going。

Let the even number goes first。Okay， and then you can take a look at this and you can see。

We separate the even number and all number， and they are sorted in a increasing water。Okay。

Now let's take look at this future thing。Okay。This is next function we're gonna talk about。

 next higher order function。 We're gonna talk about。 and it's quite useful。

 And you may I gonna use that a lot of times。 Okay， so filter， as the name suggested， Okay。

 essentially， just filter some， select some special element。 Well， not special element。

 Select some elements based on your specification。 Okay。

 based on your predict predicate provides to the function。 Okay， for example。Again。

 we have the nouns， right？What if I just want extract or even numbers。

 I won't get rid of the all numbers。 Okay， how am I supposed to do that， I can call the filter。

Funing on the nus。 Okay， and you can take a look at this signature。It takes another argument， well。

 another function。Okay， and the function takes the function that future function takes。

Takes the integer and returns a boolean。Okay， it's a predicate to indicate whether you want to include that value or not。

Okay， that's first expand thing， let's say。Value， just gave a name for the variable。 Okay。

 so if the value。Is a even number。 Okay， I'm gonna take that。Let's run this one， you can see。

I extract or even number out。Okay， and filter out or or。All the numbers。

Is that clear how to use the filter？Any question？Okay， good。Now also， well， you can。Use the future。

To no。Lets see， to extract all the， all the elementss that are larger than 20。

 you can do something like that， it retain a boolean。Well。

 one thing I need to mention is actually you can do return like that but the thing is just one single line of statement so you can just get rid of return okay。

There go。Let's take a look at this thing。You can see it returns all the elements that are greater than 20。

Okay。Now， the next thing is we can also use the key pass。In the到 filter function。Okay。First。

 let's take a look at these two things。 I define a newstruct， Okay， just name as data entry。

 and it has two local fields。 First one is the index， which is an integer， and second one is a flag。

 and it's a boolean。Okay， and sorry。And I create an array of data entry， okay。

This time I just put 10。Actually，11 elements into that array。 Okay。

 and when the index is less than 5， are gonna mark the flag as false。

 When its index is larger than or equal to 5。 I'm gonna put the flag as 2。Okay。

 just some data initialization。Okay， now。We have the data entries， which is an array of data entry。

 Okay， So what if I just want to use the because I have we have a flag on each each data entry here。

Okay， it's a， it's a variable named a flag。 So what if I want to filter。

 just select all the data entry that。Which has a flag as true。Okay。

 I can do something like data entries do filter。And this time， use something like。That。

This thing actually you may see seen before when we using the4 each。Okay。

 and you want to provide I D for in the for each uses something called keypa。 And this is keypa。

 Okay， essentially， it means when you loop through the data entries。

Which is array when you look through this array， you take a look at this。

Property inside each elements。 Okay and use that as the predicate。In this case。

 I'm going to extract all the elementss。You can see all the elements that has a flag as true。

 the display is a little bit off。Anyway， so essentially you extract all the。

Elements that has a true flag。

![](img/92fece0b55ccda6c93be7a700d6849e4_18.png)

Now。Let's go back to the slide， where's my slide？Okay， and take a look at how those things actually。



![](img/92fece0b55ccda6c93be7a700d6849e4_20.png)

Work in the future function。系 in the like。Ins some animation。 Okay， so this is a signature。

 We are signature of the future function we are using。 Okay， now we're gonna focus on this。

Argument it takes okay this is a signature of the arguments， this is a type of the arguments。

 I simplify a little bit， I remove the scroll key here。

 essentially it takes something called elementss， it's a gen type here in this case and return to Boolean。

And in our demo， in our example， I define this function， which passed into the filter function。

 something like that。Essential， I say， okay， I want to extract all the even number out。Okay。

Is that clear？All right， now this is a function we want to use to determine whether we want to keep that value or not okay now let's take a look at this example。

 for example， we have eight numbers here okay from one to8。And when we apply the future。

 essentially just loop through the entire collection entire array。

 Okay and apply this practicallycate function， which we passed in again and again。 Okay now first。

You apply this function on number one and theyre trying to apply， well， in this case。

 the value is the one okay。And they trying to see whether it returns this one returns true or false。

In this case， it returns false。So we just move to the next one， which is adamant 2 again。

 you're going to run this one and say， okay， now this one returns2。

So I'm going to grab this thing now you move on to this one and it's false。

 so I just skip and take a look at this four again， it's true， so I'm going to grab this four。Okay。

And yeah， it's kind of repeated the process here。 But you get the idea， right，'s how form this thing。

 okay。

![](img/92fece0b55ccda6c93be7a700d6849e4_22.png)

Now let's go back and look at。Next one is called reduce。Okay， actually。

 before we actually go to the reduce function， let's first talk about one special keyword here。

 it's called in out keyword。Okay， take a look at this two variable。

 I have a variable name as value 1 and another variable name as value 2。

 So what if I want to define some function may called as swap values Okay and pass to sorry。

 two variables into that function and I swap this to function in place。

Which means like when after I call in this function。

 okay and when I again access the value 1 and value 2， I got the swept value。Okay。

So usually you cannot achieve that， because。The value1 and a value to。

 what type of these two variables？Yeah。要。一。Yeah， because they're integers。

 so they got copied every time when it's passed around， okay。

But theres something special called in our keyword。

and then you can explicitly tell the compiler to okay。

Let me actually pass something like reference or something like pointer。Okay。

 now let me actually define this function here。 So I call the function， I name the function。

It's swept values。And this guy takes two things， the value one。And it's an int。And。92。Value to is。

 again， an int。哎。The thing is。In this case， I want them pass by kind of like pointers， okay。

 so I put the in out keyword before the type annotation。Okay。In out key or here。 Okay。

 now I can like， I can spot these two values。 Okay， for example， I keep the value。

Of the value2 first。Im going assign the value 2 value to the value 1。 Okay， and then move the。Can。

Wait， is that right？嗱。Com on。Here we go。Yeah， so that's how you swap this two value by passing。

A copy type， a。Data， by reference， explicitly。Okay， now we can call this。Function as。Sorry。

 with the apprehend us like this。And value to。So this is how you actually call this function。

The calling， after you call these functions， you can again check the value of value 1 and value 2。

You can take a look at these things， and you can see both of water got swept。

Is that clear how to use in sorry， in out keyword。Now， let's take a look at this reducing。

 So let's imagine we have a。We want。Get the sum of all elements in this nu array， okay。So， well。

 obviously， you can do something like that， which is essentially just a for loop。 Okay。

 loop through all the in elements inside this array and add it up， right。No。

 you can take look at the account and well it's pretty simple case， okay？But however。

 we can simplify this process a lot by using reduce。Okay。

Now take a look at the first thing is's called reduce in2。

 we can again call the reduce on all the collections。Okay， we use this one。

And the in2 thing this argument takes is the initial value。

Okay let me actually first put the syntax here。And I'm going to explain all these things。

And let's see partial results。いい？This one。Okay。So essentially。

 this in two thing you passed in is something like the count variable we declared here。 Okay。

 it's an initial value。 You want to add things upon that， okay。Now。

 the second one is another function passed into that。 Okay， inside this function。有个呢。Okay。

 this function actually going to loop through the entire collections。

And they're gonna apply this function again and again。 And each time this argument。

 this next element。Is。Each individual elements when you look through this collection。

 and this partial results is the results from the previous execution of this line。

Okay and actually you need to take a look at this signature here reduce。Into this one。

 take look at this one。This signature， it says the second argument。

 which is essentially the function we pass in。 Okay， and this next， sorry。

 this partial results is in out。第二捕。Okay， so when you operate， when you just。Well， plus， sorry， yeah。

 plus equal this one onto this partial result。 It got modified in place。Okay。Now。

 let's take a look at another。Signature of reduce。Okay， which。With this one。Okay。

 this time we don't have this in2 okay， and you can take a look at this signature again。

 this time it's just a result instead of in out result。Okay。

 now let me put the syntax here first again， and this one going to be the next a。Okay。

 and this time we're going to return something。Since this partial result is not in out value。

 we cannot modify things in place。 Okay， so every time when we execute this thing， they got copyied。

Okay， so we're going explicitly return something well you can put the return keyword here。You want。

And then you got something exactly the same behavior here，Now， let's take a look at。This。



![](img/92fece0b55ccda6c93be7a700d6849e4_24.png)

The slides。Okay， this is the reduce。

![](img/92fece0b55ccda6c93be7a700d6849e4_26.png)

Signature。The signature of the reduced function。 Okay， let's take a look at this。

 focus on this two things。 First is initial results in this case is 0。 Okay。

 we put the zero in our example and the next results， next sort。

 next partial result in which is a function。ThisAnd this is the function we put in， okay。

Let's take a look at the animation here。When you look through this。Collection。

 this array I value is 0。 Okay， and you're gonna apply this function on the。The number one， okay。

 in this case。The partial results is zero， and the next element is1。Take a look at this thing。

 You're going to take this one here， and add this to things up because you specify this operation here。

And results going be one。 Okay， you explicit return。

 you should be there should be some return here here。 Okay， return the value。

Now you move on to the next one。 you can see now it becomes2。Okay，Now it moves to here。 In this case。

 right now， the partial results becomes one。 and the next element is2。 Okay， again， you add them up。

 you got three。 Okay， now you move to the next one。 this time。

 the partial results is three and an next element again is three here。 Okay。

 you add an up one more time。got the idea of that of the whole picture。



![](img/92fece0b55ccda6c93be7a700d6849e4_28.png)

Yeah。Let's take look at the。Next thing， okay， so we' got one minutes left。

We don't have any sound function on the。A array of integer， okay， so let's say we want to define one。

Okay。How are we supposed to do that？She let me see。I think if are running out of time right now。

 we can continue that one next week。Any question you了 so far。Okay， right。All right。

 see you guys next week。

![](img/92fece0b55ccda6c93be7a700d6849e4_30.png)