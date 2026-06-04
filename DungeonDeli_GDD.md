# Game Design Document: Dungeon Deli (Working Title: Bistro Blade)

## 1. Executive Summary

*   **Genre**: Action Roguelite + Cozy Shop Management (inspired by *Moonlighter*, *Dave the Diver*, and *Recettear*).
*   **Platform**: PC / Console (designed for Controller/Keyboard+Mouse).
*   **Visual Style**: Stylized, high-vibrancy Low-Poly 3D with "juicy" squash-and-stretch animations, glowing particle effects, and dynamic kitchen lighting.
*   **Core Pillars**:
    1.  **Snappy, Kinetic Combat**: A fluid, responsive combat feel where hitting food-monsters feels impactful (hitstop, screen shake, trail renderers).
    2.  **The Contrast Loop**: The satisfying rhythm of transitioning from high-intensity dungeon crawling to a cozy, relaxing cafe management phase.
    3.  **Data-Driven Customization**: A modular system of weapons, ingredients, recipes, and upgrades that can be easily scaled using simple configurations.

---

## 2. The Core Game Loop

```
[ Dungeon Phase: The Hunt ]  -->  Gather Ingredients, Mob Drops, Gold
            ^                                     |
            | (Upgrades unlock new areas)         v
[ Progression Phase: Upgrade ]  <--  [ Tavern Phase: Cook & Serve ]
Spend Gold on Weapons & Bistro       Craft Dishes & Satisfy Customers
```

1.  **Dungeon Phase (The Hunt - 3-5 mins)**:
    *   The player enters a procedurally-assembled dungeon.
    *   Defeats organic "food monsters" (e.g., Tomato Slimes, Boar-colis, Angry Peppercorns).
    *   Slices them up to collect high-quality ingredients and materials.
    *   *Risk/Reward*: Die in the dungeon, and you lose half the ingredients gathered on that run. Escape via the portal or beat the floor boss to keep 100%.
2.  **Tavern Phase (The Prep & Sale - 3-5 mins)**:
    *   Return to the tavern. Stock shelves or cook dishes at the stove.
    *   Open the doors! Customers enter, sit at tables, and order food.
    *   The player rushes to cook and serve their requests, or hires automated helpers (e.g., a tiny clean-up slime).
    *   Collect Tips and Gold based on cooking quality and speed.
3.  **Upgrade Phase (The Growth)**:
    *   Spend Gold to upgrade kitchen appliances (faster cooking, automated stove).
    *   Expand the dining room to accommodate more customers.
    *   Forge/Upgrade culinary weapons (e.g., the *Searing Cleaver*, the *Wok Shield*, or the *Garlic Bow*).
    *   Purchase upgrades for player stats (Health, Speed, Attack Power) to delve deeper into harder dungeon biomes (e.g., *Sizzling Steppes*, *Frozen Freezer*).

---

## 3. Detailed Gameplay Mechanics

### 3.1 Combat & Player Controller
The combat must feel incredibly responsive. It relies on a state machine preventing animation-canceling only on specific commitment frames.
*   **Movement**: Free-directional 3D movement.
*   **Dodge Roll**: A quick dash with 0.25s of invulnerability frames (i-frames). Leaves a cloud of flour/dust particles.
*   **Basic Attack Combo**: A three-hit slash sequence using a massive chef's knife or cleaver.
    *   *Hit 1*: Left-to-right slash (wide arc, low damage).
    *   *Hit 2*: Right-to-left slice (tighter arc, medium damage).
    *   *Hit 3*: Overhead slam/chop (high impact, knocks back, spawns a dust shockwave).
*   **Charge Attack**: Holding attack charges a spinning whisk-slash that hits enemies in a $360^{\circ}$ circle.
*   **"Spicy" Ability (Ultimate)**: A cooldown-based ability. E.g., *Chili Burst* (sprints forward leaving a trail of fire that burns enemies) or *Garlic Ward* (creates a protective circle pushing enemies away).

### 3.2 Food Monsters (AI & Types)
To make coding easy, all enemies share a common Base AI class with different parameter sheets.
*   **Tomato Slime (Melee Jumper)**:
    *   *Behavior*: Bounces around randomly. When the player is in range, squashes down (telegraph) and leaps at the player, leaving a splat of marinara sauce that slows movement.
    *   *Drops*: Marinara Paste, Juicy Tomato Core.
*   **Boar-coli (Charging Tank)**:
    *   *Behavior*: Rears back, scratches the ground, flashes red (telegraph), then charges in a straight line. If it hits a wall, it gets stunned for 2 seconds.
    *   *Drops*: Crunchy Florets, Boar Pork-chop.
*   **Vampire Garlic (Ranged Hoverer)**:
    *   *Behavior*: Hovers at a distance. Shoots smelly garlic cloves (projectiles) at the player.
    *   *Drops*: Garlic Bulb, Spicy Essence.

### 3.3 The Tavern & Cooking Mechanics
*   **Inventory Storage**: A storage chest acts as a buffer between dungeon runs and cooking.
*   **The Cooking Station**:
    *   Interact with the stove to open the cooking UI.
    *   Select a recipe. If ingredients are met, start a mini-game: a simple rhythm slider (press space bar when the needle is in the green zone).
    *   *Result*: "Perfect Cook" increases healing value / selling price by 20%. "Overcooked" decreases value.
*   **The Dining Room**:
    *   Has tables, chairs, and a checkout counter.
    *   Customers enter, walk to an empty table, sit, and display a thought bubble with their desired dish.
    *   Player delivers the dish. Customer eats (displays a chewing animation with hearts floating up), stands up, leaves tips/gold on the table, and exits.

---

## 4. Visuals, 3D Animations, & Juice Guide

To achieve outstanding visuals without needingAAA budgets, use a **highly stylized, rich, saturated color palette** with stylized shading (Toon Shading) and expressive 3D animations.

### 4.1 Key Visual Guidelines
*   **Toon/Cel Shading**: Add a subtle black outline to 3D meshes and use flat/stepped gradients for shadows. This makes everything look clean and readable.
*   **Squash & Stretch (Mesh Deform)**: Scale the Y-axis down and X/Z-axes up when landing a jump or getting hit, then snap back. This gives organic objects a cartoony, elastic feel.
*   **Emissive Materials**: Cooking fires, glowing magic spices, and portal gateways should use highly emissive textures with a Bloom post-processing effect to look magical.

### 4.2 Essential Animation State Machines
Every character (Player, Enemies, NPCs) uses an **Animation Controller** with transitions tied to velocity, state triggers, and health.

1.  **Player States**:
    *   `Locomotion`: Blends between *Idle* -> *Walk* -> *Run* based on input magnitude.
    *   `Combat Combo`: Triggers states `Slash_1`, `Slash_2`, `Slash_3`. Transitions are fed by custom input windows (Combos).
    *   `Dodge`: A fast, rolling rotation animation.
    *   `Hit`: A brief recoil animation where the mesh flashes white.
    *   `Interact`: The player holds up a plate or stirs a pot.

2.  **Juice & VFX Polish (The "Fun" Factor)**:
    *   **Hitstop (Frame Freeze)**: When a player's attack connects with an enemy, freeze the game engine scale to `0.05` for $0.05$ seconds ($3$ frames). This creates massive, tactile impact.
    *   **Screen Shake**: Trigger a rapid camera offset perturbation proportional to damage dealt.
    *   **Slicing Trails**: Attach a ribbon particle renderer to the edge of the weapon mesh. When attacking, it draws a glowing semi-transparent arc trailing the blade.
    *   **Juice Splatters**: Slaying a Tomato Slime should explode it into bouncing red paint-like particle splats that paint the dungeon floor temporarily.

---

## 5. Technical Architecture & Codable Blueprints

Below is a robust, modular architectural structure designed to make this game easy to program in any engine (Godot / Unity / Unreal). We write clean, decoupled, event-driven components.

### 5.1 Project Data Structures (JSON)
Representing items and recipes in simple JSON config files makes it extremely easy to add new content without writing new code.

#### `items_database.json`
```json
{
  "tomato": {
    "id": "tomato",
    "name": "Ruby Tomato",
    "type": "Ingredient",
    "rarity": "Common",
    "base_value": 10,
    "description": "Plump and oozing with acidic red juice."
  },
  "broccoli": {
    "id": "broccoli",
    "name": "Boar-coli Forest",
    "type": "Ingredient",
    "rarity": "Common",
    "base_value": 15,
    "description": "Crunchy fibers rich in iron and defensive energy."
  },
  "tomato_soup": {
    "id": "tomato_soup",
    "name": "Sizzling Marinara Soup",
    "type": "Dish",
    "rarity": "Common",
    "base_value": 50,
    "description": "A comforting soup that warms the soul and boosts defense."
  }
}
```

#### `recipes_database.json`
```json
{
  "tomato_soup": {
    "recipe_id": "tomato_soup",
    "ingredients": [
      { "item_id": "tomato", "quantity": 2 },
      { "item_id": "broccoli", "quantity": 1 }
    ],
    "cook_time": 4.0,
    "difficulty_multiplier": 1.2
  }
}
```

---

### 5.2 Decoupled Event System (C# Pattern)
An event-driven architecture prevents scripts from reference-locking each other (e.g., UI code doesn't need to know anything about player movement).

```csharp
using System;
using System.Collections.Generic;

public static class GameEvents
{
    // Inventory & Economy Events
    public static Action<string, int> OnItemAdded;       // item_id, quantity
    public static Action<int> OnGoldChanged;             // currentGold

    // Combat Events
    public static Action<float, float> OnPlayerHealthChanged; // currentHealth, maxHealth
    public static Action OnPlayerDied;
    public static Action<string, UnityEngine.Vector3> OnEnemyKilled; // enemy_id, position

    // Tavern Phase Events
    public static Action<CustomerController> OnCustomerArrived;
    public static Action<string> OnDishServed;           // recipe_id
}
```

---

### 5.3 Player Controller & Combo Engine (C# / Unity-style Blueprint)
A solid, responsive 3D Player Controller handling movement, dodge, and dynamic action-combos.

```csharp
using UnityEngine;

[RequireComponent(typeof(CharacterController))]
public class BistroPlayerController : MonoBehaviour
{
    [Header("Movement Settings")]
    public float moveSpeed = 7f;
    public float rotationSpeed = 15f;
    public float gravity = -20f;

    [Header("Dodge Settings")]
    public float dodgeSpeed = 14f;
    public float dodgeDuration = 0.35f;
    public float dodgeCooldown = 1f;

    [Header("Combat Settings")]
    public Transform attackPoint;
    public float attackRange = 1.5f;
    public LayerMask enemyLayers;
    public int baseDamage = 10;

    private CharacterController controller;
    private Animator animator;
    private Vector3 moveDirection;
    private Vector3 velocity;
    
    // States
    private bool isDodging = false;
    private float dodgeTimer = 0f;
    private float lastDodgeTime = -99f;
    
    private int comboStep = 0;
    private float lastAttackTime = 0f;
    public float comboWindow = 0.8f;

    void Start()
    {
        controller = GetComponent<CharacterController>();
        animator = GetComponentInChildren<Animator>();
    }

    void Update()
    {
        HandleGravity();

        if (isDodging)
        {
            ExecuteDodge();
            return;
        }

        HandleMovementInput();
        HandleCombatInput();
    }

    private void HandleMovementInput()
    {
        float horizontal = Input.GetAxisRaw("Horizontal");
        float vertical = Input.GetAxisRaw("Vertical");
        moveDirection = new Vector3(horizontal, 0f, vertical).normalized;

        if (moveDirection.magnitude >= 0.1f)
        {
            // Rotate towards moving direction
            float targetAngle = Mathf.Atan2(moveDirection.x, moveDirection.z) * Mathf.Rad2Deg;
            float angle = Mathf.LerpAngle(transform.eulerAngles.y, targetAngle, rotationSpeed * Time.deltaTime);
            transform.rotation = Quaternion.Euler(0f, angle, 0f);

            controller.Move(moveDirection * moveSpeed * Time.deltaTime);
            animator.SetFloat("Speed", moveDirection.magnitude);
        }
        else
        {
            animator.SetFloat("Speed", 0f);
        }

        // Trigger Dodge
        if (Input.GetButtonDown("Jump") && Time.time >= lastDodgeTime + dodgeCooldown)
        {
            StartDodge();
        }
    }

    private void StartDodge()
    {
        isDodging = true;
        dodgeTimer = dodgeDuration;
        lastDodgeTime = Time.time;
        animator.SetTrigger("Dodge");
        
        // Face moving direction when rolling, otherwise roll forward
        if (moveDirection.magnitude < 0.1f)
        {
            moveDirection = transform.forward;
        }
    }

    private void ExecuteDodge()
    {
        dodgeTimer -= Time.deltaTime;
        controller.Move(moveDirection * dodgeSpeed * Time.deltaTime);

        if (dodgeTimer <= 0)
        {
            isDodging = false;
        }
    }

    private void HandleGravity()
    {
        if (controller.isGrounded && velocity.y < 0)
        {
            velocity.y = -2f;
        }
        velocity.y += gravity * Time.deltaTime;
        controller.Move(velocity * Time.deltaTime);
    }

    private void HandleCombatInput()
    {
        // Reset combo if player waited too long
        if (Time.time - lastAttackTime > comboWindow)
        {
            comboStep = 0;
        }

        if (Input.GetButtonDown("Fire1"))
        {
            PerformAttack();
        }
    }

    private void PerformAttack()
    {
        comboStep++;
        if (comboStep > 3) comboStep = 1;

        lastAttackTime = Time.time;
        animator.SetInteger("ComboStep", comboStep);
        animator.SetTrigger("Attack");

        // Apply slight forward dash for juice during strike
        Vector3 strikeForce = transform.forward * (comboStep == 3 ? 3f : 1.5f);
        controller.Move(strikeForce * Time.deltaTime * 30f);

        // Physics check for hitting enemies
        Collider[] hitEnemies = Physics.OverlapSphere(attackPoint.position, attackRange, enemyLayers);
        foreach (Collider enemy in hitEnemies)
        {
            int damage = baseDamage * (comboStep == 3 ? 2 : 1); // Combo finisher deals double damage
            enemy.GetComponent<EnemyHealth>()?.TakeDamage(damage);
        }
    }

    private void OnDrawGizmosSelected()
    {
        if (attackPoint == null) return;
        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(attackPoint.position, attackRange);
    }
}
```

---

### 5.4 Simple Enemy State Machine (Behavior Pattern)
A straightforward state-pattern script for enemies, making it incredibly simple to write custom monsters under a unified interface.

```csharp
using UnityEngine;
using UnityEngine.AI;

public enum EnemyState { Idle, Patrol, Chase, Telegraph, Attack, Stunned }

[RequireComponent(typeof(NavMeshAgent))]
public class EnemyAI : MonoBehaviour
{
    [Header("Navigation settings")]
    public float patrolRadius = 8f;
    public float detectionRange = 10f;
    public float attackRange = 2f;

    [Header("Stats")]
    public float telegraphTime = 0.5f;
    public float attackCooldown = 1.5f;

    private EnemyState currentState = EnemyState.Idle;
    private NavMeshAgent agent;
    private Transform playerTransform;
    private Vector3 patrolTarget;
    private float timer = 0f;
    private float lastAttackTime = -99f;

    void Start()
    {
        agent = GetComponent<NavMeshAgent>();
        playerTransform = GameObject.FindGameObjectWithTag("Player").transform;
        SetRandomPatrolTarget();
    }

    void Update()
    {
        float distanceToPlayer = Vector3.Distance(transform.position, playerTransform.position);

        switch (currentState)
        {
            case EnemyState.Idle:
                timer += Time.deltaTime;
                if (distanceToPlayer <= detectionRange) { currentState = EnemyState.Chase; }
                else if (timer >= 2f) { SetRandomPatrolTarget(); currentState = EnemyState.Patrol; }
                break;

            case EnemyState.Patrol:
                agent.destination = patrolTarget;
                if (distanceToPlayer <= detectionRange) { currentState = EnemyState.Chase; }
                else if (agent.remainingDistance <= agent.stoppingDistance) { timer = 0f; currentState = EnemyState.Idle; }
                break;

            case EnemyState.Chase:
                agent.destination = playerTransform.position;
                if (distanceToPlayer > detectionRange * 1.2f) { currentState = EnemyState.Idle; }
                else if (distanceToPlayer <= attackRange && Time.time >= lastAttackTime + attackCooldown)
                {
                    StartAttackTelegraph();
                }
                break;

            case EnemyState.Telegraph:
                timer -= Time.deltaTime;
                agent.destination = transform.position; // Stop moving
                if (timer <= 0)
                {
                    ExecuteAttack();
                }
                break;

            case EnemyState.Attack:
                // Return to chasing post attack animation frame
                currentState = EnemyState.Chase;
                break;
        }
    }

    private void SetRandomPatrolTarget()
    {
        Vector3 randomDirection = Random.insideUnitSphere * patrolRadius;
        randomDirection += transform.position;
        NavMeshHit hit;
        NavMesh.SamplePosition(randomDirection, out hit, patrolRadius, 1);
        patrolTarget = hit.position;
    }

    private void StartAttackTelegraph()
    {
        currentState = EnemyState.Telegraph;
        timer = telegraphTime;
        // Trigger Flash/Telegraph VFX here
    }

    private void ExecuteAttack()
    {
        lastAttackTime = Time.time;
        // Apply damage to Player if within range
        float distanceToPlayer = Vector3.Distance(transform.position, playerTransform.position);
        if (distanceToPlayer <= attackRange)
        {
            playerTransform.GetComponent<PlayerHealth>()?.TakeDamage(10);
        }
        currentState = EnemyState.Attack;
    }
}
```

---

### 5.5 Customer Queue & Tavern Pathfinding (Tycoon Simulation)
This script manages how customers enter, sit, order, and exit, modeling a tight cozy simulator loop.

```csharp
using System.Collections;
using UnityEngine;
using UnityEngine.AI;

public class CustomerController : MonoBehaviour
{
    public Transform exitPoint;
    private NavMeshAgent agent;
    private GameObject designatedTable;
    private string desiredDishId;
    
    public enum CustomerState { Entering, WaitingToOrder, Eating, Leaving }
    private CustomerState state;

    public void Initialize(GameObject table, string randomDishId, Transform exit)
    {
        agent = GetComponent<NavMeshAgent>();
        designatedTable = table;
        desiredDishId = randomDishId;
        exitPoint = exit;

        // Go to table
        state = CustomerState.Entering;
        agent.destination = designatedTable.transform.position;
    }

    void Update()
    {
        if (state == CustomerState.Entering && agent.remainingDistance <= agent.stoppingDistance)
        {
            state = CustomerState.WaitingToOrder;
            DisplayOrderBubble();
        }
    }

    private void DisplayOrderBubble()
    {
        // Spawns a 3D UI World Space Bubble over the head showing desiredDishId
        Debug.Log($"[Customer] I would love a: {desiredDishId}!");
    }

    public void ServeDish(string dishId)
    {
        if (state == CustomerState.WaitingToOrder && dishId == desiredDishId)
        {
            StartCoroutine(EatRoutine());
        }
    }

    private IEnumerator EatRoutine()
    {
        state = CustomerState.Eating;
        // Hide order UI, play chewing particle effect / animations
        yield return new WaitForSeconds(4f);

        // Leave tip and cash
        int payAmount = 100; // Look up in Items Database
        GameEvents.OnGoldChanged?.Invoke(payAmount);

        // Leave Tavern
        state = CustomerState.Leaving;
        agent.destination = exitPoint.position;
    }
}
```

---

## 6. Implementation Strategy: Step-by-Step MVP

1.  **Phase 1: Snappy Combat Sandbox (Week 1-2)**:
    *   Set up player movement and attack animations.
    *   Add tomato dummy enemies with basic rigidbodies.
    *   Implement **Hitstop, screenshake, and damage numbers**. (Do not proceed until hitting things feels incredibly rewarding!).
2.  **Phase 2: Dungeon Crawl Loop (Week 3-4)**:
    *   Build a procedural or tile-shuffled arena system.
    *   Create Tomato, Broccoli, and Garlic enemy AI behaviors.
    *   Implement player health, inventory drop logic, and "portal escape" trigger.
3.  **Phase 3: The Tavern & Cooking (Week 5-6)**:
    *   Implement the Bistro scene.
    *   Create a clean inventory chest UI.
    *   Code the Cooking Stove station with its mini-game.
4.  **Phase 4: Tycoon & Customers (Week 7-8)**:
    *   Code customer generation, table seat management, and navigation.
    *   Implement serving mechanics and financial feedback.
5.  **Phase 5: Shop Upgrade Progression & Visual Polish (Week 9-10)**:
    *   Implement shop-front upgrades (expand table count, buy stronger stoves).
    *   Weapon forge upgrades (spend ingredients/gold to boost damage).
    *   Color grading, lighting bake, particle splash trails, and final sound effect design.
