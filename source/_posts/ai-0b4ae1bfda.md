---
title: "Podcast: Java Trends Report 2026 - Discussing Insights with Holly Cummins"
date: 2026-12-29 12:04:42
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "Transcript Michael Redlich: Hello everybody. This is Michael Redlich. I'm the lead editor for the Ja"
source_url: "https://www.infoq.com/podcasts/java-trends-report-2026/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-28T11:00:00.000Z　|　采集：2026-12-29 12:04:42

## 正文

## Transcript

**Michael Redlich**: Hello everybody. This is Michael Redlich. I'm the lead editor for the Java Queue at InfoQ, and I'm here with Holly Cummins to record the podcast for the 2026 InfoQ Java Trends Report. I'd like to have Holly introduce herself.

**Holly Cummins**: Hello. Yes, thanks so much. I'm Holly Cummins. I'm part of the Quarkus team at IBM, and until about a year ago I was part of the Quarkus team at Red Hat. But over my career, I've done all sorts of things. Right now my focus is really on Quarkus and also on sustainability, but I've done client facing work, I've done backend, I've done front end, lots of different things, which is I think one of the joys of a software engineering career.

**Michael Redlich**: So how long have you been with Red Hat/IBM?

**Holly Cummins**: It's coming up for 25 years in total.

**Michael Redlich**: Oh, wow. Awesome. Yes, it's very rare to see anybody having a long-term career at any company these days. So that's good to hear. So I had 33 years with Exxon.

## Quarkus 4.0 \[01:32\]

**Michael Redlich**: So you mentioned Quarkus and I think the first release candidate was made available the other day and I believe before the end of the month, version 4 GA will be available. Did you want to talk about some of the new features that developers can expect?

**Holly Cummins**: Yes. Yes. So with Quarkus 4, we have a bit of soul-searching I think with every major release because like a lot of modern organizations, we tend to do quite a steady cadence of releases and we try and have good and exciting things in each new release. And so when we get to the big version bumps, quite often what's in there is all of the things where an API changes in such a way that we have to bump a major version and often it's an external API.

So in Quarkus 3, one of the major headaches for the Quarkus team coming up to it was the JAX-RS `jakarta` namespace rename. There was no way around it causing a migration effort for people picking up Quarkus 3 and also internally for us. And so with Quarkus 4, a lot of the new features in Quarkus 4 are already available in the three streams, but what we're working on in Quarkus 4 is picking up major version bumps of some of our dependencies and then making sure that everything works together.

So we've got a major version bump of Netty and we're really excited about that one because it's going to bring in lots of performance improvements and improve support for `io_uring` and that kind of thing. We're picking up a major version bump of Vert.x, which again should bring in nice performance improvements. And we're doing a bump from Hibernate 7 to Hibernate 8 as well. That sounds really sort of depressing. Quarkus 4, all it has is pain and migration. That's not true though. There is good stuff coming in there as well.

**Michael Redlich**: Yes, it's been I think three and a half years since version 3 was released, but all that work you mentioned, like the migration going from `javax` to `jakarta` and all that is not an easy task and to get all that work together. So yes, we look forward to that. Of course, one of us will pick up the news item for that on InfoQ.

**Holly Cummins**: I should add as well actually, another sort of bump in Quarkus 4 is that we have bumped the minimum level of Java from Java 17 to Java 21. That's sort of partly a pragmatic decision because if we support ever-increasing numbers of Java, just in terms of the resources, it doesn't scale. But with that version bump, one of the things it means is that we can bake in more support for virtual threads into the core of Quarkus. Whereas before we'd always had in the core runtime, we'd have to say, well, we don't really know if the JVM's going to support virtual threads, so we'll try and do the right thing. But we had to have conditionals. Now we can say, no, we know the JVM has support for virtual threads. And so then that means that we can really optimize the virtual threads experience in Quarkus. And we're seeing really nice results with virtual threads these days.

**Michael Redlich**: Yes, absolutely. It's been since JDK 21, so a lot of technologies are picking that up, supporting it and all that. Awesome.

## Free-Lunch Guide to Idea Circularity \[04:36\]

So I wanted to bring up your evening keynote at QCon London earlier this year, and the presentation is available on your website and it was called the "Free-Lunch Guide to Idea Circularity". And I must say, Holly, this was just an amazing talk. I was there for that. One of the key takeaways, there were so many, I encourage everybody to go and look at those slides, was about AI. Of course, just a minor topic these days, right?

**Holly Cummins**: Yes.

**Michael Redlich**: One of the key takeaways was the fact that you actually juxtaposed some of the other technologies that were supposed to take all the software developer careers over the years, and you had to keep plotting a graph with that. And of course, AI was the more recent one. Did you want to tell our readers a little bit more about that and whether or not we're going to have gloom and doom down the road?

**Holly Cummins**: Yes. I mean, certainly in terms of, I think I'll perhaps steer clear of the broader doom and gloom topic, but in terms of software development careers, pretty much the whole course of our industry has been people developing technologies and announcing that they were going to get rid of software engineers. So even the shift from machine code to Assembler, people were saying, "Oh, and this means you know that you don't need software developers anymore". And then when a higher level language like COBOL was introduced, the narrative around COBOL was really that your manager can write the code now or certainly your manager can read the code. And really what the idea was, oh, we're getting software away from all of these techies and we're moving into the realm of business. And of course, each time these new abstractions come in, the effect on the software developer job market, at least by correlation, is that there's more jobs for software developers.

And I think that's partly because there's more appetite for software. And certainly looking around now, I don't think we have ever had as much demand for software as we do now. And it is becoming cheaper to produce software as it has many, many times in the past. But because the increase in demand for software is so significant, it really ultimately means that the nature of our jobs may change, even the required skills may change. A lot of people talk about moving towards more of a product mindset, which I think is definitely true, but I think we also need more of an engineering mindset as well to be able to look at this sort of massive code that's approaching us like a tornado or a wave and figure out, well, what are the implications of this? How do I shape this whirlwind in such a way that the implications are what I want them to be and what are the implications and how do I manage side effects and that kind of thing, which is really fundamental engineering skills.

**Michael Redlich**: Yes, there's so many things to discuss here to unpack. And I think there was a discussion at QCon London, probably us InfoQ editors, talking about, like you had mentioned about the nature of our jobs have changed and maybe of course with AI being the way it is, the jobs are looking for people who are experienced in AI in some way. Now, of course we got agents and we have all these different things, MCP and Embabel and so on and so on. Just trying to keep up is challenging for folks, but we've seen these layoffs over the years. We're not going to mention the companies here, but I don't know if they're counting too much on AI. And you'd mentioned Assembler and COBOL and now your manager can read or write software, but going from here, hopefully past this hurdle of everything going on.

**Holly Cummins**: Yes, I think one thing that sometimes happens when you have a really unavoidable trend like what we have now with AI is that it can be used as a wrapper for other things. And so I think certainly what is happening with some of the layoffs at least is really kind of an AI washing where a company wants to project certain messages about itself to the world. One of those messages is we're very successful because otherwise if you say we're not doing so well, that tends to become a self-fulfilling prophecy. And another message when you have a trend like this is everybody wants to say, "We're really on top of things, we're able to take advantage of this new technology". You may be feeling a bit overwhelmed and it's all coming at you really fast, but we're totally on top of it. If a company is struggling slightly or if a company needs to reallocate capital for new initiatives, it doesn't sound great to say, "Oh, yes, we're having a bit of a struggle, so we're letting people go".

But to say we're so on top of AI that we're using it much more effectively than anybody else and so we have now improved our efficiency, that's a really positive message that the company would like to send. And so I think sometimes there's a temptation to send that message slightly independently of the underlying facts.

**Michael Redlich**: It's definitely, definitely interesting. I attended QCon AI New York last year in December, and one of the sessions I attended was about AI generating so much code that there is an initial increase in "developer velocity", as it was coined, but then at some point it starts going down because there's just too much code that AI is generating for developers to review.

**Holly Cummins**: Yes. I think we as an industry are going to need to learn some new skills to be able to manage this. And we're also going to have to sort of relearn some old skills as well. So things like Test Driven Development have really come back, which I like to see. Things like Spec Driven Development, I'm slightly less enthusiastic about. I feel like sometimes that's just walls of text being passed around that nobody's actually reading because they are fundamentally very boring documents. But that's my personal take. I think in general, definitely these sort of project management skills we have to figure out because yes, I've heard similar things. I heard about one company, which I won't name, where they had just the volume of code going into the repositories was such that the repository physically couldn't absorb the code because of merge conflicts and that kind of thing.

And so then you start to end up with, as you say, your velocity crumbling. But as well, in terms of their ability to understand what was changing at sort of a human level, they were losing that as well because the volume was so high. And the tools that had been okay for us for quite a long time for managing these kinds of changes like GitHub and JIRA and that kind of thing, they just couldn't cope. And so what they had reverted to doing was using spreadsheets to track the work items, which I thought was amazing because it's so retro, isn't it? But on the other hand, the friction in a spreadsheet is a lot lower than the friction in some of these other tools in terms of the UI and the number of buttons that you have to click and at, can you get a big picture? So they had switched away to the oldie, but the goodie.

**Michael Redlich**: Yes, it's definitely an interesting time that we're living in right now. And hopefully this will all work itself out, but we have a lot of good developers out there to make this work and we'll see how that goes in the future.

**Holly Cummins**: Can I share my favorite story from the QCon talk?

**Michael Redlich**: Oh, absolutely. Yes.

**Holly Cummins**: In fact, I discovered, and I tell it to everybody who has listened since then. When we look at the job situation, often people look at other careers that have been disrupted by technology, and there are very many of those. And one career that got disrupted by technology is what's called a knocker up, which to an American audience sounds especially hilarious, but it's slightly hilarious to any audience. And the job of a knocker up, this sort of arose in industrial England in particular, presumably in other industrial countries as well, which is sort of the industrial revolution, people shift from agricultural work to working in factories. And because a factory is such an expensive piece of capital, you really need to make sure that that factory is utilized a bit like a modern server, say. And so instead of having just sort of people working for some of the time, you would have shifts and it was quite important that people would turn up to their shifts on time, which now is actually still kind of hard, mornings.

But at the time before anybody had clocks, it was almost impossible. How do you turn up to your shift on time if you don't have a clock and you don't have an alarm clock? And so what they had was they had a profession which was the knocker up and you would employ the knocker-up basically to be your wake-up call and they would come round and with a long stick tap on your window or throw peas at your window or whatever so that you could get to your factory job. Unsurprisingly, that job has now disappeared. What's slightly surprising is how long it took to disappear because it was a job until I think the 1940s in England. And in some parts of England, it was actually a job until the 1970s. So it's actually only fairly recently that this job went away. But of course, inevitably the job had to go away because people got alarm clocks and the demand vanished.

And the other thing about the demand there is that the demand is finite. Once you've been woken up once in a day, nobody says, "I enjoyed the experience of waking up so much. I really want to have four of these". And only people who are employed need that service. So you've got this really quite finite demand. Whereas with software, I think what's really different is that elasticity of the demand that the more software we have, the more software we want.

**Michael Redlich**: Yes, absolutely. And as I mentioned earlier, I went through your slides earlier today and there is a graphic you have on the knocker-up. And also too, you had a very nice history of the River Thames and everything going on. But I highly encourage everybody to go there. I think it's [hollycummins.com](http://hollycummins.com/) and it's under "Talks".

So yes, definitely take some time to go through that. I wanted to shift over to the four questions I asked all the participants in the written part of the Java Trends Report.

## What’s Changed with Java and the Java Community Since Last Year? \[15:00\]

The first one is what has changed in the Java community, the Java programming language itself since last year at this time?

**Holly Cummins**: I mean, that almost seems like a trick question, isn't it? I can't think of a year when we've had more change in terms of all of the existentials of how we feel about our careers, how we feel about what we do day-to-day. But I think in terms of Java, I think it's in a really good place in terms of having quite a reassuring stability. Even though everything around us is changing, the JVM is this kind of constant that we know is going to take our code, whether it's our code or some LLM's code, and it's going to run it well and it's going to run it in a performant way and it's going to run it in a reasonably safe way. But then what the JVM has been doing on top I think is really positive. So we talk about it running in a performant way, but now we have a lot of really nice options about what performance means.

So we have, if RAM is important to us, if startup time is important to us, of course you could use Quarkus and Quarkus helps with that, but we've also got support for that at the JVM layers. So we've got Leyden, we've got GraalVM, which gives you fast startup, lower memory footprint with slightly different trade-offs for each of those. And then independent of those, then we're seeing nice performance optimizations in the JVM in terms of things like garbage collection as well. So I really like that without us doing anything, things underneath us at the JVM level are getting faster.

**Michael Redlich**: Yes, absolutely. You can see in the JEPs from JDK 27, JDK 26 and all that in performance, Project Leyden is having some more JEPs that have been finalized in that. There's also the security in the JVM has been increasing too. The post-quantum related JEPs, that is I think an awesome thing for the language itself, given security. One thing I recently learned, and it's quite scary, is what they call Harvest Now, Decrypt Later because 15 years from now we may have the hardware to decrypt what people have stolen today. I may not be alive when that happens, but it's something to be concerned about and I'm really pleased that Oracle is creating these JEPs to handle that.

**Holly Cummins**: Absolutely. And those are another one where as an author, there's a little bit of a lift there, but it's a pretty minimal lift to switch from what you're doing now to post-quantum cryptography. And then as you say, it just gives you that future-proofing in terms of if I am transmitting something sensitive today that I would not want ever to be decrypted, then go to post-quantum cryptography.

**Michael Redlich**: Absolutely. And my good friend, Barry Burd, who is a co-director at the Garden State JUG, has delivered some talks on post-quantum. And if you're into math, definitely attend his talk on that stuff. I mean, I sat there just like, oh, this is awesome. But yes, if you want to learn more about that, yes, definitely Barry's another resource for that.

## What's New and Exciting That We Didn't Expect? \[18:23\]

Okay, let's see. Let's go to the next one. What is new and exciting in the Java world that we didn't expect?

**Holly Cummins**: We saw a bit of it last year, but the work on using Java for inference has really surprised me because I might've thought that we would sort of go, oh, well, we're so good at so many things. We don't need to be good at inference too. But it turns out that Java's actually really quite good at inference and there's so many innovations in this area with things like what TornadoVM is doing and then inside the JVM itself as well with things like Babylon to support this. And I think I'm hoping that this will be one of those innovations where it starts out for one purpose, which is the inference, and then it transfers to other things and those performance gains then just sort of come back to other applications as well.

**Michael Redlich**: Yes, you mentioned TornadoVM and I follow them on what they're doing. And then I don't know if they sleep at night anymore, but they've had version six through eight out within two months. Recently their version eight that just came out last week, they created their own compiler now. But the best part is you don't have to change your code.

**Holly Cummins**: Yes, it's really cool.

**Michael Redlich**: Yes, they do a lot of good work.

What's Getting You, Personally, Really Excited in the Java Space?

What's getting you personally really excited in the Java space?

**Holly Cummins**: So one of the things that I'm interested to see how it plays out, and I think we're in early days yet, is about the way that we use LLMs for Java coding. Because at the moment, I hesitate to say that the LLMs are dumb because obviously they're incredibly, incredibly clever in terms of the sophistication of the code that they write. And I learned so much from looking at the code that's coming out and going, "Ooh, I didn't know about that. And ooh, that seems like quite a good practice". But I think they could be doing a lot better in terms of how they write it because they're still very much using text as the interface, which is a bit like us writing Java code in a text editor. We did that 20 years ago if we wanted to look really hardcore. We don't do that anymore.

And I think we're starting to see some innovations now. So things like what JetBrains is doing with the Air series of tools, which is let's let the LLM do what it's good at, but things like understanding the abstract syntax tree and finding the right import, doing that by kind of guessing what text token comes after the next one, after the previous one, it's not really a very sensible way to do it. And so I'm hoping that we'll see much more tailored and tight integrations between what the LLM is producing and how we as an efficient human being would choose to use tools.

**Michael Redlich**: Yes. And you mentioned JetBrains. Yes, they have their Junie product and you said Air, that's why it's one of their offerings. For me, I mean, I'm just scratching the surface with all this AI stuff. For me, if you're in Gmail, I'm typing an email and it says hit tab to make it better. Okay, I hit that once and okay, it's better, but the person reading this is going to say, "This isn't Mike". So it's that kind of thing. If you want to write me a Code of Conduct for the Garden State Java User Group. So I got back the standard boilerplate and it had our name, where it's supposed to belong, all that good stuff. So that's useful. Recently, using Gemini and Google's right in the browser, I said, "Write me an application using these Jakarta EE specs to do X, Y, and Z". And I thought it did a reasonably good job.

And then I said, "All right, let's try another one". And I tried a different spec and it gave me just the basics, but not as much as the first prompt. So I don't know why. It's just kind of weird. Now, the others like Claude or ChatGPT, I haven't tried those. I do have the free account of Claude, but I think you're only limited to a couple of prompts a day or something like this. But I look forward to experimenting more with this. But I can assure everybody all my news items on InfoQ will not be generated by AI. So it's interesting what kind of code is being created.

**Holly Cummins**: In terms of the things that we produce for other people, Charity Majors had a really interesting piece where she was talking about how sometimes it's completely appropriate to use AI and nobody reading it will get annoyed. And sometimes people reading it will be really furious that you didn't bother to communicate yourself. And it's about figuring out what the unspoken contract is with our audience before we decide to use it.

**Michael Redlich**: Like I said, we're in an interesting time in our lives here with software development. Oh, yes, so this is a good one. I always like to hear what everybody writes for this question.

## What Do You Hear Others in the Java Community Talking About? \[23:40\]

So what do you hear others in the Java community talking about? Now, of course, we all go to conferences, we all talk about X, Y, and Z, and these hallway tracks as they call them, and they're always fun and it's great to see people face-to-face after a year or so. So what are your thoughts on that?

**Holly Cummins**: I have felt this year actually, and probably last year as well, that the hallway track has been very dominated by AI in a way that I don't think I've seen anything else dominate the hallway track, because I think it has caused so much change for all of us. We're all still trying to figure it out. And I think this is a time, actually, where we really do need those peer-to-peer networks and those trusted sources as well to learn what the best practices are. So when I see some of my colleagues doing some things in the way they're using these tools, I'm thinking, "Oh, I hadn't thought about that. That's really efficient. That makes sense". And so I think I am getting a lot of value from seeing what other people are succeeding with and also seeing what other people are failing with as well.

**Michael Redlich**: Absolutely. It's just like you said, just sharing information amongst us because we all benefit from it. Years ago, this was in the automotive industry, but it doesn't matter. It applies anywhere. It's I know things that you don't and you know things that I don't, and it's not about being better than anybody else. It's about learning, about learning from all this. And that's what's really important, and that's what we do. We go to each other's presentations and learn some things here and there.

Awesome. Is there anything else you would like to discuss, maybe something I haven’t asked yet?  What’s on your mind with the way things today are in the Java world?

**Holly Cummins**: Yes, I do feel really positive about what's going on in the Java space these days. I mean, it's kind of old news now, but I think the release cadence for Java, the faster release cadence, it's just been so enormously successful. Yes, I've seen some interesting talks about that recently where the team was sort of reflecting on it and they were saying when we proposed this, we thought it was a ludicrous idea and it would make our lives a misery. And for that team doing it's made the release process much more humane and for everybody consuming Java as well. It's sort of given us this steady drip feed of benefits. I think that's really positive. So I think in terms of the JVM, that's a really positive place to be. Lots of really good innovations are happening there. Another thing that we're sort of talking about in my team, of course, is the broader security picture in our industry because the security landscape has changed enormously and the volume of CVEs against every product has gone up so rapidly.

And I think, again, on the one hand, this is a good nudge to a lot of organizations to get their DevOps in shape and to make sure that they can release quickly and to make sure that they can patch quickly because it was always necessary and now it's even more necessary. But as maintainers, I think we're still trying to figure out how to handle this flood both in a human level in terms of how do we manage our time to triage all of these reports, but then also operationally in terms of how do we manage our release cadences and our dependency cadences and that kind of thing when the rate of change is exponentially more than we've ever had to deal with before.

**Michael Redlich**: Yes, absolutely. Speaking to the CVEs that reminded me that I know the Quarkus team had released a bunch of emergency releases to cover a lot of these. Of course, you guys aren't the only ones. I know Spring I think published about  90 or 91 back in August, and it's on their securities page. But interestingly though, I've read, and not with any detail, that AI is finding a lot of these.

**Holly Cummins**: Yes, absolutely. The models are so capable now that I think what we're seeing is exactly that, that they can find flaws that a human just wouldn't find and couldn't find. So there's the capability aspect, but then there's also the speed at which they can do it is so great. And so it does end up being sort of a... I mean, again, it was always a bit of a conveyor as a user of products you wanted to be on the most recent release of the product, not necessarily because there were fewer security faults in it, but because nobody had discovered those security faults. But now the window between release and discovery of faults, again, for any product is shrinking. So the rate at which users need to be updating is much higher.

**Michael Redlich**: Oh, absolutely. Yes. I know Netty has released a bunch and as a result, I think Micronaut followed suit with updating their various modules and the whole core of Micronaut. Well, the more recent example is this eMudhra certificates. That was a couple weeks ago and there were... I wrote it up two weeks ago. Yes, there was a whole Java impact on that as well.

**Holly Cummins**: Yes, an extremely wide-ranging Java impact actually, because all of the embedded JVMs need to be patched and they're not particularly accessible when anything compiled to native has the compromised security certificates in it. And so then those all need to be updated. And again, it's not necessarily something that would be auto updated by a platform level patch.

**Michael Redlich**: Right. And I guess going back to being a scary time too, I mean, okay, we had eMudhra today, what's going to be tomorrow? I mean, who knows? Just do you have to keep your finger on the pulse?

**Holly Cummins**: I mean, obviously it's not a very funny situation in terms of the impact and the amount of work that it causes and the potential vulnerabilities, but the nature of the fault for eMudhra did amuse me because I assume the discovery was AI-assisted, but it was so human, the actual fault, which is that the certificate, which should have been... I can't remember how long the key for the certificate should be. It should be something like 10,000 characters or that order of magnitude. And instead the key for the certificate was four. It was the number four, which is…

**Michael Redlich**: Oh, wow. Yes.

**Holly Cummins**: So it's just obviously some placeholder data that escaped into production.

**Michael Redlich**: Wow. Yes. Best advice, I guess, is just to keep on top of everything.

## Final Thoughts and Conclusion \[29:57\]

Final thoughts, recommendations, anything. Anything you want to do to close things out for this podcast?

**Holly Cummins**: I mean, I think just going back to what we were talking about before, this isn't a specific recommendation, but I think there is one mode of AI usage where you sort of drift into helplessness and you stop learning and you're just there, like Bart Simpson pushing the key to say next, next, next. And I think that is not a happy place to be. And learning was always the best thing we could do for ourselves, for our industry, for our employers. And that's even more so now that I think we should all just be taking the opportunity to be asking the questions and pursuing that, learning some new fact every day and making sure that we're getting that sort of vitality that comes from learning new things.

**Michael Redlich**: Absolutely. Yes. And you never stop learning even regardless of what level of education you have, it's just every day it's something new. And especially these days in our industry, always good. I mean, we're both Java champions. We're both into Java, but a few years ago Exxon offered a six-day Python class in-house. And I said, "Why not?" So that was a good experience. And I was able to process some polymer data using Python. But yes, that was fun.

Well, first of all, thank you very much for taking the time today. I know you're busy and it's what, five hours ahead. So it's getting on what, four o'clock for you right now in the UK? Yes. So again, [hollycummins.com](http://hollycummins.com/) to find out more and especially the keynote, all your other talks as well. But yes, like I said, this will be linked to the actual report once that's done and I'll keep you updated on when all that happens.

And for everybody out there, thank you for listening to this. Take care everybody and we'll talk to you also.

**Mentioned**:

-   [The Free-Lunch Guide to Idea Circularity](https://hollycummins.com/idea-circularity-qcon/)
-   [Code Your Way to Quantum-Safe Development by Solving Tomorrow’s Encryption Crisis](https://devnexus.com/archive/devnexus2026/events/code-your-way-to-quantum-safe-development-by-solving-tomorrow-s-encryption-crisis)
-   [QCon AI New York 2025: AI Works, PRs Don't: How AI is Breaking the SDLC and What to Do About IT](https://www.infoq.com/news/2025/12/ai-in-sdlc-webster/)
-   [Project Babylon](https://openjdk.org/projects/babylon/)
-   [Project Leyden](https://openjdk.org/projects/leyden/)
-   [eMudhra Intermediate CA Compromise](https://emudhra.we-have-a-problem.com/)

## About the Author

#### **Holly Cummins**

Show moreShow less

You can keep up-to-date with the podcasts via our [RSS Feed](http://www.infoq.com/podcasts/java-trends-report-2026/), and they are available via [SoundCloud](https://soundcloud.com/infoq-channel), [Apple Podcasts](https://itunes.apple.com/gb/podcast/the-infoq-podcast/id1106971805?mt=2), [Spotify](https://open.spotify.com/show/4NhWaYYpPWgWRDAOqeRQbj), [Overcast](https://overcast.fm/itunes1106971805/the-infoq-podcast) and [YouTube](https://youtube.com/playlist?list=PLndbWGuLoHeZLVC9vl0LzLvMWHzpzIpir&si=Kvb9UpSdGzObuWgg). From this page you also have access to our recorded show notes. They all have clickable links that will take you directly to that part of the audio.


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/podcasts/java-trends-report-2026/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。