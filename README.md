<p align="center">
  <a href="https://www.linkedin.com/in/pablo-montero-garc%C3%ADa-a074b8268/"><img src="assets/header.svg" alt="Pablo Montero, Software Engineer: Backend, Automation, Systems" width="100%"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/pablo-montero-garc%C3%ADa-a074b8268/"><img src="https://img.shields.io/badge/LinkedIn-Pablo%20Montero-0a66c2?style=for-the-badge" alt="LinkedIn"></a>
</p>

Desarrollo software con foco en **backend y automatización**. En **Babel, en el proyecto de ING**, trabajo como **IT Support Engineer**: investigo incidencias en producción, coordino su análisis de causa raíz y automatizo tareas. Por mi cuenta, llevo proyectos desde el código hasta el servidor.

Termino el Grado en Ingeniería Informática y Tecnologías Virtuales en la Universidad Loyola Andalucía: **TFG realizado, con entrega en febrero de 2027**.

> IT Support Engineer in Seville, Spain, with hands-on projects in backend development, automation, Linux services and cloud infrastructure. English B2.

## 🛠️ Proyectos

| Proyecto | Qué he desarrollado | Tecnologías |
|:--|:--|:--|
| **Freqtrade + Kraken**<br><sub>Repositorio privado</sub> | Sistemas de trading sobre Freqtrade: unos 300 commits propios, pipelines de datos, backtesting, validación fuera de muestra, alertas y despliegue continuo. | Python · NumPy · pandas · systemd · Oracle Cloud · GitHub Actions |
| **ShadowSteel Clash**<br><sub>TFG · Repositorio privado</sub> | Videojuego de lucha para Android y Windows, con IA, multijugador en tiempo real y servidor dedicado propio. | Unity 6 · C# · Mirror · Firebase · Node.js · Oracle Cloud |
| **Garaje conectado**<br><sub>En uso diario</sub> | Aplicación web y bot de Telegram para abrir el garaje de la comunidad, con autenticación, aprobación de usuarios e integración con ESP32. Desplegada y utilizada a diario. | Python · Flask · Telegram · ESP32 · Linux · systemd · Tailscale |
| **HomeLab · Dell Wyse**<br><sub>En uso doméstico</sub> | Servicios con Docker Compose, VPN, DNS y filtrado de anuncios, archivos compartidos y monitorización de servidores con alertas por Telegram. | Ubuntu Server · Docker · Tailscale · AdGuard Home · Bash |
| **FitLife**<br><sub>En equipo · [Backend](https://github.com/PabloM03/fitlife_backend) · [App](https://github.com/PabloM03/fitlife_frontend)</sub> | App Android de entrenamiento y nutrición con feed social, y backend desplegado con GitHub Actions. | Java · Android · Servlets · MySQL · Tomcat |
| **Simulación y modelado**<br><sub>Académico</sub> | Simuladores de fluidos SPH y estructuras, algoritmos genéticos y redes neuronales programadas con NumPy. | Python · C# · Unity · MATLAB |

## ⚙️ Tecnologías

![Java](https://img.shields.io/badge/Java-0b1b33?style=flat-square&logo=openjdk&logoColor=36e4f5) ![Python](https://img.shields.io/badge/Python-0b1b33?style=flat-square&logo=python&logoColor=36e4f5) ![Linux](https://img.shields.io/badge/Linux-0b1b33?style=flat-square&logo=linux&logoColor=36e4f5) ![Docker](https://img.shields.io/badge/Docker-0b1b33?style=flat-square&logo=docker&logoColor=36e4f5) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0b1b33?style=flat-square&logo=githubactions&logoColor=36e4f5)

| Área | Herramientas y conocimientos |
|:--|:--|
| **Lenguajes** | Java · Python · C# · SQL · Bash · JavaScript · C++ |
| **Backend y datos** | Spring Boot · Flask · Node.js · REST · WebSocket · MySQL · Oracle Database · Firebase |
| **Sistemas y despliegue** | Linux · Docker · Docker Compose · systemd · cron · Git · GitHub Actions · Oracle Cloud · AWS/S3 · Azure |
| **Operación y calidad** | Análisis de causa raíz · k6 · ServiceNow · Elasticsearch · JUnit |
| **Simulación y cálculo** | NumPy · pandas · MATLAB · Unity · Modelado matemático |
| **Conocimientos de formación** | Kubernetes · Kafka · Arquitectura hexagonal · Scrum |

## 🔎 Más sobre los proyectos

<details>
<summary><strong>HomeLab · Servicios, DNS y operación</strong></summary>

- **Red privada:** Tailscale como VPN, subnet router y exit node.
- **Contenedores:** Docker Compose y Portainer.
- **DNS:** AdGuard Home filtra publicidad y rastreadores en cualquier dispositivo que use el Wyse como DNS, tanto en casa como a través de Tailscale.
- **Servicios:** FileBrowser Quantum, Taildrop y CUPS para archivos e impresión.
- **Supervisión:** Uptime Kuma y Healthchecks.io para el equipo y los servidores de Oracle, con avisos por Telegram.
- **Mantenimiento:** Bash, cron y systemd, registro de cortes, copias nocturnas de configuración y actualizaciones de seguridad.

Proyecto centrado en integrar y mantener servicios con recursos limitados.

</details>

<details>
<summary><strong>ShadowSteel Clash · Desarrollo y alcance del TFG</strong></summary>

Desarrollo en solitario de un juego para Android y Windows, con combate contra IA y multijugador mediante Mirror.

- Servidor dedicado Linux en Oracle Cloud, despliegue con GitHub Actions y servicio systemd.
- Firebase Authentication, Firestore y Cloud Functions en Node.js, integrados por REST.
- Controles táctiles propios, teclado y mando; herramientas y recursos gráficos con Python.
- La memoria recoge **76 ficheros propios de C#, 11.785 líneas y 183 commits hasta octubre de 2026**.
- En una VM de 1 GB de RAM, limitar el servidor a 30 FPS redujo el consumo de CPU en reposo del 103 % al 1,5 %.

El servidor está configurado para hasta 20 conexiones; esto no equivale a una carga validada de 20 jugadores. La memoria documenta pruebas manuales y límites de la autoridad de cliente. La publicación en Google Play sigue pendiente.

</details>

<details>
<summary><strong>Freqtrade + Kraken · Ingeniería y validación</strong></summary>

Fork de Freqtrade desarrollado desde principios de 2025, con IA como copiloto. Mi aportación se concentra en `ops/`, `user_data/strategies/`, configuración y workflows: unos **300 commits y 7.500 líneas propias**, además de scripts de investigación.

- Operación en una VM de Oracle Cloud de alrededor de 1 GB de RAM, con límites y prioridades de memoria por servicio.
- CI/CD con GitHub Actions y rsync, preservando datos de operaciones, secretos e históricos.
- Pipelines de datos, sentimiento y noticias; alertas, informes de salud y web de seguimiento.
- Reconstrucción de históricos oficiales de Kraken, fusión segura y detección de huecos.
- Laboratorio NumPy: backtests de unos 0,3 s frente a 12 s en el flujo anterior, contrastados con el bot.
- Walk-forward, validación fuera de muestra, sesgo de supervivencia, costes, financiación y estabilidad de parámetros.

**Estado en diciembre de 2026:** estrategia inicial en real desde septiembre y pausada en diciembre tras revisar su evidencia; momentum relativo largo/corto en simulación. También documento resultados negativos y descartes. Los backtests no se presentan como rentabilidad real ni como previsiones.

</details>

## 💼 Experiencia y formación

- **IT Support Engineer, Babel (proyecto ING)** · desde septiembre de 2025. Incidencias entre aplicaciones, microservicios e integraciones, reuniones de causa raíz también en inglés, scripting y pruebas de carga con k6.
- **Prácticas en Babel (proyecto ING)** · marzo a septiembre de 2025.
- **Bootcamp de backend con Java y Spring Boot, HelloWorld School** · 2025.
- **Grado en Ingeniería Informática y Tecnologías Virtuales, Universidad Loyola Andalucía** · 2021 a 2027 (previsto).
