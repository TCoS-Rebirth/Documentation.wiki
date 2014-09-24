``` cpp
struct CharacterStatsRecord {
      var (CharacterStatsRecord) int Body;
      var (CharacterStatsRecord) int Mind;
      var (CharacterStatsRecord) int Focus;
      var (CharacterStatsRecord) float Physique;
      var (CharacterStatsRecord) float Morale;
      var (CharacterStatsRecord) float Concentration;
      var (CharacterStatsRecord) int FameLevel;
      var (CharacterStatsRecord) int PePRank;
      var (CharacterStatsRecord) float RuneAffinity;
      var (CharacterStatsRecord) float SpiritAffinity;
      var (CharacterStatsRecord) float SoulAffinity;
      var (CharacterStatsRecord) float MeleeResistance;
      var (CharacterStatsRecord) float RangedResistance;
      var (CharacterStatsRecord) float MagicResistance;
      var (CharacterStatsRecord) int MaxHealth;
      var (CharacterStatsRecord) float PhysiqueRegeneration;
      var (CharacterStatsRecord) float PhysiqueDegeneration;
      var (CharacterStatsRecord) float MoraleRegeneration;
      var (CharacterStatsRecord) float MoraleDegeneration;
      var (CharacterStatsRecord) float ConcentrationRegeneration;
      var (CharacterStatsRecord) float ConcentrationDegeneration;
      var (CharacterStatsRecord) float HealthRegeneration;
      var (CharacterStatsRecord) float AttackSpeedBonus;
      var (CharacterStatsRecord) float MovementSpeedBonus;
      var (CharacterStatsRecord) float DamageBonus;
      var (CharacterStatsRecord) float CopyHealth;
}

struct UniverseInfo {
      var int Id;
      var string Name;
      var string Language;
      var string Type;
      var string Population;
}

```

***What is following is a work in progress (Saltiel).***

``` cpp
//See SBGame.dll::AGame_PlayerController::setBaseCharacterInfo
struct SD_BASE_CHARACTER_INFO
{
  DWORD characterID;
  struct SD_CHARACTER_DATA;
  struct SD_CHARACTER_SHEET_DATA;
  DWORD numItems;
  struct SD_ITEM[numItems];
}

struct SD_CHARACTER_SHEET_DATA
{
  DWORD classID;
  DWORD FameLevel;
  DWORD PepPoints;
  DWORD Health;
  DWORD SelectedSkillDeckID;
  BYTE  ExtraBodyPoints;
  BYTE  ExtraMindPoints;
  BYTE  ExtraFocusPoints;
  BYTE  UnknwownByte;
}

//Similar to SBBase::UDB_Character (SDK SBBaseClasses.h line 2243)
struct SD_CHARACTER_DATA
{
  BYTE dead;
  DWORD accountID;
  DWORD nameNumChars;
  BYTE[nameNumChars] name;
  FLOAT PositionX;
  FLOAT PositionY;
  FLOAT PositionZ;
  DWORD WorldID;
  DWORD Money;
  DWORD AppearancePart1;
  DWORD AppearancePart2;//These last two fields can be seen as one QWORD (8 bytes)
  INT RotatorYaw;
  INT RotatorPitch;
  INT RotatorRoll;
  DWORD FactionID;
  DWORD LastUsedTimeStamp;
}
```