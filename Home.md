# **Consulta 01 - Entornos de virtualización y Docker.**
## **Estudiante**: 
María Alejandra Vargas López
## **Desarrollo:** 
### Pregunta 1. ¿Qué es la virtualización en informática?
La virtualización es una tecnología que permite la creación de entornos virtuales desde una única máquina física, lo que permite un uso más eficiente de los recursos al distribuirlos en todos los entornos informáticos.
Mediante software, la virtualización crea una capa de abstracción sobre el hardware informático, dividiendo los componentes de un único sistema como procesadores, memoria, redes y almacenamiento en múltiples máquinas virtuales (VM). Cada VM ejecuta su propio sistema operativo (SO) y se comporta como una computadora física separada, a pesar de compartir el mismo hardware subyacente.

### Pregunta 2. ¿Qué es Docker y para qué sirve?
Docker es una plataforma de software que permite crear, probar e implementar aplicaciones rápidamente. Docker empaqueta software en unidades estandarizadas llamadas contenedores que incluyen todo lo necesario para que el software se ejecute, incluidas bibliotecas, herramientas de sistema, código y versión ejecutable. Con Docker, puede implementar y ajustar la escala de aplicaciones rápidamente en cualquier entorno con la certeza de saber que su código se ejecutará.
Docker sirve para simplificar el desarrollo y la entrega de aplicaciones distribuidas. Hace que la contenedorización sea más rápida y sencilla. Al igual que otras tecnologías de contenedorización, incluido Kubernetes, Docker desempeña un papel crucial en el desarrollo de software moderno, específicamente en la arquitectura de microservicios. 
<img width="597" height="335" alt="image" src="https://github.com/user-attachments/assets/f6e06a76-a31c-4f52-84af-6e0611a80fc1" />

### Pregunta 3. ¿Qué es un contenedor en Docker?
Los contenedores Docker son entornos ligeros para alojar aplicaciones. Al igual que las máquinas virtuales, están diseñados para ser fácilmente portátiles entre diferentes ordenadores y para aislar las cargas de trabajo.
Sin embargo, una de las principales diferencias entre Docker y las máquinas virtuales es que los contenedores Docker comparten recursos del sistema operativo con el servidor que los aloja. En cambio, las máquinas virtuales utilizan un sistema operativo invitado virtualizado .

### Pregunta 4. ¿En qué situaciones se utiliza Docker?
* En la creación de aplicaciones diseñadas con una arquitectura de microservicios que se adaptan perfectamente a los contenedores Docker, 
* En la capacidad de probar aplicaciones dentro de contenedores Docker y luego implementarlas en producción utilizando los mismos contenedores es otro caso de uso importante de Docker
* Resulta muy útil para los desarrolladores que se encuentran en las primeras etapas de la creación de una aplicación y buscan una forma sencilla de compilarla y ejecutarla para realizar pruebas
* Los contenedores Docker son portátiles, lo que significa que se pueden trasladar fácilmente de un servidor o entorno en la nube a otro con mínimos cambios de configuración, en la implementación de aplicaciones independientes del sistema operativo 
* Sirven para reducir costos en las empresas.
<img width="521" height="383" alt="image" src="https://github.com/user-attachments/assets/38744991-886c-47bc-826f-dc1680c4d9a2" />

## **Referencias:** 
https://www.ibm.com/mx-es/think/topics/virtualization
https://www.ibm.com/mx-es/think/topics/docker
https://aws.amazon.com/es/docker/
https://www.techtarget.com/it-infrastructure/tip/6-use-cases-for-Docker-containers-and-when-to-pass
