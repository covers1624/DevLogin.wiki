Step 1:
Add maven repository:

<details>

<summary>groovy</summary>

```groovy
repositories {
    maven { url 'https://maven.covers1624.net/' }
}
```

</details>

<details>

<summary>kotlin</summary>

```kts
repositories {
    maven("https://maven.covers1624.net/")
}
```

</details>

Step 2:
Add runtime dependency:

<details>

<summary>groovy</summary>

```groovy
dependencies {
    runtimeOnly 'net.covers1624:DevLogin:0.1.0.3'
}
```

</details>

<details>

<summary>kotlin</summary>

```kts
dependencies {
    runtimeOnly("net.covers1624:DevLogin:0.1.0.3")
}
```

</details>

Step 3:
Add run configuration:

<details>

<summary>groovy</summary>

```groovy
runs {
    clientAuth {
        configure('client')
        mainClass = 'net.covers1624.devlogin.DevLogin'
        programArguments '--launch_target', 'cpw.mods.bootstraplauncher.BootstrapLauncher'
    }
}
```

</details>

<details>

<summary>kotlin</summary>

```kts
runs {
    clientAuth {
        configure("client")
        mainClass = "net.covers1624.devlogin.DevLogin"
        programArguments.addAll("--launch_target", "cpw.mods.bootstraplauncher.BootstrapLauncher")
    }
}
```

</details>