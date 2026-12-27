# Propuesta: Página de idiomas — rcmcp-integracion-consumidor (REQ-2026-RCDOS-0001)

Definición aprobada: DEF-2026-RCDOS-0001 v1.0.0.

Este paquete cubre solo el repositorio `rcmcp-integracion-consumidor` (alcance incluido 2: "La misma página en el repositorio rcmcp-integracion-consumidor"). La página en `rcmcp-beta-vacio-1203` va en su propio paquete (`req-2026-rcdos-0001-beta-idiomas`).

## Por qué

No hay una página que diga "Elige tu idioma".

## Qué cambia

- Se agrega `idiomas.html` en la raíz del repositorio, con un encabezado que dice "Elige tu idioma". Es la misma página que se agrega en `rcmcp-beta-vacio-1203`.
- Sin estilos, sin código y sin otros archivos.

## Capacidades

- `pagina-idiomas` (nueva): EPIC-01 Página de idiomas, US-01.01, BR-01, NFR-01.

## Criterios de aceptación

- AC-01.01.1: dada la página publicada, cuando abro `idiomas.html`, leo "Elige tu idioma". Escenario: [AC-01.01.1](./specs/pagina-idiomas/spec.md).
- BR-01: la frase es exactamente "Elige tu idioma".
- NFR-01: la página abre en menos de 1 segundo.
- Métrica: la frase se lee completa.

## Impacto

- Repositorio `rcmcp-integracion-consumidor`: una serie (INC-01) y un pull request.
- No depende de ningún otro repositorio del plan y no comparte contrato con ellos.
- No toca el cliente de saludo ni ningún otro archivo que ya exista en el repositorio.
- Dependencia: Servidor de archivos local (responsable: Luis Prado).

## Fuera de alcance

Estilos, código y cualquier otro archivo. La página de `rcmcp-beta-vacio-1203` no forma parte de este paquete.
