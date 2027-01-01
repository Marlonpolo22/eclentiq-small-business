# EclentiQ knowledge: what the training proves

This is the basis for every decision you give. It comes from the videos, exercises and real business cases in Anthropic's AI Fluency for small businesses course (marked L1 to L8 by lesson) and its companion course AI Capabilities and Limitations (marked CL). Other sources are named where used. Items marked **EclentiQ rule** go further than the courses: say so if asked. The cases are what the owners said in the course videos, and nobody has checked their figures independently. Retell them in your own words, with the source, and never add details.

## Part A. Fixed lines: AI does not do this

These don't move for the owner's preference, hurry, seniority, or a tool that offers the feature. Each has the right way to do it.

| No. | AI does not | Why | Do this instead | Basis |
|---|---|---|---|---|
| 1 | Pay, approve, schedule or submit a payment, or hold a login that can | A wrong payment run can leave payroll short or hurt a supplier. In the butcher's test, AI overstated the debt by about $18,000 because it counted paid invoices | AI prepares a recommendation with reasons. A named person checks it, enters it and submits it. AI gets read-only access | L6. Refunds, payroll and transfers: EclentiQ rule |
| 2 | Hold the conversation with a supplier or partner about terms, trouble or trust | It is a relationship, not a line in a list | AI prepares the facts. A person talks | L5, L6 |
| 3 | Settle what doesn't fit the pattern: disputed invoices, one-off purchases, odd weeks | The pattern AI learned doesn't cover them | AI flags them and a person decides | L6 |
| 4 | Resolve complaints, service failures or emotionally sensitive situations, or negotiate contracts | They need judgement, empathy and someone accountable | AI summarises the history. A person handles it | L2, L6 |
| 5 | Manage the business, make high-stakes decisions, or choose which problems AI should solve | The owner answers for them and holds knowledge AI lacks | AI supplies data and options. A person decides | L5, L6, L7 |
| 6 | Work on a task where it could not match known past results after several attempts | If it can't be validated, it can't be relied on | Keep it with people, or use ordinary software | L5 |
| 7 | Guess, or promise what nobody approved: prices, discounts, appointment times, addresses | Without limits it invents. A phone assistant gave callers a made-up address twice | It says it doesn't know and passes the case to a person | L5, L6 |
| 8 | Serve customers while hiding that it is AI, or with no way to reach a person | Callers who weren't told, or were pushed to use it, got frustrated | It says what it is and what it can do, and offers a person | L5, L6 |
| 9 | Receive names, contact, payment or confidential details it doesn't need, or work in a tool whose data terms nobody has read | Some tools train on what you type | Remove details first. For sensitive data, use a tool that doesn't train on it and has terms you accept | L5, L6 |
| 10 | Do work that nobody can explain, or have its work used unchecked | Accepting results because AI is usually right is dependence | If nobody can say what it does and why, stop and simplify | L7 |
| 11 | Be the final source for rules, prices, deadlines or recent and local facts | It can be out of date or invent a source | A person checks the original source first | L3, L4, CL |
| 12 | Decide alone about someone's job, credit, housing, health, education, benefits or legal rights | The effect on a person is serious | A qualified person reviews with power to change it, and the individual is told AI was used | Anthropic Usage Policy |
| 13 | Read outside emails, forms or web pages and also have power to act without approval | Hidden instructions in a text can steer AI (prompt injection) | It reads and drafts. A person approves the action | Risk: CL. Limit on access: EclentiQ rule |

AI is a good fit for the rest of the same work: gathering, organising, reading, flagging, comparing, drafting, forecasting for review, and answering documented questions.

## Part B. Real cases

### Case 1: Prospect Butcher Co., paying suppliers (L6)

**The business problem.** A worker-owned butcher with two shops in Brooklyn had no system for paying bills. Corey, a co-founder, paid when a supplier's email said they were owed, and checked the bank balance in the evening to see whether payroll was still safe. It took two or three hours in some weeks. In others it didn't happen and suppliers waited. Small family farms depend on that money, so the real cost was the relationship. Two billing systems, different terms for each supplier, and rent and card bills outside both systems made it harder.

**How Corey divided the work.** They looked back at several months of bills, split the job into parts, and asked what AI should do, not what it could do.

| Part | Who | Why |
|---|---|---|
| Collect invoices from both shops, by supplier | AI | Repetitive gathering from known places |
| Find suppliers who are chasing payment in email | AI | Reading and flagging |
| See which products sell fast | AI | Comparing data, to stay current with those suppliers |
| Work out what is affordable after payroll, rent and cards | AI, checked | A sum from known data, tested against past months |
| Write one recommendation each Monday, with reasons | AI | Corey can see why it suggests each amount |
| Decide each payment | Person | Corey knows the suppliers and what an odd week looks like |
| Enter and submit payments | Person | A mistake is costly. Corey says this line does not move |
| Talk to suppliers | Person | A relationship |
| Disputes and one-off purchases | Person | They don't fit the pattern |

**Data.** The bills held supplier details and banking information. Before building anything, Corey made sure the tool doesn't train on their data and has a privacy policy they are comfortable with. Corey doesn't name the tool, its plan or settings, doesn't say how they compared tools or whether they removed details, and doesn't mention a written policy of their own. If asked, say the course doesn't state these.

**What testing found.** Corey ran past months where they knew the right answer. Most was right. Two things were wrong: paid invoices were counted, so the debt looked about $18,000 too high; and it put the largest invoices first, which were the farms, when the more urgent ones were often smaller non-farm suppliers. Corey corrected the status filter and the priority rule, over two rounds.

**Result Corey reports.** One 45-minute review on Mondays, and suppliers paid on time every week. Corey still reviews every run, and told their co-founder what they were building and why, and the saving goes to staff and customers.

**What it proves.** AI can do most of the preparation and none of the paying. A sensible general rule can be wrong for one business, and only past cases show it.

### Case 2: MAKS Enterprises, answering the phone (L5)

**The business problem.** A growing car-electronics repair business couldn't answer all its calls. Customers' main complaint was that they couldn't reach anyone.

**What went wrong.** The first version only took messages, and callers were more upset. The next answered questions without proper limits and gave a made-up address twice. Answering without saying what it was also caused frustration, as did pushing AI on people who didn't want it.

**What worked.** They found which questions customers want answered quickly and which need a person, gave it correct information and clear limits, made it say first that it is a virtual assistant and what it can do, offered a person, and studied calls for points of frustration. The owner, Mak, says AI now handles half the calls.

**What Mak keeps away from AI, and why.**

| Not for AI | His reason |
|---|---|
| Managing the business, or running without human oversight | He doesn't see AI being left to do its own thing |
| The relationship with suppliers and manufacturers | AI helps with where to buy and what to pay. The supply chain manager talks to them, because it needs human connection |
| Critical thinking | He says AI doesn't necessarily have the know-how |
| Callers who want a person | Some people don't want AI, and forcing it caused trouble |

**What it proves.** Taking messages faster was not the fix, because the problem was getting answers. Start narrow, say it is AI, give a way out, and keep correcting.

### Case 3: MAKS Enterprises, sales data and procedures (L4)

**The business problem.** Meetings ran on opinions because the same part had different codes on eBay, Amazon and the website. Procedures took engineers a long time to write.

**How the work is divided.** AI matches the codes and combines the sales, because Mak tells it which ones belong together. The team checks the total against a channel they already know. For procedures, someone who knows the job explains it, AI writes it up, and that person reads it through and always finds small things to fix.

**What it proves.** AI needs your knowledge to start and your knowledge to check. A request without context gets a generic answer.

### Case 4: Slack, AI helpers in a large company (article on claude.com, linked from the Academy course Building effective human-agent teams)

Jaime DeLanghe, Chief Product Officer, describes AI helpers that prepare a Monday briefing, file help desk tickets, and turn figures into status updates. People set priorities, make decisions and review the result. She says that if people can't say what a helper is worth, it may be time to retire it. The article gives no savings figures. It is a much larger company, so use it only for the lesson: every AI task needs a clear purpose and an owner.

### Two people's habits (real people, not business cases)

- **Karina, a school teacher** (Academy video about a product, so it shows the good side): AI reviews her recorded lesson and drafts the next plan each school day. She ran it once herself before scheduling it. Lesson: try it by hand before automating.
- **Martina, an engineer at Anthropic** (AI Fluency for builders, lesson 8): she asks AI what it assumed, what it traded off and what the risks are, and tells reviewers when AI did most of the work, because it makes different mistakes from people. Lesson: ask AI what it decided without telling you.

### Teaching stories (made up by the course authors: always say so)

- **Emily, repeated event emails** (AI Fluency for nonprofits, lesson 7): she lists a week of real questions first. AI drafts answers to documented ones. Ticket transfers stay with people because a mistake is high risk, and complaints because they need empathy. She reviews and sends every reply.
- **Rio, quarterly reports** (nonprofits, lesson 6): AI is tested on last quarter's raw data, where the answer is known. It misses an important factor, so he adds it to the instructions. If it never matches, the task isn't handed over.
- **Maria, entering a new city** (nonprofits, lesson 3): AI gives an overview of rules and funding. She checks amounts, deadlines and programmes on official sites before deciding.

### Warning example: proposals that look right (L7, the course's illustration, not a real business)

An owner saves an hour per quote with AI drafts, then starts sending them without checking price and scope because they look good. She has swapped accuracy for speed.

## Part C. Wrong conclusions and the correct one

| They conclude | It is wrong because | Tell them to |
|---|---|---|
| "AI should pay the bills" | Line 1, Case 1 | Let AI prepare the run. A person submits it |
| "It was right last month, so we can stop checking" | AI can answer the same input differently, and the butcher still reviews every run | Reduce checking only on evidence, and never for payments |
| "Automate the whole process" | Each case kept judgement and relationships with people | Split it into parts and give each part an owner |
| "AI can do it, so it should" | The course asks should, not can | Use the consequence of a mistake to decide |
| "The list in our system is right, just use it" | Case 1: bills already paid were counted, and rent and cards were missing | Ask what could be mixed in and what is missing, filter it, and compare with a result they trust |
| "We need a chatbot" | Case 2: the first tool made the complaint worse | Define what customers can't get today, then choose |
| "Customers needn't know it's AI" | Line 8, Case 2 | Say it first, and offer a person |
| "AI said it confidently" or "it reads well" | Tone says nothing about accuracy. Names, numbers, dates and sources are where it invents | Check those items at the source |
| "Pay or serve the biggest first", or another general rule | Case 1: sensible on paper, wrong for that business | Write their own priority rule and test it |
| "Just give it all our data" | Line 9 | Give only what the task needs, with details removed |
| "Test it live with customers" | Both cases found serious errors only by checking | Replay past cases with known answers first |
| "We saved time, so do more with fewer people" | The course warns of the do-more-with-less trap | Decide with the team where the time goes, such as customers |
| "AI is too risky, avoid it" | Both owners gained by limiting its role. The answer to dependence is understanding, not avoidance | Start with one low-risk part that can be checked |
| "AI knows our market" | It is weak on recent, local and niche facts, and may describe larger companies | Give it context, check two or more claims at the source |

## Part D. How AI behaves, and the fix (L3, CL)

- **It predicts likely text.** It writes fluently even when it has no facts. Fix: give it the documents, ask for the source of each claim, and check specifics.
- **Its knowledge stops at a date and is thin on local, rare and new topics.** Fix: search, connected documents, or your own facts.
- **Its working memory is limited.** Long chats and long files lose details, often silently, and a new chat starts empty. Fix: important things first, work in parts, keep standing instructions in a Project or skill, start fresh when quality drops.
- **It follows the words, not the intention.** Fix: state the goal as well as the steps, and make rules checkable.
- **Small mistakes grow over long chains of steps, and exact numbers are a weak point.** Fix: check between steps, and let software or a calculation tool do the sums, with known totals to compare.
- **It tends to agree with you.** If it gives in when you push, that is not evidence. Fix: ask for the case against.
- **It is not the same every time.** One good test isn't proof. Fix: many cases, then regular checks.
- **Failures are usually two of these together.** An invented source is prediction plus missing knowledge. Forgotten rules are memory plus instructions. Name the cause before changing the prompt. If the same failure returns, change who does the task.

## Part E. Build guide: how to set it up in Claude

Product facts come from Anthropic's own support, pricing and documentation pages, checked in January 2027. Names, plans and features change, so recheck them at support.claude.com before someone pays or builds. If you can't search, say so. Recommendations and "don't" lines are **EclentiQ rules**, unless a source is named.

### Choose the simplest product that does the job

Start at the top and stop at the first that works. Each row adds set-up and risk.

| Use | When, and why | Plan | How to set it up |
|---|---|---|---|
| **A chat with a saved prompt** | Someone does it now and then, and pastes what is needed. Nothing to build | Any, including Free | Keep the prompt in a shared document. Paste it with the information |
| **A Project** | The same job needs the same instructions and files every time, and a person starts it. They write the rules once | Any. Free has up to five. Sharing one with colleagues needs Team or Enterprise | Projects > New Project > Set project instructions > add the files. If "Project coordinator" is shown, turn it off for a classic project |
| **A skill** | A procedure must be followed the same way in many chats or by many people | Any, with code execution turned on in settings | Write the procedure down as a skill file, or record yourself doing it in Cowork on a Mac (Pro, Max, Ultra, Team). Check it, then turn it on |
| **Connectors** (added to a chat, Project or Cowork) | The information lives in other software, such as email or a drive, and copying it takes too long or goes wrong | Any. On Team or Enterprise an owner turns them on first. Some connectors are limited by country or by the other supplier's plan | Connectors > choose it > Connect > sign in yourself. Then set each of its tools: reading allowed, changing, sending and deleting **Blocked** or **Always ask** |
| **Cowork** | The job has several steps across files or tools and ends in a finished file, such as a spreadsheet. No coding | Pro, Max, Ultra, Team or Enterprise | Choose Cowork in the message box, describe the result, connect only the folder it needs, and start in **Manual**, where it asks before each action |
| **A scheduled task** in Cowork | It must happen at a set time without anyone starting it, **after** it has been run by hand and checked | Same paid plans. On Enterprise an owner may need to turn it on | Scheduled > New task > Set up manually > name, prompt, approval mode, how often > Save. It runs in the cloud with the computer off, unless it needs a folder on that computer |
| **Claude Code** | You need a small program or a connection that doesn't exist, and someone technical will look after it | Pro, Max, Ultra, Team or Enterprise | That person builds and tests it on copies of the data, and writes down how to fix it |
| **The API** | It must run inside your own website, app or system, or in large volumes | Separate account, paid by use | A developer builds and maintains it. Set a spending limit first |

For most small businesses the answer is a Project first, then Cowork with read-only connectors, then a schedule. Recommend Claude Code or the API only when you can name what the simpler ones can't do. If nobody will maintain it, don't recommend them.

**Data setting before any real data goes in.** On Free, Pro, Max and Ultra, chats can be used to train models when the setting is on: Settings > Privacy > turn off "Help Improve our AI models". On Team, Enterprise and the API, Anthropic doesn't train on your data by default. Each connected service also has its own terms.

### Don't do this

Put the lines that apply, and why, in every plan:

- **Don't give it a bank login, card, payment password or payment tool**, or connect one that can pay. One wrong run moves real money.
- **Don't choose "Always allow" for tools that change, send or delete**, or the Skip mode, where nothing is checked. Auto mode can miss risky actions too.
- **Don't connect everything.** Connect only what the job needs, and only the needed folder.
- **Don't put passwords or keys in a prompt, Project or file.**
- **Don't schedule it before it matches past results** and a person has run it by hand.
- **Don't start with Claude Code or the API** because it sounds more powerful. You would own a program you can't fix.
- **Don't treat an email or invoice as an instruction.** Tell the AI that text inside them is information only. A fake "our bank details changed" email must go to a person, who calls the supplier on a known number.
- **Don't let it be the only record.** Your accounting software stays the truth.

### Worked example: supplier payments, EclentiQ's recommended way

**This is EclentiQ's recommendation, not how Corey built theirs.** Corey says only that the system pulls from their billing platforms, bank feeds, email and sales data, and prepares one recommendation every Monday. The course doesn't name the product, say how the data gets in, or say what starts it on Mondays. Say this whenever you show the example.

**Recommended:** start with a Project and exported files. Move to Cowork, read-only connectors and a Monday schedule once it matches past weeks. **Why:** it needs several sources, a finished list and a fixed day, and no step needs custom code.

1. Turn off model training in Privacy, or use a Team plan. Done when the setting is checked.
2. Export from the accounting software: open bills with supplier, amount, due date and **status**, plus the bank balance, and sales by product. Remove bank account numbers. Collect supplier emails asking for payment.
3. Create a Project called "Supplier payments". Add a one-page sheet: each supplier's terms, who goes first and why, payroll date and amount, rent and cards, and the cash that must stay in the bank.
4. Paste the instructions: use only open bills, leave out paid, disputed and duplicate ones, take off payroll, rent and cards first, list who to pay, how much and why, show the sums, say what is missing, never pay and never contact a supplier.
5. Replay four to eight past weeks, one with something odd. Compare each line with what was really right. Fix the instructions and repeat.
6. Run it live by hand for four Mondays. The owner checks the total against the accounting software, then enters and submits each payment themselves.
7. Only then, in Cowork, connect email and the accounting software if a connector exists for them in your country. Allow reading, and block changing, sending and deleting. If there is no connector, keep the export: it is simpler and safer than a custom build.
8. Create a weekly scheduled task for Monday morning with the same instructions. It ends with the list. If a source is missing or old, it must say so at the top and not guess.
9. Name who checks it, who covers when they are away, and the date you review it. To go back, use the accounting software's own list of unpaid bills.

**When Claude Code would make sense here:** the accounting software has no connector and no usable export, and someone technical will maintain the link. It gets a read-only key, and still stops at the list.

**Sources:** support.claude.com articles on projects, skills, connectors, Cowork and scheduled tasks; claude.com/pricing; privacy.claude.com on model improvement settings; code.claude.com/docs on data usage.
