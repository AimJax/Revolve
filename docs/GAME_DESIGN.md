# REVOLVE — Game Design Document

> **Status:** Early concept / living design document  
> **Version:** 0.1  
> **Genre:** Text-based life simulation / systemic sandbox  
> **Presentation:** Text-first, choice-driven, context-sensitive  
> **Primary design goal:** Make the player feel that they can do almost anything without overwhelming them with options.

---

## 1. High concept

**Revolve** is a text-based life simulator in which the player lives inside a persistent world, makes decisions, develops relationships, earns and spends money, works, explores, takes risks, and shapes their own life.

The game is not a blank chat box where anything the player types magically becomes true. It is a simulation with rules, state, constraints, and consequences. The player interacts with that simulation through a carefully curated set of contextual choices.

The intended experience is:

- The player sees only a small number of relevant actions at any moment.
- Those actions lead to deeper interactions and new possibilities.
- The world supports many interconnected activities and systems beneath a simple interface.
- Choices have believable outcomes; success is not guaranteed just because the player requests it.
- The player discovers the game's depth by living in the world, not by reading a giant list of features.

**Core promise:** a small interface sitting on top of a deep simulation.

## 2. Design pillars

### 2.1 Freedom through systems, not wish fulfilment

Players should be able to attempt a broad range of plausible actions. The game evaluates those attempts against the current situation, the player's capabilities, available resources, other characters, and the world's rules.

The game should not treat a declaration as an accomplished fact. Saying “I buy a house” does not grant a house. The player must find one, afford it, negotiate or complete the purchase, and deal with the consequences.

### 2.2 Progressive discovery

Do not expose every mechanic at once. Show only the choices that make sense in the current context.

A phone may have messages, calls, banking, maps, and other functions, but the player should not be confronted with all of them every time they wake up. The relevant feature should surface when the player chooses to use the phone or when something makes it relevant.

### 2.3 Low cognitive load

The interface should feel calm and readable. Avoid huge action menus, dense dashboards, and long lists of generic options.

A screen should communicate the current situation first. A short set of useful choices should follow. Less common actions can live behind a subtle “Other…” / “Do something else” interaction or a relevant object/person submenu.

### 2.4 A persistent, reactive world

The world should retain state. Time advances, money changes, people remember interactions, schedules matter, opportunities can expire, and previous decisions can affect future events.

The player should feel that the world exists beyond the immediate text response.

### 2.5 Emergent personal stories

There should not be one mandatory story path. Stories should emerge from the player's circumstances, relationships, decisions, and the simulation's events.

## 3. Player experience and interaction model

Revolve is **option-based**, not an unrestricted text-generation experience.

The player normally chooses from a small set of contextually relevant actions. The game then resolves the action, updates the simulation, and presents the new situation with a fresh set of relevant choices.

### 3.1 The interaction loop

1. **Present context:** Describe where the player is, what is happening, and any immediately important information.
2. **Offer a few actions:** Show a short, curated set of plausible next steps.
3. **Player chooses:** The player selects an option. An optional free-action route may allow a less common action to be described in natural language.
4. **Validate and resolve:** Check requirements, resources, skills, relationships, time, risk, and relevant world rules.
5. **Apply consequences:** Update world state and advance time as appropriate.
6. **Present the result:** Describe what happened and offer the next contextually relevant choices.

This loop should be consistent and quick to understand.

### 3.2 Contextual choices

Choices are generated from the current context, not from a universal list.

Relevant context may include:

- Current location and nearby interactable people or objects.
- Current activity and immediate situation.
- Time, day, and relevant schedules.
- Player attributes, skills, health, energy, and other needs.
- Inventory, money, possessions, and access.
- Known information, active commitments, and available opportunities.
- Relationships, character attitudes, and recent events.

The game should prioritize actions that are useful now. It should not list actions that are impossible, irrelevant, or already obvious from the current interaction.

### 3.3 Progressive interaction depth

A choice can reveal a more specific layer of choices.

Example:

- **Context:** The player wakes up and notices their phone vibrating.
- **Choice:** Check the phone.
- **Result:** The phone shows a new message from the landlord.
- **Choices:** Read/reply, call the landlord, dismiss the notification, or return to what the player was doing.
- **After opening the message:** More specific responses become available, such as asking for an extension, explaining the situation, or proposing a payment date.

Do not show the reply options before the player has opened the message. Do not show every phone application just because the phone exists.

### 3.4 Optional free action

A low-profile “Other…” or equivalent action may let the player attempt something not explicitly listed.

This is a secondary flexibility mechanism, not the primary interface. A free action must be interpreted, checked against the simulation, and either resolved, rejected, or clarified. It must never bypass world rules.

If the request is unsupported or impossible in the current context, explain why and offer a plausible route forward rather than inventing success.

### 3.5 Information hierarchy

Each interaction should generally prioritize:

1. What the player perceives.
2. What has changed or matters.
3. A small number of relevant choices.
4. Optional access to deeper information or less common actions.

Detailed status information (finances, inventory, relationships, calendar, character profile, etc.) should be accessible when requested, but should not dominate ordinary moment-to-moment play.

## 4. World simulation

The simulation is the foundation that makes the choices meaningful. The exact scope is still to be determined, but the design should allow systems to interact rather than exist as isolated minigames.

### 4.1 Time

- The world has a coherent clock and calendar.
- Actions can consume different amounts of time.
- Characters and businesses may follow schedules.
- Some events, appointments, and opportunities are time-sensitive.
- The game should communicate meaningful time costs before consequential choices when possible.

### 4.2 Locations

The world is organized into locations and places the player can visit. A location provides context, available characters, objects, services, and possible activities.

The player should not need to navigate a graphical world. Text descriptions and clear location transitions are sufficient.

### 4.3 Characters and relationships

Non-player characters should be more than dialogue dispensers. A character may have:

- Identity and personal background.
- Daily routine, current goals, and needs.
- Relationships and opinions.
- Knowledge and memories of relevant interactions.
- Availability and a current situation.
- Resources, responsibilities, and constraints.

Character memory should be selective and meaningful. Characters should remember important events and patterns, not necessarily every inconsequential line.

### 4.4 Economy and possessions

Money, income, expenses, prices, ownership, and access should be represented as simulation state. The player should not be able to acquire resources by simply claiming to have them.

Potential areas include employment, purchases, bills, housing, services, savings, debt, and business ownership. The initial prototype should implement only a small coherent subset.

### 4.5 Player condition

The player may have needs and capabilities such as energy, health, skills, experience, and reputation. These should matter when relevant without turning every action into a tedious needs-management task.

### 4.6 Events and consequences

Events may be scheduled, triggered by conditions, or emerge from character/world activity. Consequences can be immediate or delayed.

The game should distinguish between:
- **Guaranteed outcomes:** deterministic results when requirements are met.
- **Conditional outcomes:** results affected by skills, resources, context, or relationships.
- **Uncertain outcomes:** risks resolved by explicit simulation rules, not arbitrary narrative convenience.

## 5. Narrative and presentation

The game is text-first. Text is the primary way the player understands the world, but it should be concise and purposeful.

The presentation should favor natural descriptions over a raw debug-log aesthetic. Structured information can appear when it improves clarity (for example, a time, location, balance, or notification).

Avoid:
- Long paragraphs for routine actions.
- Repeating information the player already knows.
- Explaining hidden mechanics unnecessarily.
- Presenting every possible action in every scene.
- Making the narrator sound like a chatbot discussing the game.

The exact narrative voice and visual layout remain open design questions.

## 6. Simulation integrity

The game must maintain a clear separation between **player intent**, **action validation**, **world resolution**, and **narrative presentation**.

A useful conceptual pipeline:

1. Interpret the selected action or optional free-action request.
2. Identify the intended target and action.
3. Check whether the action is possible in the current world state.
4. Check requirements: access, items, money, skills, time, character availability, and other conditions.
5. Resolve the action using explicit game rules.
6. Apply state changes.
7. Generate a concise description of the actual result.
8. Generate the next relevant choices from the updated state.

Narrative text must describe the result of the simulation; it must not silently invent state changes. If AI or language models are used, they should assist with interpretation and presentation while authoritative game state and consequential rules remain controlled by the game.

## 7. Example experience

**Situation**

It is 7:30 AM. The player wakes up in their apartment. Their phone is vibrating on the nightstand.

**Choices**

- Check the phone.
- Get out of bed.
- Go back to sleep.

The player chooses **Check the phone**.

**Result**

There is a message from the landlord about overdue rent and a message from the player's boss asking them to come in early.

**New choices**

- Open the landlord's message.
- Open the boss's message.
- Put the phone down.

The player opens the landlord's message. The game presents the message and a small number of contextually appropriate responses. The player can ask for more time, propose a payment date, or call the landlord.

The game checks the player's circumstances and the landlord's response. It does not guarantee that the landlord agrees. The result may affect the relationship, future housing security, and the player's available money or commitments.

This example demonstrates the intended pattern: a simple visible interaction can lead into deeper systems without exposing those systems prematurely.

## 8. Scope strategy

The long-term vision is broad, but the first playable version must be narrow.

Do not attempt to simulate an entire society immediately. Prove that a small world can feel reactive and offer meaningful freedom.

### 8.1 Suggested prototype

Build one small neighborhood or similarly contained setting with:

- One player character and a basic starting situation.
- A home location and a few nearby destinations.
- A small cast of characters with simple schedules and relationship state.
- A working clock and action time costs.
- A basic money/inventory model.
- A few coherent activities (for example: communicate, shop, work, travel, rest).
- Contextual choices and progressive discovery.
- A limited optional free-action mechanism, if it can be validated reliably.
- Persistent state across a play session.

### 8.2 Prototype success criteria

The prototype is successful if:

- Players understand what they can do without reading a manual.
- The interface rarely presents an overwhelming number of choices.
- Players discover useful interactions naturally.
- Actions produce consistent, understandable consequences.
- Characters and the world retain relevant state.
- Players can create different short stories from the same starting situation.
- The experience feels like playing a life simulator, not chatting with a text generator.

### 8.3 Explicit non-goals for the first prototype

- Simulating every possible real-world activity.
- A huge open world.
- Hundreds of fully simulated characters.
- Perfect natural-language understanding.
- Unrestricted actions that bypass rules.
- Complex realism that adds friction without creating interesting decisions.

## 9. Technical design principles

These are architectural principles, not a finalized implementation plan.

- **Authoritative state:** Store consequential facts as structured game data.
- **Explicit actions:** Represent actions with clear types, targets, requirements, costs, and effects.
- **Context-aware choice generation:** Generate a small set of actions from current state.
- **Validation before resolution:** Never apply an action before checking its requirements.
- **Deterministic core where practical:** Keep money, inventory, time, ownership, and other critical state changes under predictable game logic.
- **Narrative separated from mechanics:** Descriptions should reflect resolved outcomes.
- **Save/load support:** Persistent state is central to a life simulator and should be considered early.
- **Expandable systems:** New activities should connect to shared world systems instead of requiring a separate one-off framework each time.

## 10. Risks and design questions

### Key risks

- **Choice overload:** Too many visible options undermine the core experience.
- **Shallow interactions:** Many menu choices are not useful if they all lead to superficial outcomes.
- **Inconsistent simulation:** Contradictory state destroys trust in the world.
- **Excessive micromanagement:** Realism can become busywork.
- **Unbounded scope:** “Do almost anything” must be achieved through reusable systems, not an endless list of individually scripted actions.
- **Repetitive text:** Descriptions and options must respond to context rather than repeat generic templates.

### Open questions

These are intentionally unresolved; they should be answered through further design discussion and prototyping.

1. What setting and tone should the world have?
2. Should the player create a character, or begin with a predefined life situation?
3. How should the world be navigated: named locations, maps represented in text, or another structure?
4. How much time passes for common actions?
5. Which life systems are essential to the first prototype?
6. How should optional free actions be entered and validated?
7. What is the ideal amount of narrative description versus structured interface information?
8. Should the simulation run only when the player acts, or should selected world systems progress in the background?

## 11. Current design decisions

The following points are established by the current concept discussion:

- The game is a text-based life simulator.
- The player should feel able to do almost anything, within a coherent simulation.
- It is not a wish-fulfilment text generator.
- The primary interaction model is contextual options, not unrestricted typing.
- Only a small number of relevant choices should be visible at once.
- Deeper options should be revealed progressively as the player interacts.
- The world should support persistent state and meaningful consequences.
- The long-term goal is breadth and depth; the initial implementation must prove the core loop in a small scope.

---

*This document is a starting point, not a locked specification. Update it as design decisions are discussed and tested.*


## 12. Discovery, knowledge, and hidden opportunities

### 12.1 The world is larger than the player's knowledge

The simulation and the player's knowledge must be treated as separate layers.

People, places, activities, services, connections, and opportunities can exist in the world without being known to the player. The game should not automatically expose every available system or action just because the underlying simulation contains it.

The player discovers the world through play: conversations, observation, exploration, experimentation, finding objects, overhearing information, witnessing events, and following leads. Some content may remain undiscovered for an entire playthrough.

This means two players can inhabit the same simulated world but encounter different parts of it because they pursued different leads and developed different knowledge.

### 12.2 Discovery unlocks awareness, not guaranteed success

Discovery should add relevant knowledge, contacts, leads, or actions to the player's available context. It does not guarantee that an opportunity will work, that another character will cooperate, or that the player has the resources to act on it.

For example, asking an unfamiliar person about a local connection might reveal a name or lead only if the conversation and circumstances support it. The player may then need to find that person, build trust, or meet other requirements.

### 12.3 Situational action availability

An action should appear only when it is both contextually relevant and known or reasonably discoverable by the player character.

Availability can depend on:
- **Inventory and equipment:** What the player is carrying or has access to.
- **Location and situation:** Where the player is and what is happening.
- **Knowledge:** What the character has learned, noticed, or been told.
- **Capabilities and condition:** Skills, health, physical ability, and other character state.
- **Relationships and contacts:** Who the player knows and the current state of those connections.
- **World state:** Timing, schedules, security, ownership, active events, and other conditions.

A convenience store interaction illustrates this principle. Ordinary shopping and conversation options may be visible by default. A more extreme option, such as attempting a robbery, should not be surfaced unless the character's circumstances make that possibility available—for example, because they are carrying a relevant weapon. Even then, selecting it begins an uncertain action with serious possible consequences; it does not guarantee success.

Similarly, a player who never asks the right questions, follows relevant leads, or encounters the right people may never discover a particular underground contact or activity. The game should not reveal that content through a global menu or unsolicited tutorial.

### 12.4 Discovery channels

Discovery should not be limited to dialogue choices. Possible channels include:
- Direct conversations and carefully chosen questions.
- Observing people, objects, routines, and environmental details.
- Overhearing conversations or being told information indirectly.
- Finding notes, messages, objects, or other evidence.
- Witnessing events as they happen.
- Exploring locations and returning at different times.
- Learning through previous attempts and their consequences.

The game should make discoveries legible without over-explaining hidden systems. A clue can create curiosity or a lead without immediately revealing every step that follows.

### 12.5 Design rule: do not confuse possibility with awareness

When generating choices, the game should consider at least three distinct questions:

1. **Does this action exist in the simulation?**
2. **Does the player character know enough to consider or attempt it?**
3. **Are the action's immediate requirements currently satisfied?**

Only actions that pass the relevant awareness and availability checks should normally be shown. The optional free-action mechanism may let players test an idea they have conceived themselves, but it must still validate knowledge, requirements, and world rules. It must not expose hidden content or grant knowledge the character has not acquired.

## 13. Updated design decisions

The following decisions extend the current concept:

- The player's knowledge is separate from the full state of the simulated world.
- The game should not reveal every activity, contact, location, or opportunity through menus or tutorials.
- Players discover content organically through dialogue, observation, exploration, experimentation, objects, overheard information, and events.
- Contextual actions are conditional on both the character's circumstances and what the character knows.
- Discovery reveals leads and possibilities; it does not guarantee access, cooperation, or success.
- Some content may remain undiscovered if the player never follows the relevant leads.


## 14. NPC autonomy and independent lives

### 14.1 NPCs are people in the simulation, not player services

NPCs should have lives that matter independently of the player. They do not exist solely to provide quests, dialogue, services, or reactions when the player is nearby. Their routines and decisions continue to be driven by their own circumstances.

An NPC may have work, relationships, obligations, ambitions, financial problems, personal habits, and conflicts. They can make plans, change their minds, make mistakes, and experience consequences whether or not the player is involved.

The player may influence an NPC's life, but should not be the reason that NPC has a life in the first place.

### 14.2 Goal-driven autonomy (established direction)

The intended foundation is **independently goal-driven NPCs**.

NPCs have personal goals and make decisions based on their needs, responsibilities, resources, relationships, personality, knowledge, and current circumstances. Their plans can change when circumstances change. They can fail to achieve goals, choose poorly, create new problems, or resolve existing ones.

This is the chosen design direction over purely schedule-driven NPCs. Schedules remain useful as routines and constraints, but should not be the complete explanation for NPC behavior.

Fully autonomous, highly complex life simulation remains a possible long-term ambition, not a requirement for the initial implementation. The first goal is believable goal-driven behavior within a manageable scope.

### 14.3 NPC decision context

An NPC's decisions may be influenced by:

- **Needs and condition:** Rest, hunger, health, comfort, stress, and other relevant needs.
- **Responsibilities:** Work shifts, rent, bills, appointments, dependants, and promises.
- **Personal goals:** Short-term tasks and longer-term ambitions.
- **Relationships:** Trust, affection, resentment, obligations, and social pressure.
- **Personality:** Traits such as patience, impulsiveness, caution, generosity, or risk tolerance.
- **Knowledge and beliefs:** What the NPC knows, suspects, misunderstands, or falsely believes.
- **Resources and constraints:** Money, possessions, housing, employment, time, and access.
- **Recent events and memories:** Experiences that meaningfully alter priorities or behavior.

These factors should inform decisions rather than appear only as decorative statistics. They do not all need visible meters or constant numerical updates.

### 14.4 Plans, mistakes, and consequences

NPCs should be able to form plans and attempt to carry them out over time. Plans are not guaranteed scripts: they can be interrupted, abandoned, delayed, or changed by new information and circumstances.

NPCs can make mistakes. They may overspend, miss work, trust the wrong person, misjudge a situation, damage a relationship, or make an impulsive choice. These outcomes should arise from their decision context and the simulation, not from arbitrary events inserted only to create drama.

Consequences should connect to later behavior. For example, an NPC who misses work after a difficult night may receive a warning, become worried about their job, change their spending, or look for other work. The exact chain depends on the world state and the NPC's subsequent decisions.

### 14.5 Limited knowledge and subjective beliefs

NPCs must not have perfect knowledge of the world. Each character should act on information available to them, which may be incomplete, outdated, mistaken, or deliberately deceptive.

NPCs may:
- Hear rumors and misunderstand what they mean.
- Form incorrect assumptions about other people.
- Keep secrets or lie.
- Learn information through their own interactions and observations.
- Remember important events selectively.
- Change their beliefs when they encounter convincing new information.

The simulation should distinguish objective world facts from what an individual NPC believes. A character should not act on information they have no plausible way of knowing.

### 14.6 Relationships and social ripple effects

NPC relationships should evolve through interactions and events, including interactions that do not involve the player. One NPC's decision can affect partners, friends, family, coworkers, or other people in their social circle.

This creates the possibility of emergent stories: arguments, reconciliations, favors, betrayals, job referrals, rumors, and conflicts can develop from NPC-to-NPC activity. These events should be grounded in existing relationships, knowledge, goals, and circumstances.

### 14.7 Simulation continuity when the player is absent

NPC lives should continue when the player is elsewhere or not interacting with them. The world should be able to resolve relevant changes during elapsed time and present their consequences when the player encounters them again.

The player does not automatically receive a complete report of everything that happened. They may learn about changes by speaking to people, observing circumstances, receiving messages, or finding evidence. This preserves the distinction between what happened in the world and what the player knows happened.

The exact background simulation frequency and optimization strategy remain technical design questions. The design requirement is continuity and believable outcomes, not necessarily simulating every NPC at maximum detail every second.

### 14.8 Prototype scope

For the first implementation, use a small cast of NPCs with a limited but coherent set of:
- Personal goals and responsibilities.
- Daily routines and availability.
- Needs and resources that matter to their goals.
- Relationships with a few other characters.
- Selective memories and limited knowledge.
- Decisions that can change plans and produce persistent consequences.

Prioritize a few believable decision loops over a large number of shallow NPCs. The system should demonstrate that NPCs can independently pursue goals, encounter setbacks, adapt, and affect one another without requiring constant player involvement.

## 15. Updated design decisions

The NPC simulation direction established so far:

- NPCs have independent lives and are not merely services or quest providers for the player.
- The chosen foundation is goal-driven autonomy: NPCs make decisions based on their own circumstances and priorities.
- Schedules provide routines and constraints, but do not fully determine behavior.
- NPCs can make mistakes, fail at plans, change priorities, and experience lasting consequences.
- NPCs have limited and potentially incorrect knowledge; they should not act on facts they could not plausibly know.
- Relationships and events can evolve between NPCs without player involvement.
- NPC lives continue while the player is absent, while the player only learns about events through plausible channels.
- Fully autonomous, highly complex simulation is a long-term ambition; the prototype should prove a small, believable version first.
