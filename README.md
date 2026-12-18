# Rocco Agustín Macías Cadaviz

**Desarrollador de software e IA · Automatización · Claude Code**  
Estudiante de 2.º año de Ingeniería en Sistemas (UTN FRRe) · Resistencia, Chaco, Argentina · Disponible para trabajo remoto

Construyo software a medida para negocios reales trabajando con IA (Claude Code) como herramienta principal de desarrollo:
desde sistemas de producción para una fábrica hasta asistentes de voz, dashboards comerciales y servidores MCP.

---

## Proyectos

### 🪟 Optimizador de cortes de aluminio y vidrio — *freelance, fábrica de aberturas*
Sistema local para Windows que calcula el mejor aprovechamiento de perfiles de aluminio y planchas de vidrio,
genera las instrucciones de corte para el operario y arma el presupuesto para el cliente.
- Optimizador de aluminio (heurística + método exacto con **OR-Tools**) y de vidrio, cada uno con un **validador independiente**.
- Diseños de aberturas con dibujo a escala, órdenes con reglas versionadas y planes bloqueables.
- Costos (kg de aluminio, m² de vidrio, accesorios, margen) y **presupuesto en PDF** con el dibujo de cada abertura.
- Instalación, respaldo, restauración y migraciones de base seguras con un doble clic.
- **375 pruebas automatizadas** (pytest). Versión 0.14 en uso en la fábrica.

`Python` `FastAPI/Uvicorn` `SQLite` `OR-Tools` `pytest` `HTML/JS` `PDF/CSV`

### 🧠 JARVIS — memoria persistente y servidor MCP para Claude Code
Herramienta propia para que Claude Code recuerde contexto entre sesiones y proyectos.
- **Servidor MCP con 19 herramientas** (proyectos, tareas, decisiones, búsqueda de memoria, handoffs).
- Búsqueda de texto completo con **SQLite FTS5**; resumen de contexto compacto por proyecto (~600 tokens).
- **Hooks** de Claude Code (SessionStart, Stop, SessionEnd) y skills propias.
- Dashboard local con medición real del uso de tokens leída de los registros de Claude Code.
- Solo biblioteca estándar de Python, sin dependencias.

`Python 3.12` `SQLite FTS5` `MCP` `Claude Code hooks & skills` `HTML/CSS/JS`

### 🍽️ Mesa IA — asistente de voz para tomar pedidos en restaurantes (prototipo)
Aparato de mesa con **ESP32-S3** que toma pedidos por voz, conectado al sistema del local.
- Voz → texto → **LLM (Groq)** → texto → voz, con funciones propias para consultar el menú y cargar pedidos.
- Sistema web del restaurante: menú público, **QR por mesa**, caja para el personal y panel de administración.
- Simulador 3D en el navegador para probarlo sin hardware.

`ESP32-S3` `LLM / function calling` `Python` `HTML/JS` `IoT`

### 📊 Hub comercial para una distribuidora de alimentos — *freelance*
Aplicación web de gestión comercial para el equipo de ventas.
- Leads, tareas, catálogo, promociones, cuenta corriente, calendario, gastos, metas y mapa de territorio.
- **Asistente de IA integrado** con modelo local (Ollama) para análisis y consultas.

`JavaScript` `HTML/CSS` `Ollama (LLM local)` `Persistencia local`

### 🚗 Webs y publicador de vehículos para concesionarias — *freelance*
- Sitio web para una agencia multimarca: stock filtrable por tipo, marca y presupuesto, y consulta directa por WhatsApp.
- Prototipo de **publicador multicanal** de vehículos: una carga → Mercado Libre, Instagram, catálogo de WhatsApp y Marketplace, con varias sucursales y roles.
- Propuestas comerciales y presupuestos para clientes.

`HTML/CSS/JS` `UX` `Integraciones` `Propuestas a clientes`

---

## Experiencia
- **Desarrollador freelance de software e IA** — 2026 · proyectos de arriba para clientes de Resistencia, Chaco.
- **Editor de video freelance** — 2023.

## Herramientas
**IA:** Claude Code, MCP, agentes y function calling, LLMs (Groq, Ollama) · **Lenguajes:** Python, JavaScript, HTML/CSS, SQL ·
**Datos:** SQLite · **Otros:** OR-Tools, pytest, Git, ESP32 · **Idiomas:** español nativo, inglés inicial

## Contacto
- LinkedIn: [rocco-agustin-macias-cadaviz](https://www.linkedin.com/in/rocco-agustin-macias-cadaviz-302141279/)
- GitHub: [@roccomacias](https://github.com/roccomacias)
