---
layout: post
title: "The Teddy Bear Is a Symbol. The Search Box Is a System."
description: "Michelle Lawson's new video explains symbolic systems with a teddy bear and a search box. Here is what the definitions get right, and why they matter for AI work."
keywords: "symbolic systems, Michelle Lawson, Stanford Symbolic Systems Program, self-study curriculum, symbols, systems, representation, Godel Escher Bach, search, language models, token"
audio: /audio/posts/The-Teddy-Bear-Is-a-Symbol-The-Search-Box-Is-a-System.mp3
---

Michelle Lawson posted a short video on December 2, 2026 called [*Symbolic Systems: An Introduction*](https://www.youtube.com/watch?v=fBdGcDeh_Q4). It runs just under ten minutes. In it she explains three ideas: what a symbol is, what a system is, and what happens when you put the two together. Then she walks through one example. A shopper types "teddy bear" into a search box. She says that small act pulls in psychology, language, and computer science. It also raises a bigger question: how do we store facts about real things inside a computer [1]?

I build software with language models, and I write security tools that read logs, the records a system keeps of what happened. So the teddy bear example landed for me. Choosing what stands for what is most of my job. This post is a reaction to the video, not a review of the Stanford program. Numbers in brackets point to the sources at the end. Those sources are the video, her curriculum page, and Stanford's program page [1][2][3].

> A **language model** is a program trained on lots of text. It writes by guessing what small piece of text comes next.

<iframe width="560" height="315" src="https://www.youtube.com/embed/fBdGcDeh_Q4" title="Symbolic Systems: An Introduction by Michelle Lawson" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Chapters in the video: [symbols at 2:46](https://www.youtube.com/watch?v=fBdGcDeh_Q4&t=166s), [systems at 3:27](https://www.youtube.com/watch?v=fBdGcDeh_Q4&t=207s), [the teddy bear at 6:31](https://www.youtube.com/watch?v=fBdGcDeh_Q4&t=391s) [1].

## The pitch: a cheat code with a price tag

Lawson opens with a hook. If you want to change the world, you need to understand how the world works. She names psychology, philosophy, computer science, biology, chemistry, and physics [1]. Then she offers a shortcut. Stanford runs a program called Symbolic Systems. She calls it a special course, a mix of computer science, psychology, and philosophy. She admits that is an oversimplification [1]. Stanford's own site lists a major, a minor, and a master's degree. It names fields including Computer Science, Linguistics, Mathematics, Philosophy, Psychology, and Statistics [3].

She gives two numbers to explain why she did not take that path. Tuition for an undergraduate degree, she says, is 92,000 dollars a year. The acceptance rate, she says, is about 4 percent [1]. Those two numbers are hers. I did not check them against Stanford's own numbers [1].

Her answer is the internet. She emailed the head of the department at Stanford for book recommendations, scanned their online curriculum, and built her own study plan [1]. That plan is public. It is called the Symbolic Systems Curriculum, it went up on November 2, 2026, and it has eight modules with readings and exercises [2]. Her page is clear about what it is: a self-study plan built on Stanford's structure. It is not a Stanford-endorsed curriculum or a substitute for the degree [2].

This is the part I trust most. A syllabus is not a school. I made that case in [an earlier post about doing science without a university](/You-Can-Do-Science-Without-a-University/). You can get the reading list for free. What you still need is other people to check your work. Lawson seems to know it. Readers can leave comments on the page. The plan asks them to keep one notebook and to save one question they still cannot answer after each module [2].

This video is the start of a series. She says the study will run over the next few weeks, and she invites people to learn along with her [1].

## Three definitions

Here are her definitions in plain words.

> A **symbol** is something that stands for something else [1]. The letters D, O, G stand for a real animal. A plus sign stands for the idea of adding things together. A real object can be a symbol too.

> A **system** is a set of parts that interact with each other, usually with rules for how they can interact [1]. Your body is one: cells form organs, organs form organ systems. A computer is one: circuits form hardware, code forms software.

> A **symbolic system** is a system made of symbols, plus rules for how those symbols can interact [1]. English is one. Letters make words, words make sentences, and sentences carry meaning.

> To **represent** something means to stand in for it [1]. A map stands in for a city. Her curriculum asks what a map leaves out [2]. A row in a database stands in for a real product.

Her definitions are broad on purpose. A body, a computer, and a habit all fit. The cost is that "system" can mean almost anything. The fix in her curriculum is to write the rules down and then try a case that breaks them [2].

Lawson's definition of the field is simple. Symbolic systems studies how two kinds of systems handle information: the human mind and the computer [1]. Once you ask that question, the work pulls in several fields at once, from statistics to language [1]. She says the job is turning a real situation into a system you can map on paper or in technology. That is where experiments come in [1].

I like the way she gets there. She tells a story about falling asleep in biology class at age twelve and waking up in a computer science class. The teacher was teaching logic gates. She stayed because it would have been awkward to leave. Logic made sense to her because you could work out the answers instead of memorizing them. Then came hacker movies, and the line that stuck: "If you understand the systems of the world enough, you can manipulate them to get what you want out of them." She says that sounds evil, and adds that you could use the same power for good [1].

> A **logic gate** is a tiny circuit that takes yes or no inputs and gives a yes or no output. Put enough of them together and you can build a circuit that adds numbers.

She splits hacking in two. One kind breaks into code. The other studies systems of people, how minds work, and how someone could use that to walk into a bank. That is why psychology shows up in a field about computers [1].

In security work that line cuts both ways. Attackers study systems to change what they do. Defenders study the same systems to notice when something changed. Same skill, different reason.

## The teddy bear test

Her example is Amazon. She says to picture yourself as the person building the site. A shopper lands looking for a stuffed animal for their niece and types "teddy bear" in the search box [1]. The person building the site has to choose what those words mean [1].

Before they type a word, the page is already talking to them. Color, the words on the page, where things sit. All of that is psychology [1]. Then the words themselves become a language problem. A product called "teddy bear" is easy. But plenty of products that should show up are called "stuffed animal" or "cute toys for kids." One person says microphone. Another says recording device. Both mean the same thing [1]. Software has to guess what the shopper meant without a human there to ask [1]. She stops to ask how you would even explain software to someone from the 1800s [1].

Then comes the computer science. You have to think about the rules the search follows, fast hardware, and servers that hold the product data [1]. And under all of it sits the real question: how do you represent facts about real objects inside a computer at all [1]?

That question is the main point of the video. Lawson says everything we do comes down to how we represent and process information, in computers and in our minds [1]. I think she is right, and I think it is bigger than shopping.

## Where I see it every day

When I write a security tool that reads a network log, I am building a small symbolic system. A log line is a symbol. It stands for a real connection between two machines. Its fields are the symbols: who talked, when, for how long, how many bytes moved. The rules say what to do with them. I wrote about one of those tools in [Vigil Scores the Phone-Home](/Vigil-Scores-the-Phone-Home/). A repeating pattern in those lines becomes a score. The score is a symbol too. It stands for "someone should look at this."

Every step is a choice about what stands for what. Leave out the timing field and you cannot see a program calling home on a timer. Store the time as text and you cannot measure the gap between two calls. A map that leaves out a road is still a map. It is just a bad one for the trip you are taking. Lawson's curriculum makes the same point with a coffee order: write the rules down, then try an awkward request like "the usual," and watch where the rules break [2].

The same problem shows up in language models. A model reads small pieces of text called tokens. It learns rules for how those pieces tend to follow each other. The model never holds a real teddy bear. It holds tokens that stood for teddy bears in its training text. When an answer goes wrong, part of the reason is often what got left out, or two different things that got the same name.

> A **token** is a small piece of text, like a word or part of a word. A language model reads and writes tokens, one at a time.

## What the video does not do

Ten minutes cannot cover a field. A few limits are worth naming.

The pitch leans on prestige. Lawson says people who studied this course went on to build technology that changed the world [1]. Stanford's own page makes the same kind of pitch for the degree: "Practically anything. Invent. Research. Teach. Lead." [3] That is a reason to look at the reading list. It is not evidence that the list works for you. The honest test is the one her curriculum sets: can you use a definition, or can you only say it [2]?

The video ends before the hard part. She says they have already covered strange loops from *Gödel, Escher, Bach*, and that she is now learning about consciousness, infinity, and how to run experiments [1]. I wrote about that book and strange loops in [Gödel, Escher, Bach and the Self](/Godel-Escher-Bach-and-the-Self/). Experiments are the piece I would put first. A definition you cannot test is a definition you cannot trust yet.

> A **strange loop** is a path through a system that climbs levels and comes back to where it started.

## Where to start

My verdict: watch the ten minutes if you build software and want a plain map of the field. It will not teach you the field. The free curriculum is the real next step.

You do not need eight modules to try this. Pick one system you use every day. Write down its symbols. Write down its rules. Write down what comes in and what goes out. Then change one rule and see what breaks. That is an experiment. Her plan says you can begin without coding [2].

If you want the full path, [her curriculum](https://www.michellescomputer.com/learn/symbolic-systems-curriculum) is free [2]. It starts with five resources recommended by Michael C. Frank [2]:

- *Gödel, Escher, Bach* by Douglas Hofstadter.
- *The Scientist in the Crib* by Alison Gopnik, Andrew Meltzoff, and Patricia Kuhl.
- *Artificial Intelligence: A Guide for Thinking Humans* by Melanie Mitchell.
- *Experimentology* by Michael C. Frank and colleagues.
- *The Open Encyclopedia of Cognitive Science* from MIT Press.

*Experimentology* and the encyclopedia are free online [2]. Her plan suggests roughly 12 to 16 weeks at three to five hours a week, and calls that a flexible estimate, not a deadline [2]. Her video description also links [a longer video on *Gödel, Escher, Bach*](https://youtu.be/kDUCK7uuXdw) [1].

The cheat code was never the degree. It was learning to see the parts, the rules, and what gets left out. That you can do at your own desk.

## Sources

- Michelle Lawson, [*Symbolic Systems: An Introduction*](https://www.youtube.com/watch?v=fBdGcDeh_Q4), YouTube, December 2, 2026. The video, its transcript, and its description are the source for all claims marked [1]. That includes the definitions, the teddy bear example, and the tuition and acceptance figures as her own claims. Transcript: YouTube auto-captions (English), pulled for this post.
- Michelle Lawson, [*Symbolic Systems Curriculum*](https://www.michellescomputer.com/learn/symbolic-systems-curriculum), Michelle's Computer, November 2, 2026. Source for [2]: the eight modules, the disclaimer, the five resources, the study plan, and the coffee order exercise.
- Stanford University, [*Symbolic Systems Program*](https://symsys.stanford.edu/), accessed December 3, 2026. Source for [3]: the six fields in the program and its page text.
