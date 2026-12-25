Customized Another Blender Egg Exporter (CABEE)
==============================================================

----------------------------------

CABEE is a fork (of a fork) of the Modernized Alternative (of) Yet Another Blender Egg Exporter (MAYBEE) 

It is an attempt to make model files based on the text-based Panda3D egg format that are compilant with the rules of existing data storage formats like XML.

NOTE: THIS IS A WORK IN PROGRESS

Not all features from MAYBEE have been fully implemented yet.
Animations, shapekeys, and such haven't been tested. Decently complex models with multiple groups should all output valid data though. 

I'm doing everything I can to preserve all datatypes while also making the output have valid formatting.

The goal is to make the format able to be compressed and then read by other 3D programs without risk of data loss.

CABEE Panda3D Egg file exporter has support for Blender versions >=5.0+

CABEE, being a fork, inherits all the below features (and the text for the README) directly from MAYBEE:

# Features
MAYBEE has support for exporting the following:
- Meshes
- UV layers
- Materials 
- Vertex colors
- Textures (Diffuse textures and Normal maps)
- Armature (skeleton) animation
- ShapeKeys (morph) animation
- Non-cyclic NURBS Curves

# Limitations
The following are currently not supported/implemented by MAYBEE:
- Properties/tags
- Texture baking via Cycles
- Non-Shader Mode for Materials & Textures

Principled Shader Support
=====
With the addition of the the Principled BSDF shader in Blender and the upcoming support for physically based materials 
in Panda3D it was possible to extend YABEE to improve the workflow for artists when working in a PBR environment. 

To use it, you have to create a material for your mesh, set up the Principled BSDF shader 
by connecting at least the Image Texture shader and optionally UV Map.

The PBR node support is still work in progress, if you find important features missing please contact the developers.

**Use this version of YABEE carefully. It doesn't support previous Blender 2.7 versions. It may contain bugs and may not work for objects with complex node system 
applied (something more than UVMap and Texture Image).**

1. **Do backup** of your blend files first or revert the project after exporting.
2. To avoid further issues, don't save your project after export is done. Save it **BEFORE** exporting.

How To Export
=====
Before exporting:

1. Select all meshes of the character except armature, or
2. Select all meshes of the character including armature

Experimental Non-Shader Mode for Materials:

- This mode doesn't use Nodes.

- Disable "Use Nodes" to activate Non-Shader Mode (currently works for PBR render pipelines)
