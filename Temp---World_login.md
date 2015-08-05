Raw:
```cpp
S2C_WORLD_LOGIN {
  struct Header
  DWORD unknown0 //must be 0
  DWORD ActorID //also: relevanceID
  DWORD unknown1 //could be AccountID (based on sdk hints), but not sure
  BYTE unknown2
  //pawnStream <=> PawnLoginStream (see S2C_GAME_PLAYERPAWN_LOGIN_STREAM packet)
    FVector NetVelocity;
    FVector NetLocation;
    BYTE physicsType //1 = walking/normal, 4= flying...
    BYTE unknown9
    BYTE epawnState pawnState //ePawnState { NONE = 0, ALIVE = 1, DEATH = 2 }
    DWORD unknown10
    DWORD baseMoveSpeed //float - 2=normal
    DWORD unknown11 //some kind of flags (550 = green arrow (latency simulation maybe?)
    DWORD visibility // {visible = 0, invisible = 1}
  //pawnStream end
  //PlayerStatsStream
    DWORD famePoints //float
    DWORD pepPoints //float
    DWORD unknown13
    BYTE remainingAttributePoints
    DWORD currentHealth //float
    BYTE eCamOrientation cameraMode // see enums
    DWORD moveSpeed //[1..100]
    struct CharacterStatsRecord characterStats //see Structs
  //playerStatsStream end
    DWORD unknownSlider //int32 portrait vertical bar 1=centered
    DWORD unknown15
    DWORD unknown16
    DWORD unknown17
  //playerEffectsStream
    DWORD numEffects
    DWORD effect * numEffects
  //playerEffectsStream end
//SD_BASE_CHARACTER_INFO ?
  DWORD unknown18 //<= Begininning of SD_CHARACTER_DATA
  BYTE unknown19
  DWORD unknown20
  DWORD Length_name
  string name //
  DWORD position_X //float
  DWORD position_Y //float
  DWORD position_Z //float //hawksmouth groundlevel ~ 6200
  DWORD unknown21
  DWORD money // in copper
  QWORD race //0 =humanM, 1 = daeviM..
  DWORD unknown22 //rotationX (all in Unreal units 32768 = 180°)
  DWORD unknown23 //rotationY 
  DWORD unknown24 //rotationZ
  DWORD Taxonomy faction // ->resourceID
  DWORD unknown26 // <= END of SD_CHARACTER_DATA
  DWORD archeType // { rogue = 0, warrior = 1, spellcaster = 3 } <= SD_CHARACTER_SHEET_DATA ?
  DWORD unknown27
  DWORD unknown28
  DWORD unknown29
  DWORD unknown55
  BYTE unknown30
  BYTE unknown31
  BYTE unknown32
  BYTE unknown33 // <= END of SD_CHARACTER_SHEET_DATA?
  //items
  DWORD numItems
  numItems * {
    DWORD DBID
    DWORD itemTypeID
    BYTE unknown34
    DWORD unknown35
    DWORD slot
    DWORD unknown36
    DWORD unknown37
    BYTE unknown38
    BYTE unknown39
    BYTE unknown40
    DWORD unknown41
  }
// END OF SD_BASE_CHARACTER_INFO ?
  DWORD unknownCount1 // must be 1
  unknownCount1 * {
    DWORD unknown42 // something with skilldeckID, must be 0
  }
  DWORD numLearnedSkills
  numLearnedSkills * {
    int skillID
    byte numSkillSlots
  }
  int numSkilldeckSkills
  numSkilldeckSkills * {
    int unknown45 //probably skilldeckID, must be 0
    int skillID
    byte deckSlot //(0-29, i.e. 5 = second row, first slot)
  }
  DWORD unknownCount4
  unknownCount4 * {
    DWORD unknown48
  }
  DWORD numQuests
  numQuests * {
    DWORD unknown49
    DWORD unknown50
    DWORD questObjective // ID, see static resources
    DWORD unknown51 //questState, actual value to be tested (some complete with 1)
  }
  DWORD persistenVariablesCount
  persistentVariablesCount * {
    int contextID
    int variableID
    int variableValue
  }
  DWORD playerGroup //0 = player, 1 = error, above = GameMaster
}
```