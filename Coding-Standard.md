# Variables
***
### All Variables should be Pascal Case
* Example: WindowData: A variable that contains data for a window

### Booleans should always start with a 'b' prefix
* Example: IsCompleted should be bIsCompleted

# Classes
***
## All Class Name should be Pascal Case
* Example: RenderInterface: An interface for rendering objects

## Class Layout 
Should always go from (Top to Bottom) Public, Protected, Private
### Functions: 
They go first as the user should need to know about specific variables since most of the time they will be encapsulated
### Variables: 
They should go last as the user doesn't need to know about the implementation specifics

# Structs
***
## Naming Convention
Regular structs should be prefixed with 'F' and Helper Structs should be prefixed with 'H'
* Example: struct for WindowConfig should be FWindowConfig, and a Helper struct like WindowData that is nested inside a class should be HWindowData
## Struct Layout
Should always go from (Top to Bottom) Public, Protected, Private
### Variables: 
Should be first as most of the time as they are public access

# Enums
***
* Enums should always be prefixed with 'E' 

# Functions
***
Function names should always be Pascal Case
## Layout
* The function header parameters should always describe the type of incoming parameter correctly and should be camel case making them very easy to differentiate 
* Example: DoSomething(int inIndex, int* outNewIndex); -> In and Out is used to describe the incoming parameters, making it very easy to know what the function will do with the params passed in