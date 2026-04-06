# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p14-Lecture-14---数据持久化--BV1SWwkz9Et4_p14-

Al right， so。Where we at last time you guys still remember？So， we finished the。The API service layer。

 right。And we finished the our view model， our model。And we also took a look at the。Actually。

 I first switch to the line mode。

![](img/3f3b5fae20bb6841d68a3ab8ad7af833_1.png)

And we also took a look at the view we have， which is the image gallery view。Okay， that's actually。

I about the preview。Okay， so。Let's first take a look at the scan code I have here。 Okay。

 so essentially as actually trying to run that in a simulator。Okay，So for the scan code we have here。

 essentially I just create a。Some kind of emptyV we some。Hader。Well， we have editorial feed。

 and another section is gonna just generate some random images。Exactly like。

How the structure looks like for the。For the scan code of the。Image got of you。Okay， okay， okay。

 so essentially just I have a scroll view。 Okay， to take two section or two separate view。

 First one is called editorial feeds and 7 calls random imaging。 Okay， and for each of that。

 each of for example， here， I have editorial feeds。 Okay。

 it's another computer variable return some view。And inside。

 I have a V stack to wrap all the elements inside， because。For the。

Cause I won had have the header above all the images below， okay。And so for the all the images here。

 I'm gonna use a scroll view。 You guys have seen that before。 Okay， but this time。

 I'm gonna use a horizontal scroll view， okay。And to do a horizontal scroll view， usually to。

 you have to do two things。 First， you have to tell the scroll view。 I want to do horizontally。O。

 because by default， this school will do things vertically。 Okay。

 so you have to be explicit about that。And the next thing is inside the scroll view。

 you have to put some container which can lay out things horizontally。 So， for example。

 you can do edget。 or in this case， I gonna use the lazy edget， which is， another new container。

And the lazy edge stack is kind of similar to the。what what kind of container we use before the lazy V grade。

 Okay， when we trying to lay out things to like in a two column style。 Okay， it's lazy。 Okay。

 so it kind of can save you some memory。Cause it reuse the previous。嗯。What kind of sell， okay。

Is that clear like how we use。Scroreville horizontally。Okay。Now。

 so we have finished the API service layer so we can fetch the all the actually。

 we already fetch all the data from the on slash API， which is kind of the the image service， right。

Now， we actually want to display all these images。Okay。Now。

 one thing I want to do first is actually define。De findinging a new。Function， okay。

 this function actually take a。Image， which is the image gallery。

 And if you guys forget about this one。 So this is the model we define for our API service。O。

 last time。Okay， it contains two fields。 First one is I D。 Of course， we want to。Well。

 loop through all the collect of the image gallery， okay。And the next important thing is about the U。

 Okay， so this U structure contains all different Us for different size of the image okay。

And this time we we're gonna just use the regular one。 Okay， again， it's another URL， okay。So first。

 we call the A API service and back and get back a list of Us。 Okay。

 and then we're gonna use this URLs to fetch the image again， okay。Now， let's take。

 let's try to build this function。 Okay， this function， take an image and return some view。 Well。

 actually， in this case， gonna return some image， okay。And the first thing I'm going to do is， well。

Take the regular U R， which stands for the regular sizing of a regular size of one image。

This is an URL， so I construct a URL from there，And now let's introduce a new native Sw UI view。

 which is called async image。Okay， it's kind of it's a little bit different from the image we used before。

 because it was asynchronously。Okay。So， it takes。And you aisle。Okay， and do things。

In the background to fetch all the data and passse the data to an image and display that。 Okay。

 so you won't block。And in US thread。Okay。Is that clear why we want to use the aing image inside of image。

Okay， actually， you can build the the so called asy image on your own with the vanilla image view。

 Okay， just with multiple asy call。 Okay， behind the scene。No， we actually going to use this one。

Please initializerr， we gonna get rid of。Let me get rid of this scale and the transaction。Okay。

 so we're gonna to use this initializer。 It takes two things。 First one is the URL。 we want。

Ftch data from。 Okay， so we're gonna use this image URL， okay。And the next thing is the contents。

 What kind of image what kind of library， So what kind of image we want to display。 Okay， and it's。

 it's something called ay image。Face， O。Let's take a look at this thing。 Okay。

 I'm going to call that。O it's a closure， okay in a tri and closure format。Okay。For the face。

 actually， it contains。Different stage， like stage。When you actually fetch the data from the。

I like from a remote server。 Okay， in this case， I can see the face the image， okay if。

The first image。Is not a nu or not a new。 Okay， It means， well。

 we successfully get an image from the remote server。So this image， you can take a look at the type。

 It's an image。 Okay， just another like regular smooth U I view。 Okay， so you can use this image。

 return this one。Okay， I're gonna say image。 Actually， that's it。 So one thing I want to do is first。

 we want to make it reizable。 Okay， it's been a long time ago when last time we used the resizable。

But essentially， just do a recap。So the all the image in Sw Ui by default is not recsizable。Okay。

 so you cannot let say do frame to change the frame of one image。In this case。

 you have to be explicit about that to say do resible to make the image resizable， okay。And also。

 I can introduce one more new。Vimodifier called。Aspect ratio。Okay， so you just define how the image。

 Sorry， I's gonna go with few。 So it basically define how the image。Should fill the， the area。 Okay。

 kind of different pattern。 how to fill the image。 Okay， like you can stretch， you can fit， you can。

Use other methods。 you can just trick， trick around this parameter and see all the different behavior。

 Okay， just another view modifier。 You can take a look at the documentation。Now。

 let's do some error handling。 Well， because you give a U， but sometimes the U can fail。 right。

 So sometimes you get anarrow or the image or the U I is not working or kind of thing， so。

The face here actually contains an arrow to indicate the potential arrow so we can check the arrow。

 Okay， actually， and let me show you guys the type here。Okay。

 so it's the type is something optional  error， okay。

So if this thing is not equal to new means small， at least we have some arrow here。对。

So we're going to display on placeholder to indicate the image loading process is filled。Okay。

 so actually， I have a。Made a place over here， so essentially we have a text okay to say well felt too load。

Otherwise。In this else branch。Okay， we're gonna define the behavior when something is loading。Okay。

 so the image is not done。 The loading process is not done， but we also don't have some。

 we also kind of， we， we don't have any error。 Okay， so it means it's still loading。So， we can。

Just add another placeholder here， says like loading。Okay。Its how you actually use the asnc image。

Is that clear so far。Like how we use the eing image here to actually detect different face。ok啊。

Allright。Now， let's actually use this one。 Okay， this function。 Well， takes the image。

 takes the image gallery， instance， and return some view。 Okay， kind of build the image view。 Now。

 let's go back to the editorial feed。 Okay， because last time we actually。Okay。

 let's first go back to the API service。Where is。Okay， service， the E P S service。 Okay， last， sorry。

 it should be the view model。New model cause last time we finish， we finish up this one。 Okay。

 we have finished to load the editorial images。 Okay。

 so now we want to display all the editorial images。In our view， Okay， let's go back to this one。

 This one is the view， which defines our editorial view。 Okay。

 and we want to use the image builder function here。Inside this scroll view。Okay。

So first thing I'm going to do is a for each， okay？So well， again， get to the top of this one。

 We have image gallery view model， okay， and inside view model。We have a list of editorial images。

Okay。We can loop through this one。The image。Actually， let's minimize this one。Okay。

 now let's use this image builder。 Okay， we're gonna build for this image。Okay。

Is that clear how we use all this syntax here？Okayhu Okay， so again， I can apply a frame。

Will modifier here。 Okay， in this case， I'm gonna。Spec， like。The height to be 200。

Let's take a look at this thing。So again， open up the inspiration view。

 and you can see all these images pops up here。No。TheOkay。

 there's nothing is what if I want to apply some corner radius on these images， Okay。

 because in the reference app， let's take a look at the reference app。In the reference app。

 we have this image with a nice， like rounded corner。 Okay， how are we supposed to do that。

 We can do that with a view model power name thats。Clip soup。Here， okay， and it takes a ship。Shape。

 and we have a shape as rounded rectangle。Okay， and this one takes a corner radius。 So in this case。

 we just go with 10。Just in。Itll bit nicer。 Okay， here we go。 let's take a look at this thing。

 Now we have kind of rounded corner radius in this case。Okay。Now。

 that's actually trying to finish up these random images。 Okay。

 and the process is actually quite similar。 actually exactly the same。

 Just fetch from different endpoint。Okay。Now， let's go back to our view model to finish up the load random images。

Okay。Now we can't simply just copy paste this one。Well， because they're exactly the same。 Okay。

 just change this one。 I say get random images， okay。And assign this thing to。

Whats called random images， okay。Is that clear how we。Create a this function。Okay。

 let's now load random images。 Now let's go back to our views。And。So we。

 the next thing we want to do is trying to call that asy function here。 Okay。

 so recall from the last lecture， what kind of thing we need to do right now。To initiate ASync test。

Anyone。Yep。Yes， dot taskask view modifier， okay， so we can call that dot taskask view modifier。

On the V stand here， Okay， so。This view modifier will execute the code Ayn code inside this block when they unappear。

Happens， okay， still remember the on appear。Remodifier。O。Now let's say a wait。 What's the name？

The image gallery view model。Dot load。What's the name。Should be load image。Randdom image here。Yeah。

No。Images。Here we go now we have。Actually， load all these images。In our device， okay。

 now actually we want to use。Actually， you want to finish this one。 run the images here。Okay。

 now again， we're gonna do a four each。 Of course， we're gonna call image view model the random images。

 and we take a image here。Use image builder again。Okay for this。And this time。

 I can use a kind of different frame view modifier。 I can say max height should be 200。 Okay， again。

 I gonna apply a clip shape。Okay， and I ship again。

 I' gonna be round the rectangle and take a corner re like 10。Okay。

 and let's take a look at this name。Okay。Here you go。No， youve got two。

 sorry you got two different section。 First one is can scroll horizontally。

 and next one can scroll vertically。Is it clear so this one we in school。Horizontally。

 and this when American school。Wheretic color。Okay， exactly there， okay。Now， actually。

 before we move on， let's take a look at another thing。

 like how we can utilize the feature of functional programming。 Let's move back to this。

Gallery view model。Okay。Now， inside this gallery view model。

 we have seen these load render images and these load editorial images。

 they have almost exactly the same body right， kind of lots of repeated code。

 So we can try to extract the common elementss out。 So， for example， I want to define the function。

 Okay， name as load images。Okay， and again， it's a think function。Okay。So this function。

 I want to make it take two arguments。 So first arguments， the external name should be the width。

Okay， which gonna be a function we want to call。Okay。And the type should be like this。 Actually。

 I'm just gonna type all things out right now。And you guys can take a look at。Reign。

Completion should be。And returns。Okay。Take a look at this。The signature。 So essentially。

 we're gonna call this load images with different function。Okay， this function。

 this get image function gonna actually call the well API service we want to use。 Okay。

 and on completion again， is a function。 Okay， inside this uncomple function， we're gonna do some。😊。

Well， so kind of， in this case， were gonna assign all these results to corresponding variable to corresponding fields。

All， now let's actually finish up this one。 So again， I'm going do some。God luck。嗯。Aor checking。

To call the。Get image function。 Okay， and this get image function is asyn function。

 So we want we need to use a await keyword before that。Is that clear？Okay。

 so that image is kind of equivalent to this one。 Okay。

 because we can use that as a kind of parameter。Okay， to pass into there， get images function。O。

 so it's a a function。Okay， so if something happens and some error happens， I' just going to return。

 I do nothing。Okay。Otherwise， I'm going check if the test is finished。 is sorry。

 It's canceled if it's not canceled。Okay， so we're going to call this。

On completion function with the result testing。there's lots of things going on with the function of programming。

 So we pass lots of function around and call the function inside another function。Okay。

 so is that clear so far？Okay， now actually trying to use this function。So so far， actually。

 these functions have something have some problem。 But anyway， we can call this function。Okay。

 so again， now we can remove all these things。Okay， so I can just call。Awa load。Images。Okay以。

With function， this time， we're going to use the image API gallery。

 API service and get editorial image。O， when I use this function。And， on completion。

Function says when， when it's get completed。I mean trying to。Make it into a trail enclosure form。

 okay？So this is images I passed I。Tested into this uncompletion。Function， okay。

 and when it's completed， okay， these images is the result we get from the Web API service， okay。

And then we're going to assign this one to editorial images。Inter read。It should be the images。

Is that clear？Okay， now we can。 well， of course， copy paste this one。Here， and this time。

 we're going to see。Get random images。你院子。Okay。Is that clear？Okay， so have you guys？

Spot any problem here。What's the problem。Potential problem。一。Veryいな。Yeah， we lost the。

Awa mean actor dot run。So the problem here is when we actually execute， execute this function。

It may not be on the main thread。 Okay， actually， you're definitely gonna not gonna be on the main thread。

 okay。So actually， let's take a look at what's the behavior when we do something that's when we update the UI。

 but this updated process is happening in some background process， okay。

Let's take a look at this one。Well， you can see somehow it still works。 Okay。

 but the X code give you some warning。O， it says publishing changes from a background that is not allowed。

 okay。So as I mentioned before， last lecture， this one is undefined behavior。

 So sometimes in my work， sometimes it may not。Okay， so make sure you do this。

You do all the function， which gonna involves the updating you the U I things。On the mean thread。

 Okay， so one thing you can do is again， put this on completion function。

 which essentially is this function。 we call okay。Gana City， a mean a。Okay。

 and I'm gonna put this one into this thing。 So actually， we can get rid of this thing to make it。

 a trading portrait。Okay， now let's take a look at this。here you go， without any warnings。Okay。

So now let me actually show you one more thing。With this main actor do wrong。 actually。

 you can get rid of this thing。Okay， just say on completion。 But instead。I'm going to mark this。

Type here as at mean actor。Okay。Its kind of well technique you can use。Now。

 this time we play at me actor。Before the type annotation of a function， Okay。

 you kind of become you kind of。嗯。Generate another function behind the scene。 Okay。

 and this new function is。Again， a think function。 So this time you're gonna await this thing。Okay。

 now let's take a look at this one again。 well， you should not have any arrows or warnings。

 And in this case， again， it runs on the may a。Okay。Which， well， in this case。

 you can think that as some sort of mean thread。Okay， there are kind of different things。 but well。

 it's still running in the main thread。 I that clear so far。Okay。Okay。

 I think that's all for the Web API。 And now let's move on to the actual topic of today。

 So we're gonna give a brief discussion on the persistence， because well actually。



![](img/3f3b5fae20bb6841d68a3ab8ad7af833_3.png)

Today， were supposed to talk about the concurrency。

 but since you guys have started your final project and lots of were going to use。Well。

 the persistence， well， because you want to save some data on the device。

 So we're going to give a brief talk about that。Persistence， okay with two different approach。

So first one is called user defaults，And we're also gonna give you some options regarding the database。

 However， unfortunately， we don't have enough time to cover database in this course this quarter。

 Okay， so we're just gonna give you some option。And you're gonna learn all this data with things on your own。

 Okay， but I' gonna to show you guys how to use user default to do some simple things。So first。

 let's give you some concepts about persistence。So persistence refers to the characteristics of the state of a system that outlives the process that creates there。

 So it's just some worrying definition in Wikipedia。So in other words， essentially。

 you want to save data somewhere so that our app can later retrieve that data back。 Okay。

 even if our app gets past killed or。Just。termerinated， okay。Now。

 let's take a look at something called user defaults。 Okay。

 the user user defaults is a class defined in the standard library in the core foundation library。

 Okay， and it provides a programmatic interface for interacting with a default system。 Okay。

 the default system is kind of。Just fancy name。 Okay。Some sort of database is not really database。

 some sort of database。 Okay， and default system allows an app to customize its behavior to match users preference preferences。

Essential just well， you can save some data。In the user default the default system and retrieve data data。

And you can take a look at the when you have time， you can take a look at the。

Documentation here to see all the details about user default。Now， there are some comments。

 So first thing is。第。User default system。 The default system essentially is just a key value pair storage。

It's kind of just like the dictionary。In your memory。

 when you just write some code with a dictionary， okay。It takes key yeah。

It pairs a key with the value。And no， and another comment is behind the scene。

 the user default class actually write a data into a file， which is actually P list file。 But anyway。

 you can， you can think that as some sort of just creating a file on your own。 Okay。

 and write some data into the file。 Okay， and later retrieve the data from the file， okay。

So it writes the data into the file system。And you can also think of the user defaults as some simplest implementation of some sort of database。

 It's not really a database， okay。And you can， you should only use this user default to to store some simple data。

 such as users preference settings。 Okay， but for when it comes to some large data。

 you may want to go with database， okay because it's not well optimized。

Now let's take a look at the usage of user default。So， again。

Just like the when you use the UL session， okay， you can use this user default dot standard to retrieve the singleton of the a default system。

Okay。And how to actually set the data， like store the data into the default system。Okay， you can say。

 well。For all the user default， for the user default class， it defines a function called set。Okay。

 you can set。Some value， some integer。 O with the key。 O， the key is essentially just well。It's well。

 as an in， it's key。 Okay， it's kind of like the dictionary， the key for the dictionary。 Okay。

 so this key maps to this value。Okay。And you can also set the string， store the string。

 and you can store the date date， okay。And each value should be associated with a key。

I that's quite important。Now， how to retrieve the data。 Okay， So again。

Apple provides a lot of interface to like help you conveniently retrieve the data from the default system。

 So， for example， again， I call， I can call the integer function。On the D， for instance。 Okay。

 and I'm gonna say this time I gonna fetch the data with the key。As H， O， now this， in this case。

 it's just gonna return a 25。Because we said that data before。Is that clear？No， of course。

 we can get a stream， okay。Now， well， if we want to get the date back。Well。

 you may want to do something like that， okay？With like in default instance do date。 Well。

 unfortunately， Apple doesn't provide such interface for you。Okay， it does not have that interface。

So it' it's not working。But。Apples have another interface， called the object。Okay， so in this case。

 you can retrieve anything。Okay， and return type should be something called any。

 And this one is kind of the any type is ancient in the。Apple's platform， okay。And essentially。

 it's just some type era value。 Okay， it can be any type。

 So you have to do a type casting in this case。You guys have seen this as keyword before。

 when we do the。Type casting from the H TP。WellWhat's called H T B response to the H T B U R response。

 right， essentially just kind of keyword to casting type。Okay， and in this case。

 I gonna cast that to a date type。Okay， so。Just a question， Great question。

 So what's the type of this one of this value。This variable。Yeah。Yeah， it's a date optional。 Okay。

 just remember when we use this as with question mark。It returns to optional。 Okay。

 So if the type conversion is successfully done。It returns a date optional date。 If it's not。

 just return new。Noello。Of course， we can also save complex type。 For example， we can save array。

 Okay， it's totally valid and we can save it sound dictionary。 Okay， it's valid。Okay， and what。

 what types of date the user default system can store。

 So it's from the Apple's official documentation。 It says an instance of。Well。

 or the collection or a combination of instance of an state data， N string， N S number， N data。

 N S array and。In a di right， so。The prefix of N S。This kind of。Well。Historical leftover thing。 Okay。

 it's from the old world of the objective C。 So in the swift， in the swift word， you can。

 you can think that as data， stream， number， date， array or dictionary。Okay， just I naming。

Due to the some historical reason here。Now， let's take a look at how we actually persist settings data。



![](img/3f3b5fae20bb6841d68a3ab8ad7af833_5.png)

Okay， now let's go back to our project。So this time。

 we actually migrate to the migrate our code to the solution of homework 3， okay。

So you can actually first take a look at this thing。 So you have the floating button。 Okay。

 you have the settings view。 Okay， you can adjust the settings view。

And you can also see the floating button actually change things。But one thing is， for example。

In this case， user are gonna say。I want to disable all the steps preview。Okay。

 you can see it's effective。But will if a user actually。Close your app。Okay。

 just close your app and open that again。Okay， you can see all this thing comes back。

Because the data is not persistent right now。Okay。Now， let's try to make this thing persistent。So。

The first thing。We're gonna do is to think about how we store， how we。

 how we should store the settings data。Okay。From the last time when we talk about the Web API。

 we get to one thing called Json data。Right。And to store a settings data。

 we can actually use something called Jsonung。Encoder。

 last time we use the Json deco to deco the Json stream to a class。Okay， this time。

 we can use something called Json encoder。 Okay， so we' gonna encode our class。

To adjacent some data file。Okay。Is that clear because we don't have the slides for that one， b？

Is that clear？Okay。So。Give me a second。Take a look at the settingss。Okay。

 the settings view model model settings。Here you go。

First thing I want to do is create a computer variable。 It's named Json。

And the type should be the optional data。Okay， just four hour later， like we later。

 we're gonna use this data， which， which is gonna be。Use this variable。

 which can be more convenient for us to， you know， do things。

So this json thing is gonna utilize the Json encoder。Okay， let me show you the syntax。 Again。

 I' gonna use the try with question。So I'm gonna to say J some encoder。And那个能 encode code。Myself。

Okay， again， we're going have some warning， he says。

It requires the settings conform to another protocol called encodecodable。

 Last time we introduced one protocol named as decodable， because we want to decode that。Cls， okay。

 this time， I want to do encoder。 So I have to be encodedable。Incoable。

so you can see the warning goes away。Now， when we access the Gson， this computer variable。

 So were gonna try to decode ourselves and return something Its called optional data。

Ca we use this try with question mark。When the decocode process actually， like maybe you have some。

Something goes wrong。 Okay， it returns a new。 Okay， Otherwise， it just return the data。 Sorry。

 optional data。 Okay， is that clear。How， define you find anything。Okay。No。

 we may want to define another thing。So what if we want to just pass a。Data。In okay。

 and trying to initialize， which is gonna create initializer for these settings。Cls， so sorry。

 settings strap。 Okay， just take a data and passse the data。Okay。And well， use the past value。Okay。

 so we can define a initializer， but this is gonna be a new syntax。It takes the Json。

 which is gonna be a data option。Okay。So this one is a new syntax here。Well， we。

 you guys have seen all the initializer before。 We just say in with a pre after that。 Okay。

 this time I say in with a question mark and followed by the pre。 So this is。Fllable initializer。

In this case， if something goes wrong in this initializer， I can just return new。Okay。

 so by using this initializer。The return type可 not be。An optional of settings。O， instead of settings。

 when we call the initializer。Okay。Now， we have the Json data。 in this case。

 we're gonna use the Json decoder to decode the。Data， okay。Let's do some arrow handling。 actually。

 un wrapping here。 The first thing is Json is the optional data。 So I want to take the value out。

Okay， so if the Json equals Json。Okay。And also， if that settings。Equals try with question mark。

 I say Json。Decoder。And decode。The Json data here。でいた啊。These。Okay， let's take look at this。だ。オッケ？

Is that clear the syntax Last time we briefly talk about the chaining of the last statement here。

Is that clear why it works or why not it works？I that clear how we use the So if all these things。

Haveens correctly。Okay。just gonna。啊。So if， if you want to go into this branch。 Okay。

 we have to make sure first thing is the Json is contains some valid data。 And also， this try block。

 this decode function actually works properly。 Okay， without any warnings。 Okay。

 without any throw exceptions。Okay， is that clear？Now， the thing。

 we should always so Let's take a look at the warning。 Yeah。

 she says the settings should be conform to the。The， let's see the deco， the decodable protocol。

 which we already see that before。 So we have to convert this to decodable。Okay。Now， in this case。

 I just say self equals this setting。go。Okay， you can take a look at the type of these settings。

 Okay， it's， the type is settings。 Okay， I can assign this settings to self。Is that clear？Okay， now。

 otherwise， I'm just gonna return you。 It means something goes wrong during the initialization。Okay。

No， another thing I have to mention， yes。When you have something。

Well same time should be incodable and decodable。 You can just say codeable。 Okay。

 codeable just some type areas for。In， incodable， anti decodable at the same time。Okay。

So this coable stands for two protocol， is that clear？Allright。No， see。

 so we already have our settings。 Now were gonna modify our settings。Vimod。Okay。

 so you can already see。 I have three functions here。 So first one is gonna loading settings。

 So I'm gonna save settings。 and second one， the third one is gonna remove the。Settings。Now， we also。

 I also declare a key which is gonna use to associate with the data we store in the default system。

Okay。So for the load， So first， we're gonna finish this load settings。Okay。So for the load settings。

 first， I can say settings。Json， that's a user。Defose， okay， we're gonna access the singleton。Okay。

 say does standard。 Okay， Im gonna store an object。福 key。Sorry。

 we're gonna retrieve the data from this key， which key is gonna be the settings  file key。Okay。Now。

 we also gonna do a type conversion to convert it to a data。Okay， actually， in this case。

 you have a convenient call。 just say data。 Okay， but in this case。

 you just gonna demonstrate you guys like how to use the object and how to do the type conversion with the ask keyword。

Okay。So by doing that， we have a。Type of。Optional data。Okay， now we can。

Set our settings with the setting with the new initializer we define before。 Okay。

 so this initializer can take a optional data。Okay， which gonna be our settings， Jason。可 봤을 good。Now。

 it can also this one， this initializer， actually。Can be new。 Okay， so we。

 again gonna do some error tracking error handling here with new coalescing operator。

 So if this one actually returns new， we're gonna fall back to a default one。

 which is gonna be just a default initializer。Okay， initialize all these things by default， okay。

Now I can。 now， let's move on to the next function， which gonna let us to actually save settings。

 Okay， and it takes the settings， which is gonna be optional settings。 So if。I see。If the settings。

If user pass valid settings in， okay， I gonna actually store that settings with again。

 user default or standard， you can use the set。Okay， set the new settings here。 O for the key。

 gonna be also be the settings 5 key， just some string I defined before， okay。Otherwise。

I'm just going let's copy paste this in actually。Otherwise， I just gonna。呃， safe。Our settings。

 which is in our view model。Okay， so if user pass some settings in， I gonna save that settings。

 Otherwise， just gonna save our default settings in this view model。Okay。

 so we finish our save settings。 Of course， sometimes you may want to remove settings from the default system or remove the data from the default system。

We can take a look at the code。 Again。 you have this function call as remove object。 Okay。

 you can give it a key。Okay， you're gonna remove the data。

 Removemo the object associated with the key。Okay。Is that clear so far？Okay， no。

So you already have the load settings thing and save settings。 Okay， so first。

 you want to load the settings in the initialize。 So when you initialize this view model。

 you want to load the settings。So I can call this low settings here。And， of course。

 when you actually change something， you want to save settings。Okay。So for example。

 take a look at this four computer variables you guys created before。Okay。So you have a set。

You have set here。 So when you set a new value to these settings， Okay。

 I want to call the save settings here。 Okay， In this case， I give them nothing okay。

She gonna save the settings in this local field。 Sorry， in this local。Lo settings in this view model。

Okay， so I just copy paste several times。そセンスないさん回るしてよって。So it looks like that。

 So when you set some value， you're gonna save the you're gonna call the save settings， okay。

Actually， you can reduce the code redundancy by using the combined framework。But well， again。

 we kind of run out of time so we kind skip the combined framework。

But this is also working version just a little bit stupid because you want， you can you can do lot。

 you kind of， theres lots of redundancy here。But it's working。 Let's take a look at this。Now。

 for example， I want to change the title， like the example I say。Oops。H。Let's take a look at this。

Second。Ses。Well， I didn't see anything wrong here。Spot any arrow here。

One of type is not really inable。 work cannot be saved to the。User default system。Okay。

 let's try and。So。For example， I want to disable this thing。😔，Ha。

Let's go back to this settings view model。嗯。And let's see。啊， call其。就像啊yes， exactly。Wait。

 so setting the J。 Yeah， exactly。Yeah， thank you。 Ca we want to actually save the。Data， okay。

 instead of this class。Okay。That's why we defined this Json computer variable before。Okay。

 now let's take a look at AC。So， for example， I can modify this I say what。And， of course。

 you can see all these things kinda synced up。 Okay， but what if I want to， I kind of。Q our process。

 and reopen that。 You can see all these things get persisted。All right，It's a progress， okay？Now。

 of course， actually， there's something else you can use。 iss called。It's provided we by the Sw U I。

 It's called tap storage。 Okay， again， it's a wrapper around the user default system。

And give a name here。 You can see， for example， this time， I'm gonna。Save the， maybe。

Show that preview， this bullolean。 first I can get rid of this bullolean。I'm gonna save this bullet。

With。This thing。Okay。Okay， with this at app storage。 Okay。

 essentially just a wrap around the user default system。

And they can achieve something similar to that。 Okay， so it can save you lots of code。

But I'm just gonna stop right here so you guys can look up the documentation of this tool。

 It's called app storage。And correspondingly， there's another one called scene storage。

But that one is gonna be some。Kind of useful when you comes to the development of iPad software。

 okay。

![](img/3f3b5fae20bb6841d68a3ab8ad7af833_7.png)

Now， let's go back to our slides and give a little。



![](img/3f3b5fae20bb6841d68a3ab8ad7af833_9.png)

To talk about the databases。So there are three options you can。Try。Okay。

 first one is called core data。 and this is kind of Apple's database management layer。

 which is built on top of SQL light。O， and it provides more features there compared to the vanilla s light。

 And you can take a look at the officialient documentation if you are interested。

And the core data is not exactly a database。 The database is still a SQL light。

 but core data provides a like richer interface to and more features。 And， of course。

 you can just go with SQL light， if you just。😊，Kinda do things simple。 Just do， do simple things。

 Okay， and you can also try the run， which is the third party library who on the Github。

 And it's quite awesome library to do the database thing。😊，And that's all for today。All right。

 so you guys in two days。

![](img/3f3b5fae20bb6841d68a3ab8ad7af833_11.png)