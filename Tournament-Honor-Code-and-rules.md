# AI Game Framework - Student Honor Code

## Purpose

Compete fairly, learn genuinely, and grow your programming skills through honest effort.

## Core Principles

**Fair Play** - Win through clever strategy and good code, not exploits
**Honest Learning** - Write your own AI, don't copy from others
**Respect** - Your classmates deserve a fair competition too

## What You CAN Do ✅

- Use any `public` or `protected` method provided by BaseAI
- Allocate up to 20 stat points in `ConfigureStats()`
- Use snapshot methods: `GetVisibleEnemiesSnapshot()`, `GetVisibleAlliesSnapshot()`, etc.
- Cache snapshot data from the current frame
- Use standard C# collections, state machines, behavior trees, and AI patterns
- Discuss strategies with classmates (without sharing code)
- Use approved singleton methods (e.g., `CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this)`)
- Read documentation and learn from examples

## What You CANNOT Do ❌

### Framework Cheating
- Modify BaseAI, Agent, or core framework classes
- Use reflection to access `private` or `internal` members
- Bypass stat limits or security checks
- Use `GameObject.Find()`, `FindObjectOfType()`, or `GetComponent()` on objects you don't own
- Access `visibleEnemies`, `visibleAllies`, or other internal collections directly
- Modify scene objects, NavMesh, or game environment
- Override Unity lifecycle methods: `Update()`, `FixedUpdate()`, `LateUpdate()`, `Start()`, `Awake()`, `OnEnable()`, `OnDisable()`, `OnTriggerEnter()`, `OnTriggerExit()`, `OnCollisionEnter()`

### Code Cheating
- Copy complete AI implementations from other students
- Submit code you didn't write or don't understand
- Use AI generators to write your entire solution
- Share working code before the deadline
- Hard-code counters to specific opponent AIs

### Stat Cheating
- Allocate more than 20 stat points
- Modify stats after `ConfigureStats()` completes

## Consequences

**Any violation = Immediate tournament disqualification.**

Your AI will be removed from competition and you forfeit all matches. Additional academic integrity consequences may apply.

## When You're Not Sure

**Ask yourself:** "Does this feel like cheating?"
**If yes:** Don't do it. Ask your instructor instead.

**If you found a bug or exploit:** Report it to your instructor, don't use it.

---

## Tournament Rules

### Match Format
- **Time Limit**: 10 minutes
- **Victory**: First team to 100% resources
- **Teams**: Red Team (Fox 🦊) vs Blue Team (Rabbit 🐇)

### Timeline
- **0:00-0:30**: Lockout period (Control Point locked, flags not spawned)
- **0:30**: Control Point unlocks, flags spawn - game begins!

### Resource Gain
- **Control Point**: 120 seconds of control = 100% resources
- **Capture the Flag**: +10% per flag capture

### Victory & Tiebreakers
1. First to 100% resources wins
2. If time expires, tiebreaker order:
   - Higher resource %
   - Most flag captures
   - Most knockouts
   - Sudden Death (next knockout wins)

### Combat
- **Respawn**: 10 seconds
- **Power-ups**: 50/50 speed buff/debuff
- **Overtime**: Activates if Control Point contested in final 5 seconds

---

## Pledge

By submitting your AI, you agree:

1. ✅ I wrote this code myself
2. ✅ I followed all stat and framework rules
3. ✅ I understand the honor code and tournament rules
4. ✅ I competed fairly and honestly

**Compete fairly. Learn genuinely. Win honorably.**
