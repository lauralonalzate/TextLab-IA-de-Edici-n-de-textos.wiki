## Diagrama de clases que representa las entidades principales del sistema y sus relaciones en el proyecto TextLab:

El diagrama de clases representa las entidades principales del dominio y 
sus relaciones. La clase central es "Texto", que se relaciona con "Error" 
(ortográfico y gramatical) y sus "Sugerencias". "AnalizadorTexto" coordina 
el proceso usando "Diccionario" y "MotorCorreccion". El patrón Strategy 
se implementa en "Exportador" permitiendo diferentes formatos de exportación. 
"HistorialCorreccion" gestiona los últimos 5 textos procesados.

<img width="5466" height="3135" alt="Diagrama_de_Clases_Text_Lab" src="https://github.com/user-attachments/assets/b271ea37-8914-4973-ba15-32246bdf8e89" />
