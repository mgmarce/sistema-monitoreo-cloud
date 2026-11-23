
# Matriz de Pruebas – Fase 3

**Proyecto:** Sistema de Monitoreo de Recursos Cloud con Grafana  
**Fase:** Fase 3 – Pruebas y Validación  
**Objetivo:** Verificar el funcionamiento de la infraestructura de monitoreo, la recopilación de métricas, la visualización en Grafana y la activación de alertas ante condiciones simuladas.

## Matriz de pruebas

| ID | Prueba realizada | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| PT-01 | Conectividad entre máquinas virtuales | Comunicación entre VM-MONITOREO y VM-MONITOREADA | Se recibieron 4 paquetes, con 0% de pérdida | Satisfactorio |
| PT-02 | Disponibilidad de Node Exporter | El endpoint debe responder y proporcionar métricas | Se obtuvo respuesta del endpoint `/metrics` | Satisfactorio |
| PT-03 | Estado del servicio Node Exporter | El servicio debe encontrarse activo | Servicio `prometheus-node-exporter` activo y en ejecución | Satisfactorio |
| PT-04 | Recolección de métricas en Prometheus | El target debe estar disponible (UP) | Se verificó la comunicación y disponibilidad del target | Satisfactorio |
| PT-05 | Visualización de métricas de CPU | Grafana debe mostrar el porcentaje de utilización de CPU | Se visualizó el uso de CPU de VM-MONITOREADA | Satisfactorio |
| PT-06 | Visualización de memoria RAM | Grafana debe mostrar el consumo de memoria | Se visualizó el porcentaje de memoria RAM utilizada | Satisfactorio |
| PT-07 | Visualización de disco | Grafana debe mostrar el uso del espacio de almacenamiento | Se visualizó el porcentaje de uso del disco | Satisfactorio |
| PT-08 | Simulación de uso elevado de CPU | La alerta debe activarse al superar el umbral configurado | Se generó carga en CPU y la alerta pasó a estado `Firing` | Satisfactorio |
| PT-09 | Estado de disponibilidad de VM | El dashboard debe mostrar si la máquina está disponible | Grafana mostró el estado `UP` de VM-MONITOREADA | Satisfactorio |
| PT-10 | Dashboard técnico | Debe mostrar métricas detalladas del recurso monitoreado | Dashboard con CPU, RAM, disco y disponibilidad | Satisfactorio |
| PT-11 | Dashboard ejecutivo | Debe presentar un resumen del estado y métricas principales | Dashboard ejecutivo creado con estado, alertas, CPU y RAM | Satisfactorio |
| PT-12 | Visualización de alertas | Debe mostrar el estado de las alertas configuradas | Se visualizó la alerta de CPU activa durante la simulación | Satisfactorio |

## Observaciones

- Las pruebas se realizaron sobre la infraestructura desplegada en Microsoft Azure.
- Se verificó la comunicación entre las máquinas virtuales mediante la red privada.
- Node Exporter permitió obtener métricas del sistema operativo monitoreado.
- Prometheus realizó la recopilación de métricas del objetivo configurado.
- Grafana permitió visualizar los indicadores de CPU, RAM, disco y disponibilidad.
- Se realizó una simulación de carga de CPU para comprobar el funcionamiento de la alerta configurada.
- La alerta de CPU alcanzó el estado `Firing` durante la prueba, evidenciando su activación ante la condición establecida.
- Se crearon dashboards orientados a la visualización técnica y ejecutiva de la infraestructura.

## Conclusión

Las pruebas realizadas permitieron validar la conectividad entre los recursos cloud, la disponibilidad de Node Exporter, la recopilación de métricas mediante Prometheus y la visualización de indicadores en Grafana. Asimismo, se comprobó la activación de una alerta ante una condición simulada de uso elevado de CPU.

Los resultados obtenidos evidencian el funcionamiento de los componentes principales del sistema de monitoreo implementado.
