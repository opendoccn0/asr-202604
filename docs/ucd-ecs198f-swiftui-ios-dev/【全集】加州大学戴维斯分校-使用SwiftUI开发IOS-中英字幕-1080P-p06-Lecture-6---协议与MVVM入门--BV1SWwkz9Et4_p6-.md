# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p06-Lecture-6---协议与MVVM入门--BV1SWwkz9Et4_p6-

Okay， so how's Simon1 going right now？O。Okay。No， actually， that's。

Pick it up from where we left last time。 Okay， so last time we defined our own view modifier。

 which is expand。 Okay， to help us to expand the view。

By actually essentially just adding to view modifier by defining the frame。

 okay to expand all the space it has。Okay， but right now， we want to achieve something else。

Last time we achieved something like that so we can call a customized view modifier on our view。

 but this time we're done trying to achieve some syntax like that， okay。Now， actually。

 before we doing the， let me first to modify this one， the expand the thing。

 actually give me a second， let's switch to the volume mode。



![](img/a80e6fefe911a03e6a5e41407e0c8614_1.png)

Here we go。So， I gonna。Modify this one， theystruct to like make it more diverse。 So for example。

 sometimes you just want to expand horizontally and sometimes you want to just expand like vertically okay。

 but right now。When we called the expand on any view， essentially just create on both direction。

 Okay， so we can change that behavior， okay。So right now， this is just a struck， right？

So for being struck， you can have property， right。In this case， I can just go with horizontal。

 define a new Booleion， like。Porizontal， so it's a boolean。 And were gonna by default， give the true。

 Okay， and we can also have one name as vertical。' gonna just go with horizontal。 Again。

 this is Boolean。 So we use this flag， this two flags to。

Identify whether we want to expand on horizontal， horizontally or vertically。

 or if we want to like expand in both directions。 Okay， now when we have this to。Properties。

 we can't adjust the behavior from here。 Okay， again， let me first do indentation。Okay， actually。

 I'm going to remove this one and put it into another frame you modifier。It's the max height。

And by the default， we got go infinity，If， again， I'm going to use ternary operator here。 So if。

I indeed want to expand horizontally？Right， then I go with infinity。 Okay， Otherwise。

 I'm gonna give a special thing here。 is's called Ne。 Okay， so the knee is kind like。

 well from the syn， is kind of like the。Maybe you know the no pointer in the C+ plus or the nuun in Pythson。

 right？But in this case， this is something called optional。 O， and optional is essentially E。

And we will get to the optional later， and the optional is really。

 really important and powerful thing in a Swif can help you to do some error handling more like properly。

Okay， now by doing that， essentially， we say if this。Bulian is true。 I'm gonna expand horizontally。

 Okay， if it's not， I'm gonna just give a nail， which in this case。

 it means just take the default one。 Okay， and we're gonna do something similar here。

 So if its go vertical。I gonna go infinite。Otherwise， just go use a default one， okay。Then。

We actually， let me show you something。So we can create enon here， Okay， enang。

 let me name that as expand direction。Okay， so I have two， actually three cases。 First。

 I want to expand horizontal。Ho瑞伟 ho瑞。Actually gonna会 on凑。Okay， another case is vertical。 Okay。

 Another case is all。 It means I want to expand in both directions。 Okay。

 so now I have this in on here。 so I， I can create more like convenient。

Constructor or initializer for thisstruct。 In this case， I just take a。🤧。

Argument name as direction and the type should be the expand direction。like that。

And I'm going to actually give a default value to this parameter。So by giving a default value。

 essentially， I just do another assign symbol on the argument。 Okay， and in this case。

 I just go with the O。 So it means if。The color of this initializer doesn't give anything。

To the initializer。It just， you will just use the expand direction dot O。 Okay。

 you will use the case， okay。Now let's do a switch statement here。

 and we want to switch on the direction this。Variable， this argument is passed in， okay， and。

So I'm gonna switch on this case。 So if this's the case of vertical， okay， Im just gonna。

Cha I just gonna give you actually， it's not its vertical。Assign the true boolean to the vertical。

 if that's the case of。For example， I just give a。Lialism as true。

Another case is if I want to expand all direction， as you can see right now。

 the default value for both flag are true。 So you can just do nothing。 Okay。

 if you want to do nothing， you can just break all of this switch statement。

 So that's how you use the inner to achieve something more like simplified version。 Okay。

 now we have a expand view modifier。 Okay。Let's go back to the。The group card of you， okay。

 let's try out。So in this case， I， by default， as you can see。

 I didn't pass anything into that constructor because by default， it has a default argument。

 which is。Expand direction or， so expand all directions，Now， I can。 actually， let me show you the。

Autto completion。 Okay， so you can see， this is auto completion gives you。

 So this is a constructor of this expandstruct。Okay。

 now it takes a direction and direction you can see the type of direction is expand direction and the expand direction is inner so we can just use type of inference here so I can say dot vertical essentially means expand direction dot vertical okay。

 you may see this a lot of times right now。I should preview this thing。

Now let me see what's going on here。し said。二啲个。这是地方的。Yeah， sorry， so this one actually goes as false。

If that's go horizontally gonna change the vertical to force。Yeah。Thanks。Here we go。

 let's go back to this thing。Let's resume the preview and you can see so if we want to expand that vertically。

We can do something like that。 Okay， if not， we can go maybe or also horizontally go something like that。

 Okay， let's go back to the default one。Now let's move on to the next topic is how we achieve more native version of dark span you modifier okay in this case。

 again， we're going to use the extension。So all this view modifier you have seen right here like dot background。

 like dot foreground color， they are some function defined in the view protocol okay so if we want to add some some additional function to that view Port so we're going to use。

Extension， okay， now， let's create a。The only extension file。II'm going to go with a swift file。

 okay？And should let me see what may I give it。 Okay， so this time， I'm gonna go extend on view。

And again， and name just go with。Fertility。Okay。So not that a file we have。Okay。

 this time we're gonna extend on view。 Okay， so the syntax， again， is similar， like extend view。

Now we define a new function。Our review Port。I'm gonna go with funk。

 And this time I called that as expand。 Again， it takes a argument and it name as direction。

 and the type is。Diect， expand。Direction。Okay， and can I also give a default argument。Now， this time。

 the return type is some view。Okay， so when you call this function， it returns。

It kind of modify the existing view and returns some other view。 Okay， so type should be some view。

Okay， so actually already talk about the sun keyword here， essentially when the compilation happened。

The compiler going to infer。 so what kind of the concrete type of this thing and replace that replace that one with the concrete type。

No。For each of you， actually， we have one thing called self。So self essentially is just the view。

Your viewmodifier calls upon， okay。So in this case， self is the view we want to modify。

 and we can call the modifier function on the self。 Okay， and this time， I'm gonna。Passing expand。

 Okay， and the argument takes is the direction。Does that make sense so far so good？O， now。

We have a native version of T expand view modifier。 And let's go back to the group corridor view。

 okay。Now we can't get rid of this thing and just cut on like that dike's Ben。And resume this scene。

为 something goes wrong。喂。I cannot see anything。 Okay， I don't think there's any compilation error。Y。

 so that's how we achieve the behavior。So we can also test around， maybe you can passing a vertical。

And you can see。The effects or the behavior is exactly the thing as before。So now that's。

 that's how you define your own view modifier。 and it can help you to reduce some like。呃，来。You know。

 you can help you to simplify your code， you don't have to like put like two do frame real modifier on each view you want to expand。

 okay。And it can be really handy when you're actually coding。



![](img/a80e6fefe911a03e6a5e41407e0c8614_3.png)

Now， let's。Go back to our main topic of today。So today， finally， we're going to talk about。

The most important thing in the type system with type system is Port。

 and actually you have been using Port。Like since the start of this class， okay？

But today we're going to show you like how you actually define the particle of your own。

 and how to use Port。And another topic of today is the architectural design pattern。

So have you ever heard of the term of design plan before？

So there's lots of different categories of in the design pattern。 So like。

 have you heard of like singleingleton or like。Buildiler pattern。

But today we're going to talk about the architectural design pattern。

 so essentially it helps you to organize your code， like when your project grows。

 they come like larger and larger， and this kind of principle guidance can help you guidelines to help you to organize your code cleaner okay。

And now we're going to also see how we identify， like how we follow that kind of guidance in our code。

Now let's go to Portic。So。Portical。Offers a way to define blueprint of masses。

Like properties or other requirements for a class or struck。So if you recall before。

 when we like do something like soundstruct conforms to identifiable， okay？

So you cannot just use a syn like column identifiable。

 the compiler going to give you some  error because there's some requirements。

So for the case of identifiable， the requirements is you have to provide a ID。It variable name as ID。

 okay？So take a look at this example here。 So I create a protocol name as Grable。

 Sorry for this kind of stupid name。 but essentially， it means。

When thestruct or something want to behaves like a gradeable， it has to implement two functions。

 The first function is graing， and the same function is greeting with a argument。Okay。

 so the signature should be exactly the thing because I define these two- I kind of specify these two requirements here in my port。

 okay。Now， let's take a look at how we conform to this new protocol we define。

The syntax again is exactly same as before， you may already use quite a lot of time。

And when you conform a student class to agreeable， you have to define these two functions。

 and the signature has to be exactly the same as you define in the protocol。Okay。

 if you don't do that， the compile going give you some  error。Okay。Now like in this case。

 I just put sounds like print statement here。 Like， if it's great。

 just print like students say hellos。 And if it's another signature is with a sentence。

 I just print that sentence， okay。Now， what if what if you want to know the greater for like。

Any type， any class， any instruct that conforms to this graable protocol。

So you can't define another thing in this particle。It's a property， okay， because it declares a war。

 Okay， So it means。Whenever you want to conform through this graable particle。

I want you to provide a variable name as's greater， and the type should be string， okay。

You don't need worry too much about this thing here， so you can see there's a get here。

We're going to talk about that later， okay？Now let's take a look at the coex so in this case again have when you have the student class to behaves like gradeable。

 you have to provide this greater okay and the type has to be string because you just specified here okay。

Now， by using that。You can define your greetings with the name of the student。 Okay。

 just something like that。 And again， we are using stream tuulation here。Okay？Now， so。

The the protocol thing is pretty powerful， but sometimes you just don't want user to define their own。

Functions again and again， because sometimes you can have the default implementation for some certain。

 you know， easy function。 So in this case， for example， I know。

Let's take a look at the example before。 So cause this is a really simple case。 We just printed the。

student name and the print on sentence。 Okay， so I can just provide a default implementation for my protocol。

 And by doing so， we again use the extension， okay。So。

We want to provide the default implementation for the protocol。 You have to go by the extension。

 There's no other way。 Okay， it's kind of the design choice they made。 Okay。

 so by using extension to extend on the gradeable protocol。

 you implement the function body for this two function。 and the signature has to be exactly same。

 okay。And in this case， you can see the compiler actually no。

 you have this variable in this particle， well it's named the greater because whenever you conform to a graable protocol。

You already have the greater， right， Otherwise， you know， the compile won't let you pass。Okay。Oh。

Let'sTake a look at this one， okay。So now we have provides to default implementation for these two functions。

Now， when you your actually conform to your class orstruct to this graable protocol。

 you don't need to provide these two functions because they already have a default implementation。

 you can just provide a greater。Okay， by doing so， when you instant a student class and you call the grading function on that。

You know it works。It will call the default implementation， your particle provides。Okay。

So all this didn't make sense， right？好some。Now。Let's talk about using generic type in the Port。So。

 like。Technically speaking， there's no generic type in Portugal。

 you don't have that syntax we see before like using angle bracket and put a kind of virtual variable name or virtual type name inside this angle bracket。

 you don't have that syntax。But we can achieve something similar with something named as associate type。

So when you want to have some generic type in protocol， you go with a associated type， okay？

So in this case， take a look at the original protocol we defined。

 we have a greater variable and a greater and it's a string， right？So what if I want take。

Like it's like anything I So what if we want to make the greater。

 this variable make like more generic。 We can use a so type。Okay， so we define a sociotype like this。

 We just say socitype and greater。Again， this greater with a capitalize G。 It's just another。

Kind of virtual type。It does not actually mean anything except it's just a label for the compiler to infer the concrete type when you actually conform with this protocol。

Okay， and I use this label。Here。Okay， so it means。My Port going to take it greater。

But the type is something called greater with the GS capitalized。And。

I don't know the type right now when I define this particle。

 but the compile' going to see the type during the compilation， okay？Now。

 that's how you how to use the。Greater protocol。 sorry， Use the type to define a。

Greater generic type。Now， let's see these two things they are called get and set Spec。Okay。

So this thing here。This greater， like it's a string。

 right and it follows by this special syntax here。So this syntax。Specify， what kind of。

Vable you want user to provide。Okay， so for example， let's take a look at this get。

 When you see something like gett， it means this variable， when you conform to this protocol。

 this variable has to be a gettable variable。So， it means。You can get a value from this variable。

 and of course， actually， any type in Sw satisfy these requirements because any value。

 any variable it define you， of course， you can get value from that variable， right。But。

There's a special things called set， so it means a variable that we can set a value2。

 like assign a value to that variable。Okay。And when you specify a set， for example， like this。 Okay。

 this time I'm going to specify it's a get and the set。It means it has to be gettable。

 it has to be setable， so we can get the value from there。

 we can set a value or assign s value to the variable。It kind of limits some cases。For example。

All the compute variable we seen before。 Okay， before this lecture are all read only computer variable。

 So you cannot assign a value to that computer variable。In this case。

When you specify the get and set for this greater variable， and conform to that graable protocol。

When you define the greater as a computer variable， the component can give you some error， because。

It cannot be sent。Okay， you cannot assign value to that and kind of。

It doesn't satisfy the requirements you define。 Okay And also the constant storedeward variable。

 like the variable declare with a let keyword。 Okay。

 They also doesn't satisfy these requirements because it's a constant keyword。

 It's a constant variable。 You cannot assign or set any value to that。Okay。

That's how you use this to specify now。That's to take a look at this example here。

 as I mentioned before。If in this case， I specify this greater variable has to be gettable and setable at the same time。

In this case， if I conforms to my students class to gridable protocol， but I provides a greater。

 well still it's a type of stream， okay but this time just。It's a compute variable， right？

And compile can't give views on  error， why is that？We specify the set， right。

 and the computer variable can set， we cannot assign any value to a computer variable。

The another case is the constant store variable， as you can see， when you do something like that。

Well， again， you're going to get a some  error from the compiler okay。Now。

Let's talk about the architectural design pattern and the architectural architectural design pattern we're going to talk about today is the NVVM。

Okay， so as I mentioned before， a architectural design pattern is a kind of design guideline or。

You know， some rules to help you to structure， structure to， you know。

 structure and organize your code for application。 Okay。

 and when your code based become larger and larger， you can see the beneficial the benefits from。

 you know， applying such architectural design pattern。 Okay。

 and another important thing is there's no golden standard here。So we have lots of。

Artectural design pattern out there。 Okay， and the MVVM， the vanilla version of MVVM。

 is just one of them。 Okay， and it can be used in the super U app。But， of course。

 you get lots of other thing。 Maybe you have heard of the MVC thing。 Okay。

 an other thing like Viper or。Kind of vertical slide structure， all these things。

 there are just some other architectural design pattern。And later。

 if you learn all this architecture design pattern， you can make your own choice。

 Okay so why we use the MVVM here because it's more easy for you guys to start from， okay。And。Well。

 sometimes you may find some， you know， rules defining this architectural design pattern can be a little bit hard to follow because well。

 as I said， if there's no golden standard， you always have to be flexible。To change your coat around。

 okay？And it's okay。For example， in the Sw your app。

Sometimes you want to strictly follow the rules of the MVVM。

 and you may see sometimes it's not possible and it's okay。 you can make some work around。

 It's totally fine， okay。Now， that's。Talk about， like。Well， actually。

 we have mentioned before like why we use the MVM。 Okay， announcing why using MVM is。

The NVVM actually works really well with us with US philosophy， Okay， so if you heard of MVC before。

 that one doesn't really you know。Work with with the UI because the kind of the。There。

 the the design philosophy behind these two things are different， Okay， and also。

The MEVVM stands for model， view and view model okay these three things actually kind of just a category this architectural design pattern defines for you。

 okay。Now let's see all these things。So now conceptually。

 you can think of there's three major components for any app you have。So one of them is view， okay。

 one of that is view model and one of them is model。

And how are we supposed to communicate between different components？So。You can see from this diagram。

The view actually shouldn't directly communicate with model。 Instead， we have a view model。

Sit between the view and view and end model and the when some updates on the view， like for example。

 user click on the button， right， the view call on function defines in a view model。Okay。

 and the view model to modify the data， which is a model here。Okay。

 and what if the model actually changed， like the data actually changed。

 Maybe you want to fetch some data from the remote from a web server。 What。

 what if like the data actually changed。So the data changed gonna tell the view model like it changes something。

 Okay， and the view model gonna reflect the change。 We actually notify the。The UI thread。

 the UI thing， tell them to actually refresh yourself。 Okay， I have some updates， you know。

 go fetch the data refresh， okay。Now that's the view。 So what is the view？Okay。

 as the name just it's just a user interface， okay。And you have used all these views， lots of times。

 Okay， the the every every view you define in Sw UI is the view I mentioned before。

 Okay in this MVVM pattern。And so what is model？Model is。The data。Or the structure defined for data。

 So in this case， the remind group can be our model。Okay， and in7 1。

 believe you also have to create a。Anotherstruct named as reminderder， okay again， that is model。

you define how your remind group and the reminder actually looks like。From the data level， O。

 so that's your model model。Now， let's talk about view model。 Okay， this is a new thing。

 You have seen the views and you have seen the models。 but the view model right now is a new thing。

So as I mentioned， the mill model sits right between the models and views。

And the view model should take care of lots of things。 For example。

 it has to manage the U behavior and states。 So what does that mean。It means if。

User changes something。 Like， click on the button in the view。 Okay， it has to， you know。

 response that behavior。 Okay， like how like when the user change the button say I'm gonna change the color。

 Okay， how much the view model actually。Should take care of that。

 Like how you actually change the color。Okay， and also， of course， interpret users inputs。 Okay。

 sometimes you may just put some like。Text， okay， in the text field。 Okay。

 and you submit that kind of text。But you want to do some， you know， validation。

 Maybe this is not valid。 So you， you， you do all this logic in the view model。 Okay。

 instead of put all this code into view， which is not really。Goodot design choice， okay？And also。

 view model provides data for the model， provides data from the model for view to display， okay。



![](img/a80e6fefe911a03e6a5e41407e0c8614_5.png)

Now we're going to see how we actually use this thing。

Now let's go back to our Excel project I'm going to show you how we create our view model and kind of refactor our code to conform or you know to follow the guideline of MVVN okay but before we doing that。

Actually， we need to take a look at this thing， okay。This at state thing。So。

This thing is kind of like the mutating keyword instruct because I mentioned before everything insidestruct is immutable。

 Okay， you cannot just change things around。 Okay， you have to like comply to do something special。

 Okay， but this estate actually do some additional things。 It just not， It's not like mutating。

It has more functionality。 In this case， we need to think about how the Sp you actually refresh the data。

Okay。And it cannot just redaw itself again and again and again because it's astruct when it want to redaw yourself。

 it just create a new strap。 Okay， create a new file。

 And when you have lots of complicated view inside your， for example， like group card view。

Your performance going to suffer。 Okay， so how we actually。

Let U I know when we want to refresh our data or generate a new view because some data actually change。

 So that's。The job of at state， this thing。So when we， let me actually check。So maybe for example。

 in this case here so here actually I call some function on this remind group。

And when I call this change label color， I'm the remind group， okay。The code is gonna know。

 you want to change something。 Okay， and the。The model you use actually changed， right？

And this as at state here。When you detect a change？一个呢publish some。You know。

 some information to the view or to the U I。 Okay， whatever who is managing the。You know。

 who is managing the U I， But this this one gonna tell the U I。 Okay， I have changed。 Okay。

 now fetch the new data and display the new data， okay。

By doing that this will view I going to just create a new view。

 you're going to again call the initializer of this chart and create a new view with new values。Okay。

 that's how you refresh。The view， like。Like efficiently， not exactly the most efficient way。

 but that's how they do efficiently without any， like additional adjustments。Okay。

So it has to actually publish something to the UI。Okay。

Now it's time to actually to create our view model。Okay。

Now let's first create a group name as View models。 and of course， we're gonna create another folder。

P another folder as views and another folder。N models。 Okay， let's identify the views。

 the view models and models inside our code， okay。So as I mentioned before。

 so the view you have seen is。Well， the view， okay？So the group Car view is a view。

 okay let's reorganize this thing to this order， okay。And of course， the content view is。Again。

 is the view， okay， I'll put that to the view。Now， this thing， remind the group。So what's that？Any。

Yeah， it's a model， okay， now let's put that into the models。Okay。No， actually， first check all the。

Coup Car of you。Here， you can see。What we are doing before is essentially。

We let the view and model communicate directly because this thing is our model right and just defined right inside our view。

 they communicate with each other directly。Okay， now I want a view model sit between these two elements。

Okay， I can define this view model here。Let's create a view model。

 And we also have some naming convention for the view models。 Okay。

 usually we go with the model name。 We want to control。 We want to bridge。In this case。

 I want to reach the reminder group and follow by view model。actually。

 you can give whatever name you want， but it's just some convention。Now we have a new swift file。

 now let's see how we define this view model。Okay， so for view module。Genral speaking。

 we go with class， okay。Now， let's give the again， we reminder group。理油。Now， this time。

I have to con a protocol。The Port named as azure。 observable object。Okay。

 we're gonna to see how these thing actually work。Very simple， okay？Now， butreno。

 just make this class conform to this obable object， okay？

Now I need an initializer for this class and this time just takes a variable name as name。

That's the name of this remind group。And inside this constructor。This initializer。

I create a reminder。With the name。Okay， so we define this initializer。咁。Actually。

 we may need a empty initializer。 Okay， why we need this one， Why we need。

 sometimes we need a empty initializer。 Do you guys still recall。Yeah， because you know when， well。

 class do provides a free neutralizer。But when you define your own initializer。

 this one just goes away， okay。Actually， I forgot to declare the local variable。W reminder。

just go with a default name。Whatever you want。Seeing the compilation going to just let me pass。

Here we go。No。So the view model sit between the view and models。

 So we usually want to bridge some function from the model to the view model。 Okay， in this case。

 actually， let's first open these two things side by side。And we want our model here。 Okay。

 you can see all the model things。And sometimes we want to bridge this function because the view wants to call this function on the view model instead of directly on the model。

I provide a function。 Maybe I just call a function， like。Change label color。well。

 actually just you can just copy and paste this one。So it seems a little bit stupid， right。

 because we just have a really simple。Project， but when you。

 when your code is gets larger and larger and you want to more complex or complicated operation between the model and。

View， you can find that this view model structure is really helpful， okay。In this case。

 I gonna just call， call the。方式。On this。Remindder group， okay。So makes sense， right？We okay color。

Here we go。Now， again， I want to provide some。I like label color。Which is a color。

 And this computer variable to return the color from the。Remindder group。

And we also want a maybe name。M。Here we go now we have a view model okay？Now， let's go back to our。

Group card view。So。The good query view looks like that。

 So right now we are directing community with the view from the direct community to the model。

 from the view。 Okay， we want to get rid of this thing。And。We want something。In this case。Again。

 I can use the special syntax here。 It's called observe。Uject。Oject here。

 I'm gonna explain this later。 Okay， reminder group。 I just give a name。 Re group view model。Okay。

And。The the type should be remind group view model like that。 Okay， and this time。

 I just gonna provide。Another initializer here， in this case。

You may want to sometimes just pass in a reminder group view model from the color。

There are lots of typing here。 Just assign the reminder group view model to the one we passed in。

 Okay， and here we are also gonna adjust this。Tose。Doest mind the group new model。Please wait。

 what's the construct？With a name。Let'sTake a look， okay。That's right。 remind a group。Vio model。

Here you go。Okay， now we also gonna switch these things。 Okay， this time we have this data from。

Self reminder。minind you model the label color， in this case should be。点埋两个 feel得。 okay。

Now let's take a look at this actually let me trying to figure out what I okay。Also， we have this。

 you know， this function call to change the color。 Okay。

 we also have to change this thing to self a reminder group view model。 and we call this thing。 Okay。

 we can just copy paste。These block。Face walk。没。ですけじです。Okay， not the arrow here， because。

In initialize all properties， we can just give a default。Reminder。Ho you model with a。Just。

Every name you want。And here we go， that's how we adopt our old design pattern to the new one。

 to the MVVM specifically。No， let's close this thing and take a look at the preview okay。Well。

 right now， if I run this preview， if I click on the change the color button， right。

 I want to change the color。But you can see there's nothing changed。So the reason， yes。Actually。

 I'm going to first talk about like why I use this thing。

 why I use observed object and the me see in this view model。

 why I have to conform to this observable object。So as mentioned before， so the split UI want to。

 when the data changed， the split UI actually want to receive something， sound notification， I say。

 okay， the data changed， I want to reconstruct a new view。So it has to observe something。 Okay。

 and the at state you've seen before actually did the job for you。Now， right now。

 we have our own view model。So first， when we define this class， it has to be observable object。

 It has to confirm that protocol。 And when you use your view model in your。View。It has to have this。

Special thing here， it has to be observed， okay？But right now， the issue is。The swift UI。

 the view actually is observing the change inside this view model。

But you didn't actually notify anything。So we have another special thing called。At published。

So it means when' the reminded group actually changed。You know， when the property or the， you know。

 something change inside this remind group， it're gonna publish the change。Okay。

 and the view is currently observing the change of this view model。 Okay。

 so when the change happens inside this reminder group。

 it publish the change and the Sw UI can receive that change and goingcon a new view。Okay。

 that's how this keyword actually work。And actually， these things come from another library in Swift。

 provided by Apple， it's called Com。If we have time。

 we're going to talk a little bit like details about this combined framework because you're actually going to use that lots of times。

Okay。So any question about this。Refectctor process。Anying。Okay。Actually。

 I want to show you guys how to do a。Let see， where's my content。 Here we go。

 And I want show you guys how to do a simple navigation， okay。

So we have actually we're running out time。 So any question on the you know。

Code base or anything else。Yeah， sounds good， well， I see you guys next Tuesday。A good， right？よ。Good。

So next Tuesday， I'm gonna talk about like how to do actually， next Tuesday。

 Professor Samuel King gonna come here and to talk about the mobile app development and some industrial experience。

And if we have time on next Tuesday， I'm going to talk about navigation， transition and animation。

 you know， how to navigate between different views， how to apply animation。

And how you do some transition， when the view appears or disappears。 Okay。

 that's our next week's topic。 And the assignment2 is also gonna focus on that part。

 So like how you transition between different views。 Okay， sounds good， right。一。



![](img/a80e6fefe911a03e6a5e41407e0c8614_7.png)

You告。

![](img/a80e6fefe911a03e6a5e41407e0c8614_9.png)

今天就是。