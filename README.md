![Miso, a pixel bunny in an orange beret, asking “Can I ask why?” before taking notes and a nap](assets/miso.gif)

# Can you teach a bunny design judgment?

I’m Nitesh, a product designer. I’m building Miso, a little macOS companion that learns from my design reviews. I want to see how much of my judgment I can teach through everyday feedback.

Sometimes I know exactly why a design feels wrong. Sometimes all I can say is *“this isn’t it.”* And sometimes another designer asks one question that changes how I see the whole problem.

**Can Miso learn to ask that question?**

[Design diary](#design-diary) · [How memory works](#how-memory-works) · [Next experiment](#next-experiment)

## From a journal to a conversation

<p align="center">
  <img width="30%" src="assets/journal.png" alt="Early journal prototype with a daily list of lessons and a section for skills still in practice">
  <img width="64%" src="assets/conversation.png" alt="Floating chat prototype. Miso asks whether people usually find one item or compare a group before recommending filters.">
</p>

*Two prototype screens with sample dialogue and lessons. The journal came first. The floating conversation is where I want most of the teaching to happen.*

The first version asked me to open a journal and review what Miso had learned. That works when I have time to reflect. During a design review, I’d rather type a sentence beside the bunny and get back to work.

Then I ran into a bigger problem. I mentioned that I was checking analytics for an onboarding flow we’d already shipped. Miso gave me a project brief and asked if the flow was live.

That was a useful failure. I’d told Miso what I was doing. I hadn’t given it a job. I changed the default chat behavior so Miso can listen, acknowledge a detail and wait.

## Design diary

These are anonymized notes from two early exercises. The lessons below are my interpretation of the feedback. Whether Miso can apply them independently is still an open question.

### 01 · A back button didn’t solve it

A merchant setting up a store needed to inspect a list of products. Opening a separate page seemed reasonable until I tried returning to the setup flow. Would the same step still be open? Would the merchant have to find their place again?

We kept the list one level deeper inside the same popover. The merchant could inspect it and step back without leaving setup.

**What I’d teach Miso** Before adding a back button, ask what state the person expects to return to. Then try the interaction with ten products and again with a thousand.

### 02 · The system knew too much

In an early role assignment exercise, the design assumed it knew which permissions a new teammate needed. Where would that information come from?

For a first assignment, I wanted the manager to pick a name, scan the permissions and save. With four roles, scanning works. With dozens, searching by a permission or role name becomes useful.

A role change is different. Now there’s a previous set of permissions to compare against. The system can flag newly granted sensitive access and let the manager decide.

**What I’d teach Miso** Check what the product actually knows at the moment it offers advice.

## How memory works

| Stage | What happens in the prototype |
| --- | --- |
| Read | I select conversation folders and enable background reading per workspace. Miso processes old discussions in batches, then checks for new messages. |
| Interpret | Miso keeps short project notes and can propose a design lesson with a question about the reasoning behind it. |
| Review | I can challenge, edit, approve or discard a lesson. A tentative note can inform chat before I approve a general principle. |
| Apply | A question draws on recent conversation, relevant project notes and approved lessons. I can explicitly share a principle across workspaces. |

Learning here means updating the context a model receives. The underlying model weights stay the same. My notes live on my Mac. Enabled AI features send selected context to the configured model provider.

## What changed along the way

- **Journal** · Made the difference between a proposed lesson and an approved one visible.
- **Desktop companion** · Moved everyday conversation into floating pixel bubbles.
- **Background reading** · Added reading checkpoints and a daily limit on automatic API requests.
- **Workspace switching** · A project name in chat can switch context. Ordinary words that double as project names can still cause mistakes.

## Next experiment

I’ll give Miso a new problem. A support agent is writing a reply and needs to inspect an order. What should happen when they open it?

I’ll compare two answers to the same brief, one with approved lessons enabled and one without. I’ll hide which is which before scoring them.

- [ ] Does the answer protect the draft and the agent’s place in the conversation?
- [ ] Does it explain when a separate page would actually be useful?
- [ ] If I push back, can Miso explain what evidence would change its recommendation?

After that, I want to test whether Miso can spot conflicting feedback across projects and ask which constraint changed. I’ll record missed cues and disagreements here alongside successful examples.

---

**Project status** · Private macOS prototype. This public journal contains selected design experiments and demo visuals. The application and working conversations remain private.

[More projects by Nitesh](https://github.com/nit2294)
