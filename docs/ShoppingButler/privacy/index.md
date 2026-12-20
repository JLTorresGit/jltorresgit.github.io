---
title: Shopping Butler — Privacy policy
layout: privacy
app: ShoppingButler
---

# Shopping Butler — Privacy policy

*Effective December 20, 2026* · [Español](#shopping-butler--política-de-privacidad)

Shopping Butler is an Android app that records your grocery tickets, keeps each product's price history and builds
your shopping list from what you usually buy. It was made by one developer and keeps your data on your phone. It has
no account, no ads and no analytics.

## What the app stores, and where

Everything you enter stays **on your phone**, in the app's private storage:

- your stores: name, chain, address, notes, favorites, and the location you mark while at the store,
- your products and categories: name, brand, size, category, barcodes, other names and photos,
- your tickets: date, store, items, quantities, prices, discounts and notes, and, only if you turn on **Save where I
  buy**, the spot where you bought,
- ticket photos you scan, pick from the gallery or a PDF, or share from another app: while they wait for review
  and then with their ticket,
- your shopping list, monthly budgets, price alerts and your answers to suggestions (snoozed or don't suggest),
- your settings: the daily notices, the price-alert percentage, how the list is grouped, the theme, colors and
  language, the map address and Save where I buy,
- the abbreviation dictionary and the store reading rules,
- a record of product merges, so a merge can be undone, and safety copies made before a restore, a merge or a CSV
  import,
- map tiles already downloaded, kept as a cache so the map loads faster.

Nothing is cleared when you close the app. Deleted items are marked as deleted rather than erased; **Recently
deleted** lists the last 30 days so you can restore them.

Shopping Butler has **no account and no server**. Nothing you enter is sent to the developer or to anyone else.

## Network, ads and analytics

- The app uses the internet **only for the store map and for store addresses**.
- The map comes from [OpenFreeMap](https://openfreemap.org) (`tiles.openfreemap.org`), or from another map address you
  set in Settings. That service receives your IP address and the area of the map you are looking at, never your data.
- When you mark the location of a store that has no address, your phone's address service (Android's **Geocoder**,
  usually provided by Google and online) receives that spot and returns its street address. Nothing else is sent.
- The barcode scanner, the **document scanner** (for photographing tickets) and your location come from **Google
  Play services** on your phone. Google may download a scanner the first time you use it. The app receives only the
  scanned code or the ticket photos. Google handles this under its own terms.
- Photos, PDFs and text you **share to Shopping Butler** from another app are read only when you share them: photos
  and PDFs wait in the app's Inbox for review, text becomes shopping list items.
- **Adding items by voice** hands the recording to your phone's speech recognition service, which returns the text.
  That service may work online, under its own terms. Shopping Butler doesn't record audio itself.
- There are **no ads, no analytics and no tracking** of any kind.
- The email and web links in About open your own email app or browser, and CSV exports go where you choose.
  Shopping Butler doesn't send anything itself.

## Permissions

- **Location (precise or approximate)**, optional: used when you tap **Mark location here** on a store, which is
  also when the app explains why and asks for it. If you already allowed it, a new ticket uses your last known position to preselect
  the nearest store. If you turn on **Save where I buy** in Settings (off by default; the app explains it first), a new
  ticket entered within two hours of the purchase saves one reading of where you are, for the spending map and the
  spending-by-place report. Never in the background. The app works without it.
- **Notifications** (Android 13 and later), optional: for a daily notice, around 9:00, about products you are
  probably running out of and price rises you haven't looked at yet. Each notice has its own switch in Settings. The
  app explains why and asks for the permission only when you turn a notice on. On Android 12 and earlier the notices
  are on unless you turn them off in Settings.
- **Internet, network state and Wi-Fi state**: for the map and store addresses. The Wi-Fi permission comes with the map library, which
  uses it to check the connection. It isn't used to find where you are.
- **Run at startup, keep awake and foreground service**: added by Android's WorkManager library so the daily check
  for suggestions and the automatic backup keep their schedule after a restart. The app doesn't run anything visible in the background.
- **Photos:** product and ticket photos use your phone's camera app, the document scanner or the system photo picker,
  so the app has no camera or photo permission. Only the pictures you take or choose reach the app.
- **Files:** CSV exports and imports, backups and PDF imports use Android's file and folder pickers. The app only
  reads or writes the files and the folder you pick.

## Home-screen widget

If you add the widget, it shows your pending shopping list items on your home screen, where anyone who sees your
phone can read them.

## Backups

- Android's automatic **cloud backup is turned off** for Shopping Butler, so nothing goes to your Google account.
- On Android 12 and later, when you move to a new phone with Android's **device-to-device transfer**, the app's data
  and photos can move with it. On Android 11 and earlier they don't.
- You can **create a backup**: a .zip file with your data and settings, and your photos unless you turn off
  "Include photos", saved where you choose. If you turn on **automatic backups**, they are written to the folder you
  choose, daily, weekly or monthly, keeping the newest 3, 5, 10 or 20 (5 unless you change it). Only automatic
  backups are ever deleted from that folder, never one you saved yourself. Backups aren't encrypted, so keep them
  somewhere you trust.
- Opening a backup from another app (Files, an email) only reads it to show what it holds; nothing changes until you
  tap Restore.
- Before restoring a backup, merging products or importing a CSV, the app keeps a **safety copy** in its private
  storage (the newest 5, with the photos they need kept once), deleted with the app.
- CSV files and backups you save are kept where you choose, for example Google Drive. Once there, they are handled
  by that service under its own privacy terms.

## Your control

You can edit or delete any of your data, export your tickets and products to CSV, turn the daily notices off in
Settings and remove the location or notification permission in Android's settings at any time. Uninstalling
Shopping Butler, or clearing its storage in Android's settings, deletes everything it stored on the phone. Files you
exported elsewhere stay where you saved them.

## Children

Shopping Butler is a general-purpose app and isn't directed at children. It collects no personal data from anyone.

## Changes

If this policy changes, the new version is published on this page with a new effective date.

## Contact

Questions about privacy: [jltorres@mexicomail.com](mailto:jltorres@mexicomail.com)

---

# Shopping Butler — Política de privacidad

*Vigente desde el 20 de diciembre de 2026* · [English](#shopping-butler--privacy-policy)

Shopping Butler es una app para Android que registra tus tickets del súper, guarda el historial de precios de cada
producto y arma tu lista de compras según lo que sueles comprar. La hizo un solo desarrollador y guarda tus datos en
tu teléfono. No tiene cuentas, ni anuncios, ni analíticas.

## Qué guarda la app y dónde

Todo lo que capturas se queda **en tu teléfono**, en el almacenamiento privado de la app:

- tus tiendas: nombre, cadena, dirección, notas, favoritas y la ubicación que marques estando en la tienda,
- tus productos y categorías: nombre, marca, contenido, categoría, códigos de barras, otros nombres y fotos,
- tus tickets: fecha, tienda, artículos, cantidades, precios, descuentos y notas y, solo si activas **Guardar dónde
  compro**, el lugar donde compraste,
- las fotos de tickets que escaneas, eliges de la galería o de un PDF, o compartes desde otra app: mientras esperan
  revisión y después con su ticket,
- tu lista de compras, presupuestos mensuales, alertas de precio y tus respuestas a las sugerencias (pospuestas o no
  sugerir),
- tus ajustes: los avisos diarios, el porcentaje de alerta de precio, cómo se agrupa la lista, el tema, los colores y
  el idioma, la dirección del mapa y Guardar dónde compro,
- el diccionario de abreviaturas y las reglas de lectura por tienda,
- un registro de los productos combinados, para poder deshacer la combinación, y las copias de seguridad que se
  hacen antes de restaurar, combinar o importar un CSV,
- los mosaicos del mapa que ya se descargaron, guardados como caché para que el mapa cargue más rápido.

La app no borra nada al cerrarla. Lo que eliminas se marca como eliminado en lugar de borrarse; **Eliminados
recientemente** muestra los últimos 30 días para que lo restaures.

Shopping Butler **no tiene cuentas ni servidor**. Nada de lo que capturas se envía al desarrollador ni a nadie más.

## Red, anuncios y analíticas

- La app usa internet **solo para el mapa de tiendas y para las direcciones de las tiendas**.
- El mapa se descarga de [OpenFreeMap](https://openfreemap.org) (`tiles.openfreemap.org`), o de otra dirección de mapa
  que pongas en Ajustes. Ese servicio recibe tu dirección IP y la zona del mapa que estás viendo, nunca tus datos.
- Al marcar la ubicación de una tienda que no tiene dirección, el servicio de direcciones de tu teléfono (el
  **Geocoder** de Android, normalmente de Google y en línea) recibe ese punto y regresa su dirección. No se envía nada
  más.
- El escáner de códigos de barras, el **escáner de documentos** (para fotografiar tickets) y tu ubicación los
  proporciona **Google Play services** en tu teléfono. Google puede descargar un escáner la primera vez que lo usas.
  La app solo recibe el código escaneado o las fotos del ticket. Google lo maneja según sus propias condiciones.
- Las fotos, los PDF y el texto que **compartes a Shopping Butler** desde otra app solo se leen cuando los compartes:
  las fotos y los PDF esperan revisión en la bandeja de la app, y el texto se vuelve artículos de la lista.
- **Agregar artículos por voz** entrega lo que dices al servicio de reconocimiento de voz de tu teléfono, que regresa
  el texto. Ese servicio puede funcionar en línea, según sus propias condiciones. Shopping Butler no graba audio por sí
  misma.
- **No hay anuncios, ni analíticas, ni rastreo** de ningún tipo.
- Los enlaces de correo y web de Acerca de abren tu propia app de correo o tu navegador, y los archivos CSV que
  exportas van a donde tú eliges. Shopping Butler no envía nada por sí misma.

## Permisos

- **Ubicación (precisa o aproximada)**, opcional: se usa cuando tocas **Marcar ubicación aquí** en una tienda, que es
  también cuando la app explica para qué y la pide. Si ya diste el permiso, un ticket nuevo usa tu última ubicación conocida para
  preseleccionar la tienda más cercana. Si activas **Guardar dónde compro** en Ajustes (apagado de inicio; la app lo
  explica antes), un ticket nuevo registrado hasta dos horas después de la compra guarda una lectura de dónde estás,
  para el mapa de gastos y el reporte por lugar. Nunca en segundo plano. La app funciona sin ella.
- **Notificaciones** (Android 13 y posteriores), opcional: para un aviso diario, alrededor de las 9:00, de los
  productos que probablemente se te están acabando y de los aumentos de precio que todavía no has visto. Cada aviso
  tiene su propio interruptor en Ajustes. La app explica para qué y pide el permiso solo cuando activas un aviso. En
  Android 12 y anteriores los avisos están activados, a menos que los apagues en Ajustes.
- **Internet, estado de la red y estado del Wi-Fi**: para el mapa y las direcciones de las tiendas. El permiso de Wi-Fi viene con la biblioteca del
  mapa, que lo usa para revisar la conexión. No se usa para saber dónde estás.
- **Ejecutar al iniciar, mantener activo y servicio en primer plano**: los agrega la biblioteca WorkManager de Android
  para que la revisión diaria de sugerencias y el respaldo automático conserven su horario después de reiniciar el
  teléfono. La app no ejecuta
  nada visible en segundo plano.
- **Fotos:** las fotos de productos y de tickets usan la app de cámara de tu teléfono, el escáner de documentos o el
  selector de fotos del sistema, así que la app no tiene permiso de cámara ni de fotos. Solo las fotos que tomas o
  eliges llegan a la app.
- **Archivos:** exportar e importar CSV, los respaldos y abrir un PDF usan los selectores de archivos y carpetas de
  Android. La app solo lee o escribe los archivos y la carpeta que eliges.

## Widget de la pantalla de inicio

Si agregas el widget, muestra los artículos pendientes de tu lista de compras en tu pantalla de inicio, donde
cualquiera que vea tu teléfono puede leerlos.

## Respaldos

- El **respaldo automático en la nube** de Android está **desactivado** para Shopping Butler, así que nada se va a tu
  cuenta de Google.
- En Android 12 y posteriores, si cambias de celular con la **transferencia entre dispositivos** de Android, los datos
  y las fotos de la app pueden pasar al nuevo. En Android 11 y anteriores no pasan.
- Puedes **crear un respaldo**: un archivo .zip con tus datos y ajustes, y tus fotos si no apagas «Incluir fotos»,
  guardado donde elijas. Si activas los **respaldos automáticos**, se escriben en la carpeta que elijas, cada día,
  semana o mes, y se conservan los 3, 5, 10 o 20 más recientes (5 si no lo cambias). De esa carpeta solo se borran
  respaldos automáticos, nunca uno que guardaste tú. Los respaldos no están cifrados: guárdalos en un lugar de
  confianza.
- Abrir un respaldo desde otra app (Archivos, un correo) solo lo lee para mostrarte qué contiene; nada cambia hasta
  que tocas Restaurar.
- Antes de restaurar un respaldo, combinar productos o importar un CSV, la app guarda una **copia de seguridad** en
  su almacenamiento privado (las 5 más recientes, con las fotos que necesitan guardadas una sola vez), que se borra
  junto con la app.
- Los archivos CSV y los respaldos que guardas quedan donde elijas, por ejemplo Google Drive. Ahí los maneja ese
  servicio según sus propias condiciones de privacidad.

## Tu control

Puedes editar o borrar cualquiera de tus datos, exportar tus tickets y productos a CSV, apagar los avisos diarios en
Ajustes y quitar el permiso de ubicación o de notificaciones en los ajustes de Android cuando quieras. Al desinstalar
Shopping Butler, o al borrar su almacenamiento en los ajustes de Android, se borra todo lo que guardó en el teléfono.
Los archivos que exportaste a otro lugar se quedan ahí.

## Niños

Shopping Butler es una app de uso general y no está dirigida a niños. No recopila datos personales de nadie.

## Cambios

Si esta política cambia, la nueva versión se publica en esta página con una nueva fecha de vigencia.

## Contacto

Dudas sobre privacidad: [jltorres@mexicomail.com](mailto:jltorres@mexicomail.com)
