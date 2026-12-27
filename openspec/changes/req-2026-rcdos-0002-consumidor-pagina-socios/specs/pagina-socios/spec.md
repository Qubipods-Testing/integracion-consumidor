## ADDED Requirements

### Requirement: Página de socios
El repositorio SHALL contener `socios.html` en su raíz, una página HTML estática con un encabezado cuyo texto es exactamente "Conoce a los socios" (BR-01), sin estilos ni código.

#### Scenario: AC-01.01.1 — Leer "Conoce a los socios"
- **GIVEN** la página publicada
- **WHEN** abro `socios.html`
- **THEN** leo "Conoce a los socios"

### Requirement: Tiempo de apertura
La página SHALL abrir en menos de 1 segundo (NFR-01).

#### Scenario: Abrir la página en el equipo
- **GIVEN** `socios.html` disponible en el equipo
- **WHEN** se abre en el navegador
- **THEN** la frase se lee completa en menos de 1 segundo
