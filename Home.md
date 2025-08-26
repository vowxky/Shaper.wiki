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

## 🔹 File placement (JSON Hitboxes)

Place your JSON files under the **data namespace**:

```
src/main/resources/data/shaper/<name>.json
```

Example:
```
src/main/resources/data/shaper/table.json       -> ShaperAPI.get("table")
src/main/resources/data/shaper/chairs/leg.json -> ShaperAPI.get("chairs/leg")
```

---

## 🔹 Notes

- Coordinates inside JSONs are in **block-local space (0.0 – 1.0)**.  
- After reloading resources (**F3+T**), shapes are automatically picked up.  
- If no JSON is found, `ShaperAPI.get(...)` returns `Shapes.empty()`.  

---