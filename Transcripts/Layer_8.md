You: Alright, uh, is it recording? Wispr Flow is recording, right?
You:  So.
You:  Yeah.
You:  Uh, so let's, uh, start from the first question. The first question is: an incident investigation requires several operations that must happen in a particular order.
You:  How would you represent and coordinate the sequence?
You:  Okay, uh, so—see, first of all, there will be some step that will be deterministic, deterministic, I mean, that we already have make the sequence of it. So—and there will be some step which were, which were, will be, will come if there is an edge case or if there's something which doesn't require a particular sequence, right?
You:  So how we will, um, see, we will track of the order. How do we will track of the order?
You:  See, first of all, if it is there is a for every investigation there will be a, obviously there will be a general—uh, general sequence of it. So now, every step which happened, we will get a sequence.
You:  Basically, that sequence or that, uh, sequence number that in which number the what step we have did. Like, we have previously decided, I think.
You:  So, see, we have decided the order. Let's say that.
You:  So we have to track the order, right? How.
You:  So we will track the order. So basically, see, it is the workflow, nah.
You:  It is the workflow of temporal—we basically have decided that what will be our workflow and what steps will run in sequence, what parallel. So we have a visual thing.
You:  So it will be connected by, or it will be of, it will be done by the temporal as well. So if we are saying that, how do we keep the track of it but we have, I think, the sequence pre-decided?
You:  So I don't understand that. Like, by representation, if we mean we can mean we make visuals of it or, uh, or something like that, or?
You:  See, this question is, I think we have already answered it, so yeah.
You:  A normal Python function executes from beginning to end inside a process.
You:  How would it, how would its behavior need to change to support operations that continue independently of that process?
You:  See, yeah, first of all, we will.
You:  First of all decide that, okay, which steps are dependent on the output of that Python function. We have to first decide, uh, pre—we have to first of all pre-decide that.
You:  That which of the steps or which of the following, uh, things are dependent. And then based on that, the ones which are not dependent on the output of that Python function, uh, we can basically, uh, one which are not dependent, obviously, we can basically run them in parallel.
You:  And one which dependent, they obviously need to wait for the, first of all, to finish that function. And if even it crash, if it crashes, basically, so we don't get the output, right?
You:  So we can basically try to restart or anything. But the question is that we have to support that the, uh, the ones which runs independently.
You:  It means that the operations which don't need the output of that Python function, how do we, uh, how do we manage it? So basically we will, we will not make it, uh, dependent on that if even if they are not dependent on that, that they will run parallelly, first of all.
You:  So they are, uh, running the parallelly. So yeah, the thing is solved.
You:  And if there is something dependent, then obviously it needs the output of that. So we will set it in sync, sync means in sequential way.
You:  So yeah.
You:  An incident investigation takes several minutes or hours.
You:  What problem arises when the inventory investigation is tied up to one HTTP request?
You:  One HTTP request, uh, see.
You:  One API request, I think, first of all, uh, if anything goes wrong with that API, then the entire investigation is, uh, basically done. Because then the entire investigation will stop if, first of all, if anything happens to the API.
You:  Or one API means we have one timeout thing. We only have one timeout.
You:  So if, if there is a component which is inside—if there is a component, let's say that we have some sequence and we have, we have some sequence in the investigation and we are saying that we wrapped all of that investigation in one HTTP call. So if there is a, if there is a component which basically got stuck, let's say,.
You:  So if, let's say, uh, let me give, let me explain that to you with an example. Let's say that the our evidence, uh, our investigation happens in this order.
You:  Like, we have four things. We have four components.
You:  Let's say this is provisional, by the way. It is not decided.
You:  Let's say collecting logs and then doing something, then doing something. So this is.
You:  So let's say one of this, uh, one of the output of it, one of the output of this component got stuck, or one of the component fails at some point, or one of the component basically, uh, it is not giving some output. So when we tied up everything in one HTTP request, I think we first of all, the timeout that is set in that, first of all, that timeout will say that, first of all, that timeout will get finished, uh.
You:  First of all, that, uh, timeout will get finished, first of all, and we will not get nothing, I think. Not nothing, but, uh, only that timeout is finished.
You:  But we—if, let's say that, uh, because see, our timeout of that will be bigger. The whole timeout of the HTTP request will be very bigger.
You:  So if, if, let's say the one component, if, but the—what is the other way of, yeah, it's getting confused. See, Claude, I am explaining that.
You:  Let's say, let's compare the two approaches of it. Let's compare the two approaches of it.
You:  So one approach is that we tied up every single thing into one HTTP request. And the other thing is that we, uh, what we did, uh, what we did, we, uh, have different, different, uh, APIs.
You:  And that different, different APIs have different, different timeouts. And that timeouts are selected by that, uh, basically selected by another methods that we have already discussed.
You:  Now the timeout of HTTP request, now the timeout of HTTP request in which we have, we wrapped the whole evidence in it. Let's say that it have four components, and in that one component got failed.
You:  And it is not returning the output. So we are not getting aware of that.
You:  We are not getting any notification that, because see, we are not, we did not explicitly say that, okay, because we just only have one timeout, and that timeout is, uh, of whole component. So we have to wait a lot.
You:  Let's say the timeout limit got hit. And after it, we have, we, uh, we got to know that it is stuck on the first one as well.
You:  It is got first on the, uh, stuck on the first one. So if we have given the different, different APIs to the different, different components, and then decided a timeout limit for that specific component, which will be obviously very lower, uh, compared to the whole function wrapped, then the time will get saved a lot.
You:  And, uh, basically, because it's usual, it can fail a lot of times. So we have, we stood a lot of time, first of all, and, uh, if any wasted of a lot of times, and we didn't get to know until the whole timeout of that particular, that one API request, that was covering the whole incident.
You:  The timeout of that is very bigger. So even if inside one function, if one function got stuck, so we have to wait this much time to.
You:  Get notified. But if we have sequential and we have not sequential, but if we have explicitly decided the APIs of every component, so the timeout of that will be very, very less than the whole timeout of that particular request.
You:  Because, and that are decided by the other methods as well.
You:  So we will, if the timeout of that particular thing fails, then we will know that, okay, this component's timeout got failed. Then that timeout is very less.
You:  So we will get to know exactly at that time. So yeah.
You:  Oh, shit, man, that was a good answer.
You:  8.4. A worker crashes halfway through an investigation.
You:  Hmm.
You:  Okay, what happens to its local variables and in-memory execution states? Wait, I have to understand this question.
You:  What happens to everything that, uh, it was holding? See, if the worker crashes halfway through an investigation, the local things will get destroyed, deleted.
You:  In-memory state execution state, if, uh, I, I—if the meaning of that is that the context of that particular model, if the meaning of that is this, then obviously it, it will get deleted. But if it means that the things that we are saving, as we are saving it side by side, so nothing will happen to it.
You:  So that if, and another worker, continues from that point, it will have basically all the context. It will get feeded into that, and it can basically continue from that point.
You:  So yeah.
You:  The platform restarts after a deployment.
You:  The platform restarts after a deployment.
You:  But several investigations are still active.
You:  So the platform restarts after a deployment.
You:  But the several investigations are still active. Oh.
You:  The platform, but several—which information must survive the restart?
You:  Hmm.
You:  Oh, okay, okay.
You:  See, first of all, every information should survive first of all.
You:  See, the—see, and the information will survive because, see, the investigation that we are doing, we are basically saving every single thing side by side. So it will survive, you know, even if it crashed, even if it restarts, so it will survive.
You:  So that the point where we have left, we can continue from that point. So this question is good answered from the previously, I think.
You:  So yeah. Engineer needs to understand which operations were completed before the worker crashed.
You:  How should the execution history be preserved? See, as I said that it will get saved side by side, like every step will, will get saved side by side.
You:  And, uh, basically the engineers can see, and in that format that we have decided that 5Ws and that, and the all of the decisions that it has made. So in this format, it will get saved so that engineers can see that what steps got finished and that levels that I have said that if engineer wants to get into that level.
You:  So yeah. Engineers can see it.
You:  A workflow restarts after a failure. Hmm.
You:  A workflow restarts after a failure and must reconstruct its previous progress. How could historical execution records be used to reproduce that progress?
You:  So yeah. See, first of all, uh, we have the history, right?
You:  Hmm, wait.
You:  Hmm. So we basically have a lot of—we are saving every single thing side by side.
You:  So let's say, so let's say that we are running—we are running and we are saving every single thing side by side, right? Every single thing side by side.
You:  Let's say the worker crashes now. So now a new worker comes—a new worker comes in that place, but it has to know the previous things.
You:  So whatever we have decided in that things, we will first of all, we will have to make a summary of it. And we have to make summary in a way that the model continues from that point and it should not have any problem continuing from that.
You:  So yeah, the summary itself is very important from that detailed things that we are solving, uh, that we are basically, uh, storing.
You:  So that summary is very important as well. So we have to build something around it that so that it can give exactly in the summary all the information that is important and that is needed after, after the crash and when the—basically a new worker came.
You:  So yeah.
You:  Uh-huh.
You:  Oh, I forgot to answer this question. Any investigation needs to continue from its last, last completed step.
You:  Any investigation needs to continue from its last.
You:  Hmm. Which execution guarantees would make this possible?
You:  See, we have talked about the execution guarantees. That summary one and, uh, when, uh, that summary will get to that particular worker, it will get into it and then it would, it will start.
You:  Execution guarantees and, and we are saving everything side by side as well. So these executions, I think it will make it possible.
You:  So saving it everything in detail side by side and then making a high compact and high, very valuable summary that, and building it and creating it in a way that if the worker reads, it can continue from that points with a similar behavior. So yeah.
You:  With a similar policies and all of the things like that. So basically it is.
You:  Yeah. We have basically given the whole context, right?
You:  So yeah.
You:  Oh, wait. Where were we?
You:  Hmm.
You:  Hmm.
You:  ठीक है, नाइंथ क्वेश्चन। A workflow engine re-executes workflow. Hmm.
You:  Re-executes workflow code to reconstruct state.
You:  The re-execute to reconstruct. Oh, which restrictions must be imposed on workflow code to ensure repeatable behavior?
You:  Uh, I don't understand. Wait, what was this question?
You:  The workflow code to rebuild where it was.
You:  To rebuild where it was. So yeah, we have to now define the rules that the code must follow so that, uh, it basically starts from there, I think.
You:  Um, restrictions can be—so we have to do something. See, if we are re-executing everything, if we are, let's say we are re-executing and I am assuming that re-executing means re-run, right?
You:  Even though.
You:  So we am assuming that the worker crashed and then we have to now—what rules should be there so that it does the same thing? I mean, we have to decide the same thing that when it does, so that it goes to that particular step and that it needs to continue.
You:  So I am assuming this question like that. So we can do a thing: let's.
You:  Say that incident failed. So first of all, we, the worker that we are starting right now, first of all, we have to tell the worker that, okay, the previous one got failed.
You:  So if something get failed, so first of all, we should have a thing that when the next worker comes to the same incident and comes to the, uh, basically where it was, so we have to give something. We should have something that gives every single thing to that.
You:  So we can do a thing: first of all, see, the worker receives the incident, right? So the incident ID is already linked with a lot of things.
You:  Like the incident ID is already linked with the saved progress that we are saving side by side. So it is already linked that.
You:  So if it is already getting linked with that, so it can basically follow that link, nah. If it is following that link, so it will basically find out that where it is right now.
You:  And if he doesn't find that, so it—if he doesn't find, let's say that there's a new worker, so we can impose a rule that check that link, the link means that incident ID. Check that incident ID and see if there's any progress or not on it, on that incident.
You:  And if there is any incident progress, so it will basically start from it. So it can happen every single time.
You:  So it can basically restart from it. And even if there is not any progress and the incident is fresh, so there will be—that will be completely new incident ID.
You:  So that incident, that will be completely new if that is completely new incident ID, so it will basically start from the scratch. So basically this rule, yeah, simply.
You:  Workflow code needs to coordinate operations.
You:  Uh, coordinate operations.
You:  Hmm. Coordinate operations.
You:  While external operation need to communicate with the databases and model providers. Huh.
You:  How should these responsibilities be separated? See, uh, operation need to communicate with the databases.
You:  See, first of all, respons—we have to separate the response. So first of all, we need to know that which are the external operations that we, uh, that we need the output or anything like that.
You:  So, uh, we need to know that. So if we have the external operations, uh, and external some things, so external things are basically that the process that is happening, the code that is happening, we don't have access to that code, but we have—we only have access to what it is producing.
You:  So we are—we are just depending on the output. We don't care that what in the code it has written because basically the external things that we are using basically.
You:  So we don't need their codebase. We need their output basically.
You:  So yeah, and, and the workflow code is what that we have the control over, right? Like we are coding it so that we are—we can make our AIS, sorry.
You:  So yeah, there's.
You:  Code about coordinate operations, right? So operations some operations and all that will be built by us.
You:  So we have the access of its code and we—we can change and change the behavior and we can change something. Uh, and its responsibility, uh, its behavior things and also its running things, the things that, uh, for example, uh, the reliability of it and, uh, how much and if whether it will crash or not, whether the design patterns, they all—they all will be decided by us.
You:  So basically if anything fails in that, it means that we didn't, uh, do anything about it. Like it—it's our responsibility basically.
You:  But the external system, if something is down in it, so we don't have control over it. We have to take responsibility, of course.
You:  Because we are using it. But we don't have control over it.
You:  So we can—we have to basically get some backups and decide some backups on that case. So yeah, yeah.
You:  The 11th question is: an external model call succeeds? Uh, but the workflow process crashes?
You:  Oh, but the workflow process crashes?
You:  Hmm.
You:  Hmm.
You:  Hmm.
You:  Alright, uh, which can—what question were we? Uh, we were at, uh, uh.
You:  Yeah, 11th question, right? Huh.
You:  So an external model call succeeds first, but the workflow.
You:  Hmm.
You:  Hmm.
You:  So yeah. So an external model call succeeds, but the workflow process crashes before recording the result.
You:  How should the external operation be retried and reconciled? See, as I have said that if the external model call succeeds but the workflow process, uh, crashes before recording the result, that we were saving side by side.
You:  So if it doesn't record, we have to do it again because we need that result. Because, uh, before—so we will, first of all, put all of the context again of what—see, we saved every single thing that we have put in that model.
You:  So we have every single, uh, basically every single information that we have put, put it inside that model, right? So if we don't get the result, so, uh, we will basically retry again with that particular con—uh, that context also.
You:  So that we can get the similar result. So yeah.
You:  Because see, we eventually, if we didn't record it and it got crashed and we failed to record it, let's say, so—but we need the result, right, in order to, uh, do anything. So yeah.
You:  And the next is, uh, temporal. And, uh, yeah.
You:  So, uh, the engineering team currently manages long-running tasks using background threads and, uh, custom database flags. These tasks frequently lose progress after crashes, which durable execution system could replace this approach.
You:  See, if the whole point is that they lose progress after crashes, so first of all, uh, besides the temporal, we also have our system set that that is saving every single thing. The temporal will also have—but the temporal one is that it can continue after if a pro—if it can—if it gives us a power first of all where if it get, uh, if it crashes somewhere, so it can start from that particular point, basically.
You:  So it starts from that particular point. Yeah.
You:  So it is getting started from that particular point. We have that power, so we know that where we are.
You:  And the things that we are saving things side by side, that what is happening, what—what output we are getting. So we can—we will use that for the next thing if—if needed only.
You:  So yeah. So in this way, it will become, uh, it—our execution system which is durable will replace this approach.
You:  So yeah. Several investigations need to survive worker restarts.
You:  Hmm. And resume from previous state.
You:  Hmm. How should the platform preserve the workflow process?
You:  See, I have already said that. I have—I think I have now answered this a lot of times.
You:  The.
You:  How it will preserve the workflow progress and how it will, uh, if, uh, got stuck or if got crashed, how it—it will continue on—it will continue from that point where it got stuck or where it got crashed. So I have explained this.
You:  I think now thousands of times. So yeah.
You:  I will not answer this. Again.
You:  God will, uh, God just reconstructed it, bro. It's now waste.
You:  Yeah. The next question is, a workflow exists in the system but no—uh, yeah, a workflow exists in the system.
You:  But no process is available to execute its next operation. Which component should be pulled for the execution—execute to execute and execute pending work?
You:  Oh, wait. What does the question mean?
You:  See, wait. Hmm.
You:  Hmm. 14 questions, right? Huh.
You:  Oh, for the waiting work. Oh, yeah.
You:  Wait. We don't—we have a timeout limit or anything.
You:  Check for the waiting work and run it. Which component?
You:  Uh, which part? Yeah.
You:  I, um, I think that was API or something. I forgot now.
You:  Uh, if we have decided, uh, hmm. No process is available to execute its next operation.
You:  So we will put us a component which is—which will receive basically anything. If something is not getting us to it or, uh, yeah.
You:  I think we have decided it somewhere. That now I am forgetting.
You:  Or we have not decided. But yeah.
You:  Hmm. So I will move to the next question then.
You:  Multiple workflows need to be distributed across different work—worker processes. Okay.
You:  How should the work be routed to the appropriate workers? So if—see, hmm.
You:  See, see, see. If there are many first—see, I have just that ID concept.
You:  See, we have the incident ID, right? So every single information we are getting it will be connected to and which is getting saved or which is, uh, getting saved first of all.
You:  It is first of all, uh, connected to our incident ID. Somehow.
You:  So that when we pass that information, pass that saved information that we are saving in, then when we can pass that information that we are saving, we basically have that connected part. So that it—it will basically the worker will or the component—next component will basically check that, okay, what incident ID it is connected to.
You:  So that it can get to the appropriate, basically, uh, the next worker. Not the worker, but next pe—piece of workers or a sub-worker inside a worker.
You:  So yeah. Uh, a workflow call—uh, a workflow needs to call an external API or database.
You:  Hmm. Uh, okay.
You:  Which execution unit we—uh, unit should perform this operation. Execution unit.
You:  How?
You:  So see, there will be obviously there will be component. Now, see, at the end, there will be a component that is saving that or, uh, that is calling it.
You:  So there will be a separate component of that. So what is this question?
You:  Because see, we can build a separate component and visually we can show it, uh, with some different shape, I think, that this is external. And, uh, basically we—the what matters to we—our the what matters us is that information that we are receiving from that external service, right?
You:  So the information that we need, we are basically, uh, getting the output of it. So we will basically save it.
You:  So there will be a separate component of saving it, of course, side by side. So this receiver one will be also, uh, the thing.
You:  Now, so yeah. I think something like that.
You:  Huh. A work, uh, model provider becomes unavailable temporarily.
You:  Hmm. A model provider becomes unavailable temporarily.
You:  Okay. How should the model platform retry a failed external operation?
You:  See, if it is—I have already said that. I think I have already defined that in previous layer, I think.
You:  First of all, we have the backup. We have that three retry ones, right?
You:  That the model—uh, yeah. I have already answered it, Claude.
You:  Check that previous artifacts or if you remember, then we have answered this already. Nice, man.
You:  So 18th is a model takes too long and blocks. Oh, a model request take too long and blocks workflow progress.
You:  Which time limit should be enforced around the external operations? I think I have also already answered this.
You:  That for each, uh, incident, there will be a limit. For each type of incident, basically, we will be—like, there will be a, uh, time limit of the worst-case scenario of a bit extended to that worst-case scenario or the biggest, uh, which, uh, or the largest window which it takes.
You:  So, so there will be that timeout limit.
You:  If that pa—if that crosses its timeout limit, do it again. Retry it or if again retry it, that basically we are saying that, uh, our—that three, uh, three-step process that the first one, second one, then third one, and then it should—it will, uh, it will pass to the backup one and all.
You:  So that we have already decided. So yeah.
You:  Already given the answer, right?
You:  An investigation need to pause an engineer. Oh, investigation need to pause until an engineer approves the pass.
You:  How can an external human decision resume the suspended workflow? See, the obviously, see, I have already decided the workflow which is when we tested all of the things.
You:  When we tested from all of the angles with the human has to resume it. And when it will resume it, it—it means that basically we are going—getting into the production.
You:  We are making a new version of the app in which we are applying the changes that we, uh, we have decided currently. The fix that we are basically applying.
You:  So it will go into the deployment first of all after some testing of CI/CD and when it get to the deployment, we will basically resume it. So these process will continue after that.
You:  So yeah. Hmm.
You:  Mm-hmm. An approval request remains.
You:  Un-answered for 24 hours. How could the workflow wait without occupying a Python process?
You:  See, uh, I have already answered this. I have already, I think, give a provisional, uh, human in the loop values, I think, that it's for the priorities, I think, for the P0 it was, I think, uh, 5 minutes or something.
You:  I don't know. I don't remember.
You:  It is in the previous artifacts. So yeah.
You:  An.
You:  The if it doesn't got answered, it has to escalate to the higher level. So yeah.
You:  Basically, yeah. This is the thing.
You:  Yeah. So the 29th question is an approval expires while the workflow is waiting.
You:  Hmm. What should happen to the workflow?
You:  See, first of all, we—we have to design our system that the approvals should not expire first of all. So even if it is getting expired, if it is getting expired, it should not delete anything.
You:  It should first of all escalate to the higher levels as well, to the more people as well, so that we can get the attention of it. While just accept it or while just delete it.
You:  Because we will not tolerate it. If the approval is getting, uh, expired, waiting, and nobody is answering, first of all, we will escalate it to the higher level.
You:  And if that—to that situation does not answer, again escalate it. So we will, uh, basically, uh, define the things like that because we will not tolerate this—these behaviors.
You:  So yeah.
You:  Obviously, by the—by the platform, not by me. So yeah.
You:  An engineer requests cancellation while the workflow is running. How should the workflow respond?
You:  Oh, why—why I am noticing that I have already answered this questions. I don't know why.
You:  So I already answered this question that if cancellation is, uh, requested, first of all, it should not delete anything. Like the previously that we have decided, it should not delete anything.
You:  It should—it should first of all, if it depends on—it depends on which process it is doing. If it is some production process, it should done everything safely.
You:  So see, in investigation, the read-only things and the collecting things, it should stop at that point. Or it should complete it to the nearest checkpoint and then stop.
You:  And then save everything and cancels mean. Do not—we don't have to continue.
You:  So yeah. Uh, or—or depends on that this is cancel or pause because it, uh, yeah.
You:  So how should the workflow respond? Hmm.
You:  Uh, so this is how—and if it is, let's say, that production change. So if it is, uh, writing a production thing.
You:  So right now, undoing it will be very bad. So we will—we can do a thing.
You:  We can now do the change. Or then roll back it.
You:  We basically, in a safe way. Hmm.
You:  So that we don't have doing—so that we don't face any business impact. Hmm.
You:  So the next one is a new version of the workflow. Code is deployed.
You:  Hmm.
You:  So now, uh, new version of workflow code is deployed while existing investigations are still running. Hmm.
You:  How should the system preserve compatibility with their previous execution history?
You:  Workflow code. Hmm.
You:  It should basically—no, it should run it like this. See, basically, see, if there is anything which is running and then we update the workflow in some kind of way, then the investigation will run in the old way.
You:  With the old code. It will continue with the old way.
You:  And when everything is completed, then the next incidents or then the next, uh, uh, basically the next investigation which will starting which will be starting from scratch, that will be—they will be—they will get started from that new code. So we have to develop something like this.
You:  So yeah.
You:  So temporal stores detailed internal execution history.
You:  Hmm.
You:  Internal exec while the product needs an auditable base business timeline. How should these two represented—see, we have, uh, see, we have already told that auditable—oh, wait.
You:  Hmm. Temporal history is different at our history that we are getting every—it is different.
You:  So we are already, you know, uh, defined it that we have separate separate database things.
You:  These representation will remain separate. One is getting saved in the database and one is, uh, it—it will be different.
You:  It will get in different tables or different somewhere. So yeah.
You:  Hmm.
You:  Hmm.
You:  Hmm. The— So the next fast part is state machine design.
You:  Hmm.
You:  An incident can be reviewed. Investigation received investigative diagnose.
You:  Repaired and resolved. Which states should the incident be allowed to occupy?
You:  Which states? Wait.
You:  What do you mean by state here?
You:  Uh, wait.
You:  Hmm.
You:  See, see, see, see, see, see. We—it depends on the which thing.
You:  See, uh, previously I have decided that there are three or four levels maybe and, uh, one level is very high level in which the engineer just see that where is, uh, in which phase it is. It is—is it in investigation?
You:  Is it in execution? So the high level thing.
You:  So, uh, uh, the second level was a bit detailed to that. And the third level was, I think, the most detailed one in which we have every single step, uh, so that the engineer can see it.
You:  So I think I have, uh, already, uh, make these thing, uh, basically I have decided, nah. So now the question is—
You:  Which state? So it depends on the which in both of these three, uh, if the engineer is looking at the first one, obviously, it is very high level.
You:  So it is basically, uh, the thing which is also mentioned in the questions that it is in received it is investigated it is in the investigation state it is in diagnosis state repair state results. So for the very high level it is it will it can show this.
You:  But if we go deeper into that the second level of that it will have some more states and if the more depth level of this so it will have more, uh, basically—
You:  More, uh, you can say, uh, depth. So we can show it like that.
You:  Hmm.
You:  So okay. Now, uh, the next is an incident arrives for the first time.
You:  And has not been investigation. And investigated.
You:  Which initial state should represent this condition?
You:  Oh, uh, it should escalate, bro.
You:  See, this situation is that this incident is isn't even in the history. So is it it's it's in the first time.
You:  So, uh, we don't know that even if we know but we cannot even form the diagnosis of it. What is the root cause of it?
You:  We don't know.
You:  So yeah. We don't have the history so we should escalate it.
You:  With the reason, of course. So yeah.
You:  The next one is an investigation has collected evidence but no root cause has been validated. Hmm.
You:  What condition should be satisfied before moving it from investigating to diagnosis?
You:  Diagnosed. So see, we have already formed some hidden states, right?
You:  It's like, uh, after seeing it we have some things. So which condition should be?
You:  So first of all, it should cross the threshold.
You:  Right. And yeah, this is yeah.
You:  This is only the thing. This is only the conditions.
You:  And oh yeah, one condition is everything is saved. First of all.
You:  And that means it will basically go step by step. So yeah.
You:  And, uh, also we have saved that, uh, we have also yeah. Everything which is saved.
You:  Yeah. These these two I think.
You:  Yeah.
You:  These two conditions should be satisfied. Yeah.
You:  So the condition that the first everything which exists is saved.
You:  And the second thing is, uh, it crossed the threshold. So yeah.
You:  One thing. One crossed the threshold.
You:  So yeah.
You:  The 28th is a generated patch passes some tests. Hmm.
You:  Hmm.
You:  Hmm.
You:  A generated pass patch.
You:  Passes some test.
You:  But fails order. Under which condition should it be allowed to move from testing to review?
You:  See, first of all, we are doing from every angle, right? So if there is a test which, uh, which, uh, which is that for that particular thing, it cannot get passed.
You:  Like for that particular, you know, for that particular, uh, uh, code change, it cannot get passed because of some reason. I don't know.
You:  I am just saying it from my assumption. From my thought.
You:  If there is, let's say that we have we have already defined different, different tests, right? The quality one and the security one and all of the things.
You:  So from it, let's say that one, uh, our code change is like this, that even if we retry it, even if we retry it, there will be no other way to do that. Or, or basically, see, or this test.
You:  Uh, no, no. Wait, wait, wait.
You:  First of all, the first of all, the condition should be that it fixes the actual error. ठीक है? It it should fix the actual error.
You:  And the second thing is that it should not cause the other problems, other errors because, because of this, this test. So if there is any test any angle test that we are we have right now, if our change is if our change or if our, uh, written patch is like that, that it cannot pass that test.
You:  Or like in any possible way it cannot pass the test no matter what changes we do. So it should, uh, go from, uh, basically test to, uh, review.
You:  I think that.
You:  Hmm.
You:  And before that, yeah. Huh.
You:  So yeah. The next is, uh, An action is awaiting human authorization.
You:  Hmm.
You:  Which condition must be satisfied before it can transition into applying?
You:  Uh, okay.
You:  First of all, the everything is get saved. The test got passed so it got the human authorization.
You:  So human authorization, human let's say that, uh-huh, the right human, the human that authorize it should have the access to even authorize it. Authorizing it.
You:  So it should have the authority to it. So and everything for the human get saved if, if nothing, if there is something which doesn't get saved.
You:  The human, there will be a retry, of course. So yeah.
You:  So we will make sure that everything is getting saved and we have all the things clear. So yeah.
You:  In this condition, it can transition into applying. So yeah.
You:  And also it it should see that, uh, huh, basically yes. Yeah.
You:  That are 30th question is an approval rejects a proposed action. Hmm.
You:  Which state should the action enter?
You:  And what should happen to the workflow? See, first of all, it it depends on the reason.
You:  If the reason is Claude, I forgot the high level diagram for now. So it can be wrong also.
You:  So if the reason is, let's say that the our, uh, the reason of it is the engineer says the code quality of or there is something in the code which can create some problems in the production. So first of all, it will go to the again, uh, writing that patch and it should first investigate before that.
You:  That what should it do? And it should not also, uh, do, uh, some different things along that.
You:  And is it even true?
You:  It should first verify that. And is it even true?
You:  Because humans can also mistake, make mistake sometimes. So yeah.
You:  And then it should make the code something like, or if it cannot, and yeah, if let's say that if it does a applied the change, but due to that change, let's say it it is the best change it could can.
You:  And no alternatives, like first of all, let me explain. And let it, and that it test like it got to the tests basically.
You:  And it it it can fail one or two test. Uh, not the must ones, of course, but yeah, one or two test.
You:  Which basically comes from this change. Basically comes from this change.
You:  So and there is no possible way that we can also pass these. There is also not alternative way that we can do that.
You:  So in that case, we should go for the human authorization again. We can ignore that test again and we should clearly say to the human that this test pass because there was no alternative ways and also, uh, you need that change, right?
You:  So yeah. This way I think I'm thinking like this.
You:  So yeah.
You:  And yeah, uh, the conditions also matters. So if it is something which has it has to go to the investigation or it has to, uh, re-diagnose or something like that.
You:  So it will do that.
You:  Hmm.
You:  An approval request remains unanswered.
You:  Hmm. Beyond its expiry time, how should the action and why the action will change?
You:  See, the action will change the action will be that it should, you know, go to the escalate to the higher level.
You:  Incident change will be to the change to the escalate, I think, because the approval is not. So it will escalate.
You:  So yeah.
You:  An application An application crashes while a production operation is being executed. Hmm.
You:  Okay.
You:  Uh, hmm.
You:  Hmm.
You:  Okay.
You:  How should the platform represent the complete execution? So first of all, it should explain the reason that, okay, application does it.
You:  So yeah. And it should retry it.
You:  See, if the if it can continue from that point, it will continue. But if it has to retry, like from the first point, so it will do from the first point.
You:  So yeah. And, uh, it can even ask for the human I think that it should it continue for not or if not needed, then it will continue.
You:  So yeah, something like that I think.
You:  The 8.33 is the dispatcher. Turn times out.
You:  Okay.
You:  But the external system may have applied the change.
You:  Hmm.
You:  How should the uncertain outcome be represented?
You:  Oh, okay.
You:  It should test it. See, if so we should not also based.
You:  The time we should also not waste the time in testing also, right?
You:  It was easy to say that we can test it, but testing itself will also take time. If not, then we will test it.
You:  But if it is taking time, then we can ask the dispatcher itself that is the code completed. We can give it the context that, okay, this, this, this, and, uh, do that.
You:  The code is completed. This was the context that you had.
You:  And, uh, basically if is there anything that you have to do more? So if there if there will, then will it will do it.
You:  If there's not, then it will not do it. Yeah.
You:  Or if the testing, uh, is taking a lot less time. So lot less time than the asking the dispatcher itself.
You:  So yeah, we will consider the testing as well.
You:  Or we have to do experiment of it.
You:  The platform cannot determine hmm.
You:  The platform cannot determine whether an external operation succeeded.
You:  Hmm.
You:  Which reconciliation process should establish the actual state?
You:  All right. So see, see, see, see, see.
You:  There will be a thing we can put basically, uh, between every single basically a checker.
You:  A checker between the connect connecting things. So, uh, basically if something we produced an output, let's say an output comes.
You:  So we are unsure that is it completed or not. So that checker can check it.
You:  It will have deterministic rules that is it completed or not. So that it will check it and it will basically then pass it into it.
You:  So in this way, the unsurety will not be there because yeah. So like that I think.
You:  Because ultimately everything is depend on the output, right?
You:  So yeah.
You:  A repair is successfully applied, but independent.
You:  Successfully applied, but independent verification detects continuing failures. How should the incident transition?
You:  See, first of all, if we are first of all that all the information we will again resume it, right? So we will again go to that incident and, uh, it will get the same incident I think and it will if so yeah we can do a thing we can have uh it means that it is failure right so depending on the failures that if it is if the failures it is of same error that we were getting so let's say that in the incident was the error of something so if we are getting the same error that it means that it didn't fix that particular cause right but if it is something which is not which is related to our change maybe which is related to our change but it is not returning that response it is not returning that same error that we that we establish as incident so then we can do a thing either we should create a new incident or no we should go back I think and then do the actually with that information do the dispatching and all of things or investigation or something like that I don't know this is what I'm thinking hmm.
You:  So the 8.36 is an engineer cancels an investigation before any external changes have occurred.
You:  Hmm.
You:  Okay.
You:  Uh, what do you mean by that?
You:  Hmm.
You:  See, Claude, I'm thinking something. Previously I have said that it depends on the which which level it is the engineering thing.
You:  I think we should keep the state in the high level as well in the only high level because see if we are seeing from the practical side and.
You:  It then if if even engineer goes to the deeper level it it needs it just needs needs the information is it investigating or doing something else so yeah we will only keep it at higher level state the states can be uh the states can be that it is is it investigating diagnosis or uh something like that so we will only keep the states high level ones no detail we will not go in the detail so just don't put it in my previous answer because see it is not practically it is not needed it will become over engineering I think so yeah practically what engineer will see whether is it investigating or not whether it is doing something different or not so yeah okay so the 36th question an engineer calls an investigation before any external changes have occurred which state transition should be permitted?
You:  If cancel if it cancels in the investigation so it is in the investigation state right so it remains in the investigation state it why it will go to the next one so yeah an engineer requests cancellation uh hmm after a production right has started how should the system handle the cancellation without pretending that uh see.
You:  Without first of all it should see the nearest safest checkpoint in which we can do the rollback or we can cancel it if we can if we can go back from that production right basically go back from that production right right or we can stop there if we can stop there we will stop there but if it is not safe to stop there we will go back if going back is safe we will go back from there itself if going forward and then going back is safe we will do that so yeah this is my basically answer so it basically depends on the which.
You:  Is danger which is the safe safe thing to do.
You:  The 38th question is uh two workers attempt to transition an incident into incompatible states oh how should the invalid transition be prevented we only have see um there will be a state checker we can determine basically a deterministic layer very very very simple layer if else rules which will basically uh if the transition is happening basically a very very simple rule if the transition is happening we will have names of the states that we only support uh like the investigation state execution state or something like that I I did not name it cloud will give aesthetic names of it which is needed basically for the high levels so we will have simple checker so if it is getting the basically giving the incompatible state we will first of all reject it and then we will see that where it actually is there will be a thing which will see that okay what is the nearest thing where it is right now so it will check it and then it will basically again retry or making state so that it makes uh the one which we support and the correct one so yeah something like this the 39th question is server several system maintain information several systems maintain information about incident progress.
You:  Hmm.
You:  Hmm.
You:  So yeah um.
You:  Several system maintain information about incident progress ah hmm which system should own the can no kill with what is the meaning of this ah hmm so yeah.
You:  Man hmm hmm.
You:  Oh the true version when the service copy oh.
You:  Which system should own the canocale business state?
You:  Oh I don't know the system it will be in the so there will be a trusted thing uh hmm I don't know which system there should there will be but first of all is it private or not like it should remain private right so if we can make a basically have a saved in the database so yeah I think something like that I don't know about it.
You:  Okay huh for one two three four five six seven eight nine nine questions left okay.
You:  Hmm.
You:  Yes.
Them: First, computer algorithm was designed.
You:  Hmm system.
You:  Distributed system failures huh so.
You:  A workflow retries and operation after okay a workflow read uh.
You:  A workflow retries and operation after a worker crash crash okay.
You:  So the worker code crash and the workflow retries and operation hmm hmm.
You:  Hmm hmm hmm hmm.
You:  A workflow retries and operation after a worker crash right hmm and the operation may be delivered more than once hmm what delivery guarantees does this represent we should guarantee that it will not be duplicate right uh see which delivery guarantee that it means that two times it is getting into that right or more than that.
You:  So when it is getting restarted or it basically get two or more times so yeah we have to build something around it so I I don't have a lot about to say this because the question itself is very uh.
You:  Very weird so wait um.
You:  Hmm hmm.
You:  So the operation might happen twice right hmm.
You:  Oh also.
You:  Okay what is this guarantee called oh I don't know what is this guarantee called but we should not happen and I think we have already designed something and decided something which which will preserve which will stop it so yeah an.
You:  Discards an operation if it cannot confirm delivery hmm Even if it means the operation may never execute.
You:  I don't know see if we have to give the names of it I don't know this about this this one as well this guarantee I don't know about this oh wait what are the guarantees wait what are different type of guarantees um.
You:  Oh at most at least once or exactly one oh all right all right.
You:  See okay is it is more than once right.
You:  So this is at least once um this guarantee is at least one and.
You:  Application discards so wait it means that operation may never execute if it cannot confirm the delivery it is at least one I think or exactly one it can be hmm at least one or exactly one the second one uh the 41th question yeah so the next question is an external api uh an external api successfully execute a return right even when the caller receives a timeout okay what is guaranteeing exactly one execution of arbitrary side effect difficult.
You:  I don't know basically no I don't know about this sorry 8.
You:  43 is an incident triggers an api retry hmm and.
You:  Incident triggers an api retry hmm hmm.
You:  An incident triggers an api retry okay hmm Oh an incident triggers an api retry oh yeah wait an incident triggers an api retry a workflow returned an SDK retry simultaneously how how does these independent retries multiply the number of requests um.
You:  Multiply see if it is simultaneously happening so api retry uh see don't know I don't know see this one see the every time this there are three requests right so.
You:  Api retry workflow retry and SDK retry.
You:  So it if it failed it it will if it failed simultaneously so one request for this one request for this one request for this if it.
You:  Uh yeah I don't know.
You:  Three components independently retry okay independently retry the same failing model request oh how should the retry ownership be centralized hmm Oh okay okay see if the first one see if the model call fails let's say and three parts are dependent on it so the most first one which receives it let's say the most first one received it uh not received it basically but see that okay it uh that okay that it is it got failed so it got failed or it doesn't produce or let's say there should be what you know what there what there should be is if the model call failed then it should retry we have something that it should retry or basically it should do something else or the.
You:  Oh so they independently retry okay okay all right all right see first of all uh we can do two things here first of all we will we will not let yeah any component to do the retry there will be a separate thing we will make that will check if the if the output is coming or not or if the model request is failing or not and if it fails it will do the retry not the components itself itself the second thing that we can do that the most first component that only one if that it can see uh that if one component do the request or make the request before the second if the second components comes so it will see that if the other components have make the request or not and the third component will do the same one and the first component will also do the same one because it is the first most one so yeah as it is the first most one but it does not that it is the first most one so it will first check that is the is the retry will be will be done by another model or another component or not and then it can do the thing so yeah The 45th five is a remote operation times out hmm or.
You:  Remote operation times out but the external process may still be running and a remote operation times out hmm hmm.
You:  Hmm How should the system handle the uncertain execution?
You:  Hmm Oh I don't know about this one no I don't know about this one no okay the 46th question is the PostgreSQL becomes unavailable while a workflow is collecting evidence which operations can safely continue which must stop the operations first of all which are dependent see see which operations right now if it is collecting evidence anything I don't think that the diagnosis will get generated because see everything else is dependent on the evidence I think because with the evidence we will update the probabilities and yeah we will update the probabilities and based on that then the next step will be happen so no I I don't think that is there is there any step which which can continue at that point even if there are small steps let's say it becomes unavailable there are some small steps which are running parallelly there are some so I don't know currently about them that if we have decided that or not so they will run basically because they do not depend on the evidence one but the one which is which are dependent on the evidence one basically continue the whole pipeline so they will they will stop obviously they will stop it is not about must because they don't have anything they will stop they are dependent on the data so yeah temp.
You:  Becomes unavailable while the api is receiving new incidents how should the platform preserve incoming work use basically see first of all temporal should become unavailable uh like I am assuming that it is temporary because if so we can queue it basically everything we are receiving from it we will first of all save it give it a as the incident id and then we will save it and then we will put it in the queue so that when the temporal becomes available it can basically catch up from the queue and we have designed all and if it is getting uh like if it is collecting in the queue and then first of all in the queue let's say there are three or four incidents already so it will basically get ranked by the uh importance of it so that p0 can go first so something like this which basically we have decided earlier so yeah hmm.
You:  So a production right has an unknown outcome after a timeout.
You:  A production right has an unknown outcome after a timeout how should the platform establish the external state?
You:  See we have to check that the time the outcome is first of all complete or not or safe or not we have to check it right.
You:  So we will basically do a thing That's we have decided that there will be different different external checkers and that are deterministic basically in each one I think which will check whether the outwards output is safe output is complete or safe or not so yeah in this way I think.
You:  Hmm all right I think it is completed so yeah Eighth layer it got completed in 80 minutes nice coincidence.