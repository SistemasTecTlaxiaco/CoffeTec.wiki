# 📋 Plan de Calidad – Proyecto Aqua Network (Stellar Community Fund)

**Materia:** Ingeniería en Sistemas Computacionales  
**Actividad:** Plan de Calidad basado en métricas recientes  
**Proyecto Analizado:** Aqua Network (Stellar Community Fund)  
**Repositorio:** [https://github.com/aqua-network/aqua-interface](https://github.com/aqua-network/aqua-interface)  

**Estudiantes:** Gonzalez Lita Daisy – Santiago Bautista Maribel  

---

## 1. Objetivo del Plan de Calidad  

El presente plan de calidad busca establecer lineamientos y estrategias para mejorar la confiabilidad, mantenibilidad y escalabilidad del proyecto **Aqua Network**. Se fundamenta en las métricas de calidad más recientes obtenidas del análisis del repositorio en GitHub, alineándose con modelos de referencia como **CMMI** y **MoProSoft**.  

---

## 2. Alcance  

Este plan aplica a todas las actividades de desarrollo, mantenimiento y colaboración del proyecto Aqua Network. Se centra en:  
- Pruebas y verificación del software.  
- Documentación técnica y de usuario.  
- Mantenimiento continuo e integración.  
- Gestión de errores y retroalimentación comunitaria.  

---

## 3. Métricas de Calidad y Estado Actual  

| Métrica                         | Evidencia encontrada                                                                 | Resultado actual                  | Nivel de madurez |
|--------------------------------|--------------------------------------------------------------------------------------|----------------------------------|------------------|
| **Cobertura de Pruebas**       | Uso de Jest con test unitarios (~35%)                                                | Parcial, insuficiente para robustez | Medio-bajo |
| **Documentación**              | README detallado y Wiki; sin diagramas ni docs de API                                | Media-alta (útil pero incompleta) | Medio |
| **Resolución de Errores**      | Issues atendidos en 1-2 semanas, participación comunitaria moderada                  | Buen nivel de respuesta            | Medio-alto |
| **Mantenimiento del Código / CI/CD** | GitHub Actions activo, Dependabot, +60 PRs cerradas                               | Flujo de integración sólido        | Alto |

---

## 4. Estrategia de Calidad  

### 4.1 Pruebas de Software  
- **Objetivo:** Elevar la cobertura de pruebas del 35% al 70% en 6 meses.  
- **Acciones:**  
  - Implementar pruebas unitarias y de integración con Jest/Mocha.  
  - Agregar reportes de cobertura automatizados (Coveralls o Codecov).  
  - Establecer un umbral mínimo de cobertura del 60% para integrar PRs.  

### 4.2 Documentación  
- **Objetivo:** Mejorar la documentación técnica para desarrolladores y usuarios.  
- **Acciones:**  
  - Crear un `CONTRIBUTING.md` para guiar a nuevos colaboradores.  
  - Elaborar diagramas de arquitectura y flujo de datos (UML).  
  - Documentar APIs en OpenAPI/Swagger.  
  - Mantener una Wiki con guías de instalación avanzada.  

### 4.3 Gestión de Errores y Comunidad  
- **Objetivo:** Reducir el tiempo de resolución de Issues críticos a menos de 7 días.  
- **Acciones:**  
  - Clasificar Issues por criticidad (alta, media, baja).  
  - Crear etiquetas (`bug`, `enhancement`, `help wanted`).  
  - Implementar un SLA interno para resolución.  
  - Fomentar retroalimentación comunitaria mediante discusiones y foros.  

### 4.4 Mantenimiento del Código y CI/CD  
- **Objetivo:** Mantener un flujo de integración continua confiable.  
- **Acciones:**  
  - Continuar con Dependabot para actualización de dependencias.  
  - Configurar pipelines que incluyan pruebas + linting + build.  
  - Establecer **releases semánticas** con changelogs automáticos.  
  - Realizar auditorías de seguridad en dependencias con GitHub Security.  

---

## 5. Roles y Responsabilidades  

| Rol                      | Responsabilidad principal                                        |
|---------------------------|-----------------------------------------------------------------|
| **Desarrolladores**      | Implementación de pruebas, actualización de código y documentación. |
| **Mantenedores**         | Revisión de PRs, seguimiento de Issues, aplicación de SLA.       |
| **Comunidad**            | Reporte de errores, sugerencias de mejora, contribuciones.       |
| **Equipo de QA**         | Validación de cobertura de pruebas y cumplimiento de estándares. |

---

## 6. Recomendaciones Finales  

- Priorizar pruebas unitarias e integración continua como requisito para merges.  
- Aumentar la participación de la comunidad con guías de contribución claras.  
- Generar **releases frecuentes** con changelogs para mayor transparencia.  
- Documentar arquitectura y APIs para facilitar mantenibilidad y escalabilidad.  

---

## 7. Referencias  

- Stellar Community Fund. Aqua Network submission. Disponible en: [https://communityfund.stellar.org](https://communityfund.stellar.org)  
- GitHub. Aqua Network repository. Disponible en: [https://github.com/aqua-network/aqua-interface](https://github.com/aqua-network/aqua-interface)  
