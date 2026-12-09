<div align="center">

# La Casa JoJo | Arma tu menú

**Aplicación móvil de gestión de menú y pedidos para un local de comida**

Examen Transversal (ET) · Desarrollo de Aplicaciones Móviles · DSY1105 · Duoc UC

[Descargar APK para emulador](apk/app-release.apk) · [Descargar APK para celular (EC2)](apk/app-release-ec2.apk) · [Guía técnica](GUIA_TECNICA.md)

</div>

---

## 1. Presentación del caso

La Casa JoJo ofrece un menú diario de platos de fondo, agregados y ensaladas. El proceso de comunicar el menú, recibir pedidos personalizados y mantener la disponibilidad de las preparaciones puede dificultar la coordinación entre el local y sus clientes.

**Desafío:** centralizar la gestión del menú y los pedidos en una aplicación móvil que permita al dueño actualizar la oferta, a los clientes armar su plato y a la administración gestionar las cuentas. La información debe mantenerse compartida entre los dispositivos conectados al mismo servidor.

| Ficha del proyecto | Información |
|---|---|
| Caso | La Casa JoJo — Arma tu menú |
| Institución | Duoc UC |
| Asignatura | Desarrollo de Aplicaciones Móviles (DSY1105) |
| Docente | Nancy Bernal |
| Entrega | Examen Transversal · diciembre de 2026 |

### Integrantes

- Matías Tiznado
- Gerard Foix
- Juan Pablo Asenjo

## 2. Solución propuesta

Desarrollamos una aplicación Android en Kotlin y Jetpack Compose, conectada a tres microservicios propios en Spring Boot. El cliente selecciona su plato, uno o dos agregados y una ensalada, revisa el carrito y confirma el pedido. El dueño administra el menú, las imágenes y la disponibilidad de los productos, además de revisar y actualizar los pedidos. El administrador gestiona las cuentas y su estado.

La aplicación utiliza formularios validados, navegación diferenciada por rol, recursos nativos de cámara y vibración, y una tarjeta meteorológica basada en Open-Meteo. El backend desplegado en AWS EC2 centraliza los datos y permite compartir los cambios entre dispositivos mediante consultas periódicas.

| Usuario | Funcionalidades principales |
|---|---|
| Administrador | Consultar usuarios, crear cuentas de dueño y activar o bloquear cuentas. |
| Dueño | Crear, editar y eliminar platos; gestionar disponibilidad, agregados y ensaladas; subir fotografías; revisar pedidos y cambiar estados. |
| Cliente | Registrarse, ingresar, consultar menú y clima, personalizar platos, administrar el carrito, confirmar pedidos y revisar comprobantes e historial. |

**Ejemplo de uso:** el dueño modifica un plato del menú o sube una fotografía. El cambio queda registrado en el servicio de menú. El cliente conectado al mismo backend puede consultar la información actualizada, seleccionar su plato y confirmar un pedido. El dueño recibe el pedido y puede actualizar su estado.

## 3. Capturas de pantalla

Las siguientes son evidencias reales del proyecto. El inicio de sesión procede de la prueba del APK release incluida en el repositorio. Las otras tres imágenes se obtuvieron de la grabación de demostración del **29 de octubre de 2026**; ilustran funcionalidades que se mantienen en la versión final, aunque algunos detalles de la interfaz evolucionaron posteriormente. No son nuevas capturas del APK de diciembre.

<div align="center">
<table>
  <tr>
    <td align="center" width="50%"><strong>Inicio de sesión (APK release)</strong><br><img src="docs/et/capturas/01_login_release.png" alt="Inicio de sesión de La Casa JoJo" width="210"></td>
    <td align="center" width="50%"><strong>Gestión del menú (dueño)</strong><br><img src="docs/et/capturas/02_menu_dueno.png" alt="Menú del dueño con platos, precios y disponibilidad" width="210"></td>
  </tr>
  <tr>
    <td align="center"><strong>Carrito (cliente)</strong><br><img src="docs/et/capturas/03_carrito.png" alt="Carrito con plato personalizado, cantidad y total" width="210"></td>
    <td align="center"><strong>Comprobante de pedido</strong><br><img src="docs/et/capturas/04_comprobante.png" alt="Comprobante interno con detalle, neto, IVA, total y estado" width="210"></td>
  </tr>
</table>
</div>

El comprobante de la aplicación es interno, no una boleta tributaria electrónica. La solución no contempla pagos en línea ni despacho.

## 4. Arquitectura de la solución

![Arquitectura de La Casa JoJo: Android MVVM, Retrofit, túnel SSH o conexión directa a EC2, microservicios Spring Boot, H2, Open-Meteo y DataStore](docs/et/diagramas/01_arquitectura.png)

La interfaz Compose utiliza ViewModels y StateFlow para gestionar el estado. El repositorio de la aplicación comunica la lógica con las API REST mediante Retrofit. DataStore conserva información local de apoyo; los datos compartidos se gestionan en el backend.

| Microservicio | Puerto | Responsabilidad | Persistencia |
|---|---:|---|---|
| `usuarios-service` | 8081 | Cuentas, login, roles y estado | H2 `usuariosdb` |
| `menu-service` | 8082 | Platos, extras, disponibilidad y fotos | H2 `menudb` y JPG en disco |
| `pedidos-service` | 8083 | Pedidos y sus estados | H2 `pedidosdb` |

Los tres servicios se desplegaron en Amazon EC2 con Amazon Linux 2023 y Java 17. `systemd` se configuró para iniciarlos automáticamente. El emulador puede conectarse mediante un túnel SSH y el APK para teléfono físico mediante el acceso directo configurado para la demostración. Open-Meteo se consume directamente mediante HTTPS.

## 5. Flujos de navegación

### Acceso y selección de rol

![Flujo de acceso: login, registro y pantallas por rol](docs/et/diagramas/02_acceso.png)

### Operaciones del cliente y del dueño

![Flujos de navegación de cliente, dueño y administrador](docs/et/diagramas/03_navegacion.png)

Las rutas reales se definen en [`Navigation.kt`](app/src/main/java/com/app/lacasajojo/navigation/Navigation.kt). Las pantallas protegidas verifican el rol de la sesión, y el cierre de sesión devuelve al inicio de sesión. Los diagramas agrupan las pestañas y acciones dentro de cada pantalla, no representan cada acción como una ruta independiente.

## 6. Tecnologías utilizadas

| Área | Tecnología |
|---|---|
| Aplicación móvil | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Arquitectura y estado | MVVM, ViewModel, StateFlow, Repository |
| Comunicación | Retrofit, API REST, JSON |
| Backend | Java 17, Spring Boot, Maven, JPA |
| Almacenamiento | H2, DataStore, archivos JPG |
| Nube | AWS EC2, EBS, SSH, systemd |
| API externa | Open-Meteo |
| Pruebas | JUnit, MockK, coroutines-test, JaCoCo |
| Colaboración | GitHub y [Trello](https://trello.com/b/KftOJt0C/la-casa-jojo-evaluacion-parcial-4) |

## 7. Pruebas y evidencia técnica

En la medición documentada durante el desarrollo se ejecutaron **111 pruebas unitarias**, todas aprobadas, sin fallos ni omitidas. El informe de cobertura de instrucciones del alcance lógico definido por el equipo registró **93,1 %** (5.862 de 6.296 instrucciones). Esta cobertura no corresponde a la totalidad de la aplicación ni sustituye las pruebas manuales de interfaz.

![Informe histórico de 111 pruebas unitarias aprobadas](docs/Test_Funcionando.png)

Para repetir las pruebas desde PowerShell, en la raíz del proyecto:

```powershell
.\gradlew.bat testDebugUnitTest
Start-Process ".\app\build\reports\tests\testDebugUnitTest\index.html"
```

El 24 y 25 de noviembre de 2026 el equipo comprobó el despliegue en EC2, el funcionamiento del emulador desde otro computador, el inicio automático de los microservicios y la conexión desde un celular físico. Estas son evidencias históricas; la disponibilidad actual depende de la instancia y del entorno de AWS Academy.

## 8. APK firmado e instalación

| Archivo disponible | Uso |
|---|---|
| [`apk/app-release.apk`](apk/app-release.apk) | APK release para emulador Android, conectado mediante el túnel SSH o a un backend local. |
| [`apk/app-release-ec2.apk`](apk/app-release-ec2.apk) | APK release para teléfono Android con acceso al backend EC2 mediante la dirección configurada durante la compilación. |

Ambos APK se generaron con la configuración de firma release del equipo. La comprobación registrada con `apksigner` muestra firma **v2 válida**. Los archivos comparten el mismo identificador de aplicación; no se instalan simultáneamente como aplicaciones distintas en un mismo dispositivo.

![Evidencia de verificación de la firma APK](docs/firma_apk.png)

### Cómo ejecutar la aplicación

- **Emulador:** iniciar el backend en EC2, abrir el túnel SSH autorizado y arrastrar `app-release.apk` al emulador; alternativamente, abrir el proyecto en Android Studio y ejecutar el módulo `app`.
- **Celular:** instalar `app-release-ec2.apk` y comprobar que la dirección y los puertos del servidor configurados al compilar siguen disponibles. No requiere el BAT ni Android Studio en el teléfono.
- **Alternativa local:** con Java 17 y Maven instalados, ejecutar `backend/run-all.bat` en Windows y utilizar el emulador con `10.0.2.2`. Las bases de datos locales son independientes de EC2.

Consultar la [guía técnica completa](GUIA_TECNICA.md) para los requisitos, comandos, configuración de EC2, reenvío SSH, endpoints, pruebas y procedimiento de firma. El servidor académico debe estar disponible para las funciones remotas. No se publican llaves privadas ni contraseñas; la modalidad de acceso directo utiliza HTTP sin cifrar y se limita a datos ficticios y redes de demostración autorizadas.

## 9. Estructura del repositorio

```text
LaCasaJoJoSpa-App/
├── app/                  # Aplicación Android y pruebas unitarias
├── backend/              # Tres microservicios Spring Boot
├── apk/                  # APK release firmados
├── docs/                 # Evidencias y diagramas del ET
│   └── et/               # Capturas y diagramas de presentación
├── scripts/              # Herramientas de verificación y cobertura
├── GUIA_TECNICA.md       # Documentación técnica del proyecto
└── README.md             # Presentación del Examen Transversal
```

El repositorio conserva el historial de desarrollo y los aportes de los integrantes. La evidencia de planificación se encuentra en el [tablero Trello](https://trello.com/b/KftOJt0C/la-casa-jojo-evaluacion-parcial-4) y en [`docs/trello_image.jpeg`](docs/trello_image.jpeg).

---

**La Casa JoJo — Arma tu menú** · Proyecto académico Duoc UC · Examen Transversal de Desarrollo Móvil.
