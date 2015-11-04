# Intro  
These notes are intended to be used by the instructor of a short, hands-on course for VR development using Unity 3D game engine. The goals of this course are to introduce students to VR hardware and software currently in use (Oculus Rift, Leap Motion, Unity 3D) and give them the opportunity to see and use them firsthand. 

# Overview
This is a workshop designed to introduce students to the basic concepts/software behind virtual reality development at OU Libraries. We will be discussing the hardware and software used to-date, and will guide students through the steps necessary to create a simple VR app using Unity 3D software.

# Learning Objectives
* Explain the hardware and software used in VR Development at OU.
* Create a simple game using physics and input controls in order to demonstrate knowledge of Unity workflows that  drive VR development.

***

# The Lesson
## The Tools
### Hardware

![Oculus DK2](https://dbvc4uanumi2d.cloudfront.net/cdn/4.5.18/wp-content/themes/oculus/img/order/dk2-product.jpg)
* Oculus 
    * Consumer Model (imminent) 
    * Only provides support for Windows

* Vive 
    * HTC and the Valve Corporation

* Morpheus 
    * Sony

### Software
* Unity & MonoDevelop/Visual Studio
    * Free, what we currently use.
* Unreal
    * Free, not implemented here yet.

## Unity - Currently version 5.2.1
When we talk about VR development, we're really talking about game development. Oculus and other VR technologies are born from and driven by the world of video games, so we use video game development tools to create VR experiences. The most important of these is Unity, which will be a large focus in the workshop today.

Unity3D is a professional-grade game development platform. The Enterprise version comes with a bit more on the corporate support side, but the free edition has almost all of the features and access to a great community that can answer most questions. It can create everything from a simple 2D game like Snake all the way up to complex, multiplayer VR experiences.

### Starting a New Project
2. Open up Unity
2. Select "3D," and do not import any asset packages for now
2. Name the project, i.e. "NewProject"
2. Create Project!

### The Unity Editor
This brings us to a new, empty project. We are now viewing the Unity Editor. This is Unity's interface for crafting and manipulating objects and scenes:
![Unity Editor](http://sites.google.com/site/adamsjlp/UnityEditor.png)

Components to highlight:

1. Hierarchy
    * This is where GameObjects, Lights, Cameras are arranged. You can click on an item here to select it and view its components in the Inspector.
1. Scene View
    * This is the "behind-the-scenes" view of the game area. You can directly select and manipulate objects here.
1. Inspector
    * This is where you can view the components attached to different objects, including physics, effects, scripts, etc. (more on this in a minute)
1. Project Pane
    * This is where all of your assets will be viewed and accessible
1. Console
    * This will be where you can see errors in your scripts and messages you deliberately send - very useful for debugging
1. Game View
    * This is what the game will actually look like. If you hit the "play" button, this is where you will see the action happening.

Our "empty" scene actually begins with two items in the Hierarchy by default. One is a **Directional Light**, and one is the **Main Camera**. These are two special kinds of objects that Unity has. To understand why they're special, though, we're going to add a third object to our scene (a primitive sphere).

To create a sphere: **GameObject** > **3D Object** > **Sphere**

This now appears in the Hierarchy and in the Scene View.

In the Hierarchy, select the **Directional Light** and then use the rotation controls in Scene View to show how the Directional Light works (like the sun, it comes from just one direction and objects can cast shadows, including our Sphere). Select the **Main Camera** to show how it is our view into the scene.

Before we move on, add a primitive **Cube**.

### Importing Assets
Before we get too far, let's practice importing assets/packages. We'll just do a standard package to start, but you can import packages that you download from various places (i.e. Oculus, Leap Motion).

**Assets** > **Import Package** > **Environment**

Notice how these now appear in the Project pane. You can now drag and drop these into the scene or hierarchy. Let's add **GrassHillAlbedo** to the Cube and **CliffAlbedoSpecular** to the Sphere. Applying these 2D Textures to 3D objects will automatically create materials for them.

**Materials** : Describes the physical-qualities appearance of an object (shiny, reflective, rough, etc.). Can contain multiple Textures. Are applied to objects.

**Textures** : 2D images that are applied to materials, which are in turn applied to objects. Provide color information, etc.


### Components

Select **Cube** in the Hierarchy. In the Inspector, note the list of Components that has appeared. Components are the things that describe **what an object is** and **how it behaves**. There should be five components on the cube by default.

3. Transform
    * Describes the **position**, **rotation**, and **scale** of an object. Without this, there is no object.
3. Mesh Filter
    * Is the idea of an object's shape. It's like a blueprint for an object.
3. Box Collider
    * If we have physics, this is the thing that tells us where an object detects collisions. This one is in the shape of a box.
3. Mesh Renderer
    * This is what renders - obviously - the material of an object (how it looks).
3. Default-Material
    * Plain white material that comes as a default on primitive objects.

Let's alter the **Transform** of the Cube first. Let's set the **position** to (0,0,0), the **rotation** to (0,0,0), and the **scale** to (8,1,1).

Alter the **Transform** of the Sphere to (0,2,0)

Add RigidBody to both: 
**Add Component > Physics > RigidBody**

Freeze Rotation and Location of Cube, remove Gravity.

### C# Scripting
We want to move the ball around when we get inputs. Here's a quick way to do that:
```
using UnityEngine;
using System.Collections;

public class BallMovement : MonoBehaviour {

	public float speed;

	// Update is called once per frame
	void Update () {
	
		if (Input.GetKey ("d")) {
			this.GetComponent<Rigidbody>().AddForce(Camera.main.transform.right * speed);
		}

		if (Input.GetKey ("a")) {
			this.GetComponent<Rigidbody>().AddForce(-Camera.main.transform.right * speed);
		}
    }
}
```
Now we want to add a "reset" when the ball falls off. Add these lines:
```
		if (this.transform.position.y < -4) {
			this.transform.localPosition = new Vector3(0f,2f,0f);
		}
```
How about a jump feature? The C# script we've written should look like this: 

```
using UnityEngine;
using System.Collections;

public class BallMovement : MonoBehaviour {

	public float speed;
	public float jump = 15f;
	private bool grounded = false;

	// Update is called once per frame
	void Update () {
	
		if (Input.GetKey ("d")) {
			this.GetComponent<Rigidbody>().AddForce(Camera.main.transform.right * speed);
		}

		if (Input.GetKey ("a")) {
			this.GetComponent<Rigidbody>().AddForce(-Camera.main.transform.right * speed);
		}

		if (Input.GetKeyDown ("space") && (grounded == true)) {
			this.GetComponent<Rigidbody>().AddForce(Camera.main.transform.up * jump * 100);
			grounded = false;
		}

		if (this.transform.position.y < -4) {
			this.transform.localPosition = new Vector3(0f,2f,0f);
		}
	
	}
	void OnCollisionEnter (Collision hit)
	{
		grounded = true;
	}
}
```
### Making it VR
What separates VR from a regular game? Essentially, the sort of camera we're using. This is something we can download from Oculus, but here's a quick Dropbox link to the stuff we need.
### https://goo.gl/KB24Vr

Assets > Import Package > Custom Package...

Then import "OculusUtilities.unitypackage" to get a whole bunch of Oculus assets added to the scene.

Remove the Main Camera.

Add the OVRPlayerController Prefab.

Uncheck "OVR Debug Info" to deactivate it.

Now we've got VR.

### Building the Game

Once we've built our game, we want to be able to play it as a standalone app or executable. To do that:

File > Build Settings...

This will give us a window with options for exporting to all kinds of systems. The easiest for us, though, is "PC, Mac, & Linux Standalone." From there, we can mess with a few options, and then export our game to play outside of Unity.

***


 








## What is Virtual Reality?

### The Tools


###Benefits of VR

Scale and perspective are completely (and instantaneously) malleable in this virtual space, and data layers can be activated and made visible at will. The experience literally emulates being embedded in the environment with all the motions of you body emulated in the environment. Most important, we are networking the units together so users can be located anywhere and yet be connected together, and with a teacher/instructor for the learning experience.

###Step By Step 
Prefab primitive + skymap + OVR package import - to start
First, of course, "Create Project", then import assets/packages
Find material for prefab primitives
Build tether script to tie together primitives
Modify gravity component to allow for slow fall
hit play + deal with any compile errors

### OVAL

Current collaborators include (among others) the OU's College of Architecture, who are incorporating the technology into their coursework as early as Spring 2016; an interdisciplinary research team at Cornell University, who have shared their research data on the feasibility of cell-membrane like structures on Titan (Saturn's moon) for interactive visualization; NASA Goddard – who are gleaning insight on the interaction of stellar wind given off by a binary star system via 3D models; and, finally, the Sam Noble Museum of Natural History, who are exploring the tool as a means to analyze archaeological specimens.

### How You Can Help

* Hardware

* Feature Requests

* 

