# Proyecto Final — Análisis de Datos con Python

# Brecha de ingresos de género en el mercado laboral argentino

**Análisis por rama de actividad y nivel educativo a partir de la Encuesta Permanente de Hogares (EPH), primer trimestre de 2024.**

## 1. Problema de investigación

Las diferencias de ingresos entre mujeres y varones constituyen una dimensión relevante de las desigualdades del mercado laboral. Estas diferencias pueden variar según la rama de actividad económica, el nivel educativo alcanzado y las características de las ocupaciones.

Este proyecto busca analizar cómo se distribuyen las diferencias de ingresos laborales entre mujeres y varones ocupados, considerando también las horas trabajadas y la participación en distintas ramas de actividad.

## 2. Pregunta principal de investigación

¿Cómo varían las diferencias de ingresos laborales entre mujeres y varones en el mercado laboral argentino según la rama de actividad económica y el nivel educativo alcanzado, y en qué medida estas diferencias se relacionan con las horas trabajadas?

### Preguntas complementarias

- ¿Qué ramas de actividad presentan las mayores diferencias de ingresos entre mujeres y varones?
- ¿Cómo varían las diferencias de ingresos según el nivel educativo alcanzado?
- ¿Qué diferencias existen en la cantidad de horas trabajadas en la ocupación principal?
- ¿En qué ramas de actividad se registra una mayor o menor participación femenina?
- ¿Las diferencias de ingresos se mantienen al considerar las horas trabajadas?
  
## 3. Objetivo del análisis

Analizar las diferencias de ingresos laborales entre mujeres y varones ocupados en Argentina, considerando la rama de actividad, el nivel educativo y las horas trabajadas.

El propósito aplicado es aportar información que pueda orientar a una fundación educativa en la identificación de sectores económicos y perfiles educativos relevantes para focalizar programas de formación y becas.

## 4. Rol profesional y destinatario del análisis

El proyecto se desarrolla desde el rol de una consultora externa especializada en análisis de datos, convocada por una fundación educativa.

La institución destinataria busca contar con información que contribuya a orientar sus decisiones sobre programas de formación, capacitación y asignación de becas.

Desde este rol, el trabajo no se limita al procesamiento estadístico de los microdatos, sino que contempla la interpretación de los resultados desde una perspectiva aplicada.

Se busca identificar patrones de diferencias de ingresos laborales entre mujeres y varones, considerando la rama de actividad económica, el nivel educativo y las horas trabajadas.

El destinatario principal de los resultados es el equipo directivo y de gestión de la fundación. Por este motivo, la comunicación de los hallazgos priorizará indicadores comprensibles, gráficos comparativos, conclusiones fundamentadas y recomendaciones de carácter educativo.

Las recomendaciones se formularán a partir de la evidencia obtenida, distinguiendo los resultados observados de las posibles líneas de intervención institucional.

## 5. Alcance del proyecto

- **Período principal:** primer trimestre de 2024.
- **Fuente:** Instituto Nacional de Estadística y Censos (INDEC).
- **Encuesta:** Encuesta Permanente de Hogares (EPH).
- **Base utilizada:** microdatos individuales.
- **Cobertura:** total de aglomerados urbanos relevados por la EPH.
- **Unidad de análisis:** personas ocupadas.
- **Ampliación posible:** comparación con el primer trimestre de 2025, sujeta a disponibilidad de tiempo y validación de comparabilidad de las bases.

La comparación con 2025, si se incorpora, será complementaria y no reemplazará el análisis principal de 2024.

## 6. Fuente de información

Los datos se obtienen de las bases de microdatos de la Encuesta Permanente de Hogares publicadas por el INDEC.

Fuente oficial: https://www.indec.gob.ar/Institucional/Indec/BasesDeDatos

Se utiliza el archivo de registros individuales correspondiente al primer trimestre de 2024. La documentación metodológica y el diseño de registro del INDEC se emplean para identificar las variables, sus universos y sus códigos.

## 7. Variables principales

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

## 8. KPIs e indicadores clave del análisis

Se construirán los siguientes indicadores para evaluar las diferencias de ingresos laborales entre mujeres y varones:

1. **Brecha porcentual de ingresos laborales:** diferencia relativa entre el ingreso promedio ponderado de varones y mujeres.
2. **Ingreso promedio por sexo y rama de actividad:** comparación de ingresos habituales según sector económico.
3. **Brecha de ingresos por rama de actividad:** identificación de las diferencias relativas entre mujeres y varones en cada rama.
4. **Brecha de ingresos según nivel educativo:** comparación de ingresos dentro de cada nivel de formación alcanzado.
5. **Participación femenina por rama de actividad:** proporción de mujeres dentro del total de personas ocupadas de cada sector.
6. **Diferencia de horas trabajadas:** comparación de las horas promedio de la ocupación principal entre mujeres y varones.

Como indicador complementario se explorará el ingreso horario aproximado, relacionando el ingreso habitual de la ocupación principal con las horas trabajadas en la semana de referencia.

Los indicadores se calcularán considerando los ponderadores correspondientes de la EPH, los universos de cada variable y el tratamiento documentado de los valores no válidos o no declarados.
## 9. Metodología y herramientas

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

## 10. Resultados esperados

Se espera identificar patrones de diferencias de ingresos entre mujeres y varones, reconocer ramas de actividad con distintas características de participación e ingresos, y analizar cómo se relacionan esas diferencias con el nivel educativo y las horas trabajadas.

Los resultados servirán como insumo descriptivo para reflexionar sobre posibles áreas de intervención educativa y laboral.

## 11. Limitaciones

- La EPH releva información de aglomerados urbanos y no representa directamente a toda la población del país.
- Los ingresos son declarados por las personas encuestadas.
- Algunos cruces entre variables pueden presentar tamaños muestrales reducidos.
- Las diferencias observadas no demuestran por sí mismas discriminación salarial ni relaciones causales.
- El ingreso P21 refiere al ingreso habitual de la ocupación principal, mientras que las horas PP3E_TOT corresponden a la semana de referencia. Por este motivo, el ingreso horario calculado será aproximado y deberá interpretarse con cautela.
- Los resultados corresponden al período analizado y no deben generalizarse automáticamente a otros años.

## 12. Estructura del repositorio

- `README.md`: presentación general del proyecto.
- `proyecto_final_brecha_genero.ipynb`: notebook con el código, el análisis y las visualizaciones.
- `data/`: documentación y archivos de datos procesados que puedan compartirse.
- `docs/`: documentación metodológica, diccionario de variables y fuentes.
- `presentacion/`: presentación ejecutiva del proyecto.

## 13. Estado del proyecto

Proyecto en desarrollo. El análisis principal corresponde al primer trimestre de 2024. La posible incorporación del primer trimestre de 2025 quedará sujeta al avance del trabajo y a la validación de comparabilidad de los datos.
