# Summary
This document describes the milestones for the release of BigRock 1.0. This includes the library's goals, functional requirements, non-functional requirements, and responsibilities of the library.

# Goals
To narrow the design scope of BigRock, a set of general goals must be written to communicate the direction of development. The goals of BigRock, as a terrain library, are:
* To perform fast terrain deformation and terrain mesh generation.
* To be simple and concise, requiring minimal specialized experience or knowledge in spatial data structures and mesh construction
* To be decoupled from existing engines, such as Unity and Unreal, to allow maximum compatibility
* To require low amounts of effort to attach to an existing engine
* To be usable as a dynamic library, static library, or as source code.

# Functional Requirements
BigRock should be able to perform the following tasks:
* Provide terrain data, including (but not limited to):
    * Positions
    * Sizes
    * Material indexes
* Generate a polygon mesh from terrain data, including:
    * Vertices
    * Indices
    * Vertex normals
    * Texture coordinates
    * Surface material indexes
* Update the polygonal mesh if the terrain data is modified.
* Divide polygon faces by material index.
* Define a subdivision level for terrain detail.
* Cast a ray onto the terrain and return information, such as the material index, of where it landed.
* Perform [CSG](https://en.wikipedia.org/wiki/Constructive_solid_geometry) operations with convex primitive shapes, such as cubes, spheres, capsules, rectangles, and cylinders.
* Function on Windows, Linux, and OSX.

# Non-Functional Requirements
Along with performing the previously defined tasks, BigRock should perform under the following conditions on an low spec computer:
* Terrain data modification process at least 60 times per second
* Polygon mesh updates process at least 30 times per second
* Memory consumption of terrain should remain under 1 GB for a sufficiently detailed landscape of at least 1km<sup>3</sup>. This memory limit extends to:
    * Terrain data
    * Polygonal mesh data

These estimates are ball-park estimates, and may not reflect final performance measurements.

# Responsibilities
To ensure that BigRock stays portable and compatible with as many platforms, engines, and libraries as possible, it is important to explicitly define the responsibilities of the plugin. BigRock is responsible for the following tasks:
* Holding terrain data and generated polygonal mesh data
* Calculating basic CSG operations using primitive shapes on the terrain data
* Generating polygonal mesh data, including:
    * Vertices
    * Indices
    * Vertex normals
    * Surface material index
* Modifying the polygonal mesh data when terrain data is modified
* Ray casting on the terrain data
* Serializing and deserializing the terrain data and tool objects

BigRock is <u><b>NOT</b></u> responsible for the following tasks:
* Rendering the terrain data or the polygonal mesh data
* Shading/lighting the terrain data or the polygonal mesh data
* Handling collisions with the terrain data or the polygonal mesh data
* Saving the terrain data or the polygonal mesh data to disk
* Transferring the terrain data or polygonal mesh data over a network
* Discerning the type of serialized data received from a file or from over the network
* Serializing non-BigRock types
* Calculating CSG operations using complex shapes on the terrain data
* Calculating CSG operations on the polygonal mesh data
* Ray casting on the polygonal mesh data
* Serializing and deserializing the polygonal mesh data
* Generating navigation meshes

These tasks are the responsibility of the engine that is integrating / wrapping BigRock.

# Other Questions I Have Asked Myself
## Q. Will terrain operations and mesh generation be implemented using OpenCL/Cuda?
1.0 will focus on hammering out functioning code that produces airtight, manifold terrain meshes. Once both the storage structure and meshing algorithm are sufficiently accurate, they can be translated to OpenCL C.<br>
<br>
~~I don't have an NVIDIA card, so I can't really test CUDA code yet.~~ I do now!
## Q. What algorithm will be used to produce terrain?
I plan on implementing multiple algorithms for mesh generation, including Marching Cubes and Surface Nets. These will be implemented by extending an abstract class named TerrainMesher, which has a single method that takes a cell and returns the resulting mesh from its children.
## Q. Will BigRock be available for (insert engine name)?
After BigRock reaches a stable 1.0 release, I will begin writing wrappers for the Unity engine, the Unreal engine, and the Godot engine. Later on, I will also release a specification for writing wrappers for other engines, including custom engines.