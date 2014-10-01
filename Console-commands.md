For those amongst us who might want to get a little background info of the game this might help:

With the console option active in the startup link of the SB_Client program you will see 
a lot of info scrolling through the console window.
The startup command has to be like:
"x:\Path_to_Spellborn_folder\bin\client\Sb_client.exe" --show_console

Once the client has started you can take active control over the console by selecting the window and start typing.

Good to know is the fact that once you type in a letter like an 'a' and press the TAB key it'll give you the possible commands known for this letter.

Typing a ? will give you this hint:
console v0.1
    - use TAB to auto complete path~, variable~ and function names
    - view a variable value by entering: fullvarname
    - set a variable value by entering: fullvarname=newvalue
    - execute a function by entering fullfuncname(p1,p2,p3,...)

Typing the Tab key followed by Enter gives the known commands:

## A
- app
- asserts
- actor_inspect( Only gives warning message: No support outside win32 dev build.
- actor_list( Usefull one !
- actor_stats( Just a general info

## B
- Break

## C
- Client/net/login_addr gives the client external IP and portnumber
- Client/Send_thread_count
- Client/Use_recv_thread
- Character/creation/log_level = nr Standard 5

## D
- d_console
- d_mmos
- database/client / addr
- database/client / full_prepare
- database/client / name
- database/client / password
- db/result/log_level = nr Standard 5

## E
- Engine/console/log_level = nr Standard 5
- Exec

## G
- Game/pawnsounds/log_level = nr Standard 4h

## H
- hide( for me it closed the console screen :-(

## I
- info( tag:sys|app seems to give info on the called item

## Q
- Quit

## R
- Recycle_stats gives a class overview

## S
- SB/Action/log_level = nr standard 3
- SB/Chat/log_level = nr standard 5
- SB/Core/log_level = nr standard 5
- SB/Script/log_level = nr standard 4
- SB/UC/log_level = nr standard 4

- sbai/teleport/check_accessmap = ? Not sure ?
- sbai/teleport/log_level = nr standard 5

- show(
- show_cmdline( shows the startup line arguments
- show_cwd( shows the startup folder of the SB_client.exe file
- show_pid( shows the PID of SB_client.exe
- stat( seems to show nothing

##T
- toggle_engine_core_stats( Shows the main statistics in delay
- toggle_gc_show_object_destruction

##U
- UnExec(

##W
- window/log_level = 6

## Not implemented letters:
F,J,K,L,M,N,O,P,V,X,Y,Z



