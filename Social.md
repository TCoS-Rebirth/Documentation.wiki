<pre><code>

struct C2S_GAME_CHAT_CL2SV_SENDMESSAGE{
  DWORD unknown  //that 0 thing
  byte channelID //0= talk, 1= zone...
  string targetName //if whisper
  string message
}

struct S2C_GAME_CHAT_SV2CL_ONMESSAGE {
  string senderName
  string message,
  int channelID
}

</code></pre>

<pre><code>
ChannelID's

0  -  Local
1  -  Zone
2  -  Trade
3  -  Party
4  -  Guild
5  -  Whisper
7  -  System message (yellow text)
8  -  System popup
</pre></code>

<pre><code>
struct C2S_GAME_EMOTES_CL2SV_EMOTE {
  int senderID;
  byte EContentEmote emote; //see enums
}
</pre></code>

<pre><code>
Teams:
struct C2S_TEAM_INVITE {
  int existingTeamID;
  string invitedName;
}

struct S2C_TEAM_INVITE {
  int existingTeamID;
  string inviterName;
}

struct C2S_TEAM_INVITE_ACK {
  int requestedTeamID;
  int eTeamRequestResult //enum
  string inviterName;
}

struct S2C_TEAM_INVITE_ACK {
  int eTeamRequestResult //enum
  int teamID;
  int invitedName;
}

struct S2C_TEAM_ADD_MEMBER
  int teamID;
  DWORD unknown0;
  //memberdata
  byte isLeader;
  byte unknown1;
  byte unknown2;
  byte unknown3;
  int memberWorldID;
  int unknown4;
  int memberID;
  string memberName;
}

struct S2C_TEAM_CHARACTER_STATS_BASE {
//Struct TEAM_MEMBER_DATA
  int teamID;
  int memberID;
  int memberWorldID;
  float memberPositionX;
  float memberPositionY;
  byte memberIsFemale;
  int memberArcheType;
  int discipline;
  float maxHealth;
  int pepRank;
  int fameLevel;
}

//this one is not working
struct S2C_TEAM_REMOVE_MEMBER {
  int teamID;
  int memberID;
  int unknown; //values above 1 made my client crash
  int eTeamRemoveMemberCode reason; //enum
}

//can be 0 everywhere, will still work
struct S2C_REMOVED_FROM_TEAM {
  int teamID;
  int unknown0; //may be memberID
  int unknown1;
  int eTeamRemoveMemberCode reason; //enum
}

XX_DISBAND_YY packets act like REMOVED_FROM_TEAM, as they effectively just clear the team, they can be all zero, or dont have to be read.
</pre></code>
