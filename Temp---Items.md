Raw:
<pre><code>
struct S2C_GAME_PLAYERITEMMANAGER_SV2CL_SETITEM {
  DWORD unknown0
  UINT ID //take from resources, sometimes called itemTypeID in sdk  
  UINT maybecharacterID //possibly
  BYTE ItemLocationType location // for example: ILT_Inventory = 1, ILT_BodySlot = 4
  UINT locationID // specific to location 
  DWORD maybeInstanceID //some indicators, to be tested
  DWORD stackSize
  BYTE color1
  BYTE color2
  UINT attuned
  BYTE unknown1
  BYTE notification
}
</code></pre>