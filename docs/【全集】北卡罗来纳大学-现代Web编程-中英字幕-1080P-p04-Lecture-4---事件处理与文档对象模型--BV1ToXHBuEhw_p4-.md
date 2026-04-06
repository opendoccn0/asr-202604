# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p04-Lecture-4---事件处理与文档对象模型--BV1ToXHBuEhw_p4-

All right， everyone， welcome back to another lecture for Com 426 modern web programming。

 This is lecture 4。 So we're going to let everyone settle down for a moment and then we'll get started with some announcements。

 All right。😊，Some announcements。 first， happy Thursday。

 hope you all are having a great second week back into the semester。

 So I just wanted to recap some of the upcoming due dates。 So we have a 01。

 which is the personal portfolio assignment。 You actually getting started with using H and CSS to make a website that will be do on Sunday。

 And then also there's a reading number three High order functions due on Tuesday。

 And I also said on Thursday that the high order functions reading will kind of be I know we've had a lot of readings in the first two weeks。

 but that should begin to reduce as we as we kind of get more into the semester。😊。

And then another note is that Monday， Monday is Labor Day。 So there is no class。

 And so Ts will also not be hosting office hours。 Ts follow the same calendar。 So in the future。

 if we have wellness days as well， they'll not be working during wellness days。😊。

Are there any questions on the announcements？Great， okay， so we're going to get started today。

 We're going to start off with a bit of a recap from where we were on Thursday and how we started this week。

😊，Good， okay， so we started off by talking about HM L。

 So HM L was the language that essentially described the content and the structure of the web pages that we load on the Internet。

 So we had HM L。 And then we also simultaneously introduce CS。

 which is going to be used for describing our styling。 So how do we actually style our web pages。

 And then the last kind of key point that we got out of the second lecture was that together。

 H L and Cs， both end up providing the layout for our websites。 So， for example， with Hm L。

 you have nesting of elements， which helps us to create a hierarchy and also allows for flex boxes to work。

 and flex boxes， as you are， maybe beginning to see as you're working through a 01 allows you to have more control over the layout。

 So that instead of having all of your items stacked vertically you can have items aligned horizontally as well。

😊，And then on Tuesday， we began talking about Typescript。 And so Typescript was that final piece。

 right， We have the content。 We have the style of our web pages。

 But the final thing was actual functionality， making the website do something。

 And so we spent a lot of time last lecture， setting up kind of our intuition for Typescript。

 why Typescript is preferred as as the language are using over something like jascript。

 And also we talked about the setup。 So we talked about node and we talked about the and all the different things that are needed in order to set us up with working with Typescript。

 So we spent a lot of time working on the setup。 But today。

 we're actually when you begin to see how Typescript can be used to make our web pages actually interactive and functional。

😊， so the key kind of idea here that we're going to be exploring throughout the about the lecture today is that in order to add functionality to web pages。

 what we're essentially doing is we are responding to events that occur on on the website。

And these events are essentially just describing user interactions with the website。

 So anytime the user is actually trying to interact with a website。

 we may want to run some functionality when some user interaction occurs。

And so what I would like you to do in this kind of our first warm up discussion here in pairs around3。

3 minutes or so。 brainstorm， what are different ways that a user actually interacts with a web page。

 You can even just try to go on a web page yourself and see how do you actually。

 how do you interact with it as you as you scroll around And we're gonna spend three minutes on this。

 and we'll come back and talk about it together。😊，All right， everyone。

We can begin to come back together here。There's some great discussions。

Does anyone have any any thoughts on different ways or different user interactions that that exist when the user uses web page。

 Yeah， we can start here。Exactly， yes， hovering。 That's， that's definitely a very common one。

 There are many cases where you hover over something on the website。

 and then some action might happen。 Maybe something will pop up or a color changes。

 something might happen when you do that。 That's So perfect。 Any other， any other thoughts here。😊。

Yeah。Exactly clicking， so clicking on links， click on sub pagesage， clicking on things like buttons。

 et cetera。 So clicking definitely is one of the most common ones that we that we end up with Any other。

 yeah。😊，2048 game yes， probably should exactly。 Yes。

 So what you're saying in the front was in a game like 2048， right。

 you have to use keyboard input as well。 Like arrow keys。

 There are many cases where sometimes you'd be using also your query keyboard or like and typing in things。

 So exactly perfect。 that is a great user interaction。😊，Any other， any other thoughts here， yeah。定嗯哼。

Yeah， exactly。 So yeahep， hovering perfect。 So I think that is a pretty good。

 that is a pretty good summary here。 There are a lot of different ones。

 but the ones that you all picked up on were kind of the main ones that you come across。

 So things like clicking on something， clicking on an element on our page。

 pressing a key on the keyboard， things like dragging， like drag drop， for example， a lot of cases。

 you have to use that， when a mouse like enters the region。 that's the same as hovering。

 when you're hovering over something。 Also， when a user fills out of form。

 So like when you're submitting， maybe writing an email or something like that。 So perfect。😊。

Allright， and there's another link here。 And this is a great resource。

 So if you have the slides open， youll also will be able to to be able to access this。

 And this resource actually talks about a lot of different types of interactions that are built in。

 And we're going to be talking about this in a little bit and responding to each of these。

 The most common ones。 again， things like click， things like cover are in here。

 There's also maybe some other ones like double click。

 something like copy paste is is is one that is quite quite often used。 We've talked about dragging。

😊，Key presses， again， with the keyboard， et cetera。

So these are all different types of user interactions， right， So very， very good。

So the key idea here is that if we want to add some functionality to our web page。

 we often want to run some code whenever these user interactions happen。 So， for example。

 maybe I want something to happen when I click on a button or maybe I want something to happen when I hover over something or when I press a key on the keyboard。

 etctera。And so what we want to do then is we want to run some Tscript code that we define when one of these user interactions。

 what we call events。 What did these events occur。Right。😊，And so if you。

 if you kind of think back to what we've had， we've had the HM。

 right Hl defines the elements on our page， things like buttons or text or anything like that。

 And so elements are defined in HM。 So the question is。

 is that if we want to run some Typescript code， when an elements in the Hl defined an HTML。

 when that is interacted with， how do we connect to the two right Because right now we have standalone Typescript files。

 How does our Typescript code be able to interact with the HM that is that we've defined or the elements that we've defined。

😊，And so here we go。 How can we run Tpescript code when a user interacts with an element。

 And so in order for us to be able to do this effectively。

 we need to have a way from within our Typescript code to be able to refer to elements that we have defined in our HM L。

 And so that is the first piece that we are going to build up。 Are there any questions so far。😊。

Amazing， all right， so。The main tool that you're going to be using to accomplish this is what is known as the dom。

 This is short for document object model。 All it is is it is just a representation， a data structure。

 if you will， that represents all of the elements on a， on a web page。

RightSo it it shows this the state of the content and structure of the web page。

 And this we define this。 The dom will take the shape of a tree。

 So I'm going to show an example and you'll begin to see how that comes together。 But ultimately。

 if we have this data representation of the elements in our HM L from our Typescript code。

 then we're able to actually interact and to connect some functionality from a Ty code to elements in our HM L。

😊，Any questions so far？Alright， so here is an example of a sample H L page。

 You can see here that I just have HM L。 and then inside of there。 I have an element body。

 I have two divs， one with a paragraph that says hi， And then the other。

 if you remember from the reading that you had the H CsS reading a tags our links right。

 So we have a link there that says just link and it would go to some URL。 So this is Hm。

 But how would this Hl be represented from within our Typescript code。

 So you'll end up with something that looks like this。

 So this is the dom for this particular H file or the document object model This is our data representation of the H that we have on the left。

 As you can see， it does take the shape of a tree。 We have different parts of it。

 So we start off at the top with all dom tree start off with a document node that's like our head our root node here that we use to。

😊，To kind of start off our， our dormtry。And then we have a special type of element here called the root element that is where our HTML element right here。

 you can kind of see this is the leftmost right this is kind of our everything else inside of our HTML document is inside of this HTML tag and so HTML is our root element and then for all of the elements that are nested inside they will be children of the node that or of the node of the element that they're in so for example here we have our body element right over here and I apologize with my tablet was not working earlier。

 let me see if it is now nope so I will just kind of point at it here but our body element right here is inside of our HTML element and so therefore our body element is going to be the child of the root element in our tree。

And then inside a body， we have two divs。 you can see there's a div there at the top。

 And then there is another div。 And so these divs are nested within this body element。

 And so therefore， they are the child nodes of our body element there。And this continues down。

 So we have elements。 P and A， right， P is the child element of our div。

 And our link here is a child element of the other div。哎。Then finally， the leaf nodes。

 the nodes at the bottom， we have mainly text， and then we have attributes。 So， for example。

 inside of my paragraph， right， the paragraph at the top there， it says high exclamation point。

 And so we we represent that text as a leaf node here in our in our dormometry。 And this says text。

 So we have a text and then high。😊，We also have some text inside of our link。

 So you can see here in the a tag。 We have link there。 That's the text。

 And so we'll add that as a child here in our tree。 And then also lastly。

 we have one attribute our one property in our tag， which is H ref。

 So you can see if H ref equals URL。 And so we need to represent that in the Dom tree as well。

 And so we will do that by adding a child node to our element A with an attribute Hf and a value of URL。

😊，And I think I jumped slightly ahead here。 So I'll kind of bring in our other pop ups here。

 So again， all child elements of an element are placed as children in the tree。

 Text has its own node， and attributes have its own note。😊。

Are there any questions with this representation？All right， So again。

 when you load an HTML file and we'll actually be talking about this later。

 probably maybe in a week or two。 But when you load an HTML file。

 your browser is going to create this， this Dom tree based off of the elements that are listeded near your HTML。

 right。😡，Any questions here， oh yeah。Sorry， oh， for like in the， in the title， great question。

 So if you have， if you have some metadata， then it would be another。

 it would be another element off of a root element。 So let me see if I can draw this here。😊，For。

 for simplicity sake， I removed it from these examples。 but let me。 So I guess you'd have。Yes。

 if you have like a head element， you'd have head here。 and again。

 I apologize because my my tablet is not working here have to deal with sorry about handwriting。

 but you'd have head here and then you would have other things like title and whatnot as children。

I will say though， that typically in these dormometry representations。

 especially for this class we're really only going to be diagramming the body part that the head is metadata and it is part of the dormtry for that the browser sees but the browser that's metadata for the browser and it's not really elements that we end up interacting with with in our inner our Tpescript。

 great question， any other questions here。😊，All right。So this is a bit of a。Sorry， the mic again。

 So this is a bit of an interesting way of thinking about how our website is ultimately configured and the content。

 right， So we've， we've seen now like， you see a website that you that you look at in your browser。

 We've seen the H TM L now， which is another representation。 And finally。

 we're now seeing kind of the data structure representation of it。

 which is a one to one tour H TM L like so。😊，And the entire point， again。

 the reason why we have this representation is so that we can access this representation from our Typescript code so that we can ultimately respond to different user interactions。

 And we'll see that in a moment。Any questions。All right。

So you're going to have the chance to practice drawing one of these out now on your own。

 So what I've done is on the left hand side， I have an HTMLm file， which you can draw the tree for。

 and then I also provide here the five different types of actual like nodes in our tree that we don't have to worry about necessarily memorizing those。

 And so we have paper here。 And the Ts are going to help help me hand this out。

 Feel free to work with two or three people。 This will be our attention check for today。

 so you can submit it on gradecope。 you can add multiple people。 It should be on today。

 and will spend five minutes on this and then we'll come back together and try it out。😊，All right。

 everyone。 So we're going to come back together。 No worries if you're still working or almost done。

 seeing great progress。 So remember， this is going to be the attendance check for today so you can submit an image of it if you're working with multiple people。

 you can add them also to your submission。 and that'll be totally fine。

 and everyone will get counted present for today。 So we're going to work on this。

 we're going to work on this together now and so you can see what this would end up looking like。😊。

And the great scope is still open。 So even if you're still taking photo， do not worry， right。Alright。

 so this is what our， this is our H L that we had。 So can anyone tell me what we would start off our do tree with。

 Like， what is our root node of our， of our tree。😊，Yeah， document， correct， exactly。

 So the first element in our tree is always going to be document。 So I'm going to add that here。

 So I'll just write。😊，Document， and I apologize。 I'm trying to。There we go， document。Perfect。

 so that is our first element。And or that's our first node in our tree。

 And then what would be directly underneath our document node。Yes。HtL。

 exactly what type of what type of element or sorry， What type of node is that。嗯哼。😊，Perfect。

 exactly root element。 So right underneath our document， we're going to have a root element。

 So I'm going to draw that here。 So we have root element。😊。

I'm going to abbreviate element with E for the sake of time and we'll write here HTML。Exactly。

 so we have a root element right here。Perfect。So we have root element and then。What is。

 what is the child the children of this root element going to be that didn't have any thoughts on this。

Yeah。Element that body exactly， right so。If we look at our HTML here， you see we have elements。

 whoops right here。😡，What is our one child in here that's going to be our body element。

 so we'll add that。So we have L body。Right underneath， perfect。And then I'm going to。

 I'm going to now work work through this。 So inside of our body。

 And the way that you can kind of construct this is you can go outside in right。

 So now we're working inside of our body。 So what are the children of this body element， Well。

 we have H1 P and div， right， Those are three elements that are nested inside。

 So I can draw those out as nodes nodes that are children of our body element。

 So I can have element here， which is H1。Which is its own box， and then we can have an element here。

 which is our paragraph。Which is its own box， whoops。And then we have another element。

Which is our div。All right， perfect。Can anyone tell me what our， what the child of our H1。

Element is here。Or I know， yeah。Exactly， right。 So even though we don't have any elements Society of H1。

 text is still a node in our tree。 So we're going to add a text node right here， which is。

 I'm just going to write here T X T and welcome。😊，To。Compamp4 26， perfect。

 And so this is a child of this H1。 and also draw in my other lines real quick。 So here。

 here and here。 Allright， and then for our paragraph。

 how many children should be underneath our paragraph node。😊，2， exactly which， which asked which two。

 Yeah。嗯哼。😊，Yes。Perfect， yeah， so that is our our first one。 So we're going to have here， what's。😊。

We have a an attribute。 So I to just abbreviate again for the sake of the sake of this。

 So our attribute is ID and then our value here is going to be text right。

 so this is our attribute that we're trying to map。 I equals text。 So value is equal to text perfect。

😊，And they said there were two， so was the was the other one。Perfect， exactly。

 so we'll draw that out here。So， text。Hello， world。Again。

 I apologize for the for the handwriting here。 And then inside of our div。

 I'm going to I'm going to kind of also there's not that much space here。

 but I'm going to show show what this is， because there was actually a lot of good questions here about this。

 because our div has both an attribute， But it also has two elements。 And so the way this is。

 is that our attribute， just like how we had with this with our paragraph above where it said hellello world。

 We had an attribute that was directly attached to that element。

 So whenever you have an attribute that is going to be a direct child of that node。

 So our first child of div here is going to be our first child here is going to be the attribute。

So this is an attribute of class。And a value of row。

And then at the same level is going to be our other elements。 All right， so I'm going to real quick。

 just I'm， I have a。I have a screenshot of this that I've saved。

 but I want to clear this and just expand it one last time so it's easier to see。

 and I'll do this all in one color。 So we have our element。Which is our div。And then underneath it。

 you have your attribute， which is your class。Your value is row， right。

 This is this right here in our div。And then underneath that， you have a element。

 which is a paragraph。Underneath this， you'd have text， a01。😡，And then here， element。Paragraph， text。

A zero or two。哎。So does that make， Does that make sense， at is this example here。Alright。

 so once you， once you kind of know the intricacies， particularly regarding things like this。

 where you have attributes and you have values， these trees and building them becomes a lot more like mechanical。

 and you'll be able to follow kind of standard process for that。In addition。

 I believe later at some point， maybe next week we'll also be a full practice with around five or1 of these you can do with answers as well。

 the main purpose of this is just to have kind of a better sense of what is actually happening when we ultimately are going to be interacting with elements from our Typescript。

 which is coming next。Right， any， any questions here with our， with our dormory representation。

All right。So。Now we kind of are connecting back to reality。

 right we we have these diagrams that we talked about。

 But where is this actually in our TypeSscript programs。

 So this dom representation is actually stored in an object inside of your Typescript file。

 So any Typescript file that you have that's part of your web environment when you're loading in on your browser you are going to be supplied with this document object。

 And this document object is going to store your your Dom representation。

 And so then it's really easy to be able to create variable references of HTMLm elements by using these document APIs。

 So you can see here one of the common ones， which I'm going to show an example of is document get element by I。

 So that's going to search the Dom tree。 It's going to find an element with a I that I supply and it's going to save that element the reference to that element。

😊，In a variable right， so I want to show this here。 feel free to open this up as well。

 This is on go dot unC doedu slash 426 L 0，4。And so what you'll see here will be something very similar to what we ended up having last time。

 so we'll get that open。And I am also going to open something here real quick。If I can get there。

Allright， so what you'll see here And what you should see on the screen now is a very basic。

 very basic website here。 And thiss not L 5。 I think it's L 4。 So that is the typo on my part。

 I apologize， it says L4 at the top， but I'll change that。 So what we have， we have a website。

 we have two buttons， we have a add element and we have an increment counter。

 and then we also have this text that says current count 0。 right right now。

 this doesn't do anything。 So if I press on any of these buttons right， Nothing happens。

 Our page has no functionality at all。 and what we're going to be building。

 we're going to be adding functionality to this page。 and we're going to do that using our。

 our dom representation。😊，So the first thing that I want to do is essentially what we're going to have is by by the time we're done with this example。

 you can press this increment counter button and the counter that you see on the screen should increase right So right now。

 it's at  zero， but we want this to increase to 1，2，3， etc cetera。 as we press this button。



![](img/657b6eecf90b35fbd942ccc232198d7b_1.png)

So what you'll notice here in my file Exper is you'll see an app dot Ts file。😡。



![](img/657b6eecf90b35fbd942ccc232198d7b_3.png)

And there's nothing I it right now， Right， So if I have my， if I pull up my H TM L here。

And I wonder if there's a way for me to dual screen this， okay， there we go。App dot Ts， nice， Okay。

 so this would hopefully make it a little bit easier for us， make this smaller。哎。

So you can see that based on our script tag that we talked about last time。

 we are linking ultimately to this typescript file。

There is a lot of stuff behind the scenes that's happening that V does。

 right does that conversion from Typescript to JavaScript， et cetera。

But what I want to do now is if we want to adjust what this counter is showing。

 we first need to have access to that element in our Typescript code， right， Otherwise。

 there's no way for our code to be able to interact with that element。😡，And so as。

 as you'll see here， we can begin typing in Typescript and you'll see that document will is something that shows up and is available for auto complete。

 This is our reference to our， the document object model that we have been that we've been diagraming that essentially is the data structure that has the H representation loaded in。

😊，So I can write here like document。😡，And there are many different APIs that you'll see。

 One of the most common ones that you'll use is this get element by I D。 It performs a search。

 and it finds the element on our page that matches that I D。 Remember。

 we said back in the H L lecture that I Ds should ideally be unique。😊。

RightSo I can click on get element by Id。 And what is the element that I want to grab from my Hm。

 Well， we want that0， right， It says current count 0。 That's what we ultimately want to change to 1。

2，3， etc cetera。 And if you notice our HM L， we have an element there called span that has Id equals count。

 And inside of that， as the content is that0。😊，So I can type in count here。

And what this will do is this will return back to me that element as an object in my code。

 So I can save this to a variable like cont， like counter or count label。

Equals document do get element by I D。 And now that I have this， I can do something with it。

 What I'm going to do real quick is I'm just going to to log it in a console log to show you what this would look like。

 And so I can say console log count label。😊，In console log， there's actually a nice。

There's a nice property here， which should appear。Called Inter HtM。And let's see here， Okay。

 this is another thing with with Typescript。 So I'm actually。You may have seen this in the reading。

 You may have not whenever we are grabbing our document right or sorry。

 when we're grabbing this element from our Dom tree。

 there is no guarantee that it actually exists or not right we're saying document on get element by ID except we do not know whether or not We're actually going to be able to find it。

 I can write that same code and not have that element in my HTML。

 And so we need to be able to handle both cases。😡，And so why we have an error here is because if you highlight over。

 it says count label is possibly null， right， So it can either be an HTML element。

 We find it great or we don't find it。 And we just return a null as no value。

 And so we want to handle each of these cases。😡，Now。

 if we want to basically tell our program that I for sure know that this element exists and you can treat it as though like if we get no。

 we'll just throw an error instead， you can add an exclamation point。😡。

To the end of our line like so and your error will go away。

 So adding this exclamation point basically tells Typescript that either you find a value and we continue on or we're just going to error out and say that you know we cannot continue ideally in a real application。

 you would not want to do something like this because you know。

 you want to try and handle all your different error cases something like in a Java。

 you usually had like a bunch of incomp1， a lot of different errors were thrown and you cop them and handle them here。

 I'm just going to tell Typescript that I'm forcing I'm forcing the program。

 say that this object either exists or we're just going to error out。

 And that's why you can see now that the type of count label when I had it over is just HTML element saying that that variable that we've created is going to be of type HTML element。

If I removed this。It says now that our type could either be HTML element or it could be no。

 right So just by adding the exclamation point， we are removing the possibility of a no value being stored here。

😡，All right， so now I'm going to show you what this looks like by jumping over into it looks like it's cut off here。

It were for me to open this in the new tab。There we go。

So that I can show you the console when I print this out。Console。

 and you'll see two things end up printing。The first thing that prints is our HM right so we said that we're printing count label。

 That's the first thing that prints out。 And then the second thing that prints out is our the content inside of it。

 So when enter HML that is just grabbing the the text that is within our closing and ending tag Any questions so far。

All right。So now we have this we have this count label object in our code。

 I can even go as far as to try to change it dynamically and to change our inter HTML to something else so what I'll do here is I'm going to write and I want my preview to come back。

😡，ACoccount label dot innerhtm。 Let's just set this equal to 8。

 So we'll set this equal to a string 8。

![](img/657b6eecf90b35fbd942ccc232198d7b_5.png)

![](img/657b6eecf90b35fbd942ccc232198d7b_6.png)

And you'll notice that now in my website， because remember。

 when I load my jascript or when I load my types of code。

 it runs from top to bottom when we load our webp page， it ran this code top to bottom。

 and it changed our website from displaying a0， which is what our HTMLl said to an 8 So this is our first using kind of our document model。

 this document object to modify the dom and ultimately modify what we are displaying on our screen dynamically。

So the dom， this object is the single source of truth for how your website is actually going to appear to the user HTML sets the initial Dom tree。

 but then we can modify the dom using these type of commands and these type of these type of things here to actually modify in the end what the user sees。

😡，Are there any questions so far？All right。So this is our first real example of actual TypeScr code affecting the website that we see。

All right。So that's as far as as we've gotten so far in terms of the ability to actually grab elements。

 But now， how do we actually run code when we have these user interactions that we talked about。

 like clicking or hovering or anything like that。😊，So let's go back here。哎。So again。

 the key idea that we started with is that we want to run subtypeypescript code when one of these events happen on our website。

 right event is analogous here with user interaction， things like clicking， hovering， etca。😡，And so。

I have here recall right elements are defined by HTML。

 So how can we run TypeSscript code when a user interacts with an element。

And now that we have the dom， we have the ability to access our elements from our Tscript。

 And so now there's a lot of different things we can do with that。Particularly is this。

 so using our these dom objects that we get back whenever we， for example。

 run document dot get element， it returns back right an HTMLm element object。

 And one of the methods of this object is add event listener。

 So what add event listener does is we will supply first， a string。

 this string is going to describe the type of interaction that we're doing in this case。

 click is one。 And then the second thing we pass in is going to be a function that we want to run when that event actually happens。

So， let me。There we go we have again text representation of the event and then what I really want to kind of highlight here again。

 because you saw this in the Typescript reading and if you kind of started with the higher order functions reading。

 you have already seen this syntax before， but remember that we can define functions in Typescript using ourarrow arrow functions syntax right so I can say for example。

 let let's just say let the。Equals， and then we can define a function in line like so。

And run and say maybe like console log。Hongsul。t log bar， right？And so this defines a function。

So this is the same type of way that when you were just write function through parentheses。

And you have a body that has console log。 This is equivalent where we can have let through equals。

 And then we use an arrow function instead。 And what you'll learn as you go through the higher order function reading is that this right here。

😊，Just like how whenever you define any other type of variable， let's say let X equals 2， right。

 let name， right equals like my name here。We use the syntax where on the left。

 we have the variable name， and then on the right， we have a value that we're storing。

RightSo functions typically， we think of these think of them as processes that we ultimately run in our code。

 But with this idea of higher order functions and arrow functions。

 we end up storing functions as values as well。 So this right here is a standalone function。😊。

Any questions so far？😡，All right， and where this is leading is then this right here。😡。

So we have an arrow function defined like this。As the second parameter to our add event listener method。

 right So we're passing a function in as the parameter of another function。

 So this is known as a higher order function。 And you're going to see a lot of examples of this in the reading。

 which is why we have a reading on it， because coincidentally。

 web programming and Typescript uses a lot of this as we as we go forward。

 right So this is an example of a higher order function idea here， though， is all we're saying。

 I want this function right here to run whenever that event happens on my element。😊。

Any questions with that？All right。And again， I can go back to this reference here that I had before。

There's many different types of events， and these events are usually lowercase。

 and they're written like this。 And so we can the name of the event is what you'd pass in as the string。

 the first parameter。 So， for example， click is the main one right here that we're using。

 So we're saying whenever an element is clicked on。 we want a function to actually run。All right。

 so let's see an example of that now， So if I were to go back to my Typescript code here。

I've changed the inter HTMLt here， but let's now use this add event listener function。

 So talent label， right， that is the element that we that we have as one element。

 But that's not the element that we want our user interaction to be tied to。 right we want。

 whenever we press on this increment counter buttondy right here。 When we press on that。

 we want our counter to actually increase。 And so first。

 we need to have a way to then add this event listener to this button。😊，And so again。

 just like before， where we used document get element get element by Id to get that object in our code。

 We're going to do the same thing with with our button。

 We want to have a reference to our button in our touchscript code in order for us to add an event to it。

 So this would be。Like con increment button。And this is going to be document。Got get element by I D。

And。The element here， what is the I D of the element。 Well， if you look at HtL。

 you'll see button increment counter has I D equals increment。

 so we can use that I D to find that and store a reference to that element。All right， like so。

I'm also going to remove this line so that we start off at 0 again。Perfect， all right。

 now we have a reference to an element。 Now we can add an event listener to this element。

 So I can write here， like increment button。😊，And then we have ad event listener。 right。

 This is our function that we showed。And what we're saying here is that we want our， our label。

 it'll take increment by one。Whenever we press all this button， so click is our event。😡。

And then what do we want to do when we press this button。 Well。

 it's going to run some function that we need to define， right。

 So I'm going to do that here by writing an arrow function。So again。

 this syntax does seem a little bit weird， especially if they're new to Typescript and haven't seen this before。

 the idea that we're defining the function as a parameter here。

 you'll get a lot of practice with this again throughout the reading and throughout the class。

 so this might be the first time you're seeing it， but once you pair this with also the reading and also our next coding assignment。

 we're going to be doing a lot of this， it should become a lot more familiar。

What I'm going to do real quick is I'm just going to do a bit of a test run and just pop an alert up to the user when our buttons press that we know it's working。

So I'll just say hello from the button。So now when I press on increment counter。



![](img/657b6eecf90b35fbd942ccc232198d7b_8.png)

You should see that this event has fired off。 The function that we've defined has now run when we press our button。



![](img/657b6eecf90b35fbd942ccc232198d7b_10.png)

喂。Any questions here？All right， so。Now， in order to really make this work， I also want to。

 since we're incrementing some counter， I'm going to create a counter variable， so。I'll have like。

 we'll just say let counter equals zero。And this counter will be our first。

We'll just say count label dot。Inter H TM L equals counter just to start off with Nothing should really change here。

 Let's see number。 Oh yeah。 And so we also need to wrap this in a string。 So the syntax for this。

 if you want to put a like put a integer or put some number inside of a string is instead of using double quotes in for your string or your single quotes。

 you can use like the back tick。So the back tick on the top left of your keyboard。

 and then you would add。It's dollar sign。 and then and then and then braces like this。

 So if you have dollar sign braces， then anything in here would just be taking your value and basically inserting it into our string。

So if I save that now and I refresh， we should see something。Here sackls sometimes gets buggy。

 so let me there we go， so you can see it's working on our separate tab。And lastly。

 what I want to happen， whenever we press this button， I want to increase the counter by one。So。

 let's do that， so。I'm going to have here。Counter equals or plus equals one。All right。Will this work？

Let's see So if we go to our new tab here。And we press our button。Right。

 you'll notice nothing actually happens。The reason is because。

 and this is something that's very important to remember and to conceptualize is that even though we have set inner Htm L to be this counter first。

 remember， that only happens one time。 It isn't permanently tied to this variable。

 So every time we change counter， we also need to update what our label actually shows。

And so if I paste this in here， right so now instead of just incrementing the counter。

 I'm also updating what my label shows。😡，And we go back here。

And now you'll see that as I press my button， my counter is increasing。

right So I'm increasing that variable that I have counter。

 and then I'm updating what that element actually is displaying to be the new value of my counter。😊。

Are there any questions so far？All right。So the last thing that I want to do real quick is before there's a few slides that I wanted to get to is review for Tuesday as well。

 but I want to very briefly also mention the fact that you can also create brand new elements from Typescript as well。

 So not just taking existing ones and working with them。

 but you can also create entirely new elements。And let me see if I have a。Yeah。

 so I will show an example of this real quick。So we have our increment button。

 which was the one that we had for adding our counter。

 but we're also going to use now that other button on the left。

 which you cannot see because we don't have dual screen。 This one here， add element。

 And so whenever I press this button， I want a new piece of text to show up on my screen。😊。

And unfortunately， this will go slightly faster because I want to have。

 I want to write the code here。 So if you want to watch instead of following along， totally。

 totally fine。 So I'm just going to first create a reference to my button in the same way that we did。

 Remember， we need to have an object We need to have an object for our button in our typescript。

 Otherwise we wouldn't be able to have add any interactions to it。

 So we'll write here document dot get element by I D。😊，And then the ID here is add elementement。

So add element， oops that did not copy at all， add。Elements。Okay。And whenever this is pressed。

 we want to perform some actions。 So we're going to have the same type of setup where we have a event listener。

I think I need my， there we go， add event listener。So whenever we click。

 we want to run this function。And so how we create new elements is using the document dot create element API。

 So let's say I want to create a new paragraph。😊，I can say conP equals documents。

 which is accessing our DOM object。Then we want to create a new。Element， so create elements。

And what we passing here is going to be the tag of the type of element we're trying to create。

 So if I want to add a paragraph， what， what is the tag for a paragraph in HTML again。Anyone。😊，P。

 exactly， yep。So that is all you need to create a blank paragraph and then using the same type of idea up here。

 I can fill in now my blank paragraph with some text by just modifying the inner HTMLtM。

 So inner Html。😡，Equals hello。And now lastly， I need to tell using Typescript。

 I need to especially specify where in my where in my website， I want this element to actually go。

 right so。😡，Where in my where in my HTML do I want to actually add this to？😡。

So I have this div here called container， which is empty。

 And what I want to do is every time I add or press this button。

 I want to add a paragraph to this empty div。😡，So to do that， we need a reference to it as again。

 So I have to write here const。Container。And remember。

 you can find this element by using get element by ID。😡，Element by I D。Container。

And I can just write here container。Thought I believe it's a pen。Whenait， I need my email。A pen。

And I can just append P my paragraph to the end of the container。

 So all its going to do is if there were other elements side of it。 I's going to add it right to。

 right to the end， right underneath anything that's already in there。

So now when I go back to my site。😡，And I press add element。

 you'll see that we're now adding dynamically new paragraphs to our page。Right， so that is。

 that's kind of completing this idea of the dom where we can find current elements。

 We can modify current elements。 We can also add elements to our to our tree。

 And there's also deletion。 There's deletion APIs as well。 Any questions here。😊，All right。Perfect。

So this is a very powerful idea because it gives us the ability now to instead of just having web pages that show content。

 we can actually have some sort of we can have some sort of actions run as we interact with our web page and that kind of starts off our idea of making web websites functional and throughout the class you'll see that we're going from this idea of just working with simple buttons and then we slowly build it up until you have very large complex functional applications。

😊，Now。I want to spend。 We have about 10 minutes left here。 So these slides can also be。

 I'll go through them very briefly。You all， if you took comp 1，10。

 this should this is basically reiterating what you've seen in a class like comp 110 or 210。

 Everyone's favorite part of comp 110。 I know for sure， right。

 the stack in the heap and your memory diagrams。 I know this is a really exciting stuff。

 And I'm sure all of you are very excited to see this again。 in your in your comp classes。

 right We're going to skip this discussion here， I'm just going to kind of give an overview。

 what I really want to make sure， though， is it's been a while probably since you've seen this。

 especially if 110 or 210 is the last time you've seen it。

 But the reason why we're bringing it back is because there are some in order to help understand how functions and these high order functions。

 things work。 We need to have an idea of how these things are represented in our memory model。😊。

So in core classes， like 110 to 10， maybe 211 and 301 as well。

 although that I might be slightly out of date on that。

 you learned about the stack in the heap these are two core components of a program's memory model。

Particularly， right， we have the stack or the call stack。

 This is responsible for keeping essentially our scope， right。

 what function we're currently executing， what variables are defined within that function。Et cetera。

 And then the heap is used to store things like objects or function references， function definitions。

 etc cea。So you spend a lot of time in a class like Comp 110 or 210 drawing out these memory diagrams to better understand how data is actually being stored as you're running a program and how running a program actually works under the hood。

😡，Right， so typically you saw something like this。 Again， I'm going to go。

 this is a very small example of just creating a variable。

 creating a function and running the function。 But I want to show this again。

 so that everyone can kind of it can deep within your mind or this is locked away behind lock and key can kind of begin to claw this back up into your into your memory。

 right， So the first thing we always start off with is this globals And also。

 it's interesting because it looks like on here， I have a， if you load the slide。

 there's like a nicer gray box for some reason not showing up on the screen there。

 But we have a box for globals。 This is our stack frame。

 So we have we have a global stack frame when we start our program。

 any global variables that we define will be put onto this frame。😊， so for example。

 where let's say we start running our program on line one。

 the first thing we do is we are storing a number into a into a constant called none。

 So how we typically go about this is we will add。An entry。Also， again， we have。

 I jumped a little bit ahead。 we have two columns， right， we have stack and we have heap。

Boxes in that column represents stack frames。I' also have a little identifier here for determining which frame we're currently on。

 so it's easier to see。And boxes on the right side will represent the heap。Right， so again。

 if we were to define this variable nu， you'll see here that in our stack frame we'll add numb and then we'll add the value that is stored there。

 So in this case for 26， that is a it's a value value type。

 So we're just going to put it in here like so。Now， if you remember back from 1，10。

 if you're working with functions， right， where do functions actually go， right。

 So I am creating this very simple function that takes in the number。

 half it and returns the results。😊，Does anyone remember what we would do if we got to this line？

Where would our function definition end up being put。

 is it put in our stack or is it put in our heap， what would this look like？I know it's been a while。

 It's probably seen it， so。嗯。But does anyone remember？仔。Exactly， yes， perfect。 So it is in the heap。

 So any objects that we define， any reference types， but also functions。

 though those references are placed here in the heap。😊。

So what we would do is we would create an item in our heap。Which is going to reference this function。

 right？ So how we do this is we assign an I D。So you can see here we assign an ID to a new he item。

And then we have P。 Now， apparently， because I was， I was talking with some 1，10 Ts before this。

 and some of you may have seen this part。 Others have not。 all this is。

 This is a what we call the the parent frame， which is just referencing what stack frame was this function essentially created on。

 here we were in our global frame F 0。 We create our function。 So our parent is at 0。

 And all this is all we writing in here。 we just say this is a function。 This is F N。

 And this function is defined from lines 4 through 6。 in our program。

 which you can see on the left hand side。😊，Questions here。All right。

Now that we've created this function in our heap， we now need to store it and give it。

 give it the name that we've specified， right， So we said， have that is the name of our function。

 And so how we go about this is。😊，Yep， we have our I D。

 We'll add have as another item in our stack frame， except the I D， this time。

 instead of putting in a value， we want to reference the function that's over on the heap。

 So we're going to add I D 0 here。😊，And again。These two are the same。

 So we have the item on the heap at I D 0。 And we're saying that this have function。

 This is referencing the function that we have defined over there on the heap。Questions with this。

Again， I know it's like you have seen this before， I promise if you've taken 110， it's just。

 it's it's the idea of getting getting kind of back into it， which is。You know。

 maybe some of you are not looking forward to it， but don't worry。

 this is mainly the reason why we're doing this is because on Tuesday。

 it will help to explain how a certain feature of Typescript works。

 That's the reason why we're bringing this back。 So now our final thing is how do we actually call a function。

 That's the last piece of the puzzle here。 Well， remember when we call a function。

 We're going to add a new frame onto our onto our stack。😊，so how this works。

Is and when we'll move our active frame now is have， because we're running this function。Right。

 so we create a new stack frame and there are three parameters。 So we specify R。

 That's our return address。 So that's what line in our program is that value going to be returned to。

 Then we have RV， which is blank right now。 That's our final return value。 That's the output of。

 of our function call。 And then we have any。We have any parameters that we passed in。

 So since we passed in here， we called have nu， we are passing in the value of 426 into our parameter。

 right， We're running this function。 This is the function that we're running。

 And so X has been filled in with none。 And that's why we have X as 4，26 here。Right， so finally。

What we end up with here？Sorry， is。Right we are now on line five， we will calculate。

 we're saying we want to return half of what x is， so our return value is going to be half of 426 is' going to be 213。

And then finally， now we have done running our function。

 and we're saying that that result of our function call is going to be stored to this variable named result。

😡，And so in our global frame， we're going to create a variable for result。

 and the return value here is going to be placed into that slot there。 So ultimately。

 what we're ending up with when we're done with our program is that we have a variable name result and it has this value 213 in there。

😊，Functions value is returned， and we then pop off that frame from the stack。 All right。

 so this was an that was an extremely condensed， more condensed than I would have liked。

 because we spent more time working with the dom， which is okay。

 So what I would recommend is try to click through the animations again。

 maybe look at some of the if you have any the material from 110， can look at。

 we're going to do the same example again on Tuesday。

 So this the entire idea of this is just to get everything into your mind。

 And I hope you all have a great long weekend。 and we'll see you on Tuesday。

 If you have any questions， feel free to email me or you can come at office hours。

 I'd be happy we'd be happy to hell。😊。

![](img/657b6eecf90b35fbd942ccc232198d7b_12.png)