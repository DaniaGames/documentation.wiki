# AI Game Framework - Student Honor Code

## Purpose

This honor code exists to ensure fair competition, encourage genuine learning, and maintain the educational integrity of the AI Game Development Framework. By using this framework, you agree to compete fairly and grow your programming skills through honest effort.

## Core Principles

### 1. **Fair Play**
- Compete using only the skills and knowledge you've genuinely learned
- Respect the framework's intended limitations and boundaries
- Win through clever strategy and good code, not through exploits

### 2. **Honest Learning**
- Write your own AI code - don't copy solutions from others
- Collaborate on concepts and understanding, but implement independently
- Ask for help when stuck, but don't ask for complete solutions

## Prohibited Actions

### Stat System Violations
❌ **DO NOT:**
- Allocate more than 20 stat points total
- Modify stats after `ConfigureStats()` completes
- Use reflection or other methods to bypass stat validation
- Attempt to access or modify `statsConfigured`, `allocatedPoints`, or other internal stat variables

✅ **DO:**
- Allocate exactly 20 points (or fewer) during `ConfigureStats()`
- Experiment with different stat distributions to find optimal builds
- Accept the trade-offs that come with stat allocation choices

### Framework Exploitation
❌ **DO NOT:**
- Access `internal` or `private` members using reflection
- Modify the BaseAI, Agent, or any core framework classes
- Disable or bypass security checks in the framework
- Create infinite loops or intentionally crash the game
- Access Unity components not exposed through the BaseAI API
- Use `GameObject.Find()`, `FindObjectOfType()`, or similar Unity search methods to access game objects
- Use `GetComponent()` on objects you don't own to access their internal state
- Manipulate other agents' state or behavior directly
- Modify scene objects, NavMesh, or game environment
- Access singletons (GameManager, ControlPoint, CaptureTheFlag) except through approved methods

✅ **DO:**
- Use only the `protected` and `public` methods provided by BaseAI
- Access game systems only through the approved API (e.g., `CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this)`)
- Work within the framework's intended design
- Report bugs or exploits you discover

### Perception System Violations
❌ **DO NOT:**
- Cache references to live Agent objects or Unity components
- Access information about agents outside your vision range without using proper methods
- Store or use stale perception data beyond reasonable timeframes
- Access the vision sets (`visibleEnemies`, `visibleAllies`) directly

✅ **DO:**
- Use only the snapshot methods: `GetVisibleEnemiesSnapshot()`, `GetVisibleAlliesSnapshot()`, etc.
- Check frame freshness when using cached snapshots
- Use `RefreshTarget()` to keep target data current
- Trust the perception system's immutable snapshots

### Code Integrity
❌ **DO NOT:**
- Submit code you didn't write or understand
- Use AI code generators to write your entire solution

✅ **DO:**
- Write your own implementation from scratch
- Learn from example patterns and adapt them in your own way
- Use AI assistants to explain concepts, not to write your code for you
- Discuss strategies and approaches with classmates without sharing code
- Share code after deadlines to help others learn (if instructor permits)



## Spirit of Fair Competition

Beyond the specific rules, compete in the **spirit** of learning and fair play:

- **Be Creative**: Find novel strategies within the rules
- **Be Strategic**: Outsmart opponents with clever tactics, not exploits
- **Be Sportsmanlike**: Accept losses gracefully and victories humbly
- **Be Curious**: Experiment, fail, learn, and improve
- **Be Honest**: When in doubt about whether something is fair, ask your instructor

## What Happens If You Violate the Honor Code?

**Immediate Consequence: Tournament Disqualification**

Any student found violating the honor code will be **immediately disqualified from the tournament**. Your AI will be removed from competition and you will forfeit all matches.

Remember: The skills you develop through honest effort will serve you far better than any short-term advantage from cheating. Winning through dishonest means results in immediate disqualification and potential academic consequences.

## "Gray Areas" - When to Ask

If you're unsure whether something is allowed:

### Ask Your Instructor If:
- You found a potential bug that could give you an advantage
- You want to use an advanced C# technique you're not sure is "legal"
- You're collaborating with classmates and unsure where the line is
- You want to use external libraries or resources
- Something seems too easy or "too good to be true"

### Probably Fine:
- Caching snapshot data from the current frame
- Using standard C# collections and data structures
- Implementing state machines, behavior trees, or other AI patterns
- Mathematical calculations for targeting, pathfinding, etc.
- Reading the wiki documentation and learning from provided examples

### Probably NOT Fine:
- Using reflection to access private/internal framework members
- Modifying DLLs or framework assemblies
- Finding ways to exceed the 20 stat point limit
- Directly accessing Unity components not provided by BaseAI
- "Clever tricks" that feel like cheating (they probably are)


**Cheating defeats the entire purpose.** The skills you build through honest effort are what matter, not winning a single tournament.

## Tournament Rules

### Match Format
- **Total Time Limit**: 10 minutes per match
- **Victory Condition**: First team to reach 100% resources wins
- **Teams**: Red Team (Fox 🦊) vs Blue Team (Rabbit 🐇)

### Game Start Sequence
- **0:00 - 0:30**: Initial 30-second lockout period
  - Control Point is locked and cannot be captured
  - Flags have not spawned yet
  - Use this time to position your team strategically
- **0:30**: Control Point unlocks and flags spawn
  - Competition officially begins

### Resource Gain Methods

#### Control Point (Primary)
- Hold the central Control Point for steady resource accumulation
- **Rate**: 120 seconds of uncontested control = 100% resources
- Must maintain presence to prevent enemy capture
- Resources accumulate only when your team controls the point

#### Capture the Flag (Bonus)
- **Instant Reward**: +10% resources per flag capture
- Flags spawn at 0:30 into the match
- Must carry enemy flag to your base to capture
- Dropped flags can be returned by defenders or picked up by attackers
- 3 possible flag spawn locations per team (randomly selected each spawn)

### Victory Conditions & Tiebreakers

**Primary Victory**: First team to 100% resources wins immediately

**If time expires (10:00) with no winner**, tiebreaker priority is:
1. **Control Point %**: Team with higher resource percentage wins
2. **Flag Captures**: Most flags captured
3. **Knockouts**: Most enemy eliminations
4. **Sudden Death**: Next knockout wins instantly

### Overtime Mechanics
- If Control Point is contested in the final 5 seconds, overtime activates
- Match continues until point is no longer contested
- Clock stops during overtime

### Combat Rules
- **Respawn Time**: 10 seconds after knockout
- **Dodgeball Combat**: Armed balls can hit multiple players
- **Power-ups**: 50/50 chance of speed buff (+100% speed, 12s) or debuff (-50% speed, 12s)
- **Emotes**: Make you vulnerable (cannot move/dodge/attack while emoting)

### Match Integrity
- No modifications to AI code between tournament rounds (unless specifically allowed)
- All AIs must follow stat allocation rules (20 points maximum)
- AIs must use only the provided BaseAI API
- Any exploit or honor code violation may result in disqualification

