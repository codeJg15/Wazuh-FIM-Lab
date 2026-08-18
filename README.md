### English



## Implementation of Real-Time File Integrity Monitoring (FIM) via Wazuh SIEM



Executive Summary

This project demonstrates the deployment and validation of a File Integrity Monitoring (FIM) system using Wazuh SIEM. The primary objective is to monitor a critical directory on a Windows endpoint in real time, detecting unauthorized file additions, content modifications, and deletions to enhance host-level threat detection capabilities.



\---



**Architecture \& Target Environment**



\* SIEM Platform: Wazuh Manager on Linux (Ubuntu-SIEM)

\* Endpoint Agent: Windows 11 (windows-cliente | Agent ID: 001)

\* Core Engine: Wazuh syscheck module with Real-Time File System Watchers

\* Monitored Directory: C:\\ArchivosSensibles



\---



**Configuration \& Deployment**



1\. Agent Configuration (ossec.conf)

To enable real-time directory monitoring and content hash calculation, the syscheck configuration block within the agent file was updated:



```xml

<syscheck>

&#x20; <disabled>no</disabled>

&#x20; <frequency>43200</frequency>



&#x20; <!-- Real-Time FIM Monitoring for Critical Directory -->

&#x20; <directories realtime="yes" report\_changes="yes">C:\\ArchivosSensibles</directories>

</syscheck>



**1.Service Initialization \& Verification**

The Wazuh Agent service was restarted via PowerShell as Administrator to apply the parameters:



Restart-Service WazuhSvc

Get-Content "C:\\Program Files (x86)\\ossec-agent\\ossec.log" -Tail 20



**Verification Log Output:**



wazuh-agent: INFO: (6008): File integrity monitoring scan started.

wazuh-agent: INFO: (6012): Real-time file integrity monitoring started.





Rule ID,Event Type,Description,Severity Level

554,File added,File added to the monitored directory,Level 5 (Notice)

550,Integrity checksum changed,File content or cryptographic hash modified,Level 7 (Warning)

553,File deleted,File deleted from monitored directory,Level 7 (Warning)



**vidence \& Visual Proof**



Applied Configuration (PowerShell Verification)



Active Engine Verification (Agent Log)



Real-Time Detection Events (Dashboard)



**Security Impact \& Analysis**



This implementation provides immediate visibility into unauthorized directory activity, mitigating risks associated with ransomware encryption or unauthorized data tampering. The generated telemetry ensures complete traceability for incident response workflows and compliance reporting requirements.





### Spanish



## **# Implementación de Monitoreo de Integridad de Archivos (FIM) en Tiempo Real mediante Wazuh SIEM**



\*\*Resumen Ejecutivo\*\*

Este proyecto demuestra el despliegue y la validación de un sistema de Monitoreo de Integridad de Archivos (FIM) utilizando Wazuh SIEM. El objetivo principal es supervisar un directorio crítico en un endpoint Windows en tiempo real, detectando la adición, modificación y eliminación no autorizada de archivos para fortalecer las capacidades de detección de amenazas a nivel de host.



\---



**Arquitectura y Entorno de Trabajo**



\* Plataforma SIEM: Wazuh Manager sobre Linux (Ubuntu-SIEM)

\* Agente Endpoint: Windows 11 (windows-cliente | Agent ID: 001)

\* Motor Principal: Módulo syscheck de Wazuh con monitores de sistema de archivos en tiempo real

\* Directorio Monitoreado: C:\\ArchivosSensibles







**Configuración y Despliegue**



1\. Configuración del Agente (ossec.conf)

Para habilitar el monitoreo del directorio en tiempo real y el cálculo de hashes de contenido, se actualizó el bloque de configuración syscheck dentro del agente:



```xml

<syscheck>

&#x20; <disabled>no</disabled>

&#x20; <frequency>43200</frequency>



&#x20; <!-- Monitoreo FIM en Tiempo Real para Directorio Crítico -->

&#x20; <directories realtime="yes" report\_changes="yes">C:\\ArchivosSensibles</directories>





</syscheck>



**1.Inicialización del Servicio y Verificación**

El servicio del agente de Wazuh se reinició mediante PowerShell como Administrador para aplicar los nuevos parámetros:



PowerShell

Restart-Service WazuhSvc

Get-Content "C:\\Program Files (x86)\\ossec-agent\\ossec.log" -Tail 20



Salida de Verificación en Logs:



Plaintext

wazuh-agent: INFO: (6008): File integrity monitoring scan started.

wazuh-agent: INFO: (6012): Real-time file integrity monitoring started.



**Operaciones Simuladas y Mapeo de Detecciones**



Para evaluar las capacidades de detección, se ejecutaron eventos de creación, modificación y eliminación de archivos dentro de C:\\ArchivosSensibles. Todas las acciones simuladas se procesaron en tiempo real y se correlacionaron bajo reglas específicas de Wazuh.



ID de Regla,Tipo de Evento,Descripción,Nivel de Severidad

554,File added,Archivo añadido al directorio monitoreado,Nivel 5 (Aviso)

550,Integrity checksum changed,Contenido o hash criptográfico del archivo modificado,Nivel 7 (Advertencia)

553,File deleted,Archivo eliminado del directorio monitoreado,Nivel 7 (Advertencia)



**Evidencia y Pruebas Visuales**



Configuración Aplicada (Verificación en PowerShell)



Verificación del Motor Activo (Log del Agente)



Eventos de Detección en Tiempo Real (Panel de Control)



**Impacto en Seguridad y Análisis**



Esta implementación proporciona visibilidad inmediata sobre la actividad no autorizada en directorios críticos, mitigando riesgos asociados al cifrado por ransomware o la alteración maliciosa de datos. La telemetría generada garantiza la trazabilidad completa para los flujos de trabajo de respuesta a incidentes y el cumplimiento de marcos normativos de auditoría.

