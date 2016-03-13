An animation file is an xml file that goes along with an image (of the same base name) to create an animation for the game. Because this project is all about reinventing the wheel, I am creating an xml parser to read these files.

Note that the words "Animation" and "State" or "Object State" are pretty much used interchangeably. Animation sounds better for the graphics portion of the code while object state seems better for the game data portion (and state is just short for the latter).

The tags (and sub tags) recognized by the parser include:
* State: Root tag element for an state/animation in the image
  * Attribute name: Title of the state to be called from the engine
  * Frame: Clip of the image file to use for a frame of the animation
    * Attributes x,y,width,height: Rectangle to use for clipping
    * Attribute endtime: Time from start of animation to end this frame
    * XScale: Amount to stretch the image for the game (pixels in image per meters in game)
      * Attribute pixels: Number of in-image pixels for ratio
      * Attribute meters: Number of in-game meters for ratio
    * YScale: Amount to stretch the image for the game (pixels in image per meters in game)
      * Attribute pixels: Number of in-image pixels for ratio
      * Attribute meters: Number of in-game meters for ratio
    * BoundingBox: Intersection model that is a simple box
      * Attributes width,height: Dimensions of box (in meters)
      * Attribute center: Center of box (in pixel coordinates)
    * BoundingCircle: Intersection model that is a simple circle
      * Attribute radius: Radius of the circle (in meters)
      * Attribute center: Center of the circle (in pixel coordinates) 
    * BoundingPoints: Intersection model that is a polygon
      * Point: X,Y point on the polygon
        * Attributes x,y: X and Y location of point relative to center (in meters)
  * NextAnimation: The animation to go to after this one is complete
    * Attribute name: Title of animation to go to (set to "null" of object should be destroyed)

There is an example of this file in <https://github.com/jamethy/battle_room/blob/restart/example_files/state.xml>
