You (Speaker 1): Alright, Wispr Flow is recording, right?
You (Speaker 2):  Huh.
You (Speaker 1):  Hmm.
You (Speaker 2):  चलो।
You (Speaker 1):  Alright.
You (Speaker 1):  Let's, uh, start the project.
You (Speaker 2):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 2):  हम्म।
You (Speaker 1):  So let's, uh, start from the first section. Uh, from the first question itself: the team implements the entire incident lifecycle inside one Python function.
You (Speaker 1):  An investigation takes 10 minutes, and the HTTP request times out. How should the responsibilities be separated to avoid keeping the request open?
You (Speaker 1):  So I'm thinking a, uh, the—so what I'm thinking is that this means that we connect it through some—something, uh, called HTTP API, and it is waiting for the response, but it is taking 10 minutes for the investigation to fully finish. But here, HTTP request—I think it's time-out limit is for some, uh, uh, I don't know, some seconds or maybe, I don't know, but we just wrapped it inside only one function.
You (Speaker 1):  So if H—if the—so we will have a time-out on the response, but the response is taking 10 minutes, and it's obvious because it's the entire, uh, uh, you know, incident lifecycle or entire—evidences and all of the things. So it surely take—will take a lot of time.
You (Speaker 1):  So—but the HTTP request, uh, time limit may be in minutes or I don't know, so how should the responsibilities be separated to avoid keeping the request open?
You (Speaker 1):  So I'm thinking that.
You (Speaker 1):  For each, uh, see, in an evidence, in—not evidence, but in investigation part, of course there will be a lot of things, uh, more, which will do different, different things. So we can do a thing, uh, we can.
You (Speaker 1):  Make a folder for each, like a folder for—folder we should make folder of files.
You (Speaker 1):  Yeah, we should make a folder for each part, like let's say that it's the, um, like it's the.
You (Speaker 1):  It's the investigation one.
You (Speaker 1):  So no, not the folder. We can make files only, yeah.
You (Speaker 1):  So we can make files for different, different, uh, services, like, uh, for investigation there will be different file for, uh, uh, I mean, for testing, for sandbox, for, uh, uh, I mean, fetching the requ—uh, fetching the incident and, um, gathering evidence and all of, like, different, different files I'm thinking.
You (Speaker 1):  But I don't have a lot of background in it, so yeah, that's why.
You (Speaker 1):  I don't even know that what HTTP request I think mean. I think that it's—it means the response.
You (Speaker 1):  That will come.
You (Speaker 1):  The API response or something like that, so yeah.
You (Speaker 1):  Hmm. The next question is the API needs to acknowledge an incident immediately.
You (Speaker 1):  But investigation requires several minutes. Hmm.
You (Speaker 1):  Which operation should happen synchronously and which should happen asynchronously? Wait, what do you mean by synchro and asynchro?
You (Speaker 1):  I have to see.
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  Oh, does it mean parallel or.
You (Speaker 1):  Or sequential?
You (Speaker 1):  Hmm.
You (Speaker 1):  Um, hmm.
You (Speaker 1):  Oh.
You (Speaker 1):  Oh, all right, all right, all right.
You (Speaker 1):  So, uh, let me answer this. Hmm.
You (Speaker 1):  Which task should happen synchronously and which should happen asynchronously?
You (Speaker 1):  Hmm.
You (Speaker 1):  Maybe I needs to acknowledge an incident quickly.
You (Speaker 1):  So it will basically this, uh, acknowledgment will be a async, I think, because see, it acknowledge the incident and it, it should get a quick got it that we, uh, we got the incident and, uh, then, uh, yeah, so which operations should happen? Hmm.
You (Speaker 1):  So in our case, the operations—which operation should happen, uh, I have to name every single thing.
You (Speaker 1):  Or not?
You (Speaker 1):  Uh, Claude, please just answer it. I don't want to now think of backed artifacts and then, uh, decide because see, it's an easy thing.
You (Speaker 1):  Uh, we just have to name now which should happen synchronously and which should happen asynchronously. So yeah, previous components and previous workflows are there, so it's an easy task.
You (Speaker 1):  So Claude, do it for me.
You (Speaker 1):  The API process currently receives requests collected collects log calls models and executes passage. How should you separate its responsibilities?
You (Speaker 1):  API process currently API.
You (Speaker 1):  Process currently requests how.
You (Speaker 1):  Would you separate its responsibilities?
You (Speaker 1):  See, it's a responsibilities. How wait, I have to see this question.
You (Speaker 1):  Hmm.
You (Speaker 1):  All right.
You (Speaker 1):  Hmm.
You (Speaker 1):  Yeah, yeah.
You (Speaker 1):  So in the case of, uh, um.
You (Speaker 1):  We got the answer. Uh, right now, uh, hmm.
You (Speaker 1):  So, um, why the API is handling these? See, receive request is all fine, but collects log will take a lot of time, so why does the API will be there to receive it, not collects it?
You (Speaker 1):  The collection will be done by different, uh, different things, not the API itself, I think that. I don't know if it's true or not, but I thinks that.
You (Speaker 1):  I think. And calls model, yeah, API can do that.
You (Speaker 1):  Execute patches, no. Why the hell will API do that?
You (Speaker 1):  API will just—it's just there for, uh, see, API is like that we will tell for the responsibility for the model to, okay, do it, and then the API remains, uh, it will not wait it for, uh, to complete it, uh, and it will not wait there.
You (Speaker 1):  It will just quickly. Uh, give him the information that, okay, do it, and the model or anything like that, it does it and give the information and the API.
You (Speaker 1):  I think receives it and then give to the other person. So I'm thinking like this.
You (Speaker 1):  So API is just for—API is not just not for collecting logs. It will be done by models.
You (Speaker 1):  API can call models. API can receive requests and, uh, it it should not—it cannot execute passage.
You (Speaker 1):  I mean, if even if it can, but we should not, uh, do it, uh, use it for executing patches.
You (Speaker 1):  It should be there for calling stuff and receiving, uh, the information or anything like that. So yeah.
You (Speaker 1):  Several investigations need to run independently. Hmm.
You (Speaker 1):  Uh, okay, several investigation need to run independently.
You (Speaker 1):  Hmm.
You (Speaker 1):  Investigations. Several investigations.
You (Speaker 1):  Need to run independently while the API continues accepting new requests. What should be the background processing component?
You (Speaker 1):  Be responsible for it. I have to see that what is background processing component.
You (Speaker 1):  That is processing requests, I think.
You (Speaker 1):  Hmm.
You (Speaker 1):  Component is the part of platform.
You (Speaker 1):  Oh, oh, all right, all right.
You (Speaker 1):  Oh, ha. So yeah.
You (Speaker 1):  Hmm.
You (Speaker 1):  Need to run independently while the API continues. Ha.
You (Speaker 1):  What should the background—hey, it should be responsible for doing the background stuff. See, it should be responsible for doing actual investigations, uh, executing patches while the API is just receiving the request or receiving the responses and giving to the others.
You (Speaker 1):  I think that. I don't know that it happens or not because I don't have a lot of knowledge of APIs.
You (Speaker 1):  So yeah, it could be true. The back—the background processing component is actually there to really execute stuff.
You (Speaker 1):  The API is for saying that, okay, do it, and the background processing component is actually doing it. So doing actual investigations, executing patches, executing tests, and, uh, also making.
You (Speaker 1):  The diagnosis, making the writing the fixes, so things like that. So yeah, I'm basically, yeah,.
You (Speaker 1):  The team proposes creating a separate deployable service for every module. Oh, okay.
You (Speaker 1):  Every module. What operational problems could this introduce?
You (Speaker 1):  See, it's similar to the, I think, previous question that we have got. Not the previous one, but there was a question in, I think, layer 4 or 5 maybe, in which they were telling us to create a microservice for everything.
You (Speaker 1):  See, separate.
You (Speaker 1):  Deployable service if, uh, I think if what I think is that, let's say that there is, uh, oh, wait, ha. So let's say that there are our first module is of, uh, receiving the request.
You (Speaker 1):  I mean, uh, receiving the incidents. Second is for, uh, uh, doing the investigation.
You (Speaker 1):  Uh, and in investigation there will be, of course, a lot of parts, but yeah, we will keep it the investigation one. And then, uh, the third one is, uh, um, For, uh, finding the cause, which is finding the diagnosis.
You (Speaker 1):  Then the fourth one is, uh, uh, doing the writing the fix. And then the next one is actually applying applying that fix.
You (Speaker 1):  And then the next one is testing it.
You (Speaker 1):  So yeah, these are these type of modules. I know a lot of things are missed in between that we have start that we have decided, but yeah, let's say that these are the separate modules.
You (Speaker 1):  So if we create different different let's say deployable services for it, so what I am thinking that if there can be a case if one thing fails in a component, there can be a thing that error comes in the second component. So while we are checking the this one, but the error actually came in this one.
You (Speaker 1):  Hmm. I don't know that it's true or not, but, uh, I'm thinking like that.
You (Speaker 1):  Separate deployable and it's hard to manage, I think. I don't personally does.
You (Speaker 1):  It, and I'm not a lot of, uh, you know, I'm not familiar with deployment and all, but, uh, yeah, I think it's it the answer will be basically hard to manage or, uh, uh, it.
You (Speaker 1):  See, it will be hard to manage or, uh, hmm.
You (Speaker 1):  Uh, hard to manage or what can be it?
You (Speaker 1):  Yeah, hard to manage and, uh, man yeah, I I cannot think about other one.
You (Speaker 1):  Um, ha. Yeah.
You (Speaker 1):  It's not good.
You (Speaker 1):  Hmm.
You (Speaker 1):  That you are doing. That's absolutely bullshit.
You (Speaker 1):  Educated.
You (Speaker 1):  Educated.
You (Speaker 1):  Legal.
You (Speaker 1):  Hmm. Yeah.
You (Speaker 1):  A growing application contains many unrelated.
You (Speaker 1):  A growing application contains many unrelated responsibilities.
You (Speaker 1):  Oh, inside a single codebase.
You (Speaker 1):  How should the co could the code be organized without introducing distributed service complexity?
You (Speaker 1):  See, as I said that every, uh, see, for every operation or for every, uh, thing, there will be a different different file. That we can create.
You (Speaker 1):  Different different Python file. I am thinking like that.
You (Speaker 1):  And we can organize the code in, uh, basically in folders, I think. Different different folders contain different different files.
You (Speaker 1):  So we can basically if we want to get to a particular service or we, uh, want to get to a particular component, it will be very easy for us. So I'm thinking like that.
You (Speaker 1):  Uh, yeah, I am thinking like that because yeah, I don't know about distributed service to be honest, but yeah, a.
You (Speaker 1):  Small engineering team wants to deploy its initial platform quickly while retaining clear module boundaries.
You (Speaker 1):  Which architectural approach would support this?
You (Speaker 1):  Initial platform quickly.
You (Speaker 1):  All right. I have to see this question.
You (Speaker 1):  See, I am, uh, thinking like, uh, see, as we have our codebase, like our code for it, split it into different different files. So it's easy.
You (Speaker 1):  I think it's easy to, uh, yeah, module boundaries. I think it's clear.
You (Speaker 1):  So and, uh, see, it's first version. So in our first version, yeah, I think it's easy to deploy as well.
You (Speaker 1):  I don't know a lot about this. I cannot think about it.
You (Speaker 1):  Easy to deploy our first version will be easy to deploy. Yeah, I don't know about this to be honest.
You (Speaker 1):  Yeah.
You (Speaker 1):  The API and background processing systems.
You (Speaker 1):  Needs different time runtime behavior.
You (Speaker 1):  Hmm.
You (Speaker 1):  The API and background processing systems need different runtime behavior. Yeah.
You (Speaker 1):  But shared domain logic.
You (Speaker 1):  And database contacts.
You (Speaker 1):  Uh, contracts how to how could they run a separate process while sharing one codebase? See, I have hmm.
You (Speaker 1):  How would see, we can do a thing see, I don't know that why this question is here, but see, we can do a thing. We can first of all split the APIs and the quick ones that say that there are three or four APIs provisional and there are five or six background processing systems so we can first of all first of all let's build the clear boundary between them and then uh let's say that in the left side I'm just making it in the diagram plot so let's say that in the uh left side uh it's the one.
You (Speaker 1):  It's the API ones and in the right side it's the background processing system and in the middle we will and we will also separate that the things that they share commonly.
You (Speaker 1):  And then see we can connect it easily. Now we can create separate boundaries or that they share these and all of the things.
You (Speaker 1):  So yeah, like this we will do.
You (Speaker 1):  We will we can create a separate folder also. Uh, for, uh, similar ones.
You (Speaker 1):  And, uh, for, uh, yeah, separate folder for this APIs or separate folder for this, uh, what do you say, background processing system and separate folder this shared ones.
You (Speaker 1):  So I'm thinking like that. So yeah, um, what else it can be?
You (Speaker 1):  Because it is sharing the one codebase now. So yeah, okay, the P part component identification.
You (Speaker 1):  Identify every major component name it's responsibility name each by its responsibility not by product. So we we can we have to name it now.
You (Speaker 1):  So yeah, an external monitoring system detects an incident which component should receive and validate the incoming incident.
You (Speaker 1):  See, uh, it is receiving the incident now. So we can name it incident receiver.
You (Speaker 1):  The platform needs to preserve incident information across restarts. Oh yeah, which component should manage persistent incident records.
You (Speaker 1):  So it's the incident records now.
You (Speaker 1):  Oh, we have I think in part, uh, A I think. Oh, I we have we had two, uh, different different storage system now.
You (Speaker 1):  So one storage system is about alerts and incidents. So yeah, we can name it, uh, what should we name it?
You (Speaker 1):  Uh, hmm.
You (Speaker 1):  We can name it incident, uh, uh, incident reasoned history or something like that. Something like aesthetic name cloud please.
You (Speaker 1):  If you have any ideas just tell me. Okay, the next one is an investigation needs to resume after a worker crashes.
You (Speaker 1):  Yeah, which component should manage durable workflow progress?
You (Speaker 1):  Hmm, see, after it wants to resume now. It wants to resume from that part where it crashes and so as also we have saved the information between them.
You (Speaker 1):  So what it should do it should catch up that information get all the context and then presume the work that it was doing. So we can name it as, uh, uh, in middle crashing reliability agent or something if a cloud if any aesthetic name just advise me on it.
You (Speaker 1):  I'm just saying it just with the flow. So the next question is the agent needs to communicate with multiple AI providers.
You (Speaker 1):  And which component should own model inference request? Isn't it the MCP?
You (Speaker 1):  I think it's the MCP, right? Model inference requests.
You (Speaker 1):  I think API or MCP something.
You (Speaker 1):  Communication I don't know. Yeah, engineers have initial runbooks that AI needs during investigation.
You (Speaker 1):  Yeah, internal runbooks. Yeah, that what engineers did.
You (Speaker 1):  Yeah, right. What engineers did at that point of time.
You (Speaker 1):  Exactly. Yeah, which component should retrieve and retrieve relevant knowledge.
You (Speaker 1):  So see, retrieve relevant knowledge. I think technology will be RAG or something.
You (Speaker 1):  But, uh, hmm, I will name it, uh, uh, uh, it's retrieval now. So the extractor or something.
You (Speaker 1):  Yeah, extractor or something. Something like this.
You (Speaker 1):  The platform needs to collect logs metrics from customer applications. Yeah, logs and metrics now.
You (Speaker 1):  Which component should coordinate evidence collection? So we can name it, uh, uh, not.
You (Speaker 1):  Evidence but we can name it.
You (Speaker 1):  Evidence collector. We can simple name it evidence collector I think but I don't know.
You (Speaker 1):  Yeah, next one is the agent has collected evidence and needs to identify possible causes.
You (Speaker 1):  Which component should generate diagnosis? Oh, see, now needs to identify collected evidence and need to see what it what it was doing that it was basically getting all of the things from the history I think like which parts or which uh I think hidden states?
You (Speaker 1):  Then we will um compare the evidence from it and find the probability now. So that one that component.
You (Speaker 1):  So we should name it.
You (Speaker 1):  Now.
You (Speaker 1):  Root cause finder something. Yeah, something like this.
You (Speaker 1):  Uh, a diagnosis needs independent review before becoming an actionable recommendation.
You (Speaker 1):  Before becoming an actionable recommendation which component should evaluate it?
You (Speaker 1):  The testing and all the sandbox testing and all of the things like that the testing from different different angles and is the error really solved or not. So that one now.
You (Speaker 1):  So we can name it uh the.
You (Speaker 1):  Uh we can name it.
You (Speaker 1):  Hmm, the full stack testing or something. I don't know.
You (Speaker 1):  Um, yeah, AI generated code needs to be executed against test suit.
You (Speaker 1):  Hmm, which component should own this operation? Oh, why is this two ones?
You (Speaker 1):  See, independent review before becoming an action. Oh, wait, diagnosis need.
You (Speaker 1):  Oh, is it the human in the loop one I think. Is it the 6.
You (Speaker 1): 16 is human in the loop I think. I don't know.
You (Speaker 1):  6.17 says AI generated codes need to be executed against a test suit. Which component should own this operation?
You (Speaker 1):  Full stack tester I think.
You (Speaker 1):  6.18 a production repair requires human authorization. Hmm, hmm, what the fuck is happening?
You (Speaker 1):  This is the human in the loop. So what is this?
You (Speaker 1):  A diagnosis need independent review. Before see, diagnosis human will see diagnosis now.
You (Speaker 1):  So after testing and all human will see?
You (Speaker 1):  Hmm, hmm, hmm, I don't know.
You (Speaker 1):  Uh, yeah, all right.
You (Speaker 1):  An improved action needs to modify an external system.
You (Speaker 1):  Hmm, which component should execute this operation? Um, um.
You (Speaker 1):  Production executor or something. Which component was this?
You (Speaker 1):  I forgot now.
You (Speaker 1):  CI/CD or something I think. Yeah, a repair has been applied but it's effectiveness in is unknown.
You (Speaker 1):  Repair has been applied but it's effectiveness is unknown. Oh, all right.
You (Speaker 1):  We applied and here applied it.
You (Speaker 1):  Which component should independently verify recovery? So yeah, we should we will monitor it now after.
You (Speaker 1):  So uh, production monitoring or something. Yeah,.
You (Speaker 1):  Large logs uh large log I think we already have answered this questions but we we will have to give name right so yeah we have already answered all of these questions uh 21 is large logs different.
You (Speaker 1):  So what is this and test outputs?
You (Speaker 1):  Test outputs exceed practical size of.
You (Speaker 1):  Where should these artifacts be uh stored?
You (Speaker 1):  I don't know if they will if I think uh Postgres data or something.
You (Speaker 1):  Postgres SQL or something. I don't know.
You (Speaker 1):  Engineers need to understand whether the AISRE platform itself is healthy which component should collect and expose the platform telemetry. See, I have already told this right that we will have different different timelines so that we can recover uh so that we can see the recovery of it right that.
You (Speaker 1):  So we will have different different timelines of different different classifications of different different under different different uh components and every components in different different classifications will have different different timelines of ideal healthy and late so Claude we had this now right so confirm if we have this in the past or not because I think we we have dropped something of it I forgot now because but yeah we I think we have this right so that we can monitor the AI whether the AI is healthy or not the latency and the uh the latency one was this and I think there was one of different was this as well so yeah that that timeline was was brilliant I think Claude is we had this right.
You (Speaker 1):  The one was latency one and there was another I think another one one or two I think which component so see AISRE health checker or something I don't I think technology section answer this part uh only after parts A and B are complete select each technology each by responsibility you already have identified yeah the platform needs to expose HTTP endpoints and validate which Python frame I think fast API or something I don't know about this uh the system stored structure incidents Uh right which database technology be evaluated Postgres SQL I think uh there could be another one multiple engineers modified database schemas over time how should the schemas change be tracked and applied safely track time in it should be tracked and get right get GitHub and applied safely by uh testing or something I don't know an investigation tech can take several minutes or hours and must survive the process crashes which workflow technology should support this it's workflow right so temporal I think I don't know about temporal I will study it right now so yeah the platform needs to communicate with multi with multiple model providers multiple model providers which provider should be supported initially I think uh uh Model provider it's right see it's first of all depends on the that company is hosting on a is it hosting on it initial so in v1 we will use the external models right so we can use Anthropic I think let's use Anthropic different providers expose different different providers expose different requests all.
You (Speaker 1):  Right huh and respose formats how should the platform hide these differences so yeah I already have said that we will build something around each model that they behave differently we will build something around Claude and we will build something allowed around OpenAI so that when they uh they both have something built around it that can we can so that they can both come to one particular behavior and Claude yeah check the previous artifacts we will not uh we will not make OpenAI behavior like Anthropic no we will build something around Claude and we will build something around OpenAI uh then that they both come to one particular behavior so yeah The agents need access to internal runbooks Okay uh access to internal runbooks which retrieval strategy would be appropriate the first oh uh I think simple rack would be enough vector database or rack I think yeah I don't know AI generated code needs to be executed in an isolated environment which execution isolation should be used sandbox do.
You (Speaker 1):  I don't I don't also know a lot about this one So yeah the platform needs to expose metric dashboards which observation um technology should be considered My previous teammate said there is something like Grafana tool or something so I don't also know about this one so yeah Grafana I think they are monitoring ones engineers need to run the entire system locally without deploying every component independently all right how should.
You (Speaker 1):  The deployment environment be assembled.
You (Speaker 1):  In the Docker right in the containers of Docker I think I don't know about Docker to be honest so the team is considering additional technologies um.
You (Speaker 1):  Team is considering additional technologies that introduce operational overhead which technology should be avoided initially and what I will justify see first of all the technologies that are not needed in the v1 version first of all so that can be Kubernetes or that can be something complex um I don't know yeah you can take uh no not that but uh see complex technologies that we don't need in the version one and the simple technologies can be worth it for it so yeah I think that it's my answer Candidate stack evaluate the candidate stack below against your answer all right.
You (Speaker 1):  Uh okay Backend API fast API accept validation identic um I will accept I think I don't know it should be I don't know about identic so yeah if it's something better so yeah Claude tell me database Postgres yeah ORM I don't know about ORM so yeah I don't know migrations I don't know about migrations as well workflow engine we will use temporal because it allows us for complex workflows so yeah temporal Model providers Claude and Tinker oh Tinker is for uh basically wait wait wait wait we are taking Tinker for uh for uh backup I think why we are taking Tinker wait does does Claude and Tinker have similar behavior I was thinking about using Claude and OpenAI so if if you are taking see oh all right all right so bigger task will go to Claude and smaller task will go to Tinker open source models so that we are not just using so yeah yeah yeah yeah yeah ठीक है ठीक है ठीक है so for main provider we can use this for backup as well we have to select the other one so yeah for the main ones yeah these two I mean the backup one also the main ones we can we should be able to build something around it so that that are also main ones but yeah if we are not considering the backup so yeah these two because several things that are short will should be done by open source models because they are way cheap and.
You (Speaker 1):  Bigger task like Claude yeah retrieval uh I don't know bm25 is it the rag one or something I don't know execution restricted yeah sandbox metrics uh I don't know metrics these I don't know about this Prometheus dashboard Grafana yeah tracing open I don't know also about this development yeah they they are saying Claude dependency management I think UAST one is pip and away I think is UV I think so yeah I think this should be good.
You (Speaker 1):  All right.
You (Speaker 1):  Architecture views a new engineers join the project and cannot understand how the platform platform's major components communicate a new engineer joins the project and cannot understand how the platforms measures components communicate how would you represent the complete architecture visually morbid diagrams basically see uh see we can do a thing so we can build different different uh see there will not be only uh one basically there not be only one uh diagram there can be different different one can be high uh high level diagram basically we we will make a file of uh from top to bottom in the top there will be very very high level diagram so we in this we can have something like uh this first of all receive the request and then evidence and then uh test then fixing then testing then human like this in the first one there will be very very high level diagram but in the second one we can do a thing we can introduce something bigger uh like the extension of this one like the detailed version of this one so yeah in this we will uh huh so a little detailed version of this one and then below it there will be more detailed one with the reasoning you know each first of all uh each step would have its reasoning like in the small box on the top they would have its reasoning and by doing this this this this at the end there will be very very detailed diagrams so a new engineer starts from the very top and then goes to the bottom and he is understanding that why we introduce each and every component because there will be a written short box on everything on every single component that why we are doing this or uh and we will basically it it will be like a storytelling thing so that it can he can understand it so yeah I'm thinking like this next is the API PostgreSQL and temporally each have different responsibilities how would you represent their communication and dependency in the architecture diagram oh represent Karnana so we have to represent their communication see what is API first of all API is for calling something and receiving something right PostgreSQL is for uh oh we have to communicate no we have to hmm.
You (Speaker 1):  See temporal is just the workflow right so the arrows are just temporal I think so uh arrows are just temporal so we can say that the workflow that we are using the connecting thing the orchestration that we are using of is of temporal so we can do a color of something but yeah.
You (Speaker 1):  We can simply write that the arrows are basically the temporal is for just orchestration yeah so that we can make some complex workflows Postgres.
You (Speaker 1):  SQL is for database right it will be using for saving information so uh huh how would you represent communication see temporal will be connected to every single thing so yeah it's communication is basically from the arrows APIs are just for the giving them request so we can you know API we can use API like a dot a a little bigger dot so that we can basically understand that okay this is like the dot after the arrow the pointer of the arrow we can basically uh draw a dot PostgreSQL yeah huh because it's just for uh some first of all communication one right so yeah The agents need to communicate with model gateway which communicates with multiple oh which communicate with multiple provider how would you represent this relationship We have to represent this relationship so all right we didn't need to communicate with so there is an agent right There is an agent so it needs to communicate with a model provider right which which communicate with multiple model provider so there are multiple multiple model providers and it is there is a model gateway I think it's I think it's called MCP as well so now we can make a request to it and it can take a request and go to the model that we are asking for so we are not connecting like this we are not connecting that this particular thing like this we are just sending one request to the model provider and then model provider is doing the thing model provider is connect connected to one so yeah I think yeah so uh I have made this diagram cloud but just understand it that how we will we represent it we basically I basically draw an agent and then connected an arrow arrow to another thing another box and then there are several several box like depending on the models that so yeah basically like this I am representing like this so yeah The sandbox must never directly authorize production actions hmm hmm how.
You (Speaker 1):  You would you represent the relation between sandbox approval service and trust dispatcher Sandbox with sandbox is just for testing now see sandbox is an isolated environment which is very closest to the production one like the situations and everything but it is not the production environment it is for separate from it but yeah in the you know.
You (Speaker 1):  Accuracy wise it's basically is like our production environment so which will be used for testing and all approval.
You (Speaker 1):  Service is basically when we are tested on sandbox and we have tested every single thing then it will go to the approver so yeah we can basically draw something like sandbox and then there is an approval service and in the arrow if yes if like it it passed if yes then it will go to the approval service if no it will again go to the I think first of all a little diagnosis one or something I don't know or the the code executor one or because with the context that why it have failed or something like that so yeah I'm thinking like this hmm and yeah trusted dispatcher dispatcher is what I think it's a after the approval it's basically the thing which dispatch it right the new version one so yeah after approval it will if the approval is no it will again go to the uh.
You (Speaker 1):  I think the executor investigation or something with the context that is it has if it is related to the investigation it will it will go to the investigation if it is really uh related with the execution it will go to the execution one like the code one or if it says yes then it will go to the trusted dispatcher the architecture contains logical modules and independently deployed processes hmm logical modules and independently deployed process see independently deployed processes I can understand.
You (Speaker 1):  All right all right see okay how would you distinguish them visually no there are modules so our date like the modules that we will get.
You (Speaker 1):  From the company one right so basically to investigate we will get modules right hmm how would I distinguish them visually?
You (Speaker 1):  See visually they should be small uh yeah I don't know um.
You (Speaker 1):  Oh wait so see this is logical modules in from logical modules we will extract the information right so.
You (Speaker 1):  We can uh make their shape different and the independently deployed processes the processes which are running we we can make it a little bigger because they deployed processes are I think they are extracting the information from it right the logical modules are not doing something they just contain the information so we can make it in different shape like circle and we can make it independently deployed processes something like a square that we can understand the difference between them some.
You (Speaker 1):  Components process and also we have to visually explain their oh oh how would you distinguish them visually oh yeah so and also we will write on the top that what it does like in short so yeah one can understand explain the deployment boundaries see whatever we are independently deployed processes whatever they are doing they they should not touch the deployment boundaries and uh See then the logical modules are coming from the deployment right like they are the result of it so I think yeah some component process uh some components process untrusted code or hold production credentials yeah how would you identify which component needs separate security boundaries this is the components which have uh security vulnerabilities so see if there are some logs which are untrusted as we have already said that there will be a filter or something for copy one that uh will the agent use so we will use it for that and also uh see we will how will we identify so the one that that agent can damage so um the agent itself shouldn't has have should need some uh security boundaries so somewhere read only mods and all of the things like that so yeah hmm.
You (Speaker 1):  Hmm hmm so yeah I think yes hmm.