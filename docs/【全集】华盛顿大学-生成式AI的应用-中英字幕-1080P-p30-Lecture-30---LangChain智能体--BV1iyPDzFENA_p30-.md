# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p30-Lecture-30---LangChain智能体--BV1iyPDzFENA_p30-

So far， when we've used large language models， we've sent one prompt to it， got one result back。

If the information that you needed to answer that prompt was not available in the foundation model。

 then that's just too bad or if。Maybe that information might come from a RA source so we would retrieve and then augment from a database。

But it's still just one prompt one answer。 We're going to look at agents now。

 and these agents allow it to。Do really two key things。 The first is just as the name agent implies。

 you can have。Multiple prompts so you can do a prompt， maybe then send an email。

 then do another prompt and do something else that's one thing that's entirely supported with agents。

You can also maybe take multiple steps， maybe one prompt gets you some key information。

 and then you need to kind of flush it out with additional prompts。

The other and often more somewhat more exciting， or at least I found more uses for it。

 capability is tools。You can give your large language model tools。

 there's many tools that it would like to have。Large language models are not particularly good at math and they have to do it in their head。

 so you can give it access to a calculator or to a Python interpreter。

They don't have the most current information。 So a large language model might want to go to Google search or。

Another one that we'll use in this course a lot will be D go。

 mainly just because it doesn't require yet another API key to access it。

 you can simply just submit it and they provide very unbiased sort of search results。

 so D go can be useful even though I don't really consider them a mainstream search engine。

So we're going a look at how we can use these two capabilities。

So let's have a look here now what I'm going to show you is。Is specific to open AI。

Agents are common across bedrock and the others。But there are some details that are specific to open AI that we'll run into I am using Lang chain。

 so at least we've got that level of abstraction there。

 but some of the stuff in here is going to require some modification if you want to use on something other than open AI。

Now for open AI， as we learned earlier in this course， you need to get a token for it， an API key。

 and you store that in your keys if you're using。Collab。

 which is what I'm currently using to run Python， you can certainly use others。And that gets it。

 then we install all of the necessary things you can see I am installingductduct go search。And。

Inform and some of the other others that we need。That's all of it being installed。 So L chain agents。

 there's really multiple agent types。 and I give you a link and I give you a link to what you're going to。

To where you can get additional information in the Lang chain documentation。

Two of the primary agent types that we're dealing with are just chat models。

 so if you're taking a mainly kind of like a flowing conversation。

 then you'll use more of the chat models， the LLMs， and I mean LLM in general。

 but the LLM specific model types that we have in here。

 that's more just it's not a flow of conversation， it's more of just here's a question and get me a response。

Some of the additional features is chat history， certainly if you're using the chat models and then supports multi inputput tools。

 a lot of these tools just have one input where you， I don't know。

 you give it a math problem to solve and it gives you a result back。

 you give it a Google search and it gives you something back。Some of these tools。

 especially in like corporate situations， you're going to want multiple inputs。

 maybe you want a tool that calculates the amortization table for a home。That would be。

 that would have multiple inputs， the interest rate。

 the principle that you're paying your down payment， all all these other。Considerations。

So we have different agent types that we can deal with。And we'll deal a lot with。

The tool calling agents， but。And they have more， they'll some have more the chat interface where you're sending a bunch of messages or some。

The large language model interface where you're just sending it one。

But these show you the different capabilities here We'll primarily use tool calling。

 but there are other ones， like if you're dealing particularly with XML and Tropic has some very interesting capabilities there。

 structured chat， JSON chat， some of some of the others if you're doing particularly complex reasoning react is one certainly to look at。

 like I said in this course， we're going to deal primarily with tool calling。Our tool calling agents。

 I should particularly say。So the key components of agents。The agents are going to have an action。

 and this is， this is just defining the the various actions that it can take these are the。

The tools go very much into this。The agent finish， that's the kind of final state that it gets into when it knows。

 that's how it knows that it's done。 And then there's intermediate steps， which are。

These are previous things that the agent has done， previous actions that it's taken。

 and this just helps it to kind of step through this。Stored in a list， kind of a coupleple of。

The actions that are that are going through the agent change structure you're having， of course。

 the agent's inputs and outputs because each of these steps can go to the next step and you need the inputs the came into your current step and the outputs going to the next step。

And then the agent executor， this is really what you call that makes the whole thing happen once you've sort of built up your agent with all the various intermediate steps and actions。

 this allows you to sort of run the whole。The whole thing。

We're going to look at a very basic agent example that basically gives it the ability to call a search engine。

 so in this case we're using go go， I use this sum， it does give。



![](img/75c19a6f9ecae5e10ed552d0c59a7070_1.png)

It claims to give very unbiased information， because believe me。

 the fanang companies definitely have their own bias as well。

 everybody pretty much has some some sort of a bias go likely does as well。

But they also focus very much on privacy， so they are not using your data against you necessarily。

But the real attraction here is they don't require an API so I mean。I don't it's just much。

 much easier to integrate into these class examples。

 So here you can see the code that we're that we're making use of。 We are using a specific prompt。

 This is the open AI functions agent。 It's always important to look at what these prompts are doing。

 You can create entirely your own。 It's just that。

![](img/75c19a6f9ecae5e10ed552d0c59a7070_3.png)

![](img/75c19a6f9ecae5e10ed552d0c59a7070_4.png)

It's just that they like to provide you with some。Some useful props here。

 This is not a very complicated prompt at all。 You are a helpful agent。

Chat his and then they put in a placeholder for the chat history so it's compatible with memory and chats and then。

It it。I'm not sure what the scratch pad is used for， I'm thinking that is how it knows to invoke。

Invoke the tools are to store additional information that it needs between tool calling and here now that I've set it up so I'm going to create a。



![](img/75c19a6f9ecae5e10ed552d0c59a7070_6.png)

I am giving it its search tool and that's Duck。go。And then。I am creating the tool。

 so this is a tool calling chain， so this is an agent that is capable of calling a tool。

And we're going to use the agent executor， it's not using any of the sort of multi step capabilities that agents have。

 it is simply going to use the search when it needs it and I。Ask it。

 what is the current value of the Dow Jones industrial average， and we run it and。Fortunately。

 the Dow Jones Industrial average is a bit higher now than when I built this just just a month or two ago。

 where is it at these days as you as you're watching these。

 I hope in the 40s but we will we will certainly see and that is everything on showing how to basically use a simple tool calling agent that。



![](img/75c19a6f9ecae5e10ed552d0c59a7070_8.png)

Calls the duck do go。Search engine and that allows it to make use of very current information that came back from the search engine to help it to answer your questions Thank you for watching this video and if this was useful please give me a like subscribe to the channel so that you see everything else with this class and other。

Interesting information that I put out on machine learning。

