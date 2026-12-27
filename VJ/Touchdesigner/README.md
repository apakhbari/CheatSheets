# TouchDesigner

## Table of contents
- [User Interface](#user-interface)
- [Shortcuts](#shortcuts)
- [Tips & Tricks](#tips--tricks)
- [Operators](#operators)
  - [TOP](#top)
  - [CHOP](#chop)
  - [COMP](#comp)
- [Acknowledgement](#acknowledgment)


## User Interface
- navigation bar
- pame (main network system)
- timeline
- palete

- up in menu O/I toggle (cooking on/off) could stop all sorts of processing inside application

- What is at left side of each operator is called flag. for example viewing flag

- Inside viewer active, right click and select ` Display Options `

- Wires can only be connected between operators of the same family and have the same color as their respective families. Wires can be static or animated. An animated wire in your network is a visual hint that there is a flow of data that is actively cooking between operators.
- Links can be used to connect operators of the same or different family (like with Select OPs), and are also seen when data is converted between families. Links appear as dotted lines in the network and can be hidden or exposed by the hotkey ‘x’. Links share the same characteristics of animation as wires – animated links are a visual cue that there is a flow of information that is actively being evaluated (cooking) in your network. 

## Shortcuts
- opening operator tab: double click anywhere on pane OR TAB
- openning parameters of an operator: ` P `
- When you have toggled ` viewer active ` : 
  - If you press ` H ` you go back to its initial position
  - If you press ` W ` you see its wireframe version
- To open OP Create Dialog: Press ' TAB '
- color your component using ' C '
- Pressing ' D ' enters you to display mode
- Pressing ' A ' make something active, for DATs and SOPs
- Holding ` alt ` will help you add a null

- pressing ' a ' --> active viewer flag for operators
- You can navigate through OP Create Dialog with ' TAB ' & ' SHIFT + TAB ' and also for choosing multiple operators connected to each other, hold ' SHIFT '

- FOr connecting multiple components to another component, right click and select them, then connect one to desired component

## Tips & Tricks
- Instancing happens on GPU
- TD matemtical operations are top down, 12 / 4 = 3, 12 node is up (first input of math chop for example) and 4 is down (second input of math chop for example)
- A trigger op: ADSR --> Attack - Decay - Sustain - Release
- ` Camera (COMP) +  Light (COMP) + Gepmetry --> Render (TOP) ` are together
- a null COMP acts as an empty geometry witout having any geometry
- TD has two modes, Desing mode & perform mode. Design mode is default mode that we start application into it
- we can enter perform mode by pressing ` F1 ` and escape it using ` esc ` 
- Exploring Operator Snippets: You can get to operator snippets in three different ways. You can open Operator Snippets in the Help menu. You can right-click on any node and select Operator Snippets. You can right-click on any operator in the OP Create menu and select Operator Snippets.
- The Palette is a collection of reusable components that you can drag and drop in your network. While it’s often very exciting to create your own tools in TouchDesigner, you can also quickly pull components built by Derivative’s team or create your own library of reusable components.
- there’s a set of helpful Python Examples for both new and experienced users located in the Help menu. These examples cover a wide range of Python use cases, and how  you can use various scripting approaches with TouchDesigner networks. When you open the Python Examples file you’ll find examples located in Base COMPs in the network. Navigate into a Base COMP to see a collection of Python Examples for that topic. When working with Python it’s often helpful to open the Textport (alt+t on Windows or option+t on Mac) for debugging and viewing print statements.
- For a project running at 60 fps, we have a total of 16.667 ms to use for a single frame. When you middle mouse click on an operator you can see the CPU time (in milliseconds) that the node is using. 
- One of the best ways we can check our project’s performance is by using the Performance Monitor which gives you the CPU time that is consumed by each operator that cooks in one single frame. The Performance Monitor dialog (Dialogs -> Performance Monitor) allows you to monitor and diagnose which operators consume the most CPU processing time and what order operations are done, so you can optimize your networks. You can also use Probe (found in the Palette) for a visual performance monitor of the CPU and GPU time and memory.


## Operators
- COMP: components - can hold other compenets
- TOP: Texture Operators - deal with 2d imagary and pixels - video and image based - craete 2d shapes - text - render a 3d object to 2d image - works directly on GPU (so it's fast)
- CHOP: Channel Operators - data and signal - audio channels - creating random number - MIDI controller - microsoft kinect
- SOP: Surface Operators - 3d geometry - processed on CPU (not that fast) - don't do too many of this family at once 
- MAT: materials - color and image on objects - works on GPU
- DAT: Data family - plain text - input a csv file - scripts. If you want to do some python scripts, Use this operator

- You can't connect different families of operators to eachother
- The flow of operators is from left to right


- We have 2 kinds of operators: “generators” and “filters” – these are signified by variations in the color of the operators
  - generators are a darker shade of the family color, generate data, and only have an output. 
  - Filters are the lighter shade of the family color, have both an input and output, and are used to transform the data of a given family.

## TOP (Texture Operator)
- For adding/differentiating and lots of other processes, ` composite ` is a pretty good operator
- ` null ` operators are for when you need an endpoint, whether for connecting something to other families, whether to export it

## CHOP (Channel Operator)
- When we are working on audio in TD, we are in CHOP world
- when releasing mouse for a chop, we have two options 1. export chop 2. reference chop (in form of a python expression)

## DAT (Data Operator)
- results of prints would be in ` Dialogs > Textports and DATs `
- We can drag and drop scripting OPs to upside of textport, this way we have an IDE-like window there which can be used

- There is a purple square on right below of some operators, clicking on it would show a list of *CALLBACK* fnctions

- There is also a debug() function that can be used instead of print()

- We can see an expressions direct result by ` OP > DAT > Evaluate `

```
absTime.seconds  --> absolute time since start of TouchDesigner

absTime.frame

op(‘some_op’).par.theParName

op(‘some_op’).par[‘theParName’]

parent().name

parent() --> gives location (example: /project1/container_1)

tdu --> sets of operations implemented here
tdu.digits('Hello world 19')  --> 19
```

- ` OP > DAT > * Execute ` --> multiple python functions that respond to events, like:
  - On to Off
  - Off to On
  - While On
  - While Off
  - Value Change


## SOP (Surface Operator)
- 

## MAT (Material Operator)

## COMP
- base: is a container for our things, used to structure our networks
- container: is also a container but for outputing. It is good for creating UI

- TD has two modes, Desing mode & perform mode. Design mode is default mode that we start application into it
- we can enter perform mode by pressing ` F1 ` and escape it using ` esc ` 
- what is being shonw in perform mode is output of a window comp op. a window op can show any operators output

- Components have view, right click on it and you can preview what is going on

## POP
- POPs can be used to create and modify 3D geometry data that runs on GPU-accelerated graphics cards or chips. The core data for POPs are ‘points with attributes,’ that then form the basis for particle systems, point clouds, lines, polygons, and other 3D shapes.

## Connections
- for referencing a CHOP signal to a TOP value, first put CHOP into active view mode, then click on it, hold it and release mouse on desired TOP Value 

## Interoperability Protocols: OSC & DMX
- Open Sound Control or OSC is an open protocol that is integrated into many creative applications. OSC provides channels of control that are streamed between programs via network socket ports. As long as the programs are on the same machine and using the same port they will be able to communicate. OSC can also operate between two machines on a network.

- MIDI control is a great way to communicate with other programs or input devices. Input devices MIDI controls can be accessed with the MIDI In CHOP or MIDI In DAT. In order to map these devices in a way that TouchDesigner can use them you need to open the MIDI Device Mapper in the “Dialogs” menu. 

- DMX is a standard protocol for lighting fixture control. TouchDesigner supports the Enttec family ODE, Art-Net, sACN, and KiNET lighting control protocols that are based on DMX. The DMX Out CHOP can send DMX data out via network connections or USB interfaces.

- TouchDesigner also supports base TCP and UDP internet protocols. The TCP/IP DAT can be configured as a client or server and can send / receive text or byte arrays. TCP/IP requires a packet exchange to occur that can guarantee packet order and delivery. TCP/IP is useful for one time commands or applications that require acknowledgement of data received.

- Built on top of these protocols are the Web Client DAT, the Web Server DAT, the WebSocket DAT, the SocketIO DAT, the WebRTC DAT, the MQTT Client DAT, the Web Render TOP and the Web Browser COMP in the palette.




Add contents to touchdesigner.md


- Refer to the Write a GLSL TOP article for more info on using this TOP. http://www.derivative.ca/wiki099/index.php?title=Write_a_GLSL_TOP


# acknowledgment
## Contributors

APA 🖖🏻

## Links
[Glossary](https://docs.derivative.ca/TouchDesigner_Glossary)

A few great artists:
https://vincenthouze.com/
http://www.maotik.com/
https://www.simonaa.media/
http://www.ryoichikurokawa.com/projec...
https://push1stop.com/

## APA, Live long & prosper
```
  aaaaaaaaaaaaa  ppppp   ppppppppp     aaaaaaaaaaaaa
  a::::::::::::a p::::ppp:::::::::p    a::::::::::::a
  aaaaaaaaa:::::ap:::::::::::::::::p   aaaaaaaaa:::::a
           a::::app::::::ppppp::::::p           a::::a
    aaaaaaa:::::a p:::::p     p:::::p    aaaaaaa:::::a
  aa::::::::::::a p:::::p     p:::::p  aa::::::::::::a
 a::::aaaa::::::a p:::::p     p:::::p a::::aaaa::::::a
a::::a    a:::::a p:::::p    p::::::pa::::a    a:::::a
a::::a    a:::::a p:::::ppppp:::::::pa::::a    a:::::a
a:::::aaaa::::::a p::::::::::::::::p a:::::aaaa::::::a
 a::::::::::aa:::ap::::::::::::::pp   a::::::::::aa:::a
  aaaaaaaaaa  aaaap::::::pppppppp      aaaaaaaaaa  aaaa
                  p:::::p
                  p:::::p
                 p:::::::p
                 p:::::::p
                 p:::::::p
                 ppppppppp
```