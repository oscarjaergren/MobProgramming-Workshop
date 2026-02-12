# Mob Programming Workshop: Introduction


## Pre-Session Setup (Send 1 Day Before)

**Facilitator needs:**
- [ ] Workshop repo ready to share screen
- [ ] Driver rotation list prepared (alphabetical or random)
- [ ] Timer visible (mobti.me or agility.jahed.dev/mob-timer)
- [ ] Print role cards (or have digital copies ready to share)
- [ ] Miro/whiteboard for capturing observations

---

## Session Details

| **Duration** | 60 minutes |
|--------------|------------|
| **Format** | Online mob programming with role cards |
| **Group Size** | 3-8 people (minimum 3 for driver/navigator/mob) |
| **Rotation** | Every 4 minutes (timed) |
| **Facilitator Role** | Time-keeper, role enforcer, discussion leader |

---

## The Core Rules

Read these aloud at the start:

> **Kindness, Consideration, and Respect at all times.**
>
> **The Driver only types what the Navigator tells them.**
> - Driver: Hands on keyboard, brain off
> - Navigator: Translates mob ideas into instructions for driver
> - Mob: Think, suggest, discuss - but speak TO the navigator
>
> **Trust the process.** It feels weird at first. That's normal.

---

## The Roles (Based on Mob Programming RPG)

### 🚗 Driver
**You are a "smart keyboard"**

Your job:
- Type exactly what the Navigator tells you
- Ask clarifying questions if instructions are unclear
- Trust the Navigator - don't code ahead

You are NOT:
- Making decisions about what to type
- Suggesting solutions
- Running ahead of instructions

**XP Behaviors (check when you do these):**
- [ ] Asked "What should I type?" when unsure
- [ ] Typed exactly what was said (even if you disagreed)
- [ ] Asked Navigator to clarify an unclear instruction
- [ ] Resisted the urge to code ahead
- [ ] Kept your hands off the keyboard when not typing

---

### 🧭 Navigator
**You are the "voice of the mob"**

Your job:
- Listen to mob suggestions
- Decide what to do next
- Give clear, specific instructions to the Driver
- Speak at the "highest level of abstraction" the Driver can handle

**Levels of instruction:**
1. **Intent:** "Now we need to check if it's divisible by 3"
2. **Location:** "In the FizzBuzz method, after the if statement"
3. **Syntax:** "Type `if (number % 3 == 0)`"

Start high, go lower only if Driver needs it.

**XP Behaviors (check when you do these):**
- [ ] Gave an instruction at the intent level first
- [ ] Asked the mob for ideas before deciding
- [ ] Gave the Driver time to type before the next instruction
- [ ] Acknowledged a suggestion from the mob
- [ ] Said "Let's try [X's] idea"

---

### 👥 Mobber
**You are the "hive mind"**

Your job:
- Think about the problem
- Suggest ideas TO THE NAVIGATOR (not the driver!)
- Research/look things up
- Ask questions
- Support the Navigator

You are NOT:
- Talking directly to the Driver
- Grabbing the keyboard
- Going silent - speak up!

**XP Behaviors (check when you do these):**
- [ ] Made a suggestion to the Navigator
- [ ] Asked a clarifying question
- [ ] Looked something up and shared it
- [ ] Supported someone else's idea
- [ ] Said "I don't understand [X], can we discuss?"

---

## Agenda

| Time | Activity |
|------|----------|
| 0:00 - 0:10 | Welcome, explain the rules & roles |
| 0:10 - 0:45 | **FizzBuzz Mob** (rotations every 4 min) |
| 0:45 - 0:55 | **Discussion: How AI Changes Pairing** |
| 0:55 - 1:00 | Retro & takeaways |

---

## Part 1: Welcome & Roles (10 min)

### Read Aloud

> "Welcome to Mob Programming: The Role-Playing Game!
>
> The most important rule: we treat each other with **Kindness, Consideration, and Respect** at all times.
>
> Mob programming feels weird at first. The Driver might feel frustrated because they can't just code. The Navigator might feel overwhelmed. The Mob might feel useless. **That's all normal.** Trust the process.
>
> Our goal today is NOT to write the best code. It's to **practice the roles** and experience what good mobbing feels like."

### Explain the Rotation

> "We rotate every 4 minutes when the timer goes off:
> - Driver → becomes a Mobber (moves out)
> - Navigator → becomes the Driver
> - Next Mobber → becomes the Navigator
>
> Everyone will be in every role multiple times."

### Share Role Cards

Share screen showing the role cards, or send links in chat. Give 2 minutes to read.

### Set the Rotation Order

Announce who's first:
1. Driver: [Name]
2. Navigator: [Name]
3. Mobbers: [Everyone else]

---

## Part 2: FizzBuzz Mob (35 min)

### The Challenge

> "We're solving FizzBuzz with Test-Driven Development.
>
> Given a number:
> - If divisible by 3 → return "Fizz"
> - If divisible by 5 → return "Buzz"  
> - If divisible by both → return "FizzBuzz"
> - Otherwise → return the number as a string
>
> The tests guide you. Make them green, one at a time."

### Run Tests to Show Red

```bash
dotnet test --filter "FizzBuzz"
```

### Driver 1 Shares Screen

Start the 4-minute timer. Begin!

### Facilitator During Rotations

**Every rotation, pause briefly and ask:**
> "Quick check-in: What's working? What's hard?"

**Watch for and gently correct:**
| Problem | Correction |
|---------|------------|
| Mob talking to Driver | "Remember, talk to the Navigator" |
| Driver coding without instruction | "Driver, wait for the Navigator" |
| Navigator not asking mob | "Navigator, check in with the mob" |
| One person dominating | "Let's hear from someone else" |
| Silence | "Mob, what do you think we should do next?" |

### Extension (if they finish early)

If FizzBuzz is done before time:
1. Add "Jazz" for divisible by 7
2. Make it configurable: `FizzBuzz(n, {"Fizz": 3, "Buzz": 5})`
3. Refactor to remove any duplication

---

## Part 3: Discussion - AI and Pair Programming (10 min)

### Transition

> "Now let's take a step back. You just experienced pure mob programming - humans only, no AI.
>
> But we all use AI tools now. Let's discuss how that changes things."

### Discussion Questions

Pick 2-3 of these based on time:

**1. "How do you currently use AI when coding?"**
- Copilot autocomplete?
- Chat for explanations?
- Generating boilerplate?

**2. "In a mob/pair, who 'talks' to the AI?"**
> "If the Driver has Copilot, and it suggests something - who decides if we accept it? The Navigator? The mob? Does the Driver just tab-complete without asking?"

Let them discuss. There's no right answer.

**3. "Does AI change the Navigator's role?"**
> "If the mob can ask ChatGPT for a solution, is the Navigator still needed? What's the Navigator's value when AI can answer questions faster?"

Expected themes:
- Navigator becomes "AI wrangler" / prompt engineer
- Navigator filters/validates AI suggestions
- Human judgment still needed for context

**4. "What can't AI do in a mob?"**
Expected themes:
- Understand our domain / business context
- Know our codebase conventions
- Make us LEARN (it gives answers, not understanding)
- Build team trust and shared ownership

**5. "Have you seen AI make pair programming better or worse?"**

### Capture Key Points

Write down interesting observations on the whiteboard. These might include:
- "AI is like a very fast but context-blind junior dev"
- "We need to be intentional about WHEN to use AI"
- "AI can make the Driver too passive - just accepting suggestions"
- "AI is great for the Mob to look things up quickly"

---

## Part 4: Retro (5 min)

### Quick Poll (reactions/hands)

> "Who found the Driver role hardest?"
> "Who found the Navigator role hardest?"
> "Who wants to try mobbing on real work?"

### Round Robin

Each person shares ONE word for how they're feeling about mobbing now.

### Takeaways

> "Three things to remember:
> 1. **Driver = keyboard, Navigator = brain** - trust the separation
> 2. **Talk to the Navigator** - not the Driver
> 3. **It gets easier** - first time is always awkward"

### Next Session Teaser

> "In Session 2, we'll use these mobbing skills to tackle a real technical challenge: building a thread-safe cache in .NET. Same format, harder problem!"

---

## Facilitator Notes

### Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| Driver is an experienced dev and keeps coding ahead | "I know it's hard! But let the Navigator catch up. Trust the process." |
| Navigator freezes up | "Ask the mob! What should we do next?" |
| Mob goes silent | "I haven't heard from [Name] - what do you think?" |
| Someone criticizes another's idea harshly | "Kindness please! How can we build on that idea?" |
| Rotation feels too fast | You can extend to 5 minutes, but don't go longer |
| Someone won't let go of keyboard | "Time to rotate! [Next person] you're driving." |

### Timing Adjustments

| If Behind By... | Adjust |
|-----------------|--------|
| 5 min | Shorten AI discussion to one question |
| 10 min | Skip AI discussion, go straight to retro |
| 15+ min | Something's wrong - check if people are stuck |

### For Remote Mobs

- Use a visual mob timer everyone can see
- Driver: Use large font, zoom in IDE
- Ask for thumbs up / reactions frequently
- Use breakout rooms if more than 8 people (split into 2 mobs)

---

## Appendix: FizzBuzz Test Progression

The tests are designed to guide TDD:

1. `Returns1_WhenGiven1` - simplest case
2. `Returns2_WhenGiven2` - still simple
3. `ReturnsFizz_WhenDivisibleBy3` - first real logic
4. `ReturnsBuzz_WhenDivisibleBy5` - second case
5. `ReturnsFizzBuzz_WhenDivisibleBy15` - combination
6. `Returns7_WhenGiven7` - edge case
7. `ReturnsCorrectSequence_1to15` - integration test

---

## Appendix: Role Cards (Print or Share)

### Driver Card
```
╔══════════════════════════════════╗
║          🚗 DRIVER               ║
╠══════════════════════════════════╣
║  You are a "smart keyboard"      ║
║                                  ║
║  ✓ Type what Navigator says      ║
║  ✓ Ask for clarification         ║
║  ✓ Trust the Navigator           ║
║                                  ║
║  ✗ Don't code ahead              ║
║  ✗ Don't make decisions          ║
║  ✗ Don't argue (just ask)        ║
╚══════════════════════════════════╝
```

### Navigator Card
```
╔══════════════════════════════════╗
║        🧭 NAVIGATOR              ║
╠══════════════════════════════════╣
║  You are the "voice of the mob"  ║
║                                  ║
║  ✓ Listen to mob suggestions     ║
║  ✓ Decide what to do next        ║
║  ✓ Give clear instructions       ║
║                                  ║
║  Instruction levels:             ║
║  1. Intent: "Check divisibility" ║
║  2. Location: "In FizzBuzz()"    ║
║  3. Syntax: "Type if (n % 3)"    ║
╚══════════════════════════════════╝
```

### Mobber Card
```
╔══════════════════════════════════╗
║          👥 MOBBER               ║
╠══════════════════════════════════╣
║  You are the "hive mind"         ║
║                                  ║
║  ✓ Think about the problem       ║
║  ✓ Suggest ideas to NAVIGATOR    ║
║  ✓ Ask questions                 ║
║  ✓ Look things up                ║
║                                  ║
║  ✗ Don't talk to Driver          ║
║  ✗ Don't stay silent!            ║
╚══════════════════════════════════╝
```
