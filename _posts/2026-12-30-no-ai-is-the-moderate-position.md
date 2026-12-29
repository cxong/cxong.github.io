---
layout: post
title: No-AI is the Moderate Position
date: 2026-12-30
comments: true
published: true
---

*Heh, as if the world needed another AI thinkpiece?*

I've been a long-time fence-sitter in the AI debate. You'd think given my niche of open source retro-adjacent game dev, music and art, I'd have strong opinions, formed early, on the matter, especially when these areas [have](https://www.axios.com/2026/03/10/ai-agents-spam-the-volunteers-securing-open-source-software) [been](https://www.theverge.com/ai-artificial-intelligence/1015430/ai-retro-games-decomp-recomp-port) [decimated](https://arxiv.org/abs/2606.18052) [lately](https://www.theguardian.com/artanddesign/2026/nov/02/ai-stealing-indigenous-australian-art-temu-slop-artist-says-ntwnfb). Well I'm somewhat ashamed to admit I'm very slow on these things, and have been sitting back waiting for things to pan out one way or the other. And although AI continues to evolve at an astounding pace, I could no longer ignore some of its effects, and my position is now this:

Actually, no-AI is the moderate position.

![No AI fox banner](https://img.itch.zone/aW1hZ2UvNTIzNTQ3MS8zMTM4NDc2My5wbmc=/original/LoM2kP.png)

That's right, between [AI veganist](https://theconversation.com/ai-veganism-some-peoples-issues-with-ai-parallel-vegans-concerns-about-diet-260277) total abstention and all-in AI boosterism, some considered [AI assisted (but ultimately human reviewed)](https://kernel.org/doc/html/latest/process/generated-content.html) contributions to have been a sensible compromise. I once wondered the same but harboured reservations. Now I've come to the conclusion that no, this is not so sensible at all, and it is a fundamentally unstable and fraught position, and it is much more defensible, and long-term healthy, to reject AI contributions outright.

<!--more-->

But first, let's set the premise. I am - as I usually do in my blogs - talking specifically about open source hobbyist games projects, and although I think my conclusions apply more widely, I can understand if projects of a different kind come to different conclusions. And yes, there are many well-known objections to using AI in general - environmental, ethical, legal and so on - I'm not here to re-litigate them, suffice to say opinions differ on the extent of these impacts and how much they matter. I'm also skeptical of arguments based on [what AI can and cannot do](https://www.infoworld.com/article/3844363/why-ai-generated-code-isnt-good-enough-and-how-it-will-get-better.html), since these can be (and have often been) disproven over time as models and harnesses get better. It's true that the AI industry [vastly oversold its capabilities](https://futurism.com/ceo-deepmind-openai-phd-ai), and many [overreacted as a result](https://qz.com/companies-rehiring-workers-ai-layoffs-automation-070126), but over 2025 and 2026 we have seen dramatic improvements and general AI competency across the industry, such that yes, when used judiciously it can make coders significantly more productive.

In this light, one may reasonably conclude that allowing some AI assistance would be a pragmatic position. Allow AI to increase productivity, but keep humans in the loop so we maintain quality. After all, if quality was no different, why should it matter whether AI wrote it or not? And one may also reasonably believe this to be true of oneself: I will use AI assistance, I will be vigilant and review its output and vouch for its quality.

But when I observe what's happening within the community, I see endless amounts of slop: vibe coded projects with 1M LoC and a few weeks of commit history, websites that all look the same and with walls of low-information text. I see this and have absolutely no interest in interacting with them: I'm not enjoying a labour of love, I'm consuming some low-effort whim someone prompted up in a weekend; I'm not contributing to a shared vision or purpose, I'm just pissing into the ocean with my meagre efforts drowned out by a tireless claude agent. And even if the project purports to do human review, I find myself feeling extreme skepticism: do they really exercise judiciousness, or are they kidding themselves and just letting the AI rip?

> “The barrier to shipping software has collapsed. With AI code generation, any fleeting idea can become a reality almost instantly. But there’s a catch: software that is created fast is often abandoned fast.”
>
> [*AI-generated abandonware is hollowing out open source*](https://leaddev.com/software-quality/ai-generated-abandonware-is-hollowing-out-open-source)

And isn't it rather hypocritical of me to distrust those projects, when I would ask others to trust myself when I do the same?

The reason is quite clear once you think about it: requiring human review is an unenforceable position. What counts as adequate review - how do you differentiate between a laborious, well-considered review vs. a rubber-stamped LGTM? How can you prove it, beyond someone's word? There's also a dangerous problem in that as AI gets more reliable, [automation bias](https://en.wikipedia.org/wiki/Automation_bias) kicks in and it gets harder to scrutinise properly. A policy that relies on all contributors to stay exceptionally vigilant is therefore foolish, and unenforceable.

This is just one example of how insidious AI is. It is very hard to use *just the right amount* of AI, and not [go all-in eventually](https://ghuntley.com/ralph/). Because the more code it produces, the harder it gets to keep up reviewing it, and so you either stop reviewing it closely, leading to inevitable quality issues, or you adjust your process to account for this, for example using AI assisted code reviews. Pretty soon you're using AI for everything - to understand code, to verify code, to write and enforce specifications, and much more - until the project is impossible to maintain without AI.

> \[B\]ut maintainability? When I hear that argument, I question “by whom”? By humans? Why are humans the frame for maintainability?
>
> [*Ralph Wiggum as a "software engineer"*](https://ghuntley.com/ralph/)

If you're AI-skeptical then that sounds horrific, but otherwise you may ask: what's so bad about it? Suppose this is the new normal: everyone uses AI to maintain software, just like we once adopted things like IDEs, high-level programming languages, bug trackers and so on. Well the thing is, for a closed-source for-profit shop, this could indeed work, since it's a high-trust environment where productivity is the be-all-end-all. If your coworker submits slop, you can push back and they are incentivised to adjust their process to not produce slop again. However in open source, hobbyist communities, where often there is very low trust as contributors come and go, this breaks down spectacularly and you end up with [AI-DDoS](https://arxiv.org/abs/2607.04003).

At the project level, this manifests as endless streams of slop contributions, which maintainers either [burn out trying to review](https://thenewstack.io/ai-slop-open-source/), or they [check out and ignore the vast majority of it](https://blog.github.com/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/), including non-slop contributions from humans. Either way the community suffers a quick death. At the community level, the zone is flooded with low-effort vibe-coded projects which drown out high-effort high quality projects, and the community dies due to a lack of discoverability.

> "Maintainers spend a lot of time assisting new contributors to help them get PRs in a mergeable state," Verschelde said. "I don't know how long we can keep it up."
> 
> [*Open-source game engine Godot is drowning in 'AI slop' code contributions*](https://www.pcgamer.com/software/platforms/open-source-game-engine-godot-is-drowning-in-ai-slop-code-contributions-i-dont-know-how-long-we-can-keep-it-up/)

Ultimately why this matters is because productivity *isn't* the goal here. For games, for hobbies, for art, it's effort, knowledge, care, craft that matter. We want humans to express their creativity, to learn and grow as a community, and to endeavour together and build shared cultures. [AI is essentially antithetical to all these aims](https://xkcd.com/3338/).

So yeah, no-AI is the moderate position. It doesn't require you to see into the future of AI development, nor does it need you to deny its capabilities and potential benefits, only that today, the tradeoffs don't make sense, and to preserve our communities, this is the safe and sensible approach. As of very recently, I've put no-AI policies on my open source games projects. And as a nice little bonus, it's easy to adopt AI later, if and when it becomes prudent to do so. But until then: AI? No thanks!