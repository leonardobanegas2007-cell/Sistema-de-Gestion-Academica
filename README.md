# Sistema Integral de Gestión Académica — Universidad Valle de Cedros (UVC)

Proyecto práctico de **Programación Multiplataforma** desarrollado con **Flutter, Dart y Cloud Firestore**.

---

## 1. Nombre del proyecto

**Sistema Integral de Gestión Académica (SGA-UVC)**

## 2. Integrantes

| N.º | Nombre completo |
|---|---|
| 1 | Cindy Vanessa Rivas Silva |
| 2 | Leonardo José Banegas Hernandez |
| 3 | Jose David Carbajal Casco |
| 4 | Fernando José Blandón Gonzales |

## 3. Descripción general de la institución y del sistema

**Universidad Valle de Cedros (UVC)** es una institución de educación superior **ficticia**, creada para este proyecto. Su lema es *"Conocimiento que transforma"*. Su identidad visual usa el azul marino y el dorado, con un logotipo de un árbol que crece de un libro abierto. Ofrece carreras como Ingeniería en Sistemas, Administración de Empresas, Derecho y Psicología.

El sistema es una aplicación para administrar los procesos académicos de la universidad: registrar estudiantes, administrar la oferta académica (carreras, asignaturas y secciones), matricular estudiantes controlando los cupos, registrar calificaciones parciales y consultar el rendimiento académico.

Los módulos están integrados: una operación en una sección actualiza las demás colecciones relacionadas. Por ejemplo, al matricular a un estudiante se crea la matrícula, se crea su registro de calificaciones y se descuenta un cupo de la sección, todo en una transacción.

> Todos los datos del proyecto son **ficticios**. No se usan estudiantes ni calificaciones reales.

## 4. Plataforma seleccionada

**Web** (ejecutada en Google Chrome). El proyecto Firebase `sga-uvc` está configurado con FlutterFire para web, Android, Windows, iOS y macOS, y el repositorio incluye las carpetas de cada plataforma, porque el código solo usa Flutter, `firebase_core` y `cloud_firestore`. La interfaz es adaptable: en pantalla ancha muestra un menú lateral fijo y en pantalla angosta un menú desplegable.

## 5. Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **Flutter** (Material 3) | Interfaz multiplataforma |
| **Dart** | Lenguaje de programación |
| **Firebase Cloud Firestore** | Base de datos NoSQL en tiempo real |
| `firebase_core`, `cloud_firestore` | Conexión con Firebase |
| **FlutterFire CLI** | Configuración de Firebase (`firebase_options.dart`) |
| **Reglas de seguridad de Firestore** | Control de acceso y validación de datos |
| **Git y GitHub** | Control de versiones y trabajo en equipo |
| **Visual Studio Code** | Entorno de desarrollo |

## 6. Descripción de los módulos implementados

| Módulo / Pantalla | Descripción |
|---|---|
| **Dashboard académico** | 10 indicadores dinámicos con selector de período académico, actualizados en tiempo real |
| **Carreras** | CRUD, búsqueda por nombre o código, activar o desactivar, conteo de estudiantes y asignaturas. Solo se elimina una carrera sin relaciones |
| **Estudiantes** | CRUD, búsqueda, filtros por carrera y estado, selector dinámico de carrera. No permite cambiar la carrera si ya hay historial |
| **Formulario de estudiantes** | Registro y edición con validaciones (correo, número de cuenta único, etc.) |
| **Perfil académico** | Datos del estudiante, asignaturas en curso, aprobadas, reprobadas, retiradas e índice académico |
| **Asignaturas** | CRUD, filtros por carrera, nivel y estado, consulta de secciones. Créditos y carrera se bloquean si hay matrículas históricas |
| **Secciones** | Horarios, docente, aula, cupos, abrir y cerrar matrícula, finalizar sección, detalle con estudiantes matriculados |
| **Proceso de matrícula** | Selección de estudiante y período, varias asignaturas a la vez, validación de cupos, duplicados y conflictos de horario |
| **Gestión de matrículas** | Consulta de matrículas activas e históricas, filtros, retiro con confirmación y motivo |
| **Registro de calificaciones** | Ingreso de los tres parciales por sección, cálculo automático de nota final y resultado, estadísticas de la sección |
| **Historial académico** | Notas por período, resultados, créditos aprobados e índice académico |
| **Reportes académicos** | Seis reportes (estudiantes por carrera, matrículas por período, ocupación, rendimiento por asignatura, índice académico e historial individual) |
| **Herramientas** | Carga de datos de prueba y conteo de documentos de cada colección |

## 7. Estructura de las seis colecciones

### `carreras`
| Campo | Tipo | Descripción |
|---|---|---|
| codigo | String | Código único |
| nombre | String | Nombre de la carrera |
| descripcion | String | Descripción general |
| duracionAnios | Number | Duración en años |
| activo | Boolean | Disponibilidad |

### `estudiantes`
| Campo | Tipo | Descripción |
|---|---|---|
| numeroCuenta | String | Número de cuenta único |
| nombres, apellidos | String | Datos personales |
| correo, telefono | String | Contacto |
| carreraId | String | Referencia a `carreras` |
| fechaIngreso | Timestamp | Fecha de ingreso |
| activo | Boolean | Estado académico |
| horarioPeriodos | Map | *Resumen*: horarios matriculados por período (se actualiza en la transacción) |
| asignaturasAprobadas | Array | *Resumen*: asignaturas aprobadas definitivamente |

### `asignaturas`
| Campo | Tipo | Descripción |
|---|---|---|
| codigo | String | Código único |
| nombre, descripcion | String | Datos de la asignatura |
| creditos | Integer | Créditos académicos |
| carreraId | String | Referencia a `carreras` |
| nivel | Integer | Nivel del plan de estudios |
| activo | Boolean | Estado |

### `secciones`
| Campo | Tipo | Descripción |
|---|---|---|
| codigo | String | Código único |
| asignaturaId | String | Referencia a `asignaturas` |
| docente | String | Docente asignado |
| periodo | String | Por ejemplo `III-2026` |
| dias | Array de String | Días de clase |
| horaInicio, horaFin | String | Formato `HH:mm` |
| aula | String | Aula o laboratorio |
| cupoMaximo | Integer | De 1 a 50 |
| cupoDisponible | Integer | Entre 0 y el máximo |
| estado | String | `abierta`, `cerrada` o `finalizada` |

### `matriculas`
El id del documento es determinista: `{estudianteId}_{asignaturaId}_{periodo}`.

| Campo | Tipo | Descripción |
|---|---|---|
| estudianteId | String | Referencia a `estudiantes` |
| seccionId | String | Referencia a `secciones` |
| asignaturaId | String | Referencia a `asignaturas` |
| periodo | String | Período académico |
| fechaMatricula | Timestamp | Fecha y hora del registro |
| fechaRetiro | Timestamp / null | Fecha de retiro |
| estado | String | `matriculada`, `retirada` o `finalizada` |
| observaciones | String | Información adicional o motivo de retiro |

### `calificaciones`
El id del documento es el mismo id de la matrícula (relación uno a uno).

| Campo | Tipo | Descripción |
|---|---|---|
| matriculaId | String | Referencia a `matriculas` |
| estudianteId, seccionId | String | Referencias de apoyo |
| parcial1 | Number / null | De 0 a 30 |
| parcial2 | Number / null | De 0 a 30 |
| parcial3 | Number / null | De 0 a 40 |
| notaFinal | Number / null | Suma de los tres parciales, cuando están completos |
| resultado | String | `pendiente`, `aprobado` o `reprobado` |
| fechaActualizacion | Timestamp | Última modificación |
| observaciones | String | Observaciones |

`null` significa parcial pendiente; un `0` es una nota registrada.

## 8. Diagrama de relaciones entre colecciones

```mermaid
erDiagram
    CARRERAS ||--o{ ESTUDIANTES : "carreraId"
    CARRERAS ||--o{ ASIGNATURAS : "carreraId"
    ASIGNATURAS ||--o{ SECCIONES : "asignaturaId"
    ESTUDIANTES ||--o{ MATRICULAS : "estudianteId"
    SECCIONES ||--o{ MATRICULAS : "seccionId"
    MATRICULAS ||--|| CALIFICACIONES : "matriculaId"
```

| Relación | Tipo | Campo de referencia |
|---|---|---|
| Carreras – Estudiantes | Uno a muchos | `carreraId` |
| Carreras – Asignaturas | Uno a muchos | `carreraId` |
| Asignaturas – Secciones | Uno a muchos | `asignaturaId` |
| Estudiantes – Matrículas | Uno a muchos | `estudianteId` |
| Secciones – Matrículas | Uno a muchos | `seccionId` |
| Matrículas – Calificaciones | Uno a uno | `matriculaId` (mismo id del documento) |

Los formularios usan selectores dinámicos alimentados desde Firestore; nunca se escriben los identificadores a mano.

## 9. Proceso de matrícula académica

Se ejecuta con una transacción de Firestore (`runTransaction`) en `MatriculasService.matricular`. Todas las verificaciones se hacen **dentro** de la transacción:

1. Se lee al estudiante y se verifica que esté **activo**.
2. Se lee su carrera y se verifica que esté **activa**.
3. Por cada sección elegida se verifica que:
   - pertenezca al período seleccionado,
   - esté **abierta** y tenga **cupo disponible**,
   - su asignatura esté activa y **pertenezca a la carrera del estudiante**,
   - la asignatura **no haya sido aprobada** antes,
   - **no exista ya** una matrícula con el id `{estudiante}_{asignatura}_{período}` (impide duplicados y volver a matricular una asignatura retirada en el mismo período).
4. Se valida que **no haya conflictos de horario** con las matrículas existentes del período ni entre las secciones elegidas en la misma operación. Dos horarios consecutivos (10:00–11:00 y 11:00–12:00) no son conflicto.
5. Si todo es válido, se escribe en conjunto:
   - el documento en `matriculas`,
   - el documento inicial en `calificaciones` con los tres parciales pendientes,
   - el descuento de 1 en `cupoDisponible` de la sección,
   - la actualización del resumen de horarios del estudiante.

Si algo falla, **no se guarda nada**: no puede existir una matrícula sin su cupo descontado ni sin su registro de calificaciones.

**Retiro:** otra transacción (`retirar`) verifica que la matrícula esté activa, que la sección no esté finalizada y que no haya notas parciales. Pide confirmación y motivo, marca la matrícula como `retirada` con su fecha, y devuelve el cupo a la sección. El historial se conserva.

## 10. Proceso de registro de calificaciones

Se ejecuta en `CalificacionesService.registrar` mediante una transacción:

1. El usuario selecciona **período → asignatura → sección** y ve la lista de estudiantes matriculados, leída desde Firestore.
2. Escribe las notas de los parciales: **P1 (máx. 30)**, **P2 (máx. 30)** y **P3 (máx. 40)**. Un parcial vacío queda **pendiente**; un `0` es una nota registrada.
3. Se valida el rango (no negativos ni mayores al máximo).
4. Dentro de la transacción se comprueba que la **matrícula no esté retirada ni finalizada** y que la **sección no esté finalizada**.
5. La **nota final** y el **resultado** se calculan automáticamente; el usuario no puede escribirlos:
   - Nota final = Parcial 1 + Parcial 2 + Parcial 3 (solo con los tres parciales).
   - **Aprobado** si es ≥ 70, **reprobado** si es < 70 y **pendiente** si falta algún parcial.
6. Se guarda en `calificaciones`, cuyo id es el de la matrícula, por lo que nunca hay duplicados.

La pantalla muestra además el promedio de la sección y el porcentaje de aprobación. Los resultados de secciones sin finalizar se identifican como **provisionales**.

**Finalización de sección:** solo una sección *cerrada* con los tres parciales de todos los matriculados puede finalizarse. Una transacción pasa las matrículas a `finalizada`, la sección a `finalizada` y bloquea las modificaciones de notas.

**Ejemplo:** 25 + 28 + 35 = **88** → Aprobado.

## 11. Cálculo del índice académico

```
Índice académico = Σ (nota final × créditos) / Σ créditos cursados y finalizados
```

- Se incluyen las matrículas **finalizadas**, aprobadas y reprobadas.
- **No** se incluyen las asignaturas retiradas ni las pendientes o en curso.
- Si una asignatura se cursó más de una vez, **cada intento finalizado cuenta** en el índice, pero sus créditos aprobados no se cuentan más de una vez.
- Se muestra con **dos decimales**. Sin datos suficientes se muestra 0.00.

**Ejemplo:**

| Asignatura | Nota final | Créditos | Nota × Créditos |
|---|---|---|---|
| Programación I | 90 | 4 | 360 |
| Matemáticas | 80 | 3 | 240 |
| Bases de Datos | 85 | 4 | 340 |
| Inglés | 65 | 2 | 130 |
| **Total** | | **13** | **1070** |

Índice académico = 1070 / 13 = **82.31 %**

## 12. Instrucciones para configurar y ejecutar el proyecto

### Requisitos
- Flutter SDK 3.24 o superior
- Visual Studio Code con las extensiones Flutter y Dart
- Node.js y Firebase CLI: `npm install -g firebase-tools`
- FlutterFire CLI: `dart pub global activate flutterfire_cli`
- Google Chrome

### Pasos

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/leonardobanegas2007-cell/Sistema-de-Gesti-n-Acad-mica.git
   cd Sistema-de-Gesti-n-Acad-mica
   ```
2. **Descargar dependencias**
   ```bash
   flutter pub get
   ```
3. **Firebase.** El repositorio ya incluye la configuración del proyecto Firebase `sga-uvc` (`lib/firebase_options.dart`, `firebase.json` y `android/app/google-services.json`), por lo que se puede ejecutar directamente. Para usar **su propio** proyecto de Firebase:
   1. Crear el proyecto en https://console.firebase.google.com (*Agregar proyecto*).
   2. Crear Firestore: *Compilación → Firestore Database → Crear base de datos* (modo producción).
   3. Reconectar la app:
      ```bash
      firebase login
      flutterfire configure
      ```
      Seleccione su proyecto y las plataformas. Esto reemplaza `lib/firebase_options.dart`.
4. **Publicar las reglas de seguridad:** copiar el contenido de `firestore.rules` en la pestaña *Reglas* de Firestore y pulsar **Publicar** (o `firebase deploy --only firestore:rules`). Las reglas dan acceso temporal con fecha de vencimiento (función `vigente()`, hasta el 31/01/2027);
5. **Ejecutar**
   ```bash
   flutter run -d chrome
   ```
6. **Cargar los datos de prueba:** en la aplicación, menú **Herramientas → Cargar datos de prueba**. Las colecciones se crean automáticamente al guardar el primer documento.
7. **Pruebas unitarias** (cálculos, horarios y validaciones)
   ```bash
   flutter test
   ```

### Estructura del código

```
lib/
├── main.dart
├── firebase_options.dart
├── models/      carrera, estudiante, asignatura, seccion, matricula, calificacion, ...
├── services/    toda la lógica de Firestore (CRUD, transacciones, reportes)
├── screens/     pantallas de la aplicación
├── widgets/     componentes reutilizables
└── utils/       validaciones, cálculos académicos, horarios, formatos
```


