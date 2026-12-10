# BioTrace · Web

[![CI](https://github.com/SrMartiinii/biotrace-web/actions/workflows/ci.yml/badge.svg)](https://github.com/SrMartiinii/biotrace-web/actions/workflows/ci.yml)

Interfaz web de **BioTrace**, un sistema que detecta valores críticos en resultados de laboratorio y avisa al personal sanitario.

Este repositorio es el frontend. La API (Java 21 · Spring Boot 4 · MySQL · JWT) está en [biotrace-api](https://github.com/SrMartiinii/biotrace-api).

![Alertas pendientes](docs/capturas/02-alertas.jpg)

## Qué hace

Cuando a un paciente se le hace una analítica, la mayoría de valores son normales, pero alguno puede ser tan extremo que supone un riesgo vital (un potasio disparado puede provocar una arritmia en horas). La API revisa cada resultado contra los rangos de su prueba y genera una alerta clasificada por gravedad. Esta web es donde el personal las ve y las atiende:

- **Inicio de sesión** contra la API, con el token guardado en el navegador y cierre de sesión automático si caduca.
- **Alertas pendientes** ordenadas por gravedad (crítico, alto, bajo), con paciente, número de historia, valor medido y su rango normal al lado, para que se vea de un vistazo cuánto se desvía.
- **Atender una alerta**: marcarla como revisada o descartarla (por ejemplo, una muestra hemolizada). Sale de la lista al momento.

| Acceso | Alertas |
| --- | --- |
| ![Login](docs/capturas/01-login.jpg) | ![Alertas](docs/capturas/02-alertas.jpg) |

Las capturas muestran los datos de ejemplo del perfil `demo` de la API.

## Stack

| | |
| --- | --- |
| Framework | React 19 + TypeScript + Vite |
| Estilos | Tailwind CSS 4 + componentes shadcn/ui |
| Rutas | React Router 7, con ruta protegida para el panel |
| Datos | `fetch` con un cliente propio (`src/lib/api.ts`) que añade el token y trata los 401 |
| Calidad | oxlint + chequeo de tipos en el build, en CI con GitHub Actions |

## Estructura

```
src/
├── context/AuthContext.tsx      sesión: usuario, login y logout
├── components/ProtectedRoute.tsx  redirige al login si no hay sesión
├── lib/api.ts                   cliente HTTP con el token JWT
├── pages/Login.tsx              acceso
├── pages/Dashboard.tsx          tabla de alertas pendientes
└── types.ts                     tipos de las respuestas de la API
```

## Puesta en marcha

Necesitas la API corriendo. Lo más rápido es arrancarla con datos de ejemplo (ver [biotrace-api](https://github.com/SrMartiinii/biotrace-api#datos-de-demo)):

```bash
SPRING_PROFILES_ACTIVE=demo ./mvnw spring-boot:run
```

Y después la web:

```bash
npm install
npm run dev
```

Abre `http://localhost:5173` y entra con `enfermera` / `demo1234` (o `admin` / `demo1234`).

Si la API no está en `http://localhost:8080`, copia `.env.example` a `.env` y cambia `VITE_API_URL`.

## Pendiente

- Histórico de alertas ya atendidas (la API ya expone `GET /api/alerts/reviewed`).
- Vista de resultados por paciente y gestión de pacientes y rangos para el rol `ADMIN`.
