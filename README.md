# Sistema de Diseño ASCII-First

Monografía fundacional de un sistema de diseño UI/UX basado en ASCII + Referencias Cruzadas para co-diseño Humano–LLM y compilación a Bootstrap/jQuery.

## 🎯 Propósito

Este sistema especifica **flujos de usuario, interactividad, estados y transiciones** (NO solo pantallas bonitas) mediante:

- **ASCII como representación primaria** (texto plano, Git-friendly)
- **Referencias cruzadas clickeables** (modularidad, desfragilización)
- **VS Code + modo INSERT** (editor visual ASCII)
- **Flujo dual Humano→LLM→Humano** (velocidad + formalidad)
- **Compilación a Bootstrap/jQuery** (prototipos ejecutables)
- **Formalmente verificable** (tipos, predicados, Coq-ready)

## 📚 Contenido

### Parte 0: Sistema Compacto
- **00-sistema-compacto.qmd** - Versión densa sin argumentación (lectura rápida ~15 min)

### Parte I: Monografía Fundacional
1. **Introducción** - Contexto, problema, audiencia
2. **Principios** - 6 axiomas fundacionales
3. **Herramientas** - VS Code + modo INSERT como editor visual
4. **Flujo de Trabajo** - Humano(ASCII puro) → LLM(traduce refs) → Humano(revisa)
5. **Modelo Formal** - Tipos, predicados verificables (Coq)
6. **Referencias Cruzadas** - Mecanismo técnico
7. **Notación ASCII** - Macros canónicas
8. **Compilación** - Bootstrap/jQuery
9. **Graphviz DOT** - Lenguaje auxiliar
10. **Artefactos** - Estructura Git
11. **Limitaciones** - Restricciones explícitas
12. **Carácter Fundacional** - Por qué es fundacional

### Parte II: Catálogo de Componentes
0. **Intro** - Organización del catálogo
1. **🔥🔥🔥 Flujos y Estados** - LO MÁS IMPORTANTE (Estados, transiciones, FSM)
2. **Navegación** - Sidebar, Topbar, Breadcrumb
3. **Controles** - Botones, inputs, dropdowns
4. **Contenedores** - Cards, modales, tabs
5. **Datos** - Tablas, listas, feeds
6. **Mensajes** - Alerts, toasts
7. **Patrones** - Composiciones de pantalla

## 🚀 Inicio Rápido

### Prerrequisitos

- [Quarto](https://quarto.org/docs/get-started/) instalado
- [Node.js](https://nodejs.org/) (para gh-pages)
- Git

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/sergioatanacio/ascii-first-ui-compiler.git
cd ascii-first-ui-compiler

# Instalar dependencias
npm install
```

### Comandos Disponibles

```bash
# Renderizar a HTML (genera docs/)
npm run render

# Preview local con hot-reload
npm run preview

# Deploy a GitHub Pages
npm run deploy

# Limpiar archivos generados
npm run clean
```

## 📖 Cómo Usar

### 1. Leer la Monografía

```bash
# Renderizar localmente
npm run render

# Abrir docs/index.html en navegador
# O usar servidor local:
python -m http.server 8000 --directory docs
# Abrir http://localhost:8000
```

### 2. Diseñar Interfaces

**Opción A: ASCII Puro (rápido)**

Usar VS Code con fuente monoespaciada + modo INSERT (tecla `Insert`):

```plaintext
PANTALLA: LOGIN

+---------------------------+
| Email:    [IN: Email...]  |
| Password: [IN: ********]  |
| [BTN:Iniciar Sesión]      |
+---------------------------+
```

**Opción B: ASCII + Referencias (formal)**

```markdown
## Pantalla Login {#sec-login}

\`\`\`plaintext
[Topbar](#def-topbar)

Formulario:
  Email: [Input Texto](#def-input-text)
  Password: [Input Password](#def-input-password)
  [Botón Primario](#def-btn-primary): Iniciar Sesión

Ver reglas: [Validación de Login](#sec-login-validation)
\`\`\`
```

### 3. Compilar a HTML/JS

```bash
# 1. Renderizar especificación a Markdown unificado
npm run render

# 2. Solicitar a LLM (ChatGPT, Claude) que compile:
# "Compila esta especificación a Bootstrap + jQuery.
#  Respeta TODOS los estados y transiciones.
#  Input: unified.md (pegar contenido)"

# 3. Guardar HTML/JS generado en docs/
```

## 🏗️ Estructura del Proyecto

```
proyecto_sistema_design/
├── index.qmd                    # Agregador principal
├── _quarto.yml                  # Configuración Quarto
├── README.md                    # Este archivo
├── .gitignore                   # Ignorar node_modules, .quarto, etc.
├── package.json                 # Scripts npm
│
├── includes/                    # Monografía y componentes
│   ├── 00-sistema-compacto.qmd
│   ├── 01-introduccion.qmd
│   ├── ...
│   ├── 12-caracter-fundacional.qmd
│   └── catalogo/
│       ├── 00-intro.qmd
│       ├── 01-flujos-estados.qmd (🔥 MÁS IMPORTANTE)
│       └── ...
│
└── docs/                        # HTML generado (GitHub Pages)
    ├── index.html
    └── ...
```

## 🌐 Publicar en GitHub Pages

### Primera vez

```bash
# 1. Crear repositorio en GitHub (si no existe)
git remote add origin https://github.com/sergioatanacio/ascii-first-ui-compiler.git

# 2. Push inicial
git push -u origin main

# 3. Configurar GitHub Pages
# GitHub > Settings > Pages > Source: Deploy from branch
# Branch: gh-pages / (root)

# 4. Deploy
npm run deploy
```

### Actualizaciones

```bash
# 1. Editar archivos .qmd

# 2. Commit
git add .
git commit -m "Update: descripción de cambios"

# 3. Deploy (renderiza + publica automáticamente)
npm run deploy
```

## 🔑 Conceptos Clave

### Jerarquía de Importancia

```
🔥🔥🔥 Flujos de usuario + Estados + Transiciones + Interactividad
🔥🔥   Comportamiento + Eventos + Reglas de negocio
🔥     Componentes semánticos
       Presentación visual (delegable a Bootstrap)
```

### Referencias Cruzadas

**Definir:**
```markdown
###### Sidebar {#def-sidebar}

\`\`\`plaintext
+------------------+
| APP              |
+------------------+
| [ Inicio ]       |
| [ Proyectos ] (*)|
+------------------+
\`\`\`
```

**Invocar:**
```markdown
Pantalla: [Sidebar](#def-sidebar)
```

### Flujo Dual

```
1. Humano diseña en ASCII puro (VS Code + INSERT, rápido)
   ↓
2. LLM traduce a ASCII + Referencias (formal, semántico)
   ↓
3. Humano revisa y refina
   ↓
4. Commit en Git
```

## 📋 Ejemplos

Ver catálogo completo en `includes/catalogo/`:

- **Estados y Transiciones**: `01-flujos-estados.qmd`
- **Componentes**: `02-navegacion.qmd` a `06-mensajes.qmd`
- **Patrones de Pantalla**: `07-patrones-pantalla.qmd`

## 🤝 Contribuir

1. Fork del repositorio
2. Crear feature branch: `git checkout -b feature/nueva-seccion`
3. Editar archivos `.qmd`
4. Commit: `git commit -m "Add: nueva sección de X"`
5. Push: `git push origin feature/nueva-seccion`
6. Abrir Pull Request

## 📄 Licencia

ISC

## 🔗 Enlaces

- **GitHub Pages**: https://sergioatanacio.github.io/ascii-first-ui-compiler/
- **Repositorio**: https://github.com/sergioatanacio/ascii-first-ui-compiler
- **Quarto Docs**: https://quarto.org/docs/

## 💡 Filosofía

> "El diseño UI/UX más importante no es visual.
> Lo crítico es especificar flujos, estados, transiciones e interactividad.
> Las pantallas bonitas son importantes, pero delegables.
> El comportamiento es el contrato."

**ASCII-First**: Texto plano, Git-friendly, LLM-friendly, verificable formalmente.

---

**Generado con** [Claude Code](https://claude.com/claude-code)
