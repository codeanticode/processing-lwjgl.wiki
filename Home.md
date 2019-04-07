This LWJGL-based OPENGL renderer is an alternative to the default OpenGL renderer in Processing, based on the [LWJGL 3 bindings](https://www.lwjgl.org/). The default OpenGL renderer is uses the [JOGL bindings](http://jogamp.org/jogl/www/).

# Getting started 

In order to get started with this LWJGL renderer, you need to clone the [processing repo](https://github.com/processing/processing) in addition to this repo, for example:

```
mkdir devel
cd devel
git clone git@github.com:processing/processing.git
git clone git@github.com:codeanticode/processing-lwjgl.git
```

You can follow the [build instructions](https://github.com/processing/processing/wiki/Build-Instructions) listed in the Processing wiki to build Processing. Once you have done that, you can add both github repos into Eclipse, and choose the projects to import. The Processing repo contains many projects but you only need processing-core in order to test the LWJGL renderer from Eclipse. The processing-lwjgl contains two projects, the rendering library itself, and LWJGL-Test with two test samples. Once all of these project are imported into Eclipse (with Processing properly built) you should get something like this:

![image](https://user-images.githubusercontent.com/62246/55506826-67b16080-5624-11e9-8ee4-d59dd5301344.png)

The libraries in the Build Path of processing-lwjgl project assume you are on Mac:

![image](https://user-images.githubusercontent.com/62246/55509303-b9a8b500-5629-11e9-916a-0f5b63724f3b.png)

so you would need to change them to the corresponding Windows/Linux jars when on those platforms.

# Test code

The LWJGL-test project contains two simple test samples, one that is a basic "Hello LWJGL" application that just shows an OpenGL window and prints the mouse events in the console (it does not depend on Processing at all), and a PSketch application that uses Processing to render a 3D cube. When running these examples on Mac, you need to add the -XstartOnFirstThread argument to VM arguments under Run Configurations for each application:

![image](https://user-images.githubusercontent.com/62246/55507105-faea9600-5624-11e9-97b9-5932a245efe6.png)

# Challenges

## GLFW-AWT incompatibility on Mac

The new renderer appears to work well on Windows, however, there are some challenges to overcome on Mac. First of all, LWJGL3 uses the cross-platform toolkit [GLFW](https://www.glfw.org/) to manage windows and events. GLFW requires the VM command -XstartOnFirstThread on Mac in order to function, but that command breaks AWT, as discussed in several places, like [here](https://github.com/mbrlabs/Mundus/issues/5) and [here](https://github.com/glfw/glfw/issues/799#issuecomment-229445476).

You can see the effects of combining -XstartOnFirstThread with AWT (even just initializing AWT and doing nothing else with it) by uncommenting some of the [commented lines](https://github.com/codeanticode/processing-lwjgl/blob/master/examples/LWJGL-test/src/test/HelloLWJGL.java#L127) in the initialization the HelloLWGL example. 

## Making AWT optional in PApplet

A solution to the above problem could be modularizing away these specific AWT-related calls in the base [PApplet](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java) class in Processing, and performing them only when using the default renderers as a possible way of making Processing compatible with LWJGL and GLFW on Mac. But this would require making changes to how sketch initialization works in the core of Processing. That being said, there are only few places where Processing uses AWT, such as file selection with selectInput() that would need to move to [Surface](https://github.com/processing/processing/blob/master/core/src/processing/core/PSurfaceNone.java), and probably adding a few more methods to handle the init stuff that’s in PApplet.main().

A complete list of the Swing/AWT API's used in PAPplet, their role, and associated imports is below: 

* [Frame dummy](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L833) object for backwards compatibility. Replacing/removing this object would break older sketches that use it, but that's probably unavoidable.
  - import java.awt.Frame;

* AWT's DisplayMode, GraphicsDevice, and GraphicsEnvironment, [to get displayWidth/Height](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L969) before calling settings, and [to determine displayDensity](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L1170) and list of [available graphic devices](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L959). [This comment](https://github.com/mbrlabs/Mundus/issues/5#issuecomment-206436055) in an issue discussing the AWT-LWJGL3 incompatibility suggests that the [libgdx library](https://github.com/libgdx/libgdx) has new APIs to replace those functions. We don't need to incorporate libgdx into Processing, but perhaps looking into the implementation of those APIs could help in finding replacements for this AWT's graphics querying funcitons.
  - import java.awt.DisplayMode;
  - import java.awt.GraphicsDevice;
  - import java.awt.GraphicsEnvironment;

* [Swing's JOptionPane](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L1010) used to present the fullScreen() warning about Spaces on Mac.
  - import javax.swing.JOptionPane;

* AWT's Toolkit and HeadlessException [used inside runSketch()](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L10715) to warn users about headless.
  - import java.awt.HeadlessException;
  - import java.awt.Toolkit;

* [Image loading implementation](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L5500), relying on AWT's Image, ColorSpace, BufferedImage, ImageIO.
  - import java.awt.Image;
  - import java.awt.color.ColorSpace;
  - import java.awt.image.BufferedImage;
  - import javax.imageio.ImageIO;

* Use of Swing's ImageIcon [when loading an image](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L5564) that allows to remove Processing's MediaTracker code.
  - import javax.swing.ImageIcon;

* [File](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L6568) and [folder](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L6656) selection in selectInput(), selectOutput(), and selectFolder(), which rely on AWT's EventQueue, FileDialog, and JFileChooser.
  - import java.awt.EventQueue;
  - import java.awt.FileDialog;
  - import javax.swing.JFileChooser;

* Swing's UIManager [to set the look and feel](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L6465).
  - import javax.swing.UIManager;

* [The implementation of link()](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L3432) that opens a web link using AWT's Desktop.
  - import java.awt.Desktop;

* Swing's FileSystemView used by the [desktopFile() method](https://github.com/processing/processing/blob/master/core/src/processing/core/PApplet.java#L8054).
  - import javax.swing.filechooser.FileSystemView;

## Using startOnFirstThread 

This will require to know that the user has specified the GL renderer before starting the sketch, in order to set the startOnFirstThread VM argument (which cannot be set when the sketch the default, AWT, JAVA2D renderer). Which means either [parsing the code properly](https://github.com/processing/processing/blob/master/java/src/processing/mode/java/preproc/PdePreprocessor.java#L370) or adding some setting in the PDE. The latter option is not really feasible, since a basic feature of Processing is to let users to switch renderers as they please.