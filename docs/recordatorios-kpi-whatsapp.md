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

# PASO A PASO EN EL CELULAR (Android)

Tiempo total: unos 25 minutos. Hazlo en este orden, no te saltes el paso 3.

## PASO 1 — Dejar la app en condiciones (5 min)

Sin esto la app se ve configurada pero no envía nada.

1. Abre **AutoResponder for WA** > menú `⋮` > `Automation`.
2. Enciende el **switch de arriba**. Debe quedar en verde/activo.
3. La app pedirá permisos. Concédelos **todos**, sobre todo:
   - **Accesibilidad** (`Permitir` > buscar AutoResponder en la lista > activar). Sin este permiso
     la app abre el chat pero **no pulsa el botón de enviar**.
   - **Acceso a notificaciones**, si lo pide.
4. Sal de la app y ve a `Ajustes del teléfono > Aplicaciones > AutoResponder > Batería` y ponlo en
   **`Sin restricciones`** / `No optimizar`. Si Android la duerme de madrugada, el mensaje de las
   9:00 AM no sale.
5. En algunos teléfonos (Xiaomi, Huawei, Oppo, Samsung) hay además un menú de
   **`Inicio automático`** o `Autostart`: actívalo para AutoResponder.

## PASO 2 — Copiar los 3 números del grupo (3 min)

Los necesitas para que la mención funcione (ver PASO 3).

1. Abre WhatsApp > entra al grupo **Reportes de Incidentes(FINDE)**.
2. Toca el **nombre del grupo** arriba para abrir la info del grupo.
3. Baja hasta la lista de **participantes**.
4. Toca a cada una de las 3 personas y **apunta su número completo**.
5. Escríbelos **con código de país, sin `+`, sin espacios y sin guiones**:
   - ❌ `+1 809 123 4567`
   - ✅ `18091234567`

## PASO 3 — Prueba de 2 minutos (5 min) 🔴 NO TE LO SALTES

Esto verifica lo único que puede fallar en silencio: la mención.

1. En `Automation` toca el botón **`+`**.
2. **Select Contact/Group** > pestaña de **grupos** > elige `Reportes de Incidentes(FINDE)`
   **de la lista**. No lo escribas a mano: si el nombre no coincide exacto, no envía.
3. **Message**: escribe `Prueba @18091234567` (usa tu propio número).
4. **Date & Time**: la hora actual **+ 2 minutos**.
5. **Repeat**: `Never` / ninguno.
6. Guarda con `✓`.
7. **Deja el teléfono desbloqueado y con internet** y espera.

Resultado esperado: el mensaje llega al grupo y el número aparece **en azul**, con notificación
directa a esa persona.

- ✅ Si salió azul: perfecto, sigue al PASO 4 usando `@número`.
- ❌ Si salió como texto normal: tu versión de WhatsApp no convierte el número. Entonces usa el
  nombre tal cual (`@Ana`) — no notificará, pero se lee igual — o pásate a la **Opción B** de
  abajo, que sí notifica siempre.

## PASO 4 — Crear las 6 programaciones reales (12 min)

En `Automation` > `+`, repite **6 veces** con estos datos. Todo lo demás igual: grupo
`Reportes de Incidentes(FINDE)`, hora **9:00 AM**, repetición **cada 21 días**.

| # | Persona | Día | Fecha de inicio |
|---|---------|-----|-----------------|
| 1 | Persona 1 | Sábado | sáb 29 ago 2026 |
| 2 | Persona 1 | Domingo | dom 30 ago 2026 |
| 3 | Persona 2 | Sábado | sáb 5 sep 2026 |
| 4 | Persona 2 | Domingo | dom 6 sep 2026 |
| 5 | Persona 3 | Sábado | sáb 12 sep 2026 |
| 6 | Persona 3 | Domingo | dom 13 sep 2026 |

En el campo **Repeat**, busca `Custom` / `Personalizado` y pon **cada 3 semanas** (o cada 21 días).

> **Si el menú `Repeat` solo tiene `Never / Daily / Weekly / Monthly`** y ningún intervalo
> personalizado: **no uses `Weekly`**, porque no rota. Dos salidas:
> - Instala **SKEDit** (gratis) que sí permite "cada 3 semanas", y haz ahí las 6 programaciones.
> - O crea las programaciones como **envío único** (`Never`) para los próximos 3 meses: son 18
>   registros siguiendo el patrón de la tabla sumando 21 días cada vez, y las repones en diciembre.

Resultado: 29–30 ago → Persona 1 · 5–6 sep → Persona 2 · 12–13 sep → Persona 3 ·
19–20 sep → Persona 1 otra vez. Y así solo, para siempre.

## PASO 5 — Verificar

1. Vuelve a `Automation` y confirma que ves **las 6 programaciones activas**.
2. Borra la programación de prueba del PASO 3.
3. Confirma que el **switch de arriba sigue encendido**.
4. El sábado 29 a las 9:00 AM, revisa que salió. Si no salió, casi siempre es la batería
   (vuelve al PASO 1.4).

---

## Los 6 textos listos para copiar

Reemplaza `@Persona1/2/3` por el número real (`@18091234567`) antes de guardar.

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

Si la app te falla o prefieres no depender de permisos de Accesibilidad. Requiere un toque tuyo,
pero la mención sí notifica siempre porque la escribes tú.

1. Google Calendar > `+` > evento **sáb 29 ago 2026, 9:00 AM**.
2. Título: `KPI FINDE — le toca a Persona 1`.
3. En la **descripción** pega el texto completo del mensaje.
4. `Repetir` > `Personalizado` > **cada 3 semanas**, sábado.
5. `Notificación` > `Al momento del evento`.
6. Repite para las otras 5 filas de la tabla del PASO 4.

Cada fin de semana te salta la notificación con el texto listo: copiar, pegar en el grupo,
escribir el `@` y tocar el nombre para que se ponga azul, enviar. 20 segundos.

---

## Lo que NO va a funcionar (para que no pierdas tiempo)

- **API oficial de WhatsApp (Cloud API / Twilio / 360dialog)**: además de ser de pago,
  **no permite enviar mensajes a grupos**. Está diseñada para chats 1 a 1 con clientes.
- **WhatsApp Business**: sus mensajes automáticos (bienvenida, ausencia) solo aplican a chats
  individuales, no a grupos, y no son programables por fecha.
- **iPhone**: AutoResponder no existe en iOS, y Atajos puede abrir WhatsApp con el texto
  preparado pero no puede pulsar "enviar" solo. En iPhone la única vía real es la **Opción B**.

---

## Checklist

- [ ] Permiso de Accesibilidad concedido
- [ ] Batería **sin restricciones** para la app
- [ ] Inicio automático activado (Xiaomi/Huawei/Oppo/Samsung)
- [ ] Switch principal de `Automation` encendido
- [ ] Prueba de 2 minutos hecha y la mención salió azul
- [ ] 6 programaciones con repetición **cada 21 días**, no `Weekly`
- [ ] Fechas de inicio escalonadas 1 semana entre personas
- [ ] Programación de prueba borrada
