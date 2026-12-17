<div align="center">

# 📱 SGR · Sistema de Recursos

**App Android para reservar espacios y equipo, con flujo de aprobación, devoluciones y auditoría.**

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android_8.0+-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Material Design](https://img.shields.io/badge/Material_Design-757575?style=for-the-badge&logo=materialdesign&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983?style=for-the-badge&logo=square&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle_KTS-02303A?style=for-the-badge&logo=gradle&logoColor=white)

</div>

---

## ✨ ¿Qué hace?

SGR es el cliente móvil de un sistema de gestión de recursos institucionales. Las personas usuarias **solicitan espacios o equipo**, y el área administradora **aprueba, rechaza y da seguimiento** a cada solicitud hasta su devolución. Todo queda registrado en una bitácora de auditoría.

La app tiene **dos experiencias según el rol** con el que inicias sesión:

| 👤 Usuario | 🛠️ Administrador |
|---|---|
| Pantalla de inicio con bienvenida personalizada | Dashboard con estadísticas generales |
| Nueva solicitud de espacio o equipo | CRUD de **usuarios** (activar / desactivar) |
| Mis solicitudes: ver detalle, editar y cancelar | CRUD de **espacios** con filtros, paginación e historial de uso |
| Aviso cuando el recurso no está disponible | CRUD de **equipo** con historial de uso |
| Perfil y cambio de contraseña | **Reservaciones**: aprobar, rechazar y registrar devolución |
| | **Auditoría** de movimientos y perfil propio |

### 🔄 Ciclo de vida de una reservación

```mermaid
stateDiagram-v2
    [*] --> PENDIENTE: El usuario envía la solicitud
    PENDIENTE --> APROBADA: Admin aprueba
    PENDIENTE --> RECHAZADA: Admin rechaza (con comentario)
    PENDIENTE --> CANCELADA: El usuario cancela
    APROBADA --> DEVUELTA: Admin registra la devolución
    RECHAZADA --> [*]
    CANCELADA --> [*]
    DEVUELTA --> [*]
```

---

## 🧱 Arquitectura

```mermaid
flowchart LR
    subgraph App["📱 App Android (Kotlin)"]
        UI["ui/<br/>Login · Admin · Usuario<br/>(Activities + Fragments)"]
        NET["network/<br/>RetrofitClient · ApiService<br/>NetworkDiscovery"]
        SES["utils/<br/>SessionManager · DialogUtils"]
        UI --> NET
        UI --> SES
        NET --> SES
    end
    NET -- "HTTP + JWT (Bearer)" --> API["🌐 API REST<br/>Spring Boot · :8080"]
```

- **Autenticación con JWT:** el token se guarda en `SessionManager` y un interceptor de OkHttp lo agrega como `Authorization: Bearer …` en cada petición.
- **Descubrimiento automático del backend:** `NetworkDiscovery` escanea la red local buscando el servidor en el puerto `8080`, guarda el host encontrado y, si no lo localiza, usa `10.0.2.2` (emulador de Android).
- **Navegación por rol:** al iniciar sesión, `ADMIN` entra a `AdminActivity` y el resto de roles a `UserActivity`, ambas con *navigation drawer* y fragmentos.

---

## 🗂️ Estructura del proyecto

```text
app/src/main/java/com/sgr/app/
├── model/        Modelos y peticiones (User, Space, Equipment, Reservation…)
├── network/      ApiService (Retrofit), RetrofitClient, NetworkDiscovery
├── ui/
│   ├── auth/     LoginActivity
│   ├── admin/    Dashboard, Usuarios, Espacios, Equipo, Reservaciones, Auditoría, Perfil
│   └── user/     Inicio, Nueva solicitud, Mis solicitudes, Detalle, Perfil
└── utils/        SessionManager, DialogUtils
```

---

## 🛠️ Stack

| Área | Tecnología |
|---|---|
| Lenguaje | Kotlin (JVM 17) |
| SDK | `minSdk 26` · `targetSdk 34` · `compileSdk 34` |
| UI | Material Components, ConstraintLayout, ViewBinding, Navigation |
| Red | Retrofit + Gson, OkHttp (con logging interceptor) |
| Asincronía | Kotlin Coroutines, Lifecycle (ViewModel, LiveData) |
| Build | Gradle con Kotlin DSL y *version catalog* |

---

## 🚀 Cómo ejecutarlo

**Requisitos**

- Android Studio con JDK 17
- Un emulador o dispositivo con Android 8.0 (API 26) o superior
- El **backend del SGR** (API REST de Spring Boot) corriendo en el puerto `8080`, en la misma red que el dispositivo

**Pasos**

```bash
git clone https://github.com/LeonardoDiazz/SGR-Android.git
```

1. Abre la carpeta en Android Studio y espera a que termine la sincronización de Gradle.
2. Inicia el backend en el puerto `8080`.
3. Ejecuta la app (▶️). Si usas el emulador, se conectará a `10.0.2.2:8080`; en un dispositivo físico, la app buscará el servidor en tu red local.
4. Inicia sesión con una cuenta existente en el backend.

> ℹ️ Este repositorio contiene **solo la app móvil**. El archivo `local.properties` no se incluye (Android Studio lo genera con la ruta de tu SDK).

---

## 🔌 Endpoints que consume la app

<details>
<summary><b>Ver los 35 endpoints de la API</b></summary>

| Módulo | Método y ruta |
|---|---|
| **Auth** | `POST /api/auth/login` · `POST /api/auth/forgot-password` *(declarado en el cliente; aún sin pantalla)* |
| **Dashboard** | `GET /api/dashboard/stats` |
| **Usuarios** | `GET /api/users` · `GET /api/users/{id}` · `POST /api/users` · `PUT /api/users/{id}` · `PATCH /api/users/{id}/toggle-status` |
| **Perfil** | `GET /api/users/profile/{userId}` · `PUT /api/users/profile/{userId}` · `PUT /api/users/profile/{userId}/change-password` |
| **Espacios** | `GET /api/spaces` · `GET /api/spaces/{id}` · `POST /api/spaces` · `PUT /api/spaces/{id}` · `PATCH /api/spaces/{id}/toggle-status` |
| **Equipo** | `GET /api/equipments` · `GET /api/equipments/{id}` · `GET /api/equipments/by-space/{spaceId}` · `POST /api/equipments` · `PUT /api/equipments/{id}` · `PATCH /api/equipments/{id}/toggle-status` |
| **Reservaciones (admin)** | `GET /api/reservations` · `GET /api/reservations/{id}` · `PATCH …/{id}/approve` · `PATCH …/{id}/reject` · `PATCH …/{id}/return` |
| **Historial** | `GET /api/reservations/by-space/{spaceId}` · `GET /api/reservations/by-equipment/{equipmentId}` |
| **Reservaciones (usuario)** | `GET /api/reservations/my` · `GET /api/reservations/my/{id}` · `POST /api/reservations` · `PUT /api/reservations/my/{id}` · `PATCH /api/reservations/my/{id}/cancel` |
| **Auditoría** | `GET /api/reservations/audit` |

</details>

---

## 🧠 Lo que practiqué en este proyecto

- Consumo de una API REST con **Retrofit**, autenticación **JWT** e interceptores de OkHttp.
- Interfaces con **Material Design**: *navigation drawer*, tarjetas, formularios y diálogos de confirmación.
- Manejo de **roles** (administrador / usuario) con flujos de pantalla distintos.
- Paginación en listas, validación de formularios y manejo de errores de red.
- Descubrimiento de servicios en red local con **corrutinas**.

---

## 👤 Autor

**Leonardo Díaz Espinosa** · Estudiante de Desarrollo de Software Multiplataforma, UTEZ
[GitHub](https://github.com/LeonardoDiazz)

> Proyecto integrador académico.
