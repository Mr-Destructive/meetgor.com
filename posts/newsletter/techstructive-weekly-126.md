---
title: "Techstructive Weekly #126"
date: 2027-01-01
slug: techstructive-weekly-126
type: newsletter
status: published
source: newsletter
canonical_url: https://techstructively.substack.com/p/techstructive-weekly-126
description: "Wrapping up the year 2026 with reflections, reading and some watching among the other things in the week from 27th December 2025 to 2nd January 2027"
tags: ["newsletter", "substack"]
---

## Week #126

The first edition of 2027. Well, it's just been New Year’s Eve and just completed reflecting upon the year 2026. It was a hell of a year. Felt like eternity. A lot happened that just changed the way people look at software. AI Agents were like little things you throw at your problem, and it just does it. The skepticism is gone. But there are still humans taking ownership of the doings of the agents and working on top of it to make progress, and I think that is going to be the differentiator in making humanity grow in a positive or negative direction.

So, here’s a week of some slowdown of changes and reflecting on what happened so far in the AI wave in 2026. I was not locked in the last weekend; despite it being a long weekend, I had some personal errands to run and most of the time was spent idle just thinking and walking. Hopefully this weekend looks solid. A good headstart in 2027.

### Quote of the Week

> “There are far, far better things ahead than any we leave behind.”
> 
> ― [C.S. Lewis](https://www.goodreads.com/quotes/21690-there-are-far-far-better-things-ahead-than-any-we)

I couldn’t end the year with a better quote then this. I think 2026 was rough. But I think we can be hopeful. Rather than crying and lamenting on the loss of being able to write code or be able to go deep and do the grunt work, we can adopt to being able to understand the problems and guide the systems to improvements. Its no longer about how much knowledge you have, or how fast or slow you are, you need to be consistent and curious enough to get over the hump of average solutions and make better decisions.

I think we have a brighter future as software developers because choosing positivity is much better than negativity and doom and gloom.

## Created

- [2026 Year Review](https://www.meetgor.com/posts/2026-review/)
  
  - Phew! That was one of the 3 posts that I wrote this year. Has writing posts become a very mundane thing almost? Not sure 2025 was a cursed, 2026 was poor.
  - I built a few things, but still it feels a lot less compared to what people have built, right? I want to accelerate in that domain and also write monthly essays.
  - Planning the year might feel a bit hard to do since the change in software feels like crazy, so I am not sure how to build goals and plan life ahead as a software engineer, any tips? Please drop them in the comments or chat with me on any of my [socials](https://www.meetgor.com/contact/).
  - But writing this post liberates me from the mental overhead and gives a confidence to move ahead in life, otherwise I get brainrot and spiral into overthinking that leads to nowhere.
- [Free Decisions Router](https://github.com/Mr-Destructive/free-decision-router)
  
  - This is like the free-llm-router that i built but this for decisions model only.
  - Its as simple as
    
    ```bash
    curl -X POST "https://free-decision-router.gormeet711.workers.dev/v1/decisions" \
      -H "Content-Type: application/json" \
      -d '{
      "model": "clef-flash",
      "state": "Bonjour tout le monde",
      "questions": {
        "language": {
          "type": "choice",
          "instructions": "Identify the language.",
          "criteria": {
            "english": "English",
            "french": "French",
            "spanish": "Spanish"
          }
        }
      }
    }'
    ```
  - Or a sophisticated example
    
    ```bash
    curl -X POST "https://free-decision-router.gormeet711.workers.dev/v1/decisions" \
      -H "Content-Type: application/json" \
      -d '{
        "model": "clef-flash",
        "state": "₹850 paid at a restaurant for dinner with friends.",
        "questions": {
          "expense": {
            "type": "choice",
            "instructions": "Categorise this expense.",
            "criteria": {
              "food": "Restaurants, groceries and meals",
              "transport": "Travel and commuting",
              "entertainment": "Movies, events and leisure",
              "shopping": "Clothing and personal purchases",
              "utilities": "Bills and recurring services"
            }
          }
        }
      }'
    ```
  - It has models like jev-1.13-free, clef-flash,clef-2,clef-omni, and emulated llm models too.

## Read

1. Arnold King’s in tribe blog: [Things AI won’t do in 2027](https://arnoldkling.substack.com/p/25-things-ai-wont-do-in-2027)
   
   1. Hmm, this looks hopeful. Like people are hyping singularity in 2027. Though it doesn’t look like that right?
   2. I think the goal will just keep on extending, like the 99.99999% things, we’ll make progress, I am not denying that, but it will never reach quite a stage where you can expect it to be perfect. It won’t read your mind, it will be able to fill in your ideas but not quite like building dreams without you coming up with them first? Maybe that will fall, but AGI is not coming anytimes soon. I hope I am right and not like Terry Tao to be wrong in just 20 days of Reimann Hypothesis prediction.
2. [Why is everyone making the same game](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/)
   
   1. This is true, if you see. People just post things like “X” clone of “Y” game and stuff like that, and we can feel it has the claudisms or gptisms in them.
   2. All the games look the same right? Like not just slop but the same patterns in them.
   3. It feels like LLMs with current approaches have become flat. Like they can generate things which are the best average responses, nothing novel or out of its own. Yes they are great at generating solutions but those are not completely out of the box, they are basically fitting the curve or combining the solution from other domain.
   4. I think this will continue to be a trend until people realise it, and that might take some decades to exhaust the problems.
3. [TIL from Michal Charemza on localhost has automatic subdomains](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/)
   
   1. Oh this is interesting, all subdomains map to the localhost. That means I can test my subdomains locally. Maybe I would need nginx or some other setup before hand but that is possible, quite interesting to be honest.

## Watched

- Theo’s Experience on solving hard problems: [Claude gave up but I didn’t](https://youtu.be/y5oHwVreTn8)
  
  - Wow. I didn’t knew I would end the year with this from Theo. Agents are great, but there is still a wall they can hit into.
  - The human intuition and the domain knowledge and the experience of convincing some things is still valuable in the age of Agents.
  - I find it quite fascinating that a agent with everything like context, code, results and tools to get what it wants, but still struggling to find the right thing to do. I guess that’s a ceiling models are currently hitting.
  - Without being in good hands, you cannot create something really great and worth using.

<!--THE END-->

- Awesome Review: [You’ll be ok in 2027 as software engineer](https://youtu.be/V9Jesd-GoF8)
  
  - Yeah, this is hopeful. I think people are just uncertain on what can happen, and rightly so, the change is so fundamental that it just breaks human rational thinking.

<!--THE END-->

- [Primeagen on AI usage to solve a hairy problem](https://youtu.be/8WE44kRdvc8)
  
  - This is crazy. If someone thinks if some software is created by AI means it cannot be used? That is backwards thinking, right? Especially if it was created by Mitchel Hashimoto. Without checking the person’s credibility to build things, you cannot just say it was slop.
  - The other game use case is also idiotic. Even the Unity developers themselves were not able to figure out. So using AI to narrow down the scope and then using it as a quick researcher is absolutely a great use case. And in fact I agree with Primeagen that it’s the best use case of AI-assisted development. If that is not then I don’t know what else is.

## Learnt

- Solving problems with simple AI calls is still difficult and sustainable compared to Agentic ones
  
  - Are agentic systems quite expensive and not sustainable in the long run right?
  - The traditional AI call (not chatgpt wrapper, but more sophisticated) is still a moat for many businesses and doing it right is what makes you grow as a product and a better software developer.

## Tech News

- [Claude is now (was) a spyware for a week affecting 10% of the users](https://x.com/addyosmani/status/2137276318526148657)
- [Grok 5 beta released](https://spacexsi.com/news/grok-5)

* * *

For more news, follow the [Hackernewsletter](https://buttondown.com/hacker-newsletter/archive/823) (#823rd edition), and for software development/coding articles, join daily.dev.

That’s it from the 126th Edition of Techstructive Weekly. I hope you found it helpful and relaxing. If not, please drop any suggestions, feedback or discussion about certain things you want to in the comments or drop me a message on my [socials](https://www.meetgor.com/contact).

Thank you for reading,

Until next week.

Happy Coding :) Well I don’t think Coding is a term relevant anymore, lets change it to

Happy Clauding ;)

I hope you have a great year ahead.

Happy New Year!
