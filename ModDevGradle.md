DevLogin is integrated into ModDevGradle starting from version 2.0.63-beta+.

[For more details, refer to their documentation.](https://github.com/neoforged/ModDevGradle/tree/main?tab=readme-ov-file#using-authenticated-minecraft-accounts)

<details>

<summary>For ModDevGradle 2.0.62-beta (or older)</summary>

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
    runtimeOnly 'net.covers1624:DevLogin:0.1.0.5'
}
```

</details>

<details>

<summary>kotlin (build.gradle.kts)</summary>

```kts
dependencies {
    runtimeOnly("net.covers1624:DevLogin:0.1.0.5")
}
```

</details>

Step 3:
Add run configuration:

<details>

<summary>groovy (build.gradle)</summary>

```groovy
minecraft {
    runs {
        clientAuthed {
            client()
            mainClass = 'net.covers1624.devlogin.DevLogin'
            programArguments.addAll('--launch_target', 'cpw.mods.bootstraplauncher.BootstrapLauncher')
        }
    }
}
```

</details>

<details>

<summary>kotlin (build.gradle.kts)</summary>

```kts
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

</details>

</details>