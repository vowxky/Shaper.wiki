# Shaper – Mini Wiki

Quick start guide to integrate **Shaper** into your project via **JitPack**.  
Shaper supports **Fabric**, **Quilt**, and **Forge**.

---

## 1) Quick Start – Add JitPack

### 
```gradle
    repositories {
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
```
---

## 2) Installation Guide – Add the dependency for your loader

### A) Fabric (Loom)
```gradle
dependencies {
    modImplementation "com.github.vowxky.Shaper:shaper-fabric:1.0.0-1.20.1"
}
```

### B) Quilt (Quilt Loom)
```gradle
dependencies {
    modImplementation "com.github.vowxky.Shaper:shaper-quilt:1.0.0-1.20.1"
}
```

### C) Forge (ForgeGradle)
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation fg.deobf("com.github.vowxky.Shaper:shaper-forge:1.0.0-1.20.1")
}
```

---

## 3) Artifact Matrix

| Loader  | Artifact           | Recommended configuration          |
|---------|--------------------|------------------------------------|
| Fabric  | shaper-fabric      | modImplementation                  |
| Quilt   | shaper-quilt       | modImplementation                  |
| Forge   | shaper-forge       | implementation fg.deobf(...)       |
