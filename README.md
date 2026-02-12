# Mob Programming Introduction Workshop 👥

A hands-on workshop to learn mob programming fundamentals using FizzBuzz as the exercise.

## Quick Start

```bash
# Navigate to this workshop
cd MobProgramming
dotnet restore
dotnet build

# Run all tests (they will fail - that's the point!)
dotnet test

# Run FizzBuzz tests
dotnet test --filter "FizzBuzz"
```

## Workshop Format

**Duration:** 60 minutes  
**Style:** Online mob programming with role cards  
**Group Size:** 3-8 people (minimum 3 for driver/navigator/mob)  
**Rotation:** Every 4 minutes (timed)

## The Core Rules

> **Kindness, Consideration, and Respect at all times.**
>
> **The Driver only types what the Navigator tells them.**
> - Driver: Hands on keyboard, brain off
> - Navigator: Translates mob ideas into instructions for driver
> - Mob: Think, suggest, discuss - but speak TO the navigator
>
> **Trust the process.** It feels weird at first. That's normal.

## The Challenge: FizzBuzz

Given a number:
- If divisible by 3 → return "Fizz"
- If divisible by 5 → return "Buzz"
- If divisible by both → return "FizzBuzz"
- Otherwise → return the number as a string

## File Structure

```
MobProgramming/
├── src/MobProgramming/
│   ├── IFizzBuzz.cs     # The interface
│   └── FizzBuzz.cs      # YOUR CODE GOES HERE
│
└── test/MobProgramming.Tests/
    └── FizzBuzzTests.cs  # TDD - work through these one at a time
```

## Test Progression

Work through the tests in order using TDD (Red → Green → Refactor):

1. `Returns1_WhenGiven1` - simplest case
2. `Returns2_WhenGiven2` - still simple
3. `ReturnsFizz_WhenDivisibleBy3` - first real logic
4. `ReturnsBuzz_WhenDivisibleBy5` - second case
5. `ReturnsFizzBuzz_WhenDivisibleBy15` - combination
6. `Returns7_WhenGiven7` - edge case
7. `ReturnsCorrectSequence_1to15` - integration test

## The Roles

### 🚗 Driver
- Type exactly what the Navigator tells you
- Ask clarifying questions if instructions are unclear
- Trust the Navigator - don't code ahead

### 🧭 Navigator
- Listen to mob suggestions and decide what to do next
- Give clear, specific instructions to the Driver
- Start with high-level intent, go lower only if needed

### 👥 Mobber
- Think about the problem
- Suggest ideas TO THE NAVIGATOR (not the driver!)
- Research/look things up
- Support the team

## Commands Cheat Sheet

```bash
# Run all FizzBuzz tests
dotnet test --filter "FizzBuzz"

# Run with verbose output
dotnet test --logger "console;verbosity=detailed"

# Run single test
dotnet test --filter "FullyQualifiedName~Convert_Returns1"
```

## Facilitator Guide

See [MobProgramming-IntroSession.md](src/MobProgramming/MobProgramming-IntroSession.md) for the full facilitator guide.
