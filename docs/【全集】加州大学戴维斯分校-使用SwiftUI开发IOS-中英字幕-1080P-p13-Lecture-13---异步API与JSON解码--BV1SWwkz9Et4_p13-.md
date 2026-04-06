# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p13-Lecture-13---异步API与JSON解码--BV1SWwkz9Et4_p13-

![](img/f88ed26aeb88857c244733fac57c99ce_0.png)

Okay， so last time we went through some kind of introduction of。The Web API part。

 So we do introduce about like， what's the Web API， What's the rest for API。

 based on definitions on terminologies。And。And we also introduced onestruct called URL last time。

 and it has a commonly used initializer。Which takes a string。 Okay， But thing is。

 one thing you need to keep in mind is it returns a optional。 Okay。

 the return type is optional of URL。 So you have to do some error checking， you know， error handling。

On that， in case the string of capacity is not really a valid URL， okay。

Now let's take a look at another thing called URO session。

So the UR session is a class defined in the standard library， in the core Foundation library。

And it provides an API for downloading data from。And upload data to the endpoints indicated by AUL。

Okay， and it's from the official documentation。 It's kind of the official definition for the URL session。

 Okay， and you can also take a look at the。The document from here。Now。

 take a look at the cool example。 Let's see how we actually can use the U and U session to。

Create to actually initiate a Web API request。 Okay， so first thing you're gonna do。Here， again。

 we take an example of the endpoint we used before。

 which kind of returns on fun fact about cats okay。And you first need to create a URL。

By doing something like this。 Okay， and I also did the type an here。

 So you can see that URL is an optional of URL class URLstruct。오케이。And， of course。

 you have to do some error handling。 In this case， I do the if light binding。 Okay。

 to unwrap the optional data。 Okay， so we have the valid URL。

 which in this case is not an optional anymore。 Okay， it's a URL。Okay。

And we can call this URL session shared do data， which is so the shell is a singleton defined in the ST library。

 and you can call that。You can get a single turn out by called dot shared。 Okay。

 and it has a function named dot data， which can in initiate the URL the Web API session。 Sorry。

 Web API request。 Okay， and it takes an URL。Now this the data function。Can throw。 Okay。

 just have to market as try when you actually call that function。

 And you can you also see this keyword await here。 Okay， so don't worry about that one yet。

 we will get to that。And the。So I clear above with the general syntax here。Or maybe and also。

 there's one thing here。 we use pre to。Kind of。En close two different types。

 it's called a tu pole on wrap， I believe。So the dot data function value， returns two variables。

 as a tuple。And we can use this syntax to unwrap this tuple。 Okay， so it has two elements。

first one is the data， and second one is the response。Okay。

 and you have to do the do try cache block。 Well， in this case， Id just use try。 Okay。

 so I'd have to do the do do and cache statement here。 Okay， and also。

 you can print thearrow in the cache。Branrench。Okay， so you can see this。

 there is a special variable named named asarrow。 Okay， again。

 it's created by swiftif and inject into your environment。 Okay。

 you don't have to declare that variable。 It's here。 Okay， in the， in the cache branch。

 You can just print that out。😊，Okay， is that clear？Alright， now let's take a closer look at the data。

 the do data function returns。Okay。It it returns two things。 First is data， and the type is。

The data is capitalize at D，And the data actually contains the full information of the payload。

You' get back from the endpoint when you actually access some endpoint。

And it's in the form of a by the array。 Well， it's not exactly by array。 but it's some。

 some sort of form of by the array。 Okay， and later we will you we will pass the data， this variable。

 Okay， and to get information from that variable。Now， the next。

The second element returning in that tuole is called response， the type of this URL response。Okay。

 and it contains full information of the header response returned from the API call。Okay。

 we can use this variable to do some。Kind of。Preliminary error checking， for example， let me。

 We can check the response code。 So， for example， if it's 200， it means well we have a。Good action。

 Okay， that action actually happens。 Okay， if it returns maybe 404。Well。

 there might be some error here， okay。Now， let's take a look at how we can。Pase thats not。 Yeah。

 it's parse。 we can pass the data Use the data and pass it to the string。 Okay， to a string。

 So the string has the stringstruct has in another initializer， which can take two arguments。

 First argument is the data。 Okay， the second argument it takes is encoding。 Okay。

 but like usually you go with the D for U TF 8， buts about text encoding。Okay。

 so we kind of skip that part about the text encoding here。 But if you are interested in that。

 you can go go online。 Okay， I search some information about the tax encoding。

 But usually you go default1 is U to F 8。And。This initializer， again， going to return an optional。

Okay， the optional string。Okay， so you have to do the error checking and unrapping on that。

 And you can print the result In this case， it just， it just gonna return something like that。 Okay。

 this is kind of the payload you saw before in the browser。 Okay， when you access the。The UL。Okay。

 is that clear？So far so good， okay。Now， so we have the data and in the previous slides we do parse that to a stream But the thing is we don't just want a stream。

 actually， we want an object。O。Now， how we actually can pushse the data to object。 And in this case。

 we do create an extractstruct before， which name as cat fat。Okay。Oh how we do that？So I。

Took these twostruct， which defined before。 Okay， still remember that this two one。 these two things。

Yeah， the first one is status and second one is cat fact。 Okay。

 it's two structure I defined before in the previous slides。And this is the API call。 We the API。

 sorry， the Web API request we initiated。 Okay， with the try await thing。Okay。Now。

 let's take a look at this one。 There is something called Json decoder in the Sw。Okay。

The purpose of that is。Decoding some。Data。Well， essentially it should be some data in Json format。

 Okay， and convert that to an object or several object， like an array of objects。Okay， in this case。

 the decoder， we can。Inly， the Json decoder。In this syntax。

 and it has a function name as stop decocode。The do deco takes two things。 First one is a kind of。

Actually， it takes， first of all， it takes the particle。 But anyway， in this case。

 you can just take a look at the syntax， basically say ca fact do self。Okay。

And it says a second argument is the data。 So essentially， you pourse the data。Into an object。

Which is。Well， a cat fact struck。Okay， and again， this decocode function can throw things。 Okay。

 so you have to do some error checking with try。Okay。Is that clear it also good。

 And you can see the the result we get here。 I did an type an here is it's cat fact。

 It's an instance of the cat factstruct， factstruct， okay。Now， the thing is it won't work。Okay。

 the compile can give you some error。 It says instance method blah， blah。

 blah requires the ca fact conforms to decodable。O。So the issue here is。

 even though you tell the swift to decode or parse the data。to the cat factstruct。

The thing is the switchs still don't know how to actually map the Jsung string， the Jun fail。To the。

 to the extractstruct。but I can achieve that easily。Take a look at this thing。Okay。

 we conform bothstruct。The status structure and cat facts struck to a particle named as decodable。

And that's it， actually， so we kind of silenced the warning， okay？No。

Take a closer look at the decodable protocol。So it looks like some magic。

 so you conform into the coldd War and it works。However， it's not magic， so。

First thing I have to mention is as long as all fields in astruct or class already conforms to the decodable protocol。

 you don't need to do any special， anything special。Okay， you don't need to do anything additional。

Additionally。So in this case， you can see well actually you can infer that。The Boolean。For example。

 like the Boolean， the integer， the string。 Okay， they are actually already confinedent to a decodable。

 which is which is implemented by the standard library， okay。

And that's why when you just say the ca factact conent to decodable or the status struck conent to decoable。

 and it works， okay。That's the reason。So as I mentioned before， there are also lots of。Building type。

 for example， for string time zone。On sign int， which is called U in URL， U U I D integer float。

 double bluean and more。 Okay， they are kind of already confirmed to decodable protocol。

 which is implement standard library。 so you can use that easily， okay。

And you can take a look at the URL below to see the full list of。

NowWhat kind of type or conformence with thecode will， actually， I can't show you even right now。



![](img/f88ed26aeb88857c244733fac57c99ce_2.png)

Alright， so when you're trying to go through the document， for example， in this case。

 I want to see what kind of other classes or other structure that conform to this one in the stand library。

 Okay， it can go to the bottom。 Actually， not the bottom， yeah。Let me see。 Yeah， this is the list。

Okay， you can go to the section， says conforming types。 Okay。

 and all these types listed in that section is a type which is already conform。

 conformed to that protocol。 Okay， that's how you look at the document。



![](img/f88ed26aeb88857c244733fac57c99ce_4.png)

![](img/f88ed26aeb88857c244733fac57c99ce_5.png)

Now， so you may also ask， ask like。So what happened if we have some customer struck？Which well。

 is now。It's not possible to conform to decodable like automatically。

 So you have to implement this thing， this initializer。Okay， for thatstruct。

But we're going to skip that part。Okay， so you basically have to input another additional。

Initializer to tell the swift how to actually decode these things。



![](img/f88ed26aeb88857c244733fac57c99ce_7.png)

Okay， so just give you some concept of that。Okay， now， let's actually move to today's topic。



![](img/f88ed26aeb88857c244733fac57c99ce_9.png)

So。First thing we're gonna discuss， like why we actually need the ay await thing。 Okay。

 as you may see the previous slides， we have some keyword， like a weight。 Okay。

 when we apply away keyword before some function， that function actually is a a sync function。😊，Okay。

 and today we're going just briefly talk about like why we need these things。 Okay。

 our in a world in a swift world or like in general， in programming， okay。

And basically a teaser for the acing away concurrency model， and we will go to the detail next week。

And also， were gonna create the image gallery view， which is the。Well。

 if you have checked the reference app， you can see we have the inspiration view。 Okay。

 and they can pull up a different quotes， which is gonna be your last assignment。 And today。

 we're gonna display all different images。And we call that as image gallery view。Okay。Now好。

Before we actually get into the aInc weight， there are some notes。Okay。So first。

 when your app starts， okay， the system will create one。 Actually， it's not 100% accurate。

 So system actually gonna create this multiple threads。 But for your app。

 you can only see one thread， okay， which is usually called as mean thread。Okay。

 and that's where it's used for your app to run code。Okay， so for your app， all the thing。

Is happening on the main trend。Okay， just one thread。Okay。

 and all your updates and rendering happens in the mean thread。Okay， and all the codes you've。

 you've been written so far were seen in this class。

Actually are being round in the being run in the one single thread， which is limiting thread。Okay。

And actually， all user interactions such as gestures。 when you tap on something。 Okay， or。

 when you drag something， when you scroll the scroll view。 Okay。

 that thing actually registered and received and processed in the mean thread。

All these things are happened。A happening in the one single thread。Okay。

 and that's the defaultforware， which is also called mean third。Now。

 let's take a look at an an example here。 So for example， we have this mean thread in this case。Okay。

 is that visible to you guys？There is a kind of fluish for。

 So let's assume it's our main thread for our app。Okay。So now， for example。

We have a new task to do for the mean。 So we just start our app， we just user。On your phone。

 click on your app。 The first thing you're gonna do is render the content view。 right。

 Well in our case， we also call that group view， which is kind of entry point of our app。 Okay。

 so trying to render this thing。 So this is the first task， the min thread gonna do。Okay。No。

When user click on the inspiration view，You're gonna try to render the in inspiration bill， okay。Now。

 when we pull up the inspiration view， what are we supposed to do。 Okay， just imagine。

 like just assume we are in the image gallery， which to display all different images。

 Okay from some Web API。 So the our code gonna。Initiate some Web API requests Okay。

 and trying to load the image from the remote server。Okay， however。

 this process is gonna take a lot of time。 at least well。

 compared to all this internal logic happening behind the scene。 Okay， because Web request。

 Web API request usually takes quite a some time， okay。Now， for example。

 when you just randomly click on the inspiration view and open up the inspiration view， okay。

And maybe before you actually finish all the loading process， you were just trying to。

Dismiss that view。So user may can trigger some tap gesture。Maybe trying to close that view。

 so what happened。The Min thread is still waiting for that。Web API request。Okay。

 so it's kind of blocked。So at that time。When user are trying to maybe close that view or trying to scroll。

 Okay， your U I is。Frozen。Okay， it can freeze your Ui。Okay， so that's a problem。 okay。

 when everything。Is running in the mean thread or in the one single thread？Okay。Now。

 let's imagine we have some function which called aync functions。Okay。

 so when we have acing function again， this time， user open up the inspiration view。 Okay。

 and trying to and the inspiration view gonna initiate some Web API request。 But this time。

We have a async version。Of loading images。 Okay， initiating Web Web API requests。 In this case。

 this function gonna be run on some other background thread。Okay， so it won't。 It won't block。

 block the mean thread。So right now， for example， user， again。

 click on something or maybe trying to dismiss the inspection bill。 It still registered。 Okay。

 and received and process in the mean thread。 And your。

 your U I are gonna be responsive in that case。Okay。And now。

 what if you have finished loading all the images？You want to actually display all these images。

In your in your UI， okay so that task should be moved back to the main thread。Okay。

 should be moved back into to the main thread。 And this time， you're gonna update your U I。Okay。

 and there's one key thing have to keep in mind is。

Everything that involves updating U I should happen in the meantime。Okay。

If the you are updating thing happen in some know background thread， it gonna be some well。It's。

 it's undefined behavior。 It might be some error。 It might be some warning。

 but it's undefined behavior。 Okay， so it can be little it can cause a lot of trouble。

 So in this case。You have to。Update your UI in the main thread。 And later。

 we're going show you how to do these things， okay。So this animation， this illustration。

 is just some high level conceptual introduction to how a think of it。Kind of。Works behind the scene。

 But the thing is， actually， acing weight is a kind of。They are way more complex than this thing。

So this is this scenario does 100% reflect the actual。A case happening behind the thing， Okay。

 so we are get to that next week to talk about the concurrency model。Now。

 there are still few more comments on the keywords and syntax when you are using the Async weight functions。

Okay， so for example， I have some function to implement。And the signature looks like that。

 for example， we have the one function， the first function name as get editorial images。Okay。And if。

 if we want to define this function as a， as an asy function。

 we have to mark that with the asyn keyword。 Okay， and the keyword go after the parameter parameters。

 But before the return type。Okay， is that clear。 And when you define a ay function and you want to call that function。

 call the a thing called any asyn function， you have to put the away keyword。Before的方式我 call的方式。Okay。

Any questions so far？你啲。Okay good， okay。Now we're going to jump to the demo。

Like on demo to see how we actually add files to create our image gallery view。Okay。

 and were going majorly。Work on four things， four files。So first far， we're gonna work on its model。

Okay， we're gonna still again， follow strictly。 follow the MVM design pattern。Okay。

 so we're going to create our model， create our view model and create our view， okay。

So first thing we're gonna work on is model， which is a data structure to representing the kind of the image or thestruct we fetched from the remote server。

 okay。And the second thing， we're gonna create a oh， something called service。 Okay。

 and the file then gonna be image gallery。 So API service。 And in that file。

 we're gonna define some static function。 and that function gonna initiate。So URL。Some， oh sorry。

 some Web API request。Okay， and load the data。Passe the data。Okay。And for the view model， well。

 for the view model and view， you already know their kind of definition。Is that clear？

Any question on the view model and the view thing。So what kind of job they gonna to do。Is that clear。

Okay， now。Let's jump to the API。 we're gonna use today to fetch all the images。 Okay。

 so today we're gonna use the onsplash image APIs。 Okay。

 and onsplash is kind of the image provider to provide lots of image。



![](img/f88ed26aeb88857c244733fac57c99ce_11.png)

And that's kind of。Neat。

![](img/f88ed26aeb88857c244733fac57c99ce_13.png)

So let's take a look at the URL are output here。 Okay。

 so this is the developer page for the onsplash official。Website， okay， and for the onsp is kind of。

We organized API。 and you have to， to， you have to raise a account and apply for the usage of their API。

 Okay， but for your assignments， youre just gonna directly access the endpoint。 Okay。

 So you don't have need to all this process。 But in this case， I already rest this the account。

 and do apply。To be able to use them。Where's my。Give me a second。Here we go to use them。

 not this one。Okay， to use them APIs。 Okay， and already open up some。Document。Okay。

 for that API going to use。 Okay， so when youre working on some Web API things。

You gonna rely on some third party libraries。 Okay， third party service third party。Platform。

 so you have to go to the documentation。And to see what kind of thing you're gonna do and what some what are some。

Requirements and instructions you have to follow， okay。Now， in this case， for example。

This is official documentation for the onsplash API。Okay。And for example， here。

 you can see it says the API is available at this URL， actually I can。Okay。

 so this is basically the base， the endpoint we're going to use okay。So different website。

 a different web API server had different documentation styles。 So you have to， you know。

 take a look at that。Okay。And also， one thing I have to mention is for the onsplash API。

 will scroll down you can see it requires an authorization。Okay。

 so you're gonna say when you actually want to initiate some Web Web API request to us。 Okay。

 you're gonna have to pass something called client I D。 Okay， just follow the instruction。 Okay。

 and actually， I already have the client I D when I apply for their account。Okay。

 so I'm gonna show you guys later， okay。So this is the kind of format you usually you should go with when you initiate some URL request。

 okay。Now， today， and actually， this is the access key and secret key I have。 Okay， but well， I mean。

We actually do your own app。Don't leak these things。 Okay， keep them confidential。Okay。Now， today。

 let me first show you guys two API endpoints we're gonna use。 Okay， first thing is called。Photos。

 okay， and you can see the description here。 Okay， it basically returns on editorial。

Feds or images放 the APIO。And the next API we're gonna use is just generate some random images。Okay。

 this is two A we're gonna use。Now。The first thing we're gonna do。 still remember。哦。

We're gonna create the model， okay。And recall from the last lecture。

 when we talk about the mapping between Json and。The， the swift object。So。

What kind of thing you're gonna to do when you're trying to， know， create your model。Anyone。好啊。要。你听到。

Yeah， go through the API document。 actually， you have to check the payload。Okay。

 you check the payload。 So you check the Json format， which can be returned from the API。 Okay。

 and you create astruct。Okay， that is kind of similar to the structure， to the。

 to the structure in the Json format payload。Okay， and usually that kind of payload can be listed on the their official document。

 in this case， for example， in this editorial feed endpoint。

 you can scroll down and you can see there is some。Example， okay， there's some possible。

Return payload here， okay。And actually， I haven't gone to too detail about this Json format。

 But usually when you see a curly bracket， it means that stands for a kind of object。Okay。

 and when you see some， you know， square bracket， it means。ItIt's kind of like a。 Okay， it contains。

Multiple objects。Okay， in this case， let's focus on the。Cured bracket here。

 So this is the image object， image gallery object we're gonna use。 Okay， we're gonna map。

And the API actually returns multiple images。So is that clear？

Hard to kind of reason about the JO format。Okay， now let's put things side by side。Oops。

 still too big。No。Anyway。So let's go back to this thing。 Okay， and in our Xcode project， Okay。

 we're gonna open up。 actually， we're gonna create a new file。

 new swift file name as image gallery does Swift， which is gonna be our model。Okay。

 so I already have that file in this case。 Okay， so we're gonna create a chart。Okay。

 and name as image。Now。In this case， we're just gonna use two things。 Okay， first one is the I D。

 Okay， use the I D provide from the remote server。 Okay， and second things is the。

Let me see this should be URL。Here we go。 This is U。 Okay， and all this U is the image。

 the U to the image we want to use。 Okay， so you can see the onsp API actually provides。

Kind of all different。Image with different size。Okay。

So we can fetch different image image with different size。Okay， and all these other fields。

 we ignore them。 Okay， if we want to use them， you can put that into yourstruct if you want。 Okay。

 but in this case， we're just gonna ignore ignore them。 Okay， so now we have to map 2。Fields， okay。

 first fields is name as I D。Okay， and can take a look at the example you can see the。

The type should be a string。Okay。Now the next thing we're going to focus on is the URLs。

And you can see the U， again， is a nested kind of object。Okay， so it starts with the。Crely bracket。

 Okay， so we're gonna create as before we did with the structure status。 So recorder。

So we're going to create anotherstruct name as ULs。And this time， we have several fields。

First is row and4 and regular， which is basically mapping all these fields in the document。Okay。

 regular。So。Okay， and their type is string okay。So this is some kind of syntax you can use to save you some typing。

 Okay， just separate or different。Variables with comma。Now， in this image gallery， again。

 we're gonna use this URLstruct。 You can see let name as， let's see， name should be the URLs。

Okay and the type gonna be Us。Okay， is that clear like why we have to do things like that。

 why we have to create astruct in this case。你开先。Okay， now， so what's the next thing we're gonna do。

So later， were are now try to decode the JO to thestruct。But it will have some problems。

 so what kind of protocol we're going to conform in this case。Com on。You just went through that。Y。

 we're gonna go to go with a decodable protocol。Okay。

 so the URL should also conform to the codeable protocol。Okay。And also later。

 we're going to loop through the image gallery thing， so I just confirm。The structure to identify。

And in this case， you can see we don't need to provide the implementation for the I D anymore because we already have the I D。

And if you still recall from the previous lecture， when you talk about the stable and unstable I。

 and in this case， you can see the I D is a stable I D。Because it provides from the remote server。

 and usually it don't change。Okay。Is that clear so far？Oh good， right？Now， after we finish the model。

 okay， actually， let me show you something more before we go。Beyond this thing， so。

So this image gallery stands for each individual image we return from the remote server。 Okay。

 and we're gonna to use an array of image gallery。A lot of times。Okay， in the following codes。 Okay。

 so you' gonna see this thing like the。Aray of image gallery a lot of times。 Okay。

 and you can actually save you some typing by doing some type A D S。Okay， so for example。

 I can say type A S images equal equals to this one。Okay。It essentially means this images。 Okay。

 it's a type。And the type is gonna be， essentially。Equivalent to this one。 Okay。

 we just create a type Ais， as the name suggested， okay。So they are exactly the same thing。

Now let's move to the next topic is how to create a service。Now。

 I already have the folder name as service， and I created a。File， okay， with some。

Template here is named as image galleryery API service， okay， it's a class。

And I already had defined the endpoint， which is as a document listed。

 This is gonna be the end point。 we're gonna access。 Okay， and it also has a field as client I D。

 And this I D is the I D I obtained from the developer， the developer portal。 Okay。

 when I apply for their， you know， the usage， API usage。Okay。

 is that clear why we need these two things。I mean。

 the document states we have to use the client and D， and we follow the instructions。

And I created two。Comp variable and static computer variable in this case。

And let me make you a full screen。 And you can see these two。URL is essentially。Well。

 iss equivalent to this thing， for example， Okay， you fetch all the editorial feeds。 Okay。

 according to the document。Okay， is that clear？And this one is going to fetch a some random。

Images from the API。Okay， again， it's kind of。According to the document， I do these things。 Okay。

 you have to always refer to a document。And you can see also， I use the queries here。 Okay， and I。

 well， when I go back to the document， I can see， well， the document say I can provide a account。

 Okay， and I can specify how many image I want， I want to get from the remote server。iss that clear。

Okay， now let's define these functions。Okay， so we can have two functions。

First is called get editorial images。 Okay， essentially return some images from this。M point， okay。

 and the second second。Function is gonna be just guess some random images。 Okay。

 and they both call call another function called F results。 Its kind of generic functions。

To return to fetch data from A endpoint and return the images， okay。Is that clear so far？Okay。

 now actually implement these things。 So we actually just gonna implement this thing。 Okay。

 fetch result。 Okay， in this function， we gonna initiate the Web Web API request and get the data。

 do some error handling， pastse the data and returns all the images， okay。

And are you guys clear about this an type annotation here。

So we just did define a type A for the images， which stands for an array of image gallery。O。

 and it returns an optional。Okay。Let's finish up this function。So first thing we can to do。

Is to get a URL。 Okay， so the end point I passed is the stream。Okay， I have to get a URL。

 So I say URL。With the string initializer。 and I'm gonna pass in the end point。Okay。Is that clear。

Now， the thing is it returns a optional。 Okay， so I have to do some error checking。 And in this case。

 I gonna do a gotette on wrapping。Still remember the godless syntax。Okay。

 so what if this URL is kind of the maybe returns anew means this string pass is not really a valid URL。

 Okay， so you're gonna do the else branch and see just gonna print some error， maybe say。Invalid。

That's it and I'm going to return now。New， okay， that's it。

 So this is first step we're gonna do with the error handling。 Okay。

 the next thing is we're gonna call the away function。On the URL session。 Okay。

 we call your session does share our data Okay， and we。Take put the URL into that one。 Okay。

 you can fetch back the data back。Okay， and you have to mark that with the try。 And in this case。

 I'm gonna demonstrate how to use this try question mark thing。Okay。

 so when is it get when you ask you successfully， it's gonna return the data。

 If it's not like throw some exception， it's gonna return the new。 Okay， and in this case。

 I just gonna again use the。And unwrap these two things with data and respond。Okay。

 and take a look at this things。Is that clear how syntax work in this way。

So if this one throws an exception。This one gonna be new。 Okay。

 and you're gonna go into this branch to do some error handling。 Otherwise。

 you're gonna bind this to T to data and response。Okay。Now， in this case。

 maybe I can just print some other  error messages say maybe fell two guide images。WhateverAnd again。

 I can return now。Okay。No。Let me show you how to do some preliminary error checking by checking the status code。

 status code return from the API， okay， so。The first thing is， again， I'm going to use car let。

 and Im going to declare a variable， said HTP。Yes。Yep， here we go。 And we have this response， right。

 But this response is a type of URL response。 Okay。

 and we're gonna do some trick like this to convert that to the H T TP U response。

So the S keyword here is a new thing。 Okay， you basically do some implicit type conversion。Okay。

 so I treat this thing as an U H TP U response。Okay， and this question mark， if。F by the S。

 essentially means if the conversion doesn't happen correctly。 I'm just gonna。Give a new。 Okay。

 that's why we need use the garliclet in this case。Okay。

 and SQ will usually use on some type conversion when you're trying to upcast or downcast things。

I guess familiar with Upcastsa Duncast， it's kind of part of ma thing regarding the year。You know。

 the inheritance。It's about a orient programming，And in this case， Im gonna change the gat。 Okay。

 again， this is new thing。 Okay， I can change the gat statement with a comma。 Okay， see in this case。

 I can say this one， the HP HP response variable， this variable。 I just got it has a status code。😊。

Okay， so if is 200。Means okay， why it's good。 right， so nothing bad happen。 Okay， so otherwise。

 so if any of this。Sament here。 Well， goes wrong。 just gonna fall back to this else branch。 Okay。

 and I can print some arrow。 But in this case， that's just gonna return new okay。Now， yes'。

So finally， we can to， we can try to pass the data。 Okay。

 so I just type this thing out because we are running out time。 So we have Json encode。 Okay， De。

 sorry， and to decode this。Data we just get before。 Okay， and we got thecode is to a。Images thself。

Okay。This image represents the array of image gallery，No。So if nothing bad is happening。 Okay。

 so I just gonna return that thing。 Otherwise， if I catch some error。

 I'm just gonna print thearrow in this way。 Okay， and eventually， if something goes wrong。

 I'm just gonna return you。O， otherwise， I can return early， okay。Zec cl。说花。Okay。

 now let's move back to next thing is our view model。 Again， I have some code here。

 So this is our view model name as image gallery view model。 Okay。

 and confirms conforms to the observe object。 Okay， and then we're gonna have two published。

Fs first is editorial images and second one is random images， and their type is images。

 which is again， an array of image gallery。Okay。Is that clear。Alright。

 now let's finish this two arguments。 sorry， these two functions。

 First one is load at images and the second one is load random images。 And in both functions。

 we're gonna call that API service。 We just create in our what's that called the image gallery。

 API service class。O， and， and all these functions that we're gonna call is a static function。O。So。

Now we' going to call the function from the let me see image gallery API service。诶啊死。

Gather the editorial image。In this case， we're gonna mark it with a weight because this one is an asy function。

 Okay， so when we call that， we have to mark that as a weight。Okay， is that clear。

And it returns something， it returns images， well， an optional of images， okay。So。We can。

 again use gotette。 So results， for example。 So if that one。If that one returns new。

 it means something goes wrong。 Okay， in this case， I just do not。 I just return。Okay， so otherwise。

 we're gonna have a valid results。Okay。And if we have value results， what are we gonna do， Okay。

 were gonna assign this value results to our。I超 image。Okay， again， they are exactly the same type。

 So the results it returns images。 Okay， an array of image gallery。Is that clear so far。I see。

Car let else， O。Ss。Here we go， is that clear or no， well， again。

 you can do something similar here when you load the random images， okay？So。

There are actually some some other checking you can do。 So for the， for each aync function。

 actually can be canceled。Okay， it can be canceled。

 but we're gonna talk about the cancel thing later。 but you can do some checking， for example。

 if the task。Is。Canceled。Okay， I can just return。 I just do nothing。 Of course， you can also。

Do this thing。 So like before we assign this thing。 Okay， so if test。Is not canceled。

We gonna actually。Well， do the assignments。 Okay， but thing is when you actually run this code， well。

You cannot give you some wrong time warning。 wrong time error， because this assignment。

 Okay should happen in the main thread。 by that， because you assign this result to the editor image and the editor image is an published variable。

 which you gonna use that to display all the image in your view。 Okay， so you have to move that。

Move this blocker of function。This line to the main thread。Okay。

 to make sure it runs in the main thread。 Okay， how you can do that。Again。

 we're gonna introduce a new thing。 It's called mean actor。Okay， it has a function called wrong。

Okay it takes a closure。I can remove this thing。I can pull this into this one。Okay。

And the main actor is the new concept in the Swif from the last year。But right now。

 you can conceptually think that as some sort of mean thread is they are not exactly the same thing。

 But for now， you can think that as a mean thread。 So by doing that， I can put this line。

To make sure it runs in the mid。Okay。Is that clear or no？Okay， now let's see。 actually。

 let's move to the。Let's move to our view。 Okay， we have our view model， and let's move to view。

Where's our you？View view， view， image gallery view。 Okay。

 so I just skip the introduction of this view。 this scanning code I have is basically have a see object to。

 you know， have our view model。 And you already do that lots of times。 Okay。

 and we just finished the。Funing for the artal feed， O。In this case。

 I gonna load or call the function from the view model。 Okay， when this image， sorry。

 when this view appears。Okay， and you already know there's one。

 There's one view modifier name as dot on appear， right。The thing is。

 when we call a async function here， were gonna use something different。Okay， and it's called。Task。

Okay， and the task takes some code。 Okay， and again， Im gonna call。

So first we have the view model here。So were gonna call the view model dot load。Atarria images。

In this case， I have to put the a weight before that。Okay， so this task。

Its actually quite similar to the un appear。 Okay， it also happens when the view appears on the screen。

O。But the thing is， you are calling the ay function。 Okay， you have to use this do task。Okay。

Is that clear？Okay， so next lecture I're going finish up this and to actually show you guys how to use the async image。

 but for the rest of your last assignment， I believe。You don't need that part of concepts。

 you already't know how to initiate the web the URL request， okay？

So you should be able to finish your last one。After this class， believe hope so， by。

 we not go over this since next Tuesday。O， any question。Any。All right， now see you guys next week。



![](img/f88ed26aeb88857c244733fac57c99ce_15.png)