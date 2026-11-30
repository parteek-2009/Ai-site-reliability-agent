Speaker 1: Trip?
Speaker 1:  Okay, I can bring it over. हाँ, मेरी स्क्रीन है ना विज़िबल?
Speaker 1:  So, guys, the way we were doing things— हाँ, the way we were doing things was simple. हम क्या कर रहे थे?
Speaker 1:  पहले तो हम ना, strictly follow कर रहे थे कि frame करेंगे, note करेंगे, and all. उसके बाद ना, थोड़ा ना, चीज़ें ज़्यादा ही slow हो गई थीं, तो हमने क्या किया?
Speaker 1:  We just saw the question. We just tried to, you know, find the answer.
Speaker 1:  जब सबने answer दे दिया, अब तो क्या करेंगे? अगर उस answer को support करने के लिए कोई assumption लग रही है, या फिर कोई वैसा unknown है जो अभी हमें नहीं पता कि बाद में design को influence कर सकता है, या फिर— Known का तो, or framing का तो, कुछ है ही ना.
Speaker 1:  तो तभी हम उसको सामने लाएँगे. Otherwise we will not talk about it.
Speaker 1:  तो ऐसे-ऐसे simple सी चीज़ है. So just see the question, try to answer it, and if there's something you have to assume, or if there's something you have to discover, then put it out in the front.
Speaker 1:  Otherwise— मुझे मेरे experience से तो नहीं लगा, अभी जितना भी किया, क्योंकि हमने बहुत सारे methods apply किए, and this method was working good, I think. So what do you think?
Speaker 2:  Hmm, makes sense.
Speaker 2:  So, uh, for unknown things, like something which we don't know, are we— so you were doing some research? Or how you were proceeding further?
Speaker 1:  ना, ना, ना, देखो, unknowns बहुत basically unknowns पता है क्या? कि अगर— देखो, अब हम कोई company के लिए तो काम कर नहीं रहे हैं अभी, मतलब उनके लिए तो बना ही नहीं रहे. तो अभी जो-जो basically unknowns होंगे ना, तो हम simply उनसे ना, convey कर सकते हैं. 
Speaker 1: ठीक है? Simply front से पूछ सकते हैं बातें. But अभी ऐसा scene नहीं है, तो उसका भी दूसरा method है.
Speaker 1:  But, uh, ऐसा समझ लो कि अभी हम क्या कर सकते हैं? अगर कोई design हम बना रहे हैं, ठीक है?
Speaker 1:  And to support that design, अगर हमें कुछ assume करना है. जैसे कि समझ लो, आपने कुछ design बनाया, उसमें database की requirement है, समझ लो.
Speaker 1:  कि ऐसे database से ऐसे-ऐसे pull out होगा. Logs की requirement है, समझ लो.
Speaker 1:  तो आप assume कर रहे हो कि logs हमारे पास हैं, ठीक है? तभी ये proceed हो सकता है.
Speaker 1:  This is— that is an assumption. अब हमें ये नहीं पता कि logs, uh, क्या हैं?
Speaker 1:  Incomplete भी हो सकते हैं. और बहुत सारी— अरे, ये unknowns और assumption है, basically ना, बहुत similar सी चीज़ है.
Speaker 1:  तो इनमें confusion cloud तो कर देगा, clear. But we have to just give it direction.
Speaker 1:  So don't overthink about it. Uh, so shall we move ahead?
Speaker 2:  Okay. I think we— आप— you are making notes, right, from Wispr Flow?
Speaker 1:  हाँ, yeah, yeah. ये देखो, अरे ये Urdu भी लिख रहा है?
Speaker 2:  Yeah.
Speaker 1:  Don't worry about it. अरे, बहुत बार किया इसने. चलो, कोई नहीं.
Speaker 1:  Yeah, uh, let's start with the first question.
Speaker 2:  Organization. Okay, several software services and engineers frequently receive alerts about failure. How much— how would you identify the underlying problem that needs to be solved?
Speaker 1:  हाँ, so basically अगर मैं होता ना, तो underlying problem वगैरह— so मैं तो सीधा history देखता, अगर मैं तो नया-नया होता. कि अगर पहले भी ऐसी-ऐसी problem हुई है ना. और एक experience भी होता है, frequency भी होती है.
Speaker 1:  कि अगर कोई हमारे पास alert आ रहा है, या फिर कोई error आ रहा है, तो हम ना, उसको history के base से ना, uh, connect करने की कोशिश करते हैं. कि पिछली बार भी ये आया था, या फिर बहुत बार ये वाला error आया हुआ है.
Speaker 1:  So, uh, ये क्या हो सकता है? इस चीज़ से हो सकता है related.
Speaker 1:  अभी हमें sure नहीं है. But ये उस चीज़ से related हो सकता है.
Speaker 1:  So मैं तो सबसे पहले history देखता. कि ये कितनी बार आया हुआ है.
Speaker 1:  मतलब, मेरा तो ये रहा. अगर मैं नया-नया भी होता तो.
Speaker 1:  पास में.
Speaker 2:  Hmm, मतलब, it's kind— kind of similar ही है. मतलब हम उससे— we can— Rohan, are you comfortable in Hindi or English only?
Speaker 3:  No, no, I can—
Speaker 2:  I think we can go with English also, it's— you know, it's fine. We can go with English also.
Speaker 1:  Yeah, you can share.
Speaker 2:  So what— uh, yeah, yeah. So what Parteek has suggested, I also agree with it. Like, first thing, uh, see, there are a lot of services we have, right, in— in one company or whatever it is.
Speaker 2:  So, and each product has a lot of different features, and each feature breaks differently. Okay.
Speaker 2:  So first thing, what you have mentioned also, we should, uh, you know, find a pattern. Like, if there is a pattern or something like that, or a similar breakdown has happened before in the production, and we should firstly identify that.
Speaker 2:  And just check, like, if we have some documentation, or if we have— like, like, previously someone would have solved this problem, right. So we should go with the documentation and check, like, what was the solution.
Speaker 2:  And then I think we can start working on— like, we can— this can be the first step we can do. Like, what you have suggested also, Parteek.
Speaker 1:  Hmm. Oh, there can be multiple things. There can be multiple things.
Speaker 1:  Don't worry about it.
Speaker 2:  Hmm, no, no, I agree. But, like, I— I'm also— yeah. Rohan, please continue.
Speaker 3:  I just want to add one thing, just if— if something breaks, first what we will do, we will collect the logs from that microservice, and we need to— we will try to debug the issue. I just want to add this one.
Speaker 1:  Hmm, hmm. The question is out of—
Speaker 2:  Like, checking logs and—
Speaker 1:  Huh, huh, yeah, yeah. Checking logs and—
Speaker 3:  Checking logs.
Speaker 1:  Mm-hmm.
Speaker 2:  Try to debug it.
Speaker 3:  Checking logs, the— checking logs of the individual microservice. Let's say the— we have three or four services here. Let's say we take as Amazon or Flipkart.
Speaker 3:  It has a payment service, it has a card service, it has a— something. So if something breaks in a payment service, we'll go there, and we'll— we'll try to pull out the logs, and we'll try to debug with the help of logs.
Speaker 3:  If something found, we will check in our knowledge base if there is any same issue with previous thing. Like, is there any evidence— evidence found?
Speaker 3:  Is there any previous same issue found? So we can— agent can take care of that.
Speaker 1:  Hmm.
Speaker 3:  If— if it's a completely new thing, again, we'll ask a repetitive question.
Speaker 2:  Hmm, hmm.
Speaker 3:  To reduce its uncertainty. After that, it will— it will elaborate to the on-call person, let's say. They will work on that.
Speaker 2:  Uh-huh. Guys, we don't have to overcomplicate this. So my answer is simply— मेरा answer, मतलब, I am agreeing with your answer also.
Speaker 2:  So we will combine at the last. मैं क्या कह रहा हूँ कि, uh, let's say that error— एक error आया.
Speaker 2:  And then what we will do, we have the information. अब हमारे पास कोई information तो आएगी ना कि किस— किस बारे में है.
Speaker 2:  So that we can— what we can do, कि past में भी ना, engineers ने उसको fix किया होगा. है ना?
Speaker 2:  And past में भी हमारे पास उसके causing होंगे. सबसे पहला step क्या?
Speaker 2:  हमें cause पता करना है कि actually में हुआ क्यों है ये. और ताकि हम वहाँ पर जाकर basically उसको fix कर सकें.
Speaker 2:  So, uh, history में भी ना, engineers ने बहुत बार ना, fix किया होगा. Now, एक जब alert आता है ना, एक error आता है कोई भी, तो उसके multiple causes भी हो सकते हैं.
Speaker 2:  So what we can do, कि हम उस specific error के लिए सबसे पहले तो history में जाएंगे, उनकी frequency को देखेंगे. कि how many times और इसी time पे आया है या नहीं.
Speaker 2:  या बहुत सारी ऐसी चीज़ें. 
Speaker 2: ठीक है? And basically, we can, you know what, apply the Bayes theorem or anything, to come up with a probability कि ये cause हो सकता है. अभी हम sure नहीं हैं.
Speaker 2:  हमें पता नहीं है कि ये cause है या नहीं. So just history को देख के, frequency को देख के.
Speaker 2:  एक तो frequency वाला हो गया. And अभी ये भी, dependencies वगैरह भी आ सकते हैं.
Speaker 2:  यहाँ पर बहुत कुछ है. But simply, एक जैसे कि Rohan भाई ने बोला ना, simply, एक वो ले सकते हैं हम यहाँ पर, और एक ये history वाला ले लो.
Speaker 2:  Simple सा.
Speaker 1:  Hmm, मतलब, the question is like, how would you identify the underlying problem, right. तो जैसा as Rohan suggested, like, as we have the logs of the microservice, right, by looking at the logs and then checking history, we can under— underline, like, what can be the potential cause of this failure, right.
Speaker 2:  Uh, हाँ, yeah. So basically, we will get the direction. हमें ये direction मिल जाएगी, और हम उस direction में ना, extend कर सकते हैं.
Speaker 2:  अभी हम ऐसे तो है नहीं, कुछ बिना check किए पूरा codebase पहले देखें. है नहीं ना?
Speaker 2:  तो अभी पहले देखेंगे ना कि हाँ, specific components ही हम देखेंगे. पूरी नहीं check मारी.
Speaker 2:  So yeah, I think this answer is good. ना, इसमें हम कुछ assume कर रहे हैं.
Speaker 2:  Assume कर रहे हैं कि history exist करती है. History and logs.
Speaker 2:  Logs and—
Speaker 1:  वो करते ही हैं वैसे. Guys, वैसे वो तो करती है. वो तो facts हैं ना.
Speaker 1:  इसको assumption नहीं मानना चाहिए.
Speaker 2:  हाँ.
Speaker 1:  Hmm. Maybe there is some—
Speaker 2:  Hmm, that will be knowns, yeah.
Speaker 1:  Hmm, हाँ, they are facts. Checkable facts, ना. Uh, assumption हम ये मान सकते हैं कि complete होते हैं ना, वैसे वो usually.
Speaker 1:  मतलब, कोई बीच में वो तो नहीं होता.
Speaker 2:  मतलब, मतलब, complete मतलब?
Speaker 1:  अरे छोड़ो यार, ये ज़्यादा— ज़्यादा overcomplicate कर रहे हो. हाँ, ठीक है. I think we can stick to that answer, right.
Speaker 2:  Hmm, right. Logs and history, right.
Speaker 1:  हाँ, हाँ, yeah, logs and history, yeah.
Speaker 1:  Different teams experience service failures, but ownership of resolving them is unclear. How would you identify the people responsible for handling these failures?
Speaker 1:  ओह, अच्छा. So for the different teams— अच्छा, guys, हर एक deployment के लिए या फिर हर एक component के लिए कोई ना कोई होता है ना, जिसने बनाया होता है या फिर वो manage कर रहा होता है.
Speaker 2:  हाँ, मतलब, generally ऐसा होता है.
Speaker 1:  Hmm, hmm.
Speaker 2:  मतलब, कुछ जगह ऐसा होता है कि, in some companies or some teams, deployment is completely handled by a single person. Okay, but then, if you will see in startups, it will be like, if I am the owner of this feature, I will be responsible for the complete deployment. This is in my company.
Speaker 2:  Maybe it will differ for Rohan.
Speaker 3:  Yes, yes. For my company, if there is a testing team, someone give a green signal, something, sign off, we will deploy it. If there is a two or three people deploying the same thing, we must spin it twice.
Speaker 2:  Yeah, so, uh, if we have to—
Speaker 1:  हाँ.
Speaker 2:  बोलो, बोलो.
Speaker 1:  नहीं, नहीं, तो आप बोलो. हाँ, बोलो.
Speaker 2:  नहीं, तो, uh, so the question is like, how we will identify, like, uh, like, different teams. I mean, like, understanding the question, how would you identify the people responsible for handling this feature? Okay, this failure, basically, maybe we two, three have pushed code simultaneously, and one feature broke, right.
Speaker 2:  Maybe we two are— or three are working simultaneously on a single feature, right, and this complete feature broke. Then we have to find the person responsible for this failure, right.
Speaker 2:  If I am— I am correctly getting this question?
Speaker 1:  Hmm, yes, yes.
Speaker 2:  So how—
Speaker 1:  हाँ, हाँ, yeah, right.
Speaker 2:  Yeah, good.
Speaker 1:  एक और चीज़ भी है कि—
Speaker 3:  जो तकलीफ है, और कोई सा responsible—
Speaker 2:  हाँ.
Speaker 3:  हाँ, go ahead, go ahead.
Speaker 1:  अरे, but देखो, हर बार deployment issue नहीं ना होगा. ये तो हो नहीं सकता कि हर बार अगर deploy— last time deployment हुई, तो वही issue होगा. तो हम सीधा, अगर deployment हुई, समझ लो, deployment के बाद error आ गया.
Speaker 1:  So we cannot just confidently say कि हाँ, deployment की वजह से ही error है. We have to investigate for that.
Speaker 1:  That is a whole different issue. Investigation से ही पता लगेगा.
Speaker 1:  हाँ, we can alert the teams, different different teams. But the question is that, अभी कैसे हम उसको पता करेंगे?
Speaker 1:  So हम उसके owner को कर सकते हैं ना, if we— we will have the owner ना, for that thing. Or I don't know about that.
Speaker 1:  Uh, but—
Speaker 3:  Reports is really.
Speaker 1:  Reports is really.
Speaker 2:  Yeah.
Speaker 1:  मतलब, basically, मतलब, एक product—
Speaker 2:  हाँ, बोलो.
Speaker 1:  बोलो, बोलो.
Speaker 2:  नहीं, बोलो, बोलो.
Speaker 1:  हाँ, मैं बोल रहा था, like, like, for one product, we have one repository, right. और उस repository का ही deployment होता है. मतलब, उस code का.
Speaker 1:  कोई branch का. तो, of course, like, if there are multiple teams, तो उस repo पे शायद तीन या चार लोगों ने ही, जो भी लोगों ने काम किया होगा.
Speaker 1:  तो, one thing is, like, we know कि कौन है वो चार लोग. And based on that, we can see the commit history.
Speaker 1:  Commit history, PR history, or whatever. Like, in deployment, we take— generally check, like, whichever code is going to production, whichever code is going to sandbox.
Speaker 1:  Like, we have layers, right. So, uh, we can see कि in this deployment, which part of the code is going to— to be deployed, right.
Speaker 1:  And in that, we can see, like, these three, these four PRs, or these commits get involved. And so, basically, these people can be responsible for this.
Speaker 1:  Like, we can, you know, cut down, like, our search space. Earlier we had the whole team, but now as we are coming to know, like, these commits are going into deployment, we can see, okay, these two, three people can be responsible for this failure.
Speaker 1:  This is, like, just a, you know, scoping down our, you know, search space.
Speaker 2:  Hmm. Yeah, correct.
Speaker 1:  Okay. ठीक है. हाँ, ठीक है.
Speaker 2:  मतलब, अगर किसी को कुछ add करना है तो कर सकते हैं.
Speaker 1:  नहीं, मेरे पास ध्यान नहीं रहा. मैंने काम नहीं ना किया हुआ है companies में. तो मुझे इतना पता नहीं है इसका.
Speaker 2:  हाँ, मतलब.
Speaker 1:  हाँ.
Speaker 2:  Hmm, ठीक है. Rohan, you want to add something?
Speaker 3:  No, no, no. I'm just added that point. If, as Parteek mentioned, we can't directly decide with the help of initial commit.
Speaker 1:  Hmm.
Speaker 3:  We need to reach out to that three or four admins of that repository.
Speaker 1:  Hmm.
Speaker 3:  With that, we can able to find some evidence.
Speaker 1:  Hmm.
Speaker 3:  What is the thing breaking there?
Speaker 1:  Hmm, hmm.
Speaker 2:  Yeah.
Speaker 1:  Basically, we have to collect evidence, like, what— in whatever way we can, right. Like, this can be— if we have to summarize it in one sentence, we have to collect evidence basically.
Speaker 2:  Evidence, देखो, evidence collect करना ना, investigation का part हो गया. हमें पता है क्या करेंगे. देखो, सबसे पहले तो, सबसे पहला step क्या होगा?
Speaker 2:  Ownership देना. कि जो error आया ना, जो उसका owner है, उसको पता चल जाए.
Speaker 2:  या फिर कोई वो service संभाल रहा है, उसको पता चल जाए. So हम बिना पता करे, I don't think that कि हम investigation को शुरू कर सकते हैं.
Speaker 2:  Because first हम करेंगे ना, उस person को पहले notify करेंगे कि हाँ, ये error है. उसके बाद ही investigation शुरू होगी.
Speaker 2:  तो investigation के बाद ownership, I don't think. Cause के बाद ownership देना, I don't think that it can make sense, actually.
Speaker 3:  No, no.
Speaker 1:  कि it can make sense कि अगर हमने fix, मतलब, cause का पता चल गया कि ऐसा-ऐसा हुआ, उसके बाद हम ownership दे सकते हैं. It can actually. But अभी के लिए मैं कुछ कह नहीं सकता.
Speaker 2:  अच्छा, हाँ. Like, मतलब, हाँ. क्या बोल रहा था मैं, भूल गया यार.
Speaker 2:  कि हाँ, कि— कि, like, ownership का जो है, there are two things. Like, कि आप बोल रहे हो कि पहले, uh, देख लो, बंदा ढूंढ लो, कि इस बंदे की वजह से हो सकता है.
Speaker 2:  And then you assign ownership, right. यही बोल रहे हो ना?
Speaker 1:  Guys, yeah, guys, wait. There can be a lot of— एक और reason हो सकता है कि ऐसा failure आ गया कि बहुत स— एक, एक साथ दो teams हैं उसमें. तो उसकी भी ownership देखनी पड़ेगी.
Speaker 1:  Cause, failure, जो भी होते हैं. तो वो भी हो सकता है इसमें.
Speaker 1:  तो उसमें भी ownership. तो बहुत सारे—
Speaker 2:  मतलब, इसलिए, मतलब, मेरी— हाँ, that's— मतलब, मेरी approach इसलिए ये थी कि we should go from bottom up. Like, हम issue देखते हैं. Issue के basis पे देखते हैं कि क्या हो सकता है.
Speaker 2:  फिर owner assign करते हैं. Like, ये मेरी approach थी.
Speaker 2:  But हाँ. Like, क्योंकि in this step, we have to identify the person, right.
Speaker 1:  Hmm, yeah.
Speaker 2:  मतलब, in this— क्योंकि in this step, we have to identify the person. और maybe cut down our sample space to the minimum people. कि like, maybe these three can be responsible.
Speaker 2:  Maybe उनमें से ना भी हो, कोई बड़ी बात नहीं है. और maybe हो भी.
Speaker 2:  But हमें अपने agent के लिए बस— क्योंकि, like, सबको तो notify भी शायद नहीं कर सकते. Like, in a team, if ten or fifteen people are working, तो I don't think it should be good to notify everyone, right.
Speaker 1:  हाँ.
Speaker 2:  Like, everyone is owner of that repository. So that's why I was proposing, like, we should go bottom up. Like, from identifying the issue, and then going downwards toward the person.
Speaker 1:  हाँ. मुझे ये बताओ कि अगर alert आता है, समझ लो एक alert आ गया, तो सबसे पहले वो own-call engineer के पास जाता है ना. कुछ वैसा होता है.
Speaker 1:  On-call engineer होता है, कुछ.
Speaker 2:  हाँ, yes, yes.
Speaker 1:  So हाँ, तो उसको तो— वो, उसको तो हम करेंगे ही. But हमें वो भी करना होगा कि actually में उसका responsible कौन. Actually में in real world कैसे काम करता है?
Speaker 1:  मुझे वो बताओ पहले. मतलब, in real क्या workflow होता है?
Speaker 2:  मतलब, देखो.
Speaker 1:  कैसे assign होता है in real?
Speaker 2:  मतलब, एक होता है, जैसे, if you are in big company or something, तो हर product का एक on-call engineer होता है. And ideally, on-call engineer should have context of everything. मतलब, whatever is there in the product, he will be responsible to fix it.
Speaker 2:  But, like, let's say, I'm telling about in my team, we don't have anything like on-call engineer. We have feature owners.
Speaker 2:  Like, I'm owner of one feature, someone is owner of one feature. So our manager knows, like, I have worked on this feature, or we internally know.
Speaker 2:  We— I have worked, and I have good context about it. So that bug will be assigned to me.
Speaker 2:  So it's like that.
Speaker 1:  हाँ, और ये—
Speaker 2:  ठीक है, Rohan, हाँ.
Speaker 1:  Unknown मिल गया ना, ये कि हमें पता ही नहीं कि team का वो कैसा है, distribution कैसा है. ऐसा भी हो सकता है कि—
Speaker 2:  Yes, yes, yes.
Speaker 1:  Team— हाँ, different teams— Hmm.
Speaker 3:  Basically, the flow— the flow should be, like, just we— we need to notify that repository head and on-call person, so that it will be in the context between that the main head and the on-call person who is working on— who is worked and who is— who is gonna work on that.
Speaker 1:  Hmm. ठीक है now, uh, let's move to the next question. Okay.
Speaker 1:  A production service goes down at 2 AM. What happens to the business, its users, and the engineer team?
Speaker 1:  Production service, uh— अच्छा, 2 AM है ना, तो— अरे, वैसे इसका, uh, regional का भी हो सकता है ना. Regions वगैरह भी आ सकते हैं इसमें.
Speaker 1:  क्या?
Speaker 2:  मतलब, हाँ, multiple regions में हो सकते हैं. Maybe it's 2— maybe it's 2 AM for the engineer, but कोई product user है, मान लो, if you are going in US, उनके लिए सुबह के 1 बज रहे होंगे. तो they will be using our product, right.
Speaker 1:  Guys, tell me a thing, that production service goes down का मतलब ये है कि पूरी down होगी? या फिर कुछ छोटा भी हो सकता है, बड़ा भी हो सकता है?
Speaker 2:  मतलब, मान लीजिए, हो सकता है कोई feature down हो गया, या पूरा भी down हो चुका है. मतलब, worst case में तो आप यही मान के चलोगे कि पूरा down हो चुका है. And this will be irrespective of the region.
Speaker 2:  Like, if it's down in India, it will be down in America. Like, south one, south west region, it will both— it will be down in both the regions, right.
Speaker 2:  Right, Rohan?
Speaker 3:  Yes, yes.
Speaker 1:  अच्छा, तो—
Speaker 3:  Product actually is down if something—
Speaker 1:  अच्छा, मैं क्या कह रहा हूँ कि ये तो completely depend करता है ना कि बंद कितना हुआ. देखो, if the service is, or if anything which is revenue generating, कुछ e-commerce app का ले लो, कुछ, कि उसमें अगर मेरा buying वाला जो feature है, वही बंद हो गया, तो मेरी directly payment बंद हो रही है ना. तो मुझे वो नहीं चाहिए.
Speaker 1:  तो इसका ये कुछ हो सकता है. Because it is completely dependent on the feature.
Speaker 1:  अगर ये दूसरा कुछ feature बंद हुआ. अभी आपने कहा है, खुद— खुद की production service छोटी भी हो सकती है, बड़ी भी हो सकती है.
Speaker 1:  And that is unknown कि कितनी बड़ी है, कितनी छोटी है. So it's completely dependent on the— क्या चीज़ मेरी बंद हुई है, या फिर कौन सी service बंद हुई है.
Speaker 1:  अगर e-commerce platform में मेरी cart add करने वाली कुछ पैसा बंद हुआ है, कि कुछ, मतलब, उसका मैं वो नहीं कर सकता इतना. मेरी revenue generating नहीं है वो.
Speaker 1:  तो वो harm करेगा, but इतना नहीं करेगा business को. Users का भी वही depend है कि अगर वो—
Speaker 2:  जैसे अभी—
Speaker 1:  नहीं पा रहे हैं. हाँ, right, बोलो. Continue.
Speaker 2:  जैसे अभी, मतलब, एक तो ये e-cart वाला तो एक option है ही. मतलब, जो आपने suggest किया. Like, it's a loss, but not that big.
Speaker 2:  मतलब, है ये भी एक loss ही, of course सी बात है. But if you will see, अभी कुछ time पहले जैसे Cloudflare down हो गया था, तो पूरा ChatGPT और सब कुछ बंद हो गया.
Speaker 2:  So it's a very major loss. क्योंकि सब चीज़ें Cloudflare use करती हैं.
Speaker 2:  मतलब, a lot of companies are using Cloudflare, right. तो it depends on, like, what products we are using.
Speaker 2:  It depends a lot. Like, Cloudflare जब down हुआ था, तो they have to pay heavily to everyone, like ChatGPT and everyone.
Speaker 2:  Because everyone was using that.
Speaker 1:  Hmm.
Speaker 2:  So if we— if we are preparing for the worst case—
Speaker 1:  एक सेकंड, guys. हाँ, क्या हुआ?
Speaker 2:  Hello? Rohan bro was saying something, I think.
Speaker 1:  No, no, it's— I'm saying, it's a kind of dependency. Is my voice breaking or clear?
Speaker 2:  नहीं, clear है.
Speaker 1:  But now it's clear.
Speaker 2:  हाँ.
Speaker 1:  Okay, okay. Just I'm saying, it's a kind of dependency. If something goes down with the Cloudflare, the entire services would be down.
Speaker 1:  Like, as Parteek mentioned with the e-commerce example, if something— if at 2 AM, if payment gateway is down, then the rest of the things will be working. Like, that microservice is down for the particular time.
Speaker 1:  So users can able to just roam around between the products, and they can able to add it, add to cart, and they can able to buy later. Maybe that is a possible case.
Speaker 2:  Hmm, yeah. So it depends, like, whether you are directly providing a service, or maybe you are just, you know, giving a third-party integrator. Like, payment service or something like Cloudflare, right.
Speaker 1:  Yeah, yeah, right.
Speaker 2:  Yes, yes.
Speaker 1:  Right.
Speaker 2:  ठीक है.
Speaker 1:  Hmm.
Speaker 2:  And engineer—
Speaker 1:  So for business—
Speaker 2:  अच्छा, बोलो, अच्छा, नहीं हुआ क्या? ठीक है.
Speaker 1:  What is— a production goes down, what happens to the business, its users, and the engineering team. So for business, तो I think it's ultim— मतलब, we have to answer this, right, ultimately, how it will impact these three people. So, uh, for business, तो ultimately, uh, तो it's a loss only, right.
Speaker 1:  चाहे वो third-party हो या कोई भी product हो. अगर service down जा रही है, production service, तो it's a loss only for business, right.
Speaker 1:  Like, loss in terms of monetary loss also, and reputation loss also.
Speaker 2:  Yeah.
Speaker 1:  Okay?
Speaker 2:  हाँ.
Speaker 1:  Credibility is very important in terms of software, and if you are providing any SaaS or service, okay. So for business, they will lose their credibility, and along with monetary loss will be there.
Speaker 2:  Hmm.
Speaker 1:  Okay. Coming to the users— users, तो like, they won't be able to access that service. Depends, like, how frequently they are using.
Speaker 1:  Maybe for us, like, as a software developers, we use ChatGPT a lot. Okay, if ChatGPT goes down, it will impact us a lot.
Speaker 1:  But maybe at the same time, if, like, I'm not using UPI every two minutes or every five minutes, it will be like payment when I have to do. So if it will go down for even one hour, maybe I will not even know about it.
Speaker 1:  Right?
Speaker 2:  Hmm, correct.
Speaker 1:  So for users, it depends on their use cases. Like, how they are— how, uh, you know, frequently they are using that service, and how important that service in their life. Okay?
Speaker 2:  Hmm.
Speaker 1:  Coming to the engineering team— engineering team की तो लगदी— लगेगी, लगेगी. फिर उसमें तो कोई alternate नहीं है. मतलब, ultimately, they have to work on it.
Speaker 1:  There is— I don't think so they have any other option.
Speaker 2:  Hmm.
Speaker 1:  हाँ.
Speaker 2:  Okay.
Speaker 1:  And even— if anyone wants to add something.
Speaker 2:  No, I'm okay. I'm okay.
Speaker 1:  ठीक है now. An engineer receives an incident alert, work through everything they currently have to do before identifying the cause. अच्छा.
Speaker 2:  Hmm.
Speaker 1:  Before identify the cause, what they have to do. अच्छा, currently what they have to do. अच्छा.
Speaker 2:  तो, uh, incident आया. सबसे पहले तो वो देखेंगे ना कि वो incident पे act करना, वो भी है, sensible भी है कि नहीं. Guys, alerts noise होते हैं ना.
Speaker 2:  मतलब, noise वाले alerts आते हैं ना. मतलब, completely noise है.
Speaker 1:  हाँ, आते हैं.
Speaker 2:  हाँ, तो सबसे पहले वो क्या करेगा? Alert आया. सबसे पहले he will identify that.
Speaker 2:  Wait, should we even, you know, gather evidence for it or not. क्योंकि कई चीज़ें होती हैं जिसपे act करने का कोई फायदा नहीं हो सकता.
Speaker 2:  So वो भी हो सकता है. सबसे पहले identify करेगा कि करना भी है कि नहीं.
Speaker 1:  हाँ.
Speaker 2:  Hmm, मतलब, वो— वो देखेगा कि क्या इसकी priority क्या है. Like, if you know there are P0, P1, and P2 bugs, right, तो वो उसकी identify करेगा. मतलब कि, कि किस rating का bug है.
Speaker 1:  हाँ.
Speaker 2:  Who are the users which are impacted. Like, this is also one thing which is— which is— which is, मतलब, in my opinion, matters. Like, if there are some big stakeholders in your company.
Speaker 2:  Let's say you are making a product, and only— and a lot of people are using it. Okay?
Speaker 1:  Hmm, hmm.
Speaker 2:  And it goes down. Maybe it's not that valuable, but if you are making a product, only five people are using it, but they are very paid.
Speaker 1:  Hmm.
Speaker 2:  Like, if one of your product is used by Elon Musk, Sam Altman, and everyone, you will be most careful— more careful about that. And this is just my opinion. Maybe it's not the same for everyone.
Speaker 1:  Hmm.
Speaker 2:  So, yeah. So basically, it will identify, like, the use case, who is— who is the affected user, and based on that, it will, uh, it will assign priority to it. Like, what— what you have mentioned.
Speaker 2:  Like, whether it's useful or it's not useful.
Speaker 1:  हाँ, हाँ.
Speaker 2:  Right?
Speaker 1:  Correct.
Speaker 2:  Hmm.
Speaker 1:  Okay, uh—
Speaker 2:  And before— hello?
Speaker 1:  Continue.
Speaker 2:  Yes, yes, you're audible.
Speaker 1:  Uh, before take— before take— just we need to see the log sheet, and we need to start the work.
Speaker 2:  Hmm, hmm.
Speaker 1:  Before putting— after getting an incident alert.
Speaker 2:  Hmm.
Speaker 1:  Hmm.
Speaker 2:  हाँ.
Speaker 1:  Hmm, ठीक है. ठीक है then we can, I think, close it now. हाँ.
Speaker 1:  An engineer spends hours repeatedly checking logs, metrics, and deployment history. Which parts of the investigation should be automated?
Speaker 1:  अरे, simply, decision वाले humans के पास जाएंगे. एक तो, uh, अगर वो undo नहीं हो सकते, सबसे पहले तो.
Speaker 1:  See, because investigation वगैरह तो logs check करना, उसके history check करना, then ranking देना कि क्या हो सकता है, क्या नहीं. There, they can be easily automated. 
Speaker 1: ठीक है. अब decision वाले, deployment करना, इसमें, uh, production में ही जाना चाहिए कि नहीं. And देखना कि fix, कि मतलब, उसने कोई error तो नहीं किया.
Speaker 1:  And ऐसे-ऐसे बहुत सारी चीज़ें हैं ना जो judgement में जा सकती हैं. कि जिसमें human होना ही चाहिए.
Speaker 1:  Risky चीज़ें, basically.
Speaker 2:  Before—
Speaker 1:  हाँ, तो देखो, इसका मैं बहुत ही simple सा example देता हूँ. पहले भी कि अगर job है ना आपकी, समझ लो आपकी payment करने की job है, तो आपको क्या करना पड़ता है? लोगों को ढूंढना पड़ता है. 
Speaker 1: ठीक है? लोगों के number डाल के ढूंढना पड़ता है. और फिर amount select करना है, cross-check करना है amount को.
Speaker 1:  फिर आपको दबाना है. मतलब, payment करनी है बस.
Speaker 1:  अब अगर उस— हम उस process को automate करने जाएंगे ना AI agent से, तो हम क्या होना चाहिए? हमारे पास सबसे पहले तो side-by-side ना evidences होने चाहिए.
Speaker 1:  कि हाँ, ये देखो, मैंने cross-check किया है कि नहीं, हाँ, amount इतना ही है ना, कि नहीं, हाँ. ताकि मैं बस, मेरा काम क्या हो?
Speaker 1:  बस एक button दबाना. और but— वो button दबाने वाला काम मेरा होना चाहिए.
Speaker 1:  क्योंकि at the end, payment मेरे पैसे कट रहे हैं. तो that judgemental task should be me.
Speaker 1:  और ऐसा automate होना चाहिए कि मैं उसपे trust कर पाऊं. 
Speaker 1: ठीक है? हाँ, तो वो चीज़ है. Before making a decision.
Speaker 1:  तो जो भी parts हैं जिनपे हम decision वाले नहीं हैं, तो we can automate that easily. Very easily.
Speaker 2:  Hmm, basically I can—
Speaker 1:  Hmm.
Speaker 2:  हाँ.
Speaker 1:  Continue, continue.
Speaker 2:  Yeah, and we can add, like, something like after doing a fix in a code, before deploying it, we need to involve a human in a loop. Uh, whether the fix is correct or not.
Speaker 1:  हाँ, guys—
Speaker 2:  Yeah, basically what?
Speaker 1:  Don't— don't bring technology in this. Don't bring human in the loop. Just answer the question.
Speaker 1:  Simple. कोई context नहीं.
Speaker 2:  Hmm. Yeah.
Speaker 1:  Hmm.
Speaker 2:  Just— just—
Speaker 1:  Yeah, what?
Speaker 2:  हाँ.
Speaker 1:  नहीं, bro, go on, go on.
Speaker 2:  Nothing, bro. Just— just to validate before doing anything. Any major operation.
Speaker 1:  Yeah, yeah.
Speaker 2:  Yeah, what Parteek has also mentioned. Like, all the judgemental related task, and— and after validation, we should move further. So, like—
Speaker 1:  Yes, yes.
Speaker 2:  See, we have three things. Like, we have logs, we have metrics, and we have deployment. So log and metrics can be automated.
Speaker 1:  Automated.
Speaker 2:  Like, whatever we are getting from logs and metrics, we can combine them and make a detailed summary. Maybe very brief summary. So that— that human should not have to go through all the logs and check the metrics, like, how many times this issue has occurred.
Speaker 2:  This thing can be— can be did, you know, agentic. This thing can be automated, but deployment should be done by human ultimately.
Speaker 2:  Right?
Speaker 1:  Hmm, yes, yes.
Speaker 2:  Okay. Let's go to the next question.
Speaker 1:  ठीक है. Some debugging decisions require experience and judgement. How would you distinguish repetitive investigation from the decisions that require human?
Speaker 1:  We have already answered it. Human expertise क्या हो सकता है?
Speaker 1:  कि, uh, देखो, अब हम जो decision ले रहे हैं ना, तो वो blindly तो click नहीं करेगा. Human भी देखेगा ना कि उसने जो decision लिया है, उसने जो— जो किया है काम, वो sensible भी है क्या नहीं.
Speaker 1:  हाँ, और वो fix भी कर रहा है कि नहीं. अब let's say कि, uh, हमारा क्या हो गया?
Speaker 1:  हमारे agent ने कुछ fix किया. 
Speaker 1: ठीक है? और वो fix हो गया. But then human see कि जिस method से उसने किया ना, वो आगे जाके future में एक problem कर सकता है खड़ी.
Speaker 1:  या फिर production में इतना अच्छा नहीं चलेगा वो. या फिर जल्दी बंद हो जाएगा.
Speaker 1:  So that's— that is expertise ना, कि human देख रहा है उसको कि क्या-क्या उसने किया. At the end ही देख रहा है चाहे.
Speaker 1:  उसने— agent ने काम किया, और human उसको देख रहा है बस. But उसके पास इतना तो experience है कि उसको पता चल जाए कि हर एक step अच्छा भी है या नहीं.
Speaker 1:  या फिर future में उसको कर भी सकता है कि नहीं. Impact कितना कर सकता है.
Speaker 1:  या फिर, हाँ, ऐसी-ऐसी चीज़ें. तो वहाँ पर human expertise आएगी ना.
Speaker 1:  तो we have answered this question previously, but इसको थोड़ा सा और extend कर दिया हमने, basically. कि human को हर एक step अगर दिख रहा है ना, कि जो— जो agent ने लिया है, then it can easily, you know, find out that, हाँ, whether it should go in the production or not.
Speaker 1:  So this is my answer, my view.
Speaker 2:  Like, you were— you were saying agent to decide whether it's a safety fix or whether it's a, like, not safety fix.
Speaker 1:  I am— I am saying that. देखो, agent क्या करेगा? Let's see.
Speaker 1:  यार, मैं तो एक तो ना बहुत सारी layers से गुजर चुका हूँ ना. So I am fix.
Speaker 1:  देखो, workflow, चलो मैं बताऊँगा तो नहीं सबको previously. मैं क्या कह रहा हूँ?
Speaker 1:  कि समझ लो कि agent ने एक fix किया, या फिर एक fix propose किया. अब उसने कहा कि हाँ, हम ये-ये fix करेंगे इसमें.
Speaker 1:  और at the end, हम इसको deployment में कर सकते हैं. ये human से पूछा उसने. 
Speaker 1: ठीक है? Like, basically, you were talking about human in the loop ना. So this thing.
Speaker 1:  अब human क्या करेगा? Basically, वो steps को तो देखेगा.
Speaker 1:  कि हाँ, agent क्या-क्या diagnosis दे रहा है. या फिर, अब इसने ये दिया, और आगे जाके हमारा क्या-क्या impact हो सकता है.
Speaker 1:  So that will be dependent on the experience ना. कि human को इतना तो पता है experience से, कि अगर ये चीज़ गलत हुई, या फिर इस— इतना तो उसके पास experience होगा कि हाँ, आगे जाके ये चीज़ problem बन सकती है.
Speaker 1:  या फिर production में ये अच्छी नहीं चलेगी. या फिर ये दूसरी problems भी खड़ी कर सकती है.
Speaker 1:  पिछली services fail हो सकती हैं. तो वो experience human judge करेगा उसको, उसके output को.
Speaker 1:  कि हाँ, ये सही भी है कि नहीं. तो मैं वो कह रहा हूँ कि human expert— the human expertise is getting distinguished like this.
Speaker 1:  वो अपना दे रहा है, diagnosis दे रहा है सब कुछ. कि हाँ, देखो, हम ये-ये करेंगे.
Speaker 1:  Human approval के पास है खड़ा. अब human देखेगा, अब judge करेगा वो कि हम इसको production में भेजेंगे या नहीं.
Speaker 1:  Judge कैसे करेगा? देख के actually में कि agent ने सब कुछ सही decide किया या नहीं.
Speaker 1:  So I am saying this. हाँ.
Speaker 2:  हाँ. Got it, got it. Just involve— just involving a human into a— just in this, uh, pipeline.
Speaker 1:  हाँ, we have already answered it.
Speaker 2:  Decisions whether— yes, yes, to— whether it will be impacted in a future or it is a safe fix.
Speaker 1:  हाँ, right, correct.
Speaker 2:  Like, judging a— basically judging an agent.
Speaker 1:  हाँ, yeah. Agent's power.
Speaker 2:  Whether it's done a right thing or not.
Speaker 1:  हाँ.
Speaker 2:  Yes, yes, got it. Makes sense, makes sense.
Speaker 1:  Hmm, okay.
Speaker 2:  ठीक है, I also agree with it.
Speaker 1:  Hmm, ठीक है. Engineers take too long to resolve incidents because information is scattered across different systems. Uh, what information would they need to identify the root cause?
Speaker 1:  Root cause को identify करने के लिए उनको कौन-कौन सी information लगेगी? Uh, root cause को identify करने के लिए, um.
Speaker 2:  Logs, they need logs.
Speaker 1:  हाँ, logs चाहिए.
Speaker 2:  यहाँ पे हम discussed that. Main thing is logs.
Speaker 1:  Hmm, logs, metrics, and maybe after that, uh, they have to— after that, मतलब, once they will check the logs, failure logs, they have to check the code also, right? Repository, like, in which part of this the code is written, right?
Speaker 2:  Hmm.
Speaker 1:  So, I think that's it. Maybe there can be some issue with the requirements also, right? We have some, uh, what we can say, uh, this happens generally a lot of times with me.
Speaker 1:  Like, something is working in my local because in my local I have some different version of Python, but in my production there is some different version. And we have some requirements or you can say some, uh, libraries, right?
Speaker 1:  And there is some difference in the libraries also, like what we are using. So this is also one thing which can happen, but it— it will also be mitigated under the code inspect, uh, when we are inspecting the code.
Speaker 1:  So logs and just the code access, I think, is sufficient for now.
Speaker 2:  हाँ, और ठीक है. और इसमें, guys, dependencies लगेगी क्या? वो कर सकते हैं क्या check?
Speaker 2:  Dependencies, मतलब जो होते हैं, अगर कोई service fail होगी तो वो दूसरी service के कारण, कारण की वजह से.
Speaker 1:  हाँ, dependencies.
Speaker 2:  तो ऐसा, ऐसा कुछ, हाँ.
Speaker 1:  Okay, that will be there. Dependencies will be there. हाँ.
Speaker 2:  Like, मेरे opinion में तो, I think, ये है. Logs, dependency, and code break, that's it.
Speaker 1:  हाँ, ठीक है then. I think we can move on, right? Simple answer, guys.
Speaker 1:  We are just giving the direction to the cloud, and then AI will extend it, and then we will review it. Basically simple.
Speaker 1:  हाँ, so one point. An engineer makes an incorrect diagnosis and applies an unnecessary fix.
Speaker 1:  What could happen to the application and its users? अच्छा, incorrected diagnosis या so unnecessary fix के कारण भी error आ सकते हैं ना?
Speaker 2:  मतलब, ये हो सकता है उसने unnecessary fix किया हो, तो जो existing issue था, वो issue तो रहे ही रहा.
Speaker 1:  हाँ.
Speaker 2:  मैं consider कर रहा हूँ कि उसके इस fix की वजह से.
Speaker 1:  तो okay, voice breaks. Hello?
Speaker 1:  अरे, मेरा network— अरे यार, पापा, बंद हो गया.
Speaker 2:  वो, वो, चार्जिंग ही नहीं आ रहा.
Speaker 1:  हाय, हाय, हाय. एक मिनट.
Speaker 2:  हेलो, गाइस, हेलो, हेलो.
Speaker 1:  हाँ, हाँ, आवाज़ आ रही है, भाई.
Speaker 2:  आ रही है, आ रही है.
Speaker 1:  ओके.
Speaker 2:  हाँ, ठीक है. So क्या, अरे, फिर से continue करना यार, मैंने सुना नहीं.
Speaker 1:  हाँ, क्या question था, भैया?
Speaker 2:  आदर्श was also there in this, in our group.
Speaker 1:  कहाँ गया आदर्श?
Speaker 2:  No, I wasn't.
Speaker 1:  हेलो?
Speaker 2:  हेलो, हेलो, हेलो, हेलो.
Speaker 1:  हाँ, हेलो.
Speaker 2:  हेलो.
Speaker 1:  अच्छा.
Speaker 2:  हाँ.
Speaker 1:  कोई और भी आया क्या?
Speaker 2:  हाँ, हाँ, वही तो.
Speaker 1:  कौन आया, कौन आया?
Speaker 2:  अरे यार, आदर्श.
Speaker 1:  अच्छा, ठीक है, ठीक है. अच्छा, चलो, गाइस, अरे, can you continue? यार, मैंने सुना नहीं इसके, मतलब, अभी कहा था ना आपने कि मैं assume कर रहा हूँ, उसके बाद कट गई थी.
Speaker 1:  मैंने सुना नहीं. Continue करना.
Speaker 2:  अच्छा, हाँ. So, आदर्श, bro, we are at question number 1.8. कुछ ज्यादा अभी हम लोगों ने discuss नहीं किया है.
Speaker 2:  थोड़ा बहुत ही किया है. I think you can also join us, right?
Speaker 2:  From your only. इतनी बहुत ज्यादा कुछ हमने बहुत बड़ी बातें की नहीं हैं इससे पीछे. 
Speaker 2: ठीक है. बाकी, we have transcript, so उससे हम बना ही लेंगे आगे के जो बनाने हैं notes. तो हाँ, हम क्या बोल रहे थे?
Speaker 2:  We were discussing about unnecessary fix. तो basically, और इससे हमें क्या बताना है?
Speaker 2:  What will be the impact, right? Application and user.
Speaker 2:  तो user का तो इससे काफी simple impact है. Like, if one feature is breaking and it went to the engineering team, and ultimately still it's breaking, right?
Speaker 2:  So it will take some time to deploy. Okay?
Speaker 2:  Even if it's a P0 bug, it will take some time to deploy. At least 5-7 hours.
Speaker 2:  And when, uh, and even when, if it's breaking, even then if it's breaking, it will cause a very bad effect on the user. Okay?
Speaker 2:  So this is the very obvious. Like, let's say you are trying to order something from Amazon, okay, and it's breaking.
Speaker 2:  And after 5 or 7 days, you are again trying to order, and Amazon has, you know, listed it everywhere, now our service is up, and you are still facing the same issue. It will, it will have a very bad impact on the user, right?
Speaker 2:  For user's perspective, this is my opinion. So for user's perspective, it is very bad, like, the feature is still breaking.
Speaker 2:  And coming to this, uh, second thing, like, application. So we have two, uh, separate, uh, concern over this application.
Speaker 2:  One thing is the, uh, the fix shouldn't have, like, if the fix haven't breaken, you know, haven't broken anything else, any other feature, then it's completely, you know, the loss of the engineering team, the work which has done, and it's a completely unnecessary fix. And if it breaks something else also, then तो, you know, they are screwed.
Speaker 2:  Like, this is just my opinion. Like, if, if one feature is breaking, and for trying to fix that, you are breaking another feature, this should not happen, ideally.
Speaker 1:  Yes, yes.
Speaker 2:  You guys can put.
Speaker 1:  It should not impact, uh, other functionality, which is, like, current work functionality.
Speaker 2:  Yeah, at max. Yeah, at max. Maybe it won't, like, the, uh, you know, the, uh, issue causing feature is not fixed, that is even acceptable, then, you know, breaking something else.
Speaker 2:  This is just my opinion. You guys can put your thoughts.
Speaker 1:  अरे, एक मिनट, कौन से question में थे हम? हम तो, uh, अच्छा, हाँ, ये थे. हाँ, ठीक है.
Speaker 2:  इसी में था ना?
Speaker 1:  हाँ, ठीक है. I agree. I agree.
Speaker 2:  1.8 नहीं, कौन से? 8 पे.
Speaker 1:  1.8. I agree, yeah.
Speaker 2:  तो basically, similar सा ही question है.
Speaker 1:  कर लो marker.
Speaker 2:  ठीक है.
Speaker 1:  Okay.
Speaker 2:  Okay, understanding the product.
Speaker 1:  Indian event.
Speaker 2:  What would have what would have investigated? What capability should a system provide immediately?
Speaker 1:  Immediately, है ना, after an incident occurs. अच्छा, so engineer investigation से पहले क्या-क्या होना चाहिए? Immediately.
Speaker 1:  अरे, हमारे system वो भी करेगा ना, एक ये बता देगा कि ये noise है, या फिर ये actually में बढ़िया incident है. ऐसा करके कुछ, अगर एक incident आया तो.
Speaker 1:  तो sensitivity.
Speaker 2:  Issue.
Speaker 1:  हाँ. And then, अगर वो बड़ा भी है, तो, uh, देखो, अगर छोटा है, तो वो notify कर देगा. 
Speaker 1: ठीक है? Log कर देगा उसको. And it will again notify that.
Speaker 1:  Notification तो जाएगी ना. 
Speaker 1: ठीक है. And, अच्छा, बड़ा incident है, तो सबसे पहले वो क्या करेगा? Investigation से पहले.
Speaker 1:  Uh, it can, क्या कर सकता है वो? Hmm, basically, give a direction or something.
Speaker 1:  कि ये-ये हो सकता है, या फिर पीछे, uh, recent deployments दिखा सकता है वो.
Speaker 2:  मतलब, अगर वैसे है, तो ideally हमें पता.
Speaker 1:  Hmm.
Speaker 2:  मतलब, ये पता करने के लिए कि बड़ा incident है कि नहीं, हमें ये पता होना चाहिए ना कि, मतलब, investigate थोड़ा बहुत करना ही पड़ेगा ना.
Speaker 1:  हाँ, हाँ.
Speaker 2:  मतलब, incident बड़ा है या छोटा है, ये पता करने से भी पहले.
Speaker 1:  हाँ, yeah.
Speaker 2:  मतलब, और investigate, मतलब, ऐसा नहीं कि पूरा सब कुछ investigate करना है. Maybe.
Speaker 1:  हाँ, कुछ-कुछ.
Speaker 2:  कितने users उससे affected हैं. The number of affected users.
Speaker 1:  Hmm.
Speaker 2:  कुछ, जो भी costing है, या cost में loss है. These metrics should be first thing. These metrics should be the first thing to be evaluated.
Speaker 2:  कि मतलब, इससे कितने users affected हैं, और क्या इसका issue है. Like, blast radius कितनी है.
Speaker 2:  That is more important. उसके basis पर हम उसे assign कर सकते हैं priorities.
Speaker 1:  Hmm.
Speaker 2:  Hmm.
Speaker 1:  Hmm.
Speaker 2:  आदेश, आदेश भाई, चले गए क्या?
Speaker 1:  हाँ, हाँ.
Speaker 2:  कौन-कौन है इसमें? अभी तीन लोग हैं क्या हम? तीन लोग हैं क्या हम?
Speaker 1:  हाँ, वापिस आदेश चला गया.
Speaker 2:  Hmm, hmm.
Speaker 1:  ठीक है then. Uh, immediately है ना.
Speaker 2:  We'll do, we'll do one.
Speaker 1:  Hmm.
Speaker 2:  We'll do one WhatsApp group. Like, we'll add Siddhartha as well.
Speaker 1:  अरे, जा रहे हैं क्या? आप भी जा रहे हो क्या?
Speaker 2:  No, no, no, no. No, no, just I'm, I'm saying.
Speaker 1:  Hmm.
Speaker 2:  ये हो गया voice question, guys.
Speaker 1:  हाँ, back to, back to question 9. 9 और 1.9.
Speaker 2:  अरे, guys, मुझे ये, मुझे, मुझे ये बताओ.
Speaker 1:  हाँ.
Speaker 2:  मुझे, मुझे ये बताओ कि engineer, सबसे पहले तो, uh, engineer को क्या पता चलना चाहिए? अगर, if you are, अपने experience से बताओ कि अगर कुछ ऐसा है automation का, तो आप क्या करोगे कि हाँ, मुझे ये पता चल जाए सबसे पहले. जो, जिसमें, या फिर कोई दर्द भी है कि हाँ, सबसे पहले मैं ये पता करूँगा.
Speaker 2:  बिना पीछे investigation से पहले. कि कुछ ऐसा बताओ मुझे.
Speaker 1:  मतलब, अगर engineer side से बोल रहे हो कि, मतलब, अगर मेरे को कोई issue हो रहा है, और मुझे कोई बोले कि भाई, ये fix करना है, तो क्या मुझे पता चल जाए?
Speaker 2:  हाँ.
Speaker 1:  हाँ, पहले मुझे ये बताओ कि.
Speaker 2:  तो.
Speaker 1:  As a human, हाँ.
Speaker 2:  मतलब, as a engineer, अगर मुझे fix करना है.
Speaker 1:  हाँ.
Speaker 2:  तो यार, मैं तो, वो, वैसे भी, पहली बात तो यही है कि अगर मुझे suggestion मिल जाए कि इन तीन-चार जगहों में से कोई issue हो सकता है, जिसकी वजह से fight रहा है, तो that तो best है. मतलब, मेरे को पूरा investigate नहीं करना पड़ेगा. जैसे मान लो, ये investigate करेगा जो investigation वाला part है.
Speaker 2:  एक तो first investigation जो हमने रखा है कि priority assign करना. और फिर दूसरी investigation है, जिसमें हम देख रहे हैं कि क्या fight सकता है.
Speaker 2:  Like, मान लो, थोड़ा code का access भी है उसके पास, deployment logs, सब चीजों का access है. 
Speaker 2: ठीक है? तो उस basis पे भी तो वो कुछ, मतलब, AI समझ सकता है ना कि ये issue है, ये code है, क्या कुछ fight सकता है इसकी वजह से. है ना?
Speaker 2:  Right? तो अगर मैं being an engineer हूँ, तो मैं तो चाहूँगा कि भाई, मुझे कुछ थोड़े points-points रख के दे दे भाई.
Speaker 2:  कि दो-तीन points हैं कि इनकी वजह से fight सकता है. Like, ये आप check कर लो सबसे पहले.
Speaker 2:  मतलब, मुझसे बोले कि ये दो-तीन points तो check कर लो. You should test these points first.
Speaker 2:  And after that, maybe इससे fix हो जाए, और ना भी हो. Then do continue your research.
Speaker 2:  मतलब, मेरे को कोई, मतलब, मेरे को being an engineer, मुझे फर्क नहीं पड़ता कि कितने लोग इससे affected हैं, या क्या इसकी costing है.
Speaker 1:  Yes, yes.
Speaker 2:  मुझे क्योंकि fix करना है.
Speaker 1:  Mainly the affected area. Which, which part of the users is affected? Is it in a top priority or not?
Speaker 1:  And we will, if, if required, we will contact a senior engineer. And we'll ask what is a, what is the following steps to be followed to resolve this issue.
Speaker 1:  He will be giving a, a go there. Like, just see that logs, or just, just see that any service is down, or something like that.
Speaker 1:  Yeah. That was, that was the debugging work, I guess, in the companies.
Speaker 1:  Debugging.
Speaker 2:  अच्छा, initial. अरे, guys, बताओ मुझे.
Speaker 1:  Hello.
Speaker 2:  समझ लो, before investigation, अगर basically, देखो, investigation तो होगा, है ना. Before investigation, अगर कुछ direction मिल गया आपको, कुछ hint मिल जाए कि हाँ, ऐसा-ऐसा हुआ है, recent deployment है ये, या फिर कुछ भी वैसा है, before investigation. एक basically direction सी मिल जाए.
Speaker 2:  तो वो भी ठीक होगा ना, hint सी मिल गई. Because after investigation, we will ultimately find out the root cause after testing and all of that.
Speaker 2:  But उससे पहले, engineer को क्या चाहिए? उससे पहले, immediately क्या चाहिए?
Speaker 2:  एक direction चाहिए ना. कि देखो, हाँ, ये हुआ है, और ये भी हो सकता है.
Speaker 2:  या फिर, देखो, अगर agent क्या करे, recent, अगर तो वो recent deploy. अभी हमें नहीं पता कि वो चीज हमारी deployment से हुई है.
Speaker 2:  अभी हमें नहीं पता. But अगर उसकी timing बहुत ही ज्यादा close है, तो it can be a thing ना.
Speaker 2:  कि हाँ, हो भी सकता है कि देखो, deployment अभी हुई थी, तो, uh, what it, वो ऐसा mean, मतलब, हो सकता है कि इसी वजह, इसकी वजह से ही हुई है. So it can mean that as well.
Speaker 2:  तो वो क्या कर सकते हैं? सबसे पहले, जो-जो हम easily, basically, जो कि, या 30 seconds, या 60 seconds में, हमें जो-जो investigation, uh, evidences मिल सकते हैं ना, हम उनको collect कर सकते हैं.
Speaker 2:  And then we can form a rough direction. कि हो क्या सकता है actually में.
Speaker 2:  Because direction के basis पे ही हम investigation करेंगे. हम investigation ऐसे blindly नहीं करेंगे. 
Speaker 2: ठीक है? We need a particular direction for it. कि last time अगर ये हुआ था, या फिर कुछ भी ऐसी चीजें.
Speaker 2:  अभी मैं कुछ define नहीं कर रहा. क्योंकि investigation करने के लिए भी तो हमें पता होना चाहिए ना कि हमने हुआ क्या है actually में.
Speaker 2:  ताकि हम उस particular component में जा सकें, या फिर उस service में जा सकें, या फिर इस file में जाके ठीक देख सकें कि इसमें कुछ है या नहीं है. So वो चीज, वो चीज हम engineer को दिखा सकते हैं.
Speaker 2:  कि हम, uh, basically, ये-ये हो सकता है actually में. तो अभी हम यहाँ पर investigation करेंगे.
Speaker 2:  The thing is immediately ना. तो I am thinking in this direction.
Speaker 2:  बाकी, uh. मतलब, हाँ, मैं.
Speaker 1:  Hmm, hmm, नहीं. I also suggested similar. कि like, being an engineer, मुझे पता चल जाए कि भाई, यहाँ-यहाँ issue हो सकता है.
Speaker 1:  कुछ hints मिल जाए. ताकि मेरा काम आसान हो जाए.
Speaker 1:  बस.
Speaker 2:  हाँ.
Speaker 1:  That's it, right? मतलब, AI, मतलब, जो agent है हमारा, वो हमें बता दे, भाई, यहाँ-यहाँ issue हो सकता है. Based on recent deployment, based on recent code changes, या logs जो मैं बता रहा हूँ.
Speaker 1:  बाकी, it's up to me कि how I am. Then I should, अगर मुझे कुछ hint मिल जाए, तो it's give, it's good only.
Speaker 1:  Like what you are also suggesting, right?
Speaker 2:  Hmm. हाँ.
Speaker 1:  तो yeah, I think.
Speaker 2:  हाँ.
Speaker 1:  आ गया idea.
Speaker 2:  बस. Good answer. Good answer.
Speaker 1:  Answer सही था ये वाला. I like it. What do you guys, uh, any other thoughts?
Speaker 1:  Or I can just continue?
Speaker 2:  नहीं, I think it's fine.
Speaker 1:  Hmm, ठीक है then.
Speaker 2:  कर लो.
Speaker 1:  Okay, uh, debugging assistant can explain an error, but cannot help resolve it. What additional capabilities would it, would be required to move from explanation to remain? अरे, वही है ना, कि अगर वो कुछ error को explain कर रहा है, तो उसके बाद तो step क्या है?
Speaker 1:  Explain करने के बाद, सबसे पहले तो वो बताए कि इसका ये-ये fix हो सकता है. उसके बाद test करके, human को दिखा दे कि fix हुआ कि नहीं.
Speaker 1:  Capabilities क्या हैं? Act करने की capabilities हैं ना.
Speaker 1:  तो इसने तो सीधा ही दे दिया answer इसका, I think. Help to resolve it.
Speaker 1:  क्या additional capabilities होनी चाहिए? Move from explanation to remedation.
Speaker 1:  So basically, uh, evidence collection, उसके बाद diagnosis देना, history में देख के, या फिर कहीं भी experience, human के experience use करके, कहीं पर भी. Diagnosis देने के बाद, उसको fix करना actually में.
Speaker 1:  Test करना. कि वो जो अभी हमने diagnosis किया, उसने issue को fix किया कि नहीं.
Speaker 1:  या फिर उसने, uh, क्या हो सकता है कि कोई-कोई दूसरा issue तो नहीं raise किया. ऐसे-ऐसे basic-basic चीजें को test करना.
Speaker 1:  Then after, uh, human approval, या फिर कुछ भी ऐसा. Basically, उसके बाद deployment वगैरह होगा ना, तो उसके बाद वो तो later steps हैं.
Speaker 1:  But सबसे पहले तो error को समझना. उसके बाद human को, या direction देना.
Speaker 1:  उसके बाद खुद evidence collection करना, उस direction को use करके. उसके बाद evidence हो गए, उसके बाद, uh, evidence से हमें cause पता चल जाएगा.
Speaker 1:  Cause पता चल गया, तो cause से हम fix लिख सकते हैं एक. अब fix लिखा, उस fix को test करना कि वो actually में work भी किया या नहीं.
Speaker 1:  So ऐसा-ऐसा कुछ हो सकता है. Test करने के बाद, human को दिखा देना, with proper evidences, with proper sources, कि हाँ, यहाँ से आया ये, ऐसा-ऐसा हुआ था, इसको मैंने ऐसे rank किया.
Speaker 1:  So a lot of things can be done. This is my answer, my view.
Speaker 2:  Hmm, बोलो अब कुछ.
Speaker 1:  Guys, I am audible ना?
Speaker 2:  ठीक है, मतलब, हाँ, audible.
Speaker 1:  हाँ, you are audible.
Speaker 2:  You were answering.
Speaker 1:  Same as the previous question only, like.
Speaker 2:  Hmm, hmm, hmm.
Speaker 1:  Related to that. Similar question.
Speaker 2:  पिछला वाला तो immediately वाला.
Speaker 1:  मतलब, हाँ, वही कि, वही है ना कि.
Speaker 2:  Hmm.
Speaker 1:  Like, what additional capabilities, like, uh, हम कर सकते हैं तो.
Speaker 2:  Hmm.
Speaker 1:  हाँ, वही, मतलब, जो हमने पीछे discuss किया पिछले question में. It's kind of similar only. बाकी थोड़ा तो AI भी समझ कर लेगा, यार, cloud अभी आ गया.
Speaker 2:  हाँ, ठीक है.
Speaker 1:  Okay, an AI system identifies a possible fix, but applying it could affect production. अच्छा, who should be responsible for authorizing that action? Human, जो भी उसका engineer है, या फिर जो भी उसको approve कर रहा है.
Speaker 2:  Human, yeah.
Speaker 1:  कौन approve कर रहा है? Uh, जो कि service की, service के लिए responsible होगा. Simple.
Speaker 1:  या फिर on-call भी हो सकता है, but on-call को अभी रखेंगे नहीं हम. I don't think that.
Speaker 1:  हाँ, simple, human.
Speaker 2:  हाँ.
Speaker 1:  अच्छा, kind of PR, PR review.
Speaker 2:  हाँ, simple human review, कोई एक बंदा जो responsible होगा उस code के लिए, या उस product के लिए. He will be responsible for approving. है ना, right?
Speaker 1:  Hmm, yeah, correct.
Speaker 2:  Hmm, ठीक है.
Speaker 1:  Okay, an AI system claims that it has repaired an application. Claims, अच्छा. But the application is still returning errors.
Speaker 1:  How would you independently establish whether the repair worked? We have talked it, ना?
Speaker 1:  अच्छा, क्या हो सकता है कि independent checker हो सकता है, जिसके पास, uh, agent की reasoning नहीं होगी. उसके पास basically, उसका काम क्या है कि बस check कर पाए.
Speaker 2:  मतलब, basically.
Speaker 1:  Hmm.
Speaker 2:  हाँ, तो basically, generally, product की testing team रहती ही है. मतलब, irrespective of, आप AI से fix कराओ, या human करो fix.
Speaker 1:  Hmm.
Speaker 2:  Product की एक testing team, मैं मान के चलता हूँ, रहेगी.
Speaker 1:  Hmm.
Speaker 2:  और मान लो, testing. होना चाहिए, who will be responsible for testing. Okay, because AI can do mistakes, right?
Speaker 2:  तो यही, I think, this is the scenario they are giving. Like, AI has claimed, like, we have fixed this issue, but it's still breaking.
Speaker 2:  So it, I'm in, ideally, it should not go in production. Like, uh, like, if it will go in production, again, it will break, right?
Speaker 2:  This similar thing which we discussed in the beginning. Loss of time and everything.
Speaker 2:  तो ultimately, it should, there should be someone responsible to take it to production. As we have discussed in the initial phases, there were logs, metrics, and deployment.
Speaker 2:  Deployment was taking care of a, a, by, by, is taking care by a human, right? We discussed.
Speaker 1:  Hmm.
Speaker 2:  So before that deployment, the testing should also be done.
Speaker 1:  But testing who करेगा?
Speaker 2:  By a human, or someone, like, there should be automated testing.
Speaker 1:  हाँ, automated testing.
Speaker 2:  जो भी, अगर मान लो.
Speaker 1:  हाँ, बोलो, बोलो.
Speaker 2:  हाँ.
Speaker 1:  क्या we can, we can run some, uh, scripts, like, these are the checkpoints to be like each AI agent? Before.
Speaker 2:  सबसे पहले तो, guys, देखो.
Speaker 1:  To run all the, all the checkpoints, the check.
Speaker 2:  Repair work का करना है ना, कि repair work भी किया कि नहीं. तो हम सबसे पहले तो, देखो, यहाँ पर, यहाँ पर भी human को घुसाने की जरूरत नहीं है. मैं अगर बताऊँ तो, easily हम एक deterministic layer लगा सकते हैं यहाँ पर.
Speaker 2:  कि जो-जो incident हुआ है ना हमारा, उसको हम basically side-by-side play करके देख लेंगे. कि मैंने similar सा play किया, तो अगर तो repair work करा होगा, तो of course वो error नहीं देगा.
Speaker 2:  अब दूसरी testing हो सकती है और भी, कि इसकी वजह से दूसरी कुछ effect तो नहीं हुआ. But मुझे देखना है ना कि मेरा repair काम भी कहीं आए कि नहीं.
Speaker 2:  So I can do a thing, bunch of, like, बहुत बार मैं देख सकता हूँ कि उसी incident को, या फिर similar incidents like this, I can play it. And I can see कि अब वो similar behavior, uh, produce कर रहा है कि नहीं.
Speaker 2:  अब वो error दे रहा है कि नहीं. तो simply यही है ना, independently क्या है?
Speaker 2:  एक independent layer लगा देंगे. और क्या?
Speaker 2:  हाँ. यहाँ पर भी human को हटा सकते हैं हम.
Speaker 2:  Simple. और human को हम results दिखा सकते हैं test के.
Speaker 2:  मैं वो कह रहा हूँ. Human review कर लेगा.
Speaker 1:  Hmm, मतलब, जो basically हम एक pipeline, जो भी automated pipeline है testing की, वो run करके, ultimately, before deploying, क्योंकि हमने बोला कि deploying एक human ही करेगा deployment, तो वो बस उसके results देख लेगा, that's it. Right?
Speaker 2:  हाँ, ऐसे. अरे, guys, यहाँ पर technology का नाम नहीं लेना था, वैसे इसलिए नहीं लगा. हम ज्यादा कुछ technology का नाम ले रहे हैं.
Speaker 2:  So हाँ, यही था. Test होंगे independently, side-by-side, देख लेंगे अब वो आगे जाके और detail में होगा.
Speaker 2:  घुसेंगे हम. Tension मत करो इसकी. 
Speaker 2: ठीक है.
Speaker 1:  हाँ, हाँ.
Speaker 2:  An AI system cannot establish the root cause because telemetry is incomplete. अच्छा. How should it behave?
Speaker 2:  देखो, अगर root cause नहीं निकल रहा है इसकी वजह से, it should escalate ना, या फिर it should ask for the human for that particular piece of evidence. और अगर humans के पास भी नहीं है, तो humans ही देखें फिर.
Speaker 2:  देखो, वो क्या करेगा? Behave कैसे कर सकता है?
Speaker 2:  Hello? Hello, hello.
Speaker 1:  हाँ, हाँ.
Speaker 2:  थोड़ी आवाज break हो गई थी बीच में.
Speaker 1:  Yeah, before, yeah, before.
Speaker 2:  हाँ, तो मैं.
Speaker 1:  Okay, okay.
Speaker 2:  हाँ, तो मैं, मैं क्या कह रहा हूँ कि देखो, अब telemetry incomplete है, तो root cause नहीं निकल रहा. तो जितना भी, जितना भी उसने evidence collect किया है, it will grab it, and it will give it to the human, basically, in manner way, of course, in organized way.
Speaker 1:  Hmm.
Speaker 2:  कि देखो, ये-ये evidence मुझे मिला है, ये मेरा evidence मुझे नहीं मिल रहा है. या तो अगर आप दे दो मुझे evidence, अभी मैं कर सकता हूँ अपनी research continue. अब उसके बाद तो वो human पे है ना, कि वो क्या करेगा.
Speaker 2:  हमने तो दे दिया, जो-जो हमने काम किया ना, हमने सीधा फेंक दिया. कि ये देखो, ये-ये मैंने अभी तक किया है, मेरे पास ये-ये evidence नहीं है available, तो मैं root cause नहीं निकाल सकता.
Speaker 2:  मैं guess भी नहीं कर सकता कुछ. तो this can be the ideal behavior ना.
Speaker 2:  क्योंकि अब आगे जाके हमें कुछ पंगे तो लेने नहीं हैं. तो जो अभी हमें नहीं मिल रहा है, तो हम वो confess कर देंगे, क्योंकि वो.
Speaker 1:  हाँ, मतलब, कुछ.
Speaker 2:  Hmm.
Speaker 1:  हाँ, मतलब, फालतू कुछ ऐसे तुक्का मारने से अच्छा, like, instead of guessing, we should directly identify. We are not able to correctly identify the root cause, but these can be the possibilities, जो भी हमें मिल गया, based on whatever telemetry data we have.
Speaker 2:  हाँ.
Speaker 1:  Instead of, like, guessing something, or maybe, you know, instead of guiding towards wrong direction, we should give, we should honestly say, कि we only have this much data with us, and, uh, and this is what we can conclude from it, or these are the possibilities, right?
Speaker 2:  हाँ, yeah, correct. Possibilities दे सकता है हाँ, उन-उन evidences से, हाँ. 
Speaker 2: ठीक है.
Speaker 1:  Hmm.
Speaker 2:  An ordinary AI, हाँ, an ordinary AI debugging system provides suggestion while an engineering platform can investigate what additional responsibilities distinguish. अरे, additional क्या है, इसने खुद ही तो दे दी. It can act, or it can, it will give suggestion, or it can act.
Speaker 2:  Additional responsibilities, what additional.
Speaker 1:  Hmm.
Speaker 2:  Distinguish. Additional responsibilities यही है ना, कि वो cover भी करेगा. This is simple answer, इसका तो answer देने की जरूरत नहीं है.
Speaker 1:  मतलब, uh, क्या बोल रहे हैं कि एक जो assistant होता है, वो सिर्फ suggestion देता है, while an engineering platform can investigate, coordinate actions, and verify recovery. Basically बोल रहे हैं कि if there is a human, instead of an AI, what human will do, it will investigate, and will debug it, and ultimately it will check, like, everything is working fine. But if it's an AI, okay, what it will do is, it will ultimately only suggest, right?
Speaker 1:  This is what they are saying. So what additional responsibility distinguish these two products, okay?
Speaker 1:  Like, uh.
Speaker 2:  By these two products, if.
Speaker 1:  हाँ, दो product हैं, एक fix.
Speaker 2:  हाँ, दो product, एक.
Speaker 1:  एक suggestion वाला, एक fix करने वाला. बस. Suggestion भी देगा, ये fix भी करेगा.
Speaker 2:  हाँ, मतलब.
Speaker 1:  बस, ये बस, और कुछ नहीं. Yeah, continue.
Speaker 2:  मतलब, basically दो product हैं, one is taken care of by someone who is ultimately fully responsible for everything, and one is from AI, जो suggestion दे रहा है, basically, right?
Speaker 1:  हाँ, yeah, correct.
Speaker 2:  तो what additional responsibility distinguish these two products? Responsibilities तो फिर, मतलब, जो suggestion वाला है, उसकी तो फिर responsibilities काफी कम हो गई हैं, क्योंकि वो सिर्फ suggest कर रहा है. It is not taking any major actions, okay?
Speaker 1:  Hmm.
Speaker 2:  But जो दूसरा वाला है, वो पूरा end-to-end, पूरे actions ले रहा है.
Speaker 1:  Hmm.
Speaker 2:  तो उसकी responsibility, I think, थोड़ी ज्यादा है, मतलब, थोड़ी क्या, पूरी है फिर, पूरी चीज उसपे है. So it should have high credibility, basically.
Speaker 1:  हाँ, simple, yeah, correct. Simple. We don't have to extend, yeah, I don't think that इतना complex करने की, इसका simple सा answer है.
Speaker 1:  Uh, Rohan, we can go ahead, or you have some.
Speaker 2:  No, yeah, yeah, we can, we can, we can.
Speaker 1:  Oh, yeah, I think so.
Speaker 2:  No, no, no, we can go ahead.
Speaker 1:  हाँ.
Speaker 2:  Fifteenth question, uh, engineers refuse to trust an AI system with production incidents. Uh, production, हाँ. What evidence controls and guarantees would make them comfortable using it?
Speaker 2:  Basically, देखो, अब if you are an engineer, आपको क्या चाहिए? आपको चाहिए कि मुझे सब कुछ सबसे पहले तो पता हो, कि वो क्या कह रहा है actually में.
Speaker 2:  और मेरे पास सारी authority भी हो, कि मैं control कर सकता हूँ agent को, कि हाँ, ये कर, ये-ये मत कर. और हाँ, मैं सब कुछ actually में देखूँ, अगर वो act, अगर, क्योंकि, यार, देखो, ये uncomfortable, uncomfortable भी होता है ना, कि थोड़ा, before approving it blindly, कि अगर ये ऐसा हो गया तो, because ultimately, at the end, human को ही feel होगा, जो भी होगा.
Speaker 2:  AI को feel नहीं होगा कुछ, अगर उसने गलती की तो.
Speaker 1:  Hmm.
Speaker 2:  तो सबसे पहले तो हम क्या कर सकते हैं? Uh, evidence, evidence क्या होंगे? सबसे पहले तो basically, एक trusted source होगा ना, जिससे उसने information उठाई है.
Speaker 2:  अभी हम उस evidence collection को भी design करेंगे, but वो बाद का काम है. हम ऐसा assume करेंगे कि हमारे पास जो evidence है ना, जो कि हमें मिला है, वो हमने उठाया है sources से, जो कि अभी company के हैं, ठीक है?
Speaker 2:  और हम उसको actually में रख भी सकते हैं, कि जो भी evidence हमें मिले ना, हम उसको link दे देंगे, या फिर कुछ destination दे देंगे, कि हाँ, यहाँ से उठाया हमने. मतलब, ताकि हम ensure कर सकें कि ये जो हमने evidence उठाया ना, ये trusted है, ये company से ही उठाया, हमने खुद-खुद से नहीं बनाया ये, ठीक है?
Speaker 2:  Controls क्या हो सकते हैं? कि it should not have controls to, uh, basically, put the thing into product, uh, thing into production, or do any task which.
Speaker 1:  बोलिए, बोलो, थोड़ी.
Speaker 2:  Uh, do a task which can basically lead to, uh, ठीक है, कोई भी ऐसा task जो भी आगे जाके हमारी फड़वा सकता है, basically, ठीक है, जो reversible भी नहीं है, हाँ, जिसको हम reverse भी नहीं कर सकते, और जिसकी cost बहुत ज्यादा high है, अगर वो गलत हो गया तो. वो वाले task, basically, यार, जो भी हमने बात किया अभी पीछे, judgmental वाले, वही. Guarantees क्या हो सकती हैं?
Speaker 2:  कि it will not act it.
Speaker 1:  मतलब, जो basically.
Speaker 2:  हाँ.
Speaker 1:  It should not act by itself, और basically, जो भी वो actions ले रहा है, उसके, they should have, like, proper, uh, मतलब, documentation type का होना चाहिए, like, from where, like, अगर मान लो उसने ये logs के basis पे कुछ वो करा है, कि like, this is what is the root cause because of this log, तो उसे, उसे कहीं लिख देना चाहिए, ताकि human can also trust that, and ultimately, जब finally उसने पूरा कर दिया, तो it should run tests, like, automated tests, और इसके results होने
Speaker 1:  चाहिए, like, this is bare minimum, in my opinion.
Speaker 2:  Hmm, yeah, comfortably using it ना, कि actually में वो भी करे, बस basically, उसको पता, पता हो वो क्या रहा है, ठीक है, और trusted हो.
Speaker 1:  मतलब, बता सके, वो खुद बता सके human को, हाँ.
Speaker 2:  हाँ, yeah.
Speaker 1:  मतलब, कुछ भी guess ना करे, proper वो होने चाहिए.
Speaker 2:  Guarantees हम यही दे सकते हैं.
Speaker 1:  Evidence होने चाहिए.
Speaker 2:  Guarantees हम ये दे सकते हैं कि वो कुछ भी guess नहीं करेगा, ठीक है? वो evidence भी रखेगा आपके सामने, और अगर कुछ नहीं मिल रहा उसको genuinely, तो वो बताएगा, uncertainties अपनी खुद बताएगा, कि हाँ, ये नहीं मिल रहा है मुझे, तो you can hand off, you can just, you know, मतलब, hand off कर देगा वो time पे. तो ऐसी-ऐसी guarantees हो सकती हैं, कि हाँ, simple.
Speaker 2:  Okay, yeah, and.
Speaker 1:  Basically, it should have a better context.
Speaker 2:  Hmm, better context means what, my?
Speaker 1:  क्या? Before, before changing, before changing or touching anything in our code or.
Speaker 2:  हाँ.
Speaker 1:  Something like that.
Speaker 2:  It should have, देखो, नहीं, नहीं, evidence collect करने के बाद, वो उसको देखेगा ना, test करके. तो test करने के बाद, वो human को दिखा देगा. The question is, कि हमें उनको comfortable करना है ना.
Speaker 2:  Context तो हम engineer को देंगे, कि देखो, ये-ये है, uh, ये evidence मिला, हाँ, context engineer को देंगे, तो he can trust it ना, उसको पता चल जाए कि हाँ, मिला क्या है actually में, और क्या-क्या हुआ. So हाँ, simple.
Speaker 1:  I think.
Speaker 2:  Nice.
Speaker 1:  दो layer complete कर दी, और दो section complete कर दिए, nice man.
Speaker 2:  Well.
Speaker 1:  अरे, कितना टाइम हुआ अभी हमें discussion करते हुए? मतलब, अभी बातें कर रहे थे, कितना टाइम हुआ है?
Speaker 2:  डेढ़ घंटे के आसपास, like, 1.5 hours.
Speaker 1:  Nice. So एक, दो, कितने किए अभी?
Speaker 2:  We have लगभग 12 or 13 layers, right?
Speaker 1:  हमारे पास, हाँ, 13 layers हैं.
Speaker 2:  I think.
Speaker 1:  15 questions किए. अरे, यार, एक मिनट.
Speaker 2:  Basic.
Speaker 1:  Nice यार, 5 मिनट में एक question कर दिया हमने, nice.
Speaker 2:  Hmm, basically, अगर 10-12 layer करनी है, तो लगभग, मतलब, 5 या 7 दिन में हो जाएगा, अगर रोज़ 2-2 घंटे भी करेंगे, तो I think.
Speaker 1:  Okay, but basically.
Speaker 2:  Hmm, hmm.
Speaker 1:  Okay, guys.
Speaker 2:  Rohan, you can start.
Speaker 1:  Hmm, बोलो.
Speaker 2:  No, no, I'm just saying, in one week we can able to complete the.
Speaker 1:  Hmm, hmm.
Speaker 2:  15 layers, something like that.
Speaker 1:  अरे, ये क्या हो गया? Hmm, easy peasy.
Speaker 2:  Hmm, hmm, hmm.
Speaker 1:  ठीक है, divide. अच्छा, ये करें क्या फिर आगे?
Speaker 2:  हाँ, मतलब, layer 1 तो at least पूरी कर ही लेते हैं आज ना, फिर आगे का देखेंगे, जो भी है.
Speaker 1:  ठीक है, defining the product outcome. The team has 6 months to build the platform, and, but the initial budget only supports a small implementation. अच्छा, हाँ.
Speaker 2:  MVP का.
Speaker 1:  Capabilities would contribute the smallest genuinely. अरे, इस-इसका answer ना, Venkat ने दिया था, बड़ा अच्छा. Do you have any points guys?
Speaker 1:  आप अपने points रखो, उसके बाद मैं बताऊँगा. वो बड़ा सही point था मेरे लिए.
Speaker 2:  Hmm.
Speaker 1:  The team is capable of doing everything, so good.
Speaker 2:  Hmm.
Speaker 1:  From my view, like, we will, we will develop any future in the terms of budget, and we'll go, we'll, we'll just progress that thing, or we'll extend that thing as per the requirement, as per the business requirement.
Speaker 2:  Hmm.
Speaker 1:  Hmm, basically.
Speaker 2:  Does that make sense?
Speaker 1:  Hmm, kind of, uh, that's what I also want to add. Like, based on the, uh, like, the business requirements or the features which will be used, like, you know, which will be highly used.
Speaker 2:  Yeah, on priority.
Speaker 1:  If it's implemented on priority, we should use that, and, uh, and as our business is increasing, we should, you know, scale it up, right? This is generally what happens in every product. So basically, we should make an MVP, like, most valuable product, whichever possible from the requirements, and then we can proceed further, and scale it.
Speaker 2:  हाँ, yeah, depends upon the requirement and the scale.
Speaker 1:  Hmm, yeah, continue.
Speaker 2:  Yeah, go ahead, Parteek.
Speaker 1:  So I'm saying that, देखो.
Speaker 2:  No, no, just go ahead.
Speaker 1:  MV, हाँ, MVP हम बना रहे हैं approve करने के लिए ना, तो अब उसमें क्या हो सकता है? हमें, Venkat ने बड़ी सही बात की थी कि अभी 20% जो efforts हैं ना हमारे, तो 80% results contribute करते हैं, तो हम ऐसी चीजें देखेंगे जो चीजें हैं ना, छोटी-छोटी या फिर कुछ बड़ी भी. अभी हम सब कुछ तो cover करेंगे नहीं, of course, हर कुछ feature तो cover करेंगे नहीं.
Speaker 1:  But that 80% जो भी चीजें हैं ना, कि जो भी दर्द देती हैं, जैसे कि अभी scattered information है, उसको इकट्ठी करना, then there are other things as well, तो वो जो चीजें हैं ना, वो 80% जो pain है, तो वो हम 20% effort से ही कर सकते हैं, उसको achieve कर सकते हैं. उसने ये बात बड़ी सही कही थी.
Speaker 1:  तो हमें बस उस 20% work को करना है, हमें उस 80% effort, उसको ढूँढना है, जो कि हम, जिसको हम automate कर सकते हैं इस time में. तो मैं वो कहना चाहता था कि capabilities क्या-क्या हो सकती हैं, कि जो कि सबसे पहले तो actually में बड़ी हैं, major वाली, कि अगर हमने engineer को बताई कि हाँ, ये हम कर सकते हैं चीज, तो वो actually में या तो खुश हो जाएगा ना, कि यार, time बहुत बच रहा है, या फिर कोई pain बहुत ज्यादा solve
Speaker 1:  हो रहा है. 100% तो नहीं कर सकते पूरा, मतलब कर सकते हैं, आगे जाके करेंगे, extend करके करेंगे. But if we are even able to do the 80% of it, या फिर even 60 or 50 भी, बहुत बड़ी रकम है, ठीक है?
Speaker 1:  तो we are, first of all, saving a lot of time of an engineer, and stress भी, stress की भी बात है, कि engineer stress में भी आते हैं. So ऐसी-ऐसी चीजें, generally small product क्या होगा?
Speaker 1:  Small product, कि हमने, हमें वो-वो features add करने हैं, या फिर वो-वो चीजें automate करनी हैं, जो कि हमारी major problem solve करते हैं. Major, minor problems भी होंगी, but वो minor भी दर्द देने वाली होंगी, but वो आगे जाके करेंगे.
Speaker 1:  We have to prove ना कि हमारी capability, हम capable हैं actually में करने के लिए. So we can do something like this.
Speaker 1:  So it's basically an MVP.
Speaker 2:  Basically.
Speaker 1:  Answer.
Speaker 2:  Yeah, basically an MVP, in which we will be solving the major pain points, right?
Speaker 1:  हाँ, major pain points, correct.
Speaker 2:  Hmm.
Speaker 1:  हाँ, okay, agree.
Speaker 2:  Okay.
Speaker 1:  Stakeholders want to see the platform working end-to-end, design a demonstration that begins with an incident, and, incident, and ends with verified recovery. ये रही, एक मिनट. Uh, end-to-end work करना है, design a demonstration that begins with an incident, अच्छा, and ends with a verified recovery.
Speaker 1:  Demonstration दिखानी है ना, तो.
Speaker 2:  मतलब basically.
Speaker 1:  Workflow दिखाना है ना इसमें.
Speaker 2:  मतलब basically पूरा दिखाना है कि आपका product चल रहा है, and like, this, this incident happened, and how, like, every layer होना चाहिए, and ultimately, finally, वो solve हो जाना चाहिए, like, recovery, complete recovery का हमें पूरा process दिखाना है, I think.
Speaker 1:  हाँ.
Speaker 2:  So.
Speaker 1:  वो, अरे, एक मिनट, इसमें अगर मैं पूरा detail में घुस जाऊँ, तो वो तो बहुत बड़ा हो जाएगा, एक मिनट. इसमें यही होगा ना, verified recovery है ना, what to say, design a demonstration. Demonstration, guys, what do you mean by demonstration?
Speaker 2:  Basically, जो आपने product बनाया है, so you will be having investors or big people, right, तो आपको उसको demonstrate करना पड़ेगा, पूरा end-to-end. This is what they are asking, कि like, end-to-end पूरा आपको चला के दिखाना है उसे. Basically, जो तुमने MVP बनाया है, उसका demonstration देना है तुम्हें, you have to give live demonstration.
Speaker 1:  अच्छा, verified.
Speaker 2:  और we told you.
Speaker 1:  अरे, what is, what is the workflow?
Speaker 2:  अरे, workflow बताऊँ क्या? मेरे पास, मेरे पास है actually में workflow, जो मैंने किया था design पिछली layer पे, तो मैं वो बता सकता हूँ, easily.
Speaker 1:  Okay.
Speaker 2:  Uh, but guys, I think.
Speaker 1:  Just.
Speaker 2:  Your, your, your thoughts matter too, तो just अपने thoughts रखो कि क्या होना चाहिए. मैं अब संधू की तरह थोड़ी दिखा दूँगा फिर.
Speaker 1:  Hmm, hmm, hmm. Like, तो, uh, वही, जैसे हम लोगों ने अभी decide किया कि, uh, we should have MVP, right? तो उस MVP में हम लोग बनाएँगे जो main चीज है, मतलब basically, वो तो working हमारा होना ही चाहिए, and उस working में भी, uh, मतलब, कोई, मतलब.
Speaker 2:  देखो, एक, एक, एक है, मैं एक चीज करता हूँ, working, वो पता है, उसमें ना, major ना, workflow उसमें होना चाहिए, बस जो edge cases होते हैं ना, हम उसको, उससे वो हटा सकते हैं, ऐसे, मेरे दिमाग में random thought आया अभी, edge cases वगैरह, अभी, अभी के लिए हटा सकते हैं उस MVP में, but continue.
Speaker 1:  Hmm, मतलब ज्यादा हम edge cases में ना घुस के, मतलब, जो हमारा major overall, मतलब जो, मतलब, kind of, देखो, edge cases क्या होते हैं, मुश्किल से जो 5% या 10% of the time भी नहीं आते हैं, ठीक है, but there is something 80% जो fixed होता है, right? तो हमें उस 80% पे focus करके, I think, वो हम deploy कर सकते हैं, and it should work correctly, right? And end-to-end flow तो वही है जो हम इतनी देर से ऊपर से discuss करके आ रहे
Speaker 1:  हैं, कि एक issue आएगा, agent logs देखेगा, metrics देखेगा, based on that priority assign करेगा, फिर based on code changes या जो भी commits या जो भी हैं, उस basis पे वो एक बंदा ढूँढेगा जो उसके लिए responsible हो सकता है, या दो-तीन बंदे ढूँढेगा, या एक ऐसा बंदा ढूँढेगा जो उस repository के लिए responsible है, और वो किसी और को assign कर दे, right? तो kind of workflow तो on a high level यही है, अभी हमने पूरे major उसके discussions नहीं करे, but high level
Speaker 1:  workflow तो I think यही है, and ultimately, based on us, like, हम शायद agent को अगर code पे write का access भी देना चाह रहे हैं, तो based on that, agent को fix भी जो उसे लग रहा है, it should fix based on all the evidences, वो fix करना चाहिए, and ultimately, a human will be there, who will be there for checking और approving the final agent, like, हाँ, this is ready to be deployed again.
Speaker 2:  हाँ, तो high level में ये हो सकता है ना, high level में कि incident आया, और जो भी आपने अभी priority buckets वगैरह दी, या फिर जो भी थी, तो उसके basis पे, अगर बड़ा incident है, तो और क्या था उसमें, जो कि अभी हमने decide किया ना, initial वाला देना engineer को, तो छोटी सी investigation करके direction दे दी, direction decide की, उसके बाद full-on investigation की, investigation के बाद उसने एक fix लिखा, या फिर multiple fixes हो सकते हैं, but अभी के लिए एक
Speaker 2:  fix लिखा, उसके बाद उस fix को test किया, अब test को detail में तो घुसेंगे नहीं, test किया, और test के बाद उसको, अगर वो test pass हुआ, ऐसा लग रहा है कि वो अच्छा है, तो human को दिखा देगा कि हाँ, मेरे evidence collection के ये steps थे, मेरे, uh, मतलब, fix ये था मेरा, मेरी testing का ये sequence था, या फिर कुछ भी था, and then human can review all of the things that he has done, तब उसके पास इतना experience तो होगा कि वो
Speaker 2:  ये सब कुछ देख के पता लगा सकता है, इसमें कुछ problem है या नहीं है, उसने सब कुछ सही किया कि नहीं है, either he can approve, मतलब, approve कर सकता है या reject कर सकता है, यही है ना high level वाला, जो जब भी हम आए हैं इसमें, high level, फिलहाल के लिए high level, detail में नहीं घुसा मैं अभी.
Speaker 1:  High level है, sorry agent.
Speaker 2:  हाँ, high level यही है ना कि उसने बस investigate किया, देखो, incident आया, investigation की, and investigation के बाद fix लिखा, fix लिखने के बाद क्या, test कर देगा, test कर देगा, अगर वो work किया, actually में work किया, तो उसके बाद ही human को दिखाएगा ना, जो कि, हाँ, देखो, ये देखो, ये work किया, या ऐसे-ऐसे work किया, और सब कुछ फेंक देगा कि इसने क्या-क्या किया, workflow दिखा देगा, और क्या हो सकता है इसमें, high level basically.
Speaker 1:  Hmm, hmm, yeah, yeah, yeah, exactly यही है.
Speaker 2:  हाँ, but आगे जाके हम इसको पूरे detail में घुस जाएंगे, उसकी टेंशन मत करो, but basically for that, हाँ, simple, चलो, should we move ahead?
Speaker 1:  Yes, yes.
Speaker 2:  Yeah, alright. If you have any thoughts, just say it, guys, Whispr Flow is a recording, Claude can easily extend on it, अगर उसको genuinely अच्छा लगा तो, अगर कोई point हो, बोल दो, बिना बोल के बोल दो, कोई नहीं सोचे, बोल दो, हाँ, चलो. Management wants to establish whether the platform is worth investing in, which measurable outcomes would demonstrate its effectiveness, if it is cost, if it is, uh, first of all, costing less than human, and, uh, help us to generate more revenue, uh, things like that,
Speaker 2:  तो वही होगा ना, कम खर्च.
Speaker 1:  मतलब basically कि अगर, hmm, हाँ, मतलब, time कम लग रहा है, मान लो, उसी, मतलब, with human, अगर same चीज को 5 दिन लग रहे हैं, but with AI, मतलब, with AI plus human, वो same चीज को 2 दिन लग रहे हैं, तो मतलब थोड़ी, uh, what we can say, efficiency बढ़ जाएगी, तो ultimately, उससे, मतलब, अगर, मतलब, basically, there is a human, जैसे हमने शुरू के lectures में पढ़ा भी था, like, human involvement also has a cost, right, of course, हम लोग free में काम तो
Speaker 1:  नहीं करते कहीं भी, ठीक है, तो it also has a cost, तो ultimately, there is a trade-off, like, in AI, you should, you are investing something, right, and in human, you are also investing, but ultimately, अगर combine करके दोनों को, there is an increase in efficiency, ठीक है, and efficiency increase हो गई है human की, ultimately, it's, you know, better for the company, मतलब, revenues better हो रहे हैं, या जो भी better हो रहा है, ultimately, तो basically, जो human cost है, that is getting less,
Speaker 1:  and it is, मतलब, जितना वो कम हो रहा है, थोड़ा सा AI cost भी बढ़ रहा है, but ultimately, उससे profit होना चाहिए, that is the main, uh, goal, I think, for, मतलब, जो business के लिए होता है.
Speaker 2:  तो इसको मैं कैसे, इससे, ऐसे कर सकता हूँ ना, देखो, जो कि हमारा profit या फिर कुछ भी होता है ना, ये profit या फिर कुछ भी, effectiveness मान लो इसको, इसको मैं classify कर सकता हूँ दो चीजों में, एक हो गया money, एक हो गया time, अब आगे money को मैं classify कर सकता हूँ cost में और revenue में, अब time का तो वही है ना, कितना time, तो अगर जो भी मेरा कर रहा है ना, AI SRE, अगर मैं ये सब कुछ मिला दूँ, while
Speaker 2:  assuming that my quality of, my quality है ना, जो भी मेरी है, fixes की या फिर कुछ भी, is staying constant, and it is matching with the human, so अगर ये चीज मेरी human से overall, अगर मैं इसको money में convert करूँ, basically revenue में convert करूँ, क्योंकि ultimately, अगर cost कम हो रही है, तो मेरा revenue बढ़ रहा है, अगर time बच रहा है, तो उस बचे हुए time में मैं ज्यादा पैसे कमा रहा हूँ, so we have, we can change time and cost into money
Speaker 2:  ना, मतलब, profit ना, तो अगर इन सबको मैं पैसे में change करूँ, revenue में change करूँ, we are changing the three variables into one, पैसे में change करूँ ना, तो अब ये जो मेरा पैसा है ना, ये human जो भी कर रहा है, उससे ज्यादा होना चाहिए, मतलब, basically, जब human कर रहा था ना, उससे ज्यादा होना चाहिए, जब human वो task perform कर रहा था, या फिर क्या हो सकता है, इसको हम cost में भी कर सकते हैं, कि time save की जगह, कितना time, हाँ,
Speaker 2:  time save क्यों कह रहा हूँ मैं, इसको cost में change कर दो, कि इसको छोड़ दो, या तो ले लो कि जब human कर रहा था, तो हमारी कितनी cost लग रही थी, और जब AI कर रहा है, तो हमारी कितनी cost लग रही है, और उसमें time भी ले लो, पैसे भी ले लो, resources भी ले लो, उसको calculate करो, total निकालो cost का, human का भी देख लो, AI का भी देख लो, and then compare कर दो, basically, अगर, और हमारे अगर substantial difference है
Speaker 2:  उसमें, actually में, तो yeah, then we can go to the AI, अब effectiveness, as I am prove कर सकते हैं आराम से, कि अगर वो ज्यादा आ रही है तो, what do you think about this?
Speaker 1:  Hmm, मतलब, makes sense, क्योंकि ultimately, for company, जैसे हम लोग सिर्फ वॉच करते हैं, like, कि हमारी efficiency कैसी रह रही है, और ये वो, but for company, ultimately, like, अगर हम company के बड़े लोगों को convince करना है, for them, you should talk in terms of money, कि like, हम इतना money save कर रहे हैं, इतना money generate कर रहे हैं, ठीक है, तो अगर एक, मान लो, एक बंदा है, एक महीने में, मान लो, सिर्फ 5 bugs fix कर पाता है, ठीक है.
Speaker 2:  Hmm, hmm. Uh, hello, hello, hello, am I audible?
Speaker 2:  Hello, hello, hello, hello. अरे यार.
Speaker 2:  हाय गाइस, हाय गाइस.
Speaker 2:  अरे यार.
Speaker 2:  Hello, hello, hello.
Speaker 1:  हाय लेवल, like, he will, he will mention our call, wait.
Speaker 2:  अरे आ गया मैं, आ गया मैं, आ रही है ना मेरी आवाज़.
Speaker 1:  But apart from that, we need to, yeah, hello, hello, hello Parteek.
Speaker 2:  हाँ, अभी आ गई, भाई, शेयर कर दो, भाई, स्क्रीन, कहाँ चले गए थे?
Speaker 2:  अरे पता नहीं, नेट को क्या हो गया.
Speaker 1:  आ गया, आ गया, भाई, आ गया.
Speaker 2:  Hmm, I am sharing my screen, okay.
Speaker 1:  हाँ, अभी भी आवाज़, अभी भी ब्रेक ही हो रही है, थोड़ी-थोड़ी आपकी.
Speaker 2:  अरे यार, ये क्या है, भाई, नेट का सीन, आज ही होना था क्या, अब, अब क्लियर है या नहीं, मुझे बताओ.
Speaker 1:  कहाँ तक हुआ है?
Speaker 2:  अरे, मैं बताता हूँ ना, एक मिनट, मेरी स्क्रीन.
Speaker 1:  Hmm, better है, अभी better है.
Speaker 2:  हमें audible ना?
Speaker 2:  So, I think we have taken the decision.
Speaker 1:  Yes, you are audible, you are audible.
Speaker 2:  We have taken the decision, I think, जो भी, श्रेयांश भी extend कर रहे थे ना, जो मैंने कहा था cost वाला.
Speaker 1:  Hmm, yes, can I scroll down, like, we are at.
Speaker 2:  अरे, कहाँ पर थे हम, अरे हाँ, यहाँ पर थे ना. Hmm, hmm. Am I audible ना, guys?
Speaker 1:  No, no, we are at end, I guess, 7.
Speaker 2:  अरे, एक मिनट.
Speaker 1:  Yes, yes, you are audible.
Speaker 2:  एक मिनट, कहाँ पर थे हम, uh, ये यहाँ पर ही थे, 1.18 में, हो गया था ये वाला.
Speaker 1:  हाँ, हाँ, हाँ.
Speaker 2:  We have done it ना, extend कर रहा था, श्रेयांश extend कर रहे थे, जो मैंने अभी कहा था ना, he was extending it, I think.
Speaker 1:  Yes.
Speaker 2:  We can move ahead?
Speaker 1:  Basically, we are, we are just solving a problem of stakeholders, that's it.
Speaker 2:  Hmm, yes, okay, हाँ, तो वही, मतलब, वही हम extend कर रहे थे, उसी पे, कि, मतलब, basically, पैसा is something which matters for them, और how, like, जो, like, मतलब, जो आप पैसा बचा रहे हो, that is equivalent to whatever revenue you are generating, okay, this is our agenda for now, कि maybe if you are not generating any revenue, but you are saving some cost.
Speaker 1:  हाँ, actually, मैं, hmm, बस, हाँ, ठीक है, अरे हाँ, एक इससे ना, quality भी improve हो सकती है, वैसे, अगर मैं extend करूँ ना, क्योंकि judgmental वाले task में जा रहा है ना, तो energy हमारी वहाँ पर नहीं जा रही, logs collect करने में, या फिर कुछ भी, वैसे वाली, coordinate करने में, तो ऐसी हो सकती है, we are getting better outputs, उससे saved time वाला तो बहुत ही substantial हो जाएगा, I think, मतलब, ज्यादा, बहुत ज्यादा time बढ़ेगा, I think, as that, but चलो, ठीक है,
Speaker 1:  let's move forward. An AI system is capable of performing actions that could damage production, which actions should the platform explicitly, अरे, ये हमने पहले भी दे दिया होगा ना, basically, जिसमें risk है, जो कि irreversible है, और जो कि actually human को देखने होंगे, और जो कि basically, हमारी, um, gun फाड़ सकता है, वैसे वाले actions, तो.
Speaker 2:  हाँ, वही, basically, हाँ.
Speaker 1:  हाँ, we have already done it, I don't think we have to answer that again.
Speaker 2:  Hmm, hmm, it's similar to that only, yes.
Speaker 1:  हाँ, ठीक है, okay, we have, we are at D section, reference scenario.
Speaker 2:  अच्छा, last section और.
Speaker 1:  Yes, last, layer खत्म है, उसके बाद, okay, reference scenario दिया हुआ है, uh, an organization operates a Python web application, यार, अच्छा, operates a Python web application, engineers deploy the new features.
Speaker 2:  Text stack based.
Speaker 1:  Deployment changes the configuration value, the application started running this errors, monitoring system detects an incident, अच्छा, ये reference scenario दिया हुआ है, और इसके base पे अभी हमने नीचे वाले questions को answer करना है, easy, monitoring system detected incident, design the complete sequence of actions that platform should perform from receiving the alert till the service recovers, अरे, हमने ये, जो कि हमने workflow बनाया था, simply ना, जो.
Speaker 2:  मतलब, अगर 500 error है, तो 500 होता है, या तो, मतलब, basically, 500 is internal server error.
Speaker 1:  Internal server error.
Speaker 2:  हाँ, तो internal server error can be of, because, like, मतलब, basically, आप, server is breaking, आप maybe, there is a cause, like, तुम जो API call कर रहे हो front end से, that is not present in back end, there is a time, type mismatch, or something like that, okay, मतलब, name mismatch of, मतलब, API is not present, और maybe server is breaking, directly, तो, I think this is it, like, 500 error उसी वजह से होता है, workflow will be the same only, what we have discussed, what
Speaker 2:  we are discussing from the very beginning, I think it will be the same workflow, we don't have to, like, क्योंकि हमने generalize ही रखा है, हमने कोई ऐसे specific रखा नहीं है, किसी, उसके हिसाब से, तो, I think same workflow will work here, what do you, what do you say, Rohan?
Speaker 1:  Yes, yes.
Speaker 2:  तो हम क्या करें, basically, workflow बताना ना, देखो, incident आया, उसके बाद, जो भी आपने, Shreyansh कहा था कि, हमें थोड़ा सा तो investigate करना पड़ेगा, उसकी P1, P0 bucket, या फिर कुछ भी, as code डालने के लिए, तो, कुछ भी हमारे पास evidence, या फिर evidence आया, हमने, simply, उसको bucket में डाल दिया, ये वाली, मतलब, worth था उसपे act करना, ये वाली थी कि, noise, ये वाली bucket थी, noise वाली, तो, इसपे अभी हम नहीं जाएंगे, क्योंकि हमें पता चल गया कि, हाँ, ये error
Speaker 2:  है, जिसपे हमें focus करना है, उसके बाद, वो क्या करेगा, engineer को एक direction निकाल देगा, और engineer को भी दे देगा, वो hand of, मतलब, दे देगा, कि हाँ, ये, ये कर रहे हैं, engineer को, और उसके बाद, वो continue करेगा, investigate, and diagnosis, investigate करने के बाद, cause पता करेगा, उसके बाद diagnosis, diagnosis के बाद fix करेगा, fix के बाद क्या करेगा, वो test करेगा, test करने के बाद human को दिखाएगा सब कुछ, जो-जो किया है, पूरी romance बना देगा, या फिर, और एक
Speaker 2:  clean और formatted way में evidences के साथ दिखा देगा, and then it's up to human, और दिखाएगा भी तब, जब test के result अच्छे होंगे, अगर test के result अच्छे नहीं हैं, तो वो back, पीछे जाएगा, फिर से evidence collection में, या फिर investigation में जाएगा, कि क्या-क्या गलती हुई, उस context को लेके कि हाँ, अभी fix नहीं हुआ, या फिर ऐसे-ऐसे करके, बहुत सारी चीजें होंगी, so, this is the basic workflow, we have already talked about this, है ना.
Speaker 1:  Same workflow, right, which we are discussing from beginning, right.
Speaker 2:  हाँ, ठीक है, we can move ahead, ना.
Speaker 1:  Yes, yes.
Speaker 2:  Multiple systems contribute information during the investigation, how should the platform preserve that information throughout the incident lifecycle? So, like, हम लोगों ने जैसे discuss किया कि, मतलब, कि जो भी AI, जो भी कर रहा है, basically, decisions ले रहा है, they should make a documentation, मतलब, this is where we need requirement, अगर documentation नहीं है, then तो AI will also hallucinate, and जो हमने वहाँ भी discuss किया था, कि कैसे हम एक human को prove दे सकते हैं, कि it is working in the, it is going
Speaker 2:  in the right direction, right, तो, I think documentation is something which is very important for, in this case also, कि, like, how AI should work, and, other than that, मतलब, हम बोल सकते हैं कि, अगर मान लो, क्योंकि हम, क्योंकि fully automate कर रहे हैं, otherwise तो हम बोल देते कि, maybe human को आप loop में रख रहे हो, बीच में कहीं-कहीं, but हम, क्योंकि fully automate रख रहे हैं, and ultimately, just the last review part is done by human, so, we should maintain a proper
Speaker 2:  documentation with evidences, like, what we have discussed in the previous sessions also, you guys can put your thoughts also.
Speaker 1:  हाँ, so, multiple.
Speaker 2:  Basically.
Speaker 1:  हाँ, okay, Rohan, go ahead.
Speaker 2:  Yeah, basically, the agent should be a stateful, and update the state, whenever, uh, it does any new operation, that's it, maybe my point of view.
Speaker 1:  Right, मैं क्या कह रहा हूँ कि, देखो, multiple systems contribute information, यानी कि हमारे पास information आ रही है, different-different जगह से, ना, तो क्या हो सकता है, अभी हम एक document को कर सकते हैं, जैसे कि Shreyansh आपने बोला, तो उसमें जो-जो information आएगी, ना, उसको हम put कर सकते हैं, with its, मतलब, उस-उस information को, जो हमें क्या मिला, वो तो put करेंगे हम, but उसकी location के साथ-साथ, उसके, मतलब, जो भी होता है, ना, कि हम उसको track कर सकें
Speaker 1:  फिर से, तो हम उसको भी put करेंगे, basically, कि हम बाद में उसको reverse engineer करके, उसके पास जा सकते हैं, उस evidence के पास, easily, या फिर एक link होगा, या फिर कुछ भी होगा, तो ऐसा हम document prepare कर सकते हैं, और well documented, well organized वाला कर सकते हैं, how should the platform preserve it, preserve कैसे करेगा, हाँ, ऐसे, incident lifecycle है, ना, तो information preserve करेगा, हाँ, information preserve करेगा, और ये भी preserve करेगा कि उसने वो क्यों किया, but, अभी हम इसकी
Speaker 1:  बात कर रहे हैं, multiple systems, ये वाले information की बात कर रहे हैं, ना, तो we can simply, जैसे कि मैंने अब कहा कि, look, क्या-क्या हमें, क्या information हमें मिली, वो भी, और वो information कहाँ से मिली, कब मिली, time हो गया, या फिर कुछ भी, वैसी चीजें होंगी, तो वो भी हो सकता है इसमें easily, हाँ. Hmm, hmm, makes sense.
Speaker 2:  And we have to organize it very, very well, तो वो भी हो सकता है, ताकि हम इसको आगे use कर सकें, क्योंकि investigation है, ना, और information हमें मिल रही है, हम investigation कर रहे हैं, और इन्हीं को हम आगे use भी करेंगे, in order to form our diagnosis, so, yeah, हाँ, that information, what do you think?
Speaker 1:  For me, hmm, ठीक है, I also agree with it.
Speaker 2:  Hmm, hmm, hmm.
Speaker 2:  हाँ, ठीक है, last question.
Speaker 1:  Kind of memory layer का, yes, some decisions could cause irreversible production changes, at which exact point should a human become involved, and why?
Speaker 2:  So, like, कितनी बार दे दिया हमने ये वाला answer?
Speaker 1:  हाँ, yes, before deployment, or before.
Speaker 2:  Before deployment, human should be there.
Speaker 1:  Yeah, hmm, hmm, and why?
Speaker 2:  And why तो मतलब वही कि, हाँ, why का answer is simple, क्योंकि, जो तुमने भी बोला था, AI के पास तो कोई feeling नहीं है, भाई, हाँ, हमारी फटेगी अगर फटेगी तो, तो, similar सी बात है कि, AI is not responsible for credibility, humans are responsible for credibility, so, that's why, before deployment, human should be there, and based on all the evidences which this AI SRE has given, it should back-propagate or reverse engineer everything, like, उसको पूरा एक path मिल जाएगा कि ये-ये इसने किया
Speaker 2:  है, फिर up to, फिर उसके बाद वो उस human के ऊपर है, कि उसे लगता है कि सही है कि नहीं है, and at that point, वो उसे instructions भी दे सकता है, भाई, ये कर दे, वो कर दे, ऐसा कुछ, hmm.
Speaker 1:  एक सेकंड, भाई, आपकी screen share हो रही है, प्रतीक।
Speaker 2:  हाँ, वो लड़का, लड़का फोटो भेज रहा था।
Speaker 1:  Share one group, share one group, please.
Speaker 2:  हाँ, we can, अरे, ये layer हो गई, आराम से, easily हो गई, ना, hmm, we have discussed a lot of things.
Speaker 1:  ये layer तो हो गई, काफी बड़ी भी थी ये layer।
Speaker 2:  बड़ी नहीं थी, मैं दिखाऊँ फिर कुछ, रुक जाओ, this was nothing, bro, रुक जाओ, आ हाँ, कहाँ थी, 12th layer थी क्या, वो 11th थी, 12th थी, इसके देखो, 83।
Speaker 1:  Hmm, एक last की भी layer बहुत बड़ी थी।
Speaker 2:  83 and, uh, दो दिन लग जाएंगे इसमें तो।
Speaker 1:  अरे, दो दिन, हाँ, बहुत टाइम, अरे, but ये questions वैसे हैं, ना, कि सीधा answer दे सकते हो इसमें, उतने extend करने वाले नहीं हैं।
Speaker 2:  Hmm, hmm, easy, अरे, इनमें, hmm, hmm, मतलब शुरू में discussion में ज्यादा part जाता है।
Speaker 1:  हाँ, yeah, correct, in this discussion, have we, uh, हमने कुछ वैसा किया क्या, अभी, hmm, okay, correct, हाँ, correct, guys, I think we have done good work, है ना।
Speaker 2:  क्या, some proposals?
Speaker 1:  So, इसका भी हमें, वो बनाना होगा, ना, artifact वगैरह बनाने होंगे, या फिर पहले, आगे बढ़ते जाएँ, क्या, कैसे करना है?
Speaker 2:  नहीं, नहीं, मैं तो, तुम्हें बताऊँ, भाई, artifacts साथ-साथ में ही बनाने होते हैं, अरे, मेरी जो फटी है, ना, मैं मज़ाक नहीं कर रहा, मैं भी वैसे ही कर रहा था कि साथ-साथ में, पहले कर लेते हैं, artifact is just the byproduct, I was saying that, but, ओह, बाद में review करना, बहुत मुश्किल होता है, तो, hmm।