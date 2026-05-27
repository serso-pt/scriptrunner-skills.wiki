![Cover image](https://media.licdn.com/dms/image/v2/D4E12AQFVj5mvt2QCoA/article-cover_image-shrink_720_1280/B4EZ47NPyNIcAU-/0/1779109796147?e=1781740800&v=beta&t=xKJXCbduDjkmmmCr4Lmb7PQFJKYot4nSnSyh3gRlu08)

## Intro
There is no benefit to pretending that AI is not a part of the tool chain.

If you work with Atlassian daily, you've probably noticed how much more flexibility you had with on-prem Jira and Confluence, especially around ScriptRunner. The obvious question is whether you can write, debug, and test your **ScriptRunner Cloud** scripts with Claude Code, Codex, or any other _LLM_. For on-premises, this is not a big deal. Cloud is more complex.

**Adaptavist** keeps a repository that has most of the things you need. Even though it's made for teams moving to the cloud, it works just as well for regular ScriptRunner development.

___

You can use the starter project that Adaptavist gives you for migration work, but it's also a great way to do daily development for **ScriptRunner Cloud**. It has version-controlled scripts, real IDE support, and you use a _Gradle_ command to push to your instance instead of pasting code into a browser. By combining it with an _LLM_, the majority of the tedious components are eliminated.

To make it work, do the following:

1\. Grab JDK 17. It really does need to be 17! Anything newer breaks the build at the moment. The **Adoptium Temurin 17** distribution has worked well for me.

2\. Clone the [migration-example-project](https://bitbucket.org/adaptavistlabs/migration-example-project/src/main/) template from Adaptavist Labs. This repository is merely an initial version of the plugin. It's worthwhile to clone a distinct copy of each Atlassian instance if you work with multiple ones, to avoid confusing the _gradle.properties_ settings.

3\. Tell it which instance you're working with by editing **_gradle.properties_**: **targetAtlassianSite=**[https://your-instance.atlassian.net](https://your-instance.atlassian.net/)

4\. Sign in. Run any _./gradlew_ command and a browser window pops up asking you to grant access. Once you click “_Allow_,” the tool will hold on to a temporary token for one day.

> ⚠️ Note that the browser sign-in is not working right now in Chrome and all Chromium-based browsers, including Edge, Brave, Arc, and more. You can use Firefox or Safari. If neither of these options is feasible, insert an API token into the **atlassianUser** and **atlassianToken** settings in _~/.gradle/gradle.properties_. In addition to this, you can wire up a local MCP server if you'd prefer to access Jira from your AI assistant by pulling field IDs, running JQL, and so on. **_I will write about that separately_**.

5\. Scripts should be put in the right folder:

-   **Groovy stuff** goes into _cloud/src/main/groovy/_, including listeners, jobs, script fields, workflow functions, and Script Manager scripts.
-   **The TypeScript code** for behaviours is in _cloud/src/main/typescript/_

6\. Let an LLM wire up the YAML in _cloud/src/main/resources/extensions.yaml_. Here's where the “_pair it with an LLM_” pitch really pays off, and that's what this guide is all about. The plugin gets all the information it needs to run a script from the YAML file. This includes _UUIDs_, events, the execution user, _CRON_ expressions, project mappings, and more. Even though it's difficult to do and easy to get wrong when writing it by hand, this is precisely the kind of structured, repetitive work that an LLM is great at:

-   Script creation: explain your needs, and the LLM will create the Groovy/TypeScript and related extensions.yaml entry all at once.
-   When you connect an MCP server to the LLM, it can run JQL against your instance, retrieve a real issue, look up custom field IDs, and verify that the output meets your expectations before deploying.
-   Adding existing scripts: If you want to use this workflow to add scripts that are already in your Cloud instance, ask the LLM to organize their YAML entries and remind it to add the existing _UUIDs_. To match a YAML entry to its live script, ScriptRunner uses the _UUID_.

7\. Push it. You can either target one script or push the entire lot:

```powershell
./gradlew cloud:deploy-all                          # push everything
./gradlew cloud:deploy-listener-all                 # one feature type
./gradlew "deploy-listener-New comment creation"    # a single script

# On Windows, swap ./gradlew for gradlew.bat.
```

> Be aware that **not all ScriptRunner features are yet supported by the deployment tool** before transferring your entire workflow. It's still necessary to set up UI Fragments, JQL Functions, and Script Fragments by hand in the ScriptRunner Cloud UI!

After setting it up, your LLM can directly access the repository, which can be helpful instead of having to copy and paste code into and out of the Cloud editor!

---
_**Disclaimer:** This article did use AI for it's written content._