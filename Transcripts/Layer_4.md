Parteek saini (You): Okay, am I audible?
Parteek saini (You):  Uh, am I audible, am I audible? Hello, hello.
Parteek saini (You):  All right, so, uh, I'm going to start the fourth layer now. Hmm, how many questions?
Parteek saini (You):  34 questions in it.
Parteek saini (You):  I think it should be easy. All right.
Parteek saini (You):  So an engineer submits an incident to the platform. What sequence of operations should happen after submission?
Parteek saini (You):  So, uh, see, if after submission—let's say that we, uh, gave the incident to the platform—so first what it should do? First, uh, uh, sequence of operation, right.
Parteek saini (You):  So first it should—so our earlier thing was that it should first, uh, see that it is noise or not. But now, if an engineer submits it, so we know that it is a real incident.
Parteek saini (You):  So, uh, all right, that. And, uh, first of all, I am thinking about that: get the evidences and get the things which are quickest.
Parteek saini (You):  Uh, for example, uh, for example, check the, uh, quickest evidence, like logs, then deployment history, then, uh, also the history, like our major history.
Parteek saini (You):  But I am thinking about something here, I am thinking about that if the timeline of the latest deployment and, uh, the timeline of latest deployment and the incident is less, like, is very less, so no, no, no, no, no, no, no, no, no, no, so the firstmost thing should be the priority. So priority, uh, priority can be P0, P1, and P2.
Parteek saini (You):  So now if the priority, like, if we are it's it is urgent, let's say, so we need the we have, I mean, small time in it. So we can first, so, uh, it means the platform is facing some revenue down.
Parteek saini (You):  So we can do a thing: we first have to get to the previous version in high, uh, urgency, like if the urgency is high. So we will do it is, by the way, it is, it will only happen if the timeline of, uh, let's say that if the deployment, latest deployment time is very close to the incident that happened.
Parteek saini (You):  So we can do a thing: we can first check the rollout, uh, immediately. We can roll back, sorry, we can check the rollback.
Parteek saini (You):  And if the error get, uh, if the error get, uh, finished, then it means the problem was in deployment one. And then, uh, in then the later sequences are, uh, first of all, get that change, like the change that we did, or like the deployment one, and then fix it.
Parteek saini (You):  But the first thing should be that get to the platform to the safer version, the previous one, and then do the sequence, like, uh, sequence of fixing that deployment one, that re that change of code. Like, then we will, uh, collect the, we will do the investigation, uh, form the diagnosis, and, uh, but it was only if the deployment history is, uh, no, I mean, latest deployment is very close to the incident.
Parteek saini (You):  What if that, even if it close, what if that it, it, it was not the, basically, it was not the cause? So if it was not the cause, or the timeline, the deployment timeline is, uh, basically far away from the incident that happened, so now we first of all have to, uh, collect the evidences.
Parteek saini (You):  Wait, uh, so priority is set, and then after setting the priority and, yeah, if the priority is not, uh, like, if we, uh, also if, if the priority is, uh, not very big, and if the, like, if the priority is even P1, I think, P1 and P0 even, and the latest deployment caused it.
Parteek saini (You):  So, uh, and the, uh, like, not the caused it, but if the timeline is, uh, like, very similar, like, not similar, if the timeline is close, then we can, I don't know that we should roll back to the previous version or not, and then, uh, we should check that, uh, change of core, should we do this or should we do that without doing rollback. So I don't know about that.
Parteek saini (You):  So, uh, the sequence should be, let's say that we the deployment one is not the case. Like, if, let's say, the deployment one, uh, no, no, no, wait, let's say that the timeline of the latest deployment and the timeline of incident is far away, then we can do a thing, then first of all, uh, we have the evidences, like logs, then the history, like, the old of the evidences that we have, then we have to first of all investigate.
Parteek saini (You):  So first of all, what do we mean by investigation here? Investigation means that first we have to, we are collecting the evidences, we are collecting the relevant information, or we are, uh, saving everything.
Parteek saini (You):  So we are getting everything of that from the sources that we have right now. So all the relevant information we are getting.
Parteek saini (You):  Then after it, we are, uh, first of all, checking that is the evidence enough. And how do we check this evidence is enough?
Parteek saini (You):  We can do a thing, we can, uh, basically, see, diagnosis and cause. First of all, we have to find the causes, not the diagnosis, because diagnosis will come after when we found the cause.
Parteek saini (You):  And there can be many diagnoses. So first we have to find the cause, like, the real, uh, root cause.
Parteek saini (You):  So we can do a thing, we can, first of all, we can have multiple causes for an incident, like, basically hidden states in probability language, if you say. So we can have multiple ones.
Parteek saini (You):  So if we have multiple ones, we can do a thing that first of all we are checking that, uh, we have to check, look, not independently, but see, uh, basically the bias theorem in which we are getting the evidence, and then we are using the past history to rank those things into, basically, probability bias. See, so let's say that we found out that there are, how many, there are some mutually exclusive hidden states, basically the causes, which can cause this error.
Parteek saini (You):  So, uh, let's say that we found that, we found the hidden states, and then, uh, and we will find the hidden states by checking the history, I think. So after finding the hidden states, we basically have to check the evidences.
Parteek saini (You):  So when we will check the evidences and basically apply the bias theorem, I don't know that we should apply or not. I think, uh, I will decide it via Claude that Claude supports it or not.
Parteek saini (You):  So after getting the evidences, we can rank, like, basically one by one, of course, because getting the evidences is also expensive, and we can use information theory here. So whichever evidence can get us the most, uh, basically the most, uh, uncertainity reduction, most uncertainity reduction with over the value, like, which is the cheapest and which can reduce our uncertainity the most.
Parteek saini (You):  So we will check that evidence first. So basically the information theory one, and which can reduce the entropy, basically, per value.
Parteek saini (You):  And, uh, there are multiple methods of finding it, entropy, which is, I think, uh, KL divergence or GS divergence and a lot. But, but basically, first of all, we are discussing about our evidences.
Parteek saini (You):  So, yeah, when we get the evidences, we rank the hidden states, like, basically we are getting, we will not collect the evidences, all the evidences at one, no, we will not connect, collect that. We will, uh, first get the one by one with the method of that, and then check the past history, and then if an hidden state pass crosses a threshold, now the threshold decidation comes later, and if it passed, then we can basically, uh, found out the diagnosis of that particular cause.
Parteek saini (You):  Because we are now it passed the threshold, then we have to find the diagnosis for that cause. Now, when we found the diagnosis, uh, and we have to find the diagnosis in the most good way, because our diagnosis should not create the other problems.
Parteek saini (You):  Like, let's say that we fix the problems, but there are a lot other problems which, uh, might come out, so we have to focus on that as well. Then after it, we will check this in our sandbox environment to basically check that, okay, uh, whether we fixed the error or not.
Parteek saini (You):  And if we fixed that error, is there any other, uh, errors, or is there any other vulnerabilities which got introduced. So we have to check that, and if it got passed of it, then it will go to the human approval with all of the information, all of the steps, and all of the things that I have said to you earlier, history and all, to the human.
Parteek saini (You):  And if it didn't pass, it will basically again go to the, uh, diagnosis one, I think. Not the investigation, but diagnosis one, I think.
Parteek saini (You):  And let's say that it, uh, okay, let's say that it wasn't the cause, it, I don't know that what should we do if it turned out that that was not the cause of the problem, like, and so we can check the secondmost or thirdmost one as well, I think that, uh, but I don't know currently what should we do. Uh, so, yeah.
Parteek saini (You):  No, no, no, no, if it didn't turned out to be a cause, we can do a thing, we can get another evidence, I think. Uh, I don't know if we should get or not, but we can get it to reduce more uncertainty, basically.
Parteek saini (You):  So, yeah, this is my raw thoughts, I think, for the first question. I spent 11 minutes speaking about the first question, wow.
Parteek saini (You):  So the second question is, uh, monitoring systems send the same alert multiple times, how should the platform prevent duplicate in investigations? So, uh, we can group the same alerts now.
Parteek saini (You):  See, if we are getting, uh, same alert multiple times, so we can group this by, first of all, the timing. If we are getting the same alert, let's say we got the alert and our platform start the investigation.
Parteek saini (You):  So, uh, we can do a thing, we can, uh, basically get, uh, when we, uh, basically, uh, found a cause, found an incident, like, when we basically considered an incident, an investigation is going on. So if any another alert comes, so we can basically check that alert or compare that alert with our investigation, with the alerts that, uh, caused our, like, that is doing our investigation, like, that is the investigation is the byproduct of that.
Parteek saini (You):  So we can check with that errors or that incidents and that same alerts. So we can basically group it like that, like, same alert multiple times.
Parteek saini (You):  That's why, that's why I'm saying that. So I'm thinking about it, but if Claude had something good, so, yeah, it can basically tell us.
Parteek saini (You):  And we can be also, we can give each incident, uh, each investigation which is going on, or each incident an ID, basically we can compare it with the IDs, and basically we can compare. So, yeah, this was it, basically.
Parteek saini (You):  An investigation is created without sufficient context to identify the affected application, hmm, which information should be mandatory. So, uh, first of all, the information, uh, which basically give us at least direction, and the information can be logs, and the information can be the exact alert, uh, and, uh, past history is necessary, and, uh, also, hmm, the exact message that we got if the alert happened, and, uh, uh, yeah, things like that.
Parteek saini (You):  Hmm, the agent identifies three possible causes for an incident.
Parteek saini (You):  हाँ, ठीक है। How should these competing hypotheses be represented?
Parteek saini (You):  How should we represent it? So we can basically rank it.
Parteek saini (You):  See, if we found the three possible causes, and then we are getting the evidences and comparing it with the bias, and then, uh, we are getting the probability of it. So we can, uh, up to down rank it, like, the first incident and second, uh, incident, like, second root cause and third root cause, and then we can, uh, it should be represented.
Parteek saini (You):  So we see, for each root cause, we can, uh, give the reason that why it has this much probability and why it didn't have this much probability, like, why it, uh, it has exactly 37% probability or why it have X probability, and what evidences are against it, what evidences are support, supports it. So basically like that.
Parteek saini (You):  And, uh, huh.
Parteek saini (You):  Which evidences should we checked or not? Huh, yeah, this information for the 4.5, I think.
Parteek saini (You):  So the 4.6 is, the system has collected evidences, evidence, okay, and needs to determine the most likely root cause. Hmm, how should the diagnosis be generated?
Parteek saini (You):  See, diagnosis will be, oh, okay.
Parteek saini (You):  Oh, wait, okay, I misunderstood the previous diagnosis. Diagnosis is not the solution.
Parteek saini (You):  Diagnosis is the way that we are getting into the root cause, I think, yeah. Hmm, so see, if there any, see, first of all, we get the direction, basically, and the alert.
Parteek saini (You):  So first of all, we can first identify, uh, if we get the alert, let's say that we get the alert and we get the information which is free, basically, which is free, and we get it instantly, like, the alert type or anything like that. So we can first of all check the history that if this alert comes, then what are the hidden states and what are the possible causes, which, uh, possible causes which comes in the past, like, the past one.
Parteek saini (You):  Of course that, uh, the, of course the, there can be a new, uh, of course there can be new one as well.
Parteek saini (You):  Well, means there can be a new cause, but we don't know yet.
Parteek saini (You):  But we don't know that it is new or not, so, uh, it's worth, yeah. So let's say that we got some, uh, different, different causes that, that basically gets, uh, that basically arrives when this alert comes.
Parteek saini (You):  Hmm, so now, uh, what we can do, first of all, we can buy the information theory.
Parteek saini (You):  We will pick the value over money. Oh, sorry, uh, not value, huh, entropy reduced information, basically information gain over value, like, how much we are getting the information by, uh, how much, uh, means per rupee or per, uh, dollar or anything like that.
Parteek saini (You):  So we will, we are basically getting the most information in the cheapest cause. So we will pick the evidence like that.
Parteek saini (You):  So when we picked, then we in the, when we will compare it with the past and when this, uh, evidence was there, this specific evidence was there, what was the likelihood, like, what was the probability of getting each evidence, like, what was the probability that this, uh, particular state is there, like, this particular hidden state was there, or basically this particular root cause was there. So then we will get the, uh, oh, so diagnosis one.
Parteek saini (You):  So we are basically, yeah, diagnosis one, I explained, I think.
Parteek saini (You):  Needs to determine the most likely. So I have diagnosis, I hmm, so, yeah.
Parteek saini (You):  Do you have two hypotheses have conflicting support evidence, supporting evidence? How should the system evaluate and compare them?
Parteek saini (You):  I have to, uh, hmm, so there is an evidence, like, uh, we have conflicting evidence.
Parteek saini (You):  Okay, how should we compare them?
Parteek saini (You):  Evaluate. See, we will evaluate by, uh, we will first of all, of course, get the more.
Parteek saini (You):  But see, when we will, we get the evidence, first of all, we will check the past history about the evidence that we have, by collecting the evidence that we currently have, then that we don't have to spend a lot of time on. Then we will basically compare, uh, get the probabilities, basically.
Parteek saini (You):  And then if, uh, we don't found, uh, like, if the threshold is not crossed, then, uh, we will get more evidence, basically spend a little more, like, because evidence is not, information is not free, right. So we will collect more.
Parteek saini (You):  Compare them means that, uh, see, comparing them, that if we are, we will collect more evidence and see that which one supports which, like, how much, how much more evidence is support a particular state or, yeah. Of course, the edge cases can come that what if the 50-50 comes and what if the things like that, but we will see it later, I think that.
Parteek saini (You):  But if it should be considered, that Claude will tell, tell me. The AI cannot confidently identify a root cause, uh, how should the system represent an inconclusive diagnosis?
Parteek saini (You):  The represent, now, so it will first of all give, uh, first of all, it will give to the human everything that he does, like, every step, and that, uh, two basically parts of, uh, that I told you before, that two parts of 5W and 1H1.
Parteek saini (You):  So it will first give it human that and, uh, tell it that which evidences that he bought about, like, everything, how much time it took, and, uh, which, if there any evidence which is missing, and why it was not able to, uh, inconclusive diagnosis, whether the whole evidences are, uh, clear or not, or, uh, anything like that. So, yeah.
Parteek saini (You):  Whether if, uh, huh, all evidences are used or not, or which evidence was missing, or what did he observe, his observations, and what the, yeah, history is saying about, like, everything that which he has done in a most manner way and the most, uh, easiest way to read, basically organized way, yeah.
Parteek saini (You):  Huh, so 4.9 is, a diagnosis indicates that a code is, code change is required. Hmm, okay, so how should the system convert that diagnosis into a proposed patch?
Parteek saini (You):  Oh, wait, yeah, what the hell is this diagnosis means? If the diagnosis means the solution, uh, basically, like, get to the problem or what, what does diagnosis?
Parteek saini (You):  Huh, it is the system conclusion that what caused the incident, yeah. So the question is that, uh, indicates, yeah, how should the system convert the diagnosis into proposed patch?
Parteek saini (You):  Oh, so we got the problem, and then now we want to form the solution. So see, we can do a thing, uh, I think that, see, we have the, we can even check in the history that how if the case is similar and if the patch is similar and if the, uh, things are similar, that how it, it got done in the history, we can check that.
Parteek saini (You):  But, uh, if, I don't know that it will be inefficient or not, we can do a thing, or we can do something, uh, we can make two or three ways of fixing that, like, different, different ways, like, the different, different best ways, and then we can pick one, like, which is, uh, most efficient, and then which is, uh, basically fixing the error and which is not causing the other problem.
Parteek saini (You):  Hmm, because without testing, we cannot, uh, figure out that from that three or four which is the one. So, yeah, I'm thinking about it.
Parteek saini (You):  4.10 is, a patch has been generated, but its correctness is unknown.
Parteek saini (You):  So how should the platform test it? So how does the testing should be done?
Parteek saini (You):  Hmm, let's lie build not give a vague answer here.
Parteek saini (You):  See, first of all, we will check, the first thing that we will check is that whether the things it do to fix it is appropriate or not, and whether it should, uh, no, no, the first thing that we will check is that whether it solves that problem or not, or whether it stopped that, uh, alert, or, uh, whether it stopped an, uh, basically the error or not.
Parteek saini (You):  So first thing that will, and the second thing will be the quality test, that how much quality, like, which, uh, if there is any other, uh, things or problems that this can, uh, produce in the future, I think, because, uh, in the future, if there, let's say that there is a design problem, there is a code design problem, or which can later become a, uh, a bottleneck to something if we change or if anything like that. So that can be, and, uh, that can be the test
Parteek saini (You):  that it is not broking something. And also, and the same with the dependencies, that the, it is not, uh, breaking its, uh, breaking the things that depends on it, and, uh, whether it is getting, uh, or, yeah, and, uh, whether, uh, it can later, uh, cost us a lot or not, whether, or if we want to do any changes, how difficult will it be. So a lot of tests like that.
Parteek saini (You):  So I am thinking about this, and, uh, hmm, and these checks will be done after the fixing, right. So that can be, uh, see, I don't know that this will be done by LLM or not, I don't know, it can be deterministic as well, but I cannot tell right now because it's not, uh, you know, uh, cannot tell right now, I think, because I have no, not much experience in that.
Parteek saini (You):  So, yeah.
Parteek saini (You):  Claude, do not add that experience line in it, yeah. A patch has been generated, yeah, so this question is done.
Parteek saini (You):  The patch automated test, uh, passes the automated test, but could affect production.
Parteek saini (You):  All right. How should a human review and authorize it?
Parteek saini (You):  See, as I have said, human will look at the, first of all, the human should have, and human will have, I think, that much experience that when it looks at the steps of the AI, that what AI did exactly, and if he should be able to tell if there's something wrong, it should have that much of experience because we are giving everything, every thinking, every, uh, step. So if there is any step which is wrong, so human should, and if the human is, uh, experienced, he will
Parteek saini (You):  able to find out through his experience that this thing can cause problems in the future and how it can cause the problems in the future. So basically the human will review it like that because it will have all the, uh, roadmap and all the things that the AI does, and authorize it, it basically see all of the things, and if using his experience he can tell that the thing is correct, then he will basically authorize it. So, yeah.
Parteek saini (You):  The patch has been approved. How should the system platform execute the authorized operation?
Parteek saini (You):  So see, then what it can, it should do, let's say that it passed all the automated test is, uh, tests, uh, and, uh, human reviewed it as well. So, yeah, it also passed my test that I defined, and other test as well if Claude suggest more, uh, with different, different angles.
Parteek saini (You):  Also, Claude, do the, we have to do test different, different angles on the different, different angles, okay. So, yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  So, uh, huh, so how should the, so let's say that how, how should we execute? See, so then we will deploy it basically, I don't know that what should, uh, what will come after it.
Parteek saini (You):  So let's say that I think it, it will get then, uh, the change will be applied and it will be deployed, and then we will monitor it for a period of time that if it is causing another problem or if, uh, it is basically, uh, the alert is not fixed in the production because sandbox and production will be different.
Parteek saini (You):  So also the sand, we have to design our sandbox like that it is closest to the production. So, yeah, we will monitor it for a certain period of time and then we can basically, yeah, consider it as, yeah, the operation was successful.
Parteek saini (You):  So, yeah, I'm thinking about that. I don't know about this deployment and all a lot, so, yeah, I'm thinking about it.
Parteek saini (You):  A repair has been applied, but the service may still be unhealthy. Hmm, how should the platform verify recovery?
Parteek saini (You):  ਹਾਂ ਜੀ, ਹੁਣ ਤੁਹਾਨੂੰ ਆਰਡਰ ਵੀ ਨਹੀਂ ਚੱਲਿਆ। Hmm, how should the platform, uh, verify recovery?
Parteek saini (You):  See, uh, see, if, if we are saying that if it, it passes all of the things and, uh, now we have to see that it is working on the production or not, I have already said that we will monitor it after, after it goes to production. Hmm, and we will monitor it in with various, various angles that, okay, whether it is causing a different problem or not, whether it is sending any, uh, another alert which can be related to this or not, and the new alerts are
Parteek saini (You):  coming, is it linked, linked with that or not, proposed thing or not. So, yeah, things like that. An engineers, engineer wants to stop an ongoing investigation.
Parteek saini (You):  How should the cancellation work? See, first of all, for, uh, stopping an ongoing investigation, what can be the reason of it?
Parteek saini (You):  Either, uh, it found, human already found that what was wrong and they can fix it really quickly before the AI, so they stop the investigation, or whether AI is doing something wrong, I think. So, uh, hmm, so if, so first of all, it should, uh, have saved what he has done next, and if it is doing a task which is crucial or a change, if it is investigation, uh, if it is, let's say, if it is investigation, so it is basically finding out and, uh, collecting the
Parteek saini (You):  evidences and all of the things. So if all the parts of it, investigation that I don't currently know, if it is safe, if it, it is doing the safe things and stopping it will not result in any, uh, other breakage or any other things, then first of all, it should save everything, like, it will get saved, uh, side by side, of course. Then it will basically, uh, uh, give everything to the human if human ask for it, and then it can, it, it should first, huh, so
Parteek saini (You):  how should this cancellation work? So it will save everything and, uh, yeah, it will save everything, uh, and, uh, where the, does the, where does we stopped, it should save as well, and it should save the context that, that if we want to continue after it, then we can feed that content, uh, context or the AI should have that context, and then it can again continue from that point that it stopped. So, yeah.
Parteek saini (You):  An engineer needs to understand every action taken during an incident. How should the platform expose its timeline?
Parteek saini (You):  Expose it timeline, so every, in every decision that he took, it, it will expose its timeline. Every major or minor decision or every step that he is doing, it, it will be saving the timeline of it, I think that.
Parteek saini (You):  Exposing, yeah.
Parteek saini (You):  So, yeah, 15 questions are done, uh.
Parteek saini (You):  Nice.
Parteek saini (You):  Hmm, okay, now, so it's been 30 minutes and 5, 50, and, uh, ਹੁਣ ਸਾਰੇ ਲੋਕੀ ਪੂਰਾ ਕਲਾਸਮੈਟਿਕ ਸੋ so the next is non-functional requirements.
Parteek saini (You):  Uh, so the incident intake, yeah, the incident intake service becomes unavailable occasionally. Intake service, so, yeah, the service from which our AI SRE took the, uh, took the alerts, I think, yeah, incident intake service, yeah.
Parteek saini (You):  So if it is getting unavailable occasionally, what reliability target should it meet? So is it our?
Parteek saini (You):  So if it is becoming unavailable occasionally, it should quickly, we should have a, uh, first of all, quick backup of it. So if it is, we only applied one intake service, so it should quickly back up, uh, to another intake service.
Parteek saini (You):  We should not have only one. So after, so in that way, if, even if it, it is getting, uh, stuck in between, even if it, uh, getting occasionally unavailable, so in that way, uh, we can have a backup on it.
Parteek saini (You):  Reliability target should it meet. So, yeah.
Parteek saini (You):  And also if it is getting, uh, let's say, for a couple of seconds only, so we can wait till that.
Parteek saini (You):  If it, if back, applying the backup is getting expensive, I don't know in which terms, in time terms or anything, if it is getting expensive, then waiting for that much of time, then of course we will, uh, wait for it, like, if we are getting that much of it. And, yeah, also we will, uh, notify the human as well that this happened.
Parteek saini (You):  The next is the worker crashes halfway through an investigation.
Parteek saini (You): Audible lock here, uh, is it getting recorded now? Hmm.
Parteek saini (You):  हाँ, सो या, let's continue. So, what we were doing, uh, we were at which question?
Parteek saini (You):  Yeah, the worker— uh, worker crashes halfway through an investigation, how should the system recover without losing progress? So, yeah, see, at every decision and at every, uh, uh.
Parteek saini (You):  Wait, at every step it should first of all save it. Like, it— it should happen parallelly, that it's every step and every decision, and that five things, five W and one H, is getting saved parallelly, continuously, at every step.
Parteek saini (You):  Uh, in a database, in an independent thing, wherever. ठीक है, it should save, first of all. So it— then the system will never— you know, lose the progress, and then when it recovered, when our another worker will come and basically catch it, then it— it will have that context, and also.
Parteek saini (You):  It will get organized— organized in a very beautiful way. So our investigation, our basically context at that time which is having— see, we can do a thing, we can also make a context file, I think, in which the context which is— which is getting basically added continuously.
Parteek saini (You):  So we can basically also get, uh, add that into that also. Like, we can add this side by side as well, in the new information that we are getting.
Parteek saini (You):  Like, basically everything. So eventually the new worker can come and, uh, get that all things, and basically did not lose the progress, and it eventually catch up from that thing.
Parteek saini (You):  That is, I— that is what I'm thinking. बाकी, uh, hmm, post।
Parteek saini (You):  SQL becomes।
Parteek saini (You):  Becomes unavailable by several incidents are active. What should happen to ongoing investigation?
Parteek saini (You):  It should, uh, it should continue first of all. See, if at there should be at two databases in which we are saving.
Parteek saini (You):  The first will be in which we are saving our PostgreSQL. ओह, so if we are talking of— see, if we are talking about, uh, logging, like, collecting our information, then our information will get saved for our information and for our investigation steps. It— there will be— there can be two, basically.
Parteek saini (You):  One can be Postgres and one can be other as well. So if this get unavailable, we can basically, uh, in other one also it is also getting saved.
Parteek saini (You):  So in— it will basically continue in logging into another one, and when the Postgres will become available, then we can basically do a checking step also that— that if there's something which is not in PostgreSQL, that it is in second database, then it— it will add it as well. So something like this.
Parteek saini (You):  For our steps. But if we are talking about our evidences, if we are talking about collecting our evidences or other things, so we can do a thing, uh, we can do a thing as we are doing the investigation, nah.
Parteek saini (You):  So if Postgres gets unavailable, the steps which don't require Postgres and which don't depends on the steps that require the PostgreSQL, that can be, uh, continue, I think.
Parteek saini (You):  For example, if the Postgres— let's say that it gets got unavailable, so the step, the next steps which were— which was depended on the Postgres, now it cannot be done. But the steps which can be done without the PostgresSQL and that are not dependent on the steps which depends on the PostgresSQL, so that can continue.
Parteek saini (You):  And also, if the unavailable one— if the unavailable one, if they are— it is long, it is a longer period, I don't know which period should we take, but yeah, if it is longer, then we can basically alert the human and after— and if it— if it is short, like, let's say 1 to 2 minutes, then we— we will basically we can wait, but if it is longer, if the cost of human doing it will be less at that point, so we can basically hand off all of the things to the human. After all of the things, that without that post— without the steps, that are not dependent on anything, which depends on the PostgresSQL, that are done also.
Parteek saini (You):  So we are basically, when we reach the point where we are doing nothing, but only do— waiting for this, and if at that point, if the timeline of, uh, waiting— timeline of, I mean, so we can set a— yeah, if, uh, yeah, this one, this unavailable one, if it is getting, uh, if it is longer, then the— the period.
Parteek saini (You):  That the human— if the human catch up, it will be faster, then we will be hand off to the human. So it will do— it should do something like this.
Parteek saini (You):  So yeah, monitoring, detects an incident.
Parteek saini (You):  But the platform takes several minutes to acknowledge it. How should the acknowledge— acknowledgment latency be measured and bounded?
Parteek saini (You):  See, the acknowledgment latency, first of all, it is measured that when the incident, uh, when the monitoring detects an incident and when it got available to the— to our AIS, sorry, like, when the time it got available and the time our AISRE, like, start to basically catch it or something like that. So the time of an incident detected on, uh, monitoring one from this time to the time it start its first step or to the time it, uh, start its first step or basically acknowledge it.
Parteek saini (You):  So the time through this, we will, uh, calculate the latency. हाँ, so we— through this, we will calculate the latency. Bound.
Parteek saini (You):  So bounded we can add a hard limit. See, we can do a thing, we can do, uh, some things which will— which will.
Parteek saini (You):  Direct— which directly cause. We will do intentional this.
Parteek saini (You):  We will intentionally do some things which are worst and which can—
Parteek saini (You):  Uh, which can basically, uh, increase the latency. And which can happen normally also.
Parteek saini (You):  So let's say that there is a thing which can happen normally without any human interven— human intervention. So if that thing happens, the latency can be increased.
Parteek saini (You):  So we will, first of all, find that type of task, uh, find that type of— sorry, things. So that things we will do intentionally and then we will calculate that what is the maximum latency that if these situations comes or if these situation which we don't have usually control of, if these comes, then, uh, and if the latency is— so then we will calculate the latency.
Parteek saini (You):  And then if it is not much, like, if it is, like, if it is getting 10 minutes or so, then we will obviously, uh, call out to human. But I don't know.
Parteek saini (You):  But if it is not much, basically it is increasing the latency in, uh, milliseconds, I think, or in seconds at least. If it is getting— so we can extend it a bit more, like, and then we can, uh, tell— we can basically set that at, uh, set that our bounded— bounded limit.
Parteek saini (You):  So yeah, this thing, I am thinking about it.
Parteek saini (You):  The 20th question is an investigation continues consuming resources indefinitely. What maximum execution duration execution duration should be enforced?
Parteek saini (You):  Wait, I have to understand this question.
Parteek saini (You):  Hmm.
Parteek saini (You):  All right.
Parteek saini (You):  All right.
Parteek saini (You):  हाँ, so See, see, see, see. So let's say that it will depend on the incidents also.
Parteek saini (You):  So, uh, we will basically do a thing, we will— we can classify, first of all, our incidents. In different, different types.
Parteek saini (You):  And then for each type, we can, uh, For each type of incident, we can have a maximum limit for a human doing that task. For, like, like the minimum, sorry, uh, like in minimum time, the human is doing that task.
Parteek saini (You):  Hmm.
Parteek saini (You):  So, uh, depends on the— basically, see, we will classify— we classify the incidents in different, different groups. And then in that particular group, if the human is bas— what is the averagely?
Parteek saini (You):  And not average, but what is the minimum time the human will fix it itself? Without the AISRE, of course.
Parteek saini (You):  So after seeing— so that can be our hard limit. So not that, but we, uh, basically half it, uh, or yeah, basically divided by— not half exactly, but divided by 0.
Parteek saini (You): 8, I think.
Parteek saini (You):  Or divided by half. So I think that— I am thinking that it could be more as well.
Parteek saini (You):  If we are taking— so if we are— we divided by half. So that can we set our limit.
Parteek saini (You):  I think. Because, uh, so I am thinking like that.
Parteek saini (You):  So basically it can be other thing as well. But yeah, because ultimately we have to prove— or ultimately we— our platform should be very faster than humans.
Parteek saini (You):  So yeah.
Parteek saini (You):  The question 21 is, uh, an incident triggers—
Parteek saini (You):  Yeah.
Parteek saini (You):  So—
Parteek saini (You):  Fuck, man.
Parteek saini (You):  Mm-hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Okay, uh, and— hmm.
Parteek saini (You):  So an incident triggers hundreds of model calls.
Parteek saini (You):  An incident triggers hundreds of model calls. An unexpectedly increased cloud bill.
Parteek saini (You):  What expenditure limit should be enforced?
Parteek saini (You):  See, first of all, there should be, uh, at every, uh, at every incident, first of all, I think we have to set—
Parteek saini (You):  A limit, I think. We can set a limit in every— see, it's depend on the incident, first of all.
Parteek saini (You):  If we cannot just say that we will take the biggest incident and we will have the, uh, we can set our, uh, model calls in according to that. Because incidents are small also.
Parteek saini (You):  So basically we will, first of all, hmm, so we will, first of all, classify the incident again. Then after the classification, for each incident, like, for each incident under the classification, we can set a maximum limit.
Parteek saini (You):  I am thinking that. So the bigger incident can have bigger ones.
Parteek saini (You):  And, uh, the smaller incidents can have the limited number of these.
Parteek saini (You):  Model calls, I think.
Parteek saini (You):  And basically I think we have to do the experiment of it. We can only, uh, do the experiment.
Parteek saini (You):  Like, I— I am not— I don't know that where exactly we— we can get, but I am thinking that we can do experiment of it to basically find the maximum, uh, and minimum of every case. I am thinking that.
Parteek saini (You):  So, uh, so I mean, the hard limit that we will set. Hard limit, I think.
Parteek saini (You):  So first, I think we have to, uh, own it, or we— we can run it in our— without limits. And then we can set it— set the limits.
Parteek saini (You):  We can— we can first set the— we can first not set the limits when we don't have a lot of incidents to set. When we get a lot of data, then we can find out that, okay, what hard limit then we can, uh, do in that.
Parteek saini (You):  Several, uh, incidents arrive simultaneously. Hmm.
Parteek saini (You):  How should the system manage the concurrent investigation?
Parteek saini (You):  Hmm.
Parteek saini (You):  So—
Parteek saini (You):  See, first of all, by our GPU. Let's say that we— uh, very efficiently we set our inference service of our GPU and everything like that.
Parteek saini (You):  Let's say we done it very, uh, efficiently. So there should— there will be a number.
Parteek saini (You):  There will be a number of incidents that we can handle basically.
Parteek saini (You):  So we can hand— in parallel, of course. So there will be a number of incidents.
Parteek saini (You):  Then we can handle in parallel.
Parteek saini (You):  So if— let's say— let's just say an example. I am just thinking example.
Parteek saini (You):  It's not the hard limit. Let's say there is a limit of 50 investigations.
Parteek saini (You):  So we can handle 50 investigation parallelly our GPU and our other things are set like that.
Parteek saini (You):  Uh, and so if— even if after that an incident comes, basically we can set a queue mechanism that in the queue basically—
Parteek saini (You):  Uh, in the queue there will be, first of all, a ranking-wise. So let's say in the queue incidents are getting, so it will get ranked.
Parteek saini (You):  It will basically set by rank. So yeah.
Parteek saini (You):  High priority ones in the different, and it will go first. And things like that, basically.
Parteek saini (You):  So I am thinking like that.
Parteek saini (You):  The 23 is application logs.
Parteek saini (You):  Contain customer information and.
Parteek saini (You):  Credential. Hmm.
Parteek saini (You):  All right. How should the platform protect sensitive information?
Parteek saini (You):  See, a filter. See, if there is log, we can have a thing, uh, if application— if we can do this only, then we can do this.
Parteek saini (You):  Let's say the incident occurs, so we can set up a system which can prepare a copy of this application logs, like a copy of it, and then remove everything which is, uh, which is basically sensitive. So before seeing anything, before it reached, or before the investigation, that, uh, that will be done by our agent, we can do something like this.
Parteek saini (You):  That another agent, or another, uh, deterministic layer is there, that before that will only see, like, that will only, uh, look at the— its copy with safe, like, a safe copy. The agent— the agent itself not doing this.
Parteek saini (You):  There is a separate deterministic thing which is, uh, which is basically fil— which is basically making a copy of it and in that copy it is removing the sensitive information. So we can— we— we are also retaining the original information in the— in the basically company's database.
Parteek saini (You):  And we are also not, uh, dealing with any deletion or, uh, also the privacy concerns or anything like that. So yeah.
Parteek saini (You):  The database is corrupted.
Parteek saini (You):  And the team needs to restore operations.
Parteek saini (You):  Hmm. What recovery guarantee should be received?
Parteek saini (You):  I have to see.
Parteek saini (You):  Uh, oh man, there are a lot.
Parteek saini (You):  Of sideshows. Nice.
Parteek saini (You):  Oh, oh, wait. In which question I was?
Parteek saini (You):  I was in, uh, which question?
Parteek saini (You):  Uh, ah, in this, nah.
Parteek saini (You):  In 24th question I was. So—
Parteek saini (You):  See, uh, I'm thinking about it.
Parteek saini (You):  Hmm.
Parteek saini (You):  So if there's something— the database got corrupted, so—
Parteek saini (You):  Uh-huh. So see, let's say that— so we can even classify the data.
Parteek saini (You):  Let's say if the— if the restoring, or if the setting up database, or setting up information in the data is expensive in a way that it never get corrupts, or something like that. So let's say that it is very expensive.
Parteek saini (You):  And even expensive than human doing it, or saving it, or anything like that. I don't know now.
Parteek saini (You):  So if it is, then we can do a thing. We can classify the data into a.
Parteek saini (You):  The most important and the most important basically to reverse engineer or, uh, things like that. I am think—
Parteek saini (You):  So yeah.
Parteek saini (You):  So I think— but, uh, okay, this doesn't— this is not making sense. So see, we will— we have to set up our database, or we have to set up things like that.
Parteek saini (You):  Then we— that we can at least recover the most important things. We can give the guarantee that the most important things, like the step and the reasoning, can be, uh, can be restored.
Parteek saini (You):  So I'm thinking like that, uh, so yeah.
Parteek saini (You):  A complete platform failure occurs. Mm-hmm.
Parteek saini (You):  How long can organization tolerate the platform remaining unavailable?
Parteek saini (You):  How long it can be— see, it's— first of all, it depends on the timeline. Let's say that there is an e-commerce platform and there is a festival come.
Parteek saini (You):  So in that, they definitely need the platform because, uh, they can be— if any— anything happens with the service, we have to quickly, uh, get to— get it to work. So they need it.
Parteek saini (You):  So it also depends on the timeline. It also depends on the date and anything.
Parteek saini (You):  It also depends on the time. I am saying time, sorry.
Parteek saini (You):  Per day time. So per day, there will be a time in which there are a lot of users.
Parteek saini (You):  So in that case, there should not be a lot of, uh, there should be— if there's any alert, so we— we will be able— we should be able to fix that quickly, very quickly. So hmm.
Parteek saini (You):  So we will try our best that our platform doesn't get, uh, doesn't get failed in that incidence. And how long can the organization told the platform remain unavailable?
Parteek saini (You):  Hmm.
Parteek saini (You):  How long it can take? Yeah, I suggest— I think, uh, I think depends on the time and all that.
Parteek saini (You):  I have— I have already said that.
Parteek saini (You):  So I cannot just give the hard limit. So yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  Engineers cannot determine why investigations are slow. Which performance measurements should the platform expose?
Parteek saini (You):  Performance measurement, nah. So yeah.
Parteek saini (You):  First of all, uh, which performance measurement should the platform expose?
Parteek saini (You):  Hmm. I need to understand this question better.
Parteek saini (You):  Uh, hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  So it's simple, nah. We will, uh, so see, let's say— oh, all right, we can do a thing.
Parteek saini (You):  For every incident, we can have an ideal timeline. See, we can classify the timeline also.
Parteek saini (You):  See, we— after classifying the incidents, we can even have the timeline classification for that particular incident. So for a particular classification of an incident, we can have a particular, uh, classification of late, early, or ideal time, like this, like this classification for the timeline.
Parteek saini (You):  Per classification of incident. See, the— let's say that incident is get— get classified, can get classified into three ones.
Parteek saini (You):  The big incident, small incidents, medium incidents. It's just an example.
Parteek saini (You):  I don't know. It should be classified in big, small, or not.
Parteek saini (You):  It can be more also. So I'm just giving an example.
Parteek saini (You):  So if it get classified like that, now there's timeline one. So then, uh, after classifying it, in each classification, in each classification part, there should be the timeline classification as well.
Parteek saini (You):  Timeline classification means I am in that whether the investigation or the step is take— is getting— each and for each and every one, I'm saying. For each and every one.
Parteek saini (You):  See, for the— for the investig— for the investigation execution and for everything. I'm saying that.
Parteek saini (You):  Let's say that incident comes and then we have to classify it in— into the incidents and then we have to do the investigation that we have to do the execution. Things like that.
Parteek saini (You):  So for per— per thing. So like that.
Parteek saini (You):  Per— uh, per incident classification, per step of that, uh, incident, we should have— we should have a classified timeline as well. That— and that will be different from— different from each and every one.
Parteek saini (You):  Like for another classification, it will be different. Like if you— Claude, if you can get it, this is— I think this is good point, but I don't know if it is good or not.
Parteek saini (You):  But I am feeling that it is good. So, uh, after that, we can have— we can set an, uh, and we will basically get the values by getting the data when we will basically run this in the— in a particular organization.
Parteek saini (You):  So for each step, in each classification, for each step, we— we will have different— different time classification of that the step, the— or the time that it took is it late, is it early, or is it ideal. Like things like that.
Parteek saini (You):  I don't know the classification how exactly should be occurred, but I'm just giving an example. For investigation, it— the classification will be different.
Parteek saini (You):  For execution, it will be different. For testing and things like that.
Parteek saini (You):  And for the second classification of the incident, that classification, of that classification, that incident, of that incident, like the incident under that, it— it's different— different steps. It should have different classification.
Parteek saini (You):  Each step should have different classification. So I'm thinking like that.
Parteek saini (You):  This will be good, I think.
Parteek saini (You):  So that also that if we can do a thing, if it is getting simultaneously, if— if it is getting late, uh, if we are receiving the late investigations, or if we are receiving the late executions, frequently, more frequently, it is not— if it is not touching the ideal. If it— it is getting frequently, then, uh, basically it will help us for the maintenance as well.
Parteek saini (You):  We can basically know that, okay, ISRE, AISREs, this classification, the ideal time should be this. But it is getting late frequently.
Parteek saini (You):  So now there's something definitely wrong with the AISRE. So in this way, we can basically manage it really intelligently.
Parteek saini (You):  Oh, nice.
Parteek saini (You):  Hmm. Yeah.
Parteek saini (You):  Oh. So—
Parteek saini (You):  Now the 27th one, right?
Parteek saini (You):  Hmm.
Parteek saini (You):  Ha. So yeah.
Parteek saini (You):  Nice, man.
Parteek saini (You):  I'm doing good, I think.
Parteek saini (You):  Hmm.
Parteek saini (You):  So an external dependency becomes degraded. An external dependency becomes degraded, but is not completely unavailable.
Parteek saini (You):  Hmm.
Parteek saini (You):  How should the platform respond?
Parteek saini (You):  It should use— it should basically retry it. See, first of all, it should, uh, notify the person that, okay, let's say that we— first of all, we have to know that, okay, is it unavailable?
Parteek saini (You):  Like it's not completely degraded. It— it's unavailable.
Parteek saini (You):  So let's say that our platform is trying to, uh, do a task. Like trying to get the information through an external platform.
Parteek saini (You):  Let's say that. So it— it will not just try once and, uh, after trying one time, it will, uh, show it failure.
Parteek saini (You):  That I tried one time, it— it gets a failure. No.
Parteek saini (You):  So now for each and every one, first of all, it is for each and every one as well. So for different— different components, there should be different— different— uh, first of all, timeout, uh, limits, or try it limit.
Parteek saini (You):  So let's say that there is a component we can set a maximum tried limits for it. Specifically for it.
Parteek saini (You):  Not— not one for everything. Specifically for it.
Parteek saini (You):  Because we— we know the nature of it. So even the first time it gets, uh, it got, uh, you know, uh, it doesn't response in the first time.
Parteek saini (You):  So the third time or fourth time, or, uh, by reaching its maximum, that time, uh, it can basically give us, uh, basically give us the information. And it— it should basically record that as well.
Parteek saini (You):  That how— how much tries it did. And also it— it should notify the human as well that, okay, this is going something.
Parteek saini (You):  I fetched it, but I have to try this much.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  All right. B part is also complete.
Parteek saini (You):  Nice.
Parteek saini (You):  Oh, how much— okay, this much question. Okay.
Parteek saini (You):  So now the C part. For every question in this part, propose a value explainer, rationale, and mark every unmeasured value as provisional.
Parteek saini (You):  Okay.
Parteek saini (You):  An engineer submits an incident and expects an immediate response. Okay.
Parteek saini (You):  Uh, what should the API intake? The p95 latency.
Parteek saini (You):  Okay, I have to— I have to, uh, first of all, need to know that what is it.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Oh.
Parteek saini (You):  See, uh, immediate response. See, as we said that the evidence is that it has currently, like, in no time, uh, it basically it will recommend a direction, I think.
Parteek saini (You):  So that is the response, nah. So the p95 latency, uh, should be, I think— I think, uh, 5.
Parteek saini (You):  Or maybe 10 seconds. Maybe.
Parteek saini (You):  5 to 10 seconds. I'm giving a range.
Parteek saini (You):  I'm not giving a hard— hard value.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  But I don't know. Yeah.
Parteek saini (You):  See.
Parteek saini (You):  The incident is accepted, but, uh, it's— it's processing even takes—
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  The incident is accepted, but it's processing event.
Parteek saini (You):  Takes too long.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. So yeah.
Parteek saini (You):  But it's processing takes, uh, wait, wait, wait. It's rationale.
Parteek saini (You):  Was I forgot to, uh, mention the rationale of the previous question?
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. So yeah.
Parteek saini (You):  Hmm.
Parteek saini (You):  Uh, it's for what was my, uh, my rationale. So see, uh, I was— I was thinking that, see, if we have— first of all, we should get a direction.
Parteek saini (You):  No. If we have the direction, uh, by the available, uh, basically, with the available evidence, we first of all have— should have the direction.
Parteek saini (You):  Direction, basically, that 4 or 5 maybe hidden states. I don't know.
Parteek saini (You):  The— by the current evidence. So we have the direction.
Parteek saini (You):  So it's response should be, I think, 5 to 6 second. I don't know.
Parteek saini (You):  5 to 10 seconds. This range.
Parteek saini (You):  So yeah. The incident is accepted, but it's processing event takes too long.
Parteek saini (You):  Okay. Uh, okay.
Parteek saini (You):  Hmm.
Parteek saini (You):  But it's processing event takes too long. To become available to workers, what should the event publication— see, no.
Parteek saini (You):  Very, very less. See, it should be— I think it should be in 1 second.
Parteek saini (You):  1 or 2 seconds maximum. Yeah.
Parteek saini (You):  So our model— well, it should be, nah. It should be in milliseconds, but— hmm.
Parteek saini (You):  Let's keep 1 second, I think. If millisecond is provisional, so yeah.
Parteek saini (You):  Like, it is provisional. Basically, everything is provisional.
Parteek saini (You):  We have to test it.
Parteek saini (You):  Ideally, in different things. So yeah.
Parteek saini (You):  A model provider occasionally takes several minutes to return a response. Hmm.
Parteek saini (You):  Oh. What maximum model call duration should be allowed?
Parteek saini (You):  See, uh, see, see, see. For— now we can also do a thing.
Parteek saini (You):  We can— I got an idea as well. So see, for each classification— let's say an incident comes— so for each classification, we will have a— so let's say that if we have different, different classification for an— for an incident.
Parteek saini (You):  Like, for not an incident, for— but for the incident, so we have the classification. So for each— in each classification, an incident will have different, different— as we said, different.
Parteek saini (You):  Different, uh, model calls, I think. So yeah.
Parteek saini (You):  In investigation, there should be— so yeah, yeah, yeah. See, see, see.
Parteek saini (You):  In investigation, there will be different, different model calls. Like, what if the investigation is of different— uh, there is a step which is a different step from other investigation.
Parteek saini (You):  So that takes a bit longer. So we— we can have a different, different— we can have classification for, uh, that as well.
Parteek saini (You):  Basically, uh, huh. We can have classification for the model calls as well.
Parteek saini (You):  So that is, uh, huh. Because model calls can also be different in investigation.
Parteek saini (You):  It can be different in execution, I think. I don't know.
Parteek saini (You):  Right now. So yeah.
Parteek saini (You):  It can be different in investigation. In investigation, it can have different, different model calls.
Parteek saini (You):  Like, one can be, uh, big model call. Uh, one can be small model call.
Parteek saini (You):  So right now, I don't know exact classification, but I'm thinking like that. So by according to that, I think, uh, we should set it like that.
Parteek saini (You):  We should maximum model call duration. We should set it through that investigation.
Parteek saini (You):  So right now, I will not currently give a number. Uh, let Claude give.
Parteek saini (You):  No. I think we— even Claude should not give the number.
Parteek saini (You):  Exact number. Because it's a good idea.
Parteek saini (You):  And I think we have to test it. Basically.
Parteek saini (You):  Not ex— we will not give exact number to it.
Parteek saini (You):  So even if Claude just give it an exact number. So later we will test it.
Parteek saini (You):  So even if you're getting— Claude, if you— even if you're getting that 40, I'm saying. So it was a good idea, I think.
Parteek saini (You):  But it can be false also. Uh, yeah.
Parteek saini (You):  A model.
Parteek saini (You):  Returns malperformed output several times for the same incident. Hmm.
Parteek saini (You):  How many model attempts should the platform permit?
Parteek saini (You):  Hmm. See, if— first of all, let's say that if the output— if the output is getting different.
Parteek saini (You):  Let's say that— that the even after restarting, the output is malperformed at a same. Then it— it should stop.
Parteek saini (You):  First of all, that should not even happen. Because we are getting— we are giving— we are— we literally said that it should have the context of it.
Parteek saini (You):  If it is going again to the investigation or diagnosis or execution. So it should have the context of it.
Parteek saini (You):  First of all. So it should not happen that the same thing.
Parteek saini (You):  So yeah. Same thing will not happen.
Parteek saini (You):  So if it is even different, there— there can be the malper— there can be a malperformation in input itself. So even after, I think, 2 of the things.
Parteek saini (You):  Uh, I think of 2— 2 model per.
Parteek saini (You):  अच्छा। Oh. So the model.
Parteek saini (You):  Oh. It's the model.
Parteek saini (You):  It's not the our AIS. Sorry.
Parteek saini (You):  It's the model, I think. The Claude and OpenAI, I think.
Parteek saini (You):  So I think the model attempts. See, we can do a thing.
Parteek saini (You):  Uh, we can— first of all, uh, let's say, um, hmm. We can try with different, different prompts, nah.
Parteek saini (You):  So let's say that we have, uh, Output is also depends. See, output also depends.
Parteek saini (You):  On the input. Like, for which input.
Parteek saini (You):  For which input we are giving. Which output we want.
Parteek saini (You):  So it— it will also depend on that. So we can do also classification, I think.
Parteek saini (You):  We can do also for that. Uh, for that output, I think.
Parteek saini (You):  So we can set it like that. But, uh, yeah.
Parteek saini (You):  I think 3 or maybe 4. No, no.
Parteek saini (You):  Ah. 3 maybe. Yeah.
Parteek saini (You):  We can set it 3. I don't have much stronger reasoning for it.
Parteek saini (You):  So yeah. Let's set it 3.
Parteek saini (You):  Hmm. And.
Parteek saini (You):  Approval request. Uh, and approval request.
Parteek saini (You):  Remains unanswered for several days. Hmm.
Parteek saini (You):  Hmm.
Parteek saini (You):  Hmm. How long should an approval remain valid?
Parteek saini (You):  See, if the approval is not getting, it means the human. So see, uh, by the severity.
Parteek saini (You):  See, if the incident is very severe. Let's say that it is, uh, we got the diagnosis.
Parteek saini (You):  It passed the tests. And we are now waiting for the approval.
Parteek saini (You):  So it should, first of all, uh, notify according to the severity. That how severe is the incident.
Parteek saini (You):  If it is very severe. If it is very urgent.
Parteek saini (You):  And under some minutes. If don't.
Parteek saini (You):  If someone don't reply, then we can escalate to the higher level. So if it is less 1, then we can, uh, if it is less severe, then we can maybe wait for hours.
Parteek saini (You):  But it is purely depend on how much, uh, how much, you know, time it should, uh, you know, how much is the time it should be able to, you know. So that the cost should not grow.
Parteek saini (You):  It's like, if it is very, very, you know, if it is not very, very, uh, basically, severe, it is not very, very severe. If, if, if it is, so we can maybe wait 1 day or anything.
Parteek saini (You):  But the incident should get approved, nah. So yeah.
Parteek saini (You):  I cannot give the exact number to this. So I don't know.
Parteek saini (You):  Hmm.
Parteek saini (You):  And investigation generates excessive input and output tokens. Hmm.
Parteek saini (You):  How could cumulative tokens limits be established? Hmm.
Parteek saini (You):  See, we— again, it's depend on the type of investigation or in which investigation stage we are. So if, if the investigation stage, even if in a particular investigation stage, let's say the investig— in investigation, there is, uh, there will be different, different things happening.
Parteek saini (You):  So according to the different, different things, we can set a input and output token limit. According to that.
Parteek saini (You):  And we can take maybe, uh, in the worst case scenario, 1. And extend it a bit.
Parteek saini (You):  So we can, uh, set it like this.
Parteek saini (You):  But right now, I don't know that what should it be, uh, so. But it— it says that how should the cumulative token limit be established.
Parteek saini (You):  So I think that this— not the worst case one we should take. We will take the ideal one.
Parteek saini (You):  And we will extend it, I think. No, no.
Parteek saini (You):  Not the maximum one. The maximum one will be we will take the worst case and we will extend it a bit.
Parteek saini (You):  And, uh, then can do things like that. So I'm thinking about it.
Parteek saini (You):  Oh. The system receives more incidents than it worker can handle.
Parteek saini (You):  What maximum current investigation should be enforced? I said 50, I think.
Parteek saini (You):  But it depends on the how much peaks and big is the organization. But, uh, what— let's say that 50.
Parteek saini (You):  Hmm. Hmm.
Parteek saini (You):  So yeah. Hmm.
Parteek saini (You):  Fourth layer is also complete, I think.
Parteek saini (You):  Hmm. Yeah.
Parteek saini (You):  Yeah. Finally.