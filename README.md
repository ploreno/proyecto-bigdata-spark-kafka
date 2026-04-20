# proyecto-bigdata-spark-kafka
Proyecto de análisis de ventas con Spark y Kafka
 Procesamiento Batch de Ventas con Apache Spark
📌 Descripción del proyecto
Este proyecto implementa un proceso de análisis de datos de ventas utilizando Apache Spark en modo batch.
El objetivo es procesar un conjunto de datos histórico para identificar patrones de compra, productos más vendidos, comportamiento de clientes por región y tendencias de ventas, facilitando la toma de decisiones basada en datos.

📊 Dataset
Se utilizó el archivo train.csv, descargado desde Kaggle, el cual contiene información de transacciones de ventas.
Variables principales:
•	Category
•	Region
•	Order Date
•	Precio
Este conjunto de datos permite realizar un análisis completo del comportamiento comercial.

🧠 Tecnologías utilizadas
•	Apache Spark
•	PySpark
•	Python 3

⚙️ Funcionamiento del sistema
El procesamiento en batch incluye las siguientes etapas:
1.	Carga del dataset desde archivo CSV
2.	Limpieza de datos (valores nulos o inconsistentes)
3.	Transformación de datos
4.	Agrupación y agregación de información
5.	Generación de métricas de ventas

📂 Estructura del proyecto
proyecto-batch-spark/
│
├── batch_spark/
│   ├── main.py
│   ├── procesamiento.py
│
├── data/
│   ├── train.csv
│
├── requirements.txt
└── README.md

📈 Resultados esperados
•	Identificación de productos más vendidos
•	Análisis de ventas por región
•	Segmentación de clientes
•	Detección de patrones de compra

👩‍💻 Autor
•	Nombre: Paola Andrea Loreno
•	Programa: Ingeniería de Sistemas
•	Curso: Big Data

📌 Nota: Este proyecto fue desarrollado con fines académicos para el análisis de datos mediante procesamiento batch utilizando Apache Spark.


