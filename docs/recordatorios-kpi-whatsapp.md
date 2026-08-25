# Recordatorios rotativos de KPI en WhatsApp (sin pagar)

Grupo: **Reportes de Incidentes(FINDE)**
Objetivo: cada sábado y domingo a las 9:00 AM sale un recordatorio mencionando a quien le toca el
KPI, rotando entre 3 personas cada 3 semanas.

---

## ⚠️ Corrección importante al plan original

El plan de "6 programaciones con repetición **Weekly**" **no rota**. `Weekly` = *todas* las
semanas. Si creas 6 programaciones semanales, cada fin de semana se disparan las **tres** y el
grupo recibe 3 mensajes contradictorios.

Para que rote hay que usar repetición **cada 21 días (cada 3 semanas)**, con fechas de inicio
escalonadas una semana entre persona y persona. 21 es múltiplo de 7, así que siempre cae en el
mismo día de la semana.

---

## Opción A — App gratis en Android (automático de verdad)

Sirve cualquier programador de mensajes con permiso de Accesibilidad. Gratis y sin suscripción:

- **SKEDit** (el más usado, permite repetición personalizada)
- **AutoResponder for WA** → menú `⋮` > `Automation` > `Schedule` (el que ya tienes)
- **Do It Later**

### Configuración

1. Instala la app y **concede el permiso de Accesibilidad** cuando lo pida. Sin ese permiso la app
   abre el chat pero **no toca el botón de enviar**: se queda a medias.
2. Desactiva la optimización de batería para esa app
   (`Ajustes > Apps > [la app] > Batería > Sin restricciones`). Si Android la duerme, no envía.
3. Enciende el switch principal (en AutoResponder, el de arriba en `Automation`).
4. Crea **6 programaciones** con el botón `+`, todas con:
   - **Contacto/Grupo**: `Reportes de Incidentes(FINDE)`
   - **Hora**: 9:00 AM
   - **Repetición**: `Custom` / `Personalizado` → **cada 21 días** (o "cada 3 semanas")

| # | Persona | Día | Fecha de inicio | Repetir |
|---|---------|-----|-----------------|---------|
| 1 | Persona 1 | Sábado | sáb 29 ago 2026 | cada 21 días |
| 2 | Persona 1 | Domingo | dom 30 ago 2026 | cada 21 días |
| 3 | Persona 2 | Sábado | sáb 5 sep 2026 | cada 21 días |
| 4 | Persona 2 | Domingo | dom 6 sep 2026 | cada 21 días |
| 5 | Persona 3 | Sábado | sáb 12 sep 2026 | cada 21 días |
| 6 | Persona 3 | Domingo | dom 13 sep 2026 | cada 21 días |

Resultado: 29–30 ago → Persona 1 · 5–6 sep → Persona 2 · 12–13 sep → Persona 3 ·
19–20 sep → Persona 1 de nuevo. Y así solo, para siempre.

> **Si tu app solo ofrece `Weekly` y no acepta intervalos personalizados**: no la pelees. Crea las
> programaciones como **una sola vez** (sin repetición) para los próximos 2 o 3 meses —son unos
> 12–18 registros, se hacen en 15 minutos— y repones la tanda cuando se acaben. O usa la Opción B.

### Sobre la mención `@Nombre`

La mención azul solo se registra si el nombre se selecciona del desplegable **al escribirlo a
mano**. Un mensaje enviado por la app va como texto plano, así que el `@` normalmente **no
notifica**.

Truco que sí suele funcionar: en vez del nombre, escribe **`@` + el número completo sin espacios
ni signos** de la persona (tal como está guardado en el grupo), por ejemplo `@18091234567`.
WhatsApp convierte eso en mención real al enviarse.

**Pruébalo una vez** antes de dejarlo corriendo: programa un mensaje para dentro de 2 minutos y
confirma que a la persona le llega la notificación directa.

---

## Opción B — Google Calendar (gratis, a prueba de balas)

Si no quieres depender de permisos de Accesibilidad ni de que Android mate la app, esto nunca
falla, aunque requiere un toque tuyo:

1. Google Calendar → nuevo evento **sáb 29 ago 2026, 9:00 AM**.
2. Título: `KPI FINDE — le toca a Persona 1`.
3. En la descripción pega el texto completo del mensaje.
4. Repetición: `Personalizado` → **cada 3 semanas**, los sábados.
5. Notificación: `Al momento del evento`.
6. Repite para las otras 5 combinaciones de la tabla de arriba.

Cada fin de semana te salta la notificación con el texto ya listo: copiar, pegar, escribir el `@`
y enviar. 20 segundos.

---

## Lo que NO va a funcionar (para que no pierdas tiempo)

- **API oficial de WhatsApp (Cloud API / Twilio / 360dialog)**: además de ser de pago,
  **no permite enviar mensajes a grupos**. Está diseñada para chats 1 a 1 con clientes.
- **WhatsApp Business**: sus mensajes automáticos (bienvenida, ausencia) solo aplican a chats
  individuales, no a grupos, y no son programables por fecha.
- **iPhone**: Atajos puede abrir WhatsApp con el texto preparado, pero iOS no deja pulsar
  "enviar" solo. En iPhone la Opción B es la vía realista.

---

## Los 6 textos listos para copiar

Reemplaza `Persona 1/2/3` por el número real (`@18091234567`) antes de guardar.

**1 y 2 — Persona 1 (sábado y domingo)**
```
🚨 Recordatorio KPI

@Persona1 te toca este finde el KPI de incident report.
Porfa confirma por aquí cuando lo tengas listo ✅
```

**3 y 4 — Persona 2 (sábado y domingo)**
```
🚨 Recordatorio KPI

@Persona2 te toca este finde el KPI de incident report.
Porfa confirma por aquí cuando lo tengas listo ✅
```

**5 y 6 — Persona 3 (sábado y domingo)**
```
🚨 Recordatorio KPI

@Persona3 te toca este finde el KPI de incident report.
Porfa confirma por aquí cuando lo tengas listo ✅
```

Si quieres que el del domingo suene distinto (ya es el segundo aviso), cámbialo por:

```
⏰ Segundo aviso — KPI FINDE

@Persona1 recuerda cerrar hoy el KPI de incident report.
Si ya lo enviaste, ignora este mensaje 🙏
```

---

## Checklist antes de darlo por hecho

- [ ] Permiso de Accesibilidad concedido a la app
- [ ] Optimización de batería desactivada para la app
- [ ] Switch principal del AutoResponder encendido
- [ ] Las 6 programaciones con repetición **cada 21 días** (no `Weekly`)
- [ ] Fechas de inicio escalonadas 1 semana entre personas
- [ ] Prueba de 2 minutos hecha, y la mención llegó como notificación
