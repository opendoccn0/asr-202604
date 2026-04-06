# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p15-Lecture-15---Web安全-part1--BV17YQmBoEG9_p15-

So it wasn wonderful to start early today just to throw people in with us。However things。

 how is Jola？Ths up， thumbs up。Various signs of I don't know how the children。

So how many people have made some progress on？对 okay， perfect。So remember that I have pocket at one。

 so if you have any questions orre stepping something or you just want to end。happy。

So today we're going to change the course a little bit。

 we've talking a lot about minor expectation we' gun down the rapid hole of understanding what's happening Ex Emily said Linux and Win and mother。

And we're going to not with a completely new target， which is what。So this would be super fun。

 so we're going to hang our account。Ands ocean of slides here and there have some fun concepts over your。

We're going to talk about multi at something called OS top1。

 which is a list of the 10 most common vulnerabilities it's done every single year it's updated。

 and some of the things we're talking about today are and have been on the list for the past decade or so。

So we have always a consistent amount of new vulnerabilities coming on on the web but somehow this don't go away。

 this is what anonymous uses is to attack everyone， this is what the Chinese。

 the military as well the Chinese kind ofspion units used for attack and it notally。

 it's a very common form of attacking， it's also very simple， look at it。So let's get to it。

If this works。So how many people have？Taking some questions around。

 least knows something about how the web really works。One person， thank you。我你下如果。Okay。

 there's a simple to。It has like all sorts of content and cap videos and stuff is amazing right you check it out so among of the things of you on the website just that you open up your browser and want to see that I want to say a TVV video video and so notice that you enter in your bar like a particular URL。

universal resource。You couldn't hear something。the browser will figure out that， oh。

 I'm supposed to contact this server over here， the server here running say an Aphima server repeat something。

 how let you know that this is the server， well it looks at this URL。

 it looks at the first part of it before the first slides which is the domain name in the context of the DNS serverver。

 which we'll learn about two classes from there。T out like， oh。

 there's an IP address just attachedt test the server。

 I'm going to send an PC packet to that server I'm going to send some content along with the request and we'll see what they little and then the server have been like。

 righty， I'm supposed to render the content for this person over there I' was supposed to render something called folderold and then page and not supposed to provide it with the argument ID equals five。

The first is that it runs PSB is program language used to file web on the server side to create an HTML page to send and as part of doing that。

 what's going to do is that it can issue a database query to its own sQ。

 which could be minus s server it could be。Cllly a separate machine could be My SQL right a different service。

 SQL is a database， the SQL is a structured query language for databases。

 so if you have a relational database which the fact in the past distortion content。

 this is how you talk to that server。Okay， so it maybe be asking a question saying， hey。

 who is this guy number five here， oh， it's like that over there。

 so I'm going to customize the web face for this to be。Back， it sends a bunch of content。

 include images， it includes V HTMLL page of Excel， thank you so much。嗯。And CSS。

 which is only just a figure of layout the right， that's a typical request。

S for nothing bad something？So none that all this HTML or on this JavaScript is that ispat from the server。

 which is just a the big。It's a big kind smmoga board of content。

 the next thing going happens is in the browser I try to interpret it and try to create a layout out from it。

So Luca dates him out and tries to create a tree。Out of everything that's happening is at the SMs the Do tree document object model。

 so the figures out， here's the document。It has of the document。

 and other that there's a title of the page， which is the thing that comes to the title of the browser itself。

 the quality， and then has an anchor and the anchor has said value so forth， giant tree。

And then it's possible its render to try to please everything。But in all the pictures and so on。

 that's how the web works in the notes。哦 okay可那。Now， the way youve interacted with the server。

 an initial request uses a protocol called HTDP， which is why you write HTTB colon backlash Flash。

 you say， hey， there's a particular way in which I want to communicate with the server。

 needs to be protocol text based protocol that has several different types of requests amongst common of which are gap requests。

And of course you' friends。I you know difference。Yeah some people get a request for retrieve information or post requests send。

A little bit in both cases， if you get information back and I get a good one get。Yeah。

 as part of the URL you send on the， so first here。

 I equals5 is additional information submitted with the get request。

Whereas if everyone to first as well gone or something。

 you never see your password sort as part of the URL， do we know Stan？

It was hit like log it or something， that's because it's sent by a poster test was used for form submission or for sending a file or something that's kind of bigger。

 or if you want to be a little bit more secret to one to use posts，Kind of a huge difference， but so。

卫身。对。听到。What is it with the web。Because the browser is pretty much the。

Most insecure part of your computer。There's a number of different types of attacks that be imaginary and they're going to be a little bit different from the types of attacks that we've be talking about in the past we've been talking about usually some malicious person with permission attacking us ever。

Or possibly compromising a user and then using that to log onto a different。

Here we're going to have a variety of different setups。

 so from the kind of attention to the threat model。

 this is something that as you start working in the security industry。

 it's one of the first person that come up with if you're thinking about the security of your organization。

What is the threat model， what is the threat model mean， who' is going to attack you。

 what kind of an organization could attack you， what kind of resources do they have。

 how are they going to attack you， what can they control， what can they control。

 what do you assume is safe but is not safe？喂。So here， for instance。

 one example would be that there's an illicit client， attack for little service， right？

These are called- there's a variety of different types of the attacks one of thecoian injections。

 which we'll talk about SQL injection for instance。How system traal？

Suppose that instead of saying like， hey， can you open up index that is amount。

 we have an HTML file server， I say can you open up to file dot do//// ETC or like some file' supposed to have access。

So if the server is unaware that it should justdain in its own directory and be like， oh yeah。

 that sounds good， I'm going to go to talklasla with the retired director and the prime director and so forth。

 then it just get any。Can follow in the， with an an example of file systems controversial。

Rogan access control。What if the server is trying to keep you out in some way and it doesn't check you properly？

For instance， it may send you a cookie that says。I'll talk about cookies piece in a little bit but the idea of a proof piece that you' always send it back with any request。

 what if I give you to is I have authenticated you， spring that back。

 like just let me know that I have authenticated you before。再信息。So the person like，H on。

 I am authentic centate， you a cent before。Hello yeah thank you。 follow on。

But it obviously doesn't work。So we have to think about how we authentic images。

 so programs thing here now we could also have a separate type of where the server is attacking some poor little client。

What would be an example of that versus clickjacking， right。

 this a server that like presents you with something that looks like a legitimate content。

And when you click on it， you're not actually clicking on the link。

 you thought you were clicking on you're clicking or something like。

Like something on Facebook or authenticate somebody get to execute script on your browser or any other thing。

Taxing money to your friend or to you what。いわで。嗯。History probing。

 figuring out where you guess it' been and then sending that to the Democratic National Convention or whatever it is that you do。

 right？knownoing where you doing something that。Well so you very interesting。Fishing。

 think fishing a bit， right？Yes， we is fishing。这范。Yes。Welcome to back to America， you can passport。

你니天就。谢谁。Also the even more complicated kind at least trying it to。

 we're going have a malicious user over here in the left trying to attack other users。

Now this has actually been pretty transformative since。In comparison to the types of overflows。

 we've been talking about in Livingington。Con for海てどこ。This is。

What do you need if you want to try to steal information。

 which is by and large what hack is about today。The previous steps of the attacks I been done but are na of information。

 but they're about controlling somebody else's too。Owning somebody is know。是因。

Particularly care about the server， you describe of like who else is using the server。

Access to their computer there。In box or whatever frame。

 so this would be examples of cross scripting where I put in code that somebody else who visits the same page will execute。

And therefore across that request board you will variant of the same that remote script inclusion。

When you open up a page， it includes a variety of different JavaScriptscript stuff。

 and one of one of those JavaScript things is something malicious。

Sys your cookies away or opens up your history and from submit it。

 or figures out what Facebook blog is。That could be bad。喂。Or do have another press？

You have a malicious server。Was in a mash up？冇。そ example对。So this is again。

 something that supports click checking， so this could be something like。Do have a。诶。You know。

 a server that's。Yeah， the same example as before， you have a server that's serving content and a part of it is served off of a different note and if that note is compromised or or for instance is something that actually happens is that。

You have information on your domains， and then when you get power of if your domain expires。

 we guess who buys those domains。You do。So why would you buy that way。

 because not everybody who previously relied on the stuff that's in your domains？It's going to。

Once know your' paid or you're going to have a high payre as a result of having a legitimate site that people linked to。

And therefore， was to put it there oh， we included like the JavaScript。

 though on some question that's no longer functional。Well。

 that job center get replaced with something very at fire。嗯。For instance。

 somebody found out that like all these double take ads。

 you were able to actually sign up with an ad that had code inside of it so that everybody who like opened up a legitimate site like CNNnn。

com would get like a little ad Iframe and then the ad I that was trying to like figure out if you were susceptible with several types of mal wearing。

お返しだった。咩住。We talking again， information daily， I'll put some good stuff there。

Or you can have a malicious user in a multi serverver application where you're contacting different sites whereas you contact Facebook get to allow some other Ats from a completely different server to get access to your account so what if you misrepresent this information or you don't send it on or you have to get a completely different app。

Right。I can sign in to someone else so knowing that you pretend effectively to be the。

the intermediary。嗯。Why going for free。Well if you intercept the whole total that's used for payment。

 right？You're in the chain of where authentication happens and you just snatch out of it and say like。

 I'm actuallym going to replace it， we'll take examples of this。But the point here is。

 you have a whole bunch of different fenots。So it's very cognitiveant is where we are。

So let's start with injection flows， so we're going to have a whole bunch of things to talk about。

 these are illegal。应该就是他。We had several of books。What was the key thing that was wrong？

Why were we able to exploit buffer for？即关唔使。That we were。Right， but why is it a problem？

You could overwride stuff， but that stuff had some other properties than just the regular data。

 right？ItIningently datata。With control the of。快。Sa thing happens here is like if you send untrusted data to an interpreter。

Data that somebody else。Provied， for instance， if hub supposed to。

Sign onto to a page as I'm not supposed to put in my name， what if I pitch myr stuff in my name？

Well put in code or something that will be interpreted by a someone has code。

Then I have triggered an injection clause， so let's take some example of。

This is dependsン this whole standardsです。So it's a result of the possibility of interpreting data this code。

No。Let's take examples So here's a kind of a tip of the scenario。

 you're on some site and the site happens to have some functionality， for instance。

 it could have this beautiful thing for free。What does camera do？Well。

 you entering your App and it does some stuff， and then it responds to this kind with the authorism。

이个停가。冰。エさていて。Yeah， so it's usually a program that sends out special。

Pak is said to be a protocol called IC&P， which is just a packet that。

Doesn't need any connection or anything like that just sounds a nice to be pack saying like， hey。点都买。

And so it's like yeah I care about of packed it back right and so the whole point of it is to measure it to do two things figuring if the other server is reachable and pop and second is to kind to measure how long it took。

For a wrong trip， but you send to back in and fact come back and you get like this doubled the distance of like how long it took。

So it can be useful to figure out， right？So suppose you have a ping for free application。

 like you first issue your routers， your gaugeway at home for your internet。

 they usually have a p feature。How would that be implemented it。Well， on this website over here。

 it's probably going to have some HTMLM form that was panelized this。In turn I allow， you open up。

 you create a form， and in this form we have two fields well as going there's a texture for IP let's put this one in here。

 and the element is a submit button。So the hit submit。

It's going to provide what I type in here said I。To。This current site as opposed posted。Okay。

 so now on the server set， there's something that's going to interpret。

A poster request that has an IPC。算你自。People was going by？So could something like this。

 of course it's written in PhHP， which is a fairly typical choice course Facebook is written in a variant of PhHP。

 for instance， F。So you might take a part of the request here specifically in the field that's provided it's called an IP。

 it's called a T overca remember we're just going to do something like system， you're going to say。

 hey， open up a program called payments there's a standard utility and all nodes become  Tri to5 paying to cop。

Anding， I want to have three packets and I to provide tea here as5。Yeah I can't accept the person。

So of course， if you put in an IP address， it's going to just ping and then the output is going to go to this variable called oh and you're going to print that out and that's through your response so you get something like this。

P it 127，01。 and this is the output from running the class。情報し。我 don't your half。没有我。

Volume will higher who。Is it you okay？It's like on the Richter scale， I like。Doesn't register？

don't do another comment。我就各娘那个看嘛。Comman， okay， so how would you do that？

Sam me call them and then whatever command。Wait， does that make sense？Because in essence。

 this shell actually care， it doesn't care what it's executing。We boom a string of the men as well。

 guess what it will do， how can you like？Even though the intent here was just put in an IP address。

 there's nothing in check that it was just an IP address。It's the strength from a user。

 it's a malicious user at that。Of course， this doesn't come up in testing because nobody has testing and makes websites like these。

てか単にするだ。诶。So， if you put is。Like you said， another command， let's say LS。

 what would the output look like？We put a semicolon illness。我と。There are being stuff。Information。

Oh no， that's very exciting。This kids a lot of teenager is very excited， but kids are anonymous。

We'll back your website like this。Now that's an information disclosure on noity， right。

 you can know stuff about what at different folder。Could you go a little bit further than that？

So in小 code。来すごさ。学。我啲嚟做。Well， there's not database right now， right？

Like what you said like for it's technical。president it was more exciting， yeah。

 so you can to have a whole program， right？But how would you kind of turn this into a shell right now。

 what you do is a day just keep entering semiical and whatever you want to do and that's fine。

But supposeupp you wanted to just span the shelf。这说实话。まじが。



![](img/7050550f8488bfe43058b5126a9e109e_1.png)

Oh， this is the fun trick to know。僕らな。It tend to be pretty standard and C is what we tend to use to say。

 hey， open up this program， bin Bash。And put it on port 31337。Once by。

 it blocked by several routes the。It's only used to the market purposes。嗯。

So31336 then something that So yeah， well what's happening is that this is load up a program。

 that program is going to be listening on a port and if you connected to the web server on the port and oh look you have a shell or you could have it other around to just have this。

That can connect to your command and control server that you have hacked somewhere else。

 and that service is there。It just that gets connections from various hosts that you hack and whatever gets a new connection it adds it to this pool of zombies right now you connect to your command and control service and all your zombies and be tell to do stuff。

I into modern pot hering。放啊。Let's look at a different kind of class of injection here。So， suppose。

We're dealing with the database on the， the server has to look up some of stuff。

Stuff that you do in the bicycle。Most opposed to pants that you're opening up is like user that the experience has an ID5 frame。

 but my happens is to be saying like， hey， who is this user that has user ID number five and so you're like？

Let me think all it is it ra。AndSo raise it comes back to the server' a response here。

 and then wheres it gets sent back to the client。Or maybe the PhP set itself or under the pace of lowcom back razor。

What's a difficult interaction。Okay。No， you didn't remove your a didn。

Could the hacker have back on what。した怖。勉でございます。全解。W how what to do。But it's hard to it in。

 I'm sure this prime here from the hardpo can。と喂。あ就是ね可可ま可ね。

something like that or you can just modify it very a little bit I like or the user name is minus1 or at man equal is true。

So now goes in here and suppose it's just one admin user goes in here're like so everything a user used to write these my or admin is true Oh all of a sudden the data you provided the minus one in the string is not being interpreted at。

ICom out。Its a problem。the did is going to be on， let's add the user。那时矛盾大概都没有。

And there going me a check in the piece says like， if the user locked on in amin user。

 here are extra privileges。You're really bad。Here's an example of why this is bad。

 here's a little thing called card systems， this is a company that a backend thing for a variety of transactions in the early days social and there's a signal attack in late June 2005 that stole 260。

000 cardiac card numbers from database and of course the database was unencrypted because reasons this is one of the reasons for why we always encrypted。

Credit card numbers or don't store them at all， according to the standards that I know of for processing and credit information。

 they 43 million credit card members。This is bad for a company。

 in fact you're so bad that it could put out of this。

What's funny about this or we're not even funny what's hysterically scary about this isn that this is a small attack。

 let me show you what's been happening since then I'm going to show you a little timeline here。😔。

Let's look at the world's biggest preacher。2005 well。

 92 million users Okay I'm just gonna Okay here's like this was famous and said well we're just gonna go up and oh here's the card systems over here40 million K T Max 94 million Heartland RockT Be Dropbox I'm down massive American business hack。

160 million from 70 million what Blizzard Appledo Yahoo you pay AO this is just today。

That's just like the ones that are big enough to kind of make authentic den。

 there are things in here that say， yeah， love who care。Like this is insane。

 look at the pace that have been had on my space。Actually well all sorts of fun stuff here and you can actually go on this page here and tell it to include。

Oh there' go say again。Oh there's a security kind companies in here。

 thereuntu let's see if there's a security company somewhere so many pictures。😊。

So Sony uses this for anything then。They had like chief the security officer。

Who filed for special exemption to allow users to have really， really， really crappy passwords。

They're artistic typess， and they won't remember like。

four letter passwordsAnybody in the world could have hacked Tonyny， and boy did they？



![](img/7050550f8488bfe43058b5126a9e109e_3.png)

He has been fired since。Yeah。Anyway， so yeah， there's a whole bunch of stuff in。

 Yeah there are banks and all such on。what's the place of Syrian government whatever Okay。

 so just to give you a little glimpse of what's happening right，'equ。同事は？

What do you have to know why？Oh yeah， so here like this is using some crystal ball thing right let's go into the details of how you figure this stuff out。

 that's a good question。So let's do a little just over your SQL。

 because this may not have seen how many people have seen SQL before。Okay。

 all bunch shopping so's just start a quick review。It's this。

1980s approach to databases that has become the standard for how we deal with in itself。

 a query language for a relational database for every single data entry stored is a tub or a row or involving SQL pars。

So in every single row you have a number of well definedfin columns of information。

 so for instance if there's a column here on a particular time， you may have some value here。

 you may have a value there and so forth， and so you have here two rows， three values。

 each of them with the correct corresponding to its column。So as an example。

 suppose you have the user statementr， the user table usually comes from some sort of ID or identifier。

 in this case here user ID， which is usually the role inference。

So I was maybe the first time off the user the last time， the username itself。A hash of the Ash。 Oh。

 what a novelty。When would you take the harsh of？那と。Yes me。

 let's start in the passage because you're going to get high。😔，But when they get hacked。

 they don't want everybody these passwords to just leave medically seriously。

You don't need to store it， all you need to do is take whatever the user are in。

And appropriate you should provide a passion and see if the hass match。Thank very。

And maybe an allvaar like， well， I have this admin of JPEEC picture that's still picture of Mr。

 Admin and so forth， there's of course， have some notorious user。I。Use yourname one through okay。

 great。And the types of columns here are large chart 15 15 by。Chaactterers， and I'm like， see。

Theres the length limitations are enforce is no problem。And there's just an integer。Great。

 so what can we do with this， suppose they don't know the table here。

 and this is where the whole relational comes into。There's a specifically called Coms， and it has。

 again， a user ID。Com I。And then the text of the comments。 Now， why do you need user idea here？ポイントで。

The point is that we can actually relate to the two tables。

 we're going relate user here on this column on the user in the column saying， hey。

 I want to know all the comments written by user 83。I know who that这。

Like as very clearly like I can say， you the three who is this gallery here packed of me。

 and I want to know everything that this personian wrote， which is only this row。

So we to make queries of this form， right？😔，没有。When we put together a whole bunch of tables and these relations between and what you've ended up with is called a schema。

 which is just how are you going to use this database。What tens of crews are can be running。

 how are they're connected？嗯。A basic query in equalQ with E select， which is a projection。

What you said is on， hey， I want to know all the rules that fulfilling some particular criteria。

Fromly Saturday。So we could say， hey， I want to get these columns from these tables as long as these conditions are。

So it could be a list of different colonies， if you're going to be， I just want all the stuff right。

 I'm greedy， have they the less。Or it could be for the tables， you're sayPay。

 here's a separated list of tables， you may going to give each of them a name for the query so it's a short time。

Expression is a boolean sequel expression to be something like I want this to be equal to that or greater than that or want this one thing over there and the one some other condition to people build。

做。If you want to do comparisons with strings， you usually use str clams。

And then of course you have all the stuff that maybe not everybody could knows about。

 but you can have comments in that SQL because it's a proper form language。

 so in MySQL is a hash mark，It's two dashes for status as we。that pointWhy with throwing in there？不是。

Anyway， so let's take more examples， so here's the select that query from the database from before。

 I want to get all the queries now where the user ID equals  two。So in notice words。

 I get every single column。From the table called commentss。

Where the column called usercer ID is equal to the value too， so I back。

 I want get back these rows here with these relations。The two two architecture。W's perfect right。

 exactly。So。Then we have this notion of a join， which is what happens when you want to take several tables together and you want to kind of assort them in some particular way。

So foresis， let's anyone wanted to know。The username。

 you want to get the comments and don't have to username will will post it。

 because if you look at the tableoid there， there's no username。

So how would you do that all you can do that through select actually select supports a built and join and say。

 hey， I want to know the first name of a user in the user table。

 I don't want to know the comment itself。From the tables， users and comments。

I suppose I know two tables and now I want to link them together。

 I want to say I wanted to the link in the following。

 I want the user I in the user table to match the user ID in the comments。

The amount the relations that get back is going to be。The userr name。

 and then the corresponding come， and I can have a whole bunch of these from drawing you could have。

So all12 religion， but we're going to have an additional con saying like I want。

The comments from user ID number two， which is how be Gordon？So what I get back is pour an all sugar。

 or on butter duck mill。Whatever word have it name。会上水。来我咗支服。Here's another useful thing for hackers。

Well， do we have a select query。And I get all other the comments from be them too。

suppose I wanted to add something that was just make the expression match everything。

 so instead of filtering out only things that are user strategy number two。

 I wanted to just go back and give me everything。I could say like， I when it took a kid。

 you should name number two。Or anything really？Are you thereOr if it's true for this row。

 that one equals one？Yeah one。他超我。If it go to say or truth， which actually also work。はれ？

So why would this be useful to us this query would？Now should producing tire。退出。

You pick that the entire conversation。What have this could。



![](img/7050550f8488bfe43058b5126a9e109e_5.png)

Here's an actual code from some PB page。And we're going to figure out how through。No个。大考。

So exactly what I read。Or one。Okay， so then we're going to have what's actually going to get issued through the MySQL server is the query select first and last number uses where user ID equals。

我。Maybe or1 equals  one right， so you put something you say。IT equal one or one equals1， right？

So now what we've done is that we've done all the first that've done all the last things。

From the third， this is the outfit that you're going to first mapping。

 certain math math and so forth， have caps that are technical for whatever reason and so forth。

 right？今日は。Yes。You mightine how far it is defined find this on that。Larging pays for your better。

Your bag。Now， okay， let's fix it。So what happened here， the query was this measure I equals I think。

 to put quotes around it， right？Let wondering right。Doctors。Youre hacking other？他去了。

Just put another quote。You put another card。You goes like one and then I quote the then two your four equals。

Or1 equals one， but then you're left through this extra quote that's going to break your query。

 right？F one。put， oh you go a comment， right， they'll get rid of the quote。

 or you could have like one equal open quote one， and then you get the close quote or something。

근데 was。Comments are in。But theyre other put like one quote。

 and hour outside the IT building guy or one equal plus one。Semiccol， comment， everything else。

 et cetera， all this stuff to make this stuff。P there。Mostly little happily obliged。多咗。



![](img/7050550f8488bfe43058b5126a9e109e_7.png)

Or can go even reverse。Instead of just like getting all the user names。

 you could really go all the way in and say like， hey。

 or you want to a drop table what's the world guard with permission from the world of course ethical？

Of course， I don't know if this actually work。

![](img/7050550f8488bfe43058b5126a9e109e_9.png)

We actually introduced this last ex CT column， right， we' seen this about army tables。君なたしいね。今時さぐな。

You bit version specific by that。They fault them， right？I the names in Iceland。

 the half of characters。And I found out why， so yeah we have this program that we can change and it's like。

I those32 characters。作为规一发言人。没。So。Now， one of the questions that Kimmall。

 which is very prescient of you， was， hey， how did you know that you should put in user ID。

 like user under ID， how would that even be known to you？

Because you're just in pack seeing a face and you put in。The extra stuff in this saw break。

 and now you suddenly know the table there。Well， let's see what techniques we have。

 it's essentially part those little bit up there。First thing that we're going to figure out is how many columns are there in the query that were' situated inside。

 because we can't see the query usually。And then what are the names of the column and then also what about the other papers of might head interest？



![](img/7050550f8488bfe43058b5126a9e109e_11.png)

So for disprobing the number of problemss， here's something we can do。We can add the order by。

So as a part of the Select query in SQL， you could actually tell it。

 get me all those results that I basketball about， but please sort them according to the following。

If you order by or you specified table name， or you can actually have a short answer which says order by the first column limit。

そ实そ。IfYou put in the square over here and it's going to get- it's going to become this square over here。

 so that first thing from the last thing fromuter where user equals one order51。



![](img/7050550f8488bfe43058b5126a9e109e_13.png)

I failed the extra quote。Now if Im put it in the number two or three here， that's say in three。

 and there's only two column beingqueried。Okay they' Eric。你睇 know。How many column？Yeah。

 I wanted to I them this chat too， right。Suppose we could have tons and tons of。

How how would you check。ああ、会さに同じても言さいね。The fastest way to doing it suppose there's like amost hurry to call for other reasons。

It's5 food。By6 or to high oh tomorrow。

![](img/7050550f8488bfe43058b5126a9e109e_15.png)

被告。What about the names？Well you can keep trying， you could them to say，Well。

 the first underscore that's going to be。Pro the younger score now it's going to be back。

Unfortunately， there's the thing， well or unfortunately， depending what side you're on。

 which side youre， you witness us against it。嗯。There's something called information schema。

 which is this kind of master table。All the names are all the different。

Followingols in all the different tables， but it's always called information S。啊。好唔 no。啊。

Another question， what about down other their tables， you're stuck in this kind of user table here。

 maybe that's not you want to be， you want to be in the passwords table。

 you want to be in the table that。I don't know， has all the credit card numbers。With privilege。

So to suppose you on。Of course you now expand your knowledge with dissequ in syntax。

 and you realize sense like， well sometimes。When you're select query。

 and you want to get the output of your select query and merge it in with the outfit of the different select query。

There's a cuic code union。There's also one called interside。As never all the kind of stack operators。

 what union will do is they will take all the results from your first query and then also them in with the results within a second today。

 so if you don't have a semico that's functioning for you。有月。So here think your careerier， okay。

 so that first thing the last thing we uses is what you7 is one。

 and also give me all the eris passwords pharmaceuticalmetric。Now。

 why do we have to know about the number of colleges？Well。

 it was actually specifically telling to figure out what's right here。

Because if you take a union or something that has a different number of columns。

 it's going to have an error。So here refer to this vastly or and number of especially more columns here in the this。

 you could just said you surname comma， past your thumb along， go along。

 to just add it end with the fence empty。Colums or constants you'll be good to go。放回。

Take close attention， there would be a lot about this。After。 Jordan。



![](img/7050550f8488bfe43058b5126a9e109e_17.png)

First，' focusing on the place。对。对そ。Notice how all of this kind to relies on us getting error information。

Think about that for a second， the error information is your best friend。

The fact that we know that oh it's getting there in this way or that way like you think about making a website and you're like。

 oh， something failed a better let the person know what failed。

Well think about the security ratifications of this ideas。This is unevably。Useful to attack。



![](img/7050550f8488bfe43058b5126a9e109e_19.png)

So Francis instance。If you did a select query pay， I want to get this in order by three。

 I got the error message， I'm on calling three。我那是N。Well I then calling first。



![](img/7050550f8488bfe43058b5126a9e109e_21.png)

偷调话。No。

![](img/7050550f8488bfe43058b5126a9e109e_23.png)

Suppose that you suppress all errors。真咩。他希模。The fact that I've gone one slide ahead and then come back very fast。

just that correct yes do。It's called blind equal vector。What are asking you to do。

You have no error messages's coming back。嗯。睇。Oh， time is this nice little of side chamber that could be useful。

 I love idea。

![](img/7050550f8488bfe43058b5126a9e109e_25.png)

So where is there somebody authenticated here，y？Who's usually the fileC team or going to go select further and then get background？

こつもとなやってい。And coming back you， don't get the results in the。都第二个。嗯。

We're in the realm with blind signal injection and we either get like a generic error of paint that doesn't tell us anything or even nothing at all。

 right so the approach is exactly what we' say we're going to like hey。

Let's take a look at some of the side channels for instance time and just ask you all tos of true false questions since we're are going to get no error。

Or somewhere， or we're going to get this took a lifetime time or to him at all。Iary。

Let's the yellow one， the first first is I'm going to know what the user name is。

So what I could do is to say， hey， if the SI character of the first character of the username。

 the substream 110， if thus equal to 64。W is。Then he lay by five seconds。こ長に。All the way so， now。

 either you're going to have to wait for your pa five seconds or you were not。

Remember you know the first chapter saying。But first， this is what happened for Senator is A。5e。

A I work here。Now notice you can also do exactly the same thing as before。没し。You can primary search。

T。So it's like a really well spent afternoon。喂。Now that's actual tru index， this is fine。

 and this is what it's done right， 65， right？yeah， so you Francis。You had the restaurant。

 you land there one credit。So。This song TV used a little pink。

 it's actually really fun to describe that there are tools that ought to make this。Really well。

 they're extremely noisy when it comes to locks， like if you're running this France forth in Emory。

 there would be people running to you in wearing outfit。

All the security things are going to just light up like a Christmas tree。Because it's like， oh。

 I've seen so many sQel trays it looks like an XQL map。

But we're going to remember about that scale that， you just want to be very careful when you use it。

 and don't use it again anything you don't know。But what it does is that it automates the whole thing。

 tries to numer the entire table， figure out who the users are， who the admins are， and so forth。

All the different techniques in us put all the different database。

Even if there's some striping of input， for as a start away all the spaces。What does he do， oh。

 it's like， oh， it's taking away away my spaces， I'm going to put in common instead。明。No space。

这 is a little things about that。Now， I suppose we put on our defense hat for just a moment。

What are the best things you can do？Is the parameter query？I can say， hey。

 I'm going to be assumingsuing this query to the SQL database。

 and I kind of don't want it to be hacked better。to like the next person takes on the job。

 so I'm going to put in a prepared statement that says hey。

 this is going to be the  query is going to look like the player set the name equals this and actually this has four parameters instead of just specifying them blindly by app pending into the string you're going to say hey。

 the first question mark that's the string and that has，Well this value over there。

 there just like to be a string from the external use。Now。

 what happens in Germany is that this gives sacrifice。

Qus are put around there and figures out that this is supposed to be different right？Se integer 42。

 it figures out'd like， yeah， I don't have any problems with integer。不こで。Now of course。

 this exists for any other type of secrecy。詳しく。Anything that allows you to stop mixing data colors？



![](img/7050550f8488bfe43058b5126a9e109e_27.png)

This isn't benefit。This is kind of the math of beginning getting away from this lecture here。

Don't trust。Anything can terms the database， it just to user or something like that。

 youre in a world hurt。So just when you write your code。It' skeptical about everything。

 every input that you've get that we output， every interaction has。

 even in the database of the lucky types， everything every farmer was in a weird way。

SoLet's spend of time talking about a different kind of effects， so those injection。一つたしで。

Let's talk about cross that script before I just take questions。When you系 so。

They thought since theyre hashing and password。So technically I could get in with a password difference from my actions。

Yes， with overwhelmingly small probability。It's just a。

The probability of a hash collisionition is very small。

 depending on the number of bits that used for the hash。

But we were actually talk about a fun harsh collision effect called the first。In the your lecture。

But reduces that somewhat。So对。But yeah， now of course。

 if your hasstr of something that you cooked off like go breakfast and they go， oh。

 this is probably test。It's probably not a good ask function， no matter who you are。

 don't roll your own crypto， they say， and that means that you're going to have collisions。

You're going to have somebody authentic like， oh don't think you good this dek。

 everybody loves under the bench because I they get asked Dek。

 it's funny all it's just because there was that a poll like。

This happens there are people who that fence。Use the built in cryristoographic hash functions to do them。

And then update them as they become unsafe web and say starts。All right， Car scripting。

And we'll learn about the two things， document object model， the dumb cookies and sessions。

 and then the actual attack。Let think of what your problems are looking like。

 So what's happening something Pro is effectively like an operating system。

 it has its own memorym allocation， has its own process control， it's take its own piece。

 this is why Chrome and stuff just teach on your computer。

This is why Googles computers have on Chromebook and in fact meet their I Chrome and the carrying on。

Yeah， it's not。So it comes with all the best initiatives of an operation。

 including the whole model that support。Now， what you normally see is some sort a window or a tap。

What's happening at the top is that there's some kind of the content is usually retreats from some website。

 and there's a renderer that takes in the and mouth， take yourself out， what the estimatet means。

 moves them into this kind of tree， takes all the scripts。

 also moves them into whatever her inputs and interprets them， and Adam runs them。

Runs the run stuff on there and then finally。As you scroll up and down and click hover over things。

 it respond to events that， for instance， on mouse over， if go over some pictures。

 it's like boom whatever it is that think go like， oh， I clicked on something wrong。

 I'm going to make some graphics that I'm going to slow down you up here。And then。

That's what the fact of your window is doing。So here are some of the examples of the event that I we just mentioned。

 like what happens if you hover over something it's more on Mo over？Or once the page is loaded。

 you've got any medical unload。You can set timeouts， lighted， lighted light， whole bunchs of time。



![](img/7050550f8488bfe43058b5126a9e109e_29.png)

猫。The thumb or the document object bundle is this tree that I mentioned before。

 it takes your its picture here and then splits it up into something like。

 or there's this hierarchy here called Do and this hand advisor。

This is a model of web pages that is insanely complex because it is so flexible。

A browser will try to accept。Any deviations to this tree and be like。

 yeah even if you skipped all this thing nted and did everything wrong and you completely dyslexated I'm just going to render this page for you I'm going to do my best to figure out what you meant which means that。

You have half of the internet being completely malformed HTML。

 so all of the browsers have to chase this go oh， it has to support this Mexican HTML。

 and have do this like nonsense to figure it out， this is a model that's way too flexible to have any。

We went a speaker。In the spring， from Harvard， who was talking it one of the reasons just been kind of investigatingigating problems and over and he just like packed data。

Greams in the driper and the coffee。It's a lost concept like we' telling you about and any part of this stuff。

 this is a security nightmare。Was it terrible。Part of that is to with trees， no I one think。

 but it's so sad dread。Anyway。Now， of course， just to make things a little bit more complicated。

 this is a tree that comes from the HTMLL， but it can be dynamically updated。

Do you remember that he overfall showed you you right after we finished class last time？

Well that was because if you made changes to this tree， then one of these。

 like if you did in a particular way， you interjected like a button between a form of whatnot like sos crazy。

Then one of these pointers wasn't freed properly， that was it in In sport， by the way。

So you'd have to pass them all with different bar with different nurses and do that up。

And consequence， the other use of the treatment。1 yeah。You had a lot of this every month。

So this is the we update。

![](img/7050550f8488bfe43058b5126a9e109e_31.png)

No。For instance， here's a page where you dynamically update something on the page。

 it's a page that pretty much just prints the string alleys。Right。Except there's this。

I wrote it here。AID just identifies what this point between this and the blueer hair。

 is called it's called my ID。And。If you可 on的。这个。若是。You run the JavaScript that calls Motex。

 which is this routine up here， it's a function that checks to see if my ID。

 so it it calls the document and finds the element that is called。My I。And the town it's like， hey。

 what is the first child of that and figure're like， oh。

 if lip is zero on the scope of Mar then I'm going to make that value of that thing right here。

 I'm going to make that o almost pop Bob。抛过吧。This is legitimate the JavaScriptscript。You have。

Horns of people writing this kind of code， There's no type there's nothing this。

Very interesting stuff here。Anyway， she shows us the flex doesn what you can do。



![](img/7050550f8488bfe43058b5126a9e109e_33.png)

Okay。Now， car is said scripting？this class of tax。Where you're effectively。Making somebody else。

Display content。That has some extra HTML middle JavaScriptscript data that they didn't expect。

In other words， you're trying to get somebody else to execute。Javascript Mason nocol。

Through watching somebody else's question。No we thanks。

Suppose you have this book page over here where you can enter your name。

 what's your name trying sayingHo， David。Like the world's most interesting website。

This is the Webby Awards 2010。So what's happening underneath here。

 there's going to be some form sufficient because we see a submit button right。

 a form that takes in like， hey， what's your name， it's a text field， has the name， name。

I thought the submit thingang and it's going to get7 get here too。To the other form。

 and then there's some JavaScriptscript the other end that's going to be picking it up and saying like。

 hey。あなる。て。Rto informed him and said， hey， hello good。But what if we put a little bit more into it。

 what have we put in special imperative in the recent like？I don't think。Les than。う。

More on this particular is your case。내 경기축더라。What日。In other words， you can inject your own。Oh。

 if you may stated。Body， something or a be， you could be。

 and then you become boldface or do all sorts of like stuff right itll remind you of like an old Myspace page or something is you can change things on the page。

 right？Yeah exactly， so here it seems though it's not stupid。

 it's normally what's supposed to happen here。Usual should be getting the HTMLL code for an angle。

 which is like 1 percent LT semicollar。Great thumb。

But that's what happening so what we could do is to instead of walking in as David。

 we could just log on as。Crit。Alert high and script。What have we done。On the receiving end。

We now have a page。But it's going to take our input here and it's just going to echo it straight back into the page itself and it's going to be a part of what this executed on the paint and the privilege of what of the page is。

 and it's going to actually do the job and say hi to whoever opens it up。放一首大。Well。

 this painting here is actually those sorts of stuff。Pro the rules。

What was this user's authentication information on that particular page？What is the。

What pressure do they have and so forth， can request。

It can launch a distribute denial of service attack against whatever you want。

 right if you just have a look or it' like keep sending packets to who do I pick of？真 doよ。R。

Finding through his computer just keeps sending her stuff。In the factor in the JavaScriptscript。

まこるいうのでは。Okay。周。This is the fact that it gets's render than the other。Make sense， Clark。

It' a little bit of a weird attack when you first look at it。

So we were injecting code into somebody's1 H office。



![](img/7050550f8488bfe43058b5126a9e109e_35.png)

Let me take a little detail here and you just cookies。

Most of you are with cookies everybody loves cookies。大空。So basically it repeat because it's from the。

It's from the like 1700s on computers， this is a stateless protocol。

 you have no state like ACD server， absolutely no idea like and you sent it a request and it goes away we can come back and say。

 who are you？No memory right it's like you even have tattoos or anything figure that out。

 you have no idea so what people do is that they try to inject a little bit of state some information into。

Request so that the server can have a little bit more context what who are。

 for instance if you didn't have that， then every single time you click anything on the website on your back or something。

 you would have to re authenticate。不な。It wouldn't give you inclined to use online banking it every single time they had like overview of accounts。

 what's your saying， what's your password， do it again， go it again right。

 or you would have the shortest path with history of me he。呃。So we have cookies。

 those I try circle like the state nature is me， so how does it work？

Usually you go through like your back or something and you get it user name a password and it's stored in the database。

 and then the first time an AC&P page or your website sees you it' going to ask you， hey。

 what is your use it in with your password and you're going to transmit it back？It's only over SSL。

 so it's not visible to just everybody in the world。啱。And along with that。

 if that's a successful application， you get back cookie。And cookie is a long stream。

 and it's hard for external people to guess。That is no equivalent to the token that's required to authenticate as you。

So， if I knew this cookie， I could now go to Thailand， go to the bank， tell them the cookie。

 and they think I am you。They have no reason not to believe it， say， well。

 this person just tell what it's a T measure。报这什么。Go forward。No。Every single request。

 until that cookieopy expires。The browsers are automatically， it sends as part of the request。

The value of the cookie so that you can be realentated。It's still me oh you okay。

So that's how we keep it。Now of course， knowingwing the cookies equivalent if I put it to knowingwing your using password。

 like you get all the same privilegeilages。This is also why when you're in Pat you're like you're just authenticated。

 then then you're going to do a transfer and then' ask you for a use and you passwordover again。

 that's so annoying。 why？Because you were probably authenticated by a cookie without realizingizing it。

And now it's confirming that you and Pete are not subject to。

So if you're annoying at extra authentic checks， this is a good reason。So you said the posting。

 it send in a set cookie header back， the next request that we may do is the kept request。

 including one of the headerss。And three。这种。So let's get back to Gar out scripting。

 how would you steal your own cookie？Well instead of alerting just high or something string like that。

You put in document that could be。So the case you says like， hey。

 you be session with you mean here's the long thing that' you need to。Me user。哦。什么。

The this was an attacker seeing this。Theyated it for prisons。Pruedentials on the page。错合。

So how does this work like so I've told you about something that gets injectsted into STM and it could be a little bit confusing。

So there's different forms of reflect。What it means is that I can send you。

 suppose I'm now and in conversation with somebody。真嘅。And in this email。

 there's a URL going to some page。And they're part of the view element I'm putting in。

Acros that scripting anything， I'm going to put in that JavaScriptscript code。

That when you put that link and you talk to that page。That page ist going to reflect that。

Extra information provided by。You will then execute that code on your browser。

Because it was reflected by the page。😔，Does that make any sense？在。

So sending you victims the length with press students， suppose。

 this is a real thing until like 2209 or something LPD。

 let's hack the LPD or like let's use LPD to our advantage to hack them。



![](img/7050550f8488bfe43058b5126a9e109e_37.png)

Where Z， we're going to say things hey， hey class， heC is the453。

 it's a very important page you guys have to look at for class， it's very important for Jo La。

 you should really check it right now， like time is running along， you should click this link。

 click this link and then this link there's the LPDL live search and as a part of the search terms。

There's the script tag。Aler phone or whatever it wants to do and end the script Act。

 what does LAPB do？It alerts you back， right？The research that they have problem here goes also step that you also get the blur high。

 or whatever it is to what this space do。So the attack， which is was。

 there's an evil person using a legitimate server。To reflect that code to some victim that the victim will then execute on their paraship because the page reflect bit of vector。

Without stripping out all the special。

![](img/7050550f8488bfe43058b5126a9e109e_39.png)

Is bold just like the name of a file or is that me to actually put？

So this doesn't make that what you to execute， what you would put there instead of putting up an alert box。

You would put in something like let's take your PSP session and didn ship it to。Some mother country。

是么的啥。我哋晒日。Sorry， so probably the side that would collect it， and they'll decide I have access to。

things here's the exact query right， let's think you search solve we on a filter content base and then search terms equal and script alert it's document cookie be then unscript。



![](img/7050550f8488bfe43058b5126a9e109e_41.png)

嗯。怎么。Prouce the person， hey check it this link， check it out right now。

 it's very like you have to do it right no， you're very scared， it's IRS。

 you're like you all lot of money， like something that's really going wake people up to make the click for fishing it and this is the link that a and a looks legitimate person has a little bit the online needed it。

喂。Or maybe it's just a link， but when you look at where the link is actually sent to。

 there's what it is。And then that person is going to come talk to well at the young one and send this exact query。

With all the pre scripting information。You get back a page。

The response page now now has the malicious JavaScriptscript code inside of it。

 now JavaScript code is going to say of course as I'd say that document location equals e will comm。

 document cookies matter。But they said， you're now going to redirect two of the page you。com。

The value of your。This is our。After control server， the no learns your cooking。不机。戴哥。



![](img/7050550f8488bfe43058b5126a9e109e_43.png)

There's another variant here this is called stored cross that scripting。So。

Instead of just reflecting into a single user， what if you could just log onto a server for instance YouTube。

 you could put in a comment and in the comment you could put。で今を jascriptップをおしてください。分个就材。

Because everybody's still like， oh， check what this guy styleing。

 there's like a comment that they were a top that' like sendend all your stuff to other side。

And now everybody who orbitsates is going to be executing that malicious jo。So， here's an example。こ。

A lot of people write their own yes folks。H I thank， Social Security is hard。

And you can putting your own HTML here like bold face， and you see here， click you， it hard。

 looks looks like it doesn't strip away unless there your HTML pack。So what is it opening here？

Something moreifies than the poll including。

![](img/7050550f8488bfe43058b5126a9e109e_45.png)

Over test。Now everybody's in the tank to guess this to get this pop up。Yeah。

 where does we take that way？

![](img/7050550f8488bfe43058b5126a9e109e_47.png)

So that looks head like this new guy。I you posts on some page in the guest pages of like LD online or something。

 that stuck in the line。嗯。Yeah， persona Carmen on LPD that says， hey， go to yours。

com and send me all your stuff， and then everybody opens it up。Can I have that JavaScriptvascript？

the fact what's happening is that you're putting story and server and all the different people who。



![](img/7050550f8488bfe43058b5126a9e109e_49.png)

It's wherere going to be。Watering colon。F her。The比赛。It's crazy， please。No。

If we talk about the defense a little bit more， so in injection。

The issue was that we didn't sanitize input。I we didn't put quotes。😔，We didn't use stored procedures。

😔，啊瞓州。Consequently， there was something that was being violated by no Christians。

 far there are a lot other Christians。Now in this particular case here。

We are injecting code or something that's going to be interpreted as code because of the way AC is like a series of tests。

Pro us。Special characters on that。啊，你真咗。If you were now passed with the objective。

 I' trying to fix this。And is are you。Just like I said， don't roll your own crypto。Yeah。

 it throw about your own time。Again like wanted me just show you how hard it can be suppose you want to get rid of these script packs right。

 to knowing people to be able to。We're running a testbook thing and we don't want people to enter something that it's going to be interpret doubt so it'll be the first thing we could try to try to get rid of it。

You see somebody enter something like a guestbook entry and we want the strip of everything。

 it could be possibly in their variance how we proceed。Ch a bracket we took the bracket。

 but we want to support things like both phase。Some want scripts stuff right so the first thing we could do is say。

 hey， this is remove scripts， right？正し。Can to get this。Did you check for uppercase？I here keyprint。

Oh yeah did good， okay， I'm go to do this one here。お要。That's so sad。我不。Well。

 what could we do in respond？这个问题。Well， it will be once you've removed all my scriptprints。

Oh you need to take it recursionly， excuse me，그オ 다。Oh the personal executive was。

We could only as get JavaScriptscript other way。I very small in the back Oh look， body， oh。

Once the document is loaded from the following JavaScript code？Automatically。

Weve personally go through a script and all jobsers like to learn。Right。You did， and even so。

 this one here biofs the whole thing。You put in body on loan or something it's very interpreted by browser feeling like。

 oh， yes， I have successfully loaded the body of the document I've going run this Josh。

Thank for here。哦。What this name was。So now we're going to remove script and we're also going to remove everything that says something like unlear。

 right？唱个可伦。う。め。我hy你。This thing here， is like an example of like what a bunch of tonguehead did he said because browsers are so gracious and trying to interpret what you're doing as HTMLtML。

 I know you can't write code with anything， I's going to try and make a website out of it。

 it's going to be like oh oh you put in a special character you're probably not to put in a US askingI character I'm going drop the most significant fit so from this one port sign over here。

 you're actually end up with a lesson sign because what happens when you take the most significant video it oh like here's the rest of the script or no alert and you just put a definition going to remove these characters out in between here or it's going to replace them with something else just oh or oh you have unol and it's going to come with the un code ask whatever like it's going to do all this stuff it's impossible to do it this thing here executes from one maintenance port。

This will alert to x does x。Does it make sense just how hard this is going to be， it's impossible。

This is one of the reasons why people have said like deathft doings border，It's particularly bias。

This is why we have quite pets mysterious。哎呀，这个放。Anyway， we're kind of out of time here。

 we'll talk about more sentence next time， any questions about any homework anything？

Just find me for office hours at 1 pm。

![](img/7050550f8488bfe43058b5126a9e109e_51.png)

We'll see you next week。