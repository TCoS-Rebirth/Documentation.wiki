``` cpp
enum eLoginRequestResult {
  LRR_NONE ,
  LRR_INVALID_REVISION ,
  LRR_INVALID_USERNAME ,
  LRR_INVALID_PASSWORD ,
  LRR_AUTHENTICATE_FAILED ,
  LRR_LOGIN_ADD_FAILED ,
  LRR_LOGIN_CONNECT_FAILED ,
  LRR_INVALID_ACTIVE_CODE ,
  LRR_BANNED_ACCOUNT ,
  LRR_SUSPENDED_ACCOUNT ,
  LRR_DISABLED_ACCOUNT 
}

enum EPawnStates {
  PS_NONE ,
  PS_ALIVE ,
  PS_DEAD 
}

enum EquipmentSlot {
  ES_CHEST ,
  ES_LEFTGLOVE ,
  ES_RIGHTGLOVE ,
  ES_PANTS ,
  ES_SHOES ,
  ES_HELMET ,
  ES_HELMETDETAIL ,
  ES_RIGHTSHOULDER ,
  ES_RIGHTSHOULDERDETAIL ,
  ES_LEFTSHOULDER ,
  ES_LEFTSHOULDERDETAIL ,
  ES_RIGHTGAUNTLET ,
  ES_LEFTGAUNTLET ,
  ES_CHESTARMOUR ,
  ES_CHESTARMOURDETAIL ,
  ES_BELT ,
  ES_LEFTTHIGH ,
  ES_LEFTSHIN ,
  ES_MELEEWEAPON ,
  ES_RANGEDWEAPON ,
  ES_LEFTRING ,
  ES_RIGHTRING ,
  ES_NECKLACE ,
  ES_SHIELD ,
  ES_RIGHTTHIGH ,
  ES_RIGHTSHIN ,
  ES_SLOTCOUNT ,
  ES_NO_SLOT 
}

enum EItemType {
  IT_BodySlot ,
  IT_JewelryRing ,
  IT_JewelryNecklace ,
  IT_JewelryQualityToken ,
  IT_WeaponQualityToken ,
  IT_SkillToken ,
  IT_QuestItem ,
  IT_Trophy ,
  IT_ContainerSuitBag ,
  IT_ContainerExtraInventory ,
  IT_Resource ,
  IT_WeaponOneHanded ,
  IT_WeaponDoublehanded ,
  IT_WeaponDualWielding ,
  IT_WeaponRanged ,
  IT_WeaponShield ,
  IT_ArmorHeadGear ,
  IT_ArmorLeftShoulder ,
  IT_ArmorRightShoulder ,
  IT_ArmorLeftGauntlet ,
  IT_ArmorRightGauntlet ,
  IT_ArmorChest ,
  IT_ArmorBelt ,
  IT_ArmorLeftThigh ,
  IT_ArmorLeftShin ,
  IT_ClothChest ,
  IT_ClothLeftGlove ,
  IT_ClothRightGlove ,
  IT_ClothPants ,
  IT_ClothShoes ,
  IT_MiscellaneousTickets ,
  IT_MiscellaneousKey ,
  IT_MiscellaneousLabyrinthKey ,
  IT_Recipe ,
  IT_ArmorRightThigh ,
  IT_ArmorRightShin ,
  IT_ItemToken ,
  IT_Consumable ,
  IT_Broken 
}

enum EItemRarity {
  IR_Trash ,
  IR_Resource ,
  IR_Common ,
  IR_Uncommon ,
  IR_Rare ,
  IR_Ancestral ,
  IR_Mumian 
}

enum EItemChangeNotification {
  ICN_Added ,
  ICN_Removed ,
  ICN_RemovedByType ,
  ICN_Moved ,
  ICN_Swapped ,
  ICN_Stacked ,
  ICN_Used ,
  ICN_Split ,
  ICN_Painted ,
  ICN_Attuned 
}

enum ENPC_Category {
  ENPC_Human ,
  ENPC_Wildlife ,
  ENPC_Boss 
}

enum EItemLocationType {
  ILT_Unknown ,
  ILT_Inventory ,
  ILT_Equipment , //equip and place in slot
  ILT_BodySlot , //equip but dont place (visual, probably for NPC's)
  ILT_Item ,
  ILT_Mail ,
  ILT_Auction ,
  ILT_Skill ,
  ILT_Trade ,
  ILT_BodySlotInventory ,
  ILT_SendMail ,
  ILT_ShopBuy ,
  ILT_ShopSell ,
  ILT_ShopPaint ,
  ILT_ShopCrafting 
}
```