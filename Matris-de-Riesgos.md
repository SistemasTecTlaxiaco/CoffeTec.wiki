# Matriz de Riesgos – Coffee Tec DApp
Alumnas: 
* Gonzalez Lita Daisy - 22620056
* Santiago Bautista Maribel - 22620262

Este documento contiene los riesgos identificados para la DApp de Coffee Tec, su clasificación en la matriz de **Impacto vs. Probabilidad** y las estrategias de respuesta correspondientes.

## Leyenda de Niveles de Riesgo
- 🔴 Crítico: Alto impacto y alta probabilidad  
- 🟠 Alto: Alto impacto con media probabilidad o medio impacto con alta probabilidad  
- 🟡 Medio: Medio impacto y media probabilidad  
- 🟢 Bajo: Bajo impacto o baja probabilidad  

## Tabla de Riesgos

| Riesgo                                     | Probabilidad | Impacto | Nivel      | Estrategia de Respuesta                                                                                                            |
| ------------------------------------------ | ------------ | ------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Ataque de contratos inteligentes           | Alta         | Alta    | 🔴 Crítico | Mitigación preventiva: auditorías de smart contracts, pruebas exhaustivas en testnet, uso de herramientas de análisis de seguridad |
| Pérdida de fondos por errores de código    | Media        | Alta    | 🟠 Alto    | Revisiones de código, tests unitarios y de integración, límites de transacción, wallets multi-signature                            |
| Fallas en la integración blockchain        | Media        | Media   | 🟡 Medio   | Pruebas en testnet, monitoreo de transacciones, logs de errores                                                                    |
| Pérdida de datos de clientes               | Media        | Alta    | 🟠 Alto    | Cifrado de datos, cumplimiento de normativas, backups regulares                                                                    |
| Interrupción del servicio por alta demanda | Media        | Media   | 🟡 Medio   | Escalabilidad y balanceo de carga, monitoreo continuo, alertas automáticas                                                         |
| Errores en pagos o recompensas             | Baja         | Alta    | 🟠 Alto    | Validación de pagos, pruebas de flujo completo, registro de transacciones                                                          |
| Robo de credenciales                       | Media        | Alta    | 🟠 Alto    | Autenticación segura (Metamask/OAuth/2FA), educación de usuarios sobre phishing                                                    |
| Malentendidos legales sobre tokens         | Baja         | Media   | 🟡 Medio   | Asesoría legal, revisión de regulaciones de tokens y recompensas                                                                   |
| Dependencia de APIs externas               | Media        | Media   | 🟡 Medio   | Redundancia de servicios, manejo de errores, monitoreo constante                                                                   |
| Bugs en la interfaz de usuario             | Alta         | Media   | 🟠 Alto    | Pruebas UI/UX, beta testing, retroalimentación de usuarios                                                                         |

## Estrategias de Respuesta

- **Mitigar:** Reducir probabilidad o impacto mediante controles preventivos y correctivos.  
- **Evitar:** Cambiar procesos o diseño para eliminar el riesgo.  
- **Aceptar:** Riesgo bajo que se monitorea sin intervención directa.  
- **Transferir:** Pasar el riesgo a terceros (por ejemplo, aseguradoras o servicios externos confiables).

---

> Este documento debe mantenerse actualizado a medida que se identifiquen nuevos riesgos o se implementen estrategias de mitigación.
