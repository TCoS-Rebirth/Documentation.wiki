## Packets layout ##
Every packet has this header: 

``` cpp
struct PacketHeader (32 bits)
 {
   WORD PacketID;  
   WORD PacketSize;
 }  
```

If the PacketSize attribute does not match the actual packet size, the client will not trigger the ReadMessage or will trigger an error. If the client wants to read more data than you give to him, it will sayin the logs: "**PACKET\_NAME READ BUFFER OVERFLOW**".
 
Note: For what I've seen so far, the client does not check the size in its read algorithm to verify if its is consistent with the type of packet you send.  
 The client will just try to read everything it has to read and if you send not enough data, triggers the **BUFFER OVERFLOW** error seen above. This behavior is due to the d\_mmos.dll::d_message::read (const void* outData, uint dataSize) method which check the message size everytime you ask it to read a value in the packet. If the size alreday read + the size of the data you ask to read is greater than the message size: error.

*Note*: The following sizes does not take the packet's header into account, because the size contained in the packet's header do the same.

``` cpp  
struct CONNECT (4 bytes) 
{
  struct PacketHeader header;
  DWORD unknownDword; //statuscode?
};
    
struct DISCONNECT (various size) 
{
  struct PacketHeader header;
  DWORD unknownDword; //statuscode?
  DWORD reasonNumChars;//num chars in the reason string
  char [reasonNumChars*2] reason;//in UTF16-LE
};
    
struct C2L_USER_LOGIN (various size) 
{
  struct PacketHeader header;
  DWORD clientVersion;//svn build version
  DWORD loginNumCharacters;
  BYTE[loginNumCharacters*2] loginString;//in UTF-16LE
  DWORD passwordNumCharacters;
  BYTE[passwordNumCharacters * 2] passwordString;//in UTF16-LE
};
    
struct L2C_USER_LOGIN_ACK (2 DWORDS = 8 bytes) 
{
  struct PacketHeader header;
  DWORD zeroDword;//unknown data, its value does nothing
  DWORD statusCode;
};    
```

statusCode possible values:

 - 0: Login OK
 - 1: Wrong client version
 - 2: Bad login or password
 - 3: Bad login or password (yes, the same)
 - above 3: to investigate!        
    
``` cpp
struct C2L_QUERY_UNIVERSE_LIST (empty) 
{
  struct PacketHeader header;
};  
    
struct Universe (various size)
{
  DWORD universeID;
  DWORD universeNameNumChars;
  BYTE[universeNameNumChars*2] universeName; //UTF16-LE
  DWORD universeLanguageNumChars;
  BYTE[universeLanguageNumChars*2] universeLanguage; //UTF16-LE
  DWORD universeTypeNumChars;
  BYTE[universeTypeNumChars*2] universeType; //UTF16-LE
  DWORD universePopulationNumChars;
  BYTE[universePopulationNumChars*2] universePopulation; //UTF16-LE
};
    
struct L2C_QUERY_UNIVERSE_LIST_ACK (various size) 
{
  struct PacketHeader header;
  DWORD unknownDWORD; // MUST BE 0 to work, integrity check?
  DWORD universesNumber; //number of universes available 
  struct Universe[universesNumber] universesList; // universesNumber times the attributes in the struct Universe
};
    
struct C2L_UNIVERSE_SELECTED (size = 1 DWORD) 
{
  struct PacketHeader header;
  DWORD universeID; //id of the selected universe
};
    
struct L2C_UNIVERSE_SELECTED_ACK (size = 1 DWORD) 
{
  struct PacketHeader header;
  DWORD unknownDword#1; //MUST BE 0
  DWORD unknownDword#2;
  DWORD universePackageNameNumChars;
  BYTE[universePackageNameNumChars*2] universePackageName;
  DWORD tkey;//to investigate
  DWORD gameServerIP;
  WORD gameServerPort;
};
```

*Note*: universePackageName is the name of the file in *data/universe* with the *SBU* sufixe removed from its name (I am not speeking of the extension but the sufix), and without the extension.  
The *tkey* may be for "transport key" seems to be (not sure) a security allowing the game world to detect if a client did the login part before connecting to it. I think it works this way: the Login Server generate a *tkey* for  a given player when it tries to login, send this key to the game world (by storing it in a commune DB or whatever) and to the client through this packet. When the client log into the game world, it sends back the key, the game world check if the key is correct and allow connection or not.

``` cpp
struct C2S_TRAVEL_CONNECT (size = 1 DWORD) 
{
  struct PacketHeader header;
  DWORD tkey; //the tkey the login server sended in the L2C_UNIVERSE_SELECTED_ACK packet
};
    
struct S2C_WORLD_PRE_LOGIN (size = 2 DWORD) 
{
  struct PacketHeader header;
  DWORD unknownDWord;//MUST BE 0
  DWORD worldId; //must be 1 for character selection
};
```

*Note*: the *worldId* is the ID identifying the map to load. 1 is CharacterSelection.sbw, and then beginning to 100 (PT_Hawksmouth) are the others ID. To find new ids you can send in a loop this message with a lot of world ID and see in the logs which ones actually load a map.

``` cpp

struct C2S_WORLD_PRE_LOGIN_ACK (size = 1 DWORD) 
{
  struct PacketHeader header;
  DWORD unknownDWord;// = 0; to investigate
};  

struct FameMap
{
  DWORD characterID;//Key
  DWORD characterFame;//Value
}

struct CS_LOGIN_CHARACTER_DATA
{
  DWORD characterID;
  struct SD_CHARACTER_DATA;
}

struct S2C_CS_LOGIN (various size) 
{
  struct PacketHeader header;
  DWORD numCharacters;
  DWORD unknownDword;
  //Character data stuff if characters to send
  //This packet has to be reversed but does not seem to be very complicated
  //after having reversed the character creation phase.
  DWORD fameMapSize;//=number of characters
  struct FameMap[fameMapSize];
};  

struct C2S_CS_CREATE_CHARACTER (various size) 
{
  struct PacketHeader header;
  DWORD lod0size;
  byte[lod0size] lod0;
  DWORD lod1size;
  byte[lod1size] lod1;
  DWORD lod2size;
  byte[lod2size] lod2;
  DWORD lod3size;
  byte[lod3size] lod3;
  DWORD charNameNumChars;
  BYTE[charNameNumChars*2] characterName;
  DWORD classID;
  DWORD fixedSkill1ID;//Hack/slash/shoot
  DWORD fixedSkill2ID;//Hack/slash/shoot
  DWORD fixedSkill3ID;//Hack/slash/shoot
  DWORD customSkill1ID;//choosen by player
  DWORD customSkill2ID;//choosen by player
  DWORD unknwownDword;//=41 it changes when the character has a shield (=43)
};  
```

*Note*: Lod0 Lod1 Lod2 Lod3 are byte arrays containing appearance information.  
**WARNING**: I am not 100% sure of their layout, so it has to be verified.  

``` cpp
/*LOD0 size = 13
* [00] = glove left color 1
* [01] = glove left color 2
* [02] = glove right color 1
* [03] = glove right color 2
* [04] = gauntlet left color 1
* [05] = gauntlet left color 2
* [06] = gauntlet right color 1
* [07] = gauntlet right color 2
* [08] = tattoo chest + left arm (power of 16)
* [09] = tattoo left arm + tatoo right arm
* [10] = unknown (reserved for hood?)
* [11] = unknown (reserved for hood?)
* [12] = voice id
*/
	
/*LOD1 size = 20
* [00] = Pants color 1
* [01] = pants colour 2 
* [02] = shooes color 1
* [03] = shooes color 2
* [04] = helmet color 1
* [05] = helmet color 2
* [06] = left shoulder color 1
* [07] = left shoulder color 2
* [08] = right shoulder color 1
* [09] = right shoulder color 2
* [10] = belt color 1
* [11] = belt color 2
* [12] = Thigh left color 1
* [13] = Thigh left color 2
* [14] = thigh right color 1
* [15] = thigh right color 2
* [16] = shin left color 1
* [17] = shin left color 2
* [18] = shin right color 1
* [19] = shin right color 2
*/
	
	
/*LOD2 size = 15
* [00] = glove left type
* [01] = glove right type + pants type
* [02] = shooes type
* [03] = helmet type
* [04] = shoulder left + right type part 1
* [05] = shoulder right type part 2 + gauntlet left part 1
* [06] = gauntlet left part 2 + gauntlet right
* [07] = belt type + thigh left type part 1
* [08] = Thigh left type part 2 + thigh right part 1
* [09] = thigh right part 2 + shin left
* [10] = shin right + melee weapon part 1
* [11] = melee weapon part 2
* [12] = ranged weapon part 1
* [13] = ranged weapon part 2
* [14] = unknown dword (reserved for hood?)
*/
	
/*LOD3 size = 10
* [0] = Race+Gender+body 
* 0 to 3 = skinny (human male, daevi male, human female, daevi female)
* 4 to 7 = athletic (idem)
* 8 to 11 = fat (idem)
* [01] = skin color1 + headTypeID
* [02] = skin color2 + hairType (power of 16)
* [03] = hair type part 2 + hair color 1
* [04] = hair color 2 + torso cloth
* [05] = torso cloth color 1
* [06] = torso cloth color 2
* [07] = armor chest type + armor chest color 1
* [08] = armor chest color 1 + armor chest color 2
* [09] = armor chest color 2
*/
```  

``` cpp
struct Item
{
  DWORD //DBID
  DWORD //itemTypeID
  BYTE
  DWORD
  DWORD //slot
  DWORD
  DWORD
  BYTE
  BYTE
  BYTE
  DWORD
};

struct S2C_CS_CREATE_CHARACTER_ACK (various size) 
{
  struct PacketHeader header;
  DWORD status;//0 = OK
  DWORD characterId;
  BYTE  isCharacterDead;
  DWORD accountID;
  DWORD charNameNumChars;
  BYTE[charNameNumChars*2] characterName;
  DWORD x 5; //WIP
  QWORD characterAppareance; //Lod stuff layouted in a different way, WIP
  DWORD x 5; // WIP
  DWORD classId;
  DWORD fameLevel;//To be verified
  DWORD x 3;//WIP
  BYTE x 4; //WIP
  DWORD numItems;
  struct[numItems] Item;
}; 
```

*Note:* The **characterAppearance** QWORD contains all the basics info about the character style. Which means:
 - Race
 - Gender
 - Body shape
 - Skin color
 - Hair type
 - Hair color
 - Tattooes
 - maybe voice id
 - *I think* that's all

For what I've found for now, the first byte of the WORD contains lod3\[0\] (race+gender+body shape) and the second byte contains lod\[1\] (skin color + head type). But for the six bytes left, this is more complicated. It seems that we have to extract the data that is inside the lod0 and lod3 bytes to reorder it. For instance extract chest tattoo info and merge it with skin color part2 into one byte (I am not sure of that but it's an example).


``` cpp

struct C2L_CS_SELECT_CHARACTER (size = 4 bytes)
{
  struct PacketHeader header;
  DWORD characterId;
};

struct S2C_CS_SELECT_CHARACTER_ACK (size = 4 bytes)
{
  struct PacketHeader header;
  DWORD status;//mysterious 32 bits
};
```

*Note*: The status in the selected ack packet is strange. Can't find what to put in it. It may be a checksum... The value '2' display a specific error messages but all the other values I have tried display the same generic error message.