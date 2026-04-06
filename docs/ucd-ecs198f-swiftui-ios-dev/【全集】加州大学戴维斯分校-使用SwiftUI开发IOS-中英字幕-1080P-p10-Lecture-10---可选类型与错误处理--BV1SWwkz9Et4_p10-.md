# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p10-Lecture-10---可选类型与错误处理--BV1SWwkz9Et4_p10-

![](img/97740424ac83b0753f87849e27c8cb6b_0.png)

ok 啊。Okay， let's start。🤧嗯。So first， let's。Pick up from where we left last time okay。

 so we were talking about the structural identity， which is kind of implicit identity okay and take a look at this one。

 this code。Which is again， is a computer variable， and it returns。Some view。 Okay。

 so do you think is there any issue here， So whether they're actually going to compile or not。Okay。

 so what's the problem here？If there's an， yep。Just go ahead。た。えメじゃ。Yeah， so when yeah， exactly。

 when the compile actually trying to infer the type of to replace the sound view here。

 you look at you can look inside your code block。 Okay。

 and you say two different things based on different conditions。

 So first is like it' a concrete type is a text。 And the next thing is image。

 Okay so it can actually infer the right type for the this one。 Okay， and there are some solutions。

 So one of solutions I provide before， which is in lecture4 point2。

 I believe and you might already use that in your assignment。Which is the view builder。 Okay。

 so take a look at this thing。 So， well， you may are familiar with that。

 Just apply with the a symbol and say view builder。 Okay， it kind of。Silence of warning。 Okay。

 and the view builder， this thing at view builder is actually something called function builder。

 Okay， just one other function builder that Apple defines for you。 Okay， and you can， of course。

 you can also create your own function builder。😊，But if we have time， we will talk about that later。

And。Well， so what actually happened behind the scene。 So when you apply a function builder here。

 Okay， essentially just。Take your， take the body of your function and do some like preprocess， okay。

No， let's take a look at this thing。So when you apply viewbuder here。

You can actually compile into a another data structure， which call something like。Well on the score。

 conditional content。 Okay， so that's another data structure defining standard library。 Okay。

 and it basically looks like a tree structure。Okay， and it cant form or like organize the the。

 the internal structure of this data structure based on your if statement。 Okay。

 so if you got like more if statement， like you say if， if else or else， actually。

 you cannot contain three generic type here。 Okay， so this is two generic type。

 the first one is text and second one is image。 Okay， now let's think about like why we。

Call there as why we call this。Like， like how the Sw actually。

 Swif you actually see the different identity。For different views in this case。 Okay。

 now let's take a look at this thing。As I mentioned before。

 the sound view gonna be replaced by another structure called conditional content， okay。Now。

 for the conditional content， so when。The statement is true。 Okay， it will show the text。

And inside this conditional content， youre gonna assign the I D for the text。 Okay。

 and for the image will， well， if the。If， if the condition is false， okay。

 you' gonna show the image and also you have a unique identifier。 Okay， assign to the image。Now。

There are actually some other ways to fix fix this。Well， fix try try to silence the compiler。

 There's other ways。 So one thing you can try is called type eraser。 Okay， so one， like one。

 one famous type eraser here is something called any view。Okay。

 essentially just a wrapper class to wrap a view。 Okay， why we call that asty user。

 because when you wrap something inside， there's any view。It type just becomes any you。 Okay。

 It doesn't contain。 It doesn't contain any additional information about its concrete type inside that。

 Okay， just any you。Kind of erase the type of its。Well， it is a type for the value， it wraps around。

Now， you can do something like that without using the view builder。 Okay。

 you can explicit you have to explicit to say return keyword here。

 if you don't use view builder Okay， and you have to put the any to wrap both text and image in this case。

 the type of two different branches in this if statement is gonna like well， they both any view。

 Okay， so in this case。The sun view will not be replaced。By a type called any during the compilation。

O。Now。So what's the problem here？Can you think of any problem here？By using thetyid eraor here。

 by using the an here。So its again， it's about structural。Okay， so if you use the view builder。 Okay。

 it kind of for like form a class， which called a conditional content。

 And it contains lots of information about the details。 Okay。

 and it has the identity for each child view inside this conditional content。 Okay。

 so through you are gonna have lots of information to process。 In this case。

 it can do lots of optimization。 Okay， behind the thing。And when you do some。

 when you apply a type eraser in this case。Sly， you are actually， it still work。 Okay。

 but you have lots of have some trouble to do the optimization and。Well， it kind of。It's。

 it's kind of related to performance issue。 Okay， so whenever it's possible。

 just use the view builder， okay。Try to avoid this thing。 Try to avoid type eraser。Now。

Let's talk about nothing。 It's about stable or unstable identities， okay。



![](img/97740424ac83b0753f87849e27c8cb6b_2.png)

Sos actually take a look at the code here。So this file called stable on or unstable I or Swt， okay。

Now。First。We define a well kind of model。 Okay， it's named a stable I D De。 Okay。

 and it conform conforms to identifiable in this case。And it has a。It has a property。

 which is named as nu。 Okay， it's an integer。 Okay， and like to conform to the identifiable。

 we create a new thing。 We create an idea。 Okay， and this is。Computer variable and return the UU ID。

O。Every time it returnss a new I D。 is that clear for you guys。Because it's computer variable。

 When you access this one， you just create a new instance of U ID。 Okay gets the new U ID， okay。Now。

 well， this structure is kind of quite simple here。 Now， take a look at this thing。

 This is our view model。 Okay， in this view model。We declare a。An array of this struck this model。

 Okay， and we marked that as published because we're gonna use that later。 Okay。

 and we have two function here。 So first thing is， first function is low data。Essential。

 we just remove all， remove all the thing inside this array， okay， and just。

Like append five items into that。 Okay， and for each。Stable I D demostruct， for each instance。

 you created with a different。Noumb variable， so from0 to4。And another function is。Called add one。

 It is essentially just add one additional。The the model to the array。 Okay。

 and were gonna increase the number is one by one。 Okay， so when we just when we add。

 when we call the add one。If like， let's assume we already have five items。

5 elements inside this my structures array。 Okay， so when we call the add one， we just add another。

Elements with the number as 6 and 7 and 8， okay。Now， let's take a look at this this。Our view。Okay。

Right here， we declare。A state object。 okay， and we're going to use the view view mode that we just define。

And in the and in this body。We use this in。 It's a new thing to you。 It's called list。

 It's kind of like for each， Okay， but I kind of apply some additional。Effects like， wellow。

 you can go to your iPhone settings page。 You can see all all this nice thing layout。 very list。Okay。

 and well， the the usage of this thing， this list is kind of similar to the。2 the for each。 Okay。

 passing a data in this case is an array。 Okay， an array contains lots of different elements。

And this one is refers to the individual elements inside this array。

Actually what's going on with my preview。Anyway。Anyway， let's first take a look at this。

 The next thing is we apply animation here。 Okay， we say if the。Aray， these mystruct， mystructs。

 this array。 Well， guess unchanged change。 like maybe you add additional elements into that or remove one。

 Okay， it got animated。 Okay， it's implicit animation here。 Okay。

 and we have a button here to just call add one， okay。And。This one， this un appear。

 We talked about that。 maybe last time。 Yeah， is， is's kind of when the view appear on the screen。

 Okay， the swift gonna execute the function， the codes inside this block。 Okay。

 so when the view appear I appear， okay， we're gonna call the low data。 then just create four。

 four elements inside this array， okay。Actually， we need a preview here， I know。G me下げ。And see。

But like intuitively， we got the figureview here。All right。Take a look at this thing。 Okay， so we。

 we have the button， which kind of reload data。 Its not right one。 You should be add one more data。

 okay。And data， anyway。So you can pay attention to the animation here。 Okay。

 you can see something weird happen。Is that visible to you guys？All right。

So just think about like one reason， like why would that happen？In this case。Anyone。

So I'm gonna show you one more time。 You can see。Well swiftt UX。Well， have some trouble you know。

 to figure out like what kind of animation you want to apply，就个 like the ID。Change。

Coorspondent numbers they get reached up。Yes， exactly。 So in this case， just go to top of this code。

 We can see。How we define this I D， okay。Each time when access is I D creates a new instance of your I D。

 Okay， so each time we you refresh the data， not just refresh data。I mean。

 you add one because it's just called the new I D。 Okay， and just generate the new I D。

 which is totally different than before。 Okay， so in this case。

 you are gonna have some trouble to in like to trying to infer what kind of animation you want to apply cause well。

All the view has a like total different Is in this time， this time。 Okay， so it has to trouble to。

 you know， to the proper animation。So this ID。Wellow。Called unstable I D。 because well it's unstable。

So in this case， we can just do something Well， really simple to fix this thing to apply a。

To apply a stable I。 Well， we already have a number。 And we know when we initialize this thing。

 the number is uniquely identified。 Okay， so we can just return， use this。Use this now。Okay。

And you guys me know。Just realize that the I D can be anything， actually， Okay， not really anything。

 but。As long as something can be used to as some kind of identifier。 Okay， it's valid。Okay。

What's going on now， let's go back to the preview， not right now。When we access the I。

 we just use the nu， the local variable define inside thestruct。 Okay， use the。The nuun and the nuun。

 when the structure is initialized， when you create instance。 Okay， it's stable。 Okay。

 it's  one or two3。 Okay， now let's take a look at this thing。 When we add the data。

 it can see the animation， you know， just it's fixed。Okay， now this case。

 we usually call that as stable I D， okay mean。In the real life， when you actually develop some app。

 you don't just do something like that。 Well， it's， it's kind of stupid here。

 Usually refers to some I D， maybe store in your database。 Okay， some unique identifier。

 which is stable in your database。 and you're gonna use that I D。Okay， which is kind of more。

It's a better choice。 Okay， just trying to avoid the unstable I。



![](img/97740424ac83b0753f87849e27c8cb6b_4.png)

Okay， because you will have some trouble with animation。No， let's go back to today's topic。 Okay。

 so today we're gonna talk about optionals and error handling。So first thing is， well。

 just let me throw some concepts first， it can be， It can be a little bit confusing right now。

 but it's okay， so。Well there， theres something called optional。

 And where we need something called optional。So optional， well。

 it it's a kind of official definition。On the Apple's official document。

 it says a type that represents either arup value or new the absence of a value。 Okay， anyway。

 let's go to the next one， so。To have a optional， basically， we have a way to express uncertainty。

 Okay， so which means the source we receive the variable value is not guaranteed to be credible。

 Maybe some case the value we get is kind of well， you may see maybe in Python is called now。 Okay。

 in C plus plus you may call this no pointer。 Okay。

 because well sometimes we want to express a situation that the data doesn't actually exist。Okay。

So that kind of data， we need to check the data before we actually use that。

 because you might just contain nothing。 if you guys， well， in C plus plus， if you got a no pointer。

 you just， you cannot use that， right。You have to do some additional error checking。

And optional is kind of a better choice over the no pointer in the C++ and none well in the Python。

All right。So you already see lots of optional。In your assignments， I believe。So for example。

 here you may already apply several times to using the do frame viewmodifier， okay。

 and it takes two arguments。 It can takes two arguments。 First is with and second is height。

And if you pay attention to the auto completion the Xco gives you， you can say both type of。

The type of both variables is sdge float with a question mark。Okay， so。Whenever you see a type。

Followed by a question mark， it means it's an optional。 Okay， so in this case。

 you can see Sdge float with a question mark。 It's not s G flow。 It's not sge flow。 Okay。

 it's an optional wrap around Sdge float。O。So， well， another example here is if you have a variable。

 simple variable name as greeting。 and the type annotation here is string with a question mark。

 So it's the optional string。Okay。Now， this is， well， optional。So let's take a look at。The like。

 how compiler actually see your syntax here。So when you do this when you do that type annotation usually go the first way。

 you just say v graing with type of annotation with string with question mark。Okay。

 by Justice intended sugar， okay， during the compilation。

The compiler actually gonna swept this thing to something called optional with angle bracket and has this string inside there。

Okay。So the optional here is just not。 Well， it's just some data structure defined in a standard library。

 and we gonna we going take a look at that。Okay， so any question here？Like the syntax。

So the string here inside this angle bracket is generictype。

So I didn't understand like what was the advantage？this line。呃， sorry我这边。真实百分之。

Just pass a right well， the thing is meal actually is another synthetic sugar， it's also optional。

Yeah， yeah， we get we are we are look at that。Yeah， all right， so。

This is how optional actually define in the standard library， in the Swif。Okay。

 and so are you guys familiar with that kind of syntax like generic here， the enum。Is it all clear？

Yeah， so the ra， the ra thing here is just a generic type。 Okay， it's a label for a generic type。

 Okay， and you have two cases。 First is some， which means that thing actually contains some data。

 And second case is none means well， It does have。 It doesn't have any meaningful data inside that。

And。The left here is the associate data。 If you recall from the previous lecture， we talk about the。

 when we talk about the the option the in thing。 So each in can have associated data。

 And this is associated data， okay。Now， when you actually want to define a。

Optional with some valid data inside that。 You can do something like that。 Okay， so。First。

 start with Y， which is what a keyword and the name name of the variable， which is greeting。 Okay。

 and with the type of an as optional angle bracket with string insider。

On the right hand side of this assign symbol， we can dip。

We can declare a optional with optional do sun and put the string inside this。啊。Pfaceses， okay。

 this is how you define a optional。In kind of more。The most of a gross way， okay。Now。

 let's take a look at some synthetic sugar to simplify this process when you declare sound optional。

The first thing is， well， when you provide a type adaptationation here， the Sw already know。

 you're going to provide an optional。Okay， and in this case， if you put some string。Here。

 you already know you want to define find an optional do sum。 Okay。

 so you can get rid of the optional Daang here。 Just pull the string。 But again， it's not a stream。

 It's an optional stream。Okay。Now， we can。Take a first step to get rid of this。Well。

 the optional string thing。 we just say string with a question mark。 Okay。

 it's a syn sugar I mentioned before。 they are equivalent。Okay， all these three here。

They are equivalent。Okay。Now。Let's think about another case where we want to define an optional dot means。

 well， the data actually doesn't exist。 Well， at least when you， well， when you see this line code。

 the data doesn't exist。Okay。And。You can see something like that。Okay， first thing。

 get rid of the optional angle bracket string。 Just say optional。 just say string with question mark。

 Okay， it means optional string。 Okay， now take a look at the。The right hand side。

 we say optional do none。 Well， that's actually a new。Okay， so you have been using the new。

 I believe， right？In some in in your assignment， maybe， well， actually。

 I showed that before when you apply some height in the frame， you can see nail， which means， well。

 I give you the freedom to infer the height for me， okay。Anyway。

 the the meal actually is a synthetic sugar to replace the optional down now。 So it's optional。

 It's not just at no pointer。 There are total different things。 Okay， so it's optional。Now。

 let's take a look at how we actually unwrap optional。 Okay。

 so what I mean by unwrapping an optional。It means how we actually use the data wrapped inside optional。

 Take a look at this example。 So we have a variable network， which is the optional string。

 But we have a well name。 Again， it's a string inside of optional string。 It's just a string。 Okay。

 now that's， well， if we want to define a different string。 Let's say say hello。

 and we trying to like。Add least two string together。 Okay， con this two string together。

 So do you see any problem here。Or， well， mean， just give a guess。Yeah， the greetings can be new。

 Okay， so the compiler gonna give you some warning says， well。

 the value of optional type string which question must be unra to a value of type string。 Okay well。

 first thing is， there are two different type of thing。 So first thing is optional。

 Second one is just string。 Okay， you cannot just。Well， doing a plus sign on two different types。

 Okay， so now let's see how we actually extract the data inside this creatinging optional thing。Okay。

 so we're gonna talk about four thing， four things。 Okay， first technique is called optional binding。

 Okay， and we're gonna talk about optional training and new coalcing operator and unconditional unwrapping。

 Sorry， it should be unconditional unrapping。But anyway。

 let's first take a look at the optional binding。 And inside this optional binding。

 we're gonna talk talk about like two different techniques。 First one is this， if let unrapping。

So let's take a look at this function。 this signature， we have a function named say， Okay。

 and just say some greeting to somebody， okay。And inside this block， we can use the if let key here。

 Okay， to extract the data contained inside this greeting， which is a optional string。Okay。

 is that clear？So， the else。Branch here means。If。The greeting here。

 the greeting that the argument pass into this function is new， or it means it's optional now。 Okay。

 you're gonna fall back to this L statement。Okay， if it contains some valid data， Okay。

 you're gonna assign the grab the data out and assign the data to this greeting。Okay。Yep。

Any question。All right， good， so in this case， this greeting here is a type of string。Okay。

 this greeting here is a string。 It's not optional anymore。 It just it grab the data。

Out of this optional string and put the string to that variable。Name that's greeting。

 It can be any name you want。 Okay， it doesn't have to be greeting。

But usually you go this way because it can't avoid un confusionfu because just avoid avoid creating lots of different names。

 which can be one a little bit。Qu a trouble here。You've called this save function。

You don't provide a。我的。Swiming like just put a name here the you don't provide the data。Pro four。嗯。好。

No， compileo。 Well， in this case， compiler still cannot give us some error because you don't have a default argument here。

 So the default arguments is。Something different。It's something different。

 So you can put something like here with a with a sign symbol here。

 Sa what the default value in this case is new。 In that case。

 you can just skip the parameter when you call this function。Okay so。Yeah。

 so if you pass a new into this one。Well， you pass a new as a grading into this function。

 you can now just print no valid grading text available here。If it has some data。Okay。

 you're gonna just print。 Well， well， the greeting contend with a name， okay。Now。

 another technique is called guard let， okay。So by combining use the gourette。哇我。

It's kind of similar to the if that。Again， you bind the data。

 the valid data inside is greeting optional to the greeting。 In this case。

 greeting again is a string。 Okay， the greeting on the left is the string。

 but the greeting on the right is the optional。Okay。And。The gaugege actually is。

 is kind of advanced thing in the swift。Okay， and it has lots of different usage here， but。But here。

 we're just gonna focus on the guard let thing。 Okay， if you want to know more about guard。

You can take a look at the official documents。 It has lots of usage here。 Okay， useful。 Well。

 it can be really handy， in some case。And in this case， when we say God let。Okay， if the greeting。

You passed in iss anew。 Okay， it doesn't contain any useful information。

 Youre gonna fall back to this else。Branch。Okay， it's kind of similar behavior。However。

When you use a guard。Okay， in the else statement。You have to explicit return。Essentially。

 you say like you when you apply golet and something， well， well， something bad happen in this case。

 the greeting is a new。 Okay， You gonna you just gonna terminate this process。 Just return something。

This is how you use guard。Okay， and if。There are some valid data contained in the optional greeting variable。

You just kind assign to this one， and。In the rest of this code， this greeting， this string greeting。

 Okay， gonna be available throughout the entire scope of this function。😊。

So you can use this thing here。Okay。There's two different style to unwrap or unwrap a value to by using the optional binding。

Okay， now there is some general guidelines to help you choose between the iflet and the guardlet。

 Okay， so Sw doesn't require else class in the if let， but an else clause is required in guardlet。

Okay， so you can see you have lead something， but you can just get rid of the else one。 Okay。

 But if you want to use scarlet， you have to be explicit about the behavior。Inside this else branch。

 because you have to terminate this。You have to term the code execution。 okay。

 you have to return something。Or just see return， which means well， just jump out of the scope。Okay。

 and。Yeah， this is a second point I mentioned and also。If let。

 so it's kind of design or it's kind of design philosophy behind this if let and Garlet。

So if that makes us focus on the correct path， which means， well， if there are some valid。 Okay。

 let's us， let us to focus on that pass。 So how we to deal with if there are actually some valid inside this optional。

 okay， and go that actually lets us focus on the  error pass。 Okay， so if when we go that。

If there's some。But there， there are nothing inside is optional。 So how we handle the arrow。Okay。Now。

 let's go to the next one。 Its called optionalional chain。 Okay， so again， we have a greeting here。

 and this time we assign a assign some value。 its hello。 and this optional string。 Okay。

 so what if we want to have another variable。Not variable which name as known of characters to count the character inside this string。

So we can call the do count， which is kind of a function or defined in all string or in all collection。

 Okay， it can count the character inside this inside any string， okay。So do you think there's a？

And in trouble here。 There's any problem here。By doing that。Yeah。Ca like。Yeah。

 so what if the greeting actually is new。 Okay， it doesn't have a account anymore， right。

 So you're gonna give you some warning。And we can fix that by doing something like that， okay。

 well we can again do it if let。😊，Just to mention， do you still recall this syntax here。

 this well this is called closure neutralizer。Okay， essentially。

 just run some code to and use some data return from that code to assign to the variable。

 which in this case is the non characters。Okay。Inside this code block， we just use the if that。Okay。

 just use iflet。 And in this branch， if the greeting has a valid data inside that。

 we just return the con。Else， we just gonna return new。 Okay， so in this case。

The nu of characters is essentially an optional integer。Okay， it's not an integer。

 It's an optional integer。 Okay， but thing is， it's too ver。 Okay， it's you too many， too much code。

 like too much， like too many typing here。And。We can utilize the optional chain syntax here。Okay。

 so we can just see the greeting with the question mark and say dot hunt。Okay， in this case。

 if the greeting has some valid data， you're gonna call the count。

The count function is actually variable count property on the greeting， okay。If not。

 it just gonna return now。 Sorry， return new， okay。So if the greeting is new， just gonna return new。

 If the greeting is not new， it has some data inside that。 you're gonna call the count， okay。

And well， you've got to basically exactly the same behavior than the previous one。

 the previous approach。Now， we can also。Use the optional chain on functions。

 so I define a function name as round funk here and takes a function and just round that function。

Okay， and you can see here， well， this。 well， as say equals n is is providing a default parameter。

Okay。And this， my funk， this argument take， the type is。Well， it's optional。 O。

 It's optional wrapping around。Another function that another function type is a function that takes nothing and returns nothing。

Okay， and in this case， I can just call that function。 I just call the wrong funk。 Okay。

 and I can print something， which is the function I passed into this。This。Run funk function。Okay。

 and instead， this is wrong function。 call that function。 Its round that function。 Okay。

 so in this case， I just print something。 It's a total valid。

 So what if I pass something like I pass a new into that。Okay， just say round funk with a new。 Okay。

 So you are going to this scope。And you're going to use this question mark So if。

The function you pass in is a new。 Okay， just do nothing。Just do nothing。 Okay。

 if it's valid function， you can not run the function。 Okay。

 that's how you use the optional training of functions。Now， let's take a look at another thing here。

 So before we get a nuun of characters as a type of optional integer。

 So what if we just want to get an int。 Okay， we want to do special。Like error handling。

 Let's see if it's new， I just wantna0。 Okay， don't give。If the greeting is new， just give me 0。

 Okay， I don't want a optional integer。 I just want an integer， okay。So how we deal with that。Well。

 again， you can try something with your flat。 Again。 Of course， you can also try with gar。

 whatever you want。And in this case， I just say if， well， the greeting is not a， is not a new。 Okay。

 just return the account。 If it's new， I' gonna return 0。哎。But well again， too main typing。Okay。

 so let's take a look at this thing。 It's called Ne coalescing operator。

It's followed by two question mark。Okay， so。If the greetings。Here。Is a nu。 Okay， this。

This statement just going to return now。Sorry， return new okay， And then when it returns new。

 you're gonna use this default value here。This is how you use the neoical listening operator。Well。

 if it's not new， you just return the count。 Okay and the type of this non characters variable this time is integer。

Okay。Any question here。Okay。And also。You can chain the neocal La operator。Okay， so in this case。

 for example， we made the name variable， again， a optional。Okay， so in this case， I can see， well。If。

The greetings has something。 Okay， I'm gonna just use the count of novel characters inside this greeting string。

Otherwise， I'm gonna to try to see， well， whether I can get the count。

 get the number character inside this name stream。Well， if both thing are new。

 I gonna use the default 1。 Just use the 0。Okay， so you can change the nuclear lesson operator。Okay。

Now， let's take a look at Another thing is called unconditional unrapping。 Well。

 usually we also call that as force unrapping。Okay。So again， we have the greeting variable here。

 It's optional。 And what if in this case， you can be 100% confident that the greeting will never be new。

Well， even though the type is declared as new is as optional， But I know never gonna be new。 Okay。

 you always have something。Okay， in this case， you can do something like that。Okay， you can see。

While， greeting with explanationation mark。Its force onrapping this thing。Okay， you see。

I don't care like whether actually there's something inside that。 I'm just gonna use the data。 Okay。

 in this case， if the greeting is new during the wrong time。

 it's just gonna throw some exception and crash your app。O。

And there are some important things to mention， is。

The unconditional unrapping or the force unwrapping is well。Really dangerous。 Okay。

 and it's not recommended at all。 And most of time， you cannot be really 100% sure about that。

 know the situation that the assumption that the some optional variable。

 some optional variable always have data。 Well it's marked as optional。 maybe in some case。

 it can be new。Okay。And first on wrapping is not allowed in in any in any assignments。 Okay， well。

 unless it appears in the scan code。 Okay， I just wondering why evening。So dangerous。Well呃。I mean。

It's dangerous， but you still have some cases where you can see， you know。

 you can assure some data actually exist。 So， for example， I create a array of data。 Okay。

 kind of hard code array of data。 Okay， and I say， and I know that， that array has， well。

 the less is not 0。 it has some elements。And you， you can call some function。 let's say。Well。

 random adamans。It's the kind of function defined find in standard library。

 essentially just grab a random data from the。From an array。Okay， in this case， well。

 when you hardle something inside that， you can assure， you can。

 you can ensure that you always get some elements。However， the signature。

In the standard library for defining that function name as random elements returns some optional。

 But in this case， you can be 100% sure。 I always have some data because I hard code that one。Okay。

 so still there are some cases you might find this force unwrapping helpful。O。But like in user case。

 you don't use that。Okay。Now let's take a look at arrow handling。Just jump to the。

Like throw exception。 How is supposed to throw exception。

 So first thing you need to notice is if you want throw some exception in some function。

 the first thing you have to do is mark the signature of the function with a throws keyword。Okay。

 it's after the the premise of the parameters。 Okay， but before the return type。Okay。

 you mark as ths。 So， for example， if I want throw something in the first。A function。

 which name as well throw arrows。I gonna mark the throws and insect function。

 which I can ensure I don't throw anything inside that so I can just。Dclare this function as usual。

 okay。Now， let's take a look at how we actually throw something inside the function body。 So again。

 I expand two functions I showed before。In the first one， we gonna throw something I use go that say。

 well， if I want to I want to unwrap a value， which is an argument passed in。

 So if the the value is new， Okay， I' gonna throw somearrow。 Okay， so you use the throw keyword。Okay。

 here， let's throw keyword。 Okay， and followed by something called N S error。

 just throw some generic error here。 Okay， so N S error is something defining that level。

 It's just some generic error here。Okay。And in the second one， we just don't throw anything。

 just return something。 Okay， so if you want to throw。

 you use a throw keyword and mark the signature with throws。Okay。

 now how about like define your own error type， okay。We're gonna see one port particle name asarrow。

 Okay， so as long as your data structure conforms to  error， it can be through。Okay， so in this case。

Well， you see before we throw some generic type， a generic  error as a nest error。 Okay。

 so what if I want to define my own error type， In this case， I have an en Well less unrap arrow。

And the type is， well， I conform that inum to an error protocol。 And I have a case which has， well。

 its a simple case。 just no value， say okay。I can throw the。Well， customer customized error here。

 Just say throw onrap arrow dot no value。Okay。Now， we can throw arrows but how we but how we supposed to actually catch the arrow and handle the arrow。

Okay， let's see something called do try catch block。Okay， so。The we throw arrows， this。

 this function， gonna throw something。 Well， we already know that you're throw something。 Okay。

 and when we try to run that thing， run that function， which。Round the function that we throw。

 we're gonna mark that as try。Okay， gonna see， try to run this thing。 Okay， and wrap this。 try。

 wrap all the try statement inside this do block。 Okay， so we're gonna do something。

 and let's try something。 Okay， and if something happen， if some error， some exception is through。

Okay， we're gonna fall back to the cache statement。Okay， in this case。

 I can specify the type of error I want cache。 So I want to say if I just want to explicitly。

To catch the unrap arrow does no value。 O， or on catch that arrow， you can fall back to this branch。

Okay，But in this case， the three gonna be printed out。 So what if I just pass a nail into that。

 In this case， it' gonna throw something。 Okay， so we're gonna get the no value to unwrap。

To be printed out。Okay。Now， there's one more thing to talk about is optional。 try。Okay。

 why we call the optional try。 Okay， the syntax is try with a question mark followed by the try keyword。

 Okay， and we use this syntax。And the where throw arrows， the function actually throw something。

 Okay， It' just gonna give you a nail。Just gonna return a optional。Okay， it doesn't question you up。

 It doesn't throw any exception。 Just return new。 If， if the function followed by the try。

 try question mark thing through something。 just gonna give you a new。 Okay， You change the optional。

Okay， now。Next is next thing is fourth try， essentially。

It's kind of be it's kind of approach to disable error propagation。 Okay。

 So when you just say try something。 Okay， and well， some exception throw out。

 you gonna be passed to the parent color。ok。However， you can disable that behavior。

 Just use the try with a acceleration mark here。 Okay， In this case。

 when some exception is throw inside this wellth arrows function， it's just gonna pressure up again。

Okay。Is that clear。All right。

![](img/97740424ac83b0753f87849e27c8cb6b_6.png)

We cant just stop right here。 And the， I think this， that's the last topic。 It's about re。

 It's a kind of key not keyword。 But anyway， we're gonna continue that yeah。This the only option。

to crush that。What what do you mean by was the you could just print a message。

It's the only realistic thing to just close that。系或真。If you guys like see。I mean。

 so you do want to intentionally， intentionally crush your app or not。Okay， so yeah， yeah。😊。

So let me think about that。 So if you want to try， if you want to use the first try。Usually。

You can be 100% sure about this thing， actually don't throw anything。Okay。

 and if we actually throw something， it， it should be something really， really。Like fatal。 Okay。

 in this case， it can help you to catch the bugs。Okay， so if you want to see， you know。

 I want to try something。 And if you can actually throw in some really。

 really important cases where you can like10% sure that your program actually goes wrong。

 you can use force try。Okay， because at that time。Your app is questioned by this one。 You can see。

 okay， definitely there's something wrong with my app， okay。It's usually use the first try， I mean。

Well of course， you can just。Try， you know user do try catch block to catch the arrow and print something to the console if you want。

Yeah。うキャス。Throw error。比较。W buy through the error research。 Oh， you mean， just call the。Yeah。

 maybe just get rid of this try， right， just call the well throw arrows， right？Okay， this。见到话。

Like the previous life。Here's one。嗯。Which one。Yeah this， this one。For。Without force。

So just get rid of this try x markware just say well through， right？あるんですよ。Oh。

 it's not the thing because it won't match your compound。Yeah。

 so compiler actually gonna enforce you to do some error handling。 So you want you want。

 you want you to be explicit about the behavior when some accepting。You know， some exception happens。

そ does that。嗯 that doesn't解それ。So if， you， if you just say just call the function。

Go with divorced training。doesn是。Well， if you throw， it just crasher up。I mean， yeah。

 as I mentioned before in some special situation， you can use that to catch some fatal bugs in your app。

😊，不价。So all these techniques here basically just led you to be explicit about the behavior when you see some arrows。

 when you see some exceptions， okay。So wow， wow， I mean， if you want the。

If you personally just want crash app。You can do with the first try。以。Do that way。

Just different behavior， different techniques， different tools that that you to make your choice when you actually。

 you know。Handled in the arrows。

![](img/97740424ac83b0753f87849e27c8cb6b_8.png)