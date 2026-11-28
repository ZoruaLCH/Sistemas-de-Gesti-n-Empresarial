# Guía de Estudio: Entender la Inteligencia Artificial

Este documento resume los conceptos fundamentales de la **Primera parte: entender la IA**, estructurado en cuatro bloques temáticos principales para facilitar su estudio y repaso.

---

## Bloque 1: Fundamentos

### 1. ¿Qué es la IA?
* **Definición:** La Inteligencia Artificial (IA) es una rama de la informática dedicada a crear sistemas capaces de realizar tareas que normalmente requieren inteligencia humana.
* **Capacidades clave:** Razonamiento, aprendizaje, percepción, comprensión del lenguaje natural, resolución de problemas y toma de decisiones.
* **Diferencia con el software tradicional:** Mientras que la programación clásica sigue reglas explícitas escritas por humanos (*"si pasa A, haz B"*), la IA aprende patrones a partir de datos para tomar sus propias decisiones o hacer predicciones.

### 2. Historia de la IA
* **1950 - Test de Turing:** Alan Turing propone una prueba para evaluar si una máquina puede exhibir un comportamiento inteligente indistinguible del de un humano.
* **1956 - Conferencia de Dartmouth:** John McCarthy acuña oficialmente el término *"Inteligencia Artificial"*, marcando el nacimiento de la disciplina.
* **Años 70 y 80 - Inviernos de la IA:** Periodos de reducción de financiación y pesimismo debido a las limitaciones de cómputo de la época y expectativas no cumplidas.
* **1997 - Deep Blue:** La supercomputadora de IBM derrota al campeón mundial de ajedrez Garry Kasparov.
* **2012 - Revolución del Deep Learning:** El modelo *AlexNet* gana el concurso de reconocimiento de imágenes ImageNet usando GPUs, demostrando el poder de las redes neuronales profundas.
* **2017 - Arquitectura Transformer:** Google publica el artículo *"Attention Is All You Need"*, sentando las bases de los modelos de lenguaje modernos (como GPT).
* **2022-Actualidad - Auge de la IA Generativa:** Popularización masiva de herramientas capaces de generar texto, imágenes, audio y código a nivel experto.

### 3. Tipos de IA
**Según su capacidad (evolución teórica):**
1. **IA Estrecha o Débil (ANI - *Artificial Narrow Intelligence*):** Diseñada y entrenada para una tarea específica (ej. asistentes de voz, sistemas de recomendación, filtros de spam). Es la única que existe actualmente.
2. **IA General o Fuerte (AGI - *Artificial General Intelligence*):** Un sistema teórico con capacidad cognitiva equivalente a la humana, capaz de entender, aprender y aplicar conocimientos en cualquier dominio.
3. **Superinteligencia Artificial (ASI):** Un nivel hipotético en el que la inteligencia de la máquina supera ampliamente a las mentes humanas más brillantes en todos los ámbitos.

**Según su funcionalidad:**
* **Máquinas reactivas:** Solo responden a estímulos actuales sin memoria (ej. Deep Blue).
* **Memoria limitada:** Pueden usar experiencias pasadas recientes para tomar decisiones (ej. coches autónomos).
* **Teoría de la mente (en desarrollo):** Capacidad de comprender emociones, creencias e intenciones humanas.
* **Autoconciencia (teórica):** Máquinas con conciencia propia.

---

## Bloque 2: Cómo aprenden las máquinas

### 4. Machine Learning (Aprendizaje Automático)
Es el subcampo de la IA que permite a las máquinas aprender de los datos sin ser programadas explícitamente. Se divide en tres paradigmas principales:
* **Aprendizaje Supervisado:** El modelo aprende a partir de datos **etiquetados** (ej. fotos marcadas como "perro" o "gato"). Se usa para *clasificación* y *regresión* (predicción de valores numéricos).
* **Aprendizaje No Supervisado:** El modelo busca patrones ocultos en datos **sin etiquetar** (ej. segmentación de clientes por hábitos de compra o *clustering*).
* **Aprendizaje por Refuerzo:** Un agente aprende a tomar decisiones interactuando con un entorno mediante un sistema de **recompensas y castigos** (ej. entrenamiento de bots para videojuegos o robótica).

### 5. Deep Learning y Redes Neuronales
* **Redes Neuronales Artificiales (RNA):** Algoritmos inspirados en la estructura del cerebro humano. Están compuestos por nodos (neuronas) organizados en capas:
  * *Capa de entrada:* Recibe los datos brutos.
  * *Capas ocultas:* Procesan la información ajustando **pesos** y **sesgos** mediante funciones matemáticas.
  * *Capa de salida:* Entrega el resultado o predicción final.
* **Deep Learning (Aprendizaje Profundo):** Es un subconjunto del Machine Learning que utiliza redes neuronales con **muchas capas ocultas** (redes profundas). Es excelente para procesar grandes volúmenes de datos no estructurados (imágenes, audio, texto complejo).

### 6. Multimodalidad: la IA que ve y habla
* **Concepto:** Capacidad de un modelo de IA para procesar, comprender y generar información a través de múltiples formatos o "modalidades" simultáneamente (texto, imagen, audio, vídeo).
* **Funcionamiento:** El sistema traduce diferentes tipos de datos a un espacio matemático común (representaciones vectoriales o *embeddings*), permitiéndole relacionar, por ejemplo, la descripción escrita de un objeto con su apariencia visual o su sonido.
* **Aplicaciones:** Asistentes capaces de analizar una foto en tiempo real mientras conversan por voz, generación de vídeo a partir de texto, o transcripción y resumen automático de reuniones.

---

## Bloque 3: Crear con IA

### 7. Herramientas para crear IA
El ecosistema de desarrollo de IA se apoya en librerías, plataformas y repositorios estandarizados:
* **Frameworks de desarrollo:**
  * **PyTorch** (Meta) y **TensorFlow** (Google): Las dos bibliotecas principales para construir y entrenar redes neuronales.
  * **Scikit-learn:** Estándar para algoritmos clásicos de Machine Learning.
* **Repositorios y Comunidades:**
  * **Hugging Face:** Conocido como el "GitHub de la IA", permite descargar, entrenar y compartir modelos preentrenados y conjuntos de datos (*datasets*).
  * **Kaggle:** Plataforma para ciencia de datos con competiciones y datasets públicos.
* **Entornos de ejecución en la nube:** Google Colab, Jupyter Notebooks y plataformas empresariales (AWS SageMaker, Azure AI, Google Vertex AI).

### 8. IA Generativa
* **Definición:** Rama de la IA enfocada en la creación de contenido nuevo y original (texto, imágenes, código, música) a partir de patrones aprendidos durante su entrenamiento.
* **Modelos principales:**
  * **LLMs (*Large Language Models*):** Modelos de lenguaje basados en arquitecturas *Transformer* (ej. GPT, Claude, Gemini, Llama) que predicen la siguiente palabra (*token*) más probable en una secuencia.
  * **Modelos de Difusión:** Utilizados para generar imágenes y vídeo (ej. Midjourney, Stable Diffusion, DALL-E). Funcionan aprendiendo a eliminar "ruido" visual de una imagen paso a paso hasta formar una figura coherente guiada por un texto (*prompt*).

### 9. Hardware necesario · Práctica de montaje
Entrenar y ejecutar modelos de IA requiere una capacidad de cálculo masiva en paralelo:
* **GPU (Unidad de Procesamiento Gráfico):** Es el componente más crítico. A diferencia de la CPU (que tiene pocos núcleos muy rápidos para tareas secuenciales), la GPU tiene miles de núcleos más pequeños ideales para realizar operaciones matriciales simultáneas (esenciales en redes neuronales).
* **VRAM (Memoria de vídeo de la GPU):** Determina el tamaño máximo del modelo que se puede cargar y ejecutar localmente (ej. 8 GB, 16 GB, 24 GB o más).
* **TPU (Unidad de Procesamiento Tensorial):** Chips diseñados específicamente por Google para acelerar cargas de trabajo de IA.
* **Consideraciones de montaje:** Fuente de alimentación de alta potencia, buena refrigeración (flujo de aire o líquida) y suficiente memoria RAM del sistema para preprocesar datos antes de enviarlos a la GPU.

### 10. Software necesario
Para trabajar con IA en un entorno local o servidor se requiere una pila de software específica:
* **Lenguaje de programación:** **Python** es el estándar indiscutible gracias a su sintaxis sencilla y su inmenso ecosistema científico.
* **Controladores y aceleración de hardware:** **CUDA** (plataforma de NVIDIA) y **cuDNN**, que permiten que el software de Python se comunique directamente con los núcleos de la GPU.
* **Gestión de entornos:** Herramientas como **Conda**, **venv** o **Docker** para aislar dependencias y evitar conflictos entre distintas versiones de librerías.
* **Ejecución local de modelos:** Herramientas como **Ollama**, **LM Studio** o **llama.cpp** permiten descargar y ejecutar modelos de lenguaje abiertos directamente en un ordenador personal sin depender de internet.

---

## Bloque 4: Sociedad

### 11. Ética y responsabilidad
El despliegue masivo de la IA plantea desafíos sociales, legales y morales que deben gestionarse:
* **Sesgos y equidad:** Si los datos de entrenamiento contienen prejuicios históricos o sociales, la IA los aprenderá y amplificará (ej. discriminación en procesos de selección o concesión de créditos).
* **Privacidad y protección de datos:** Riesgo de exposición de información sensible utilizada durante el entrenamiento o en las consultas de los usuarios.
* **Alucinaciones y desinformación:** Tendencia de los modelos generativos a inventar datos falsos con total seguridad, además del riesgo de creación de *deepfakes* para manipular la opinión pública.
* **Propiedad intelectual:** Debates legales sobre los derechos de autor de las obras usadas para entrenar modelos y la autoría del contenido generado por IA.
* **Impacto laboral y ambiental:** Transformación del mercado de trabajo (automatización de tareas) y el alto consumo energético y de agua de los centros de datos.
* **Explicabilidad (XAI):** Necesidad de entender *cómo* y *por qué* un modelo toma una decisión crítica (evitar el efecto "caja negra"), especialmente en medicina o justicia.

---

## Glosario de Términos Clave

| Término | Definición breve |
| :--- | :--- |
| **Algoritmo** | Conjunto ordenado de instrucciones o reglas matemáticas diseñadas para resolver un problema. |
| **Dataset** | Conjunto de datos estructurados o no estructurados utilizados para entrenar, validar y probar un modelo de IA. |
| **Entrenamiento** | Proceso mediante el cual un modelo ajusta sus parámetros internos analizando datos para minimizar sus errores. |
| **Inferencia** | Fase en la que un modelo ya entrenado recibe datos nuevos y genera una predicción o resultado. |
| **Overfitting (Sobreajuste)** | Ocurre cuando un modelo memoriza los datos de entrenamiento en lugar de aprender patrones generales, fallando con datos nuevos. |
| **Parámetros / Pesos** | Variables internas que el modelo ajusta durante el entrenamiento y que determinan la importancia de cada dato de entrada. |
| **Prompt** | Instrucción, pregunta o texto de entrada que el usuario proporciona a una IA generativa para obtener una respuesta. |
| **Token** | Unidad básica de texto (una palabra, parte de una palabra o signo de puntuación) que procesan los modelos de lenguaje. |