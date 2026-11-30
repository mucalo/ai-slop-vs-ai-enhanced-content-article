# AI Slop vs AI Enhanced Content

## Intro

We use AI a lot in our everyday work and we don't hide it - in fact, we're proud of it! We still do the part that matters, which means talking to our clients, understanding their needs and their problems, and making sure the data needed to solve those problems is in place. We design a data model that makes sense and choose the right architecture and stack for the job, while AI does a lot of the grunt work around that and writes much of the repetitive and boilerplate code.

We wanted to use AI the same way for content, because we are (very often extremely!) opinionated, we have 20+ years of experience in software development, and we'd like to share what we know and love. What we don't have is much experience writing engaging content, or turning our engineer-minded gibberish into something that sounds like a human with opinions - so this is where **we, very openly, decided to get help from AI.**

I told Claude my topic and asked what it thought. I always ask it to be skeptical and to call me out if I sound too generic or boring. Which it did. The conversation roughly went like this:

- ME: Hey Claude, I'd like to write an article about AI Slop vs. AI Enhanced Content and how AI should be used to write content.
- CLAUDE: It's been done to death - a much better approach would be to show and not tell. Give me a [`v00`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v00.md) and you can show how, in a few iterations, you get it to a final version.
- ME: Do you think this approach makes sense and could be interesting for an audience?
- CLAUDE: Yes, people like to see actual examples and case studies as opposed to people just stating opinions (and facts). An actual use case is always better.
- ME: Can you give specific advice?
- CLAUDE: Provide specific examples of what the initial versions looked like vs what the final version looks like. Provide specific examples where I challenged you and you accepted or refused the changes. Provide the "before" and "after" versions so people understand the process.

So, instead of writing a basic article where I talk about stuff, I need to write an article which, in each iteration, explains the changes that were made in a previous iteration, and works from them! Wow! I somehow got myself stuck between [Inception](https://www.imdb.com/title/tt1375666) and [Primer](https://www.imdb.com/title/tt0390384) - and this is why I am currently having a blast writing this!

## AI Slop

**AI slop is content nobody actually thought.** There's no author's opinion, experience or conviction behind it, however nice it sounds, and it's only there to fill space.

Social networks are full of it, LinkedIn most of all, because it's easy to read and it gets likes. Algorithms reward (or at least used to reward) people who post daily, so when you run out of ideas, the easy path is "Hey Claude, write something for me."

Platforms have started detecting and labeling AI content, but I wouldn't put much trust in those systems. In 2023, [GPTZero claimed](https://arstechnica.com/information-technology/2023/07/why-ai-detectors-think-the-us-constitution-was-written-by-ai/) a section of the US Constitution was "likely to be written entirely by AI," while other detectors put the same text at about 92%, 59% and even 1% AI. Why? Detectors mostly measure how *predictable* a text is, and few texts are more familiar to a language model than the Constitution. So **they judge how a text reads, not who actually thought it** - which is exactly the wrong question.

## AI Enhanced Content

**It makes me understandable.** Engineers think in data models and process definitions, and while there are exceptions (I like to think I'm one of them), we often speak a language most people can't follow. We skip steps and assume context everyone else is supposed to already have, and this is where AI really helps me - it "humanizes" me.

**It challenges me.** Engineers like to know their opinions stand on solid ground, and what I like most about AI is that I can ask it to challenge me. **Hard.** And not let me voice an opinion if it can beat my arguments. Instead of arguing with humans, I get to argue with a machine - an engineer-minded person's wet dream!

**It shows me what I missed.** I love it when I've covered a topic from three angles and Claude comes back with "You might also want to cover this and this." It forces me to learn more about the subject before I talk about it publicly. And yes, sometimes it twists the narrative around a bit, which (and this is going to sound corny as hell) helps me grow.

## Where is the line?

To me, the line is straightforward.

If you start from *"Oh, s..., I need to write something for tomorrow. Hey Claude, suggest 10 topics, I'll pick one, and then write the article for me,"* **it's slop** - and even if the article turns out OK, it's still slop, because **nobody's thoughts are in it.**

If you start from *"Hey Claude, here's the draft of my article. Tell me why it's horrible. Give me every reason people might think it sucks. Tell me if my opinions make sense, or if they've been disproved or countered somewhere. Then help me make it sound nice,"* **it's AI enhanced content.**

The article may still suck in the end, because I might stand by my convictions, ignore good advice or be too opinionated. But in that case **AI is just the sandpaper** I use to take the rough edges off what I wanted to say, and fit it nicely into human language.

## How do we do this?

These are the ground rules we give the AI:

- **Be skeptical of everything I say.** Challenge me, call BS, find the arguments that counter my point of view.
- **Use my voice.** I analyzed texts I've written before and built statistics on how I write. The AI has to stick to them.
- **Know who we are.** We're a boutique software development company delivering solutions to SMB and enterprise clients. Suggestions have to make sense for that.
- **Warn me about my tone.** If I'm out of line for business communication, tell me.

The voice part probably sounds vague, so here's a piece of the profile the AI actually gets. It's built from 22 of my older blog posts, written between 2018 and 2022 - **before any of this AI stuff was around to help me.**

```json
{
  "corpus": {
    "posts_crawled": 22,
    "published_from": "2018-11-07",
    "published_to": "2022-07-23",
    "analysis_mode": "prose_only_excluding_code_comments"
  },
  "sentence_length": {
    "avg_words_per_sentence": 18.9,
    "median_words_per_sentence": 18.0,
    "short_sentence_ratio_lt_10w": 0.17,
    "long_sentence_ratio_gt_25w": 0.21
  },
  "punctuation_style": {
    "commas_per_sentence": 0.84,
    "dashes_per_1000_words": 3.0,
    "semicolons_per_1000_words": 0.5,
    "colons_per_1000_words": 0.8,
    "parentheses_per_1000_words": 0.7,
    "ellipses_per_1000_words": 1.1
  },
  "tone_markers": {
    "contractions_per_100_words": 3.2,
    "informal_markers_per_1000_words": 6.4,
    "formality_score_0_to_1": 0.58
  }
}
```

## Show, don't tell: how this article was made

Each version of the article is available in its own `.md` file in [this public Git repo](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article), so I can easily track versions (and so can you). I'll provide a few changes and interesting moments here, that will perhaps help you understand our process a bit more:

- The very first idea was an opinion essay. Claude argued it had been done to death and suggested a case study instead. **(I changed course.)**

- In [`v00.md`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v00.md) I used Lincoln's Gettysburg Address claiming it had been classified as being 73% written by AI. I remember I was trying some "is this text AI" tools and came upon a discussion about this somewhere, but couldn't remember where. Instead, Claude said something like: "That's cute, but if you don't have a reference to that and actual numbers, please use this example for which I do!". **And so, the US Constitution it is!**

- In [`v00.md`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v00.md), Claude claimed I had defined `AI slop` in two contradicting ways. I argued it was the same definition, just poorly worded. We went back and forth a bit and **found one definition to rule them both**: the one you read above.

- In [`v00.md`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v00.md) Claude flagged my tone ("s***", "wet dream") as... inappropriate. However, **I decided to keep it** (at least to double check if my colleagues have proofread this as they agreed they would before we publish), as they are... well... just honest.

- In [`v03.md`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v03.md) Claude warned me that, even though the message I wanted to clearly convey was that we get the last word, due to ordering of statements and some context, it might be understood that Claude gets the last laugh. So, **I needed to switch things around a bit.**

- In [`v03.md`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v03.md) Claude warned me about doing one thing differently (mentioning something I am touching in the conclusion section here) - but **I dismissed it** as it goes against my personal feeling of what rhythm this article should have.

- In [`v05.md`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v05.md), Claude accused me of paraphrasing our conversations in a way that makes its dialogue "sound more upbeat than it was." **I just ignored it.** If it ends up going to its AI psychotherapist over this, I can live with that.

- In [`v08.md`](https://github.com/mucalo/ai-slop-vs-ai-enhanced-content-article/blob/main/v08.md), I finally gave Claude my voice statistics and asked it to compare them with the article. It turned out that while "polishing" my text in the earlier versions, it had chopped my sentences in half and sprinkled colons everywhere. In the sections it had rewritten, the average sentence had shrunk to 11.6 words (mine is 18.9), and there were 5.0 colons per 1000 words (mine is 0.8). In other words, **the AI had slowly been replacing my voice with its own, and my own numbers caught it.** After it redid those sections, the average went up to 14.6 words per sentence and the colons went down to 1.6 per 1000 words - still not quite me, but a lot closer.


## Conclusion

I don't want AI to be my employee in charge of writing content while I'm left in charge of scheduling it.

I want my AI to be my Cameron, Chase, Foreman, Wilson and Cuddy, with me being [House](https://www.imdb.com/title/tt0412142). (Yes, I am old.) They throw theories at him, argue, and tell him he's wrong. Sometimes he waves them off and goes his own way. Sometimes one of them says something that turns the whole diagnosis around, and he's the first to run with it. Either way, **the last call is his, and so is the responsibility.**

I want my AI to be the sound guy at a live concert. We composed the music, arranged it, rehearsed it, and we'll be the ones playing it - the sound guy is there to make sure it reaches the audience's ears the best way possible.

I do appreciate my AI being funny: "One caveat about me: I’m the tool your article is about, judging an article about how to use me. Discount my enthusiasm for the parts that flatter AI."

But, in the end, **I still want to be me, and just use AI to help my message get across!**
