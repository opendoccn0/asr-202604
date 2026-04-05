# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p121 P121 使用地理空间索引 [BV1QMAgzBE2F_p121]

Hello to all students。Guys， one more class here and we're going to work with geospatial Ines in our MongoDB。

So we can perform spatial data search queries， data location。

We need to create a geospatial index on our location field as well。

In our Mongo DB So here on the official website， we have some basic information。

About geolocation data， how do the location fields work here， which is basically？

A longitude E latitude， OK， there can be more than one field。

 it's okay for us to stay in more than one field if we need to。

And in the indexes we have three officially which are the index。

 the 2D sphere index and the ASztec gel。There， 2D is used much less。Wait， it's used more。

We will use it， OK， it supports queries of any geometry type on an earth likes sphere。

That is R and the data can be saved as adjacent type， which is here。The secret。It works with GeoJO。

 which is a type of JO like location configuration。All good， and we have the 2D only 2D index。

 which uses only simple coordinates like longitude and latitude D。That is only 2D items。

 just to be able to query data stored as points on a plane。

Two dimensionional This one is used much less， okay。

 this isn't used that much and it's more like this one。So this one will work using the JO type。Jason。

 we have two interesting sites so we can see how it works here。One is Jason。So basically。

 we have what planet Earth？And you can click。And it's not just clicking。

 but seeing the distance from one to the other that it will provide us， ours， the。

Our coordinates so this is quite interesting， for example， I want to take this point here。

So you can come here and click or move here to this point if you want。

So you come here to our coordinate， and we have our data here。Look here of the Jason type。

So it already gives the type， resources， properties， and coordinates。You see here。

 so this is basically what we are going to work on in our MongoDB。

Then you can add another type of query if you want and see the data here。Being filled。

Or any place here in the city as well？In case you need it。Okay， so this is the data we work with。

We also have the point type here， right， which is also by point。The example here。

 a specific point in the city of Sao Paulo Here we have the point type。

 we have the string type that you create here， a line of type polygon， which would be a square。

It's specific， so you have here a whole square search， and here we have the feature。

 which is a mix as well。In case you want to see line with polygon。Anyway。

 this type of configuration is also very interesting， okay。

 so there are two websites for you to see here and check the coordinates。



![](img/8560829a93da2e31881354dce039f423_1.png)

Here is our geoo Jason。So come on guys， let's get to work here。

 so basically we need a data set that we can use as a sample。

Let's use one that contains some data found in various places。Okay， let's work here， for example。

 list of airports in the United States， which would be a。

List of TpePo Okay it's a list of US states that will be of the multipolygon type。

 which will be very square， let's say， so we can see。So we have two collections。

So a list of airports and a list of states。So let's create or create our collection and our database。

So here we go here at Mongo， Mongo。Show DB No， no， no， we don't have any， so make sure we don't have。

This will be our database。And let's make an insert here， a collection of airports。

So here we have our name， the type of airport， its code， the code of that airport。

The type of configuration that is point， a specific point。Here are our coordinates Okay。

 the insert was done successfully。Now let's upload several other types of airports。

 several other types of coordinates。End of status。Well， let's get out of here。

 let's upload a Tar Dropbox。Give a WC， just copy the same code， it's ready。😡，This is it。

I came here today。Let's give him a sleep。If it fails， a sleep gives an apt install sleep。

 or in one is a zip。If it goes wrong， that's it。Okay， we've already deciphered it。

 so these are some files you can even see here the airport on。

 which is the binary of R Jason in the States of the United States。Basically。

 these are not two collections。Here is one that is the state in the airport。Now let's do a restore。

Let's do a restore with less than one database。All done， done successfully。

 remember that we do not have any kind of index， it's in states， we have 50 documents。

 we have 50 states and airports。We have a total of 880 airports registered in our MongoDB。

Now we have three types of configurations that we use in our J J， which would basically be the。

Inclusion， intersection and proximity type queries。

So these are the three types of geospatial queries that we will use to configure our configuration。

Hear from this class。So how will it work here？We will， of course， create others。

You can create other operators。Okay， but let's just work with this one。Let's go， No Mongo use Geo。

We can see。And now， guys， let's find all the airports in a specific state。For example。

 let's join one with the other， unite airports with their states， for example。

 the states of California， right， to do this， you need to get a location of the state of California。

 either a polygon。Aqua and use the geocomman in our query。So let's give it。

Let's create a Var call variation， which would be the states， all the states of California。Sorry。

 California stayed only。And in it we will find all the airports within this state。

Within this area that we stipulated， we will give a fine general location if that is within。

Of that quadrant， what is the geometry of the state of California？And all， all of them。

 all of the airport names here。You can see that there are several。Here is their name。

 Do you see here？It's the guy， If it is from a municipal airport， it is a local airport。

If it is a national airport， okay， or if it is an international airport。Okay。

 that's also important for us to know。So we can see and research later too。

So you remember that you can use any other type of resource， it's in the consultation De。

 let's go to all international ones， for example。So let's reuse it。

Let's do an airport fine so we can see。And we will locate them all。

Everyone who is basically here in the state of California。

So let's enter all the international ones here。Sorry。It has already decreased a lot。

We are here TypeKt， we have one，2，3，4，5，6，7，7 there are seven international airports。For you to see。

 remember， folks， we are working without an index， we are working without an index。

You can use the Explain command。In the end So， for example。

 here you can subscribe to explain and see the results here。And make a comparison here。

 let me come up here quickly so you can see the differences between the two results。

Let me come up here for you。We are working 100 without index Okay guys， just so you know， here it is。

 look， without any type of index， it's working without any kind of。



![](img/8560829a93da2e31881354dce039f423_3.png)

![](img/8560829a93da2e31881354dce039f423_4.png)

We are looking at all the documents。It's obviously going to be quick because we don't have much。

 much， much content。But it's here， look， without any type of index， now let's add the index。

How do you add the index， it's very simple， we work with ours。Our common command indeed。

 and in the end， the index is there， you put here the type of index you want to be placed。

Of the lock type， which would be our location。Of our airports， which would be more ideal。

 since that is where our latitude coordinates are。Longitude。Of the 2D expert type。

 which is the most common。Which was successfully created here Now run that command again to see how much faster it is。

Our research， so you can see here， including the explain。If you want to see the command itself。

 the Explain command， you can see the index here。Do you see here。

 it has already appeared here for you to see， here is the log Sp Inex。Okay， it's not liked， okay。

 fine， but here it is， it's working， our index is our geolocation。Now。

 assuming we want to work with intersection type in our MongoDB， then let's do。What。

 how to work with this type of configuration？Suppose you want to know all the states of the adjacent rocks。

To the state that we used that we researched， for example， California to do this。

 simply look for all the states that have a coordinate that intersects with it。So， for example。

 that let's create another variable here， variable count starts Find on California。

And we're going to use an intercession command that technically passes through it。



![](img/8560829a93da2e31881354dce039f423_6.png)

So here is our geo interterssect command。There it is ours， and here we have it all。

Just take a look here。O geoo intersect。We have all these types of settings here。Do you see here？



![](img/8560829a93da2e31881354dce039f423_8.png)

We will use these types of settings here。So we can use it here in the location。

All intersections are in the state of California。And let's see them all。

 so there are three states Oregon， Nevada and Arizona。There are three states that pass。

Which has an intersection with this one？And we can put an index on it。An index in the States。

 we don't have it， we have it at our location。But let's put it here in our states。

Then you can put and use find again to see the search。Cause the point you can too。

Just so you can see how it works。All right， guys， and now let's work with the last one。



![](img/8560829a93da2e31881354dce039f423_10.png)

Which is by proximity？What's this one？What did we do here？

A feature that shows near the location point。

![](img/8560829a93da2e31881354dce039f423_12.png)

So， for example， we want to find all the airports that are international， that are。

Located within a 20 km radius。From New York Central Park Point， for example。

So let's use the Near command What is this one？

![](img/8560829a93da2e31881354dce039f423_14.png)

Okay， so you identify the type of distance。

![](img/8560829a93da2e31881354dce039f423_16.png)

For example， 20 kilometers， then you will use it， place the exact point and place the maximum distance。

For example， here for you guys。Location near that is close。 What is the point？At this point。

 we want it to be placed。Okay， so the type is a point type， so it's a 20kmeter radius。



![](img/8560829a93da2e31881354dce039f423_18.png)

Then you put here OM distance， so you can use Near。Here it is， look。

 you can even click here on our document。Here it is， look， okay， I'm not creating anything。

 it's all here in the documentation。Here。😡，Including the maximum distance and the minimum distance as well。

 you can put it too， remembering that it is in meters， so 200020，000 meters Sorry。

 it's going to be 20 kilometers， right？

![](img/8560829a93da2e31881354dce039f423_20.png)

So that's it， look， so all international airports are at a maximum distance。

And we only have two airports here。

![](img/8560829a93da2e31881354dce039f423_22.png)

You can see here that these are obviously the ones you can filter。You can filter as you wish。



![](img/8560829a93da2e31881354dce039f423_24.png)

Okay， so filter the configuration you want。So in the international type。So guys， that's it。

 it's very interesting。I hope you enjoyed it， so we just learned all about the basics of Jason and document queries with criteria。

Of inclusion， intersection and proximity All right guys， so that's it Hus to all。



![](img/8560829a93da2e31881354dce039f423_26.png)

![](img/8560829a93da2e31881354dce039f423_27.png)