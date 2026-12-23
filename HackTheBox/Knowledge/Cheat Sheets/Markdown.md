# Markdown para Obsidian y GitHub

Esta guía usa como referencia la vista de archivos `.md` en GitHub, incluidos los `README.md`. Los ejemplos de sintaxis están en bloques para poder copiarlos.

## Alertas compatibles

GitHub reconoce cinco tipos de alertas. Obsidian también reconoce estos tipos. Deja el marcador solo en la primera línea y escribe el contenido a partir de la siguiente.

```markdown
> [!NOTE]
> Resalta información que los usuarios deben tener en cuenta, incluso al hacer un vistazo rápido.

> [!TIP]
> Información opcional para ayudar a un usuario a tener más éxito.

> [!IMPORTANT]
> Información crucial necesaria para que los usuarios logren su objetivo.

> [!WARNING]
> Contenido crítico que exige atención inmediata del usuario por posibles riesgos.

> [!CAUTION]
> Posibles consecuencias negativas de una acción.
```

### Tipos adicionales de Obsidian

GitHub muestra el texto de estos bloques como una cita normal, sin el estilo del callout. Usa la alternativa de la última columna para las notas que quieras leer en ambos sitios.

| Tipo de Obsidian | Uso | Alternativa compartida |
| --- | --- | --- |
| `[!ABSTRACT]` | Resumen rápido o síntesis del documento. | Un encabezado `## Resumen`. |
| `[!INFO]` | Contexto adicional o datos de soporte. | Una alerta `[!NOTE]`. |
| `[!TODO]` | Recordatorio de tareas pendientes. | Una tarea `- [ ] Pendiente`. |
| `[!SUCCESS]` | Confirmación de que algo funcionó correctamente. | Una línea `**Resultado:** correcto`. |
| `[!QUESTION]` | Pregunta, duda o punto pendiente por resolver. | Un encabezado `### Pregunta`. |
| `[!FAILURE]` | Registro de una prueba o intento fallido. | Una línea `**Resultado:** fallido`. |
| `[!DANGER]` | Aviso de riesgo alto o acción destructiva. | Una alerta `[!WARNING]` o `[!CAUTION]`. |
| `[!BUG]` | Error identificado en el sistema o código. | Un encabezado `### Error observado`. |
| `[!EXAMPLE]` | Muestra práctica de uso o comando. | Un encabezado `### Ejemplo` seguido del contenido. |
| `[!QUOTE]` | Cita textual de una fuente o documento. | Una cita normal que empiece con `>`. |

### Comandos guardados

Para compartir una sección de comandos, usa un encabezado y un bloque de código.

````markdown
### Comandos guardados

```bash
git status --short
```
````

## Enlaces e imágenes

Usa rutas relativas a **la carpeta de la nota que contiene el enlace**. Incluye la extensión, respeta mayúsculas y minúsculas y codifica los espacios como `%20`. Usa `../` para subir una carpeta.

```markdown
[Nota vecina](Otra%20nota.md)
[Índice en la carpeta superior](../README.md)
[Ir a resultados](#resultados)
![Captura de la pantalla](Images/Captura%20de%20pantalla.png)
```

El enlace `#resultados` apunta a un encabezado como `## Resultados`. Para imágenes, incluye el PNG y la nota en el mismo commit y comprueba la vista renderizada de la rama correspondiente en GitHub.

| Sintaxis de Obsidian | Alternativa compartida |
| --- | --- |
| `[[Otra nota]]` | `[Otra nota](Otra%20nota.md)` |
| `![[captura.png]]` | `![Descripción](Images/captura.png)` |
| `![[Otra nota]]` | Enlazar la nota con Markdown. Para mostrar un fragmento, ponerlo en una cita. |
| `[[Nota#^bloque]]` | Enlazar un encabezado con `[Sección](Nota.md#seccion)`. |
| `%% Comentario %%` | Para una observación visible, escribe un párrafo con **Nota:** al principio. |
| `==Texto resaltado==` | `**Texto destacado**`. |
| Bloques de Dataview y vistas Bases | Tabla o lista en Markdown. |
| Dibujo de Excalidraw o Draw.io incrustado | Exportar a PNG o SVG y enlazar la exportación como imagen. |

## Formatos que puedes usar en ambos

| Formato | Sintaxis |
| --- | --- |
| Encabezados | `## Resultados` |
| Negrita, cursiva y tachado | `**importante**`, `*énfasis*`, `~~anterior~~` |
| Listas y tareas | `- Elemento`, `1. Paso`, `- [ ] Pendiente`, `- [x] Listo` |
| Citas | `> Texto citado` |
| Código en línea | Una comilla invertida a cada lado del comando. |
| Bloques de código | Tres comillas invertidas y el lenguaje, por ejemplo `bash`, `json` o `text`. |
| Tablas | Columnas separadas por `\|` con una fila de guiones bajo el encabezado. |
| Diagramas | Bloque de código con el lenguaje `mermaid`. GitHub renderiza Mermaid sin plugins. |

````markdown
## Resultados

| Comprobación | Estado |
| --- | --- |
| Archivo de captura | Incluido |
| Enlace relativo | Revisado |

- [x] Revisar el enlace
- [ ] Revisar la vista en GitHub

```bash
git status --short
```
````

## Aplicar los ajustes en otras PCs

Los ajustes se guardan por vault en `.obsidian/app.json`. Si las PCs usan clones del mismo vault, incluye ese archivo en un commit y actualiza cada clon cuando el cambio esté publicado. Si son vaults distintos o cada equipo tiene preferencias propias, cierra Obsidian y combina solo estas cuatro claves con el JSON que ya exista. Reabre el vault después de guardar.

```json
{
  "useMarkdownLinks": true,
  "newLinkFormat": "relative",
  "alwaysUpdateLinks": true,
  "attachmentFolderPath": "./Images"
}
```

`./Images` indica una subcarpeta junto a la nota. Usa `./images` si esa es la convención del vault. Estos ajustes afectan las inserciones nuevas y ayudan a actualizar enlaces cuando mueves o renombras archivos desde Obsidian. Las referencias antiguas se corrigen por separado.

Para conservar los plugins de cada PC, deja sus archivos `.obsidian/community-plugins.json` y `.obsidian/plugins/` en su sitio. Copiar el `app.json` entero también copia otras preferencias generales, como las del editor y la exportación a PDF. GitHub renderiza el Markdown del repositorio sin ejecutar los plugins de Obsidian.

## Documentación

- [Sintaxis de archivos Markdown en GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Diagramas Mermaid en GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [Callouts de Obsidian](https://obsidian.md/help/callouts)
- [Enlaces internos de Obsidian](https://obsidian.md/help/links)
- [Carpeta de configuración de Obsidian](https://obsidian.md/help/configuration-folder)
