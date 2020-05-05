# API Specification

##  vibrate()
Starts the vibration of the device.

### Declaration
`static func vibrate()`

### Discussion
Call this method whenever you need your device to vibrate.

##  CircularTransition()
Circular animation transition for action segue.

### Declaration
`class CircularTransition :NSObject`

### Discussion
The CircularTransition class represents the traditional animation occurred when segueing in a view controller.  

##  transitionDuration()
Set transition duration for the circular transition.

### Declaration
`func transitionDuration(using transitionContext: UIViewControllerContextTransitioning?) -> TimeInterval`

### Discussion
The method set the transition duration for the circular transition object. 

##  animateTransition()
Set different animation transition for present and dismiss segues.
### Declaration
`func animateTransition(using transitionContext: UIViewControllerContextTransitioning) `
### Discussion
This method sets different transitional styles for the circularTransition object.

## frameForCircle()
Get frame size of circular shape.
### Declaration
` func frameForCircle (withViewCenter viewCenter:CGPoint, size viewSize:CGSize, startPoint:CGPoint) -> CGRect`
### Discussion
The method returns the frame size for circular shapes.

## startFinding()
Initiate searching algorithm
### Declaration
`func startFinding()`
### Discussion
The method initiates a timer to control the iteration of the search algorithm.

## stopFinding()
Deactivate the timer and return the name of the building found in the form of speech.
### Declaration
`func stopFinding()`
### Discussion
The method would deactivate the timer and terminate the search algorithm. The AVSpeechSynthesizer would read the name of the last found building if the device is not silenced. 

## degreesToRadians()
Converts angle degrees to radians.
### Declaration
`func degreesToRadians(degrees: Double) -> Double`
### Discussion
The method converts angle degrees to angle radians.

## radiansToDegrees()
Converts angle radians to degrees.
### Declaration
`func radiansToDegrees(radians: Double) -> Double`
### Discussion
The method converts angle radians to angle degrees.


## getBearingBetweenTwoPoints()
Get the bearing angle between two coordinates.
### Declaration
`func getBearingBetweenTwoPoints(point1 : CLLocation, point2 : CLLocation) -> Double`
### Discussion
The method calculates the bearing angle between two coordinates in degrees. 

## ExtractData()
Extract data from the building database.
### Declaration
`func ExtractData()->Collection`
### Discussion
The method uses JSONDecoder to extract data from the GeoJson format building database. It would return the extracted data in a Collection.

## GetAngleDiff()
Calculate absolute angle difference between two bearings.
### Declaration
`func GetAngleDiff(bearingAngle:Double, currHeading:Double)->Double`
### Discussion
The method calculates the absolute angle difference between two bearing angles in degrees. 

## GetBuildingName()
Return the name of the building in front of the user.
### Declaration
`func GetBuildingName(collection: Collection)->String`
### Discussion
The method traverses through the building dataset and finds the nearest building that is in front of the user. 
