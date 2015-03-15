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
  byte channelID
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
