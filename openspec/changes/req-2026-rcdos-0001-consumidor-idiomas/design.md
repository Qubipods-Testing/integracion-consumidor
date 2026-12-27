# Diseño

## Decisiones

### ADR-01 — HTML sin herramientas

Decisión aprobada: "HTML sin herramientas". Razón aprobada: "Es una sola frase".

Aplicación: un archivo HTML estático, sin CSS, sin JavaScript, sin compilación ni dependencias. El texto negro sobre fondo blanco sale de la presentación por defecto del navegador, porque los estilos están excluidos.

## Arquitectura

HTML estático. El navegador abre `idiomas.html`.

La definición dice además que el Servidor de archivos "entrega la página" (contrato: "API REST") y supone que "la página se abre directo en el navegador". No hay contratos aprobados (`technical.contracts` está vacío), así que este cambio no define ninguna API.

## Plan multi-repo

- Este paquete: `rcmcp-integracion-consumidor`. No depende de otro repositorio.
- `rcmcp-beta-vacio-1203` agrega su propia copia de `idiomas.html` en otro paquete (`req-2026-rcdos-0001-beta-idiomas`).
- Contrato compartido: ninguno. Los repositorios no se llaman entre sí.

## UI

Plataforma: Web. Mockup: [mockup.html](./mockup.html).

La definición asigna la pantalla SCR-01 al sistema `rcmcp-beta-vacio-1203` (`ui.system`) y pide "la misma página" en este repositorio (alcance incluido 2). Por eso esta copia sigue la misma pantalla.

- **SCR-01 — Idiomas** (nueva). Propósito: mostrar "Elige tu idioma". Texto negro sobre fondo blanco, en un encabezado.
- **Flujo:** el visitante (ROLE-01) abre `idiomas.html` y lee la frase. No hay navegación ni diferencias por rol.
- **Componentes:** un encabezado HTML nativo (`h1`). El repositorio no tiene `.ai-stack/design/`: **falta la regla de interfaz y diseño**, así que no se toman tokens ni componentes de ella.
- **Estado "Con la frase":** el único estado aprobado.
- **Cargando / vacío:** no aplican, porque la página es estática y no pide datos.
- **Error:** sin estado propio. Si el archivo no existe o no se entrega, el navegador o el servidor muestran su propio aviso.
- **Referencias visuales:** ninguna.

## Riesgos

| Código | Riesgo | Probabilidad | Impacto | Respuesta | Plan |
|---|---|---|---|---|---|
| RISK-01 | La frase cambia | baja | baja | aceptar | Se corrige el texto |

Además, las dos copias de `idiomas.html` pueden quedar distintas porque viven en repositorios separados. Se controla comparando la frase con BR-01 en cada repositorio.

## Verificación

| Criterio | Verificación |
|---|---|
| AC-01.01.1 | Abrir `idiomas.html` y comparar la pantalla con el mockup |
| BR-01 | Comparar la frase carácter por carácter |
| NFR-01 | Abrir la página en el equipo y confirmar que abre en menos de 1 segundo |

No se agregan archivos de prueba: la definición excluye código y cualquier otro archivo.
