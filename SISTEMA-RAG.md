# Definición

La Generación Aumentada por Recuperación (RAG, por sus siglas en inglés: Retrieval-Augmented Generation) es una técnica avanzada de inteligencia artificial que combina los modelos generativos de lenguaje (LLM) y los sistemas tradicionales de recuperación de información, como motores de búsqueda o bases de datos.

Los modelos de lenguaje de gran tamaño (LLM) se entrenan con volúmenes de datos y parámetros muy grandes. Gracias a ello, pueden generar texto original, responder preguntas, traducir idiomas o completar frases de manera coherente. Sin embargo, estos modelos solo pueden generar respuestas basadas en la información incluida en su conjunto de entrenamiento, la cual puede estar desactualizada o no incluir datos específicos de una organización o dominio.

Para resolver esta limitación, surge la generación aumentada por recuperación (RAG), una metodología que tomas las respuestas de un LLM y las mejora con información proveniente de fuentes externas y actualizadas, sin necesidad de reentrenar el modelo. Así, el sistema puede ofrecer respuestas más precisas, relevantes y contextualmente adecuadas.

<img width="800" height="472" alt="image" src="https://github.com/user-attachments/assets/3703179d-1175-443c-a167-76ba87acbebc" />

# Funcionamiento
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

# Embeddings

Los embeddings son representaciones vectoriales densas de palabras, frases o incluso documentos, expresadas en un espacio continuo de baja dimensión.
Su función principal es traducir el lenguaje humano en datos numéricos que los modelos de inteligencia artificial puedan procesar, comparar y razonar matemáticamente. 

Estas representaciones se almacenan en una base de datos vectorial, que funciona como una biblioteca de conocimiento accesible y optimizada para búsquedas semánticas.

Cada palabra o frase se transforma en un vector (una lista de números) que refleja su significado semántico y contextual.

<img width="800" height="211" alt="image" src="https://github.com/user-attachments/assets/1863c342-705f-4b38-a002-bda7449f9440" />

# Referencias
* https://aws.amazon.com/es/what-is/retrieval-augmented-generation/
* https://cloud.google.com/use-cases/retrieval-augmented-generation?hl=es
* https://www.oracle.com/latam/artificial-intelligence/generative-ai/retrieval-augmented-generation-rag/
* https://www.innovatiana.com/es/post/rag-101
* https://arrobasystem.com/blogs/blog/retrieval-augmented-generation-revolucionando-la-generacion-de-contenidos-con-inteligencia-artificial
* https://gustavo-espindola.medium.com/qu%C3%A9-son-los-embeddings-y-c%C3%B3mo-se-utilizan-en-la-inteligencia-artificial-con-python-45b751ed86a5
* https://openwebinars.net/blog/embeddings/
