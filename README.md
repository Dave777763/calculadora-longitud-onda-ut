# Calculadora de Ondas Ultrasónicas (UT)

Aplicación web interactiva para calcular longitud de onda ($\lambda = V / f$), frecuencia ($f = V / \lambda$), velocidad acústica del material ($V = \lambda \cdot f$), porcentaje de reflexión acústica ($\%R = [(Z_2 - Z_1)/(Z_2 + Z_1)]^2 \times 100$), Ley de Snell ($\sin\alpha / \sin\theta = V_i / V_2$), campo cercano ($N = D^2 f / 4V$), divergencia del haz ($\arcsin[1.22 V / (D \cdot f)]$) y relación de amplitudes en decibeles ($\text{dB} = 20 \log_{10}(A_2 / A_1)$) en ensayos no destructivos por ultrasonido (UT).

## Características

- **Cálculo de longitud de onda ($\lambda = V / f$):** a partir de la velocidad acústica ($V$) y la frecuencia ($f$), incluyendo sensibilidad teórica ($\lambda / 2$).
- **Cálculo de frecuencia ($f = V / \lambda$):** en MHz, kHz y Hz, periodo de onda ($T$) y sugerencia de transductor estándar más cercano, con selector de material o velocidad manual.
- **Cálculo de velocidad del material ($V = \lambda \cdot f$):** en pulg/µseg, cm/µseg, mm/µseg, m/s y pulg/s, con identificación automática de los materiales más cercanos en la tabla UT.
- **Cálculo de porcentaje de reflexión ($\%R$):** a partir de las impedancias acústicas ($Z_1$ y $Z_2$) de dos materiales de la tabla o manuales, mostrando $\%R$, $\%T$ (transmisión), coeficientes $R$, $T$, $r$, relación $Z_2 / Z_1$ y diagrama visual de interfaz acústica.
- **Ley de Snell ($\sin\alpha / \sin\theta = V_i / V_2$):** permite despejar cualquiera de las 4 variables —ángulo refractado ($\theta$), ángulo incidente ($\alpha$), velocidad refractada ($V_2$) o velocidad incidente ($V_i$)— en km/seg u otras unidades con selector de materiales y modo de onda ($V_L$ / $V_S$), mostrando el coeficiente de refracción, 1er y 2do ángulo crítico, detección de reflexión total, coincidencia de materiales más cercanos y diagrama visual de rayos.
- **Campo cercano ($N = \frac{D^2 \cdot f}{4 V}$):** calcula la longitud de la zona de Fresnel en mm, pulgadas y cm a partir del diámetro del cristal ($D$), la frecuencia ($f$) y la velocidad del material ($V$ en km/seg u otras unidades), mostrando la longitud de onda, la zona de campo lejano ($3N$), la divergencia del haz y un diagrama visual del perfil del haz ultrasónico.
- **Divergencia del haz ($\gamma = \arcsin\left(\frac{1.22 V}{D \cdot f}\right)$):** calcula el semiángulo de divergencia y el ángulo total del haz ($2\gamma$) en grados, mostrando el argumento del seno, la longitud de onda, el campo cercano ($N$), la relación $D/\lambda$ y alerta cuando el argumento supera 1 ($D < 1.22\lambda$).
- **Decibeles ($\text{dB} = 20 \log_{10}(A_2 / A_1)$):** calcula decibeles a partir de las amplitudes $A_2$ y $A_1$, o despeja $A_2$ o $A_1$ a partir de dB, con presets comunes de UT ($\pm 6$, $\pm 12$, $\pm 20\text{ dB}$), botón para intercambiar $A_2 \leftrightarrow A_1$, desarrollo paso a paso y diagrama comparativo tipo A-Scan.
- Selección de materiales con tabla interactiva de 41 propiedades acústicas (velocidad longitudinal, velocidad de corte/transversal e impedancia acústica).
- Soporte para modo de onda longitudinal y transversal (shear), así como velocidad personalizada.
- Conversión automática de unidades de velocidad, longitud de onda y frecuencia con presets comunes.
- Visualización gráfica de la onda en tiempo real mediante Canvas.

## Uso local

Abre `index.html` directamente en cualquier navegador web moderno; no requiere compilación ni dependencias externas.
