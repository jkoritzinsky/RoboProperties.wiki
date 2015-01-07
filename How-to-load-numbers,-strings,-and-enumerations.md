## The `AbstractPropertyLoader` class
This class is the core of RoboProperties.  `AbstractPropertyLoader` is not tied to any specific configuration file format.  Consequently, it uses the idea of "paths" to load properties.  A path is a set of strings that describe how to find the property in the configuration file.
`AbstractPropertyLoader` has the following methods to load properties.
- `Integer getInt(String... path)`
 - Loads the specified path as an `Integer`.  If the path is not found, the returned value is `null`.
- `Double getDouble(String... path)`
 - Loads the specified path as a `Double`.  If the path is not found, the returned value is `null`.
- `String getString(String... path)`
 - Loads the specified path as a `String`.  If the path is not found, the returned value is `null`.
- `<T extends Enum<T>> T getEnum(Class<T> enumType, String... path)`
 - Loads the specified path as a member of the enumeration specified in `enumType`.  If the path is not found, the returned value is `null`.

## The `PropertyLoader` class
RoboProperties currently comes with one supported property loader, `PropertyLoader`.  `PropertyLoader` uses a `java.util.Properties` object to hold the properties.  Any property files loaded by this class has to use the Java Properties syntax.  The following is an example of a Java Properties file that `PropertyLoader` can load:
```
maxSpeed = 1
minSpeed =-.5
relayFireDirection=Forward
nameOfRobot= Firsty
```
## Paths for Java Properties files
`PropertyLoader` converts a given path into a `.` delimitated list.

For example: "driveSystem" "leftFrontWheel" is converted to "driveSystem.leftFrontWheel"

Given the following properties file:
```
launcher.loadSpeed = 1
launcher.fireButton.name = Throw all the things!
```
You can retrieve these properties with the following code:
```
AbstractPropertyLoader loader = new PropertyLoader("path/to/example/file.properties");
loader.getInt("launcher", "loadSpeed");
loader.getString("launcher", "fireButton", "name");
```
