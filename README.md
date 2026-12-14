# Proyecto Final — Data Analysis con Python

## Brecha de ingresos de género en el mercado laboral argentino (2021-2025)

### 1. Problema de investigación

Las diferencias de ingresos entre varones y mujeres constituyen una problemática relevante del mercado laboral. Estas diferencias pueden variar según la actividad económica, el nivel educativo alcanzado y las características de las ocupaciones.

El propósito de este proyecto es analizar cómo se distribuyen esas diferencias y qué sectores presentan mayores brechas de ingresos.

### 2. Pregunta de investigación

¿Cómo varía la brecha de ingresos laborales entre varones y mujeres en Argentina según la rama de actividad y el nivel educativo, y cómo evolucionó entre 2021 y 2025?

Como preguntas complementarias se analizará:

- ¿En qué ramas de actividad se registran las mayores diferencias de ingresos?
- ¿Cómo varían esas diferencias según el nivel educativo alcanzado?
- ¿Las diferencias se mantienen cuando se considera la cantidad de horas trabajadas?

### 3. Rol profesional y audiencia

Consultora externa que asesora a una fundación educativa en la identificación de sectores económicos y perfiles educativos donde convendría focalizar programas de formación y becas.

El análisis buscará aportar información que permita orientar decisiones sobre oportunidades de capacitación y desarrollo laboral.

### 4. Dataset y fuente de información

- **Fuente:** Instituto Nacional de Estadística y Censos (INDEC).
- **Encuesta:** Encuesta Permanente de Hogares (EPH).
- **Base:** individual, total de aglomerados urbanos.
- **Período propuesto:** primer trimestre de cada año, entre 2021 y 2025.
- **Unidad de análisis:** personas ocupadas.

Fuente oficial: https://www.indec.gob.ar/Institucional/Indec/BasesDeDatos

### 5. Variables principales

- Sexo.
- Condición de actividad.
- Ingreso habitual de la ocupación principal.
- Horas trabajadas en la ocupación principal.
- Nivel educativo alcanzado.
- Rama de actividad económica.
- Factores de expansión y ponderadores de ingresos.

Los nombres definitivos de las variables y sus códigos se verificarán en los diseños de registro del INDEC.

### 6. Indicadores (KPIs)

1. Brecha porcentual de ingresos mensuales entre varones y mujeres.
2. Brecha aproximada de ingresos por hora trabajada.
3. Participación femenina por rama de actividad.
4. Ingresos reales según nivel educativo y sexo.

### 7. Metodología

Se utilizará Python y sus bibliotecas Pandas, Matplotlib y Seaborn para realizar:

- Exploración y validación de los datos.
- Limpieza y preparación de las bases.
- Análisis exploratorio y estadístico descriptivo.
- Construcción de indicadores.
- Comparaciones por sexo, rama de actividad y nivel educativo.
- Análisis de la evolución temporal.
- Visualización e interpretación de resultados.

Los ingresos serán ajustados por inflación para permitir comparaciones entre distintos años.

### 8. Resultados esperados

Identificar las ramas de actividad y los niveles educativos donde se observan mayores diferencias de ingresos, reconocer patrones de participación laboral femenina y aportar información que pueda orientar la planificación de programas educativos y becas de formación laboral.

### 9. Limitaciones

- La EPH releva información de aglomerados urbanos y no representa directamente a toda la población del país.
- Los ingresos son declarados por las personas encuestadas.
- Algunos cruces entre variables pueden presentar muestras reducidas.
- Las diferencias de ingresos no demuestran por sí mismas discriminación salarial.
- La información permite identificar asociaciones y patrones, pero no establecer relaciones causales.
- Las horas trabajadas y los ingresos habituales tienen referencias temporales diferentes, por lo que el indicador horario será aproximado.
En desarrollo.
