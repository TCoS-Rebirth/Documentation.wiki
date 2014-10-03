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
  { //mDefaultRotation 
    DWORD unknown5
    DWORD unknown6
    DWORD unknown7
  }
      //Characterstream?
  BYTE ePawnState pawnState
  DWORD unknown8
  DWORD unknown9 //baseMoveSpeed?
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

<code></pre>