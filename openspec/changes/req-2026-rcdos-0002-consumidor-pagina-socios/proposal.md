## Why
No hay una página que diga "Conoce a los socios" (REQ-2026-RCDOS-0002 · DEF-2026-RCDOS-0002 v1.0.0).

## What Changes
- Crear `socios.html` en la raíz de este repositorio, con un encabezado que dice "Conoce a los socios" (alcance: "La misma página en el repositorio rcmcp-integracion-consumidor").

Resultado esperado: al abrir `socios.html` se lee "Conoce a los socios".

Esta solicitud abarca dos repositorios. Este paquete cubre solo `rcmcp-integracion-consumidor`; la página en `rcmcp-beta-vacio-1203` tiene su propio paquete. Este repositorio no depende de ningún otro.

## Capabilities
### New Capabilities
- `pagina-socios`: página estática de socios.

### Modified Capabilities
- Ninguna.

## Criterios de aceptación
| DERCAS | Criterio | Verificación |
|---|---|---|
| US-01.01 · AC-01.01.1 · BR-01 | Dada la página publicada, cuando abro `socios.html`, leo "Conoce a los socios" | Abrir la página y comparar con `mockup.html` ([escenario](specs/pagina-socios/spec.md)) |
| NFR-01 | La página abre en menos de 1 segundo | Abrirla en el equipo |
| Métrica | La frase se lee completa | Abrir la página y comparar la pantalla |

## Impact
- Una serie (INC-01) y un pull request. Entrega: `socios.html` publicada (EPIC-01).
- Archivo nuevo: `socios.html`.
- Entrega de la página: servidor de archivos local (dependencia a cargo de Luis Prado). No requiere cambios en este repositorio.
- Responsables: Carla Ruiz (negocio y solicitante), Luis Prado (arquitectura y operación).

## Non-goals
- Estilos, código y cualquier otro archivo.
- La página en `rcmcp-beta-vacio-1203` (va en su propio paquete).
