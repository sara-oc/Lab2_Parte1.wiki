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


# Embeddings

Los embeddings son representaciones vectoriales densas de palabras, frases o incluso documentos, expresadas en un espacio continuo de baja dimensión.
Su función principal es traducir el lenguaje humano en datos numéricos que los modelos de inteligencia artificial puedan procesar, comparar y razonar matemáticamente. 

Estas representaciones se almacenan en una base de datos vectorial, que funciona como una biblioteca de conocimiento accesible y optimizada para búsquedas semánticas.

# Funcionamiento
Cada palabra o frase se transforma en un vector (una lista de números) que refleja su significado semántico y contextual.

<img width="800" height="211" alt="image" src="https://github.com/user-attachments/assets/1863c342-705f-4b38-a002-bda7449f9440" />

## sistema RAG - experto en neumonía
Objetivo: Se implementó un sistema Retrieval-Augmented Generation (RAG) orientado al dominio clínico de la neumonía, capaz de responder preguntas médicas en español a partir del manual de neumología clínica a través del link: https://www.neumomadrid.org/wp-content/uploads/manual_neumo_nm.pdf en donde se genero un pdf centrandonos en la parte de neumonia.
El sistema combina modelos de embeddings para la recuperación de contexto y modelos LLM de pregunta–respuesta para generar respuestas precisas y contextualizadas.

## modelos embedding

modelos probados:
* sentence-transformers/all-MiniLM-l6-v2
* sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
* intfloat/multilingual-e5-base

modelos descartados:
Durante la selección se revisaron otras alternativas. Sin embargo, se decidió no incluirlas en las pruebas principales porque no aportaban ventajas significativas frente a los modelos elegidos.

Razones de descarte:
* Algunos modelos están entrenados principalmente en inglés, lo que limita su comprensión del idioma español y reduce la calidad de los resultados en textos médicos.
* Otros presentan un tamaño mayor y requieren más recursos computacionales (tiempo y memoria), sin ofrecer mejoras notables en la precisión o relevancia de las respuestas.
* En general, se priorizó mantener un equilibrio entre rendimiento, compatibilidad con español y eficiencia, seleccionando solo los modelos que cumplían con estos criterios.

## modelo selccionado:
intfloat/multilingual-e5-base : Este modelo ofreció la mejor precisión semántica. Ante la pregunta ¿síntomas de la neumonía?, recuperó el fragmento del texto que describe con exactitud las manifestaciones clínicas: fiebre, escalofríos, tos, expectoración y dolor torácico.
Demostró una comprensión superior del contexto clínico y de las relaciones semánticas entre términos médicos.

## modelos question answering
modelos probados:
* mrm8488/bert-base-spanish-wwm-cased-finetuned-spa-squad2-es
* deepset/minilm-uncased-squad2
* distilbert-base-multilingual-cased

resultados y descarte:
* mrm8488/bert-base-spanish-wwm-cased-finetuned-spa-squad2-es: Respuestas completas, coherentes y precisas; reconoce cuándo no hay información suficiente.
* deepset/minilm-uncased-squad2: Rápido y eficiente, pero genera respuestas parciales o erróneas en español.
* distilbert-base-multilingual-cased: Respuestas vagas e incoherentes; bajo desempeño contextual.


modelo seleccionado: 
mrm8488/bert-base-spanish-wwm-cased-finetuned-spa-squad2-es: Fue el más preciso y confiable en tareas de pregunta–respuesta sobre textos médicos en español. Su entrenamiento con SQuAD2-es le permite identificar tanto respuestas correctas como la ausencia de información pertinente, mostrando un entendimiento profundo del lenguaje clínico.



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