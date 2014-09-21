#Quick reverse How-To
[Resources to read](#resources-to-read)  
[Tools](#tools)  
[Quick summary](#quick-summary)  
[Step by step: reversing the C2L USER LOGIN packet](#step-by-step-reversing-the-c2l_user_login-packet)
## Resources to read
 - [Reverse Engineering for Beginners](http://beginners.re/): (**MUST READ**) Awesome free book, ~700 pages but you can go slowly and focus on what you need for TCoS, which means x86 Visual Studio 32 bits stuff. There are plenty of examples in other assembly but you can bypass them.
 - [Introduction to server side emulation](http://cellframework.sourceforge.net/uploads/Introduction%20to%20Server%20Side%20Emulation.pdf): Very easy to read, draw a big picture of the task of making an emulated server
 - [Introduction to Assembly](http://reversewithme.blogspot.fr/2013/12/sensepost-crash-course-in-x86-assembly.html): You have to know a little about assembly. No need to be a guru but what is important is to understand memory and registers. The blog [ReverseWithMe](http://reversewithme.blogspot.fr) has lot of good information.
 - [The Legend of R4ndom](http://thelegendofrandom.com/blog/): If reading "Reverse Engineering for Beginners" scares you you can start by these tutorials. You will learn by practicing how to use OllyDbg and what reversing is. Very good learning curve. Oriented at cracking but the base is the same.

## Tools
- [OllyDbg](http://www.ollydbg.de/): Best to do dynamic analysis
- [IDA Pro](https://www.hex-rays.com/products/ida/) (there is a free version): Best to do static analysis
- [CFF Explorer](http://www.ntcore.com/exsuite.php): PE file (exe and dll on windows) explorer.
- [LegendOfR4ndom tool page](http://thelegendofrandom.com): helpful tools are listed here

## Quick summary
With IDA I do static analysis : Open SBPacket.dll in IDA, go in exports, ALT+T and search for PACKET\_NAME (S2C\_CS\_LOGIN for instance). You will find all the methods related to it (CTRL+T => next find). Look for the ReadMessage method and explore it. What does it read ? It will tell you the layout of the packet (but not the meaning of each field).

For simple packet reading the ReadMessage method can be enough, but for bigger one it can be hard to understand what the data means without context.

In Sb\_client.exe, SBGame.dll and SBBase.dll there is a lot of "callback" like onLogin etc attached to character classes etc. In "Imports" this time, search for your packet name, then go to the rdata section where it is imported (declared). Check for the XREF (cross references) to see where it is called in the code : voila, this is your context.

In general, d\_mmos.dll include Sb_client.exe functions. So basically in Sb\_client.exe you have plenty of function actually calling the callback after a message has been received. In the doc I will try to make a picture of all this stuff.

Then to perform dynamic analysis, I use Ollydbg. Breaking on the ReadMessage func is a good start because by looking in the call stack you can see who called this method (context!). Then I comment the assembly when I see something interesting to understand how the data is handled. If you do not find the ReadMessage function you want (because OllyDbg does not display all the exported name for one function, and as said in the doc, sometimes this is the same code for reading different packets) : use CFF Explorer. Load the SBPacket.dll, in export table find the function you want, and look at the RVA field. Then in OllyDbg, CTRL+F, check RVA radio button, select SBPacket DLL, and copy/paste the RVA found in CFF Explorer : voila!

I recommend you to use a modified version of OllyDbg, like the one available on legend of r4ndom. (but I don't know why syntax highlighting does not work for me...).

##  Step by step: reversing the C2L\_USER\_LOGIN packet
[Finding the interesting packet](#finding-the-interesting-packet)  
[Analyzing the packet layout](#analyzing-the-packet-layout)

This step by step is for beginners so it tries to explain as much as possible what is going on at each step, so you can then do the same for other packets. That's why there is sometimes a lot of text to explain something which will seem obvious to someone who already did reverse engineering. If you are confortable with OllyDbg, IDA, C++ and dll, you can directly read the **Quick Summary** above section.

**You should read the [General page](home) (Home page) of this wiki before reading this step by step. At least the networking part.**

###Finding the interesting packet
So, you just saw on the client logs that the client sends a packet with the ID "0" when you enter your login and your password (we won't consider the CONNECT packet). First things to do is to identify what this packet is.  
Open OllyDbg, load Sb\_client.exe but no need to run it.  
Right-click on the assembly view, click on "**View->SBPacket.dll**". This will display the module **SBPacket.dll** on the assembly view (do not forget that you explore one module -dll file- at a time when you do things like search, search strings etc...).  

Now **CTRL+F** and type **mov ax, 0** <== the number zero here is your packet ID, so if you were looking for the packet, let's say, 4, you would have put a 4 instead of 0. Click on **Find**.  
Wait...what? OllyDbg finds nothing! Yes, as you will see, often in assembly to put zero in a register, the compiler does not use *MOV* but *XOR* instead. *XOR AX, AX* is the same thing as *MOV AX,0* because xoring a number with itself returns 0. As XOR is a little bit quicker than MOV compiler optimizes and use XOR. If you're looking for another number than zero, MOV will be used.  
[![Find packet](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/step_by_step_find_packet.png "Find packet")](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/step_by_step_find_packet.png)
 
Well so look for **XOR AX,AX**.  
OllyDbg will show you where this assembly instruction is used. Luckily for us it is used only in the GetId() function of the d\_packet classes! So look on the left and you will see the function name.  
Here it is **"?GetID@?$d_packet@UC2S\_TRAVEL\_CONNECT@@@d\_mmos@@SA?BGXZ"**. The name is mangled (I won't explain what it is, see the resources to read if you want to understand, or google for it ;) ). But that's not a big deal as we can see the packet name clearly, here **C2S\_TRAVEL\_CONNECT**.  

[![Packet name](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/step_by_step_packet_name.png "Packet name")](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/step_by_step_packet_name.png)


***And here is an important thing:***

As said in the general doc on this wiki, the prefix of a packet has a meaning, and C2S means *Client to Game Server*. We are on the login phase so we are talking with the login server. Well, it seems that this is not the packet we want... As you can see, TCoS in its code use a lot of templates. Templates in C++ are a big subject far beyond the scope of this tutorial. You just have to understand that TCoS programmers had the ability to write a method once (in object oriented programming we speak of *method* instead of *function*), and then use it with different "names". Actually this is more complex than that but you can go with this over simplification for this tutorial.  
So here it means that the method **GetID** returning 0 has been written once for all the packets having the ID zero. As there are two servers, the login server and the game world server, it seems logic that packets for each start at index 0, that's why we can have two packets in SBPacket.dll with the ID 0. Sadly, OllyDBG shows only one of the function's names (or at least I did not found how to make it display the others).

To solve this problem, I use **IDA**. Open IDA and load **SBPacket.dll**. Wait for the analysis to finish. Then go to the **Export** section. Here you've got all the functions/methods that the dll expose to the outside world. Use **ALT+T** to open the find window, type the name of the previous packet (C2S\_TRAVEL\_CONNECT), ENTER, and then **CTRL+T** until you find the **GetID** method. Here you can see that IDA "demangles" the method's names. Double click on the method. It opens and *IDA-View* with assembly code. On the top of the assembly code, you can see the comments "**; Exported entry 1970 ...** etc. So you've got all the names this actual piece of code has. And you can see that this is also the name of the d\_packet\<C2L\_USER\_LOGIN\>::GetID() method!  
Here you are, you've got your packet: **C2L\_USER\_LOGIN**. 

[![Use IDA](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/step_by_step_packet_id_ida.png "Use IDA")](https://raw.githubusercontent.com/wiki/TCoS-Rebirth/Documentation/step_by_step_packet_id_ida.png)

###Analyzing the packet layout
Now we've got our packet name, we can study how it is crafted. Actually there is two ways for this because d\_mmos.dll contains both the read and write method for each packet, which means that ***we have access to a little part of the server code***. Well in fact this is not as useful as we could think at first thoughts but it's always cool to know and can be useful sometimes.

We will now study the **d\_serializable::WriteMessage\<C2L\_USER\_LOGIN\> (d\_mmos::d\_message&)** method. As a little exercice I will let you find it in IDA.

Now that you are on the actual code of the method, let's start analysing it to understand the layout of the packet.

First of all, we see that a first call to **d\_mmos::d\_message::write(void const\*, uint)** is made. In ASM, arguments are passed to a method in reverse order.  
So we just have to look for the last two **PUSH** opcode and see what they contains. Here it is **PUSH 4** and **PUSH ESI**. So **PUSH 4** correponds to the *uint* argument and **PUSH ESI** corresponds to the *void const\** argument.  

If you look at the three first lines, you can see that **ESI** is a pointer to the **d\_serializable** object. Actually this is the famous *this pointer* in C++. To be more precise, this is the address pointed by the *this* pointer, so the first field of our d\_serializable object. This is perfectly logical because the d\_serializable object contains the data which will be **serialized** to the network into *network packets* (transformed into a *d\_message* object). 

Well, understanding a little bit more templates here can be interesting. As you can see the d\_serializable class is templated with our message name. Actually this is the name of a **structure**. This means that each d\_serializable class is parameterized with the packet structure it will serialize. By studying the WriteMessage function it will become rather obvious that this structure is the first field of the d\_serializable class because as you just seen above, the data to write into the d\_message object comes from the first field of d\_serializable.

So our ESI register points to the first field of our d\_serializable object, which means that ESI points to the first field of the C2L\_USER\_LOGIN structure. As we see that the second argument is the number **4**, it means that this first field is a DWORD (double word <=> 4 bytes), so either an int, an unsigned int or a float (or a pointer, but in a packet it would be strange). 



