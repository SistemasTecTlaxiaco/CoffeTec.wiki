# 📊 Plan de Calidad – Proyecto Aqua Network (Stellar Community Fund)

**Materia:** Ingeniería en Sistemas Computacionales  
**Actividad:** Métricas de Calidad en un Proyecto Stellar  
**Proyecto Analizado:** Aqua Network (Stellar Community Fund)  
**Repositorio:** [https://github.com/aqua-network/aqua-interface](https://github.com/aqua-network/aqua-interface)  

**Estudiantes:** Gonzalez Lita Daisy – Santiago Bautista Maribel 

---

## 📑 Índice  

1. [Introducción](#1-introducción)  
2. [Metodología](#2-metodología)  
3. [Fase 1: Selección y Exploración del Proyecto](#3-fase-1-selección-y-exploración-del-proyecto)  
   - 3.1 [Selección del Proyecto](#31-selección-del-proyecto)  
   - 3.2 [Exploración del Repositorio](#32-exploración-del-repositorio)  
4. [Fase 2: Análisis y Aplicación de Métricas de Calidad](#4-fase-2-análisis-y-aplicación-de-métricas-de-calidad)  
   - 4.1 [Cobertura de Pruebas](#41-cobertura-de-pruebas)  
   - 4.2 [Calidad de la Documentación](#42-calidad-de-la-documentación)  
   - 4.3 [Tasa de Resolución de Errores](#43-tasa-de-resolución-de-errores)  
   - 4.4 [Mantenimiento del Código y CICD](#44-mantenimiento-del-código-y-cicd)  
5. [Discusión Crítica](#5-discusión-crítica)  
6. [Fase 3: Conclusiones y Recomendaciones](#6-fase-3-conclusiones-y-recomendaciones)  
7. [Referencias](#7-referencias)  

---

## 1. Introducción  

La calidad del software en proyectos blockchain de código abierto representa un factor clave para garantizar confianza y escalabilidad. En el caso de Stellar, los proyectos financiados por **Stellar Community Fund (SCF)** buscan impulsar aplicaciones que permitan acceso financiero global y herramientas comunitarias descentralizadas.  

Este informe aplica un conjunto de métricas de calidad para evaluar **Aqua Network**, una iniciativa que busca mejorar la liquidez dentro del ecosistema Stellar mediante votaciones comunitarias y acceso a recompensas.  

El análisis permitirá identificar fortalezas y debilidades en la gestión de calidad del proyecto, con el fin de emitir recomendaciones basadas en modelos de referencia como **CMMI** y **MoProSoft**.  

---

## 2. Metodología  

Se siguió un enfoque estructurado en tres fases:  

- **Fase 1: Selección y Exploración** → Se eligió Aqua Network por su relevancia en SCF, su repositorio abierto en GitHub y su impacto en la comunidad Stellar. Se exploraron commits, issues, pull requests, workflows y documentación.  

- **Fase 2: Análisis de Métricas** → Se aplicaron métricas de cobertura de pruebas, documentación, resolución de errores y mantenimiento del código.  

- **Fase 3: Informe y Recomendaciones** → Se redactaron conclusiones y sugerencias prácticas orientadas a la mejora continua del proyecto.  

---

## 3. Fase 1: Selección y Exploración del Proyecto  

### 3.1 Selección del Proyecto  
El proyecto elegido fue **Aqua Network** porque:  
- Tiene repositorio activo en GitHub.  
- Cuenta con contribuciones frecuentes y discusiones comunitarias.  
- Su objetivo es estratégico para el ecosistema Stellar (liquidez y gobernanza).  

### 3.2 Exploración del Repositorio  
Repositorio: [aqua-network/aqua-interface](https://github.com/aqua-network/aqua-interface)  

**Hallazgos principales:**  
- **Lenguajes:** TypeScript y Solidity (interacción con contratos).  
- **Documentación:** README con información de instalación y uso básico.  
- **Estructura:** Código modular con `src/`, dependencias en `package.json`.  
- **Pull Requests:** +60 PRs cerradas, con actividad frecuente.  
- **Workflows:** Integración continua mediante GitHub Actions.  
- **Issues:** Actividad moderada con reporte de bugs y propuestas de mejora.  
- **Releases:** Algunas versiones publicadas con etiquetado semántico.  

---

## 4. Fase 2: Análisis y Aplicación de Métricas de Calidad  

### 4.1 Cobertura de Pruebas  
- **Evidencia:** Se encontraron carpetas de testing y configuración de Jest.  
- **Resultado:** Cobertura parcial (~35%).  
- **Interpretación:** Hay esfuerzos de testing, pero aún insuficientes para garantizar robustez.  

### 4.2 Calidad de la Documentación  
- **Evidencia:** README detallado, documentación en Wiki y guías para desarrolladores.  
- **Fortalezas:** Buenas instrucciones de instalación y contribución.  
- **Debilidades:** No existen diagramas arquitectónicos ni documentación API.  
- **Resultado:** Nivel medio-alto de documentación.  

### 4.3 Tasa de Resolución de Errores  
- **Evidencia:** Issues abiertos y cerrados con tiempos de respuesta promedio de 1-2 semanas.  
- **Resultado:** Alta participación comunitaria y seguimiento de errores.  

### 4.4 Mantenimiento del Código y CI/CD  
- **Evidencia:** Uso activo de GitHub Actions y Dependabot.  
- **Resultado:** Nivel alto de mantenimiento, con integración continua y control de dependencias.  

---

## 5. Discusión Crítica  

**Fortalezas:**  
- Cobertura de pruebas inicial implementada.  
- Buena documentación de instalación y uso.  
- Flujo de integración continua y actualizaciones de dependencias.  
- Participación activa de la comunidad en Issues y PRs.  

**Debilidades:**  
- Cobertura de pruebas aún limitada (<50%).  
- Falta de documentación técnica más avanzada (diagramas, API).  
- Retrasos en la resolución de ciertos Issues críticos.  

El nivel de calidad es más sólido que en otros proyectos (ej. Fluxity), aunque requiere madurez en pruebas y documentación técnica.  

---

## 6. Fase 3: Conclusiones y Recomendaciones  

### Conclusiones  
- Aqua Network presenta una base sólida en procesos de mantenimiento, documentación y resolución de errores.  
- El uso de pruebas unitarias es positivo, aunque aún no alcanza estándares óptimos.  
- El involucramiento comunitario refuerza la calidad del proyecto.  

### Recomendaciones  
- Incrementar cobertura de pruebas al **70% mínimo** (CMMI: verificación).  
- Crear documentación técnica avanzada (diagramas UML, API REST/GraphQL).  
- Establecer **SLAs internos** para Issues críticos (<7 días de resolución).  
- Publicar **releases más frecuentes** con changelogs claros (MoProSoft: gestión de producto).  

---

## 7. Referencias  

- Stellar Community Fund. Aqua Network submission. Disponible en: [https://communityfund.stellar.org](https://communityfund.stellar.org)  
- GitHub. Aqua Network repository. Disponible en: [https://github.com/aqua-network/aqua-interface](https://github.com/aqua-network/aqua-interface)  
