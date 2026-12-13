[🇩🇪 Deutsch](README.md) · [🇬🇧 English](README.en.md) · [🇳🇱 Nederlands](README.nl.md) · [🇫🇷 Français](README.fr.md) · 🇪🇸 Español

[![Suscribirse en YouTube](https://img.shields.io/badge/YouTube-Suscribirse-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Seguir-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Seguir-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Seguir-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Leer-3b6642)](https://meinesmartewelt.de)
[![Apoyar](https://img.shields.io/badge/Apoyar-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

# FRITZ!Box Eventos

Integración de Home Assistant que muestra el **registro de eventos** de la FRITZ!Box («Sistema → Eventos») como sensor y tarjeta de panel. Las entradas nuevas también pueden enviarse al Notification Center. Integración hermana de [FRITZ!Box Llamadas](https://github.com/Meine-smarte-Welt/fritzbox_anrufe).

<p>
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=Meine-smarte-Welt&amp;repository=fritzbox_ereignisse&amp;category=integration"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Abrir el repositorio en Home Assistant" height="32"></a>
</p>

![HACS](https://img.shields.io/badge/HACS-Custom-orange)

**Versión 1.1.1.** Estado de las pruebas: véase [Limitaciones conocidas](#limitaciones-conocidas). Los textos en neerlandés, francés y español están traducidos automáticamente; se agradecen las correcciones. El Notification Center es **experimental**, pero siempre activo y marcado con una insignia (véase [EXPERIMENTELL.md](EXPERIMENTELL.md), en alemán).

## Funciones

- Sensor con todas las entradas del registro, categorías como en la FRITZ!Box (telefonía, conexión a Internet, dispositivos USB, Wi-Fi, sistema)
- Tarjeta con pestañas, búsqueda, zoom, `read_only` y colores configurables
- Avisos al Notification Center (esquema 1), activables por tipo de aviso (experimental, pero activo)
- Indicación de versión con aviso de nuevas versiones en GitHub (comprobación cada 12 horas)
- Cinco idiomas: alemán, inglés, neerlandés, francés, español

## Requisitos

- Home Assistant 2025.8 o posterior
- En la FRITZ!Box: **Red doméstica → Red → Configuración de red → «Permitir acceso a aplicaciones»** activado
- Un usuario de la FRITZ!Box con el permiso **«Configuración de la FRITZ!Box»** (Sistema → Usuarios de FRITZ!Box)

## Instalación

**HACS:** añade el repositorio personalizado `https://github.com/Meine-smarte-Welt/fritzbox_ereignisse` (categoría Integración), descarga «FRITZ!Box Ereignisse» y reinicia Home Assistant.

**Manual:** copia `custom_components/fritzbox_ereignisse` a `<config>/custom_components/` y reinicia Home Assistant.

## Configuración

Ajustes → Dispositivos y servicios → Añadir integración → «FRITZ!Box Ereignisse». Introduce host, puerto (49000 por defecto), usuario y contraseña. En «Configurar» ajustas la profundidad del historial (número o días) y el Notification Center.

## La tarjeta

La tarjeta se entrega con la integración y se registra sola como recurso de Lovelace (en modo YAML añade tú mismo el recurso `/fritzbox_ereignisse_files/fritzbox-ereignisse-card.js` como `module`).

```yaml
type: custom:fritzbox-ereignisse-card
entity: sensor.fritzbox_ereignisse_ereignisse
title: FRITZ!Box Ereignisse
max_rows: 15
default_tab: alle   # alle | telefonie | internet | usb | wlan | system | settings
show_search: true
read_only: false
zoom: 100
```

Pestañas: Todos, las cinco categorías y, al final, la rueda dentada (ajustes). Cada categoría se puede activar o desactivar en el editor gráfico con `show_<categoría>`; al menos una permanece visible. Una «↑» en la rueda dentada indica una versión nueva.

## Colores

En la sección «Farben» del editor (selector de color + campo de texto, «restablecer todos los colores»). Se permiten hex, `rgb()`, `hsl()`, `var(--…)` y nombres de color; lo demás se descarta.

| Clave | Efecto |
|---|---|
| `color_tab_active` | pestaña activa |
| `color_row_icon` | todos los iconos de fila (sustituye los colores por categoría) |
| `color_success` / `color_warning` / `color_error` / `color_info` | estado (actualizado / actualización o advertencia / error / aviso) |
| `color_icon_alle`, `_telefonie`, `_internet`, `_usb`, `_wlan`, `_system`, `_settings` | color de icono por categoría |

## Servicios

Esta integración no ofrece servicios propios.

## Eventos

`fritzbox_ereignisse_new_event` se dispara cuando aparece una entrada nueva en el registro (carga: `entry_id`, `id`, `code`, `group`, `group_label`, `date`, `date_display`, `message`). En la primera consulta tras el arranque no se dispara ningún evento a propósito. Ejemplo: [`examples/automation_new_event.yaml`](examples/automation_new_event.yaml). Novedad en 1.1.0: `id` es ahora siempre único; el número original de la FRITZ!Box está en `code` (si existe).

## Sensores

`sensor.fritzbox_ereignisse_ereignisse` (estado = número de entradas). Atributos: `events`, `groups`, `source` (`query`, `xml` o `text`), `app` (versión, estado de actualización) y `notification_center`. Los atributos grandes **no** se guardan en la base de datos (corrige la advertencia del recorder «state attributes exceed 16384 bytes»). `notification_center` solo aparece con `experimental: true` cuando las funciones experimentales están activadas.

## Notification Center

> **Experimental.** Esta función está siempre activa y marcada con la insignia «Experimentell» (marca verde: funciona, cruz roja: problema). Ya no hay interruptor general ni la opción de tarjeta `show_experimental`; los valores guardados se ignoran. Qué se envía se ajusta en Ajustes → Dispositivos y servicios → FRITZ!Box Ereignisse → Configurar (paso «Funciones experimentales») o en la tarjeta (engranaje → Notification Center); por defecto activado. Antes de desactivar, apaga los avisos en el Notification Center; los avisos abiertos no se cierran. Detalles: [EXPERIMENTELL.md](EXPERIMENTELL.md) (en alemán).

Si el Notification Center está instalado, la integración envía avisos según el esquema 1. Se ajusta en «Configurar» y en la tarjeta (rueda dentada → Notification Center, solo administradores).

| Tipo de aviso | Urgencia | Por defecto |
|---|---|---|
| Conexión con la FRITZ!Box perdida (se cierra en cuanto la consulta vuelve a funcionar) | advertencia | activado |
| Eventos: Sistema, Conexión a Internet, Dispositivos USB (un aviso por entrada nueva) | info | activado |
| Eventos: Telefonía, Wi-Fi | info | desactivado (muchas entradas) |

La urgencia de las entradas del registro es a propósito «info», porque el texto por sí solo no revela si una entrada es un problema. Sin Notification Center no ocurre nada; los avisos se envían en cuanto se instale.

## Indicación de versión y aviso de actualización

La versión aparece en tres sitios: tarjeta → rueda dentada → «Versión de la app», arriba en el editor de la tarjeta y en el diálogo «Configurar». Al arrancar y luego cada 12 horas la integración pregunta a `api.github.com` por la última versión. Una versión más nueva se resalta en naranja. Si GitHub no está accesible, aparece «Comprobación no posible»; todo lo demás sigue funcionando.

## Ajustes

- **Profundidad del historial:** número de eventos (20–500, 100 por defecto) o número de días (1–90, 30 por defecto)
- **Funciones experimentales:** Notification Center (interruptor general y una fila por tipo de aviso); siempre visibles, con insignia. La pestaña Ajustes de la tarjeta incluye además opinión, deseo, la lista de funciones experimentales y «Meine smarte Welt».

## Seguridad

Las acciones de escritura de la tarjeta (interruptores del Notification Center, «Comprobar ahora») usan una acción WebSocket que el backend solo permite a administradores. Todos los textos de la tarjeta se escapan y los valores de color pasan por una lista permitida. El diagnóstico no contiene credenciales ni textos de avisos. La FRITZ!Box usa un certificado autofirmado, por lo que no se verifica en la descarga HTTPS del registro (solo red local).

## Opinión y privacidad

- Las opiniones van a `https://feedback.meinesmartewelt.de/`. Solo se envía algo **después de tu clic** en «Enviar».
- La marca verde envía proyecto, versión, clave de la función y la versión de Home Assistant. La ventana muestra antes exactamente estos datos.
- La cruz roja, «Dar opinión» y «Proponer un deseo» abren la página en una ventana. **La ventana solo carga feedback.meinesmartewelt.de tras un clic.** Allí puedes añadir texto e imágenes.
- No se envían automáticamente nombres, ID de entidades, direcciones ni registros.
- Home Assistant recuerda en tus datos de usuario (`frontend/user_data`, clave `fritzbox_ereignisse_feedback`) si ya diste tu opinión sobre una función, solo para la versión actual.
- Tickets y ayuda: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).

## Limitaciones conocidas

- **No probado en una FRITZ!Box real.** Solo se usaron datos simulados (analizador XML, forma de la respuesta de query.lua, puente del Notification Center). Aún no hay comentarios de instalaciones reales de esta versión. Indica si el problema n.º 1 está resuelto en tu caja (versión de FRITZ!OS, atributo `source` y registro de depuración; solo contiene tipos y nombres de campos, no contenidos).
- La interacción con un Notification Center real no se ha verificado, por eso la función es experimental (siempre activa, con insignia).
- El problema n.º 2 («Custom element doesn't exist») no se pudo reproducir. La tarjeta ahora también se carga mediante un mecanismo alternativo y está protegida frente a una carga doble. Si no basta: añade a mano el recurso `/fritzbox_ereignisse_files/fritzbox-ereignisse-card.js` (tipo módulo JavaScript) y recarga con Ctrl+F5. El problema n.º 3 (404 al cargar la tarjeta) probablemente tenía la misma causa: 1.1.0 fue al principio solo una versión preliminar, así que HACS sigue ofreciendo 1.0.0. No está confirmado.
- Con varias FRITZ!Box, la rueda dentada actúa siempre sobre la primera entrada.
- La tarjeta se probó en un Chrome sin interfaz con datos de prueba, pero no en un Home Assistant real.

## Solución de problemas

- **Tarjeta no encontrada:** véase arriba (añadir el recurso a mano, Ctrl+F5).
- **Sin entradas:** activa el registro de depuración para `custom_components.fritzbox_ereignisse` y revisa el atributo `source`.
- **Falta la función nueva tras actualizar:** reinicia Home Assistant y vacía la caché del navegador.

## Integridad de archivos

Cada archivo `.py`, `.js` y `.yaml` lleva en su primera línea un SHA-256 del archivo desde la línea 2 (`tail -n +2 archivo.py | sha256sum`). Para los archivos JSON (sin comentarios) esta tabla cubre el archivo completo:

<!--HASHES-->
| Datei | SHA-256 |
|---|---|
| `custom_components/fritzbox_ereignisse/icons.json` | `67da9e1131e789f9c2ad831d81f8a524564790995018e9f99ec7b786ce2248ec` |
| `custom_components/fritzbox_ereignisse/manifest.json` | `bd8f4685113f825d7f0a90d8eda3a5e1f7606aeb3d57af367ae7f46bd9b0847d` |
| `custom_components/fritzbox_ereignisse/strings.json` | `8ba114c8521375312e86d8f04497c288b303ee441bb1031ab32093856c737602` |
| `custom_components/fritzbox_ereignisse/translations/de.json` | `8ba114c8521375312e86d8f04497c288b303ee441bb1031ab32093856c737602` |
| `custom_components/fritzbox_ereignisse/translations/en.json` | `2bad26c43155e0ea5f7e41801891efaf46cfc7cacc9b5c621557aee55040d293` |
| `custom_components/fritzbox_ereignisse/translations/es.json` | `fea129eb98384924ef83a722b3c064e6dad7095b618ff38bac5fbc53f3ae37f3` |
| `custom_components/fritzbox_ereignisse/translations/fr.json` | `bbfe759afc4f6fa56cf8e0522282893d27aa5002b17ca96ea30f9d83a912ff89` |
| `custom_components/fritzbox_ereignisse/translations/nl.json` | `c0bf0aaf20116bb0d7986a1c16cc04d15b41e7e667de6605def6aea4681830eb` |
| `hacs.json` | `2fd69f483cbef3d0ddf94ed48b9e44b61002e02f266481c400c61bd8b1752890` |
<!--/HASHES-->

## Historial de versiones

Véase [docs/VERSIONSHISTORIE.md](docs/VERSIONSHISTORIE.md) (alemán) y las [releases](https://github.com/Meine-smarte-Welt/fritzbox_ereignisse/releases).

## Licencia

MIT, véase [LICENSE](LICENSE).
