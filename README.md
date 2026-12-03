# Tarea 4 · Room: leer y actualizar datos (Inventory)

**Curso:** Kotlin / Android
**Alumno:** AlexLM03
**App:** Inventory (`com.example.inventory`)
**Codelab:** [Read and update data with Room](https://developer.android.com/codelabs/basic-android-kotlin-compose-update-data-room?hl=es-419)

## ¿Qué hace la app?

Es un inventario de productos. Permite:

- **Agregar** artículos (nombre, precio y cantidad).
- **Listar** todos los artículos guardados en la base de datos.
- Ver el **detalle** de un artículo.
- **Vender** un artículo (disminuye la cantidad en 1 y deshabilita el botón cuando llega a 0).
- **Editar** un artículo.
- **Borrar** un artículo con diálogo de confirmación.

## ¿Qué se practicó?

- Persistencia local con **Room** (entidad `Item`, `ItemDao`, `InventoryDatabase`).
- Consultas que devuelven `Flow` para observar cambios en tiempo real.
- Conversión de `Flow` a `StateFlow` con `stateIn` y `SharingStarted.WhileSubscribed`.
- Consumo del estado en la UI con `collectAsState()`.
- Lista eficiente con **`LazyColumn`** y actualización automática al cambiar la base de datos.
- Patrón **repositorio** (`ItemsRepository` / `OfflineItemsRepository`) e inyección manual con
  `AppContainer` y `AppViewModelProvider`.
- Navegación con Navigation Compose (`InventoryNavGraph`).
- Operaciones de escritura en corrutinas (`viewModelScope.launch`).
- Formularios con validación y botón *Save* habilitado solo con datos válidos.
- **Pruebas instrumentadas del DAO** (`ItemDaoTest`) usando una base de datos en memoria:
  insertar, consultar, actualizar y borrar.

## Cómo ejecutar

1. Abre la carpeta en **Android Studio**.
2. Ejecuta el módulo `app` en un emulador o dispositivo (API 24+).
3. Para las pruebas del DAO: clic derecho sobre `ItemDaoTest` → *Run*.

Por consola:

```bash
./gradlew assembleDebug
./gradlew connectedDebugAndroidTest   # requiere emulador/dispositivo
```

## Estructura principal

```
app/src/main/java/com/example/inventory/
├── data/
│   ├── Item.kt                 # Entidad Room
│   ├── ItemDao.kt              # Consultas SQL
│   ├── InventoryDatabase.kt    # Base de datos
│   ├── ItemsRepository.kt      # Contrato del repositorio
│   ├── OfflineItemsRepository.kt
│   └── AppContainer.kt         # Inyección de dependencias manual
├── ui/
│   ├── home/                   # Lista de inventario
│   ├── item/                   # Alta, detalle y edición
│   ├── navigation/             # Grafo de navegación
│   └── AppViewModelProvider.kt # Fábrica de ViewModels
└── MainActivity.kt
```

## Idea clave para la exposición

Room es la **fuente única de verdad**. La UI no guarda listas en memoria: observa el `Flow` del DAO
y se redibuja sola cuando la base de datos cambia.
