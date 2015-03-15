# General #
All reversing documented here is currently based on the client beta 0.9. Our work is now heavily based on the
TCoS SDK from humm3rjack.

### Sb\_client.exe arguments ###
--show\_console: show the console displaying the log (you can also take control of the console and use some functions/load packages)  
--packet_log: enable logging of the packets send and received  
--world universeID: bypass universe selection and ask for the universe with ID universeID  
-- uc\_debugger: (check syntax) attach unreal engine debugger to the process. Sadly scripts files are not reachable.  
--unreal\_log: seems to do nothing. Test  
--ipc //d_mmos, unknown  
--wait_shutdown //d_mmos, unknown

### Encoding ###
TCoS client encodes its strings in UTF16-LE.
[Wiki info on UTF16-LE](http://en.wikipedia.org/wiki/UTF-16)

### Connect to custom login server ###
In etc/client/sb\_client.rc, modify the line with
**client/net/login_addr = 87.249.97.4:22233 ** with the desired IP and port.

# Packet Acquisition: approximative flow #

[![Global Workflow](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/GlobalLayout.png "Global Workflow")](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/GlobalLayout.png)

The methods called in SB\_client makes the work of calling the ReadMessage<struct MessageType> and the "onBlablabla" callback related to it.  
So by studying these methods, we should be able to understand the data wanted in the packet, and maybe even the *struct MessageType* layout.

# Network #
## d\_mmos.dll ##
Contains low level functions for sending packets.  
Interesting places: 
 
-  d\_message class with read (void\* dataOut, uint dataSize) and write (const void\* dataIn, uint dataSize)  
-  d\_address class: represent IP+Port   

### d\_message class ###
#### d\_message::read (void\* dataOut, uint dataSize) ####
**void\* dataOut** is a pointer to a memory location where the value read will be stored. Sometimes this memory is in stack, sometime in heap. It totally depends of the caller. For instance if the client tries to read a string, dataOut will be a pointer to the std::string::data () (or equivalent).

**uint dataSize** is the size in bytes of the value you want to read. For instance if
you want to read a DWORD (double word = 4 bytes) its value will be 4.

The d\_message object keeps track of the data you've read in it. So each time you call its *read* method, it updates an internal value with the size of data already read (it simply adds *dataSize* to its current value). This is also an offset allowing it to know *where to begin the reading* of the data in the message.
Each time you call read, you actually ask **to read the next data** in the d\_message object. If there is no more data, or not enough (there is still 2 bytes and you ask to read 4 bytes), the method will raise an exception.

#### d\_message::write (const void\* dataIn, uint dataSize) ####
Work the same way than *read* but write **dataSize** bytes of data pointed by **dataIn** inside the d\_message. Same mechanism checking that not too much data is written.

## SBPacket.dll ##
Contains packet high level stuff. Use templates a lot, which means that the window 'Names' in IDA won't show you all the methods because the same actual method can be exported with multiples names (not apparing in 'Names' but only in 'Exports'). So, look in 'Exports' instead.

The interesting classes are d\_packet<struct PACKET> and d\_serializable<struct PACKET> where 'struct PACKET' is the template parameter.
Interesting methods in d\_packet:  

 - GetID ()  
 - GetName () (but actually the name is exactly the same as the template parameter name)

Interesting methods in d\_message:

 - ReadMessage (const struct d\_message&)  
 - WriteMessage (struct d\_message&)  

**/!\\ /!\\ /!\\ ==>WriteMessage and ReadMessage are very interesting to study for each message because it's there you can understand what is put inside the packet.<== /!\\ /!\\ /!\\**

This is how I try to reverse packets, by studying these two methods and their context (who calls them, what structure do they fill etc).

To find quickly which message has a specific ID, in OllyDBG use "find command" and type **move ax, ID** where ID is a short number. It will point you the good GetID () method. The template parameter gives you the message name.

*Note*: packet's names follow a simple convention. They have a prefix specifying if its a packet sended by the client to the server or by the server to the client.  
**C2L**: Client to Login server  
**L2C**: Login server to Client  
**C2S**: Client to Server  
**S2C**: Server to Client  
**S2R**: I think for server broadcast  //valoo: i think this stands for relevance (as in for your client synced objects, some asserts gave messages of that relevance-kind)

There are other prefix but currently they are not involved in the phases I study.

## Protocol ##
Here is the dialog between client and server, don't know if it's very useful. For detailed info about the packets structure, see the section above.  

**Client** sends *CONNECT* **to Login Server** (status code?) 
 
Client sends *C2L\_USER\_LOGIN* (login + password)  
Login Server answers *L2C\_USER\_LOGIN\_ACK* (status code)

Client sends *C2L\_QUERY\_UNIVERSE\_LIST* (no data)   
Login Server answers *L2C\_QUERY\_UNIVERSE\_LIST\_ACK* (status code?, universes list with infos)

Client sends *C2L\_UNIVERSE\_SELECTED* (universe selected id)  
Login Server answers *L2C\_UNIVERSE\_SELECTED\_ACK* (universe package's name, universe (game server) IP + port, and tkey)

Client sends *CONNECT* to **Game Server**  
Beginning of the conversatiom between **Client** and **Game Server**     
Client sends *C2L\_TRAVEL\_CONNECT* to Game Server (with tkey)  
Client sends *DISCONNECT* to **Login Server** (disconnection reason "connect to game world")  
Conversation between **Client** and **Login Server** is now over.

**Game Server** sends *S2C\_WORLD\_PRE\_LOGIN* (world setup id, must be 1 to load character selection screen, then world ID begin to 100 with PT_Hawksmouth etc)  
Client answers *C2S\_WORLD\_PRE\_LOGIN\_ACK*

Game Server sends *S2C\_CS\_LOGIN* (sends two DWORDS with '0' as value to load the **character creation screen**, but here you can also sends character data to display already existing characters) *Note: I think here we can cheat and send directly a world login, but as it is not obvious what to put in it, looking through the data in the character selection/creation phase should help a lot*  

After validating a character, client sends *C2S\_CS\_CREATE\_CHARACTER* (lots of data)  
Server answers *S2C\_CS\_CREATE\_CHARACTER\_ACK*

After clicking on "Enter World", Client sends *C2S\_CS\_SELECT\_CHARACTER* (character id)  
Server answers *S2C\_CS\_SELECT\_CHARACTER\_ACK* (**MYSTERIOUS DWORD**)

