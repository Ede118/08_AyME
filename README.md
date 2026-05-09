# Automática y Máquinas Eléctricas

## Descripción General
El presente repositorio integra los desarrollos prácticos y simulaciones computacionales correspondientes al estudio de los sistemas automáticos y la dinámica de las máquinas eléctricas.

## Contenido Técnico
La estructura del proyecto está diseñada para abordar la complejidad de los sistemas de conversión de energía desde una perspectiva de ingeniería de control.

### Modelado y Simulación
- **Análisis en el Espacio de Estados:** Implementación de modelos dinámicos para máquinas de corriente continua y alterna.
- **Sistemas de Lazo Cerrado:** Diseño de reguladores de velocidad y torque mediante técnicas de control lineal y no lineal.
- **Entorno Simulink:** Modelos de alta fidelidad que incorporan electrónica de potencia (inversores PWM) y dinámicas de carga mecánica.

### Dominios de Aplicación
1. **Máquinas de CC:** Control por armadura y campo, análisis de transitorios de arranque y frenado.
2. **Máquinas Asincrónicas:** Modelado en ejes de referencia giratorios (dq), control escalar (V/f) y control vectorial.
3. **Máquinas Sincrónicas:** Análisis de estabilidad y sincronismo en sistemas de potencia.

## Requisitos de Software
Es imperativa la disposición de las siguientes herramientas para la ejecución de los algoritmos propuestos:
- **MATLAB:** Para el procesamiento de señales, análisis de estabilidad y cálculo matricial.
- **Simulink:** Para la simulación de diagramas en bloques y modelado físico mediante Simscape Electrical.

## Metodología de Uso
Los archivos `.m` (scripts) y `.slx` (modelos) han sido organizados de forma que las variables de entorno sean cargadas previamente a la ejecución del modelo dinámico. Se recomienda la lectura de los comentarios técnicos insertos en el código, donde se detallan las simplificaciones asumidas en cada modelo.
