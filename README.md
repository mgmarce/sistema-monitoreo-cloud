# Sistema de Monitoreo de Recursos Cloud con Grafana

Repositorio correspondiente al proyecto **Sistema de Monitoreo de Recursos Cloud con Grafana**, desarrollado como solución de monitoreo y validación de infraestructura en la nube mediante herramientas de código abierto.

## Fase actual

**Fase 3 – Pruebas, validación, dashboards por rol y alertas básicas**

Durante esta fase se realizaron pruebas de conectividad entre las máquinas virtuales, validación de la recopilación de métricas mediante Prometheus y Node Exporter, verificación de los dashboards de Grafana y configuración de alertas para detectar condiciones de uso elevado de CPU y poco espacio disponible en disco.

Asimismo, se desarrollaron dos vistas de monitoreo orientadas a diferentes perfiles de usuario: una vista técnica para la supervisión detallada de los recursos y una vista ejecutiva para consultar el estado general de la infraestructura.

## Objetivo general

Implementar y validar un sistema de monitoreo de recursos cloud que permita recopilar, almacenar, visualizar y supervisar métricas de infraestructura mediante Prometheus, Node Exporter y Grafana, facilitando la identificación de condiciones anormales y la disponibilidad de los recursos monitoreados.

## Arquitectura implementada

La solución está compuesta por dos máquinas virtuales con Ubuntu Server 22.04 desplegadas en Microsoft Azure.

| **Componente** | **Función** |
|---|---|
| VM-MONITOREO | Servidor central que aloja Prometheus y Grafana. |
| VM-MONITOREADA | Servidor cuyos recursos son supervisados mediante Node Exporter. |

### Flujo de monitoreo

1. Node Exporter recopila métricas del sistema operativo de la máquina monitoreada.
2. Prometheus consulta periódicamente el endpoint de Node Exporter.
3. Prometheus almacena las métricas recopiladas.
4. Grafana utiliza Prometheus como fuente de datos.
5. Los dashboards permiten visualizar el comportamiento de los recursos.
6. Las reglas de alerta permiten identificar condiciones que superan los umbrales establecidos.

**Puerto de Node Exporter:** TCP 9100.  
**Puerto de Prometheus:** TCP 9090.  
**Puerto de Grafana:** TCP 3000.  
**Intervalo de recopilación:** 15 segundos.

> Por seguridad, las direcciones IP reales de las máquinas virtuales no se incluyen en este repositorio.

## Tecnologías utilizadas

- **Microsoft Azure:** infraestructura de máquinas virtuales.
- **Ubuntu Server 22.04:** sistema operativo.
- **Prometheus:** recopilación y almacenamiento de métricas.
- **Node Exporter:** exposición de métricas del sistema operativo.
- **Grafana:** visualización de métricas y dashboards.
- **PromQL:** consultas para análisis de métricas y evaluación de alertas.
- **Git y GitHub:** control de versiones y almacenamiento del proyecto.

## Dashboards de Grafana

Durante la Fase 3 se desarrollaron vistas de monitoreo orientadas a diferentes perfiles.

### Dashboard técnico

Orientado al personal encargado de la operación y supervisión técnica de la infraestructura.

Incluye:

| **Panel** | **Descripción** |
|---|---|
| Uso de CPU | Visualización del porcentaje de utilización del procesador. |
| Uso de RAM | Supervisión del consumo de memoria. |
| Uso de disco | Visualización del porcentaje de espacio utilizado en la partición raíz. |
| Disponibilidad | Estado del objetivo monitoreado mediante Prometheus. |

### Dashboard ejecutivo

Orientado a la consulta del estado general de la infraestructura.

Incluye:

| **Panel** | **Descripción** |
|---|---|
| Estado de VM-MONITOREADA | Indicador visual de disponibilidad del objetivo. |
| Alertas | Visualización del estado de las alertas disponibles en Grafana. |
| Uso de CPU | Indicador del consumo actual del procesador. |
| Uso de RAM | Indicador del porcentaje de memoria utilizada. |

Los dashboards permiten consultar el comportamiento de los recursos y facilitar la identificación de posibles problemas de infraestructura.

## Configuración de Prometheus

Prometheus utiliza el archivo `prometheus.yml` para definir los objetivos de recopilación de métricas.

La configuración implementada contempla:

- `localhost:9090`: instancia local de Prometheus.
- `<IP_PRIVADA_VM_MONITOREADA>:9100`: endpoint de Node Exporter de la máquina monitoreada.

El intervalo de recopilación configurado es de 15 segundos.

Para adaptar la configuración a otro entorno, se debe reemplazar el marcador de IP por la dirección privada correspondiente.

## Alertas configuradas

Se implementaron reglas de alertas básicas para supervisar condiciones relevantes de la infraestructura.

### CPU elevada

**Nombre:** `CPU_Elevada_VM_Monitoreada`

Permite identificar cuando el porcentaje de utilización de CPU supera el umbral establecido.

**Condición:** utilización de CPU superior al 80 % durante un período de 2 minutos.

Consulta PromQL:

```promql
100 * (
  1 - avg by(instance) (
    rate(
      node_cpu_seconds_total{
        instance="<IP_PRIVADA_VM_MONITOREADA>:9100",
        mode="idle"
      }[2m]
    )
  )
) > 80
```

Se realizó una prueba mediante la generación de carga sobre la máquina monitoreada, verificando que la alerta alcanzara el estado `Firing`.

### Poco espacio disponible en disco

**Nombre:** `Poco_Espacio_Disco_VM_Monitoreada`

Permite identificar cuando el espacio disponible en el sistema de archivos raíz es inferior al umbral establecido.

**Condición:** espacio disponible inferior al 15 %.

Consulta PromQL:

```promql
(
  node_filesystem_avail_bytes{
    fstype!="rootfs",
    instance="<IP_PRIVADA_VM_MONITOREADA>:9100",
    mountpoint="/"
  }
  /
  node_filesystem_size_bytes{
    fstype!="rootfs",
    instance="<IP_PRIVADA_VM_MONITOREADA>:9100",
    mountpoint="/"
  }
) * 100 < 15
```

Las alertas se visualizan mediante la interfaz de Grafana.

## Canal de notificación

Durante esta fase se validó la visualización del estado de las alertas mediante la interfaz de Grafana.

El canal de notificación documentado para la implementación corresponde a la visualización de alertas en el dashboard y en la interfaz de administración de alertas.

La configuración de canales externos, como correo electrónico o Telegram, no forma parte de las validaciones realizadas en esta fase.

## Validaciones realizadas

Durante la Fase 3 se ejecutaron las siguientes pruebas:

| **ID** | **Prueba** | **Resultado** |
|---|---|---|
| PT-01 | Conectividad entre VM-MONITOREO y VM-MONITOREADA | Satisfactorio |
| PT-02 | Acceso al endpoint de Node Exporter | Satisfactorio |
| PT-03 | Estado del servicio Node Exporter | Satisfactorio |
| PT-04 | Validación de targets en Prometheus | Validado |
| PT-05 | Visualización de métricas de CPU | Validado |
| PT-06 | Visualización de métricas de RAM | Validado |
| PT-07 | Visualización de métricas de disco | Validado |
| PT-08 | Generación de carga de CPU | Ejecutado |
| PT-09 | Activación de alerta de CPU elevada | Satisfactorio |
| PT-10 | Configuración de alerta de espacio en disco | Configurado |
| PT-11 | Dashboard técnico | Validado |
| PT-12 | Dashboard ejecutivo | Validado |

Las pruebas permitieron verificar la comunicación entre los componentes, la disponibilidad de métricas y el funcionamiento de los mecanismos de visualización y alertas implementados.

## Seguridad de infraestructura

Se configuraron reglas de seguridad mediante Azure Network Security Groups (NSG) para controlar el acceso a los servicios.

Las medidas contempladas incluyen:

- **SSH (TCP 22):** acceso restringido a una dirección IP administrativa autorizada.
- **Node Exporter (TCP 9100):** acceso permitido desde el servidor de monitoreo.
- **Otros orígenes de la red virtual:** acceso al puerto 9100 restringido mediante reglas de seguridad.

Las direcciones IP y los detalles específicos de las reglas se mantienen fuera de la documentación pública.

## Estructura del repositorio

```text
sistema-monitoreo-cloud/
│
├── dashboards/
│   ├── dashboard-monitoreo.json
│   ├── dashboard-ejecutivo.json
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
│   │   └── bitacora-fase-3.md
│   └── evidencias/
│       ├── fase-2/
│       └── fase-3/
│
├── infra/
│   ├── prometheus.service
│   └── prometheus-node-exporter.service
│
├── monitoring/
│   ├── prometheus.yml
│   ├── alertas_infraestructura.yml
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

## Documentación

La carpeta `docs/` contiene documentación complementaria del proyecto:

- **`dashboards.md`:** descripción de los dashboards técnicos y ejecutivos.
- **`pruebas-fase-3.md`:** matriz de pruebas, resultados y validaciones realizadas.
- **`bitacoras/`:** registro de actividades, responsabilidades y avances.
- **`evidencias/`:** capturas de pantalla que respaldan las pruebas y la implementación.

## Evidencias

Las evidencias documentan las actividades realizadas durante las fases de implementación, pruebas y validación.

Entre ellas se incluyen:

- Configuración de infraestructura en Microsoft Azure.
- Configuración de red y máquinas virtuales.
- Validación de conectividad.
- Respuesta del endpoint de Node Exporter.
- Estado del servicio Node Exporter.
- Estado de targets en Prometheus.
- Visualización de métricas en Grafana.
- Dashboard técnico.
- Dashboard ejecutivo.
- Configuración de alertas.
- Prueba de activación de alerta de CPU.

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
- No incluir direcciones IP públicas o privadas reales en los archivos de ejemplo públicos.
- Sustituir los marcadores de configuración por los valores correspondientes al entorno.
- Mantener las configuraciones reales en ubicaciones privadas y protegidas.
- Revisar los archivos antes de realizar commits para evitar la exposición de información sensible.

---

**Proyecto académico – Sistema de Monitoreo de Recursos Cloud con Grafana.**
