# Laboratorio de gestión de vulnerabilidades con Wazuh

**Detección → análisis → remediación → verificación** de una vulnerabilidad en un equipo con Windows 11.

## 1. Descripción del proyecto

Este laboratorio documenta un caso práctico de gestión de vulnerabilidades mediante Wazuh. El objetivo fue identificar un hallazgo crítico, investigar la información pública de la vulnerabilidad, actualizar el software afectado y evaluar el resultado desde el panel de monitorización.

**Resultado observado:** después de actualizar Wireshark de la versión **4.6.2** a la **5.0.1**, el inventario de Wazuh pasó de **344 a 234 hallazgos de vulnerabilidad** y de **1 a 0 hallazgos críticos**.

## 2. Entorno del laboratorio

| Componente | Función |
|---|---|
| Wazuh 5.0.0 | Plataforma de monitorización y detección de vulnerabilidades |
| Servidor Wazuh | Ubuntu Linux en VirtualBox |
| Equipo monitorizado | Windows 11 Pro |
| Agente Wazuh 5.0.0 | Recopilación de información del equipo |
| Wireshark 4.6.2 | Versión instalada al detectar el hallazgo |
| Wireshark 5.0.1 | Versión instalada tras la actualización |
| Wazuh CTI y NVD | Fuentes consultadas para analizar la vulnerabilidad |

## 3. Detección de la vulnerabilidad

El **28 de diciembre de 2026**, el módulo **Vulnerability Detection** de Wazuh identificó **CVE-2026-76886** en el equipo Windows 11, asociado a **Wireshark 4.6.2 x64**. El registro indicaba una severidad **crítica** y una puntuación **CVSS v3.1 de 9.8**.

La detección relacionó la versión de software inventariada con información sobre vulnerabilidades conocidas.

![Detección de la vulnerabilidad en Wazuh](screenshots/01-wazuh-detection.png)

![Detalles del hallazgo en Wazuh](screenshots/02-vulnerability-details.png)

## 4. Análisis de la vulnerabilidad

| Campo                              | Información registrada                                          |
| ---------------------------------- | --------------------------------------------------------------- |
| Identificador                      | CVE-2026-76886                                                  |
| Severidad                          | Crítica                                                         |
| CVSS v3.1                          | 9.8                                                             |
| Debilidad asociada                 | CWE-122: desbordamiento de búfer (*heap-based buffer overflow*) |
| Componente                         | Disector del protocolo C12.22 de Wireshark                      |
| Impacto descrito                   | Posible denegación de servicio por fallo del disector           |
| Vector de ataque indicado          | Red                                                             |
| Complejidad indicada               | Baja                                                            |
| Versiones afectadas de la rama 4.4 | Desde 4.4.0 hasta antes de 4.4.18                               |
| Versiones afectadas de la rama 4.6 | Desde 4.6.0 hasta antes de 4.6.8                                |
| Versiones corregidas indicadas     | 4.4.18 y 4.6.8, respectivamente                                 |

**Interpretación:** el CVSS indica impacto alto en confidencialidad, integridad y disponibilidad, pero la descripción del fallo solo menciona denegación de servicio. Por ello, la evaluación del riesgo debe considerar tanto la puntuación como el comportamiento descrito y el contexto de uso.

**Contexto del laboratorio:** Wireshark analiza tráfico de red y archivos de captura.

Fuentes y evidencias consultadas:

- [Ficha de Wazuh CTI](https://cti.wazuh.com/vulnerabilities/cves/CVE-2026-76886) · [Captura](screenshots/03-wazuh-cti.png)
- [Ficha de NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-76886) · [Captura](screenshots/04-nvd-analysis.png)

## 5. Remediación

Se actualizó Wireshark de la versión **4.6.2** a la **5.0.1**. La versión anterior estaba dentro del intervalo afectado documentado para la rama 4.6.

**Antes de actualizar: Wireshark 4.6.2**

![Versión de Wireshark antes de actualizar](screenshots/05-wireshark-before.png)

**Después de actualizar: Wireshark 5.0.1**

![Versión de Wireshark después de actualizar](screenshots/06-wireshark-after.png)

## 6. Verificación de resultados

Tras la actualización y la sincronización posterior del inventario, el panel general de Wazuh mostró:

| Severidad | Antes | Después | Variación |
|---|---:|---:|---:|
| Crítica | 1 | 0 | −1 |
| Alta | 217 | 186 | −31 |
| Media | 122 | 45 | −77 |
| Baja | 4 | 3 | −1 |
| **Total** | **344** | **234** | **−110** |

La reducción fue de **110 hallazgos (aproximadamente un 32 %)**, cifra que coincide con los asociados inicialmente a Wireshark 4.6.2, aunque la comparación de totales no basta para atribuir cada cambio a la actualización.

![Panel de Wazuh después de la actualización](screenshots/07-wazuh-remediation.png)

## 7. Lecciones aprendidas

- Una sola aplicación desactualizada puede concentrar numerosos hallazgos.
- El CVSS ayuda a priorizar, pero debe leerse junto con la descripción y el contexto.
- Instalar una actualización no basta: hay que verificar el resultado en la herramienta de monitorización.

## 8. Próximos pasos

- Confirmar en el inventario actualizado de Wazuh la ausencia del hallazgo **CVE-2026-76886**.
- Investigar y priorizar los **186 hallazgos de severidad alta** que permanecían en la captura posterior.
- Revisar los componentes **Microsoft .NET 8.0.16** que aparecen entre los paquetes con más hallazgos, comprobando versiones, CVE y actualizaciones disponibles antes de realizar cambios.

---

> **Alcance:** práctica realizada en un laboratorio personal. Los resultados reflejan los datos observados en Wazuh durante el ejercicio y no constituyen una evaluación integral de la seguridad del equipo.
