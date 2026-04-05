# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p110 P110 使用aggregate lookup [BV1QMAgzBE2F_p110]

Well， folks， this is another lesson here about aggregation in our MongoDB。

Let's work with our lookup aggregation， which is also a very important aggregation function。

Because it basically performs an outer join from another collection。That's really interesting。

Databbase can obviously filter documents from the collection and make a joint for our processing。

So if you come to work with SQL， with SQL is very similar to the left， outer and join functions。

Here is our MongoDB， so we allow it。Basically， we can incorporate documents from other collections in our database and make。

Here is another type of result。So for example， we have our syntax here， which is this lookup。

So here we have from which collection do we want to collect？Okay， our local field is from us。

 from our documents， the foreign field from other collections。We then want For field。

 which are items from other collections。And put an S here。So here we do our join。

Our result of these two fields from an inside collection is an outside collection， okay？

So this A is quite interesting； this aggregation called an app。

 which uses several documents from different collections here。So this is very interesting because。

 for example， we can gather documents from collections。

Purchases that the purchase when with a document from our customers， for example。

So we can put one together with the other， so we can do a really interesting search with this。

 so how does it work here？

![](img/3f94ca285817404aa59fe7ccccacea29_1.png)

So let's use a function here， let's use the。Look up from customers。Our customer collection。All right。

 let's use the costumer name For field， just for the name， and let's play another application。

Call it pushush pluscast， that is orders by customer paths。That would basically be it。

 so we have a lot of very interesting information， let me see for you， there are several here。

 it will give you several items， let me see here where we can start。We can see。Here。😡。

So it will join our various fields， so it will join the IDHID of our client。

Here are our customers' customers。Name， state of that country and his balance sheet and with the product he purchased。

Look here at the product with HDI Skeew title price and date we wanted to see。

So the number of orders， the total amount he made in our cost， which is basically what？Our balance。

 our client's HDI， name， address， state and our password， our client's password。

So that's basically what we did。We gathered here， we took our customer collection together with the product。

 its total value。Right of quantity and monetary value at the time。And we put it all together here。

The same is true of this one，Custom product to date。

We put everything together so we can see our balance sheet here。So we did that in all of our fields。

So， just so you can see another example， in case you're a little confused by this one。

Let's go to the test database that we made in the previous classes。Let's go back to it。

 let's give it， use Test here， let's create。Let's create a new collection here called Others。

 which are the requests。Let's create a new collection here called Others。

 which are orders and another one that are inventories。Which are the stock of our contents？

We can see inventory here， if you look here， there are some。

There are requests and requests based on the items we have， which are our inventories。Okay。

 so let's do an insert here and here are all our items。The Skew， the item。

 a brief description and how much is in stock， you can see it here， in stock。

 and now what are we going to do let's combine our collection with the documents from the inventory collection and create what？

A type of order， for example。So first， let's visualize all of them； let's use Find pretty others。

 all orders and all our inventory here for you to view。Do you see here？So here we have our orders。

Our inventories and we will unite these collections here so we can visualize them here in a way。

Much more interesting。So here we go， ODV migration Lookup。So let's take our collection here。

 in our inventory， take it by item。Our skull is to gather like docs， people， to be able to see。

So look how cool it turned out， here our item is our item too。Our item here is priced at 20。

The quantity is only one； Our inventory is this one， it contains all our information。

Our inventory then would be a brief description； it's how much we still have in stock from that order here。

So that's what we did with all of them here， there are three。As no， no， we have no request here。

 so there will be no content of any kind Look here。And we have others too， here is our request here。

Very interesting too。Here for you to see， it is requested here with ID1。So here we have our order。

 price and the quantity we have in stock。120 is the description of our product。RQ， RID， our product。

So this is a really easy way for us to see our orders and our items together。

From different collections， we are working here， so guys， this is really cool， really cool。

 with that， we can do what we can do here， subtract the quantity from the stock here as well。

If there is no stock， what can we say the order was？Our character， our order gave an error。

 because they don't have it in stock， okay， this is a way for us to also create our e-commerce here。



![](img/3f94ca285817404aa59fe7ccccacea29_3.png)

So that's it， hugs tall。

![](img/3f94ca285817404aa59fe7ccccacea29_5.png)