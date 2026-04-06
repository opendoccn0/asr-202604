# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p12-Lecture-12---高阶函数进阶与WebAPI--BV1SWwkz9Et4_p12-

All right。 See so。Where we were last time。Okay， so we went over the。

Two different versions over reduced， right？Oh yeah。



![](img/2ef72419ba69c057558730b4cc9e7682_1.png)

All。I that Rena？Okay， so we went over like two different versions of reduced function， right？And。So。

 you guys have。Or they have some basic idea about like， what kind of。Behavior， the reduced function。

Half， right， so like how actually calculates things right？Now。Let's take a look at one thing。

So we don't have a like some function like Da sum on the array of individual array of numbers， right。

 So what if we want to define one for the standard library。

 because that that doesn't come with the stand standard standard library， right。So。

What if we want' to do something like， wellow， actually， let me show it first。If you guys forgot。

 the nus is the array of integers， it's array from 1 to 10。Okay。Now。

 so what if I want to do some function call？Nouns do some。 Okay， is's not available yet。

 because it is not like defining standard library。 But what what if we want to create one。Okay。So。

Any idea how we approach this。有。Oh。Yes， exactly。 we need a extension， okay。Now。

 we need extension on something called collection。Okay。And we can have defining a function。 Well。

 first thing， you may notice is we extend our collection instead of array array。Okay。

Collction is different from the array。 Collection is a particle， and array is a concretestruct。

And a lot of things actually conforms to collection protocol like a string。

 So string is like a collection of characters。And of course。

 a conform to the collection because array is a collection of different adamans。哎。

Now we extend on the collection。 We can have a。Function called a sun。 Okay， and returns。Something。

 okay， I'm gonna just。Lets see maybe this sign just say returned in。Now， I just call the reduce。See。

 should reduce this one。On the0 to or the。Anyway， I' going do this one。How the syntax looks like。

Ignore the warning right now， actually， iss the arrow。 ignore that one。

So is that clear for the syntax， So we have thelasting。We did mention about some operator functions。

 like greater than or less than before。 And this plus is， again。

 is a function to find the standard library so you can add two things up。O， it's a function。

 It's the name of the function， okay。Now， in this case。I gonna show you guys the warning， okay。

So以 says。Well， actually， the type doesn't match。 Why is that， because。So for the collection。It has a。

Associate type。 Let's take a look at the document。 I say whether it's actually in the document or not。

Sumped below。Okay， here we go。 So take a look at the section about the associated types。 sorry。

 the so。Ps。Now， you can see there's one type associated type。Name as Alement。Okay。

 so do you still remember the definition of the social type like。What kind of behavior you provide？

It basically like the generic type。But you use this syntax on a protocol。 Okay。

 and let me tell you these elements actually is indicates the type。

Of the individual adas you store in that collection。 Okay， if you have a string。

The element gonna be character。 Okay， if you， you have a an array of integers。

 the element gonna be replaced by int。Okay， during the compilation。Okay。In this case。

I gonna use a spare syntax。 You may not see that before。 I say where， Okay， and use this adamant。

 And this adamant is defined the collection。Vertical， okay。And I do something like this。

 I' going to explain this。Later。Hes got silence this morning and to do something like that actually。

Yeah。So。Essentially， I use this word keyword。To specify some condition。Okay， I said， so this element。

 this type。Has to conform to another protocol， it says。

Like this product actually means this element can be add up。O。Now， as long as this element。

 this associated type in the collection。Okay，Con to this protocol means the adamans in that collection can add like different things up then。

We provide a function， known as song。Okay， and the sun returns。The return type is， again。

 the element， because we will add different elements up， and the result is gonna be the element。Okay。

 is that clear because there are lots of new things？Okay。Now I can't comment out this one。

But this case， again， the compile going to give you some warning。Okay， because in this case。

The reduce actually for the compiler。It kind of expects you to。

Give something well defined the element， instead of an integer。Okay， actually， for every element。

 it has a field name as 0。Okay， essentially means some special zero data for the element。 If you D。

 if you actually go with the integer， it's gonna be 0。 Okay， if you go with a double or float。

 it's gonna be 0。0。Okay。Now， this is the function you will have for the older collections。

So now we have this one， so we can just call the nus the sum。Okay， you can gather。

You can take a look at the result。55， right？Is that there the syntax。All right。Now， well。

 you can take a look at another example。 Okay， actually， let me print out this data entry here。 Okay。

 so data entry here is essentially just the。嗯。Do I still remember the data entrystruct。

Okay that's the definition。 That's the definition here。 So the data entry basically has two fields。

 Well， first one is index。 second one is a flag， which is a boan Okay。

 and we also have a data entry array， Okay， which contains 10 or actually。

11 data entry in that array， okay。And for the。For the first five elements in that array。

 we have flag as false。 and for the rest of the elements， we have the flag as true。Okay。Now。

 let's go back to this one so you can take a look at。This syntax actually it does。

It does nothing meaningful， but it kind of the just demonstrate the the usage of reduce。

 You can just take a look at that and try to reason about like， what kind of behavior you has。 Okay。

 and that's it。As long as you can understand that code。

 you I assuming you're good to go with the reduced function。Okay， is that clear？Okay。

 now the next topic is about the map。Okay， the map is， again， is quite similar to the。

 the future function， the sorter function， the the reduced function。 Okay， it's kind of the higher。

 higher order function that can take another function to do some， you know， to to do some things。

 Okay， and for the map function， we usually use that function to convert an array of data。

To array of data of different types。Okay， so for example， we have an array of integer。

We can convert that to an array by using the map function to convert that to an array of maybe boolean。

Okay， or an array of。Whatever you want， actually So that's how we use the map function。Now。

 let's take a look at this。Let me show you a some example here。Okay， so again。

 the map function is defined or it defined in standard library on all the collections。Okay。

 so the nus， which is an array and array， which conformence to the collection protocol。

 has the map function。Okay。So take a look at the signature。

 So the map function takes another function。That function。

 the argument pass in is the function takes a integer in this case。Okay， and it returns a。 well。

 the T here means another generictype。 Okay， you can return anything because you want to convert。

A type to a different type。O，It's a generictype。 It can be anything。Now let's expand this one。So。

I got name this interviewteger as value， or you can name that as whatever name you want， okay。

So this value is kind of its kind of like the for loop， Okay。

 the value means the individual elementss in that array。It's like in the nus array， okay？

And for the value， for example， I want to， multiply the value。Bye。Okay。

So before we have a numbers from 1 to 10， Allright， now， after we apply the math function。

 this one returns。 This one returns a new array of。Integers。Okay。

 and the in is gonna be each individual element is gonna be multiplied by 10。Okay。

 let's take a look at this thing。Is that clear now we get it like 10， 20， 30， 40， 50， right？Alright。

 that's how we use the map。Okay， now we can， I can show you guys another example。

 So what if we want to apply the map on the data entry array， Okay。

 and they're going call it as data entry， which is the argument passed in。Okay， now this time。

 I want to。Extract the index field from the each individual data entry。 Okay。

 so what if I just want the index。O， I can see data entry到 int。Sorry， datata entry的 index。

Let's take a look at the effects。Okay， now you can see I take all the index out。Okay。

 because for the data entries， which is an array， it contains 11。Elements。

 which has index from 0 to 11。 Okay， now I convert that to。Before it was a an array of data entry。

 Okay， that isstruct。 Okay， data entry。 Now we convert that to an array of integers because we extract the in the index out。

Okay。Is that clear？Any question so far。Okay， now again， we can use keypas here。 Okay， for example。

 again， we want to achieve something similar to this one。Okay， we can do something like data entry。

 a map。And we passed a。Keep pass。 Let's take a look at this thing。 Okay， so you're gonna see。

To first， loop through all the elements inside these data entries， which is an array。 Okay。

 and for each individual elements， we take the index。Okay， this is key pass。 Okay， the index。

 the dot index means we're gonna use the index field in each individual element。Okay， is that clear。

Okay。Now， let me show you something else。Another example on the。

Like another example of applying the map function on the data entries。Okay， in this case， actually。

Let me see， for example。I want to。嗯。So， if。The element， the data entry。

 the individual element in the array， okay。The elements has a flag as true。

 I'm gonna take the index out。 Otherwise， I'm gonna just return a new。Okay， how do you program this。

 So I got say if the data entry does flag。If it's true。

 I'm just going to return the data entry tele index。硬的。Here you go。Else。

 we're just gonna return new okay。Actually， right now， the compiler just gonna give you some warning。

 Okay， because right now， it has some trouble to figure out what kind of type。You want to return。

Uual you can， well， when this kind of thing happen， you can be explicit。

About the return type in this closure。 This case， I gonna return a。I'm gonna let you guys guess。

 So what kind of type were gonna return in this case。Innerger I guess。Okay， so what about the nail。

Yes。Optional integer。 Okay， so the return type gonna be something like that。Actually， it is integer。

 but in the else branch， we're gonna return a new， which is gonna be the optional。哎。And in this case。

 we're going return unified type， which is called optional integer。Okay。

 the inte is wrapped inside the optional。Now， here we go。 That's。

 that's how we make things work in this case。 Okay， oh， by the way。

Are you guys familiar with this one， this indext？Any question on that。

 So the does the syntax make sense。So， this one is the。Let me see。So you use the。

 So first thing is this one is a closure， right， and you use the ink keyword to separate the。

The signature。Of their that closure and the body of that closure。 Okay。

 and this one is a signature of that closure。This one is the。It's the elements。

Put that into the closure。 and the type should be data entry。 Okay。

 you can mark that type if you want。 Okay， and after the key is a。아 see was。Actually。

 I don't think you can。阿姨。That's all right。这个Yeses。Yeah。That works。Okay， yeah。

 have if you want the type annotation， yeah， you have to put that into a pre。Yeah， good catch。 Okay。

 And after the arrow key is gonna be the return type of your closure。 Okay， so in this case。

 when the compile has some trouble to infer your return type， you're gonna be explicit about that。😊。

Now you have this one。This is result It returns。 Okay， so for the first。5 elements you got new。 Okay。

 and for the rest of elements， you got the index from 5 to 10。O。Now， the thing is。

 what if we don't want the nail， Okay， What if we just want the。We just want the， the。The index。

 which has a flag as true。 Okay， we just want to filter out the new。 Okay， of course。

 you can apply another filter on that。But we have a convenient tool。Name as compact map。Okay。

Now again， we're just going to copy paste this thing。To here。Okay。And this time， does' a compact。No。

Here you go。 So compact man basically apply a filter。A all the results you generated。 Okay。

 you filter out all the new value。 Okay， I only keep。

The value that has a valid data wrapped into that optional。Okay， in this case。

 by using the compact map， you can just get a number from 5 to 10。 Okay， all the new is filtered out。

Okay。It's how use the。Compact map。Is that clear？Okay。

 now let's talk about the next one is called flat map。Okay， to look at this。 it's， it's the。

It's a 2D array。Okay， nested array， so in that array， we first we have three elements。

 and each element is another array。And that rate takes。A number of integers in this case。Okay。

So what if we want to just maybe add one to each individual elements。Okay， but return。

 just a one D array。So in this case， I want get a2。

 and I will get a 3 and 4 and 5 and 6 and 7 and 8 and 9 and 10 in a21 day array。Okay， we want flap。

That kind of array。 So we're going to use the flat map。 Okay， again。

 we're going to call the flat knb and the nus。Okay。

Again defining the standard library for all collections。No。I have nus。In this case。

 I gonna say names down up。And I'm gonna use this。 Showhand。Notation here。 Okay。

 so a few things to mention is first， this none。The type of integer。I put the running in here， okay。

 the nest enough。So first thing is this nus here， actually。Represent the individual array。Okay。

 so it's gonna be this one。 and it's gonna be this one and this one。 So it's a。

 We can take a look at the type of this thing。 You can see it's array of integer。Okay。

 and you can apply another map。On there。Aray。Okay， so is that clear about like what kind of behavior has this line？

 so basically add one， okay with the shorthand notation here。Using dollar sign。Okay。

 and when you return the results internally， the flat map gonna as it just flat the array。

 flat the next array。 Okay， I return a1 D array。Take a look at this thing。 Okay， so now have。

 now I have a one D array， okay。We use all the elements。O。Now。

 let's take a look at how to chain higher order functions。 Well this is another example here。

 You can take a look at that one。 Again， it's kind of stupid。 It does nothing meaningful， but。

Just kind of。Like demonstration to show guys， we can chain different higher older functions together。

Okay。Is that clear like how the syntax look like in this case。

So we're going to apply a map on the numberss and apply a filter after the map and apply sorted after the future and apply a compact map after sorted。

Okay。Now。Let's see， so。We have been using the future。Right， so what if you want to So how about like。

 we define our own future function。Okay， let's take a look at this signature here。

Next one gonna remove this one。Take a look at the signature。 Okay。

 so we' gonna define a filter function name as my filter。 Okay， and takes two arguments。

 First arguments is the data we want to operate on。 Okay， and second argument is the function we。

 we take。Okay， that clear the signature and returns a array， an array of integer。

It's how future works。All right， so in that。Body， okay， first， we gonna create a。Empty array， okay。

Sorry， the empty array to store。The results。Okay， the results after applying the future， Okay。

 essentially for the future。It basically just a run。 It's a full loop。 Okay。

 to loop through all the elements in one。In one array， O， in this case。

 we want to move through the data。 Okay， which is a array， O。And I。I'm gonna call the is included。

 which is the function we press in to use。We use that function to。

To judge whether we want to include that data or not， okay。

So we call this function and we pass this element in。Okay， so if this one， this function。

 this function we passed in actually returns a true。 We're gonna include that result。

 So we're gonna append that result， append。The result。So， append elements into our results array。

 Okay， and eventually， we're gonna return the results。Okay， is that clear？Okay。

 so now we have our own filter。 Okay， so we can call the。Function on our data。

 So the signature can be looks like that。 For example， I want to call my future on the numberss。

 Okay， and this time， I just gonna do something like maybe I want to。

I want to extract all the even number。一人。verse。Here we go。 You can take a look at the behavior。

 Here we go，'s。What do we have？Actually， let's take a look at the numberss。That's the result。 Okay。

 so we have the， our own。方 futureture function。 O， so。What if we want to make our future function。

Works on an array of any type。 Right now， the function only works on an array of integers。

Because the signature defines us like that， okay。We take a an array of integer。

 okay and do some process and return an array of integer。Okay。

 so were gonna use the generic type in this case。To make the function actually can be used on all different。

On array of all different types， okay。So the signature going to be actually first。

 that's co page of this one。Okay。Now， first thing， we're gonna declare a generic type。 Okay， here。

 something called element。 Okay， and we're gonna call this one on the element。Im sorry。

 on an array of elements。 Okay， this is generic type。O， and this function is is include function。

 Again， I' going to take an element。 Okay， and return to Boolean。

And the entire function cannot return the array of elements。Okay。

 is that clear how we transfer the signature by using a generic type。Okay。Now， we also have to。

Apply this one to here。 because this time， we want to have an array of result， which。

Inclosse different ada。Okay， the type is element。Is that clear？ we already have the function，So。

 now you can apply this thing all different。 So， for example， we have a doubles。Maybe doubles。

 We can have a doubles like。1，2。2， whatever。We can apply my future on this one。

Well play on the doubles， okay。Or， you can do something operation like maybe。你三。One， whatever。

I take a look atですね。Is that clear。O。So， let's see， actually。Yeah， I think are we gonna jump to the。

A P， I call。 Okay， so we're gonna skip all the following content。

 But I' gonna post this one all the following content， like how we。To expand this syntax。

 So we have the my filters function right now， right， But thing is the。

 the style of calling that function is kind of different from what we have before by using the standard library because the the all the filter sorted math functions defined right inside the standard library on any collection。

 Okay， so how we have a more native like。So， for example， I can say， so this is， again。

 array of strings。 Okay， so what if we want to do something like that。 So this is a variable。

 We have something called program language。 It array。 So I want to just call the dot， my filter。

 right on， upon the array。 Okay， it's more like native like syntax。

 I'm gonna post all the resting code。To the Github。 Okay， so we're just gonna skip the in this class。

 and' gonna jump back to the。

![](img/2ef72419ba69c057558730b4cc9e7682_3.png)

Vb API。Okay， so。Just just。Let me see。 So we're gonna talk about like Major four topics。

 First is some concepts and terminology on Web API。

 And we're also going take a look at what kind of wow， so what's Jason。

And how to map Json to swiftifstruct or class。 Okay。

 then we're gonna talk about how to initiate a API request to the server and how to parse the Json then return from the server。

 Okay to an object in Swift。Okay。So。First thing， there's two。Concepts here for the Web API。 So first。

 A stands for the application program interface， I guess。I guess most of you already know that。

 right？😊，And the Web API means， well， the API。Well provide by the server。 Okay。

 so it's an interface where you can retrieve or update data from the remote servers。 Okay。

 and nowadays， most Web API are still using the H T protocols as the fundamental data transfer layer protocol。

Okay， just some concepts。 It doesn't really matter anyway， So there's another other two concepts。

First is rest， Okay， rest stands for the representation， state transfer。Okay。

 so the rest is kind of like the。Well， the what that。

Like architectural design pattern I mentioned before， it's more like a guideline。

It's not really something。Well it's， it's just fancy name。 Okay， so it has some。Definition。

 some constraint。Okay， as， and as long as you your API。

 your well API kind of conforms to the constraint， you can call your API as a restful API。Okay。

 just some basic concepts。Okay， now let's take a look at Re API。So as I mentioned before。

 most vessel API nowadays are using still using the HP Port。For data transfer。Okay，However。

 the rest of EP are not always linked to that three protocol。

 You can use other transfer protocols such as FTP if you want。And。In this course。

 we're gonna only introduce and use Web API that use HP protocols。 Okay， so for now， in this course。

 you can always assume you're gonna use the HP protocol for the Web API communication。O。Now。

 since the wrestle API that usually use the HB Port， So we have some handy。To for。

Like to communicate with remote servers。 Okay， that come with the H Port。 Okay。

 we should call the HP method。 So we have five methods here。First is post and second is get。

 and also we have put patch and delete， but we're going to focus on the first two here， okay。

 it's post and get。So for the post method。Usually， we use that to。

Create a data or create the item we want。On the remote server， okay。

 when we want to create something， we use the post message。And usually return。

 they has some possible return codes in the header by using a post method。

 You guys know about the header thing。Just any question， aboutheader， okay。I mean， it's just some。

 well， if you already know the networking stuff from the what on the 1，52。I mean， it's pretty clear。

 But anyway， the header is basically some。Contextual information returned from the when you access the API return from the web。

 okay。So， usually contains some well。Er code or success code to indicate on， you know。

 the status of your operation。 For example， in this case， when you apply。

 when you use the post method， it can return the two one means。

You've got a successful creation of the item of the data。 you can also get a 4404， which is not fun。

 it's pretty famous。And you may also get。A 409， which means conflict。Okay。

 so the resource or item already exist。existsists on the server。Okay。

Another method is get method and this well， usually you always I mean it's widely used okay because usually you want to get something from the remote server。

 right， like read a data， fetch a data， whatever you use get method， okay。

And there's some possible return calls in the header when using a supposed to be get method anyway。

 So you can get 200。 It means successful return action read action。So you get some data it's。

It's yeah， it's a successful action。 Okay， and you can also get 4 or4。

 which means you don't the data you want to find doesn't exist at all， okay。Now。

 let's take a look at this terminology， payload， usually in this course， when you hear about this。

Tminology payload usually means the data you get back when you access the Web API endpoint， okay。

So now。Take a look at this API endpoint。Okay。So this is API。 okay。

 and when I access this one in our browser。

![](img/2ef72419ba69c057558730b4cc9e7682_5.png)

Okay。You can see something like that。 Actually， I gonna just。

So that's the result you get from the browser when you're just directly accessing that API。

So you turn some text。 it's actually in adjacent format。 but were gonna we well get to that， okay。

And I got a。Nice plug to display this thing in a pretty way。诶 it's something like that。

And usually we call this thing as payload。Actually。

 payload has some kind of different definition when it comes to different things。 but anyway。

 do we call this as payload。Okay。Now， let's go back to these slides。 Where's the。



![](img/2ef72419ba69c057558730b4cc9e7682_7.png)

Here you go。No， what about queries。 So what does that for。

So what if you want to pass some parameters to some API well？But first thing is。

 your API has to support this operation like yes it can take arguments， it can take parameters， okay。

So before you do something like that， you have to go to the online。

 check the documentation or the official documentation of your API。 Okay。

 to make sure you actually can take some arguments or parameters。Okay。And for example， I do。

 I previously checked the documentation of this API， and I know it can takes。

1 parameters name as animal type。 Okay， and it can take。The value as cat， Okay， in this case。

 essentially， I say I wanted to access this API。 And also。

 this API actually returns some fun fact about cats， okay。And this case， I just say。

 the animal I want to get is cut。Okay， I use this question mark。

To separate the base URL and my queries。Okay， and the name here， animal type， animal underscore type。

Is something gonna be on the document。 Okay， it's the name of the parameter。Okay。

 and after the assignment symbol， is the value of that argument I want to query on。But is that clear。

No。What if I want to combine multiple parameters， Okay， well， first of all。

 it has to be supporteded by your API。Okay， you can use the symbol to。Combine different。Prameterters。

 in this case， that API support both。Animal type and how many data you want to return。 Okay。

 you can do something like that by combining two query parameters。Okay， now take a look at this one。

 Okay， this one， in this case， we do combine two different parameters。 Okay。

 so we can open that our browser。

![](img/2ef72419ba69c057558730b4cc9e7682_9.png)

Okay， and this time， you can see。It returns。Two elements。Here， okay。

That's how you specify the the queries。Okay， how you passing parameters to a Web API。



![](img/2ef72419ba69c057558730b4cc9e7682_11.png)

Okay。Is it clear？Awesome， so。Jason。So all the payload， all the。Information you see from the Web API。

 Usually it comes back as the form of Json。 Okay， and Json stands for the Javavascript object notation。

Okay， so the screenshot on the left is the what that's the payload we saw before when we accessing the example API。

 Okay， and this is a Json format。Okay， in the Json， you can see kind of structured like。

It has a nested structure。Okay， indicates different fields and all the nested fields。系。Now。

 why we use Json。 Okay， Why Json is widely used in the modern。

Browser or modern than like networking stuff。 First thing is it's human readable。Okay， well。

 let's take a look at the previous one。So you can see why it's pretty clear。 We can read the text。

 okay， and it has a kind of nice structure。Okay。And the next thing is。

 its relatively cheap to transfer。 It contains relatively。Small payload to transfer， compared to。

The XML， do you guys know the XML？It's kind of like， yeah， it's kind of like HTMLl stuff with tax。

 Okay， but it can it has lots of redundant tax， so it kind takes more space during the transform during the transfer process。

And。Yeah， cause well， Json is relatively cheap compared to that one。O。

 because it contains less redundant information。Okay， and the JO is。Language independent， okay。

Even though the naming， the naming of the is actually stands for the javascript notation。

 object notation， Javavascript object notation， but is actually。Independ language in independent。

 Okay， so you can use the Json format data in any language。You want， okay。So for example。

 in this case， we are using Swift okay Now if we get a Json data back， a data back in a Json format。

We can still passse that。Okay， to a swift object。 Okay， it's language independent。 If we have C shot。

 you can do that。 If you have C plus plus， you can do that。Okay。

 it's not directly related to JavaScript。Okay。And it's essentially just a string。 Okay。

 as you may see before， when you saw a string in the browser。 Okay， it's basically just a string。

 well。If we want to be specific， and technically speaking。It is not string。

 It's some bytes during the transfer in the network。 Okay， but the browser do the job for us。

 So it kind of converts to the string for us。Okay。And which needs to be pared later。

 as I mentioned before， youve got a string。 Well， I mean， you want to convert that to a swift object。

 You have to do parse that。Okay。And in this course， you can always assume that the payload we get。嗯。

Its returned in the Jsson format。 Okay， you can have other format like X I mentioned before。

 But in this course， all the demo or the assignments。You can assume they are returned in JSO format。

Now， how about how to map Json to Swstruct or swift class。 Again。

 Take a look at the picture on the example on the left。 So the whole thing can be mapped to astruct。

 I give a random name。 Maybe I call that a kept fact because well you give some fact about the cat okay。

And I have， I can have thestruct。 Okay， now， take a look at the first field in the in the structure is something it's nested。

 first thing is is nested。 Okay， and it's something called status。 So for the nest nested structure。

 again， I call I made anotherstruct。This time， the。The name of this chart。

 I'm going to call that as status，And it has two。Fields， first field is verified。 Okay。

 S M fields is sent count， which is corresponding， which is。

Exactly the same same exactly same text as return in the payload。Okay， actually， you can customize。

 You can have a different naming。Later， if we have time to get to that， but anyway， right now。

 you have to make sure the text is exactly the same in the payload。Okay。

 so if the pay is is verified。The field name。Should be verified。It matter。Oh， it。

 it's just the definition for thestruct。 Okay， actually， let me show you one more thing。

 So when you define this thing。Yeah， in the。Cat fact。 you have to make it a， well， it's a lower case。

Okay。Now， also， one thing you need to pay attention is this one。 You can see in this case。

 the verified returns a no。 Okay， it's kind of corresponding to the new。In the swift。Okay。

 in this case， you have to mark the verified as the optional Boolean。 Okay， Otherwise， later。

 you're gonna have some exception。Okay， and I'm gonna tell you。

 I'm telling you that the verified actually is a boolean。 Okay。

 so when you actually develop a any app， you have to go online and check the document to make sure the type you put that you put into your code is right。

 Okay， but right now， I can， I can tell you that one is Boolean。Okay。Now， we can take。

We can take a look at the more examples like for example， in this case。

 we have a field named as underscore ID okay， again， we can create one more fields。In this ourstruct。

 Okay， and we also have text and both type of this I D and user are strings okay。Now啊。

You can also generate the structure or class using some party tools。 Well， because well。

 you can save you lots of typings。 Usually， you have to type all these things manually， right。

 based on the pattern you observed in the payload。 but you can also use some party tools。

 for example， you can you can use a quick type， which is a handy tool to do the conversion for you。

 Okay， you can just go to Google and search whatever tool you want use。 Okay。

 there are lots of tools online。Okay。But， I mean， I have to mention， like。

 you have to pay attention when youre using these online tools。 Okay。

 because the type annotation usually， I mean， not usually。

 but sometimes the type annot type annotation can be a little bit off， okay。So case。

 when you do some online pool。You only infer the type from the。From the data you give， give to them。

 Okay， for example， you copy paste the payload。 Okay， the， these tools kind of observe that pattern。

 But don't。 it doesn't really like actually reflect all the different cases。

And just pay attention to that when you're using these third part tools。

Now let's take a look at how to initiate API request。And the first topic is the URLL， okay。

 we're going to just finish this slide。So URL is thestruct defined in the Apple standard library。

 and the library actually is named as foundation。 Okay。

 the foundation is really the fundamental library in the Apple's ecosystem。

And you can take a look at the URL to see the full document。But usually we just use this one。

 this initializer here。 Okay， it takes a string， and form a URL。Okay， and this one。

 this initializer returns an optional。 okay， So you have to do some error checking before actually you use the URL。

Is that clear so far， so good。 All right， thens see you guys in two days。



![](img/2ef72419ba69c057558730b4cc9e7682_13.png)