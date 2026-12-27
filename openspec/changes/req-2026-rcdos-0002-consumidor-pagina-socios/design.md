## Contexto
Una sola página, `socios.html`, en la raíz del repositorio y sin código. HTML estático. El navegador abre `socios.html` directo (supuesto de la definición).

## Plan multi-repo
- Este paquete: `rcmcp-integracion-consumidor` — agregar `socios.html`.
- Otro paquete: `rcmcp-beta-vacio-1203` — la misma página, por separado.
- Contrato compartido: ninguno. Los dos repositorios no se llaman entre sí y la definición no declara contratos.
- Dependencias: este repositorio no depende de ningún otro.

## Decisiones

### ADR-01 — HTML sin herramientas
Decisión aprobada: "Es una sola frase".

La página no usa estilos, scripts, dependencias ni construcción.

### Servidor de archivos
La definición lo lista como sistema que "Entrega la página", con "API REST", y no declara contratos. Es una dependencia externa ("Servidor de archivos local", a cargo de Luis Prado). Esta solicitud no crea ni cambia ninguna API: `socios.html` es un archivo estático.

## Riesgos
| Código | Riesgo | Probabilidad | Impacto | Respuesta | Plan |
|---|---|---|---|---|---|
| RISK-01 | La frase cambia | baja | baja | aceptar | Se corrige el texto |

## UI
Plataforma: Web. Maqueta: [`mockup.html`](mockup.html).

La definición nombra en `ui.system` solo a `rcmcp-beta-vacio-1203`, pero su alcance pide "La misma página en el repositorio rcmcp-integracion-consumidor". Por eso este paquete describe la misma pantalla y lleva la misma maqueta.

- **SCR-01 · Socios** (nueva): muestra "Conoce a los socios" en un encabezado, texto negro sobre fondo blanco. Son los colores por defecto del navegador, sin CSS.
- **Flujo**: el navegador abre `socios.html`.
- **Estados**: el único es "Con la frase". No hay carga, vacío ni error porque la página no pide datos.
- **Componentes**: el repositorio no tiene `.ai-stack/design/`, así que no hay reglas de diseño del cliente. Solo se usa un encabezado HTML nativo.

La página declara `<meta charset="utf-8">` y `lang="es"` para que el texto se lea bien.

## Verificación
| Criterio | Cómo |
|---|---|
| AC-01.01.1, BR-01 | Abrir `socios.html` y comparar con la maqueta; la frase es exactamente "Conoce a los socios" y se lee completa |
| NFR-01 | Abrirla en el equipo y comprobar que abre en menos de 1 segundo |
