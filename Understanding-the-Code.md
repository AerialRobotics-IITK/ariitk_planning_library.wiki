**Struct GraphNode**

It consists of :
* an unsigned integer which is used for indices later in the code
* an Eigen::Vector3d point which is simply a column vector having three double values.
* a vector of pointers of the struct which is used to contain the info about neighbours
* a function to add neighbours to a particular GraphNode
* a constructor which has
  * the first argument as a PointXYZI from pcl library which simply is a collection of 3 coordinate values and one intensity value
  * the second argument is an unsigned integer.

**Class Color**

It is a class inherited from std_msgs::ColorRGBA class which consists of 4 float values.

This class has 3 constructors:
* a default one
* one which initialises RGB values
* and the last which initialises RGBA values

This class consists of functions like white, black ,etc which return constructors having initialised the RGB values corresponding to them .

**Class PathVisualizer**

It has the following functions:
> `void init`

   It takes the nodeHandles as it's arguments.
   It fetches the parameter visualize and voxel_size from the server.
   It creates colour maps for the colours like white,black,etc. Their first arguments are values like 0,1,2.. and the second arguments are the functions white,black,etc.  
> `void createPublisher`

   It takes the reference of a string as an argument.It makes a publisher object whose message type is visualization_msgs::MarkerArray and the topic name is the same as the argument of the function.It then creates a map the topic and the publisher.
> `void visualizeGraph`

> `void visualizePath`

**Class AStarPlanner**