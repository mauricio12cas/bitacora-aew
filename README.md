# Bitácora AEW


Calendario y registro personal de todos los shows de AEW desde 2019: Dynamite, Collision, Rampage, Dark, Elevation, especiales y pay-per-views.

**App:** https://mauricio12cas.github.io/bitacora-aew/

## En el iPhone

- **Instalar:** abre la página en Safari, toca **Compartir → Agregar a pantalla de inicio**. Se abre a pantalla completa, con barra de pestañas, y funciona sin conexión.
- **Tus marcas** se guardan en el dispositivo y, si creas un código en **Más → Sincronizar aparatos**, también en Supabase para verlas igual en iPhone, iPad y Mac. En **Más → Copia de seguridad** puedes exportarlas a Archivos o iCloud Drive e importarlas después.
- **Calendario de iPhone:** en **Más → Suscribirse en Calendario** (o abre `webcal://mauricio12cas.github.io/bitacora-aew/aew.ics`) para ver Dynamite, Collision y los PPV en la app Calendario.

## Ver en MyAEW

Los episodios de 2019 a 2026 que están en MyAEW (Dynamite, Collision, Rampage, PPV y especiales) tienen un botón **▶ Ver en MyAEW** en su ficha, y en la lista aparece la etiqueta **▶ MyAEW** en los que tienen video. Los enlaces viven en el bloque `MYAEW` de `index.html`, con el id del video en `myaew.com/event/<id>`. Los PPV marcados en `MYAEW_PPV` los vende MyAEW aparte del plan base.

## Control remoto desde el iPhone

Mueve la Bitácora que tienes abierta en la Mac o el iPad desde el iPhone, como con el control de una tele.

1. Vincula los aparatos en **Más → Sincronizar aparatos** (el mismo código en los dos).
2. En la Mac o el iPad: **Más → Modo pantalla**. Aparece una pastilla «Modo pantalla» arriba a la derecha; se queda activado aunque recargues.
3. En el iPhone: **Más → Usar como control remoto**.

- **Flechas**: mueven el recuadro azul por lo que se ve en la pantalla. **OK** lo abre o lo pulsa.
- **Inicio · Lista · Cal · PPV**: cambian la vista de la pantalla.
- **Atrás** cierra la ficha abierta (o vuelve a Inicio). **Visto** marca o desmarca el episodio seleccionado. **Siguiente** salta al próximo pendiente con el botón ▶ Ver ya seleccionado.
- Las órdenes viajan por Supabase Realtime en un canal privado derivado de tu código de sincronización.

**Para que OK abra MyAEW** en la Mac: Safari → Ajustes → Sitios web → Ventanas emergentes → `mauricio12cas.github.io` → **Permitir**. En el iPad: Ajustes → Apps → Safari → desactiva **Bloquear ventanas emergentes**.

**Pausa y volumen (solo Mac).** Los botones de abajo ejecutan tres atajos del iPhone. Crea en la app Atajos, con la acción **Ejecutar script por SSH** hacia tu Mac (Ajustes del Sistema → General → Compartir → Sesión remota; y en Privacidad → Accesibilidad agrega `/usr/libexec/sshd-keygen-wrapper`):

| Nombre exacto del atajo | Script |
|---|---|
| `AEW Pausa` | `osascript -e 'tell application "System Events" to key code 49'` |
| `AEW Volumen +` | `osascript -e 'set volume output volume ((output volume of (get volume settings)) + 10)'` |
| `AEW Volumen -` | `osascript -e 'set volume output volume ((output volume of (get volume settings)) - 10)'` |

La barra espaciadora pausa el reproductor de MyAEW si su ventana está al frente.

## Datos

Las fechas de PPV y especiales vienen de anuncios oficiales y prensa especializada; los episodios semanales se generan con el horario regular de cada programa. Todo vive en el bloque `DATA` de `index.html`. Después de editarlo, regenera la suscripción de calendario:

```bash
node tools/build-ics.mjs
```

Es un proyecto de fan, sin relación oficial con All Elite Wrestling.

## Carteleras

Cada episodio de Dynamite, Rampage, Collision, PPV y especiales muestra en su ficha la cartelera de luchas, sin resultados: los participantes van en orden alfabético y se quitan ganadores, tiempos, cambios de título y marcadores. Los datos vienen de Cagematch y viven en `cards.json` (id del episodio → luchas).
