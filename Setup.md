# Getting Started
To follow these steps you need a fabric project already setup

1. Create a folder called "libs" in the projects root directory
2. Download the rules4worlds-fabric-mc{minecraft_version}-{mod_version}.jar and move it to the "libs" folder (replace the curly braces accordingly)
3. Add to build.gradle file:
```
repositories {
	flatDir {
		dirs 'libs'
	}
	
	[...]
}
```

and

```
dependencies {  
    modImplementation "com.etfl.rules4worlds:rules4worlds-fabric-mc{minecraft_version}:{mod_version}"
    
	[...]
}
```

4. Reload gradle

Now you should be able to access the classes provided by the library. If that is not the case please ensure you are using the right version of the mod and the right minecraft version.

Continue with [[Your first config]]