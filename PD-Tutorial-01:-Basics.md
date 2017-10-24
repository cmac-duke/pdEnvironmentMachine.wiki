Pd is an open source, graphical scripting language for signal processing and generation that allows users to create a variety of highly customized audio and musical applications, including:

* Synthesizers
* Samplers/Drum Machines
* Effects Processors
* Sound Engines for Games and Apps
* Sequencers & Scheduled Events
* Algorithmic and Stochastic Patterns
* MIDI, OSC and Serial control interfaces

Because Pd is open source, anyone can access the project's source code, and contribute new functionality. A recent article in Create Digital Music surveys many of the more widely-used projects.

[http://cdm.link/2017/01/whats-new-world-free-sound-powerhouse-pd/](http://cdm.link/2017/01/whats-new-world-free-sound-powerhouse-pd/)

***

The first time you open PD, you’ll see a window called the PD window. This window is used for messages from PD and from your own patches, but you can’t create audio programs here. Instead you’ll need to create patch windows. Patches are the files you’ll create and save in PD. To create a new patch window, you can either click File > New in the PD program menu, or press Command + N.

[https://www.youtube.com/watch?v=Di_M2zSfOPk](https://www.youtube.com/watch?v=Di_M2zSfOPk)
 
A new patch window starts in Edit Mode. In edit mode, you can make changes to the way your patch is built. You can tell when your patch is in edit mode by the way the mouse cursor looks when you hover over it. If it looks like a hand with the index finger extended, your patch is in edit mode. Outside edit mode, you can use your patch to do whatever it is you designed it to do. If edit mode is off, your mouse cursor looks like a regular pointer arrow when you hover over the window. You turn edit mode on and off by pressing Command + E.

[https://youtu.be/Xngc6lB4XMk](https://youtu.be/Xngc6lB4XMk)

In short, you build and edit patches in edit mode, and you use them (like you’d use any other program) when you’re not in edit mode.

***

When working with a Pure Data patch in edit mode, you’ll be mostly creating different kinds of “boxes” and connecting them with virtual cables. This is a type of programming that is visual in nature, simpler than a text-based programming language, and extremely useful for visualizing audio signal flow.

Here are the box types you’ll need to get started:

**Object Boxes** take data into one or more inlets, make some changes to it, and send the changed data out of one or more outlets. Some objects change instantaneous data, and others change continuous digital signals. Object boxes do most of the “work” in your patches. There are many different object boxes that perform different tasks. You determine what kind of object box to use by typing the name of it into the box. You’ll learn about several object boxes. You can create new object boxes by pressing Command + 1 or clicking Put > Object in the PD program menu.

**Message Boxes** allow us to store and send specially formatted data. A message box might contain numbers, text, or “lists” that include some combination of the two. We can type anything into a message box and send it to other boxes. Most often, we use message boxes to send predefined commands to object boxes to affect the functions of that object box, so the messages we create depend on the object we plan to send it to, and what that particular object “understands”. You can create new object boxes by pressing Command + 2 or clicking Put > Message in the PD program menu.

![](pdEnvironmentMachine/tutorial-media/images/messageBox.png)

**Number Boxes** are used to display and modify integer and decimal number values. If numerical data is received into the inlet of a number box, it will display that number. This is helpful for monitoring changes in patches that happen in real time. Number boxes also send data out of an outlet when changed. This means that we can change the displayed value manually (when our patch is not in edit mode - otherwise clicking and dragging just moves the box onscreen) by typing a number and pressing enter, or by clicking and dragging the number box to change it gradually. If we press and hold the Shift button while clicking and dragging on a number box, we can make fine adjustments to the value. You can create new number boxes by pressing Command + 3 or clicking Put > Number in the PD program menu.

![](pdEnvironmentMachine/tutorial-media/images/numberBox.png)

**Comment Boxes** simply allow us to display text and numbers in our patches. Comments don’t have any effect on the function of the patch, but are critical for understanding the intent and function of the patches we create. You should use comments with the idea that they will help other people (and potentially yourself at a later time) understand what your patch does, or is supposed to do. You can create a comment box by pressing Command + 5 or clicking Put > Comment in the PD program menu.

There is another type, called a symbol, that we’ll cover later on.

***

Once you’ve created some box types, you’ll be able to connect them to one another. Most boxes have one or more inlets and outlets.
 
An **inlet** is where data enters a box. If a box has inlets, they will be positioned on the top of the box.

An **outlet** is where data exits a box. If a box has outlets, they will be positioned on the bottom of the box.

![inlets & outlets in PD](pdEnvironmentMachine/tutorial-media/images/inletoutlet(1).png)

If you hover over the outlet on any box, your mouse cursor will turn into a circle. Once you see this circle, you can click and drag to create a patch cord. Drag the end of the patch cord to the inlet of another box, and you’ll have connected those two boxes. Any data that comes from the outlet of the first box will go into the inlet of the second box.

To try this out, create a number box. Then create an object box. Type the word ‘print’ into the object box and press Enter. You’ve now created a [print] object. Connect the outlet of the number box to the inlet of the print object. Now leave edit mode and drag the number box to change its values. If you open your PD window, you should see that the numbers you dragged appeared there.