# 🛠️ AI Game - Patch Notes v1.3.0

*Released: February 20, 2025*

---

## 🆕 **New Features & Major Enhancements**

### ⚔️ **Enhanced Combat System - Custom Launch Angles**

#### **Updated: `ThrowBallInDirection()` with Angle Control**
We've significantly enhanced the directional throwing system with customizable launch angles!

```csharp
/// <summary>
/// Throws a ball in the specified direction with custom launch angle.
/// </summary>
/// <param name="direction">Direction to throw (Y component ignored)</param>
/// <param name="launchAngleDegrees">Launch angle in degrees (default 45°, range 1-89°)</param>
/// <returns>True if throw initiated successfully</returns>
public bool ThrowBallInDirection(Vector3 direction, float launchAngleDegrees = 45f)
```

**🎯 Key Features:**
- **Customizable Arc**: Control trajectory with angles from 1° to 89°
- **Tactical Flexibility**: Choose between low-angle direct fire or high-arc lobbed shots
- **Auto-Facing**: Agent automatically faces the throw direction
- **Horizontal Targeting**: Y component automatically ignored for consistent throws

**📐 Angle Impact:**
- **Low Angles (15-30°)**: Fast, direct shots for precision attacks
- **Medium Angles (35-50°)**: Balanced arc for general combat
- **High Angles (55-75°)**: Lobbed shots over obstacles or for area denial

**💡 Tactical Applications:**
```csharp
// Direct fire at low angle
ThrowBallInDirection(enemyDirection, 20f);

// Arc shot over cover
ThrowBallInDirection(enemyDirection, 60f);

// Suppress area with medium arc
ThrowBallInDirection(chokePointDirection, 45f);
```

---

### 🔔 **New Event: `VisibleEnemyDeath`**

AI agents can now react when they witness an enemy's elimination!

```csharp
/// <summary>
/// Raised when a visible enemy dies.
/// </summary>
protected event Action VisibleEnemyDeath;
```

**🎮 Usage Example:**
```csharp
protected override void StartAI()
{
    VisibleEnemyDeath += OnEnemyEliminated;
}

private void OnEnemyEliminated()
{
    Debug.Log("Enemy down!");
    // React to enemy death
}
```

**🔥 Tactical Applications:**
- **Psychological Warfare**: Taunt after successful eliminations
- **Morale Boost**: Become more aggressive after witnessing victories
- **Team Coordination**: Signal teammates when threats are eliminated
- **Strategic Repositioning**: React to changing battlefield conditions

**Pairs With:** Existing `VisibleFriendlyDeath` event for comprehensive team awareness

---

### 🚫 **NavMesh Security Overhaul**

The NavMeshAgent is now fully encapsulated to prevent exploitation and improve code safety!

#### **🔒 What Changed:**
- **NavMeshAgent** is now **private** (previously public/internal)
- All access through **secure helper methods**
- Students can no longer directly manipulate movement internals

#### **✅ New Helper Methods:**

```csharp
// Navigation State Checks
bool IsNavMeshAgentEnabled()        // Check if NavMeshAgent is enabled
bool IsOnNavMesh()                  // Check if on NavMesh surface
bool IsStopped()                    // Check if movement is stopped

// Path Information
float GetRemainingDistance()        // Distance to destination (meters)
bool IsPathPending()                // Is path being calculated?
bool HasPath()                      // Does agent have valid path?

// Movement Control
void SetStopped(bool stopped)       // Set stopped state
```

#### **📝 Migration Example:**

**Old (Insecure):**
```csharp
// ❌ Direct access - could be exploited
if (!NavMeshAgent.pathPending && NavMeshAgent.remainingDistance < 0.5f)
{
    // Arrived at destination
}

NavMeshAgent.isStopped = true;  // Direct manipulation
```

**New (Secure):**
```csharp
// ✅ Safe helper methods
if (!IsPathPending() && GetRemainingDistance() < 0.5f)
{
    // Arrived at destination
}

SetStopped(true);  // Controlled access
```

**🎯 Benefits:**
- **Security**: Prevents unauthorized movement manipulation
- **Safety**: No direct access to Unity's NavMeshAgent internals
- **Clarity**: Clean, self-documenting API
- **Future-Proof**: Easy to extend functionality without breaking changes

---

### 🎭 **NEW: Emote System**

Express yourself on the battlefield! Agents can now perform animated emotes for taunting, celebrating, or adding personality to your AI.

#### **Available Emotes:**

```csharp
public enum Emote { Taunt, Spin, ChickenDance, Spank }
```

#### **Performing Emotes:**

```csharp
/// <summary>
/// Triggers an emote animation that overrides all other actions.
/// </summary>
protected void PerformEmote(Emote emote)
```

**Example:**
```csharp
// Taunt after eliminating an enemy
VisibleEnemyDeath += () => PerformEmote(Emote.Taunt);

// Celebrate capturing the flag
if (MyFlagCarrier.HasFlag)
{
    PerformEmote(Emote.ChickenDance);
}
```

#### **Emote Complete Event:**

```csharp
/// <summary>
/// Raised when an emote animation completes.
/// </summary>
protected event Action EmoteComplete;
```

**Example:**
```csharp
protected override void StartAI()
{
    EmoteComplete += () => Debug.Log("Emote finished!");
}
```

#### **State Check:**

```csharp
bool IsEmoting  // True if currently performing an emote
```

#### **⚠️ Important:**
- You **cannot move, dodge, or attack** while emoting
- Emotes make you **completely vulnerable**
- Emotes properly cancel on death and respawn

---

## 📚 **Documentation Updates**

### Updated Files:
- ✅ **BaseAI.md**
  - Added `VisibleEnemyDeath` event documentation
  - Updated NavMesh Helper Methods section
  - Replaced all NavMeshAgent examples with new API
  - Added complete event setup examples

- ✅ **Complete-Quick-Reference.md**
  - Added NavMesh Helper Methods quick reference
  - Updated all code examples to use new methods
  - Added `VisibleEnemyDeath` to Combat Events section
  - Updated Common Gotchas with new syntax