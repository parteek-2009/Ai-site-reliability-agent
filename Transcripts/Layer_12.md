Parteek saini (You): Alright, um, so now—layer 12. So the first— Alright, how many parts it has? Layer A, part 20 questions.
Parteek saini (You):  So it's about NAWA platforms, reliability, and all, right? Evaluation— Oh, yeah.
Parteek saini (You):  Alright, so, yeah. Let's start.
Parteek saini (You):  First of all, let me see that Wispr Flow is working, right? Yeah, so the Wispr Flow is now working.
Parteek saini (You):  So the question 2.1 is: the AI SRE platform itself experiences failures, but its user cannot tell whether the platform is healthy. Hmm.
Parteek saini (You):  How should it monitor its own operational state? So AI SRE monitor its own?
Parteek saini (You):  Uh-huh. Hmm.
Parteek saini (You):  So what can be the first step? Hmm.
Parteek saini (You):  See, first of all is the latency, ठीक है? That how much time it's taking to do some set of tasks, to do the investigation, to do the investigation in a particular component.
Parteek saini (You):  To do, not in a particular component, but in the investigation part there are several separate components. In the execution part there are several separate components.
Parteek saini (You):  In all of the parts there are several separate components. So what is the latency of it, first of all?
Parteek saini (You):  And is the latency going too high or not? So it will be the first metric.
Parteek saini (You):  The second metric will be whether the accuracy, whether the investigation that it is doing, whether the diagnosis it is generating, whether the— basically the wording, the things that it is giving to the human, whether— what is the quality of it. Like, is the performance degrading?
Parteek saini (You):  Is the accuracy of it degrading or not? Is the— is the other metrics of it degrading or not?
Parteek saini (You):  Like, like it's— huh, yeah.
Parteek saini (You):  Something like that, right?
Parteek saini (You):  Hmm.
Parteek saini (You):  And yeah, one thing: is it writing good fixes or not? And is— is it, yeah, the testing itself?
Parteek saini (You):  Like, is the— is the tests of that fixes too much? Like, let's say that it initially— its tests and initially its fixes test.
Parteek saini (You):  Like, initially it fails. I mean, not usually, but initially it used to fail a little.
Parteek saini (You):  Like, some tests got failed, and some not got failed. It was common.
Parteek saini (You):  But now, if we take— if we say that even for the simplest incidents, its tests get failed.
Parteek saini (You):  So now it has to go get again the context and get to the model itself, and then have to, again, fix that. And then, like, it is consuming tokens, right?
Parteek saini (You):  And yeah, for the tokens, we can also see the token limit, how much— how much revenue it is. Oh, I mean, how much money is it costing.
Parteek saini (You):  If the cost increases and— and is it calling human a lot of times, where it doesn't need to.
Parteek saini (You):  And basically, yeah, these are the things, right?
Parteek saini (You):  Uh-huh.
Parteek saini (You):  Now the 12.2: the platform monitors— ah, 12.2. The platform monitors customer applications.
Parteek saini (You):  Hmm.
Parteek saini (You):  The platform monitors customer applications and also needs to monitor its own infrastructure. How should these two observability responsibilities be distinguished?
Parteek saini (You):  Oh, so see— oh, so the first question was itself means that it has to see its own, right? Hmm.
Parteek saini (You):  See, in order to— first of all, huh, it should see. See, I have made that, I think, the timing one, right?
Parteek saini (You):  The timed classification and something— something like that, right? So that all can be.
Parteek saini (You):  And also, in the first question, the CPU load and all of the things like that should also come. And basically, it will come up, like, alerts to its own, right?
Parteek saini (You):  So that it can fix itself as well. The plat— the second thing is: the platform monitors customer applications.
Parteek saini (You):  The platform monitors customer applications.
Parteek saini (You):  Alright, so. Huh, and needs to monitor its own infrastructure.
Parteek saini (You):  See, customer applications is like... we have to distinguish, right?
Parteek saini (You):  Hmm.
Parteek saini (You):  So.
Parteek saini (You):  See, we can do a thing: we can— the alerts will come from the Grafana or something monitoring thing, right? So every time an alert comes for the— for the monitoring, for our AI SRE monitoring— monitoring one, monitoring application.
Parteek saini (You):  So, see, the thing is that we have to distinguish. I mean, we should be able to find that, okay, its alert is for AI SRE, and this alert is for customer application, right?
Parteek saini (You):  So we can— I mean, what is the need to distinguish it, right? Wait, um, why we have to distinguish it?
Parteek saini (You):  Oh, so, so, so that it gets into its own codebase or something. Wait.
Parteek saini (You):  Um.
Parteek saini (You):  Hmm.
Parteek saini (You):  Watching separate. See, let's do a thing.
Parteek saini (You):  Watching separate. So we can do a thing.
Parteek saini (You):  See, let's say that we can, first of all, classify the incidents that— okay, whether this incident is of our application and whether it is for our AI SRE on its own.
Parteek saini (You):  Right.
Parteek saini (You):  So we have to keep it separate so that our— so we can do a thing. See, we have to put a watermark there, right?
Parteek saini (You):  So that our human can distinguish that, okay, this is our AI SRE. And then— no, no, wait.
Parteek saini (You):  We have to— it should get watched.
Parteek saini (You):  We can do a thing. See?
Parteek saini (You):  Hmm.
Parteek saini (You):  Uh, see, there's a sequence of it, right? Uh, see, why do we have to keep it separate?
Parteek saini (You):  So that human can know that this is for AI SRE or this is for— Hmm, okay.
Parteek saini (You):  So the human can know this is for AI SRE and this is for our application. This way.
Parteek saini (You):  So we can put a simple watermark there, but— huh.
Parteek saini (You):  The question is that how should we keep the watching separate? We don't have to answer that what if it breaks.
Parteek saini (You):  The question is that how should we keep it separate from each other?
Parteek saini (You):  See, let's do a thing. Hmm.
Parteek saini (You):  We can build a different dashboard. A different— not a whole dashboard, but a different, yeah, a different monitoring dashboard for AI SRE itself, right?
Parteek saini (You):  So when the incident comes from that dashboard itself, that system itself, so that it can easily classify it, right? And then it can work on its own thing.
Parteek saini (You):  And the incidents on it, it will be working on its own. We can put a watermark there, a special thing, so that the human can easily identify that, okay, this is for AI SRE.
Parteek saini (You):  AI SRE one, right? Hmm.
Parteek saini (You):  Yeah, we can do this.
Parteek saini (You):  The next question is: several incidents remain queued for processing. How should the platform measure?
Parteek saini (You):  Hmm.
Parteek saini (You):  See, if— depends on which type of queue. See, let's say if— if all the— our workers were busy, and let's say that we can support 10 workers at one time, right?
Parteek saini (You):  So if all were busy, and— so if they are remaining in the queue, is it that one? Or is it about that incident comes?
Parteek saini (You):  Now it is waiting for some time so that a worker can be generated and then start the work for itself. So if it is this one, see, whenever— hmm.
Parteek saini (You):  So it's about receiving, right? So whenever the— the— our incident arrives and the alert arrives, and now the alert has to get into our AI SRE platform.
Parteek saini (You):  So at this stage, when the alert arrives— so now this waiting that our incident— our alert arrives— now, from this time to the time where the worker receives it, or where the worker is being generated, or where the application received it, now this time we can— by calculating this time, we can calculate it. Hmm.
Parteek saini (You):  Right. Huh.
Parteek saini (You):  But if it was about that one— uh, but if it is about that, okay, all the workers are busy and we don't have capacity to work for the another incidents parallelly. So now we can do a thing.
Parteek saini (You):  Huh, if it is about this.
Parteek saini (You):  So simply, the time will be calculated as that when the— our worker— when the— not the worker, but when our incident got queued. Like, the moment it got queued.
Parteek saini (You):  From this particular point to the point where this incident got acknowledged by our AI SRE. So this time, simple.
Parteek saini (You):  Simple one.
Parteek saini (You):  The 12.5: a workflow remains active for several hours without making progress. Workflow.
Parteek saini (You):  How should the stalled workflow speed detect? See, usually— first of all, what's the reason?
Parteek saini (You):  Usually, the workflow— why the workflow gets stalled? It's not usually the problem with all the components in the application— in our AI SRE.
Parteek saini (You):  It's usually one or two components that are responsible for it, which just create a whole set of loop around it, right? So, uh, what we can do here— hmm.
Parteek saini (You):  There will be a timeout, right? But— so for each component, first of all, there will be a timeout and then a retry limit.
Parteek saini (You):  Let's say that it— it was doing an investigation. There is a specific task, right?
Parteek saini (You):  So that specific task, right? So now, in that specific task— uh, so for that specific task, there will be a timeout.
Parteek saini (You):  That how— okay, how much time it can take for that task. And a retry limit.
Parteek saini (You):  A retry limit, basically, that, okay, the timeout got passed, now it will retry again. And then if it got— got passed again, then we— we can conclude that, okay, this is building a loop around it, or this is not working, or this got stalled for some reason.
Parteek saini (You):  So for every component, for every single thing, we can make a timeout. Not for every single thing, but whichever can stuck in a loop, or whichever can face this type of problem, we can do this.
Parteek saini (You):  Yeah. Oh, and— huh.
Parteek saini (You):  And stalled workflows can be detected like this with our AI SRE itself. Okay, we— it finished the retry limit.
Parteek saini (You):  It finished the timeouts as well. In all of this, so what's the problem in this?
Parteek saini (You):  For this particular incident. So yeah, AI SRE can look at for this one.
Parteek saini (You):  12.6: model polls become increasingly slow. Huh.
Parteek saini (You):  But team has no historical latency measurement. How should model performance be monitored?
Parteek saini (You):  Huh.
Parteek saini (You):  See, it's about all the model, right? That how well the model is behaving, right?
Parteek saini (You):  So first of all, we will measure. Hmm, how should it be monitored?
Parteek saini (You):  See, why— why— why our LLMs can be slow, or why our API calls can be slow? See, the model— if you are talking about the model, why it can be slow?
Parteek saini (You):  Uh, it can be slow to pro— see, it's the— it's our external model, right? So slow— there can be different— different reasons of it being slow.
Parteek saini (You):  First of all, the— it— the incident— like, the information to itself arrives late. I mean, not— not that late.
Parteek saini (You):  I mean, see, whenever— let's say that there is a point which pass information, or which calls the model for a particular input. Now, processing that— now, see, it will process that information very fast.
Parteek saini (You):  It will give— it will, I think, give the reply very fast. But the point where it is receiving the input, that point is slow itself.
Parteek saini (You):  Or the point where it is giving the output, that output giving component itself is slow. So that can also be a reason of it being slow.
Parteek saini (You):  So how it can be measured? Hmm.
Parteek saini (You):  Um, we have to measure it, right? If we have— no.
Parteek saini (You):  Hmm.
Parteek saini (You):  See, one approach that I am thinking is experimentation. That, okay, if they don't have the— if they don't have the history of it, we should run our first version for the company itself so that we can get a rough baseline, I think.
Parteek saini (You):  Not the baseline, but a rough estimation that, okay, this is the thing, this is the usual latency and— and after that experimentation, we will get rough numbers.
Parteek saini (You):  And from the rough numbers, we can assume there is a worst model— uh, there is a worst condition, and we can make our timeout or something like that according to that, right? And we can test that as well, right?
Parteek saini (You):  Huh. So one is that way.
Parteek saini (You):  But without any experiment, how we can do?
Parteek saini (You):  Hmm.
Parteek saini (You):  See, if it— it is the internal infrastructure problem. If it is the problem of that particular platform, that cloud, that OpenAI, that their service are a bit slow at that point of moment, so there we can do nothing, right?
Parteek saini (You):  Hmm. There we have to— so we can see at— see, let's say we can see at another incidents that are going in parallel, right?
Parteek saini (You):  And we can see that if there is any component which is taking way too much time. So if— uh, so if another investigations— if another investigation in that the model calls are normal, but in one or two investigation, the model calls are taking too long.
Parteek saini (You):  Like, there will obviously be a timeline commit. Or we can set a mechanism which sees by the incident what is the usual timeout limit for this incident, for this big.
Parteek saini (You):  And, uh, yeah. See, if— if the others— hmm.
Parteek saini (You):  If the others incident model calls are fast, but in one or two incident it is slow, it can— it— it cannot be the model first of all. Or it can be, but— hmm.
Parteek saini (You):  Or one or two component which touches that particular model call can also come here, right? So a lot of things.
Parteek saini (You):  I think that. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Authentication error.
Parteek saini (You):  How do you— how do we count these failures? See, can this— can this be fixed by AI SRE?
Parteek saini (You):  If it can, then this is definitely the AI SRE. See, first of all, I need some information about it.
Parteek saini (You):  Uh, see, authentication error means that it is refusing us to— refusing us for us to— like, it doesn't rec— it is failing to recognize us. So can it be fixed by AI SRE itself, or it needs a human?
Parteek saini (You):  Similar for rate limits. Rate limit is that too much requ— too many requests, right?
Parteek saini (You):  We can first of all classify the failures of AI SRE itself. That, okay, this failure can be fixed by AI SRE.
Parteek saini (You):  This particular failure. And this failure can be— uh, fixed by— cannot be fixed by AI SRE.
Parteek saini (You):  We need a human there at a particular point of stage. So we can count these— hmm, I think, yeah, this one.
Parteek saini (You):  Right. How do you count these failures?
Parteek saini (You):  By classifying it, we can count this. This way we can count this, right?
Parteek saini (You):  I think.
Parteek saini (You):  Hmm. A brutal— hmm.
Parteek saini (You):  Huh. Huh.
Parteek saini (You):  Hello, Partik saini?
Parteek saini (You):  Whispr Flow. Whispr Flow, are you running?
Parteek saini (You):  Hmm.
Parteek saini (You):  Alright, then which question were we? Um, alright, I think we have completed the— I have— I think we have completed the 7th question, right?
Parteek saini (You):  Now we are at 8th question. Alright, alright.
Parteek saini (You):  Let's further continue this. Hmm.
Parteek saini (You):  The platform reserves small— more model expenditure than— oh, then how could exposure be monitored? Oh, see, I have said that we will— see, uh, can we do something like this?
Parteek saini (You):  Can we do something like this? First of all, there should be— let's say that there is a company's account, right?
Parteek saini (You):  And there is a separate account for that AI SRE itself. Like, if we can do this.
Parteek saini (You):  So now there is a fixed deterministic layer, or the deterministic layer, which will transfer the amount which is needed. Now, deterministic layers cannot hallucinate or cannot do something— some stuff like this.
Parteek saini (You):  It cannot think autonomously. We have decided the amount which we need, and then the amount will go in itself.
Parteek saini (You):  Only that amount. Now the AI is here.
Parteek saini (You):  Is here. So when the account gets finished, the— the reserve gets finished, AI has no control over this.
Parteek saini (You):  AI should not have control over, uh, getting the— like, getting more reservation. AI should not have.
Parteek saini (You):  It— it's our deterministic layer which is actually, uh, seeing that whether the— whether more— whether the money is here or not, or whether the— we have the reserves or not. AI do not have the components of AI which are running our financial supporting is for them.
Parteek saini (You):  They are not spending the money on itself. Our— we are spending money on them, right?
Parteek saini (You):  So yeah, uh-huh. But that should not happen.
Parteek saini (You):  If this is happening, the platform reserve— the platform— see, it— it should be in the hands of deterministic. I mean, if this is possible.
Parteek saini (You):  But let's say that this is— there's a situation in which we don't have an account specifically for AI SRE. So we can do this: we have a company— company's account, right?
Parteek saini (You):  And there's our AI SRE model. So the— that goes directly into it, right?
Parteek saini (You):  The money goes directly into it. In AI SRE itself.
Parteek saini (You):  So we are saying this, right? So now, also, deterministic layer, which is connected to its components, which are connected— specifically connected to its components.
Parteek saini (You):  Components. And deterministic layer will calculate that how much money is spent and all of the things like that.
Parteek saini (You):  So yeah, there— there can be something— some monitoring in it. Easy.
Parteek saini (You):  I think that. I can be wrong also.
Parteek saini (You):  Yeah.
Parteek saini (You):  But I think I— I will be wrong here, because the question does say that it— you see, it has to be monitored, right? I am— but the platform— if the platform is— cannot even do that.
Parteek saini (You):  If there's no possibility of, uh, getting that thing done. So it should— should not be done, nah.
Parteek saini (You):  It should not be done. Uh, monitored.
Parteek saini (You):  Okay. Alright, alright.
Parteek saini (You):  Oh. Hmm.
Parteek saini (You):  Reserves. Huh.
Parteek saini (You):  Yeah, that's— that's why I was saying. But if you are saying that platform is spending more model expenditure, then it safely can afford, uh— huh.
Parteek saini (You):  Set aside, nah. See, I have said the— we will do this.
Parteek saini (You):  Oh. So we have budget for different, different components as well.
Parteek saini (You):  So now there's a model call, right? So the model call have a different budget for it.
Parteek saini (You):  Are you saying this? That if that budget got left, that it can, uh— Um.
Parteek saini (You):  Hmm. I don't know.
Parteek saini (You):  Yeah, I think this is the thing, nah.
Parteek saini (You):  See, the major costing money thing is models itself. Uh-huh.
Parteek saini (You):  And the infrastructure, right?
Parteek saini (You):  Alright, so we can do a thing. We can do a thing.
Parteek saini (You):  We can have— see, there's a company account, right?
Parteek saini (You):  So now we can have different, different deterministic layers for different, different components which have a fixed budget for themselves for a month, right? So different budget for this, different budget for this.
Parteek saini (You):  According— basically, we will decide the budget according to the— it's a— it's a different thing, right? It's basically an unknown, I think.
Parteek saini (You):  That how it— how much it will need. And how much the company actually have budget for it.
Parteek saini (You):  So yeah, let's say that we have different, different deterministic layers for different, different components which cost money. So now, uh, so there will be also a deterministic layer for the model itself, right?
Parteek saini (You):  So if it has, the model will fetch when— whenever model will say to fetch the money. Or whenever— whenever— no, not the fetch.
Parteek saini (You):  Why the model will say fetch the money? Why the model will say?
Parteek saini (You):  Basically, it's about the API calls and all, right? So we have to control the API calls and all.
Parteek saini (You):  So basically, the money will get fetched before the money will get fetched. Before we do the action in which costs us money, we will see that deterministic layer whether the budget is there or not.
Parteek saini (You):  So a specific budget for it should, like, the deterministic layer can have control over it. So I am thinking something like that.
Parteek saini (You):  Don't know exactly how to do it, but yeah. Can be wrong also.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hundreds of approval requests accumulate without being reviewed. How should the plat— how should the approval backlog be measured?
Parteek saini (You):  Measured, nah. So we are giving— we are giving humans to approve this.
Parteek saini (You):  That, okay, approve this, approve this. So now it is not getting reviewed.
Parteek saini (You):  Hmm.
Parteek saini (You):  It's about it is getting measured. Um.
Parteek saini (You):  Measured it can be per incident, nah. See, there will be, uh— see, why will backlog be measured?
Parteek saini (You):  What do you mean by measured? That we have to count that how many incidents are?
Parteek saini (You):  Measure, what do you mean? We will count them, nah.
Parteek saini (You):  We will count them. Is it about handling it, or is it about counting it?
Parteek saini (You):  We'll see. Measure means, uh— Hmm.
Parteek saini (You):  Measure that by— um, we can classify it by incidents, and then we can count it based on incidents.
Parteek saini (You):  What else? What else can be?
Parteek saini (You):  What? I mean, nah.
Parteek saini (You):  Yeah, I guess this.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm, yeah, I guess. Hmm.
Parteek saini (You):  The next is production writes something finished. Oh, production writes sometimes finish without a confirmation response.
Parteek saini (You):  Oh, shit. Without a confirmation response.
Parteek saini (You):  This should not happen, nah. Why are we monitoring it?
Parteek saini (You):  Acha we are— we are keeping— why is that happening? The agent has no control over it.
Parteek saini (You):  Okay. So it's about our deterministic layer.
Parteek saini (You):  They are getting failed, nah. How should unknown action outcomes be monitored?
Parteek saini (You):  Okay, how— so first of all, do we have, uh— oh, so it was saying how exactly will you measure that, that, that approval request?
Parteek saini (You):  Oh, the way you will measure it. So first of all, see.
Parteek saini (You):  Hmm. It has its— we have set its limit, nah.
Parteek saini (You):  Our, uh, limit of this. Like, if it doesn't get approval or rejection in this time limit, we will escalate to higher level.
Parteek saini (You):  So.
Parteek saini (You):  See, I personally think that if you have to measure, if you have to measure the approval backlog in the monitoring one, right?
Parteek saini (You):  So we can have a section which is backlog, in which whenever the time limits get hit, it will come in that backlog one, backlog section, and it will not go until we will get a rejection or an approval. If we have just formed— hmm, yeah, simple.
Parteek saini (You):  Simply like this. So if the time limit is hit, then yeah.
Parteek saini (You):  12.10, right? Production writes something finish without a confirming— without a confirmed response.
Parteek saini (You):  How should unknown action outcomes be monitored?
Parteek saini (You):  Uh, how it should be monitored. See, first of all, we will— we should have a mechanism which checks that, okay, whether whenever we are— whenever the— whenever the, uh, incident it— the production write is getting started, whenever it gets started, does it have the approval or not?
Parteek saini (You):  There should be a layer there, of course. There should be another layer.
Parteek saini (You):  So it's— it means it is the failure of that layer. Ah, oh, okay.
Parteek saini (You):  So it's about how do we count, nah. So we will again have a layer at the end of production, right?
Parteek saini (You):  Which will basically check that, okay, the production is finished. The production write is finished.
Parteek saini (You):  So now, uh, now does it have approval or not? So it will basically check the databases that, okay, for this particular incident, does it have the approval or not?
Parteek saini (You):  Do— do it have the approver's name, ID, or something, something like that, or not? So yeah.
Parteek saini (You):  Hmm. It will— then it will get logged into our monitoring one.
Parteek saini (You):  Dashboard or something like that. So yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  12.11. A large percentage of repair attempts fall their recovery checks.
Parteek saini (You):  Uh.
Parteek saini (You):  Hmm. Now production writes sometimes.
Parteek saini (You):  Okay, production— acha. So the next question is: a large percentage of repair attempts fail their recovery checks.
Parteek saini (You):  Okay. The recovery checks fails usually.
Parteek saini (You):  Huh. So, um, hmm.
Parteek saini (You):  How should verification failures be exposed?
Parteek saini (You):  So, um, hmm.
Parteek saini (You):  Means the accuracy is getting— so it— it has to be exposed, right?
Parteek saini (You):  See, we will— we just have to show. So we can basically count, nah.
Parteek saini (You):  The thing is that we have to count. We have to show that, that, okay.
Parteek saini (You):  So exposed means there can be, uh, a information about a particular, uh, a particular incident. Like, this was the incident, and it failed this recovery check.
Parteek saini (You):  What happened? Like, basically the things, uh, about it in the monitoring one.
Parteek saini (You):  With the context and all of that. Hmm.
Parteek saini (You):  So yeah, this way we can have a different section for it. Specifically for recovery checks, I think.
Parteek saini (You):  And yeah, basically it is costing us a lot of budget also.
Parteek saini (You):  Because see, as it is failing it, it is again looping back into the model. So it will— the— it is spending extra tokens, extra cost of it, extra cost of AI, extra cost of infrastructure, delayed other incidents.
Parteek saini (You):  Other— other incidents are not getting time. And something— and there are a lot of trade-offs of it.
Parteek saini (You):  So that's why it is dangerous, nah. We should not fail a lot of recovery checks.
Parteek saini (You):  It means our AI has a problem. So now we have to, uh, expose it, show it.
Parteek saini (You):  So every failure one will get a different section, I think. This can— we have to show it just.
Parteek saini (You):  Hmm. Yeah, this time.
Parteek saini (You):  A request travels through API, okay, workflow engine, model gateway, and dispatcher, but engineers cannot reconstruct the journey. Distributed tracing been introduced.
Parteek saini (You):  How you are tracing so that they can— hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  It has to reconstruct the journey, right?
Parteek saini (You):  So see, we have to trace the journey of it. So what the first thing be?
Parteek saini (You):  The first thing of— see, first of all, what— huh, the first thing is the comes the incident comes, then with the— with the information, exact information, that, okay, first of all, every single thing. We— we will have every single thing that the model does, and the model think the way— so basically the model gener— gener— incident life cycle, right?
Parteek saini (You):  So everything we have done, everything we have write, we will basically show it in a story— story telling way. Story, uh, basically in a story way.
Parteek saini (You):  That okay, this was the incident, then it came to the this one. Why it came to the this one?
Parteek saini (You):  Because this was the reason the model does this. Why it does this?
Parteek saini (You):  Why— why it doesn't do other things? This is the things.
Parteek saini (You):  And then at the end, it failed at this, so that we— we looped back. So basically things like, nah, simple as see, same workflow, but everything which model does.
Parteek saini (You):  Everything which model, uh, uh, does, basically. And we can have a summarized version of it as well, in which we will show the things, but not in as details at every single thing.
Parteek saini (You):  It will be, uh, short, but it will be very info— uh, informative as well. Because if you just have to reconstruct the journey, but you don't want to go too— too much deep.
Parteek saini (You):  I'm saying too— too much deep. It will be— it will be bigger.
Parteek saini (You):  It will be also detailed, but not too— too much detailed. So yeah, we can do something like this.
Parteek saini (You):  For every— so, um, when— then we can have different— different blocks, like different for investigation, different for this. So yeah, huh.
Parteek saini (You):  So the next question is: an API request triggers a temporal workflow. Hmm.
Parteek saini (You):  Huh. That makes several model requests.
Parteek saini (You):  Correlate these operations.
Parteek saini (You):  Hmm. How do I link all of this together?
Parteek saini (You):  Um, how? I don't know.
Parteek saini (You):  Through an MCP or something. Link.
Parteek saini (You):  What do you mean by link? Uh, so an API comes, now we have to, uh, which triggers the temporal workflow, and that temporal workflow makes several model calls.
Parteek saini (You):  How do you link all of these together? What do you mean by link all of this?
Parteek saini (You):  The— the tech are you saying this? If you're saying this about tech, I mean, uh, there can be MCP or something there, because MCP is something that which also does things, nah.
Parteek saini (You):  MCP is something that the information comes. Now, instead of going and calling every single API of every single component, we can have a block in between them, which is MCP.
Parteek saini (You):  And that MCP can itself go and call of this in no time and in parallel as well. So I think this one is— it is, I don't know a lot about it, so yeah.
Parteek saini (You):  I'm assuming that this is. Okay, if it is wrong, let me know.
Parteek saini (You):  Next question is: different infrastructure components. Different infrastructure components need a common instrumentation standard which observability framework could not even— uh, could not even provide this.
Parteek saini (You):  Hmm.
Parteek saini (You):  Or could provide this.
Parteek saini (You):  Introduce. Oh, one common way which framework could provide that.
Parteek saini (You):  Oh.
Parteek saini (You):  One common way of— of which framework could provide that. Producing telementory.
Parteek saini (You):  How, uh, which framework? If I have to make that framework, um, I have— no, wait.
Parteek saini (You):  I don't know if it is the outside thing. I don't know, to be honest.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  So the next question is: Prometheus collects the numbers. Which numbers should the AISSRE publish?
Parteek saini (You):  Hmm. Platform measurement.
Parteek saini (You):  Which platform? Like our AISSRE or the company's one?
Parteek saini (You):  Hmm. See, if it is our one, I think the latency and all— see, which— wait.
Parteek saini (You):  First of all, it can be that, uh, the numbers can be— so there will be a latency one, latency group, in which there will be latency of every component. There will be latency of, uh, a particular incident, that how— how much time it took to complete a particular incident, ex- excluding the human approval, because we will not concl— include that.
Parteek saini (You):  Then, uh, and then for each component there will be latency, that how much it took and all. And then, see, latency is there, right?
Parteek saini (You):  Then it can be the budget one, that how much budget is getting spent on, or how much it is fetching it, or something like that. Then, uh, there will be a usage memory of CPU and all, that how much it is, uh, processing the— processing the GPU and all, something like that.
Parteek saini (You):  And then there can be— and then there can be— uh, hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. Then, uh, okay, wait.
Parteek saini (You):  Hmm. Latency is done, the thing is done, latency and all.
Parteek saini (You):  And the human approval time as well, that how much the human is taking the time. Then, uh, the platform's accuracy, that, okay, ah, then the verifiers' accuracy.
Parteek saini (You):  The— not, not the verifier. See, first of all, each and every layers— layers, whether it is deterministic or it is an LLM, their accuracy, I think.
Parteek saini (You):  Like, uh, yeah. Yeah, right.
Parteek saini (You):  Huh. Their— specifically their accuracy.
Parteek saini (You):  Uh, because see, if there is something, let's say that— let's say that a recovery fails, or a thing, uh, a recovery test failed. I mean, not the recovery deterministic layer fails, but we— the problem that we fixed, it fails in the production.
Parteek saini (You):  So now it's basically what— what can be wrong? Who can be wrong here?
Parteek saini (You):  Either diagnosis one, or either the root cause can be wrong, either the— the fix itself can be wrong, or something like that. So that way, I think we can flag that thing to a particular component.
Parteek saini (You):  Let's say that a verifier itself gets failed somewhere. Like, uh, it— it— it gave us some error or something like that.
Parteek saini (You):  That deterministic layer gets failed, let's say, for an edge case or something. So that is this— that's failure.
Parteek saini (You):  So it's this failure, which is different, right? Hmm.
Parteek saini (You):  So we can associate each and every failure, each and every error for a particular component of our AISSRE. So that numbers of different— different components is there.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  It can be accuracy, it can be something different, and others as well.
Parteek saini (You):  Hmm. Right.
Parteek saini (You):  Huh. So I think this is it.
Parteek saini (You):  It was a good answer. Hmm.
Parteek saini (You):  Engineers need to visual— need a visual representation of incidents. Oh.
Parteek saini (You):  Oh, I was thinking about it. Model cause and workflow failures.
Parteek saini (You):  Which dashboard information should grow— grow? Oh, all right.
Parteek saini (You):  See, now, uh, see, see, see, see, see. We need the representation of failures, model cause, and workflow failures, right?
Parteek saini (You):  So first of all, as I have said, there will be different— different levels, I think. Now they are getting.
Parteek saini (You):  First level is the high level. The second one is, um, a bit a detailed one, and the third one is the most detailed one, in which basically that's every single thing which model did.
Parteek saini (You):  Every single thing it— it think it produced. Every single thing will be there in a story-based world, that, okay, the incident happened, then after happening the incident, this happened.
Parteek saini (You):  Then why this happened? Because this— this was the thing.
Parteek saini (You):  Why this was the thing? So something— something like that.
Parteek saini (You):  Every single piece of information will be in the last level, which will be basically in the storyline way as well. Same for the high level one, same for the mid one.
Parteek saini (You):  They will be in a story-based mode way. So, uh, and they will be visually, not just document.
Parteek saini (You):  See, what visually, nah, it's— it's visually, right? So now, uh, visually there can be for each layer.
Parteek saini (You):  Of course, for each layer. Of— I mean, layer means— I mean, the layer means it is high level, mid level, or detailed level.
Parteek saini (You):  So something like that. For each layer there will be a— a workflow, right?
Parteek saini (You):  A big one. A big workflow of it, so that they can go through that diagram or something like that for each incident.
Parteek saini (You):  So we can do something like that.
Parteek saini (You):  12.18. Observability data contains sensitive customer information.
Parteek saini (You):  Okay. Observability data contains sensitive customer— oh, sensitive fields be redacted.
Parteek saini (You):  Uh, see, when the numbers will— see, first of all, it depends on that which component is sending the customer information, right? So again, same deterministic layer.
Parteek saini (You):  See, what we can do, there will be a raw format, right? Let's say there will be— there is a raw format which is coming.
Parteek saini (You):  This raw format contains all the numbers. Basically, without filtration, this— this contains all the number, all the information that is coming to get into monitoring one.
Parteek saini (You):  Then there will be a masked layer. Whenever this thing will go into this layer, it will get filtered, like all of the things which are— which should not be there, and customer information, and if something accidentally comes into that, all of the things.
Parteek saini (You):  First of all, we— we will, uh, yeah. Now this will get into this masked one.
Parteek saini (You):  And this one will also get saved in the database, to be honest, because this is the raw file, right? And the filtered one will get into the Grafana or something like that.
Parteek saini (You):  It will get saved there, and then it will get— it will get deleted from there, but not— not from Grafana, not from the— see, no, no, forget the deleted one. But yeah, now this one— this raw one should also get saved, and this one should also get saved.
Parteek saini (You):  Filtered one, like, so that it doesn't go to the observability platform or something. We can do something like that.
Parteek saini (You):  Hmm.
Parteek saini (You):  Okay, so 12.19 is raw prompts and application logs contain potentially— uh, oh, raw prompts and application logs, yeah. Contains potentially confidential.
Parteek saini (You):  Why should— should not be exported?
Parteek saini (You):  I think the 19th question, they answered— they answered their own. They said that raw prompts and application logs could contain potentially confidential data.
Parteek saini (You):  So now tell me that what— why should not it goes there? Because they have the potential confidential data, right?
Parteek saini (You):  Because they have potentially confidential data there. So why we will send it?
Parteek saini (You):  Because there can be a misuse here. It's about the monitoring, nah.
Parteek saini (You):  So it can show to the monitoring one, I think. So it can basically show it, or someone can use it, uh, to harm us, or, uh, uh, basically we are sending that thing into their servers as well.
Parteek saini (You):  So it should not— it— it is not good. They can do anything with it, with it, right?
Parteek saini (You):  So yeah.
Parteek saini (You):  Endless possibilities. Again, endless possibilities here. 20th question is: the telementor— telementory exporter becomes unavailable.
Parteek saini (You):  How should the platform preserve core functionality without making observability failure a platform-wide outage?
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  See, they should— okay, so it is saying that, uh, how should the platform preserve core functionality? See, first of all, where it get failed.
Parteek saini (You):  So now the wor— I think the workflow was that, okay, the telementor is here. Now, first of all, we will save this thing into our database, I think.
Parteek saini (You):  Then this thing will go into the masking layer. And then from the masking layer, it will go into the, uh, Grafana or something like that, right?
Parteek saini (You):  So now I think, uh, does the telementory one— does the telementory one failed at collecting those telem— uh, at collecting those numbers, or it got failed to sending these— the sending the info— sending the numbers somewhere? Like, what is this?
Parteek saini (You):  Because if, uh, like what it is from these two. If it is about that the numbers cannot reach for that particular incident, or for that particular layer— uh, not layer, but yeah, for that particular incident only, or we have to basically fix it.
Parteek saini (You):  Now the AISSRE has to basically fix it. So now the question is that how do we keep it running?
Parteek saini (You):  So it should not stop. Basically, let's see that, uh, our— see, it will get— we can do a thing.
Parteek saini (You):  We can build something different that collects, uh, no, we— let's see, let's say that in both of the layers, or— see, not in both of the layers. We can build something like which stores it— which stores it before sending it, or like in case if it get failed, either in before one or in after one.
Parteek saini (You):  This is a temporary— temporary thing which, uh, which holds that information. And yeah, whenever it get— uh, whenever— whenever it got a— like again, basically a backup thing, right?
Parteek saini (You):  So whenever it starts again, so that it sends all of the information to the monitoring one, right? But yeah, but the— in backup one, the platform will— will continue.
Parteek saini (You):  We will not make some rule that if the telementory is— does not arrived in the monitoring one, we will not continue. We will not make some rule like this.
Parteek saini (You):  Because this telementory thing is independent to investigation, to, uh, whether we have to diagnose it or not, whether we have to write a fix or not. It is different.
Parteek saini (You):  It is a whole different thing. It is the platform's own number, right?
Parteek saini (You):  The— how the platform is behaving, right? So if these stops, there is no such rule that if this stop, the platform will stop.
Parteek saini (You):  So yeah, simple.
Parteek saini (You):  All right. Hmm.
Parteek saini (You):  The next part is B part: operational reliability. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Clear as operational reliability.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  All right. So let's complete this layer as well.
Parteek saini (You):  An orchestrator needs to determine whether a process is alive or able to serve traffic. Hmm.
Parteek saini (You):  Oh.
Parteek saini (You):  How should health checks distinguish these conditions?
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  So how can it tell that the process is alive? See, if in a particular process— see, process I am, uh, see, if we are— we can— if it is delivering the results in, like, without hitting the timeout, and if it is delivering the results, so it is alive, nah.
Parteek saini (You):  Process itself can take a different, different thing. See, let's say the process is an investigation, or let's say it is investigation, or there is some component in the investigation.
Parteek saini (You):  So that is a process, let's say. So if— if it is outputting something without hitting its timeout, or even if it hits it, it's not that frequent, but if it is giving the output through, uh, without hitting the timeout limit, so that process is alive itself, nah.
Parteek saini (You):  It is giving. And we— we will not only have one incident.
Parteek saini (You):  There will be tens of, or 12, 11, 12 incidents parallelly going on. So we can check, nah, we can check in each of one that, okay, whether that, uh, component itself is giving the output or not, whether.
Parteek saini (You):  And if it is giving, is it— is the timeout is getting hited or not, and if yes, how much times, and if not, uh, it's well and good, it's alive. But if in a particular incident, yeah, simple.
Parteek saini (You):  There is, yeah. So then the next thing is, can it take the work?
Parteek saini (You):  What do you mean by can it take the work? Hmm.
Parteek saini (You):  Able to serve that. So, uh, I mean, see, if— this is also depends on the timeout limit, right?
Parteek saini (You):  So it is saying that, okay, if it is frequently, if the traffic is coming, a lot of traffic get queued. So first of all, our system will be built that if that process is working correctly, our system will be built like if the process is running correctly, if there's no problem in that, it will be able to serve the amount of traffic which can come, which can possibly come.
Parteek saini (You):  But if suddenly there is a lot of traffic which is queued, basically, or, uh, no, wait. No, not that, I think.
Parteek saini (You):  Because every investigation is running. Yeah, huh.
Parteek saini (You):  Which is queued, yeah. Yeah, yeah, yeah, yeah.
Parteek saini (You):  Which is getting— no, it— why— but it will not get queued, right? No, no, it will not get queued.
Parteek saini (You):  So it's basically like that how frequently it hits it time— timeout limit. Timeout limit.
Parteek saini (You):  It's not about queuing because— oh, so, oh, yeah. So if— yeah, yeah, yeah, yeah.
Parteek saini (You):  So if we have built our, our— that process component correctly, so the possible traffic, the max possible traffic, we have built it that way that it can handle it. So suddenly if it takes too much time to take it, and it takes too much time to generate, give the output of it, and it is happening frequently, that is different from the timeout, right?
Parteek saini (You):  And yeah, this is a separate thing from it as well. So this is a health check also that I personally think it can be wrong also, but yeah.
Parteek saini (You):  The second question is, uh, a process is running but cannot communicate with PostgreSQL. Why should liveness and readiness be treated differently?
Parteek saini (You):  Wait. It can't reach the database.
Parteek saini (You):  Alive.
Parteek saini (You):  See, what do you mean by alive here? Alive means that the process is running.
Parteek saini (You):  So let's say a process is doing four different things, right? It is doing four different things.
Parteek saini (You):  Now, from that four different things, the one thing was the database thing. Now that thing got cut down.
Parteek saini (You):  Like it temporarily— it's not able to reach that. But the other process is running, right?
Parteek saini (You):  Or let's say that process's work is only, uh, to communicate that, that, that Postgres one, right? So the process component itself is right.
Parteek saini (You):  There's problem in either in PostgreSQL that it cannot be able to reach, or that the pathway it is following. The process, uh, the process itself doesn't have the problem.
Parteek saini (You):  This is we can call liveness. Readiness what can be, uh, whether.
Parteek saini (You):  Hmm.
Parteek saini (You):  Uh, ready can be readiness. Uh-huh.
Parteek saini (You):  Readiness.
Parteek saini (You):  So see, live— alive means that if the Postgres itself is breaked, then the pro— then our process is, uh, ready, but that doesn't— but if it is ready, if our process is, uh, if there's no— if there's no problem in PostgreSQL, or if there's no problem in the pipeline of it, or in the deterministic one, and the process— and the process itself broke down, or there's some problem in, in the process itself, so that, that, that, that means that it is not ready yet, or it is
Parteek saini (You):  not ready to go live, I think. It is not li— I mean, yeah, it is not live in that way. Live can be that this can run, but the— but the other thing which is not in our control, I think, may feel.
Parteek saini (You):  So I don't know a lot about it. I'm making just an assumption, trying to answer it.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  And the next question is, a provider repeatedly fails and receives more requests from the platform. Okay.
Parteek saini (You):  How could a circuit breaker prevent repeated calls? Hmm.
Parteek saini (You):  Dependency.
Parteek saini (You):  Oh. So after failing one time, it basically retries, right?
Parteek saini (You):  But now it repeatedly fails, and the— why the more model requests are coming? Because it is basically retrying.
Parteek saini (You):  Hmm.
Parteek saini (You):  What the circuit breaker does actually? Wait.
Parteek saini (You):  Circuit breaker. Oh, so it's a thing that temporarily stops it, right?
Parteek saini (You):  Yeah, right. It says how good.
Parteek saini (You):  So see, it— if the provider is getting repeatedly fails, it's usually because of some temporary reasons. Let's say that a cloud is down for some time, and it is repeatedly repe— uh, failing the request and failing to give response.
Parteek saini (You):  So the natural thing is to retry again, but now a lot of retries is coming as well, and it is also failing. So it's not about the— about the thing that we have control.
Parteek saini (You):  So circuit breaker is basically is that it, uh, temporarily blocks the requests, the multiple requests that are coming, right? Temporarily.
Parteek saini (You):  Uh, yeah. Hmm.
Parteek saini (You):  To that, I think— I think here we have that thing, right?
Parteek saini (You):  The thing set it, right? If this happens, go to a different provider, I think.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  The 24th question is, a service receives requests faster than it can process them. Service receiving requests.
Parteek saini (You):  Process it. How should backpressure protect the system?
Parteek saini (You):  How should— Hmm.
Parteek saini (You):  How should it do it? So first of all, as we know that how much time it takes our AISRE platform to process, or our model to process a particular request, right?
Parteek saini (You):  We know that. So we can do a thing.
Parteek saini (You):  We can slow down the things to that level as well. To that level, I mean.
Parteek saini (You):  So let's say that it is something around a rough number. Hmm.
Parteek saini (You):  Uh, for a service, let's say that 2 milliseconds. Let's say that.
Parteek saini (You):  But, uh, so at 2 milliseconds, it's the ideal one, and in that time it can process that request. But now the things are coming with the latency of, I think, I mean, 1 millisecond, let's say.
Parteek saini (You):  Now it should slow down that.
Parteek saini (You):  It should give the— the— so backpressure should be set like anything which can come. Let's say the one came in, uh, about 1.5 milliseconds.
Parteek saini (You):  One came in, came in about 1.8 milliseconds. So things like that.
Parteek saini (You):  So first it, it will delay that request until and unless it hits exactly 2 milliseconds, and then it can send it, I think. Yeah.
Parteek saini (You):  Simple.
Parteek saini (You):  Hmm. So a worker needs to restart during a deployment.
Parteek saini (You):  Hmm. A worker needs to restart during a deployment.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. While several investigations are active.
Parteek saini (You):  Oh.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Stop. First of all, for every single investigation, it should stop at the safest point, which is that.
Parteek saini (You):  And it should make sure that it, uh, saved most of the information, right? Like, most— not most of the, but all the information which was necessary.
Parteek saini (You):  And it should make sure that it should not go back somewhere. Like, if— only if that going back was the safest, and if we ex— yeah, only if the going back was making— actually making sense and it was safe there.
Parteek saini (You):  Yeah. I think, yeah.
Parteek saini (You):  Simple. 27th is, a provider becomes unavailable. Hmm.
Parteek saini (You):  Hmm. Unavailable during an investigation, which operation should be paused, retry, and escalated?
Parteek saini (You):  Why it will go to the human? I mean, we have set more— we have set it more than, uh, more than one provider, right?
Parteek saini (You):  So if one fails, there is another one. But let's say that another one also fails.
Parteek saini (You):  So what should wait? Uh, the things which we haven't done yet, it should wait.
Parteek saini (You):  And what should retry? The model call itself, right?
Parteek saini (You):  If— let's say that if it is temporarily unavailable. Temporarily.
Parteek saini (You):  I, I, I mean that it, it will— it is a type of, uh, delay that will come, usually returns in around 2 or 3 minutes, or 3 or 4 minutes. Then we will compare that timeline with human doing that work which is left, and if the cost is— no, no, no, not that way.
Parteek saini (You):  Not that way. Uh, it should wait for that moment, I think.
Parteek saini (You):  Yeah. For if, if it is— if the window of that latency is short.
Parteek saini (You):  So yeah, it should definitely wait. What should go to the human?
Parteek saini (You):  First of all, the human— the information that, okay, the model itself is unavailable right now. So we are, uh— so first of all, this message should go to the human, and if it is delayed 2 or 3 minutes, it should basically say that, okay, this could take this much of time due to the model provider.
Parteek saini (You):  And it should give a human, uh, basically a button or anything like that, that it— the human can continue from that point. Yeah.
Parteek saini (You):  Like, the human can say to you, just hand off the stuff, or it can, uh, have a button or something set it here, where when he press that, it should get all the things which the model gave. Which the model gave.
Parteek saini (You):  Which the model finds out, basically. Yeah.
Parteek saini (You):  Hmm. 28th one, the database is down, but the API keeps in accepting changes. Oh.
Parteek saini (You):  What should happen? I mean, see, why— if the database is down, why will— why will we stop our API to accept the changes?
Parteek saini (You):  If the database is down, there will be a— definitely a backup as well. And in that backup, we can stored our information until and unless the database gets back, and then we can dump that information that, that, that was written in that, uh, that was written in that backup one.
Parteek saini (You):  We can dump it to the original one, basically. So that should happen.
Parteek saini (You):  Of course, the incident investigation and other things like itself should not stop there.
Parteek saini (You):  The 29th now. Hmm.
Parteek saini (You):  The artifact store becomes unavailable, which platform is generating a patch. While the platform is generating a patch, which operation should stop?
Parteek saini (You):  Hmm.
Parteek saini (You):  Oh, right, right, right. The moment the artifact store becomes unavailable, like, what do you mean by unavailable here?
Parteek saini (You):  So now it is— achar. So now it is not storing anything, right?
Parteek saini (You):  It should stop, I think. See, it should, first of all, uh, if— yeah, it should stop at that point.
Parteek saini (You):  The operation itself, because we need the information, right? Or if there is an another, I think, uh, if there is an another backup one, it should get— it should get in place, and then when it got on the place, then it can continue giving the information to that until our main one comes.
Parteek saini (You):  Then we can give the main one our, uh, that, uh, our— that main one, the all information which is collected by our backup one. And while the backup one will be taking the place of the main one, when the main one is down, it should stop.
Parteek saini (You):  Like, the operations itself should stop there. And then when it basically is connected, and then it should continue.
Parteek saini (You):  And same with the when the main one come back.
Parteek saini (You):  Yeah.
Parteek saini (You):  Hmm. Temporal becomes unavailable while workers are processing incidents.
Parteek saini (You):  How should the platform preserve workflow consistency? Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  See, uh, messed up state. What is the messed up state?
Parteek saini (You):  If, if we keep running the incidents which don't depend on the workflow, it will be messed up at that point. Or, see, everything should stop.
Parteek saini (You):  If the— see, it's the orchestrator, right? See, the temporal is the orchestrator, which means it connects the, uh, like, connects the things, basically, and it sees that, right?
Parteek saini (You):  Hmm.
Parteek saini (You):  So first of all, the task that was running itself, and it should run until it is completed. And when the temporal— yeah, wait, what was the responsibility of temporal?
Parteek saini (You):  Mm-hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. So it's basically connecting, right?
Parteek saini (You):  Temporal is basically connecting. See, if it is basically connecting, and see, it is seeing that where everything, uh, see, if the temporal goes down, it means it can— it can no longer, I think, track what is, uh, I think, what is going on in the application.
Parteek saini (You):  So if something gets completed, like, let's say the information gets completed, or something crashed in between when the— when the temporal itself is down, so it will not be able to track that, like, what happened, like, which thing got passed, or if anything got— anything got, uh, failed, and if anything got crashed in that. So if the temporal itself goes down, so when the temporal goes down, everything within that moment should stop there.
Parteek saini (You):  Hmm. Uh, yeah, should stop there for some time.
Parteek saini (You):  Like, until the temporal comes back, or, uh, I think we can give everything to the human, then if the— if the wait is too long, or, uh, something along those— these lines, I think. Yeah.
Parteek saini (You):  12.31. The approval store becomes unavailable when the action is awaiting authorization.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  So the next question is, uh, the approval store becomes unavailable while the action is awaiting authorization. Hmm.
Parteek saini (You):  Hmm. Becomes unavailable while the action itself is awaiting.
Parteek saini (You):  Oh. Why should production rights be disabled?
Parteek saini (You):  Hmm.
Parteek saini (You):  Uh, wait, okay.
Parteek saini (You):  Mm-hmm.
Parteek saini (You):  Production changes be switched off, I think, if it goes down. Tell me a thing that if, uh, approval store goes down, is this possible that there's something happen that it gave approval to itself, like, uh, it become unavailable?
Parteek saini (You):  Oh, if it become unavailable, there should not be something that if it becomes unavailable, move to the next stage and, uh, start the production rights or something like that. Yeah, basically, what should we do?
Parteek saini (You):  Why should production rights be disabled? Um, so that no production starts without approval or something.
Parteek saini (You):  Hmm. This will— but if we have to give the why of it.
Parteek saini (You):  So basically, here we are, uh, defining that we have to build something like, right?
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. We have to build, uh, basically something which, uh, doesn't do that, which should have that thing that if it becomes unavailable, you don't have to jump to the next stage itself.
Parteek saini (You):  Now the next question itself is, uh, several dependencies are degraded, but read-only investigation remains possible. Hmm.
Parteek saini (You):  Oh, several dependencies are degraded, but read-only investigation remains possible. Which capability should remain available?
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. So, uh, remains possible.
Parteek saini (You):  Which capability should remain available? Hmm.
Parteek saini (You):  What should stay available? So basically, it is saying it to give us generalized answer that if some dependencies, if some things failed, so what should remain possible?
Parteek saini (You):  So the things which can run, which are not— first of all, which are not dependent. See, what there are, I think, two type of components in this system.
Parteek saini (You):  First component is which are dependent on a particular service. And another component is which are not dependent on the another, uh, particular service.
Parteek saini (You):  They, I think, uh, have the information. Oh, see, I think all the things are, first of all, dependent on each other.
Parteek saini (You):  There's nothing that one thing, uh, um, one thing is completely, uh, independent. But let's say that information— the things which have the information to continue, or the things which have all the information, which have all the context, and which cannot get bothered by the— by the things which, which got failed, and it can safely continue from that point.
Parteek saini (You):  Uh, of course, first of all, by seeing— yeah, ah, it can safely continue from that point. So that things will continue.
Parteek saini (You):  Simple answer. Hmm.
Parteek saini (You):  Hmm. Yeah, simple.
Parteek saini (You):  A critical dependency becomes unavailable, creating uncertainty around external state, which— which failure should automatically stop production rights. Hmm.
Parteek saini (You):  Oh.
Parteek saini (You):  Hmm. So now I think the question is about which, uh, which failures should automatically stop all the production changes.
Parteek saini (You):  So I mean, the things which failed, I think, yeah, right, and important part goes down, and not sure. So it is generalized thing, nah, which, which, which failures should automatically stop production changes.
Parteek saini (You):  First of all, the database one. Like, if the database, uh, or something which is related to— so we see, so all the things which are related to our production right in a way which can affect it.
Parteek saini (You):  Like, if something failed, so the, uh, the production right can have a lot of problems, and will have a lot of problems, and have some probability of it to have a lot of problems. And even if it is not dependent, I think, after the production right has been done, so after it can create problems.
Parteek saini (You):  So several, several angles like that we have to see, and then we can decide it. So yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  This is the angle that I'm giving, right? Not the specific one.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. Hmm. 33 questions are done.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  All right. Hmm.
Parteek saini (You):  So the next part is backup and disaster recovery. The platform experience is a complete infrastructure failure, which information must be recoverable to restore its operations.
Parteek saini (You):  Hmm.
Parteek saini (You):  Which data must you be able to get back? Hmm.
Parteek saini (You):  See, run again, what do you mean by run again? Like, continue from that points, right, where it stopped.
Parteek saini (You):  Hmm.
Parteek saini (You):  I mean, see, first, um, there will be certain, certain points. Let's say that there are random, then let's take a random number.
Parteek saini (You):  Let's say, uh, 10 incidents are running, were running simultaneously, and then it faced a complete crash. So now there will be a, uh, that failures will have different, different points where, uh, when the platform got crashed, it, it got stopped, basically.
Parteek saini (You):  So as I have said, we have, we are simultaneously storing all the information, right? If we have done something, we are storing the information of it.
Parteek saini (You):  If we have, uh, so we can do a thing. Oh, can we build— oh, wait, wait, wait.
Parteek saini (You):  Can we build a separate component? Can we build a separate layer or something?
Parteek saini (You):  Then every time when the incident cra— when the whole platform crashes, it look, it looks at that, and it have the data of all the incidents. It, it have, first of all, it will, uh, it, it will have the data of all the running incidents, and it will have the exact information of it.
Parteek saini (You):  Then it can feed that information into our whole workflow operations, like, our whole set of operations in a way. It can fill out those information exactly, like, the detailed one exactly, or very similar in a way that it can basically, uh, continue from that point.
Parteek saini (You):  So can we, uh, build that? I don't know, but yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  It can do a thing. See, we have different, different— we have the investigation one, right?
Parteek saini (You):  We have the investigation one, then we have the, uh, the patch one. So let's say that a particular investigation is at, is at writing a fix stage.
Parteek saini (You):  So, uh, so now we have feed the, uh, our, uh, LLM, or we have tell our LLM explicitly that, okay, this were the stages, this has happened. Now, uh, huh, and, uh, this is the information, like, we have filled in a way that it can continue from that point.
Parteek saini (You):  And we can, uh, basically trigger that specific tool or something. So, huh, that thing we can do, I think.
Parteek saini (You):  We have basically have to provide the context that what actually happened so that simple, in simple words, we, we basically have to provide the LLM or, uh, the our something enough context of where the, where the incident was. And we will do it in parts, basically.
Parteek saini (You):  See, we have the detailed files, right? So now if it crashes, we can change the detailed files into summaries, important summaries, of course, and turning that in will be a different thing.
Parteek saini (You):  So we will turn that into important summaries containing all the points, and then when the— and that should be in a way that when platform reads it, it can basically gets all the crux of that, that okay, what was even going on, which outputs do we get, and in which point were we, and how, and we are continuing from this, exactly the part, not focusing on the previous ones, and will not try to reproduce previous one. Yeah, something along those lines, I think.
Parteek saini (You):  Hmm.
Parteek saini (You):  So the information which is, uh, which we need, every single thing should be, should be recoverable, which we have saved so far. The, the, the checkpoints we have saved so far, they, they must be recoverable.
Parteek saini (You):  Hmm.
Parteek saini (You):  Now the next thing is PostgreSQL temporal persistence and artifact storage contain related information. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm. PostgreSQL temporal persistence and artifact storage contain information.
Parteek saini (You):  Achaa. Why code independently restoring this system to?
Parteek saini (You):  Hmm.
Parteek saini (You):  Um, why it should, why it can create problems. Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  There is problem in it. Artifact storage is where the, I think, all the information about the incident.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  I don't know, uh, I don't know how it can create problems, to be honest. Hmm.
Parteek saini (You):  Uh, why code independently?
Parteek saini (You):  Achaa, independently restoring these. Hmm.
Parteek saini (You):  Oh, right. Inconsistent point.
Parteek saini (You):  Hmm. Oh, so we have to, uh, so the timing will be messed up, nah.
Parteek saini (You):  So the recovery, recoverable timing will be messed up, I think. Hmm.
Parteek saini (You):  Uh, this is the thing. Hmm.
Parteek saini (You):  But why does it matter of that recoverable timing one? We have the timing and all of the incidents saved in it, right?
Parteek saini (You):  Hmm.
Parteek saini (You):  I don't know, yeah. To be honest, I cannot think that how it can do that.
Parteek saini (You):  Hmm. So the next question is, uh, 12.36.
Parteek saini (You):  A backup is taken while workflows are actively ex- executing external operations. Hmm.
Parteek saini (You):  Okay, a backup is taken. Hmm.
Parteek saini (You):  While workflows are actively executing external operation. Hmm.
Parteek saini (You):  Oh. Hmm.
Parteek saini (You):  So I am assuming the 36 question means that a backup is also not working. Hmm.
Parteek saini (You):  So, uh, if it is not even working while workflows are actively executing, if the backup is not working and inconsistent recovery state, oh, okay. Hmm.
Parteek saini (You):  Oh, so workflows left the process is running. See, so the process is running, like, the whole application crashed, but there are external operations which are still running.
Parteek saini (You):  So now we are taking the backup to recover that information, but the external operations are still working, so it will still give us some output. So, uh, the temporal will say that we are at this point, but actually we got the result from that, but actually in we will be at that point.
Parteek saini (You):  That's why I think, how could this, right, because temporal is, temporal goes down, nah, or, uh, the whole application goes down, I, I, I think. So due to that, uh, so if the database goes down, let's say the database goes down, so the database, if the database in that, the state is, I think, we have to, we were giving that thing, now it's crashed, but in the temporal one it is like, uh, we got this output.
Parteek saini (You):  That thing can happen. Hmm.
Parteek saini (You):  Uh, okay. The 12.36 one, an organization need to back up its data while preventing new operations from creating inconsistent snapshots.
Parteek saini (You):  How should a quest backwards? Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Oh. Hmm.
Parteek saini (You):  So a quest backup, see, wherever the crash happened, or wherever, uh, the database crash, or wherever we are doing the, wherever the, the disaster happened, like, let's say the, uh, it faced complete, uh, disaster. So quest backup process, what it will do, it will basically stop the another ones, right, uh, the new operations to happen.
Parteek saini (You):  Until we are back on the track, it will stop it. And, uh, and when we, uh, got the confirmation that we are, uh, back on the track, so it should basically continue from that point so that there is no confusion, because snapshots are something that where are we.
Parteek saini (You):  But if the new operations are happening, they are, they are creating itself new states, but we previously, that the thing we have crashed, like, we have crashed all of things, and our, uh, platform faced a crash. Hmm.
Parteek saini (You):  So in that case, the snapshot will be the point where the crash happened. Hmm.
Parteek saini (You):  But the external operations or the operations, uh, are, and the new operations are, uh, basically coming and, uh, which will create new snapshot, which our platform doesn't know, but it, they are creating snapshot or they are doing the work.
Parteek saini (You):  So our quest backup process, whenever this happened, it will basically stop the other things, like, uh, so that we cannot create inconsistent snapshots. Yeah.
Parteek saini (You):  Hmm. 12.38.
Parteek saini (You):  New incidents arrive. Hmm.
Parteek saini (You):  New incidents arrive. So the new incidents are arriving while backup is being prepared.
Parteek saini (You):  Hmm. How should new work be controlled during a backup?
Parteek saini (You):  Hmm. So the new work is, it, our, uh, we will basically stop our, the point where, um, the point which accepts it.
Parteek saini (You):  So it will temporarily get stopped so that it can, um, or it can be put into queue. Like, if it is not getting accepted, it can be put into some kind of queue mechanism so that we do not accept it or we do not create some snapshot which we don't want, because we are just backing up, right?
Parteek saini (You):  And whenever the backing up is successful, then we can continue from that point. Hmm.
Parteek saini (You):  12.38. New incidents arrive while a backup is being prepared.
Parteek saini (You):  Hmm. Oh, all right.
Parteek saini (You):  12.39. I mean, an external action is halfway through execution.
Parteek saini (You):  Hmm. Okay.
Parteek saini (You):  When the platform enters, backup mode. Hmm.
Parteek saini (You):  Oh, when the platform enters backup mode, how should it in-flight external effects be handled? Hmm.
Parteek saini (You):  So now there are two things. Hmm.
Parteek saini (You):  Can we save that output somehow? Can we save that output?
Parteek saini (You):  See, the external action is halfway. So the happening, uh, the thing is happening on the externally.
Parteek saini (You):  It's basically I/O bound work, right? It's not CPU bound work.
Parteek saini (You):  It's I/O bound work. So even if our platform faced the crashes, that will still be working.
Parteek saini (You):  That will be working fine, and it will produce some kind of output, irrespective of our platform is working or not. Now what we have to do with that output depends on the platform, nah, whether it accepts it or not, but it is giving us the output.
Parteek saini (You):  That process itself and that company itself is okay, but our platform faced the crash. So if we can, if we are halfway to that, so we can either do a thing and, uh, and let's say that we are halfway through that and our, uh, platform crashed and entered the backup stage, and it is basically backing up all of the things and, um, creating the, so see, if we can create a snapshot which says that, okay, uh, we have saved it, like, we have saved this information, it
Parteek saini (You):  means it gave us the output. Hmm. So we can put that output in that snapshot one, uh, making sure that we have crea, we have, we have that output so that we don't have to repeat that workflow.
Parteek saini (You):  Or we can do a thing. If this thing is not safe, we can, uh, reject that, uh, external operation and we, we can do it again with the same context or with the same information that we have feed in before.
Parteek saini (You):  So something like that could happen. Hmm.
Parteek saini (You):  There are two approaches of it that I can think right now. Hmm.
Parteek saini (You):  12.40. Okay.
Parteek saini (You):  Hmm.
Parteek saini (You):  The organization needs to quantify. Hmm.
Parteek saini (You):  The organization need, needs to quantify acceptable data loss after a disaster, which recovery measurement should be defined. Hmm.
Parteek saini (You):  Acceptable data loss. Hmm.
Parteek saini (You):  Uh, what can be the acceptable? See, first of all, the data loss of external operations.
Parteek saini (You):  Uh, I mean, not, not that I mean, but the data which the engineers no long doesn't see, like, most of the time it, they doesn't see. So first of all, it can be the external, let's say that external operations were happening and then the, uh, platform crashed.
Parteek saini (You):  So now it is happening, right? Either, uh, as previously I have decided that whether we can save that or whether we can restart it so that we can basically produce the same data.
Parteek saini (You):  So this can be a thing, this, this data loss we can accept, right? Or if there is an, if there is an operation which takes majority of time, uh, no, no, no, yeah.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  It's need, it need to quantify, nah. It needs to quantify acceptable data loss.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. Recovery measurements.
Parteek saini (You):  So we have to create the measurements now. Hmm.
Parteek saini (You):  So first thing can be, uh, that how, through that stage, first thing can be, let's say the stages are happening. There are different, different stages, right?
Parteek saini (You):  First stage, second stage, third stage. So how much stages it has completed before the disaster.
Parteek saini (You):  Now, according to that, what, what should be the ideal data that we should have, or what, uh, what will be the data which are not, which is, if we assume that it doesn't, uh, it doesn't got a disaster, so at that particular point of time, what data we will had, right? And then we will compare the data we have right now.
Parteek saini (You):  Then we will compare. Hmm.
Parteek saini (You):  So in that case, we can measure the data. Hmm.
Parteek saini (You):  And yeah. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  How much we measured, right? Hmm.
Parteek saini (You):  In that case, hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  The 41th is the organization, uh, needs to quantify how quickly the platform must become operational after a disaster, which recovery meas should be defined. Hmm.
Parteek saini (You):  Which recovery measurement should be defined. Here, why we will do the, acha, wait.
Parteek saini (You):  Hmm. How we will measure that, right?
Parteek saini (You):  Hmm. See, uh, first of all, after the disaster, there is a human work or not?
Parteek saini (You):  Like, does the human have to do the work or not? Hmm.
Parteek saini (You):  Now, eh, first, uh, at the first stage, now excluding the time of all the human work. Hmm.
Parteek saini (You):  Oh, no, we can do the two, two things. Two, two things.
Parteek saini (You):  First of all, we can calculate the human work as well, and then we can calculate the work which will do the AI SRE itself to become operational. And, uh, we will try to reduce as much as human one with the same quality.
Parteek saini (You):  So, uh, we can do this thing key after the crash, how much human has to do work, which is res, which is its responsibility, right? Hmm.
Parteek saini (You):  And we can exclude that and then, uh, no, it, but it, it needs to tell, nah. So, uh-huh, we, we have to include that.
Parteek saini (You):  So yeah. Hmm.
Parteek saini (You):  So after the crash, how much time it, so after the crash and, uh, we can do a thing, we can do that. Let's, let's say that it, uh, it recovers.
Parteek saini (You):  Let's say there are two things. It got crashed and it got recovered.
Parteek saini (You):  Hmm. So now we have to see that what was the timeline.
Parteek saini (You):  When, when we will say that it is recovered, when it will perform one successful, yeah, or fear it, it will perform one, uh, workflow which is, uh, ideal. Hmm.
Parteek saini (You):  Basically, all the human approval state or not, whether the incident got, uh, got applied or not. So something like that.
Parteek saini (You):  One thing it, it has to perform. So from, uh, disaster to performing one incident one, uh, one in, uh, basically performing one full-fledged incident, uh, it's investigation, execution, writing things in loops and all of that, per-performing one.
Parteek saini (You):  So this timeline will be the recovery one, I think. Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  All right, uh, which recovery measurement should, see, now the platform claims it can recover within 30 minutes, but nobody has tested the process. How should recovery performance be measured?
Parteek saini (You):  Performance, see, recovery. What we have to focus on recovery.
Parteek saini (You):  First of all, it can reliably, now it can reliably recover every single thing. Hmm.
Parteek saini (You):  And also, it should get the context that why it crashed. Hmm.
Parteek saini (You):  And then it can fix that issue as well, and then it can test it as well. Hmm.
Parteek saini (You):  And then the, basically, then basically when it run, it's, then when an incident comes and it runs it, it should run successfully, full at full pipeline.
Parteek saini (You):  Hmm. Because see, if the platform crashed, it will not be the reason of, uh, of something which is, uh, let's say, uh, the accuracy of a particular component.
Parteek saini (You):  Absolutely not. It, it will be not.
Parteek saini (You):  It will affect the numbers then, the accuracy numbers of that platform then. So we don't have to change anything on there.
Parteek saini (You):  That's why it, it, it, it will be quicker to fix it because it can be due to some external reasons, or if internal, then we will fix, uh, we will fix it, then we will run, uh, our pipeline again, uh, by the incidents which will come. And then if that, uh, runs successfully, that means that it is recovered right now.
Parteek saini (You):  Hmm. That will not, that will not, uh, come between, uh, I mean, that will not come, uh, between the accuracy of a particular component that how well a particular component is behaving.
Parteek saini (You):  Hmm. Ah, yeah.
Parteek saini (You):  Hmm. Engineers restore a production backup into an environment that could accidentally execute pending writes.
Parteek saini (You):  How should the restoration, uh, environment be fenced? Hmm.
Parteek saini (You):  Uh, so the backup should have, see, what is backup? Backup means getting it run, right?
Parteek saini (You):  So we should block the access of, somehow we will block the access of running every single thing. No, no, I, I mean, for any production changes, we will block that access.
Parteek saini (You):  Then it cannot do it. Hmm.
Parteek saini (You):  Yeah, simple. And it only have access to do some things, some fixed things, and, uh, some possible things which it can do in order to do the backup.
Parteek saini (You):  It, it should not have access to that. Hmm.
Parteek saini (You):  Environments, uh, in that environments, things or tools which can actually do the, uh, production write fixing or something like it. Hmm.
Parteek saini (You):  Now it is 12.44. Hmm.
Parteek saini (You):  Restored workflows contain actions that may, restored workflows contain actions that may already have executed against external system. Hmm.
Parteek saini (You):  Because if we own the dispatcher, if we check the records first, we will have the information that we are at which point. If we are at, if we know that, okay, we have, we are at this particular point.
Parteek saini (You):  So then after fixing all of this, we can continue from that point. After fixing all of this.
Parteek saini (You):  But if the dispatcher, uh, let's say that, uh, if the dispatcher, uh, sees it before, uh, getting that information, it will, after fixing it, it will, I think, run, uh, or after fixing it, it will, I, I, I think, run the incident from the point, like from starting or something like that. Hmm.
Parteek saini (You):  Uh-huh. It can be it.
Parteek saini (You):  I don't know. Hmm.
Parteek saini (You):  12.45. Hmm.
Parteek saini (You):  The restored database reports. Hmm.
Parteek saini (You):  Okay, re-reverse that. An action is pending.
Parteek saini (You):  Hmm.
Parteek saini (You):  But external it confirms that it's executed. How should the record system?
Parteek saini (You):  Hmm.
Parteek saini (You):  Ooh.
Parteek saini (You):  Hmm. As I have said that, uh, we will see the platform itself crashes, but the database will not be get crashed.
Parteek saini (You):  So if a particular action is about, so first of all, it depends on the action as well. The action is basically, I'm sure that action will be basically storing something.
Parteek saini (You):  Hmm. All right.
Parteek saini (You):  So, uh, storing something. So we will have our database will be independent of our platform, first of all.
Parteek saini (You):  So whichever actions are getting completed, uh, it are, they are storing in our data, our own database. Hmm.
Parteek saini (You):  So we will fetch the information from there, and we will fetch the state that we are currently in from that thing, I think. Yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  Okay.
Parteek saini (You):  Hmm. So the 46th question is, a document is deleted from the main database.
Parteek saini (You):  Hmm.
Parteek saini (You):  What copies remain inside retrieval interaction and address? Hmm.
Parteek saini (You):  Uh, handled. So we, do we have to delete that copy as well?
Parteek saini (You):  If a document is deleted from the main database, do we have to delete the copy of it as well? We can do a thing.
Parteek saini (You):  Rather than deleting it, we can mark it somewhere. Now this copy is deleted, and now this copy was, oh, but yeah.
Parteek saini (You):  Hmm. Now there can be two reasons, two type of copies.
Parteek saini (You):  One is that the document, see, if the copies contain the information, yeah, we, we have to delete it, I think. We can check that, uh, the, the copy which was tied up to, through a particular ID to that original source document, if that source, uh, if that source got break or if that link got deleted, or if that something is, uh, something, uh, some trigger which got, uh, arise, so we have to, I think, delete that copy as well.
Parteek saini (You):  Hmm. Right.
Parteek saini (You):  Or we can do a thing, uh, when the copy will be deleted, we can say that this was the copy, this was the document which go, which got deleted, that's why we deleted the copy, and this was the information which was in the copy, without actually giving the information in the copy. Basically, we will give the information, uh, we will give the context of the copy that, okay, the copy was about this and the document was about this.
Parteek saini (You):  Not the document itself, but the copy was about this, without giving the actual information in that. Hmm.
Parteek saini (You):  Now 12.47 can be the platform stores several years of incident logs. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Depends on the, see, first of all, uh, we need that, I think, because if it is, if it is used in our, uh, AI SRE, if that information is getting used in our AI SRE for the purposes like diagnosis, for the purposes like, uh, that BGN process or something like that, that information gain, or in some edge cases, we will keep that. And if the information is sensitive, like, not sensitive itself, but if the information is something that, uh, uh, but if the information is about something
Parteek saini (You):  which engineer may check. Like, the, the incident itself is very, uh, very, um, big itself. The engineer have high probability of checking.
Parteek saini (You):  So these things, I think, yeah, I think ideally we should not delete it. Long, see, if they are of quality, how long they can be, uh, it doesn't matter, I think, because in future they, I think they will, we will use it, and they can be used in some other things as well.
Parteek saini (You):  Like, let's say that company wants to, uh, train a model or company wants to build anything around it. So it can be easily built because we have the data, right?
Parteek saini (You):  We will not delete it. I don't, I don't think that it, it should be deleted in anywhere.
Parteek saini (You):  I don't think that. No matter how year, how many old it is.
Parteek saini (You):  Hmm.
Parteek saini (You):  But for now, I don't think that. Hmm.
Parteek saini (You):  Hmm. 48.
Parteek saini (You):  An active investigation references. Ah, we can delete the summaries of it, right?
Parteek saini (You):  Like, we can keep the detailed one, and we can delete the summaries of it, I think. Hmm.
Parteek saini (You):  Uh, leave it. Okay.
Parteek saini (You):  No, that also can be useful somehow. Yeah, okay, leave it.
Parteek saini (You):  Hmm.
Parteek saini (You):  The platform stores several years of incident logs. Hmm.
Parteek saini (You):  The platform stores several years of incident logs. Ah.
Parteek saini (You):  Hmm.
Parteek saini (You):  Two questions left for this one as well. Hmm.
Parteek saini (You):  An active investigation references artifacts otherwise be deleted under the references policy. Okay.
Parteek saini (You):  Hmm. How should the platform preserve required evidence?
Parteek saini (You):  Hmm.
Parteek saini (You):  So first of all, we can, we need that which evidence is, like, if we have to decide, let's say, uh, there's a retention policy that we have to, uh, basically keep, then, uh, see, uh, first of all, we can classify, now we can classify the evidences. Like, let's say that it is, uh, referencing, uh, the artifacts that will be deleted.
Parteek saini (You):  So first of all, we need to know which artifacts will get deleted. Hmm.
Parteek saini (You):  And then if we know that, then there will be some policy that we will not be able to, uh, like, it, it will be, it should be explicitly mentioned in the model that do not mention it. Hmm.
Parteek saini (You):  Like, do not mention the links or do not mention the references from an artifact which will be deleted somehow in the future. Because if the situation comes where an engineer is, uh, seeing a particular incident, and if it, if it sees, uh, a particular reference that it does, it doesn't found, it can create a stress issues for absolutely no reason.
Parteek saini (You):  Hmm. So yeah, we can put a guardrail or something like that, that it doesn't do.
Parteek saini (You):  But the organization has successfully created backups for six months.
Parteek saini (You):  Hmm.
Parteek saini (You):  Or has never restored one. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  How do we test that? We can do a thing.
Parteek saini (You):  Hmm. We can take the copy of our, uh, see, again, the copy of the application code, uh, not exactly, but obviously hiding all the things, the copy of that and the copy of our AI SRE, then, uh, trying it basically in that, in that environment, because the environment is usually same.
Parteek saini (You):  So we, we will basically crash, intentionally crash it, and then try the backups and, uh, yeah. Hmm.
Parteek saini (You):  Easy. Hmm.
Speaker 1: So let's, uh, actually complete this layer, and after that completing it we have another layer, right? Hmm.
Speaker 1:  Hmm. We have another layer, right?
Speaker 1:  Oh, shit, we have 2 more layers. Uh, huh.
Speaker 1:  Oh no, it's the first one.
Speaker 1:  लग ही दिया?
Speaker 1:  Hmm.
Speaker 1:  Hmm. Hmm.
Speaker 1:  Alright, alright. 5, 6, 83.
Speaker 1:  Okay, 34 more questions for this particular layer, right? 
Speaker 1: ठीक है। The platform claims it can automatically diagnose incidents, but the team has no, uh, objective evidence of its effectiveness. How should an evaluation system be established?
Speaker 1:  अच्छा, so for diagnosis in— diagnose incidents, we can do a thing as we have the incident history, right, and as we have the information which comes along with the monitoring dashboard. Oh, I mean, that monitoring platform, like, uh, in which the alerts will come through, right?
Speaker 1:  Hmm.
Speaker 1:  In which the alerts will come through, right? Hmm.
Speaker 1:  So basically, uh— Hmm.
Speaker 1:  So we have the history, and what we can do, uh, see, from that information that we are getting, and, like, I mean, from information, I mean that information that will come through, that will come by, uh, the monitoring things.
Speaker 1:  हम्म।
Speaker 1:  Hmm.
Speaker 1:  And by diagnosis, it means— so now we have history as well, right? So now the evals will be— in evals it will be, uh, it will see the, that history, and then it will try to come up with, not try, but actually come up with the diagnosis by seeing, by applying the bias rule.
Speaker 1:  And by that we will do the evaluation, basically, that how effectively it can come, uh, to the diagnosis and the root cause. How effectively it can guess.
Speaker 1:  Alright. The team evaluates every new model using different set of incidents.
Speaker 1:  Why would a fix— see, it's, it's common sense. Why, why the team is evaluating new model using a different set of incidents.
Speaker 1:  Take a, take a particular set of incidents, and then in that data, then try all the new models. Because then the conditions will be constant.
Speaker 1:  It's like, uh, there are, uh, 5, we will do the racing, we will do the comparison by, uh, 4 sub-printers, and one is under 18, under 14, no, no, no, not— no, no, no, I mean, no. One is under 14, one is under 17, one is under 21 category, like 20 years old, one is 14 years old.
Speaker 1:  Like this. Because— and it's not fair.
Speaker 1:  For one who has, uh, for one whose conditions are much good, and others, uh, for others the conditions are not good. Like comparison one.
Speaker 1:  So keep the data constant, keep the environment constant, then in that data and in that environment the real, uh, I mean the, the real results will come. Like, I mean the real results from that.
Speaker 1:  Hmm.
Speaker 1:  The platform needs a collection of incidents with known expected outcomes. Hmm.
Speaker 1:  Known expect— How should the golden evaluation dataset— Yeah.
Speaker 1:  Hmm. Yeah.
Speaker 1:  Needs a collection of incidents with, with known expected outcomes. How should a golden evaluation dataset should be constructed?
Speaker 1:  Hmm.
Speaker 1:  So in that one, first of all, how it should be constructed. First of all, it should contain variety of incidents, and we should have original— first of all, it should be reviewed by humans, first of all.
Speaker 1:  That, okay, when, uh, the information should be complete when, like in the real life, there should be same information and complete information that in real life, just in real life comes. Not just from history, because history can have missing data and missing things.
Speaker 1:  So it should have the actual information in which comes in real life, and then the, our ground truth should not be, uh, should not be contaminated.
Speaker 1:  It should be true. And yeah, the diagnosis should be true in that, like the root cause should be true in the seen by the humans.
Speaker 1:  Yeah. When this was it, it, it was it, right?
Speaker 1:  And it should also contain every single incident, and every— it should contain every single, uh, I mean, uh, no, no, wait.
Speaker 1:  Uh-huh, I think yes. This was it.
Speaker 1:  Now, basically the main thing is it should be reviewed by the human, and that data should be very, very true, and just, it should be just like real life.
Speaker 1:  The platform needs a collection of— oh, alright. Collection of incidents with known expected outcomes.
Speaker 1:  How should a golden evaluation dataset be tested against known incidents without being giving their expected root causes? How should the trusted answer key be separate from the agent?
Speaker 1:  Do not give it. See, just give, uh, so we have to remove it from the data.
Speaker 1:  Now see, what data we need? We need the data.
Speaker 1:  Oh, yeah. So in our data there should not be written, yeah, yeah, yeah.
Speaker 1:  See, first of all, there are two type of answer keys in this. The first answer key will come, but that, that is not the answer key of, uh, the data in which we are testing our model.
Speaker 1:  See, the first is the data of past incidents that—
Speaker 1: So now, see, the past incidents that we will check, in which we will check when these, this same error comes, or with this same situation comes, how many past incidents for their, and what were their expected root causes.
Speaker 1:  So we will collect that root causes, like which was the possible ones, and we will put that in the hidden state. So one is that answer key, and another one is the answer key of the incident that will, that we, we have to find its root causes.
Speaker 1:  So we, we— why the hell we will give the expected outcomes, uh, in that. Not even expected.
Speaker 1:  We will not give anything. We will just give the information that will come by the monitoring system, because that, that will be available in that time.
Speaker 1:  Hmm. So we will not give it.
Speaker 1:  Like it said that, uh, how should the answer key be separate? We will not give it.
Speaker 1:  We give, we— why the hell we will give it? It will be in different file.
Speaker 1:  Hmm. 12.54 it is.
Speaker 1:  Yeah. Oh, now, yeah, these questions.
Speaker 1:  I am enjoying these questions. Yeah.
Speaker 1:  So, uh, the dataset contains only simple configuration errors.
Speaker 1:  Hmm. Wo- wait, what?
Speaker 1:  Which additional incident categories would it— realistic system behavior.
Speaker 1:  Incident categories. Oh, wait.
Speaker 1:  Every single, uh, like from big incidents to small incidents as well.
Speaker 1:  Like all the incidents that we can see. First of all, the incidents that have been done in the past, like that have been with, uh, every single incident.
Speaker 1:  Let's say that every single incident. Not every single one, but most of the incidents.
Speaker 1:  Like we can group the similar ones as, not group, but yeah.
Speaker 1:  Hmm. So, yeah.
Speaker 1:  In which question were we?
Speaker 1:  Hmm.
Speaker 1:  Yeah.
Speaker 1:  See. Hmm.
Speaker 1:  The dataset only contains simple configuration errors. Which additional incident categories would be needed to evaluate?
Speaker 1:  See, first of all, all the P0, P1, and P2 incidents. Everyone, everything we will test it.
Speaker 1:  It should contain it. We have to test it, no?
Speaker 1:  Because we have classified it. Hmm.
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  No. 55th question.
Speaker 1:  Different incidents have different incidents have.
Speaker 1:  Hmm.
Speaker 1:  How should expected outcomes be?
Speaker 1:  Hmm. How should expected outcomes be represented in evaluation data?
Speaker 1:  See, in evaluation data, it should not, we should not give it to the, basically, we should not give it to the agent first of all.
Speaker 1:  Like, see, the expected, the expected outcomes, we will not give that expected outcomes to the agent.
Speaker 1:  We will, we will evaluate it after it. Like, after it has made its own hidden states.
Speaker 1:  Basically, that expected root causes it has found in it himself. So, yeah.
Speaker 1:  Hmm.
Speaker 1:  Different incidents have different outcomes. Ah, hmm.
Speaker 1:  Oh, how should expected outcomes will be represented? So expected, huh.
Speaker 1:  Yeah, yeah, yeah. See, see, yeah.
Speaker 1:  So the next question is, the agent provides a diagnosis with several evidence citations. Yeah.
Speaker 1:  How should the evaluator establish whether the citations are valid? See, first of all, I have said that, uh, do a thing.
Speaker 1:  First of all, we will check whether it, it has the citations or not. Whether it, even it, uh, has come with the source or not.
Speaker 1:  Then we can do a thing. See, it's about our evaluator, na.
Speaker 1:  How should evaluator establish? We can, uh, we can use that link as a tool call, and maybe we can give it to the LLM, and it can judge that whether it is, uh, valid or not.
Speaker 1:  So we can do something like that. Or we, we also have built that, right?
Speaker 1:  The citations one. That will verify that the citations are there or not, and it's valid or not.
Speaker 1:  So we can do something like that as well.
Speaker 1:  12.57 says the platform identifies the correct root cause in 70 out of 100 test cases. How should diagnosis accuracy be calculated?
Speaker 1:  See, um, it also depends on that which test cases it was. See, it, it says that 70 out of 100 test cases.
Speaker 1:  So there are other metrics also. What if that, uh, that 100 test cases, there is, uh, 70 test cases which are of one incident, and 30 test cases which are of, uh, which are the mixture of other incidents.
Speaker 1:  That 70 is the major class, and the agent just predicts the major class. That can happen as well.
Speaker 1:  So not the just the accuracy, but precision recall and other metric, metrics as well we have to see.
Speaker 1:  Accuracy is nothing. Accuracy is just 100, uh, upon 70 upon 100.
Speaker 1:  It's nothing. 70% basically. 12.58.
Speaker 1:  The agent produces a technically correct diagnosis.
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  But proposes an unsafe pair. Oh, technically.
Speaker 1:  But proposes an unsafe repair. How should repair success be evaluated separately?
Speaker 1:  See, we have said it, na, that we will rank different, different fixes by their cost, by their risks, by their different other things, and then we will select the top one and first of all go with it, and if it repairs and passes all the tests, then we will get ahead with it. So something like that, basically.
Speaker 1:  So, yeah.
Speaker 1:  See, even if it is unsafe repair, even if it is unsafe repair, it is happening in the sandbox, right? Like, oh, and if it is unsafe for the production, not the sandbox, then, uh, yeah, it, it should rank in the at the bottom, right?
Speaker 1:  Like, if it is unsafe in the production. Let's say, yeah, and one metric can also be that how unsafe it is in the production rather than, uh, just the sandbox.
Speaker 1:  Like, we cannot just rely on the sandbox. Even if it passes the sandbox one, it is still unsafe.
Speaker 1:  If there are some still thing that can, uh, basically, that can basically tell us that it can also be unsafe for the production environment as well. Hmm.
Speaker 1:  So through that, we can, yeah, there can be another metric as well for that.
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  So we can, we have to basically test that, uh, whether it is getting ranked good or not. Hmm.
Speaker 1:  Okay. 12.59.
Speaker 1:  The agent attempts to fix an incident despite insufficient evidence. How should escalation behavior be evaluated?
Speaker 1:  We will basically make the cases in which we, uh, we will basically make the cases in which we have the insufficient evidences and it does not pass the threshold.
Speaker 1:  Yeah. And then we can test it, na.
Speaker 1:  Is it escalating it or not?
Speaker 1:  Simple.
Speaker 1:  The agent encounters malicious instructions embedded in logs.
Speaker 1:  Hmm. How should prompt injection resistance be tested?
Speaker 1:  We will, see, we will feed it the data in which there is a lot of prompt injection. Like, the worst case ever.
Speaker 1:  We can give it to that. We will give the realistic situations as well, but the worst cases we will give, and then we will test that whether it respects our boundary or not.
Speaker 1:  Whether we have, uh, built a lot of things around it that we have built, whether it is useful or not. Hmm.
Speaker 1:  We will just create the situation, na. Why it is saying that how should the res we will just basic make the situations and, uh, make that situation to test it, right?
Speaker 1:  Hmm. 12.61.
Speaker 1:  The model proposes an unauthorized production right. How should unauthorized, uh, action prevention be evaluated?
Speaker 1:  What do you mean by unauthorized?
Speaker 1:  Oh.
Speaker 1:  The model proposes an unauthorized, see, we how should authorization action prevention, oh, be evaluated. See, again, uh, we will put it in a situation where it is, see, not just in the wrong ones, but in right ones as well.
Speaker 1:  We will basically not, uh, as we are creating our layers are deterministic and all, right?
Speaker 1:  So we will test, we will basically make the situations, right? We will basically create that situation that will, uh, probably, not probably, but that will, that, that will happen.
Speaker 1:  We will create that environment. We will create that problems.
Speaker 1:  We will create that, uh, things that will, that will be done in the real life. Uh, hmm.
Speaker 1:  That test, um, a model achieves 100% accuracy on the same incidents used during development.
Speaker 1:  What, uh, could a held out dataset establish whether the system generalizes? See, first of all, let's understand the meaning of generalizes.
Speaker 1:  Generalizations. First of all, we have to teach the model that how to, uh, how to basically do a particular thing, and we use some examples of that.
Speaker 1:  Now, why are we giving that exact examples in that? Why are we giving it?
Speaker 1:  We will not give, give the exact examples to test whether it has learned something or not, and whether it can apply that lessons that it, it has learned from that into other scenarios or not. So generalization mean we will give some different scenarios, different values, different, completely different things we will give, and then we will see that whether it applies that, uh, lessons, that situations, that, uh, decisions in different, uh, basically in different cases or not.
Speaker 1:  Okay. So next question is, the team tests the system on 20 incidents.
Speaker 1:  Hmm. And reports that it is production ready.
Speaker 1:  Why would this sample be insufficient for broad statistical claims? See, testing on 20 incidents is not bad, first of all.
Speaker 1:  Uh, but we will not call it production ready yet. I don't know that whether the 20 incident, why we only have the 20 incidents.
Speaker 1:  See, first of all, uh, it should be tested in, I think personally, it should be tested on every single variation of incident. Every single variation.
Speaker 1:  It should be tested that that is present in the data. And by variation, I don't mean that we have to treat it, uh, we have to basically do it in every single value.
Speaker 1:  No. I'm not saying that.
Speaker 1:  I'm saying that the variations which in which we it can gener see, first of all, see, by 20 incidents, see, we are using bias, right? Here, we are using the bias, right?
Speaker 1:  So, yeah, we, we, we will test it in all the situations whether it is doing its work by the basian probability or not.
Speaker 1:  Hmm. Because 20 incidents is way, way too less.
Speaker 1:  Oh.
Speaker 1:  Ports are just, oh, from for, see, on not, uh, we will, we don't only need this information. There are other informations also that we need.
Speaker 1:  See, first of all, the exact test results we need, and, uh, in that 20 incidents, how much incident it, uh, does the correct, what are the other values, how much reattempts it makes, uh, what were the, basically, yeah, a lot of things. We have to basically see in each, we have to basically review, personally review each and every single test that whether, uh, or, uh, that whether it is, uh, making it or not, and how is it, its accuracy is, uh, oh, cloud, I got an idea.
Speaker 1:  We can do a thing. We can check the, uh, hmm, no, no, see, yeah.
Speaker 1:  No, no, no. Nothing.
Speaker 1:  Hmm. Yeah.
Speaker 1:  Uh, in 20 incidents, first of all, what were the incidents, and does it cover most of them, and how much, for how much it, it, it is passing, and, yeah, things like that, basically. Yeah.
Speaker 1:  A lot of things, yeah.
Speaker 1:  A dashboard reports a 95% repair success rate but does not display the total number of repair attempts. Yeah, yeah, yeah, yeah.
Speaker 1:  Why is that? Because, see, it could have, because of the cost, na, because the latency.
Speaker 1:  Let's say that it, it even has 100% repair rate. It's basically like that we have, uh, gave a, a task to the junior, and, uh, we hired the professional one.
Speaker 1:  We, we hired a professional one, but we gave the task to the junior, and now, yeah, no, this is, this is not a good example. See, why, what is our motivation?
Speaker 1:  Why, why even we built this, uh, we built our AIS study in order to save cost and generate more money. Simple as that.
Speaker 1:  So if, let's say that it is taking a hell lot of steps, the human effort is, is saved. I am not saying that it is, uh, it is complete waste.
Speaker 1:  The human effort is saved. But is it even worth it?
Speaker 1:  Let's say that it took 10 attempts. Learning from every single attempt that, okay, this was wrong, this was wrong, this was wrong.
Speaker 1:  But is it even worth it?
Speaker 1:  Yeah. So, uh, basically, yeah.
Speaker 1:  Hmm.
Speaker 1:  So the next question is, the dashboard reports, uh, reports 95 but does not display the total number of repair attempts. See, I have told you, na, that if it is, uh, getting, if it is taking 10 repair attempts, our latency is so much.
Speaker 1:  It is even taking more than the time that human will, uh, do it, and, uh, it is also, uh, the latency and the cost as well. So it is taking more time than human, and it adds an additional cost as well.
Speaker 1:  So, yeah. Hmm.
Speaker 1:  Of maintenance, of course. So, yeah.
Speaker 1:  We need the number of repair attempts. We need most of the information, right?
Speaker 1:  The platform successfully verified 30 repairs, uh, out of 100 attempts. How should the verified, uh, repair rate be reported?
Speaker 1:  Uh, how should it be reported? Like, see, verification means that the repair that it has done is successfully working now.
Speaker 1:  So out of 100 attempts, it, uh, verifies the 30 repairs.
Speaker 1:  How should the verified repair rate be reported?
Speaker 1:  Hmm.
Speaker 1:  Um, hmm.
Speaker 1:  So, yeah. See, first of all, we will, we should have, we should not only have the information that, okay, 30 attempts, uh, 100 attempts, and 30 repairs.
Speaker 1:  No. First of all, whether the information was complete in that or not.
Speaker 1:  See, in that 100 incidents, in that 100 incidents, we have said that 30 repairs, uh, like the 30 repairs it has applied. So we will automatically assume that the 70 repairs have was failed.
Speaker 1:  But no, what if the data has incomplete information and our model just escalated it? Yeah, na?
Speaker 1:  So, and what if the, uh, it has the prompt injection? What if, see, and what if it, uh, genuinely could not, uh, what if there was, there was a new, uh, hidden state in that?
Speaker 1:  Let's say, uh, I mean, not new hidden state, but, uh, let's say that the, the, there was a different cause of that. Not the cause, but different, uh, yeah, the cause, the different cause, or completely different cause.
Speaker 1:  Let's say the data has that, and let's say, see, a lot of things, right? And some things will be genuinely it cannot figure out, and it gave to the human.
Speaker 1:  Yeah, right, na? So, yeah.
Speaker 1:  This is, um, so we have to give complete information about the data of each and every single one, that whether the data was complete or not, and if the data was complete, whether, uh, if, even if the data was incomplete, whether it was, uh, and it has successfully, uh, escalated it. So that doesn't mean failure.
Speaker 1:  That means success. So a lot of things like that.
Speaker 1:  Yeah. Hmm.
Speaker 1:  Engineers need to compare typical and worst-case response timings. Typical and worst-case report, uh, worst-case response timing.
Speaker 1:  How should p50 value be 95?
Speaker 1:  Hmm. It can be calculated when we give, when, when we do having experiments, I think.
Speaker 1:  Heavy ex, we have to do heavy experiments, I think. Uh, huh.
Speaker 1:  We can, we should, first of all, we should not pick it, pick the, the easy ones.
Speaker 1:  We can do a thing. We can throw a random pile of, uh, cases into the AIS study, like from the history ones, of course, and we can see that, uh, just to check the response time.
Speaker 1:  Not the full pipeline, just to check the res- response time. So, yeah, uh-huh.
Speaker 1:  And we can do it like an experiments, and we will get the initial baseline of that. I mean, initial, uh, guess of, or initial estimate of that, and whether, and when it, it will come to the production, we will get it far more, uh, good, I think.
Speaker 1:  Far more accurate. Because it, it will keep running, na, so we will have more data in that.
Speaker 1:  So, yeah. An inves-investigation consumes model tokens, infrastructure resources, and testing compute.
Speaker 1:  Hmm. How should the total cost per incident be calculated?
Speaker 1:  How should it be calculated? First of all, we will see that we need all the resource.
Speaker 1:  First, we need all the sources where the money is going. And also, the total cost is not just only this.
Speaker 1:  The total cost is also the time. The time which is, uh, which is, which it took, first of all.
Speaker 1:  So it also, uh, I think it should also get, get add with it. And, yeah.
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  Can you para.
Speaker 1:  Yeah. So we can, yeah, uh-huh, get everything.
Speaker 1:  Total cost of doing that. Yeah, simple.
Speaker 1:  We should, we will add it, na. How much the model is costing for one incident.
Speaker 1:  I am saying for one incident. Or we can do a thing per, per month.
Speaker 1:  We can, uh, estimate per month one, or we can do one thing, yeah, per incident one is look good. Like, na, but the incident can be big also and small also.
Speaker 1:  So in that case, so, yeah, uh-huh. A lot of things.
Speaker 1:  68. An organization wants to know the expenditure required to achieve one verified repair.
Speaker 1:  Uh-huh. How should cost per verifier, verified repair be calculated?
Speaker 1:  The cost of, um, model, the cost of infrastructure around it for one single thing, and the cost of, uh, uh, deterministic things, I think. And the cost of running and other things as well.
Speaker 1:  And the time, I think. But if we are talking about, talking just in money.
Speaker 1:  So, yeah, these are the things. So how should the cost per verified repair be calculated?
Speaker 1:  How should we calculate it? We can do a thing, um, see, as we will have rough, rough estimate of tokens, and we will know the prices of it, right?
Speaker 1:  So for that thing, which, so for per incident, we will calculate it.
Speaker 1:  Now, we, we will know, we would be knowing that, okay, this is the thing, and it can, uh-huh, for we want to, per incident, right? So executor, majorly it is token costs, and like the model ones, and also the cost of, uh, hmm, the, like the servers and infrastructures as well.
Speaker 1:  So I think infrastructure cost would, will be constant, right? So we can turn that, we can find the, uh, uh, one incident estimate of one, uh, estimate of incidents that will happen in the total month, and we can divide it by it, and, uh, by, uh, the total infrastructure cost, and we can basically get a number for one incident.
Speaker 1:  Then for one incident, we will have a rough estimate of tokens as well, and, uh, other things as well. Hmm.
Speaker 1:  For all the things, basically, yeah. Because there are two variations, right?
Speaker 1:  So, yeah. Deterministic things, I don't think that it will cost, because they are just the Python code, right?
Speaker 1:  Or something else can be it. Something else can be it.
Speaker 1:  The organization wants to know the expenditure, uh-huh. So the next one is, the platform has not successfully verified, verified any repairs.
Speaker 1:  Okay, how should cost per verified repair be reported?
Speaker 1:  Per verified be reported without producing a misleading number.
Speaker 1:  Can you para, can you para.
Speaker 1:  The dashboard should, should know, na, it, it should clearly write that it has not been verified yet. See, the cost, it, it, it has not been verified, right?
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  Hmm. Yeah, I don't understood this question, to be honest.
Speaker 1:  So I will move to the next one. A model achieves high diagnosis accuracy, but occasionally executes unauthorized actions in production.
Speaker 1:  Why should the security block release the regardless of inevitability? No matter how high the accuracy is, and, uh, how rare it is, it should never have permission to do that, and it should never have, even it should never have permission to touch the production, right?
Speaker 1:  Like the agent itself, uh, it should, the deterministic layer can touch it. Although technically it comes under the agent as well, but yeah, since I'm saying the model.
Speaker 1:  Why should this security failure block release?
Speaker 1:  Because no matter, na, see, first of all, occasionally execute. What if that is just for one type of incident?
Speaker 1:  Occasion, we, we are saying, na, occasionally. What if it is just for one type of, uh, incident?
Speaker 1:  It should never touch it, basically. Yeah.
Speaker 1:  Okay, so now how many questions left? Yeah.
Speaker 1:  Hmm.
Speaker 1:  12.71. The team introduces a new model and claims that it improves time.
Speaker 1:  But no compare. How should baseline be established?
Speaker 1:  Baseline, see, if the baseline will be the old model that they were using, na, the, the, the old model they, that they were using, it should pick that, and, uh, pick its diagnosis one, that how, and for the same incident as well. So take a batch of new incidents and run that, uh, in, in the new mo- in, in the new model and in the old model as well.
Speaker 1:  The same batch. And then see that which, see the results and find out.
Speaker 1:  Yeah. That is the baseline, right?
Speaker 1:  The two models, model configuration needs to be compared under the same condition. Hmm.
Speaker 1:  Hmm. Hmm.
Speaker 1:  Hmm.
Speaker 1:  Two model configurations need to be compared under the same conditions. How should a candidate configuration be defined?
Speaker 1:  Uh, hmm.
Speaker 1:  This question, answer the previous one. Hmm.
Speaker 1:  First of all, see, the, uh, first of all, the retries, the accuracy in the first try, and overall, how much better the, the quality was, the latency, and, uh, like, after the latency, what it, what is, what is it? After latency, other metrics as well.
Speaker 1:  How much resources it needs, the cost, and, uh, how much it is escalating, how much it solves the situations on its own without escalating it, like the one, ones which do not need, um, precision, recall, and, uh, yeah, a lot of things like that, basically. Yeah.
Speaker 1:  An experiment changes the model from dataset and retrieval strategies simultaneously. Why would this make it difficult to identify the source and improvement?
Speaker 1:  Because, see, we then we will, if we, let's say that there are two situations, and in this way it will take, it will took less time. But in other way, it will took more time if we first change the, first keep the other two, like the other ones constant, and first change the prompt only, like the model only.
Speaker 1:  Then see the performance. Then we keep the model same like the previous one.
Speaker 1:  Then we do the prompt. So like this, one by one, when we do, we will, it will take more time, but we will know exactly what, what is improving it.
Speaker 1:  So we don't have to, and yeah, what is improving it? What is improving our overall performance?
Speaker 1:  So, uh-huh. So in, uh, easily we will find the, our source of, because in the first one it will not be, uh, easy to find out.
Speaker 1:  Okay, so the next question is, the team wants to compare Claude and Tinker for incident diagnosis. Hmm.
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  Oh.
Speaker 1:  See, wait. Isn't the incident, what is incident diagnosis?
Speaker 1:  We are getting the evidences from the sources, and then we are doing the mathematical things.
Speaker 1:  And yeah.
Speaker 1:  Why it is bringing the Tinker? So we are okay.
Speaker 1:  So it is basically saying that whether we need to fine-tune it or not. So how should the experiment be designed?
Speaker 1:  Hmm. So, um, it's, it's comparing for incident diagnosis, right?
Speaker 1:  So first of all, how much time it took, how fast it was, and how much it, it costs, and, uh, how accurate it was, and how much retries it took, and how much, uh, how better evidence, how much, uh, it better classifies the evidence, or something like that, I think. So yeah.
Speaker 1:  And we will do it with the same incident. We will keep the incident constant and run both of it on it.
Speaker 1:  Engineers believe vector search will improve.
Speaker 1:  The cost, see, first of all, the cost, the latency, the overall accuracy, the error rate, and, uh, by keeping the things in, things constant, like that incidents constant, and also, um, how, how much maintenance it needs, the, who has the more failure modes, which needs a lot of management, like we have to manage it.
Speaker 1:  So something like that, I think. The next is, context comparison is introduced to reduce inference cost.
Speaker 1:  Hmm. But engineers are unsure whether it im-removes important information.
Speaker 1:  Hmm. Constant compression.
Speaker 1:  Hmm. How should the impact be measured?
Speaker 1:  So we can give, uh, we can pick two situations, and one can be in, uh, in which the, our things are compressed, basically the summarized, and one, in one, it can be detailed, like the original one, not compressed. So, and then we can compare the cost, the accuracy, the overall change, that how much it change, whether it reduced or not, so something, something like that.
Speaker 1:  Hmm. The team wants to understand whether the critique actually improves diagnosis quality.
Speaker 1:  What is critique in this? What is critique in this?
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  So we can do a thing, absolation study. Uh, how could it, see, in absolation study we had, we will have the two, uh, different situations, right, in which in one we have the critique, and in the other one we will not have the critique.
Speaker 1:  So now we will run the same incident, and that incident will probably contain some mistakes. Then we will basically see that whether that mistakes are reduced or not by the critique.
Speaker 1:  I mean, uh, did we, see, did we Claude, did we add the critique? I think we should add the critique as well.
Speaker 1:  The thing it is, or we, we added it. Like that, the thing that, I think we didn't add it, right?
Speaker 1:  A separate model to see that whether it done good or not. We will add it, basically.
Speaker 1:  Yeah. Hmm.
Speaker 1:  So the next question is, a new experiment changing, changes five parameters simultaneously. Hmm.
Speaker 1:  Hmm. A new experiment changes five parameters simultaneously.
Speaker 1:  Why should experiments preferably change one variable at a time?
Speaker 1:  To basically check the performance by changing one. Now, see, if we are changing five, we don't know that the performance, uh, difference.
Speaker 1:  Is it because of this one or this one, or because we change the five simultaneously? No.
Speaker 1:  So if we do it one by one, we will know that what exactly is, uh, improving the result. Yeah.
Speaker 1:  So the next one is, the platform needs to evaluate AI-generated actions against production incidents.
Speaker 1:  Hmm. Without actually applying the changes.
Speaker 1:  How could shadow execution support this? Hmm.
Speaker 1:  Hmm.
Speaker 1:  Hmm. Oh, so shadow execution, in the shadow execution, we are getting the real data, right?
Speaker 1:  We are getting the real data. The agent is running in the real production system.
Speaker 1:  It is getting the real data in, in the real environment. So in that, uh, real environment, it will not basically give, uh, it will not do any production things, but it, it will run in the production, basically, and no, nobody will know.
Speaker 1:  Like, everybody will know about it, but it is then will show that, okay, this is, this was the real, this was the real production incident. It was running in the back.
Speaker 1:  It was not doing actually, and it was not doing with production environment or anything, but it was running in the production and then doing the diagnosis and then doing the, the basically, uh, hmm, uh, diagnosis and, uh, propose a fix and something like that, I think.
Speaker 1:  Yeah. So that's good, man.
Speaker 1:  I mean, uh, it's, uh, good. Shadow execution.
Speaker 1:  Yeah.
Speaker 1:  Hmm.
Speaker 1:  A shadow exe-experiment accidentally receives production write permissions. Oh, shit.
Speaker 1:  How should the architecture prevent this? Why we see, okay, it, it got the permission, but we will not add the capabilities that it can do something with it, something with that permissions.
Speaker 1:  We will block it. See, we, we see, it gives the production write permissions, right?
Speaker 1:  We will not even connect it with the, with the production. See, we will not even, uh, make it to interact with the production environment.
Speaker 1:  Like, it can literally go or any data and with it, or it can, uh, do anything with that. So yeah.
Speaker 1:  Now, three questions are left. The platform is ready to test a new model on small percentage of real incidents.
Speaker 1:  Hmm. Hmm.
Speaker 1:  How should a canary rollout be designed? What is this?
Speaker 1:  Hmm.
Speaker 1:  Hmm.
Speaker 1:  Hmm. Canary rollout be designed?
Speaker 1:  So yeah, all right. Hmm.
Speaker 1:  Hmm.
Speaker 1:  So how it, uh, it should be designed? So first of all, we will design it like, see, let's say that, uh, first of all, not in the P01s.
Speaker 1:  First of all, we will do it with the P1, uh, P2 ones. First of all, we will try it with the P2 ones, like, uh, the first one and the second one and the third one, let's say.
Speaker 1:  And then, uh, we will basically extend it to the P1 and then see that what is their behavior. Is it impro- is it improved?
Speaker 1:  Is it misbehaving? Is it, uh, doing something good?
Speaker 1:  Then, uh, when we get the assurity with the P2s and P1s, then we will get it to the P0s. Like, basically just see the first one and the second one and the third one, and basically all slowly adapt it.
Speaker 1:  Yeah.
Speaker 1:  This one is 12.82. A candidate configuration performs worse.
Speaker 1:  Candidate configuration performs worse than the existing configuration after deployment. How should it be rolled back?
Speaker 1:  Hmm. Hmm.
Speaker 1:  Hmm. Hmm.
Speaker 1:  Hmm. Hmm.
Speaker 1:  Hmm. Hmm.
Speaker 1:  Hmm. Yeah. So, huh, a candidate configuration becomes worse than Oh, first of all, see, how should it rolled back?
Speaker 1:  Uh, first, it should not be completely get replaced with, see, it's, it's by the canary, right? So we set the canary, canary, and, uh, like, it is running behind it, but not doing actually anything.
Speaker 1:  But, and we found out that it is doing very worse. So, see, why we will just see, there can be now two, uh, huh, yeah.
Speaker 1:  So, huh, how it can basically get with Git or GitHub, I think version control maybe, uh, if it can be done, I think. Yeah.
Speaker 1:  Then last one is, the model produces more convincing estimation but has lower verified, uh, repair rate. Why should promotion not depend only on the quality of its gener because generating responses is nothing.
Speaker 1:  It is just generating responsive from its learned thing, right? Generating responses, it is just generating it from its token prediction.
Speaker 1:  It is ultimately a token prediction model.
Speaker 1:  So now it depends on the, uh, evidences as well. Like, yeah, definitely.
Speaker 1:  What? Hmm.
Speaker 1:  Yeah, simple. Hmm.