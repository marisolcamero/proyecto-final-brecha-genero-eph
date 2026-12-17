# Proyecto Final — Análisis de Datos con Python

# Brecha de ingresos de género en el mercado laboral argentino

## Cómo acceder y ejecutar el proyecto

El análisis se encuentra desarrollado en un notebook de Google Colab, disponible en este repositorio.

### Acceso directo al notebook

[**Abrir proyecto en Google Colab**](https://colab.research.google.com/github/marisolcamero/proyecto-final-brecha-genero-eph/blob/main/docs/proyecto_final_brecha_genero.ipynb)

Al seleccionar el enlace, el notebook se abrirá directamente en Google Colab.

### Instrucciones para ejecutar el análisis

1. Abrir el notebook mediante el enlace anterior.
2. Esperar a que se cargue el entorno de Google Colab.
3. En el menú superior, seleccionar **Entorno de ejecución**.
4. Elegir **Reiniciar sesión y ejecutar todo**.
5. Confirmar la ejecución si Google Colab lo solicita.
6. Esperar a que finalicen todas las celdas para visualizar los resultados, las tablas de indicadores y los gráficos.

Se recomienda ejecutar el notebook desde el inicio y respetar el orden de las celdas para garantizar la correcta creación de las variables y los resultados.

### Requisitos y datos

- Se requiere una cuenta de Google para utilizar Google Colab.
- No es necesario instalar Python ni las bibliotecas utilizadas.
- Los microdatos originales se obtienen desde el repositorio público de GitHub.
- El notebook utiliza Python y las bibliotecas Pandas, NumPy y Matplotlib, entre otras.
- Los cambios realizados en Google Colab no se guardan automáticamente en GitHub. Para publicar una versión modificada, es necesario volver a guardar y subir el notebook al repositorio.**Análisis por rama de actividad y nivel educativo a partir de la Encuesta Permanente de Hogares (EPH), primer trimestre de 2024.**
  
 ## Presentación del proyecto

La presentación expone los principales resultados del análisis, los indicadores construidos, los hallazgos por nivel educativo y rama de actividad, y las recomendaciones derivadas del relevamiento.

- [Ver presentación final en Google Slides](https://docs.google.com/presentation/d/1AdE1zisIoxgu2s_oEWb0RVZPEoyT2kxd9bc6T1a2vdQ/edit?usp=sharing)

- [Consultar notebook de análisis en Google Colab](https://colab.research.google.com/github/marisolcamero/proyecto-final-brecha-genero-eph/blob/main/docs/proyecto_final_brecha_genero.ipynb)
 

## 1. Problema de investigación

Las diferencias de ingresos entre mujeres y varones constituyen una dimensión relevante de las desigualdades del mercado laboral. Estas diferencias pueden variar según la rama de actividad económica, el nivel educativo alcanzado y las características de las ocupaciones.

Este proyecto analiza cómo se distribuyen las diferencias de ingresos laborales entre mujeres y varones ocupados, considerando también las horas trabajadas y la participación en distintas ramas de actividad.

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

El destinatario principal de los resultados es el equipo directivo y de gestión de la fundación. Por este motivo, la comunicación de los hallazgos prioriza indicadores comprensibles, gráficos comparativos, conclusiones fundamentadas y recomendaciones de carácter educativo.

Las recomendaciones se formulan a partir de la evidencia obtenida, distinguiendo los resultados observados de las posibles líneas de intervención institucional.

## 5. Alcance del proyecto

- **Período:** primer trimestre de 2024.
- **Fuente:** Instituto Nacional de Estadística y Censos (INDEC).
- **Encuesta:** Encuesta Permanente de Hogares (EPH).
- **Base utilizada:** microdatos individuales.
- **Cobertura:** aglomerados urbanos relevados por la EPH.
- **Unidad de análisis:** personas ocupadas.

El análisis corresponde a un período específico y no constituye una comparación evolutiva entre años.

## 6. Fuente de información

Los datos se obtienen de las bases de microdatos de la Encuesta Permanente de Hogares publicadas por el INDEC.

**Fuente oficial:** https://www.indec.gob.ar/Institucional/Indec/BasesDeDatos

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

Se definieron los siguientes indicadores para evaluar las diferencias de ingresos laborales entre mujeres y varones:

1. **Brecha porcentual de ingresos laborales:** diferencia relativa entre el ingreso promedio ponderado de varones y mujeres.
2. **Ingreso promedio por sexo y rama de actividad:** comparación de ingresos habituales según sector económico.
3. **Brecha de ingresos por rama de actividad:** identificación de las diferencias relativas entre mujeres y varones en cada rama.
4. **Brecha de ingresos según nivel educativo:** comparación de ingresos dentro de cada nivel de formación alcanzado.
5. **Participación femenina por rama de actividad:** proporción de mujeres dentro del total de personas ocupadas de cada sector.
6. **Diferencia de horas trabajadas:** comparación de las horas promedio de la ocupación principal entre mujeres y varones.

Como indicador complementario se exploró el **ingreso horario aproximado**, relacionando el ingreso habitual de la ocupación principal con las horas trabajadas en la semana de referencia.

Los indicadores se calcularon considerando los ponderadores correspondientes de la EPH, los universos de cada variable y el tratamiento documentado de los valores no válidos o no declarados.

## 9. Metodología y herramientas

El análisis se desarrolla en Google Colab mediante Python.

**Bibliotecas principales:**

- **Pandas:** lectura, limpieza, transformación y análisis de datos.
- **NumPy:** operaciones numéricas.
- **Matplotlib:** elaboración de gráficos.
- **Seaborn:** visualización estadística.

**Etapas de trabajo:**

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

## 10. Principales resultados

El análisis de los microdatos del primer trimestre de 2024 permitió identificar los siguientes resultados:

- **Brecha de ingresos habituales:** el ingreso promedio ponderado fue de $289.921,78 para las mujeres y $399.265,42 para los varones. La diferencia relativa fue del **27,39 %**.
- **Horas trabajadas:** las mujeres registraron un promedio de 28,28 horas semanales en la ocupación principal, frente a 37,30 horas de los varones. La diferencia fue de aproximadamente 9 horas semanales.
- **Ingresos según nivel educativo:** en seis de los siete niveles educativos analizados, el ingreso promedio ponderado de los varones fue superior al de las mujeres. Las mayores diferencias porcentuales se observaron en secundario incompleto (44,50 %) y secundario completo (42,43 %).
- **Ingresos por rama de actividad:** entre las actividades que cumplieron el criterio mínimo de 50 registros por sexo, las mayores brechas porcentuales a favor de los varones se observaron en elaboración de productos alimenticios (57,90 %) y actividades jurídicas y de contabilidad (53,07 %).
- **Ingreso aproximado por hora:** la diferencia relativa fue del 5,99 %, inferior a la brecha observada en los ingresos habituales mensuales.

Estos resultados son descriptivos y corresponden a la población representada por la EPH para el período analizado. No permiten establecer por sí solos las causas de las diferencias observadas.

## 11. Visualizaciones

El proyecto incluye cuatro visualizaciones principales:

1. Comparación del ingreso habitual promedio ponderado por sexo.
2. Comparación de las horas semanales promedio trabajadas por sexo.
3. Mapa de calor de los ingresos promedio por sexo y nivel educativo.
4. Gráfico de barras divergentes de las brechas de ingresos por rama de actividad.

Las visualizaciones permiten comunicar los principales patrones identificados y facilitar la comparación entre grupos.

## 12. Limitaciones

- La EPH releva información de aglomerados urbanos y no representa directamente a toda la población del país.
- Los ingresos y las horas trabajadas son declarados por las personas encuestadas.
- Algunos cruces entre variables pueden presentar tamaños muestrales reducidos o composiciones desiguales.
- El criterio de al menos 50 registros por sexo utilizado para comparar ramas de actividad es una decisión operativa de análisis y no garantiza significación estadística.
- Las diferencias observadas no demuestran por sí mismas discriminación salarial ni relaciones causales.
- El ingreso P21 se refiere al ingreso habitual de la ocupación principal, mientras que las horas PP3E_TOT corresponden a la semana de referencia. Por este motivo, el ingreso horario calculado es aproximado y debe interpretarse con cautela.
- Los resultados corresponden al primer trimestre de 2024 y no deben generalizarse automáticamente a otros períodos.

## 13. Estructura del repositorio

```text
proyecto-final-brecha-genero-eph/
├── datos/
│   ├── raw/
│   │   ├── README.md
│   │   └── usu_individual_T124.txt
│   ├── processed/
│   │   └── README.md
│   └── README_data.md
├── documentos/
│   └── diccionario_variables.md
├── docs/
│   └── proyecto_final_brecha_genero.ipynb
└── LÉAME.md
```

- **LÉAME.md:** presentación general, objetivos, metodología y resultados del proyecto.
- **docs/proyecto_final_brecha_genero.ipynb:** notebook con el código, el análisis y las visualizaciones.
- **datos/raw/:** microdatos originales de la EPH.
- **datos/processed/:** documentación sobre los datos procesados.
- **documentos/:** diccionario de variables y documentación complementaria.

## 14. Estado del proyecto

El análisis principal correspondiente al primer trimestre de 2024 se encuentra realizado. Incluye la exploración y preparación de los microdatos, la construcción de indicadores, el análisis comparativo, las visualizaciones y las conclusiones.

