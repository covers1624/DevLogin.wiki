Step 1:
Add maven repository:
```groovy
maven {
    maven { url "https://maven.covers1624.net/" }
}
```

Step 2:
Add runtime dependency:
```groovy
dependencies {
    localRuntime 'net.covers1624:DevLogin:0.1.0.3'
}
```

Step 3:
Add run configuration:
```groovy
minecraft {
    runs {
        clientLogin {
            client()
            ideConfigGenerated true
            programArgs '--launch_target', 'net.fabricmc.loader.impl.launch.knot.KnotClient'
            mainClass.set 'net.covers1624.devlogin.DevLogin'
        }
    }
}
```