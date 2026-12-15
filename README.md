# Proyecto Final — Análisis de Datos con Python

# Brecha de ingresos de género en el mercado laboral argentino

**Análisis por rama de actividad y nivel educativo a partir de la Encuesta Permanente de Hogares (EPH), primer trimestre de 2024.**

## 1. Problema de investigación

Las diferencias de ingresos entre mujeres y varones constituyen una dimensión relevante de las desigualdades del mercado laboral. Estas diferencias pueden variar según la rama de actividad económica, el nivel educativo alcanzado y las características de las ocupaciones.

Este proyecto busca analizar cómo se distribuyen las diferencias de ingresos laborales entre mujeres y varones ocupados, considerando también las horas trabajadas y la participación en distintas ramas de actividad.

## 2. Pregunta de investigación

¿Cómo varían las diferencias de ingresos entre mujeres y varones en el mercado laboral argentino según la rama de actividad y el nivel educativo, y qué relación tienen con las horas trabajadas?

### Preguntas complementarias

- ¿En qué ramas de actividad se observan las mayores diferencias de ingresos?
- ¿Cómo varían esas diferencias según el nivel educativo alcanzado?
- ¿Qué diferencias existen en las horas trabajadas por mujeres y varones?
- ¿Qué patrones se observan al relacionar los ingresos habituales con las horas trabajadas?

## 3. Objetivo del análisis

Analizar las diferencias de ingresos laborales entre mujeres y varones ocupados en Argentina, considerando la rama de actividad, el nivel educativo y las horas trabajadas.

El propósito aplicado es aportar información que pueda orientar a una fundación educativa en la identificación de sectores económicos y perfiles educativos relevantes para focalizar programas de formación y becas.

## 4. Alcance del proyecto

- **Período principal:** primer trimestre de 2024.
- **Fuente:** Instituto Nacional de Estadística y Censos (INDEC).
- **Encuesta:** Encuesta Permanente de Hogares (EPH).
- **Base utilizada:** microdatos individuales.
- **Cobertura:** total de aglomerados urbanos relevados por la EPH.
- **Unidad de análisis:** personas ocupadas.
- **Ampliación posible:** comparación con el primer trimestre de 2025, sujeta a disponibilidad de tiempo y validación de comparabilidad de las bases.

La comparación con 2025, si se incorpora, será complementaria y no reemplazará el análisis principal de 2024.

## 5. Fuente de información

Los datos se obtienen de las bases de microdatos de la Encuesta Permanente de Hogares publicadas por el INDEC.

Fuente oficial: https://www.indec.gob.ar/Institucional/Indec/BasesDeDatos

Se utiliza el archivo de registros individuales correspondiente al primer trimestre de 2024. La documentación metodológica y el diseño de registro del INDEC se emplean para identificar las variables, sus universos y sus códigos.

## 6. Variables principales

| Dimensión | Variable |
|---|---|
| Sexo | CH04 |
| Edad | CH06 |
| Nivel educativo | NIVEL_ED |
| Condición de actividad | ESTADO |
| Categoría ocupacional | CAT_OCUP |
| Ingreso habitual de la ocupación principal | P21 |
| Horas trabajadas en la ocupación principal | PP3E_TOT |
| Horas trabajadas en otras ocupaciones | PP3F_TOT |
| Rama de actividad | PP04B_COD |
| Intensidad de la ocupación | INTENSI |
| Ponderador general | PONDERA |
| Ponderador asociado al ingreso P21 | PONDIIO |

Los códigos, categorías y universos de cada variable se documentan en el diccionario de variables y se verifican con los diseños de registro oficiales del INDEC.

## 7. Indicadores de análisis

Se prevé construir los siguientes indicadores:

1. **Ingreso habitual de la ocupación principal:** comparación de los ingresos de mujeres y varones.
2. **Brecha porcentual de ingresos:** diferencia relativa entre los ingresos promedio de varones y mujeres.
3. **Participación femenina por rama de actividad:** proporción de mujeres dentro de las personas ocupadas de cada rama.
4. **Ingresos según nivel educativo y sexo:** comparación de ingresos entre grupos educativos.
5. **Horas trabajadas:** comparación de las horas de la ocupación principal por sexo y rama de actividad.
6. **Ingreso horario aproximado:** indicador exploratorio que relaciona el ingreso habitual con las horas trabajadas en la semana de referencia.

Los indicadores se calcularán considerando los ponderadores correspondientes y documentando los criterios de tratamiento de valores faltantes y códigos especiales.

## 8. Metodología y herramientas

El análisis se desarrolla en Google Colab mediante Python.

Bibliotecas principales:

- Pandas: lectura, limpieza, transformación y análisis de datos.
- NumPy: operaciones numéricas.
- Matplotlib: elaboración de gráficos.
- Seaborn: visualización estadística.

Etapas de trabajo:

1. Obtención y exploración de los microdatos.
2. Revisión del diseño de registro y del diccionario de variables.
3. Selección de variables relevantes.
4. Identificación de valores faltantes, códigos especiales y universos de respuesta.
5. Preparación y validación de la población de análisis.
6. Aplicación de ponderadores.
7. Construcción de indicadores.
8. Análisis comparativo por sexo, rama de actividad y nivel educativo.
9. Elaboración de visualizaciones.
10. Interpretación de resultados y recomendaciones.

## 9. Resultados esperados

Se espera identificar patrones de diferencias de ingresos entre mujeres y varones, reconocer ramas de actividad con distintas características de participación e ingresos, y analizar cómo se relacionan esas diferencias con el nivel educativo y las horas trabajadas.

Los resultados servirán como insumo descriptivo para reflexionar sobre posibles áreas de intervención educativa y laboral.

## 10. Limitaciones

- La EPH releva información de aglomerados urbanos y no representa directamente a toda la población del país.
- Los ingresos son declarados por las personas encuestadas.
- Algunos cruces entre variables pueden presentar tamaños muestrales reducidos.
- Las diferencias observadas no demuestran por sí mismas discriminación salarial ni relaciones causales.
- El ingreso P21 refiere al ingreso habitual de la ocupación principal, mientras que las horas PP3E_TOT corresponden a la semana de referencia. Por este motivo, el ingreso horario calculado será aproximado y deberá interpretarse con cautela.
- Los resultados corresponden al período analizado y no deben generalizarse automáticamente a otros años.

## 11. Estructura del repositorio

- `README.md`: presentación general del proyecto.
- `proyecto_final_brecha_genero.ipynb`: notebook con el código, el análisis y las visualizaciones.
- `data/`: documentación y archivos de datos procesados que puedan compartirse.
- `docs/`: documentación metodológica, diccionario de variables y fuentes.
- `presentacion/`: presentación ejecutiva del proyecto.

## 12. Estado del proyecto

Proyecto en desarrollo. El análisis principal corresponde al primer trimestre de 2024. La posible incorporación del primer trimestre de 2025 quedará sujeta al avance del trabajo y a la validación de comparabilidad de los datos.
