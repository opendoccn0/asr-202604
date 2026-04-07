# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p11-Lecture-11---递归-part2--BV1KfNFzrEtd_p11-

![](img/a80bd9c85cff0e379a5306c526c65b7b_0.png)

Righty well happy Tuesday again we're slightly behind here apologies but templates will be quick we should be to cover that on Thursday no problem before break so we'll finish talking about recursion today looking at more backtracking recursion I mean lots of fun with that and that's our next project with the Checkers backtracking recursion project so want to make sure we have a good feel for it we'll do that today and lecture we'll do a lab exercise on backtracking recursion and then you'll do your project on it should be a lot of fun we can come back to templates we get back on 311 and should be fine for that so we'll have time to work on it here as we go。

啊。And then hopefully nothing for break if you want to work in the project of a break great if you want to pretend like it doesn't exist forget it for a week that's great too should have plenty of time to work on it right because it's like we do until the following Thursday the 13th right so we should be pretty good there if youve got questions let me know always happy to help with that。

And that we're almost done with Zybooks right we got 13。

 14 to 15 so the linked list stuff and S and cues just is lecture notes nothing super special no reading for that out of Zybooks heres we go and we're getting close to our last project we'll get to that on the 13th we'll do our last one。

Using linked lists and this should be a lot of fun here and then the group project we'll do is our last month of class essentially so from the 27th to the 24th almost a whole month should be pretty good and we'll talk about that when we get a little bit closer。



![](img/a80bd9c85cff0e379a5306c526c65b7b_2.png)

So we pull up our recursion bit here， so we have this maze solve we're working on that does backtracking recursion。

So we said， okay， what is our base case， how do we know if we're done right to be able to solve the recursion。

 we have to know when we're done， what we're done if we reach the end。

Okay game over we can stop if we didn't reach the end well then now we need to try and get one step closer to the end and I don't know if I'm going to get there or not I don't know which way it is and I'm just going to literally try every single possibility that's what backtracking does this is try it if it doesn't work undo try the next thing if it doesn't work undo try the next thing if it doesn't work undo try the next thing right so we just keep on prying these things here until we're done。

So with the mace solver， we're able to find here one solution。Right， we stopped at the end here。

And then we said， okay， otherwise， go do this thing， so if we go run it again with our mace solve。

 we should get one solution to the maze。

![](img/a80bd9c85cff0e379a5306c526c65b7b_4.png)

And there is only one but what if we had two solutions to the maze right what if I go and say， hey。

 let's open this one up here and say maybe now there's two paths we can see it right obviously it's easy for us to see but know bigger mazees and things might be a little tougher but backtracking recursion is not efficient because it tries literally every possibility and at some point we're gonna to do that stack overflow thing where the maze was just too big so somewhere around like 30 by 30 I think 35 to 35 the maze is just too big and it won't be able to solve the for small maze is it's fine and it's not too big of a deal to run it here but we're going see now there's two solutions here was the first solution it found here is the other solution it found this starting here so I guess we need one extra print here we output these things let's go back and print and then let's see out one more end line。



![](img/a80bd9c85cff0e379a5306c526c65b7b_6.png)

![](img/a80bd9c85cff0e379a5306c526c65b7b_7.png)

![](img/a80bd9c85cff0e379a5306c526c65b7b_8.png)

There we go， just give it a little bit of a space here。



![](img/a80bd9c85cff0e379a5306c526c65b7b_10.png)

There we go， so here's one solution， here's the other solution。Well。

 so we're going to find every single possible solution。Which is kind of cool right。

 but if there's like 50 different solutions here， if I want to go and like really mess this thing up here and put a bunch of spaces in。



![](img/a80bd9c85cff0e379a5306c526c65b7b_12.png)

It's going to get unwieldy pretty quickly here， right？



![](img/a80bd9c85cff0e379a5306c526c65b7b_14.png)

Now when we run it， I've got how many different ones here did I print？

Right because it can go this path and go this path and go not necessarily efficient paths。

 so it might be nice if we tracked efficient paths。



![](img/a80bd9c85cff0e379a5306c526c65b7b_16.png)

Right so we can track how many steps we've taken here and see what is the most efficient solver here so when we create our maze then right we need to know how many steps we've gone right so we're going to add in another variable here's add another private attribute here。

For an int for， I don't know。 number of。I don't know moves right starts at zero oops should not set the value so number of moves and then our constructor should go set that so right number of moves。

Is zero right， so every time I call solve。If I'm not of the end， I need to make a move。Right。

 so I like to take my number moves。Plus， plus here。Okay。

If I've solved it now I know how many moves it is， right so I need also then a hint。

This is my number of moves until solution。Right， and we'll probably start that one off in zero until otherwise as well。

 so let's go to the construct set that that one to zero。

Right and if we want the shortest possible solution and they want to say okay。

 okay if my number of moves is less than the number of moves until solution。

Then my number moves until the solution and my number moves，ops the number moves。

Number of moves until solution is my number of moves right and then I should print that one out and maybe not even print that one right maybe I can save a solution somewhere here right I want to print out the shortest solution maybe I need a string then for solution。

And then so instead of printing now maybe we have this return a string so we'll have a print this gets a little bit ugly here so let's have a string here call it print。

 I don't know maybe two string is better two string here and then instead of outputting this we're going to take a string result。

Then starts off as nothing and we're going to take that result。

Add two it here and then our result will add an endline character result， what's equals the space。

 was that a backslash end then？That's a v gen character。And then when we're done。

 we can return the result。So we can save the particular maze right so that solution then so instead of prints we don't want to print。

 we'll get back to that in a little bit。Where is it here， where's our construct source solution？

Equals nothing until we know otherwise， right？It's just blank。

If this one is less then we can take our solution that is equal to a two string。Right。

And we don't need to see out anything。So eventually we're going to have stored the solution。

 right we'll find the shortest one， so if we found a solution in 20 moves。

But the shortest solution right until solution the shortest number here is 10。

 I'm not going to save it if I find something better than 10。

 I want to save it right if I find something better than8。

 I want to save it if right I want to find the shortest possible one so eventually it's still going try all the possibilities but it's not going to print all 50 of them because that's just really ugly and messy so we just want to save the shortest possible path here。

So we're increasing our number of moves here， but what we need to do right when we undid that step we said hey。

 that was a dead end it was no good， we need to undo that move as well。

 number of moves minus minus uncount that move right so we're counting the move and we're marking a breadcr here this is changing the board so we're tracking it we're recursing and then we're undoing that move。

 so we're going do something， recurse， undo right do something recur， undo。

That's the pattern we're going to follow for this， so eventually then we can print out when we're all done here。

 so maybe this solution。啊妈妈。That's really like a private one then right let's see maybe we'll print the solution。

Or sea out the solution。Let's do that and in it out bind。And then we can even add in here， you know。

 a number of steps， maybe see how。Solved in。Shortness number。Number of steps。

 and moves until solution。Mos。

![](img/a80bd9c85cff0e379a5306c526c65b7b_18.png)

So now we run that， we should get， hey， here's the shortest possible solution。



![](img/a80bd9c85cff0e379a5306c526c65b7b_20.png)

0 moves。嗯。0ero is a bad default here， isn't it because。We're never less than zero。

probably should have started at something bigger， right？There's a bad thing here。

 so maybe don' isn't it like int Max or something here？And Max。

 okay we'll start at the largest in number here。And sort of silly。

 but those guarantees weren't always going to go down from there， hey。

 now we found a solution in eight moves。

![](img/a80bd9c85cff0e379a5306c526c65b7b_22.png)

There's other solutions and ain't moves。But none of them less than eight moves。

So if we start putting walls back in we'll get other things here。

 but we can force and find a short solution that direction right so if we go back to our maze and add in a couple that add in the wall here and when we have a wall here。

 maybe we move the end to here。

![](img/a80bd9c85cff0e379a5306c526c65b7b_24.png)

Right and then we put in another wall over here or something。So we can go one，2， three，4，5， six。

7 or one，2，345， six，7，8 nine， two possible solutions here one should be shorter than the other。

 but now we're limited right and now we find one in seven。



![](img/a80bd9c85cff0e379a5306c526c65b7b_26.png)

So it is finding the shortest one here right if there's more than one that's the same it's okay。

 we're just going to pick whatever the first one was does that part make sense so we're looking at it's doing something。

 it's recursing and it's undoing that step。

![](img/a80bd9c85cff0e379a5306c526c65b7b_28.png)

Right that's the big piece here so when we're solving our checkers game right we need to do the thing which is jump over a piece recurse and then undo is unjump that piece right put the board back to the way it was so I can try the next possible option here at the next direction because our main solver says okay well I tried going down after I've tried that and I came all the way back what happens if I go left right I tried that as far as I can what happens if I go right this way we can find all the possible solutions because it tries everyone right these are not else if's here just because you can go right doesn't mean we don't want to try going down or going left or going up right we want to try all single possibilities we're exhausting all our options here。

So this is can be kind of fun if you want and you can generate random mazes here and make it solve random mazes。

Maybe you think that's fun maybe you don't think it's fun that's okay。

 but we can go and do that if we wanted right so we can make this vector a vector of maize here and go generate random ones so let's do the solve one here。

 let's generate 45 random mas how about that。So it's ready little helper function for。

Let's do a single character here， so this is a maze space here then。

So we know we want we'll know where a start is， we'll know what an end is here。

 but we need a wall or a space right， so what sort of random chance we want here？Right， we can say。

 hey， if my random ran。And this one gives me what does random give me。

 is that a number of things zero and one or is this one that's just a big number， an f modulus？

I think it's a big number。Okay， so let's do modulus two， so I'm either zero or one， right？

5050 chance here。Should we do 50 or should we do less than that maybe a wall every four？

So if this one is zero。We're going to return along。Otherwise， we can return an open space。

Right we can generate random spaces here this way。And then we'll go make a。

Vectctor of vector of type cha。 we already have maze， right， so that's fine。 So we'll solve it。

I want to clear this out here as we go， so let's do solve the maze here。

And then we'll say Maze equals。Hector vector of type char。

Make a new one here right and then I don't know for inch。This is my row。Index。

zero real index is less than。Well it ran mod 10， maybe between zero and 10。Right， some number rows。

 maybe with like plus one because we need to have at least one row right or I don't know plus four。

So were at least four rows。Right up to 14 or something and let's just do let's do seven right sos give me zero to six plus four should get me four to 10。

Here， so somewhere between four and 10 rows right and then for same idea here at column index。

Poolm index。Is zero。As long as we're between four and that here， right， let's go do something。

 so before we add the column oops， row index X++。There we go and the column index++。So for every row。

 we're going to take my maze we're going to append。Pushback a new vector。Upt char。All so it's empty。

I can't spell column index， can I？Oh， I put two ends in column。Not good。 Rename that to。There we go。

 one end。Once I've pushed that back then I need to have this many number of random spaces right so I'm going to take my maize dot at the row index。

 push back maze space。Right。Its either a wall or empty， right， I don't know which one's。

 It's just random here， right， And then eventually when that one's all done， then I want to set。

 I don't know， maize dot apps0。At zero equals a start and maize got at。

I don' want the maze thatt size。Right so that should be the last index size minus1。

 a dot app maze dot。So this will be last row and then I want the size of I'm sorry at。Oh my goodness。

That's obnoxious all right， I just want the last one to be row column or the end here all right。

 here's the I don't know int。Rose is maize dot size and in columns。Is maed up at rows。

Or add zero right because it should be a nice rectangle here， dot size。Then my mas dot at Rose。

Minus1。Dot out。Columns minus one。People's an end character。

This way we're putting the left corner so we're starting in the top corner and get the bottom corner here so we'll put a bunch of random things in。

 put a start for an end and then we'll go back and we'll create the ma solveverr we'll solve it we'll go back make a maze ma solvever and solve it I guess we should start with that first and right make the maze and then solve it the way I get my solution and really this is maybe we'll prints my ma solvever。

When we solve， we can say if if my number of moves because we might not be able to solve these ones here。

 so numbers of the solution is less than max end。Then we can do this one。Right， otherwise。See out。

No solution found。Maybe do we still want to print it then， maybe we still it's too many。Is it not？

Then I just use Inmax，' Inax， there we go。I guess we can do that right。

 we can just print out the two string here right see out。Two string。

So we'll show what the maze is and say no solution was found。

 so you should be able to generate 45 random mazes here maybe we don't need 45 here maybe we'll just do like kind of them to start。

We should get 10 random azes and see if they're sovable。Oh， we broke it invalid vector subscript oh。

Mazed at apps。Rose。Rsa 7， columnsa 7。7 of minus1， right， isn't that？It should be a six， right。

 six in columns。Right。At these is seven is each one of these， what is that size is seven as well。

Why didn't that work， let's see。Unassigned index。We added the row， we added the space， right。

 it looks like we've got a space here， right， please。Isn't that doing that， let's see maze。

They all look go there it row six oh okay， we didn't do the same size here this is not working here because we're different sizes for every column。

 we don't want that。We want this to be one time a random value， not for every column here。

So we'll have I don't know， int for rows， let's do this then。Is this one？

And the in for columns is this one here。Right there we go。

 this will be a little bit nicer simply columns that is the fixed number of columns every time。

All right， that's why we broke here。No， okay， columns oh redefinition oh than columns。嗯嗯。Oh， nice。

 now we don't have to redefine it because we know how many it was。



![](img/a80bd9c85cff0e379a5306c526c65b7b_30.png)

That works out even better， so I know what the value was in order to go calculate it。Hey， all right。

 so we had。One solution here in 13 moves and one solution here in 10 moves。

Okay looking good so far so eight mazes that weren't solvable oh oh it's still thinking oops there we go some of these took a lot of thinking here that's right yeah there's a lot of open space there's a lot of possibilities they're cycling through here to get to some of these solutions there we go。

😊，That's fun。

![](img/a80bd9c85cff0e379a5306c526c65b7b_32.png)

So let me stop that， so this is， wait print this one out here。No solution found me let's do one more。

 I I have too many。When I print the solution， I already have a new line here。

 so I don't need to print this one there。And then that'll space them out a little better。不。Oh。

 I want one more in between， okay。After every print。



![](img/a80bd9c85cff0e379a5306c526c65b7b_34.png)

Let's try that。I was want to space it a little bit nicer。There we go， so this maze we had 13 moves。

 this maze we solved in 10 moves。This next one we must have a lot of open spaces here。

That one10 moves yeah lots of open spaces that it's fiddling around with them here so again you can see backtracking is not the most efficient right because it's trying every single possibility。

 the more spaces we have the slower it's going to be and that's okay but it's not claiming to be the best ma solver here。

Yeah。

![](img/a80bd9c85cff0e379a5306c526c65b7b_36.png)

Yes。All right， maybe should tweak a little bit here。

 let's go for our random maze space then where did this one go。May space， how will we go？

We want less of these， maybe a third chance for a wall。

 see if that goes any faster instead of a fourth of a chance。



![](img/a80bd9c85cff0e379a5306c526c65b7b_38.png)

Hey no look at that now we found with no solutions there we go that you couldn't get through here。

No solution， Okay， so now we're getting a lot of no solutions that one solvable no solutions。

 that one solvable， that one solvable， that ones solvable 16 moves there we go it's pretty straightforward。

Straight down the edge。Nice one and no solutions。😊，Sure， again we're just kind of playing with it。

 we should be able toss out some mazes at it and see if they're solvable or not and do these sorts of things here but the logic was still the same for this right we're going to do something we're going to recurse and we're going to undo that thing same maybe with your checkers project' to do the thing。

 recurse undo the thing that'll try all all the possibilities as we go here。



![](img/a80bd9c85cff0e379a5306c526c65b7b_40.png)

Right I think that's actually pretty good we could do another one we're going to do one in lab so we'll practice the one in lab come lab time and then we'll get into vectors on Thursday here though we're not jamming two armsm sorry templates I said vector we're going to get into templates on Thursday the 27th then we should be good to go from there right awesome well thanks I will see you in lab tonight then。



![](img/a80bd9c85cff0e379a5306c526c65b7b_42.png)

![](img/a80bd9c85cff0e379a5306c526c65b7b_43.png)

![](img/a80bd9c85cff0e379a5306c526c65b7b_44.png)