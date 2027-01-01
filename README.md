![EclentiQ Small Business. Before "can AI do it?", ask "should it?" A free Claude plugin.](images/hero.png)

EclentiQ is a free plugin for Claude. You describe one problem in your business. It asks you questions, one step at a time, then tells you **what AI should do, what it shouldn't, and why**, and writes you a plan you can carry out.

## [⬇ Download EclentiQ (eclentiq.zip)](https://github.com/Marlonpolo22/eclentiq-small-business/raw/main/eclentiq.zip)

You need a Claude account. Plugins are available on all Claude plans.

## See it work

[![Watch the three-minute walkthrough, with sound](images/walkthrough-play.jpg)](https://marlonpolo22.github.io/eclentiq-small-business/)

**[▶ Watch the walkthrough with sound](https://marlonpolo22.github.io/eclentiq-small-business/)** (about 3 minutes)

The café is invented and its owner is played by AI. EclentiQ's replies are real, from one test conversation, and shortened. The voices are computer-generated.

**[📄 Read the plan it wrote for the café (PDF)](media/cafe-plan.pdf)**

## Install it

1. **Download** the file above. Keep it as a zip: don't open or unpack it. Safari on a Mac may unpack it for you. If it does, use [the option without a download](#install-without-downloading).
2. In Claude, on the web or in the desktop app, open **Customize**, then [**Plugins**](https://claude.ai/customize/plugins).
3. Choose **Add**, then **Upload plugin**, and pick `eclentiq.zip`.
4. **Start a new chat** and type the command with your problem:

```
/eclentiq:small-business Supplier bills pile up and some get paid late
```

Use a real problem, but leave out customer names, account numbers and health details.

If you use Claude through work and can't see the upload option, an owner of your Claude organisation may have turned it off.

## What you get

Here is the kind of answer it gives. This café is invented.

| Part of the work | Who does it | Why |
|---|---|---|
| Read each bill and list it | AI, and you check | Typing bills is slow, and a wrong amount is easy to see beside the bill |
| Flag possible repeats | AI flags, you decide | A reminder can look like a second bill |
| Add up what is owed | A spreadsheet | The sum must be exact |
| Pay the supplier | **You, always** | Money leaves the business, and a mistake is hard to take back |

Your plan also includes:

- instructions for the AI, ready to paste
- numbered steps, each with an owner and a way to know it is done
- a test to run before you rely on it
- a one-page AI use policy to share with your team

Sometimes the answer is "don't use AI for this". Then it gives you the better fix.

## How it works

It takes you through eight steps and doesn't skip any, even if you ask.

1. Problem and goal
2. How the work happens today
3. Data and risk
4. Who does what (**Delegation**)
5. Instructions for the AI (**Description**)
6. Test and check (**Discernment**)
7. Responsibility (**Diligence**)
8. Your plan

Some lines never move. For example, AI can prepare a payment, but a person always makes it.

## Install without downloading

**In the Claude app:** on the Plugins page, choose **Add**, then **Add marketplace**, and enter `Marlonpolo22/eclentiq-small-business`. Then install EclentiQ from the list.

**In Claude Code:** run these two commands.

```
/plugin marketplace add Marlonpolo22/eclentiq-small-business
/plugin install eclentiq@eclentiq-small-business
```

## Before you rely on it

- It is AI and can be wrong. Check important facts and figures.
- It is told never to skip a step, but instructions to AI can't guarantee that every time.
- It doesn't replace legal, tax, medical or financial advice. You approve the plan and stay responsible for it.
- The plugin contains instructions and one drawing. It runs no programs, connects to no services and sends nothing to its author. Your conversation stays between you and Claude, under your own Claude account's terms.

## Tell us what it missed

This is a first version. If it asked the wrong question or got something wrong, [open an issue](https://github.com/Marlonpolo22/eclentiq-small-business/issues). Issues are public, so leave out private details about your business.

## Credit and licence

The method is adapted from the [AI Fluency Framework](https://assets.claude.com/334975cdec18f744b4fa511dc8518bd8d119d29d.pdf) by Rick Dakan, Joseph Feller and Anthropic, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Cases and rules are summarised from Anthropic's AI Fluency for small businesses and AI Capabilities and Limitations courses on [Claude Academy](https://academy.claude.com).

**What changed:** the framework was turned into an interview, a decision method and a plan template.

EclentiQ is shared under the same licence. You can use, share and adapt it if you give credit, don't use it commercially, and share your version under the same licence. See [LICENSE](LICENSE).

EclentiQ is an independent project. It is not affiliated with or endorsed by Anthropic, the framework's authors or the businesses in the course.
