# DAGS2D — Proyectos de desarrollo de videojuegos

Repositorio académico que reúne ejercicios y prototipos desarrollados para las asignaturas DAG470, DAG471 y DAG472, utilizando Unity y C#.

> **Estado:** colección de prácticas y prototipos educativos. No se presenta como un producto terminado ni como un paquete listo para producción.

## Contenido

| Área | Ejemplos |
|---|---|
| DAG470 | Movimiento 2D, ciclo de vida y prototipo tipo Frogger |
| DAG471 | Control de personaje y animaciones |
| DAG472 | Mecánicas de plataformas: salto, dash, wall slide y wall jump |

Los scripts se encuentran principalmente en `Assets/`. El repositorio también contiene escenas, prefabs, configuración del proyecto y recursos de Unity.

## Requisitos

- Unity Editor compatible con la versión del proyecto.
- Git, para clonar el repositorio.
- Visual Studio, Visual Studio Code u otro editor compatible con C#.

La versión exacta de Unity debe verificarse en `ProjectSettings/ProjectVersion.txt`.

## Cómo abrir el proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/DiegoFdez017/DAGS2D.git
   ```
2. Abre Unity Hub.
3. Selecciona **Add project from disk** y elige la carpeta clonada.
4. Usa la versión de Unity indicada en `ProjectSettings/ProjectVersion.txt`.
5. Abre una escena dentro de `Assets/DAG470/Scenes/` o la escena correspondiente al ejercicio que quieras revisar.
6. Presiona **Play** para ejecutar el prototipo.

> Las escenas pueden requerir revisar referencias, componentes y configuración del Inspector antes de ejecutarse en otra máquina.

## Tecnologías y componentes

- Unity
- C#
- Rigidbody2D y física 2D
- Animator
- DOTween (incluido en el proyecto)
- TextMesh Pro

## Capturas y demostraciones

Las capturas, GIFs o videos demostrativos se agregarán aquí cuando estén preparados. Se recomienda mostrar cada prototipo con su escena y controles.

## Estructura general

```
Assets/
├── DAG470/
│   ├── Frogger/
│   │   ├── Prefabs/
│   │   ├── Scripts/
│   │   └── Sprites/
│   ├── Scenes/
│   └── Scripts/
├── DAG471/
│   └── Scripts/
└── DAG472/
    └── Scripts/
Packages/
ProjectSettings/
```

## Contribuciones

Por el momento, este repositorio es principalmente académico. Si deseas proponer una mejora, abre un Issue describiendo el problema, el ejercicio afectado y los pasos para reproducirlo. Consulta [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia y recursos de terceros

Este repositorio no declara actualmente una licencia de código abierto para el conjunto del proyecto. Antes de reutilizar o redistribuir código, escenas, sprites, fuentes o paquetes, verifica sus respectivas licencias y permisos. Algunos componentes pueden pertenecer a sus autores originales; consulta sus avisos incluidos en el repositorio.

## Autor

**Diego Fernández**  
GitHub: [@DiegoFdez017](https://github.com/DiegoFdez017)

---

# English

Academic repository of Unity/C# exercises and prototypes for DAG470, DAG471 and DAG472. It includes 2D movement, a Frogger-like prototype, character animation, and platformer mechanics such as dash, wall slide and wall jump.

This is a learning collection, not a production-ready product. See the Spanish sections above for setup, project structure, contribution guidance and third-party asset notes.
