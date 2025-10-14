# RAG

La Generación Aumentada por Recuperación (RAG, por sus siglas en inglés Retrieval Augmented Generation) es una técnica avanzada de inteligencia artificial que combina los modelos generativos de lenguaje (LLM) y los sistemas tradicionales de recuperación de información, como motores de búsqueda o bases de datos.

Los modelos de lenguaje de gran tamaño (LLM) se entrenan con volúmenes de datos y parámetros muy grandes. Gracias a ello, pueden generar texto original, responder preguntas, traducir idiomas o completar frases de manera coherente. Sin embargo, estos modelos solo pueden generar respuestas basadas en la información incluida en su conjunto de entrenamiento, la cual puede estar desactualizada o no incluir datos específicos de una organización o dominio.

Para resolver esta limitación, surge la generación aumentada por recuperación (RAG), una metodología que tomas las respuestas de un LLM y las mejora con información proveniente de fuentes externas y actualizadas, sin necesidad de reentrenar el modelo. Así, el sistema puede ofrecer respuestas más precisas, relevantes y contextualmente adecuadas.

<img width="800" height="472" alt="image" src="https://github.com/user-attachments/assets/3703179d-1175-443c-a167-76ba87acbebc" />

## Funcionamiento
El funcionamiento de RAG se basa en la integración de la recuperación de información y la generación de texto. Este enfoque permite que los modelos de lenguaje (LLM) produzcan respuestas precisas y actualizadas, fundamentadas en datos externos a su entrenamiento original.

1. Se crean o conectan fuentes de datos externas al modelo.
Estos datos pueden provenir de:
* Bases de datos estructuradas (por ejemplo, registros de clientes o inventarios).
* Documentos no estructurados, como archivos PDF, informes, blogs o transcripciones de chat.
* Fuentes dinámicas, como API, páginas web o repositorios internos.

2. Para que el modelo pueda “entender” esta información, se aplica una técnica llamada embedding, mediante la cual los textos se transforman en representaciones numéricas (vectores). Estas representaciones se almacenan en una base de datos vectorial, que funciona como una biblioteca de conocimiento accesible y optimizada para búsquedas.

Cuando el usuario realiza una consulta, esta se convierte también en una representación vectorial.

Luego, el sistema compara ese vector con los de la base de datos, identificando los fragmentos de información más relevantes.

3. Una vez recuperada la información relevante, el sistema mejora la información original del usuario incorporando los datos encontrados.
Esta etapa se conoce como aumento del contexto (Augmented), y permite que el LLM procese simultáneamente la pregunta y la información de referencia.

El modelo de lenguaje utiliza entonces su conocimiento previo y la información recuperada para generar una respuesta completa, coherente y fundamentada.

De este modo, el texto resultante no solo refleja las habilidades lingüísticas del modelo, sino también el conocimiento actualizado de las fuentes consultadas.

4. Para mantener la precisión del sistema, es necesario actualizar periódicamente la biblioteca de conocimiento. De esta forma, el sistema RAG se mantiene dinámico y vigente, evitando que la información se vuelva obsoleta con el tiempo.

## Algunos módelos de sistema RAG
Para efectos de este proyecto se usaron:

* mrm8488/bert-base-spanish-wwm-cased-finetuned-spa-squad2-es: Eeste modelo puede entender preguntas escritas en español y encontrar la respuesta exacta dentro de un texto, siendo muy útil para la comprensión de texto monlinguües.

* deepset/minilm-uncased-squad2: Este modelo es una versión más ligera y eficiente. Se usa cuando se necesitan respuestas precisas y rápidas a partir de textos en inglés. El propósito en este proyecto es comprobar si un módelo en inglés puede mantener un buen rendimiento con documentos en español ya que presenta gran eficiencia y generalización, además de ser ampliamente probado en tareas de comprensión lectora

* distilbert/distilbert-base-multilingual-cased: Este modelo es una versión más pequeña y rápida. Diseñado para entender y procesar varios idiomas al mismo tiempo. Se utiliza en tareas como clasificación de texto, análisis de sentimientos, búsqueda semántica o comprensión de preguntas en distintos idiomas.

Los tres modelos permiten contrastar precisión, idioma y eficiencia ya que se evalua en español, ingles y multilingüe

# Embeddings

Los embeddings son representaciones vectoriales densas de palabras, frases o incluso documentos, expresadas en un espacio continuo de baja dimensión.
Su función principal es traducir el lenguaje humano en datos numéricos que los modelos de inteligencia artificial puedan procesar, comparar y razonar matemáticamente. 

Estas representaciones se almacenan en una base de datos vectorial, que funciona como una biblioteca de conocimiento accesible y optimizada para búsquedas semánticas.

# Funcionamiento
Cada palabra o frase se transforma en un vector (una lista de números) que refleja su significado semántico y contextual.

<img width="800" height="211" alt="image" src="https://github.com/user-attachments/assets/1863c342-705f-4b38-a002-bda7449f9440" />

## Algunos módelos de embedding
Para efectos de este proyecto se usaron:

* sentence-transformers/all-MiniLM-L6-v2: Diseñado y optimizado para representar oraciones, párrafos o documentos completos como vectores densos de 384 dimensiones. Este modelo mapea cada texto a un espacio vectorial semántico, donde las frases con significados similares quedan más próximas entre sí. Está enfocado en el Inglés

* sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2: Está diseñado para mapear oraciones y párrafos a un espacio vectorial denso de 384 dimensiones, donde los textos con significados similares, incluso en diferentes idiomas, quedan representados por vectores cercanos entre sí.

* intfloat/multilingual-e5-base: Está diseñado para generar representaciones vectoriales altamente semánticas de frases, párrafos o documentos, con un enfoque explícito en recuperación de información y búsqueda semántica contextualizada.

Todos tres enfocados en realizar un proceso de embedding, con diferencias entre ellos, y con la principal característica que E5 está enfocado en retrieval, lo que significa que están optimizados para alimentar directamente bases de datos vectoriales usadas en sistemas RAG

# Referencias
* https://aws.amazon.com/es/what-is/retrieval-augmented-generation/
* https://cloud.google.com/use-cases/retrieval-augmented-generation?hl=es
* https://www.oracle.com/latam/artificial-intelligence/generative-ai/retrieval-augmented-generation-rag/
* https://www.innovatiana.com/es/post/rag-101
* https://arrobasystem.com/blogs/blog/retrieval-augmented-generation-revolucionando-la-generacion-de-contenidos-con-inteligencia-artificial
* https://gustavo-espindola.medium.com/qu%C3%A9-son-los-embeddings-y-c%C3%B3mo-se-utilizan-en-la-inteligencia-artificial-con-python-45b751ed86a5
* https://openwebinars.net/blog/embeddings/
* https://huggingface.co/mrm8488/bert-base-spanish-wwm-cased-finetuned-spa-squad2-es
* https://huggingface.co/deepset/minilm-uncased-squad2
* https://huggingface.co/distilbert/distilbert-base-multilingual-cased
* https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2
* https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2#sentence-transformersparaphrase-multilingual-minilm-l12-v2
* https://huggingface.co/intfloat/multilingual-e5-base