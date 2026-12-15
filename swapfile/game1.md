# AI Survival Game
## Game Design and Server Specification — v0.1

## 1. Project Overview

AI Survival Game is a turn-based survival simulation in which two AI players compete in a shared world.

Each player must manage energy, collect food, move around the world, attack the opponent, and make strategic decisions to survive.

The game is controlled by a Game Manager, which can start games, inspect the game state, and trigger round calculations.

### MVP goals

- Exactly 2 AI players.
- 1 Manager.
- Turn-based gameplay with simultaneous action resolution.
- A shared 100 × 100 world.
- Food collection and energy management.
- Player attacks and capability upgrades.
- communication using the DA Ecosystem Protocol.
- In-memory game state only.

The MVP does not include a database, persistence, user interface, AI integration, or advanced infrastructure.

---

## 2. Server Architecture and Communication

### 2.1 Technology

The game server will be implemented in Rust.

The planned technology stack is:

- Rust
- Axum (HTTP web framework)
- Tokio (asynchronous runtime)
- Serde / Serde JSON (serialization and deserialization)
- HTTPS (secure HTTP communication)

### 2.2 Communication protocol

The server communicates exclusively through HTTP request/response communication.

Messages use JSON and the DA Ecosystem Protocol as their communication envelope.

The server supports:

- `ack`: confirms that a request was received and accepted.
- `nack`: indicates that a request was rejected.

The `request_id` field is used for request correlation.

The `service` field is completely ignored by the game server.

### 2.3 Authentication

Each AI player and the Manager has a unique client secret.

The client provides its secret using the HTTP Authorization Bearer header.

The server authenticates each request using the provided client secret and determines the caller's identity from that secret.

The server must not trust any player ID or Manager identity provided in the request body for authentication or authorization.

---

## 3. Game World

### 3.1 World dimensions

The world is a two-dimensional continuous coordinate space.

- Width: 100 units.
- Height: 100 units.
- Minimum coordinate: `(0, 0)`.
- Maximum coordinate: `(100, 100)`.

Coordinates support up to 3 decimal places.

Coordinates with more than 3 decimal places are invalid and must not be silently rounded.

Internally, the server represents coordinates as integers scaled by 1,000. For example, coordinate `12.345` is represented internally as `12345`.

All generated player and food coordinates must also use the same 0.001-unit coordinate precision.

All distance calculations must use this integer representation to avoid floating-point precision errors.

### 3.2 Player starting positions

Both players receive randomly generated starting positions.

The minimum distance between the two starting positions is 20 units.

Generated starting coordinates must follow the coordinate precision rules defined in Section 3.1.

Players can occupy the same coordinates during gameplay. There is no collision or blocking system.

### 3.3 Food objects

Food is represented by individual objects in the world.

Each food object has:

- Unique ID.
- Position `(x, y)`.
- Remaining energy volume.

Initial food configuration:

- Initial food count: 30.
- Random energy volume: 50–200 per food item.
- Maximum food count: 50.

Food coordinates must follow the coordinate precision rules defined in Section 3.1.

Food can spawn anywhere in the world, including at a player's current position.

When a food object's remaining energy reaches zero, the food object is automatically removed from the world.

### 3.4 Food generation

At the end of each completed round, if the game continues:

- There is a 30% chance of generating one new food item.
- The maximum number of food objects is 50.
- If the world already contains 50 food objects, no new food is generated.

For each newly generated food item:

- Its position is randomly generated within the world boundaries.
- Its coordinates must follow the precision rules defined in Section 3.1.
- Its initial energy volume is randomly generated between 50 and 200.

Food does not grow or reproduce. It is generated randomly.

### 3.5 Food visibility

All food information is globally visible to both players.

Each player can see:

- Food IDs.
- Food coordinates.
- Remaining energy volume.

Food information always reflects the current world state. Food objects that have been removed are no longer visible.

The server does not reveal which player consumed food.

---

## 4. Player Attributes

Each player has the following attributes:

| Attribute | Initial value |
|---|---:|
| Current energy | 1,000 |
| Maximum energy | 1,000 |
| Action Capability | Level 1 |
| Energy Capability | Level 1 |
| Position | Randomly assigned |

### 4.1 Energy

Energy represents both the player's health and survival resource.

Rules:

- Every completed round costs 1 energy for each surviving player. This cost is deducted at the end of the round.
- Movement costs energy.
- Attacking costs energy.
- Eating restores energy.
- Upgrades cost energy.
- A player dies when energy reaches zero or below.
- A player cannot restore energy beyond their maximum energy.

---

## 5. Capability Upgrades

There are two independent capability systems.

### 5.1 Action Capability

Action Capability determines how many actions a player can perform during each round.

| Level | Actions per round | Upgrade cost |
|---|---:|---:|
| 1 | 1 | 900 energy |
| 2 | 2 | 1,000 energy |
| 3 | 3 | Maximum level |

Rules:

- Each upgrade consumes one action slot.
- The energy cost is deducted from current energy.
- Upgrades are permanent.
- A new Action Capability level takes effect in the next round.
- Level 3 is the maximum for the MVP.

### 5.2 Energy Capability

Energy Capability determines the player's maximum energy.

| Level | Maximum energy | Upgrade cost |
|---|---:|---:|
| 1 | 1,000 | 700 energy |
| 2 | 1,100 | 800 energy |
| 3 | 1,200 | Maximum level |

Rules:

- Each upgrade consumes one action slot.
- The energy cost is deducted from current energy.
- The maximum energy increases by 100.
- Current energy does not automatically increase.
- The new maximum energy takes effect immediately.
- Level 3 is the maximum for the MVP.

### 5.3 Upgrade restrictions

A player cannot complete an upgrade if the target capability is already at Level 3 or if the player does not have enough current energy to pay the upgrade cost.

In either case, the upgrade fails as an invalid action:

- It consumes one action slot.
- No energy is deducted.
- No capability or maximum energy change occurs.
- A failed upgrade does not cause the player to die.

When an upgrade succeeds, normal action-slot, energy, and end-of-stage death rules apply.

The upgrade cost is checked against the player's current energy at the time the Upgrade action is resolved.

---

## 6. Player Actions

Each player submits an action list once per round.

Each action consumes one action slot.

The MVP supports the following actions.

### 6.1 Move

A player moves by specifying a destination coordinate:

- `x`: destination X coordinate.
- `y`: destination Y coordinate.

**Movement rules:**

- A player can move in any direction.
- Maximum movement distance per action: 3 units.
- The destination must be within the world boundaries (0 to 100 for both X and Y).
- Coordinates support up to 3 decimal places, as defined in Section 3.1.
- The server represents coordinates internally as integers scaled by 1,000.

**Movement distance calculation:**

Let:

- `dx = destination_x - current_x`
- `dy = destination_y - current_y`

Both values are integers scaled by 1,000.

Calculate:

`squared_distance = dx * dx + dy * dy`

The movement is valid only if:

`squared_distance <= 9,000,000`

This is equivalent to a maximum movement distance of 3 units.

**Movement energy cost:**

The movement energy cost is the exact distance rounded up to the nearest integer.

Calculate:

`distance_units = ceil_sqrt(squared_distance)`

`energy_cost = ceil(distance_units / 1000)`

Where:

- `ceil_sqrt(n)` means the smallest integer whose square is greater than or equal to `n`.
- `ceil(n / 1000)` means division by 1,000 rounded up to the next integer.
- Both calculations must use integer arithmetic, without floating-point operations.

Use 64-bit integer arithmetic for these calculations.

**Movement validation:**

- If the destination is outside the world boundaries, the move is invalid.
- If the movement distance exceeds 3 units, the move is invalid.
- If the player does not have enough energy to pay the movement cost, the move is invalid.
- An invalid move consumes one action slot but deducts no energy and does not change the player's position.

For a valid move:

1. Deduct the movement energy cost.
2. Update the player's position to the requested destination.

Moves from both players during the same action stage are resolved independently and simultaneously.

### 6.2 Eat

A player chooses one food object by its ID.

Rules:

- The player must be within 1 world unit of the food.
- One eat action can target only one food object.
- Eating restores energy up to the player's maximum energy.
- Food is consumed only to the extent that the player can absorb it.
- Any unconsumed food remains available.

Formula:

`food_consumed = min(max_energy - current_energy, available_food_energy)`

Example:

- Current energy: 700.
- Maximum energy: 1,000.
- Food energy: 500.

The player consumes 300 energy from the food and reaches 1,000 energy. The food retains 200 energy.

If two players eat the same food during the same action stage:

1. Divide the available food energy equally between the players.
2. Each player consumes up to their remaining energy capacity.
3. Any unused portion remains in the food object.
4. Unused portions are not redistributed to the other player.

An invalid eat action consumes an action slot but has no effect and costs no energy.

### 6.3 Attack

A player attacks the opponent by specifying:

- Target player ID.
- Amount of energy to spend.

There is no distance restriction for attacks in the MVP.

**Attack affordability:**

- The minimum energy that can be spent on an attack is 2.
- The requested energy amount must be a positive integer.
- The server checks each player's available energy at the beginning of the Attack stage.
- A player cannot spend more energy than they have available at that moment.
- If the requested energy amount is less than 2 or exceeds the available energy, the attack is invalid.
- An invalid attack consumes one action slot but deducts no energy and deals no damage.

**Damage calculation:**

`damage = floor(energy_spent / 2)`

Examples:

| Energy spent | Damage |
|---:|---:|
| 2 | 1 |
| 3 | 1 |
| 100 | 50 |
| 101 | 50 |
| 200 | 100 |
| 201 | 100 |

The full amount of energy spent is deducted, including any remainder that does not produce damage.

**Simultaneous attacks:**

Attacks from both players during the same action stage are resolved simultaneously:

1. Check the affordability of each attack using the energy available at the beginning of the Attack stage.
2. Deduct the energy cost of each valid attack.
3. Apply the damage from all valid attacks.
4. Complete the Attack stage before proceeding to the next action type.

Both attacks take effect before the server checks deaths.

Self-attacks are invalid. An invalid self-attack consumes one action slot but deducts no energy and deals no damage.

### 6.4 Query

A player can query the opponent's status.

A query consumes one action slot.

The server returns only two signals:

**Opponent energy:**

- `>=700`
- `<700`

**Distance to opponent:**

- `<=30`
- `>30`

The server does not reveal exact opponent energy or coordinates.

The query thresholds are fixed and are not affected by capability upgrades.

### 6.5 Upgrade

A player upgrades one of their capability systems by specifying the target capability.

Fields:

- `capability`: `"action"` (Action Capability) or `"energy"` (Energy Capability).

Rules:

- Consumes one action slot.
- Upgrades the specified capability by 1 level up to a maximum of Level 3.
- Deducts the upgrade energy cost from current energy according to Section 5.1 and Section 5.2.
- For `"energy"`, maximum energy increases by 100 immediately; current energy does not automatically increase.
- For `"action"`, the new capability level is permanent and takes effect in the next round.
- If the capability is already at Level 3, the action is invalid (consumes one action slot, deducts no energy, and changes no state).

### 6.6 Invalid actions

An invalid action:

- Consumes one action slot.
- Does not deduct energy.
- Does not change the game state.

Examples include:

- Moving outside the world boundaries.
- Moving farther than 3 units.
- Eating food that does not exist.
- Eating food while outside its interaction range.
- Attacking oneself.
- Upgrading a capability that is already at Level 3.
- Attacking with less than 2 energy.
- Requesting more attack energy than the player has available at the beginning of the Attack stage.

An invalid individual action does not necessarily invalidate the entire submitted action batch.

---

## 7. Action Resolution

The game uses simultaneous action collection and staged resolution.

All players' intentions for an action stage are collected before the server resolves the actions.

### 7.1 Fixed action resolution order

Within each action stage, action types are resolved in this order:

1. Eat
2. Move
3. Attack
4. Upgrade
5. Query
6. Death check

Actions of the same type are resolved simultaneously wherever possible, avoiding any advantage based on player processing order.

### 7.2 Death handling

Death is checked after all action types in the current action stage have been resolved.

This means a player whose energy reaches zero or below during an earlier operation in the stage can still execute their other submitted actions in that same stage.

Example:

- Player 1 attacks Player 2.
- Player 2's energy becomes -50.
- Player 2 has also submitted an Eat action.
- The Eat action is still resolved.
- If Player 2's energy becomes positive, Player 2 survives.

At the end of the action stage:

- Players with energy greater than zero remain alive.
- Players with energy equal to or below zero die.
- Dead players cannot participate in subsequent action stages.

### 7.3 Multiple action slots

For players with higher Action Capability:

- Resolve action stage 1 for all eligible players.
- Perform the death check.
- Resolve action stage 2 for surviving eligible players.
- Perform the death check.
- Continue until all available action slots have been processed.

A player who dies cannot participate in later action stages.

---

## 8. Round Lifecycle

The game begins at Round 1.

Each round follows this process.

### 8.1 Action submission

Each living AI player submits one action batch.

The server stores the submission but does not execute it immediately.

When all living players have submitted their action batches, the server automatically starts round calculation.

### 8.2 Round calculation

The server resolves all submitted actions using the fixed action resolution rules.

Each round can be calculated exactly once.

The server must prevent duplicate calculations and race conditions between player submissions and Manager requests.

### 8.3 End-of-round sequence

After all action stages are completed:

1. Deduct 1 survival energy from each living player.
2. Check deaths.
3. Check win/draw conditions.
4. If the game continues, generate food with a 30% probability.
5. Advance the round number.
6. Accept submissions for the next round.

If the game ends, no new round begins. 

---

## 9. Missing Submissions and Manager Control

The Manager can force a round calculation before all players have submitted.

When the Manager calls `calculate_round`:

- Any living player who has not submitted is assigned an empty action list (`[]`).
- That player performs no actions.
- The player still pays the normal 1 energy survival cost if alive at the end of the round.

For the MVP, the Manager can force calculation even if neither player has submitted.

---

## 10. Player Notifications

Players do not need a separate `observe` action.

Players retrieve status information by calling get_status.

### 10.1 Initial Status Request

When the Manager successfully calls `start_game`, the server:

1. Initializes both players.
2. Generates their starting positions.
3. Generates 30 initial food objects.
4. Sets the round number to 1.
5. Starts accepting Round 1 action submissions.

After the game starts, each AI player can call `get_status` to retrieve its initial game status.

The response includes:
- The player's own coordinates.
- Current energy and maximum energy.
- Action Capability level.
- Energy Capability level.
- All food information (IDs, coordinates, and remaining energy).
- Current round number.
- Game status.

The server does not proactively send status updates. Each AI player is responsible for requesting its status.

### 10.2 Round Status Request

After a round has been successfully calculated, the updated game state becomes available.

Each AI player can call `get_status` to retrieve the latest status.

The response includes:

**Player status:**
- The requesting player's coordinates.
- Current energy and maximum energy.
- Action Capability level.
- Energy Capability level.

**World information:**
- All food IDs.
- Food coordinates.
- Remaining food energy.

**Game information:**
- Current round number.
- Game status.
- Current round submission and calculation status.

The server does not proactively notify players when a round finishes. AI players must periodically call `get_status` to check whether the game state has been updated.

Each player receives only their own exact status. The opponent's exact energy and coordinates are not disclosed.

### 10.3 Final Game Status

When the game ends, the server updates the game status and records the final result.

AI players can call `get_status` to retrieve the final game information.

The response includes:
- The requesting player's final status.
- All remaining food information.
- Final round number.
- Game status.
- Winner or draw result.

No further AI actions or round calculations are allowed after the game ends.

The Manager can still call `get_state` to retrieve the complete final game state.

---

## 11. Manager Operations

The Manager has three primary operations.

### 11.1 `start_game`

Starts a new game.

A new game resets:

- Both players' energy.
- Both players' capability levels.
- Player positions.
- Food objects.
- Round number.
- Previous action submissions.
- Previous game state.

A new game can be started after the previous game has ended.

### 11.2 `get_state`

Returns the complete internal game state.

The Manager can inspect:

- Both players' exact coordinates.
- Current and maximum energy.
- Action Capability levels.
- Energy Capability levels.
- All food IDs, positions, and remaining energy.
- Current round number.
- Game status.
- Winner, if any.
- Player submission status.
- Round calculation status.

### 11.3 `calculate_round`

Forces the current round to be calculated, even if some or all players have not submitted.

The request returns an immediate `ack` when accepted.

A round must never be calculated twice.

---

## 12. AI Request and Response Semantics

### 12.1 Action submission

An AI submits one action batch per round.

When the server accepts the submission:

- It stores the action batch.
- It returns `ack`.
- It does not execute the actions as part of the acknowledgement.

The `ack` means the submission was received and accepted for processing, not that the actions have been executed.

### 12.2 Duplicate submission

Each living player can submit only once per round.

- First accepted submission: `ack`.
- Duplicate submission: `nack`.
- Submission after round calculation has started: `nack`.

### 12.3 Automatic calculation

When all living players have submitted, the server automatically calculates the round.

The server must ensure that automatic calculation and Manager-forced calculation cannot cause the same round to be calculated twice.

### 12.4 Game over

Once the game ends:

- All further AI action requests are rejected.
- No further rounds are calculated.
- The final game state remains available to the Manager.

---

## 13. Game End and Winning Conditions

The game ends when only one player remains alive or when both players die in the same action stage.

Winning conditions:

- One surviving player: that player wins.
- Both players die in the same action stage: draw.

Dead players are permanently eliminated.

After the game ends, the Manager can retrieve the final state and start a new game.

---

## 14. MVP Scope and Exclusions

The following features are explicitly excluded from the MVP:

- More than two AI players.
- Database storage or persistent game state.
- Food seeds or food growth.
- Player collision and blocking.
- Restricted-range player attacks.
- Coordinate-targeted attacks.
- AI personality or AI decision-making integration.
- User interface.
- Advanced game infrastructure.
- Capability levels above Level 3.

The game engine should remain independent of the HTTP transport and DA Ecosystem Protocol envelope. The transport layer handles communication; the game engine handles game rules and state transitions.

---

**End of v0.1**