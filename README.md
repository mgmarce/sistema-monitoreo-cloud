

# Sistema de Monitoreo de Recursos Cloud con Grafana

Repositorio correspondiente al proyecto **Sistema de Monitoreo de Recursos Cloud con Grafana**, desarrollado como solución de monitoreo y validación de infraestructura en la nube mediante herramientas de código abierto.

## Fase actual

**Fase 4 – Cierre, documentación y entrega profesional**

Durante esta fase se realizó el cierre técnico del sistema de monitoreo, consolidando la arquitectura implementada en Microsoft Azure y verificando la integración de Prometheus, Node Exporter y Grafana.

Se revisaron las configuraciones finales de los servicios, las máquinas virtuales, los dashboards y las reglas de alertas. Asimismo, se recopilaron los resultados de las pruebas realizadas, se organizaron las evidencias técnicas y se completó la documentación necesaria para facilitar la comprensión, operación y mantenimiento de la solución.

También se documentaron las decisiones relacionadas con la administración de los recursos cloud, la optimización de costos y las oportunidades de mejora para futuras implementaciones.

## Objetivo general

Consolidar y documentar la solución de monitoreo de recursos cloud implementada mediante Microsoft Azure, Prometheus, Node Exporter y Grafana, verificando su funcionamiento final, organizando las evidencias técnicas y preparando los entregables necesarios para realizar una entrega profesional del proyecto.

## Arquitectura implementada

La solución está compuesta por dos máquinas virtuales con Ubuntu Server 22.04 desplegadas en Microsoft Azure.

| **Componente** | **Función** |
|---|---|
| VM-MONITOREO | Servidor central que aloja Prometheus y Grafana. |
| VM-MONITOREADA | Servidor cuyos recursos son supervisados mediante Node Exporter. |

### Configuración de infraestructura

| **Recurso** | **Configuración** |
|---|---|
| Grupo de recursos | RG-MONITOREO |
| Región | West US 2 |
| Red virtual | vnet-westus2-1 |
| Subred | snet-westus2-1 |
| VM-MONITOREO | 172.16.0.4 |
| VM-MONITOREADA | 172.16.0.5 |
| Sistema operativo | Ubuntu Server 22.04 LTS |

### Flujo de monitoreo

1. Node Exporter recopila métricas del sistema operativo de la máquina monitoreada.
2. Prometheus consulta periódicamente el endpoint de Node Exporter.
3. Prometheus almacena las métricas recopiladas.
4. Grafana utiliza Prometheus como fuente de datos.
5. Los dashboards permiten visualizar el comportamiento de los recursos.
6. Las reglas de alerta identifican condiciones que superan los umbrales establecidos.

**Puerto de Node Exporter:** TCP 9100.  
**Puerto de Prometheus:** TCP 9090.  
**Puerto de Grafana:** TCP 3000.  
**Intervalo de recopilación:** 15 segundos.

## Tecnologías utilizadas

- **Microsoft Azure:** infraestructura de máquinas virtuales.
- **Ubuntu Server 22.04:** sistema operativo.
- **Prometheus:** recopilación y almacenamiento de métricas.
- **Node Exporter:** exposición de métricas del sistema operativo.
- **Grafana:** visualización de métricas y dashboards.
- **PromQL:** consultas para análisis de métricas y evaluación de alertas.
- **Git y GitHub:** control de versiones y almacenamiento del proyecto.

## Dashboards de Grafana

Durante el proyecto se desarrollaron y documentaron dos vistas de monitoreo orientadas a diferentes perfiles.

### Dashboard técnico

Orientado al personal encargado de la operación y supervisión técnica de la infraestructura.

Incluye:

| **Panel** | **Descripción** |
|---|---|
| Uso de CPU | Visualización del porcentaje de utilización del procesador. |
| Uso de RAM | Supervisión del consumo de memoria. |
| Uso de disco | Visualización del porcentaje de espacio utilizado. |
| Disponibilidad | Estado del objetivo monitoreado mediante Prometheus. |

### Dashboard ejecutivo

Orientado a la consulta del estado general de la infraestructura.

Incluye:

| **Panel** | **Descripción** |
|---|---|
| Estado de VM-MONITOREADA | Indicador visual de disponibilidad del objetivo. |
| Alertas | Resumen del estado de las alertas configuradas. |
| Uso de CPU | Indicador del consumo del procesador. |
| Uso de RAM | Indicador del porcentaje de memoria utilizada. |

Los dashboards permiten consultar el comportamiento de los recursos y facilitan la identificación de posibles problemas en la infraestructura.

## Configuración final de Prometheus

Prometheus utiliza el archivo `prometheus.yml` para definir los objetivos de recopilación de métricas.

La configuración contempla:

- `localhost:9090`: instancia local de Prometheus.
- `172.16.0.5:9100`: endpoint de Node Exporter de VM-MONITOREADA.

El intervalo de recopilación y evaluación de reglas se encuentra configurado en 15 segundos.

Los archivos principales de configuración son:

- `prometheus.yml`: definición de los objetivos de monitoreo.
- `alerts.yml`: reglas de alertas de infraestructura.

## Alertas configuradas y validadas

Se consolidaron y verificaron las reglas de alertas para supervisar condiciones relevantes de la infraestructura.

### CPU elevada

**Nombre:** `CPU_Elevada_VM_Monitoreada`

- Condición: utilización de CPU superior al 80 %.
- Tiempo de evaluación: 2 minutos.
- Resultado: se generó carga artificial en la máquina monitoreada y se comprobó la activación de la alerta en estado `FIRING`.

### Poco espacio disponible en disco

**Nombre:** `Poco_Espacio_Disco_VM_Monitoreada`

- Condición: espacio disponible inferior al 15 %.
- Tiempo de evaluación: 2 minutos.
- Resultado: se creó un archivo temporal de prueba para incrementar el uso del disco. La alerta pasó a estado `FIRING` y posteriormente regresó a `INACTIVE` al eliminar el archivo y recuperar el espacio disponible.

### Indisponibilidad de Node Exporter

Se verificó el comportamiento del sistema ante la interrupción temporal del servicio Node Exporter.

- Se detuvo temporalmente el servicio.
- Prometheus detectó que el objetivo pasó a estado `DOWN`.
- Se restableció el servicio.
- Se verificó la recuperación del objetivo a estado `UP`.

Las alertas se visualizaron mediante las interfaces de Prometheus y Grafana. La configuración de notificaciones externas por correo electrónico o Telegram no formó parte de las validaciones realizadas.

## Pruebas y validaciones finales

Durante la Fase 4 se consolidaron los resultados de las pruebas técnicas realizadas sobre la infraestructura.

| **ID** | **Prueba / validación** | **Resultado** |
|---|---|---|
| PT-01 | Conectividad entre VM-MONITOREO y VM-MONITOREADA | Satisfactorio |
| PT-02 | Respuesta del endpoint de Node Exporter | Satisfactorio |
| PT-03 | Estado del servicio Node Exporter | Validado |
| PT-04 | Estado de los objetivos en Prometheus | UP |
| PT-05 | Recolección y visualización de métricas | Satisfactorio |
| PT-06 | Visualización del dashboard técnico | Validado |
| PT-07 | Visualización del dashboard ejecutivo | Validado |
| PT-08 | Activación de alerta por uso elevado de CPU | Satisfactorio |
| PT-09 | Activación de alerta por poco espacio en disco | Satisfactorio |
| PT-10 | Recuperación del espacio disponible en disco | Satisfactorio |
| PT-11 | Detección de indisponibilidad de Node Exporter | Satisfactorio |
| PT-12 | Recuperación del servicio Node Exporter | Satisfactorio |

Las pruebas permitieron comprobar la integración de los componentes y la capacidad del sistema para detectar condiciones anormales y reflejar la recuperación de los servicios monitoreados.

## Gestión de recursos y optimización de costos

Durante el cierre del proyecto se documentaron las decisiones relacionadas con la administración de los recursos implementados en Azure.

Entre las medidas consideradas se encuentran:

- Revisión del estado de las máquinas virtuales.
- Administración de los recursos desplegados en el grupo RG-MONITOREO.
- Uso de direcciones IP privadas para la comunicación interna entre servidores.
- Restricción de accesos mediante Network Security Groups (NSG).
- Revisión del tiempo de funcionamiento de las máquinas virtuales.
- Consideración del apagado de recursos cuando no se encuentren en uso para evitar consumos innecesarios.

El entorno fue desarrollado utilizando una suscripción gratuita de Azure. La finalización de los beneficios de dicha suscripción limitó la continuidad del acceso a los recursos cloud, por lo que se documentaron las configuraciones y evidencias disponibles.

## Seguridad de infraestructura

Se documentaron las reglas de seguridad aplicadas mediante Azure Network Security Groups (NSG).

Las medidas contempladas incluyen:

- **SSH (TCP 22):** acceso administrativo restringido.
- **Grafana (TCP 3000):** acceso al panel de visualización controlado.
- **Node Exporter (TCP 9100):** acceso permitido desde el servidor de monitoreo.
- **Prometheus (TCP 9090):** acceso para consulta y administración del sistema de monitoreo.

La comunicación entre las máquinas virtuales se realiza mediante direcciones IP privadas dentro de la red virtual configurada en Azure.

## Guía de operación del sistema

Se documentaron los procedimientos básicos para consultar y verificar el funcionamiento de los servicios.

### Servicios principales

| **Servicio** | **Comando de verificación** |
|---|---|
| Prometheus | `sudo systemctl status prometheus` |
| Grafana | `sudo systemctl status grafana-server` |
| Node Exporter | `sudo systemctl status prometheus-node-exporter` |

### Interpretación de alertas

- **INACTIVE:** la condición de alerta no se encuentra activa.
- **PENDING:** la condición se ha detectado, pero todavía no cumple el tiempo establecido.
- **FIRING:** la condición configurada se ha cumplido y la alerta se encuentra activa.

Esta guía proporciona una referencia para realizar verificaciones básicas y facilitar la identificación de posibles incidencias.

## Documentación y entregables

Durante la Fase 4 se consolidaron los siguientes entregables:

- Informe técnico final del proyecto.
- Arquitectura final del sistema de monitoreo.
- Inventario de recursos implementados en Azure.
- Configuraciones de Prometheus y reglas de alertas.
- Documentación de dashboards y métricas.
- Matriz de pruebas y resultados obtenidos.
- Guía de operación del sistema.
- Bitácora semanal del equipo.
- Registro consolidado de evidencias.
- Demostración grabada del funcionamiento del sistema.

## Estructura del repositorio

```text
sistema-monitoreo-cloud/
│
├── dashboards/
│   ├── dashboard-monitoreo.json
│   └── dashboard-ejecutivo.json
│
├── docs/
│   ├── roles_equipo.md
│   ├── comunicacion.md
│   ├── recursos_tecnologicos.md
│   ├── acuerdos_iniciales.md
│   ├── backlog.md
│   ├── dashboards.md
│   ├── pruebas-fase-3.md
│   ├── bitacoras/
│   │   ├── bitacora-fase-3.md
│   │   └── bitacora-fase-4.md
│   └── evidencias/
│       ├── fase-2/
│       ├── fase-3/
│       └── fase-4/
│
├── infra/
│   ├── prometheus.service
│   └── prometheus-node-exporter.service
│
├── monitoring/
│   ├── prometheus.yml
│   ├── alerts.yml
│   ├── install_prometheus.sh
│   └── install_node_exporter.sh
│
├── tests/
│   ├── pruebas-conectividad.sh
│   └── prueba-carga-cpu.sh
│
├── README.md
└── .gitignore
```

## Evidencias

Las evidencias de la Fase 4 respaldan la configuración final, las pruebas realizadas y la documentación del proyecto.

Entre ellas se incluyen:

- Vista general de los recursos aprovisionados en Azure.
- Configuración de las máquinas virtuales.
- Configuración de la red virtual y subred.
- Reglas de seguridad y puertos utilizados.
- Arquitectura final del sistema.
- Versiones de los servicios instalados.
- Estado de los objetivos de monitoreo en Prometheus.
- Dashboards técnico y ejecutivo de Grafana.
- Prueba de alerta por uso elevado de CPU.
- Prueba de alerta por poco espacio disponible en disco.
- Prueba de interrupción y recuperación de Node Exporter.
- Evidencias de conectividad y funcionamiento de los servicios.
- Documentación técnica y bitácora final.

## Equipo de trabajo

| **Integrante** | **Rol** |
|---|---|
| Marcela Menjívar | Líder de proyecto |
| Adonay Menjívar | Ingeniero Cloud |
| Rolando Ruano | DevOps |
| Luis Reyes | Analista de métricas |
| Edy López | Documentador Técnico |

## Consideraciones de seguridad

- No publicar claves privadas, contraseñas, tokens ni credenciales.
- No incluir direcciones IP públicas o privadas reales en archivos de ejemplo públicos.
- Sustituir los marcadores de configuración por los valores correspondientes al entorno.
- Mantener las configuraciones reales en ubicaciones privadas y protegidas.
- Revisar los archivos antes de realizar commits para evitar la exposición de información sensible.

---

**Proyecto académico – Sistema de Monitoreo de Recursos Cloud con Grafana.**  
**Fase 4 – Cierre, documentación y entrega profesional.**

