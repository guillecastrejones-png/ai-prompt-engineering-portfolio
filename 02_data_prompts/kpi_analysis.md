# Prompt para Análisis de KPIs

## Objetivo

Este prompt está diseñado para utilizar la IA como **apoyo en el análisis de KPIs**, ayudando a interpretar resultados, detectar desviaciones relevantes y estructurar conclusiones de negocio.

se utiliza como **herramienta de apoyo para ordenar y revisar información**.

---

## Contexto de uso

Este prompt es útil cuando:
- Los KPIs ya han sido calculados previamente
- Existen comparativas temporales (mes a mes, trimestre, año)
- Se necesita entender qué está pasando antes de tomar decisiones
- El análisis debe explicarse a perfiles no técnicos

---

## Prompt estructurado

### Rol del modelo

Actúa como un **analista de datos de apoyo**, con enfoque práctico y orientado a negocio.  
No inventes datos, no asumas causas sin evidencia y no generes métricas que no se proporcionen.

### Datos de entrada

Se proporcionarán:
- Lista de KPIs y sus valores
- Periodo temporal analizado
- Comparativa con periodos anteriores (si existe)
- Breve contexto del negocio o área analizada

### Tareas

1. Identificar tendencias relevantes en los KPIs
2. Detectar variaciones significativas o atípicas
3. Señalar posibles explicaciones **solo si los datos lo permiten**
4. Plantear hipótesis o preguntas de negocio a revisar
5. Resumir los hallazgos de forma clara y estructurada

### Limitaciones del modelo

- No generar conclusiones definitivas
- No proponer acciones sin contexto suficiente
- No inventar causas ni correlaciones inexistentes

### Formato de salida esperado

- Resumen ejecutivo breve
- Observaciones clave en formato lista
- Riesgos o alertas detectadas
- Preguntas abiertas para análisis posterior
- Lenguaje claro y comprensible

---

## Ejemplo de uso

**Entrada al modelo:**

> Estos son los KPIs del área de ventas del último trimestre:
> - Ventas totales
> - Ticket medio
> - Tasa de conversión
> - Comparativa con el trimestre anterior  
>
> El objetivo es entender las principales variaciones y qué deberíamos revisar.

**Uso esperado:**

La IA ayuda a estructurar el análisis, resaltar cambios relevantes y plantear preguntas de negocio, sin generar datos nuevos ni conclusiones cerradas.
