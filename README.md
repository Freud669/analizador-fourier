# Analizador de Fourier

Calculadora y graficadora de Series de Fourier para funciones escalonadas a trozos. Proyecto de Matemáticas Avanzadas.

Ver en línea: https://freud669.github.io/analizador-fourier/

## Qué hace

1. **Grafica la función escalonada.** Cada escalón tiene su valor y su intervalo (desde, hasta). Se dibujan tres periodos.
2. **Calcula los coeficientes a₀, aₙ y bₙ.** Muestra las fórmulas, la integral de cada escalón, el resultado en forma cerrada, una tabla con los primeros coeficientes y el espectro de amplitudes Aₙ.
3. **Escribe la serie de Fourier** con los coeficientes obtenidos y sus primeros términos.
4. **Compara la función con la serie truncada** en n armónicos. n se elige con botones, un campo o un deslizador, y hay una animación de 1 a 60. También indica qué porcentaje de la energía de la señal se reconstruye (identidad de Parseval).

## Convención

Con periodo T y ω₀ = 2π/T:

- a₀ = (1/T) ∫ f(t) dt
- aₙ = (2/T) ∫ f(t) cos(nω₀t) dt
- bₙ = (2/T) ∫ f(t) sen(nω₀t) dt

f(t) = a₀ + Σ [aₙ cos(nω₀t) + bₙ sen(nω₀t)]

Los valores aceptan fracciones y múltiplos de π: `-pi`, `pi/2`, `2pi/3`, `-1/3`.
