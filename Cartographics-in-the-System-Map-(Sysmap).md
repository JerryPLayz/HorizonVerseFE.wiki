# Overview
A System is defined as a collection of Bodies - a class prototype. Bodies may be the children of other bodies.
In the present model of the Database, no restriction on which kind of bodies may be the parent of other bodies - as that is an application rule.
Functionally, there is **planned** to be four or five types of bodies (which all uniquely) subclass, defining additional features and behaviours.

# Systems Are Composed of Bodies
A System has an ordered collection of Bodies, representing all **static** elements of the system (for clarity, wormhole generators and the like are **NOT** classified as static entities). 
A body has a series of pre-defined attributes which are shared between all Types of Bodies (expanded below; field names are shown for clarity):
* Unique Primary Key (`RowID` [integer])
* ID of the System in which the Body resides (`SystemID_FK` [text])
* System-unique name of the Body (`Name` [text])
* RowID of the **Parent** Body to which this Body is a **Child of** (`ParentBody_RowID_FK` [integer])
* Distance in arbitrary units; for the sake of drawing the map (`Distance` [real])
* The 'Angle' from Virtual North (up) in the System Map, defines the offset along an orbit line (`Angle` [real])
* A text description of the object in a cartographic sense. (`Description` [text])
* A boolean representing whether this body should draw orbit lines (circular) around the Parent Body to which it 'orbits'. (`DrawOrbitLines` [integer/constrained bool range(0,1)])
* A foreign key representing the class of object to be loaded. This is an enum for integrity reasons, and highlights to resolvers server-side which sub-type table to draw from. (`BodyType_FK` [text])


## Types of Bodies
A Body can be one of the following sub-types:
- **VOID**
  - Default; not intended for production; instead acting as a failsafe in the case of an integrity violation; does not define any additional parameters.
- **Star**
  - Defines the key properties of a star, including:
    - Temperature (RGB and Kelvin),
    - Mass (in ratio with the Solar Mass of the Sun; 1=Mass of the Sun),
    - Radius (in ratio with the Solar Radius of the Sun; 1=Radius of the Sun),
    - Star Class (one of \[M,K,G,F,A,B,O...\], which defines the archetype and limits of the above temperature, mass and radius; as well as the proportion in the milky-way for auto-generation purposes.)
  - (*) Note that Star Class can be extended to reflect more specialized types of stellar pheneomena- as it is another table.
- **Planet**
  - Define the key properties of a planet (of any size, including dwarf)
    - d
- **Asteroid Belt**
  - Defines the key properties of an Asteroid belt.
  - Due to its unique state as a circular belt of asteroids (simplified from eccentric-) its anchor is always at the midpoint of the circle.
  - This means that angle does not matter to an asteroid belt, instead only distance (the radius of the circle) is material.
  - The properties of an asteroid belt can be summarised as:
    - Composition; and
    - 
- **Trojan Belt**


# System Hierarchy
A system can be represented as a hierarchy of objects, starting at top-level bodies, and progressing to children bodies in a linear manner. This can be best represented as the following outline:
```
System XYZ
|
| -> Star 1 (systemid=System XYZ, parent=NULL, sub-type=Star, ...)
|     | -> Mercury      (*,                   parent=Star 1, sub-type=Planet, ...)
|     | -> Venus        (*,                   parent=Star 1, sub-type=Planet, ...)
|     | -> Earth        (*,                   parent=Star 1, sub-type=Planet, ...)
|           | -> Luna   (*,                   parent=Earth,  sub-type=Planet, ...)
|     | -> Mars         (*,                   parent=Star 1, sub-type=Planet, ...)
|           | -> Pheibos(*,                   parent=Mars,   sub-type=Planet, ...)
|              ...
|  
|
| -> Star 2             (systemid=System XYZ, parent=NULL,   sub-type=Star,   ...)
|     | -> Saturn       (*,                   parent=Star 2, sub-type=Planet, ...)
|           | -> Europa (*,                   parent=Saturn, sub-type=Planet, ...)
|     | -> Jupiter      (*,                   parent=Star 2, sub-type=Planet, ...)
| -> Nemesis            (systemid=System XYZ, parent=NULL,   sub-type=Planet, ...)
```
- Stars '*' shown above represent that the element in that position is identical to the object it is parented to.
- It should also be noted that this is for illustrative purposes only, and does not reflect the true parameters or scope of the data model.


# References / Sources
In the process of developing this schema, several scientific sources were referenced for accuracy.
Do note however, this does not mean that the Mapping ability will ensure complete consistency with real-life principles (as that would stifle the creative element of this pursuit). In this way, where applicable, the following sources guided development to ensure an element of realism exists for the purpose of immersion:
* [Stellar Classification, Wikipedia](https://en.wikipedia.org/wiki/Stellar_classification) (as a simplified source)
* [A Mass Classification for both Solar and Extrasolar Planets](https://web.archive.org/web/20120125004454/http://phl.upr.edu/library/notes/amassclassificationforbothsolarandextrasolarplanets)
* [Exoplanet Classiﬁcation with Data Mining](https://www.researchgate.net/publication/315058505_Exoplanet_Classification_with_Data_Mining)
* [The IAU Working Definition of an Exoplanet](https://arxiv.org/pdf/2203.09520)