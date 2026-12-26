&lt;!-- Encabezado --&gt;
&lt;h1 align="center"&gt;¡Hola! 👋 Soy Pedro Julian Tavera Cortez&lt;/h1&gt;
&lt;h3 align="center"&gt;Desarrollador Full Stack | Análisis de rendimiento y despliegue con Docker & Kubernetes&lt;/h3&gt;

&lt;p align="center"&gt;
  &lt;a href="https://github.com/invotiris"&gt;
    &lt;img src="https://img.shields.io/badge/GitHub-invotiris-181717?style=for-the-badge&logo=github" alt="GitHub"&gt;
  &lt;/a&gt;
  &lt;!-- ✏️ Agrega tu LinkedIn y correo --&gt;
  &lt;a href="https://www.linkedin.com/in/TU-USUARIO"&gt;
    &lt;img src="https://img.shields.io/badge/LinkedIn-TU--USUARIO-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"&gt;
  &lt;/a&gt;
  &lt;a href="mailto:TU-CORREO@ejemplo.com"&gt;
    &lt;img src="https://img.shields.io/badge/Email-Contáctame-EA4335?style=for-the-badge&logo=gmail" alt="Email"&gt;
  &lt;/a&gt;
&lt;/p&gt;

---

## 🚀 Sobre mí

Soy desarrollador de software **Full Stack** apasionado por construir aplicaciones web completas y entender cómo se comportan en producción: desde interfaces intuitivas hasta la infraestructura que las soporta.

- 👨‍💻 Especialización en **Frontend y Backend** con JavaScript.
- 🐳 Experiencia en **despliegue y orquestación** de aplicaciones con Docker y Kubernetes.
- 📊 Análisis de **rendimiento, escalabilidad y eficiencia** de aplicaciones bajo distintas cargas.
- 🤝 Experiencia en **proyectos colaborativos** con Git y GitHub.
- 📚 Comprometido con el **aprendizaje continuo**.

---

## ⭐ Proyecto destacado

### 📊 [Análisis del comportamiento de aplicaciones](https://github.com/invotiris/comportamiento-aplicaciones)

&gt; 🔬 **Proyecto individual** — Análisis comparativo del rendimiento de la aplicación **Covagro SII** desplegada bajo **Docker Compose vs Kubernetes**, variando el número de réplicas y nodos, para medir el impacto real del entorno de despliegue.

El objetivo es observar y cuantificar métricas clave como el **tiempo medio de respuesta** y el **throughput** bajo diferentes cargas, y extraer conclusiones sobre la **escalabilidad y eficiencia** de la aplicación.

**Arquitectura del estudio:**

┌─────────────────────────────────────────────────────────┐
│                 JMeter (carga sintética)                │
└──────────────┬──────────────────────────┬───────────────┘
│                          │
┌─────────▼──────────┐    ┌──────────▼──────────┐
│   Docker Compose   │    │    Kubernetes       │
│   (1 máquina)      │    │  kind: 1 y 2 nodos  │
└─────────┬──────────┘    │  réplicas: 1, 2, 3 │
│               └──────────┬──────────┘
┌─────────▼──────────────────────────▼──────────┐
│        API Django REST + React/Vite (Nginx)   │
└───────────────────────┬───────────────────────┘
│
┌─────────────▼──────────────┐
│  Jupyter: análisis y       │
│  conclusiones comparativas │
└────────────────────────────┘


**Lo que hice:**

- 🐳 Containericé una aplicación real (**API Django REST** + **frontend React/Vite** servido con **Nginx**).
- ☸️ Desplegué en **Kubernetes con kind**, configurando clusters de **1 y 2 nodos** y escalando entre **1, 2 y 3 réplicas**.
- ⚖️ Ejecuté **planes de carga en JMeter** sobre cada escenario para medir tiempo de respuesta y throughput.
- 📓 Analicé los resultados en un **notebook de Jupyter**, generando tablas, gráficos y conclusiones sobre escalabilidad y eficiencia.
- 🧪 **Escenarios probados:** Docker Compose / Kubernetes 1 nodo / Kubernetes 2 nodos × 1, 2 y 3 réplicas.

`Tecnologías:` Docker · Docker Compose · Kubernetes (kind) · Django REST Framework · React/Vite · Nginx · JMeter · Jupyter Notebook

---

## 📂 Otros proyectos

### 🗓️ SmartBooking — Plataforma de reservas
> Sistema de reservas desarrollado en equipo.

- 🔐 Desarrollo del módulo de **autenticación** (frontend + backend).
- 📝 Implementación del **registro de usuarios (Sign Up)** e **inicio de sesión (Login)**.

### 🌱 Ecomarket — Plataforma de comercio electrónico
> Proyecto colaborativo de e-commerce Full Stack.

- ⚙️ Desarrollo **Full Stack** del módulo de autenticación.
- 🎨 Interfaces de registro e inicio de sesión + lógica de autenticación en el backend.

### 🌾 Covagro — Sitio web para microempresa agrícola
> Aplicación web para una microempresa de insumos agrícolas.
> *(Base de mi proyecto de análisis de rendimiento: la misma app desplegada y sometida a carga.)*

---

## 🛠️ Tecnologías y herramientas

**Lenguajes y Frontend**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django%20REST-092E20?style=for-the-badge&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

**DevOps y despliegue**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

**Testing y análisis**

![JMeter](https://img.shields.io/badge/JMeter-D22128?style=for-the-badge&logo=apachejmeter&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Herramientas**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📈 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=invotiris&show_icons=true&theme=tokyonight&hide_border=true" alt="Estadísticas de GitHub">
</p>
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=invotiris&layout=compact&theme=tokyonight&hide_border=true" alt="Lenguajes más usados">
</p>

---

## 📫 Conecta conmigo

<p align="center">
  💼 ¿Buscas a alguien que no solo desarrolle, sino que también mida y optimice cómo se comporta tu aplicación? <b>¡Hablemos!</b><br><br>
  <a href="https://github.com/invotiris"><img src="https://img.shields.io/badge/GitHub-@invotiris-181717?style=for-the-badge&logo=github"></a>
</p>

<p align="center">
  <i>"Medir es la única forma de saber si algo realmente escala."</i> 📊
</p>
