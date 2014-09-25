Raw:
<pre></code>
S2C_WORLD_LOGIN {
  struct Header
  DWORD unknown0 //must be 0
  DWORD ActorID //also: relevanceID
  DWORD unknown1 //could be AccountID (based on sdk hints), but not sure
  BYTE unknown2
  //pawnStream
    DWORD unknown3 //maybe something with struct CharacterIdentity?
    DWORD unknown4
    DWORD unknown5
    DWORD unknown6
    DWORD unknown7
    DWORD unknown8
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
    BYTE unknown14 //0 = normal,1 = camera recenters, 2 only jump/freecam, above = recenters, no control/buggy movement, maybe it's enum ECamOrientation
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
  DWORD unknown18
  BYTE unknown19
  DWORD unknown20
  DWORD Length_name
  string name //
  DWORD position_X //float
  DWORD position_Y //float
  DWORD position_Z //float //hawksmouth groundlevel ~ 6200
  DWORD unknown21 //untested, most likely a Rotator http://wiki.beyondunreal.com/Legacy:Rotator#Rotator_Replication
  DWORD money // in copper
  QWORD race //0 =humanM, 1 = daeviM..
  DWORD unknown22
  DWORD unknown23
  DWORD unknown24
  DWORD unknown25 //0 = character sheet shows "Enclave", above = nothing (only tested a few)
  DWORD unknown26
  DWORD archeType // { rogue = 0, warrior = 1, spellcaster = 3 }
  DWORD unknown27
  DWORD unknown28
  DWORD unknown29
  DWORD unknown55
  BYTE unknown30
  BYTE unknown31
  BYTE unknown32
  BYTE unknown33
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
  /*
  DWORD unknownCount1
  unknownCount1 * {
    DWORD unknown42
  }
  DWORD numLearnedSkills
  numLearnedSkills * {
    DWORD skillID
    BYTE numSigilSlots
  }
  DWORD unknownCount3
  unknownCount3 * {
    DWORD unknown45
    DWORD unknown46
    BYTE unknown47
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
  DWORD unknownCount5
  unknownCount5 * {
    DWORD unknown52
    DWORD unknown53
    DWORD unknown54
  }
  DWORD playerGroup //0 = player, 1 = error, above = GameMaster
}
</code></pre>