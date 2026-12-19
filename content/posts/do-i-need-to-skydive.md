---
title: Do I really need to skydive if I am a hiking person?
date: Dec 19, 2026
tags:
    - AI
location: Bhaisepati
---

These days, the internet has been set ablaze by the posts and reels sharing the
abilities of GPT 6.3 Astra and OpenAI Skydive. I was pretty amazed too, and I
think OpenAI has achieved a major feat in getting agents to use the computer.
At least from the demo video, naturally with some edit elements, I
could feel "Wow! Jarvis is finally here!". The responsiveness was super
fast and sleek.

But you know what's the problem with all of that?

**It's super expensive.**

100 dollars is not a small amount for someone like me living in Nepal. Also, it's not even for 24/7 usage. It shares the usage with Codex and other work ChatGPT does, and even if you just use it as Jarvis, by my rough estimation, you would be able to use it for around 15 to 20 hours in a month. That might sound reasonable, but not for $100.

So, I decided to do what I usually do whenever some cool, expensive software comes out: try to build something similar on my own. There's no way I can build an LLM as good from scratch on my computer, so I resorted to what I normally do these days for authentic stuff: turn to DeepSeek.

If you don't know, DeepSeek is another family of LLMs, and it's what I am using to power my agent. It's much cheaper than the frontier models. And for usual, normal, daily coding, there is no reason to use the frontier models like ChatGPT or Claude, at least for me.

Let's get back to what I did. I made a step-by-step plan:

1. I can have a good enough speech-to-text model running on my computer. $0.
2. I can have a good enough text-to-speech model running on my computer. $0.

And one more thing: I really don't like these models always hearing what I am saying, because I might be talking naughty to my girlfriend, or I might be yelling at my boss, both of which the AI doesn't need to spy on.

So, I decided to use my TV remote's mic button as a trigger to record what I am saying. This way, I can speak whatever I want when I am not pressing that button. But I need to get my TV to agree to this because I'd be hijacking its remote. Fortunately, I had already done that.

Okay, I digress too much. Back to the list.

3. Already built the TV remote hijacking program — about $1.5 using DeepSeek.
4. A program that directs commands from the remote to DeepSeek's computer-use program — estimated $1.
5. The rest is the usage of DeepSeek — estimated 20 to 30 dollars a month, without having to worry about the same usage constraints as ChatGPT.

Remember that, at this point, most of this is still a plan and estimation. So, how did it go? What did I end up building?

This all started with a desire to prove to my friends, and perhaps to myself, that, look, you don't need 100 dollars to get your computer to do things for you with your voice. Actually, this went pretty good. After spending a couple of hours, I was able to ask it to:

1. Open Firefox, open my club's website, and create a new meeting.
2. Open Google Drive and, in the BTM folder, create a new doc and write a poem on it.
3. Delete that document.

**All by my voice**.

Now, I am not claiming that what I built is capable of doing everything Skydive does. But then again, do I need everything it does?

What I didn't try was to do more fancy tasks, like open Calendar and add an event, design something in Blender or Photoshop, or whatever. If you are wondering why I didn't bother doing those, this actually brings us to the title of this post: Do I have to try and be a skydiver if I am a hiking person?

For me, having a good enough local speech-to-text and text-to-speech system, backed by a good enough LLM, is more than enough. Because, like many people, I mostly use tools like Gmail, Google, and Google Drive, and those drive most of our communications, planning, and everyday use cases.

And I can ask an LLM to write a program that much more quickly and cheaply does many of the fancy updates or summarization as demonstrated by Skydive. And I really don't care if it drags that pointer here and there or not. I just want to command it, and that's it. My agent will let me know when it's done.

I mean, if I ask my agent to create an event in my calendar, why does it need to open the calendar, look for a button, click on it, fill in the details, and click on another button? All of these steps are there because that's how we humans interact with the software. The agent can simply communicate with the calendar software and get the same thing done.

And now, for designs that require meticulous mouse movements and inputs, I believe many software applications, including the ones I use, like Blender and OpenScad, have script support. Meaning, one can just write and run scripts to create designs.
Of course, scripts are tedious to write for complicated designs, but that's what LLMs are good for. You don't necessarily need to keep streaming your audio and screen, exposing more of your personal data than is needed for the task. The cheaper agents can look at the design, perhaps an exported image of it, which is again much cheaper than continuously streaming screenshots, and work on improving it.
This doesn't mean that all my data stays on my computer. The agent might still need to send images or other information to the LLM. But why send more than what is actually needed to get the task done?

Same goes for Sheets, Google Docs, etc.

Now, what about the software that doesn't support any of these things? I think this is where it gets even more interesting. With LLMs, it is becoming much cheaper to write the programs that allow different software applications to communicate with one another. Things that we previously didn't bother integrating because of the development effort involved might not require as much effort anymore. We could have some really interesting and complicated communication happening underneath, between multiple software applications, without us having to see any of it happen on the screen.

Having said all this, I want to make one thing clear. I am not demeaning these big, awesome software products. I truly admire what's been achieved and how they are pushing the frontier to the next level. And there will be software with which the only way an agent can interact is through its graphical interface. Having an agent that can do that is wonderful.
I just don't think that needs to be the default way for agents to interact with computers.

I think now the world will move more towards software that can interact with one another via internal commands - more technically, APIs, MCPs, and CLIs. And with LLMs themselves helping us build these interfaces, I think we will see a lot more of this happening.
We don't need to watch the agents do each step. We can just look at the end result and refine or act on it. Of course, we can have control over each step if we want to. We can look at the commands that were executed, ask the agent to get our approval before doing certain things, or inspect the intermediate results. But having control over each step doesn't necessarily mean having to visually watch each step happen.
We never really felt the need to watch every operation happening underneath when we ran a program on our computer. I wonder why we feel the need to do so now that the program is being run by an agent.

Perhaps I don't need to become a skydiver after all. Not because skydiving isn't impressive, but because hiking gets me where I want to go.
