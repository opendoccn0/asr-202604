# 【全集】北卡罗来纳大学-现代Web编程-中英字幕-1080P-p13-Lecture-13---Next.js与数据获取方法--BV1ToXHBuEhw_p13-

All right， everyone， it is now half past three so we can get started。

 Welcome back to another lecture for Com 426 modern web programming。 This is lecture 13。

So we're gonna have everyone settle down。 thatll get started with some announcements。Thank you。

 perfect。Pennt stop working here。So great work on a03。 Most of you were able to submit that on time。

 And， of course， we still have that late period， which is which you can drop。

 So if you needed to use it， no worries at all。 great work there seeing saw great progress。

 we are going to begin grading this next week。 And in addition。

 because we have gone through some stuff with next Js who're going to be starting the next assignment A04。

 which is Po X。 This will be dropping today， it'll be do on Monday。

 we'll be playing around more with next Js and all of the various things we've been talking about。

 I think that there are some fans of Pokemon in this room， which is great。

 I think I saw I saw one person on Pokemon showdown in class the other day。 So you know。

 I'll calling anyone out， but the good news is is that I think you'll like this assignment。

 So this is again， first next Js project of the semester。

 you're going to be working with the things that we taught on Tuesday and also that we're going to cover a bit today。

 and also last。😊，Just a a reminder， there is no class on Tuesday because there's a wellness day。

 So we'll have this lecture， and then we'll see each other again a week from today。

 gave you a lot of time to work on this assignment。



![](img/8c744598230265b33ddf0c6e9b987f26_1.png)

All right。That being said， oh， and I forgot about this。

 There's one final announcement for hack and C。 The deadline to sign up is tomorrow。

 So make sure that you do so。 If you have not already， the Q R code is here。

 and there's a link as well that you can access。😊。

![](img/8c744598230265b33ddf0c6e9b987f26_3.png)

So for a bit of a review from what we kind of talked about in the last few lectures again。

 just keeping this terminology fresh。 right we talked about the differences between multipage applications。

 abbreviate to MPs and single page applications， which we abbreviate to Ss And the main idea here is that with Ss。

 every time， sorry， with MPs every time we load a new page。

 we essentially have to re download or we get a new HTMLM file from the server。

 And that means that our entire project is to restart， We have to download jascript again。

 restart our project。And with SPAs， Ss have this router so that when we change the page。

 when we're on one site want to change to another one。

 we can just swap the component out that's shown on the screen。

 We never have to make a request again to the server for that H TM L。

Right then we introduced next JS， the framework that we're going to be using to build to build web applications。

 it is managed by Ver， the largest react framework， the most kind of prevalent one。

 there's a very very large repository and GitthHub with a lot of contributors over 10000 stars Next uses react as its component library。

 it also uses the different tools like tailwind and TypeSscript that we have been talking about and it also includes its own router。

 which is which is file base， which we saw a little bit last time we're going to see it again today。

😊，Next to this architecture is kind of this we say this hybrid rate of approaches we get the best of both worlds between a MP and an S It's called serverside rendering SSR。

 This allows us to essentially have all of the UI UX benefits of an S while also having very good Se because every time we make a kind of the fresh request or the first page load into our website。

 that page is going to be rendered by the server before it gets to the client。

questionsest here so far。Great， and then I have a diagram here to kind of illustrate this again。

 So the idea with SSR。 and this is how our next Js projects work。

 I can imagine if we're loading a regular page here。

 like our home page we will make a request to the server And instead of getting an empty HM file。

 which we typically do in both of our other approaches next， because there is functionality here。

 there's actual program running on the server， the server will intercept that request and it will generate a HTMLm file that should look exactly like the page trying to render the react component and then hand that off to the client to be able to have And so the benefit of this approach again。

 is that when the HTML file is downloaded for the first time， when it renders on our screen。

 you can see that it essentially immediately appears with with the UI that we expect that we specified in the react components。

😊，And then the other thing here that we mentioned last time on Tuesday was the fact that if。

 you know， in this case here， we I had this attendance question。

 is this page interactive And the answer is no， because we only have an HM L file here。

 we do not have any jascript。 And so with this SSR approach。

 we need this next step called hydration to make our pages interactive。 So what this means is， well。

 just like before， we make a request for the jascript。 we download the jascript。

 And then now that jascript is downloaded， we can go ahead and start running it and our page can become interactive。

😊，Right， so after the fact， we have our react。 We have next everything running。

 Our page is then any event handlers that we set up are set up in in our client side。

 And so therefore， our page is interactive at this point。😊，Any questions so far？All right。This is。

 and again， one thing here， this is a bit of a， I think this is a note from last time as well。

 Remember that SR mainly just affects the first page load， right， because then after this point。

 in order， let's say if we want to switch to an about page。

 we don't want to have to make another request to the server。 That's very slow。

 So we use the router that comes with next to switch pages after the fact。

 It's very important this SR approach where we generate an HM file。

 that is only for the first page load when we first go to a specific domain， all the other。

 all the other pages of that site after the fact。 We would switch with the router。😊，Right。

So what I would like to do and we'll be seeing this diagram a bit today is to illustrate this in a bit of a different way。

 And so we're going to be using today， this kind of idea like a waterfall diagram where we have an approach on the left hand side。

 And then at the bottom， we have this access for time。 And you can imagine that this is you know。

 from a user's perspective how much time it takes for different parts of our app to load for example。

 And so with SSR， the first thing that we have here。

 you can see that you can kind of imagine this era up is making a request to a server somewhere。

 So this is the same thing that we had before。 let's say I'm trying to load my home page we make a request to the server。

😊，And then there's going to be some time that it takes for the server。

 right to generate this H TM L file that represents our page。 So during this time， you know。

 in your browser， typically you have a white page。 you have a loading bar at the top because we're waiting for a response from the server。

 And so we start off with this blank white screen。And then after some time。

 the server renders the H TM L， and it responds back with that H TM L file。

 so this is the exact same thing as in our other diagram。

 we have an arrow going out with our request。 and then we have an arrow coming back with a response。

 which is our fully fleshed out H TM L file， right。Now， at this point。

 what happens So we get our HTML back。 and remember with SSR。

 H our HTML should look like our page because we are pre renderndering that react component on the server。

😡，And so what you have then is this window of time where the page is then fully visible to the user。

 All of the content is visible。 Let's say you had a few paragraphs in there， all of that is visible。

 buttons are visible， right， Everything's there。Except again， remember that at this point。

 our page is not necessarily interactive， right， because we just downloaded an H L file。

 We still need the jascript files， everything in order to make this page actually work。

 So if we have a button， Like， if we press a button on our page in that small window there。

 it's not going to do anything。 We need jascript for our page to actually do something。

And so when we get this H T L file in our browser。Right， and actually， I have a note here as well。

 There's a very， we use different terminology in the web world to kind of denote these different points in time。

 So the time that it takes for something， some content to appear on the screen for the user is what's called first contentful paint。

 It's abbreviated， sometimes it F C first contentful paint。

 What this means is that between our initial time that we maybe press enter in our browser to load this page when we send the request to when we get some something appearing on our screen。

 that time interval is known as this first contentful paint。

 So maybe this would be half a second or a second or two seconds。

 depending on maybe how long it takes for that initial request to take place， yeah。😊，Yes。

Just in mind is it even to like that or do we still have separate to see it as far？

This is like because we have tail windd， is that the question right？correctrr， correct。

 So we still have to fetch the C S file。 And that's why kind of in that example where we had the。

 we had the website with the different colors when we turned off the like disabled jascript。

 It was just black and white。 because it does。 we don't have that C S S file at that point。 Yeah。

 so the classes exist。 Like the classes are in the H TM L file。

 It's just that the style that's associated with that class has not been downloaded yet。 Yep。

 great question。😊，Any other questions so far？Sorry， the the light is directly。 Okay， perfect。

 So this is first contentful paint。 that happens after some time。 And so when then we immediately。

 right， we get this， this H L page， we then need to make a request for the C S S and for the jascript。

 So that's the next step that happens。 So you can see that there's an arrow up again to the server。

 same thing that we had before。 We're just fetching our jascript。😊，After some time。

 we get that jascript back and we start running it on our client side。

 And then our page becomes interactive。you can see that there's this small window when our page is visible。

 but not interactive， because we're still trying to get that jascript。 And then here and the end。

 right， that is when our site is fully interactive and the user can click buttons。

 everything like that。😊，We have another term here called time to interactive。

 That is it's kind of in the name here。 It's the amount of time it takes from the page load up until the point when our site can actually do something and jascript is loaded。

 So there's another abbreviation， FP and T T I。 But these terminologies。

 you don't really have to memorize the you don't have to memorize these。

 These are just important metrics， because sometimes when you're working on different sites comparing different approaches。

 you might use these two terms。😊，Any questions here？Yes。

So if we're always going to download like all the JS files from the server。

 why don't we just make a single request to get the HTMLM and JS files which bit good question so I think。

Whenever we make a request， and this is kind of dependent on how the server how the server responds。

 But typically， and we don't really talk about this part in class as much。 When we deploy a website。

 our files end up somewhere on what's known as the CDN。 like content。

 I think it's content delivery network。 And if you remember back all the way from lecture 1。

 we talked about this thing of the DNS server where we have some domain and then that domain is transferred to an I address and then that I address gets some file。

 typicallyyp the way that this ends up working is these requests only always grab the H file。

 And then the HTMLM file tells the browser what jascript it needs to it needs to download。

Most of the time， that file is sitting there in in the CN。

 So we just fetch it using this particular URL and the way that all works out。

 there are some potential cases where where you can remember it maybe your browser can remember where these files are。

 and it can be cached somewhere locally。 And then it's very fast。 But most of the time we always。

 because jascript can change， It's dynamic。 And so a lot of times if someone updates the site。

 we need to jascript， all that， typicallyy， we always just fetch it after， after the fact。

 Thats a good question。😊，All right。Any other。Rightright， amazing， okay。So again， with next J S。

 right we get the benefits of an SPA while still maintaining very good Seo。

 very good search engine optimization。 Next does this behind the scenes。 right。

 it kind of handles this SSR process with that next server that it spins up on the in our server diagram And so from our point of view。

 as a developer， we just have to worry about writing our website and writing our different components。

 And next handles a lot of that architectural stuff on its own。😊。

Next also has even more features that optimize this process even more。 Maybe later on in the course。

 we have time。 We'll talk about them。 But right now， we'll leave this out。 the main things， though。

 to keep in mind。 and the main power that next has is this serverside rendering approach y。

And whoops。I think。Well， we'll have a diagram in a little bit as well that kind of shows。

 shows the benefit again in the context of our waterfall diagram。So when we talk about routing。

 we talked about this last time a little bit in， in class。

 Next has the thing called file based routing。 And so wherever your file is located in your project directory is going to essentially be the route that is used to access that page when you go and make a request。

And so the way that this works。 And I'll show the example again in code in a moment。

 all of the all the react components that are inside of your pages directory。

 ultimately are considered pages in your next application。 So before， if you remember。

 we had to have a manual Typescript file that took the component and rendered it in to a empty div。

 next handles that for you as well。 So all you have to do is just specify a react component at a certain spot in our file directory。

 And next we then render that particular component when we make a request for it。 okay。😊。

And to be assigned a route。 So basically， in order for a page to load or component to be considered a page。

 we need to have it in this directory。And so this is an example file directory that I have with X J S。

 And we also have a live example that all show us the same one from Tuesday。

 And you can see that in our pages director， we have a bunch of these T S X files which correspond to react components。

😊，Because these react components are inside of our pages folder。

 They are all considered individual pages on our website。 So， for example， here。

 we have index dot T S X。 This is the name， typically of our homep page。 So if we're in pages。

 index T S X resolves down to the route that's just a slash。

 So in this particular file is where the homeage of our site would be。😊。

And then if we want to have kind of sub sub routes， for example， we have like our website。

 if it's local 3000 or let's say example dot com and then slash， well examples there。

 So maybe we'll do something else。 like Google dot com slash example right in order to have that sub route。

 And if we have multiple different pages that are going to be based on that sub route。

 we can create a folder for it。 So you can see here， I have an example folder。 And this index file。

 which is right over there。 that is going to be throughout that corresponds with just example。

 So if I were to kind of write this out。 let's say that my whoops， want to go back if my page was。

 let's say at local host， local host。😊，3000。Right， so index would load this particular component here would load at local host 3000。

 But if I were to write local host example。Local host example would match with this particular component。

 So this particular component would show up on the page。 So anytime there's index。

 you can kind of just think of it as if it's， as if it were named something like slash dot T S X。

 right， It's just say blank index means that it's at that exact route is where I want my page to be。

😊，Just like that。And then another feature that we didn't get a chance to talk about on Tuesday。

 but is so， so important is this idea of dynamic rats。Think of it。 There's so many different cases。

 Let's say that you have a list of courses at UNC and you're trying to create a page to show all of these courses。

 Let's say you have 50 computer science courses that you need to have a page for。

 you wouldn't want to have one component for， let's say comp 110 and then comp 2，10，301。

 have individual components for every single one。 ideally。

 you would just reuse one page for all of your different classes。

 and then maybe based on what the like what the end of that route is。

 we would maybe display some different data in that component rather than like having 100 components that have the exact same structure。

And so for that， we can use this thing called a dynamic route。 So the idea with the dynamic route。

 you can kind of think of whatever is inside of that bracket as like a parameter。

 So let's say you have a function right， you pass in some parameter。

 We can take that parameter that's in the route and then access it from within our react component。😊。

Alright， I'm going to show this in a live example now。 So that kind of makes a little bit more sense。

So over here in my page， let's go to courses。And let's say， I run。MPM Bund Devev。

 this is just as an example so that you can see this page live。

 This is the same example that we had last time where we had our about page and our index page。

 And then we have this courses page from before。😊，And so in my website， let's make this really big。

 I can go to my courses homepage by typing in courses， and this gives me a list of all of my courses。

And then in here， I can also go to the route， right， Comp 4，26， and it would load the comp 4。

26 page like so。But imagine that I had dozens， maybe hundreds of courses that I would want to display。

 I wouldn't want to create hundreds of components。 So instead。

 what I can do is I can rename this component。To bracket and then course dot T S X。

 So this is like a catch all。 So anything then we put after the courses part of our route will be passed in as a parameter。

 like， like so。😊，And then from here， what I'll do is there's actually some documentation， I believe。

 right here。 whoops， there we go。 That tells us exactly how to access one of these one of these kind of inputs into our dynamic route。

We will use next gives us a router object that we can get from this use router function。

 And then from there， we can access this information。 So let me show you how this works。

 If I go back here and I were to type in。😊，Trying to make this a little bit bigger。

 It's easier to see here。 And again， the apologies for those who dislike light mode cons to router equals use router。

 So you can see use router comes from the next package router。 And so again， remember。

 next J right like this toolbox。 that has all this stuff in it。 One of the things is the router。😊。

And so I can just say who's router here。And then you can actually see it's giving me an auto suggestion for what to do next。

 So we can access here， and I'll just print this out。 So I'll say console log， router do query。😊。

Sorry， this is very big here。 router dot query。 And we can see exactly what this query object looks like that we end up getting from our router。

😊，So if I were to go back here and I go to。One of these pages， since I go here， go to Concorre 26。

Inspect element。And I refresh， you'll see that we end up getting what we put into our route at the top as a field in this query object。

😊，So I had P in my page here so you can see。This particular。

Dy route parameter right here corresponds directly with what we are seeing in our output。

And so now what I can do is I can print this out or put this on my screen in some way to show you。

So I can now， let's say in here， I also want to add a line break。So that it's not the same line。

 And let me replace Comm 4 26 with exactly what I type in。So I can just do here router。query。

 course like so。From my object， and if we go back to the website。

You'll see that it says Com 426 course page， which is what I typed in。

And then let's say I change this to comp 2 10。 So in my route， I'm typing in。 I'， I apologize。

 It's probably hard to see it。 So it's a little close 3000 slash courses slash。

 let's say comp 2 10 now。And you'll see that the page now shows comp 2，10， right。

 So we're essentially using the same component for multiple different routes at once。

 I can even have something like comp， like， see， comp 1，10。 And it tells me comp 1，10。😊。

And so you can imagine this is really， really useful。

 combining what we talked about in previous lecture with， let's say loading data， right。

 we can fetch data now based on information that we get from the route。 So again。

 instead of having 100 individual course pages， I could just have one page and use this particular value that I get this course query or this router dot query dot course to。

 let's say， load more information about my course and then display it on my screen。😊。

Any questions so far？哎。This is great。 So again， one of the in in your assignment， right， with Po X。

 I believe I don't even know what they're on now。 I think they're up to like 1000 or so in Pokemon。

 If if anyone's keeping keeping up to date， I know we were at 700 a few years ago。

 And so you don't want to have 1000 individual components， right。

 You just want one component to be able to show information about each of them。

 and you will be able to use this convention to do so。😊，Any questions here？Allright。

LetsFind a way back。And so。I also have another example here。

 like matchcha and Boba are two different inputs that you could use and load something， right。

 And I also in the slide， because， of course， I know thiss a lot of information。

 If you're going through the assignment。 like， I feel like he said something about this。

 There is a link right here to the docs so you can access exactly the code that I had。

 so you can access it， yeah。😊，嗯。😊，但是一个。I break。So like whether or not like if it's you don't want anything but only certain inputs。

 is that the type， yeah？Yes。That。Yeah， I think so。 yes。

 So there are cases to handle something like this。 There are various ways that that you can architect your page。

 So either you can try to fetch for it。 Like you can say， does this page exist， if not。

 maybe you redirect the user back to like the previous page they were， That's one way。

 There's also another way that we will kind of， we're getting to， I think today， where。

If you make a request for something， let's say you make a request to comp。 I don't know 112。

 which doesn't exist。 You just immediately， the server will just reject the the page when you make a request and you need to load some data about that page。

 it'll just cancel there and then not redirect you at all。

 So there's different ways of approaching it。 But in most cases， using kind of querying or some。

 some data fetching will some of that will be required to to validate it。 Yeah。

 Does that kind of perfect。Any other questions here？All right。Perfect， let's see， so。Oh yeah。

 and then there's another note here in my file directory。 you have probably noticed these two files。

 which I've glossed over。 There's an underscore app dot Ts X and an underscore document dot Tsx。

 These two are are they required files from next Js。

 And they help us to specify some additional some additional information。 So for document。

 this is metadata information a lot of times if you need to put something in like the head normally of your Hml。

 the document dot Ts X file can help you with that。 So like if I go here。

 notice that in document do TsX， right， This kind of looks。

 this is the only thing in the next Js project that kind of looks like your traditional Hl file where you have an Hml。

 and then you have head， and then you have body and then you have all of that。

 So this is kind of a template， the next uses。 So if you needed to modify this。 Most of the cases。

 And I think for all the cases in our assignments， you don't have to modify this， but you can。

 if you want to。😊，And then the next one here is this app component， which is really， really useful。

 And there are cases we you're going to need to modify this。

 This is a special component that is essentially serves as like a wrapper for every other page。

 So you can kind of think of the fact that if you have some sort of global or shared UI a component。

 let's say like a header of a website or you know， you have navigation buttons that you want every single page to have。

 no matter like across all the components， you can put that in this app do TSX component and it will essentially appear on every single page。

😊，So。And I have a note here， right， This kind of serves as a pass through。

 I'm going to show an example because I think that that will help。 So if I go back here。

I want to first show that if I go to my website and I went to every page， right。

 every single page looks a little bit different。 So let's， let's go to local hosts 3000 again， right。

 So our home page， right look different than our course page， etc cetera。

 Let's say I want to add a common title across all of my pages。Well。

 you'll notice that in app dot T S X， what is returned here is essentially just this generic component。

 react component。 This is this particular component references the components that are exported from each of these pages。

 So if I， for example， load my course page that component there is going to be replaced with the course page。

😊，So if we want to add some common U I， all I have to do here is just wrap this in another div。

So I make a div。I add my component， and let's say I add a， I add some text。That's like bold。

 And I say website title。Like this。Now， if I go back。

You'll see on my website here that website title now appears on my page。

 but it won't just appear on this page。 It'll appear on every other page。 So if I went to courses。

You can see it's at the top， right， or if I have courses， comp 1，10， right， it's there， too。

 And so a lot of times， right， you might have maybe in most websites。

 you have like a top bar that has maybe a website logo and a title， maybe some navigation buttons。

 right， your header of your website。 And you want every component to be able to access it。 Well。

 this would be the way that you can do something like that。Questions here。Nice， all right。

Let's find our way back， Okay， there we go。Now， what I want to kind of pivot to a little bit here is to talk a little bit more about this idea of data fetching。

 So this kind of came up a little bit briefly with with loading individual courses， course data。

 maybe figuring out if of course， exists， otherwise doing something。

 So data fetching is a very important part of our applications a lot of the time we're constantly having to load data。

 you had to do this in A3 right in New York Times games， you loaded a worldl game。

 you loaded a connections game， So loading data from some external API is a very。

 very important part of building these applications。

And so in react so far in how we have been doing this。

 we have used this fetch function right in the kind of combination with use effect right in use state to essentially load data for our page right you did this in A03。

 you'll be doing it again in all of our different assignments going forward because we will be loading data。

😡，And so how does this look kind of in our diagram again。 Well， there's some server on the Internet。

 whether that was my server， the1 I made to give you all right。

 the New York Times Games Wordle or connections， or in the Pokemon example。

 there's a separate server that stores all Pokemon data and you need to make a request to it。

 And so what happens is your client which is here， right whenever our page loads。

 will make a request for that data， And then we will get some response。

 Now note that in the meantime， while we're loading this data。

 we might have to present something on our screen telling the user that we're waiting for some data to download you can see there on my screen。

 maybe I have a loading loading indicator， maybe you have like one of the spinners or progress bars that's indicating that you're loading something。

 And then after some time you get a response， the data has loaded。

 And now you can you can display it on the screen。 you can see there we went from loading to。😊。

Our items， Maybe if we fetched a whole list of items here， and we displayed it。And so this approach。

 what we have been doing。 Sorry was there a question， yeah。Yeah。Re that representative of the item。

有知道。Good question。 Yes， and and I think。So this is a bit。

 this particular dom tree here is just a generic dom tree。 So you， in this case。

 you might only have very few items that just says like one paragraph or loading。

 And then after we load da， the tree， after we load data items， our tree would be larger， yeah。😊，Yep。

 and so that is another thing to note， right， as we modify our U I， as react is re renderndering。

 it's modifying the dormitory as necessary to keep， to keep everything up to date。😊，Yeah嗯。你做的咩。

So when we like when we get the HTML and JavaScript， yeah。Yes， good question。 So we get。

 if I go back here kind of to our， yeah。We， we get data back。 So we get HTMLt L。

 We get jascript right back from the server。 And then what happens is is that we end up running this jascript。

Within kind of the jascript runtime。 So that what we talked about near the end where you have like a stack and and the heap and all that stuff。

 we are running these javascript files the same way。 So our browser， which is this entire thing。

 our browser is running that jascript with H TM L， when we get the HM L back。

 our browser is going to fill in our Dom tree， based on the HM L that was provided。

 And when the Dom tree changes， what the user sees change。

 So the Dom tree and like what's shown on the screen are linked together，😊，Perfect， right？で， right。

There we go。 So this approach that we have been doing in up until this point in a 0，3， as well as。

 you know， in in our， in our other examples， this is known as client side， a data fetch it。

The idea here is that， well， our client is responsible for sending that request over to the server to get some data。

 and then the server will respond with data。 And so while we're waiting。

 maybe we have some loading spinner saying that we're waiting for data or maybe we don't have anything。

 It is blank。 and then we fill it in later。 that's fine too。

 And so what's important to note here is that even though I've given this terminology of client side data fetching to this。

 you've already been doing this。 So this is nothing new。 If you use the fetch function。

 like you did in a03， that is client side data fetching。 So this is nothing that we're kind of。😊。

Describing is new here。 we're just giving new terminology for something we've already done。Right now。

 as an example for this， I also have some code here in my repository。

 and I will probably try and publish this repository as well afterwards。

 because I think that we've been using it a decent amount here。

 but because there's some extra setup here， I didn't want everyone to have to follow along and frantically copy what I'm doing。

 so I have it written out。In my organization's folder， I have this client side fetching。A component。

 And you can see that all I'm doing here is I am essentially loading from in my API。

 a list of C organizations at UNC。😊，I load it in， and then I save it to my state。

 And so at that point， my UI will update， I am essentially displaying a list of organizations here。

 I'm just iterating over all my organizations， and I am then displaying a card for them。😊。

So this particular page you can also see right here right but just by looking at our file。

 our file path， is this is the same route that we will use right because again。

 next uses file based routing。 So if I start at here。

 it would be slash organizations slash client fetching。 that should load this page。So I will go here。

And try that to local host。Organizations。Clients fetching。And there we go。

 so you can see that this particular website right loads a list of all of these CS organizations here at made our department to like a team right say social good。

 CADs， etc。Now， this approach， again， is nothing new。 We've been， we've did this already。

 but this is because we are making this request from our client or the clients making that request。

 this is client side data fetching。Any questions so far？Perfect。

Now I want to kind of bring us back to our diagram here。

 to kind of our waterfall diagram to put this client side fetching into context with what we've been doing。

So this was our traditional SSR approach that we've been using with Next JS where we make a request。

 our server generates some HTML， we get a response， we ask for JavaScript， and then we get it back。

But note here that in my website that I am loading C， S organizations。

 I am making that request from the client side。 So the client is making that request in order for that request to be made。

 My app needs to have the jascript download because that jascript is what's going to make the request actually run。

And so what' will happen then in this diagram before we're using client side data fetching。

We end up making a request to that server to fetch data。After some time。

Well get the response back in Json formats from the server。 And then after this point。

 the data is actually going to be shown on our website。

 so you can kind of see that up until that point。 And I know that my pointer is too weak on this。

 on the screen。 So draw this up until this point。😊，Right up until right here。

The actual list of organizations does not appear for the user。Right so at first。

 we have a white screen right here。Then we have some loading state。

 which might be like a spinner saying loading， dot， dot dot or maybe nothing。 And then after that。

 we actually have the list of organizations。😊，Okay。😊，Are there any any questions so far with this？

Okay。I think， yeah， we'll do this。We'll have a discussion for a few minutes。

 kind of thinking about this approach。 and you can use this waterfall diagram that I had before as an example。

 right right here， where we have our white screen and loading state and then data shown。

Imagine that I have this website displaying a list of C S organizations like app team。

 everything like that。 And then imagine that if I were to search and actually。

 I think my example here is a list of courses。 But you can imagine like if I were using my C S organizations website if I searched up app team。

 Carolina into Google， would my page showing the list of C organizations。

 would that show up in a Google search result。 Or in this case。

 if I have a list of C S organizations that I'm trying to load。😊，Will， will。

 if I search of course like Com4，26， will that page show up。

 Will the search engine know that my page is talking about that course， Com 4，26。 Okay。

 so think about this for a few minutes。 You can write your thoughts down in the attendance check for today。

 and then we'll come back and talk about it together。All right， everyone。

 we had a good amount of discussion。 So make sure that you finalize your submission in great scope for today。

😊，Who thinks I show of hands？ Yes， think that yes， Okay， no， show hands。 Okay， nice， so that is true。

 no， no is correct。 And does anyone have any， any thought or reasoning for that， yeah。

have there's on the call going through like the link that they're going to see that。对的。Exactly， yes。

 so， and we're going to be show we'll show this in the diagram too。 exactly， right。

 This data fetching here that we' are showing on this， on this part， which is right here。

 only happens after we get jascript back。 right， It's jascript initiated。

 But if our crawler cannot run jascript， then it wouldn't be able to fetch this data。😊，So。Let's。Go。3。

 So again， right， I think I had that， I had that little hint in case we needed it。

 but I think everyone got it。 So again， let's think about right in this diagram I already showed it。

 where would our process stop running if jascript was disabled， right， It would stop right here。

 because this is the time that we get jascript back after that， we cannot do anything else。

 We cannot run any more jascript at all。 And so in this case。

 the only website that we get back or that our search engine crawler would get back is just our blank page or our loading state。

😊，Okay。😊，And so what I want to do here is to show a quick example。

 so in my current page that I had I was running loading my list of CS organizations。

 I'm going to turn off jascript again just to show you that this is going to not show our list so if they go in here and I showed the Chromeway last time I just have it open in Safari coincidentally so disable JavaScript and then refresh our page right you see that we get our title this time。

 we get something back because again we still are doing serverside rendering so we render our our title and and our and our like the overall website title here but we don't end up rendering anything in our organizations list because remember that organizations list only comes in after we fetch the data。

 we then make the state change and that's what re renders the next time to get our list back。Alright。

😊，So。InIn all there is， and I have a note here that there is an alternative data fetching strategy that will allow us to essentially fix this problem of SEO that we have introduced with client side data fetching and so this particular approach。

 let's say that we make a request for our homepage already with SSR we are going to be trying to render our page on the server side and we're trying to make our HTML at this point。

😡，So why not also just load our data at this step when we are trying to render our page in the first place。

😡，From the server。 Okay， so in this model， right， when we're rendering our first H L page on the server side。

 the server is going to go and make a request for the data。

So that by the time the H TM L is outputted here， it is fully complete。

 even with the list of organizations。 We're not relying on the client to fetch that data。Right。

 so here you can see our final H T M L would include the data that we fetched server side。😊。

And then we would be able to get a result。 And the entire page that shows up will include all of our data。

 yes。So seasonal right to access the data。Data gets loaded on the server loaded on yes。

 and can be over in everything on the page exactly， yes。

 so all anything that we needed to load in terms of loading data for the first time。

 all of that would appear in this H exactly。Any other。Questions。All right。

So this particular approach， if the other one is called client side data fetching。

 this one is called server side data fetching。 So in this model， the server。

 right is the one that's going to fetch our data。And so how does this look in our waterfall diagram。

Well。In this case， that fetching for our data is moved from further down right on the client side to now as part of that server loading process。

 So we make a request to our server。 Then the server is going to go and make a request。

 Get back some data。And then the server will render the H。And so what we get back here。

 by the time of our first contentful paint， the first time we get some UI back。

 this will have our data in it。Now， it's still at this point。

 Our page is not necessarily interactive。 We have to go through the fetching process to fetch our javascript before it comes interactive。

But at this point， though， by the time before javascript has we run。

 we have data back visible on our screen。So again， notice， right， we disable jascript here。

 We still have data shown at this point。And so what I want to note here， though。

 is that this is because we move。That data fetching right to the server。

 that is still computational load that the server has to do it。 server has to go fetch some data。

 wait for it， then get it back and then render our page。

 And so if we compare these two approaches here， you might notice something like this。

 if we compare the amount of time it takes for our page to load in the server side version we end up having a longer loading time because we are trying to fetch data。

 the server has to fetch the data， And so that will take more time for the server to do And so we end up with this。

 And so kind of building off of what I already said， like you to discuss for a few minutes。

 kind of what are the tradeoffs of these approaches， and maybe which one would you use。

 if you were a software engineer designing a site， which type of data fetching approach。

 might you use maybe given some type of problem So'll spend a few minutes on that。

 then we'll come back。这个个。All right。 any， I heard some good discussions。

 especially here in the front， But does anyone have any， any thoughts on。

 on these two different approaches， Maybe a case where you'd use one over the other。et cetera， yeah。

 my perspective theR client makes sense you like want to quick take you don't want that it's anyone that like oh white screen fliping off yes。

 as far a server seems like it makes more sense like a business where they want the SEO and get people to actually click and yes。

Yes， thats great。 perfect。 So that is every， everything that said there。

 I think makes a lot of sense。 So kind of。😊，This is something that that I'm mentioning here。

 so I'll actually。I'll pull this up here in this note。😡，Is that typically。In the Web。

 in the web world， we want to try and minimize as much as possible。 the first contentful paint。

 The reason is because there， I think there have been， there have been studies on this as well。

 U I U X studies is that the white screen that you have where you see nothing and a page is taking longer to load。

Ends up making people click off at a higher rate， right， than just having a very quick page load。

 Even if there's like a loading spinner。 It's like， okay， this website did load， you know。

 so it ends up being that if you have a large， longer white screen。

 The amount of people leaving your site ends up being high。

 And so this is one case where even though from an Se O perspective， right， if if we're。

 if we need if our content is very important， we're trying to make it onto the page rank algorithm in some way。

 then server side data loading is much is better because that's better for Seo， right。

 But for user experience， client side data fetching is typically typically better。😊，Maybe an example。

 this is a very， very extreme example。 But maybe when you're playing a video game。 Like， for example。

 I know Minecrafting is an example where where when you open， when you click on a world。

 it takes a while like there's this loading thing and it builds up to 100%。 And then your game opens。

 right， you can imagine that if you just clicked on a world。

 And it was just like nothing happened for like 15 seconds before your world appeared。

 you might think this game crash， you know， something went wrong。

 So just having a loading indicator a lot of times is feedback for the user because the user can see。

 oh， there's a loading progress bar going， there's something indicating that this website is actually working。

 And therefore they will stick around a little bit longer。 So from a UI perspective。

 most of the time client data fetching is better。 And then for Se perspective。

 server side fetching is better。😊，And so therefore， in most cases， most cases。

 we want to prioritize first contentful paint。 And so the method that we've been using already with client side data fetching is typically the way to go in in a lot of。

 in a lot of cases， unless Se E O is extremely important for what you're trying to load， yeah。就。はい。

Base， where you could have the beginning of a site that server base and whenever someone lookss that they just immediately redirectx or fine。

So then they get the crawl as station lines that developed quickly。

Do you mind saying the first part again， I think I lost what you saying yeah。

 so you have two sets where we sure。If you click the server one for Fo or whatever correct client but the server one still exists quality got you。

 okay so。I think that that's a good。 I'll have to look into this a bit more because that's a good。

 good thought。 So I think， I think if I understanding what。

 what you're saying correctly is like too different for crawlers， What access 1。

1 page that's using all of this optimization。 And then client side， we use the client optimized。

I think most of the time。 and there might have been changes recently in the way some of these crawlers。

 I know that there's different techniques to be able to identify to pass more information to these crawlers so that it might be a way to dynamically tell whether or not the person loading your site as a crawler or not。

 although in most cases， I think it's you usually harder， it's harder to do that because its。

 it's hard to know who is actually requesting your site identity given time unless there's some like authentication or some something that the client passes along with that。

 Yeah， but it's a good thought。 Ill look into that might be something that we can see if there's been any anyone who's been working on something like that。

😊，Perfect， so again， here client side data fetching typically better unless you need it。

 unless you need server side for Se。 for example， blogs， I know a blog is an example。

 maybe individual， again， product pages， Se might be might be preferred here。

 because you want to ensure that if you're selling a product。

 if you have a list of a lot of products and you're selling a specific product。

 maybe the server side approach is， is better for that purpose。

 but for other multippo sites than client would be preferred， yeah。

I the SEO information in V toL and way and the user doesn't usually see them but products to pick up on to like make the client data fetchet more SEO readily。

Sure， so actually， there yes， that is a good point。

 The only thing with that is want to make sure that if， if that data is dynamic in some way。 So like。

 if it requires you having to look something up in in some database somewhere where it's like it's dynamic。

 maybe or maybe like in a case where products are being listed and delisted at a very fast rate or something like that。

 then it would be difficult。 Now， if it's like a static， if it's a bit more static。 So like。

 you know， in Apple， they maybe release a new iPhone every year at most。 So at that point。

 then maybe you could just hide， you can say like iPhone 17 is just in in the HTML somewhere。

 and then it will be then it would be better for SEO and you wouldn't have to rely on service。 Yeah。

 great question。😊，All right。So I want to show now how even though we kind of talked about both。

 this is one of the cases where it's not a clear cut， right。

 Like before we said SSR has it fixes the problem with SPA as to where it has all the benefits。

 none of the drawbacks。 And so it's an obvious choice。 This case， it's a bit more。

 it's a bit more up to you as the developer and it's more situation dependent。

 So it's always good to be aware of this。 because when you're designing your page。

 you'll want to choose the correct approach based on your situation。 And so for that reason。

 I'm going to show you how to do the server side data fetching in X Js。 And in the assignment。

 So in your assignment for Poex， you'll be doing both。

 So like your home page for Podex will will be client side data fetched。

 And then every individual poke one page will be server side fetch。

 that way you have practice doing both okay。😊，And so in Next year yes。

 the way to do this is a little bit strange。 This is just the convention that Next J uses you have to put a function in your component page in your file called Get serverside Pros。

 I' moving to show what this does here。Essentially， though。

 the idea is that this get serverside props function is essentially generating the input。

 the props for that particular component page。I think will make more sense if I show this rather than this slides。

 we go over here。I have another file prewritten called server fetching。

And you can see that we have this particular function in here。 It's an asynchronous function。

 Get serverside props。It's slightly confusing in the way that next Js does this only because it's in the same file as your other component。

 And so the line here， right between what code is running on the server side and what's running on the client side。

 a little bit harder to discern。 But because this is kind of a standard convention by next J S。

 This is kind of the only function that runs that that does this server side fetching。

 So it will typically be easy to kind of tell the difference here。

 typicallyy you have your component above and then underneath it， you have this function。

And you can see all I'm doing this function is I'm first right here。Im making my same fetch request。

That I were to have done above。In my whoops， let me open up the other one too。

 so it's easy to compare。In my in my client side example， I called this faction to use effects。

 This was promise based。 I then said， you know， I have a then and then another then to set this state。

But since my server side props function is an asynchronous function。

 I can use the await keyword to just create a variable with the result and then do that again for the Json。

 And then here， what I'm returning are the properties， the input of my component above。

 So you can see that my component here takes in a list of organizations as a property。Right。

 so this is input into this component。And this input is being calculated and given back by this get serverside propps function。

So this list of organizations that I attacheded here is going to be placed in as the parameter。

For this component， when next Js is going to render this on the server side。 And so at this point。

By the time we render this organization component， we're going to have a list of all of the organizations already downloaded。

 and then we will just render our component with that information。So functionally。

 if we go back to this page and change this to server fetching。😡，Right， you'll see。

 if I refresh here， you'll see that we have the same thing as before， right。

 So from the point of view of my user， I've server fetching， if I switch back to client fetching。

 right， the site looks the same。 Notice how when I did the client fetching， right。

 there was kind of like a， there's like a small window there where there's no list of organizations。

 and then there is a list of organizations。 But if I do server fetching。😊，And I refresh。 It's just。

 we get everything at once。And if I turn off JavaScript here， again， the key thing for our crawler。

And I refresh， right， You'll see that the list that I get back。

 my HTML actually has all of the data in it。Okay， so again。

 if I compare by going to local host 3000 organizations。Let's see， local host 3000 organizations。

 client fetching， whoops。Organizations client fetching。And I turn off JavaScriptscript。

And I refresh right here， I have no data back。So the client fetching the search engine crawler will not see any organizations。

 but here with this server approach， server fetching approach。

 my search engine crawler will see this information So these are all different optimizations that we do to and architecture architecture wise for our Web apps to make our website more performant from a U UX standpoint but also have better SEO right these are all things that as a full stack developer。

 we want to try and we want to focus on and really optimize as we're developing right Any questions here yeah。

Yes。They fine。Yes。Good question。 Yeah， so if we go back here。And this is， so organization wise。

 you can actually， I think， put this in either order， depending on how how how this happens。

 But let me， let me write this out。 So what happens here。

 you can imagine that we have some server and the client makes a request to the server for a page。

 So the first thing that runs is going to be this function right here。 get serverside props。

 So this is the first thing that runs when we make that request Okay， to the to the server。

 So here you can imagine that me let me draw this here。 I have like some。😊，Some server。

And then I have my my website， and I'm trying to load this page so。I make a request for it。

 so this is step  zero。Then the next step is my server needs to fetch this data for the organization's page。

 So that's that's the next step。 So the server will fetch。

The data that's needed for this page to to be rendered properly。 So we run here。

 this particular get server side props function。 This is that process of how do we load data on the server side。

This line right here。 so we line 18 is that process of us fetching from this Com 426 server that gives us our organizations a list。

And so this at this point， get some we get some data back。We convert it to JO。

 and then it's now time for us to render the component and kind of create that HTML page the server ultimately will respond back with with HTML that's fully complete So at this point we'll say that this is the component right I'm trying to render is my organization's page。

 Well， I'm going to take the data that I fetched which was here in that step one the organization's data。

 And I'm going to essentially pass it in as like a parameter or a property into my component function。

 So just like any function you pass in you can pass in an argument into the same idea here where this right and all react components are functions ultimately And so we can have some parameter in here。

 for our for input typically in the past， we had a good example is actually on this page with our organization。

😊，Hard。Right so in this one， we have organization as an input。 And so in the past。

 we would have inputs into our component function so that we can kind of， you know。

 pass data downwards。 In this case， though， it is the next Js server that's going to take the data that it fetched from this step one and it's going to pass it into the into this parameter here。

In the next step。 So at this point， this parameter website do not mean to clear the entire thing。

 But this parameter here， at this point， after we fetch our data will contain the list of organizations。

 So it's like organization， This is， this is a list of items。 And at that point， we can just。

Take and render our， our page with that input。Does that kind of yeah， yes， yes， yeah。

 So that's maybe I should have， I should have mentioned that。

 So in this any time we include this function in our in our page next day as recognizes it and knows that this needs to run first。

😊，This is the only thing with next J S。 And， and you'll， you'll kind of see。

 And if you read some of the documentation about it， too， it's a little bit。

Some of this stuff feels a bit magical because things are just happening。

 It's all in one file and next handles it。 So the ordering here in the specifics。 it's like。

 if this function was not named， get server side props， it was named something else。

 it would not work。 So next just recognizes that this function exists。 And then it will run it。

 And then it will compute the list of organizations and pass it。 Yep， yes。😊，This house。

I know that that organization is like a list of organization like that based on that data just sure。

 yeah， I think I so this what you probably should do correctly is cast it so as unknown as organization。

Like this like you would you would cast because this Json。

 any time you get Json back from a from a server， we never can verify。 It's just going to be Json。

 We don't know what the exact shape of it is。 In this case， I know。

 because I'm the made the server that it was going to all be compatible。

 But if you want to do this more correctly and have an air thrown if something went wrong。

 you can try doing a cast like so。 I think one thing I'll show as an example is。

 let's say I were to have changed it。 So if I just said， let's say Json dot fo here。😊。

And if I did my cast and I load this page， we should get an error back。So if I refresh here。

Very we go。 You can see that we have an error because our type casting did not work。

 So this was because I knew what the shape of the data would be like。

 I just passed it in and it would work。 But if you went in and， and if you weren't sure。

 then you want to make sure that you do some sort of like。Proper casting of your type， yep。

Any questions on this part？系。I will say good news with this is that in terms of next Js。

 this is probably the most complexity that we're going to get in this class。 So we build up。

 we talk about serverside rendering， than we talk about their two different types of data fetching。

 And this is kind of the ceiling in terms of next Js's complexity that we'll be getting that we'll be getting into。

 we'll be talking about a lot of other things and building up our app。

 But even though this does seem a bit maybe less intuitive to begin with。

 especially the way that next handles it with this function。

 as you get the chance to play around with it more， and you will in a 0，4 with Pox。

 this will become a bit easier to see how all of these pieces kind of work together。

 and we'll be using this get serverside props function in the future assignments as well。

 So we'll have a lot of practice right。😊，So finally here just to。And we're right at time。

 So we'll have this very quick recap。 I just want to put on the screen kind of what we talked about this module because there were a lot of terms。

 how they're related is maybe harder to see in the beginning。 So I want to put it in this way。

 We have two different categories of things we're talking about。 First one was Web app architectures。

 And then today we talked about data fetching methods under data fetching methods you have just client side and server side rendering。

 Those are two different types of data fetching that we talked about today。

 And then under web app architectures。 you have the multipage app approach or you have the S approach with a router。

 And then underneath S， you can either have your standard S or you can have an S with server side rendering。

 And we are working with next year in this category right here。

 So we are doing an S with server side rendering and your data fetching method will be up to you as you choose。

 All right， so we have。😊，Before we have the next lecture。

 we have the chance to work on the assignment， you'll be able to practice all of this stuff in a lot more detail。

 If you have any questions， please come to office hours and we'll see you all next Thursday。

 one week from now。😡。

![](img/8c744598230265b33ddf0c6e9b987f26_5.png)