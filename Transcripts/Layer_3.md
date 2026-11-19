You (Speaker 1): Alright, uh, Notetaker is working now.
You (Speaker 1):  Hmm, so let's start. Let's start our third layer, hmm.
You (Speaker 1):  A user opens an application but nothing appears on the screen. Trace the journey of their request through the underlying software components.
You (Speaker 1):  Hmm, okay.
You (Speaker 1):  Alright, I have to see the meaning of this question. Um, hmm, okay.
You (Speaker 1):  Hmm.
You (Speaker 1):  It shows the request passes through. Oh, I have no idea of the first question.
You (Speaker 1):  I'm not a software engineer, so, uh, hmm.
You (Speaker 1):  Underlying software components can be, uh, if you're opening it, see, front-end doesn't appear I don't know about the first question.
You (Speaker 1):  Let's, uh, go ahead to the second question. A web application receives thousands of simultaneous requests.
You (Speaker 1):  Which responsibilities must the application components perform to process these requests? Hmm, okay.
You (Speaker 1):  Hmm.
You (Speaker 1):  Which responsibility must the components perform these requests?
You (Speaker 1):  Hmm, um.
You (Speaker 1):  To process these requests.
You (Speaker 1):  Uh, load handling or something?
You (Speaker 1):  Um, I don't know a lot about this as well, so yeah, I will move to the third question. A user sends an HTTP request but the application returns an error.
You (Speaker 1):  Hmm, what happens when—between receiving the request and returning the response?
You (Speaker 1):  Hmm, okay.
You (Speaker 1):  Receiving the request and returning the response, what happens?
You (Speaker 1):  Between it, uh, is the.
You (Speaker 1):  So it doesn't pass the request. Now, if it got—actually, in between, HTTP request means requesting something, so—and, uh, returning means returning it.
You (Speaker 1):  So in between, the information passes. Like, the request comes, now we got the—we got the request that, okay, we have to pass this information.
You (Speaker 1):  Then that information got passed to the response pipeline or something, and then the response got—it got it.
You (Speaker 1):  This can be it.
You (Speaker 1):  Uh, okay.
You (Speaker 1):  Fourth question. An application needs to receive requests from external clients.
You (Speaker 1):  Hmm, hmm.
You (Speaker 1):  What component should expose the communication, uh, interface?
You (Speaker 1):  Oh, alright.
You (Speaker 1):  See, requests from the external clients, uh, hmm, hmm.
You (Speaker 1):  Okay.
You (Speaker 1):  Hmm, hmm.
You (Speaker 1):  Oh, it's about our, uh, hmm, hmm, uh, which component should expose the communication interface?
You (Speaker 1):  Hmm, API or something? I don't know.
You (Speaker 1):  Uh, I have no—not much idea of this question as well.
You (Speaker 1):  So, yeah, an.
You (Speaker 1):  Application needs to persist customer information even after restarting. Persist customer information even after.
You (Speaker 1):  Hmm.
You (Speaker 1):  Which component should manage that information? The database one.
You (Speaker 1):  Of course. Wait.
You (Speaker 1):  Uh, see.
You (Speaker 1):  If we, uh, hmm, so when we received the customer information, we will directly save it into the database one, or, yeah, the database.
You (Speaker 1):  In this, at least.
You (Speaker 1):  And engineer introduced a new version of an application.
You (Speaker 1):  Introduce. It's a new version of an application.
You (Speaker 1):  What sequence of operation take place when the version is deployed?
You (Speaker 1):  When the version is deployed, uh, which sequence of operation takes place?
You (Speaker 1):  So first of all, we will see after deployment that everything is working smoothly or not. Like, if any error comes, we will quickly roll back.
You (Speaker 1):  Uh, because most probably, um, like, if—let's say that we deploy it and, uh, after deploying it, immediately error comes. So I think we will immediately do a rollback one, and if the error is fixed, then it means the update had a problem.
You (Speaker 1):  So, um, sequence of operation when the version is deployed. Huh.
You (Speaker 1):  And we will monitor it for, uh, let's say that error doesn't come directly.
You (Speaker 1):  But we will monitor it for a certain period of time.
You (Speaker 1):  And if anything happens in that, uh, hmm, we will investigate or see—
You (Speaker 1):  An application behaves differently after an environment variable change.
You (Speaker 1):  Hmm. Even though it's source code, it remains identical.
You (Speaker 1):  How would you distinguish the impact of configuration from the impact of application code?
You (Speaker 1):  Configuration is setting, nah.
You (Speaker 1):  Uh, impact of—see, if even one single line of code get, uh, disrupted and, uh, even the syntax error, the whole application can be, I think, fall. This is what I think.
You (Speaker 1):  And, uh, like in most of the cases at least, but in the configuration value, it depends that if the configuration value is, uh, it can be small and it can be large also. So if the large one got changed, like if the large setting got changed, it can turn off the whole app as well.
You (Speaker 1):  But it can be as small as, uh, a little error as well. So yeah.
You (Speaker 1):  And also, uh, hmm, a deployment introduces a regression and causes previously work—actually, introduces a regression and causes previously work to fail.
You (Speaker 1):  How would you investigate and isolate the change responsible?
You (Speaker 1):  How will I investigate? So if, let's say that a deployment comes, and I don't know that, uh, the error is caused by the deployment, so first of all, uh, I will check the timeline.
You (Speaker 1):  Like, if the error is—error comes after, like, very early after deployment, uh.
You (Speaker 1):  So then it will be a strong signal that previous deployment introduced an error. So—but it will—but due to that, we will not just conclude that our deployment does it.
You (Speaker 1):  So we may need more evidences. So, uh, uh, we will investigate through, uh, our sources.
You (Speaker 1):  And, yeah, and then we will test it, basically.
You (Speaker 1):  And there can be something if—see, we can do a thing that if—I don't know that if it happens or not, but can we quickly roll back, uh, like, roll back means, uh, can we just quickly—if, let's say that after even after just one minute that it, it happened, so cannot we just— In the sandbox itself, without any investigation, we can just, uh, uh, roll.
You (Speaker 1):  Back to it. Like, test the rollback of it, and if the rollback works, uh, may.
You (Speaker 1):  Be we found the cause very early. Like, I'm just thinking of it.
You (Speaker 1):  I don't know that if it will be logical or not, or, uh, after deployment we have to keep that deployment or not. So I don't know about that.
You (Speaker 1):  See, I—I don't know that if deployment happened, so we have to fix that deployment or we have to roll back of that deployment. Uh, I don't know about that.
You (Speaker 1):  So maybe we can do something like, uh, we can quickly check the rollback of the deployment first in the.
You (Speaker 1):  Sandbox, and then when we found the cause, we can even roll back our original application. Then we can check the deployment, then what was the wrong in the deployment, then we can test, and then we can do the deployment.
You (Speaker 1):  So something like this can happen, but I don't know right now.
You (Speaker 1):  So yeah.
You (Speaker 1):  Incident management.
You (Speaker 1):  A production application suddenly stops responding to users. What conditions would cause the engineer team to declare and track the situations as an incident?
You (Speaker 1):  Hmm.
You (Speaker 1):  See, how many users? First of all, uh, we have to see that what quantity of users.
You (Speaker 1):  Like, if the problem is in the site or in the software, it will affect all the users. But if it is affecting the very small amount of users, then of course—
You (Speaker 1):  Of course it's the users' problem, I think, or, uh, there can be an edge case which users faced maybe, or something like that. So—so if the problem is in our site.
You (Speaker 1):  So it will be obviously an incident. And also, then it, if it, it will not fix it, uh, get—if it will not fixed, very quickly.
You (Speaker 1):  No, not very quickly, but it, if it will not get fixed, soon, by itself, and we have to act on it, then it will be an incident. And also, uh, hmm, if we did something that caused this type of situation, we will declare it as incident.
You (Speaker 1):  Like, it can be, nah. Like, yeah, all depends on the timeline, I think.
You (Speaker 1):  Uh, uh, and soon, see, if it is in our control, like, we did something and, uh, something happened. So it's our responsibility.
You (Speaker 1):  And if the, this is something that we cannot control, like the outside service, something, or, uh, this, that, then we cannot, uh, handle it. We cannot, uh, maybe we have, have some, uh, edge cases in the application, but, uh, if it is outside, then, uh, hmm, then, yeah.
You (Speaker 1):  Uh, outside, huh. Yeah.
You (Speaker 1):  Hmm.
You (Speaker 1):  So, and also, uh, if it is very crucial, let's say, uh, uh, so basically it's about control. If it is in our control and we can fix it quickly, and, uh, we will do it.
You (Speaker 1):  Like, it will be an incident, and it is also causing the money, like, costing the money. If that incident happens, hmm, hmm.
You (Speaker 1):  Hmm. The application is technically running, but 40% of requests are failing.
You (Speaker 1):  How should the engineering team distinguish this from a complete out—see, complete outage is something.
You (Speaker 1):  100.
You (Speaker 1):  Percent, complete outage means 100% requests are failing. But if it is 40% requests, then it means that the application is responding, or sometime application is not responding.
You (Speaker 1):  So, uh, it's not that a complete, uh, outage or something happened that completely shut off the, the site. May, uh, it, it, it's like the application is responding, but not every time.
You (Speaker 1):  So yeah.
You (Speaker 1):  Hmm.
You (Speaker 1):  An application remains available, but it's response time increases from 100 milliseconds to 8 seconds. How should the engineering team characterize the situation?
You (Speaker 1):  Hmm. In the described, what kind of situation it is, and put a name on it.
You (Speaker 1):  It is latency increasing, nah. So latency increased from 100 milliseconds to 8 milliseconds.
You (Speaker 1):  Hmm.
You (Speaker 1):  So the situation is something that, uh, this is serious, nah, because it is how much it got, uh, 10, 800 times, I think. So it's a lot.
You (Speaker 1):  A lot of, uh, latency. It's very urgent because yeah, 100 milliseconds to 8 seconds is a big, big jump.
You (Speaker 1):  Hmm.
You (Speaker 1):  Um, engineers have collected logs and, mhm, wait, wait, wait, wait. Previous question.
You (Speaker 1):  Uh, application, how should the engineer team characterize this question?
You (Speaker 1):  See, engineers should describe this problem as latency increased, but 800 times, and classify this as urgent, I think. Uh, it depends.
You (Speaker 1):  It also depends on the response time.
You (Speaker 1):  Hmm.
You (Speaker 1):  Like, if it costing a lot of money, like, we are losing a lot of money.
You (Speaker 1):  In that, in that particular response time, then it will be urgent.
You (Speaker 1):  If it is, if the response time is for a component which rarely gets opened, uh, it, and it not driving a lot of revenue, and users can, do that thing, in alternative way, in that application itself, that will also be, uh, will also not be urgent. But if it is, the response time, if of something, Which is driving the revenue, and which users don't have an alternative way itself, like, uh, alternative.
You (Speaker 1):  Way, to do that thing in that particular application. So users have no choice.
You (Speaker 1):  They have to either go to another platform to do that same task.
You (Speaker 1):  Let's say that, uh, there is a payment app, and we have to check the, how many, how much balance we have. So there are alternative ways there can be alternative ways that users can check.
You (Speaker 1):  But if users need, user need to make the payment, and it's not working. So yeah, um, they don't have an alternative way in that application itself.
You (Speaker 1):  So they have to go to another application.
You (Speaker 1):  Hmm.
You (Speaker 1):  So if it is, uh, urgent, uh-huh. So in that way we can classify it.
You (Speaker 1):  And latency increased, nah. Wait, wait, wait.
You (Speaker 1):  It's about latency increase. It's not about the whole application is, yeah.
You (Speaker 1):  The same thing. The users will get if say 8 seconds response time is something that.
You (Speaker 1):  Uh.
You (Speaker 1):  Something of a service that it should not take 8 seconds, and it can, actually, cost us a lot than we can classify it as urgent.
You (Speaker 1):  Like, the same thing that I said, huh.
You (Speaker 1):  Engineers have collected logs traces and deployment. Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  But not yet identify the underlying cause. اچھا۔ What investigation process should they follow?
You (Speaker 1):  Investigation process should be that, see, we will get something some direction first of all from the alert itself.
You (Speaker 1):  So, uh, by the monitoring platform or anything, we see, we will not search the whole codebase, uh, first of all. We need a direction that what can be the causes.
You (Speaker 1):  So we can do a thing that if the alert happens or if the available evidence is, if let's say that we got available evidence is right at the moment, so we can do, I don't know about that, but this, this can happen or not, I don't know. Um, but I am just giving my thought that let's say we have an available evidence is, uh, which came so we can compare that to the history and we can find some of the possible possible causes like, uh, possible possible problems or causes of it and then we will, we will get a direction and then, uh, after.
You (Speaker 1):  Seeing that which is the most probable one then we can go to that service or we can go to that code or we can go to that component after seeing the most likely problem and then we can investigate that I think I think that I don't know that this will work or not and if the problem is not there then we can do the same for the second one and same for the third one like uh and there can be multiple causes of it let's say that there can be two uh two problems so we will check all of it like not all of it but there can be now we have to solve that so and let's say that uh Investigation process now so this way we will get the direction to investigate first of all a cloud what are we investigating here um like we are investigating see we will get first of all we will get the available evidence there will be an evidence which will be available if that evidence is available then we will first of all see that evidence and then uh.
You (Speaker 1):  Think of some causes from the history see we we can match this from the history and there will be some other metrics also we can uh probably link that to something like syntax or just just like that syntax error means that the code has some uh like uh no no it was a bullshit example sorry but there can be the linkage of it like linkage of microservices or anything like that and uh so we can see from the history and uh yeah uh then we can we will get some direction from the history itself and there can also be a thing that it's probably a new uh cause but that we will find it from the.
You (Speaker 1):  Uh testing itself that it is working or not so yeah this can be it.
You (Speaker 1):  If there's something cloud tell me that if we can add something or more because this is uh this is important question I think.
You (Speaker 1):  Because logs traces and deployment information is an information that we will directly get we will instantly get nah. So if we got the instantly for the further investigation first of all cloud tell me that what is that further investigation means like we will investigation what thing and if we do the investigation uh then uh which if first of all tell me the investigation then after the investigation do we will in do in the investigation we will find out the cause of it like we will go to that component or check the code or anything like that and then we will write the fix and then we will test it like there's some is there something like this uh just tell me that and if there's something just add it engineers identify the cause of an incident hmm but still needs to restore normal service which action should could resolve the problem hmm restore normal service what do you mean by normal service wait let me see that what I do mean by normal hmm uh oh so if we want the normal service that uh hmm We found the cause but we first of all need to uh do that see it depends on that what is the cause of it like if the cause is recent deployment then we can quickly roll back and then we can fix that deployment like let's say that we found the cause that is deployment most probably it will so it is the deployment one so first of all what we can do we can roll back the deployment to the previous version it will start working perfectly and then we can take our new deployment one new deployment changes and then we will write the fixes of it that what was wrong there and when we found the fix when we write the fix and then when we tested it then uh okay uh we tested it then the next time that the error should not come when we let's say tested it so if we tested it then we can apply the deployment into it so uh after we applied it then we can again do the deployment like see the problem was in the deployment now so if the problem was in deployment we roll back and then we check the deployment not checked it but write the fix for the deployment we check that then we update the version then we will again uh after after testing of course then we will again uh deploy it into that version and then see it for an for a particular amount of time we will monitor it that okay the same error or the other error which caused by that or anything wrong will come or not so this could be something like this a new deployment causes failure across an application man I'm tired hmm my throat Hmm a new deployment causes failure across the application hmm There's a new deployment which causes failures across the application hmm how could the engineering team return to the previous um return to the previously working version I think it will be roll back now I don't know about that because I have no background in devops but there should be roll back I think we first of all we saved it ठीक है we saved our uh we can do a thing that we can save our changes that we did uh for the new deployment and then we can do the roll back and then we can test it that changes now then we can uh we found that it is the deployment one so we roll backed it and then we can test those changes and then we can try not test it but we write the changes we write the fix for the changes and then we we test on the sandbox or anything like that and then again we monitor so same previous thing that I have said and.
You (Speaker 1):  Incident passes through several operational stages from detection to closure hmm what do you mean by closure here let me see uh Hmm Hmm Hmm Hmm Detection Oh closure means last hit hmm so an incident passes through several from detection to yeah means start to finish now.
You (Speaker 1):  How the responsibility move to another engineer or team how should responsibility move to should responsibility move to another engineering or team ah wait oh wait wait wait sorry I accidentally read the wrong question the question is that incident passes through several from detection to closure how would you define and track this life cycle oh how would you how would we define so this will be see detection then uh first of all checking it that its noise or not then it will be grouping of it like if there are multiple alerts coming that can come by the one cause so grouping it like if the error keeps coming then we will group it and then uh I think start the investigation then uh starting the investigation uh write the fix then uh checking it and then uh uh I mean testing it and then uh human approval if it passes if not we know that from the previous stages what we have to do like Claude also check the previous artifacts before you know answering this because if your context window is full then maybe there are some things that you can miss from previous artifacts so yeah hmm because I'm not answering all I'm not saying all of the things all complete life cycle that we have start defined previously so yeah that's why I'm saying it hmm so uh huh so we will we have to give the name now we can track this we can easily track this see we can have a an incident log one so we can have an incident folder or anything in the database and in that we can track our incidents and in that incidents we can track we can have our different different stages and in the different different stages we can define our each and every step we will first of all write it write what we did why we did when we did ठीक है and how we did see.
You (Speaker 1):  That five w's and one h now I think that is the thing why what who did it and how did it like these things we can we will answer it like five w's and one h that thing who did why did like this so we will for each incident and for each and every single step in detail we will save that uh oh wait uh track ana we have to track but Claude save this one um see I'm saying now we will uh track this save this one as well so track means track this life cycle we can track this by itself now I don't know if there's something else we can do uh Claude will tell but Claude this I think this was very creative that what I have just said that how we will save the information uh for the another engineers in future if they want to so huh save that answer as well and.
You (Speaker 1):  Track this life cycle we can track this by the current stage I think See defining Claude give them the aesthetic name I I think defining how would you define and uh define I think evidence collection and all of that investigation and things that we we know that just define it in and give them the aesthetic names and then track this life cycle how we can track track this life cycle so we have a status now in which current state we are we are in which state and uh ideally when we are tracking it should have previous states uh data of the previous state as well I think that uh so yeah this was my answer basically An incident cannot be resolved by the first engineers engineer hmm who investigates it अच्छा uh how should the responsibility move to another engineering See responsibility it can do a thing first of all it will tell it that okay he cannot solve it and it will basically give it all the steps he did and what not worked how he did it like every single thing that he did basically the thing that I have basically the thing that I have given to you uh that we will save the information that what he did why he did how he did every single thing uh in the notebook so an engineer who was investigating it he should have also that information so that he can pass to an another engineer so that another engineer doesn't repeat the same mistake the responsibility should move it like this so he give all of the data that he did all of the data about the things he did so that the another another engineer don't waste their time by doing that thing or if there is something wrong which he did then he can check into that so yeah like the full data that he did hmm oh man that was very good that was really really good I think really creative thing that I have discovered right now huh hmm and uh response and also yeah why the why behind why it stops and every single thing like basically everything that he uh hmm stopped why he stopped hmm.
You (Speaker 1):  Oh man let me drink some water。
You (Speaker 1): Alright, we are back.
You (Speaker 2):  Huh.
You (Speaker 2):  Shit, man.
You (Speaker 1):  Hmm.
You (Speaker 1):  So let's start our thought layer. Uh, not third layer, but—sorry—third part, yeah.
You (Speaker 1):  So, the third part is about observability and the fourth part is about operational tooling. Hmm.
You (Speaker 1):  So, okay, observability.
You (Speaker 1):  Engineers need to understand what happened inside an application after an error occurred. Hmm.
You (Speaker 1):  What information should the application record about the individual events? Hmm.
You (Speaker 1):  Inside an application, after an error occurred.
You (Speaker 1):  Wait, I need to understand this question now.
You (Speaker 1):  Yeah.
You (Speaker 1):  Hmm.
You (Speaker 1):  Ugh, shit.
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  Oh, so. See, I again said that for an individual event, what it should record.
You (Speaker 1):  The five W's and one H, and if there's something else—I don't know—what happened, why happened, how happened, when happened, every single thing. And also, yeah, oh, there can be something.
You (Speaker 1):  There can be two things. There can be two things.
You (Speaker 1):  We can record—no, not two things—we can have two parts of an incident. One can be that what one can be about the error that happened, and one can be about the fix that we—like, what we do did about it.
You (Speaker 1):  The error happened one also the error happened that the error happened part can can contain that what happened, why happened, and how happened. Like, the five W's and one H.
You (Speaker 1):  Basically. Five or six W's, I don't know.
You (Speaker 1):  So that can be for how the—that can be for the about the incident that happened.
You (Speaker 1):  Like, the alert that is the information about the error that happened. And then the next part can be what the application did, what the—what—what the AI SRE did.
You (Speaker 1):  So that that will be our basically that our steps, that what we did for that error. So in that part, we will record our steps, and basically our steps and all why we did five W's and one H.
You (Speaker 1):  For every single thing that we have did.
You (Speaker 1):  So we can record this these two things. So one will be about the error, like the information about the error, and it should—it will contain everything about the error that what happened, why happened.
You (Speaker 1):  In every single step as well. And what get—and the other information as well.
You (Speaker 1):  And same for the our steps one. So there can be two notebooks of different different notebooks.
You (Speaker 1):  It will be a hmm. Not the notebooks, but yeah, about an incident, about for one incident, there can be two parts.
You (Speaker 1):  Yeah.
You (Speaker 2):  Hmm.
You (Speaker 1):  And nice.
You (Speaker 1):  The 3.18 management wants to know how many requests failed during the previous hour. Hmm.
You (Speaker 1):  How many requests failed during the previous hour?
You (Speaker 1):  Hmm. Hmm.
You (Speaker 1):  What numerical measurement should the application expose?
You (Speaker 1):  How many requests failed during an previous hour? Wait.
You (Speaker 1):  I understand this question.
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  Oh shit, man.
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  Which number should the application keep counting?
You (Speaker 1):  Uh-huh.
You (Speaker 1):  Uh-huh. And make available.
You (Speaker 1):  Oh, how many requests? Oh, so our application—okay, so we were—see, we—our that notebook of about an error, we can add this one as well.
You (Speaker 1):  That it will count the metrics as well. That what—but the question is what numerical measurements.
You (Speaker 1):  So.
You (Speaker 1):  Can we— Oh yeah.
You (Speaker 1):  Okay.
You (Speaker 1):  So what—it can be the same how many requests first of all it can be that number and then the measurements can be I think CPU one CP usage and uh.
You (Speaker 1):  What can be the latency and after latency what can be latency after latency yeah there can be another one yeah load can there can be some if there is some numerical representation of load that it can also be load or something I don't know and
You (Speaker 1): So, uh, let's start.
You (Speaker 1):  This, I think.
You (Speaker 1):  Which question I did?
You (Speaker 1):  Hmm. Wait, I think the question was.
You (Speaker 1):  Huh, which numerical repre— huh. So this was the question.
You (Speaker 1):  So let's move to the next one.
You (Speaker 1):  I request passes through 5 different services. Hmm.
You (Speaker 1):  And the final returned an error. How could engineers reconstruct the journey of that request?
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  Wait, first I have to understand that question.
You (Speaker 1):  Hmm.
You (Speaker 1):  Hmm.
You (Speaker 1):  No, no, wait.
You (Speaker 1):  How could it reconstruct the journey?
You (Speaker 1):  So, uh, we have to reconstruct, na?
You (Speaker 1):  Journey of that record. So, see.
You (Speaker 1):  We can, uh, see, the most of the time the request will be like if the request is going through the application, it will be deterministic, na? So they have to reconstruct.
You (Speaker 1):  So means we have to show, na, our AI SRE will show that the journey, I think, I personally think that. So they have to reconstruct a journey.
You (Speaker 1):  So first of all, what happened in each of the service? How it happened, uh, when it happened, so the things like that, basically.
You (Speaker 1):  Again, that were what I have said previously. So for each of the service, we can, for each of the request, like for each of the service and each of the step, we can have this one, this log, like this information, for that request.
You (Speaker 1):  So after seeing that, the engineers can easily reconstruct the journey of that request, that how happened, what happened, when happened, and, uh, why happened, like the things like that, yeah. Basically, yes.
You (Speaker 2):  Simple answer.
You (Speaker 1):  Like, I mean, it can be, of course, it can be more, but right now I'm not seeing more of that answer.
You (Speaker 1):  So yeah, engineers have application logs but cannot determine how frequently a failure occurs.
You (Speaker 1):  Hmm.
You (Speaker 1):  See, we need first of all, we need the past data for it. Logs, I think logs just shows that what failed, right, and where failed.
You (Speaker 1):  I don't know about logs a lot, but it just shows yeah.
You (Speaker 2):  रुक जाओ।
You (Speaker 1):  हाँ?
You (Speaker 1):  आजा, आजा, आजा
You (Speaker 3): So yeah, uh, we need a lot of things besides the logs, because logs just shows that I think what error happened and very limited information about error only. But where it happened, how frequently it happened, the history, the code base, the deployment history, and other things as well we need.
You (Speaker 3):  In order to determine that what actually happened, like what is the cause of it.
You (Speaker 3):  Because one error can have—one error can be happened by multiple causes. And we have the error, but we don't have enough information that we can track down a particular cause, so yeah.
You (Speaker 3):  Hmm. Users complain that the application is slow, but the engineering team has no measurement to respond—measurement of response duration—which metric should be collected?
You (Speaker 3):  Latency, I think.
You (Speaker 3):  Application is slow, okay. Um, response duration metric, which metric should be collected?
You (Speaker 3):  Um, latency of returning the response. Like if I click and—like the time between my clicking and the response that comes.
You (Speaker 3):  So let's say that I clicked a button, so how quick the response comes to me? How quick something happens?
You (Speaker 3):  Let's say that I am using Claude, or I am using—let's say I am using payment app. So I opened—I click on—I click on a window, let's say, and a window should appear, nah.
You (Speaker 3):  So the time of appearing that after I clicked, should be collected.
You (Speaker 3):  The metric of that, yeah.
You (Speaker 3):  And application suddenly starts returning errors of 30% of the requests, which measurement should—would help establish the severity of the problem. Hmm.
You (Speaker 3):  Hmm.
You (Speaker 3):  So see, uh, see, it means there are some of the requests that it cannot catch, nah. So the load can be a lot of.
You (Speaker 3):  So how much load and how much requests?
You (Speaker 3):  Hmm, yeah, I don't know a lot about it, so which measurements?
You (Speaker 3):  So of course the latency, first of all. It will come and the load can come also.
You (Speaker 3):  So what that mean, that if there is—let's say that our app can handle 1,000 users, and there is 800 users now, but in that it is also failing. So it can happen that the load which was divided to 1,000 users may be the—it got—I don't know about that, it happens or not, but maybe that it got divided into a large to only one—only one user, so that's why.
You (Speaker 3):  I don't know about that, because I have no background in that, so I'm just taking guess here.
You (Speaker 3):  And also the CPU, and the usage, and all of the things. I don't know.
You (Speaker 3):  Yeah.
You (Speaker 3):  A service becomes unavailable because the CPU is saturated.
You (Speaker 3):  Which resource measurement full would help identify this condition?
You (Speaker 3):  CPU is outdated, nah.
You (Speaker 3):  Alright, so—
You (Speaker 3):  It can be CPU.
You (Speaker 3):  Is usage? I think memory of that CPU disk, or I don't know.
You (Speaker 3):  Yeah, if there is something else.
You (Speaker 3):  CPU is saturated.
You (Speaker 3):  CPU is saturated, so latency first of all.
You (Speaker 3):  Latency of one request, or I don't know.
You (Speaker 3):  And how much the CPU is getting used? How frequently it is getting—it is touching the 100%.
You (Speaker 3):  How frequently it is returning the errors when it needs—how frequently it, like, got—it like, you know what, more than 100%? Like it will not pass the 100%, but the load got even more than 100%, so it cannot just fulfill blindly.
You (Speaker 3):  So yeah, it has limit of 100%, so yeah. How frequently that happens?
You (Speaker 3):  And for, uh, which time of the day it happens, and—
You (Speaker 3):  If—huh, I think this. Yeah.
You (Speaker 3):  A background processing system accumulates thousands of pending jobs.
You (Speaker 3):  How would the engineers measure and detect this accumulation?
You (Speaker 3):  See, uh, see, if it is an alert, let's say that it is an alert or an incident, sorry, if it is an incident, how we can measure this? First of all, how many task that—sorry, how many.
You (Speaker 3):  First of all, how frequently and how much the.
You (Speaker 3):  Accumulation of background processes is normal? First of all, we need that.
You (Speaker 3):  And if it is passing that normal range, then we can detect that accumulation. And if it is passing that normal, let's say that we have a max—not max, but in some cases where the application was normal, like there was no incident or there was no nothing, we can—we will first of all calculate the—that most number, and then we will increase that number by a bit more, and then if the accumulation.
You (Speaker 3):  Of that pending jobs passed that number, then we can detect that accumulation. We can basically get the alert.
You (Speaker 3):  That, okay, something is wrong.
You (Speaker 3):  And.
You (Speaker 3):  How would engineers measure and—engineers how would—they will measure basically, see,.
You (Speaker 3):  Hmm, they will measure by number, I think. I don't know.
You (Speaker 3):  Huh.
You (Speaker 3):  Uh, hmm. So background pending jobs will also—some jobs, some jobs will be big.
You (Speaker 3):  Some jobs will be small. So big one, first of all, will be in queue, like the first number on the—on the top, big one, like which needs to be—this, this can be the ranking one, I don't know.
You (Speaker 3):  So yeah.
You (Speaker 3):  A failure begins immediately after a deployment.
You (Speaker 3):  What deployment information should be available to correlate the changes with the incident?
You (Speaker 3):  So first of all, deployment history, I think. And what changed?
You (Speaker 3):  What cause—I mean, what changed?
You (Speaker 3):  And timeline as well, like—
You (Speaker 3):  And, yeah, see, I don't know a lot about deployment, so yeah, I think that, but Claude will just extend it, and I will also learn about deployment in that. So yeah.
You (Speaker 3):  So the part, okay, alright, 10 more questions.
You (Speaker 3):  Operational tooling. An engineering team needs to collect numerical measure bands from its application and expose them for querying.
You (Speaker 3):  Which responsibility should it matter collection system performs?
You (Speaker 3):  Hmm.
You (Speaker 3):  What do you mean by expose them for querying? Wait.
You (Speaker 3):  Hmm.
You (Speaker 3):  Hmm.
You (Speaker 3):  Hmm.
You (Speaker 3):  So,.
You (Speaker 3):  So, huh.
You (Speaker 3):  Expose them for querying.
You (Speaker 3):  Oh, alright, alright, alright. So seeing the numbers, that platform is behaving normally or not.
You (Speaker 3):  So first of all, let's responsibility should be that it is, first of all, hmm.
You (Speaker 3):  See, obviously collecting.
You (Speaker 3):  Accurately it should collect the metrics accurately first of all. It should be the—and then,.
You (Speaker 3):  Uh, metrics collection system, nah.
You (Speaker 3):  It should have a timeline, I think, for collecting, I don't know, yeah, timeline can be it.
You (Speaker 3):  And, uh, enough metrics should be there.
You (Speaker 3):  Hmm.
You (Speaker 3):  Yeah.
You (Speaker 3):  What more can be? I don't know.
You (Speaker 3):  If there's something more which can be—
You (Speaker 3):  Engineers want to visualize service health.
You (Speaker 3):  Okay, error rates and resource consumption, which capability should they—oh, alright.
You (Speaker 3):  So monitoring dashboard, first of all,.
You (Speaker 3):  Hmm.
You (Speaker 3):  Capabilities should there, monitoring dashboard provide.
You (Speaker 3):  So cap—monitoring dashboard, first of all, if there's an error, error incident, it should first of all give them, and. Uh, with enough information as well, like the logs and all, with enough information, and it should be in—it should be integrated with our AISRE.
You (Speaker 3):  So it should have the capability to get integrated with our AISRE, and we will make sure that it happens.
You (Speaker 3):  And.
You (Speaker 3):  Hmm.
You (Speaker 3):  And enough, I think, collection of enough metrics as well. There can be—I don't know—whatever.
You (Speaker 3):  Oh, and yeah.
You (Speaker 3):  Capability and also, if there's something off, let's say the error rates are going too high, so it should be able to give us the alert, like give us the incident alert or anything like that.
You (Speaker 3):  Hmm.
You (Speaker 3):  And it should have proper information that what—when to send the alert. So yeah.
You (Speaker 3):  Hmm.
You (Speaker 3):  I think that there can be more—Claude will extend it. So yeah.
You (Speaker 3):  An organization operates multiple services and needs to reconstruct—oh, multiple services.
You (Speaker 3):  Reconstruct request journey across them, which instrumentation and telemetry standard would support this.
You (Speaker 3):  Operates multiple services.
You (Speaker 3):  Reconstruct.
You (Speaker 3):  Um, so, request journey across them.
You (Speaker 3):  Multiple services. Oh, alright, alright.
You (Speaker 3):  Which instrumentation and telemetry standard would—I think I need to understand the question.
You (Speaker 3):  Hmm.
You (Speaker 3):  Hmm.
You (Speaker 3):  So which instrumentation and talent?
You (Speaker 3):  So I said that it should record all the Ws and H for.
You (Speaker 3):  That—oh, so now, see, oh.
You (Speaker 3):  Alright, alright, alright. So it should have basically, I think, huh,.
You (Speaker 3):  So we have to also—I think, wait,.
You (Speaker 3):  Hmm.
You (Speaker 3):  Uh, I think the Claude should answer this question.
You (Speaker 3):  I cannot get anything into my mind. I feel like that I have answered this question, but yeah.
You (Speaker 3):  So the 31 is the organization already uses an external error tracking platform. How should the AISRE platform consume information from it?
You (Speaker 3):  How should it consume information? Means.
You (Speaker 3):  Basically we need to integrate it, nah. So if an error, say, let's say if an error occurs, first of all, what.
You (Speaker 3):  It—what information it can give about error. So what information AISRE will extract it from it, like what information will surely come from it.
You (Speaker 3):  So AISRE would get that, and timeline, and all of the information.
You (Speaker 3):  And how should—basically I think API or anything? It should not fail.
You (Speaker 3):  First of all, the integration should be like that if an error occurs, their—the evidence or anything, and like filtering it, or seeing that if it is noise or not. So that work should be—should get happened very soon, basically.
You (Speaker 3):  It should not delay a lot. So yeah.
You (Speaker 3):  32 is AISRE platform needs information from several operation—operational tools without depend—directly depending on the internal implementation. Yeah.
You (Speaker 3):  How should the integrations be designed?
You (Speaker 3):  So integration be designed means, see,.
You (Speaker 3):  So it means that AISRE needs the information which is—which that platform produces. We don't need to get into the code of it, right?
You (Speaker 3):  Like the code. So what—what—whichever what is produces, we need that information so we can basically—we need the result, right?
You (Speaker 3):  So how should this integration be designed?
You (Speaker 3):  Integration.
You (Speaker 3):  Internal implementation. How should the.
You (Speaker 3):  So—
You (Speaker 3):  Uh, yeah, right.
You (Speaker 3):  Don't know. Hmm.
You (Speaker 3):  Um, integration be designed. So we just need the result of it.
You (Speaker 3):  So we will just get the result. And enough information that we need.
You (Speaker 3):  We will not go into the internal. It will just be a connector type thing, right?
You (Speaker 3):  That we just need the information. So yeah.
You (Speaker 3):  अरे यार, यार, ओके।
You (Speaker 3):  Alright, alright. So—
You (Speaker 3):  The next part is practical scenarios. The deep part.
You (Speaker 3):  Oh, sorry, E part. So yeah.
You (Speaker 3):  Three incidents to model. Incident A is configuration regression or deployment changes a configuration value on application begins returning.
You (Speaker 3):  Huh. And incident B is code regression or deployment introduces a defect.
You (Speaker 3):  In application code. That causes previously working functionality to fail.
You (Speaker 3):  Incident C is insufficient evidence. The application fails but the availability telemetry is incomplete, does not identify cause.
You (Speaker 3):  So the question is, for each incident, okay, which information should platform collect before proposing a diagnosis? Which information?
You (Speaker 3):  Uh, so yeah.
You (Speaker 3):  See, first of all, logs metrics. And the deployment history.
You (Speaker 3):  About the deployment. What changed?
You (Speaker 3):  Like what changed? What did they changed?
You (Speaker 3):  If the deployment happens, like the latest deployment, the latest deployment, what changes they made and the history of it, history of the past history of the incidents that how frequent is the error? And if it is like, how frequent it is and about the error, what is the usual causes of it?
You (Speaker 3):  Like by seeing the history of course. So yeah, we need the history of it and on.
You (Speaker 3):  More what we need.
You (Speaker 3):  And we need the—basically other sources as well.
You (Speaker 3):  Um, so—uh.
You (Speaker 3):  Basically it. There can be more, I forgot, but yeah, I think that.
You (Speaker 3):  Hmm. And then also information we also need that need to find the cause, right?
You (Speaker 3):  So yeah. And ranking also.
You (Speaker 3):  Probability of it. Which information?
You (Speaker 3):  The probability also come. Let's say that we have collected enough evidences, then we will find the probability of it.
You (Speaker 3):  That what—what can be the probability of that incident? So yeah, we need the probability as well.
You (Speaker 3):  So that by that probability we can choose the most likely cause and then perform the diagnosis on that cause.
You (Speaker 3):  And then see that, okay, if that changed or not. Like if it fixed the problem or not.
You (Speaker 3):  So yeah.
You (Speaker 3):  The 34 is a hypothesis suggests that a recent deployment caused the incident, which observation would strengthen this hypothesis. So observations can be: first of all, if the latency—if the time between that.
You (Speaker 3):  Let's say that the deployment happens and immediately an error occurs. So immediately means after 1 or 2 minutes.
You (Speaker 3):  So if the timeline is very short, then it would basically strengthen our hypothesis.
You (Speaker 3):  And one can be that the error which comes—the incident which comes—it usually comes or in the past as well. It is very frequent that when we do a deployment, that's due to the deployment, that's why that particular incident came.
You (Speaker 3):  So that will be—so that incident is itself came from the deployment in the past history. So it is very frequent.
You (Speaker 3):  Like when the engineers do the diagnosis and when the engineers in the past used to see that they saw that, alright, so they used—they saw that, okay, this is the cause was deployment.
You (Speaker 3):  So that one. And one can be that.
You (Speaker 3):  The—huh, one can be that we—that we check the deployment one? Like we check the changes and that changes then we—when we observe the changes, that changes is getting linked with that incident.
You (Speaker 3):  So let's say that there is syntax error. No, no, not syntax error, but there is an error and then we see the—like the error is from the incident, of course, and then we see the deployment changes and when we see that changes, basically it is getting linked.
You (Speaker 3):  Like the changes that we did.
You (Speaker 3):  So that changes is getting linked with that error. So the changes are you getting now?
You (Speaker 3):  Yeah.
You (Speaker 3):  Hmm. Uh, so more can be—uh, yeah, this is enough, I think.
You (Speaker 3):  So the deployment happened immediately before the incident. Hmm.
You (Speaker 3):  Oh, it happened immediately before the incident. But the application logs show an unrelated database connection failure.
You (Speaker 3):  Which observation would contradict the original hypothesis?
You (Speaker 3):  What is the original hypothesis here? I have to see.
You (Speaker 3):  Oh, yeah.
You (Speaker 3):  Hmm.
You (Speaker 3):  Alright.
You (Speaker 3):  Hmm, hmm, hmm. I'm enjoying it now.
You (Speaker 3):  Oh, okay.
You (Speaker 3):  Oh, which—oh, okay, wait.
You (Speaker 3):  Huh. Hmm.
You (Speaker 3):  Yeah, alright, alright. So which observation?
You (Speaker 3):  Ah, which observation would contradict the original hypothesis?
You (Speaker 3):  See, the deployment happened immediately before the incident. The original hypothesis is this.
You (Speaker 3):  The deployment one, huh? The deployment happened.
You (Speaker 3):  So now, but the incident—but the application logs show an unrelated database connection. So now which are the more observation which would contradict the original hypothesis?
You (Speaker 3):  So see, again, I—as I said that frequency, that the alert which could happened, we will check the history of it and then we will see that, okay, when the—when that incident happened, what was the cause of it? So in the past, of course.
You (Speaker 3):  So if the—in the past, if the cause was not the deployment but another thing, then of course then we—it will strengthen the—then of course it will say that the deployment may be not the—is the cause. And also as I said, the linkage one as well.
You (Speaker 3):  So the previous—that previous things I said, same will be applied here.
You (Speaker 3):  And also the cloud will extend it. So yeah.
You (Speaker 3):  The monitoring provider becomes unavailable.
You (Speaker 3):  Hmm. During the investigation.
You (Speaker 3):  How should the platform proceed?
You (Speaker 3):  During the investigation, huh? See, see, during the investigation, but the monitoring provider gave us the information, I think.
You (Speaker 3):  So we have the information that we need. And we should be able to save that information from the—that we need from the monitoring provider, the information.
You (Speaker 3):  And we should able—we should be able to save that as well.
You (Speaker 3):  So we have the information, so we will continue. And if there is more information, that will come only by monitoring provider and we need it later, then we will basically wait or we will first of all see that if that unavailable, what—what does that unavailable mean?
You (Speaker 3):  That if that unavailable is for long, for longer period of time, let's say 2 days, 3 days, or 4 days, so we will hand off that. Because if we will hand off that incident.
You (Speaker 3):  Because see, we need the information in order to basically get the hypoth—give the diagnosis and test it. So if we need that information, if it is crucial, then—and if the wait is longer, then so we will hand off everything to the human with all the information that we have collected, with all that history or anything.
You (Speaker 3):  Everything that we have to. And that notebooks also, that two notebooks also that I have said.
You (Speaker 3):  So that about the alert one and about our steps one in the 5Ws and 1H1. So yeah.
You (Speaker 3):  Hmm.
You (Speaker 3):  It will hand off to the human. And if the wait is very short, so we will wait, of course, we will.
You (Speaker 3):  Wait, of course. And we will first of all try to retry and then we will wait, of course, if the wait is shorter.
You (Speaker 3):  For the short period. So yeah.
You (Speaker 4):  Who will your humans?
You (Speaker 3):  Ah, yeah.
You (Speaker 4):  Hmm.
You (Speaker 3):  An investigation has exhausted its evidence. So yeah, and also it will also—it will only—and it will only happen the things I have said if we—if there is an information which is needed during the investigation and which will be—which will be provided by a monitoring provider—monitoring provider later on.
You (Speaker 3):  Like it will come later. We cannot collect it before.
You (Speaker 3):  It will come later. So in that case only it happens.
You (Speaker 3):  Yeah.
You (Speaker 3):  So in 37 and when investigation has exhausted its evidence source, but still cannot establish a root cause.
You (Speaker 3):  Oh, oh, but still cannot—under which condition should it stop and escalate? So see, if—
You (Speaker 3):  Which conditions?
You (Speaker 3):  See, first of all, if our platform worked, the way that we wanted, but still after the evidence, it cannot find.
You (Speaker 3):  The root cause of it.
You (Speaker 3):  Under which condition? So see, if there are no more evidence sources, it—and if there is a crucial information that we needed, then that we not be able—that we are not be able—being able to find, we can ask the human.
You (Speaker 3):  And if the human says that they also don't have the information, in that condition it should hand off the information. Like in the investigation, sorry.
You (Speaker 3):  And like the basically diagnosis and hand off everything to human about—about that all the steps that why it stopped and all the information basically he have collected. So it should give it to the human and say that.
You (Speaker 3):  And also it should first ask that if they can provide that information shortly or not. Or they can even pause that.
You (Speaker 3):  Pause the investigation human can even pause the investigation and then find that crucial piece of information, then provide to the AISI. So that can also happen.
You (Speaker 3):  So but if nothing happens, so we can hand off everything to human.
You (Speaker 3):  And also there will be a time limit of that investigation. So if it is getting very, very—you know, late, so it should stop, I think.
You (Speaker 3):  Even if after a lot of investigation, a lot of evidence checking, and evidence got finished and after finishing it, there is a time limit which got hit. So it should stop, I think, and escalate.
You (Speaker 3):  And by the reasons are all. So yeah, that was my thinking.
You (Speaker 3):  Hmm.
You (Speaker 3):  All right. So we have completed this layer as well.
You (Speaker 3):  Yeah.