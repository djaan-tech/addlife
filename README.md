![AddLife](https://res.cloudinary.com/gljko2zb/image/upload/b_rgb:0d1117,f_jpg,q_auto,w_1200/v1798113502/tech/addlife/titulo.png)

# AddLife

**[Ver la presentación de AddLife ↗](https://djaan-addlife.vercel.app/)**

**Diseño de servicios · AWS Lambda · DynamoDB · Amazon S3 · Apache HTTP Server · Power BI**

AddLife es un proyecto académico en equipo sobre seguimiento remoto de personas mayores y pacientes crónicos. El caso estudia cómo conectar un dispositivo con un hospital y qué información necesita el equipo que gestiona el servicio.

## Problema

Entre dos consultas, una medición puede perderse durante el envío o quedar registrada sin contexto. El centro necesita distinguir una incidencia en la transmisión de una alerta generada por el dispositivo. El equipo de gestión, por su parte, necesita saber cuántos dispositivos siguen activos y cómo valoran los usuarios la aplicación.

## Solución

El trabajo se organizó en tres frentes.

1. **Servicio y calidad.** El equipo comparó dispositivos existentes, definió las necesidades del hospital y organizó el desarrollo en un cronograma. Un análisis de Pareto ayudó a priorizar incidencias de recepción, transmisión y configuración de métricas.
2. **Arquitectura en la nube.** La propuesta emplea AWS Lambda para procesar eventos, DynamoDB para consultar registros y Amazon S3 para almacenarlos. La disponibilidad continua se planteó como requisito de diseño.
3. **Pruebas de laboratorio.** Se configuró un servidor Apache con autenticación y certificado autofirmado. Las prácticas de red estudiaron el tráfico entre cliente y servidor. El certificado pertenece al ejercicio de laboratorio.

### Recorrido propuesto de una medición

```mermaid
flowchart LR
    D[Dispositivo] -->|Medición| P[Procesamiento en Lambda]
    P --> C[(DynamoDB)]
    P --> A[(Archivo en S3)]
    C --> H[Consulta hospitalaria]
```

El diagrama resume el diseño conceptual. El panel de Power BI se elaboró como ejercicio de análisis independiente. La integración con un hospital en producción y la validación clínica quedan fuera del alcance documentado.

## Resultado

El panel reúne cinco vistas de gestión en una página, desde los gastos hasta la distribución de los casos atendidos.

![Panel de Power BI con indicadores económicos, satisfacción por edad, devoluciones por modelo y distribución de casos](https://res.cloudinary.com/gljko2zb/image/upload/v1798116724/tech/addlife/panel.png)

| Pregunta | Dato visible en el panel | Cómo interpretarlo |
| --- | ---: | --- |
| ¿Cuántos dispositivos estuvieron activos el último año? | 2.300 | Recuento de dispositivos durante ese periodo. |
| ¿Cuántas personas valoraron positivamente la aplicación? | 1.844 | Para calcular el porcentaje se necesitaría el total de respuestas. |
| ¿Cuántas devoluciones se registraron? | 146 | La comparación entre modelos requiere conocer la base instalada de cada uno. |
| ¿Cuántos casos críticos agrupa el gráfico circular? | 1.945 | El total resulta de sumar los cinco sectores. |

### Comprobación de los datos

El [recuento por sector](casos.csv) permite verificar la tarjeta de casos críticos. Los cinco valores suman 1.945. El sector mayor reúne 565 casos, que representan el 29,05 % del total. Se conserva el orden por tamaño porque el gráfico no muestra todas las etiquetas de la leyenda.

Los recuentos proceden del ejercicio académico y describen el contenido del panel. Para extraer conclusiones sobre eficacia clínica harían falta datos y validaciones adicionales.
