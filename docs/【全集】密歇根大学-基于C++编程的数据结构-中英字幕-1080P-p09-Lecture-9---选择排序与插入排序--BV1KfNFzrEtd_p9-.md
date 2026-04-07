# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p09-Lecture-9---选择排序与插入排序--BV1KfNFzrEtd_p9-

![](img/27ece3e0d63c101479163c0cc6621cac_0.png)

Okay， good can' see the screen。 I forget to put that one on sometimes so right we are。

About done with content， which is super cool。 So we've got searching and sorting today。

 And then next week， talk about streams with our files。 I think you did some file work on 150。😊。

So we don't have to go super deep on this here and then some talk on ethics。

 so we should have some time。We might be able to get to both of them on the8 we'll have to see。

 but lots of time for group project work final project work afterwards， again ideally you partner up。

If not it's not the end of the world， we don't require it for this class。

 you'll get to plenty of group projects coming up， don't worry。

Promise they're more fun than they sound， you know they sound terrible。

 but it really is better to work with people and then not be lonely so。Coming up。

 We'll get through searching and sorting about too much trouble。 We don't have to go super deep。

 So we get about as far as this merge sort。 we don't even need to write the merge sort。

 It's not very interesting to write our own。 I mean。

 it's not super interesting to write our own of any of these we're just looking at them selection sort and then search sort are quick really fast right merge sort is fun。

 it's recursive in nature which is really cool and it goes relatively quick here it's a pretty popular sort and then quick sort。

 it's the most popular one here。 But again， you'll get into those in your data structures algorithms class here as we move forward。

 So we don't have to go super deep on those ones It should be a lot of fun So we're getting close to the end here already hopefully we've got 21 more days。

 you only need 10 commits across 10 days I did have one person reach out there like what if I'm doing like really good and I' kind of in the zone on a single day Can I do like two or three commits in a day。

 It's like okay sure it's like if it's spread out over time。 I'll take two or three in a day。

But you like the goal is you're not doing the entire project in a single setting。嗯。Yeah。

We want to avoid that and then it's another proof that you're not just copy pastsing from online from chatbots。

 those sorts of things。You know。Cool does that makes sense get it spread out here if you got two in the day。

 three in the day， I'm okay with that， but we want to spread this workout is the idea here so we find visual Studio and we'll go write some sorts。



![](img/27ece3e0d63c101479163c0cc6621cac_2.png)

![](img/27ece3e0d63c101479163c0cc6621cac_3.png)

So the selection sort is really quick and easy to understand the assertion sorts a better version of that。

 which is fun， and then the merge sort I am to look at real quick takes that to the next level with this recursive nature。

 which is really fun let's do。

![](img/27ece3e0d63c101479163c0cc6621cac_5.png)

This is week 13。Sorting。Project。All right。So our sorts then should take some list or vector or array。

 vectors are probably pretty easiest here I'm going to include。Fctor。It the space there go。

Use our namespace。Standard， you can get rid of this nonsense，So we want to write， oh， I fixed the。

Wow， thats what you're doing on Tuesday。I always my get history。

 I can look at it here I had data instead of item was the entire reason that was failing for our algorithm that we were working on or's that one here。

I was really embarrassed since I found it， let's see where is it here fixed？OurQ。

 that's what it was ourQ And here I said， hey， this should be a data， we didn't have data。

 it was item that we were using so。One little change here because that function took。An item。

Didn't have a data， so that's why I was upset with me because I called it the wrong thing。

I don't know where it thought data was though， like it didn't give me a red line on data I was really upset with visualual Studio。

 but I think it was being kind of flaky anyway， so fix that one out here and then the last little bit was getting it pointed in the right direction as well So once we add in the node say hey。

 you now come next。And that took care of the queue for us。

Thankfully got that one done without too much more trouble。All right。

 so our function here then is a void， this is a template。Function of type name T here。

 because I don't care what the type is here any type that you can that you can say is this less than or greater them。

 it's fantastic， you can sort。so this is going to be a void selection sort。Given a vector。Of type T。

list。So it can be a vector of anything here that's sortable。It doesn't have to be just be。

 so I can't。 I don't want a vector of ins because then it's not a flexible function。

 So these template functions become very helpful here， when we're dealing with some basic algorithms。

 It's one of the reasons we get into using them here。 So they do with the selection sort。

 let me up my SNP tool here。 we'll kind of draw a picture of it first is we're going to go through and select the smallest item and then the next smallest item and then the next smallest item and the next smallest item and the next smallest item all the way on down。

 So just shout out like five numbers or so for here。 we'll do it by hand。And not in order。7even。出国。

21 and how about a small one next？Three， another number。并。52 and then somewhere in the middle here。

3232， cool。So what we're going to do is we're building out the sortded portion here。

 so we're going to start at the beginning here and find the smallest number and put it here。

And then we'll go to the next one， find the next smallest number of what's remaining here。

 So this is n operations。 This is n -1 operations。And then we find the next smallest number put here and minus2 on and on and on and on and on。

 so this will be an n squared thing。 the bigger n is the longer this one takes。Oh， yep， sorry。

 let me fix the。Is that easier to see the blue， sorry about that， yeah thanks for asking。嗯。

I could change colors too if that's。I don't know if bread any better。那要求で是。Okay cool。

 so we'll find the next smallest and find the next smallest and find the next smallest and put it in that place。

That's all a selection sort does here， so it's always going to be n squared because for every n。

 you need to go look at the n minus1 next values to find the next smallest here， right。

But it's pretty quick， so we're going to say for index is zero。This index is less than my list size。

 Now I don't actually need to go to the very last one。

Because if I've done all of them except the last one here and I put the smallest one in order。

 the last one's going to be the biggest because it either swapped with the second to last one。

Or it stayed there because it was bigger， it didn't have to swap。

 so we're going to go up to minus1 for the size here。And then index plus plus。Plus， plus。

So this is the current location， right that we are going to put the thing in this spot here。

Where we're going here， then I need to track my smallest index， my smallest index。

Then we'll start off at the index here。 So at zero， I'm going to start， okay。

 the smallest thing must be at 0 until I know otherwise。 Now when I move it on to one。

 the smallest thing is at one until I know otherwise。 we've done the two。

 the smallest thing at two until I know otherwise。 So I've got my smallest index。

 and we're going gonna do another loop of that and minus-1。 So I will say  four inch index to check。

And we're going to start off at index plus one。I'm sorry。

 the small yeah index plus one because if I'm checking if I'm going to put the smallest thing in 0。

 I need to check it 1，2，3，4，5。 I'm putting it at one I need to check 2，3，4，5。 I'm putting it 2。

 check 3，4，5 right on down here with start plus one。

 Now this one then goes all the way to indexes less than the list do size goes all the way to the end。

 I need to check every single index here。To the end here and then my I'm sorry， index the check。

It's less than that would an a loop here， index the check++。Now I can see which one is smallest here。

 so if my list do at the index to check。Is less than the list at the smallest index。

I have a new smallest。So my smallest index then must be the index to check。If it's not。

Nothing else happens。So I check every next value。Plus1 plus 2 plus 3 plus four all the way down to the end to find the value。

Of the the smallest values index。 because that's why I need the index numbers to swap here。

 right after I've done that， I know which。Index is the smallest item here。 I'm going to swap， right。

 So I'm going to say， okay， I have a T temp is my list at the index。

This is where I'm about to put the smallest thing。 so hold on to that。

 then go take my list at the index and put the smallest thing there list not at the smallest index。

Then take the list at the smallest index。And put the tenth thing that I just held on to for a second。

 So to swap right So in this case， hey， find the smallest thing starting with 7 or 7 must be the smallest until they find another smaller。

 So smallest index is 0 is 7 less than 2 is 21 less than 7。 No is three less than 7。 Yes， okay。

 so the smallest index is now2。Still at index 0， smallest index is 2 is 52 less no， It's 32 less no。

 So the smallest index is 2。 So I'm going to swap 0 and 2。 So swap these two here。

 right So now this becomes the three， this becomes the7。Now we move on now starting at one。

 go find the smallest index。 Well， it's 21 till know otherwise， oh。

 sevens less and move on until we do our swaps here。

 So we just keep on going all the way up to the very second to last one here because I' am either going to swap the second to last one or not。

 and then I'm done I have now sorted this list here。But this is slow here， right， This is a o of。

And squared operation。Always。 best worst average case。

 It's always n squared because I have to look at n things and -1 time right on down for every end。

 look at n -1 things。 So it's always slow， but it works out pretty quick。

 So we can make a vector here。 So some numbers for vector event。You here for numbers is a vector。

 I can just do that' right we had。嗯。7，21，3。7，21，3，55 and 32 or something like that， right？And then。

We want to call our sorts。 We'll call our selection sort， given in。Numbers。

 or I should have been asked there。 right numbersumb here。 that will sort the vector in place。 Now。

 this is memory efficient because I don't ever need to hold on to more than just two other of those things at a time here。

 I could have 10 million items。And I'm still only going to use 10 million plus two amount of memory。

 You gave me the vector here。 You can even give me say this is the reference to a vector， right。

 make this really nice here。 Tell me where the vector is in memory。

 So we're working on an existing vector。 it's not using any additional memory to sort here。

But performance wise， time complexity， it's very slow here， but memory complexity， great。

 we didn't have to do anything extra， right。So we've got able sorted here and then for。

It number and numbers。See out the number。And an end line here。

 so it should give us the sorted order if we did it right here。

I'll be impressed if it works on the first try。 Does that never happens for me。



![](img/27ece3e0d63c101479163c0cc6621cac_7.png)

thinking。Thinking。Thinking 3，7，28 worked on the first try。 That's impressive。



![](img/27ece3e0d63c101479163c0cc6621cac_9.png)

Cool， and you guys are watching after for me to do dumb things， right？

You have to catch me when I do the dumb things。All right。So that's our selection sort。

So it turns out we can do better than this here with an insertion sort。

 so insertion sort works similar， similarly here， but slightly different。

So the premise with an insertion sort is we're going to insert things into the sorted order。

So I know it doesn't sound a whole lot different， but what it does is it starts at the beginning and says。

 okay， the first thing must be sorted here。Because there's only one thing。

 It's obviously sorted if you just have one thing。 then what it does is it looks at the next item to increase the size of the sorted portion and says。

 are you in sorted order already。And if not， swap it back， swap it back， swap it back。

 swap it back until it puts it into the sort。 So it inserts the next item into that sortded portion here by a bunch of swaps。

 So it says， hey，21， are you less than 7。 No， O， we're done。 No other work has to happen。

 I don't have to look at n -1 things here done。Okay， now3， do you need to argue in sorted order。

 Well， no， three is not。 Okay， so we swap the three and 21。 So we put 21 here， put three here。

 Sa 3 are you in sorted order。 No， not yet。 slide back again。 So swap the three in the 7。Okay。

 now we got to the end。 We're done here。 now we're in sorted order。 So now our sort is size 3。

Now we look at 52 is 52 in sortded order。 Yes， it doesn't have to slide back anywhere here， right。

 it just done， So one operation one comparison to know， okay， we're good， right， then the 32 Oh。

 32 has to swap。 so let's slide 32 and 52 here， right， slide 32 in place，32，52， we're done。

So now we've sorted here with an insertion sort。 Now， this one， if you give it a sorted list。

 will run in and time。Because for every end， we just look at one thing and say。

 are and sort an order already done。 no more work has to happen。

 So our best case performance for this one is O of N。Its it's like2 n。

 but again we get a throw away our coefficients， we don't care that you did two things for every n。

 it's still O of N here， that fancy math hand waving always hurts my head， it's fun like that。

CIS math is much more fun than actual math math， by the way， just we've got it pretty easy。

So but the worst case performance， if you give it a reverse sorted list is every item has to shift back all the way back to the beginning here。

Right so n minus one shifts， n minus or I'm sorry， one shift， two shifts， three shifts， four shifts。

 five shifts， seven shifts， eight shifts right on down to n shifts here。

With the last item having to go all the way back to the front。

 or I'm going in the wrong direction for you guys here。 right， So if it's in reverse sort of order。

 your worst case is still bad here， but on average， it's still n squared。

 So we don't actually know where these things are， but it's a faster n squared。

Doesn't really matter a whole lot here， but so worst case is。O of n squared here for a reverse。

Sored list here our average case still O of n squareds we just don't know what these what these things are going to look like。

 So you know the average of best and worst here when we average those out here， but best case。Is O。

Here， a sorted list。Or already sorted list right already sorted list。

So we'll write this one out here， this is our template function。Here for an insertion sort。Sot， okay。

Now this one is going to start at one here because I know the first thing already sorted and go up to the end。

RightIf I just have one thing， index zero is already sorted done here and then what we're going to do is we're going to work away backwards here。

 So it's slightly different here。 So starting at one， we look， do you need to shift or not here。

RightAnd we're going to keep on looping them。 so then we'll say  four inch。Index to check。Check。

Is the index right started the index， my index to check。Is greater than 0 here。

 So we're moving backwards right towards the start of the list here。

 I don't want to get to 0 because I can't。 there's nothing before0 to compare it with。

 So starting here， are you bigger than the thing before you or you're smaller than the thing before you。

 so we'll work our way back here。 So we're greater than 0。'll take our index to check。

Minus minus going down by one here。And then we say， hey， if my。

Value so I list at the index to check here if that is less than the list dot at the index to check minus1。

Are you less than the thing before you， if it is good， go swapamp？

The gradient does check index check minus1。And index to check minus1 is the temp。All。

 so grab the thing。Replace it with the thing before you。不。The the temp thing back before it。

 So it swaps forwards here。 If we're not less than else， I'm going to break my loop。 Stop this loop。

 We're done。 No more work has to happen。Maybe this is nice with breaks， you could do it without。

 you could do while loops and other things here I think this is fine to use a break I don't really like them。

 but yeah。それです。你L。Int zero， so let's say。A3 M。A want。Is it going to sort that one？Y， so。

 because we're starting at one， we're saying， hey， is the thing at one less than the thing at zero is our first check here？

so it'll check that first one because we're always looking at is the thing before me so starting at one we're going to check the zero for free that's why we never want to get to zero because there's nothing before index zero。

I stop when indexes one here， right？So that's all this one does。Possibly a swap， maybe not。

So best case the list is already sorted， it's done here。

 so we'll just call this on an insertion sort here， insertion sort， good that's gracious。

there you go of numbers and it should work for us。

![](img/27ece3e0d63c101479163c0cc6621cac_11.png)

Let's see if we did it， right the first time。3，7，21，3255。Seems to be pretty good。

 do you want to try it with random like more random numbers a bigger one or is that enough？



![](img/27ece3e0d63c101479163c0cc6621cac_13.png)

All right， let's do some random numbers here。 So we'll make a random number vector。 so vector。

Of int here for random numbers。Equals a vector event， all we could just save vector， right？

And we should size it right， say that's the size 100。Here， and then for。Random number。

0 and the number is less than 100 is 100， okay？And the number。Plus plus， let's go to import random。

And King random。Let's take our random numbers。不She。All right， that should be index and rate index。

Index。Take random numbers。At the index and assign it。Rand。Is R Valley？

And then we'll go call sort and print it out。See if we can sort a bunch your random numbers here。

Ohpe， I did it the wrong one here。This needs to be random numbers， There we go。

 actually loop through the random numbers， try that。



![](img/27ece3e0d63c101479163c0cc6621cac_15.png)

All right 100 random numbers。So starting looks like 141 with their first one here， right。

 could be it their first five hourss。And I think they're in sortid order。At the quick glance here。



![](img/27ece3e0d63c101479163c0cc6621cac_17.png)

Looks pretty good， what do you think， we do it？

![](img/27ece3e0d63c101479163c0cc6621cac_19.png)

Nice， we got some random numbers。走。Again， insertion sort， not super fast here。

 but better than a selection sort。You know， will likely do less operations because it doesn't have to look at end things most of the time unless it's the worst case here。

 So that one's a lot of fun， I'm not going to go and write merge sort here。 The binary search。

 I think we've covered this one already， but you start in the middle and then you take half and you take you know eliminate half and start that next if you have a sorted list。

 does that ring any bells。

![](img/27ece3e0d63c101479163c0cc6621cac_21.png)

Thought we did this one way back to the beginning here。

 If you've got a sorted list start in the middle。And that it's either greater than or less than our matches。

 And then you can throw away the half that it's not in。 And then you take the half of that one again。

You take the half of that one again， right when we guess the number one to 100。

 you started at 50 and you guess 75。 like it throws away half。 So does the same idea。 We just say。

 hey， here's the start index。 here's the ending index here。 And this one is nice。

 You can do it write it recursively， which is really cute here。

 because we love our recursive function。 It doesn't have to be written recursively， but it can。

This is。This one's without recursion here， here's the list of numbers here。They don't use vectors。

 you have to tell it how many it has， which is obnoxious。 What key are we looking for here。

 And then as long as the high and low indexes。Don't hit each other。

 Start finding the mid value here and then compare。 Okay。

 is it less than the mid or is the greater than the mid。If it's greater than the mid。

 then we take the high end。 I'm sorry if it's。Mid is greater than the key。

 It must be less than it's in the smaller half。 So move your high index down to the middle。

 I hate their names here。 Like they should use index in middle。

 it's not hard to write middle instead of mid。 that's okay。 So that's a quick sort here。

 which is fine。 And you can build it as a template function here。

 So that is a quick one for binary search。 go back。HereAnd then the merge sort is the fun one here。

So merge sort says， hey， what I'm going to do is divide and conquer。

 I'm going to take a big list and。Didide it in half and sort the haves， because this is faster。

So device list and haves recursively sorts the halves and then merges them to give you the sorted list here。

 So if I have two sorted lists here， I say， hey， start at the first of each one。

 take the smaller value。Okay， this one smaller。 That one goes first。

 And then now I'm at the next value here。 So decide kind of like we do with our linked list。

 we just go to the next one， go to the next one， go to the next one here。

 It starts at the beginning of each and takes the smaller one， so。

The number of comparisons is small because we are comparing small numbers of lists here。 So hey。

 I'm going to take 3，11，8， 18，4 and 25， split it in half。 okay， that's hard to do that。

 But it's easier to sort smaller。 Oh， three is too hard to do。 Let's sort some smaller lists。 Oh。

 well， two is too hard to do。 Let's sort some smaller lists。 Bo， done。 I got some small lists here。

So then what we do is we merge those pieces back together， right， okay， so of3 and 11。

 which one is smaller。3 smaller。 So put the three here，11s next。 we put this one here。

 And then we have 3，11 and 8。 Let's merge those。 So which one is smaller，3 or 8，3 smaller， goes here。

 All right， now we're on to the 11， which one is smaller，8 or 11。 All right。

 the8 goes here than the 11 goes here。 So this one has a little visualization。

 which is really fun here。 I do like this。 as they go through this。 Oh goodness。 That's super slow。

John。 here we go。 So it starts putting them together here， right， finding the smallest value。

Two like eye books。I think animations are fun。And they draw a whole lot better than I do。

 so we're finding the smallest values of each。So it' was just percursively breaking into small pieces and then putting it back together。

We take the smaller ones。And then of these two lists and now we merge these two together。

 so merge says take the smaller three or four。And then 8 or 18， 11 or 25， or I'm sorry，11 or18。

 and then 25。 So it just works its way on down。 So the code for it's not bad here as you go。

It looks a little awkward because they use Js and， this is the dumbest thing here。

 like why do you use terrible variable names here， I hate Zbo code。People do these things。

 So your merge position， your merge size， your left position， your right position。

 and your merged numbers here。 It's a little temporary storage here。

 We just keep on going as long as the lefts and the rights are less than G's and k's。

 it's awful looking here。 but it's okay。 We'll merge， hey。If it's less then keep on going。

 if it's less than keep on going here， merge them together。

So then our virtual or algorithm does the divide in half。Merge sorts those halves here。

 and then merges them together。So merge sort， recursively merge sorts。

 and eventually will merge those pieces back together。So break it up， break it up smaller， smaller。

 smaller， smaller， until we get the small pieces and then start merging them back together。

 merging them together， merging them together on their way up here。It's interesting and all。

 not really worth spending a whole lot of time writing it here。

 aside from getting better variable names here。

![](img/27ece3e0d63c101479163c0cc6621cac_23.png)

That was the the sort of fun with mergech sort。 So breaks divides and conquers and then quick sort is a very common sort here that people use。

 It is。

![](img/27ece3e0d63c101479163c0cc6621cac_25.png)

Essential， oh my god， essentially a merge sort。But it does this thing with a pivot。

 which is fun here。 sometimes in the middle。 sometimes not really smart people figured out how to make this thing fast here。

 You'll study this one when you get to the 350 class。 So like， read through it real quick。

 don't you don't have to spend a whole lot of time on it here。

 But it changes the pivot point of which it's merging as it goes， which is fun to do a merge sort。

In a quicker fashion here， so they figured out it can work better depending on how you pick the pivot point here and there's some really smart things about done that here so。

You can get a cool visualization here with what the pivot' is going to be and things like that。

 so yeah。The new worst case that。The list is。First sorry。



![](img/27ece3e0d63c101479163c0cc6621cac_27.png)

Sot nothing to basically go backwards is that just from an efficiency standpoint or is it from like。

那个。Well just so it will do the most number of operations if it's reverse sorted because every item has to shift all the way back to the very beginning here。

 So just that's the case when this is bad here still just as bad a selection sort。

 So usually this is better， but occasionally it's just as bad as a selection sort。That's all， yep。

So those are the two common ones， they are basic ones， you can study the more advanced ones as we go。

 but that's actually about it for selection and sorting here， which is fun。



![](img/27ece3e0d63c101479163c0cc6621cac_29.png)

Kind of just intro some of the topics It's okay。 we'll go deep on them later So we've got more time we can work on the project today on the8 we'll get into our streams working with files again a lot of review for what you did in 150'll kind of hit it again It's good to see these topics come back again here files are fantastic love working with local files and storing something somewhere We don't get into databases for quite a while eventually databases will'll take over for a lot of that stuff too and then maybe we can get to ethics。

We'll probably do a lab on files on the 8th。 and we'll do our lab on ethics on the 15th。

 The ethics lab will be short。 Don't worry too much about it。

 So most of the time you'll have for your final project， group project time， if you want。

 and then all of the lecture time on the 15th and 17th willll have for working on the project so I can get you untucked if you're stuck somewhere。

 work with your partner because they should be able to show up that sort of thing here or take the time to work wherever you like to work which should be fun And then on the 24th we're presenting here that is you'll run your code。

Either plug in your laptop or I can download your code and run it myself。

 pull in the repository on my laptop。 You'll play the game like part 2 says， to play a couple hands。

 Show us that you can hit， show us that you can stand that you win。

 that you lose those sorts of things here。 And then you'll do part 3 and show us your results。

 What does it look like when you show your results table here。

 Do we see that you never draw until you get to 17 know， again。

 a pretty quick check to see if this is working for you， Because the dealer never stops below 17。

 right， those sorts of things。 Do you win almost do you never lose when you get to 21。

If you' starting hand as 21， you never lose。Right for standing those sorts of things。

 so there's a couple obvious numbers you can see to know if your results are working well or not for you there with that result set we've got a bunch of groups or a bunch of people。

 it goes faster if people pair up here， That's another reason I like pairs too。

 but you know it's maybe five minutes。You play a couple of hands or show the result table if you'd like to talk a lot。

 it takes you 10 after that I cut you off because we just don't have time for everybody。

 but we do that on 3 pm on the 24th， so we've got 21 days now right three weeks from today。

We get together， we need at least 10 commits again showing some make incremental progress if you get two or three in a day because you spent a whole long day cool but don't try and knock the entire project out in the day it's just not good practice here and then again this helps me make sure you didn't just copy paste code from chatTBT and again I'm not stupid like you've seen when I write code here in my Github history things do change right you'll see hey sometimes it's all green stuff here but hey I have to go fix these things this line changed here this line was added。



![](img/27ece3e0d63c101479163c0cc6621cac_31.png)

I should see this in your history， right as you're working through your， oh， I didn't work。

 you have to go change it here。 If your entire history is only ever green like this and the files only ever get added new or you only ever add to them。

It's generally pretty obvious that you just copy pasteed stuff。Right， just。

I can't write code all the time that's perfect。Would wage your a lot of money that you can't either。

Just if that's probably pretty fair and then do take a second to evaluate yourself。

 even if you're just working by yourself， I think it's a good chance just to look and take a little stock here。

 but this is more important if you work with the partner here for your group e。



![](img/27ece3e0d63c101479163c0cc6621cac_33.png)

Rate yourself across a couple of these pieces here， if this loads。

Is it so slow there it goes like quality work， problem solving skills， teamwork。

 initiative communication， time management， obviously communication is not very interesting if it' just yourself here and be okay with average average is fine right you're all math people we know bell curves。

Most people， skills wise are within one standard deviation of the mean here。

That's okay and you're still college students， right if you were exceptional。

 you probably didn't even have to go here。Pro didn't need to go to school you could just go do stuff that sort of thing so it's okay to be average。

 don't feel bad rating someone average， don't feel bad if you get an average score it's perfectly fine when I do groups of four for my other classes and everyone is exceptional I'm like。

Someone's lying to me here， right， you don't have four people all completely exceptional across the board of all of these things here。

 someone isn't perfect。Let's just be honest here。 So don't feel bad about that。 Take， you know。

 gives you some good things to think about， too。 This initiative piece is。

Something that we looked for we hired developers。Are you able to take some initiative or you just get kind of person something that sits there。

 and， oh， they told me to do this。 I'll do that。 And then I'll just sit wait for them and tell me to do more things。

 right。Being able to take some initiative， take responsibilities， learn things。Hey。

 I don't really know how this one。 I'm gonna to go figure some out idea。 Look for ideas， right。

 follows through。U。That sort of stuff will make you stand out as a new developer you want to show some hey I took some initiative and when we talk about our projects and things and you'll build out an interesting portfolio you you talk about our senior design class iss really cool I think that's one of the coolest things we do be able to do that two semester long know thousand0 hour project or whatever works out to be here。

That's really cool to be able to talk about。 So those sorts of things。 So this is， you know。

 just a chance to take stock of where you are for some of these things here。

 So think about that one here， not required for individuals for partners。 Please fill that out here。

 But I think that's not all I got today。😊，So we come back Tuesday， we'll do streams and ethics。

 we might not get the ethics that might be Thursday the following Thursday。

 we'll get to streams we'll do our lab on streams and files， we should be able to have some fun okay。



![](img/27ece3e0d63c101479163c0cc6621cac_35.png)

Cool， thanks so much， I will see you around。