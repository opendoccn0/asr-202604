# 【Deeplearning.AI】构建具备记忆能力的智能体-｜-Building-Memory-Aware-Agents-｜-吴恩达-｜-Andrew-Ng-p06-P06_具备记忆意识的智能体--BV1oaQoBEEa1_p6-

In this lesson， you will have everything you need to assemble a fully stateful memory aware agent。

 You implement a start routine that loads prior contacts from long term memory。

 build a recursive reasoning loop and intermediate memory checkpoint and creates an agent that persists across sessions and improve over time。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_1.png)

Let's have some fun。In this lesson， we're going to touch on memory aware agents。

 We're going to cover specifically where the agent loop is。

 We'll look at memory operations that are in and outside of the agent loop。

 We'll also get an overview of agent harness。 and generally。

 we're going to implement a memory aware agent。😊，The agent loop is a cyclical iterative environment in which an LLM executes for a specific amount of time。

 It will start with assembling the context which we've been talking about for course。

 Then we pass the contacts that was assembled into an LLM to enable the LLM to reason and decide on the information it's received。

 the LLM will then take an action。 The action could be to respond to call tools or to ask the user for further input。

😊，But generally， this is what we refer to as the agent loop， where we assemble context。

 Invoke the LLM and act on a response from the N LM。 It's cyclical and iterative。

 which means this loop can be executed for a specific amount of time。

 Determination of a loop is usually determined by a stop condition。

This could be a final answer from the LLM when the goal is completed or when we have an error or timeout on the loop execution。

The agent loop starts when the user provides context or inputs into the agent loop and begins the assembly of context process。

 Now， what you see on the screen is a full agent loop with a starts condition。

 the agent loop itself and a stop condition。

![](img/0bf67976c04b11b73a7443e9ad4d086e_3.png)

To put it more definitively， the agent loop is a cyclical environment that executes for a specific number of time where an Lm is in vat and the response is observed and an action can be taken。

 it assembles， it invokes and it acts until a stop condition is met。😊。



![](img/0bf67976c04b11b73a7443e9ad4d086e_5.png)

In Ccode， the agent loop will look as shown on screen where we have a maximum of steps specified and we have an L lender receives contact and we have an action that can be taken and then a final results that is extracted。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_7.png)

Now we can go into memory operations in and out of the agent loop now that understand what an agent loop is。

Let's start with memory operations out of the agent loop in previous lesson we had an overview of different forms of agent memory and we also had corresponding memory stores which are tables held in a database。

These tables had operations held within a memory manager that exposed。

 read and write operations that we can call upon。 These operations are shown and utilized within the agent loop。

 specifically outside of the agent loop。We introduce a attempt harness because memory operations and operations in and out of the agent loop makes up the agent harness。

 which are programmatic scffolding that enables the reliable execution of an AI agent。😊。

At a start condition， when we are about to enter the agent loop。

 we typically would have memory operations that read from memory。

 This is because we're assembling contacts for our L LNs。

But we can also have memory operations that live and are executed within the agent loop itself。

 and this is because our agents can call on tools and we also have tools that are executeds programmatically outside of the agent's control。

Examples of these tools that can be executed by the As within the agent loop are to search the internet。

 expand on a summary， or even summarize conversation。

 but summarized conversation is on operation that can be executed within the agent loop programmatically without the agent having control over it。

 especially when we set a condition such as when the context window exceeds 80% of its capacity。😊。

On the screen you can see different operations that exist outside of the agent loop and inside of the agent loop。

 and as covered before， this makes up parts of your harness that makes a reliable memory aware AI agent。



![](img/0bf67976c04b11b73a7443e9ad4d086e_9.png)

In this lesson， we're going to put together everything we've been building up and build a memory aware agent。

We will start off by setting up our database， and then initializing a connection to the database represented about a database connection variable。

 When you run the cell， you will see a successful database set up， as you've seen before。



![](img/0bf67976c04b11b73a7443e9ad4d086e_11.png)

![](img/0bf67976c04b11b73a7443e9ad4d086e_12.png)

Next， we'll set up our open air client and our em model as we've done before。

 Now we'll set up our memory store， store manager and memory manager。

 we'll start by specifying the names for all the memory tables as we've done before。😊，Next。

 we'll create the conversational table and the tool lock table。

 just as we've done in previous lessons。

![](img/0bf67976c04b11b73a7443e9ad4d086e_14.png)

Following on， we'll initialize our store manager by creating an instance of the store manager within this lesson。

We would then also create data objects representing our memory tables from our databases。



![](img/0bf67976c04b11b73a7443e9ad4d086e_16.png)

Finally， we will initialize our memory manager。😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_18.png)

Additionally， we will load up our toolbox and register some of the common tools we're going to use。

 such as the archive search and the tool that allows us to search for papers and save it into the database。

😊，When you execute a cell， you should see numbers of summary tools and common tools registered。

 These are tools that are available for your AI agent that is memory aware。

 and this will be agent triggered tools。

![](img/0bf67976c04b11b73a7443e9ad4d086e_20.png)

In this part， we're going to load up all our context engineering techniques we explored in the last lesson。

 we've moved them into the helper file。😊，Now that we have all the tools and the context engineering techniques loaded in this development environment for this lesson。

 we are going to start specifying our agent system prompt。

 This is the system prompt or system instruction that will be passed into the LLM using the system role。

 which has a higher weight when the LLM looks at instruction provided within the system instruction As you can see。

 this becomes even more memory aware as we tell the LLM。

 the type of memory it has how the context window partitioned and mention the different types of memory that we've created access to。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_22.png)

This makes the LLM memory aware。Next， we have the function execute tools。

 which allows us to call resources in the form of Python functions that exist within our development environment。

 which will allow us to cool tools and execute functions by passing in the argument provided by the LLM during tool call。



![](img/0bf67976c04b11b73a7443e9ad4d086e_24.png)

And lastly， we have call Open AI chat， which just sends the context to an open AI model。



![](img/0bf67976c04b11b73a7443e9ad4d086e_26.png)

Now we can actually go into the agent loop。😊，In the main agent loop。

 we're going to start by actually defining a function called Co agent that will take in the user query。

 which will be the start condition for actually triggering the agent loop。

 we will specify a Fred ID as we want this to be session scopept。

 but also the max iteration we want the agent loop to iterate for。😊。

In this slide where identified member operations thou call outside of the agent loop and inside of the agent loop。

We will start with memory operations that caught outside of the agent loop。

And here we can see memory operation that operates outside of that agent loop in where they used to build the initial context。

 The steps we'll take are to build the conversational memory， the knowledge base， the workflow。

 entity and summary memory。😊，The next step is to have a deterministic memory operation executed。

 And that is to check if the context usage is exceeded or is equal to 80%。

 If the usage of the context window is greater than 80%。

 we would trigger a summarization programmatically。😊，Finally。

 we will have our entire context assigned to a variable context。



![](img/0bf67976c04b11b73a7443e9ad4d086e_28.png)

The next step is to retrieve tools that are relevant for the query。 Again。

 this read operation is a memory operation that is outside of the agent loop。

 This reduces the amount of tools that we need to provide to the agent。

 as we will only require tools that are specific to the specific query being passed into the agent loop。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_30.png)

Next， we'll write a conversation of memory， the query， the Ro and the Fred I D。



![](img/0bf67976c04b11b73a7443e9ad4d086e_32.png)

Now， before we get into the agent loop， the last step we do is create our message or the context will pass into the LLM within the agent loop。

 and this context is going to contain the agent system prompt。

 which makes the LLM even more memory aware and the role and the context that we have to start with。

😊，In the agent loop， we use a call to the open AI chat function we explored earlier。

 We'll pass in the messages and the tools that are available for the agents to call upon。

Where we assign the response generated by the LLM to a variable called response。

By ana and looking into the message within the response。

 we can decide if we're going to make a tool call operation or we're just going to move to a final response。

 Remember， in the agent loop， the agent can either decide to act or respond to the user meet in a stop condition。

If the agent decides to make a tool call， we will append this into the messages。

Within the agent loop， we're able to execute tools and pass in the argument and the name that the agent is specified for execution。

Finally。Now， within the agent loop， one of the member operation we're going to conduct is to move some of the tool logs outside of the agent loop and into the database。

 This is context offloading。😊，Once the tool result is received。

 the iteration of the agent loop will be incremented and then will provide the LL M with the tool result。

 If the L L M decides to break and actually go into a final answer。

 We will display this and assign it to the final answer variable。😊。



![](img/0bf67976c04b11b73a7443e9ad4d086e_34.png)

There is also a situation where we step out the agent loop。

 and that is when the max duration has been reached without a final answer。

 and then we will give the final answer a pre template response in which we specified that the agent was unable to complete the request。

Outside of the agent loop， we still have some memory operation。

 such as write workflow and write entity and write conversational memory。

 These are to capture some of the artifact from the agent execution。

 such as the number of steps that were taken to execute a query or achieve an objective。

 and we can store that as workflow memory， and also the outcome of this specific step We also write any entity that have been detected with the final answer。

😊，And finally， we'll write to conversational memory， the final answer and the role of the assistant。

😊，This is an overview of the agent loop and the operations that happens in and out of the agent loop。

Specifically， we have a memory aware agent that we can call on。

 and they can execute and perform operation with memory and continuity。 Le it is an action。😊。



![](img/0bf67976c04b11b73a7443e9ad4d086e_36.png)

To see our agent loop in action， we're just going to call a function call agent and pass in a query。

 can you get me to paper MeGPT with a unique thread ID？😊。



![](img/0bf67976c04b11b73a7443e9ad4d086e_38.png)

We're going to go for the output。 As you can see， iss built in the context。

 and we can see the context window utilization。The LLM is aware of the question being asked。

 which is， can you get me the paper MGPT， and what we can see is different allocation of the context window to specific memory types。

 conversational memory， knowledge based memory， workflow memory， entity memory， and so on。😊。

For conversation memory， we can identify his conversation memory by this identifier using a markdown subhead。



![](img/0bf67976c04b11b73a7443e9ad4d086e_40.png)

We're using markeddown headings to enable the LLM to understand a hierarchical structure of information within a context window。

 LLMs are able to understand this because this information or similar structured information are part of the training data。

 so they have a latent ability to understand structure and hierarchical information in markdown files。

😊，So within conversational memory， we specify how the agent should use this memory and when it should be leverage in it。

 This is making our LL M memory aware。 We do this for every memory included in the context window。

 from knowledge base to entity memory and so on。😊，For this specific run。

 because as the first iteration of the agent loop， there are no retrieved messages。

But because we've ingested some papers into our research agent earlier on。

 it will have knowledge of research papers。And this can be seen in his knowledge based memory。

The papers are retrieved are ones that are semantically similar to the query passed in。

In the first iteration of the agent loop， because the agent doesn't have any of the papers required to answer the question within its memory。

 its using the tool archive search candidate and is passing in a specific query。

 MemGPT archive papers and is gotten a few response back。In the second iteration of the agent loop。

 the response from the tool call is returned to the agent or to the LLM。

 And then it provides a final answer where it can then exit the agent loop。



![](img/0bf67976c04b11b73a7443e9ad4d086e_42.png)

So in the second iteration， we see our answer。It provides us with the MMGPT paper and of the informations allocated to it and also specifies the next actions it recommends to take。

😊，To showcase the continuity of our agent， we will continue the conversation by calling the call agent function again and ask it。

 can you save the content of the paper。😊，This will showcase the conversational memory because the agent can carry on the conversation and has an awareness of the paper we're referring to we should be Me GPT。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_44.png)

As we can see， the context window is been built。 and in conversational memory。

 we can see the previous answer or previous interaction that we had the first question we provided alongside the response。

😊，We've asked the agent to save the paper， and we expect it to conduct two calls to do this。

But first， we can see that the work flow memory is Brafield with some information from the previous step。

 which you can see the query was can you get me the paper Me GPT and the steps taken has been recorded with the outcomes。

😊，In this step， the agent has access to tools and is going to use the tool fetch and safe paper to knowledge base that we specified earlier。



![](img/0bf67976c04b11b73a7443e9ad4d086e_46.png)

Is able to get the right paper from the previous conversation because it has conversational memory。

 And in the second iteration of this， it provides an answer where it says it saved the paper for us。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_48.png)

![](img/0bf67976c04b11b73a7443e9ad4d086e_49.png)

To showcase further continuity， we will ask the agent to pull out some men takeaways from the paper。



![](img/0bf67976c04b11b73a7443e9ad4d086e_51.png)

Again， we don't have to specify the paper we're referring to because all information is within the conversational memory。

 Now， let's see the response from the agent in terms of getting a response to the main takeaways from the paper。

Mington notices the response of the agent is being conducted with one iteration of the agent loop。

 which means we don't have to go look for the paper again and we could just look into the conversational history and offer memory segmentation of the context window to actually provide an answer。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_53.png)

And the is provided in a structured format。Here you can see we have a memory aware agent that is able to perform different tasks and is aware of conversational memory and can utilize of memory partition such as the workflow memory to store previous steps。

😊，To see summary memory in action， we're going to ask the agent to summarize the conversation using its tool。

The ability to summarize conversation is both a deterministic and an agent triggered memory operation。

So that means that a agent at his discretion could summarizeise the conversation if the con window is getting to a capacity it feels a needs for it to summarize。



![](img/0bf67976c04b11b73a7443e9ad4d086e_55.png)

By calling the summarization context tool， we should see an entry into our summary memory。 But first。

 we will see the tool being used。 Then in another iteration of the call agent well be able to see that the summary memory has a placeholder in it。

 and the conversation memory has been reduced。😊，Looking at the tool calls。

 we can see that the agent has summarized the memory by utilizing the summarized and store tool。

 As we can see， it markeds  seven messages as summarized and also created a summary ID in our summary memory store。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_57.png)

In the next iteration， we should be able to see that a conversational history is less。

 and we have an entry in our summary memory， where right now， there are no available summaries。😊。



![](img/0bf67976c04b11b73a7443e9ad4d086e_59.png)

Let's observe this。We're going to ask the agent where our first question was。

 we should not exist in the conversational memory， as we have summarized the conversation。



![](img/0bf67976c04b11b73a7443e9ad4d086e_61.png)

As we can see， the retrieved messages of the conversation memory only contains a response from the assistant that says it stored a summary。

 but the previous interactions do not exist。😊，In the summary memory segment of the context window。

 we can see that there is a placeholder for a summary ID D and a description of what the summary contains。

 which was a mem GPT paper that was stored in semantic memory and the key inside summarized。😊。

Another thing to point out is entity memory here in action。😊，In entity memory。

 we are trying to capture entity information such as people， places and organization。

 and you can see for our interaction we have captured those in several different instances such as the offer of the paper and offer information。

😊，But remember， we asked the agent what our first question was。

 But in order to answer what our first question was， it would have to unpack a summary。

 And we can see it does this。 as within the iteration of the agent loop。

 it expands a summary of the I D that it has in a summary memory。

And now it has information as to the actual summary or the uncompressed form of the summary that was generated。

And finally， it can answer the question that our first question was， can you get me the paper。

 MemGPT and the time you what sent？You've seen summary memory in action。

 context offloading in context retrieval， all implemented with memory engineering techniques within an agent loop and having a memory aware agent。

😊。

![](img/0bf67976c04b11b73a7443e9ad4d086e_63.png)

You've come to an end of lesson5 in this lesson we built a memory aware agent Well done。



![](img/0bf67976c04b11b73a7443e9ad4d086e_65.png)