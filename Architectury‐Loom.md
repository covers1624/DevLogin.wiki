The following steps apply to your root-projects build.gradle (`./build.gradle`)

Step 1:
Add maven repository:

<details>

<summary>groovy (build.gradle)</summary>

```groovy
repositories {
    maven { url 'https://maven.covers1624.net/' }
}
```

</details>

<details>

<summary>kotlin (build.gradle.kts)</summary>

```kts
repositories {
    maven("https://maven.covers1624.net/")
}
```

</details>

Step 2:
Add runtime dependency:

<details>

<summary>groovy (build.gradle)</summary>

```groovy
dependencies {
    localRuntime 'net.covers1624:DevLogin:0.1.0.3'
}
```

</details>

<details>

<summary>kotlin (build.gradle.kts)</summary>

```kts
dependencies {
    localRuntime("net.covers1624:DevLogin:0.1.0.3")
}
```

</details>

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

<details>

<summary>groovy (build.gradle)</summary>

```groovy
loom {
    runs {
        clientLogin {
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

</details>

<details>

<summary>kotlin (build.gradle.kts)</summary>

```kts
loom {
    runs {
        clientLogin {
            client()
            ideConfigGenerated = true
            mainClass.set("net.covers1624.devlogin.DevLogin")

            // The following changes depending on which loader this is being applied to
            programArgs.addAll("--launch_target", "net.fabricmc.loader.impl.launch.knot.KnotClient") // Fabric
            programArgs.addAll("--launch_target", "org.quiltmc.loader.impl.launch.knot.KnotClient") // Quilt
            programArgs.addAll("--launch_target", "cpw.mods.bootstraplauncher.BootstrapLauncher") // NeoForge
            programArgs.addAll("--launch_target", "net.minecraftforge.bootstrap.ForgeBootstrap") // MinecraftForge
        }
    }
}
```

</details>