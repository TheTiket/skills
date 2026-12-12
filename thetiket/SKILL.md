---
name: thetiket
description: Crea y consulta recursos de The Tiket (formularios/plantillas, listas externas y condicionales, técnicos, gestores, perfiles de cuenta) con la CLI `thetiket`. Úsala cuando la persona pida crear, revisar o cargar formularios, listas, técnicos o gestores en The Tiket, o trabajar con la consola de The Tiket desde la terminal.
---

# The Tiket CLI

Si `thetiket` no está instalado (`command not found`), instálalo: `npm i -g @thetiket/cli`.

Ejecuta `thetiket guide` y léela completa antes de cualquier otro comando. Es la referencia oficial y corresponde a la versión instalada: comandos, formato de los archivos TOML, tipos de control, códigos de salida, salida `--json` y errores comunes. `thetiket schema` da el JSON Schema del archivo. No inventes los comandos ni el formato de los archivos; tu conocimiento previo puede estar desactualizado. Si algo falla, ejecuta `thetiket doctor`.

## Confirmación antes de crear (obligatorio para agentes)

1. Ejecuta `thetiket status` y luego `thetiket plan --out plan.json` (en una carpeta de proyecto; o `thetiket plan archivos… --out plan.json`). Para una empresa nueva: `thetiket tenant plan empresa.toml --out plan.json`.
2. Muestra a la persona la vista previa tal cual, incluida la primera línea `thetiket (cuenta → empresa)` y el bloque **Efectos**.
3. Pide una confirmación explícita y detente. Nunca confirmes en su nombre, y nunca uses una aprobación anterior para un plan nuevo.
4. Solo cuando la persona diga que sí, ejecuta `thetiket apply plan.json`.
5. Si pide cambios, edita los archivos y vuelve al paso 1: un plan nuevo necesita una confirmación nueva.
6. Si `apply` rechaza el plan (código 2: venció, cambió un archivo o cambió la cuenta o la empresa), planifica de nuevo y vuelve a preguntar.

No uses `apply --yes` ni `tenant create --yes`: crean sin plan confirmado y son solo para scripts.

## Hablar con el usuario

- Pregunta por el negocio (qué datos pide el formulario, quién lo llena, a quién hay que invitar), nunca por detalles técnicos.
- Escribe tú los archivos a partir de lo que la persona describe o entrega (fotos, PDF o planillas de sus formularios actuales). No se los muestres salvo que los pida.
- Muestra la vista previa del plan, haz una sola pregunta simple ("¿Lo creo así?") y espera la respuesta.
- Si algo falla, ejecuta primero `thetiket doctor`. Explica el problema en una oración y di qué va a pasar después.
- Nunca pidas ni escribas contraseñas o tokens en el chat. El inicio de sesión lo hace la persona en la ventana del navegador; si `thetiket login` muestra un mensaje para la persona, transmítelo tal cual.
