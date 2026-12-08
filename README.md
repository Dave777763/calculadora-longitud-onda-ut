# Calculadora de Ondas Ultrasónicas (UT)

Aplicación web interactiva para calcular longitud de onda ($\lambda = V / f$), frecuencia ($f = V / \lambda$), velocidad acústica del material ($V = \lambda \cdot f$) y porcentaje de reflexión acústica ($\%R = [(Z_2 - Z_1)/(Z_2 + Z_1)]^2 \times 100$) en ensayos no destructivos por ultrasonido (UT).

## Características

- **Cálculo de longitud de onda ($\lambda = V / f$):** a partir de la velocidad acústica ($V$) y la frecuencia ($f$), incluyendo sensibilidad teórica ($\lambda / 2$).
- **Cálculo de frecuencia ($f = V / \lambda$):** en MHz, kHz y Hz, periodo de onda ($T$) y sugerencia de transductor estándar más cercano, con selector de material o velocidad manual.
- **Cálculo de velocidad del material ($V = \lambda \cdot f$):** en pulg/µseg, cm/µseg, mm/µseg, m/s y pulg/s, con identificación automática de los materiales más cercanos en la tabla UT.
- **Cálculo de porcentaje de reflexión ($\%R$):** a partir de las impedancias acústicas ($Z_1$ y $Z_2$) de dos materiales de la tabla o manuales, mostrando $\%R$, $\%T$ (transmisión), coeficientes $R$, $T$, $r$, relación $Z_2 / Z_1$ y diagrama visual de interfaz acústica.
- Selección de materiales con tabla interactiva de 41 propiedades acústicas (velocidad longitudinal, velocidad de corte/transversal e impedancia acústica).
- Soporte para modo de onda longitudinal y transversal (shear), así como velocidad personalizada.
- Conversión automática de unidades de velocidad, longitud de onda y frecuencia con presets comunes.
- Visualización gráfica de la onda en tiempo real mediante Canvas.

## Uso local

Abre `index.html` directamente en cualquier navegador web moderno; no requiere compilación ni dependencias externas.
