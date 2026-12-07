# ECORESCUE — SCI / ICS International

## Español
Prototipo independiente para demostraciones y ejercicios con organismos de rescate y respuesta humanitaria. La interfaz permite cambiar de español a inglés sin recargar el tablero. El código conserva la estructura operativa del prototipo de origen y no utiliza su marca ni su servidor.

**Funciones incluidas:** organización del incidente, asignación de personal y grupos, pizarra con símbolos y plano de fondo, mapa de posiciones introducidas manualmente, objetivos y tácticas, registro de pacientes, bitácora, fotografías, exportación/importación JSON e impresión. El rastreador GPS del teléfono permite obtener coordenadas y copiarlas o compartirlas voluntariamente. Los enlaces NFC no autentican usuarios y no activan seguimiento automático remoto.

**Inicio:** abrir `index.html` en un navegador moderno o publicar esta carpeta mediante HTTPS. ES/EN seleccionan el idioma. Las bibliotecas Tailwind y Leaflet y los mapas OpenStreetMap requieren internet; geolocalización y portapapeles dependen del navegador y de un contexto seguro. Utilizar únicamente datos ficticios en demostraciones. La aplicación no es un formulario oficial certificado.

**Pendiente:** pruebas funcionales completas de escritorio y móvil, validación de importación/exportación, traducción de mensajes secundarios y revisión de formularios SCI/ICS según cada entidad. Antes de cualquier uso real, implementar un servidor independiente con autenticación, permisos por incidente, consentimiento de geolocalización, retención de datos y auditoría; validar seguridad, continuidad operativa y protección de información sanitaria. No utilizar como único sistema de respuesta.

## English
Independent demonstration prototype for rescue and humanitarian response organizations. Switch between Spanish and English in the same board. The original institutional branding and backend are not used.

**Included:** incident organization, personnel and groups, tactical board with symbols and background plans, manually entered map positions, objectives and tactics, patient register, activity log, photos, JSON import/export and printing. The mobile GPS tracker retrieves coordinates for voluntary copying or sharing. NFC links are not authentication credentials; automatic remote tracking is disabled.

**Getting started:** open `index.html` in a modern browser or host the folder over HTTPS. Select ES/EN. Tailwind, Leaflet and OpenStreetMap tiles require connectivity; GPS and clipboard depend on browser security requirements. Use fictional data for demonstrations only. This is not a certified official ICS form.

**Outstanding:** complete desktop/mobile functional tests, import/export validation, secondary message translation, and review against each organization's forms. Real deployment requires a separate secure backend, incident-level authorization, location consent, data retention and audit controls, privacy/security and operational validation. Do not rely on this as the sole emergency response system.

## Change record
- 2026-12-07: independent neutral branding and bilingual UI; original backend removed; manual location entry and local GPS sharing; JavaScript syntax checks passed. End-to-end browser testing and public deployment not verified.
- Original repository left unchanged.
