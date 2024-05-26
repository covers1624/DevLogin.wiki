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
        clientAuthed {
            client()
            mainClass = "net.covers1624.devlogin.DevLogin"
            programArguments.addAll("--launch_target", "cpw.mods.bootstraplauncher.BootstrapLauncher")
        }
    }
}
```