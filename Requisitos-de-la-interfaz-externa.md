# Requisitos de la interfaz externa  

## 3.1 Interfaces de usuario  
Actualmente, no contamos con interfaces diseñadas. A continuación, se presentarán las propuestas de interfaz de usuario **(Por agregar)**.  

* **Propuesta de interfaz de usuario:**  
![Mockup de interfaz - Por agregar](https://github.com/user-attachments/assets/placeholder.png)  

* **Logo de la aplicación:**  
![Logo de LungPath VR](https://github.com/user-attachments/assets/placeholder.png)  

## 3.2 Interfaces de hardware  
El sistema **LungPath VR** interactuará con el siguiente hardware:  
- **Gafas de Realidad Virtual:** Oculus (en el futuro se evaluará compatibilidad con otros modelos).  
- **Computadoras de desarrollo:** Mac Studio, equipos con soporte para desarrollo en 3D y VR.  
- **Sensores y controladores VR:** Se integrarán los controladores estándar de Oculus para interacción con el entorno virtual.  

## 3.3 Interfaces de software  
El sistema interactuará con varios componentes y servicios de software externos. Las interfaces más relevantes incluyen:  

- **Motores de desarrollo 3D:** Se utilizará **Unity con C#** para la construcción del entorno virtual.  
- **Bases de datos:** Se considerará una **base de datos relacional (PostgreSQL o MySQL)** para gestionar información de usuarios y sesiones, además de posibles bases de datos NoSQL para almacenamiento de información médica y simulaciones de IA.  
- **Modelos de IA:** Se integrará con herramientas de **Machine Learning y Computer Vision** para la simulación del crecimiento del cáncer pulmonar. Se evaluará el uso de **TensorFlow, PyTorch o una alternativa compatible con Unity**.  
- **Servicios en la nube:** Se considerará el almacenamiento en la nube para modelos 3D y datos de simulación.  

## 3.4 Interfaces de comunicación  
El sistema utilizará diferentes protocolos de comunicación para garantizar la transmisión de datos en tiempo real:  

- **Protocolo HTTPS para comunicación segura:**  
  Toda la comunicación entre el cliente y el servidor se realizará a través de **HTTPS**, asegurando que los datos estén cifrados en tránsito mediante certificados **SSL/TLS**.  

- **WebSockets para sincronización en tiempo real:**  
  Se utilizarán **WebSockets** para la interacción en tiempo real dentro del entorno de simulación VR, permitiendo una experiencia fluida y sin retrasos.  

- **Procesamiento en la nube:**  
  Se evaluará el uso de **servidores en la nube** para mejorar la capacidad de cómputo de los modelos de simulación de cáncer pulmonar.  

- **Soporte para exportación de datos médicos:**  
  Se permitirá la integración con formatos estándar de imágenes médicas como **DICOM**, para analizar casos clínicos y validar diagnósticos dentro del simulador.  