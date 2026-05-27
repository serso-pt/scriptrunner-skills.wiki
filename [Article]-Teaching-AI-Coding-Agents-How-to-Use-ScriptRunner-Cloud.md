<img src="https://media.licdn.com/dms/image/v2/D4E12AQFrbjzAS2ljqA/article-cover_image-shrink_720_1280/B4EZ5RldM6I0AQ-/0/1779485241490?e=1781740800&v=beta&t=zWBOeEof9pLxx6EEvINM9Uanx5p-PAe4n8wBvciify0" alt="Cover Image">

## The tool
**ScriptRunner** is one of the best tools available for the Atlassian ecosystem. [Previously](https://github.com/serso-pt/scriptrunner-skills/wiki/%5BArticle%5D-Using-LLMs-with-ScriptRunner-Cloud), I wrote (on a _basic level_) on how to integrate your development suite with an _AI LLM_ model, by using a _repository_ that they provide, tailored for the migration of the on-premise solution to the Cloud ones. But this was just the _prerequisite_ for what I want to share now.

## Rules & Knowledge

The first part, is that we need to understand how the AI models work. Without going into too many details and complexity, let's split into two: an agentic part, and a skill part.

-   The _agentic part_, is the one where you define the rules, goals, and boundaries for the AI. It's their behaviour and identity. This is accomplished by using a file (which you probably have seen before) called **AGENTS.md** or **CLAUDE.md**.
-   The _skill part_, works like a recipe. It's the knowledge that the AI model has tailored for a specific subject, contained in a single file. This knowledge is usually retrieved when needed, or when you ask for it.

The first part, the agentic one, is already included on the [repository](https://bitbucket.org/adaptavistlabs/migration-example-project/src/main/) provided by Adaptavist, and I would say it's good enough for most people. You can always tweak it for your use case.

The issue I faced when working with this, is that ScriptRunner itself is a _niche_ thing. Unlike **Java** or **Typescript** which is available on so many products, ScriptRunner is something that lives in Jira or Confluence. And I think, currently, there is a good lack of knowledge of this topic on how to handle this tool when we're dealing with LLMs.

My idea was to create a set of skills tailored for ScriptRunner (Cloud), and use them on whatever AI model we want.

They are available freely on my GitHub page and the purpose is that together, we can expand the skill set of ScriptRunner, based on our failures, experiments, and knowledge we have. You can download it from here: [https://github.com/serso-pt/scriptrunner-skills](https://github.com/serso-pt/scriptrunner-skills)

Whenever you mention that you want to work on a ScriptRunner Behaviour, **if** you have the skill installed, the first thing the model will do, is to use this knowledge to guide you. One of the scenarios I faced was that in some cases, you can have something related to an [**HAPI**](https://www.scriptrunnerhq.com/hapi) function that is _deprecated_.

There is a good chance that your LLM will make this mistake every day, unless you update the **AGENTS.md** with a rule to avoid that. I think it makes more sense to include this in the skill's knowledge. Every time you specify that you're working on a topic and the skill is triggered, the AI model will know that it should not use that function at all.

## Skills

To make things more modular, I've split this into three skills, and I hope that in the future more can be integrated, by me or by the community:

-   **_scriptrunner-groovy_**: This is probably the one you will use the most. It will help you to write, correct or debug **Groovy** scripts for several scripts.
-   **_scriptrunner-behaviours_**: Given that **ScriptRunner Cloud Behaviours** are written in **TypeScript** (unlike the on-premise version which uses Groovy), this skill is tailored for the Behaviours.
-   **_scriptrunner-discovery_**: This one is a bit special. The name discovery exists because this skill is supposed to help you find data from Jira itself (_custom fields IDs_, _project keys_, _transitions_, _group IDs_). If you want to know what are the values from a specific field, this is the skill that you will need to use to find out. Why is it special? Well, because to know that kind of information, the AI needs to interact with the Jira instance (while the other two skills work on the code level only). And for this to happen, **you have to connect the LLM into the Jira instance**. This is achieved by using MCPs, which I will discuss below.

I'm not going to detail here on how to install these skills because this depends a bit on what agent you are using, and if you want the skill to be available for everything, or just for a specific project. But, the [**README.md**](https://github.com/serso-pt/scriptrunner-skills/blob/main/README.md) on my repo provide you all the info necessary for this.

___

## MCPs

**MCP** (_Model Context Protocol_) is a standard protocol which allows an AI assistant to connect to external services (in this case, it will be the Atlassian instance), and use its APIs to manipulate data.

Most guides will just tell you to use connect to the **Atlassian Rovo MCP** and login with your Atlassian account, and that's it!

I didn't like this _approach_, and trying to find and configure alternative means was a bit of a struggle. To avoid this for future users, I decided to include in the GitHub repo a file called [**MCP\_INSTALL.md**](https://github.com/serso-pt/scriptrunner-skills/blob/main/MCP_INSTALL.md). This will help the AI to guide you in installing the MCP, either by using the common and easy (**OAuth** way) or by using Account **Tokens**.

Remember that I mentioned that one of the skills (**scriptrunner-discovery**) was special because it reads (and writes) data from the Atlassian instance? That's because it uses the Atlassian Rovo MCP!

I hope that by now, you're starting to see how this all fits together!

___

To conclude, what is the primary reason of this repo?

The purpose is for a normal (Atlassian) user, that uses _Claude Code_, _Codex_, _Opencode_ or any other AI Coding Agent to be able to install, configure both the Rovo MCP and these ScriptRunner skills without too much effort.

This wasn't made just for me; it's for all of us who use it every day. I'm eager to see your commits, to improve these skills!

---
***Disclaimer**: This article did not use any AI for it's written content.*