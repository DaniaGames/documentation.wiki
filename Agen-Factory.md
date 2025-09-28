# Agent Factory System

The Agent Factory system is responsible for creating and spawning your AI agents in the game. Every AI implementation needs a corresponding factory to be selectable in the game's AI dropdown menu.

## What is an Agent Factory?

An Agent Factory is a class that inherits from `AgentFactory` and tells the system which AI types you want to spawn for your team. The factory system handles all the complex Unity instantiation logic, so you only need to specify the types of AI agents you want to use.

## Creating a Factory

### Using the Template (Recommended)

The easiest way to create a factory is using our template:

1. Right-click in your asset folder
2. Go to **Create → AIGame → Agent Factory**
3. Name your factory: `[YourAI]Factory` (e.g., `PacifistFactory`, `AggressiveFactory`)

### Manual Creation

If you prefer to create the factory manually, here's the basic structure:

```csharp
using System;
using AIGame.Core;

namespace YourNamespace
{
    [RegisterFactory("Your Factory Display Name")]
    public class YourFactory : AgentFactory
    {
        protected override System.Type[] GetAgentTypes()
        {
            return new System.Type[] { typeof(YourAIClass) };
        }
    }
}
```

## Key Components

### 1. RegisterFactory Attribute

```csharp
[RegisterFactory("Display Name")]
```

- **Purpose**: Registers your factory with the system and sets the display name
- **Display Name**: This is what appears in the game's AI selection dropdown
- **Requirements**: Must be unique across all factories

### 2. GetAgentTypes() Method

```csharp
protected override System.Type[] GetAgentTypes()
{
    return new System.Type[] { typeof(YourAIClass) };
}
```

- **Purpose**: Specifies which AI types to spawn
- **Return**: Array of `System.Type` objects representing your AI classes
- **Requirement**: All types must inherit from `BaseAI`

### 3. Namespace

```csharp
namespace YourNamespace
{
    // Your factory code
}
```

- **Best Practice**: Use the same namespace as your AI classes
- **Requirement**: Must be unique to avoid conflicts with other students' code

## Factory Patterns

### Single AI Type (Simple)

Most basic setup - spawn the same AI type for all team members:

```csharp
[RegisterFactory("Simple Bot")]
public class SimpleFactory : AgentFactory
{
    protected override System.Type[] GetAgentTypes()
    {
        return new System.Type[] { typeof(SimpleAI) };
    }
}
```

**Result**: All team members will be `SimpleAI` agents.

### Multiple AI Types (Hybrid Team)

Create diverse teams with different AI behaviors:

```csharp
[RegisterFactory("Hybrid Team")]
public class HybridFactory : AgentFactory
{
    protected override System.Type[] GetAgentTypes()
    {
        return new System.Type[] {
            typeof(AggressiveAI),
            typeof(DefensiveAI),
            typeof(SupportAI)
        };
    }
}
```

**Result**: Team will cycle through the types. For a 6-agent team: Aggressive, Defensive, Support, Aggressive, Defensive, Support.

### Specialized Roles

Create teams with specific role distributions:

```csharp
[RegisterFactory("Tactical Team")]
public class TacticalFactory : AgentFactory
{
    protected override System.Type[] GetAgentTypes()
    {
        return new System.Type[] {
            typeof(ScoutAI),      // Fast reconnaissance
            typeof(TankAI),       // High health defender
            typeof(SniperAI),     // Long-range attacker
            typeof(MedicAI),      // Support role
            typeof(AssaultAI)     // Balanced attacker
        };
    }
}
```

## How Team Spawning Works

The factory system automatically handles team size and agent distribution:

### Cycling Logic

- **Team Size = Types**: Perfect match, one of each type
- **Team Size > Types**: Cycles through types repeatedly
- **Team Size < Types**: Uses only the first N types

### Examples

| Team Size | Factory Returns | Actual Team |
|-----------|----------------|-------------|
| 5 | `[TypeA]` | TypeA, TypeA, TypeA, TypeA, TypeA |
| 5 | `[TypeA, TypeB]` | TypeA, TypeB, TypeA, TypeB, TypeA |
| 5 | `[TypeA, TypeB, TypeC]` | TypeA, TypeB, TypeC, TypeA, TypeB |
| 3 | `[TypeA, TypeB, TypeC, TypeD]` | TypeA, TypeB, TypeC |

## Best Practices

### 1. Naming Conventions

```csharp
// ✅ Good naming
public class PacifistFactory : AgentFactory     // Clear purpose
public class AggressiveFactory : AgentFactory   // Descriptive
public class TacticalFactory : AgentFactory     // Strategy-focused

// ❌ Avoid
public class Factory1 : AgentFactory            // Not descriptive
public class MyFactory : AgentFactory           // Too generic
```

### 2. Factory Display Names

```csharp
// ✅ Good display names
[RegisterFactory("Pacifist Wanderer")]
[RegisterFactory("Aggressive Swarm")]
[RegisterFactory("Tactical Formation")]

// ❌ Avoid
[RegisterFactory("Bot")]                        // Too generic
[RegisterFactory("AI1")]                        // Not descriptive
[RegisterFactory("StudentName's AI")]           // Use strategy, not name
```

### 3. Namespace Organization

```csharp
// ✅ Good namespace structure
namespace StudentName.Pacifist
{
    public class PacifistAI : BaseAI { }
    public class PacifistFactory : AgentFactory { }
}

namespace StudentName.Aggressive
{
    public class AggressiveAI : BaseAI { }
    public class AggressiveFactory : AgentFactory { }
}
```

### 4. Documentation

```csharp
/// <summary>
/// Factory for creating pacifist agents that focus on evasion and support.
/// This strategy prioritizes survival and flag capturing over combat.
/// </summary>
[RegisterFactory("Pacifist Strategy")]
public class PacifistFactory : AgentFactory
{
    /// <summary>
    /// Returns pacifist AI types optimized for non-combat objectives.
    /// </summary>
    protected override System.Type[] GetAgentTypes()
    {
        return new System.Type[] { typeof(PacifistAI) };
    }
}
```

## Common Issues and Solutions

### 1. Factory Not Appearing in Dropdown

**Problem**: Your factory doesn't show up in the game's AI selection menu.

**Solutions**:
- Ensure `[RegisterFactory]` attribute is present
- Check that the factory inherits from `AgentFactory`
- Verify there are no compilation errors
- Make sure the factory is in the correct assembly

### 2. Type Errors

**Problem**: `GetAgentTypes()` returns invalid types.

**Solutions**:
```csharp
// ✅ Correct - AI class inherits from BaseAI
return new System.Type[] { typeof(MyAI) };

// ❌ Incorrect - MonoBehaviour doesn't inherit from BaseAI
return new System.Type[] { typeof(MonoBehaviour) };

// ❌ Incorrect - null type
return new System.Type[] { null };
```

### 3. Namespace Conflicts

**Problem**: Multiple factories with the same name.

**Solution**: Use unique, descriptive namespaces:
```csharp
namespace StudentA.Strategy { /* ... */ }
namespace StudentB.Strategy { /* ... */ }
```

## Advanced Patterns

### Conditional Agent Selection

```csharp
protected override System.Type[] GetAgentTypes()
{
    // Different strategies based on conditions
    if (GameManager.Instance.AgentsPerTeam <= 3)
    {
        // Small team strategy
        return new System.Type[] { typeof(VersatileAI) };
    }
    else
    {
        // Large team strategy
        return new System.Type[] {
            typeof(TankAI),
            typeof(ScoutAI),
            typeof(AttackerAI)
        };
    }
}
```

### Strategy-Based Selection

```csharp
public enum Strategy { Aggressive, Defensive, Balanced }
public Strategy currentStrategy = Strategy.Balanced;

protected override System.Type[] GetAgentTypes()
{
    switch (currentStrategy)
    {
        case Strategy.Aggressive:
            return new System.Type[] { typeof(AggressiveAI) };
        case Strategy.Defensive:
            return new System.Type[] { typeof(DefensiveAI) };
        default:
            return new System.Type[] {
                typeof(AggressiveAI),
                typeof(DefensiveAI)
            };
    }
}
```

## Testing Your Factory

1. **Compile Check**: Ensure no compilation errors
2. **Dropdown Test**: Check factory appears in AI selection menu
3. **Spawn Test**: Verify agents spawn correctly with expected types
4. **Team Size Test**: Test with different team sizes (1, 3, 5, 10)
5. **Multiple Types Test**: If using multiple types, verify cycling works correctly

## Next Steps

After creating your factory:

1. **Test in-game**: Select your factory and spawn agents
2. **Observe behavior**: Watch how your agents perform
3. **Iterate**: Adjust AI types and factory logic as needed
4. **Document**: Add clear comments explaining your strategy

For more information about implementing the AI agents themselves, see the [Creating AI Guide](CreatingAI.md).