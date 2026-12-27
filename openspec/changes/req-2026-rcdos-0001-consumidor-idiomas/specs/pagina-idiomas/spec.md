## ADDED Requirements

### Requirement: Página de idiomas
El repositorio SHALL contener `idiomas.html` en su raíz, una página HTML estática con un encabezado cuyo texto es exactamente "Elige tu idioma" (BR-01), sin estilos ni código.

#### Scenario: AC-01.01.1 — Leer "Elige tu idioma"
- **GIVEN** la página publicada
- **WHEN** abro `idiomas.html`
- **THEN** leo "Elige tu idioma"

### Requirement: Tiempo de apertura
La página SHALL abrir en menos de 1 segundo (NFR-01).

#### Scenario: Abrir la página en el equipo
- **GIVEN** `idiomas.html` disponible en el equipo
- **WHEN** se abre en el navegador
- **THEN** la frase se lee completa en menos de 1 segundo
