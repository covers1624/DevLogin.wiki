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
    runtimeClasspath 'net.covers1624:DevLogin:0.1.0.2'
}
```
Step 3:
Add run configuration:
```groovy
minecraft {
    // ...
    runs {
        client {
            // ...
        }
        clientLogin {
            parent runs.client
            main 'net.covers1624.devlogin.DevLogin'
            args '--launch_target', '{LAUNCH_TARGET}'
            lazyToken("LAUNCH_TARGET", { runs.client.main })
        }
        // ...
    }
}

```
