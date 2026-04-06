# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p04-Lecture-4---枚举闭包与属性观察--BV1SWwkz9Et4_p4-

![](img/14994259d116fcbbedc5ca18afa96d6c_0.png)

O呃。Welcome back let's see。 So the assignment1 is out right now。

 and this time actually we provide a skeleton code for you to start。



![](img/14994259d116fcbbedc5ca18afa96d6c_2.png)

![](img/14994259d116fcbbedc5ca18afa96d6c_3.png)

And once you accept the Simons， let me see。Here you go。

 You can go to this folder and you can find this dot X code project file。

 You can click on that file to open the to open the entire project in your X code。 Okay。

 so all the scan code is provided here and you can follow the prompt and some comments in the code to start your assignment1。

 Okay， and you have one week to do that and both assignment 0 and assignment 1 due let me actually I believe it's next Thursday。

 right。Okay， awesome。And。

![](img/14994259d116fcbbedc5ca18afa96d6c_5.png)

Yeah。Okay。No， let's get started， okay。So today we're gonna talk about closure。

 and we're gonna still continue with the swift type system。 And specifically。

 we're gonna talk about enums or。Inumeration。And we're going to talk about some Sw language feature。

 that one called propertyty Observ。Also we're going to see lots of actually demo live coding thing。

 okay。Now， first thing is the closure。So for the closure。

This this function this calculateal function you still recall right from the last lecture。

 there's some difference here， so in this case in this example I use this Op O as both external and internal name okay by doing that when I call that function when I call the calculate function I have to use the external name here okay。

And this one is the in line function I talked before， okay。Now。

Let's take a look at the this function。 Okay， we're going to focus on this function。

And Swift provides lots of advanced the samet to help you actually simplify your statement or your code。

first thing is the return keyword here。So as I mentioned before。

 when this also applies to the closure。 Okay， so when you have one statement。And only one statement。

 but that statement actually wont return something so you can get rid of the return keyword and。

Implicitly return something okay you don't need to put the return keyword here。

 so first you can get rid of the return okay。Now。Let's。Kind of reformat this code， okay？

They are still the thing thing as before。 Okay， so just have some new lines。 Okay。

 and there's special case called traillling closure。 Okay， it means。When you closure。

 the in line function。Is。The last argument， you're gonna pass into the function。

It' called trailing closure， okay？Now for the tree enclo。There's a。Special syntax。

 you can further simplify your code， so if the closure you passing in is the last argument of the function。

 well， which is true and closure， you can omit the parameter name and extract the closure body out of the parent。

Let's take a look at this one， okay。Now。Let's see the change。So essentially， I get rid of the O P。

 which is the external name I used before in this case if。The last one is a closure。

 which we call trading closure， we can get rid of the label or the external name。

And we can extract the entire closure body out of the function call， okay， just like this？Now。

We can do further。 We can take a further step to。Again， simplify our code by using this symbol。

 start with dollar sign。So how you actually get used So swift automatically assign names like as like dollar sign with 0 sign $1 sign2。

 two parameters that pass into a closure。 So in this case。

 the dollar sign0 essentially means the a right and dollar sign。With1 essentially means the B here。

 okay。And well， when you see this kind of form， the function above。

 you have to first define the name of your parameter， right？But in this case， for the below one。

 you already have a name actually， the s automatically generate this name for you so you can just use them okay。

That's how you actually to simplify your closure。Now take a look at the environment capture feature from the closure。



![](img/14994259d116fcbbedc5ca18afa96d6c_7.png)

No， I already have a。S code playground here。So is that visible toothpas？なんです。Oh， yeah。Yeah。

 I can switch to the。Wmo。Actuallyly， I forgot about that in seconds。



![](img/14994259d116fcbbedc5ca18afa96d6c_9.png)

There you go， He，Okay。Take a look at this code block so first I have a。Variable。

 mut variable called value， right， I just give an initial initial name。

And this time I define a function， okay， this function well named as add and takes the first argument it takes is a number and it's an integer。

 okay。And the second one is again is another function and this function takes an integer and returns nothing Okay。

 you have seen this type before right since from last lecture。And inside this。Add function body。

 I call their O P function and pass the number。 I just， well， I pass the number into that function。

 okay。And by calling that function， I can do something like this。Okay。So， I say， at 10。

And this one is the simplified version of the trail enclosure you see before and this time。

I'm going to use this number。Well， well， in this context。

 this number actually is the 10 you just pass in， right？Is it actually clear for you guys？All right。

Then you add the number to the value。In this case， you actually capture the environment value or environment object and variables in this case this。

This value from the environment is captured inside this closure。

And when you actually print this value， you can see now the value is 10 because the value is well from the environment and change and reflect the change and reflect into the environment value。

 which is this variable。And actually， you have seen the closure thing a lot of time so far。 Now。

 let's go back to our。Exco。So all these things you can see here， for example。

 like the all this content content inside the。Body of Et， theyre actually a closure。

they pass into the constructor of ashtec。Yeah， let me see。 Yeah， that's how closure works。

 And you can see all the button here， for example， last time we define some behavior when you click on the change color button right and now this function inside this function body is a closure and also it capture the environment where you can see I use the group label color here okay and this group label color doesn't exist in this local scope instead you actually declared and used。

In the scope of this entire struct， this one here。And when we say self dot group label color。

The Sw compiler going to capture that thing and throw that into the heap。 Okay。

 that's how you actually move the global thing around。



![](img/14994259d116fcbbedc5ca18afa96d6c_11.png)

Now， let's go to the next topic。

![](img/14994259d116fcbbedc5ca18afa96d6c_13.png)

Oh， is there any question about like the closure thing or anything？Okay， okay。Now。

 let's get into the。一两。So the enang is a data structure for presenting something that has only discreted states。

 so for example， take a look at these coexle here So the en again starts with the enang as a keyword to declare en okay and the name is flight status okay and inside this body inside these cur brackets we can see there's a four cases okay the case again is a keyword is used to decline the different states or different yeah different states or different cases inside this enum So for example you can have the case one is well the flight got canceled okay or you can see the flight got delayed or already took of or it's on schedule still okay。

And the the inner， the way how you declare inner is pretty。Simple， you can just say。

Flight states do canceled。It stands for a discrete state。 Okay In this case， it stands for cancel。

 okay。And you can see the type of this current status is flight status， that's the we declared。Okay。

 and the enum is just like astruct。 it's a value type。

So still remember what kind of v type actually does？So he passed or assigned by copy。Okay。Now。

Let's take a look at like we can utilize type inference from the Sw to simplify over typing， okay。

For example， we can just say fly status doc canceled and in this case the compiler can like it's small enough to infer the current status variable is already a fly status type or you can put that type annotation to the left and get rid of the fly status on the left okay。

YeahLet's take a look at the switch statement。 So have you like heard of this thing before。

 the switch， right， Yeah I believe it's also in the C plus plus right， so。Yeah。

 it's basically the pretty similar case here， so you can switch on the current status and use different cases。

 so in this case it's canceled state right so we can get into this first case block and print the cancel。

But theres some。Difference between the switch in other language。 So in Sw。

 the switch doesn't automatically fall through。So essentially。

 the compiler automatically generates the break statement after each by at the end of each case。

So if it got matched with this one， okay， and we have the canceled printed out， this time。

 just jump out of this switch statement。O， you won't fall through。And again。

 we can utilize the type of inference here so there's lots of typing before right and if you switch on a current status the compile already know it's a type of flight status so you don't have to pull all this you know redundant flight status thing before you can just say do cancel or dot delayed or do on schedule so on。

Now有。Let me see。 Yeah， so one key thing is the switch statement in doesn't fall through automatically okay but you can do that if you want。

 sometimes you may want that behavior。There's a key will called full through， I believe。

 and that kind of material is。On this week's optional materials， and you can look at that。

And another thing is the default keyword。The swift， actually。Have to ask you to。

Implement all the different cases。For a enum or you know。

 just have you have to be explicit about all the cases。 Okay。

 but what if like maybe you want to switch on the integer right。

 so you cannot list all the different types or different states， you got one called default。 Okay。

 so if all this case above doesn't get a match。Then you're call going to go to this default one and do some well。

Colding like do some like do something if you want， okay。We can print something。And。

Next thing is associate data。This thing is pretty unique in Swift， okay。So like。For example。

 if like your status for the flight status is going to say like cancel right you may want to carry some information。

 for example， you want to carry a string， like tell people like if your flag are canceled。

 So what kind of reason right？And the in Sw can have that data， and we call that associated data。

And the syntax is looked like this。So this is a declaration of AA with associated data in this case。

 I say， so when the case be the canceled， I can have a variable named reason。

 and the type of that variable is stream okay。And maybe I can say when the case is delayed。

 I can have a estimate delayed time， and for the simplicity I'm going to go with the integer here。

And you can mix associate data with age。Vanilla State， for example。

 can also have a on schedule case here， which doesn't have any associated data。And for the as data。

 you can have basically just like random or you know the regular variable。

 you can have any type in that， okay。Let's see。Okay， there's one more thing。 actually。

 you can even omit the name of the social data。 You don't have to put the name here。 for example。

 if the case is canceled， okay， as a reason and it's a screen type。

 You don't have to put the name here。 You can just say。

Just get rid of the reason and the call and just say stream， it's also valid syntax， okay？Now。

 take a look at how to actually put the As data when you declare the Enum。The syntax looks like this。

 okay so when I declare a fly status with the cancel state。I can put a string， okay， into this。

Variable， this reason， just kind of like a constructor will function call， something like that。

It's pretty similar well from the syntax。I see maybe aircraft issues。And for other states。

 for other case that doesn't have a social data， you can write the synt just as before。

 just on schedule， okay。Now。How to use switch the and to extract the associate data out。

because you already put the social data into the enn and you want to use that data right so I can use a switch again。

 use a switch statement on the current status variable and in this case I say if it's got cancelled a pullette reason here。

In this case， if this case got matched。The compiler will swift， going to put that string。

 the aircraft issues， put that string。To this one， to a reason。Okay， and inside this code block。

 you can use this reason。This variable， in this case。

 it's going to be canceled and reason aircraft issues， okay？

Now there's some additional notes because while you already see that before。

 it's a stream interpolation， just kind of recap。ペ？No。No， you don't it's not required。 So yeah。

 it reason can be are Yeah exactly。 So you don't have to have the reason here。 So question is。

 so can I have another name in this block， like can I actually say， let where， you know。

 my reason or whatever， it's totally valid， okay。So when the compile see these things， it just gonna。

Match the actually match the， I guess its match the。The location of the variable。

 That's why you don't have to put a name when you， let me see， when you。Well。

 when you declare this thing， you can just get rid of the name， that's why。So in this case。

 this was just going to put that thing into that one， okay？So the name doesn't really matter。

 actually。Now let's take a look at another thing， which can be pretty handy sometimes。

 so maybe you want to loop through all the cases inside a Yam。And it's really easy to do。 so again。

 there's a protocol， okay， that's protocol called case iterable。And。

If you want to eaterate all the cases inside Yang， you can just， you know， write this syntax again。

 theres a Yang named the grid and conforms to case iterable。 And by doing so， you can have a free。

 actually property is named as all cases。 as long as you conform to this case iterable for Yan。

You have a free， all cases variable here。And you will generate an iterator and you can use full loop to iterate all the cases here。

Okay。Again， we will get to the Port next week， okay。Now， let's talk about property Observ。

So the deadline is from the Apple's official documents。

 it says property observers observe and respond。To change in a property's value。Okay。

 so you will get triggered whenever you assign a value to a variable。

 and the property observer are called every time。A property value is set。

 So even if you have the same value assigned to， like， for example。

 if you have variable name like value， okay， and they got0。 okay。

 if you assign a0 to this variable again。Property observer will also be triggered。 Okay。

 and there are two major property observers in the Swif。 First is well set。

 and the second is this set and。Both two are keywords in Swift。Okay。

 let's take a look at how you actually use these things。So in this case， take a look at the left one。

 it's well set。So you can。So first you have the variable， right。

 just war number and assign the five to that as the initial value。🤧。And of that variable。

 you can have a kind of like function body， so the synS is kind of like similar to the computer variable you see before。

 right？So， inside this。Curry brackets， you have this thing， this is keyword， you said well set。

And again， you have another function body car in this function， you can have some logic。

You can have some you know conditional checking in to do something special。 for example。

 like if the number， the number is greater than five， I'm going to do something。

And the new value here， this variable is special。So when you use well set。

Essentially means when I change the number， for example， I say number equals like oh。

 actually it's a signine symbol， like maybe six in this case。The well set will first be triggered。

Before the assignment actually actually happened。 Okay， so before the number actually changed to 6。

You will go into this code block and see。The new value stands for the value you're gonna to assign to this value in this case it's going to be six and' going to check whether six actually is greater than five and do something okay the new value is provided by the Sw compiler automatically and you don't have to declare declare this thing its here。

And for the disset。It's again， it's pretty similar， just the difference is keyword and the behavior。

 so this happens after the assignments actually happen， okay。

So when you actually assign the value to a variable， the first thing where trigger is well set。

 then assignments happen， then they set， okay？🤧。Now。

 let's take a look like because as I mentioned before。

 the new value is pretty special provided by the compiler。 Okay， automatically， and sometimes。

 well you may want some like meaningful name for the variable。

 you can do that and you can provide a name here and the compiler gonna assign the。

New value to this variable okay then inside this code lock you can use this name to do some you know conditional checking or what kind of thing you want。

That's property observer。He basically observed the change of a property，Now， that's。What？这个是。で。

You don't need to define your own variable name because if you want to a local variable， Yeah。

 you can just define your local variable inside this Cola， right， and well。

 you don't have the special special special variable name new value。 because when did that happen。

 you can just use the number。You can just use the variable because the sun already happened。 Okay。

 it got changed。Awesome。😊，Now let's take a look at the actually demo， Okay。

 so today we're going to write astruct okay to represent our reminder group structure。

And we're going to show you how to actually use the mutating keyword inside your function。

 and then we're going to use another special thing called for each to display a array of UI elements so for each is quite similar to the for loop in the Sw。

The difference is it used。On the views， okay。Now we're also going to talk about how to actually define your own color。

In the SS folder and like how to actually call that or use your customized color in your Sw code and how to use extensions。

 okay extensions is like that thing is really powerful in Swift and can do lots of things。Okay。

 now then last thing is， if we have time， we're going to go over the view modifier again。

 like how you actually define your own view modifier okay？



![](img/14994259d116fcbbedc5ca18afa96d6c_15.png)

![](img/14994259d116fcbbedc5ca18afa96d6c_16.png)

Let's go back to the code。See， theresa， okay， here you go。Now， okay。

 so first thing we're going to do is define our ownstruct， okay。

 nextstruct going to represent our a list of reminder， or like we call remind group， okay。

In this case， first， I'm going to create a new file。 It's a Sw file。 Okay， go to this one。Again。

 new file， this time we're going to select this one its a Sw file， okay we call next。Oh。

 maybe I don't give a name， maybe reminder。嗯。Here we go。

 so this is an empty template that's so created for us。O， now。That's actually right thisstruct。

 So again， it starts with the keyword struck。 Okay， then give a name。A reminder， group， okay， and。

We have， let's see， so we want to represent our reminder group inside this chart。

So let's actually take a look at our view we just defined before。

Like what kind of property we want to have inside a reminder group？Now before we actually do that。

 let me show you another trick in S code， so there's a button here。It's the editor on the right were。

On the left sometimes so you can click on this。 You can see you have a like you have two panels side by side。

 Okay， that's how you put things side by side in in X code。 Okay， now go to this panel。

 I'm gonna switch to the。The reminder group here let me actually。Reorganize this thing。There you go。

 We can also minimize this preview thing。 we don't need this one。

 so let's say what kind of property or what kind of thing we need。 first thing is the name right。

So we can see from the left， we have a group name， so we can put that name into our reminder group。

So maybe we can say。See， we can see。Nam。Okay， and we can give a。Deal value， maybe say on name group。

Any reminder。Gop， all。And the next thing is we're going to store a list of reminders here， okay。

Now let's declare a list or array， okay。It's called as reminders。And the type。

 this time I'm gonna use this one， iss called U U I D。Okay。

So we are not going to actually store any reminder inside this array instead we can use a thing called UU ID and UUID essentially is a universally unique identifier。

 okay so it's kind of like a unique integer， but it's just more complicated okay。

Now we get this array and later we're going to use this UU ID to find the exact reminder we're going to use。

Now the next thing is maybe we want a label color here， because you we use this label color， okay？

Now this is just go with a label color。And the type is color。 And we can go with I default4。

 We can go with blue， okay。And the compiler actually gonna give some warning。 Okay。

 so it says can find type color in the scope because color is actually a new thing Sw like when the Swif UI got introduced into the else world。

 it defined in the Sw UI package。 So if you want to use that， you have to。Import with U I。

 in this case， okay。That's how you silence warning。Now。Let's define a。Initializer for our struct。

 So maybe we want to initialize thisstruct with a predefined name。

So let's say starts with in keyword， okay？And this time， Im gonna go with the name。Okay。

 so for the initializer。All the， the rules， or the policy regarding the parameters are exactly the thing as other functions as just regular normal functions。

 Okay， so in this case， I essentially say I'm gonna use the name as both external and internal name for the initializer。

 okay。Now， let's define this like this， okay。So the compiler again going to give some warning to us because well let's actually read the thing out。

 so it says can assign to value because name is a lack constant， So what's going on here。

So little name here actually。It's exactly the same name as you pass in， but you also have a name。

Like in the scope of reminder group struck right so the compile gets like confused about like what kind of name you actually want to use so in this case you have to be explicit let go with self which we already see last time。

So in this case， the comp， okay， youre do this， you're going to refer this name to this one。

 and this name comes from this one。O。And there's another thing I actually show you。

The compiler actually throw the warning into another thing。 So it says the name is a lot constant。

 Okay， this is quite important in swift， so。Every argument。

 every parameters that pass into a function of swift in the swift is a let constant。

So in this case you cannot just change the name。 So like in different language， maybe like in Python。

 you can just change the name， like say name， you assign another value to the name to the parameter right pass in the parameter pass in。

 but in the Sw， you cannot do that because the name。

 all the arguments pass into a function is a constant okay。Now， let's put the self between sorry。

 in front of the name， okay。Now， let's actually define the field functions。

 So first function I can define is maybe。People want to change the name。 Okay， I go with change name。

Okay， oh， one thing to mention is。TheFor the function or for the variable。

 the naming convention is docal case in Swif， okay。And I can say change name to name。And the name is。

Sure。Is that clear to you guys like my essay two as external arguments and name as an internal name。

 okay？So in this case， I'm gonna change the self name again。

 that's we have to put the self here because we have the same name for like different variable in this context。

 Okay， but again， the compiler is not like happy with with us。 Okay。

 so the self it says self is immutable。Let's curse。 Wellow， this。 well， again， this is really。

 really important thing in the， in thestruct。Everystruct is immutable， okay。

 so you have to do some fancy trick here， so you have to put the keyword say mutating。Okay。Now。

 let's maybe define another function。 Maybe I say change label color。2。Color。Again。

 the type is color。And I can see just self when label color equals new color。 Okay， again。

 we're gonna put the mutating。方形。That's how we define the functions。 Well， in this case。

 it's a mutating function， which actually change some property inside ourstruct。 Okay。

 That's how we define thestruct。So maybe you want to do something just like。B function say hell。

 okay， you mean just simple function here。Where you don't really change anything inside this structure。

 You can just say like print hello。 In this case， you don't have to put the mutating keyword， Okay。

 just。Dve the regular function as the clause， okay？Now， let's see。

 we already have a working reminder group here。Okay。Can you put the mutating in front of thestruct？

话一所咗下条。Wice。You mean put the muttating keyword like at the lying 11 right。Now。

s so from the syntax it's not allowed。And from the like mechanic and how the mu actually work behind the scene。

 it's also。It's different。 like so when you put the mutating keyword， So the strap is immutable。

 right， that's clear。 And when you put the mutating keyword before it function。

And when some color actually call that function。 So the compiler during during the compilation time。

 you're gonna do some trick。 Actually， you're gonna create a newstruct， right。

 because the structure is immutable。 You cannot actually change anything。

 You're gonna create a newstruct。Right， and now you have two struggle。 first one is the old one。

 you haven't changed the name and the new one actually have a new name。

 you just assign to that right and you will this swap this to memory location。Okay。

 that's how the mutin actually work。You still cannot change the。Internal property inside Str。Okay。

 it's immutable。 That's why you have to put the mutating keyword before a function where you want to change some internal structure because you are let compiler to do some special things。

Can you風て。No， you can not。Yeah， you cannot。 Well， that's depends on the design， I believe。

 So the Sw team actually decide to decide to go with this， this kind of design thing。Yeah。

 you cannot from a synthetic level， you cannot。Okay， now we have a remind group。 Okay。

 now we actually want to use this remind group we just created inside of group Car view。

First thing is we don't need these to thing。 we can just comment this out。Now， again。

 I need to have a。Well， actually， let me show you first。 So let's have a bar， which is a variable。

 And we say remind group to represent our group。To represent our remind group， okay？

Now we can give a default value if we want， but let's see。嗯。Maybe， maybe again。And。Reminder。

Here we go。And this time， actually， I want to define a constructor for our view。

 define the initializer for our view。 Okay， so you can do that。Cause it's just astruct， right。

 So you can again with the syntax like in it。 I can see maybe start with name。In this case， I gonna。

You see， I'm gonna create a new reminder group here with the name。's not。With the name just passing。

 okay。In this case， actually compileary is not going to actually happy with us again。

You can see you assign a new thing to this one， right， And in the swift U I view。

 you have to put the a state before， right， because you want to change an internal thing。 That's。

 well， that's kind of mutating keyword you you asked before。 Like。

 can we actually put the muting keyword。Before the variable name， you cannot in the vanillastruct。

 but you have this special at state in the in the view。

 if astruct is conforms to view and in the view， you can put the S state。

 it's kind of like a mutating thing。In front of the variable name。

 But the a state actually have some more feature or more functionality in this case。

It's quite complicated behind the thing。But yeah， it's kind of like rotating。

Now there's a few other things， let's take a look at what kind of warning our compiler gives to us。

 okay， the first thing is。Cannot find the group label color in scope。 Well， it well。

 it's obvious because we don't have that one right now， right？And we can do something like。

Let me see。 maybe we can say reminder group the label color。 Okay， this is total valid。

 and usually you want to do that。 Okay， but let me show you another trick to do this more actually it's not more efficiently。

 but when you want to repeatedly use this thing。 you can't get get a little bit vers because you have to put all this long name again and again right So we can this time we can utilize the computer variable in this context for example。

 I declare a， maybe just say label color。 Okay， a type is a color。 okay。

 still remember the syntax for the computer variable。And in this case。

 I'm gonna say return the reminder group dot label color。 okay， and again。

 you can just get rid of this return because it one line code okay and it returns okay。

Now I can just put the label color here， okay？So in your code。

 when things got a little bit complicated and you have to use this thing。Like again and again。

 you can utilize the computer variable to save you some time， okay。Now。

 we can actually do the same thing。 This thing Its called group name。 Okay， this time we have。

Group name and tap string。 And it comes from reminder group do name。Okay。Now。

 let's take a look at the compiler。So it's still not happy with us。Okay， let's take a look here。Okay。

 so。In this case， it says self do group label color。Well， let me actually open up the。The arrow。

So in this case we cannot directly change the label color here。

 but we already have defined function here let's take a look at this。

 we have a mutating function okay name as change label color。So let's first comment this out。

Let's see。So the reminder group， the change label color Q， okay。And we put this expression。

 the ternary。Expression here。我。check。嗯。Has no member group label color because we just change the name。

 right。Here we go。Let's how I do this and again， let's fix the warning in one by one。

Let's take a look at this thing， Okay， so there are lots of。Arl say missing arguments for， you know。

 well， lots of things。 Why is that， you still remember like。Early。

 I mentioned when you don't have a initializer， explicitly define yourstruct work class。

 you get some free initializer， right？But。As long as you define your own initializer。

 that free one goes away。 Okay， But what if like， you know， in this case。

 I still want a initializer that initialize nothing case why it's more convenient。Okay I can do that。

Oneline is in there take nothing and do nothing。Okay， just a trick to silence the compiler， okay。

In this case， I have two work to yeah， this tool view actually is working right now。

But for this thing， you know， sometimes I want to define the group label color。

 if you want to make this work， you actually have to go back again。

 define some more initializer which you take these arguments because the free one goes away okay。

 but in this in today we're gonna just comment this off。No， and that's。Try to compile again。

 see any warning here。 Okay， there we go。Now when you we just closed the preview before。

 so you can just pull this preview out again but click on this icon。And you've got chemists。

 the canvas is the preview we have okay。Now we can go back check again。

 maybe I're going to get rid of this one too。And take a look at that。

The like functionality what kind of feature we have before still works， okay。

That's how we use our group。Use ourstruct， Def your ownstruct and use your ownstruct in the swift U I。

 okay。Now， next topic is how't you actually add some customized color in our project。

 in our Xco project？Now， from the first lecture， please was second lecture。

 I mentioned there's one folder called assets， well， whatever。 Well， essentially， this thing is。

Deign for contain some well。You know， art resource or elements for your app to use Okay。

 in this case， we're going to declare our own or our own color in this folder。 Okay。

 now you can see there's a add button here click on this。You can see there's lots of thing， right。

 Today， we're gonna go with color set。 Okay， click on the color set。 and actually。

 we're gonna give a name。 Let's check what kind of name I give before。 Okay， the name is card。

Background color。So here we go。 Now you can see the X code actually generate two different colors。

 Okay， the first thing is called any appearance。 So it means by default。

 we're gonna go with that one。 Okay， and if the user setting is dark， we're gonna go this one。 Okay。

 now how to actually modify this color。 This time we're gonna use the property panel。

 we mention it during the first lecture here。Okay， click on this。

 You can see the property pen actually pops up and you can add lots of different things here。 Okay。

 in this case， I select on dark Okay， and the content。 actually， let me see what kind of color used。

Yeah， for the content， actually， we have a lots of different choice you can。Cheers， okay。

And this today we're going to use this one and the input method Im going to go with hexademal value because I already have one。

So I'm going to go with 1 c1 c1 E， now this is the dark appearance， okay？No。

Let me go back to our view here。Where is that， Okay， here we go。I mean to myist thing。

Now I want to use this color， our background of our card。

 okay we are using this grid with special customized opity before。

 but this time we can use our own color okay， I go with color。

And there's a special construct or a special initializer which takes a string。

 and this string is just the name we defined before okay。That's how you actually put this thing here。

Take a look at the preview and see it's， it's white， okay， because we defined before。

Let me take a look and we define before by default， for any appearance， we go with white。Okay。

 that's how you use your customized color。 Okay， so since we are running out of time。

 So we just stop right here。Any question？Anything。Awesome， oh， by the way。

 there's one more thing that might important to your homework。Yeah， this one。

 so take a look at this structure I define， so it's students with a grade and name okay。

 and there's an initializer to initialize your name okay。And I declare array。 Okay。

 you can check the type with guys。 So it's array of students。 Okay， and in this case， for example。

 I print the first element of。can't get rid of this。 First element of this array。 I got a this one。

 Okay with the。With grade and name。 So what if you want to change。

The name and is like change the maybe the grade for one of the elements。 Maybe I want do。

 I want to do something like this。Do you guys think this one actually work or not？Why is that。

 if you think actually it's working why， why is that otherwise？なし。

It's not because of that because again。 well， yeah， well， the drug is not is immutable by default。

 but compiler can infer you want to do some special thing here。 So it's not because of that。

But there's a one like， there's another important thing in thestruct isstruct is value type。Right？

And take a look at what do we just？Did here， okay。You got a sign。

RightI use the index based for loop to loop through all the students here okay and access the student。

By using the index。Okay， and assign to new variable。In this case， they're actually two different。

Variable in the memory。 Okay， so when you change the grade on this one， it's just a new copy。

 You don't。 You didn't change anything inside this。Th inside this array。 Okay。

 so maybe you can check this one。 You can see its still the thing， okay。Okay。

 do you know how to actually fix that。嗯，Yeah， exactly。 So youre actually。

 you're gonna do kind of similar thing in your homework。Yeah， that's for today。

 And some question here。Okay， yeah。I think。Oh， and one more thing is， so in the homework。

 the skeleton code I provide you， it contains something I haven't covered yet。

 So it's about extension。 And I was supposed to do that today， but。

Maybe I can record an additional video， maybe。Or if you guys want。

 maybe I can do that on next Thursday。Sorry， on next Tuesday。What do you guys think。

 So I can' do record additional media or know， do next week。What you guys prefer？Okay， next week。

 yep， awesome。

![](img/14994259d116fcbbedc5ca18afa96d6c_18.png)

。