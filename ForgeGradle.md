Step 1:
Add maven repository:

<details>

<summary>

groovy [_build.gradle_]

</summary>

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
    runtimeOnly 'net.covers1624:DevLogin:0.1.0.3'
}
```

</details>

<details>

<summary>kotlin (build.gradle.kts)</summary>

```kts
dependencies {
    runtimeOnly("net.covers1624:DevLogin:0.1.0.3")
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
        clientAuth {
            parent runs.client
            main 'net.covers1624.devlogin.DevLogin'
            
            // Apply only 1 of the following
            // Pull launch target from existing 'client' run config 'main'
            // this is the recommended method of setting 'launch_target'
            args '--launch_target', '{LAUNCH_TARGET}'
            lazyToken('LAUNCH_TARGET', { runs.client.main })

            // Manually set launch target | fallback method for if the above does not work
            args '--launch_target', 'net.minecraftforge.bootstrap.ForgeBootstrap'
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
        clientAuth {
            parent(runs.client)
            main = "net.covers1624.devlogin.DevLogin"
            
            // Apply only 1 of the following
            // Pull launch target from existing 'client' run config 'main'
            // this is the recommended method of setting 'launch_target'
            args.addAll("--launch_target", "{LAUNCH_TARGET}")
            lazyToken("LAUNCH_TARGET", { runs.client.main })

            // Manually set launch target | fallback method for if the above does not work
            args.addAll("--launch_target", "net.minecraftforge.bootstrap.ForgeBootstrap")
        }
    }
}
```

</details>
