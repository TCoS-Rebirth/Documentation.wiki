Raw
<pre><code>
struct S2C_NPC_ADD {
  int actorID // /relevanceID
  int typeID // RessourceID / base Type (should/can be same as NPCCharacter) 68054 = Abiditan, 68056 = Baccus
  int ownerID
  FVector position
  int maxHealth
  float physique
  float morale
  float concentration
  int fame
  int pep
  int NPCCharacter
  int count0
  count0 * {
    DWORD unknown0
  }
  FVector netDest //mNetDestination
  BYTE unknown4
  int targetID
  FVector netFocusLoc //mNetFocusLocation
  Rotator defaultRot //mDefaultRotation 
  //Characterstream?
  BYTE ePawnState pawnState
  DWORD unknown8
  DWORD unknown9
  DWORD unknown10
  int visibility
  int shiftableTypeID // shiftableAppearance
  int factionID //taxonomy, 77464=ousted, 77467=Enclave
  //NPCStatsStream
  float health
  BYTE unknown11 //0x02, 0x03 = turned 180°, 0xFF = frozen /act a little bit like ENPCMovementFlags (but for flags there is too little room?)
  DWORD unknown12
  DWORD unknown13
  //CombatStateStream
  BYTE inCombat
  DWORD unknown14
  DWORD unknown15
  int numEffects
  numEffects * {
    int effectID //should be
  }

struct S2R_GAME_NPCPAWN_SV2REL_FOCUSLOCATION {
  int actorID
  FVector focusPoint
}

struct S2R_GAME_NPCPAWN_SV2REL_MOVE {
  int actorID
  byte ENPCMovementFlags movementFlag
  FVector destination
}

struct S2R_GAME_NPCPAWN_SV2REL_STOPMOVEMENT {
  int actorID
  FVector position
}

struct C2S_GAME_PLAYERCONVERSATION_CL2SV_INTERACT {
  int actorID // (the player)
  int targetID
}

struct C2S_GAME_PLAYERCONVERSATION_CL2SV_REACT{
  int actorID
  int targetID
}

<code></pre>

Move is sent once, followed by a stopmove, when a player talks to the npc or similar events.
movementFlag determines client side movementspeed of the npc, so the real speed in units/s needs to be found (for the server) to keep client/server in sync

// for the player it looks like (baseMovespeed * moveSpeedModifier)/s  
// NPC Normal speed = ~200units/s

Also: it's possible that the npc gets stuck in the ground. In this case the client will print an error to the console and teleport that npc directly to his destination