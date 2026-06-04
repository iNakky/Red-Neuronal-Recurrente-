# Generador de Texto con Red Neuronal Recurrente (RNN - LSTM) 🧠🤖

Proyecto de Deep Learning desarrollado en el módulo de **Ampliación de Programación** para el 2º año del Grado Superior en Desarrollo de Aplicaciones Web (DAW). Consiste en la implementación desde cero de una red neuronal recurrente del subtipo **LSTM (Long Short-Term Memory)** entrenada para modelar y generar texto narrativo de forma autónoma a partir de secuencias lingüísticas.

## 🎯 Objetivo del Proyecto
El sistema aborda el procesamiento del lenguaje natural (NLP) tratando el texto como una **serie temporal de palabras**. Tras ser entrenado con un dataset narrativo de ~50,000 caracteres (ambientado en el universo de Pandora), el modelo es capaz de predecir la palabra subsiguiente con mayor probabilidad estadística en base a una frase inicial (*seed text*), manteniendo la coherencia de estilo y la estructura gramatical del corpus original.

## 🛠️ Stack Tecnológico & Librerías
* **Lenguaje:** Python 3
* **Deep Learning Framework:** TensorFlow / Keras (Functional & Sequential API)
* **Procesamiento de Datos:** NumPy, Keras Preprocessing (Tokenizer, pad_sequences)

## 🏗️ Arquitectura del Modelo
El modelo utiliza una arquitectura secuencial profunda estructurada en las siguientes capas de procesamiento lógico:
1. **Capa de Embedding:** Transforma los índices numéricos de las palabras mapeadas en vectores densos de alta dimensión (`encoding_dim = 256`), capturando relaciones semánticas entre términos.
2. **Capa LSTM (256 unidades):** Capa clave encargada del análisis secuencial y de almacenar las dependencias de memoria a largo plazo en la serie temporal.
3. **Capa de Dropout (0.3):** Incorporada estratégicamente para prevenir el sobreajuste (*overfitting*) y mejorar la capacidad de generalización del modelo.
4. **Capa Dense + Softmax:** Capa de salida que proyecta una distribución de probabilidad multiclase sobre el tamaño total del vocabulario configurado.

## ⚙️ Hiperparámetros de Entrenamiento
* **Optimizador:** Adam (Ajuste de pesos adaptativo eficiente)
* **Función de Pérdida:** `categorical_crossentropy` (Clasificación multiclase)
* **Épocas de Entrenamiento:** 150 *epochs* (Evolución estable de reducción de *loss*)
* **Tamaño de Lote (Batch Size):** 64

## 🚀 Lógica de Generación de Texto
Una vez completado el entrenamiento, el script expone la función `generar_texto()`, la cual realiza el siguiente flujo:
1. Recibe un texto semilla introducido por el usuario (ej: *"El bosque"* o *"Las máquinas no pudieron ver"*).
2. Tokeniza y normaliza la entrada en secuencias numéricas equivalentes a la longitud máxima esperada (`max_len = 50`).
3. Realiza la inferencia de probabilidad mediante el modelo.
4. Aplica una función de muestreo con **Temperatura** (`sample_with_temperature`) para añadir variabilidad creativa y evitar bucles repetitivos en la salida.
5. Concatena dinámicamente la palabra predicha y repite el bucle de forma iterativa según la extensión parametrizada.
