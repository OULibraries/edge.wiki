# Overview
In this two hour workshop we'll get you started with 3D printing.  We'll give you an overview of the technology, talk about our 3D printers and freely available software tools you can use to design your own parts. We'll finish by working to design a simple keychain with your name on it using TinkerCad

## What is a 3D printer
A 3D printer is a piece of technology that is capable of taking 3D designs and printing them out as physical objects. There are several technologies for 3D printers, but here in the OU Libraries we have Fused Deposition Modeling or FDM 3D printers. These printers take a plastic filament, heat it to its melting point and extrude the filament through a small nozzle. This works in conjunction with a set of precision stepper motors which can move the nozzle and the printer's bed around to enable plastic to be deposited in successive layers.

## The parts

### 3D Model
A 3D model is typically represented by the computer as a series of interconnected triangles which make up the 3D "surface(s)" of the object. There are various ways of creating 3D models. There are expensive Computer Aided Design (CAD) tools which give very high precision and advanced capabilities necessary for engineering businesses. These days there are an increasing number of [Tools](3D Printers#Software) available to make designs. The common interchange format for 3D models is called an [STL File](https://en.wikipedia.org/wiki/STL_(file_format)). STL stands for STereoLithography.

### Slicing
In order to print a 3D model on a 3D printer, it is necessary to take the 3D model and turn it into a series of 2D slices of the underlying 3D object. This is largely automatic in most easy to use 3D printing software, but it is important to understand that a lot of the settings that control the quality and speed of a print are applied at the time that the model is sliced. Tweaking of slicing parameters is a pretty advanced topic. However, when you're done slicing a model you produce a [GCode](https://en.wikipedia.org/wiki/G-code) File. GCode takes the STL file and translates it into specific movement commands on the 3D printer. So a GCode file is really specific instructions to a specific printer that describes all of the movements it should make to reproduce the part(s) that you'd like printed.

### The filament
Filament is extruded plastic which is extruded at a uniform size and wound to a spool. These spools can be loaded into the 3D printer which will then extrude them as
