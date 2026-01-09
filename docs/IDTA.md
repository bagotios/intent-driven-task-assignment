# Intent-Driven Task Assignment 

An Asynchronous Decision Layer for Scalable Game AI

**Version:** 1.0  
**Author:** Daniel Stuckert  
**License:** [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Abstract

This paper presents Intent-Driven Task Assignment (IDTA), a novel architecture for game AI that achieves scalability through asynchronous task broadcasting and autonomous agent matching. Traditional planning systems like Goal-Oriented Action Planning (GOAP) suffer from O(n) per-agent computational costs, making them impractical for large-scale scenarios with hundreds of entities. IDTA introduces a tactical decision layer that operates in O(m+n) time—where m is the number of spatial directions and n is the number of unit categories—regardless of agent count. By separating strategic intent from tactical task assignment and operational execution, IDTA enables 500+ agents to exhibit coordinated, emergent behavior while maintaining real-time performance constraints. We demonstrate that IDTA reduces decision-making overhead drastically compared to traditional GOAP while preserving behavioral sophistication through category-based task matching and autonomous agent decision-making.
IDTA achieves this by recognizing that strategic decisions operate at a different temporal scale than tactical execution, enabling asynchronous broadcast-based task assignment independent of agent count.

**Keywords**: Game AI, Multi-Agent Systems, Task Assignment, Scalability, Asynchronous Architecture

---

## 1. Introduction

### 1.1 The Challenge of Scalable AI in Horde Games

Modern action games increasingly feature scenarios with hundreds of AI-controlled entities—zombie hordes, alien swarms, defending armies—all requiring convincing, coordinated behavior. Players expect these entities to react intelligently to changing circumstances, coordinate attacks, and exhibit tactical variety. Yet traditional AI architectures struggle to deliver this at scale.

Consider a horde shooter with 500 zombies attacking a fortified position. Using traditional Goal-Oriented Action Planning (GOAP), each zombie would need to:

1. Evaluate all possible goals every second (attack player? breach wall? flank? flee?)
2. Plan action sequences to achieve selected goals
3. Re-evaluate as the world state changes
4. Coordinate (implicitly or explicitly) with other zombies

At 5-10 milliseconds per GOAP evaluation, 500 zombies evaluating every second would consume 2,500+ milliseconds per frame—far exceeding the 16.67ms budget for 60 FPS rendering.

The conventional solutions are equally problematic:

- **Heavy scripting**: Produces brittle, predictable behavior that requires updating for every new scenario
- **Simplified AI**: Removes goal reasoning entirely, resulting in reactive stimulus-response behaviors that lack tactical depth
- **Reduced agent counts**: Limits gameplay possibilities to avoid performance issues
- **Level-of-Detail AI**: Simplifies distant agents, but fails for local horde scenarios where all agents are visible and relevant

None of these approaches deliver what we term the "horde AI holy grail": **hundreds of agents with emergent, coordinated, tactically interesting behavior at 60 FPS**.

### 1.2 The IDTA Solution: Asynchronous Decision Layer

Intent-Driven Task Assignment (IDTA) achieves scalable horde AI by recognizing a fundamental insight: **the "what should I be doing" decision layer can be computed asynchronously and broadcast, rather than computed individually per agent**.

Traditional GOAP conflates two distinct decisions that operate at different temporal scales:

- **Strategic**: "What goal should I pursue?" (changes rarely—every 30-60 seconds)
- **Tactical**: "How do I achieve this goal?" (changes every frame)

IDTA separates these into distinct architectural layers with different computational models:

**Strategic Layer** (Intent Source)
- Broadcasts high-level intent: "Destroy the main base"
- Can originate from director AI, scripts, game modes, player commands, or any other system
- Changes infrequently (minutes)

**Tactical Layer** (IDTA—This Paper's Contribution)
- Processes intent + events asynchronously
- Computes task assignments per spatial direction and unit category: **O(m+n)** complexity
- Broadcasts results: "NORTH + MELEE → ASSAULT_BASE"
- Agents autonomously match tasks to their capabilities

**Operational Layer** (Execution)
- Lightweight GOAP/BT/FSM handles "how" to execute assigned task
- Becomes "Single-Goal GOAP" (SGOAP)—focused on execution rather than goal selection
- Per-frame execution, but computationally cheap (0.5-1ms per agent)

This separation achieves a **~300x performance improvement** over full GOAP (from 2,500ms to ~8ms per frame for 500 agents) while maintaining—indeed, enhancing—behavioral sophistication through emergent coordination.

### 1.3 The Military Command Structure Analogy

IDTA draws inspiration from military command structures, which have evolved over centuries to coordinate large forces efficiently:

```
Procurement Office  → Recruits and equips soldiers
Strategic Command   → Issues high-level intent ("Take the hill")
Tactical Command    → Breaks intent into specific tasks per unit type/location
Operational         → Individual soldiers execute tasks
```

In military terms:
- **Procurement** (spawn systems, wave managers): "We have 20 infantry available in the north sector"
- **Strategic Command** (director AI, scripts, game modes): "Destroy the enemy main base"
- **Tactical Command** (IDTA): "North sector melee units: assault base entrance. Ranged units: provide suppressive fire"
- **Operational** (execution): Soldiers navigate terrain, take cover, fire weapons—the "how"

A soldier does not ask "should I still be assaulting the base?" every second. They execute their assigned task until:
1. The mission is complete (base destroyed)
2. The mission becomes impossible (retreat necessary)
3. New orders arrive (intent changes)
4. Context fundamentally changes (breach detected elsewhere)

This **task commitment principle** prevents the thrashing behavior common in reactive AI systems while enabling sophisticated adaptation when circumstances warrant reconsideration.

### 1.4 Emergent Coordination Without Explicit Communication

A key property of IDTA is that coordination emerges from individual decision-making rather than explicit inter-agent communication or central coordination algorithms.

Consider an RTS defense scenario where players must defend a main base and three resource outposts:

**Intent Broadcast**: DESTROY_PLAYER_ASSETS

**IDTA Processing**: O(4 directions × 5 categories) = 20 task assignments computed
- NORTH + MELEE → ATTACK_NEAREST_ASSET
- NORTH + RANGED → SUPPORT_ATTACK
- SOUTH + MELEE → ATTACK_NEAREST_ASSET
- SOUTH + RANGED → SUPPORT_ATTACK
- (16 additional direction-category combinations)

**Agent Response** (distributed, autonomous):
- Enemy spawned near Main Base: "I'm categorized as MELEE in NORTH direction, nearest asset is Main Base" → Autonomously accepts ATTACK_NEAREST_ASSET task
- Enemy spawned near Outpost A: "I'm categorized as MELEE in EAST direction, nearest asset is Outpost A" → Autonomously accepts ATTACK_NEAREST_ASSET task for different target

The result is **organic distribution**—forces naturally spread across objectives without a central coordinator calculating "assign 40% to main base, 20% to each outpost." Each agent makes autonomous decisions based on broadcast tasks and local context.

When Outpost A is destroyed:
- **Event**: TARGET_DESTROYED(EAST, Outpost_A)
- **IDTA**: Recomputes EAST direction tasks in O(n) time where n = number of categories
- **Agents**: EAST sector units check for new tasks on their next update, autonomously transition to next objective

When intent changes to DESTROY_MAIN_BASE:
- **IDTA**: Recomputes all tasks in O(m×n) time
- **Agents**: All units eventually converge on main base through autonomous task selection

No explicit coordination script managed this. The behavior emerged from simple rules applied independently by each agent. This emergent coordination is IDTA's key behavioral contribution: complex group tactics arising from simple autonomous rules rather than centralized control.

### 1.5 Key Contributions

This work makes the following contributions to game AI research and practice:

1. **Asynchronous decision layer architecture**: Decouples "what to do" from per-agent planning, enabling O(m+n) task assignment instead of O(agents × planning_cost)

2. **Category-based task matching**: Formulates task assignment as a broadcast-match problem where agents autonomously select tasks matching their capabilities

3. **Event-driven updates**: Establishes when task recomputation is necessary, avoiding both excessive updates (per-frame recomputation) and rigidity (fixed-interval polling)

4. **Emergent coordination framework**: Demonstrates how complex group behaviors emerge from broadcast tasks + individual autonomous matching without explicit inter-agent communication

---
## 2. Related Work

The challenge of creating scalable, believable AI for large-scale game scenarios has been approached from multiple directions in both academic research and commercial game development. This chapter positions IDTA within the landscape of existing work in planning systems, multi-agent coordination, task allocation, and performance optimization for game AI.

### 2.1 Planning Systems in Game AI

**Goal-Oriented Action Planning (GOAP)**, introduced to the game industry in the early 2000s, represents a significant advancement over finite state machines by enabling agents to dynamically plan action sequences to achieve goals. GOAP formulates AI decision-making as a planning problem: given a current world state, a set of available actions, and a desired goal state, find a sequence of actions that achieves the goal.

The key advantage of GOAP is **data-driven flexibility**—designers can add new actions and goals without rewriting state machine logic. However, GOAP suffers from computational costs that scale poorly with:
- Number of available actions (action space size)
- Number of goals being considered
- Complexity of preconditions and effects
- Search depth required to find valid plans

Traditional GOAP implementations require each agent to:
1. Select which goal to pursue (utility-based or priority-based)
2. Search for a plan to achieve that goal (A* or similar)
3. Re-plan when circumstances change

For 500 agents, this becomes computationally prohibitive.

**Hierarchical Task Networks (HTN)** address some GOAP limitations by decomposing high-level tasks into subtasks hierarchically. HTN planning can be more efficient than GOAP for certain domains, but still requires per-agent planning and suffers from similar scalability issues at large scales.

**IDTA's relationship to GOAP/HTN**: Rather than replacing planning systems, IDTA provides a **pre-planning decision layer** that answers "what should I plan for?" asynchronously. This transforms GOAP from multi-goal planning to "Single-Goal GOAP" (SGOAP), where the goal is externally assigned and planning focuses solely on execution.

### 2.2 Multi-Agent Coordination

**Flocking and Steering Behaviors**, pioneered by Reynolds, provide elegant solutions for coordinated movement through local rules (separation, alignment, cohesion). While computationally efficient and producing organic-looking group motion, these approaches are purely reactive and lack the goal-directed behavior necessary for tactical scenarios.

**Swarm Intelligence** approaches draw from biological systems (ant colonies, bee hives) to achieve coordination through stigmergy—indirect coordination via environmental modification. While fascinating for specific domains (pathfinding, resource gathering), swarm approaches struggle with dynamic intent changes and lack the tactical specificity required for combat scenarios.

**Multi-Agent Planning** in the academic literature addresses coordination through:
- **Centralized planning**: A single planner computes coordinated plans for all agents. Computationally expensive and brittle to runtime changes.
- **Distributed planning**: Agents plan individually and coordinate through negotiation or constraint satisfaction. High communication overhead.
- **Hierarchical planning**: Command hierarchy where leaders plan for subordinates. Requires explicit organizational structures.

**IDTA's approach**: IDTA achieves coordination through **broadcast tasks + autonomous matching** rather than explicit planning or negotiation. This can be viewed as a form of stigmergy where the "environment" is the broadcast task space, but with explicit tactical intent rather than emergent patterns.

### 2.3 Task Allocation Systems

**Market-Based Approaches** model task allocation as an economic system where agents "bid" for tasks based on their suitability. These systems can produce optimal or near-optimal allocations but require:
- Auction mechanisms (first-price, second-price, combinatorial)
- Utility functions for each agent-task pair
- Multiple rounds of bidding for dynamic scenarios

The computational overhead of market mechanisms makes them impractical for real-time games with hundreds of agents and frequent task changes.

**Contract Net Protocol** is a classic distributed task allocation approach where managers announce tasks and agents submit bids. Like market-based approaches, this requires explicit negotiation and doesn't scale well to hundreds of agents with frequent updates.

**Potential Fields** assign scalar values to spatial regions, allowing agents to follow gradients toward objectives. While efficient, potential fields lack the semantic richness necessary for complex tactical behaviors (e.g., "ranged units provide covering fire while melee units advance").

**IDTA's relationship to task allocation**: IDTA can be viewed as an **immediate assignment system** where tasks are broadcast and agents immediately self-select based on category matching rather than competing through auctions or negotiations. This eliminates negotiation overhead while accepting that allocations may be suboptimal—a trade-off appropriate for games where "good enough in real-time" beats "optimal after delay."

### 2.4 Scalability and Level-of-Detail AI

Game developers have employed various strategies to manage AI computational costs:

**Update Rate Reduction**: Distant or off-screen agents update less frequently. Effective for many scenarios but problematic for visible hordes where all agents must appear responsive.

**Spatial Partitioning**: Grid-based or quadtree structures reduce the cost of spatial queries (finding nearby agents, line-of-sight checks). These optimize specific operations but don't address fundamental decision-making costs.

**Level-of-Detail (LOD) AI**: Simplifies AI for distant agents, sometimes replacing individual agents with "cluster" representations. Works well for strategy games with zoomed-out cameras but fails for close-quarters horde scenarios where individual agent behavior is visible.

**Asynchronous Updates**: Spreading AI updates across frames prevents spikes. This is a scheduling optimization rather than a fundamental algorithmic improvement—it reduces frame-to-frame variance but doesn't reduce total computational cost.

**IDTA's contribution**: IDTA achieves scalability not through scheduling tricks but through **fundamental algorithmic improvement**—replacing O(n) per-agent decision-making with O(m+n) broadcast updates where m and n are typically small constants (4-8 directions, 5-15 categories).

### 2.5 Behavior Trees and Modular AI

**Behavior Trees (BTs)** have become the industry standard for modular, reusable AI. BTs structure behaviors hierarchically with composable nodes (sequences, selectors, decorators) and provide designer-friendly visual editing.

BTs excel at expressing "how" to execute behaviors but typically still require external decision-making for "what" to do. Common approaches include:
- **Utility-based tree selection**: Choose which behavior tree to run based on utility functions
- **Blackboard-driven trees**: BTs read global state from a shared blackboard
- **Hybrid BT-GOAP**: BTs for low-level control, GOAP for high-level goals

**IDTA's relationship to BTs**: IDTA provides the **task assignment layer** that selects which behavior tree (or which branch within a tree) agents should execute. Instead of each agent evaluating utilities to select a tree, IDTA broadcasts the appropriate task and agents execute the corresponding tree.

### 2.6 Director AI and Pacing Systems

**AI Directors**, notably popularized in Left 4 Dead, dynamically adjust game difficulty and pacing by controlling enemy spawns, item placement, and event triggers based on player performance. Director systems operate at the strategic level, making macro-decisions about game flow.

**Dynamic Difficulty Adjustment (DDA)** systems modify game parameters to maintain player engagement. These systems answer "how much challenge" but not "what should enemies do."

**IDTA's relationship to Director AI**: Director systems are **natural intent sources** for IDTA. A director that determines "players are struggling, reduce pressure" can broadcast intent (HARASS rather than DESTROY), and IDTA translates this into appropriate per-agent tasks. IDTA thus serves as the **tactical translation layer** between strategic director decisions and operational agent behaviors.

### 2.7 Event-Driven Architectures

**Event systems** are common in game engines for decoupling components (animation, audio, gameplay logic). Events enable reactive behaviors (e.g., "on damage taken" → play hurt animation) without tight coupling between systems.

**Publish-Subscribe patterns** generalize event systems, allowing subscribers to receive notifications about topics of interest. This architectural pattern is foundational to modern game engine design.

**IDTA's use of events**: IDTA leverages event-driven architecture not just for system decoupling but as a **fundamental trigger for task recomputation**. Rather than polling for changes every frame (wasteful) or updating on fixed intervals (unresponsive), IDTA recomputes tasks when meaningful events occur (breach detected, target destroyed, intent changed).

### 2.8 Formation and Squad AI

**Formation systems** maintain geometric relationships between agents (line, column, wedge). These systems answer "where should I be relative to my squadmates" but not "what is our squad trying to accomplish."

**Squad-based AI** introduces explicit organizational structures where squads have leaders, and squad members coordinate with each other. This approach works well for small numbers of squads (5-10 squads of 4-6 members) but doesn't scale to hundreds of independent agents.

**IDTA's implicit squads**: IDTA produces squad-like coordination **without explicit squad structures**. All MELEE units in the NORTH direction with an ASSAULT_BASE task form an implicit "squad" through shared task assignment. This "squad" naturally dissolves when the task completes or circumstances change, without managing squad membership or leader election.

### 2.9 What IDTA Adds

IDTA synthesizes insights from multiple domains while introducing novel contributions:

**From Military Command Structures**: The four-layer model (procurement, strategic, tactical, operational) with clear separation of concerns.

**From Planning Systems**: Recognition that planning is valuable but should operate on assigned goals (SGOAP) rather than goal selection + planning (GOAP).

**From Task Allocation**: Broadcast-based assignment rather than negotiation-based allocation, trading optimality for real-time performance.

**From Multi-Agent Coordination**: Emergent coordination through shared task broadcasts rather than explicit communication.

**From Event-Driven Architecture**: Task updates triggered by meaningful events rather than polling or fixed intervals.

**Novel Contributions**:

1. **O(m+n) complexity** for task assignment regardless of agent count, where m = directions and n = categories

2. **Category-based task matching** that enables autonomous agent self-selection rather than centralized assignment

3. **Asynchronous tactical layer** that decouples strategic intent from operational execution with minimal synchronization overhead

4. **Emergent tactical distribution** where agents naturally spread across objectives through independent decision-making

5. **GOAP transformation** from multi-goal planning to single-goal execution, reducing per-agent costs by 10x

6. **Stability through commitment** where agents stick with current tasks unless priority changes or completion occurs, preventing thrashing

These contributions combine to enable the scalability necessary for true horde AI while maintaining the behavioral sophistication of planning-based approaches.

---
## 3. IDTA Architecture

This chapter presents the overall architecture of Intent-Driven Task Assignment, positioning it within the broader context of game AI systems while emphasizing that IDTA is a standalone tactical layer that can integrate with any strategic intent source and any operational execution framework.

### 3.1 The Four-Layer Conceptual Model

IDTA operates within a four-layer conceptual model inspired by military command structures:

```
┌─────────────────────────────────────────┐
│ PROCUREMENT OFFICE                      │
│ (Spawn systems, wave managers)          │
│ • Spawns units with category tags       │
│ • Optionally provides spatial context   │
└─────────────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│ STRATEGIC COMMAND                       │
│ (Director AI, scripts, game modes)      │
│ • Broadcasts high-level intent          │
│ • Source-agnostic                       │
└─────────────────────────────────────────┘
                   ↓ Intent + Events
┌─────────────────────────────────────────┐
│ TACTICAL - IDTA (This Paper)            │
│ • Receives intent and events            │
│ • Computes task assignments O(m+n)      │
│ • Broadcasts per direction + category   │
└─────────────────────────────────────────┘
                   ↓ Task broadcasts
┌─────────────────────────────────────────┐
│ OPERATIONAL - EXECUTION                 │
│ (SGOAP, BT, FSM - per agent)            │
│ • Agents autonomously match tasks       │
│ • Execute "how" using lightweight logic │
└─────────────────────────────────────────┘
```

**Critical clarification**: While this model shows four layers, **IDTA is solely the tactical layer**. The other layers represent integration points, but IDTA does not prescribe specific implementations for procurement, strategic, or operational layers. This architectural separation enables IDTA to function as a modular component in diverse game AI systems.

### 3.2 Layer 1: Procurement Office (Integration Point)

The procurement office represents systems that introduce agents into the game world. This layer is **not part of IDTA** but rather an integration point.

**Responsibilities**:
- Spawn units at appropriate times and locations
- Assign category tags to units based on their type
- Optionally provide spatial information (spawn direction/zone)

**Implementation options**:
- Simple timer-based wave spawners
- Dynamic difficulty systems
- Spatial/pressure-aware spawn systems (e.g., DESS from related work)
- Designer-placed static units
- Player-controlled recruitment (RTS scenarios)

**Interface with IDTA**:
```
Unit spawned with:
    categories: [MELEE, FAST]
    direction: NORTH
```

**Key insight**: IDTA does not require sophisticated spawn systems. Even a basic spawner that randomly creates units with random category assignments will work — IDTA will assign tasks based on whatever categories are provided. More sophisticated procurement systems enable better tactical variety, but are not necessary for IDTA functionality.

### 3.3 Layer 2: Strategic Command (Intent Source)

Strategic command represents any system that determines high-level objectives. This is **not part of IDTA** but provides the intent that drives IDTA's task assignment logic.

**Intent characteristics**:
- **Abstract**: High-level objectives (DESTROY_BASE, DEFEND_CHECKPOINTS) not specific assignments
- **Global**: Same intent applies to all agents
- **Stable**: Changes infrequently (tens of seconds to minutes)

**Possible intent sources**:

**Director AI**: Dynamic, performance-responsive
```
if player_struggling:
    broadcast HARASS_PLAYERS
else if main_base_vulnerable:
    broadcast DESTROY_MAIN_BASE
```

**Scripted sequences**: Designer-authored, event-driven
```
on checkpoint_captured:
    broadcast DEFEND_CHECKPOINT
    
on timer_expired:
    broadcast FINAL_ASSAULT
```

**Game mode rules**: Mode-specific progression
```
Siege Mode Phase 1: HARASS_PLAYERS
Siege Mode Phase 2: DESTROY_OUTPOSTS  
Siege Mode Phase 3: DESTROY_MAIN_BASE
```

**Player commands**: RTS-style direct control
```
player selects units, clicks attack command:
    broadcast DESTROY_SELECTED_TARGET
```

**Interface with IDTA**:
```
Event: INTENT_CHANGED(new_intent)
→ IDTA recomputes all task assignments O(m×n)
```

**Key insight**: IDTA is **intent-source agnostic**. The strategic layer can be as simple as a fixed script ("always DESTROY_MAIN_BASE") or as complex as a machine-learning director. IDTA translates whatever intent it receives into appropriate tasks.

### 3.4 Layer 3: Tactical - IDTA (Core Contribution)

The tactical layer is **the core contribution of this paper**. IDTA receives inputs from strategic and procurement layers and produces task assignments for the operational layer.

**Inputs**:
1. **Intent**: Current strategic objective (from strategic command)
2. **Events**: World state changes (breaches, targets destroyed, etc.)
3. **Spatial Model** (optional): Environmental context per direction
4. **Categories**: Known unit capability types (from game design)
5. **Spawns**: Spawn events from procurement layer

**Processing**:
- Event-driven task assignment computation
- O(m+n) complexity where m = directions, n = categories
- Asynchronous operation (can run on separate thread)

**Outputs**:
- **Task broadcasts**: Mapping from (direction, category) → task
- Cached and queryable by agents

**Core mechanism** (detailed in Chapter 4):
```
Task = DetermineTask(intent, direction, category, spatial_model)

Example:
    Intent: DESTROY_MAIN_BASE
    Direction: NORTH
    Category: MELEE
    Spatial: {threat: 0.8, targets: [main_base]}
    
    → Task: ASSAULT_BASE(target=main_base, priority=HIGH)
```

**Update triggers**:
- Intent changed → recompute all O(m×n)
- Event in specific direction → recompute direction O(n)
- Spatial model updated → recompute affected directions

**Key properties**:
- **Stateless**: No per-agent state tracked
- **Broadcast-only**: One-way communication to agents
- **Deterministic**: Same inputs always produce same tasks
- **Efficient**: Small constant-time task space regardless of agent count

### 3.5 Layer 4: Operational - Execution (Integration Point)

The operational layer handles individual agent execution. This is **not part of IDTA** but represents where agents consume IDTA's task broadcasts.

**Responsibilities**:
- Query IDTA for applicable tasks or receive last event from eventbus
- Decide whether to accept/switch tasks
- Execute tasks using planning/behavior systems

**Agent update cycle**:
```
Every frame/server tick:
    available_task = IDTA.GetTaskFor(my_direction, my_categories)
    
    if should_switch_to(available_task):
        current_task = available_task
    
    execute(current_task)
```

**Autonomous decision-making**:
Agents independently evaluate:
- Can I fulfill this task? (capability matching)
- Is this more important than my current task? (priority)
- Am I in the right location/state? (context)

**Execution systems**:

**Single-Goal GOAP (SGOAP)**:
```
Traditional GOAP:
    evaluate 10 possible goals
    plan for best goal
    Total: 5-10ms
    
SGOAP with IDTA:
    goal = current_task (externally assigned)
    plan for given goal
    Total: 0.5-1ms (10x faster)
```

**Behavior Trees**:
```
Based on current_task.type:
    if ASSAULT_BASE: run AssaultBaseBT
    if GUARD_CHECKPOINT: run GuardCheckpointBT
    if PATROL: run PatrolBT
```

**Finite State Machines**:
```
Current task drives state selection:
    current_task → determine appropriate state
    Execute state logic
```

**Key insight**: IDTA transforms execution systems from "goal selection + execution" to "execution only," enabling simpler, faster operational logic.

### 3.6 Information Flow

The complete information flow through IDTA-based systems:

**Initialization**:
```
1. Procurement spawns unit with categories [MELEE, FAST] in NORTH
2. Unit queries IDTA: GetTaskFor(NORTH, [MELEE, FAST])
3. IDTA returns current task for that direction+category combination
4. Unit begins executing task
```

**During gameplay**:
```
1. Strategic command broadcasts: INTENT_CHANGED(DESTROY_BASE)
2. IDTA receives event, recomputes all tasks O(m×n)
3. IDTA updates task_map[(direction, category)] for all combinations
4. Agents query on next update, receive new tasks
5. Agents autonomously decide whether to switch
```

**Event response**:
```
1. Game detects: BREACH_NORTH event
2. IDTA receives event, recomputes NORTH tasks O(n)
3. IDTA updates task_map[(NORTH, *)] for all categories
4. NORTH sector agents receive priority tasks on next update
5. Agents respond (e.g., MELEE units rush to breach)
```

**Target destroyed**:
```
1. Target destroyed: TARGET_DESTROYED(EAST, outpost_a)
2. IDTA recomputes EAST tasks without that target O(n)
3. EAST sector agents query, receive updated tasks
4. Agents autonomously select next objective
```

### 3.7 Temporal Characteristics

Different layers operate at different timescales:

**Procurement**: Spawns occur every 10-60 seconds (wave-based) or continuously (pressure-based)

**Strategic**: Intent changes every 30-300 seconds (except emergency overrides)

**Tactical (IDTA)**: Recomputes tasks on events (asynchronous, ~0.1-2ms when triggered)

**Operational**: Agents update every frame/tick (16ms @ 60fps, 50ms @ 20 ticks/sec)

**Decoupling advantage**: Each layer can operate at its natural timescale without forcing synchronization. IDTA can run on a separate thread, update at irregular intervals based on events, or even run on a server while agents execute on clients.

### 3.8 Scalability Properties

**Traditional per-agent decision-making**:
```
For each agent (500 agents):
    Evaluate goals (10 goals × 0.5ms) = 5ms
    Plan actions (2-5ms)
    Total: 7-10ms per agent
    
500 agents × 8ms = 4,000ms per frame (UNPLAYABLE)
```

**IDTA-based system**:
```
IDTA layer (on intent change):
    4 directions × 10 categories × 0.1ms = 4ms
    (Happens once every 30-60 seconds, not per frame)

Per agent per frame:
    Query task: 0.01ms (hash table lookup)
    SGOAP execution: 0.5-1ms
    Total: ~0.5ms per agent
    
500 agents × 0.5ms = 250ms
Staggered over 15 frames: ~17ms per frame (PLAYABLE)
```

**Scaling to 1000 agents**:
```
IDTA: Still 4ms (independent of agent count)
Per-agent: 1000 × 0.5ms = 500ms total
Staggered over 30 frames: ~17ms per frame
```

**Key insight**: IDTA's computational cost is **independent of agent count**, enabling linear scaling by distributing agent execution across frames.

### 3.9 Architectural Benefits

**Separation of Concerns**:
- Strategic systems decide "what we should accomplish"
- IDTA translates to "what each unit type should do"
- Operational systems execute "how to do it"

**Modularity**:
- Replace strategic layer without touching IDTA or execution
- Upgrade execution systems (GOAP→BT) without changing IDTA
- Add new unit categories without rewriting strategic logic

**Testability**:
- Test IDTA in isolation: given intent/events, verify task assignments
- Test execution: given task, verify behavior
- Test strategic: verify intent broadcasts in various scenarios

**Maintainability**:
- New intents require only new IDTA task determination logic
- New unit types require only category assignment and execution behaviors
- Balance changes (adjust priorities, task parameters) localized to IDTA

**Debuggability**:
- Visualize current intent (single value)
- Visualize task map (small 2D grid)
- Visualize per-agent: current task, decision history
- Clear causality: intent → task → behavior

### 3.10 Summary

IDTA functions as a **tactical translation layer** that:
1. Receives abstract strategic intent from any source
2. Processes events from the game world
3. Computes specific task assignments in O(m+n) time
4. Broadcasts tasks for autonomous agent matching

This architecture enables scalability through:
- **Computational efficiency**: O(m+n) task assignment vs. O(a) per-agent
- **Temporal decoupling**: Asynchronous updates triggered by events
- **Distributed execution**: Agents act independently on their own schedule

While presented within a four-layer model, IDTA itself is solely the tactical layer, with well-defined interfaces to procurement (receives unit categories), strategic (receives intent), and operational (provides task broadcasts) layers. This modularity enables integration with diverse game AI architectures.

The next chapter details the core IDTA mechanism: how intent, direction, category, and spatial context combine to produce task assignments, and how this process achieves O(m+n) complexity.

---

## 4. The Core IDTA Mechanism

This chapter presents the technical details of IDTA's task assignment mechanism. Rather than providing exhaustive implementation code, we focus on the conceptual model, design trade-offs, and practical decision-making guidance for practitioners.

### 4.1 The Task Assignment Function

At the heart of IDTA is a mapping from strategic intent and tactical context to specific tasks:

$$\text{Task} = f(\text{Intent}, \text{Direction}, \text{Category}, \text{SpatialModel})$$

This function answers: "Given what command wants (Intent), where the action is (Direction), what unit type we're assigning (Category), and the current situation (SpatialModel), what task should units of this type in this area execute?"

This formulation fundamentally differs from traditional per-agent AI in both computational model and execution frequency:

Traditional Approach (Per-Agent):

    Each agent independently evaluates what to do
    Complexity: O(N × decision_cost) where N = agent count
    Example: 500 agents × 5ms = 2,500ms per frame

IDTA Approach (Broadcast):

    Compute task assignments for each (direction, category) pair
    Complexity: O(m × n) where m = directions, n = categories
    Example: 4 directions × 10 categories = 40 tasks at 0.1ms = 4ms total
    Agent count independent - same cost for 50 or 500 agents

The performance advantage becomes dramatic at scale:

| Agents | Traditional (5ms/agent) | IDTA (4ms total) | Speedup |
|--------|------------------------|------------------|---------|
| 50     | 250ms                  | 4ms              | 62x     |
| 100    | 500ms                  | 4ms              | 125x    |
| 500    | 2,500ms                | 4ms              | 625x    |
| 1,000  | 5,000ms                | 4ms              | 1,250x  |
Example Scenario:

An RTS defense scenario with 500 enemy units attacking a fortified position:

- Intent: DESTROY_MAIN_BASE
- Directions: [NORTH, SOUTH, EAST, WEST]
- Categories: [MELEE, RANGED, TANK, FAST, EXPLOSIVE]

IDTA computes 20 task assignments (4 × 5):
- NORTH + MELEE    → ASSAULT_BASE(target=main_base, priority=HIGH)
- NORTH + RANGED   → SUPPORT_ASSAULT(target=main_base, priority=MEDIUM)
- NORTH + FAST     → FLANK_ATTACK(target=side_entrance, priority=MEDIUM)
- ... (17 additional assignments)

Computation time: 20 × 0.1ms = 2ms

Agents autonomously match to these tasks:

    150 MELEE units in NORTH sector → Accept ASSAULT_BASE task
    80 RANGED units in NORTH sector → Accept SUPPORT_ASSAULT task
    20 FAST units in NORTH sector → Accept FLANK_ATTACK task

No per-agent computation needed - each agent performs O(1) hash lookup based on its direction and category.

Critical Constraints:

To maintain O(m×n) complexity, the task assignment function must avoid:

    No pathfinding: Tasks specify objectives, not routes (operational layer handles navigation)
    No plan synthesis: Tasks identify goals, not action sequences (SGOAP/BT handles planning)
    No optimal allocation: Tasks broadcast to categories, not assigned to specific agents
    No continuous optimization: "Good enough" assignments in constant time vs. optimal assignments requiring per-agent evaluation

Trade-off: IDTA sacrifices individual optimality for collective scalability. This produces coordinated behavior at massive scale rather than perfect behavior for small groups.

---
### 4.2 Component Definitions

The task assignment function operates on four primary inputs. This section defines each component through comparison tables and design trade-offs rather than exhaustive code examples.

#### 4.2.1 Intent: Strategic Objective

Intent represents the high-level strategic objective broadcast by command. Intent is:

- **Abstract**: Describes desired outcome, not specific actions
- **Global**: Applies to all units simultaneously
- **Stable**: Changes infrequently (typically 30-300 seconds)
- **Enumerable**: Small set of possible values (5-20 distinct intents)

**Intent Types and Usage:**

| Intent Type | When to Use | Example Scenarios | Typical Duration | Agent Response |
|-------------|-------------|-------------------|------------------|----------------|
| DESTROY_MAIN_BASE | Single high-value target exists | Siege mode, final assault | 60-300s | Converge on primary objective |
| DESTROY_PLAYER_ASSETS | Multiple valuable targets | Defense mode, asset destruction | 120-600s | Distribute across objectives |
| DEFEND_CHECKPOINTS | Hold captured territory | Control point mode, area defense | Until lost/won | Guard assigned positions |
| HARASS_PLAYERS | Apply pressure without commitment | Difficulty scaling, warmup phase | 30-120s | Hit-and-run, probe defenses |
| SEEK_AND_DESTROY | Hunt remaining enemies | Cleanup phase, prevent escape | 60-180s | Search and eliminate |
| RETREAT | Preserve forces | Overwhelming opposition, tactical withdrawal | 20-60s | Fall back to safe positions |
| FINAL_ASSAULT | All-out attack | Climactic phase, ignore casualties | 30-90s | Maximum aggression |

**Intent Stability Principle:**

Intent should remain constant long enough for agents to make meaningful progress. Changing intent every few seconds causes "thrashing" - agents constantly switch tasks without accomplishing objectives.

**Recommended Persistence:**
- Minimum: 30-60 seconds (allows navigation + engagement + progress)
- Exception: Critical events (base destroyed, overwhelming force detected)

**What Intent is NOT:**

| Anti-Pattern | Why It's Wrong | Correct Approach |
|--------------|----------------|------------------|
| "Unit 5 attack checkpoint 2" | Too specific - that's a task | "DESTROY_PLAYER_ASSETS" (IDTA assigns specific tasks) |
| "Flank from left side" | Specifies execution details | "DESTROY_MAIN_BASE" (tactical layer determines approach) |
| "If player health < 50%, attack" | Conditional logic | Condition triggers intent change to FINAL_ASSAULT |
| Multiple simultaneous intents | Conflicting objectives | Single intent, task determination handles context |

**Intent as Interface:**

Intent serves as the contract between strategic AI and IDTA:

```
Strategic Layer (Director/Game Mode/Script):
  ↓ Broadcasts: INTENT_CHANGED(DESTROY_MAIN_BASE)
  
IDTA Tactical Layer:
  ↓ Translates to: 20 specific tasks (4 directions × 5 categories)
  
Operational Layer (Agents):
  ↓ Execute: Navigate, engage, coordinate
```

Strategic systems need only broadcast intent - they don't need knowledge of:
- Unit categories or composition
- Spatial layout or terrain
- Task types or execution methods
- Individual agent states

**Design Recommendation:**

Start with 5-7 core intents that map to your game's strategic phases:

**Example - Zombie Horde Game:**
1. HARASS (early game - probe defenses)
2. DESTROY_OUTPOSTS (mid game - eliminate minor objectives)
3. DESTROY_MAIN_BASE (late game - primary assault)
4. FINAL_ASSAULT (end game - all-out attack)
5. RETREAT (emergency - overwhelming player advantage)

Add additional intents only when existing ones cannot express necessary strategic variations.

---


#### 4.2.2 Direction: Spatial Discretization

Direction provides coarse spatial partitioning of the game world, enabling location-aware task assignment without per-agent spatial reasoning. This discretization allows IDTA to maintain O(m+n) complexity while producing spatially coordinated behavior.

**Direction Scheme Comparison:**

| Scheme | Directions | Task Space Size | Pros | Cons | Best For |
|--------|-----------|-----------------|------|------|----------|
| **4-way Cardinal** | N, S, E, W | 4×n | Simple, clear separation; Easy to visualize/debug | Coarse granularity; Poor for diagonal approaches | Symmetric maps, siege scenarios, base defense |
| **8-way** | N, NE, E, SE, S, SW, W, NW | 8×n | Finer spatial control; Better diagonal coverage | Larger task space; More complex direction assignment | Large open maps, circular/radial layouts |
| **Named Zones** | Designer-defined (e.g., FRONT_GATE, COURTYARD) | m×n | Semantically meaningful; Arbitrary geometry; Matches level design | Requires per-level configuration; Less generic | Asymmetric maps, story-driven encounters, complex layouts |
| **Relative** | Relative to objective (FRONT, FLANK_LEFT, FLANK_RIGHT, REAR) | 4-6×n | Tactical coherence; Adapts to objective rotation | Requires reference point; Changes if objective moves | Dynamic objectives, escort missions, moving targets |
| **Single (None)** | ALL | 1×n | Minimal complexity; No spatial overhead | Zero spatial coordination | Arena battles, abstract games, pure swarm behavior |

**Granularity Trade-offs:**

| Direction Count | Task Space | Force Distribution | Unit Density per Sector | Recommendation |
|-----------------|------------|-------------------|-------------------------|----------------|
| 1 (no spatial) | 1×n | All units same area | N/A - no sectors | Only for non-spatial games |
| 4 directions | 4×n | Forces across 4 approaches | ~125 units (for 500 total) | **Start here - sweet spot** |
| 8 directions | 8×n | Finer distribution | ~62 units per sector | Use if 400+ units total |
| 16 directions | 16×n | Very fine-grained | ~31 units per sector | Avoid - forces too fragmented |

**Rule of Thumb:** Aim for **20+ units per sector** to avoid fragmentation. With 500 total units:
- 4 directions = ~125 units/sector: Good density
- 8 directions = ~62 units/sector: Acceptable
- 16 directions = ~31 units/sector: Too sparse

**Direction Assignment Methods:**

| Method | Update Frequency | Complexity | Use Case | Example |
|--------|-----------------|------------|----------|---------|
| **Spawn-based (Static)** | Never (assigned at spawn) | O(1) | Direction doesn't change during lifetime | Unit spawns at NORTH spawn point → direction = NORTH forever |
| **Position-based (Dynamic)** | When crossing boundaries | O(1) per check | Units move between sectors | Angle from world center determines N/S/E/W |
| **Objective-relative** | When objective changes | O(1) per update | Relative to target | Unit in front of convoy → FRONT; behind → REAR |
| **Zone-based (Trigger)** | On zone entry/exit | O(1) | Designer-defined regions | Unit enters "Courtyard" zone → direction = COURTYARD |

**Implementation Comparison:**

**Spawn-based (Static):**
```
Advantages:
  + Zero runtime cost
  + Simple and predictable
  + Natural for wave-based spawning

Disadvantages:
  - Units can't change sectors
  - Poor for units that traverse the map

Best for: Spawned hordes that advance but don't circle around
```

**Position-based (Dynamic):**
```
Advantages:
  + Adapts as units move
  + Works with any spawn system
  + Enables sector transitions

Disadvantages:
  - Requires boundary checks
  - Can cause rapid switching near boundaries

Best for: Units that roam across large areas
Implementation: Check every 1-2 seconds, not every frame
```

**Design Decision Guide:**

**Choose 4-way Cardinal if:**
- First time implementing IDTA
- Map has clear N/S/E/W structure
- 100-1000 units total
- Need simple, debuggable system

**Choose 8-way if:**
- Large open maps with radial symmetry
- 500+ units (enough density per sector)
- Diagonal approaches matter tactically
- Comfortable with added complexity

**Choose Named Zones if:**
- Asymmetric, hand-crafted levels
- Specific story beats require specific locations
- Willing to configure per-level
- Zones have semantic meaning (throne room, armory, etc.)

**Choose Single/No Spatial if:**
- Arena-style single-point combat
- Position genuinely doesn't matter tactically
- Pure swarm behavior desired
- Want minimal IDTA complexity

**Spatial Coordination Examples:**

| Scenario | Direction Scheme | Result |
|----------|------------------|--------|
| Castle siege with 4 walls | 4-way Cardinal | Forces naturally attack all 4 walls simultaneously |
| Radial tower defense | 8-way | Enemies approach from all angles, not just cardinal directions |
| Story mission: "Infiltrate palace" | Named Zones (FRONT_GATE, GARDEN, SERVANT_ENTRANCE, SEWERS) | Forces assigned to story-relevant entry points |
| Protect moving convoy | Relative (FRONT, REAR, LEFT_FLANK, RIGHT_FLANK) | Guard positions relative to convoy, adapts as it moves |
| Arena boss fight | Single (ALL) | All units converge on boss, position doesn't matter |

**Common Mistakes:**

| Mistake | Problem | Solution |
|---------|---------|----------|
| Too many directions (16+) | Forces fragmented, ~15 units per sector | Use 4-8 directions max |
| Direction boundaries at key locations | Units thrash switching sectors | Place boundaries in "no-man's land" |
| Dynamic updates every frame | Excessive computation | Update every 1-2 seconds or on zone triggers |
| Directions don't match spawn distribution | Some sectors empty, others overcrowded | Align spawn points with direction scheme |

**Recommendation:**

**Start with 4-way cardinal directions.** This provides:
- Sufficient spatial variety for most games
- Clear mental model for designers
- Easy visualization/debugging
- Small task space (4×n)

Only add more directions if playtesting shows:
- Forces bunching on cardinal axes
- Diagonal approaches unused
- You have 80+ units per sector (400+ total)

Most games will never need more than 4-8 directions.

---


#### 4.2.3 Category: Capability Classification

Categories represent unit capabilities using discrete, enumerable tags. Unlike continuous attributes (armor=0.85), categories are symbolic identifiers that enable efficient O(1) task matching and create recognizable behavioral patterns.

**Category Characteristics:**

- **Discrete**: Enumerable set of symbolic tags, not numeric values
- **Multiple**: Units can have 1-4 categories simultaneously
- **Capability-focused**: Describe what units *can do*, not what they *are*
- **Game-specific**: Tailored to your tactical vocabulary
- **Designer-friendly**: Use names that match design mental models

**Granularity Trade-offs:**

| Category Count | Tactical Variety | Task Space Complexity | Designer Burden | Recommendation |
|----------------|------------------|----------------------|-----------------|----------------|
| 2-3 | Low - all MELEE units identical | Minimal (8-12 tasks) | Very simple | **Avoid** - insufficient variety |
| **5-10** | **Rich variety** | **Moderate (20-40 tasks)** | **Manageable** | **Start here - sweet spot** |
| 11-15 | Very rich | Large (44-60 tasks) | Significant | Use if proven necessary |
| 30+ | Diminishing returns | Excessive (120+ tasks) | Overwhelming | **Avoid** - unnecessary complexity |

**Rule of Thumb:** Start with 5-7 categories. Add more only when playtesting reveals missing tactical roles.

**Example Category Systems by Game Type:**

| Game Type | Suggested Categories | Rationale |
|-----------|---------------------|-----------|
| **Zombie Horde** | MELEE, FAST, TANK, EXPLOSIVE, SPITTER | Movement speed + attack variety |
| **RTS** | MELEE, RANGED, TANK, FAST, FLYING, SIEGE | Standard military unit roles |
| **Tower Defense** | FAST, SLOW, TANK, FLYING, STEALTH, SWARM | Movement types + defense bypass mechanics |
| **Alien Swarm** | MELEE, RANGED, TANK, FAST, CLIMBER, BURROWER | Combat roles + environmental traversal |
| **Fantasy Siege** | INFANTRY, ARCHER, CAVALRY, SIEGE_ENGINE, MAGE | Classic fantasy army composition |

**Generic Combat Categories:**

| Category | Tactical Role | Task Assignment Examples | Typical Stats |
|----------|---------------|-------------------------|---------------|
| MELEE | Close-quarters assault | Breach walls, assault bases, hold lines | High HP, short range |
| RANGED | Distance support | Suppressive fire, cover allies, siege support | Low HP, long range |
| TANK | Damage absorption | Lead assaults, hold chokepoints, absorb fire | Very high HP, slow |
| FAST | Mobility/flanking | Scout, flank, harass, quick strikes | Low HP, high speed |
| EXPLOSIVE | Breach/demolition | Destroy walls, suicide attacks, area denial | Single-use, high damage |
| STEALTH | Infiltration | Bypass defenses, sabotage, assassinate | Low HP, detection avoidance |

**Multi-Category Examples:**

| Unit Type | Categories | Task Matching Behavior | Design Intent |
|-----------|-----------|------------------------|---------------|
| Light Infantry | [MELEE, FAST] | Can take MELEE *or* FAST tasks | Versatile frontline unit |
| Heavy Infantry | [MELEE, TANK, SLOW] | Prefers MELEE, falls back to TANK | Durable assault unit |
| Sniper | [RANGED, SLOW] | Takes RANGED tasks | Backline support |
| Scout | [MELEE, FAST, STEALTH] | Prefers STEALTH, can do MELEE or FAST | Infiltration specialist |
| Suicide Bomber | [EXPLOSIVE, SLOW] | Takes EXPLOSIVE tasks | Breach specialist |
| Support Drone | [SUPPORT, FAST, FLYING] | Unique SUPPORT tasks | Utility unit |

**Category Design Principles:**

**1. Mutual Compatibility:**

| Compatible Combinations | Contradictory Combinations |
|-------------------------|----------------------------|
| [FAST, MELEE] | [FAST, SLOW] |
| [SLOW, TANK] | [STEALTH, EXPLOSIVE] |
| [RANGED, FLYING] | [MELEE, RANGED] (pick primary) |
| [MELEE, EXPLOSIVE] | [TANK, GLASS] |

**2. Tactical Relevance:**

| Tactically Meaningful | Non-Tactical |
|-----------------------|--------------|
| MELEE - informs assault vs support | RED - color has no tactical meaning |
| STEALTH - enables infiltration tasks | HUMANOID - appearance doesn't affect tactics |
| FLYING - bypasses ground obstacles | UNIT_TYPE_07 - opaque identifier |
| TANK - suited for frontline roles | LARGE - size alone doesn't define role |

**3. Capability-Based, Not Identity-Based:**

| Prefer Capability | Avoid Identity | When Identity is OK |
|-------------------|----------------|---------------------|
| MELEE, EXPLOSIVE | ZOMBIE, ROBOT | If all ZOMBIEs share unique tactical behavior distinct from other MELEE units |
| RANGED, STEALTH | ALIEN, DEMON | Identity = shorthand for capability set |
| TANK, SLOW | BOSS, ELITE | "ELITE" might mean "high-value tactical resource" |

**4. Designer-Friendly Naming:**

| Clear | Opaque |
|-------|--------|
| TANK, GLASS_CANNON, SCOUT | HIGH_ARMOR_LOW_SPEED_COEFFICIENT |
| BREACH_SPECIALIST | UNIT_ARCHETYPE_DELTA_3 |
| SUPPORT | BUFF_DEBUFF_UTILITY_HYBRID |

**Category vs. Continuous Attributes:**

**Traditional Utility AI (Continuous):**
```
agent.armor = 0.85
agent.speed = 0.42
agent.damage = 0.73

// Requires optimization for each agent
best_task = argmax(tasks, key=lambda t: utility(agent.stats, t))

Complexity: O(agents × tasks)
```

**IDTA Categories (Discrete):**
```
agent.categories = [TANK, SLOW, MELEE]

// Simple lookup
task = task_map[(agent.direction, TANK)]

Complexity: O(1) lookup
```

**Why Discrete Categories Win for IDTA:**

| Advantage | Explanation |
|-----------|-------------|
| **Enables enumeration** | Can precompute task for each category combination |
| **O(1) lookup** | Hash table access vs. continuous optimization |
| **Clearer semantics** | Designers think "tanks assault" not "armor > 0.7 assault" |
| **Behavioral consistency** | All TANK units behave similarly → recognizable patterns |
| **Simplified task determination** | "If MELEE → assault; if RANGED → support" vs. complex utility functions |
| **Emergent unit identity** | Players recognize "the fast guys flank, the tanks lead" |

**Primary Category Selection:**

When units have multiple categories, they query in priority order:

```
Unit: [MELEE, FAST, GLASS]
Direction: NORTH

Query process:
1. Check task_map[(NORTH, MELEE)] → if exists, use it
2. Else check task_map[(NORTH, FAST)] → if exists, use it
3. Else check task_map[(NORTH, GLASS)] → if exists, use it
4. Else fall back to default task

Result: Flexible matching - unit takes most specific task available
```

**Category Priority Examples:**

| Unit Type | Category Priority Order | Reasoning |
|-----------|------------------------|-----------|
| Light Infantry | MELEE > FAST | Combat role primary, speed secondary |
| Scout | STEALTH > FAST > MELEE | Infiltration first, fallback to speed, combat last resort |
| Tank | TANK > MELEE | Durability defines role, melee is execution method |
| Suicide Bomber | EXPLOSIVE > SLOW | Unique capability overrides mobility limitation |

**Common Mistakes:**

| Mistake | Problem | Solution |
|---------|---------|----------|
| Too few (2-3 categories) | All units in category play identically | Use 5-10 categories minimum |
| Too many (30+ categories) | Overwhelming task space, diminishing returns | Consolidate similar roles |
| Identity-based (ZOMBIE, ROBOT) | Not reusable, unclear tactical meaning | Use capability names (MELEE, FAST) |
| Numeric codes (TYPE_1, TYPE_2) | Designer confusion | Use semantic names (TANK, SCOUT) |
| Contradictory tags [FAST, SLOW] | Unclear which applies | Choose one or use relative terms |
| Single category per unit | Inflexible, can't express hybrid roles | Allow 2-4 categories per unit |

**Adding New Categories:**

**Before adding a new category, ask:**

1. **Does existing category cover this?** (FAST vs. VERY_FAST - probably just FAST)
2. **Will this create distinct tasks?** (If SNIPER gets same tasks as RANGED, don't add it)
3. **Can designers articulate the difference?** (If unclear, category is poorly defined)
4. **Does this appear 10+ times in game?** (Don't add category for single unique unit)

**Expansion Example - Zombie Horde:**

```
Initial (5 categories):
  MELEE, FAST, TANK, EXPLOSIVE, SPITTER

Playtesting reveals gap: "We need zombies that climb walls"

Add CLIMBER:
  MELEE, FAST, TANK, EXPLOSIVE, SPITTER, CLIMBER

New tasks enabled:
  NORTH + CLIMBER → SCALE_WALL
  EAST + CLIMBER → BYPASS_BARRICADE
  
Result: 6 categories, new tactical dimension
```

**Design Recommendation:**

**Start with 5-7 core categories that map to your game's tactical roles:**
1. Identify 2-3 combat styles (melee, ranged, etc.)
2. Add 2-3 movement types (fast, slow, flying, etc.)
3. Add 1-2 special roles (stealth, explosive, support, etc.)

**Validate through this test:**
- Can you clearly explain each category's tactical role in one sentence?
- Do categories enable distinct tasks that matter to gameplay?
- Can players recognize and predict category behaviors?

If yes to all three, your category system is ready.

---

#### 4.2.4 Spatial Model: Optional Tactical Context

The Spatial Model is an **optional** component that provides tactical context for task determination. Unlike Intent, Direction, and Category (which are required), the Spatial Model can be omitted entirely for simpler implementations.

**Key Insight:** Start without a Spatial Model. Add it only when task determination needs situational awareness beyond direction and category.

**Spatial Model Characteristics:**

- **Optional**: IDTA works without it (Intent + Direction + Category alone often sufficient)
- **Event-driven**: Updated when tactical situation changes, not every frame
- **Cached**: Pre-computed data structures, not real-time queries
- **Coarse**: Aggregate information, not per-agent details

**Information Types:**

| Data Type | Computational Cost | Tactical Value | When to Add |
|-----------|-------------------|----------------|-------------|
| **Target Lists** | O(1) lookup (pre-indexed) | High | Almost always useful - enables target-specific tasks |
| **Unit Counts per Direction** | O(n) scan on update | Medium | If force distribution matters for task priority |
| **Threat Assessment** | O(n) calculation | High | If difficulty varies significantly by sector |
| **Distance to Objectives** | O(1) cached | Medium | For priority/urgency decisions |
| **Terrain Features** | O(1) lookup (static) | Medium | For environment-specific tasks (CLIMBER needs walls) |
| **Player Positions** | O(players) update | Low-Medium | Usually covered by target lists |

**Start Minimal, Expand as Needed:**

**Phase 1 - No Spatial Model (Simplest):**
```
Task = f(Intent, Direction, Category)

Example:
  DESTROY_MAIN_BASE + NORTH + MELEE → ASSAULT_BASE
  DESTROY_MAIN_BASE + NORTH + RANGED → SUPPORT_ASSAULT
  
Sufficient for: Many scenarios where intent + position + capability determine task
```

**Phase 2 - Add Target Lists:**
```
Task = f(Intent, Direction, Category, Targets)

Example:
  DESTROY_PLAYER_ASSETS + NORTH + MELEE + target=checkpoint_3 → ASSAULT_CHECKPOINT(checkpoint_3)
  DESTROY_PLAYER_ASSETS + SOUTH + MELEE + target=barricade_1 → DESTROY_BARRICADE(barricade_1)
  
Value: Tasks reference specific objectives instead of generic targets
```

**Phase 3 - Add Context (If Needed):**
```
Task = f(Intent, Direction, Category, Targets, ThreatLevel, UnitCount)

Example:
  DEFEND_CHECKPOINTS + NORTH + MELEE + threat=HIGH → REINFORCE_NORTH
  DEFEND_CHECKPOINTS + SOUTH + MELEE + threat=LOW → PATROL_SOUTH
  
Value: Task priority/type adapts to local situation
```

**Target Lists - The Most Useful Spatial Data:**

Target lists map directions to relevant objectives:

| Direction | Targets | Task Assignment Impact |
|-----------|---------|----------------------|
| NORTH | [main_base, turret_1, turret_2] | NORTH units attack main_base (highest priority target) |
| SOUTH | [checkpoint_3, barricade_5] | SOUTH units attack checkpoint_3 |
| EAST | [player_spawn, ammo_depot] | EAST units attack ammo_depot |
| WEST | [] (no targets) | WEST units idle or reassigned |

**Construction Cost:** O(targets) to build, O(1) to query

**Update Frequency:** When targets created/destroyed (event-driven)

**Example Use:**
```
Intent: DESTROY_PLAYER_ASSETS
Direction: NORTH
Category: MELEE
Target List (NORTH): [checkpoint_A, turret_3, barricade_7]

Task Determination:
  Select highest-priority target from NORTH list → checkpoint_A
  Result: ASSAULT_CHECKPOINT(target=checkpoint_A, priority=HIGH)
```

**Threat Assessment - Difficulty Scaling:**

Threat levels enable adaptive task assignment:

| Threat Level | Calculation | Task Impact | Example |
|--------------|-------------|-------------|---------|
| **LOW** | Few defenders, weak firepower | Aggressive tasks, small forces | "10 defenders in NORTH → patrol aggressively" |
| **MEDIUM** | Balanced opposition | Standard assault tasks | "50 defenders in SOUTH → standard assault" |
| **HIGH** | Heavy defenses, dangerous | Cautious tasks, overwhelming force | "200 defenders + turrets in EAST → massed assault only" |
| **CRITICAL** | Overwhelming player advantage | Retreat/avoid tasks | "Player superweapon active → retreat from area" |

**Threat Calculation Example:**
```
Threat = f(defender_count, firepower, fortifications)

Simple formula:
  threat_score = defenders * 2 + turret_count * 10 + wall_hp / 100
  
  If threat_score < 50: LOW
  If 50 <= threat_score < 150: MEDIUM  
  If 150 <= threat_score < 300: HIGH
  If threat_score >= 300: CRITICAL
```

**Task Assignment by Threat:**
```
NORTH sector threat: HIGH

MELEE units in NORTH:
  Without threat data: ASSAULT_BASE (frontal assault → suicide)
  With threat data: WAIT_FOR_REINFORCEMENTS or PROBING_ATTACK
  
Result: Adaptive behavior based on tactical situation
```

**Unit Count Distribution:**

Track how many agents are assigned to each direction:

| Direction | Unit Count | Utilization | Action |
|-----------|-----------|-------------|--------|
| NORTH | 180 units | Overcrowded | Some units reassigned or split into sub-tasks |
| SOUTH | 120 units | Balanced | Normal task assignment |
| EAST | 45 units | Thin | Priority boost for critical tasks |
| WEST | 5 units | Critically thin | Avoid assigning difficult tasks |

**Use Case:** Prevent all forces from converging on one sector while others are undefended.

**Without Unit Count Data:**
```
All spawn in NORTH → all assault NORTH → SOUTH/EAST/WEST unattacked
```

**With Unit Count Data:**
```
NORTH has 300 units (sufficient) → further assignments redirected to SOUTH/EAST/WEST
Result: Natural force distribution
```

**Distance to Objectives:**

Pre-computed distances enable urgency-based prioritization:

| Objective | Distance (NORTH units) | Distance (SOUTH units) | Assignment |
|-----------|----------------------|----------------------|------------|
| Main Base | 150m | 300m | NORTH units get higher priority for main base assault |
| Checkpoint A | 200m | 80m | SOUTH units assigned to checkpoint A |

**Cached at task determination time** - not queried per-agent.

**Terrain Features (Static Spatial Model):**

Some tasks require specific environmental features:

| Direction | Terrain Features | Enabled Tasks |
|-----------|-----------------|---------------|
| NORTH | [Wall, ClimbableWall] | CLIMBER → SCALE_WALL |
| SOUTH | [Sewer_Entrance] | STEALTH → INFILTRATE_SEWERS |
| EAST | [Open_Field] | FAST → FLANK_THROUGH_FIELD |
| WEST | [Narrow_Canyon] | TANK → HOLD_CHOKEPOINT |

**Static data** - loaded with level, no runtime updates needed.

**Spatial Model Update Triggers:**

| Event | What to Update | Frequency | Cost |
|-------|---------------|-----------|------|
| Target destroyed | Remove from target lists | Per destruction | O(1) |
| New target spawned | Add to relevant direction's list | Per spawn | O(1) |
| Major player action | Recalculate threat levels | Every 10-30s or on event | O(n) |
| Wave spawn | Recompute unit distribution | Per wave | O(n) |
| Intent change | Full spatial model refresh | Every 30-300s | O(n) |

**Anti-Pattern:** Updating spatial model every frame → defeats O(m+n) advantage

**Correct Pattern:** Event-driven updates, cached results

**Design Decision: When to Add Spatial Model Components**

| Add If... | Don't Add If... |
|-----------|----------------|
| Multiple targets per direction need prioritization | Only one target exists |
| Difficulty varies significantly by sector | Uniform difficulty across map |
| Force distribution matters (avoid overcrowding) | Any distribution works equally well |
| Tasks require environmental features | All areas functionally identical |
| Adaptive behavior improves gameplay | Fixed behavior patterns sufficient |

**Minimal IDTA (No Spatial Model):**

Many games work perfectly fine with just Intent + Direction + Category:

```
Zombie horde attacking fortified base:
  Intent: DESTROY_MAIN_BASE
  4 Directions: N, S, E, W  
  5 Categories: MELEE, FAST, TANK, EXPLOSIVE, SPITTER
  
  Task Space: 20 tasks (4 × 5)
  
  NORTH + MELEE → ASSAULT_NORTH_WALL
  NORTH + EXPLOSIVE → BREACH_NORTH_GATE
  SOUTH + MELEE → ASSAULT_SOUTH_WALL
  ... (18 more tasks)
  
No spatial model needed - direction already provides spatial context
```

**Common Spatial Model Anti-Patterns:**

| Anti-Pattern | Why It's Wrong | Correct Approach |
|--------------|----------------|------------------|
| Per-agent pathfinding in spatial model | Breaks O(m+n) complexity | Operational layer handles pathfinding |
| Real-time LOS queries | Too expensive | Pre-compute visibility zones or omit |
| Continuous attribute optimization | Can't enumerate tasks | Use discrete threat levels (LOW/MED/HIGH) |
| Frame-by-frame updates | Unnecessary computation | Event-driven updates only |
| Storing individual agent states | Defeats broadcast model | Store aggregate/statistical data only |

**Implementation Recommendation:**

**Step 1:** Implement IDTA without any spatial model
- Intent + Direction + Category only
- Verify basic functionality

**Step 2:** Add target lists if multiple objectives exist
- Maps directions to targets
- Enables target-specific tasks

**Step 3:** Evaluate need for additional context
- Playtest: Does behavior feel adaptive enough?
- If yes: Stop here
- If no: Add threat assessment or unit distribution

**Step 4:** Add terrain features only if tasks require them
- CLIMBER category needs walls
- STEALTH category needs infiltration routes
- Otherwise omit

**Most games stop at Step 2** (target lists only). Full spatial model is rarely necessary.

---

### 4.3 Event-Driven Updates and Task Specificity

IDTA's efficiency stems from computing tasks only when the tactical situation changes, not every frame. Task recomputation runs **asynchronously** on a separate thread, eliminating frame rate implications and creating organic unit behavior as updates propagate over multiple frames.

**Core Principle:** Task assignments remain stable until events invalidate them. Updates occur asynchronously - units receive new tasks over several frames, not simultaneously.

**Synchronous vs. Asynchronous Execution:**

| Approach | Where It Runs | Frame Impact | Unit Behavior | IDTA Uses |
|----------|--------------|--------------|---------------|-----------|
| **Synchronous** | Main thread, blocks frame | Must complete in 16.67ms | All units switch tasks same frame | Creates frame spikes |
| **Asynchronous** | Background thread | Zero frame impact | Units switch over 2-5 frames | IDTA model |

**Async Execution Benefits:**

| Benefit | Explanation | Player Impact |
|---------|-------------|---------------|
| **No frame spikes** | Recomputation happens on background thread | Smooth 60 FPS even during task updates |
| **Organic propagation** | Units receive updates in random order over frames | Natural, staggered behavior changes |
| **Computation time irrelevant** | 4ms or 40ms, doesn't matter for frame rate | Can use more sophisticated task determination |
| **Eliminates batching complexity** | No need to batch events or defer updates | Simpler implementation |

**How Async Propagation Creates Organic Behavior:**

```
Frame 0: INTENT_CHANGED event triggered (HARASS → DESTROY_MAIN_BASE)
         Background thread begins task recomputation (4ms)

Frame 1: Recomputation completes, new tasks available
         Units 1-150 query task, receive ASSAULT_MAIN_BASE
         Units 151-500 still executing old HARASS tasks

Frame 2: Units 151-320 query task, receive ASSAULT_MAIN_BASE
         Units 321-500 still executing old tasks

Frame 3: Units 321-500 query task, receive ASSAULT_MAIN_BASE
         All units now updated

Result: Forces transition over 3 frames, creating wave-like behavioral shift
        Instead of robotic simultaneous switching
```

---

### 4.3.1 Task Specificity Hierarchy

IDTA uses a **hierarchical fallback system** where tasks can be defined at multiple specificity levels. More specific assignments override less specific ones.

**Specificity Levels (Most to Least Specific):**

```
1. Direction + Category         (e.g., north, melee)       ← Most specific
2. Direction                    (e.g., north)              ← Broad directive
3. Global                       (all agents)               ← Default fallback
```

**Resolution Order:**

When an agent queries for a task, IDTA checks in order of specificity:

```
Agent: direction=NORTH, category=MELEE

1. Check: (north, melee) → if found, use it
2. Else check: (north) → if found, use it  
3. Else check: (global) → if found, use it
4. Else: No task assigned
```

**Example - Broad Directive with Specific Exceptions:**

```
Assignments:
  north → attack_base                  // All north units attack base
  north, ranged → support_south        // Except ranged, they support south
  north, explosive → breach_wall       // Except explosive, they breach wall

Resolution:
  Agent (north, melee):
    1. Check (north, melee) → not found
    2. Check (north) → attack_base

  Agent (north, ranged):
    1. Check (north, ranged) → support_south

  Agent (north, explosive):
    1. Check (north, explosive) → breach_wall

  Agent (north, tank):
    1. Check (north, tank) → not found
    2. Check (north) → attack_base

Result: 
  - ranged and explosive have specific tasks
  - melee, tank, and all other categories fall back to "attack_base"
```

**This is efficient:** Define broad behavior once, override only where needed.

---

### 4.3.2 NO_TASK: Removing Specific Assignments

**NO_TASK** is not "do nothing" - it's **"remove this specific assignment and fall back to the next level."**

**Purpose:** Override a specific combination to force fallback to broader rule.

**Use Case - Simplifying Task Assignments:**

```
Initial state:
  north, melee → seek_and_destroy
  north, ranged → seek_and_destroy
  north, tank → seek_and_destroy
  north, fast → seek_and_destroy
  // 10 categories × same task = repetitive

Simplified with NO_TASK:
  north → seek_and_destroy            // Broad directive
  north, melee → NO_TASK              // Remove specific, use north directive
  north, ranged → NO_TASK             // Remove specific, use north directive
  north, tank → NO_TASK               // Remove specific, use north directive
  north, fast → NO_TASK               // Remove specific, use north directive

Better yet, just don't assign specifics at all:
  north → seek_and_destroy            // All categories automatically fall back

Result: One assignment instead of 10
```

**Use Case - Changing Strategy:**

```
Old strategy:
  north, small_melee → patrol_perimeter

New strategy - general assault:
  north → attack_base                 // Broad: everyone attacks base
  north, small_melee → NO_TASK        // Remove old specific assignment

Resolution for small_melee:
  1. Check (north, small_melee) → NO_TASK (skip this level)
  2. Fallback to (north) → attack_base

Result: small_melee now attacks base (via fallback)
```

**Use Case - Specific Overrides with General Fallback:**

```
Task assignments:
  north → attack_base                 // Default: all north attack base
  north, ranged → support_south       // Override: ranged support south instead
  north, explosive → NO_TASK          // Previously had specific task, now removed

Agent resolution:
  (north, melee):     attack_base     // Fallback to direction-level
  (north, ranged):    support_south   // Specific override
  (north, tank):      attack_base     // Fallback to direction-level
  (north, explosive): attack_base     // NO_TASK → fallback to direction-level
  (north, fast):      attack_base     // Fallback to direction-level
```

**NO_TASK Semantics:**

| Assignment | Meaning | Agent Behavior |
|------------|---------|----------------|
| `north, melee → attack_base` | Specific task assigned | Execute attack_base |
| `north, melee → NO_TASK` | No specific task, fall back | Check (north) level next |
| `north, melee` not assigned at all | No specific task, fall back | Check (north) level next |

**Difference between NO_TASK and "not assigned":**

- **Not assigned**: Never had a specific assignment, naturally falls back
- **NO_TASK**: Explicitly remove a previous assignment, force fallback

**Why use NO_TASK?**
- To override a previous specific assignment during strategy changes
- To explicitly document "this combination intentionally has no specific task"
- To remove tasks without deleting assignment records (useful for debugging/logging)

**Practical Application:**

```
Event: Wall breached in north

Old assignments:
  north → attack_base
  north, explosive → breach_wall      // Breach task no longer needed

Update:
  north → rush_interior               // Update general directive
  north, explosive → NO_TASK          // Remove breach task, use general directive

Result:
  - All north units (including explosive) now rush interior
  - Explosive units fall back to direction-level task
  - One assignment change (north → rush_interior) affects all categories
  - NO_TASK for explosive removes obsolete specific task
```

---

### 4.3.3 Event Types and Granularity

The key to effective IDTA is **event granularity** - events must be meaningful enough to justify task recomputation.

| Event Granularity | Trigger Frequency | Problem | Correct Approach |
|-------------------|------------------|---------|------------------|
| **Too Fine** | Every second, per-unit changes | Task thrashing, units never commit | "Unit took damage" → recompute |
| **Appropriate** | 10-60 seconds, significant changes | Stable tasks with timely updates | "Breach detected" → recompute |
| **Too Coarse** | Rarely, only major milestones | Units unresponsive to changes | Only on intent change (every 5 min) |

**Event Types:**

| Event Type | What Changed | Recomputation Scope | Typical Frequency | Async Cost |
|------------|-------------|-------------------|-------------------|------------|
| **INTENT_CHANGED** | Strategic objective | Global + all directions | Every 30-300s | 2-5ms (doesn't matter - async) |
| **TARGET_DESTROYED** | Objective eliminated | Affected directions | Per destruction | 0.5-2ms |
| **DIRECTION_EVENT** | Sector-specific change | Single direction tasks | Every 10-60s per sector | 0.5-1ms |
| **SPATIAL_UPDATE** | Threat/context changed | Changed directions | Every 15-30s | 1-3ms |

**Since updates are async, computation cost is irrelevant to frame rate** - only event frequency matters for behavior quality.

**Event Trigger Guidelines:**

**Events That Justify Recomputation:**

| Event | Why It Matters | Task Impact | Example |
|-------|---------------|-------------|---------|
| Intent change | Strategic objective changed | Update global + direction tasks | HARASS → DESTROY_MAIN_BASE |
| Target destroyed | Current objective gone | Remove target-specific tasks | Main base destroyed |
| Breach detected | New tactical opportunity | Add/modify breach-specific tasks | Wall breached in NORTH |
| Threat level change (major) | Sector difficulty shifted significantly | Adjust direction-level tasks | NORTH threat: LOW → HIGH |
| Wave spawn | Force composition changed | May add category-specific tasks | FLYING units introduced |

**Events That Cause Thrashing (Too Fine):**

| Anti-Pattern | Why It's Wrong | Consequence | Correct Approach |
|--------------|----------------|-------------|------------------|
| Unit takes damage | Per-unit, per-second | Constant recomputation, thrashing | Aggregate: threat level change |
| Target health changed | Continuous updates | Units constantly re-evaluate | Only on target destroyed |
| Unit position changed | Per-move, hundreds per second | Overwhelming event spam | Use direction zones, update on boundary cross only |
| Individual unit destroyed | Per death | Too granular | Aggregate: force strength threshold |

**Event Granularity Rule:**

> **An event should represent a change that would cause a human commander to issue new orders.**

- Would a commander care that one soldier took damage? No → Don't trigger event
- Would a commander care that a wall was breached? Yes → Trigger event

---

### 4.3.4 Task Assignment Patterns

**Pattern 1: Broad Directive (Most Common)**

```
Assignments:
  north → attack_base

All north units attack base, regardless of category
Minimal assignments, maximum coverage
```

**Pattern 2: Broad Directive + Specific Exceptions**

```
Assignments:
  north → attack_base                 // Default for all
  north, ranged → support_south       // Exception
  north, explosive → breach_wall      // Exception

Most units follow general rule, specialists have specific tasks
```

**Pattern 3: Transitioning Strategies with NO_TASK**

```
Old strategy:
  north, melee → patrol
  north, ranged → patrol
  north, tank → patrol

New strategy (all assault):
  north → assault_base                // Broad directive
  north, melee → NO_TASK              // Remove old specific tasks
  north, ranged → NO_TASK
  north, tank → NO_TASK

Alternative (cleaner):
  north → assault_base                // Just assign broad directive
  // Don't bother with NO_TASK, fallback happens automatically

NO_TASK useful if you need to explicitly track "removed this assignment"
```

**Pattern 4: Direction-Specific Distribution**

```
Assignments:
  north → attack_main_gate
  south → attack_side_entrance
  east → flank_through_field
  west → NO_TASK                      // No targets west, fall back to global

  global → patrol_spawn               // Default behavior

Agents:
  (north, melee): attack_main_gate
  (south, tank): attack_side_entrance
  (east, fast): flank_through_field
  (west, melee): patrol_spawn         // Falls back to global
```

**Pattern 5: Layered Specificity**

```
Assignments:
  global → seek_and_destroy           // Default: everyone hunts

  north → attack_base                 // North sector: focus on base
  north, ranged → support_south       // North ranged: help south instead

  south → defend_checkpoint           // South sector: defensive
  south, melee → NO_TASK              // South melee: fall back to "attack_base"? No, to "defend_checkpoint"

Wait, this is wrong. Let me fix:

  south, melee → NO_TASK falls back to (south) which is "defend_checkpoint"

So south melee defends checkpoint (correct fallback)

If you wanted south melee to do global task:
  south → defend_checkpoint
  south, melee → NO_TASK              // Falls back to (south) = defend_checkpoint
  
You can't skip a level. Fallback goes:
  (direction, category) → (direction) → (global)

Each level either has a task or doesn't. NO_TASK at (direction, category) 
just means "skip this level, check next level"
```

**Correct Layered Example:**

```
Assignments:
  global → patrol                     // Default: patrol

  north → attack_base                 // North: everyone attacks base
  south → defend_checkpoint           // South: everyone defends

  north, ranged → support_south       // North ranged exception: help south
  south, explosive → breach_north     // South explosive exception: help north breach

Resolution:
  (north, melee):     attack_base         // (north)
  (north, ranged):    support_south       // (north, ranged)
  (north, tank):      attack_base         // (north)
  
  (south, melee):     defend_checkpoint   // (south)
  (south, explosive): breach_north        // (south, explosive)
  (south, ranged):    defend_checkpoint   // (south)
  
  (east, melee):      patrol              // (global) - no east assigned
  (west, tank):       patrol              // (global) - no west assigned
```

---

### 4.3.5 Update Propagation Timeline

**Example: Main base destroyed**

```
T+0ms:   TARGET_DESTROYED event fires
T+0ms:   Background thread starts task recomputation
         Remove "attack_main_base" tasks
         Update assignments:
           north → attack_checkpoint_3
           south → attack_checkpoint_1
           
T+3ms:   Recomputation completes (on background thread)
         New tasks published to shared memory

Frame 1: 120 agents query task → receive new checkpoint tasks
Frame 2: 180 agents query task → receive new checkpoint tasks  
Frame 3: 140 agents query task → receive new checkpoint tasks
Frame 4: 60 agents query task → receive new checkpoint tasks

Total propagation: 4 frames (~67ms at 60 FPS)
Frame rate impact: ZERO (recomputation was async)
Visual result: Forces transition organically, not robotically
```

---

### 4.3.6 Task Assignment Efficiency

**Traditional Approach (Per-Category Assignments):**

```
Intent: All north units attack base

Assignments needed:
  north, melee → attack_base
  north, ranged → attack_base
  north, tank → attack_base
  north, fast → attack_base
  north, explosive → attack_base
  north, stealth → attack_base
  north, flying → attack_base
  // ... 10 categories = 10 assignments
```

**IDTA Hierarchical Approach:**

```
Intent: All north units attack base

Assignments needed:
  north → attack_base
  // 1 assignment, all categories automatically fall back
```

**Assignment Count Comparison:**

| Scenario | Traditional (Specific) | IDTA Hierarchical | Reduction |
|----------|----------------------|-------------------|-----------|
| All north attack base | 10 assignments (per category) | 1 assignment (direction) | 90% fewer |
| All north attack, except ranged support south | 10 assignments | 2 assignments | 80% fewer |
| Each direction different task | 40 assignments (4 dir × 10 cat) | 4 assignments | 90% fewer |
| Each direction different, 2 exceptions per direction | 40 assignments | 12 assignments (4 dir + 8 exceptions) | 70% fewer |

**Benefit:** Drastically fewer assignments to manage, easier to reason about strategy.

---

### 4.3.7 Event Frequency Recommendations

| Event Category | Minimum Interval | Rationale |
|----------------|-----------------|-----------|
| **Intent changes** | 30 seconds | Strategic objectives evolve slowly |
| **Direction events** | 10 seconds per direction | Tactical situations change moderately |
| **Target destruction** | Immediate | Critical info, agents need new targets |
| **Spatial updates** | 15 seconds | Context accumulates gradually |

**Anti-thrashing rule:** No event type fires more than once per 5-10 seconds (except target destruction).

---

### 4.3.8 Design Recommendations

1. **Run task determination on background thread** - eliminates frame rate concerns
2. **Use hierarchical assignments** - direction-level for broad rules, specific for exceptions
3. **NO_TASK removes specific assignments** - forces fallback to less specific level
4. **Trigger events for significant changes only** - not per-unit state changes
5. **Enforce minimum event intervals** - 5-10 second cooldown per event type
6. **Embrace organic propagation** - units updating over 3-5 frames looks natural

**The async + hierarchical model simplifies everything:**
- Event fires → background thread computes → agents read when ready → organic propagation
- Broad directives cover most cases → specific assignments only for exceptions
- NO_TASK explicitly removes specifics → clean fallback behavior

---

### 4.4 Autonomous Agent Matching

Agents autonomously query the IDTA system for tasks using a **hierarchical fallback mechanism**. Agents check multiple specificity levels until a task is found, enabling broad directives with specific exceptions.

**Core Query Mechanism:**

```
Agent has: direction, categories[1-4]

Query for task:
  1. Check (direction, primary_category) → if found and not NO_TASK, use it
  2. Else check (direction) → if found and not NO_TASK, use it
  3. Else check (global) → if found, use it
  4. Else no task assigned
```

**Query Cost: O(k)** where k = specificity levels (typically 2-3) → effectively O(1).

---

### 4.4.1 Hierarchical Query Resolution

**Example 1: Simple Fallback**

```
Assignments:
  north → attack_base

Agent: direction=NORTH, category=MELEE

Query process:
  1. Check (north, melee) → not found
  2. Check (north) → attack_base

Result: Agent executes attack_base (via direction-level fallback)
```

**Example 2: Specific Override**

```
Assignments:
  north → attack_base
  north, ranged → support_south

Agent: direction=NORTH, category=RANGED

Query process:
  1. Check (north, ranged) → support_south

Result: Agent executes support_south (specific assignment wins)
```

**Example 3: NO_TASK Fallback**

```
Assignments:
  north → attack_base
  north, melee → NO_TASK        // Explicitly removed

Agent: direction=NORTH, category=MELEE

Query process:
  1. Check (north, melee) → NO_TASK (skip this level)
  2. Check (north) → attack_base

Result: Agent executes attack_base (NO_TASK forced fallback)
```

**Example 4: Multi-Level Fallback**

```
Assignments:
  global → patrol
  north → attack_base
  north, ranged → support_south

Agent: direction=NORTH, category=TANK

Query process:
  1. Check (north, tank) → not found
  2. Check (north) → attack_base

Agent: direction=EAST, category=MELEE

Query process:
  1. Check (east, melee) → not found
  2. Check (east) → not found
  3. Check (global) → patrol

Result: 
  - NORTH agents fall back to direction-level (attack_base)
  - EAST agents fall back to global (patrol) - no direction assignment
```

---

### 4.4.2 Multi-Category Units

Units with multiple categories query each category in priority order:

| Unit Type | Category Priority | Query Sequence |
|-----------|------------------|----------------|
| Light Infantry | [MELEE, FAST] | Try MELEE first, then FAST |
| Scout | [STEALTH, FAST, MELEE] | Try STEALTH, then FAST, then MELEE |
| Heavy Infantry | [TANK, MELEE] | Try TANK first, then MELEE |
| Support Drone | [SUPPORT, FLYING] | Try SUPPORT first, then FLYING |

**Multi-Category Query Algorithm:**

```
for category in agent.categories_by_priority:
    task = query_task_hierarchical(direction, category)
    if task != NO_TASK and task != NOT_FOUND:
        return task

return query_task_hierarchical(direction, None)  // Try direction-only
```

**Example: Scout with Multiple Categories**

```
Assignments:
  north → attack_base
  north, stealth → infiltrate_sewers
  north, fast → NO_TASK

Agent: direction=NORTH, categories=[STEALTH, FAST, MELEE]

Query process:
  Category 1 (STEALTH):
    1. Check (north, stealth) → infiltrate_sewers

Result: Execute infiltrate_sewers (first category matched)
```

**Example: Light Infantry Fallback**

```
Assignments:
  north → attack_base
  north, fast → NO_TASK        // Previously had specific task, now removed

Agent: direction=NORTH, categories=[MELEE, FAST]

Query process:
  Category 1 (MELEE):
    1. Check (north, melee) → not found
    2. Check (north) → attack_base

Result: Execute attack_base (MELEE category fell back to direction-level)

Note: Never tries FAST category because MELEE already found a task
```

**Example: All Categories Return NO_TASK**

```
Assignments:
  north → attack_base
  north, melee → NO_TASK
  north, fast → NO_TASK

Agent: direction=NORTH, categories=[MELEE, FAST]

Query process:
  Category 1 (MELEE):
    1. Check (north, melee) → NO_TASK (skip)
    2. Check (north) → attack_base

Result: Execute attack_base (both categories had NO_TASK, fell back to direction)
```

---

### 4.4.3 Query Implementation Patterns

**Pattern 1: Category-First (Standard)**

Try each category in priority order, fall back hierarchically:

```
function QueryTask(agent):
    for category in agent.categories:
        // Try specific (direction, category)
        task = task_map.get(agent.direction, category)
        if task exists and task != NO_TASK:
            return task
            
        // Try direction-level
        task = task_map.get(agent.direction)
        if task exists and task != NO_TASK:
            return task
    
    // Try global
    task = task_map.get(global)
    if task exists:
        return task
        
    return DEFAULT_IDLE_TASK
```

**Pattern 2: Full Hierarchy per Category**

For each category, check all hierarchy levels before trying next category:

```
function QueryTask(agent):
    for category in agent.categories:
        // Full hierarchy for this category
        task = CheckHierarchy(agent.direction, category)
        if task != NOT_FOUND:
            return task
    
    return DEFAULT_IDLE_TASK

function CheckHierarchy(direction, category):
    // Level 1: (direction, category)
    task = task_map.get(direction, category)
    if task exists and task != NO_TASK:
        return task
    if task == NO_TASK:
        // Explicitly skip to next level
        pass
    
    // Level 2: (direction)
    task = task_map.get(direction)
    if task exists and task != NO_TASK:
        return task
    
    // Level 3: (global)
    task = task_map.get(global)
    if task exists:
        return task
    
    return NOT_FOUND
```

Both patterns work - choose based on desired behavior when category-specific NO_TASK exists.

---

### 4.4 Autonomous Agent Matching

Agents autonomously query the IDTA system for tasks using a **hierarchical fallback mechanism**. Agents check multiple specificity levels until a task is found, enabling broad directives with specific exceptions.

**Core Query Mechanism:**

```
Agent has: direction, categories[1-4]

Query for task:
  1. Check (direction, primary_category) → if found and not NO_TASK, use it
  2. Else check (direction) → if found and not NO_TASK, use it
  3. Else check (global) → if found, use it
  4. Else no task assigned
```

**Query Cost: O(k)** where k = specificity levels (typically 2-3) → effectively O(1).

---

### 4.4.1 Hierarchical Query Resolution

**Example 1: Simple Fallback**

```
Assignments:
  north → attack_base

Agent: direction=NORTH, category=MELEE

Query process:
  1. Check (north, melee) → not found
  2. Check (north) → attack_base

Result: Agent executes attack_base (via direction-level fallback)
```

**Example 2: Specific Override**

```
Assignments:
  north → attack_base
  north, ranged → support_south

Agent: direction=NORTH, category=RANGED

Query process:
  1. Check (north, ranged) → support_south

Result: Agent executes support_south (specific assignment wins)
```

**Example 3: NO_TASK Fallback**

```
Assignments:
  north → attack_base
  north, melee → NO_TASK        // Explicitly removed

Agent: direction=NORTH, category=MELEE

Query process:
  1. Check (north, melee) → NO_TASK (skip this level)
  2. Check (north) → attack_base

Result: Agent executes attack_base (NO_TASK forced fallback)
```

**Example 4: Multi-Level Fallback**

```
Assignments:
  global → patrol
  north → attack_base
  north, ranged → support_south

Agent: direction=NORTH, category=TANK

Query process:
  1. Check (north, tank) → not found
  2. Check (north) → attack_base

Agent: direction=EAST, category=MELEE

Query process:
  1. Check (east, melee) → not found
  2. Check (east) → not found
  3. Check (global) → patrol

Result: 
  - NORTH agents fall back to direction-level (attack_base)
  - EAST agents fall back to global (patrol) - no direction assignment
```

---

### 4.4.2 Multi-Category Units

Units with multiple categories query each category in priority order:

| Unit Type | Category Priority | Query Sequence |
|-----------|------------------|----------------|
| Light Infantry | [MELEE, FAST] | Try MELEE first, then FAST |
| Scout | [STEALTH, FAST, MELEE] | Try STEALTH, then FAST, then MELEE |
| Heavy Infantry | [TANK, MELEE] | Try TANK first, then MELEE |
| Support Drone | [SUPPORT, FLYING] | Try SUPPORT first, then FLYING |

**Multi-Category Query Algorithm:**

```
for category in agent.categories_by_priority:
    task = query_task_hierarchical(direction, category)
    if task != NO_TASK and task != NOT_FOUND:
        return task

return query_task_hierarchical(direction, None)  // Try direction-only
```

**Example: Scout with Multiple Categories**

```
Assignments:
  north → attack_base
  north, stealth → infiltrate_sewers
  north, fast → NO_TASK

Agent: direction=NORTH, categories=[STEALTH, FAST, MELEE]

Query process:
  Category 1 (STEALTH):
    1. Check (north, stealth) → infiltrate_sewers

Result: Execute infiltrate_sewers (first category matched)
```

**Example: Light Infantry Fallback**

```
Assignments:
  north → attack_base
  north, fast → NO_TASK        // Previously had specific task, now removed

Agent: direction=NORTH, categories=[MELEE, FAST]

Query process:
  Category 1 (MELEE):
    1. Check (north, melee) → not found
    2. Check (north) → attack_base

Result: Execute attack_base (MELEE category fell back to direction-level)

Note: Never tries FAST category because MELEE already found a task
```

**Example: All Categories Return NO_TASK**

```
Assignments:
  north → attack_base
  north, melee → NO_TASK
  north, fast → NO_TASK

Agent: direction=NORTH, categories=[MELEE, FAST]

Query process:
  Category 1 (MELEE):
    1. Check (north, melee) → NO_TASK (skip)
    2. Check (north) → attack_base

Result: Execute attack_base (both categories had NO_TASK, fell back to direction)
```

---

### 4.4.3 Query Implementation Patterns

**Pattern 1: Category-First (Standard)**

Try each category in priority order, fall back hierarchically:

```
function QueryTask(agent):
    for category in agent.categories:
        // Try specific (direction, category)
        task = task_map.get(agent.direction, category)
        if task exists and task != NO_TASK:
            return task
            
        // Try direction-level
        task = task_map.get(agent.direction)
        if task exists and task != NO_TASK:
            return task
    
    // Try global
    task = task_map.get(global)
    if task exists:
        return task
        
    return DEFAULT_IDLE_TASK
```

**Pattern 2: Full Hierarchy per Category**

For each category, check all hierarchy levels before trying next category:

```
function QueryTask(agent):
    for category in agent.categories:
        // Full hierarchy for this category
        task = CheckHierarchy(agent.direction, category)
        if task != NOT_FOUND:
            return task
    
    return DEFAULT_IDLE_TASK

function CheckHierarchy(direction, category):
    // Level 1: (direction, category)
    task = task_map.get(direction, category)
    if task exists and task != NO_TASK:
        return task
    if task == NO_TASK:
        // Explicitly skip to next level
        pass
    
    // Level 2: (direction)
    task = task_map.get(direction)
    if task exists and task != NO_TASK:
        return task
    
    // Level 3: (global)
    task = task_map.get(global)
    if task exists:
        return task
    
    return NOT_FOUND
```

Both patterns work - choose based on desired behavior when category-specific NO_TASK exists.

---

### 4.4.4 Task Switching: Trust the Broadcast

**Core Principle:** IDTA broadcasts new tasks only when the tactical situation genuinely changes. When a new task appears, switch to it immediately - no evaluation needed.

**Why No Complexity Is Needed:**

| Traditional AI Problem | IDTA Solution |
|----------------------|---------------|
| Agents re-evaluate goals every frame → thrashing | Tasks change rarely (every 10-60s on events) |
| Need hysteresis to prevent switching | Tasks only change when tactically meaningful |
| Need priority comparison | New task broadcast = commander issued new orders |
| Need cooldowns to enforce commitment | Event frequency naturally enforces commitment (10-60s) |

**Military Analogy:**

| Scenario | Traditional AI | IDTA |
|----------|---------------|------|
| Commander issues order | Soldier debates: "Is this better than what I'm doing?" | Soldier executes immediately |
| No new orders | Soldier keeps re-evaluating (wasted effort) | Soldier continues current task |
| New urgent order | Soldier applies complex priority logic | Soldier switches immediately |

**IDTA switching logic is trivial:**

```
current_task = attack_checkpoint_3
new_task = QueryTask(direction, category)

if new_task != current_task:
    current_task = new_task
    // Start executing new task
```

**That's it. No priority checks, no hysteresis, no cooldowns.**

**Why This Works:**

1. **Tasks change rarely** - Background thread recomputes only on events (every 10-60s)
2. **Changes are meaningful** - Events triggered only for significant tactical shifts
3. **No thrashing by design** - Event granularity prevents rapid task changes
4. **Organic commitment** - 10-60s between task changes naturally enforces commitment
5. **Commander trust** - If tactical layer broadcast new task, it's important

**Task Change Frequency Analysis:**

```
Typical scenario:
  T+0s:   Agent queries → attack_base
  T+0.1s: Agent queries → attack_base (same)
  T+0.2s: Agent queries → attack_base (same)
  ...
  T+30s:  Event: breach detected → background thread recomputes
  T+30.1s: Agent queries → rush_through_breach (NEW)
  T+30.2s: Agent queries → rush_through_breach (same)
  T+30.3s: Agent queries → rush_through_breach (same)
  ...
  
Result: 
  - Thousands of queries return same task
  - One query returns new task (tactical situation changed)
  - Agent switches immediately - this is a genuine new order
```

**Special Cases (Only Two):**

| Case | Action | Reason |
|------|--------|--------|
| **Task completed** | Query new task immediately | Current objective achieved, need new directive |
| **Task impossible** | Query new task immediately | Can't execute current task, need fallback |

**Task Completed Example:**

```
Agent executing: attack_checkpoint_3

Checkpoint 3 destroyed → task complete

Immediately query new task:
  new_task = QueryTask(north, melee)
  → Returns: attack_checkpoint_5
  
Switch to attack_checkpoint_5
```

**Task Impossible Example:**

```
Agent executing: breach_wall

Wall already destroyed by another unit

Query new task:
  new_task = QueryTask(north, explosive)
  → Returns: attack_base (breach task no longer assigned)
  
Switch to attack_base
```

**No Hysteresis Needed:**

```
// WRONG (Unnecessary Complexity)
if new_task.priority > current_task.priority + THRESHOLD:
    switch_to(new_task)
elif time_since_last_switch > COOLDOWN:
    switch_to(new_task)
elif current_task.completion < 0.5:
    switch_to(new_task)

// RIGHT (IDTA Way)
if new_task != current_task:
    switch_to(new_task)
```

**Why traditional hysteresis mechanisms are wrong for IDTA:**

| Mechanism | Why Not Needed |
|-----------|----------------|
| **Priority threshold** | All task changes are important (events only fire for significant changes) |
| **Cooldown timer** | Event frequency (10-60s) already enforces minimum commitment |
| **Completion bonus** | Tactical situation changed = abandon current task is correct response |
| **Same-priority avoidance** | Same task = no change, different task = tactical update |

**Edge Case: What if event spam causes thrashing?**

**Answer:** Fix the event system, not the agent switching logic.

```
// WRONG: Band-aid over bad event granularity
if time_since_last_switch < 5_seconds:
    ignore_new_task

// RIGHT: Fix root cause
Event system should not fire events more than once per 10s
(see Section 4.3 - Event Granularity)
```

**Implementation:**

```
class Agent:
    current_task: Task
    direction: Direction
    categories: List[Category]
    
    def Update():
        // Query every frame (O(1), trivial cost)
        new_task = QueryTask(direction, categories[0])
        
        // Simple comparison
        if new_task != current_task:
            current_task = new_task
            ResetExecutionState()  // Start fresh with new task
        
        // Execute current task
        ExecuteTask(current_task)
```

**Performance Impact of Switching:**

| Concern | Reality |
|---------|---------|
| "Switching every frame is expensive" | Comparison is O(1), switches happen every 10-60s |
| "Need to debounce switches" | Task changes are rare, debouncing solves non-existent problem |
| "Agents will thrash" | Only if events fire too frequently (fix events, not agents) |

**Trust the system:** IDTA's event-driven broadcast model ensures task changes are rare and meaningful. Agent switching logic should be as simple as `if new != current: switch`.

---

### 4.4.5 Query Frequency: Every Frame is Fine

**Query Cost Analysis:**

```
Hash table lookup: O(1)
Typical performance: 0.001ms per query
500 agents × 0.001ms = 0.5ms per frame
60 FPS = 16.67ms budget
Percentage: 0.5ms / 16.67ms = 3% of frame budget

Verdict: Trivial cost, query every frame is perfectly fine
```

**Why Query Every Frame:**

| Benefit | Explanation |
|---------|-------------|
| **Simple implementation** | No staggering logic, no frame offsets, no synchronization |
| **Instant response** | Agents receive new tasks immediately when broadcast |
| **Natural organic propagation** | Agents query at different points in execution → staggered updates |
| **No missed updates** | Can't miss task change due to unlucky query timing |
| **O(1) cost is negligible** | Hash lookup is so fast it doesn't matter |

**What Happens Most of the Time:**

```
Frame 1: Agent queries → attack_base (same as current task, no action)
Frame 2: Agent queries → attack_base (same as current task, no action)
Frame 3: Agent queries → attack_base (same as current task, no action)
...
Frame 1000: Agent queries → attack_base (same as current task, no action)
Frame 1001: Background thread completed recompute (event fired)
Frame 1002: Agent queries → rush_breach (NEW TASK, switch!)
Frame 1003: Agent queries → rush_breach (same as current task, no action)
```

**99.9% of queries return the same task = essentially free comparison.**

**Organic Propagation Happens Naturally:**

Even though all agents query every frame, they don't all switch simultaneously:

```
Background thread publishes new tasks at T+30.0s

Agent 1: Queries at T+30.001s → sees new task → switches
Agent 2: Queries at T+30.003s → sees new task → switches
Agent 3: Queries at T+30.007s → sees new task → switches
...
Agent 500: Queries at T+30.015s → sees new task → switches

Result: 500 agents switch over 15ms (~1 frame at 60 FPS)
Natural stagger emerges from execution timing, no explicit staggering needed
```

**Why Staggering is Unnecessary:**

| Concern | Why It's Not a Problem |
|---------|----------------------|
| "All agents querying creates frame spike" | O(1) lookup × 500 = 0.5ms, negligible |
| "All agents switching same frame" | They don't - execution timing naturally staggers |
| "Need to spread queries across frames" | Adds complexity for no benefit |

**Query Implementation:**

```
class Agent:
    def Update():
        // Query EVERY FRAME (it's fast)
        new_task = QueryTask(direction, categories[0])
        
        // Compare (trivial)
        if new_task != current_task:
            current_task = new_task
        
        // Execute
        ExecuteTask(current_task)
        
// That's it. No frame offsets, no staggering, no complexity.
```

**Optional: Task Cache (Micro-optimization)**

If you really want to avoid even the 0.5ms query cost:

```
class Agent:
    cached_task: Task
    
    def Update():
        // Only query if task map version changed
        if task_map.version != cached_version:
            new_task = QueryTask(direction, categories[0])
            if new_task != cached_task:
                cached_task = new_task
            cached_version = task_map.version
        
        ExecuteTask(cached_task)
```

**Version-based caching:**
- Task map gets version number incremented on every update
- Agents check version (O(1) integer comparison)
- Only query if version changed
- Reduces queries from "every frame" to "only when tasks updated" (every 10-60s)

**Performance:**

```
Without cache: 500 queries × 0.001ms = 0.5ms per frame
With cache: 500 version checks × 0.0001ms = 0.05ms per frame

Savings: 0.45ms per frame
Worth it? Probably not - adds complexity to save <3% of frame budget
```

**Recommendation: Don't bother with caching unless profiling shows it matters.**

**Performance Example (500 Agents, 60 FPS):**

```
Task query (every frame, all agents):
  500 agents × 0.001ms = 0.5ms per frame

Task switching (every 30s on average):
  ~500 agents switch over 1-2 frames
  Reset execution state: 0.01ms per agent
  Total: 5ms once per 30 seconds = 0.16ms amortized per frame

Total IDTA agent-side cost: 0.66ms per frame
Percentage of 16.67ms budget: 4%

Verdict: Negligible, not worth optimizing
```

**Design Recommendation:**

1. **Query every frame** - O(1) lookup is trivial, don't overthink it
2. **Switch immediately when task changes** - no evaluation, no hysteresis
3. **Trust the broadcast** - task changes are rare and meaningful by design
4. **Don't stagger** - natural execution timing creates organic propagation
5. **Don't cache** - unless profiling proves it matters (it won't)

**The IDTA agent-side is designed to be trivial:**
- Query: O(1) hash lookup
- Switch: Simple comparison
- Execute: Existing AI (GOAP/BT/FSM)

All complexity is in the tactical layer - agents just ask "what should I do?" and do it.

---

### 4.4.6 Integration with Execution Systems

IDTA provides task identifiers; agents execute them using existing AI systems:

| Execution Method | How IDTA Integrates | Example |
|------------------|-------------------|---------|
| **GOAP** | Task → GOAP goal | IDTA: "attack_base" → GOAP goal: Destroy(main_base) |
| **Behavior Tree** | Task → subtree selector | IDTA: "breach_wall" → Activate breach_wall subtree |
| **FSM** | Task → state transition | IDTA: "support_south" → Transition to SUPPORT_STATE |
| **Utility AI** | Task → utility weights | IDTA: "patrol" → Boost patrol action utility |

**SGOAP Integration Example:**

```
Traditional GOAP:
  1. Evaluate 10 possible goals (5ms)
  2. Select best goal (1ms)
  3. Plan action sequence (3ms)
  Total: 9ms per agent × 500 = 4500ms

SGOAP with IDTA:
  1. Query assigned task (0.001ms)
  2. Task → GOAP goal (0.001ms)
  3. Plan action sequence (3ms)
  Total: 3ms per agent × 500 = 1500ms
  
Speedup: 3× faster
```

**Task → GOAP Goal Mapping:**

| IDTA Task | GOAP Goal | Actions Available |
|-----------|-----------|------------------|
| attack_base | Destroy(main_base) | Navigate, Attack, TakeCover |
| breach_wall | Destroy(wall) | Navigate, PlaceExplosive, Detonate |
| support_south | AssistAllies(south_sector) | Navigate, Attack, Heal |
| patrol | Patrol(assigned_area) | Wander, Idle, Defend |

---

### 4.4.7 Handling No Assignment

When the hierarchical query finds no task at any level:

| Response | When to Use | Agent Behavior |
|----------|-------------|----------------|
| **Default idle task** | Always have fallback | Patrol, guard position |
| **Query other categories** | Multi-category unit | Try secondary roles |
| **Request direction reassignment** | Dynamic team balancing | Move to sector with work |

**Example: No Task at Any Level**

```
Assignments:
  north → attack_base
  south → defend_checkpoint
  // No assignments for east or west

Agent: direction=WEST, category=MELEE

Query process:
  1. Check (west, melee) → not found
  2. Check (west) → not found
  3. Check (global) → not found
  4. Return DEFAULT_IDLE_TASK

Agent behavior:
  Option A: Patrol west sector (defensive)
  Option B: Request reassignment to north or south
  Option C: Move toward nearest assigned sector
```

---

### 4.4.8 Debugging Agent Queries

**Logging Query Resolution:**

```
Agent #157 (NORTH, MELEE):
  Query (north, melee) → not found
  Query (north) → attack_base
  → Assigned: attack_base (direction-level fallback)

Agent #203 (NORTH, RANGED):
  Query (north, ranged) → support_south
  → Assigned: support_south (specific match)

Agent #412 (WEST, TANK):
  Query (west, tank) → not found
  Query (west) → not found
  Query (global) → patrol
  → Assigned: patrol (global fallback)
```

**Common Query Issues:**

| Problem | Symptom | Cause | Solution |
|---------|---------|-------|----------|
| **Agents always use global task** | All units patrol despite direction tasks | Not checking direction levels | Fix query hierarchy order |
| **NO_TASK treated as "do nothing"** | Units idle when they should fall back | NO_TASK not skipped in query | Skip NO_TASK, continue to next level |
| **Specific overrides ignored** | Ranged units attack base instead of supporting | Checking direction before specific | Check (direction, category) before (direction) |
| **Multi-category fallback broken** | Unit never uses secondary categories | Returns early on first category | Continue trying categories if NOT_FOUND |

---

### 4.4.9 Design Summary

**Agent-side IDTA is intentionally trivial:**

```
Every frame:
  1. Query task (O(1) hash lookup)
  2. If different from current, switch to it
  3. Execute task (existing AI)

That's the entire agent-side implementation.
```

**Why it's this simple:**

| Design Choice | Benefit |
|---------------|---------|
| Tasks broadcast rarely (10-60s) | No thrashing, natural commitment |
| Tasks change only on meaningful events | No evaluation needed, just switch |
| O(1) query cost | Query every frame is fine |
| Hierarchical fallback | Broad directives + specific exceptions |
| NO_TASK forces fallback | Clean override mechanism |

**All complexity is in the tactical layer** (background thread):
- Intent determination
- Task assignment for each (direction, category)
- Event processing
- Spatial model updates (if used)

**Agents just follow orders** - query, switch if different, execute.

---


### 4.4.5 Handling No Assignment

When the hierarchical query finds no task at any level:

| Response | When to Use | Agent Behavior |
|----------|-------------|----------------|
| **Default idle task** | Always have fallback | Patrol, guard position |
| **Query other categories** | Multi-category unit | Try secondary roles |
| **Request direction reassignment** | Dynamic team balancing | Move to sector with work |

**Example: No Task at Any Level**

```
Assignments:
  north → attack_base
  south → defend_checkpoint
  // No assignments for east or west

Agent: direction=WEST, category=MELEE

Query process:
  1. Check (west, melee) → not found
  2. Check (west) → not found
  3. Check (global) → not found
  4. Return DEFAULT_IDLE_TASK

Agent behavior:
  Option A: Patrol west sector (defensive)
  Option B: Request reassignment to north or south
  Option C: Move toward nearest assigned sector
```

---

### 4.4.6 Integration with Execution Systems

IDTA provides task identifiers; agents execute them using existing AI systems:

| Execution Method | How IDTA Integrates | Example |
|------------------|-------------------|---------|
| **GOAP** | Task → GOAP goal | IDTA: "attack_base" → GOAP goal: Destroy(main_base) |
| **Behavior Tree** | Task → subtree selector | IDTA: "breach_wall" → Activate breach_wall subtree |
| **FSM** | Task → state transition | IDTA: "support_south" → Transition to SUPPORT_STATE |
| **Utility AI** | Task → utility weights | IDTA: "patrol" → Boost patrol action utility |

**SGOAP Integration Example:**

```
Traditional GOAP:
  1. Evaluate 10 possible goals (5ms)
  2. Select best goal (1ms)
  3. Plan action sequence (3ms)
  Total: 9ms per agent × 500 = 4500ms

SGOAP with IDTA:
  1. Query assigned task (0.001ms)
  2. Task → GOAP goal (0.001ms)
  3. Plan action sequence (3ms)
  Total: 3ms per agent × 500 = 1500ms
  
Speedup: 3× faster
```

**Task → GOAP Goal Mapping:**

| IDTA Task | GOAP Goal | Actions Available |
|-----------|-----------|------------------|
| attack_base | Destroy(main_base) | Navigate, Attack, TakeCover |
| breach_wall | Destroy(wall) | Navigate, PlaceExplosive, Detonate |
| support_south | AssistAllies(south_sector) | Navigate, Attack, Heal |
| patrol | Patrol(assigned_area) | Wander, Idle, Defend |

---

### 4.4.7 Debugging Agent Queries

**Logging Query Resolution:**

```
Agent #157 (NORTH, MELEE):
  Query (north, melee) → not found
  Query (north) → attack_base
  → Assigned: attack_base (direction-level fallback)

Agent #203 (NORTH, RANGED):
  Query (north, ranged) → support_south
  → Assigned: support_south (specific match)

Agent #412 (WEST, TANK):
  Query (west, tank) → not found
  Query (west) → not found
  Query (global) → patrol
  → Assigned: patrol (global fallback)
```

**Common Query Issues:**

| Problem | Symptom | Cause | Solution |
|---------|---------|-------|----------|
| **Agents always use global task** | All units patrol despite direction tasks | Not checking direction levels | Fix query hierarchy order |
| **NO_TASK treated as "do nothing"** | Units idle when they should fall back | NO_TASK not skipped in query | Skip NO_TASK, continue to next level |
| **Specific overrides ignored** | Ranged units attack base instead of supporting | Checking direction before specific | Check (direction, category) before (direction) |
| **Multi-category fallback broken** | Unit never uses secondary categories | Returns early on first category | Continue trying categories if NOT_FOUND |

---

### 4.4.8 Performance Example (500 Agents)

```
Staggered query (every 5 frames):
  - 100 agents query per frame
  - Hierarchical lookup: 2-3 checks per query = 0.001ms per agent
  - Total query cost: 0.1ms per frame

Task evaluation:
  - Priority comparison: 0.0001ms per agent
  - Total: 0.01ms per frame (100 querying agents)

Task execution (all agents, every frame):
  - GOAP/BT execution: 0.01ms per agent
  - Total: 5ms per frame (500 agents)

Combined: 0.1 + 0.01 + 5 = 5.11ms per frame
Well within 16.67ms budget (60 FPS)
```

---

### 4.4.9 Design Recommendations

1. **Implement hierarchical query** - (direction, category) → (direction) → (global)
2. **Treat NO_TASK as fallback trigger** - skip level, check next level
3. **Stagger queries** - every 3-5 frames per agent, not all agents same frame
4. **Provide global fallback** - always have default behavior (patrol/idle)
5. **Multi-category priority** - primary role first, fallbacks after
6. **Query on completion** - always get new task when current task finishes

**Agent-side is simple by design:**
- Query task using hierarchical fallback (O(1))
- Evaluate whether to switch (O(1))
- Execute task using existing AI (GOAP/BT/FSM)

All tactical complexity stays in the background thread - agents just ask "what should I do?" and receive clear, pre-computed answers.

## 5. Discussion and Conclusion

This chapter reflects on IDTA's design philosophy, limitations, and broader implications for game AI architecture. We examine when IDTA is appropriate, explore the military command analogy that informs its structure, and argue that emergent behavior is a design strength rather than a compromise.

---

### 5.1 Limitations and When NOT to Use IDTA

While IDTA offers significant advantages for large-scale tactical AI, it is not universally applicable. Understanding its limitations is essential for appropriate adoption.

**5.1.1 Requires Meaningful Spatial/Directional Decomposition**

IDTA's efficiency depends on the game world having natural spatial structure:

| Game Type | Spatial Structure | IDTA Suitability |
|-----------|------------------|------------------|
| **Base defense** | Clear directional sectors (north, south, east, west) | ✓ Excellent fit |
| **Open-world RTS** | Multiple bases, fronts, objectives | ✓ Good fit (directions = fronts) |
| **MOBA** | Lanes + jungle | ✓ Good fit (directions = lanes) |
| **Arena shooter** | Small, homogeneous space | ✗ Poor fit (no meaningful directions) |
| **1v1 fighting game** | No spatial decomposition | ✗ Not applicable |
| **Abstract puzzle game** | No spatial context | ✗ Not applicable |

**IDTA requires that "where" matters tactically.** If the game world is spatially homogeneous or too small to decompose, IDTA offers no advantage over traditional approaches.

**5.1.2 Minimum Scale Threshold**

IDTA's complexity is justified only at sufficient scale:

| Agent Count | IDTA Overhead | Recommendation |
|-------------|--------------|----------------|
| **< 50 agents** | Overhead exceeds benefit | ✗ Use traditional GOAP/BT/FSM |
| **50-100 agents** | Break-even point | ~ Consider IDTA if spatial structure exists |
| **100-500 agents** | Clear performance advantage | ✓ IDTA recommended |
| **500+ agents** | Substantial advantage | ✓ IDTA strongly recommended |

For small-scale games (e.g., 4v4 multiplayer), the task determination overhead and architectural complexity outweigh the performance gains. Traditional per-agent goal selection remains simpler and adequate.

**5.1.3 Requires Asynchronous Execution Capability**

IDTA assumes task recomputation can run on a background thread without blocking the main game loop. This requires:

| Requirement | Why It Matters | Fallback if Not Available |
|-------------|---------------|---------------------------|
| **Thread-safe task map** | Agents read while background writes | Use synchronous recomputation (frame spikes possible) |
| **Atomic task publication** | Agents see old or new tasks, never partial state | Defer publication to main thread synchronization point |
| **Lock-free agent queries** | O(1) queries must not block | Use fine-grained locking (degrades performance) |

If the game engine or platform does not support multithreading (e.g., older JavaScript engines, some console restrictions), IDTA's asynchronous recomputation advantage is lost. Synchronous recomputation can still work but may cause frame spikes during task updates.

**5.1.4 Tactical Layer Requires Domain Knowledge**

Unlike fully data-driven or machine learning approaches, IDTA's task determination logic requires explicit design:

| Approach | Automation Level | Designer Effort | IDTA Position |
|----------|-----------------|----------------|---------------|
| **Hardcoded FSM** | None | High (per-agent logic) | More automated than this |
| **IDTA** | Partial (tactical layer designed) | Medium (task assignment rules) | ← IDTA |
| **GOAP** | Partial (goals + actions designed) | Medium (action preconditions) | Similar effort, different layer |
| **Utility AI** | Partial (utility functions designed) | Medium (score functions) | Similar effort |
| **ML/RL** | High (trained from data) | Low design, high training cost | Fully automated |

**IDTA does not automatically determine tactics.** A designer must encode:
- What tasks exist (e.g., "assault_base", "flank_attack")
- When each task is appropriate (given intent, direction, spatial context)
- How tasks map to different categories

This is domain knowledge that must be explicitly captured. For games seeking fully emergent, learned behavior, IDTA's explicit task encoding may be too rigid.

**5.1.5 Limited to Tactical Layer**

IDTA solves the "what should I do?" question but not "how do I do it?":

| Layer | IDTA Role | Still Requires |
|-------|-----------|----------------|
| **Strategic** | Intent determination | Separate strategic AI or designer scripting |
| **Tactical** | Task assignment | ✓ IDTA handles this |
| **Operational** | Task execution | GOAP/BT/FSM for low-level behavior |

IDTA is **not a complete AI solution** - it's a tactical coordination layer that must integrate with strategic decision-making (above) and operational execution (below).

**5.1.6 Not Suitable for Highly Reactive AI**

IDTA's event-driven model assumes tasks remain stable for 10-60 seconds. Games requiring constant adaptation are poor fits:

| Game Requirement | IDTA Suitability | Example |
|------------------|------------------|---------|
| **Stable objectives** (hold position, attack base) | ✓ Excellent | Base defense, RTS |
| **Medium-term tactics** (flank, breach, support) | ✓ Good | Tactical shooters |
| **Reactive responses** (dodge incoming fire, counter player move) | ✗ Poor | Frame-by-frame dodging, QTE responses |
| **Millisecond-level decisions** (combo interrupts, parries) | ✗ Poor | Fighting games, rhythm games |

For highly reactive behaviors, the operational layer (GOAP/BT) should handle responses directly without querying IDTA.

**When NOT to Use IDTA - Summary:**

✗ **Don't use IDTA if:**
- Game has < 50 AI agents
- Spatial structure is homogeneous or meaningless
- Tasks change faster than every few seconds
- Fully emergent, learned behavior is preferred over designed tactics
- Platform doesn't support multithreading and frame budget is tight
- Game has no meaningful tactical layer (purely strategic or purely operational)

✓ **Use IDTA if:**
- Game has 100+ AI agents
- World has clear spatial/directional decomposition
- Tactical situations change every 10-60 seconds
- Designer wants explicit control over tactical behavior
- Performance scalability is critical
- Clear separation between "what to do" and "how to do it" is desired

---

### 5.2 The Military Command Analogy

IDTA's architecture mirrors real-world military command structure, which has evolved over centuries to coordinate large forces efficiently.

**5.2.1 Command Hierarchy Parallels**

| Military Structure | IDTA Component | Function |
|-------------------|----------------|----------|
| **Theater Commander** | Strategic AI / Intent System | Sets overall objective (DESTROY_MAIN_BASE) |
| **Sector Commander** | Task Determination (per direction) | Assigns sector-specific tasks (NORTH: assault gate) |
| **Unit Specialist** | Category-specific assignments | Role-based tasks (EXPLOSIVE: breach wall) |
| **Individual Soldier** | Autonomous agent | Executes assigned task using local judgment |

**5.2.2 Orders, Not Micromanagement**

A battlefield commander does not issue instructions to individual soldiers every second. Instead:

| Military Practice | IDTA Equivalent | Benefit |
|------------------|-----------------|---------|
| Commander issues orders when situation changes | Events trigger task recomputation (10-60s) | Reduces command overhead |
| Orders remain in effect until updated | Tasks stable between events | Soldiers commit to objectives |
| Soldiers interpret orders based on local context | Agents execute tasks using GOAP/BT | Autonomous adaptation |
| Different units receive role-appropriate orders | Category-specific task assignments | Specialization |

**Example Military Order:**

```
Commander: "All northern forces, assault the main gate. 
            Explosives team, breach the wall first.
            Ranged units, provide covering fire from the ridge."

IDTA equivalent:
  north → assault_main_gate
  north, explosive → breach_wall
  north, ranged → covering_fire
```

The commander doesn't specify every step - soldiers determine how to execute orders based on training (GOAP actions) and local conditions.

**5.2.3 Why This Model Works**

Military command structure exists because it scales:

| Scale | Command Model | Why It's Necessary |
|-------|--------------|-------------------|
| **Small squad (5-10)** | Direct leadership | Leader can see and direct everyone |
| **Platoon (30-50)** | Squad leaders + overall leader | Too many to direct individually |
| **Company (100-200)** | Hierarchical command | Must delegate to sub-commanders |
| **Battalion (500-1000)** | Multi-level hierarchy + objectives | Impossible to micromanage, need broad directives |

**IDTA adopts the proven model:** Hierarchical objectives (intent → direction → category) with autonomous execution at the lowest level.

**5.2.4 Limitations of the Analogy**

The military analogy is instructive but imperfect:

| Military Reality | IDTA Difference |
|-----------------|-----------------|
| Soldiers communicate and self-organize | IDTA agents are independent (no inter-agent coordination in base model) |
| Orders can be ambiguous, require interpretation | IDTA tasks are specific identifiers (e.g., "assault_base") |
| Commanders receive continuous feedback | IDTA events are discrete, not continuous observation |
| Military doctrine evolves over time | IDTA task determination is static (unless designer updates it) |

IDTA simplifies military command to its essential scalability principle: **Issue rare, meaningful directives; delegate execution.**

---

### 5.3 Emergent Behavior as Design Intent

Traditional game AI literature often treats emergent behavior as a risk to be managed - unpredictability implies loss of designer control. IDTA inverts this perspective: **Organic, emergent coordination is a feature, not a bug.**

**5.3.1 Synchronized vs. Organic Updates**

When tactical situation changes, IDTA does not synchronize all agents to switch tasks simultaneously:

| Approach | Visual Result | Player Perception |
|----------|--------------|-------------------|
| **Synchronized (traditional)** | All 100 units pivot in unison | Robotic, scripted, artificial |
| **Organic (IDTA)** | Units transition over 3-5 frames | Natural, intentional, lifelike |

**Example: 100 units switch from "patrol" to "assault base"**

```
Synchronized:
  Frame 1000: All 100 units patrolling
  Frame 1001: All 100 units assaulting (instant shift)
  
Player sees: Robotic, hive-mind behavior

Organic (IDTA):
  Frame 1000: All 100 units patrolling
  Frame 1001: 30 units switch to assault, 70 still patrolling
  Frame 1002: 50 units assaulting, 50 patrolling
  Frame 1003: 80 units assaulting, 20 patrolling
  Frame 1004: All 100 units assaulting
  
Player sees: Wave-like tactical shift, natural coordination
```

**5.3.2 Why Organic Looks Better**

Humans perceive synchronized behavior as artificial because real entities (animals, humans, military units) never coordinate with frame-perfect precision:

| Observation | Why Organic Wins |
|-------------|------------------|
| **Biological precedent** | Flocks, herds, and armies coordinate gradually, not instantaneously |
| **Intentionality attribution** | Staggered behavior implies individual decision-making → more intelligent-looking |
| **Visual interest** | Wave propagation is more visually engaging than instant shift |
| **Reduced "tell"** | Perfect synchronization reveals scripting; imperfect timing masks it |

**Players attribute greater intelligence to AI that *doesn't* perfectly coordinate.**

**5.3.3 Replayability Through Variation**

Because agents query tasks at slightly different times and execution timing varies, the same tactical situation plays out differently each time:

| Run | Outcome | Why It Differs |
|-----|---------|----------------|
| **Run 1** | Eastern flank breaks through first | Eastern agents happened to query/execute slightly sooner |
| **Run 2** | Northern and eastern breaches simultaneous | Queries aligned by chance |
| **Run 3** | Western units lag behind, arrive late | Different execution paths delayed western agents |

**IDTA's "lack of precision" increases replayability** - the same strategic situation yields tactically varied executions.

**5.3.4 Emergent Coordination from Simple Rules**

IDTA achieves complex-looking group behavior without explicit coordination:

| What Players See | How IDTA Achieves It |
|------------------|---------------------|
| "Units coordinated a pincer attack" | North and south both assigned "assault_base", no communication needed |
| "Explosives team breached, then infantry rushed in" | Explosives: "breach_wall" task, Infantry: "assault_base" task, natural sequencing from execution |
| "Ranged units provided covering fire while melee advanced" | Ranged: "support_north" task, Melee: "assault_base" task, independent execution |

**Coordination emerges from complementary task assignments, not scripted sequences.**

**5.3.5 The Case for Unpredictability**

Game AI traditionally prioritizes consistency (same input → same output). IDTA embraces bounded unpredictability:

| AI Goal | Traditional Approach | IDTA Approach |
|---------|---------------------|---------------|
| **Consistency** | Same tactics every playthrough | Same strategic intent, varied tactical execution |
| **Debuggability** | Deterministic behavior | Event-driven logs show why tasks changed |
| **Player experience** | Predictable → learnable → boring | Organic → feels alive → engaging |

**IDTA's unpredictability is constrained:**
- Strategic intent is deterministic (scripted or designed)
- Task assignments are deterministic (given intent + context)
- Variation comes from execution timing and agent autonomy

**This is the "Goldilocks zone"** - enough variation to feel natural, enough consistency to be understandable.

**5.3.6 Emergent Behavior is NOT Randomness**

IDTA does not rely on random number generation for core behavior:

| Source of Variation | Mechanism | Predictable? |
|--------------------|-----------|--------------|
| **Task assignment** | Deterministic (intent + direction + category) | ✓ Yes (given inputs) |
| **Query timing** | Frame-dependent (agent execution position in update loop) | ~ Quasi-random (frame-to-frame) |
| **Execution paths** | GOAP planning, pathfinding, local obstacles | ~ Context-dependent |
| **Event timing** | Game state triggers (target destroyed, breach detected) | ✓ Yes (causal) |

**Variation emerges from execution context, not dice rolls.** This feels more intentional than random behavior.


**5.3.6 The Intelligence Paradox: Why Dumber Agents Look Smarter**

Game AI design often assumes that "better AI" means "smarter individual agents." IDTA inverts this assumption: **Making every agent intelligent creates less realistic group behavior, not more.**

**The Collective Intelligence Myth**

A group of 100 humans does not act like one super-intelligent hive mind:

| Group Size | Typical Behavior | Why |
|------------|-----------------|-----|
| **1 person** | Coherent decisions, clear intent | Single decision-maker |
| **2-5 people** | Coordination through discussion | Small enough to align |
| **10-20 people** | Leader emerges, some follow, some diverge | Too large for consensus |
| **50-100 people** | Chaos with islands of organization | Communication breakdown, subgroups form |
| **500+ people** | Requires hierarchical structure or collapses | Impossible to coordinate without command structure |

**Large groups don't get smarter - they get messier.** Yet traditional game AI tries to make 100 agents each independently "smart," creating unrealistic hive-mind behavior.

**Leader/Follower Dynamics are Universal**

Observe any real group:

| Group Type | Leader Count | Follower Behavior | AI Equivalent |
|-----------|--------------|-------------------|---------------|
| **Military squad** | 1 squad leader | Soldiers execute orders, don't debate tactics | IDTA: Tactical layer (leader) + agents (followers) |
| **Scrum team** | 1-2 vocal members | Rest implement decisions | Not everyone needs to be "smart" |
| **Friend group** | 1-2 planners | Others go along with plans | Decision-making is centralized |
| **Emergency crowd** | ~1% take initiative | 99% follow those who act first | Leadership emerges, not universal |

**Making every agent an independent decision-maker violates how groups actually work.**

**Perfect Coordination is Computational Cheating**

If AI agents have:
- Instant communication (no delay, no miscommunication)
- Perfect information sharing (all agents know everything)
- Synchronized decision-making (millisecond coordination)

**This is exploiting computational advantages humans don't have.** It's not realistic AI - it's using machine superpowers to bypass authentic group dynamics.

| Human Reality | Perfect AI Coordination | Why It Feels Wrong |
|---------------|------------------------|-------------------|
| Radio delays, garbled messages | Instant telepathic communication | No fog of war for AI |
| "Did you say flank left or right?" | Perfect information transfer | No human error |
| Squad arrives piecemeal over 30s | All agents arrive same frame | Too synchronized, robotic |
| Miscommunication causes accidents | Every agent knows optimal move | No realistic mistakes |

**Players don't coordinate perfectly - why should AI?**

In multiplayer games, human players:
- Miss voice comms, misinterpret callouts
- Arrive at objectives at different times (spawn timing, pathing choices)
- Make uncoordinated attacks ("I pushed thinking you were ready")
- Have 1-2 shot callers, rest follow

**Authentic group behavior includes imperfection.** AI that coordinates too well doesn't feel human - it feels like cheating.

**IDTA's Alignment with Reality**

IDTA's architecture mirrors realistic group dynamics:

| IDTA Component | Real-World Parallel | Effect |
|----------------|-------------------|--------|
| **Tactical layer** | Squad leader / commander | Few decision-makers, rare orders |
| **Agents** | Soldiers / followers | Execute assigned tasks, don't overthink |
| **No inter-agent communication** | Realistic communication limits | No telepathic coordination |
| **Async propagation** | Orders reach units at different times | Natural stagger, not instant sync |
| **Autonomous execution** | Local judgment within orders | Agents adapt to local context without asking permission |

**Simple agents + smart coordination beats universally smart agents.**

**The Intelligence Budget**

Computational resources are finite. Where should "intelligence" be spent?

| Approach | Intelligence Distribution | Result |
|----------|-------------------------|--------|
| **Traditional AI** | Every agent evaluates 10 goals, plans actions | 500 agents × 5ms = 2500ms (frame death) |
| **IDTA** | Tactical layer assigns tasks (background), agents execute (1ms each) | Background + (500 × 1ms) = 500ms total |

**IDTA:** Spend intelligence budget on tactical coordination (few decisions, high impact), not individual agents (many decisions, redundant).

**Why "Dumb" Agents Look Smart**

Counter-intuitively, agents with simpler individual behavior produce more believable group behavior:

| Agent Complexity | Group Behavior | Player Perception |
|-----------------|----------------|-------------------|
| **High (every agent GOAP evaluates)** | All agents make "optimal" decisions, synchronized | Robotic, hive-mind, exploitative |
| **Medium (IDTA assigns, agents execute)** | Agents follow orders with local variation | Organized but human-like |
| **Too Low (pure FSM, no context)** | Predictable, rigid | Stupid, easily exploited |

**IDTA hits the sweet spot:** Agents smart enough to execute tasks competently, simple enough to avoid computational hive-mind.

**Example: Flocking vs. Orders**

```
Boids/Flocking Algorithm:
  - Every agent calculates: separation, alignment, cohesion
  - Result: Perfectly synchronized movement
  - Looks like: Starling murmuration (beautiful, but alien)
  - Computational cost: Medium (O(n²) or O(n log n) with spatial partitioning)

IDTA Approach:
  - Tactical layer: "North units, move to gate"
  - Agents: Navigate independently, arrive at different times
  - Result: Wave-like arrival, some take detours, some get stuck momentarily
  - Looks like: Actual military advance (messy, organic)
  - Computational cost: Low (O(1) query + pathfinding)
```

**Perfect flocking is too perfect.** IDTA's "imperfect" execution looks more intentional.

**Do We Need Inter-Agent Coordination at Scale?**

The answer for fast-paced action games and RTS: **Probably not.**

| Coordination Level | Use Case | Needed at Scale? |
|-------------------|----------|------------------|
| **Squad tactics** (5-10 agents) | Breach entry, flanking maneuver | Yes, players notice coordinated squads |
| **Formation keeping** (20-50 agents) | Units maintain spacing | ~ Maybe, for specific unit types (phalanx) |
| **Large group coordination** (100+ agents) | Perfect synchronized assault | No, unrealistic and computationally expensive |

At large scale, **emergent coordination from task assignments is sufficient**:

```
Task assignments (IDTA):
  north, explosive → breach_wall
  north, melee → rush_breach
  north, ranged → covering_fire

No explicit coordination needed:
  1. Explosive units breach wall (3-5s to execute)
  2. Melee units rush through breach (naturally sequenced)
  3. Ranged units suppress enemies (independent)

Player sees: "They coordinated! Explosives opened the way!"
Reality: Independent task execution, emergent sequencing
```

**Explicit coordination adds cost for minimal perceived benefit:**

| Coordination Mechanism | Cost | Player Perceives? |
|----------------------|------|------------------|
| Explosive signals "breach ready" → infantry waits | Message passing, timing synchronization | Maybe (if perfectly timed) |
| Just assign tasks, natural timing creates sequence | Zero | Yes (emergence feels intentional) |

**Players attribute coordination to AI even when it's emergent.** Why pay computational cost for explicit coordination when emergence is free?

**The Player Coordination Argument**

In multiplayer games, players don't coordinate perfectly:

| Player Behavior | AI Equivalent |
|----------------|---------------|
| "Go go go!" "Wait I'm reloading!" | Async execution, natural delays |
| "I thought you were flanking left!" | Miscommunication, imperfect coordination |
| Everyone pushes at slightly different times | IDTA async propagation |
| 1-2 players shot-calling, rest reacting | Tactical layer + follower agents |

**If human players don't achieve perfect coordination, AI that does is unrealistic.** IDTA's lack of explicit coordination actually makes it more authentic.

**Design Principle: Coordination Through Constraints, Not Communication**

Instead of agents communicating "I'm at the door, are you ready?", IDTA uses:

| Traditional Coordination | IDTA Approach | Benefit |
|------------------------|---------------|---------|
| Agents exchange messages | Task assignments constrain behavior | No message passing overhead |
| Agents wait for signals | Natural execution timing sequences actions | No explicit synchronization |
| Agents negotiate roles | Categories pre-assign roles | No runtime negotiation |

**Emergence from constraints is cheaper and more realistic than explicit coordination.**

**Conclusion: Intelligence Where It Counts**

Game AI doesn't need 500 smart agents. It needs:
- **Smart tactical layer** (IDTA) - rare, high-impact decisions
- **Competent agents** - execute assigned tasks reliably
- **Emergent coordination** - from task complementarity, not explicit communication

**IDTA embraces this:** Centralize intelligence in coordination architecture, keep agents simple. The result is more realistic, more scalable, and paradoxically, looks more intelligent than making every agent "smart."

**Making agents dumber (individually) makes the group smarter (collectively).**

---

### 5.4 Future Work and Extensions

While IDTA provides a solid foundation for large-scale tactical AI, several extensions could enhance its capabilities:

**5.4.1 Inter-Agent Coordination Layer**

Base IDTA assumes agents are independent. Extensions could add:

| Feature | How It Works | Use Case |
|---------|-------------|----------|
| **Squad formation** | Agents query squad leader for formation position | Coordinated unit movement |
| **Resource sharing** | Explosive units signal "breach ready", infantry wait | Sequenced actions |
| **Communication** | Agents broadcast local observations to peers | Distributed scouting |

These remain optional - IDTA's independence is a feature for scalability, but selective coordination could enhance behavior.

**5.4.2 Learning Task Assignments**

IDTA currently requires designer-encoded task determination logic. Machine learning could:

| Approach | What's Learned | Benefit |
|----------|---------------|---------|
| **Supervised learning** | Task assignment rules from designer examples | Faster authoring |
| **Reinforcement learning** | Optimal tasks for each (intent, direction, category) | Adaptive to player strategies |
| **Imitation learning** | Task patterns from human playtesting data | Human-like tactical decisions |

**Challenge:** Learning must maintain IDTA's event-driven stability (tasks don't change every frame). Hybrid approaches (learned heuristics + event triggers) may be most promising.

**5.4.3 Dynamic Direction/Category Discovery**

IDTA assumes fixed directions and categories. Adaptive systems could:

| Extension | How It Works | Example |
|-----------|-------------|---------|
| **Dynamic sectors** | Directions adjust based on gameplay (e.g., player builds new base) | New "west outpost" direction created |
| **Emergent categories** | Categories formed from unit composition clustering | "Heavy assault" category emerges from tank+melee co-occurrence |
| **Hierarchical directions** | Directions subdivide as needed (NORTH → NORTH_EAST, NORTH_WEST) | Finer-grained spatial control |

This increases complexity but could support more dynamic game worlds.

**5.4.4 Multi-Layered Intent**

Current IDTA uses a single global intent. Richer models could support:

| Extension | Structure | Example |
|-----------|-----------|---------|
| **Intent per direction** | North: DEFEND, South: ATTACK | Simultaneous defense and offense |
| **Intent hierarchy** | Primary: SURVIVE, Secondary: HARASS | Prioritized objectives |
| **Conditional intents** | IF player attacks NORTH THEN intent = COUNTER_ATTACK | Reactive strategies |

**5.4.5 Integration with Narrative Systems**

IDTA's task broadcast could integrate with narrative/dialogue systems:

```
Event: Intent changes to DESTROY_MAIN_BASE
  → Tactical layer: Broadcast assault tasks
  → Narrative layer: Trigger commander dialogue ("All units, attack!")
  → Audio layer: Play dramatic music shift
```

This creates tighter coupling between AI behavior and player-facing narrative.

---

### 5.5 Conclusion

IDTA represents a paradigm shift in how large-scale game AI is architected. Rather than replacing existing AI systems, **IDTA integrates as a tactical coordination layer** between strategic intent (Director systems) and operational execution (GOAP, Behavior Trees, FSM).

**IDTA's Role in the AI Stack:**

| Layer | System | What It Does | IDTA Integration |
|-------|--------|--------------|------------------|
| **Strategic** | Director / Intent System | Determines overall objective | Provides intent to IDTA |
| **Tactical** | **IDTA** | **Assigns tasks based on intent, direction, category** | **← IDTA layer** |
| **Operational** | GOAP / BT / FSM | Executes specific tasks | IDTA sets goals/subtrees |

**Integration Examples:**

```
Strategic Layer (Director):
  "Current objective: DESTROY_MAIN_BASE"
  ↓
Tactical Layer (IDTA):
  north, melee → assault_main_gate
  north, explosive → breach_wall
  north, ranged → covering_fire
  ↓
Operational Layer:
  • GOAP: IDTA task "assault_main_gate" → GOAP goal Destroy(gate)
          GOAP plans: Navigate → TakeCover → Attack → Reload
  
  • BT: IDTA task "breach_wall" → Activate breach_wall subtree
         BT executes: Approach → PlaceExplosive → Retreat → Detonate
  
  • FSM: IDTA task "covering_fire" → Transition to SUPPORT_STATE
          FSM runs: FindCoverPosition → AimAtEnemies → SuppressFire
```

**IDTA does not replace GOAP or Behavior Trees** - it provides the "what" (goal/task), they provide the "how" (action sequence/execution). This separation of concerns is IDTA's core strength.

**Key Achievements:**

**Scalability:** O(1) task queries enable hundreds of agents with minimal per-frame cost. Background task recomputation eliminates frame spikes.

**Clarity:** Explicit dimensional decomposition (intent, direction, category) makes tactical logic transparent and debuggable. Designers directly encode "units in NORTH should assault the base."

**Flexibility:** Hierarchical fallback (direction + category → direction → global) enables broad directives with specific exceptions. One assignment covers many agents; overrides handle special cases.

**Organic Behavior:** Async propagation and autonomous execution timing create natural-looking coordination without scripted sequences. Units appear to self-organize.

**Maintainability:** Centralized task determination (tactical layer) is easier to modify than distributed per-agent logic. Changing strategy means updating task assignments, not individual agent code.

**Integration-Friendly:** IDTA sits between strategy and execution, working with existing Director systems above and GOAP/BT/FSM below. No need to replace operational AI - just add tactical coordination.

**When IDTA Applies:**

IDTA is not universally applicable - it requires spatial structure, sufficient scale (100+ agents), and designer willingness to encode tactical knowledge. But for large-scale games with meaningful spatial tactics (base defense, RTS, MOBA), IDTA offers a compelling alternative to traditional approaches.

**The Core Insight:**

Real-world command structures don't micromanage. They issue rare, meaningful orders and trust subordinates to execute autonomously. IDTA brings this principle to game AI, trading frame-by-frame control for scalable, emergent coordination.

Game AI has long struggled to scale beyond dozens of agents without sacrificing behavioral quality. IDTA demonstrates that the solution is not more powerful per-agent AI, but better **coordination architecture**.

**Traditional approach:** Each agent independently evaluates "What should I do?" (expensive, scales poorly)

**IDTA approach:**
- Strategic layer determines overall intent (rare updates)
- Tactical layer (IDTA) assigns tasks to directions/categories (event-driven)
- Operational layer (GOAP/BT) executes assigned tasks (existing AI)

By structuring decision-making around proven hierarchical command principles and integrating with existing AI systems, IDTA achieves what brute-force optimization cannot: intelligent-looking behavior at scale.

The future of game AI is not replacing GOAP with something better - it's **coordinating GOAP agents more intelligently**. IDTA provides that coordination layer, enabling emergent tactical behavior from simple, scalable primitives.

---
## License

This specification is licensed under [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to use, modify, and distribute this work with attribution.

## Citation
```bibtex
@techreport{stuckert2025dess,
  title={Dynamic Equilibrium Spawn System (DESS): A Performance-Responsive Spawn Framework for Cooperative Action Games},
  author={Stuckert, Daniel},
  year={2025},
  institution={Independent},
  note={Version 1.0}
}
