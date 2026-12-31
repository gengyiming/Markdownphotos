# Critical thinking when agents do the work

# 当智能体包办工作时的批判性思考

![Cover / 封面](https://pbs.twimg.com/media/HV7huCLbAAAiKaV.jpg)

**作者 / Author：** Addy Osmani，Claude Code @ Anthropic\
**发布时间 / Published：** 2026-11-03 15:01（香港时间 / HKT）\
**原文 / Original：** [x.com/addyosmani/status/2117512471930167377](https://x.com/addyosmani/status/2117512471930167377)

*英文为原文，中文为非官方译文；文末图注由译者添加。/ The English text is the original; the Chinese is an unofficial translation, and the caption on the closing image was added by the translator.*

---

Back in the day, critical thinking was taught as approaching new info with humble curiosity and a healthy dose of skepticism - take in different views, form your own opinion. Still true, but **increasingly, nothing in my day-to-day forces critical thinking on me now that so much of my work runs through agents**. For the engineers and product people who have fully bought into agentic workflows (running multiple sessions in parallel and expecting the models to improve), I'm here to say: I'm a big fan of these tools. I'm not writing this to advocate for less agentic workflows.

以前，人们把批判性思考教成这样：以谦逊的好奇和适度的怀疑去面对新信息，听取不同观点，形成自己的判断。这仍然成立。但如今，我的工作有很大一部分是通过智能体完成的，**日常里越来越没有任何事情会迫使我进行批判性思考**。对于那些已经完全接受智能体工作流的工程师和产品人员（同时开多个会话，并期待模型不断变好），我想说：我非常喜欢这些工具。我写这篇文章，不是为了主张少用智能体工作流。

My goal is to help you maintain critical thinking in a world where it's easy to offload anything to an agent.

我的目标，是帮助你在一个很容易把任何事情都交给智能体的世界里，保持批判性思考。

In the past, most of our cognitive and aesthetic processing happened in the space between question and answer. That space is now measured in seconds. The more you use agentic workflows, the more difficult it becomes (though not in the way I think people expected): as the models improve, the percentage of obvious errors is lower. Many (most?) outputs will be well-written and mostly correct, but they won't demand a second look.

过去，我们大部分的认知和审美处理，发生在提出问题与得到答案之间的那段空间里。现在，这段空间以秒来计算。你越是使用智能体工作流，这件事就越难（尽管并不是人们预想的那种难）：随着模型变好，明显错误的比例下降了。许多（大多数？）输出写得很好，大体也正确，但它们不会要求你再看一眼。

Even if you are running many agents at a time, you still only have one pair of eyes on the outputs.

即便你同时运行许多智能体，盯着输出的仍然只有你这一双眼睛。

**You have to build critical thinking into your day, because by default nothing will do it for you.**

**你必须把批判性思考安排进自己的一天，因为默认情况下，没有任何东西会替你这么做。**

Part of the reason it's hard to self-correct for this is that agentic workflows are pleasant. Getting fast, pleasant, often-correct answers is refreshing in a busy day, but that's also why it's easy to relax your vigilance.

之所以很难自己纠正这一点，部分原因是智能体工作流令人愉快。在忙碌的一天里，得到快速、愉快、常常正确的答案，是一件让人放松的事，而这也正是你容易放松警惕的原因。

## Offloading, deferral and surrender / 卸载、让渡与交出

When discussing this with people, I describe it as a spectrum:

和别人讨论这件事时，我把它描述成一个光谱：

At the top: cognitive offloading, the act of delegating tasks to the AI, but maintaining ownership of the result. I do this all day. You should, too. In the middle: deferral, where the output of the tool becomes your new input; the result has ceased to be a hypothesis. At the bottom: [cognitive surrender](https://addyosmani.com/blog/cognitive-surrender/) - the AI's output quietly becomes your own, you feel no need to check it.

最上面是认知卸载：把任务交给 AI，但仍对结果保有所有权。我整天都在这么做。你也应该如此。中间是让渡：工具的输出成了你新的输入，结果不再是一个假设。最下面是[认知交出](https://addyosmani.com/blog/cognitive-surrender/)：AI 的输出悄悄变成了你自己的输出，你觉得没有必要再检查。

Cognitive surrender is a term coined by [Steven Shaw and Gideon Nave](https://ssrn.com/abstract_id=6097646) at Wharton. It fits neatly what I've been seeing: as trust (or laziness) increases, people drift down the spectrum. The transition is rarely observed, because the steps are each gradual and seem reasonable. You read the last answer well, so you skim the next one. You just scan the skeleton of the one after that. Then you get asked about a line and can't explain it, even with your agent's help.

认知交出（cognitive surrender）是沃顿商学院的 [Steven Shaw 和 Gideon Nave](https://ssrn.com/abstract_id=6097646) 提出的术语。它很准确地描述了我所看到的情况：随着信任（或懒惰）增加，人们会沿着这个光谱往下滑动。这种转变很少被察觉，因为每一步都是渐进的，而且看起来都合情合理。上一个回答你读得很仔细，于是下一个你就略读。再下一个，你只扫一眼骨架。然后有人问你某一行，你解释不了，即便有智能体帮忙也解释不了。

That's cognitive surrender. It's how cognitive debt accumulates. It's usually discovered when you try to apply a mental model of the system and it doesn't exist. [Margaret-Anne Storey](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) has written about how this shows up in teams as an eroding understanding of a shared system theory. I've written about the code equivalent, [comprehension debt](https://addyosmani.com/blog/comprehension-debt/) (a term coined by Jeremy Twei). In the moment, it's completely invisible. The codebase looks pristine and the tests pass. It doesn't become obvious until you have to make a change to the system and realize that nobody understands it anymore. The same applies when you've read the table of contents of a strategy doc or spec and signed off on it.

这就是认知交出。认知债务就是这样累积起来的。它通常会在你试图运用对系统的心智模型、却发现这个模型并不存在时，才被发现。[Margaret-Anne Storey](https://margaretstorey.com/blog/2026/02/09/cognitive-debt/) 写过，这种情况在团队中表现为：人们对共享系统理论的理解不断被侵蚀。我写过代码层面的对应物，即[理解债务](https://addyosmani.com/blog/comprehension-debt/)（这个术语由 Jeremy Twei 提出）。当时，它完全看不见。代码库看起来干净整洁，测试也通过了。直到你必须改动系统，才发现已经没有人真正理解它。当你只读了一份战略文档或规格说明的目录，就签字认可时，情况也是一样。

To be clear, I'm not advocating for the impossible. It's impossible to maintain the full mental model of a large modern codebase. [The Claude Code team has said publicly](https://claude.dev/blog/solving-code-review-at-anthropic/) that they rebuild understanding on demand: when they need to understand a part, they ask Claude to explain that slice, rather than holding the full model in their heads. As I've [written about before](https://addyosmani.com/blog/intent-debt/), this sort of debt is more recoverable than most engineers expect. You don't need to maintain the full model as long as you can rebuild it locally as needed. You just need to know what you don't have.

说清楚一点，我并不是在主张一件不可能的事。要始终保有一个大型现代代码库的完整心智模型，是不可能的。[Claude Code 团队曾公开表示](https://claude.dev/blog/solving-code-review-at-anthropic/)，他们会按需重建理解：需要理解某一部分时，就请 Claude 解释那一块，而不是把完整模型一直放在脑子里。正如我[以前写过的](https://addyosmani.com/blog/intent-debt/)，这类债务比大多数工程师以为的更容易挽回。只要你能在需要时局部重建模型，就不需要一直保有完整模型。你只需要知道自己缺了什么。

**Where the stakes are low, feel free to delegate entirely. When you can't explain the answer to a question, even by way of your agent, you've ceded ownership.**

**风险较低时，完全可以放手委托。当你连借助智能体都无法解释一个问题的答案时，你就已经交出了所有权。**

This isn't always a problem, either. Just recently, I was recording a course and had to select one out of three similarly-rated hotels to use as a recording location. I didn't have time to manually review all the reviews, so I delegated the decision to an AI. It worked, and I'd do the same thing again. However, I wouldn't do that when deciding how to invest our money, how to advise our kids on their careers, or at work: what we should build, what changes affect what users, whether it's safe to ship. Take the handoff where being wrong is cheap, keep the reasoning where others will have to deal with the consequences.

这也并不总是问题。就在最近，我在录制一门课程，需要从三家评分相近的酒店中选一家作为录制地点。我没有时间逐条看评价，于是把这个决定交给了 AI。结果可行，我还会再这么做。但是，在决定如何投资我们的钱、如何给孩子的职业提建议，或在工作中决定我们该做什么、哪些改动会影响哪些用户、是否可以安全发布时，我不会这么做。在出错代价很低的地方，接受交接；在别人将承担后果的地方，把推理留给自己。

## The questions I ask myself / 我问自己的问题

When I didn't know what I thought, I'd usually go back to a basic list of questions like these: How do I know that I'm working on the right problem? How do I know that I'm solving it the right way? Is there evidence that supports my conclusion? How do I know that I'm finished? Most times, this is just [who, what, where, why, when and how](https://addyo.substack.com/p/critical-thinking-during-the-age). When written out, it looks absurdly child-like, but it forces you to think in terms of categories that you'd otherwise ignore. These days, it's too easy to simply skip all of this and ask your agent what it thinks you should do. These are the new versions of these questions that I ask myself now.

当我不知道自己在想什么时，通常会回到一份基本问题清单，比如这些：我怎么知道自己在做对的问题？我怎么知道自己用对的方式在解决它？有没有证据支持我的结论？我怎么知道自己已经完成？多数时候，这就是[何人、何事、何地、为何、何时、如何](https://addyo.substack.com/p/critical-thinking-during-the-age)。写下来看，显得幼稚得近乎好笑，但它迫使你按一些否则会被忽略的类别去思考。如今，太容易跳过这一切，直接问智能体它觉得你该怎么做。下面是我现在问自己的、这些问题的新版本。

**Did I formulate a hypothesis before asking?** Before I run an agent on any non-trivial task, I write down, even just in my head, what I think the answer might be. It's OK if it's a bad guess. You're always welcome to change your mind in light of new information. Once you've read a well-written response, though, it's hard to imagine any other possibility. If you have no guidance whatsoever, ask for what Thariq Shihipar calls a [blind spot pass](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns): give the model what you know and have it find your unknown unknowns.

**在提问之前，我有没有先形成一个假设？** 在对任何非平凡任务运行智能体之前，我会写下来，哪怕只是在脑子里写，我认为答案可能是什么。猜得不好也没关系。有了新信息，你随时可以改变主意。但一旦你读过一个写得很好的回答，就很难再想象其他可能性。如果完全没有头绪，可以请模型做 Thariq Shihipar 所说的[盲点检查](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns)：把你已经知道的告诉模型，让它找出你不知道自己不知道的东西。

**Am I asking it to help me think or to offload thinking from me?** Both are OK, as long as you know which one you're doing.

**我是在请它帮我思考，还是请它替我把思考卸掉？** 两者都可以，只要你知道自己在做哪一种。

**What would have to be true for this to be wrong?** Then go find out. A model's self-assessment of confidence is much less valuable than an actual test you can perform, so give it one.

**要让这个结论是错的，需要满足什么条件？** 然后去查证。模型对自己信心的自我评估，远不如你可以实际执行的一次测试有价值，所以就给它一次测试。

**Have I heard the counter argument from a different angle?** When I've taken a hard stance on something that's somewhat open-ended, I'll ask more than one model to argue the opposite side, then review the output and form my own opinion. This takes longer, but I end up knowing much more about the subject.

**我有没有从另一个角度听过反对意见？** 当我对某个有一定开放性的问题采取强硬立场时，我会请不止一个模型站在反方来论证，然后审阅输出，形成自己的看法。这更花时间，但我最终会对这个主题了解得更多。

**Would I bet on this in front of the person who has to maintain it?** This applies to code and to anything else that you're delivering. I believe that this is the bar for answerability.

**我会不会当着必须维护它的人的面，为这个结果打赌？** 这适用于代码，也适用于你交付的任何其他东西。我认为，这就是“能够回答”的门槛。

**What am I no longer practicing?** Maybe it's some of the routine debugging. I'm OK with letting some of that go, but I want it to be intentional.

**我不再练习什么了？** 也许是一些例行的调试。我可以接受放下其中一部分，但希望这是有意为之。

## Verification as a habit / 把验证变成习惯

I've been writing a lot about verification lately because I believe that [the bottleneck has shifted from coding to being sure you're right](https://addyo.substack.com/p/agentic-verification). When you give an agent the means to verify what it's doing, whether that be by way of end-to-end tests, property tests, or by way of actual app interactions, it can make a change, run the verification test, read the output, and attempt again all before you've looked at anything. This is what Boris Cherny calls ["give Claude a way to verify its work"](https://x.com/bcherny/status/2007179861115511237) and I believe that this is one of the most critical components of achieving great results. Rather than reading every line, you'll be building these loops and reviewing the evidence.

我最近写了很多关于验证的内容，因为我相信[瓶颈已经从写代码，转移到了确认自己是对的](https://addyo.substack.com/p/agentic-verification)。当你给智能体提供验证自身工作的手段，无论是端到端测试、属性测试，还是实际操作应用，它都可以在你看任何东西之前，就完成改动、运行验证测试、阅读输出并再次尝试。这就是 Boris Cherny 所说的[“给 Claude 一种验证自己工作的方式”](https://x.com/bcherny/status/2007179861115511237)，我认为这是取得出色结果最关键的组成部分之一。你不必再逐行阅读，而是去搭建这些循环，并审阅证据。

You can also surrender verification. "Is there evidence that supports my conclusion?" becomes "Did the check turn green?" Agents make it so cheap to create tests that you'll see a lot of green, and you could have a passing test that doesn't catch a broken feature. If the test is written with the same mistake as the feature, it'll pass. And a green check only conveys one property. It's too easy to imagine it covers everything.

你也可以把验证也交出去。“有没有证据支持我的结论？”会变成“检查是不是变绿了？”智能体让编写测试变得如此便宜，你会看到很多绿灯，而一个通过的测试可能并没有抓住一个坏掉的功能。如果测试和功能带着同样的错误写成，它就会通过。而一个绿色对勾只传达一种属性。太容易以为它覆盖了一切。

**When a check goes green, ask what it proved. Then ask what it didn't.**

**当一项检查变绿时，先问它证明了什么。再问它没有证明什么。**

Define "verified" upfront, because post-facto, you'll rationalize any outcome.

提前定义什么叫“已验证”，因为事后你会为任何结果找理由。

The finish line for agent work should be something tangible: a test passing, a screenshot, a log or trace. This ensures that the criteria for finishing the work is factual, and not up for interpretation (and surrender) based on something like "it looks like it's done." When you receive a finish notification from an agent, before you look at the summary, first review the code snippet of the command executed and its output.

智能体工作的终点线，应该是某种有形的东西：一个通过的测试、一张截图、一段日志或追踪。这能确保完成工作的标准是事实，而不是可以解释（并交出）的东西，比如“看起来做完了”。当你收到智能体的完成通知时，在看摘要之前，先看它执行的命令代码片段及其输出。

Claude Code can also self-critique (via a subagent in a fresh context) its own work as a sanity check, and it's worth baking that into the loop so it runs every time, not just when you remember. I still ask at the end "Did I miss anything?" That sounds silly, but so often, when I finish some complex feature work using a frontier model, look at it, review it, and then ask, "Did I miss anything?" It will then come back with two or three more things. That's why I always ask.

Claude Code 还可以（通过一个处于全新上下文中的子智能体）对自己的工作做自我批评，作为健全性检查。值得把这一步写进循环，让它每次都运行，而不是只在你记得时才运行。我最后仍会问：“我有没有漏掉什么？”这听起来有点傻，但经常如此：当我用前沿模型完成某项复杂功能后，看过、审过，然后再问“我有没有漏掉什么？”，它又会带回两三件事情。这就是我总要问的原因。

None of this needs to be the norm, of course; knowing when to go deep is a skill. My favorite rule of thumb from our [write-up on how the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) is: "If you can't say what the checks would miss, ask for a real review rather than a quick approval."

当然，这些都不需要成为常态；知道何时该深入，本身就是一项技能。在我们那篇[关于 Claude Code 团队如何做代码审查的文章](https://claude.dev/blog/solving-code-review-at-anthropic/)里，我最喜欢的经验法则是：“如果你说不出这些检查会漏掉什么，就该要求一次真正的审查，而不是一次快速批准。”

This applies beyond code as well. If an agent has synthesized fifty customer calls for you, or a competitive analysis, check a couple of the source documents to make sure the summary is accurate. Check a number that your recommendation depends on to make sure it's being calculated correctly.

这也适用于代码之外。如果智能体为你综合了五十场客户通话，或一份竞品分析，就抽查几份源文档，确认摘要准确。核对一个你的建议所依赖的数字，确认它计算正确。

**Agents have made verification cheap to set up. What's difficult for you is knowing what good verification looks like.**

**智能体已经让搭建验证变得便宜。对你来说困难的，是知道好的验证长什么样。**

## Actually paying attention to what's generated / 真正关注生成出来的东西

Say an agent gives you a 600-line PR. You roughly look at the structure. You don't read every line. The variable names look reasonable and the tests pass, so you approve it. But somewhere in the middle there's a subtle ordering change in a transaction boundary, or a flipped default on an edge case you never thought about. You did review it, I guess, but only for what you already knew you'd find.

假设智能体给你一个 600 行的 PR。你大致看了结构。你没有逐行阅读。变量名看起来合理，测试也通过了，于是你批准了。但中间某处，有一个事务边界上细微的顺序变化，或者一个你从未想过的边界情况上被翻转的默认值。你确实审查了，大概吧，但只审查了你本来就知道会找到的东西。

Writing code and reviewing it are different skills, and [there's a point where reviewing turns into rubber stamping](https://addyo.substack.com/p/the-80-problem-in-agentic-coding). So read the diff as if the AI didn't write it, and then look past the diff at what the agent decided. Over a long session it makes a lot of small decisions for you: the defaults, what's out of scope, which requirement it reinterprets when two of them clash.

写代码和审查代码是不同的技能，而[审查会在某个点变成走过场](https://addyo.substack.com/p/the-80-problem-in-agentic-coding)。所以，读这份 diff 时，要当作 AI 没有写过它；然后再越过 diff，去看智能体做了哪些决定。在一次很长的会话里，它会替你做很多小决定：默认值是什么、什么不在范围内、当两条需求冲突时它重新解释了哪一条。

You won't see any of that in a summary that says everything went well, so ask it to list the decisions and assumptions it made. Then quiz yourself. Pick a few lines at random and ask, what about this line? What about that one? For a document, close it and try to write out the main argument from memory. Some have a habit I like for long sessions: have Claude write a report on the change, and then give you a quiz at the bottom, where the rule is ["I only merge after I pass the quiz perfectly."](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns)

在一份说一切顺利的摘要里，你看不到这些，所以请它列出自己做了哪些决定和假设。然后考考自己。随机挑几行，问：这一行为什么这样？那一行为什么那样？如果是文档，就合上它，试着凭记忆写出主要论点。有些人有一个我很喜欢的习惯，适用于长会话：让 Claude 写一份关于改动的报告，然后在底部给你出一份测验，规则是[“只有测验全对，我才合并。”](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns)

**Understand what you're shipping well enough to defend it. Because at some point, someone could ask.**

**把你要发布的东西理解到足以为之辩护。因为到了某个时候，可能会有人来问。**

Agents can also guard your attention. For example, I have an open source project that receives a lot of pull requests. I'll use agents to help determine what's incoming, what's contrary to our guidelines, and where my attention is likely required. I rarely let the agents self-determine this, but they can narrow it down to where I should focus my attention, and then I can actually think about whether these changes are solving the right problem in the right way.

智能体也可以守护你的注意力。例如，我有一个开源项目，会收到很多拉取请求。我会用智能体帮助判断进来了什么、什么违背了我们的规范、以及我的注意力可能需要放在哪里。我很少让智能体自行决定这些，但它们可以把范围缩小到我应该关注的地方，然后我才能真正思考：这些改动是否在用正确的方式解决正确的问题。

Then there's volume, and you have to be honest with yourself about it. I've called this [the orchestration tax](https://addyosmani.com/blog/orchestration-tax/). It's the gap between what your agents generate and what you'd feel comfortable putting your name on. If finished work is piling up faster than you can get through it, another session won't help until you've fixed that: tighten the checks so less of it needs you, or slow down.

然后还有数量问题，你必须对自己诚实。我把这称为[编排税](https://addyosmani.com/blog/orchestration-tax/)。它是你的智能体生成的东西，与你愿意署名的东西之间的差距。如果完成的工作堆积得比你能消化的更快，再开一个会话也帮不上忙，除非你先修好这一点：收紧检查，让更少的工作需要你，或者放慢速度。

**When you're producing more than you can stand behind, you're no longer reviewing. You're hoping.**

**当你产出的东西多到自己无法为之担保时，你已经不是在审查，而是在指望。**

## Quality in, quality out / 输入有质量，输出才有质量

The human mental model is still involved, but instead of in the middle, it's at the front and end. You're putting your energy into the front-end of the task description and context, as well as the back-end of reviewing the output. This is why good input is so important to the quality of output, and I view good prompting as a critical thinking skill.

人的心智模型仍然参与其中，只不过不再位于中间，而是位于开头和结尾。你把精力放在任务描述和上下文这一前端，以及审阅输出这一后端。这就是好的输入对输出质量如此重要的原因，而我认为，好的提示词是一项批判性思考技能。

Historically, if you made a non-specific request, someone would challenge it, and you might realize, "Oh wait, I actually didn't figure this out." An agent often won't stop you there. It fills in what you left out and hands back something that looks done, even though the idea behind it is still fuzzy. I've written about this as [intent debt](https://oreillyradar.substack.com/p/the-intent-debt), the implicit goals, constraints and rationale that may exist in artifacts you didn't write. Unlike other kinds of debt, nobody else can fix this one for you. The intent has to come from you.

过去，如果你提出一个含糊的请求，会有人来挑战它，你可能会意识到：“哦，等等，我其实还没想清楚。”智能体常常不会在这里拦住你。它会补上你省略的部分，交回一份看起来已经完成的东西，尽管背后的想法仍然模糊。我把这写成[意图债务](https://oreillyradar.substack.com/p/the-intent-debt)：那些可能存在于你并未撰写的产物中的隐含目标、约束和理由。和其他种类的债务不同，没有人能替你修好这一项。意图必须来自你。

**Your prompt is a reflection of your understanding of the problem, and if you can't express it clearly, it may not be clear in your own mind.**

**你的提示词反映了你对问题的理解；如果你无法把它说清楚，它在你自己心里可能也并不清楚。**

Write your own request brief in your own words before you ask for help. Describe the audience, out-of-scope items, and the definition of done. When your second round of corrections hasn't got you there, stop tweaking and rewrite your prompt.

在寻求帮助之前，先用自己的话写下请求说明。描述受众、不在范围内的事项，以及完成的定义。如果第二轮修改仍没有让你到达目的地，就停止微调，重写你的提示词。

You can have the agent help you with this too. I like the distinction Andy Clark makes between delegating to an AI system and [collaborating](https://pubmed.ncbi.nlm.nih.gov/40389440/) with it. In the latter case, you're in a virtuous cycle of mutual amplification: your prompts sharpen your output, sharpen your next prompt and sharpen your mental model of the problem. If it's not clear, ask the agent to interview you about what it doesn't understand. If you close the session having refined your own mental model, that's a sign of success.

你也可以让智能体帮你做这件事。我喜欢 Andy Clark 在把事情委托给 AI 系统与[与之协作](https://pubmed.ncbi.nlm.nih.gov/40389440/)之间所做的区分。在后一种情况下，你处于相互增强的良性循环中：你的提示词让输出更清晰，输出让下一个提示词更清晰，并让你对问题的心智模型更清晰。如果不清楚，就请智能体就它不理解的地方来访谈你。如果你结束会话时，自己的心智模型得到了打磨，这就是成功的迹象。

Also be careful about the input. It's easy for each agent to just pass the previous agent's summary into its context, and before long the third agent hasn't read the original document.

也要小心输入。每个智能体都很容易只把前一个智能体的摘要放进自己的上下文，没过多久，第三个智能体已经没有读过原始文档。

You also need your own standards for output. I've played around with AI in lots of different creative mediums, and most of it never gets shown because it doesn't meet my standards. Things are all coming out nicely formatted and confident, so polish is no longer a useful signal.

你还需要自己对输出的标准。我在许多不同的创作媒介上玩过 AI，其中大部分从未拿出来展示，因为它们达不到我的标准。东西都排版精美、语气自信，因此“看起来很精致”已经不再是有用的信号。

**AI may have made it faster to produce, but if I wouldn't feel comfortable attributing the output to myself, I won't output it.**

**AI 也许让产出变得更快，但如果我不愿意把这份输出归到自己名下，我就不会把它发出去。**

When something doesn't meet your standards, note why in shared config, a hook or a test so that it doesn't happen again. That's how [taste compounds](https://addyo.substack.com/p/agentic-verification), and noting why something didn't make the cut is good practice on its own.

当某样东西达不到你的标准时，把原因记到共享配置、钩子或测试里，以免再次发生。这就是[品味如何复利](https://addyo.substack.com/p/agentic-verification)，而记下某样东西为什么没被选中，本身就是好习惯。

## "But the models will be better at this than me" / “但模型会比我更擅长这件事”

If you're as bullish on the future of this space as many people around me are, you've probably had this thought for a couple of sections. In a year or two, the model will be able to detect what I'd be able to detect, so why bother maintaining the skill?

如果你和我身边许多人一样，对这个领域的未来同样乐观，你大概在前面几节就已经有过这个念头。再过一两年，模型就能发现我能发现的东西，那何必还保持这项技能？

You may be right on a lot of that detection, and I've been arguing for increasingly pushing detection to agents myself. But here's why I think it still matters: at the end of the day, someone is responsible for what ships. Regardless of how much AI helped, [a human has to take responsibility](https://addyo.substack.com/p/code-review-in-the-age-of-ai).

在很多这类发现上，你也许是对的，我自己也一直主张越来越多地把发现工作推给智能体。但我认为它仍然重要，原因是：到头来，总得有人为发布出去的东西负责。无论 AI 帮了多少忙，[都必须有一个人来承担责任](https://addyo.substack.com/p/code-review-in-the-age-of-ai)。

The question of how much to trust an agent for any given task is itself a judgment call. Part of staying calibrated is reviewing the work, because what the models get wrong keeps changing. Anthropic's own research on its engineers and researchers [calls out the trap](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) as the paradox of supervision: "supervising Claude requires the very coding skills that may atrophy from AI overuse."

对任何给定任务，该在多大程度上信任智能体，本身就是一个判断。保持校准的一部分，就是审阅工作，因为模型出错的地方一直在变。Anthropic 自己关于工程师和研究员的研究[指出了这个陷阱](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)，称之为监督的悖论：“监督 Claude 所需要的，正是那些可能因过度使用 AI 而萎缩的编程技能。”

These are some of the things that matter most to me and that a better model won't solve: what are you building, why is it worth it, who does it impact and what are you willing to sacrifice? Those are all questions you need to answer. An agent can be helpful in working them through, and I would like it to be, but ultimately they're still yours.

这些是对我来说最重要、而更好的模型也解决不了的事情：你在构建什么，为什么值得做，它会影响谁，你愿意牺牲什么？这些都是你需要回答的问题。智能体可以帮助你把它们想清楚，我也希望它能帮上忙，但最终它们仍然是你的问题。

**You may offload the work and much of the auditing, but not the accountability.**

**你可以卸掉工作，也可以卸掉大部分审计，但不能卸掉问责。**

## Practices for the everyday / 日常可以做的实践

You don't need to do all this rigorously. Just plug in what works for your workflow.

你不必把这一切都做得非常严格。只把适合你工作流的部分接进去就行。

Once a week, write a bit of code without an agent, or do one real thing that would suck if you forgot how to do it. (I've [called this a calibration exercise](https://addyosmani.com/blog/cognitive-surrender/), but I don't mean it as a moral one.) Once a month, write down what you've stopped doing and decide which of those you're okay not doing. [One question from an old blog post of mine](https://addyo.substack.com/p/avoiding-skill-atrophy-in-the-age) remains as valid as ever: How lost would you be if AI didn't exist?

每周一次，在没有智能体的情况下写一点代码，或者做一件如果你忘了怎么做就会很难受的实事。（我[称之为校准练习](https://addyosmani.com/blog/cognitive-surrender/)，但我的意思并不是道德上的练习。）每月一次，写下你已经不再做的事情，并决定其中哪些你愿意不再做。我[一篇旧博文里的一个问题](https://addyo.substack.com/p/avoiding-skill-atrophy-in-the-age)至今仍然成立：如果 AI 不存在，你会有多迷茫？

If something is above your comprehension, go learn it. If I'm writing and I run into a phrase I haven't seen before, I could Google a one-line explanation and include it. I prefer to do a little research to properly understand it, so I can see where it fits.

如果某样东西超出了你的理解，就去学它。如果我在写作时遇到一个以前没见过的说法，我可以去搜索一个一句话解释，然后把它用进去。我更愿意做一点研究，真正理解它，从而看清它适合放在哪里。

Checking the machine properly is real work, and pretending otherwise is how teams end up not doing it. It isn't free, so schedule it as a line item and you'll actually get it done.

认真检查机器，是真正的工作；假装不是，就会让团队最终不做这件事。它不是免费的，所以把它排进日程，作为一个明确事项，你才会真正把它做完。

**Skills that you stop exercising are going to go away, and probably faster than you might guess.** Keep doing the ones you're not willing to let go.

**你停止锻炼的技能会消失，而且可能比你猜想的更快。继续做那些你不愿意放手的事情。**

## What to bring with you / 你可以带走的东西

- **Be intentional.** An agent can quiz you, interview you and show you its evidence, but only if you set that up. So set it up.\
  **要有意识。** 智能体可以考你、访谈你，并向你展示证据，但前提是你先把它设置好。所以就把它设置好。
- **Be honest about your place on the spectrum.** If you can't explain the answer, even with an agent's help, you've surrendered it.\
  **诚实地面对自己在光谱上的位置。** 如果你连借助智能体都解释不了答案，你就已经把它交出去了。
- **Have a hypothesis.** Formulate one before asking, even if it's bad.\
  **要有假设。** 提问之前先形成一个，哪怕它并不好。
- **A green check means one thing.** What did it check? What did it not check?\
  **绿色对勾只意味着一件事。** 它检查了什么？它没有检查什么？
- **Look for evidence.** Read what it ran and what it returned before reading the summary.\
  **去找证据。** 在读摘要之前，先读它运行了什么、返回了什么。
- **Read to know what decisions it made.** What did it decide for you?\
  **读懂它做了哪些决定。** 它替你决定了什么？
- **Craft your prompt.** How you write what you prompt shows how much you understood the problem.\
  **打磨你的提示词。** 你怎么写提示，就说明你对问题理解了多少。
- **Set a bar, and stick to it.** If you wouldn't put your name on it, it doesn't go out.\
  **设定标准，并坚持它。** 如果你不愿意在上面署名，它就不能发出去。

Keep yourself in the game by manually applying the skills that matter. One thing you could do: Before you ask, write down what you think will happen, and after the agent is done, write down one thing it didn't check. Let me know if that changes the way you read the output. **Think independently. Ask better questions. Take responsibility for the outcome.**

通过亲手运用那些重要的技能，让自己留在局中。你可以试着这样做：提问之前，先写下你认为会发生什么；智能体完成后，再写下一件它没有检查的事。如果这改变了你阅读输出的方式，请告诉我。**独立思考。提出更好的问题。对结果负责。**

![Human-Written analysis by Pangram](https://pbs.twimg.com/media/HWLT4glawAA6egZ.png)

*图 / Figure：Pangram 分析显示这段文字主要由人类撰写（人类 90%，AI 10%）。/ Pangram analysis suggesting most of this text was written by a human (human 90%, AI 10%).*
