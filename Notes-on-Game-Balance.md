As part of our project, we developed a variant of the Classic Pong game called Crazy Pong. On this variant, players can use different characters to modify the game (ball speed, paddle size, visual changes, interfering with the opponents' controls or the ball's trajectory, etc) . This page details the core philosophy behind our game's balance, focusing on how character-specific attacks are designed to be fair, competitive, and fun.

## The Core Mechanism: Duration & Cooldown

At the heart of Transcendence's balance system are two key properties for every attack:

1.  **`duration`**: This determines how long an attack's effect lasts, measured in seconds. For an attack like Mario's "Super Shroom," this is the number of seconds the paddle remains enlarged. For attacks without a lasting effect, like Link's "Gale Boomerang," the duration is zero.

2.  **`cooldown`**: This is the "recharge time" for an attack, measured in milliseconds. After an attack is used, the player must wait for the cooldown period to end before they can use it again.

> Our design philosophy is that **no single attack should be strictly better than another in all situations.** A powerful effect with a long `duration` must be offset by a long `cooldown`. Conversely, an attack with a shorter `cooldown` will typically have a less impactful or shorter-lasting effect. This trade-off is the foundation of our balance.

## Implementation: The `Attack` Constructor

All of this balancing logic is centralized and managed within the `Attack` class constructor. This approach allows us to see and tweak all balance values in a single, organized location.

When a game starts and each player's `Attack` object is initialized, the constructor sets everything up. The key to this system is the `attackMap`.

### The `attackMap`

The `attackMap` is a data structure within the constructor that acts as a central database for every attack's properties. It maps an attack's name to its `handler` function, `duration`, and `cooldown`.

Here's a snippet from the code:

```typescript
this.attackMap = {
  'Super Shroom': {
    handler: async () => this.superShroom(),
    duration: 5,   // 5 second effect
    cooldown: 6000,  // 6 second cooldown
  },
  'Spin Dash': {
    handler: async () => this.spinDash(),
    duration: 3,   // 3 second effect
    cooldown: 8000,  // 8 second cooldown
  },
  'Gale Boomerang': {
    handler: async () => this.galeBoomerang(),
    duration: 0,   // Instant effect
    cooldown: 14000, // 14 second cooldown (very long!)
  },
  'The Amazing Mirror': {
    handler: async () => this.theAmazingMirror(),
    duration: 4,   // 4 second effect
    cooldown: 10000, // 10 second cooldown
  },
  // ... and so on for all other attacks
};
```

When the constructor runs, it uses the character's `attackName` to look up these values and assign them to the instance. This elegant system ensures that every attack's timing is set precisely as designed from the very start of the match.

```typescript
// This line gets the character's specific attack properties
const attackData = this.attackMap[attackName as attackIdentifier];

// And these lines assign them
this.activeAttack = attackData.handler;
this.attackDuration = attackData.duration;
this.attackCooldown = attackData.cooldown;
```

## A Special Case Study: Kirby's "The Amazing Mirror"

Kirby's attack is a perfect example of our balancing philosophy in action. "The Amazing Mirror" copies the **effect** of the opponent's attack, but it **does not** copy its `duration` or `cooldown`. Instead, Kirby's attack always has its own fixed properties:

*   **Duration:** 4 seconds
*   **Cooldown:** 10,000 milliseconds (10 seconds)

The code achieves this by setting the `activeAttack` based on the *enemy's* attack, but setting the `attackCooldown` and `attackDuration` based on Kirby's *own* attack ("The Amazing Mirror").

```typescript
// If the character is Kirby...
if (attackName === 'The Amazing Mirror') {
    // The ATTACK EFFECT is copied from the enemy
    this.activeAttack = this.attackMap[enemyAttackName as attackIdentifier].handler;
}

// But the COOLDOWN and DURATION are ALWAYS taken from the character's own attack.
// For Kirby, this means the values from 'The Amazing Mirror' are used.
this.attackDuration = this.attackMap[attackName as attackIdentifier].duration;
this.attackCooldown = this.attackMap[attackName as attackIdentifier].cooldown;
```

### The Balancing Trade-Off

This design makes Kirby a uniquely strategic character. His effectiveness changes dynamically based on his opponent, creating fascinating trade-offs:

#### Kirby is Faster than "Good" Attacks

When Kirby faces an opponent with a powerful ability that has a very long cooldown, he can use that ability *more frequently* than his opponent.

*   **Example:** Kirby vs. Link ("Gale Boomerang")
    *   Link's Cooldown: **14 seconds**
    *   Kirby's Cooldown for copied Boomerang: **10 seconds**
    *   **Result:** Kirby gains a significant advantage by using a top-tier attack 4 seconds faster than its original owner.

#### Kirby is Slower than "Bad" Attacks

Conversely, when Kirby faces an opponent with a weaker, spammable ability, his fixed 10-second cooldown acts as a limiter, preventing him from abusing it.

*   **Example:** Kirby vs. Mario ("Super Shroom")
    *   Mario's Cooldown: **6 seconds**
    *   Kirby's Cooldown for copied Shroom: **10 seconds**
    *   **Result:** Kirby can still use the paddle-enlarging effect, but he can't do it nearly as often as Mario. The attack is less effective in Kirby's hands, which perfectly balances the fact that he has the flexibility to copy any ability in the game.

This makes "The Amazing Mirror" a perfectly balanced attack. It's not inherently overpowered or underpowered; its value is entirely dependent on the context of the matchup, rewarding players who can strategically leverage its unique timing.