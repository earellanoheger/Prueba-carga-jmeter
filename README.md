# 📊 Informe de Pruebas de Carga con JMeter
## Módulo 7 - Sesion N°4 - Actividad 4

### Equipo 4: 
- Felipe Lobos
- Fabiola Díaz
- Eduardo Arellano
- Carlos Vasquez




## Comandos
````bash
jmeter -Jjmeter.reportgenerator.overall_granularity=1000  -n -t ".\Actividad_Modular_7.jmx" -l results.jtl -e -o html-report
````


# Informe de Resultados de Pruebas de Rendimiento

Este documento presenta el análisis de las pruebas de **carga (Load Test)** y **estrés (Stress Test)** realizadas sobre los endpoints de la aplicación.  
Se incluyen métricas clave, interpretación de resultados, identificación de posibles cuellos de botella y recomendaciones.

---

## 🔹 Análisis de Load Test

📊 Tabla de Load Test

| Label                                   | #Samples | Error % | Avg (ms) | Min (ms) | Max (ms) | Median (ms) | 90th pct (ms) | 95th pct (ms) | 99th pct (ms) | Throughput (req/s) | Received KB/s | Sent KB/s |
|-----------------------------------------|----------|---------|----------|----------|----------|-------------|---------------|---------------|---------------|---------------------|----------------|-----------|
| comments Transaction Controller - load  | 200      | 0.00%   | 73.15    | 36       | 498      | 67.00       | 74.00         | 78.95         | 476.89        | 3.32                | 4.90           | 0.46      |
| GET - comment                           | 200      | 0.00%   | 73.15    | 36       | 498      | 67.00       | 74.00         | 78.95         | 476.89        | 3.32                | 4.90           | 0.46      |
| GET - post                              | 200      | 0.00%   | 70.73    | 36       | 478      | 67.00       | 72.90         | 76.00         | 472.96        | 3.32                | 4.74           | 0.45      |
| GET - user                              | 200      | 0.00%   | 127.37   | 35       | 520      | 95.50       | 205.00        | 209.95        | 244.78        | 3.29                | 5.51           | 0.44      |
| posts Transaction Controller - load     | 200      | 0.00%   | 70.73    | 36       | 478      | 67.00       | 72.90         | 76.00         | 472.96        | 3.31                | 4.73           | 0.45      |
| users Transaction Controller - load     | 200      | 0.00%   | 127.37   | 35       | 520      | 95.50       | 205.00        | 209.95        | 244.78        | 3.29                | 5.52           | 0.44      |
| Total                                   | 600      | 0.00%   | 90.42    | 35       | 520      | 68.00       | 198.00        | 204.95        | 468.97        | 9.73                | 14.86          | 1.32      |


- **Muestras ejecutadas:** 600
- **Errores:** 0% → el sistema responde correctamente bajo carga normal.
- **Tiempo medio de respuesta:** 90 ms, con una **mediana estable de 68 ms**.
- **Percentiles:**
  - **P95:** 205 ms → el 95% de las solicitudes respondieron en menos de 205 ms.
  - **P99:** 469 ms → un pequeño porcentaje alcanzó picos cercanos al medio segundo.
- **Throughput:** 9.73 req/s → estable en un escenario controlado.

✅ **Conclusión:** Bajo condiciones normales, el sistema responde de forma **óptima y estable**, con tiempos razonables para un entorno productivo.  

---

## 🔹 Análisis de Stress Test

📊 Tabla de Stress Test

| Label                                   | #Samples | Error % | Avg (ms) | Min (ms) | Max (ms) | Median (ms) | 90th pct (ms) | 95th pct (ms) | 99th pct (ms) | Throughput (req/s) | Received KB/s | Sent KB/s |
|-----------------------------------------|----------|---------|----------|----------|----------|-------------|---------------|---------------|---------------|---------------------|----------------|-----------|
| comments Transaction Controller - stress| 3000     | 0.00%   | 69.48    | 38       | 247      | 68.00       | 74.00         | 77.00         | 103.97        | 198.16              | 292.50         | 27.44     |
| GET - comment                           | 3000     | 0.00%   | 69.48    | 38       | 247      | 68.00       | 74.00         | 77.00         | 103.97        | 194.75              | 287.47         | 26.97     |
| GET - post                              | 3000     | 0.00%   | 70.23    | 39       | 253      | 68.00       | 74.00         | 78.95         | 136.96        | 198.03              | 283.07         | 26.67     |
| GET - user                              | 3000     | 0.00%   | 88.10    | 38       | 742      | 68.00       | 189.90        | 210.00        | 419.00        | 191.69              | 321.30         | 25.67     |
| posts Transaction Controller - stress   | 3000     | 0.00%   | 70.23    | 39       | 253      | 68.00       | 74.00         | 78.95         | 136.96        | 200.98              | 287.28         | 27.07     |
| users Transaction Controller - stress   | 3000     | 0.00%   | 88.10    | 38       | 742      | 68.00       | 189.90        | 210.00        | 419.00        | 191.47              | 320.93         | 25.64     |
| Total                                   | 9000     | 0.00%   | 75.94    | 38       | 742      | 68.00       | 75.00         | 89.00         | 236.00        | 541.87              | 827.55         | 73.52     |

- **Muestras ejecutadas:** 9000
- **Errores:** 0% → excelente manejo del incremento de carga, sin fallos.
- **Tiempo medio de respuesta:** 76 ms (mejor que en el load test).
- **Mediana:** 68 ms (igual que en la prueba de carga).
- **Percentiles:**
  - **P95:** 89 ms → incluso bajo estrés, la mayoría de peticiones respondió en menos de 100 ms.
  - **P99:** 236 ms → valores máximos controlados, sin picos extremos.
- **Throughput:** 542 req/s → el sistema escaló de forma **muy eficiente** ante un alto volumen de solicitudes.

✅ **Conclusión:** El sistema muestra **alta capacidad de escalabilidad y resiliencia**, manteniendo estabilidad y tiempos de respuesta bajos incluso con miles de solicitudes concurrentes.  

---

## 📊 Comparación Global (Load vs Stress)

| Métrica              | Load Test | Stress Test |
|----------------------|-----------|-------------|
| #Samples             | 600       | 9000        |
| Errores (%)          | 0.00 %    | 0.00 %      |
| Tiempo Medio (ms)    | 90.42     | 75.94       |
| Mediana (ms)         | 68        | 68          |
| P95 (ms)             | 204.95    | 89          |
| P99 (ms)             | 468.97    | 236         |
| Throughput (req/s)   | 9.73      | 541.87      |

- En el **Load Test**, los tiempos de respuesta son buenos, pero aparecen **colas más largas en el P95 y P99**, con respuestas lentas cercanas a 500 ms.
- En el **Stress Test**, sorprendentemente, los resultados fueron **más consistentes**: el promedio bajó y los percentiles mejoraron, mostrando un sistema **más eficiente al manejar cargas mucho mayores**.
- **Throughput:** pasó de **9.73 req/s** en carga normal a **541.87 req/s** en estrés, evidenciando una **excelente capacidad de escalabilidad**.

---

## ⚠️ Posibles Cuellos de Botella

1. **Latencias altas en picos (Load Test P99 = 469 ms):** aunque poco frecuentes, indican que bajo ciertas condiciones hay procesos que tardan más de lo esperado.
2. **Distribución desigual de endpoints:** las peticiones a `/user` fueron las más lentas en ambas pruebas (tiempo medio ~127 ms en Load Test, ~88 ms en Stress Test).
3. **Uso de red:** bajo carga extrema el ancho de banda se incrementa, lo que podría ser un factor limitante en despliegues de mayor escala.

---

## 📌 Recomendaciones

- **Optimizar consultas de endpoints más lentos (ej. `/user`).**
- **Monitorear picos de latencia:** aplicar logging para identificar cuándo se producen los tiempos más altos.
- **Pruebas adicionales con ramp-up progresivo:** verificar cómo responde el sistema al aumentar usuarios concurrentes de forma gradual.
- **Simular escenarios mixtos:** incluir operaciones de escritura intensiva además de las de lectura.

---

## ✅ Conclusión Final

El sistema demuestra **gran robustez y capacidad de escalabilidad**.  
- En **condiciones normales (Load Test)**, el rendimiento es estable, aunque se observan picos ocasionales.  
- En **condiciones de alta concurrencia (Stress Test)**, sorprendentemente mejora la consistencia y mantiene tiempos muy bajos, procesando más de **500 solicitudes por segundo sin errores**.  

👉 Esto indica que el sistema está **bien diseñado y preparado para soportar altos volúmenes de tráfico en producción**.


## 📈 Graficos complementarios

### Load Test
![load-test-response-times-over-time](img/load-test-response-times-over-time.png)
![load-test-transaction-per-second](img/load-test-transaction-per-second.png)

## Stress Test
![stress-test-response-times-over-time](img/stress-test-response-times-over-time.png)
![stress-test-transaction-per-second.png](img/stress-test-transaction-per-second.png)
