# Sistema de detección de correos electrónicos de phishing usando regresión logística

Sistema de detección de correos electrónicos de phishing mediante aprendizaje automático y procesamiento de lenguaje natural.

**Modelo:** regresión logística (aprendizaje supervisado, clasificación binaria) de scikit-learn, con C = 10 elegido con el conjunto de validación y `class_weight="balanced"`. Recibe el texto del correo convertido con TF-IDF (hasta 5 000 términos) más 6 características estructurales, y devuelve la probabilidad de phishing: si es 0,5 o más, el correo es PHISHING; si no, es LEGÍTIMO.

**Universidad Privada Antenor Orrego (UPAO)**
Facultad de Ingeniería - Escuela de Ingeniería de Computación y Sistemas
Curso: Aprendizaje Estadístico - NRC 4995
Docente: Hernan Sagastegui Chigne
Semestre: 2026-II

**Integrantes:**
- Eustaquio Ávila, Joel Antony
- Marquez Rodriguez, Franco Guillermo
- Velásquez Revilla, Favio Adriano

---

## 1. Documentación del proyecto

### Problema
El phishing es uno de los ataques más comunes por correo electrónico. El atacante se hace pasar por un banco, una empresa o una persona de confianza para robar contraseñas o datos personales. El objetivo del proyecto es clasificar automáticamente un correo como **phishing** o **legítimo** a partir de su texto.

### Data-set
Usamos el data-set "Phishing Email Detection" de Kaggle (subhajournal, 2023):
https://www.kaggle.com/datasets/subhajournal/phishingemails

- 18 650 correos en inglés con dos clases: Safe Email y Phishing Email.
- Después de quitar nulos, vacíos y duplicados quedan 17 536 correos (62.6 % legítimos y 37.4 % phishing).
- El data-set no está en este repositorio porque pesa 52 MB. El Colab lo descarga solo desde Kaggle.

### Modelo
1. **Limpieza del texto:** minúsculas, quitar HTML, cambiar enlaces por "url" y correos por "email", quitar números y signos, quitar stopwords y aplicar stemming (Porter).
2. **TF-IDF:** 5000 términos entre unigramas y bigramas.
3. **6 características estructurales:** número de enlaces, número de caracteres, número de palabras, proporción de mayúsculas, signos de exclamación y palabras de urgencia (urgent, verify, password, etc.).
4. **Regresión logística** con clases balanceadas.
5. División estratificada: 70 % entrenamiento (12 275 correos), 20 % validación (3 507) y 10 % prueba (1 754).
6. Con la validación se eligió el parámetro C de la regresión logística (C = 10).

Si la probabilidad de phishing es mayor o igual a 0.5, el correo se clasifica como PHISHING; si no, como LEGÍTIMO.

### Resultados principales
Validación (3 507 correos), para elegir el parámetro C:

| C | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| 0.1 | 0.9549 | 0.9312 | 0.9497 | 0.9403 |
| 1 | 0.9758 | 0.9616 | 0.9741 | 0.9678 |
| **10** | **0.9800** | **0.9704** | **0.9764** | **0.9734** |

Resultados en el conjunto de prueba (1 754 correos) con C = 10:

| Métrica | Resultado | Meta |
|---|---|---|
| Accuracy | 0.9818 | > 0.90 |
| Precision | 0.9713 | > 0.90 |
| Recall | 0.9802 | > 0.90 |
| F1-score | 0.9757 | > 0.90 |
| Tasa de falsos positivos | 0.0173 | < 0.05 |
| AUC | 0.998 | - |

Matriz de confusión: 1079 verdaderos negativos, 19 falsos positivos, 13 falsos negativos y 643 verdaderos positivos.

### Enlaces
- Informe del proyecto final: [docs/Proyecto_Final_Aprendizaje_Estadistico.pdf](docs/Proyecto_Final_Aprendizaje_Estadistico.pdf)
- Estructura del proyecto que pide el curso: [docs/Estructura_Aprendizaje_Estadistico.pdf](docs/Estructura_Aprendizaje_Estadistico.pdf)
- Colab del proyecto: https://colab.research.google.com/drive/1m56d_psmuFG_cEN79wtu0TSujZunVwfb?usp=sharing

---

## 2. Código del sistema

| Archivo | Qué hace |
|---|---|
| `app.py` | Aplicación web en Streamlit: recibe el texto del correo y muestra si es phishing o legítimo. |
| `procesamiento.py` | Funciones de limpieza del texto (`limpiar_texto`) y de las 6 características (`estructurales`), iguales a las del Colab. |
| `modelo_phishing.joblib` | Modelo ya entrenado en el Colab (TF-IDF + características + regresión logística). |
| `requirements.txt` | Librerías con las mismas versiones del Colab. |
| `.streamlit/config.toml` | Tema oscuro de la app. |
| `notebooks/Proyecto_Phishing_Colab.ipynb` | Colab completo: data-set, limpieza, entrenamiento, evaluación y creación de los archivos de la app. |
| `pruebas/prueba_correos_nuevos.py` | Prueba el modelo guardado con 6 correos nuevos. |
| `docs/Proyecto_Final_Aprendizaje_Estadistico.pdf` | Informe del proyecto final. |
| `docs/Estructura_Aprendizaje_Estadistico.pdf` | Estructura del proyecto que pide el curso (secciones I a VII). |

---

## 3. Ejecución y pruebas

### Ejecutarlo en una computadora
Se necesita Python 3.13 (la misma versión del Colab).

```
pip install -r requirements.txt
streamlit run app.py
```

Luego se abre en el navegador la dirección que muestra la terminal (normalmente http://localhost:8501).

Para probar el modelo sin abrir la app:

```
python pruebas/prueba_correos_nuevos.py
```

### Prueba con correos nuevos
Probamos el sistema con 6 correos escritos por nosotros, que no están en el data-set:

| Correo | Esperado | Predicho | P(phishing) | ¿Acierta? |
|---|---|---|---|---|
| Hi John, attached is the report for tomorrow's meeting... | LEGÍTIMO | LEGÍTIMO | 0.0010 | Sí |
| Reminder: the team lunch was moved to Friday at 1 pm... | LEGÍTIMO | LEGÍTIMO | 0.0064 | Sí |
| Hello professor, I am sending you the homework for chapter 4... | LEGÍTIMO | PHISHING | 0.8648 | No |
| URGENT: Your account has been suspended! Verify your password... | PHISHING | PHISHING | 0.8584 | Sí |
| Congratulations!!! You have won $1,000,000. Click here... | PHISHING | PHISHING | 0.8185 | Sí |
| Dear customer, we detected unusual activity in your bank account... | PHISHING | PHISHING | 0.8317 | Sí |

El sistema acierta 5 de 6. El correo "Hello professor..." es legítimo pero sale como phishing. Lo dejamos tal cual porque es un resultado real del modelo y muestra una de sus limitaciones.

### Aplicación publicada
La app está publicada en Streamlit Community Cloud: https://detector-phishing-ml.streamlit.app
