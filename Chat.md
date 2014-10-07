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