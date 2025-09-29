# 🛠️ AI Game - Patch Notes

Welcome to the AI Game development changelog! This page tracks all the improvements, bug fixes, and new features added to the AI Game framework.

---

## 📅 Latest Update - Version 1.0.25

*Released: September 29, 2024*

## 🆕 **New Features & Enhancements**

### 🎯 **Enhanced Combat System**

#### **New Method: `ThrowBallInDirection()`**
We've added a powerful new combat method that enables advanced tactical gameplay!

```csharp
/// <summary>
/// Throws a ball in the specified direction at maximum projectile range.
/// Useful for area denial, suppression, or throwing toward suspected enemy positions.
/// </summary>
/// <param name="direction">Direction to throw (normalized automatically)</param>
/// <returns>True if throw initiated successfully</returns>
public bool ThrowBallInDirection(Vector3 direction)
```

**🔥 Tactical Applications:**
- **Area Denial**: Control strategic chokepoints
- **Suppression Fire**: Pin enemies while allies advance
- **Predictive Combat**: Attack where enemies will be, not where they are
- **Last Known Position**: Target enemy's last seen location
- **Coordinated Attacks**: Execute team-based firing patterns

**📖 Documentation**: Full usage examples and advanced patterns available in the [BaseAI Wiki](https://github.com/DaniaGames/documentation/wiki/BaseAI)

---

## ⚖️ **Balance Changes**

### 📊 **Default Stats Overhaul**

We've significantly improved the default capabilities of AI agents to create more engaging gameplay from the start:

| Stat Type | Previous Default | New Default | Change | Impact |
|-----------|------------------|-------------|---------|---------|
| **Vision Range** | 1 meter | **10 meters** | +900% 🔺 | Agents can now see threats and objectives at reasonable distances |
| **Projectile Range** | 1 meter | **10 meters** | +900% 🔺 | Combat is now viable at tactical ranges |

**🎯 Why These Changes:**
- **Better Gameplay Experience**: Agents are no longer blind and defenseless by default
- **Competitive Balance**: All AIs start with viable combat and perception abilities


**📚 Documentation Update**: Complete default stats information has been added to the [BaseAI Wiki page](https://github.com/DaniaGames/documentation/wiki/BaseAI)

---

## 📚 **Documentation Updates**

### **Expanded Wiki Content**
- ✅ **BaseAI Reference**: Complete API documentation with usage examples
- ✅ **Combat Patterns**: Advanced tactical examples for `ThrowBallInDirection()`
- ✅ **Quick Reference**: Updated with new method signatures

