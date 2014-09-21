#Quick reverse How-To

## Resources to read
 - [Reverse Engineering for Beginners](http://beginners.re/): (**MUST READ**) Awesome free book, ~700 pages but you can go slowly and focus on what you need for TCoS, which means x86 Visual Studio 32 bits stuff. There are plenty of examples in other assembly but you can bypass them.
 - [Introduction to server side emulation](http://cellframework.sourceforge.net/uploads/Introduction%20to%20Server%20Side%20Emulation.pdf): Very easy to read, draw a big picture of the task of making an emulated server
 - [Introduction to Assembly](http://reversewithme.blogspot.fr/2013/12/sensepost-crash-course-in-x86-assembly.html): You have to know a little about assembly. No need to be a guru but what is important is to understand memory and registers. The blog [RevereWithMe](http://reversewithme.blogspot.fr) has lot of good information.
 - [The Legend of R4ndom](http://thelegendofrandom.com/blog/): If reading "Reverse Engineering for Beginners" scares you you can start by these tutorials. You will learn by practicing how to use OllyDbg and what reversing is. Very good learning curve. Oriented at cracking but the base is the same.

## Tools
- [OllyDbg](http://www.ollydbg.de/): Best to do dynamic analysis
- [IDA Pro](https://www.hex-rays.com/products/ida/) (there is a free version): Best to do static analysis

## Quick summary
With IDA I do static analysis : Open SBPacket.dll in IDA, go in exports, ALT+T and search for PACKET\_NAME (S2C\_CS\_LOGIN for instance). You will find all the methods related to it (CTRL+T => next find). Look for the ReadMessage method and explore it. What does it read ? It will tell you the layout of the packet (but not the meaning of each field).

For simple packet reading the ReadMessage method can be enough, but for bigger one it can be hard to understand what the data means without context.

In Sb\_client.exe, SBGame.dll and SBBase.dll there is a lot of "callback" like onLogin etc attached to character classes etc. In "Imports" this time, search for your packet name, then go to the rdata section where it is imported (declared). Check for the XREF (cross references) to see where it is called in the code : voila, this is your context.

In general, d\_mmos.dll include Sb_client.exe functions. So basically in Sb\_client.exe you have plenty of function actually calling the callback after a message has been received. In the doc I will try to make a picture of all this stuff.

Then to perform dynamic analysis, I use Ollydbg. Breaking on the ReadMessage func is a good start because by looking in the call stack you can see who called this method (context!). Then I comment the assembly when I see something interesting to understand how the data is handled. If you do not find the ReadMessage function you want (because OllyDbg does not display all the exported name for one function, and as said in the doc, sometimes this is the same code for reading different packets) : use CFF Explorer. Load the SBPacket.dll, in export table find the function you want, and look at the RVA field. Then in OllyDbg, CTRL+F, check RVA radio button, select SBPacket DLL, and copy/paste the RVA found in CFF Explorer : voila!

I recommend you to use a modified version of OllyDbg, like the one available on legend of r4ndom. (but I don't know why syntax highlighting does not work for me...).

##  Step by step: reversing the C2L\_USER\_LOGIN packet
###Finding the interesting packet
So, you just saw on the client logs that the client sends a packet with the ID "0" when you enter your login and your password. First things to do is to identify what this packet is

