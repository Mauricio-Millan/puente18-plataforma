# Puente 18+

Prototipo web para acompañar la transición de adolescentes y jóvenes con enfermedades crónicas desde la atención pediátrica hacia los servicios de adultos. El proyecto fue desarrollado para el desafío **“Puente 18+: rediseñando la transición en salud del paciente pediátrico a adulto”** de la Hackatón INSN San Borja 2026.

La propuesta busca mejorar la continuidad de la atención mediante una experiencia compartida para pacientes, familias y equipos de salud: preparación progresiva, coordinación de la referencia y transferencia de información clínica.

> **Estado del proyecto:** demostración navegable con datos ficticios. No es un sistema clínico, no se conecta a servicios institucionales y no debe utilizarse para decisiones médicas ni con datos personales o de salud reales.

## Funcionalidades demostrativas

- **Perfil pediatra/gestor:** tablero de transición, evaluación de preparación, resumen clínico, selección de hospital receptor, bitácora e ingesta documental.
- **Perfil médico de adultos:** pacientes referidos, visualización demostrativa del acceso al expediente y asistente clínico con respuestas predefinidas.
- **Perfil paciente:** interfaz móvil demostrativa con QR, avance de preparación, datos de salud, documentos, registro de accesos, línea de tiempo y asistentes.
- **Referencia:** mapa de hospitales receptores y selección de destino.
- **Ingesta documental:** selección de plantillas de ejemplo o carga local de un archivo para simular el flujo de OCR y revisión.
- **Resumen clínico:** formulario organizado en secciones y vista imprimible de demostración.

## Tecnologías

- HTML, CSS y JavaScript en un único archivo: [`index.html`](index.html).
- Tailwind CSS cargado desde CDN.
- Leaflet y OpenStreetMap para el mapa.
- Google Fonts y Font Awesome para tipografía e iconografía.

No hay backend ni proceso de compilación. Se requiere conexión a internet para cargar las dependencias externas y los mosaicos del mapa.

## Cómo ejecutar

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Mauricio-Millan/puente18-plataforma.git
   cd puente18-plataforma
   ```

2. Inicia un servidor web local desde la carpeta del proyecto. Por ejemplo, con Python en Windows:

   ```powershell
   py -m http.server 8000
   ```

3. Abre [http://localhost:8000](http://localhost:8000) en el navegador.

También puedes abrir `index.html` directamente, aunque un servidor local suele ofrecer una experiencia más consistente.

## Acceso a los perfiles de demostración

Usa la contraseña `123` con cualquiera de estas cuentas de muestra:

| Perfil | Usuario | Requisito adicional |
| --- | --- | --- |
| Pediatra / gestor | `PED123456` | Ninguno |
| Médico de adultos | `M123456` | Ninguno |
| Paciente | `P123456` | Código de responsable: `R123456` |

Estas credenciales están incorporadas en el código únicamente para facilitar la demostración. **No representan autenticación real ni deben reutilizarse en un despliegue.**

## Estructura del repositorio

```text
.
├── index.html
├── README.md
└── Documentacion Desafio/
    └── desafio-01-puente-18.pdf
```

## Alcance y limitaciones

Las interacciones del prototipo ilustran flujos posibles, pero no constituyen operaciones reales:

- Los datos son estáticos o se mantienen solo en memoria durante la sesión; no hay base de datos ni persistencia entre sesiones.
- El QR, la autenticación, el consentimiento, la autorización temporal y la auditoría son simulados.
- El OCR no extrae texto de archivos cargados; las plantillas muestran texto de ejemplo.
- Los asistentes utilizan respuestas predefinidas; no consultan un modelo, un RAG ni una historia clínica.
- Guardar el resumen o confirmar una referencia no envía ni registra información en un sistema institucional.
- La evaluación de preparación y el tablero contienen datos demostrativos y no están sincronizados como un flujo de trabajo real.

Antes de una implementación productiva, se necesitarían, entre otros elementos, un backend, autenticación y autorización seguras, persistencia, integraciones clínicas, controles de privacidad, auditoría verificable y validación institucional y clínica.

## Desafío

El documento del desafío está en [`Documentacion Desafio/desafio-01-puente-18.pdf`](Documentacion%20Desafio/desafio-01-puente-18.pdf).
