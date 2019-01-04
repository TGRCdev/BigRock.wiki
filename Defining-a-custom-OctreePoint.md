# Defining a custom OctreePoint
BigRock is designed to easily accommodate as many configurations as possible. As such, defining a custom data type to be used in an `Octree` is kept simple.

## What the class needs
For a class to be used in an Octree, the class must have four methods available.<br>
(The custom class will be referred to as `Type`)
* A default constructor
  * `Type()`
* A copy constructor
  * `Type(const Type &other)`
* A method to interpolate between two `Type`s
  * `Type interpolate(const Type &other, float t)`
* A method to determine if two `Type` objects can be acceptably turned into one
  * `Type can_collapse(const Type &other)`