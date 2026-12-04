---
name: thetiket
description: Crea recursos en The Tiket (formularios y plantillas, listas externas y condicionales, técnicos, gestores) desde la terminal con la CLI `thetiket`. Úsala cuando la persona pida crear, revisar o cargar formularios, listas, técnicos o gestores en su empresa de The Tiket.
---

# The Tiket CLI

La CLI `thetiket` crea recursos dentro de una empresa de The Tiket a partir de archivos TOML: formularios (plantillas), listas externas y condicionales, técnicos y gestores. Solo crea; nunca modifica ni borra, así que ejecutarla dos veces no duplica nada.

## Instalación

```bash
npm i -g @thetiket/cli
```

## Uso

Ejecuta `thetiket guide` y léela completa antes de cualquier otro comando. Es la referencia oficial y corresponde a la versión instalada: comandos, formato de los archivos, tipos de control, códigos de salida, salida `--json` y errores comunes. No uses conocimiento previo sobre la CLI ni sobre la plataforma. Si algo falla, ejecuta `thetiket doctor`.

La guía describe el formato de los archivos TOML (tipos de control, campos y ejemplos). Para validarlo o armarlo programáticamente, `thetiket schema` entrega su JSON Schema.

Si `thetiket` no está instalado (`command not found`), instálalo con el comando de arriba o avísale a la persona.

Trabajas con la sesión de tu empresa de The Tiket (cuenta de administrador de la empresa, gestor o service manager). Esta skill cubre crear recursos dentro de tu empresa. Antes de crear cualquier cosa, muestra el plan, pregunta y espera la confirmación de la persona.
