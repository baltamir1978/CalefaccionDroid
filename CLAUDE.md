# CalefaccionDroid — contexto del repositorio

Versión para Android de **Calefacción Netatmo** (CalefaccionNetatmo, iOS), escrita **desde cero en
Kotlin + Jetpack Compose**. Lo común a las apps de Android (firma, `versionCode`, secretos,
distribución, código compartido) está en el `CLAUDE.md` de la carpeta de proyectos; aquí va lo
propio de esta.

## Estado (22-nov-2026)

**26-nov-2026: también por Google Play** (prueba interna, sólo Bruno), con la misma clave de
release y sin la protección automática de Play; ver el `CLAUDE.md` de `~/Proyectos`. Mismo código
y versión que antes: no cambió nada de la app.

**Probada en el móvil (24-nov-2026):** Bruno la da por buena («calefaccion ok»).

**0.2.3 (22-nov-2026): aspecto Material 3 Expressive, como GpsDroid.** Lo pidió Bruno («dale una vuelta al aspecto del resto de apps con este lenguaje de diseño; lo seleccionado debería estar en un verde clarito, no en el mismo gris»). El tema sale de `droid-common` (`ui/Expressive.kt`: `AppTheme` = `MaterialExpressiveTheme` + `MotionScheme.expressive()` + esquinas grandes, y `withBrandSelection`, que pone `secondaryContainer` —chips, indicador de la barra, botones segmentados— en un tono clarito del color de la app). material3 1.5.0-rc01 en todas. Lo seleccionado en naranja clarito. `MenuAnchorType` pasa a llamarse `ExposedDropdownMenuAnchorType` en material3 1.5 y `ExposedDropdownMenu` se importa aparte. APK en `~/Documentos/Calefaccion-0.2.3.apk`. **Sin probar en el móvil.**

**0.2.2 (13-nov-2026): la sesión ya no se pierde por un fallo pasajero de Netatmo.** Al renovar, cualquier error HTTP (un 500, un 503, un 429) hacía `logout()` y obligaba a volver a entrar, dejando de paso a Tiempo ES sin Netatmo. Ahora sólo `{"error":"invalid_grant"}` con 400 cierra la sesión (`isInvalidGrant` en `net/Netatmo.kt`, con pruebas); lo demás conserva el `refresh_token` y se reintenta en la siguiente petición. Una respuesta 200 sin tokens da error en vez de reventar. El `state` de OAuth se guarda en disco y **se exige a la vuelta del navegador**. El certificado de depuración sólo se acepta como firma de Tiempo en builds de depuración. La lógica de `synchomeschedule` sale a `syncZones` (función pura) con 5 pruebas: 15 pruebas en total. APK en `~/Documentos/Calefaccion-0.2.2.apk`.

**Común a las cinco apps (13-nov-2026):** dependencias al día (Gradle 9.9.1, AGP 9.5.1 con Kotlin integrado —ya no se aplica `kotlin.android`—, Kotlin 2.4.21, Compose BOM 2026.09, `compileSdk` 37, `targetSdk` 36); **código compartido en `../droid-common`** (aquí: `SecureFile` (en `data/Stores.kt` quedan `SecureStore` y lo demás) y las piezas de modo escritorio; `ui/Adaptive.kt` ya no existe), que hay que tener clonado al lado (`includeBuild` en `settings.gradle.kts`); **CI** en GitHub Actions (`.github/workflows/android.yml`: pruebas, lint y APK de depuración en cada push); `lintDebug` pasa sin errores y forma parte de la comprobación (`./gradlew testDebugUnitTest lintDebug`). `NonObservableLocale` va como aviso: al cambiar el idioma Android recrea la actividad. **Nada de esto está probado en el móvil.**

**0.2.1 (6-nov-2026): modo escritorio** — en ventana ancha (modo escritorio, tableta) el contenido se centra a 720 dp con el margen como `contentPadding` (la rueda del ratón desplaza también sobre él), y la actividad no se recrea al redimensionar (`configChanges`). Piezas en `ui/Adaptive.kt`; sin probar en modo escritorio de verdad. Las casas, en columnas (`LazyVerticalGrid` adaptable, 360 dp) y la pantalla de inicio de sesión desplazable si la ventana es baja (`CenteredScroll`). APK en `~/Documentos/Calefaccion-0.2.1.apk`.

**0.2: compila, pasan 7 pruebas; probada en el móvil el 24-nov-2026**. APK firmado en `~/Documentos/Calefaccion-0.2.apk`.

Hecho, traducido de la app de iOS:
- Inicio de sesión con una pestaña del navegador (Custom Tabs), sin AppAuth: el flujo de Netatmo
  es código de autorización sin PKCE, no hace falta más. **Usa la misma Redirect URI que la app de
  iOS** (`calefaccion-netatmo://oauth-callback`), así no hay que tocar dev.netatmo.com.
- Credenciales: en Ajustes dentro de la app (como en iOS) o en `local.properties`
  (`netatmo.clientId`, `netatmo.clientSecret`), nunca en el repo.
- Tokens y credenciales cifrados con una clave AES del Android Keystore (`data/Stores.kt`), sin
  Tink ni `EncryptedSharedPreferences`. Escritura atómica; la renovación va de una en una
  (`Mutex`) y guarda siempre el `refresh_token` nuevo.
- Inicio con una tarjeta por casa (actual, `+ / objetivo / −` con 0,9 s de espera antes de mandar,
  caldera, modo, ajuste manual con «Volver al horario», pilas bajas, horario activo); detalle con
  horarios (activar, crear con la semana tipo, duplicar, renombrar, borrar salvo el activo), vista
  semanal, editor de temperaturas, pilas y gráficas de uso dibujadas con Canvas (sin Vico: dos
  gráficas sencillas no lo justifican); ajustes (credenciales, cuenta, duración del ajuste
  manual, avisos, casas visibles). Textos en es/en/fr sacados del catálogo de iOS
  (`Tools/strings-desde-ios.py`). Colores de iOS: naranja del sistema y fondos agrupados.
- Avisos de pilas bajas y sin conexión con WorkManager **cada hora** (ver los webhooks abajo).
- «Tengo frío» (+1 °C sobre la actual, 2 h, al medio grado) desde el widget, los mosaicos y los
  accesos directos, sin abrir la app. Widgets: Estado (naranja cuando calienta) y Tengo frío.
  Mosaicos: dos de «Tengo frío» y dos de «Ausente» (casa 1 y 2 por orden alfabético), cada uno con
  el nombre de su casa. **Ninguno elige casa por sorteo**: el widget pregunta al ponerlo si hay
  varias; con una, va directo.
- Icono: el PNG de iOS tal cual (`Tools/icono-desde-ios.sh`, sirve para las otras apps).

- **Sesión compartida con Tiempo ES** (0.2, `net/SessionProvider.kt`): Netatmo cambia el
  `refresh_token` en cada renovación, así que la sesión es de Calefacción y Tiempo le pide un
  `access_token` por el proveedor `es.altamirano.calefaccion.netatmo` (`call("token", stale)`).
  Sólo contesta a `es.altamirano.tiempo` con su certificado (release o depuración de este equipo,
  SHA-256 en el código); Tiempo comprueba lo mismo de Calefacción. La sesión pide ahora también
  `read_station`: **con una sesión iniciada en la 0.1 hay que volver a entrar** para que Tiempo
  pueda leer la estación meteorológica.

Probada en el móvil el 24-nov-2026.

## La especificación es el original

`../CalefaccionNetatmo` (`github.com/baltamir1978/calefaccion-netatmo`): leer su `README.md`. Qué
hace, con la API Energy de Netatmo:

- **Varias casas en una pantalla**: temperatura actual, objetivo y caldera; control `+ / objetivo /
  −` como el termostato.
- Modos del hogar (programación, ausente, antihielo); **ajuste manual con duración** y vuelta al
  horario.
- **Avisos** de batería baja y de termostato sin conexión, con refresco periódico en segundo plano.
- Horario semanal (barra de 24 h por día), editor de temperaturas de un horario y gestión de
  horarios (crear, duplicar, renombrar, borrar; no deja borrar el activo).
- Batería de termostatos y válvulas, gráficas de consumo, ocultar casas, 3 idiomas (es, en, fr) y
  accesibilidad completa.
- **«Tengo frío»**: sube el objetivo 1 °C sobre la temperatura actual durante 2 horas, sin abrir la
  app (Siri, widget y Centro de Control).

**Regla del original que se mantiene:** con dos casas, ningún widget, control o atajo elige casa
por su cuenta; si no hay una configurada, pide que se elija. Con una sola casa, va directo.

## Cómo se hace en Android

| En iOS | Aquí |
|---|---|
| `AuthenticationServices` + `calefaccion-netatmo://oauth-callback` | **AppAuth** con Custom Tabs y un esquema propio (`calefacciondroid://oauth-callback`). Hay que añadirlo como Redirect URI en dev.netatmo.com, en la misma app de Netatmo o en otra |
| Llavero | DataStore cifrado con una clave del Android Keystore (Tink). `EncryptedSharedPreferences` está obsoleto |
| `BackgroundTasks` + `UserNotifications` | WorkManager periódico (mínimo 15 min) + notificaciones (`POST_NOTIFICATIONS`) |
| Widgets con App Intent («Tengo frío») | Glance con `actionRunCallback`: la acción corre sin abrir la app |
| Widgets de la pantalla de bloqueo | No hay en los móviles Android. Se queda fuera |
| **Controles del Centro de Control** | **Mosaicos de Ajustes rápidos** (`TileService`): «Tengo frío» y el interruptor de modo ausente, uno por casa |
| Siri («tengo frío en La Granja») | Accesos directos de la app; el asistente de Google no da para más |
| Swift Charts | Vico |
| String Catalogs | `strings.xml` por idioma |

## Límites de Netatmo (desde el 1-mar-2027)

Netatmo baja el límite de **500 a 100 llamadas por usuario y hora** (correo del 1-dic-2026; el
del 5-nov-2026 sólo lo anunciaba, con webhooks que el móvil no puede recibir). **El cupo es el de
esta app y lo comparte TiempoDroid**, que llama con la sesión que le da el proveedor de Calefacción.
Cuenta hecha el 1-dic-2026 (con 2-3 casas): ~5 por hora sin tocar nada (los avisos, una vez por
hora: `homesdata` + un `homestatus` por casa, y el widget de Tiempo) y ~55-70 en una hora de mucho
uso (abrir, 4; volver tras más de 2 min, 3; cada cambio, 4, porque +/− se agrupa en 0,9 s; más lo
de Tiempo). Cabe, y Bruno lo dio por cerrado. Si aparecen 429, lo primero es alargar los 2 min de
`refreshIfStale`; el último recurso, el Home Assistant de `plex` (otro cupo: entra con la aplicación
de Home Assistant Cloud) en lugar de un servidor propio.

## Trampas

- **Tiene que funcionar en GrapheneOS**, sin Google Play. Nada de esta app lo necesita: AppAuth
  abre el inicio de sesión en Vanadium por Custom Tabs, y los avisos van por WorkManager, no por
  FCM.
- **Netatmo cambia el `refresh_token` en cada renovación** y el viejo deja de valer. Guardar
  siempre el nuevo, de forma atómica, o la sesión se pierde. La app de iOS y esta tienen sesiones
  separadas, cada una con sus tokens.
- **La autenticación de Netatmo se compartirá con TiempoDroid** (la estación meteorológica): la que
  se haga antes se copia a la otra.
- El `client_id` y el `client_secret` en `local.properties`, nunca en el repositorio, que es público
  como el original.
