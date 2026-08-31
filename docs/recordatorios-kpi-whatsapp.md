# Recordatorios rotativos de KPI en WhatsApp (sin pagar)

Grupo: **Reportes de Incidentes(FINDE)**
Objetivo: cada sábado y domingo a las 9:00 AM sale un recordatorio mencionando a quien le toca el
KPI, rotando entre 3 personas cada 3 semanas.

---

## ⚠️ Dos correcciones al plan original

**1. `Weekly` no rota.** Weekly = *todas* las semanas. Con 6 programaciones semanales, cada fin de
semana se disparan las tres y el grupo recibe 3 mensajes contradictorios. Hay que usar repetición
**cada 3 semanas**, con fechas de inicio escalonadas una semana entre persona y persona.

**2. AutoResponder for WA no programa mensajes.** Verificado en la versión 5.2.5: su menú solo
tiene `Rules`, `Answer replacements`, `Test your rules`, `Reply history`, `Statistics`, `Settings`
y `Automation`. No hay ningún `Schedule`. Las **Rules** solo responden a mensajes que *entran*, y
`Automation` es únicamente un puente para Tasker/MacroDroid que además exige **PREMIUM**.

**MacroDroid tampoco sirve**: su acción `WhatsApp Send` **no admite grupos**, solo contactos
individuales. Es una limitación de la app, no de configuración.

La app que sí hace esto gratis es **SKEDit**.

---

# PASO A PASO EN EL CELULAR (Android, con SKEDit)

Tiempo total: unos 25 minutos.

## PASO 0 — Limpiar

Desinstala **AutoResponder for WA** y **MacroDroid**, o simplemente ignóralas. Ninguna puede
mandar un mensaje programado a un grupo sin pagar.

## PASO 1 — Instalar y dar permisos a SKEDit (5 min)

1. Play Store > instala **SKEDit**.
2. Ábrela y regístrate con **Google** o correo.
3. Elige **WhatsApp** como servicio.
4. Concede el permiso de **Accesibilidad** cuando lo pida. Sin él, SKEDit abre el chat pero **no
   pulsa enviar**.
5. Busca la opción **"Ask before sending" / "Preguntar antes de enviar"** y **apágala**. Si queda
   encendida, te pide confirmación cada vez y deja de ser automático.
6. `Ajustes del teléfono > Aplicaciones > SKEDit > Batería` → **`Sin restricciones`**.
7. En Xiaomi / Huawei / Oppo / Samsung, activa también **`Inicio automático`** para SKEDit.

> **Límite del plan gratis: 5 mensajes programados por día.** Nosotros mandamos **1 por día**
> (uno el sábado, uno el domingo), así que las 6 programaciones caben de sobra en el plan gratis.

## PASO 2 — Copiar los 3 números del grupo (3 min)

Los necesitas para que la mención notifique.

1. WhatsApp > entra al grupo **Reportes de Incidentes(FINDE)**.
2. Toca el **nombre del grupo** arriba > baja a la lista de **participantes**.
3. Toca cada una de las 3 personas y apunta su número **con código de país, sin `+`, sin espacios
   y sin guiones**:
   - ❌ `+1 809 123 4567`
   - ✅ `18091234567`

## PASO 3 — Prueba de 2 minutos 🔴 NO TE LO SALTES

Verifica lo único que puede fallar en silencio: la mención.

1. En SKEDit toca **`+`** > **WhatsApp**.
2. En destinatario, cambia a la pestaña de **grupos** y elige `Reportes de Incidentes(FINDE)`
   **de la lista**. No lo escribas a mano.
3. Mensaje: `Prueba @18091234567` (usa tu propio número).
4. Fecha y hora: **ahora + 2 minutos**. Repetición: ninguna.
5. Guarda y **deja el teléfono desbloqueado y con internet**.

- ✅ Si el número sale **en azul** con notificación → sigue usando `@número`.
- ❌ Si sale como texto normal → usa el nombre (`@Ana`; se lee pero no notifica), o pásate a la
  **Opción B**.

## PASO 4 — Crear las 6 programaciones (12 min)

Todas al mismo grupo, a las **9:00 AM**, con repetición **cada 3 semanas**
(en SKEDit: `Repeat` > `Weekly` > intervalo **3**).

| # | Persona | Día | Fecha de inicio |
|---|---------|-----|-----------------|
| 1 | Persona 1 | Sábado | sáb 29 ago 2026 |
| 2 | Persona 1 | Domingo | dom 30 ago 2026 |
| 3 | Persona 2 | Sábado | sáb 5 sep 2026 |
| 4 | Persona 2 | Domingo | dom 6 sep 2026 |
| 5 | Persona 3 | Sábado | sáb 12 sep 2026 |
| 6 | Persona 3 | Domingo | dom 13 sep 2026 |

Resultado: 29–30 ago → Persona 1 · 5–6 sep → Persona 2 · 12–13 sep → Persona 3 ·
19–20 sep → Persona 1 otra vez. Y así solo, para siempre.

## PASO 5 — Verificar

1. Confirma que ves **las 6 programaciones activas** en la lista.
2. **Borra la programación de prueba** del PASO 3.
3. El sábado 29 a las 9:00 AM revisa que salió. Si no salió, casi siempre es la batería
   (vuelve al PASO 1.6).

---

## Los 6 textos listos para copiar

Reemplaza `@Persona1/2/3` por el número real (`@18091234567`).

**Programaciones 1 y 2 — Persona 1**
```
🚨 Recordatorio KPI

@Persona1 te toca este finde el KPI de incident report.
Porfa confirma por aquí cuando lo tengas listo ✅
```

**Programaciones 3 y 4 — Persona 2**
```
🚨 Recordatorio KPI

@Persona2 te toca este finde el KPI de incident report.
Porfa confirma por aquí cuando lo tengas listo ✅
```

**Programaciones 5 y 6 — Persona 3**
```
🚨 Recordatorio KPI

@Persona3 te toca este finde el KPI de incident report.
Porfa confirma por aquí cuando lo tengas listo ✅
```

Para el del domingo, si quieres que suene a segundo aviso:
```
⏰ Segundo aviso — KPI FINDE

@Persona1 recuerda cerrar hoy el KPI de incident report.
Si ya lo enviaste, ignora este mensaje 🙏
```

---

## Opción B — Google Calendar (gratis, nunca falla)

Si SKEDit te falla o prefieres no depender del permiso de Accesibilidad. Requiere un toque tuyo,
pero la mención **siempre** notifica porque la escribes tú.

1. Google Calendar > `+` > evento **sáb 29 ago 2026, 9:00 AM**.
2. Título: `KPI FINDE — le toca a Persona 1`.
3. En la **descripción** pega el texto completo del mensaje.
4. `Repetir` > `Personalizado` > **cada 3 semanas**, sábado.
5. `Notificación` > `Al momento del evento`.
6. Repite para las otras 5 filas de la tabla del PASO 4.

Cada fin de semana te salta la notificación con el texto listo: copiar, pegar, escribir el `@`,
tocar el nombre para que se ponga azul, enviar. 20 segundos.

---

## Lo que NO funciona (verificado, para no perder tiempo)

- **AutoResponder for WA** — no tiene programador de mensajes. Sus `Rules` solo contestan
  mensajes entrantes, y `Automation` es un puente a Tasker que exige PREMIUM.
- **MacroDroid** — su acción `WhatsApp Send` no admite grupos, solo contactos individuales.
  Tampoco envía con la pantalla apagada o el teléfono bloqueado.
- **API oficial de WhatsApp (Cloud API / Twilio / 360dialog)** — además de ser de pago,
  **no permite enviar a grupos**. Está diseñada para chats 1 a 1 con clientes.
- **WhatsApp Business** — sus mensajes automáticos solo aplican a chats individuales y no son
  programables por fecha.
- **iPhone** — Atajos puede abrir WhatsApp con el texto preparado pero no puede pulsar "enviar".
  En iPhone la única vía real es la **Opción B**.

---

## Checklist

- [ ] SKEDit instalado y registrado
- [ ] Permiso de **Accesibilidad** concedido
- [ ] **"Ask before sending"** apagado
- [ ] Batería **sin restricciones** + inicio automático
- [ ] Prueba de 2 minutos hecha y la mención salió azul
- [ ] 6 programaciones con repetición **cada 3 semanas**, no semanal
- [ ] Fechas de inicio escalonadas 1 semana entre personas
- [ ] Programación de prueba borrada
