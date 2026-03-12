## ¿En qué se basa la FPGA?

Una **FPGA**: _Field Programmable Gate Array_, es un dispositivo semiconductor que contiene bloques de lógica configurables (CLB) y una red de interconexiones programables. A diferencia de un microprocesador convencional que ejecuta instrucciones de forma secuencial, la FPGA permite "dibujar" circuitos mediante código (Verilog), creando hardware personalizado que funciona de manera paralela.

En este tutorial, utilizamos la **TangNano 9k**, que destaca por su eficiencia y su compatibilidad con el ecosistema de código abierto. El objetivo es aprender a transformar descripciones de hardware en flujos de bits (bitstreams) que configuran físicamente los transistores del chip para realizar tareas específicas, como el control de periféricos o el procesamiento de datos.

---

## Índice del Tutorial

A continuación, se presenta la secuencia metodológica seguida para el dominio del entorno:

* [[1. Instalación de las herramientas]]: Configuración del entorno en VS Code, OSS-CAD-SUITE y gestión de drivers.
* [[2. Uso del toolchain para diseño en FPGA]]: Verificación del flujo de síntesis, ruteo y carga.
* [[3. Descarga de la plantilla]]: Organización de la estructura de archivos y manejo de restricciones (.cst).
* [[4. Primer diseño... Display 7 segmentos]]: Implementación de lógica combinacional y decodificación.
* [[5. Primer diseño secuencial]]: Desarrollo de sistemas con memoria y estados.
