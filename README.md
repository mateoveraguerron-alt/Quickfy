# Quickfy

**Aplicación de escritorio para docentes de Latinoamérica.** Reúne en un solo lugar la gestión de clases, la planificación y las evaluaciones, con un asistente de IA integrado.

🌐 **Descargar:** [quickfy.app](https://quickfy.app)

> Este repositorio es una vitrina del proyecto. El código fuente es privado.

---

## ¿Qué problema resuelve?

Los docentes manejan notas, asistencia, rúbricas, planificaciones y boletines en herramientas distintas, casi siempre en Excel y Word. Quickfy junta todo en una sola app rápida, que funciona sin internet una vez iniciada la sesión.

## Funciones principales

- **Calificaciones y asistencia** por curso y materia, con importación desde Excel.
- **Rúbricas y estándares curriculares**, vinculados entre sí.
- **QuickPlan:** editor de planificaciones con bloques personalizados, ecuaciones y exportación a PDF y Word.
- **Evaluaciones** con plantillas dinámicas y exportación a PDF y Word.
- **Horario** con integración a Google Calendar.
- **Boletines de calificaciones** en Word.
- **Respaldo y restauración** de datos, y papelera con recuperación.
- **Mell**, asistente de IA que ayuda a crear planificaciones, rúbricas y evaluaciones.

## Mell, el asistente de IA

Mell genera planificaciones, rúbricas y evaluaciones a partir de lo que pide el docente. Por privacidad **no tiene acceso a datos de estudiantes**. La conexión pasa por un servicio propio en Cloudflare Workers, con límites de uso por plan.

## Stack técnico

| Área | Tecnologías |
|---|---|
| Escritorio | Electron |
| Interfaz | React, TypeScript, Tiptap, MathLive, dnd-kit |
| Componentes | Quick-Library, librería propia (Radix y CSS Modules) |
| Datos locales | SQLite |
| Cuentas | Firebase Authentication |
| Backend y nube | Cloudflare Workers, Cloudflare Pages |
| IA | Modelo de lenguaje vía API |
| Herramientas | Git, GitHub, pnpm |

## Decisiones de diseño

- **Offline primero:** los datos viven en SQLite en el equipo del docente.
- **Privacidad:** la IA nunca ve notas ni datos de estudiantes.
- **Sistema de diseño propio:** componentes reutilizables y tokens de color, tipografía y bordes, para que toda la app se vea coherente.

## Estado

En producción, con usuarios reales y en mejora continua. En desarrollo: versión móvil con React Native y Expo.

## Autor

**Mateo Vera** · Desarrollador de software · Guayaquil, Ecuador
[Contacto:mateoveraguerron@gmail.com]


##CAPTURAS DE QUICKFY


<img width="1919" height="1029" alt="Captura de pantalla 2026-12-06 210158" src="https://github.com/user-attachments/assets/e5cac7e2-dda4-47fb-a62a-1ebca3084045" />
<img width="1919" height="1029" alt="Captura de pantalla 2026-12-06 210236" src="https://github.com/user-attachments/assets/d9edb386-97a8-4b5f-87e6-ccb6e3f3829a" />

