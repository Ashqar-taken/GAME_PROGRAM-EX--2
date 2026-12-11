# GAME PROGRAMMING - EX - 2

## EXP - 2 Create a player movement using character, collectable, player health and score.

### Name : Ashqar Ahamed S T
### Reg no : 212224240018

## Aim
Create a playable third-person character in Unreal Engine that can move and run, collect coin-like collectibles, track a Score and Player Health, and display both on-screen (UI). 

## Overview:

1. **Player Character (BP_PlayerCharacter)** — handles movement, input, health, and overlaps with collectables.
2. **Collectable (BP_Collectable)** — simple actor with collision that gives score (and optionally health) when overlapped.
3. **UI (WBP_HUD)** — UMG Widget showing Score and Health values.
4. **GameMode / PlayerState** — (optional) hold persistent Score/HighScore across respawns.
5. **Game flow** — pickup increments Score, maybe plays sound/particle and destroys the collectable; health decreases on damage, and player dies or respawns when health ≤ 0.

## Step-by-step Implementation (Blueprint-first)

### 1. Project & Input Setup

* Create a Third Person Blueprint project (or use your existing ThirdPersonMap).
* Open **Project Settings → Input** and ensure these mappings exist:

  * **MoveForward** (W / Up arrow)
  * **MoveRight** (A/D or Left/Right)
  * **Turn** / **LookUp** (mouse)
  * **Jump** (SpaceBar)
  * **Run** (Left Shift) — optional if you want sprint

### 2. Player Character Blueprint (BP_PlayerCharacter)

1. Duplicate the existing `ThirdPersonCharacter` (or create a new `Character` blueprint) and name it `BP_PlayerCharacter`.
2. Variables to add (Expose where useful):

   * **Score** (Integer) — default 0
   * **MaxHealth** (Float) — e.g. 100.0
   * **Health** (Float) — default equal to MaxHealth
   * **bIsRunning** (Boolean) — if you want sprinting
3. Movement (in Event Graph):

   * Use `Add Movement Input` hooked to `MoveForward` and `MoveRight` axis mappings.
   * Use `Turn` and `LookUp` to rotate camera.
   * If using Run: on `Run` Pressed set `Max Walk Speed` on the Character Movement component (e.g. 1200) and reset on Released (600 default).
4. Health functions:

   * **Function: ApplyDamage(float DamageAmount)**

     * Subtract `DamageAmount` from `Health`.
     * If `Health <= 0` → call `OnDeath` event (disable input, play animation, respawn or show Game Over).
     * Update HUD (call event to update widget binding).
   * **Function: AddHealth(float HealAmount)**

     * Add to `Health` but clamp to `MaxHealth`.
     * Update HUD.
5. Score management:

   * **Function: AddScore(int Amount)**

     * `Score = Score + Amount` → update HUD.

### BP_Collectable → OnComponentBeginOverlap (Sphere)

* Other Actor → Cast To BP_PlayerCharacter
* Branch (if cast success)

  * Call `AddScore(ScoreValue)` on Player Character
  * If `GiveHealth > 0` Call `AddHealth(GiveHealth)`
  * Play Sound at Location
  * Spawn Emitter at Location
  * Destroy Actor

### BP_PlayerCharacter → AddScore (Custom Event)

* Input: Amount (int)
* Score = Score + Amount
* Call `UpdateScoreDisplay` on the HUD widget reference
* (Optional) Play pickup sound, animate, or show floating text

### BP_PlayerCharacter → ApplyDamage (Custom Event)

* Input: Damage (float)
* Health = Health - Damage
* If Health <= 0

  * Call `OnDeath` (Disable Input; show Game Over)
* Update HUD: Call `UpdateHealthDisplay`

## Output:

### Health Updating function:

<img width="1427" height="737" alt="update_health_function" src="https://github.com/user-attachments/assets/6dd45b4c-0901-40d9-85ce-b0d65996ae26" />

### UI Designer:

<img width="962" height="633" alt="Designer" src="https://github.com/user-attachments/assets/b4f79fab-836b-4711-bde3-85eed3d36ccb" />

### Add to viewport:

<img width="1141" height="686" alt="Adding Health WIdget to viewport" src="https://github.com/user-attachments/assets/762e0b0a-e593-4166-bd40-d45235332c4c" />

### Coin Actor:

<img width="1917" height="1020" alt="BP_Actor_Coin" src="https://github.com/user-attachments/assets/2399e9fc-c86a-44bd-9545-bc6505f94144" />

### UI:

<img width="922" height="618" alt="Score widget" src="https://github.com/user-attachments/assets/e8153630-e6a0-415d-bb8c-3ac10a684845" />

### Score Function:

<img width="1187" height="570" alt="Update_Score" src="https://github.com/user-attachments/assets/13315787-3774-4b25-86f1-bd08106154b6" />

### Display:

<img width="827" height="612" alt="BP_thirdPerson" src="https://github.com/user-attachments/assets/a5ac8839-f71b-4c1f-997e-485186fcec1b" />


## RESULT
The AI character successfully roams within the defined NavMesh area, choosing random destinations at intervals using the Behavior Tree logic.
