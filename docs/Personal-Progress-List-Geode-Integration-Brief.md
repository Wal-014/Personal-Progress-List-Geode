# Personal Progress List — Propuesta de integración con Geometry Dash mediante Geode

**Documento de discusión técnica para el equipo**  
**Versión:** 0.2 · **Fecha:** 5 de diciembre de 2026  
**Estado:** propuesta preliminar; requiere investigación técnica y validación antes de convertirse en especificación de implementación.  
**Fuentes revisadas:** 5 de diciembre de 2026; verificar vigencia nuevamente al iniciar la implementación.

---

## 1. Resumen ejecutivo

La propuesta consiste en desarrollar un mod para Geometry Dash utilizando **Geode** con el objetivo de recopilar automáticamente estadísticas de juego y sincronizarlas con **Personal Progress List (PPL)**. La meta es reducir la cantidad de información que el usuario debe ingresar manualmente, sin quitarle el control sobre sus listas, perfiles y datos personales.

La idea es técnicamente viable en principio. Existen precedentes que demuestran que un mod de Geode puede registrar datos localmente y que otro mod puede enviar completaciones a un servicio web. Sin embargo, no debe asumirse que todas las estadísticas requeridas están disponibles mediante una API pública, estable o idéntica en todas las plataformas. La captura precisa de intentos, modos de juego, StartPos, runs y copias de niveles deberá comprobarse mediante una prueba de concepto.

**Recomendación inicial:** mantener la aplicación y el mod en repositorios separados; hacer que el mod recopile y almacene eventos localmente; y utilizar una API propia de PPL para autenticar la instalación, recibir datos y sincronizarlos con la cuenta y el perfil correctos.

La primera meta no debería ser automatizar todas las funciones de PPL. Primero debe demostrarse que el mod puede capturar estadísticas básicas de forma consistente y recuperarse de cierres inesperados o pérdida de conexión.

## 2. Objetivos y principios

### Objetivo principal

Crear una integración opcional que lea el progreso del jugador desde Geometry Dash y lo incorpore a Personal Progress List, conservando el carácter personal de los rankings y evitando alterar el juego.

### Principios de diseño

- **Solo lectura del juego:** recopilar información sin modificar la jugabilidad, los resultados, las estadísticas oficiales ni los datos enviados a las tablas de clasificación.
- **Control del usuario:** el jugador debe vincular su cuenta, decidir qué se sincroniza y poder desvincular el mod o revocar el acceso.
- **Datos recuperables:** guardar los eventos localmente antes de enviarlos; no depender de una conexión permanente.
- **No duplicar información:** cada evento debe poder identificarse y procesarse una sola vez, aunque se reenvíe.
- **No perder información de origen:** conservar el nivel exacto jugado, incluidos los IDs de copias, antes de decidir si sus estadísticas deben agregarse al nivel original.
- **Compatibilidad progresiva:** comenzar con un conjunto reducido de versiones y plataformas, y ampliar la compatibilidad después de probarla.
- **Datos manuales y automáticos coexistentes:** no reemplazar valoraciones subjetivas como Enjoyment ni alterar datos introducidos manualmente sin una regla explícita.

## 3. Viabilidad y precedentes existentes

### 3.1 Geode

Geode es un mod loader y SDK para Geometry Dash que administra mods y hooks, y proporciona una base de desarrollo para modificar o ampliar el comportamiento del juego. La documentación oficial incluye guías de desarrollo y referencia del SDK [1][2].

El desarrollo del mod requeriría familiarizarse con C++, el SDK de Geode, el sistema de hooks, CMake y las herramientas de compilación de Geode. Los nombres y puntos de hook concretos se deben elegir después de inspeccionar las clases y eventos disponibles para la versión objetivo del juego.

### 3.2 Death Tracker

[Death Tracker](https://github.com/abb2k/death-tracker) es un precedente especialmente relevante. Su documentación describe seguimiento automático de muertes, sesiones y tiempo de juego; agrupación de sesiones; copias de seguridad; importación y exportación; filtros de runs; y vinculación entre registros de niveles [3].

Esto reduce el riesgo de que la idea sea conceptualmente inviable. No obstante, **no significa que debamos copiar su código ni asumir que todas sus funciones se adapten a PPL**. Antes de reutilizar código sería necesario revisar la licencia, la arquitectura, el formato de datos y la semántica exacta de sus estadísticas. Puede servir como referencia técnica y como posible formato de importación inicial.

[GD Tracker](https://github.com/Izunalol/gd-tracker) es una aplicación complementaria que lee los archivos de Death Tracker y muestra niveles, intentos, tiempo, mejores porcentajes, sesiones y datos de runs. Su documentación también menciona la vinculación de copias y la posibilidad de combinar registros relacionados [4]. Esto demuestra que la relación entre copias y niveles originales merece una investigación específica y que hay precedentes para gestionar esa relación fuera del juego.

### 3.3 DashStats

[DashStats](https://dashstats.net/mod) demuestra otro aspecto importante: un mod de Geode puede enviar datos a un servicio web. Su flujo documentado verifica la cuenta de Geometry Dash en una página web y luego utiliza un código de vinculación dentro del mod. La página indica que el mod envía un token de autenticación y datos de completaciones, sin enviar contraseñas [5].

Este sistema es un precedente de diseño, no una API de autenticación universal proporcionada por Geode. **Geode ofrece infraestructura de modding; no debe tratarse como un proveedor universal de identidad de Geometry Dash o de cuentas PPL.** PPL necesitaría definir su propio proceso de vinculación y autorización.

## 4. Arquitectura propuesta

Se recomienda separar cuatro responsabilidades:

1. **Geometry Dash + mod Geode:** detecta eventos del juego, identifica el nivel cargado y recoge estadísticas.
2. **Almacenamiento local del mod:** conserva eventos pendientes, configuración y estado de sincronización.
3. **API de Personal Progress List:** autentica la instalación, valida los eventos, evita duplicados y los asocia a la cuenta/perfil autorizados.
4. **Aplicación Personal Progress List:** presenta las estadísticas, actualiza registros existentes y permite al usuario decidir cómo gestionar niveles nuevos.

### Flujo general

```text
Geometry Dash
    ↓ eventos de juego
Mod Geode
    ↓ guarda primero localmente
Cola local de eventos
    ↓ HTTPS / JSON / token revocable
API de Personal Progress List
    ↓ valida, deduplica y procesa
Base de datos
    ↓ consulta/sincronización
Aplicación Personal Progress List
```

El mod no debería conectarse directamente a la base de datos ni contener claves privadas del servidor. La API debe ser el único punto de entrada para sincronización.

### Responsabilidades del mod

- Detectar el nivel activo y conservar sus identificadores.
- Registrar el comienzo y final de intentos.
- Identificar el modo o contexto del intento: normal, práctica o StartPos.
- Capturar muertes, porcentaje alcanzado, duración y completaciones cuando sea posible.
- Detectar sesiones y cierres de nivel.
- Guardar eventos pendientes en almacenamiento persistente.
- Reintentar la sincronización sin crear duplicados.
- Exponer opciones de privacidad, sincronización y vinculación.

### Responsabilidades de la API

- Verificar códigos de vinculación y emitir tokens de acceso limitados.
- Asociar cada instalación con una cuenta y perfil PPL autorizados.
- Validar la estructura y los valores de los eventos.
- Rechazar o deduplicar eventos repetidos.
- Guardar datos de origen y derivar acumulados.
- Permitir consultar el estado de sincronización y revocar instalaciones.

### Responsabilidades de la aplicación

- Mostrar el estado de conexión del mod y la última sincronización.
- Permitir vincular, desvincular y revocar dispositivos.
- Permitir configurar qué tipos de datos se importan.
- Actualizar estadísticas de niveles ya existentes sin destruir datos manuales.
- Sugerir niveles jugados que todavía no estén registrados.
- Permitir que el usuario confirme la relación entre una copia y el nivel original.

## 5. Repositorios, herramientas y tecnologías

### Repositorios recomendados

| Repositorio | Responsabilidad |
|---|---|
| `Personal-Progress-List` | Aplicación web, perfiles, listas, Wishlists y estadísticas. |
| `Personal-Progress-List-Geode` | Código C++ del mod, configuración Geode y versiones compiladas. |
| Backend/API de PPL | Autenticación, recepción de eventos y sincronización. Puede vivir en el repositorio backend que el equipo ya utilice, si existe. |

La separación permite que el mod tenga su propio ciclo de compilación y publicación, sin mezclar dependencias C++/Geode con el frontend de la aplicación. Si el frontend está alojado como sitio estático, hará falta un backend real para recibir datos y proteger tokens; las credenciales privadas no deben colocarse en el código público del navegador ni del mod.

### Herramientas por investigar/instalar

- Geode SDK y documentación oficial [1][2].
- Geode CLI para crear, compilar y empaquetar el mod [6].
- C++ y CMake.
- Un entorno de desarrollo y depuración compatible con la plataforma seleccionada.
- Git/GitHub para versionado y pruebas.
- Un backend/API con almacenamiento persistente y autenticación segura.

La estructura exacta del repositorio puede evolucionar. Una organización inicial podría separar `hooks`, `tracking`, `sync` y `data`, evitando concentrar toda la lógica en un único archivo.

## 6. Estadísticas y reglas de contabilización

### 6.1 Datos que se desean recopilar

| Dato | Viabilidad preliminar | Observaciones |
|---|---|---|
| ID del nivel y tipo | Alta, por validar por modo | Guardar el ID exacto cargado, aunque sea una copia. |
| Intentos | Alta | Requiere distinguir inicio, muerte, reinicio, salida y completación. |
| Muertes por porcentaje | Alta | Debe verificarse la precisión y el momento de lectura del porcentaje. |
| Mejor porcentaje | Alta | Mantener el valor por categoría y el mejor global si aplica. |
| Tiempo jugado | Alta | Definir cómo tratar pausa, carga, salida y tiempo entre intentos. |
| Tiempo por sesión | Alta | Separar sesiones para análisis posterior. |
| Runs/progresos parciales | Media-alta | Depende de cómo se definan y detecten las runs que PPL desea guardar. |
| Completaciones | Alta | Confirmar el evento fiable de finalización y evitar duplicados. |
| StartPos | Media-alta | Hay que detectar correctamente el inicio desde una posición personalizada. |
| Saltos u otras métricas | Por investigar | No forman parte del primer alcance obligatorio. |

Las valoraciones subjetivas, como Enjoyment, Gameplay, Creativity, Song o Decoration, no deben inferirse del juego. Seguirán siendo datos introducidos por el usuario.

### 6.2 Separación de intentos y acumulados

Los intentos se deben poder consultar por categoría, manteniendo la distinción entre:

- **Normal:** intentos iniciados desde el comienzo normal del nivel.
- **Practice:** intentos realizados en modo práctica.
- **StartPos:** intentos iniciados desde una posición inicial personalizada.

La separación es necesaria para que el usuario pueda entender de dónde provienen sus estadísticas. Sin embargo, según el criterio inicial de PPL, **el total final de intentos y el tiempo total deben ser acumulados de las tres categorías**:

`Intentos totales = intentos normales + intentos de práctica + intentos StartPos`

`Tiempo total = tiempo normal + tiempo de práctica + tiempo StartPos`

La aplicación debería poder mostrar el acumulado y, cuando sea útil, su desglose. El modelo debe evitar contar una misma actividad dos veces si el juego representa un StartPos dentro de otro modo. Se necesita definir una regla de categorización única y no solapada antes de implementar los cálculos.

No se debe mezclar el desglose con el agregado: guardar solamente el total impediría reconstruir cómo se obtuvo; guardar solamente los subtotales sin una regla de suma consistente podría provocar diferencias entre pantallas.

### 6.3 Intentos, reinicios y sesiones

La prueba de concepto debe distinguir entre:

- Inicio real de un intento.
- Muerte del jugador.
- Reinicio manual.
- Pausa y reanudación.
- Salida del nivel.
- Completación del nivel.
- Cierre inesperado del juego.

Un reinicio no debe convertirse automáticamente en una muerte si el criterio de PPL no lo establece. Tampoco se debe perder la duración parcial de un intento por cerrar la pantalla antes de que termine una sesión.

## 7. Runs, Wishlists y niveles finalizados

Esta integración se considera una **fase posterior o de pronta implementación**, condicionada a que la captura básica del mod funcione correctamente. No debería bloquear la primera prueba de concepto.

### 7.1 Mientras el nivel está en progreso

Cuando un nivel se encuentre en una Wishlist y el usuario lo esté jugando, el sistema podría acumular runs o segmentos de progreso asociados a ese nivel. Hay dos posibles presentaciones en la aplicación:

- Mantener el nivel en su estado actual de Wishlist, por ejemplo, `En progreso`, con su recopilación de runs.
- Crear o reforzar una sección específica de niveles `En progreso`, desde la que sea sencillo consultar los niveles en los que el jugador está trabajando.

La estructura visual definitiva queda pendiente de discusión con el equipo.

### 7.2 Al completar el nivel

Cuando el mod detecte una completación válida, la recopilación de runs del nivel debería conservarse en el registro del nivel finalizado, de manera que no se pierda el historial de progreso que llevó a completarlo.

La aplicación deberá decidir cómo transferir o asociar los registros al nivel finalizado y evitar duplicarlos. La finalización no debe borrar el historial de la Wishlist; debe conservarse o migrarse de forma trazable.

### 7.3 Reglas que falta definir

- Qué intentos pueden generar runs guardadas: solo Normal, también Practice, StartPos o una combinación configurable.
- Qué constituye exactamente una run: segmento desde el inicio del intento hasta la muerte/salida, run manual confirmada o criterio diferente.
- Si una repetición del mismo intervalo incrementa un contador en lugar de crear otra entrada idéntica.
- Cómo se representan runs que se solapan.
- Cómo se distinguen visualmente las runs en la barra de progreso.
- Cómo se conserva la edición manual de runs y sus cantidades.

PPL ya tiene necesidades de interfaz identificadas para las runs: visualización compacta fuera de la card principal, segmentos seleccionables, resaltado de intervalos superpuestos, colores diferenciados y edición sencilla de la cantidad de repeticiones. La integración del mod debe respetar esas reglas de datos y no introducir un formato que las haga imposibles.

## 8. Copias de niveles y asociación con el original

Este es uno de los problemas técnicos que requiere más investigación. El mod debe registrar siempre el nivel exacto que el jugador está jugando, incluso cuando se trate de una copia. No es seguro agrupar datos únicamente porque dos niveles tengan el mismo nombre.

### Riesgo

Un jugador puede practicar una copia de un nivel original, una copia local de editor, una versión modificada o una re-subida. Si cada copia se trata como un nivel sin relación, las estadísticas del jugador podrían quedar fragmentadas. Si se fusionan automáticamente por nombre o similitud, podrían combinarse niveles que realmente son distintos.

### Estrategia recomendada

1. **Conservar la identidad de origen:** guardar siempre el ID o identificador local exacto del nivel cargado y la información disponible sobre su origen.
2. **Investigar metadatos:** comprobar si Geometry Dash expone un ID original, referencia de copia u otro dato fiable para cada tipo de copia. No asumir que ese dato existe en todos los casos.
3. **Mantener una relación de alias:** diseñar una tabla o entidad que permita asociar un ID de copia con un nivel canónico de PPL, sin borrar la identidad original.
4. **Confirmar cuando no haya certeza:** si no existe una referencia verificable, sugerir una posible coincidencia y pedir confirmación al usuario.
5. **Conservar estadísticas separadas:** registrar eventos por ID realmente jugado; permitir que PPL los agregue en una vista consolidada del nivel original, manteniendo accesible el desglose por copia.

### Resultado deseado

El usuario podrá jugar una copia para practicar y conseguir que sus estadísticas contribuyan al nivel correspondiente en PPL, sin perder la posibilidad de distinguir qué parte del progreso ocurrió en la copia y qué parte en el nivel original.

La política exacta de agregación debe ser configurable o, como mínimo, explícita: por ejemplo, `mantener separadas`, `agregar al original` o `preguntar antes de agregar`. Nunca se debe fusionar una copia con el original de forma irreversible.

## 9. Vinculación, autenticación y seguridad

### Flujo inicial recomendado

1. El usuario inicia sesión en Personal Progress List.
2. En Ajustes solicita vincular Geometry Dash/Geode.
3. PPL genera un código temporal de un solo uso.
4. El usuario introduce el código en la configuración del mod.
5. La API valida el código y emite un token limitado para esa instalación.
6. El mod envía estadísticas mediante HTTPS.
7. El usuario puede revocar la instalación desde PPL.

DashStats demuestra un flujo de vinculación por código y verificación de cuenta, pero el mecanismo concreto que utiliza es propio de ese servicio [5]. PPL debe investigar cómo verificar la identidad de Geometry Dash de forma segura y sostenible. No se deben solicitar ni almacenar contraseñas de Geometry Dash.

### Requisitos de seguridad

- Códigos temporales, de un solo uso y con caducidad.
- Tokens individuales por instalación, revocables y con alcance limitado.
- HTTPS para las comunicaciones.
- No incluir secretos del servidor en el mod ni en el frontend.
- Validar tamaños, tipos, rangos y frecuencia de los eventos recibidos.
- Usar identificadores únicos de eventos para impedir duplicados.
- Permitir desvincular y eliminar los datos sincronizados conforme a la política de PPL.
- Informar al usuario qué datos recopila y transmite el mod.

## 10. Formato de datos y sincronización

Se recomienda una estrategia basada en eventos, no depender exclusivamente de enviar contadores acumulados cada vez. Un evento conserva cuándo ocurrió algo y permite reconstruir los totales, detectar inconsistencias y reintentar el envío.

Ejemplo conceptual de evento (no es un contrato API definitivo):

```json
{
  "eventId": "unique-event-id",
  "installationId": "installation-id",
  "level": {
    "playedLevelId": "123456",
    "canonicalLevelId": null,
    "levelType": "classic"
  },
  "eventType": "attempt_finished",
  "attemptMode": "normal",
  "startedAt": "2026-12-05T10:00:00Z",
  "endedAt": "2026-12-05T10:00:18Z",
  "bestPercent": 47.32,
  "finishReason": "death"
}
```

Cada evento debe incluir como mínimo un identificador único, la identidad del nivel jugado, el contexto del intento, los tiempos relevantes y el resultado que corresponda. Los datos exactos dependerán de qué información pueda capturar Geode con fiabilidad.

### Sincronización robusta

- Guardar primero en el dispositivo.
- Marcar los eventos como pendientes.
- Enviar por lotes cuando haya conexión.
- Confirmar cuáles fueron aceptados por el servidor.
- Reintentar los no confirmados.
- Hacer que el servidor procese cada `eventId` una sola vez.
- Mantener una copia de seguridad local y una versión del esquema de datos.

Esto evita que la pérdida temporal de conexión o una respuesta de red interrumpida haga desaparecer estadísticas o las duplique.

## 11. Límites, riesgos y cumplimiento

### Compatibilidad técnica

- Los hooks pueden cambiar entre versiones del juego o del SDK.
- Puede haber diferencias entre Windows, Android y otras plataformas.
- Otros mods pueden interceptar las mismas funciones.
- El seguimiento de tiempo debe definir el tratamiento de pausas, carga y cierres.
- Las copias locales y online pueden exponer metadatos diferentes.

### Precisión y manipulación

El mod debe ser de lectura y análisis. Las directrices de las tablas de clasificación de Geometry Dash prohíben modificar la experiencia de juego, los números de completación y las estadísticas oficiales [7]. La recolección privada de datos para PPL debe diseñarse sin cambiar dichos valores ni alterar los resultados oficiales. Antes de distribuir el mod, el equipo debe volver a revisar las directrices vigentes y probar que la integración no modifica el comportamiento ni las cifras oficiales del juego.

### Privacidad

El usuario debe saber qué datos se envían y a qué cuenta se asocian. Deben existir opciones para desactivar sincronización, desvincular el dispositivo y gestionar la información almacenada. No se debe transmitir más información de la necesaria para el propósito de PPL.

## 12. Plan de trabajo por fases

### Fase 0 — Investigación y entorno

- Instalar Geode SDK y CLI.
- Crear un mod mínimo de prueba.
- Revisar la estructura y licencia de Death Tracker.
- Estudiar los hooks candidatos para los eventos requeridos.
- Definir plataformas iniciales de soporte.

**Criterio de salida:** el entorno compila y el mod puede ejecutarse sin alterar el juego.

### Fase 1 — Prueba de captura local

- Detectar el nivel y su tipo.
- Capturar inicio y final de intento.
- Diferenciar Normal, Practice y StartPos.
- Registrar muertes y porcentaje.
- Medir tiempo y sesiones.
- Persistir datos localmente y recuperarlos tras reinicios.

**Criterio de salida:** las estadísticas coinciden con una batería de pruebas manuales en casos normales, reinicios, pausas y cierres.

### Fase 2 — Modelo de datos e identidad de niveles

- Formalizar el esquema de eventos.
- Validar acumulados de intentos y tiempo.
- Investigar copias y metadatos de origen.
- Diseñar asociaciones de copias reversibles.
- Comparar datos del mod con exportaciones de herramientas existentes cuando sea posible.

**Criterio de salida:** no se pierden estadísticas ni se fusionan niveles incorrectamente en los escenarios de prueba conocidos.

### Fase 3 — API y vinculación

- Implementar el código temporal de vinculación.
- Emitir y revocar tokens.
- Crear endpoints de recepción y confirmación.
- Añadir deduplicación, validación y almacenamiento.
- Probar sincronización offline/online.

**Criterio de salida:** eventos pendientes se sincronizan de forma segura y sin duplicados.

### Fase 4 — Integración con PPL

- Mostrar el estado del mod en Ajustes.
- Actualizar estadísticas de niveles ya registrados.
- Sugerir niveles nuevos sin agregarlos automáticamente por defecto.
- Permitir al usuario confirmar asociaciones entre copias y originales.
- Conservar los datos manuales y las valoraciones personales.

**Criterio de salida:** el usuario puede controlar cómo los datos automáticos afectan su perfil.

### Fase 5 — Runs, Wishlists y finalizaciones

- Definir qué intentos generan segmentos de run.
- Registrar runs de niveles en progreso.
- Asociar la recopilación al nivel finalizado al detectar una completación válida.
- Conservar historial y contadores de repeticiones.
- Integrarse con la barra interactiva, colores e interfaz compacta de runs de PPL.

**Criterio de salida:** las runs automáticas se conservan y presentan correctamente sin duplicar ni perder los registros manuales.

### Fase 6 — Pruebas ampliadas y publicación

- Probar las versiones soportadas de Geometry Dash y Geode.
- Revisar compatibilidad con otros mods.
- Comprobar rendimiento y consumo de almacenamiento.
- Documentar permisos, datos enviados y solución de problemas.
- Publicar releases y evaluar distribución mediante el índice de Geode.

## 13. Decisiones pendientes para el equipo

1. ¿Qué plataforma será la primera soportada: Windows, Android u otra?
2. ¿Qué estadísticas son obligatorias para el MVP y cuáles pueden esperar?
3. ¿Cómo se clasifican intentos cuando Practice y StartPos se combinan? La recomendación es que cada intento pertenezca a una sola categoría para no duplicar acumulados.
4. ¿Qué tratamiento se da al tiempo durante pausa, carga, menú y reinicios?
5. ¿Cómo se verificará la cuenta de Geometry Dash sin almacenar contraseñas?
6. ¿Qué tipo de copias se deben detectar primero: copias online, copias locales del editor o ambas?
7. ¿La relación copia-original será sugerida, manual o automática cuando exista metadata verificable?
8. ¿La agregación de estadísticas de copias al original estará activada por defecto?
9. ¿Qué intentos y modos deben producir runs para las Wishlists?
10. ¿La sección de niveles en progreso será una sección independiente o seguirá siendo un estado dentro de Wishlists?
11. ¿Qué datos automáticos pueden actualizar campos existentes y cuáles deben requerir confirmación?
12. ¿Qué backend y base de datos utilizará PPL para autenticación y recepción de eventos?

## 14. Alcance recomendado del primer prototipo

Para evitar que el proyecto crezca demasiado antes de comprobar su viabilidad, el primer prototipo debería limitarse a:

- Un sistema Geode que compile y se cargue correctamente.
- Detección del nivel exacto que se está jugando.
- Registro local de inicio/final de intentos, modo, porcentaje y duración.
- Separación de Normal, Practice y StartPos.
- Cálculo validado de intentos totales y tiempo total como suma de las tres categorías.
- Persistencia local resistente a interrupciones.
- Exportación de un archivo de prueba para analizarlo, sin sincronización remota todavía.

La vinculación de cuentas, API, sincronización y transferencia de runs a Wishlists deben incorporarse después de validar la precisión del recolector.

## 15. Conclusión

La integración con Geode es una expansión viable y coherente con el propósito de Personal Progress List. Los precedentes existentes demuestran que es posible registrar estadísticas dentro del entorno de Geometry Dash y conectar mods con servicios externos. La principal dificultad no es enviar datos a una API, sino capturarlos con precisión, clasificarlos correctamente y preservar la identidad de los niveles, especialmente cuando se juega desde copias.

La decisión más importante es avanzar por etapas: **primero un recolector local preciso; después una API segura; finalmente la integración completa con listas, Wishlists, runs y niveles finalizados**. Esto permite evaluar el valor real de la expansión sin comprometer la integridad de los datos existentes de PPL.

---

## Fuentes y referencias

1. **Geode SDK — documentación oficial:** [docs.geode-sdk.org](https://docs.geode-sdk.org/).
2. **Geode SDK — organización y repositorios oficiales:** [github.com/geode-sdk](https://github.com/geode-sdk).
3. **Death Tracker — repositorio:** [github.com/abb2k/death-tracker](https://github.com/abb2k/death-tracker). Referencia para muertes, sesiones, tiempo, runs y vinculación de registros.
4. **GD Tracker — repositorio:** [github.com/Izunalol/gd-tracker](https://github.com/Izunalol/gd-tracker). Lector de datos de Death Tracker; documenta la vinculación de copias.
5. **DashStats — mod e instrucciones de vinculación:** [dashstats.net/mod](https://dashstats.net/mod). Ejemplo de integración Geode-servicio web mediante código de vinculación y token.
6. **Geode CLI:** [github.com/geode-sdk/cli](https://github.com/geode-sdk/cli). Herramienta para crear, compilar y empaquetar proyectos Geode.
7. **Geometry Dash — Leaderboard Guidelines:** [robtopgames.com/files/GDLeaderboards.pdf](https://www.robtopgames.com/files/GDLeaderboards.pdf). Directrices sobre no modificar la jugabilidad, los números de completación ni las estadísticas oficiales.