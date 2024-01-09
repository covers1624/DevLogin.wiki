The following steps apply to your root-projects build.gradle (`./build.gradle`)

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
This step applies to your loader specific build.gradle files

Add run configuration:
```groovy
loom {
    runs {
        clientAuth {
            client()
            ideConfigGenerated true
            mainClass.set 'net.covers1624.devlogin.DevLogin'
            
            // The following changes depending on which loader this is being applied to
            programArgs '--launch_target', 'net.fabricmc.loader.impl.launch.knot.KnotClient' // Fabric
            programArgs '--launch_target', 'org.quiltmc.loader.impl.launch.knot.KnotClient' // Quilt
            programArgs '--launch_target', 'cpw.mods.bootstraplauncher.BootstrapLauncher' // NeoForge
            programArgs '--launch_target', 'net.minecraftforge.bootstrap.ForgeBootstrap' // MinecraftForge
        }
    }
}
```