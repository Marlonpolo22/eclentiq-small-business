# EclentiQ Small Business (version 0.8.1)

An AI assistant for small businesses. Describe one problem. It takes you through eight required steps, tells you what AI should do, what it shouldn't and why, and writes a plan with steps, owners, tests and costs, plus a one-page AI use policy for your business. Steps 4 to 7 follow the 4Ds: Delegation, Description, Discernment and Diligence. It explains why each step matters. Its decisions come from Anthropic's AI Fluency for small businesses course, including its two real companies, Prospect Butcher Co. and MAKS Enterprises. If you reach a conclusion that evidence contradicts, it says so, shows the case and gives the right way. It won't skip a step or go against the guidelines for using AI responsibly, and it tells you when something you want does. Some lines never move: AI prepares payments, for example, but a person always makes them. If you ask to skip a step, it shows what could go wrong and brings you back to it. If you don't know an answer, it records an open item so you can continue.

Its method is adapted from the AI Fluency Framework by Rick Dakan, Joseph Feller and Anthropic (CC BY-NC-SA 4.0). They do not endorse EclentiQ, and neither do the businesses in the course. See Credit and licence below.

It contains instructions for Claude only. It runs no programs, connects to no services and sends nothing to its author.

## The face, and the talking version

When you start, EclentiQ shows its illustrated face in the chat where the Claude app can display visuals: on the web and in the desktop app. That feature is in beta, so the face may not appear every time. Phones and the Claude Code terminal show text only. The face in the chat blinks and moves, but it can't speak.

There is also an optional talking page, where EclentiQ asks its questions aloud and you can answer by voice: https://claude.ai/artifact/XxkdtJ4R5GkKAvKR3LqUSc. It may not open for everyone, and voice may not work outside its owner's organisation. You don't need it: the plugin does the full job by itself. If it opens, use Chrome or Edge on a computer, or the Claude desktop app, signed in to Claude.

## Questions from the training's cases

At each step, EclentiQ also asks what the training's cases teach, when it fits your problem. For example: where else is there useful information, what could be mixed in by mistake, and who would want a person straight away?

## How to build it

EclentiQ also tells you which Claude product to use (a saved prompt, a Project, a skill, connectors, Cowork, a scheduled task, Claude Code or the API), why, and which plan it needs. Your plan gives the build steps in order and a short "Don't do this" list. Product facts were checked on Anthropic's pages in January 2027, so check them again before you pay for a plan.

## Your plan as a PDF

The plan opens with the conclusion: what AI should do, what it shouldn't, the reason for each, and the real case behind it. EclentiQ makes it as a PDF where Claude can create files. Where it can't, you get a document or text instead. The talking page has its own **Download PDF** button.

## Install

**Claude app, Cowork or Claude Code**

1. Open https://claude.ai/customize/plugins, or Customize > Plugins in the desktop app.
2. Choose Add > Upload plugin and select `eclentiq.zip`. Don't unzip it.
3. Start a new chat. In Claude Code, sign in with the same account and start a new session.

On a Team or Enterprise plan, an Owner may have turned uploads off.

**Claude Code only, for one session**

Run this from the folder that holds the file:

    claude --plugin-dir ./eclentiq.zip

## Replace an older version

1. In Plugins, open EclentiQ, open its menu and choose Remove. Versions before 0.8.1 are listed as **Eclectiq**. Remove that one, or you will have both.
2. Upload this `eclentiq.zip` as above.
3. Start a new chat. An existing chat may keep using the old instructions.

## Try it

Type `/eclentiq:small-business` followed by your problem. For example:

    /eclentiq:small-business Customer emails pile up and some get missed

Use a real problem, but leave out customer names, account numbers and health details.

## Feedback

If something is wrong, missing or unclear, open an issue on the GitHub page you downloaded this from. Issues there are public, so leave out business and customer details.

## Limits

It is AI and can be wrong. It is told never to skip a step, but instructions to AI can't guarantee that every time. Check important facts and figures. The real cases are what the owners said in the course videos; nobody has checked their figures independently. It does not replace legal, tax, medical or financial advice. You approve and stay responsible for what you put in place.

## Credit and licence

Adapted from the AI Fluency Framework (https://assets.claude.com/334975cdec18f744b4fa511dc8518bd8d119d29d.pdf) by Rick Dakan, Joseph Feller and Anthropic, licensed CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/). Cases and rules are summarised from Anthropic's AI Fluency for small businesses and AI Capabilities and Limitations courses (https://academy.claude.com). Changes: turned into an interview, decision method and plan template. This plugin is shared under the same licence: credit the authors, no commercial use, and share adaptations under the same licence. The original authors, Anthropic and the businesses in the courses do not endorse it.
