The Turning Center Simulation provides the user a better way to do the various application to a work piece like turning, borning, tappering etc. It is easy to install and convinient to use. It provides a user less material wastage and is less time taker. As it is open source software a user don't need to buy costly cnc softwares just download and use your own ccn machine. It reduces the wastage of time by using the single software at multi user for just installation of single software. It reduces the chances of near miss as it oftenly happens in lathe workshop, as a result it increase the productivity rate. A good simulator throws off a wealth of information to help you understand what's going on in the program. Machinists need to know these things for a variety of reasons. 

**Learning and Training:** CNC Simulators are great for getting a better understanding of what the g-code is doing, how specific g-codes work, and in general, answering "What will it do if..." sorts of questions. If you're trying to learn the ins and outs of a controller that is slightly different than the one you "grew up with", a simulator can be a good place to start getting used to the differences of the G-Code Dialects.

**Free and Opensource:** Most of the available software are proprietary and therefore they are not affordable by the students who want to learn. With this project we are willing to provide free and opensource software to Institutes and students.

**Quick Sanity Check:** You just posted some g-code out of your CAM program. Why not bring it up for a quick check in a good CNC Simulator. Are there any obvious errors being flagged? Does a quick visual check indicate nothing obvious is amiss? Most CAM programs have bugs (heck, all software does, the CAM people certainly aren't immune). Most of
the time, their back plots and simulations are not true G-Code simulations. They're just geometry plots. 

**Debugging Hand Written Code:** Obviously if you're writing g-code by hand, a CNC
Simulator can be a real labor saver. In fact, I can't imagine how you do it without one.
Tracking Down Subtle Errors: You've got a g-code program. It appears to have no errors,
your machine runs it okay, but when the resulting part is finished, there are problems. A

**Trying Out New Ideas:** Suppose you want to compare some different approaches to a
part program. Is it faster to interpolate a hole to begin pocketing, or are you better of
running an extra tool change so you can make the hole faster with a 1" indexable drill?
These kinds of things are ideal to compare with simulations, assuming they have the ability
to accurately predict the run time of your g-code program. When you consider that some
complex expensive parts can spend many hours if not days on machines, it only makes sense
to figure out everything you can about how to optimize the job before you get to the point
of putting it on a machine.

There are probably lots of other reasons, but the bottom line is you can quickly tell
what's going on with your CNC program without risk to machine, materials, or tooling.

**Source:** [CNC Cookbook](http://www.cnccookbook.com/CCCNCGCodeSimulator.htm)