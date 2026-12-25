---
title: "Rakazo Fully Local Agentic Bot Setup"
description: "Fully local agentic bots on your machine, with their own computer(s), vault and much more."
pubDate: 2026-12-25
heroImage: "/blogs/rakazo-local-agentic-bots/rakazo-doc-reader-agent.png"
tags: ["local-llm", "ai-agents", "rakazo", "self-hosting", "privacy"]
categories: ["Blog"]
draft: false
---

I have been bombarded in the recent weeks with ads of this bot and that bot - who apparently "got their own computer" and can "work while I am asleep". Sounds cool, thank you, but no!. It has been made abundantly clear by the scientific and engineering community that data/ideas that leave your computer does things you never anticipate. Without going down that rabbit hole, let's call it bad and move on.

Fortunately, and open-source solution has arrived called [Rakazo](https://rakazo.com/) - which does the same what paid providers offer, but much better. Why better? Because it runs on your own machine, on your own hardware, with their own sandboxed computers. This is great, because a fully local agentic bot system can work in any environment with varying data sources; sensitive or otherwise. They never need to know the existence of Internet; even if they do - simple web browsing is far more private than prompting an AI outside of your organisation.

## What you get with Rakazo Stack

- Rakazo is free and Apache-2.0; the hosted plan is $15/mo (+ tokens) — self-hosting removes the subscription but you pay for your own hardware/electricity.
- "Bots get smarter over time" as in they could be made to talk to each other fine tuning their behaviour. This was never a necessity though.
- It has a well scoped and refined ecosystem already. Mobile, Desktop and Web Apps are there and they just work!

This has been working wonders with my [Local LLM Agent Setup (I have added Rakazo here if you wanted to try too.)](/blog/local-llm-agent-setup)

Setting rakazo is as easy as asking your AI (OpenCode, Pi, Codex, or Gemini) the following.

> Set up Rakazo for me. Follow the setup prompt at https://github.com/elie222/rakazo/blob/main/SETUP_PROMPT.md

An up to date version of above will be there at [Rakazo](https://rakazo.com/) website. Now let's get to the demo!

## Creating Bots

This is where you create specialised bots. They could have web links, special instructions, tools, or basically anything you can think of doing with a computer. Following is what I have made for myself.

<div style="display: flex; gap: 0.75rem; justify-content: center; align-items: flex-start; margin: 0;">
  <figure style="margin: 0; display: flex; flex-direction: column; align-items: center; min-width: 0;">
    <img src="/blogs/rakazo-local-agentic-bots/dev-bots.png" alt="Sotfware Team" style="height: 280px; width: auto; max-width: 100%; object-fit: contain; margin: 0;" />
    <figcaption style="margin-top: 0.5rem; font-size: 0.875rem; color: var(--text-muted); text-align: center;">Software Team</figcaption>
  </figure>
  <figure style="margin: 0; display: flex; flex-direction: column; align-items: center; min-width: 0;">
    <img src="/blogs/rakazo-local-agentic-bots/home-bots.png" alt="Household Workers" style="height: 280px; width: auto; max-width: 100%; object-fit: contain; margin: 0;" />
    <figcaption style="margin-top: 0.5rem; font-size: 0.875rem; color: var(--text-muted); text-align: center;">Household Workers</figcaption>
  </figure>
</div>

A great benefit of bots is context isolation - which extends to compute, security, authorisation, access and many more forms of isolation.

## Software Bots In Action

First I ask the **Doc Reader** to go read some documentation.

![Read GPUI docs](/blogs/rakazo-local-agentic-bots/read-the-gpui-docs.png)

My only prompt was

> Visit gpui-kit.com and give me an example of simple login form. Browse their website in the computer.

As you can see on the right had side, it has its chrome, on GPUI website, and it has already navigated to the forms page. Then I go ahead and give another prompt, directly to this bot - asking it to communicate to the **Developer** bot. Yes!! you can tag other bots and they can talk among themselves. And then the developer bot goes on to burn tokens to build the app. It gets a great summary from the doc reader so it is never lost. If needed developer can talk to doc reader to fetch more docs (or do that by themselves).

![Chat message from Doc Reader to Developer](/blogs/rakazo-local-agentic-bots/doc-reader-to-dev.png)

This is the end result. **Doc Reader** got the reply from **Deverloper** and the artefacts got passed over in a zip file. You can configure things in ways that you get the end result in other avenues. For example, you can add github integration so it can create a repo and upload.

![Chat message from Developer to Doc Reader](/blogs/rakazo-local-agentic-bots/dev-to-doc-reader.png)

For completeness this is what it created.

![What they created at the end](/blogs/rakazo-local-agentic-bots/result.png)

### Group Chats for Bots (And You!)

Above task was boring - something more fun is a group chat with bots. I will leave that to the reader. But as a teaser, see my efforts in building some small app.

![Group Chat](/blogs/rakazo-local-agentic-bots/group-chat.png)

These guys went crazy - even filed a bug on my behalf and delivered "A Sofware". Vibe coded tools need lot of real developer love to be maintainable and usable. But that is a different debate.

## Household Bots in Action

This I think is the biggest financial gain for me at this time. Remember, these bots get their own computers. So I created a bot who is continuously monitoring supermarket specials (Coles Website). I have asked it to create a routine that makes to do some price scouting for me based on my requirements. And it works wonders.

![Household Worker Bot](/blogs/rakazo-local-agentic-bots/household-worker.png)

This is super duper useful and I can possibly save money!

## Noteworthy Things

- You need to have your infrastructure ready. Which has become unjustifiably expensive. If you bought the hardware pre-2021 you are set!
- Local/Open Weight LLMs can be too slow to run and might not be as proficient as closed ones. But hey, they have come a long way and keeps getting heaps better.
- Running costs. My setup eats up about 700-1000 Watts. In sunny days solar covers it entirely and at night battery fills in. Electricity is certainly cheaper than cloud when you really get into it.
- I noted many times that these bots pass "Are you human" tick quite comfortably. So I would not share any sensitive information, YET!
- My rust builds took ages because computers had to be set up by the bots. It might be worth prepping the docker containers by hand and grant them access cutting that time down.
