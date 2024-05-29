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
Add run configuration:

<details>

<summary>groovy (build.gradle)</summary>

```groovy
loom {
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

</details>

<details>

<summary>kotlin (build.gradle.kts)</summary>

```kts
loom {
    runs {
        clientLogin {
            client()
            ideConfigGenerated = true
            programArgs.addAll("--launch_target", "net.fabricmc.loader.impl.launch.knot.KnotClient")
            mainClass.set("net.covers1624.devlogin.DevLogin")
        }
    }
}
```

</details>