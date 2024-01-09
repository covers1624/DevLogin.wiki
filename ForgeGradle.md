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
    runtimeOnly 'net.covers1624:DevLogin:0.1.0.3'
}
```

Step 3:
Add run configuration:
```groovy
minecraft {
    runs {
        clientAuth {
            parent runs.client
            main 'net.covers1624.devlogin.DevLogin'
            
            // Apply only 1 of the following
            // Pull launch target from existing 'client' run config 'main'
            // this is the recommended method of setting 'launch_target'
            args '--launch_target', '{LAUNCH_TARGET}'
            lazyToken("LAUNCH_TARGET", { runs.client.main })

            // Manually set launch target | fallback method for if the above does not work
            args '--launch_target', 'net.minecraftforge.bootstrap.ForgeBootstrap'
        }
    }
}
```
