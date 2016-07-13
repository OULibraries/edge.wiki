# Intro

These notes are meant to be notes for an instructor of a hands-on short course introducing 3D printers to University Library patrons. The idea is to demystify much of the technology of a 3D printer, starting with software, moving on to hardware and then demonstrating a 3D printable design and running the print job on a printer.

-----

# Overview
In this two hour workshop we'll get you started with 3D printing.  We'll give you an overview of the technology, talk about our 3D printers and freely available software tools you can use to design your own parts. We'll finish by working to design a simple keychain with your name on it using TinkerCad

## What is a 3D printer
A 3D printer is a piece of technology that is capable of taking 3D designs and printing them out as physical objects. There are several technologies for 3D printers, but here in the OU Libraries we have Fused Deposition Modeling or FDM 3D printers. These printers take a plastic filament, heat it to its melting point and extrude the filament through a small nozzle. This works in conjunction with a set of precision stepper motors which can move the nozzle and the printer's bed around to enable plastic to be deposited in successive layers.

![LulzBot Mini](https://upload.wikimedia.org/wikipedia/commons/6/69/LulzBot_Mini_3D_Printer.jpg)

## The parts

### 3D Model
A 3D model is typically represented by the computer as a series of interconnected triangles which make up the 3D "surface(s)" of the object. There are various ways of creating 3D models. There are expensive Computer Aided Design (CAD) tools which give very high precision and advanced capabilities necessary for engineering businesses. These days there are an increasing number of [Tools](3D Printers#Software) available to make designs. The common interchange format for 3D models is called an [STL File](https://en.wikipedia.org/wiki/STL_(file_format)). STL stands for STereoLithography. These files represent the surface and volume of the object you'd like to print. These can be hand-drawn in software or developed based on data or code.

![A Wireframe](http://i.imgur.com/JGtewEE.png)

### Slicing
In order to print a 3D model on a 3D printer, it is necessary to take the 3D model and turn it into a series of 2D slices of the underlying 3D object. This is largely automatic in most easy to use 3D printing software, but it is important to understand that a lot of the settings that control the quality and speed of a print are applied at the time that the model is sliced. As 3D models can represent any imaginable usage of 3D space, there can be limits to what is physically printable. To help alleviate this, some slicers will print what is called "support material", this is sacrificial material (material you'll remove after the print) which is just there to help the printed part not sag under its own weight while it is being printed. Remember we're dealing with molten plastic here. Tweaking of slicing parameters is a pretty advanced topic. However, when you're done slicing a model you produce a [GCode](https://en.wikipedia.org/wiki/G-code) File. GCode takes the STL file and translates it into specific movement commands on the 3D printer. So a GCode file is really specific instructions to a specific printer that describes all of the movements it should make to reproduce the part(s) that you'd like printed. These days there are classes of printers that speak similar versions of GCode, but there is enough variation that you need to make sure you're producing the appropriate kind of GCode for the printer you'll be printing on.

![The 1st-65th slice of the wireframe model ](http://i.imgur.com/CiSynio.png)

### Overhangs
Because we're building up a hot material in successive layers, it is possible for our material to not cool fast enough before the next layer is deposited. In these cases the pull of gravity on the object could cause the object to sag during the print. Cura has an "Overhangs" view which can help us make a determination if the overhangs in our project are severe enough for us to need to address them.  Depending on the type of object you're building you can address some overhang issues by how you orient the part on the build platform. Some designs can be rotated in such a way that all overhangs are eliminated. If you are not able to eliminate overhangs and you think based on looking at the slice view that there will be problems with sagging, you may need support material, talked about in the next section. 

![Overhangs in red](http://i.imgur.com/agcQ1a0.png)

### Support material

Support material is material that is laid down in order to support areas where there might be sagging. This material can be removed after the build by breaking it away using small tools like pliers, dental pics, emory boards etc. It can be quite tedious to remove support material, so it isn't always worth doing. Another consideration is whether or not support material will be deposited in an area where it might be impossible to remove. Depending on your design, this may or may not be an issue. Although we do not have the technology in this lab, it is possible to use a special kind of filament on a dual-extruder 3D printer, where one material is say PLA and the other is ABS plastic, and through a chemical process the PLA could be removed leaving only ABS. In our lab, you'll have to clean the parts yourself if you choose to use support material. Support material does make it possible that would otherwise be impossible to print because of sagging that would take place in the hot material.

![Support Material](http://i.imgur.com/6cqubvo.png)



### The filament
Filament is extruded plastic which is extruded at a uniform size and wound to a spool. These spools can be loaded into the 3D printer which will then extrude them. Slicing software will often let you set the particular type of Filament you're using (choosing from common types). Here at The EDGE we tend to use PLA filament as it has lower odor (because it is derived from Corn), but our printers are capable of printing with a wide range of filament types. It is possible to print with ABS and HIPS filament at the EDGE as well, but we recommend you begin with PLA. PLA filament has one down-side, it can become exceptionally brittle and will sometimes break mid-print. To aleviate this do not use the feeder tube (on the Lulzbot TAZ 5) and just allow the extruder to pull directly from the spool.  Before you start a print job on your own it is always a good idea to look at the spool and make sure your GCode and printer settings are appropriate for the type of filament you've chosen. When you have selected a filament color and type, you always want to double-check that the temperature you have configured is appropriate for the filament you're loading.  If the temperature is too hot you could cause a poor and messy print, if it is too low the filament will not extrude and you could gum up the extruder mechanism.  Lets learn more about the extruder.

### The extruder
The extruder is a mechanism which feeds filament through a nozzle on the "hot end" in order for it to be deposited in layers. The extruder works using a pair of wheels, one with a rough groove with barbs that can grip onto the plastic and an idler wheel which serves to press the filament into the teeth. The Lulzbot printers and the MakerBot have slightly different extruder designs, but the common feature is that there is a locking mechanism which needs to be released in order to load/change filament. The extruder uses a stepper motor, and idler wheel and a hobbed bolt to feed the filament through the extruder and press it through the hot-end.

This is the extruder assembly:

![The TAZ 5's extruder](http://i.imgur.com/BsclbpQ.png)

A hobbed bolt: 
![Hobbed Bolt](https://www.lulzbot.com/sites/default/files/styles/uc_product_full/public/p/newimages/2012/11/DSC_0016.JPG?itok=_iRocYc9)

### Printer Bed 
The Lulzbot printers have heated bed assemblies, these help with the initial adhesion of the part to the bed, and they also help with part removal when the print job is over. Depending on the type of filament you're using, various bed temperatures can be set during the print and during removal of the part from the bed. Following these guidelines for the filament you're using will help you to ensure high-quality prints.

### Bed leveling
It is important to have a level bed when printing to ensure a good quality print. As the print head moves around the bed you want it to keep a uniform distance from the build, so the bed being very level is the first step in ensuring quality prints. In our facility the printer bed level is checked on a weekly basis and adjustments are made throughout the week when noticed. You should not have to adjust the level screws, but if you do please follow the following procedures (depending on printer)

#### Bed leveling references
* Lulzbot Mini Level - This printer self-levels before each print.
* [[Lulzbot TAZ Bed Leveling]] 
* [[MakerBot Bed Level]]

### CURA 
Cura is a piece of software that can take STL file(s) and prepare them for printing on the Lulzbot Printers. The MakerBot has a different piece of software called MakerBot Desktop which serves a similar function but gives you less control over the print parameters. CURA will help us to slice, add support material and print most simple STL models we might want to print. It does not allow for very detailed editing of the STL file but will allow us to make orientation changes and some simple geometric mirroring operations. In it's simple mode you can select from High Quality, Normal Quality and Low Quality prints, select presets for HIPS, PLA and ABS filament, and print support material and a brim (a halo of pre-printing in the shape of the print job to prime the extruder). It can also be switched to an advanced mode, enabling more advanced settings. This software is Open Source and free, you can download it to your laptop and be able to come to the lab with Gcode that is ready to print.

[Download Cura](https://www.lulzbot.com/cura)



### Tinker CAD 
Tinker CAD is an easy to use web-based CAD tool which will enable you to make simple designs and download them as STL files that you can keep. We will use TinkerCAD to make a simple keychain or name plate with your name on it and print them all out together on the large TAZ 5 printer. After the workshop you will be able to come back and pick up your print job.

[TinkerCAD](http://www.tinkercad.com)

### Other resources
* [Hack-a-Day](http://hackaday.com/2015/09/03/learn-3d-modeling-in-your-browser/) post on 3D modeling with open source tools