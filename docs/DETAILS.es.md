# Chordity: en profundidad e historial de las versiones anteriores

Este documento contiene la parte 4 del [README](../README.es.md) y el historial de cambios de las versiones anteriores. El modo de uso, los principios, el funcionamiento y el historial de la última versión están en el README.

[한국어](DETAILS.md) · [English](DETAILS.en.md) · [日本語](DETAILS.ja.md) · [中文](DETAILS.zh.md) · [Français](DETAILS.fr.md) · **Español**

## Índice

- **[Parte 4. En profundidad](#parte-4-en-profundidad)**
  - [4-1. Algoritmos y fórmulas](#4-1-algoritmos-y-fórmulas)
    - [(1) Remuestreo con retardo 0](#1-remuestreo-con-retardo-0), [(2) FFT real](#2-fft-real), [(3) Flujo espectral por bandas y envolvente de ataques](#3-flujo-espectral-por-bandas-y-envolvente-de-ataques), [(4) Estimación del tempo](#4-estimación-del-tempo), [(5) Seguimiento de beats por DP (Ellis, 2007)](#5-seguimiento-de-beats-por-dp-ellis-2007), [(6) Refinamiento de beats](#6-refinamiento-de-beats), [(7) Verificación de la fase del pulso](#7-verificación-de-la-fase-del-pulso), [(8) Verificación del nivel de pulso](#8-verificación-del-nivel-de-pulso), [(9) Determinación de la subdivisión del pulso](#9-determinación-de-la-subdivisión-del-pulso), [(10) Picos espectrales, afinación y croma](#10-picos-espectrales-afinación-y-croma), [(11) Agregación sincronizada con el pulso, suelo del bajo y tonalidad](#11-agregación-sincronizada-con-el-pulso-suelo-del-bajo-y-tonalidad), [(12) Plantillas de acordes y puntuación de emisión](#12-plantillas-de-acordes-y-puntuación-de-emisión), [(13) Viterbi de acordes: O(T·K)](#13-viterbi-de-acordes-otk), [(14) Evidencia del primer tiempo y HMM del compás](#14-evidencia-del-primer-tiempo-y-hmm-del-compás), [(15) Programación del metrónomo](#15-programación-del-metrónomo), [(16) Síntesis de piano](#16-síntesis-de-piano), [(17) Voicing y pulsación de teclas](#17-voicing-y-pulsación-de-teclas), [(18) Seguimiento de modulaciones](#18-seguimiento-de-modulaciones), [(19) Notación Camelot](#19-notación-camelot), [(20) Análisis armónico con números romanos](#20-análisis-armónico-con-números-romanos), [(21) Refuerzos por tipo de canción](#21-refuerzos-por-tipo-de-canción), [(22) Ligaduras y posición de los cambios](#22-ligaduras-y-posición-de-los-cambios), [(23) Síntesis de guitarra acústica](#23-síntesis-de-guitarra-acústica), [(24) Siguiendo el rasgueo](#24-siguiendo-el-rasgueo), [(25) Síntesis de sintetizador y pad](#25-síntesis-de-sintetizador-y-pad), [(26) Síntesis de los kits de batería](#26-síntesis-de-los-kits-de-batería), [(27) La púa y la longitud vibrante de la cuerda](#27-la-púa-y-la-longitud-vibrante-de-la-cuerda), [(28) Escucha y síntesis del bajo](#28-escucha-y-síntesis-del-bajo), [(29) Síntesis del violín y afinación justa](#29-síntesis-del-violín-y-afinación-justa)
  - [4-2. El mundo físico](#4-2-el-mundo-físico)
    - [Sonido, altura y temperamento igual](#sonido-altura-y-temperamento-igual), [Armónicos](#armónicos), [Bandas de frecuencia por instrumento](#bandas-de-frecuencia-por-instrumento), [El compromiso entre tiempo y frecuencia](#el-compromiso-entre-tiempo-y-frecuencia), [Muestreo y aliasing](#muestreo-y-aliasing), [Volumen, reverberación y logaritmos](#volumen-reverberación-y-logaritmos), [La percepción humana](#la-percepción-humana), [Las cuerdas del piano](#las-cuerdas-del-piano), [Las cuerdas de la guitarra acústica](#las-cuerdas-de-la-guitarra-acústica), [Retardo y distancia](#retardo-y-distancia)
  - [4-3. Arquitectura](#4-3-arquitectura)
    - [Composición](#composición), [Estructura del repositorio](#estructura-del-repositorio), [API del motor](#api-del-motor), [Los tres relojes](#los-tres-relojes), [Grafo de audio](#grafo-de-audio), [Guardado de ajustes](#guardado-de-la-configuración)
  - [4-4. Problemas y soluciones](#4-4-problemas-y-soluciones)
  - [4-5. Optimización](#4-5-optimización)
  - [4-6. Verificación](#4-6-verificación)
    - [Pruebas unitarias](#pruebas-unitarias), [Pruebas de regresión con canciones sintéticas](#pruebas-de-regresión-con-canciones-sintéticas), [Pruebas de modulación](#pruebas-de-modulación), [Pruebas de notación Camelot](#pruebas-de-notación-camelot), [Género y bailabilidad (1.28.0)](#género-y-bailabilidad-1280), [Pruebas de números romanos](#pruebas-de-números-romanos), [Pruebas con grabaciones reales](#pruebas-con-grabaciones-reales), [Pruebas de extremo a extremo en un navegador real](#pruebas-de-extremo-a-extremo-en-un-navegador-real), [Pruebas de interpretación de acordes](#pruebas-de-reproducción-de-acordes), [Pruebas de la guitarra acústica y del nuevo piano (1.12.0)](#pruebas-de-la-guitarra-acústica-y-del-nuevo-piano-1120), [Pruebas del comienzo sin acompañamiento (1.12.2)](#pruebas-del-comienzo-sin-acompañamiento-1122), [Pruebas del sonido del piano y de la dinámica de la guitarra acústica (1.13.0)](#pruebas-del-sonido-del-piano-y-de-la-dinámica-de-la-guitarra-acústica-1130), [Pruebas de los signos de rasgueo de la guitarra acústica (1.14.0)](#pruebas-de-los-signos-de-rasgueo-de-la-guitarra-acústica-1140), [Pruebas de rasgueos hacia arriba y rasgueo lento de la guitarra acústica (1.15.0)](#pruebas-de-rasgueos-hacia-arriba-y-rasgueo-lento-de-la-guitarra-acústica-1150), [Pruebas de los nuevos sonidos de los instrumentos (1.27.0)](#pruebas-de-los-nuevos-sonidos-de-los-instrumentos-1270), [Pruebas de los nuevos instrumentos y de la escucha de la batería (1.28.0)](#pruebas-de-los-nuevos-instrumentos-y-de-la-escucha-de-la-batería-1280), [Pruebas de los cambios de instrumento y del violín (1.28.1)](#pruebas-de-los-cambios-de-instrumento-y-del-violín-1281), [Pruebas de ampliación de tipos de canción (1.5.0)](#pruebas-de-ampliación-de-tipos-de-canción-150), [Pruebas de cambios de compás y de indicación de tempo (1.6.0)](#pruebas-de-cambio-de-compás-y-visualización-del-tempo-160), [Pruebas de ligaduras y posición de los cambios (1.8.4)](#pruebas-de-ligado-y-posición-de-los-cambios-184)
  - [4-7. Puntos fuertes](#4-7-puntos-fuertes)
  - [4-8. Limitaciones y trabajo futuro](#4-8-limitaciones-y-próximos-pasos)
  - [4-9. Referencias](#4-9-referencias)
- **[Historial de las versiones anteriores](#historial-de-las-versiones-anteriores)**
  - [Chordity 1.x](#chordity-1x)
    - [1.28.0](#1280-2026-12-28), [1.27.1](#1271-2026-12-23), [1.27.0](#1270-2026-12-23), [1.26.7](#1267-2026-11-03), [1.26.6](#1266-2026-11-03), [1.26.5](#1265-2026-11-03), [1.26.4](#1264-2026-11-03), [1.26.3](#1263-2026-11-03), [1.26.2](#1262-2026-11-03), [1.26.1](#1261-2026-11-03), [1.26.0](#1260-2026-11-03), [1.25.0](#1250-2026-11-02), [1.24.0](#1240-2026-11-02), [1.23.3](#1233-2026-11-01), [1.23.2](#1232-2026-11-01), [1.23.1](#1231-2026-11-01), [1.23.0](#1230-2026-11-01), [1.22.0](#1220-2026-11-01), [1.21.0](#1210-2026-10-31), [1.20.0](#1200-2026-10-31), [1.19.0](#1190-2026-10-31), [1.18.0](#1180-2026-10-31), [1.17.0](#1170-2026-10-30), [1.16.1](#1161-2026-10-30), [1.16.0](#1160-2026-10-30), [1.15.1](#1151-2026-10-29), [1.15.0](#1150-2026-10-29), [1.14.0](#1140-2026-10-29), [1.13.0](#1130-2026-10-26), [1.12.2](#1122-2026-10-26), [1.12.1](#1121-2026-10-26), [1.12.0](#1120-2026-10-25), [1.11.11](#11111-2026-10-25), [1.11.10](#11110-2026-10-21), [1.11.9](#1119-2026-10-18), [1.11.8](#1118-2026-10-18), [1.11.7](#1117-2026-10-15), [1.11.6](#1116-2026-10-14), [1.11.5](#1115-2026-10-14), [1.11.4](#1114-2026-10-14), [1.11.3](#1113-2026-10-14), [1.11.2](#1112-2026-10-13), [1.11.1](#1111-2026-10-13), [1.11.0](#1110-2026-10-13), [1.10.5](#1105-2026-10-11), [1.10.4](#1104-2026-10-11), [1.10.3](#1103-2026-10-11), [1.10.2](#1102-2026-10-11), [1.10.1](#1101-2026-10-11), [1.10.0](#1100-2026-10-11), [1.9.4](#194-2026-10-10), [1.9.3](#193-2026-10-10), [1.9.2](#192-2026-10-10), [1.9.1](#191-2026-09-30), [1.9.0](#190-2026-09-30), [1.8.4](#184-2026-09-30), [1.8.3](#183-2026-09-30), [1.8.2](#182-2026-09-30), [1.8.1](#181-2026-09-30), [1.8.0](#180-2026-09-30), [1.7.0](#170-2026-09-30), [1.6.0](#160-2026-09-30), [1.5.0](#150-2026-09-30), [1.4.2](#142-2026-09-27), [1.4.1](#141-2026-09-27), [1.4.0](#140-2026-09-26), [1.3.1](#131-2026-09-26), [1.3.0](#130-2026-09-26), [1.2.0](#120-2026-09-26), [1.1.1](#111-2026-09-26), [1.1.0](#110-2026-09-26), [1.0.0](#100-2026-09-26)
  - [Versiones de desarrollo 0.x (acordes por compás)](#versiones-de-desarrollo-0x-마디-코드)
    - [0.4.1](#041-2026-09-26), [0.4.0](#040-2026-09-25), [0.3.1](#031-2026-09-25), [0.3.0](#030-2026-09-25), [0.2.1](#021-2026-09-25), [0.2.0](#020-2026-09-25), [0.1.0](#010-2026-09-25)


---

## Parte 4. En profundidad

### 4-1. Algoritmos y fórmulas

**Símbolos**

| Símbolo | Significado |
|---|---|
| $F = 22050/256 \approx 86.13$ | Tasa de fotogramas rítmicos (fotogramas/segundo) |
| $X(t,k)$ | Valor de la STFT en el fotograma $t$ y la casilla de frecuencia $k$ |
| $\tau$ | Periodo del pulso (en fotogramas) |
| $b_i$ | Instante del $i$-ésimo beat (segundos) |
| $m$ | Número de nota MIDI (real); se distingue del número de pulsos por compás por el contexto |

#### (1) Remuestreo con retardo 0

Si se simplifica la razón entre las frecuencias de muestreo de salida y entrada por su máximo común divisor y se escribe $L/D = f_\text{out}/f_\text{in}$ , la posición de entrada de la $n$-ésima muestra de salida es $nD/L = i_n + \phi_n$ ( $i_n$ parte entera, $\phi_n$ parte fraccionaria).

```math
y[n] = \sum_{j=0}^{2W-1} x[\,i_n - W + 1 + j\,]\; h(\phi_n + W - 1 - j)
```

```math
h(u) = 2f_c\,\mathrm{sinc}(2f_c u)\,w\!\left(\frac{u}{W+1}\right),\qquad
w(r) = 0.42 + 0.5\cos\,\pi r + 0.08\cos\, 2\pi r
```

```math
f_c = 0.46\,\min\!\left(1, \frac{f_\text{out}}{f_\text{in}}\right),\qquad W = \left\lceil \frac{10}{2f_c} \right\rceil
```

Como $h$ es una función par (simétrica), la fase es 0, es decir, el retardo es 0. La fase $\phi_n$ se precalcula en una tabla de hasta 4,096 pasos, y la posición de entrada se actualiza con un acumulador entero ( $D = qL + r$ ), de modo que no se acumulan errores de coma flotante.

#### (2) FFT real

Una señal real de $N$ puntos se calcula con una sola FFT compleja de $N/2$ puntos. Si $z[m] = x[2m] + i\,x[2m+1]$ y $Z = \mathrm{FFT}_{N/2}(z)$ , entonces

```math
X[k] = \underbrace{\tfrac12\left(Z[k] + \overline{Z[N/2-k]}\right)}_{F_e[k]}
     + e^{-2\pi i k/N}\,\underbrace{\tfrac{-i}{2}\left(Z[k] - \overline{Z[N/2-k]}\right)}_{F_o[k]},\qquad 0 \le k \le N/2
```

Los índices de $Z$ se consideran periódicos de periodo $N/2$ ( $Z[N/2] = Z[0]$ ).

#### (3) Flujo espectral por bandas y envolvente de ataques

```math
Y(t,k) = \ln\!\left(1 + \lambda \cdot \tfrac{4}{N}\,|X(t,k)|\right),\qquad \lambda = 1000
```

```math
\Delta(t,k) = \max\!\Big(0,\; Y(t,k) - \max_{|\nu|\le 1} Y(t-2,\,k+\nu)\Big)
```

```math
f_b(t-1) = \frac{1}{|B_b|}\sum_{k \in B_b} \Delta(t,k),\qquad b \in \{\text{low}, \text{mid}, \text{high}\}
```

Se registra en $t-1$ , el punto medio entre los dos fotogramas comparados ( $t$ , $t-2$ ). La envolvente de ataques para el seguimiento de beats es la siguiente.

```math
O(t) = \frac{f_\text{low}(t)}{\sigma_\text{low}} + \frac{f_\text{mid}(t)}{\sigma_\text{mid}} + \frac12\,\frac{f_\text{high}(t)}{\sigma_\text{high}}
```

#### (4) Estimación del tempo

Se normaliza con el volumen de una ventana de ±3 segundos y se resta la media.

```math
E(t) = \frac{O(t)}{\sqrt{\frac{1}{|W_t|}\sum_{s \in W_t} O(s)^2} + \epsilon} - \bar E,\qquad W_t = [\,t - 3F,\ t + 3F\,]
```

La autocorrelación se divide por la longitud de solapamiento, se normaliza por $r(0)$ y se suaviza con $[\tfrac14, \tfrac12, \tfrac14]$ para obtener $\tilde r$ .

```math
r(\ell) = \frac{1}{n-\ell}\sum_{t=0}^{n-\ell-1} E(t)\,E(t+\ell)
```

Para cada candidato de BPM $v$ se miran a la vez los retardos de 1 a 4 veces el periodo del pulso $\tau_v = 60F/v$ .

```math
J(v) = \pi(v)\cdot\max\!\Big(0,\ \sum_{k=1}^{4} c_k \max_{|\delta| \le \delta_k} \tilde r(k\tau_v + \delta)\Big),\qquad c = \left(1, \tfrac12, 0.33, \tfrac14\right)
```

```math
\pi(v) = \exp\!\left(-\frac12 \log_2^2\, \frac{v}{110}\right),\qquad
\delta_1 = 0.5,\quad \delta_{k\ge 2} = 0.5 + 0.004\,k\tau_v
```

Se recorre $v \in [40, 240]$ en pasos de 0.25 y se obtiene un BPM con decimales mediante interpolación parabólica de tres puntos en el máximo.

#### (5) Seguimiento de beats por DP (Ellis, 2007)

La puntuación local, obtenida suavizando los ataques con una gaussiana de ancho $\sigma = \tau/32$ , y la puntuación acumulada son las siguientes.

```math
\ell(t) = \frac{1}{\sigma_O}\sum_{i} O(t+i)\,e^{-\frac12\left(\frac{32 i}{\tau}\right)^2}
```

```math
C(t) = \ell(t) + \max_{\tau(t)/2 \,\le\, d \,\le\, 2\tau(t)}\Big[\,C(t-d) - \alpha \ln^2\,\frac{d}{\tau(t)}\,\Big],\qquad \alpha = \mathrm{clip}\!\left(2000\,T^2,\ 100,\ 1600\right)
```

$T = \tau/F$ es el periodo del pulso (en segundos). Como $\alpha\ln^2(d/\tau) \approx 2000\,(\Delta t)^2$ ( $\Delta t$ son los segundos de desviación del intervalo), la penalización se basa en el **tiempo absoluto**, independientemente del tempo. El valor fijo de 100 del método original se basa en porcentajes, así que en canciones lentas el mismo porcentaje equivalía a muchos más ms y el pulso se dejaba arrastrar por las síncopas.

El periodo local del pulso $\tau(t)$ se obtiene de la autocorrelación $r_w$ en ventanas de 8 segundos (cada 1 segundo); con la mediana de 7 ventanas se filtran oscilaciones momentáneas como los fills y después se interpola linealmente para cada fotograma.

```math
\tau_w = \arg\max_{\ell \in [0.85\tau,\ 1.15\tau]} \Big( r_w(\ell) + \tfrac12\, r_w(2\ell) \Big),\qquad
\tau(t) = \mathrm{clip}\!\Big(\mathrm{interp}_t\big(\mathrm{median}_{7}\,\tau_w\big),\ 0.85\tau,\ 1.15\tau\Big)
```

El punto de partida del retroceso es el último de los máximos locales de $C$ que supera la mitad de su mediana. Al principio y al final del camino se recortan los beats cuya puntuación local suavizada no llega a la mitad del RMS global.

**Retícula de la introducción (1.10.4).** En introducciones con pocos instrumentos, los acentos anticipados al final del compás (bajo y platillo en la corchea posterior al cuarto pulso) son mucho más fuertes que los ataques entre pulsos, y la programación dinámica puede tomarlos como pulsos y derivar hacia un pulso unos pocos % más lento que el del cuerpo de la canción, de modo que las líneas divisorias queden desplazadas aproximadamente medio pulso. Por eso, dentro de los primeros 48 pulsos de la canción, si la retícula que se obtiene prolongando hacia atrás, con periodo constante, los 8 pulsos siguientes a un pulso dado se separa más de un cuarto de pulso de los pulsos actuales, se comparan ambas retículas. El criterio es cuánto encajan los ataques desde el primer sonido hasta ese pulso con las posiciones de corchea (tanto en el pulso como a contratiempo), y solo si la retícula prolongada hacia atrás es mejor por más de 0.15 (media ponderada por ataques, gaussiana de 30 ms de ancho) se sustituyen los pulsos de la introducción por esa retícula. En ese caso, las líneas divisorias también se prolongan hacia atrás con la fase del cuerpo de la canción. Si la introducción tiene de verdad otro tempo o un tempo libre, los pulsos originales encajan mejor con los ataques y se dejan como están. La introducción de 「マリーゴールド」 (desde el primer sonido a 0.55 s hasta la entrada de la banda a 7.34 s) se detectaba con un intervalo de 0.596 s, como una anacrusa de 3 pulsos + líneas divisorias en 2.55 y 4.94 s, y pasó a tres compases completos con intervalo de 0.566 s (0.55, 2.82 y 5.08 s). Estas líneas divisorias coinciden con un margen de 5 ms con los puntos en que se repite el riff de la introducción cada 2.26 s (4 pulsos). De las 1000 canciones de GTZAN, esta regla solo actuó en una canción de reggae, y la puntuación no cambió.

**Desfase local en la introducción (1.11.7).** Incluso en canciones hechas con tempo fijo, si empiezan sin batería, con piano por ejemplo, las notas anticipadas una semicorchea en la introducción pueden ser más fuertes que los ataques entre pulsos, y la programación dinámica puede tomarlas como pulsos. En ese caso el número total de pulsos de la introducción es correcto, así que no se cumple la condición anterior de "separarse más de un cuarto de pulso", pero los pulsos quedan adelantados aproximadamente 1/4 de pulso durante casi toda la introducción, los intervalos son irregulares y los tramos de acordes también se desfasan. Por eso, si a partir de un pulso los 8 pulsos siguientes tienen un tempo uniforme (intervalos dentro de ±3 % del periodo) y, al prolongar esa retícula hacia atrás con periodo constante, alguno de los pulsos actuales se aleja más de 0.15 pulsos, se comparan ambas retículas según cuánto encajan los ataques de la introducción con las posiciones de semicorchea. Solo se sustituyen los pulsos de la introducción por esa retícula cuando la retícula prolongada encaja mejor y hay indicios de que la canción se hizo con tempo fijo (30 o más picos de ataque en la introducción, ajuste a semicorcheas de la retícula prolongada de 0.85 o más).

#### (6) Refinamiento de beats

Se interpola parabólicamente en el máximo de ataque $j$ dentro de $\pm 2$ fotogramas.

```math
\hat t = j + \frac12\cdot\frac{O(j-1) - O(j+1)}{O(j-1) - 2O(j) + O(j+1)},\qquad b = \frac{\hat t}{F} + t_\text{cal},\quad t_\text{cal} = 6.5\ \text{ms}
```

Para los beats cuya intensidad es menor que 0.35 veces la mediana, la posición se fija mediante una regresión lineal de los 4 vecinos a cada lado con pesos $1/(1+|j-i|)$ . Si el tramo con sonido es $[t_s, t_e]$ y el intervalo entre pulsos es $p$ , los beats se recortan a $[\,t_s - p/4,\ t_e + p/4\,]$ y se añaden beats con el mismo intervalo por delante mientras $b_0 - p \ge \max(0, t_s - p/4)$ y por detrás mientras $b_\text{last} + p \le t_e - p/2$ .

#### (7) Verificación de la fase del pulso

La curva de cambio armónico $\nu$ se construye con el croma $\hat c$ comprimido con raíz cuadrada y normalizado en L2.

```math
\nu(t) = \left(1 - \cos\!\Big(\sum_{d=0}^{3}\hat c_{t+d},\ \sum_{d=1}^{4}\hat c_{t-d}\Big)\right)\cdot \min\!\left(1, \sqrt{\frac{\min(e_t, e_{t-1})}{e_{70\%}}}\right)
```

La curva de acento del pulso es la suma ponderada de cuatro curvas normalizadas por su media $\mu$ en los tramos con sonido.

```math
S(t) = 1.0\,\frac{f_\text{low}}{\mu_\text{low}} + 0.7\,\frac{f_\text{mid}}{\mu_\text{mid}} + 0.2\,\frac{f_\text{high}}{\mu_\text{high}} + 0.8\,\frac{\nu}{\mu_\nu}
```

```math
\text{on} = \frac1N\sum_i \max_{|\delta|\le 2} S(b_i + \delta),\qquad
\text{off} = \frac1N\sum_i \max_{|\delta|\le 2} S\!\left(\tfrac{b_i + b_{i+1}}{2} + \delta\right)
```

Si $\text{off} > 1.1\cdot\text{on}$ , todos los beats se desplazan medio pulso (cuando hay 8 beats o más).

#### (8) Verificación del nivel de pulso

Se definen la curva de bombo $K$ y la curva de caja $S_n$ . $S_n$ es la media geométrica de los medios y los agudos, así que solo crece **cuando ambas bandas suben a la vez**.

```math
K(t) = \frac{f_\text{low}(t)}{\sigma_\text{low}},\qquad
S_n(t) = \sqrt{\frac{f_\text{mid}(t)}{\sigma_\text{mid}}\cdot\frac{f_\text{high}(t)}{\sigma_\text{high}}}
```

Para cada beat se calcula $p_i = K + S_n + \tfrac12 S$ (máximo en ±2 fotogramas) y se mira la razón entre las medias de los beats pares e impares.

```math
r_2 = \frac{\max(\bar p_\text{even}, \bar p_\text{odd})}{\min(\bar p_\text{even}, \bar p_\text{odd})}
```

| Corrección | Condición | Acción |
|---|---|---|
| A la mitad | ( $r_2 \ge 2.4$ y $s_{S_n} > -0.1$ , o sesgo del mismo lado) y $\kappa \ge 2$, BPM ≥ 110, BPM/2 ≥ 55 | Se rastrea de nuevo desde el principio con periodo de pulso $2\tau$ |
| Al doble | BPM ≤ 100, 2·BPM ≤ 210, $\sigma \ge 1.3$, $\kappa \ge 2$ | Se añaden puntos medios y se ajustan a los ataques |
| Al doble (tipo contratiempo) | BPM ≤ 100, 2·BPM ≤ 200, $c_2 \ge 0.8$, $\sigma \le 0.8$, $\kappa \le 0.95$, $\lvert d_{S_n}\rvert \le 0.25$ | Igual |
| Al doble (tipo half-time) | BPM ≤ 100, 2·BPM ≤ 210, $c_2 \ge 0.85$, $\sigma \ge 0.9$, $1 \le \kappa \le 10$ | Igual |

```math
\sigma = \frac{\sum S_n(\text{mid})}{\sum S_n(\text{beat})},\qquad
\kappa = \frac{\sum K(\text{beat})}{\sum K(\text{mid})},\qquad
d_{S_n} = \frac{S_{n,\text{even}} - S_{n,\text{odd}}}{S_{n,\text{even}} + S_{n,\text{odd}}}
```

mid es el punto medio entre beats, y $c_2$ es la puntuación del candidato de tempo que es el doble (±8 %) del tempo actual dividida por la puntuación del primero. El tipo contratiempo es el caso en que el pulso lento se asienta en la caja, de modo que sobre el pulso la caja cae uniformemente en cada pulso ( $d_{S_n} \approx 0$ ) y entre pulsos cae el bombo; el tipo half-time es el caso en que sobre el pulso cae el bombo y entre pulsos también cae la caja. El $\kappa \le 10$ del tipo half-time sirve para excluir canciones de piano sin batería, en las que casi no hay golpes graves entre pulsos. En la corrección a la mitad, $\kappa \ge 2$ comprueba si el espacio entre beats es una posición de semicorchea (donde los golpes graves son raros), y $s_{S_n} > -0.1$ comprueba que no se trata de un backbeat (1.10.0).

El **sesgo del mismo lado** es el sesgo medido tomando como + el lado de los beats pares o impares donde el bombo es más fuerte.

```math
s_X = \mathrm{sgn}(K_\text{even} - K_\text{odd})\cdot\frac{X_\text{even} - X_\text{odd}}{X_\text{even} + X_\text{odd}},\qquad
\text{same side} \iff s_K \ge 0.15\ \land\ s_{S_n} \ge 0.15\ \land\ s_\nu > 0\ \land\ r_2 \ge 1.3
```

Con el pulso correcto, el backbeat hace que la caja caiga en el lado opuesto al bombo, así que $s_{S_n} < 0$ (−0.28 a −0.61 en canciones sintéticas); si se tomó el doble, ambos caen en el lado del pulso real, así que $s_{S_n} > 0$ .

La corrección al doble es mucho más estricta porque el riesgo es asimétrico. Reducir a la mitad por error solo hace que los clics sean más espaciados, pero duplicar por error convierte todos los clics añadidos en contratiempos.

#### (9) Determinación de la subdivisión del pulso

Con el perfil $P(\varphi)$ , que promedia el máximo de ataque en cada fase al dividir el tramo del beat en 24 partes iguales,

```math
\text{triple} \iff \min\!\big(P(\tfrac13), P(\tfrac23)\big) > 1.15\,P(\tfrac12)\ \ \land\ \ \tfrac12\big(P(\tfrac13) + P(\tfrac23)\big) > 1.1\,\mathrm{median}(P)
```

**Comprobación del nivel de pulso 4:3 (1.11.5).** En canciones lentas en 4/4 con semicorcheas densas, parece que los ataques se repiten cada tres semicorcheas (corchea con puntillo), y por la distribución de preferencia de tempo (centrada en 110 BPM) puede elegirse 4/3 del tempo real (por ejemplo, 92 BPM para 69 BPM) y escribirse como 12/8 con cada pulso dividido en tres. Si la determinación de la subdivisión da división ternaria, se vuelven a rastrear los beats con el tempo $b'$ que tiene la mayor puntuación de peine $C$ antes de multiplicar por la distribución de preferencia, cerca (±4 %) de 3/4 del tempo $b$ de los beats actuales, y solo se cambia si se cumplen todas las condiciones siguientes.

```math
\frac{C(b')}{C(b)} \ge 0.93,\qquad
\frac{C(b')\,\pi(b')}{C(b)\,\pi(b)} \ge 0.85,\qquad
\frac{P'(\tfrac12)}{\tfrac12\big(P'(\tfrac13) + P'(\tfrac23)\big)} \ge 1.4,\qquad
G = \rho(8) + \rho(16) - \rho(12) - \rho(24) \ge 0,\qquad
\pi(x) = e^{-\frac12\log_2^2(x/110)}
```

La primera condición significa que, sin la distribución de preferencia, el tempo lento explica la periodicidad de los ataques casi igual o mejor que el tempo actual; la segunda, que incluso en la estimación inicial de tempo multiplicada por la distribución de preferencia ambos candidatos casi empatan. $P'$ es el perfil de subdivisión medido con los nuevos beats, y el nuevo pulso debe dividirse claramente en dos corcheas, no en tresillo. $\rho(L)$ es la autocorrelación con retardo $L$ de la serie de cambios armónicos construida con la distancia entre los cromas de agudos y bajos de 4 casillas antes y después, sobre la retícula (semicorcheas) que divide en tres el pulso actual; por tanto $G$ es positivo si la armonía cambia cada 8 o 16 casillas (medio compás o un compás de 4/4) y negativo si cambia cada 6 o 12 casillas (medio compás o un compás de 12/8), porque entonces se repite con retardos 12 y 24. El nuevo tempo debe estar entre 50 y 140 BPM. Si los beats rastreados de nuevo siguen solo al bombo y se pegan al contratiempo (la caja en el punto medio entre pulsos es más fuerte que sobre el pulso y el bombo es más fuerte sobre el pulso: $S_n(\text{beat})/S_n(\text{mid}) < 0.9$ y $K(\text{beat})/K(\text{mid}) > 1$), se desplazan medio pulso. Al principio solo existía la primera condición, pero empeoraron 8 canciones con acompañamiento de guitarra y canciones muy rápidas, así que se fueron añadiendo la tercera y la segunda condición para acotarla; la cuarta es un margen de seguridad que no reduce las canciones que cambian (verificación de 1.11.5 en 4-6).

**Comprobación del nivel de pulso 3:2 (1.11.6).** A la inversa, en canciones con corcheas que fluyen de manera uniforme (acompañamiento de guitarra sola, rock de 8 tiempos, etc.), parece que los acentos se repiten cada tres corcheas (negra con puntillo), y pueden tomarse a 2/3 del tempo real y escribirse como 12/8 o 6/8. En las canciones que no se cambiaron con la comprobación 4:3, se vuelve a rastrear con el tempo $b''$ que tiene la mayor $C$ cerca (±4 %) de 3/2 del tempo actual $b$ , y solo se cambia si se cumplen todas las condiciones siguientes.

```math
\frac{C(b'')}{C(b)} \ge 0.93,\qquad
\frac{P''(\tfrac12)}{\tfrac12\big(P''(\tfrac13) + P''(\tfrac23)\big)} \ge 1.4,\qquad
G \ge 0.05,\qquad
\frac{\bar S(\text{beat})}{\bar S(\text{mid})} \ge 1.05,\qquad
90 \le b'' \le 240
```

$G$ es el mismo indicador que en la comprobación 4:3 (aquí las casillas que dividen en tres el pulso actual son corcheas, así que es positivo si la armonía cambia cada 8 o 16 casillas, es decir, cada uno o dos compases de 4/4). La cuarta condición exige que el acento $S$ en las posiciones de los beats rastreados de nuevo sea más de un 5 % más fuerte que en el punto medio entre beats, lo que filtra los casos en que el tempo es correcto pero los beats se han pegado al contratiempo. La regla de desplazamiento de medio pulso es la misma que en la comprobación 4:3. Los casos en que el nuevo tempo es más lento que 90 BPM (tempo actual menor de 60 BPM) no se consideran, porque en su mayoría son baladas lentas reales en tresillos. Al principio se empezó con la condición de rango y la de $G$, pero había 22 canciones que empeoraban frente a 26 que mejoraban, así que se fueron añadiendo las condiciones de razón de puntuaciones, razón de acentos y división en corcheas hasta que no empeoró ninguna; además, apareció una canción en la que empeoró el mayor/menor en la puntuación de acordes, y el límite inferior de tempo se subió a 90 BPM (verificación de 1.11.6 en 4-6).

#### (10) Picos espectrales, afinación y croma

Con las magnitudes logarítmicas $L_-, L_0, L_+ = \ln|X(k-1)|, \ln|X(k)|, \ln|X(k+1)|$ ,

```math
\delta = \frac12\cdot\frac{L_- - L_+}{L_- - 2L_0 + L_+},\qquad
\hat f = (k + \delta)\frac{f_s}{N},\qquad
\hat A = \frac{4}{N}\exp\!\left(L_0 - \tfrac14(L_- - L_+)\,\delta\right),\qquad
m = 69 + 12\log_2\,\frac{\hat f}{440}
```

La desviación de la nota de referencia (en semitonos) es la media circular de las partes fraccionarias $d_j = m_j - \mathrm{round}(m_j)$ (picos MIDI 40–90 de la STFT de bajos, pesos $\sqrt{A_j}$ ).

```math
\theta = \frac{1}{2\pi}\mathrm{atan2}\!\Big(\sum_j \sqrt{A_j}\sin\, 2\pi d_j,\ \sum_j \sqrt{A_j}\cos\, 2\pi d_j\Big),\qquad
A4 = 440 \cdot 2^{\theta/12}\ \text{Hz}
```

El croma se acumula con la altura corregida $\tilde m = m - \theta$ . $w(\cdot)$ es la ventana de registro de agudos y de bajos, respectivamente.

```math
C(t, q) = \sum_{j:\ \mathrm{round}(\tilde m_j) \bmod 12 = q} A_j\, w(\tilde m_j)\, \cos^2\!\big(\pi(\tilde m_j - \mathrm{round}(\tilde m_j))\big)
```

#### (11) Agregación sincronizada con el pulso, suelo del bajo y tonalidad

Los fotogramas del tramo del pulso $[t_0, t_1)$ se promedian con peso en el centro.

```math
\bar C(q) = \frac{\sum_j \omega_j\,C(j, q)}{\sum_j \omega_j},\qquad \omega_j = 0.1 + \sin(\pi u_j),\quad u_j = \frac{j h - t_0}{t_1 - t_0}
```

La eliminación de los componentes permanentes del croma del bajo y la estimación de la tonalidad son las siguientes. $\vec{K}_\text{mode}$ son los perfiles mayor y menor de Krumhansl–Kessler, y $\mathrm{rot}_t$ es la rotación a la tónica $t$ .

```math
B'_s(q) = \max\!\Big(0,\ B_s(q) - \tfrac12\mathrm{median}_i B_i(q)\Big)
```

```math
(\hat t, \widehat{\text{mode}}) = \arg\max_{t,\ \text{mode}}\ \mathrm{corr}\!\big(\vec{h},\ \mathrm{rot}_t(\vec{K}_\text{mode})\big),\qquad
h_q = \sum_i \sqrt{\frac{T_i(q)}{\sum_{q'} T_i(q')}} + \frac12\sqrt{\frac{B_i(q)}{\sum_{q'} B_i(q')}}
```

#### (12) Plantillas de acordes y puntuación de emisión

Con desplazamientos de armónicos $d = (0, 12, 19, 24, 28, 31)$ semitonos y pesos $0.6^{h-1}$ , se suman las notas del acorde y una fuga del bajo ( $\rho = 0.25$ ).

```math
\tilde T(q) = \sum_{p \in \text{chord}}\ \sum_{h=1}^{6} 0.6^{h-1}\,[\,q \equiv p + d_h\,] \;+\; \rho\sum_{h=1}^{6} 0.6^{h-1}\,[\,q \equiv p_\text{bass} + d_h\,]\pmod{12}
```

```math
T = \frac{(\tilde T/\max\tilde T)^{\gamma}}{\left\|(\tilde T/\max\tilde T)^{\gamma}\right\|_2},\qquad \gamma = 0.45
```

La observación $o_s$ también se construye a partir del croma de agudos de la misma manera (normalización por el máximo, potencia $\gamma$ , normalización L2). La puntuación de emisión del acorde $c$ es la siguiente.

```math
e_s(c) = \beta\,\langle o_s, T_c\rangle + \pi_q + \pi_\text{inv} + \kappa\,[\,c \subset \text{key}\,]
+ \eta\,g_s\Big(\ln\big(0.06 + \hat b_s(p_\text{bass})\big) - \ln\big(0.06 + \tfrac{1}{12}\big)\Big)
```

$\beta = 30$, $\kappa = 0.6$, $\eta = 1.5$ ; $\hat b_s$ es el croma del bajo con suma 1, y $g_s = \min\!\big(1, E^\text{bass}_s / (0.5\,E^\text{bass}_{60\%})\big)$ es un coeficiente que reduce el término del bajo cuando el bajo es débil. La puntuación de ausencia de acorde (N) es mayor cuanto más plano es el croma y cuanto más bajo es el sonido.

```math
e_s(\mathrm{N}) = \beta\left(\frac{1}{\sqrt{12}}\sum_q o_s(q) - 0.12\right) + Q_s,\qquad
Q_s = \begin{cases} 12 & r_s < 0.02 \\ 6\,(0.08 - r_s)/0.06 & r_s < 0.08 \\ 0 & \text{otherwise}\end{cases}
```

$r_s$ es la energía de agudos de la ranura dividida por el percentil 60 global. La puntuación a priori $\pi_q$ y la puntuación a priori de inversión $\pi_\text{inv}$ son las siguientes.

| Cualidad | maj | min | 7 | maj7 | m7 | sus4 | sus2 | dim | aug | m7♭5 | dim7 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $\pi_q$ | 0 | 0 | −0.4 | −0.6 | −0.4 | −1.2 | −1.4 | −1.3 | −1.8 | −1.2 | −1.6 |

| Bajo | Fundamental | Tercera | Quinta | Séptima |
|---|---|---|---|---|
| $\pi_\text{inv}$ | 0 | −0.7 | −1.0 | −1.0 |

Las inversiones solo se contemplan en maj, min, 7, maj7 y m7. El número de estados por vocabulario es 73 en el básico, 241 en el estándar y 289 en el ampliado (incluido N).

**Atenuar la melodía vocal (1.11.0).** La principal causa de errores en los acordes es que la melodía vocal se mezcla en la banda armónica y se lee como un acorde vecino con muchas notas comunes (C ↔ Am, G7 ↔ Gm7, etc.). En las grabaciones de música popular la voz suele estar en el centro y el acompañamiento repartido a izquierda y derecha, así que en la señal lateral $S = (L - R)/2$ , obtenida restando el canal derecho del izquierdo, la voz casi desaparece y queda el acompañamiento. Por eso se construye un croma de agudos adicional con la señal lateral y se suma al croma de agudos de la decisión final de acordes ($C_\text{treble} = C_M + C_S$). Como el bajo también está en el centro y en la señal lateral faltan los armónicos de la nota del bajo, se recuperan con la mitad de peso los componentes agudos de las notas fuertes del croma del bajo del tramo. Este croma mezclado solo se usa para elegir la fundamental y la rama mayor/menor; si la fundamental y la rama elegidas coinciden con el acorde leído con el croma sin mezclar, para los nombres de séptima e inversión se usa el croma sin mezclar. No se mezcla en la estimación del pulso, el primer tiempo, el compás ni la tonalidad. En archivos mono o con dos canales casi iguales (energía lateral/central por debajo de −30 dB) no se genera la señal lateral, así que el resultado no cambia. En archivos estéreo aumenta el tiempo de análisis.

**Alineación de repeticiones (1.11.0).** En las canciones populares se repite la misma progresión de acordes, como en la primera y segunda estrofa y el estribillo, y en cada repetición solo cambian la melodía y los fills. Para cada pulso se mide la similitud dentro de la canción con los vectores unitarios de croma de agudos y bajos, y cuando la diagonal promediada en ventanas de 8 pulsos (la misma posición a 16 pulsos o más de distancia) supera el 3 % superior de la canción, el lugar que mejor coincide se toma como "pareja de repetición" de ese pulso (solo parejas con la misma posición del pulso dentro del compás, hasta 6 por pulso). En canciones cuyo último estribillo sube un semitono o un tono, también se compara transportando según la diferencia de tonalidad. Antes del Viterbi final de acordes, la puntuación de acordes de cada pulso se promedia ponderadamente con las de sus parejas (el propio 1, cada pareja 0.7 × similitud), pero de las parejas solo se toma prestada la puntuación máxima por fundamental, y la cualidad (mayor, menor, 7, sus…) se decide con el propio sonido de ese pulso. Así, otras repeticiones corrigen los pulsos que se inclinaron hacia un acorde vecino por culpa de una melodía puntual, sin arrastrar la cualidad de acordes que se tocaron de forma diferente. Como la tabla de similitudes tiene un tamaño del cuadrado del número de pulsos, no se usa con entradas muy largas de más de 3,000 ranuras.

**Nombre del semidisminuido (1.11.1).** El vocabulario estándar no incluye m7♭5 (si se incluye, cambian los m7 y dim de otras canciones y el conjunto empeora), así que los acordes semidisminuidos (ii°7 en menor, vii°7 en mayor) se escribían como dim. Una vez decididos los acordes y la tonalidad, en cada tramo escrito como dim, si la séptima menor (fundamental + 10 semitonos) del croma de agudos sin mezclar es al menos 0.5 veces la media de las notas de la tríada, solo se cambia el nombre a m7♭5. La fundamental, la rama mayor/menor, los límites y la tonalidad no cambian. Tomando como referencia los acordes tocados en GuitarSet, las muestras con la cualidad correcta pasaron del 59.37 % al 60.28 % (+97 / −3; en los géneros de música popular, +69 / −0), y la mayoría de las muestras cambiadas eran m7♭5 que el intérprete tocó realmente.

#### (13) Viterbi de acordes: O(T·K)

Como la puntuación de transición es "mantener 0, cambiar $-\lambda_s$ (independiente del acorde de llegada)", basta con el máximo de cada paso para obtener la mejor transición hacia todos los estados de llegada.

```math
V_s(c) = e_s(c) + \max\!\Big(V_{s-1}(c),\ \max_{c'} V_{s-1}(c') - \lambda_s\Big)
```

| Posición de la ranura | Primer tiempo del compás | Pulso central de un compás par | Otros pulsos | Entre pulsos (resolución de subpulso) | Acordes preliminares (todos los pulsos) |
|---|---|---|---|---|---|
| $\lambda_s$ | 1.5 | 3.0 | 4.0 | 6.0 | 3.0 |

**Resolución de ⅓ pulso (1.12.0).** En las canciones en tresillo, cuyo pulso se divide en tres (las que se escriben en 12/8·6/8 porque su perfil de subdivisión es de tresillo), si se elige "Por ½ pulso" (que en estas canciones pasa a ser "Por ⅓ pulso"), el pulso se resuelve en tres ranuras de ⅓ de pulso, no de ½. Esto se debe a que, si se corta por la mitad el pulso de negra con puntillo de un compás compuesto, no coincide con los límites de las corcheas. Como la puntuación de emisión se calcula normalizando el croma independientemente de la longitud de la ranura, al haber más ranuras los cambios por pulso resultan relativamente más baratos. Por eso, en ⅓ pulso se multiplican por 1.75 los cuatro $\lambda_s$ de las ranuras de acordes finales de la tabla anterior (primer tiempo del compás 2.625, pulso central 5.25, otros pulsos 7.0, entre pulsos 10.5; el 3.0 de los acordes preliminares no cambia). Los resultados de comparar 1.5·1.75·2.0·2.5 están en 4-6. La votación entre tramos repetidos solo se hace hasta 3,000 ranuras, así que en ⅓ pulso se omite en canciones de más de unos 1,000 pulsos (1,500 pulsos en ½ pulso). **Subpulso más fino (1.20.0).** "Por ¼ pulso" ("Por ⅙ pulso" en canciones en tresillo) divide las ranuras el doble de fino que el subpulso, da a los acordes leídos antes por subpulso en la misma canción una bonificación de emisión de 1.5 (`RESF_KEEP`) y multiplica todas las penalizaciones de cambio por 0.5 (`RESF_LAMK`, y además por 1.75 en ⅙ pulso). Leída por separado (bonificación 0, penalización ×2), una grabación real (133 compases) conservaba solo el 81% de los acordes por ½ pulso y tenía menos acordes que ½ pulso (227 frente a 232); así conserva el 95% de los acordes por ½ pulso y tiene 297 (el mismo +28% que de 1 pulso, 181, a ½ pulso; 26 en posiciones de semicorchea). La votación entre tramos repetidos solo llega a 3,000 ranuras, así que se omite en canciones de más de unos 750 pulsos por ¼ pulso y unos 500 por ⅙ pulso, pero los acordes por subpulso leídos antes ya incluyen la votación.

**Comienzo sin acompañamiento (1.12.2).** Si al comienzo de una canción solo suenan la voz (una sola línea melódica) y efectos de sonido, sin acompañamiento, las notas cantadas y sus armónicos se leen como si fueran un acorde y aparecen acordes que no vienen al caso. Por eso se examina el tramo de pulsos consecutivos casi sin bajo (la suma del croma del bajo, una vez restado el suelo, es menor que 0.2 veces la mediana de la canción; un solo pulso que se salga no corta el tramo) que empieza al comienzo de la canción (dentro de los 2 primeros pulsos), y si tiene 8 o más pulsos no silenciosos (pulsos cuyo volumen no está más de 15 dB por debajo de la mediana de la canción) y la mediana de esos pulsos cumple todas las condiciones siguientes, el tramo se deja como N.C.

- Grado de monofonía de 0.6 o más: en cada fotograma de la STFT de picos de agudos se toma como frecuencia fundamental el pico fuerte más grave (0.2 veces o más el máximo del fotograma), y se promedia dentro del pulso, con peso por magnitud, la proporción de la magnitud de los picos que caen en sus armónicos (1~10 veces, ±0.35 semitonos). Con una sola línea de canto se acerca a 1, y baja si se mezclan acordes.
- Proporción de las tres notas más fuertes del croma de agudos de 0.7 o más: sirve para excluir las introducciones de solo batería (con pocos picos, el grado de monofonía puede salir alto, pero el croma se reparte de forma uniforme).
- Intensidad del bombo menor que 0.4: el máximo de la capa del bombo en la posición del pulso dividido por el percentil 99 de la canción. Sirve para excluir riffs y rap que suenan junto con la batería.
- Relación entre el croma de agudos de la señal lateral (L−R) y el de la señal central (relación lateral/central) menor que 0.3: solo se comprueba en estéreo, y sirve para excluir acompañamientos ampliamente repartidos a izquierda y derecha.

En las ranuras sin acompañamiento se bloquean los estados de acorde en la puntuación de emisión de la decisión final de acordes, de modo que solo queda N. Como se bloquean después de la votación entre tramos repetidos, otras repeticiones no pueden recuperar los acordes, y los pulidos posteriores no convierten N en un acorde. Los pulsos, los primeros tiempos, el compás y la tonalidad no cambian, y en este tramo la guitarra acústica tampoco toca muteos (para que efectos de sonido como gotas de agua no se tomen por el ritmo del acompañamiento). No se examinan los tramos a mitad de la canción, porque en el kit de grabaciones reales los 8 tramos a mitad de canción casi sin bajo tenían todos acordes en la respuesta correcta (4-6).

#### (14) Evidencia del primer tiempo y HMM del compás

Las seis características del pulso $i$ se estandarizan ( $Z$ ) y se suman.

```math
z_i = 1.0\,Z(h)_i + 1.0\,Z(l)_i + 0.5\,Z(g)_i + 0.6\,Z(k)_i + 0.3\,Z(e)_i + 0.4\,Z(o)_i
```

| Símbolo | Característica |
|---|---|
| $h_i$ | Cambio del croma de agudos $1 - \langle \hat t_i, \hat t_{i-1}\rangle$ |
| $l_i$ | Si ha cambiado el acorde preliminar |
| $g_i$ | Cambio del croma del bajo |
| $k_i$ | Intensidad de ataque en graves en la posición del pulso |
| $e_i$ | Aumento de volumen (dB, solo positivo) |
| $o_i$ | Si se ha entrado de nuevo en el acorde de tónica |

Los estados son la posición dentro del compás $p \in \{0, \dots, m-1\}$ . La puntuación de emisión es $1.5\,z_i$ en $p = 0$ , $0.45\,z_i$ en $p = m/2$ para compases pares ( $m \ge 4$ ) y 0 en los demás.

```math
P(p \to p+1) = 1 - 2\varepsilon,\qquad P(k \to 0) = \varepsilon\ \ (1 \le k \le m-2),\qquad P(m-1 \to m-1) = \varepsilon,\qquad \varepsilon = 3\times 10^{-4}
```

Se permiten con pequeña probabilidad acortamientos y alargamientos de compás, para que el camino no se desmorone con cambios de compás o compases truncados. La elección automática del compás se hace con el contraste $\Delta_m$ (media de $z$ de los pulsos elegidos como primer tiempo − media de $z$ de los demás). Los candidatos son 4 y 3 pulsos (4 y 2 si es compuesto), y solo se elige la otra opción cuando su contraste supera al de 4 pulsos en 0.25 o más (0.3 en compases compuestos).

**Prior par/impar de la batería (1.10.0).** Para cada pulso se estandarizan la intensidad del bombo $K$ y la de la caja $S_n$ , y se calcula una coherencia local multiplicando por $(-1)^j$ y sumando dentro de los 8 pulsos anteriores y posteriores, dividida por la suma de valores absolutos (para la caja se invierte el signo).

```math
c^X_i = (-1)^i\,\frac{\sum_{|j-i| \le 8} (-1)^j X_j}{\sum_{|j-i| \le 8} |X_j|} \in [-1, 1],\qquad
z_i \leftarrow z_i + \mathrm{sgn}(c^K_i)\,\min\big(|c^K_i|, |c^{-S_n}_i|\big)\quad \text{if } |c^K_i|, |c^{-S_n}_i| \ge 0.3,\ c^K_i\,c^{-S_n}_i > 0
```

Es un prior según el cual el primer tiempo es un pulso del lado del bombo (pulsos 1 y 3) y no del lado de la caja (pulsos 2 y 4). La distinción entre los pulsos 1 y 3 la sigue decidiendo la evidencia armónica. Como solo se usa cuando el bombo y la caja alternan claramente y en lados opuestos, vale 0 donde solo uno de ellos alterna, como en el rasgueo de una guitarra sola. Si esto se confirma en el 20 % o más de los pulsos de la canción (hay batería), en los lugares donde los graves quedan difusos por el bajo o por acentos sincopados se suma también solo con la coherencia de la caja (0.5 o más). En el pop de GTZAN, la paridad indicada por este prior coincidió en un 99.6 % con la paridad del primer tiempo correcto.

**Refuerzo de la elección de compás (1.10.0).** Los compases de 3, 5 y 7 pulsos, además de la condición de contraste, solo se eligen cuando la autocorrelación de la evidencia del primer tiempo con esa longitud de compás es mayor que con 4 pulsos, y si se confirma un backbeat de batería en el 30 % o más de la canción se eliminan los candidatos de 3, 5 y 7 pulsos (el modelo de cambio de compás a mitad de la canción no cambia). La decisión entre 4 y 2 pulsos (medio compás) se toma con el $z$ anterior a la suma del prior de batería, para que un bombo que refuerza por igual los pulsos 1 y 3 no haga que un 4/4 se lea como 2/4.

```math
\rho_z(m) + \rho_z(2m) > \rho_z(4) + \rho_z(8)
```

**Revisión de compases de longitud distinta (1.11.4).** En canciones que anticipan entre medio y un pulso el acorde del primer tiempo del compás, los cambios armónicos por pulso $h, l, g$ se reparten entre el cuarto pulso y el primero, de modo que la evidencia del primer tiempo señala el tercer pulso como si fuera el primero, las líneas divisorias se desplazan medio compás y es fácil que se cuele un compás de 2 pulsos. Si en la solución con compás fijo hay compases de longitud distinta y no hay cambio de compás a mitad de la canción, se vuelve a resolver con una evidencia en la que el cambio por pulso se sustituye por la distancia entre los cromas de agudos y bajos de ventanas de 2 pulsos antes y 2 pulsos después, $h^{(2)}_i, g^{(2)}_i$ (los cambios anticipados también se concentran en el primer tiempo).

```math
z'_i = z_i - Z(h)_i - Z(l)_i - 0.5\,Z(g)_i + Z(h^{(2)})_i + Z(g^{(2)})_i,\qquad
h^{(2)}_i = 1 - \cos\Big(\textstyle\sum_{j=i-2}^{i-1} \hat T_j,\ \sum_{j=i}^{i+1} \hat T_j\Big)
```

El resultado de la nueva resolución solo se usa cuando se cumplen las tres condiciones (canciones en 4/4 con compás elegido automáticamente y canciones en las que se eligió 4/4 a mano; el desplazamiento del primer tiempo traslada tal cual la retícula corregida). ① No hay ningún compás de longitud distinta (toda la canción tiene una sola fase de compás); ② tanto con la evidencia original $z$ como con la nueva $z'$ , al considerar toda la canción con una sola fase, la puntuación del primer tiempo de esa fase supera a la de las otras fases en más del valor de dos compases de longitud distinta ($2\,|\ln \varepsilon|$); ③ cuando una misma frase se repite 4 u 8 compases después, los casos en que la armonía de los pulsos en la misma posición elegidos por la nueva retícula es más parecida que la de los elegidos por la retícula original son más numerosos según una prueba de signos con $z \ge 3$ (como la misma frase debe tener también la misma fase de compás, esto indica que la inversión de fase de la solución original es falsa). Si se usara sin condiciones, en GTZAN habría canciones en las que el primer tiempo empeora (34), aunque menos que las que mejoran (71), así que las condiciones se acotaron para que no empeorara ninguna canción existente.

**Fase del comienzo de la canción (1.10.3).** Si se ha determinado que la canción empieza con anacrusa, pero en los dos primeros compases hay un compás corto y el número de pulsos desde el comienzo de la canción hasta el final de ese compás corto es múltiplo de la longitud del compás, se trata de un caso en que la fase del primer tiempo se tomó un pulso tarde y luego se ajustó con un compás corto (anacrusa falsa + compás falso de "3 pulsos"). En ese caso se vuelve a contar con compases completos desde el principio de la canción. Los compases irregulares en los 6 géneros populares de GTZAN se redujeron de 711 a 695, y la F del primer tiempo no cambió.

#### (15) Programación del metrónomo

Si en el reloj de audio la música empezó a reproducirse en $t_s$ desde la posición de la canción $o_s$ , el instante programado del $i$-ésimo clic con la corrección del usuario $\delta$ , la posición de reproducción actual y la posición mostrada en pantalla son las siguientes.

```math
t^\text{click}_i = t_s + (b_i + \delta - o_s),\qquad
\text{pos} = o_s + \max(0,\ t_\text{now} - t_s),\qquad
\text{pos}_\text{display} = \text{pos} - L_\text{out}
```

El programador se despierta con un periodo $T_\text{tick} = 25$ ms y programa los clics con $b_i + \delta \le \text{pos} + H$ ( $H = 2.5$ s desde la 1.27.0; hasta la 1.26.7, 0.2 s, y 1.5 s en pestañas en segundo plano). Como $H \gg T_\text{tick}$ , mientras el temporizador no se retrase de una vez más de 2 segundos, el clic ya estará programado. Las notas de los instrumentos se programan con el mismo $H$ . El sonido del clic es un búfer con la siguiente forma de onda precalculada (primer tiempo $f$ = 1,850 Hz·$A$ = 0.9, resto 1,250 Hz·0.6, más un ruido con decaimiento lineal en los primeros 2 ms). Si la unidad de cambio de acorde es ½ pulso, al programar el pulso $b_i$ se programa también un pequeño clic (2,600 Hz, $A$ = 0.3, decaimiento de 8 ms, la mitad de ruido) entre ese pulso y el siguiente, en $(b_i + b_{i+1})/2 + \delta$ . Como es un sonido medio pulso posterior, no llega tarde ni siquiera en canciones lentas, y al mover la posición se vuelve a programar desde el clic posterior del pulso actual (1.10.0).

```math
x(t) = A\Big[\,0.75\,\big(\sin\, 2\pi f t + 0.3\sin\, 2\pi (2.02 f) t\big)\,e^{-t/16\,\text{ms}}\Big]
```

#### (16) Síntesis de piano

Es el piano de 1.12.0 (v2). La frecuencia fundamental y los armónicos inarmónicos se determinan con la nota MIDI $m$ y la desviación de la nota de referencia de la canción $\theta$ (en semitonos). La inarmonicidad $B$ es pequeña en los graves y grande en los agudos, como en un piano real (Fletcher).

```math
f_0 = 440 \cdot 2^{(m - 69 + \theta)/12},\qquad f_k = k f_0\sqrt{1 + B k^2},\qquad B = \mathrm{clip}\big(2.5\times 10^{-4}\cdot 2^{(m-48)/16},\ 10^{-4},\ 4\times 10^{-3}\big)
```

La amplitud de los armónicos se determina con el peine de la posición de golpe del martillo $x_h = 0.122$ y con un paso bajo del fieltro cuya frecuencia de corte cambia según la fuerza del martillo $v$ (0.55 por defecto). Cuanto más fuerte es el golpe, más breve es el contacto del fieltro y más armónicos agudos quedan.

```math
a_k = \frac{0.08 + |\sin(\pi k x_h)|}{k^{0.55}\,\big(1 + (f_k/f_c)^{2.6}\big)},\qquad f_c = \mathrm{clip}\big((900 + 9 f_0)(0.55 + 1.1\,v),\ 700,\ 9000\big)\ \text{Hz}
```

Cada armónico es la suma de un decaimiento rápido (sonido inmediato, proporción $p$) y uno lento (resonancia), y hasta el armónico 24.º suenan a la vez las $S$ cuerdas que forman una nota (1: m < 32, 2: m < 44, 3: resto), afinadas de forma ligeramente distinta (±1.6 cent) con un número aleatorio fijo por nota. Como el decaimiento también varía un poco en cada cuerda ($\tau^S/(1 + 0.12 q)$), los batimientos y el doble decaimiento aparecen en todos los armónicos bajos.

```math
y(t) = \sum_{k}\ \sum_{q=0}^{S_k-1} \frac{a_k}{S_k}\left(p\,e^{-t/\tau^{F}_k} + (1-p)\,e^{-(1 + 0.12q)\,t/\tau^{S}_k}\right)\sin\!\left(2\pi f_k\, 2^{d_q/1200}\, t + \varphi_k\right)
```

```math
\tau^{S}_k = \max\!\left(0.1,\ \tau_1\Big(\frac{f_0}{f_k}\Big)^{0.75}\right),\quad \tau^{F}_k = \max(0.04,\ 0.12\,\tau^{S}_k),\quad \tau_1 = \mathrm{clip}\!\left(11\cdot 2^{-(m-36)/15},\ 1.2,\ 11\right)\ \text{s},\quad p = \mathrm{clip}\big(0.5 + 0.006(m-60),\ 0.35,\ 0.7\big)
```

Se usan armónicos hasta el 64.º y hasta 12 kHz, y no se calculan una vez que caen por debajo de −100 dB. En los graves (m < 40) la fundamental se reduce a 0.55 veces para imitar las cuerdas graves reales, de armónicos fuertes. En el instante del golpe se añaden un golpe grave sobre la tabla armónica ($f = \mathrm{clip}(f_0/2, 60, 140)$ Hz, decaimiento de 12 ms) y un ruido de fieltro (4 ms). Los senos se generan con una recurrencia de rotación.

```math
\begin{pmatrix} c_{i+1} \\ s_{i+1} \end{pmatrix} =
\begin{pmatrix} \cos\,\omega & -\sin\,\omega \\ \sin\,\omega & \cos\,\omega \end{pmatrix}
\begin{pmatrix} c_i \\ s_i \end{pmatrix},\qquad \omega = \frac{2\pi f}{f_s}
```

Al soltar la nota (siguiente pulsación, N.C.), el decaimiento del apagador es distinto en cada registro. La tabla armónica del piano se imita con una respuesta $h$ de 0.35 segundos formada por la suma del sonido directo y 160 modos amortiguados situados con espaciado logarítmico entre 70 y 4,500 Hz; la energía de la parte de los modos se ajusta a 1.2 veces la del sonido directo, y la energía total a 1.

```math
\tau_\text{rel}(m) = \begin{cases} 0.6\ \text{s} & m \ge 89\ (\text{댐퍼 없음}) \\ \mathrm{clip}\big(0.16 - 0.0015(m-40),\ 0.07,\ 0.16\big)\ \text{s} & \text{그 밖} \end{cases},\qquad
h(t) = \delta(t) + \sum_{j=1}^{160} A_j\,e^{-t/\tau_j}\sin(2\pi f_j t + \phi_j),\quad \tau_j = 0.09\Big(\frac{70}{f_j}\Big)^{0.5}\cdot U(0.6, 1.4)\ \text{s}
```

El RMS de los primeros 0.3 segundos de cada nota se ajusta a 0.12 y, como la respuesta de la tabla armónica realza el registro del piano (unos +12 dB), se reduce en la misma medida la ganancia fija de la vía (×0.52) para que el volumen sea igual al del piano de 1.11. El piano hasta 1.11 (v1: 32 armónicos·8 kHz, batimientos solo hasta el 6.º armónico, sin tabla armónica) se conserva como interruptor para comparación.

**El piano de 1.13.0 (v3).** Sobre v2, el decaimiento, el sonido del golpe del martillo, el final del sonido, la tabla armónica y la reverberación de sala se ajustaron a valores medidos en grabaciones reales (con todos los interruptores de síntesis desactivados, es idéntico a 1.12 muestra a muestra). En el decaimiento se acorta el tiempo de resonancia de la fundamental, se suaviza la pendiente por armónico y la proporción de sonido inmediato $p_k$ se determina por la frecuencia del parcial, no por el número de nota (de forma logarítmica, de 0.75 por debajo de 250 Hz a 0.2 por encima de 1,500 Hz).

```math
\tau_1 = \mathrm{clip}\big(5.5\cdot 2^{-(m-36)/22},\ 1.2,\ 5.5\big)\ \text{s},\quad
\tau^{S}_k = \max\!\Big(0.1,\ \tau_1\Big(\frac{f_0}{f_k}\Big)^{0.6}\Big),\quad
\tau^{F}_k = \mathrm{clip}\big(0.12\,\tau^{S}_k,\ 0.2,\ 0.4\big)\ \text{s},\quad
p_k = 0.75 - 0.55\,\mathrm{clip}\Big(\frac{\ln(f_k/250)}{\ln 6},\ 0,\ 1\Big)
```

El sonido del golpe del martillo se añade después de ajustar la nota a 0.12, así que el volumen de la nota no cambia. ① El ruido de contacto es ruido blanco que se hace pasar por un paso alto de 1,500 Hz y un paso bajo de $\min(7000,\ 1.6 f_c)$ Hz (de un polo cada uno) y se multiplica por la envolvente $n(t)$ , y se ajusta para que el RMS de sus primeros 5 ms sea 1 dB mayor que el volumen de la nota (proporcional a la fuerza del martillo $v$ ). ② El impulso de fuerza $\pi(t)$ es un impulso sin componente continua formado por un periodo de seno de ancho $W$ multiplicado por una ventana de Hann; en la vía de reproducción se le aplica la respuesta de la tabla armónica y se convierte en el "toc" de la madera (commuted synthesis). Cuanto más grave es la nota, mayor es el martillo y más largo es el impulso.

```math
n(t) \propto \big(1 - e^{-t/1.5\,\text{ms}}\big)\,e^{-t/15\,\text{ms}},\qquad
\pi(t) = \sqrt2\cdot 0.12\,\frac{v}{0.55}\,10^{-12/20}\,\sin\frac{2\pi t}{W}\cdot\frac{1 - \cos(2\pi t/W)}{2},\quad
W = \mathrm{clip}\big(2.5\cdot 2^{-(m-60)/36},\ 1,\ 4\big)\ \text{ms}
```

En lugar de una duración fija (2.8~6.5 segundos, todavía a −12~−34 dB del volumen de la nota al terminar), el sonido termina en el último punto en que el RMS en bloques de 20 ms queda 45 dB por debajo del volumen de la nota, reduciéndose con un coseno alzado de 0.15 segundos (como máximo 8 segundos; 14 segundos con el sonido de cola de 1.23.3). En la respuesta de la tabla armónica se corrigió que en 1.12 la primera muestra de los modos se sumaba al sonido directo y el sonido directo quedaba 6.5 dB más bajo, se acortó el decaimiento de los modos a $\tau_j = 0.05\,(70/f_j)^{0.75}\cdot U(0.6, 1.4)$ segundos y se multiplicó la amplitud de los modos por $(f_j/70)^{0.225}$ para realzar un poco los agudos. La reverberación de sala es una respuesta de 1.3 segundos de duración. El sonido difuso $\ell(t)$ es un ruido cuyo coeficiente de paso bajo disminuye como $0.25 + 0.6\,e^{-t/0.72\,\text{s}}$ (se oscurece con el tiempo) y que entra a partir de 20 ms a lo largo de 4 ms, y antes de él se colocan 6 reflexiones tempranas ($t_r$ = 7, 11, 15, 19, 24, 31 ms, $g_r$ = 0.5, 0.42, 0.36, 0.3, 0.25, 0.2, el canal derecho 1.07 veces + 0.3 ms). La energía de la respuesta se ajusta a 1, y con una ganancia de reverberación de 0.18 (reverberación/sonido seco unos −13.5 dB) y una ganancia de compensación de la vía de 0.80 se consiguió el mismo volumen que en 1.12.

```math
h_\text{room}(t) = \ell(t)\,e^{-6.91\,t/1.2\,\text{s}}\,[t \ge 20\,\text{ms}] + \sum_{r=1}^{6} (-1)^{r-1}\, g_r\,\delta(t - t_r)
```

Los acordes mantenidos (grises) siguen pulsados hasta la siguiente pulsación, como en 1.12. Esto se debe a que en las grabaciones reales el 79% de los puntos donde se levantaban las manos estaban en la siguiente pulsación, y la sensación de sonar de forma uniforme se corrigió con el decaimiento descrito arriba.

**Diseño de cuerdas y afinación de la 1.27.0.** Hasta la 1.26.7 la inarmonicidad era una fórmula ajustada a grabaciones, la posición de golpe era 0.122 en todas las notas y no había una afinación propia: se usaba directamente la fórmula del temperamento igual. La 1.27.0 construye nota a nota el diseño de cuerdas (escala) de un gran cola de concierto de unos 274 cm y obtiene de él esos tres valores. Las cuerdas lisas de acero miden 5.4 cm en la nota más aguda y, hacia abajo, se alargan de 1.8 a 1.92 veces por octava; de E2 hacia abajo son cuerdas con alma de acero entorchada de cobre. El calibre es el normalizado (en pasos de 0.025 mm) que más se acerca a la tensión elegida, y la inarmonicidad $B$ sale de la longitud $L$, el diámetro del alma $d$ y la tensión $T$ ($E$ es el módulo de Young).

```math
B = \frac{\pi^3 E d^4}{64\, T L^2},\qquad H_m(k) = 600\log_2\frac{1 + B_m k^2}{1 + B_m},\qquad f_{m,k} = k\cdot 440\cdot 2^{(m-69+\theta)/12}\cdot 2^{(c_m + H_m(k))/1200}
```

$H_m(k)$ es cuánto queda el parcial $k$ por encima de $k$ veces el primer parcial (en cent), y $c_m$, cuánto aparta la afinación esa nota de la fórmula del temperamento igual (en cent). La desviación del intervalo en que se encuentran el parcial $a$ de la nota inferior $l$ y el parcial $b$ de la nota superior $h$ es la siguiente; si vale 0, en ese punto no hay batimientos.

```math
W_{l,h}(a\!:\!b) = c_h + H_h(b) - c_l - H_l(a)
```

Se parte de $c_{69} = 0$ (A4 = nota de referencia de la canción). En la partición (la zona central donde se reparte el temperamento, F3–A4), el reparto se hace por mínimos cuadrados, de modo que los pares 4:2 y 6:3 de la octava no batan y la desviación de las terceras mayores y menores, cuartas, quintas y sextas mayores varíe de forma regular de semitono en semitono. Hacia arriba se fija nota a nota con un compromiso entre 6:3 → 4:2 → 2:1 y la doble octava 4:1, y hacia abajo, entre 4:2 → 6:3 → 8:4 → 10:5. Por encima de A4 solo se aplica la mitad del estiramiento calculado, así que en las octavas de esa zona los armónicos que se encuentran en 4:2 baten algo más que en la 1.26.7 (en A4–A5, de 2.9 a 3.9 veces por segundo). A cada nota se le suma una pequeña imprecisión fija, como la de la mano de un afinador, de ±0.4 cent como máximo.

| Nota | Longitud vibrante | Inarmonicidad $B$ | Posición de golpe (proporción) | Primer parcial (respecto del temperamento igual) |
|---|---|---|---|---|
| A0 | 201 cm (entorchada) | $9.9\times10^{-5}$ | 0.119 | −9.0 cent |
| C2 | 159 cm (entorchada) | $4.7\times10^{-5}$ | 0.119 | −3.6 cent |
| F2 | 181 cm (lisa) | $7.0\times10^{-5}$ | 0.119 | −3.2 cent |
| C4 | 66 cm | $3.5\times10^{-4}$ | 0.116 | −1.7 cent |
| A4 | 41 cm | $7.8\times10^{-4}$ | 0.106 | 0 cent |
| C6 | 19 cm | $2.4\times10^{-3}$ | 0.090 | +2.2 cent |
| C8 | 5.4 cm | $1.6\times10^{-2}$ | 0.065 | +15.8 cent |

La posición de golpe es 0.119 hasta A3 y baja de forma gradual hasta 0.065 en la nota más aguda (el tiempo de contacto del martillo se hace largo en comparación con el periodo de la nota, así que se golpea más cerca del extremo). De A3 hacia arriba vibra también, muy débilmente, el tramo no sonoro que queda detrás del puente (dúplex). Su longitud es 1/2 (desde A3), 1/3 (desde A4) o 1/4 (desde C6) de la longitud vibrante, su nivel está 34 dB por debajo del parcial correspondiente y su desajuste de fabricación no pasa de ±9 cent. La resonancia de las 88 cuerdas que suenan por simpatía con el pedal pisado se genera con los valores de este mismo piano. El número de cuerdas por nota, el fieltro del martillo, la pendiente de los armónicos, el doble decaimiento, el ruido del martillo, la tabla armónica y el carácter de la reverberación de sala de conciertos son los de la 1.26.7, y también el volumen de la resonancia de la cuerda en cada nota. Con los tres interruptores (`PIANO2.scale`, `PIANO2.temper`, `PIANO2.hit`) desactivados, el resultado es idéntico a la 1.26.7 muestra a muestra.

**El instante del golpe (1.27.0).** Durante las primeras decenas de ms tras el golpe del martillo, las cuerdas de la nota empujan juntas el puente y estallan con mucha más fuerza que la resonancia que viene después. Medidas con dos intensidades todas las notas de F♯1 a D7 de un gran cola de concierto, los primeros 30 ms son 12.0 dB más fuertes que la resonancia de 0.15~0.5 s en C5~B5 y 15.5 dB más fuertes de C6 hacia arriba. La aplicación tenía 6.4 y 8.8 dB; por debajo de C5 ya coincidía con el piano real. Por eso el sonido anterior se deja como estaba y a cada parcial se le suma un estallido con su propia frecuencia y fase, $a_k(10^{g_k/20} - 1)\,e^{-t/\tau_m}(1 - e^{-t/t_b})$ . Aquí $a_k$ es el nivel del parcial, $t_b$ son 4 ms y $\tau_m$ va de 30 a 55 ms según el registro. $g_k$ es un valor del registro (0 hasta C4, G4 0.9, C♯5 6.4, G♯5 7.3, C7 6.2 dB) más una parte para los parciales altos que entra entre 1.1 y 2.8 kHz (C3 4.5, C4 7.5, E5 5.5, D6 2.5 dB); para que no se vuelva brillante como un clave, por encima de 4.5 kHz lo que se suma se divide entre $1 + (f_k/4500)^4$ . Ahora C5~B5 da 11.9 dB y de C6 hacia arriba 14.7 dB. La resonancia de la cuerda queda a menos de 0.4 dB de la anterior entre 0.15 y 0.5 s, y es idéntica muestra a muestra después de 0.4 s.

**Timbre (1.28.0).** El nivel y el decaimiento de los parciales de cada cuerda se han ajustado a valores medidos en grabaciones, nota a nota, de un piano de cola real (de 211 cm de largo); las grabaciones solo sirven para medir y no se incluyen. El nivel del parcial $k$ de la tecla $m$ es el siguiente. El exponente de $|\sin|$ es menor que 1 porque el martillo no toca la cuerda en un punto, sino con todo el ancho del fieltro, y los valles quedan menos hondos.

```math
a_k = \left(0.03 + 0.97\,|\sin \pi k x_m|^{0.48}\right)\,k^{-\kappa_m}\,\frac{e^{-f_k/F_m}}{1 + (f_k/T_m)^{4.5}}
```

$x_m$ es el punto en que golpea el martillo, $F_m$ la dureza del fieltro (C3 1160, C4 1270, G♯4 2410 Hz) y $T_m$ el lugar en que caen los agudos (C3 1650, C4 5220, G♯4 8400 Hz). Entre G♯4 y D5 se mezclan los dos ajustes, y por encima se usan niveles ajustados a otra grabación elegida como modelo. Antes, el primer parcial de C3~B4 era 7~10 dB más fuerte y los parciales 2 a 7 eran débiles, así que, junto a otros instrumentos, una nota se oía como un solo tono puro. Con los interruptores (`PIANO2.keys`, `PIANO2.voice`) desactivados, es idéntico a la 1.27.1 muestra a muestra.

**Cuerdas graves (1.28.0).** Las cuerdas graves de un piano de cola son de acero, con hilo de cobre enrollado como un resorte para que pesen más. Hasta dónde llegan las cuerdas entorchadas se sabe por la inarmonicidad $B$ . En el piano medido, $B$ baja hasta $1.17 \times 10^{-4}$ en la tecla veinte, E2, y en F2 salta de una vez a $1.49 \times 10^{-4}$ ; es el único salto así de todo el teclado. Por eso A0~E2 suenan con cuerdas entorchadas, y desde F2, con cuerdas lisas. Hay una cuerda por nota en A0~E1, dos en F1~A1 y tres desde B♭1 (el paso de una a dos es claro; el de dos a tres, no tanto). En una cuerda entorchada los parciales son casi iguales hasta cerca de 1 kHz y por encima caen deprisa, y el rozamiento interno de la cuerda apaga primero los parciales agudos. Si se mide la misma escala junto a la de un piano de cola real, cada banda de octava entre 120 Hz y 4 kHz queda a 4 dB como máximo (antes llegaban a faltar 25 dB).

**El sonido del golpe (1.28.0).** Cuanto más aguda es la tecla, más fuerte es, en comparación con la nota, el golpe del martillo contra la cuerda. En los primeros 5 ms de un piano de cola real, medidos en 630~2,300 Hz, el golpe queda 11 dB por debajo de la nota en C5 y casi la iguala en C7 (−1 dB). En la aplicación pasaba lo contrario: bajaba hasta −16 dB en C7, y una nota aguda y corta sonaba como un tono electrónico puro. Ahora se suma ruido en bandas de media octava, con el nivel medido para cada tecla. Es algo distinto en cada pulsación.

**El carácter de cada tecla (1.28.0).** Cuánto se desvían entre sí las tres cuerdas de una nota, qué parte del sonido decae deprisa y en cuánto tiempo, y el nivel de cada parcial cambian de una tecla a otra. No se sacan números aleatorios, sino que se usan siempre las mismas sucesiones. La diferencia de afinación entre las cuerdas es la parte fraccionaria de los múltiplos de la razón áurea, y así no se parecen ni las teclas vecinas ni las que están a una tercera, una quinta o una octava. Para las demás propiedades se usa en cada caso la raíz cuadrada de un número primo. El brillo que varía despacio a lo largo del teclado es una cicloide (una onda cada 7.4 semitonos, ±2.5 dB), y lo que tarda en apagarse cada nota al cambiar el acorde se fija recorriendo uno tras otro los puntos de la curva elíptica $y^2 = x^3 + x + 1 \pmod{211}$ .

**Izquierda, derecha y lugar de escucha (1.28.0).** Cuando se graba un piano de cola real con dos micrófonos, la tabla armónica irradia cada parcial de una forma distinta, así que por encima de 120 Hz los dos canales apenas guardan correlación. La aplicación lo imita con una sola respuesta para el sonido lateral, a la que da una ondulación de nivel (cuarenta picos y valles, ±9 dB), y con un camino distinto del sonido lateral para cada tecla. Eso es el "público". En "pianista", el sonido lateral se reduce a lo que llega a los dos oídos de quien está sentado ante una tabla armónica de 1.4 m de ancho. La razón entre el sonido lateral y el central es de −12 dB a 140 Hz, −6.5 dB a 520 Hz, −2.5 dB a 1,200 Hz y alrededor de −1 dB desde 2 kHz. Al cambiar de lugar, los búferes de las notas son los mismos, y como el sonido lateral se anula al sumar los dos canales, tampoco falta ninguna nota en los dispositivos con un solo altavoz.

#### (17) Voicing y pulsación de teclas

Los candidatos de la mano derecha son disposiciones cerradas que, para cada inversión de las notas del acorde, colocan la nota más grave entre F3 y E4 (53–64) y apilan las demás por encima.

```math
n_\text{bass} = 38 + \big((p_\text{bass} - 38) \bmod 12\big),\qquad
\hat V = \arg\min_{V}\ \big|\bar V - \mu\big| + 2\max(0,\ V_\text{top} - 77),\qquad
\mu \leftarrow 0.7\,\bar{\hat V} + 0.3\cdot 62
```

$\bar V$ es la altura media de la disposición, y $\mu$ empieza en D4 (62) y sigue a la disposición anterior, pero se ve atraída poco a poco hacia el centro. La intensidad es 0.62 para el bajo y $0.5\sqrt{3/n}$ para cada nota de la mano derecha ( $n$ es el número de notas de la mano derecha), y la posición estéreo es $\mathrm{clip}((m-60)/36,\ -0.5,\ 0.5)$ . El instante de pulsación $t_j$ se traslada al reloj de audio igual que en (15), pero sin sumar la corrección de clic del usuario $\delta$ , y a partir del instante $t^\text{end}_j$ en que termina el tramo del acorde el volumen se reduce con una constante de tiempo de 70 ms.

```math
t^\text{piano}_j = t_s + (t_j - o_s),\qquad g(t) = g_0\,e^{-(t - t^\text{end}_j)/70\,\text{ms}}\quad (t \ge t^\text{end}_j)
```

#### (18) Seguimiento de modulaciones

Se construyen la distribución de notas $h_i$ del beat $i$ y $H_i$ , que reúne con ponderación triangular los ±6 pulsos anteriores y posteriores.

```math
h_i(q) = \sqrt{\frac{T_i(q)}{\sum_{q'} T_i(q')}} + \frac12\sqrt{\frac{B_i(q)}{\sum_{q'} B_i(q')}},\qquad
H_i = \sum_{|j-i| \le 6}\Big(1 - \frac{|j-i|}{7}\Big)\,h_j
```

La puntuación de la clase de armadura $g$ (tónica mayor $g$ , relativa menor $g+9$) es el mayor de los coeficientes de correlación con los dos perfiles tonales.

```math
c_i(g) = \max\Big(\mathrm{corr}\big(H_i,\ \vec K_\text{major}(g)\big),\ \mathrm{corr}\big(H_i,\ \vec K_\text{minor}(g+9)\big)\Big),\qquad g = 0, \dots, 11
```

Un HMM de 12 estados que solo penaliza con $\Lambda$ cuando cambia la tonalidad se resuelve con el mismo método $O(T \cdot 12)$ que el Viterbi de acordes.

```math
V_i(g) = c_i(g) + \max\Big(V_{i-1}(g),\ \max_{g'} V_{i-1}(g') - \Lambda\Big),\qquad \Lambda = 6
```

Los tramos de menos de 24 pulsos se absorben en el tramo vecino con mayor $\sum c_i$ . En cada tramo se elige, entre la tonalidad mayor y su relativa menor, la que tiene mayor correlación con la distribución de todo el tramo. Los límites se vuelven a buscar dentro de ±8 pulsos con las puntuaciones por beat $u_j$ no agregadas en ventana.

```math
b^\ast = \arg\max_{|b - b_0| \le 8}\ \sum_{j=b-16}^{b-1}\big(u_j(A) - u_j(B)\big) + \sum_{j=b}^{b+15}\big(u_j(B) - u_j(A)\big) + 0.5\,[\,b\ \text{is a downbeat}\,]
```

Si el acorde en $b^\ast$ es V, V7 o Vsus4 de la nueva tonalidad y en los 8 pulsos siguientes aparece el acorde de tónica de la nueva tonalidad (I·Imaj7 en mayor, i·im7 en menor), el límite se traslada al lugar de ese acorde de tónica. La tonalidad de los tramos así divididos se usa para la bonificación de tonalidad de la puntuación de emisión de acordes (12) y para la escritura de los nombres de notas.

Cuando termina el reconocimiento de acordes, se vuelve a decidir la tonalidad de cada tramo a partir de los acordes. Para la secuencia de acordes del tramo (los acordes iguales seguidos se agrupan en uno, con duración $\ell_j$ pulsos) y cada tonalidad candidata $K$ , se elige entre las 24 la tonalidad con mayor puntuación.

```math
J(K) = \frac{\sum_j \ell_j\,[\,c_j \subset K\,]}{\sum_j \ell_j} + 0.5\,\frac{\sum_j \ell_j\,[\,c_j = \mathrm{I}_K\,]}{\sum_j \ell_j} + 0.3\min\!\Big(1, \frac{N_{V \to I}}{3}\Big) + 0.15\,[\,c_1 = \mathrm{I}_K\,] + 0.15\,[\,c_\text{last} = \mathrm{I}_K\,] + 0.4\,\frac{N_\text{phrase}(\mathrm{I}_K)}{N_\text{phrase}} + 1.2\,\mathrm{corr}\Big(\sum_i h_i,\ \vec K\Big)
```

Si la tonalidad así redecidida es la misma en tramos vecinos, se fusionan en un solo tramo (1.10.0). Aunque las clases de armadura que dividieron los tramos sean distintas, la tonalidad redecidida por los acordes puede coincidir, y si se dejara así se escribiría una modulación donde la tonalidad no ha cambiado. Si los tramos vecinos se dividen entre tonalidades relativas mayor y menor (G mayor y E menor), también se fusionan en un solo tramo y se vuelve a decidir la tonalidad con los acordes del tramo fusionado. Esto sigue la convención de no escribir como modulación el paso entre tonalidades relativas, y como las canciones divididas así son canciones en las que la decisión mayor/menor es ambigua, en el tramo fusionado solo se escribe menor cuando la puntuación de la menor supera a la de su relativa mayor en más de 0.2 (en la música popular el modo mayor es habitual, 1.10.0).

**Filtrado de modulaciones casi empatadas (1.11.1).** Al volver a decidir la tonalidad de cada tramo a partir de los acordes, si la tonalidad elegida por un tramo solo supera en $J$ por menos de 0.1 a la tonalidad del tramo vecino (o a la de su relativa que puntúa más alto en este tramo), ese tramo también se considera en la tonalidad del vecino. El objetivo es evitar que una modulación casi sin fundamento bloquee la fusión de relativas y desplace en cadena los nombres de tonalidad de toda la canción. En 1.11.0, la introducción de 「고민중독」 (Gomin jungdok) se dividía entre D mayor con 1.788 y G mayor con 1.781, y toda la canción se escribía como B menor → E menor → F menor; con esta regla vuelve a G mayor → A♭ mayor (la respuesta correcta). En todos los datos probados, solo hubo tres casos dentro de esta diferencia (0.007, 0.02 y 0.036), y las modulaciones reales tenían una ventaja de más de 0.7.

**Nombres de tonalidad en los que se solapan m7 y el acorde de sexta (1.11.4).** En una canción en mayor, el vi7 (D♯m7 en F♯ mayor) tiene las mismas notas que el I6 (F♯6) y los acordes no permiten distinguirlos, pero la puntuación de acorde de tónica solo se suma al lado menor (i7 en D♯ menor), así que las canciones en mayor con muchos vi7 pueden escribirse con el nombre de la relativa menor. Solo cuando la tonalidad elegida por los acordes es menor, la distribución de notas del tramo encaja mejor con la relativa mayor (la primera de las 24 tonalidades), esa diferencia es mayor que 0.15 en $1.2\,\Delta r$ (1.5 veces el margen de casi empate de 0.1) y el m7 sobre la fundamental de esa menor ocupa al menos 1/3 del tiempo de acordes del tramo, ese m7 se cuenta también como acorde de tónica de la relativa mayor y se vuelve a comparar. No se traslada a otras tonalidades mayores. Si se usara sin condiciones, en GTZAN 29 canciones con la tonalidad correcta pasarían a ser incorrectas (y 26 incorrectas pasarían a ser correctas), así que se acotaron las condiciones.

$[\,c \subset K\,]$ indica si todas las notas del acorde están en la escala de la tonalidad (en menor, incluida la sensible), $\mathrm{I}_K$ es el acorde de tónica (I·Imaj7 en mayor, i·im7 en menor), $N_{V \to I}$ es el número de progresiones V·V7 → I, y $N_\text{phrase}$ es el número de primeros tiempos cada 4 compases a partir del primer compás completo del tramo. El peso 1.2 del último término se fijó con 18 canciones de tonalidad clara.

**Pulido de los nombres de modulación (1.10.3).** Si el primer tramo tonal de la canción tiene 8 compases o menos y es la tonalidad de la subdominante o la dominante del tramo siguiente, con la misma rama (mayor/menor), se fusiona con la tonalidad siguiente. Cuando la introducción empieza en iv o en V, el primer acorde de la frase hace que solo la introducción se asigne a otra tonalidad y se escribe una falsa modulación como "B♭ menor → F menor". Además, en las canciones con modulación, los nombres de tonalidad se unifican con la rama del tramo más largo. Las tonalidades relativas mayor y menor tienen las mismas notas, de modo que es solo una elección de nombre; si se eligiera por separado en cada tramo, una modulación un tono hacia arriba se escribiría como "C menor → F mayor" y quedaría oculto qué ha cambiado, así que se escribe "C menor → D menor".

**Pulido de los límites de modulación (1.10.4).** Los límites de modulación se fijan con ventanas de distribución de notas, así que, por culpa de acordes con muchas notas comunes a ambas tonalidades (como el V7 de la tonalidad anterior), tienden a llegar uno o dos compases antes hacia el lado de la nueva tonalidad. Una vez decididos los acordes, para cada primer tiempo de compás dentro de los 2 compases posteriores al límite se suma pulso a pulso "proporción de notas del acorde en la escala de la tonalidad anterior − proporción en la escala de la nueva tonalidad", y el límite se retrasa al primer tiempo de compás que deja más acordes de la tonalidad anterior en ella (solo si mejora en más de 0.5 pulsos). No se adelanta, para no chocar con los lugares en que, pasando por la dominante de la nueva tonalidad, la nueva tonalidad empieza en el acorde de tónica. Además, si el primer tiempo de la nueva tonalidad es N.C., al menos la mitad de ese compás es N.C. (un break) y todavía no ha aparecido el acorde de tónica de la nueva tonalidad, el sonido de ese compás se considera el comienzo en anacrusa de la frase siguiente y la nueva tonalidad se escribe a partir del primer tiempo del compás siguiente (en 1.10.5 se acotó la condición: en un compás con una pausa breve seguida directamente del nuevo acorde de tónica, la nueva tonalidad empieza en ese compás). En 「夜に駆ける」, el B menor pasó del compás 102 (G7 de C menor), a través del compás 103 (un break cuyo primer medio compás es silencio y solo tiene la nota inicial de la voz sin acompañamiento), al compás 104, donde el acompañamiento entra en B menor. La modulación a A♭ mayor de 「고민중독」 se trasladó de 2 compases antes a 1 compás antes (el compás de transición hacia la modulación).

#### (19) Notación Camelot

La rueda Camelot coloca las tonalidades en las posiciones 1 a 12 en el orden del círculo de quintas y añade B a las mayores y A a las menores. El número de la tónica mayor $t$ (C = 0) y el de la menor que comparte número con su relativa mayor (tónica $t+3$) son los siguientes.

```math
n_\text{major}(t) = \big((7t + 7) \bmod 12\big) + 1,\qquad n_\text{minor}(t) = n_\text{major}\big((t + 3) \bmod 12\big)
```

$7t \bmod 12$ indica cuántas quintas se ha subido desde C (como $7 \cdot 7 \equiv 1 \pmod{12}$ , la tonalidad una quinta más arriba tiene un número 1 mayor). Se le suma 7 para que C mayor sea 8B.

| Número | A (menor) | B (mayor) |
|---|---|---|
| 1 | A♭m (G♯m) | B |
| 2 | E♭m (D♯m) | F♯ (G♭) |
| 3 | B♭m | D♭ |
| 4 | Fm | A♭ |
| 5 | Cm | E♭ |
| 6 | Gm | B♭ |
| 7 | Dm | F |
| 8 | Am | C |
| 9 | Em | G |
| 10 | Bm | D |
| 11 | F♯m | A |
| 12 | C♯m (D♭m) | E |

Para los acordes se usa el número de la tonalidad con la misma fundamental y la misma tercera, y el tipo de acorde se conserva como subíndice. Los acordes sus, que no tienen tercera, se colocan en el lado B.

| Tipo de acorde | Código Camelot | Ejemplo |
|---|---|---|
| Tríada mayor, 7, maj7, aug, sus2, sus4 | Número de la tonalidad mayor de la fundamental + B | C → 8B, G7 → 9B7, Fmaj7 → 7Bmaj7, Esus4 → 12Bsus4 |
| Tríada menor, m7, dim, m7♭5, dim7 | Número de la tonalidad menor de la fundamental + A | Am → 8A, Dm7 → 7A7, Bdim → 10Adim, Bm7♭5 → 10A7♭5 |

Los acordes diatónicos de la tonalidad mayor $n$B son: I·IV·V = $n$B·$(n-1)$B·$(n+1)$B, y ii·iii·vi = $(n-1)$A·$(n+1)$A·$n$A, de modo que todos se concentran dentro de $n \pm 1$ (después de 12 viene 1).

#### (20) Análisis armónico con números romanos

Tomando como referencia la tonalidad de ese lugar (tónica $t$ , mayor o menor), el intervalo de la fundamental $r$ , $d = (r - t) \bmod 12$ , se convierte en grado. En menor se toma como base la escala menor natural, y el acorde disminuido sobre la sensible se escribe, según la convención, como vii° sin alteración.

| $d$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mayor | I | ♭II | II | ♭III | III | IV | ♯IV | V | ♭VI | VI | ♭VII | VII |
| Menor | I | ♭II | II | III | ♯III | IV | ♯IV | V | VI | ♯VI | VII | ♯VII |

| Regla | Contenido |
|---|---|
| Mayúsculas/minúsculas | Los acordes con tercera menor (m, m7, dim, m7♭5, dim7) van en minúscula |
| Símbolos de cualidad | dim·dim7 → °, m7♭5 → ø, aug → +, maj7 → M |
| Cifras de inversión | Tríadas: estado fundamental (nada), 6, ⁶₄. Acordes de séptima: 7, ⁶₅, ⁴₃, ⁴₂. Si se desactiva la notación de bajo, estado fundamental |
| Dominante secundaria | Si una tríada mayor o un acorde de séptima de dominante ajeno a la tonalidad resuelve una quinta justa descendente en el acorde siguiente, y ese acorde es una tríada x de la tonalidad que no es la tónica, V/x o V7/x. En menor, VII → III también es V/III |
| Acorde de sensible secundaria | Si un acorde disminuido ajeno a la tonalidad va a la tríada x de la tonalidad un semitono más arriba, vii°/x, vii°7/x, viiø7/x |
| ii secundario | Si una tríada menor, m7 o m7♭5 ajenos a la tonalidad continúan en el V/x una quinta justa más abajo, ii/x, ii7/x, iiø7/x |
| Justo antes de una modulación | Si el V·V7 de la tonalidad del tramo siguiente va al acorde de tónica de esa tonalidad, V respecto a la nueva tonalidad |

#### (21) Refuerzos por tipo de canción

**Saltos de tempo.** En cada ventana de 8 segundos (cada 1 segundo) se calcula la puntuación de periodo del pulso $s_w(\ell)$ en el rango de 0.6 a 1.65 veces el periodo global del pulso, y se elige el recorrido con un Viterbi de estados de tempo. La puntuación cerca del tempo original (±4 %) se satura a 1 si supera el 60 % del máximo de la ventana, para que no lo abandone con facilidad, y los demás tempos se comparan con su puntuación real para no irse a periodos falsos como 2/3. El coste de transición entre ventanas es el siguiente.

```math
c(d) = \begin{cases} 0 & d \le 0.005 \\ -6 - 100\,(d - 0.005) & 0.005 < d \le 0.04 \\ -12 - 2d & d > 0.04 \end{cases},\qquad d = \left|\ln\frac{\ell_w}{\ell_{w-1}}\right|
```

Un tempo que cambia gradualmente se sigue sin coste mientras cambie menos del 0.5 % por ventana, y llegar lejos encadenando pasos pequeños sale más caro que un único salto. Si en el recorrido no hay saltos de más del 4 %, se usa tal cual la curva de tempo local de (6); si los hay, se divide en tramos por los puntos de salto y en cada tramo se construye la curva de la misma manera (tempo central del tramo ±15 %, mediana de 7 ventanas).

**Nivel del walking bass.** Si el tempo es de 85 BPM o menos, la razón sobre el pulso/entre pulsos de los ataques graves es 2.5 o menos y no hay backbeat (caja concentrada en el lado opuesto al bombo, $s_{S_n} \le -0.15$), se sube un nivel, y las canciones así subidas se vuelven a comprobar una vez más por debajo de 150 BPM. Pero si, en la cuadrícula subida, el bajo se queda en la misma nota de un pulso a otro (coseno medio del croma de bajo de 0.5 o más) y los pulsos insertados son débiles tanto en los golpes agudos como en el cambio de armonía, la canción se toma por una balada lenta que suena también entre sus pulsos, y no se sube (1.28.1). El swing, cuyos contratiempos caen en la posición del tresillo, se sube también en ese caso. Los candidatos de tempo van de 40 a 300 BPM.

**Candidatos de compás.** En las canciones de compás simple se comparan 4, 3, 5 y 7 pulsos. Un compás distinto de 4 pulsos solo se elige cuando su contraste de primer tiempo supera al de 4 pulsos en más de 0.25 (3 pulsos) o 0.3 (5 y 7 pulsos), y los compases ajustados alargándolos o acortándolos a la fuerza son el 15 % o menos. Si en el recorrido de 4 pulsos la evidencia de primer tiempo del tercer pulso es al menos el 85 % de la del primero, se considera de 2 pulsos.

**Power chords.** En la puntuación de los estados de power chord se resta en la medida en que la suma del croma a 2, 3, 4 y 5 semitonos por encima de la fundamental supera 0.7 veces la de la fundamental y la quinta.

```math
e_s(c_5) \leftarrow e_s(c_5) - 6\,\max\Big(0,\ \sum_{d \in \{2,3,4,5\}} o_s(r+d) - 0.7\,\big(o_s(r) + o_s(r+7)\big)\Big)
```

Además, solo se escriben power chords cuando en la canción ocupan 16 pulsos o más y el 8 % o más del total; si son menos, se vuelve a decidir sin power chords. Así se evita que algunos sus4 sueltos de una balada se lean como power chords.

**Bajo un tono por encima.** Se incluye un estado de tríada mayor con un bajo un tono por encima de la fundamental (F/G, B♭/C, puntuación a priori −1.6), que solo se acepta cuando esa nota es al menos el 30 % del croma del bajo de la ranura (si no, −3). En números romanos se toma el bajo como fundamental y se escribe V11; en Camelot se añade 11 al número de la tonalidad del bajo.

**Pulido de inversiones.** Si dentro de un mismo acorde el bajo se mueve tres veces o más (walking bass), las inversiones de menos de 2 pulsos se fusionan con las vecinas, y el bajo en la quinta se considera un bajo alterno que va y viene con la fundamental y también se fusiona (si todo el tramo tiene la quinta en el bajo, se conserva). El bajo descendente de un pulso de las baladas (V⁴₂ → iii7) se deja como está.

**Cambios de compás.** Los estados del modelo de primer tiempo se amplían a (compás, posición dentro del compás), y solo al terminar un compás se permite pasar a otro compás (3, 4, 5 o 7 pulsos) con una probabilidad muy pequeña $\mu = 10^{-7}$ (en 1.10.0, $10^{-6}$ → $10^{-7}$ : para no leer como 3/4 los finales de canción en los que los acordes cambian un pulso antes). Solo se considera cambio de compás cuando el nuevo compás dura 4 compases o más (los de uno o dos compases son compases irregulares); si no hay tal cambio, no se usa el resultado de este modelo, de modo que el resultado de las canciones con compás constante no cambia.

**Comprobación de los cambios de compás (1.11.4).** En tramos donde la evidencia del primer tiempo está dispersa (estribillos en los que la voz superior se sostiene y la armonía se mueve en el bajo, etc.), el ruido puede coincidir por casualidad con otra longitud de compás, y el estribillo final de una canción que está en 4/4 hasta el final puede escribirse como 5/4 o 7/4. Por eso, en cada tramo de compás cambiado se mide cuánto se parecen los cromas de agudos y bajos por pulso de pulsos separados por la distancia de frase (4 u 8 compases) para la longitud de compás $m$ , $S(m) = \max_{k \in \{4, 8\}} \overline{\cos}(i,\ i + k m)$ , y si la $S$ del compás principal supera a la del nuevo compás en más de 0.02, se elimina ese cambio de compás y se vuelve a resolver. La música popular se repite en frases de 4 y 8 compases, y las distancias de uno o dos compases no permiten distinguir el compás. Solo se usa cuando el tramo tiene 16 compases o más en el compás principal, para poder ver dos repeticiones de una frase de 8 compases (en fragmentos de 30 segundos, como los tramos son cortos, la media de repeticiones oscilaba y había canciones en las que empeoraba el primer tiempo).

**Indicación de tempo.** Para cada pulso se calcula el tempo con la mediana de los intervalos de los 4 pulsos anteriores y posteriores, y se usa en el BPM de la parte superior de la pantalla durante la reproducción. En el primer pulso de la canción se pone el tempo de los primeros 16 pulsos y, en los demás, se pone una indicación donde el tempo de los 8 pulsos anteriores y posteriores cambia de golpe más de un 12 % y el nuevo tempo (16 pulsos siguientes) difiere en más de un 8 % de la indicación anterior. La indicación se coloca en el pulso en que la diferencia empieza a superar la mitad del máximo y, si hay un primer tiempo de compás a menos de dos pulsos, se ajusta a él.

**Tempo que cambia gradualmente.** Se buscan tramos en los que el tempo suavizado con la mediana de los intervalos de 8 pulsos antes y después sigue cambiando en una misma dirección más de un 1 % respecto a 4 pulsos antes y, en total, cambia más de un 8 % a lo largo de 16 pulsos o más (se excluyen los tramos que contienen un cambio brusco). Como la curva suavizada va con retraso al final, si dentro de los 16 pulsos posteriores al final del tramo el tempo sigue cambiando más de un 1 % por pulso, el final se toma hasta ahí. Como el inicio se extiende 4 pulsos hacia delante y el final hacia atrás, los tramos vecinos pueden solaparse: si se solapan o se tocan en la misma dirección se fusionan en un solo tramo, y si se solapan en direcciones opuestas se dividen en el extremo de tempo dentro de los pulsos solapados y se vuelven a comprobar las condiciones anteriores (16 pulsos, 8 %, sin cambios bruscos) (1.10.0). En la tabla se extiende un marco hexagonal desde el pulso inicial del tramo hasta justo antes del pulso final, y en el pulso final se coloca el tempo de llegada en una píldora blanca. Durante la reproducción, el marco se llena hasta la posición de reproducción y, al alcanzar el pulso de llegada, el relleno se desvanece durante 0,8 segundos según $(1-u)^2$ ($u$ es el tiempo transcurrido desde la llegada ÷ 0,8 segundos). La píldora de llegada se enciende en el pulso de llegada durante el tiempo siguiente y se apaga de golpe ($\Delta b$ es la duración del pulso de llegada).

```math
T_{\mathrm{on}} = 1.1\,\Delta b + 0.06\,\mathrm{s}
```

El factor 1.1 hace que lo que se extiende hacia el pulso siguiente sea proporcional al tempo, y los 0.06 segundos son una cola fija para que el instante en que se apaga no parezca coincidir con el inicio del pulso siguiente. A 100 BPM la cola es de 0.12 segundos; cuanto más lenta la canción, algo más larga, y cuanto más rápida, algo más corta.

```math
r_j = \left|\ln\frac{\mathrm{med}\{\Delta b_{j-8}, \dots, \Delta b_{j-1}\}}{\mathrm{med}\{\Delta b_{j}, \dots, \Delta b_{j+7}\}}\right| \ge 0.12
```

#### (22) Ligaduras y posición de los cambios

**Ligadura (gris).** Cuando el acorde del primer tiempo del compás es el mismo que el de la casilla anterior, se compara la intensidad de sus notas con la media de unos 0,12 segundos justo antes del pulso y el máximo de unos 0,12 segundos justo después (en el croma de agudos, todas las notas del acorde; en el croma del bajo, la nota del bajo). Si en cualquiera de los dos sube más de 1.2 veces, se considera tocado de nuevo y se escribe en letra negra; si no, se considera mantenido y se escribe en gris.

```math
r = \frac{\max_{t \le \tau \le t + 0.12}\ \sum_{k \in \mathcal{C}} c_\tau(k)}{\operatorname{mean}_{t - 0.12 \le \tau < t}\ \sum_{k \in \mathcal{C}} c_\tau(k) + \epsilon} \ge 1.2
```

**Pulido de los cambios en pulsos débiles.** Si se ha determinado que el acorde cambia en un pulso débil (pulsos 2 y 4) de un compás par, pero en el pulso fuerte inmediatamente anterior no se han vuelto a tocar las notas exclusivas del acorde antiguo (razón anterior menor que 1.3) y en ese pulso fuerte la puntuación del nuevo acorde no es 2.5 o más inferior a la del antiguo, el cambio se traslada al pulso fuerte anterior. En acompañamientos de acordes arpegiados, la tercera (G♯) de Esus4 → E solo sonaba en el cuarto pulso y se detectaba un pulso tarde; así se escribe en el tercer pulso, según la convención de las partituras. No se trasladan los límites en el primer tiempo del compás ni los límites en los que el acorde antiguo se volvió a tocar o sigue sonando.

**Acorde de un pulso en el primer tiempo del compás (1.11.8).** El HMM final penaliza los cambios de acorde dentro del compás (4.0 en el segundo pulso), así que un acorde de un pulso que solo suena en el primer tiempo del compás puede fusionarse con el acorde de los pulsos siguientes aunque puntúe más alto en ese pulso. Por eso, cuando desde el primer tiempo del compás se ha escrito un mismo acorde $Y$ (no es un acorde que continúa desde el compás anterior y el segundo pulso tiene el mismo acorde), se busca el acorde $Z$ de otra fundamental que mejor encaja mirando solo el primer tiempo, y si se cumplen todas las condiciones siguientes, el primer tiempo se escribe como $Z$ . $E_b$ es la puntuación de acorde del pulso $b$ , $r$ es la razón de intensidad de la determinación de ligadura anterior (máximo justo después respecto a la media justo antes del pulso), y $\mathcal{C}_Z \setminus \mathcal{C}_Y$ son las notas exclusivas de $Z$ .

```math
E_b(Z) - E_b(Y) \ge 3.5,\qquad
E_{b+1}(Y) > E_{b+1}(Z),\qquad
r_b(\mathcal{C}_Z \setminus \mathcal{C}_Y) \ge 1.2,\qquad
r_{b+1}(\mathcal{C}_Y \setminus \mathcal{C}_Z) \ge 1.2,\qquad
\mathrm{bass}(Z) \ne \mathrm{bass}(Y)
```

Las condiciones primera y segunda indican que en el primer tiempo es mejor $Z$ y en el segundo $Y$ ; la tercera y la cuarta son la evidencia de que los dos acordes se tocaron realmente por separado (en el primer tiempo suenan de nuevo las notas exclusivas de $Z$ y en el segundo se vuelven a tocar las notas exclusivas de $Y$ ). Con solo las condiciones de puntuación, también cambiarían los casos en que la resonancia del acorde del compás anterior se mezcla con el nuevo acorde y en el primer tiempo parece otro acorde, y al comprobarlo con las respuestas correctas de GuitarSet esos casos resultaron ser más frecuentes (verificación de 1.11.8 en 4-6).

**Pulido de los nombres de acordes (1.10.0).** Una vez fijada la tonalidad, se pulen solo los nombres sin tocar los límites. Si un m7 de la tonalidad continúa con la tercera en el bajo (Am7/C, Em7/G, Bm7/D), equivale al acorde de sexta sobre ese bajo formado por las mismas notas (C6, G6, D6), así que, según la convención de las partituras, se escribe como la tríada mayor sobre el bajo (C, G, D). Solo se cambia cuando esa nota es la más fuerte en la suma del tramo en el croma del bajo, y si justo antes o después hay el mismo m7 con otro bajo (Gm7/B♭ → Gm7), solo se ha movido el bajo dentro de un mismo acorde y se deja como está. También se dejan los lugares donde el bajo puede haberse oído mal: no se cambia si esa nota es menos de la mitad del bajo del tramo y las casillas en que es la nota más fuerte en cada pulso no llegan a 3/4 (varias notas mezcladas y difusas), y tampoco un m7 intercalado brevemente entre acordes iguales (Em7 – F♯m7/A – Em7), porque es un acorde de paso. Un sus4 se escribe como la tríada de la misma fundamental si en el croma de agudos del tramo la tercera (la mayor de la mayor y la menor) suena al menos 0.7 veces la cuarta. Así no se lee como sus4 una cuarta mezclada en la melodía o en una batería con altura definida. En los tramos conocidos cuya respuesta correcta es sus4 (canciones sintéticas, respuestas de interpretación de GuitarSet, grabaciones reales), esta razón no superó 0.65.

**Pulido de las anticipaciones al final del compás (1.10.3).** Si un acorde determinado como cambio en el último pulso del compás continúa con la misma fundamental hasta el primer tiempo del compás siguiente, suele tratarse de una anticipación (un rasgueo una corchea antes) o de una nota de aproximación del bajo. Las partituras escriben estos cambios en el primer tiempo siguiente, así que, salvo que en ese pulso la puntuación del nuevo acorde supere a la del antiguo en más de 6.5, el cambio se traslada al primer tiempo siguiente. El umbral se ajustó contrastando 11 candidatos de 4 grabaciones reales con tablas de acordes alineadas (6 de los 7 trasladados coinciden con la tabla, y los 2 que realmente cambian en ese pulso se dejaron como estaban).

#### (23) Síntesis de guitarra acústica

Es el algoritmo de Karplus-Strong extendido (Jaffe & Smith, 1983). La longitud de un periodo $P = f_s/f_0$ se reparte entre una línea de retardo de $N$ muestras, un paso bajo en el bucle $H(z) = (1-s) + s z^{-1}$ (retardo de fase de $s$ muestras) y un paso todo de Thiran de primer orden (retardo fraccionario $d$), con lo que se elimina el error de afinación.

```math
N = \lfloor P - s - 0.1 \rfloor,\quad d = P - s - N,\quad A(z) = \frac{a + z^{-1}}{1 + a z^{-1}},\ a = \frac{1-d}{1+d},\qquad s = \mathrm{clip}\big(0.5 - 0.004(m-40),\ 0.3,\ 0.5\big)
```

La ganancia del bucle $g$ se fija corrigiendo la magnitud del paso bajo en la fundamental, $|H(f_0)|$ , para que el tiempo de decaimiento de la fundamental $T_{60}$ (7 segundos en los graves → 1.6 segundos en los agudos) sea el deseado.

```math
g = \frac{10^{-3/(T_{60} f_0)}}{|H(e^{i 2\pi f_0/f_s})|},\qquad T_{60} = 7\cdot\Big(\frac{1.6}{7}\Big)^{\mathrm{clip}((m-40)/36,\,0,\,1)}\ \text{s}
```

La excitación es un ruido de la longitud de un periodo filtrado con un paso bajo cuya frecuencia de corte depende de la fuerza de la púa $v$ , $\mathrm{clip}(1500 + 6000v,\ 1200,\ 9000)$ Hz; después se le aplica el peine de la posición de la púa $x[n] - x[n - \beta N]$ ($\beta = 0.14$, se pulsa cerca del puente) y se le resta la componente continua. Se usan 3 capas de intensidad (0.45, 0.7, 0.95) y se alternan 2 ruidos distintos por nota, para que un mismo rasgueo no suene idéntico, como el de una máquina. El cuerpo es una respuesta de 0.25 segundos formada por el sonido directo y 90 modos entre 80 y 3,500 Hz, con realce de la resonancia del aire (unos 102 Hz), de la tapa (unos 205 Hz) y de unos 420 Hz (energía de los modos = 1.5 veces la del sonido directo).

Un rasgueo toca una tras otra las cuerdas de la digitación. El rasgueo hacia abajo toca todas las cuerdas empezando por la más grave; el rasgueo hacia arriba toca como máximo las 4 cuerdas agudas empezando por la más aguda. A partir de 1.13.0, la fuerza de la cuerda $s$ (0 es la 6.ª cuerda) usa directamente como amplitud la fuerza del rasgueo $d$ fijada por el motor (en dB, la dinámica de (24)), y se divide entre el número de cuerdas $n$ realmente tocadas en ese rasgueo, de modo que los rasgueos hacia arriba se tocan con la misma referencia de volumen que los de hacia abajo. La capa de intensidad (0.45, 0.7, 0.95) y el intervalo entre cuerdas se determinan con el valor de timbre $c$ , único para cada compás (capa suave si $c < 0.55$ , capa fuerte si es 0.82 o más).

```math
a_s = 10^{d/20}\Big(0.62 + 0.08\,\frac{5 - s}{5}\Big)\sqrt{\frac{4}{n}},\qquad
\Delta_\text{down} = 12\ \text{ms}\cdot(1.25 - 0.5c),\qquad \Delta_\text{up} = 8\ \text{ms}\cdot(1.25 - 0.5c)
```

Con la dinámica desactivada, como en 1.12, la fuerza $v$ se recorta para que no baje de 0.3, el rasgueo hacia arriba usa 0.72 veces la fuerza, $n$ es el número de cuerdas del acorde, y la capa y el intervalo se determinan con $v$ .

Si se vuelve a tocar la misma cuerda, el sonido anterior se detiene con una constante de tiempo de 8 ms (en la realidad, la púa apaga la cuerda), y las cuerdas que no forman parte del rasgueo hacia abajo se apagan en 30 ms.

Desde la 1.27.0, $\beta$ cambia de una nota a otra y la forma de la excitación la determina el grosor de la púa ((27)).

#### (24) Siguiendo el rasgueo

Los instantes en que un instrumento armónico toca en la grabación original aparecen como picos en el flujo espectral de la banda media (200~2,500 Hz) $e_t$ (la banda media de (3)). Tras normalizarlo con la mediana y el valor del 90 % de los valores positivos de la canción, se divide el pulso $b_i$ en $D$ casillas (4; 3 en los compases compuestos), se toma como intensidad de cada casilla el máximo en su entorno y se vuelven a normalizar las intensidades de las casillas dentro de la canción.

```math
\hat e_t = \frac{e_t - \mathrm{med}^{+}(e)}{q_{0.9}^{+}(e) - \mathrm{med}^{+}(e)},\qquad
v_{ij} = \max_{|t - \tau_{ij}| \le w} \hat e_t,\quad \tau_{ij} = b_i + \frac{j}{D}(b_{i+1} - b_i),\quad w = \min\Big(45\ \text{ms},\ \frac{b_{i+1} - b_i}{2D}\Big),\qquad
u_{ij} = \frac{v_{ij} - \mathrm{med}(v)}{q_{0.9}(v) - \mathrm{med}(v)}
```

Se toca en las casillas sobre el pulso ($j = 0$) con $u_{ij} \ge 0.4$ y en las casillas entre pulsos con $u_{ij} \ge 0.3$ (en el instante del pico dentro de la casilla) y en las casillas donde el acorde cambia (inicio de un acorde en letra negra en la tabla), y no se toca en las casillas de N.C. La dirección es hacia arriba en los contratiempos de semicorchea ($j$ impar) y hacia abajo en el resto, y la fuerza es $\mathrm{clip}(0.6 + 0.12u,\ 0.45,\ 1)$ . En los compases sin casillas tocadas se toca una vez hacia abajo en el primer tiempo, y dos rasgueos que se solapan en menos de 30 ms se funden en uno. Los umbrales y la regla de dirección se fijaron con las respuestas de notas por cuerda de las 180 canciones de GuitarSet y con versiones tipo banda de ellas a las que se mezcló batería (4-6). En 1.12.0 todas las casillas tenían el umbral 0.5, así que en canciones de banda, donde los rasgueos a contratiempo quedan tapados por la batería y la voz, a menudo se saltaba los contratiempos y solo tocaba hacia abajo en los pulsos.

**Variaciones de rasgueo de 4, 8 y 16 beat (1.12.0).** El tamaño de casilla es el pulso en 4 beat, la corchea en 8 beat (3 casillas por pulso en los compases compuestos) y la semicorchea en 16 beat (6 casillas por pulso en los compases compuestos). La tabla de patrones recoge los que se suelen aprender en los métodos de guitarra. En 4/4, el 8 beat tiene diez: ↓↑↓↑↓↑↓↑ (básico), ↓·↓↑↓↑↓↑, ↓·↓·↓↑↓↑, ↓·↓↑·↑↓↑ (go-go, calipso), ↓·↓↑↓·↓↑, ↓·↓·↓·↓↑, ↓·↓↑·↑↓·, ↓↑↓↑↓·↓↑, ↓···↓·↓↑ y ↓·↓↑↓···; el 16 beat también tiene diez (todas las semicorcheas, ↓·↓↑ en cada pulso, go-go lento, síncopa 3-3-2, etc.), y el 4 beat seis (↓↓↓↓ y otros con silencios); además hay tablas aparte para 3/4 y 2/4 y para 6/8 y 12/8 (tres corcheas como ↓↓↑, etc.). En los compases simples la dirección sigue la regla del péndulo de mover siempre la mano arriba y abajo (hacia abajo en el pulso y el medio pulso, hacia arriba entre ellos), así que los patrones solo se diferencian en qué casillas tocan. Para que se oiga el beat elegido, todos los patrones de 8 beat tocan al menos una corchea hacia arriba, y todos los de 16 beat al menos un contratiempo de semicorchea.

En cada compás (en grupos de 4, 3 o 2 pulsos si tiene 5 pulsos o más), las intensidades de casilla de la grabación original $u_k$, medidas con el mismo tamaño de casilla (el mismo flujo de la banda media que en siguiendo el rasgueo, normalizado entre casillas dentro de la canción), sirven para puntuar el patrón $p$, y junto con una bonificación que se suma al mantener el mismo patrón que en el grupo anterior, Viterbi elige la secuencia de patrones de mayor puntuación en toda la canción.

```math
s_n(p) = \sum_{k \in p} \big(u_k - \theta\big) + \beta\,[p = p_0],\qquad
\max_{p_1, \dots, p_N}\ \sum_n s_n(p_n) + \sigma \sum_{n} |p_n|\,[p_n = p_{n-1}]
```

$k \in p$ son las casillas que toca el patrón, $p_0$ es el patrón básico y $|p|$ es el número de casillas. El umbral $\theta$ es −0.3 en 4 beat, 0.1 en 8 beat y 0.2 en 16 beat (más alto cuanto menores son las casillas, porque hay más casillas débiles), $\beta = 0.1$ y $\sigma = 0.1$ . Si el acorde cambia en una casilla que el patrón no toca, se añade un rasgueo hacia abajo en esa casilla (si el cambio cae entre casillas, en la primera casilla siguiente: como el 4 beat solo toca en los pulsos, en el modo por ½ pulso·⅓ pulso un acorde que cambia entre pulsos se toca con el acorde nuevo en el pulso siguiente), y las casillas de N.C. no se tocan. La fuerza es 0.84 en el primer tiempo del compás, 0.74 en los demás pulsos, 0.68 para los golpes hacia abajo entre pulsos y 0.66 para los de hacia arriba, más $0.06\,\mathrm{clip}(u_k, -1, 2)$ (y luego ×0.88 en 16 beat, para que sus muchos rasgueos no suenen más fuertes), y para que un rasgueo no invada la casilla siguiente ni siquiera en semicorcheas rápidas, el intervalo entre cuerdas se reduce a menos del 45% de la longitud de la casilla.

**Rasgueo swing (1.12.0).** Toca tal cual el ritmo de tresillo -.--.--.--.- (en cada pulso toca en la primera y la tercera posición del tresillo; `-` toca, `.` silencio). En los compases simples hay dos casillas por pulso: hacia abajo en el pulso $b_i$ y hacia arriba en el contratiempo $b_i + \varphi\,(b_{i+1} - b_i)$ , con casillas de $\varphi$ pulsos y $1 - \varphi$ pulsos (larga:corta = $\varphi : (1 - \varphi)$, 2:1 en tresillo). En los compases compuestos (6/8·12/8), como el pulso ya está en tresillo, toca en la primera y la tercera de las tres casillas de corchea ($\varphi = \tfrac23$). La proporción de swing $\varphi$ se mide en la grabación original. Se superpone y promedia pulso a pulso el flujo de la banda media según la posición dentro del pulso $\theta = (t - b_i)/(b_{i+1} - b_i)$ , y en el perfil de fase sincronizado con el pulso así obtenido $S(\theta)$ (32 casillas por pulso, $\theta \in [-0.25, 1)$) se buscan el pico sobre el pulso $\theta_\text{on}$ ( $|\theta| \le 0.12$ ) y, dentro de $\theta_\text{on} + 0.42$ ~ $\theta_\text{on} + 0.76$ , el máximo local interior $\theta_\text{off}$ ( $\mathrm{med}\,S$ es la mediana en $\theta \in [0, 1)$ ).

```math
\hat\varphi = \theta_\text{off} - \theta_\text{on},\qquad
\mathrm{sal} = \frac{S(\theta_\text{off}) - \mathrm{med}\,S}{S(\theta_\text{on}) - \mathrm{med}\,S}
```

Si la posición del contratiempo $\hat\varphi$ supera 0.70 pero también están ocupadas la posición espejo $\theta_\text{on} + 1 - \hat\varphi$ y la posición de ½ (el máximo dentro de ±0.04 de cada una, con una altura sobre la mediana de más de 0.3 veces la del pico del contratiempo), se considera una canción de semicorcheas rectas y se vuelve a buscar dentro de $\theta_\text{on} + 0.42$ ~ $\theta_\text{on} + 0.70$ . Si $\mathrm{sal} \ge 0.2$, al menos el 20% de los pulsos tiene una intensidad normalizada de 0.5 o más en la posición del contratiempo y $\hat\varphi \ge 0.56$ , se considera que la grabación original tiene swing y se usa $\hat\varphi$ recortado a [0.56, 0.75]. Si no (canción sin swing, con un balanceo menor de 0.56 o sin un contratiempo claro), se toca en la posición del tresillo $\varphi = \tfrac23$ . Por eso, las canciones con un swing ligero de alrededor de 0.55 también se tocan a 2:1. A diferencia del 4, 8 y 16 beat, no se eligen variaciones en cada compás y siempre se toca ↓·↑ en cada pulso (el motivo de no incluir variaciones está en 4-6). Si en el modo por ½ pulso el acorde cambia entre pulsos, se toca con el acorde nuevo en la posición del contratiempo $\varphi$ de ese pulso, y hasta entonces sigue sonando el acorde anterior. En la información del análisis aparecen la posición del contratiempo (proporción respecto a la duración del pulso, p. ej., 0.63 pulsos), la proporción larga:corta y si se midió en la grabación original (medido en la grabación original o, si se usó el tresillo predeterminado, el motivo: la grabación original no tiene swing o no se pudo medir en ella), y en las canciones en 12/8·6/8 solo aparece "swing (tresillo de compás compuesto ↓·↑)" (“스윙(겹박자 셋잇단 ↓·↑)”).

**Muteo y palm mute en los tramos de N.C. (1.12.0).** Aunque no haya acorde (N.C.), si la grabación original tiene ritmo, la guitarra acústica toca con las cuerdas apagadas. Los eventos de N.C. consecutivos se agrupan en un tramo, y con la misma intensidad de casilla $u$ (fórmula anterior) que en siguiendo el rasgueo se comprueba si en la grabación original hay golpes. Solo se toca en los pulsos en los que, entre las casillas del tramo, la proporción de las que tienen $u \ge 0.5$ es 0.15 o más, el fragmento que resulta de cortar el tramo por las barras de compás tiene al menos una casilla así y el volumen del pulso (dB del rms² del pulso − mediana del volumen de los pulsos de la canción) es −18 dB o más. Siguiendo el rasgueo toca en las casillas con $u \ge 0.5$ , y el 4, 8 y 16 beat y el swing, en las casillas que toca el patrón elegido (la forma de elegir el patrón no cambia). Por eso no se toca en los comienzos, finales ni pausas silenciosos. La forma de tocar se decide para cada tramo. Si más de la mitad de los pulsos del tramo tienen un bajo con altura definida (en el croma del bajo del pulso, una vez restado el suelo de la canción, la nota más fuerte es el 50% o más de la suma y la suma es 0.3 veces o más la mediana de la canción), hay 3 o más pulsos así y la nota de bajo más frecuente aparece en el 60% o más de esos pulsos y es una nota de la escala de la tonalidad vigente en ese punto, se toca un **palm mute** con el power chord de esa nota (fundamental·quinta·octava, en las tres cuerdas graves). Si no, es un **muteo** (el 'chas' que se toca apagando las seis cuerdas con la mano izquierda). Para el sonido se usa tal cual el modelo de cuerda de (23), pero en el palm mute se añade dentro del bucle de la cuerda un paso bajo de primer orden que atenúa rápido los armónicos altos y deja el T60 de la fundamental en 0.15~0.29 segundos (más largo cuanto más grave es la nota), y en el muteo se añade ruido de púa y de cuerda a un T60 de unos 30 ms. Al tocar un muteo se detienen todas las cuerdas que sonaban (porque la mano está sobre las cuerdas), y el volumen se ajustó un poco por debajo del de un rasgueo normal (muteo ×1.5, palm mute ×0.8 → en el RMS de los primeros 0.1 segundos, el muteo queda unos 7 dB y el palm mute unos 6 dB por debajo).

**Dinámica (1.13.0).** La fuerza $d$ de cada rasgueo (en dB; 0 es la más fuerte: un rasgueo hacia abajo de fuerza 1.0 de 1.12) se determina con la ganancia del compás $g_b$ y el acento $\mu$ . El volumen del compás se juzga mezclando el nivel $R_b$ del rms de la grabación original (dB de la media de rms² dentro del compás) y el nivel $S_b$ de la señal lateral estéreo $(L - R)/2$ . Esto se debe a que en la música popular masterizada el rms de la estrofa y del estribillo es casi el mismo (「結露」 estrofa 1 − estribillo 0.0 dB), pero en el estribillo el acompañamiento se abre ampliamente a izquierda y derecha y aparece una diferencia en la señal lateral (señal lateral en la banda media −8.7 dB). La referencia es el valor del 75% $q_{0.75}$ de los compases con acorde (los compases que no tienen solo N.C. ni son sin acompañamiento).

```math
L_b = (1-w)\big(R_b - q_{0.75}(R)\big) + w\,\max\!\big(S_b - q_{0.75}(S),\ -20\big),\qquad
g_b = \mathrm{clip}\Big(\max\!\big(1.5\,(L_b - q_{0.75}(L)),\ 1.5\min(0,\ R_b - q_{0.75}(R)) - 3\big),\ -15,\ 3\Big)\ \text{dB}
```

$w = 0.5$ y, en archivos mono o casi mono (energía lateral/central por debajo de −30 dB), no hay señal lateral, así que $w = 0$ . Con la señal lateral no se reduce más de 3 dB por debajo de lo que daría seguir solo el volumen de la música, así que se oye por encima de la grabación original incluso en los tramos tranquilos. Desde la 1.15.1 la distancia respecto de la referencia se amplía 1.5 veces (el 1.5 de la fórmula de arriba), así que los compases fuertes se tocan más fuerte, pasando de 0 dB hasta +3 dB, y los tranquilos más suave, hasta −15 dB (hasta la 1.15.0 el factor era 1 y el rango de −12 a 0 dB, así que todos los compases más fuertes que la referencia quedaban en los mismos 0 dB). El valor de timbre también se aclara en la misma medida cuando $g_b > 0$. La ganancia no se suaviza y cambia directamente en la barra de compás (en 12 grabaciones reales, de los 42 cambios de volumen de tramo de más de 4 dB, el 93% cambió más del 70% en 2 pulsos). El acento es la intensidad de casilla $u$ (la fórmula de (24)) centrada con la mediana $\tilde u_b$ de los $u$ de los rasgueos dentro de los 2 compases anteriores y posteriores (si dentro de ese rango no llegan a 4 rasgueos, los 4 compases anteriores y posteriores; si aun así no llegan, toda la canción). Si se centra con la mediana de toda la canción, en los tramos tranquilos las intensidades de casilla de la grabación original quedan relativamente altas y, al contrario, se toca más fuerte.

```math
\mu = k\,\big(\mathrm{clip}(u,\ u_\text{lo},\ 2) - \tilde u_b\big) + \delta_\text{up},\qquad
d = \mathrm{clip}\big(Y_0 + \mu + g_b,\ -30,\ 3\big),\qquad
c_b = 0.7\cdot 10^{(\min(0,\ g_b + 2) + \max(0,\ g_b))/40}
```

En siguiendo el rasgueo, $k = 4$ y $u_\text{lo} = -1.25$ ; en 4, 8 y 16 beat y swing, $k = 3$ y $u_\text{lo} = -1$ ; los rasgueos hacia arriba llevan $\delta_\text{up} = -2$ dB, el rasgueo hacia abajo del primer tiempo de un compás sin casillas tocadas, $\mu = -2$ dB, y el muteo de N.C. usa la misma fórmula. $Y_0$ es −3.3 en siguiendo el rasgueo, −2.2 en 4 beat, −2.15 en 8 beat, −3.9 en 16 beat y −3.0 dB en swing, ajustado para que la mediana de la fuerza de los rasgueos hacia abajo en los compases de volumen alto (compases con acorde con $g_b \ge -1$ dB) de las 12 grabaciones reales sea igual que en 1.12. El valor de timbre $c_b$ es el mismo dentro del compás, con lo que desaparece el parpadeo de timbre de 1.12, donde el 51% de los rasgueos hacia abajo vecinos de 8 beat cambiaban de capa de intensidad (a cambio, en los compases de volumen alto no se usa la capa fuerte (0.95)). Con la dinámica desactivada (`DYN`) se usan tal cual las fuerzas de 1.12 (siguiendo el rasgueo, $\mathrm{clip}(0.6 + 0.12u,\ 0.45,\ 1)$ ; 4, 8 y 16 beat y swing, 0.84 en el primer tiempo del compás, 0.74 en los demás pulsos, 0.68 para los golpes hacia abajo entre pulsos y 0.66 para los de hacia arriba, más $0.06\,\mathrm{clip}(u, -1, 2)$ ). La tabla por posición de pulso (primer tiempo −1.5, tercer pulso −1, contratiempo de corchea −1.5, contratiempo de semicorchea −2.5 dB), sumar el flujo de la banda alta y tocar una capa más arriba los acentos fuertes solo se compararon y se dejaron desactivados (4-6).

#### (25) Síntesis de sintetizador y pad

Los dos sonidos de teclado de la 1.27.0 no se generan enteros de antemano. El búfer solo contiene una tabla de 0.16 segundos con un número entero de periodos de una onda de diente de sierra de una sola altura (el armónico $k$ con amplitud $1/k$, hasta 16 kHz); el filtro, el amplificador y el chorus son circuitos que se mueven durante la reproducción. Como en la tabla no hay movimiento, no se oye que se repita.

El **sintetizador** es un sintetizador analógico de ocho voces. Cada nota usa dos osciladores de diente de sierra; el segundo, 9 cent más alto y mezclado a 0.85, engrosa el sonido con un batimiento lento. La nota $k$ la toca el circuito $k \bmod 8$; los circuitos difieren un poco en altura (±1.8 cent), corte del filtro (±6%) y tiempos de la envolvente (±10%), y los osciladores derivan despacio, cada uno por su cuenta. El filtro es un paso bajo de 4 polos que, al pulsar la tecla, se abre según la intensidad $v$ y vuelve a cerrarse.

```math
f_s = 1460\cdot 2^{0.38\,(m-60)/12}\ \text{Hz},\qquad f_p = f_s\cdot 2^{0.5 + 2.2v},\qquad f_c(t) = f_s + (f_p - f_s)\,e^{-(t - 0.012)/0.07}\quad (t \ge 0.012\ \text{s})
```

El amplificador se abre con una constante de tiempo de 5 ms y, al soltar la tecla, se cierra con una de 70 ms; la ganancia es $10^{12(v - 0.5)/20}$ . El chorus del bus hace oscilar en sentidos opuestos dos líneas de retardo cortas y las coloca a izquierda y derecha ($t$ es el tiempo de la canción).

```math
d_{\pm}(t) = 3.3 \pm 1.3\sin(2\pi\cdot 0.52\,t) + 0.4\sin(2\pi\cdot 0.113\,t + \phi_{\pm})\ \text{ms}
```

En las notas graves, el batimiento de los dos osciladores tarda varios segundos en dar una vuelta, y si arrancan desfasados la fundamental puede faltar hasta el final de la nota. Por eso, en las notas con un batimiento más lento que 1.4 Hz, el segundo oscilador arranca dentro de un margen estrecho justo detrás del primero, y el punto exacto dentro de ese margen avanza de nota en nota a pasos de la razón áurea.

El **pad** es una string machine (teclado de conjunto de cuerdas) por división de frecuencia. La frecuencia de un único oscilador maestro se divide entre los enteros $n_p$ para obtener las doce notas de la octava más aguda, y las octavas inferiores salen de dividir entre dos una y otra vez. Por eso las octavas encajan con exactitud, cada nota se aparta de 0 a 2 cent del temperamento igual y todo el instrumento deriva a la vez. Se mezclan la propia nota y su octava superior (a 0.5), y las teclas de bajo hasta C♯3 suenan 5 dB más fuertes. Al pulsar una tecla, el sonido crece casi en línea recta durante unos 0.17 segundos, y al soltarla decae con una constante de tiempo de 0.35 segundos; la fuerza de la pulsación no cambia el sonido. Tras unos filtros fijos (paso alto de 70 Hz y pasos bajos de 1.5 kHz y 3.8 kHz), el sonido pasa por tres líneas de retardo $i$ . El retardo es inversamente proporcional a la velocidad de reloj del circuito.

```math
F_p = \frac{F}{n_p},\quad n_p \in \{478,\ 451,\ \dots,\ 253\},\qquad
d_i(t) = \frac{5.2\ \text{ms}}{1 + 0.40\sin(2\pi f_i t + 2\pi i/3) + 0.021\sin(2\pi g_i t + 2\pi i/3)}
```

La ondulación lenta es distinta en cada línea ($f_i$ = 0.65, 0.56 y 0.71 Hz), igual que la rápida ($g_i$ = 5.9, 6.3 y 5.4 Hz), y el retardo central de cada línea deriva muy despacio dentro de ±0.9 ms. En el circuito real las tres líneas comparten la misma ondulación, pero así el mismo dibujo volvería cada 1.6 segundos, de modo que se hicieron distintas a propósito. Las líneas primera y segunda salen por la izquierda, y la segunda y la tercera, por la derecha.

Las fases de las ondulaciones y de las derivas se fijan siempre a partir del tiempo de la canción, así que un mismo punto suena igual se empiece a reproducir donde se empiece. En lugar de números aleatorios se usan valores fijos elegidos según la canción y el orden de las notas.

#### (26) Síntesis de los kits de batería

En los tres kits de la 1.27.0 solo cambia la tabla de instrumentos (tamaño, grosor, material y con qué se golpean); el camino de cálculo es el mismo. Todas las unidades son metros, kilogramos, segundos y newtons.

| Instrumento | Kit de rock | Kit ligero | Kit de escobillas |
|---|---|---|---|
| Bombo | 22 pulgadas, parche frontal con agujero, maza dura, 55 Hz | 20 pulgadas, maza de fieltro, 54 Hz | 18 pulgadas, maza de fieltro blando, 72 Hz |
| Caja | 14 × 6.5 pulgadas, baqueta de madera (5B), 191 Hz | 14 × 5 pulgadas, baqueta fina (7A), 196 Hz | La caja del kit ligero con la bordonera más floja, escobillas de alambre |
| Toms (agudo · medio · grave) | 195 · 150 · 98 Hz | 225 · 172 · 125 Hz | 240 · 185 · 135 Hz |
| Hi-hat | 14 pulgadas, en el borde con el hombro de la baqueta | 14 pulgadas, dos platos delgados, con la punta de la baqueta | Los dos platos del kit ligero, con escobillas |
| Ride | 20 pulgadas, 1.6 mm de grosor | 20 pulgadas, 1.4 mm | 20 pulgadas, 1.2 mm |
| Crash | 18 pulgadas | 16 pulgadas | 16 pulgadas, con el mango de la escobilla |

**Los dos kits electrónicos (1.28.0).** No se calculan parches ni platillos, sino los circuitos de una caja de ritmos. En el sonido redondo, el bombo, los toms y el cuerpo de la caja son circuitos resonantes que, excitados por un impulso corto (1 ms), siguen sonando solos, y el hi-hat y los platillos salen de sumar seis osciladores de onda rectangular que nunca se detienen (205~800 Hz) y dejar pasar solo los armónicos altos. En el sonido duro, el bombo y los toms son un oscilador que vuelve a empezar en cada golpe y cuya altura cae deprisa (bombo, 178 → 54 Hz), y los sonidos metálicos, osciladores multiplicados de dos en dos y ruido. Las palmadas abren y cierran un ruido cuatro veces, con unos 10 ms de separación, y le añaden una resonancia corta. El hi-hat, la caja y las palmadas rotan entre cuatro variantes y los platillos entre dos; el bombo y los toms, como en una máquina, suenan siempre igual.

**Un golpe** se obtiene integrando el choque entre lo que golpea (baqueta, maza o escobilla) y el instrumento. Lo que golpea es una masa con un muelle de contacto, y la fuerza $F$ , que depende de la profundidad de compresión $\delta$ , empuja todos los modos $j$ del instrumento. La intensidad $v$ cambia una sola cosa: la velocidad con que llega. En los tambores, cuanto más fuerte es el golpe, más breve es el contacto y más brillante el sonido, y ese cambio nace del contacto, no de un filtro añadido aparte.

```math
F = K\,\delta^{\alpha}(1 + \mu\,\dot\delta),\qquad \ddot q_j + 2\alpha_j \dot q_j + \omega_j^2 q_j = \varphi_j F(t),\qquad u = u_0 + (u_1 - u_0)\,v^{1.5}
```

**Tambores.** Los modos del parche siguen los ceros de Bessel $j_{mn}$ de una membrana circular, y el peso del aire a ambos lados baja la frecuencia de los modos graves ($a$ radio, $T$ tensión, $\sigma$ densidad superficial, $\rho$ densidad del aire). Los 56 primeros se resuelven uno a uno; los que están por encima, muy apretados, se extraen de la ley de densidad modal. En el modo más grave se resuelven juntos los dos parches y el aire del interior del casco, y se separan el modo en que los dos parches se mueven en el mismo sentido (la altura del tambor) y el modo en que se mueven en sentidos opuestos. Cuanto mayor es la amplitud, más sube la tensión del parche, y por eso la altura empieza alta y luego baja.

```math
f_{mn} = \frac{j_{mn}}{2\pi a}\sqrt{\frac{T}{\sigma}}\Big/\sqrt{1 + \frac{2\rho a}{\sigma j_{mn}}}
```

La bordonera de la caja son diez masas con muelle, y su sonido lo produce la fuerza con que vuelven a chocar contra el parche inferior después de que este las lance. En cada choque el punto de contacto es otro y la respuesta también, así que el sonido de la bordonera no adquiere una altura definida. Desde la 1.28.0, el rimshot, el rim click y las dos baquetas golpeadas entre sí se hacen con valores medidos en dos golpes reales de cada uno, tomados de grabaciones públicas. Cada golpe se mide como 64~68 resonancias que se apagan (altura, decaimiento y volumen) y ruido en ocho bandas, y con esos valores se calcula de nuevo el sonido (no se incluye ninguna grabación). Las grabaciones medidas son Virtuosity Drums (CC0) para el rimshot y el rim click, y FluidR3 GM (Frank Wen, MIT) para las baquetas. El toque con escobilla es el sonido de 90 alambres que llegan repartidos a lo largo de 4–11 ms, y el barrido, el de un rozamiento que empuja el parche sin parar.

**Platillos.** Los modos de una lámina de bronce no se oyen uno a uno, sino por su densidad. El número de modos de una lámina de diámetro $d$ y grosor $h$ lo fijan su superficie $S = \pi d^2/4$ y la frecuencia de anillo $f_R$ de la lámina curvada; se usan todos, sin descartar ninguno: en el kit de rock, unos 980 en el ride, unos 1,200 en el crash y unos 1,000 en los dos platos del hi-hat ($c_L$ es la velocidad de las ondas en el bronce).

```math
N(f) = \frac{\sqrt3\,S}{h\,c_L}\sqrt{f^2 - f_R^2}\qquad (f > f_R)
```

Al golpear fuerte una lámina delgada, esta se estira y los modos se pasan energía unos a otros. Se resuelve la ecuación que describe cómo la energía $E_b$ de cada banda de 1/3 de octava pasa a la banda superior, y así el crash se abre hacia los agudos a lo largo de decenas a cientos de ms. La rapidez de ese paso, $r_b$ , es proporcional al cuadrado de la amplitud e inversamente proporcional al cuadrado del grosor, de modo que, con la misma ecuación, un ride grueso apenas produce ese "fsss".

```math
\frac{dE_b}{dt} = -(2\alpha_b + r_b)\,E_b + r_{b-1}E_{b-1}
```

En el hi-hat hay un choque cada vez que el movimiento del borde del plato superior alcanza el inferior. Cerrado, los platos están apretados y solo se separan y vuelven a tocarse con un golpe fuerte; abierto, hay un hueco y chocan una y otra vez mientras vibran; con el pedal, los dos platos se van tocando por zonas alrededor del borde y se añade el sonido del aire que sale de entre ellos.

Las constantes físicas, como el amortiguamiento de los modos o la dureza de lo que golpea, se ajustaron a valores medidos en golpes de batería reales (no se incluye ningún sonido). Las cuatro variantes de cada golpe son el mismo instrumento golpeado en un punto y con una velocidad ligeramente distintos. El cálculo tarda, a 48 kHz, 46 ms como máximo en los platillos y 33 ms como máximo en los tambores. Con `DRUM.real` desactivado, el resultado es idéntico a la batería de la 1.26.7 muestra a muestra.

#### (27) La púa y la longitud vibrante de la cuerda

Hay dos puntos que actúan sobre la cuerda. El dedo que pisa el traste fija la longitud vibrante $L$ , y el punto en que toca la púa divide esa longitud en dos. La 1.27.0 calcula las diferencias de sonido a partir de esos dos puntos.

**La púa.** La punta de una púa de grosor $h$ es una lámina elástica que sobresale $\ell$ de los dedos, así que su rigidez $k_P$ crece con el cubo del grosor. La rigidez con que resiste la cuerda, $k_S$ , depende de la tensión $T$ y de la posición relativa del ataque $\beta$ . $f_\text{flap}$ es la frecuencia a la que vibra por sí sola la púa una vez que se suelta ($E$ módulo de Young, $\rho$ densidad).

```math
k_P = \frac{E h^3}{4\ell^2},\qquad k_S = \frac{T}{L\,\beta(1-\beta)},\qquad f_\text{flap} = 1.14\,\frac{h}{\ell^2}\sqrt{\frac{E}{12\rho}}
```

Se resuelve en el tiempo la fuerza mientras la mano cruza la cuerda y se obtienen la energía que recibe la cuerda, la energía que queda en la púa y sale como "chac", el tiempo que la púa está en contacto con la cuerda y lo brusco que es el momento en que la suelta. En la 6.ª cuerda de la guitarra acústica, con un rasgueo de fuerza normal, los valores son estos.

| Grosor | Rigidez de la púa ÷ la de la cuerda | Energía que recibe la cuerda (respecto de 0.60 mm) | Energía que queda en la púa ÷ energía de la cuerda | Frecuencia a la que vibra la púa |
|---|---|---|---|---|
| 0.38 mm | 0.32 | −6.9 dB | +4.9 dB | 2.8 kHz |
| 0.46 mm | 0.57 | −3.5 dB | +2.2 dB | 3.4 kHz |
| 0.50 mm | 0.73 | −2.3 dB | +1.0 dB | 3.7 kHz |
| 0.60 mm | 1.26 | 0 dB | −1.6 dB | 4.5 kHz |
| 0.73 mm | 2.26 | +1.7 dB | −4.4 dB | 5.4 kHz |
| 0.80 mm | 2.98 | +2.3 dB | −5.6 dB | 6.0 kHz |

En la guitarra acústica se toma como sonido de la 1.26.7 el de un rasgueo con púa de 0.60 mm en la posición 0.14, y a la cuerda solo se le aplica la diferencia con ese ataque. Aunque cambie el grosor, el volumen percibido de cada nota se iguala al de la 1.26.7 teniendo en cuenta la respuesta del cuerpo y la ponderación K, así que lo que cambia no es el volumen, sino el timbre. Los rasgueos hacia abajo y hacia arriba difieren en la inclinación de la púa y en cuánto se hunde entre las cuerdas, y cuando se encadenan rasgueos en el mismo sentido se alternan dos variantes con la mano un poco distinta.

En la guitarra eléctrica la referencia es 0.90 mm. Incluso la púa más fina, la de 0.50 mm, es unas cinco veces más rígida que la cuerda, así que entre 0.50 y 1.50 mm la energía de la cuerda varía menos de 3 dB; desde 1.00 mm se considera que la púa es puntiaguda, y la suelta es más brusca. La energía que recibe la cuerda cambia el nivel que entra en el amplificador, de modo que con una púa fina o un ataque suave hay menos distorsión. Hasta la 1.26.7 la fuerza solo cambiaba el volumen; desde la 1.27.0 cambia también el timbre. La pastilla magnética no capta el sonido que la púa emite al aire, así que ese sonido no se incluye.

**La longitud vibrante.** Al pisar el traste $n$ , la longitud vibrante es $L_0 2^{-n/12}$ , mientras que la mano que ataca sigue en su sitio, a una distancia $D$ del puente. Por eso la posición relativa del ataque y la inarmonicidad cambian con cada traste así.

```math
\beta = \frac{D}{L_0}\,2^{n/12},\qquad B = B_0\cdot 2^{n/6}
```

En la guitarra acústica ($L_0$ = 64.5 cm), al atacar a 8.5 cm del puente, $\beta$ es 0.13 con la cuerda al aire y 0.26 en el traste 12. La inarmonicidad se introduce con dos etapas de filtro paso todo dentro de la línea de retardo de la guitarra acústica, de modo que los armónicos de la cuerda rígida se van separando hacia arriba (la altura de la fundamental no cambia). Si la misma nota se toca en la siguiente cuerda más grave, en un traste más alto, el tiempo de decaimiento se multiplica por 0.88. Un E4 tocado en las cuerdas 1.ª, 2.ª, 3.ª y 4.ª queda, al cabo de 1 segundo, a 0 · −2.7 · −5.4 · −7.8 dB (en la 1.26.7 las diferencias no pasaban de ±0.6 dB). En la guitarra eléctrica, los armónicos agudos de las notas pisadas se apagan 1.35 veces más rápido por cada 5 trastes; el punto de ataque está a 12.5 cm con sonido limpio, 9.8 cm con crunch y 8.5 cm con high gain, y en los tramos con muchos palm mutes o con repeticiones rápidas se acerca 1–2 cm al puente. En las notas con palm mute es la palma apoyada en el puente la que determina la posición, así que se conserva el "tum" de la 1.26.7.

#### (28) Escucha y síntesis del bajo

**Escucha.** No se mide ninguna señal nueva. De la lista de sonidos graves creada al buscar los acordes se sacan como candidatas, en cada casilla de medio pulso, las notas que suenan junto con sus armónicos, y Viterbi elige el camino de menor coste que las une en una sola línea. Después se vuelven a medir la altura y la octava de cada nota dentro de su propia duración, y se buscan los puntos en que la cuerda se vuelve a pulsar y en que el sonido se corta. Una cuerda que sonaba y se vuelve a pulsar se reconoce porque la vibración de cada armónico se sale de la fase que llevaba. El bombo no se cuenta como bajo porque no tiene armónicos. En los compases en los que se sigue el original, solo hay notas donde el original las pulsa.

**Síntesis.** El nivel del armónico $n$ de la cuerda depende del punto en que se pulsa y del punto en que la capta la pastilla. Si $L$ es la longitud vibrante y $x_p$ , $x_u$ son las distancias de esos dos puntos al puente, sigue la proporción siguiente, y el grosor de la cuerda y la blandura del dedo o de la púa restan además armónicos altos.

```math
c_n \propto \frac{1}{n}\,\left|\sin\frac{n\pi x_p}{L}\right|\,\left|\sin\frac{n\pi x_u}{L}\right|
```

En el slap se integra el choque contra los trastes de la cuerda golpeada por el pulgar; en el sintetizador, un filtro paso bajo recorta dos ondas en diente de sierra y una cuadrada una octava más grave. Una misma nota rota entre siete versiones algo distintas cada vez que se pulsa. En los cinco sonidos, la altura tiene menos de 5 cent de error.

#### (29) Síntesis del violín y afinación justa

Las cerdas del arco se pegan a la cuerda y resbalan. Cuando la diferencia entre la velocidad del arco $v_b$ y la de la cuerda $v$ es 0, están pegadas; cuanto mayor es la diferencia, menor es el rozamiento. En cada muestra, la aplicación halla el punto en que se cruzan la curva del rozamiento y la onda de la cuerda.

```math
F = 2Z\,(v - v_h),\qquad |F| \le F_N\,\mu(v - v_b)
```

$F_N$ es la fuerza con que aprieta el arco, $Z$ la impedancia de la cuerda y $v_h$ la velocidad que crean las ondas que vuelven de los dos extremos de la cuerda. Cada violinista tiene cuatro cuerdas y una caja de resonancia, y las ligaduras, los cambios de arco, los cambios de posición y los pizzicatos ocurren dentro de un único cálculo sin cortes. En la sección se calculan por separado cuatro violines primeros y cuatro segundos. Desde la 1.28.1, ese número no depende de lo rápido que sea el dispositivo.

La fundamental del acorde se pone a la altura del piano (con su afinación estirada incluida), y las demás notas se ajustan a ella en proporciones de números enteros sencillos. Las diferencias con el temperamento igual son las siguientes. Una nota que se mantiene mientras cambia el acorde pasa a su nueva altura a lo largo de 0.2 segundos.

| Intervalo con la fundamental | Proporción de frecuencias | Diferencia con el temperamento igual |
|---|---|---|
| Tercera menor | 6:5 | +15.6 cent |
| Tercera mayor | 5:4 | −13.7 cent |
| Cuarta justa | 4:3 | −2.0 cent |
| Quinta justa | 3:2 | +2.0 cent |

Con los interruptores (`GUITAR.pick`, `ELECTRIC.pick`, `ELECTRIC.place`) desactivados, las dos guitarras son idénticas a la 1.26.7 muestra a muestra.

### 4-2. El mundo físico

#### Sonido, altura y temperamento igual

El sonido es una vibración de la presión del aire, y la altura es la frecuencia de esa vibración. El temperamento igual de 12 notas divide una octava (el doble de frecuencia) en 12 razones iguales.

```math
f(m) = 440 \cdot 2^{(m - 69)/12}\ \text{Hz},\qquad
m(f) = 69 + 12\log_2\,\frac{f}{440},\qquad
\text{cent}(f_1, f_2) = 1200\log_2\,\frac{f_1}{f_2}
```

El hecho de que una octava sea el doble de frecuencia es el fundamento para plegar las notas en 12 casillas (croma). La nota de referencia de una grabación a menudo se aparta de 440 Hz por la velocidad de la cinta en grabaciones antiguas, la afinación de los instrumentos o una afinación intencionada. Por ejemplo, +18 cent equivale a $440 \cdot 2^{0.18/12} \approx 444.6$ Hz.

#### Armónicos

La vibración de una cuerda o de un tubo produce a la vez componentes (armónicos) en múltiplos enteros $h f_0$ de la frecuencia fundamental $f_0$ . La distancia de un armónico respecto a la fundamental es de $12\log_2\, h$ semitonos.

| Armónico $h$ | Distancia en semitonos | Nota temperada más cercana | Diferencia | Peso en la plantilla |
|---|---|---|---|---|
| 1 | 0 | 0 (la misma nota) | 0 cent | 1 |
| 2 | 12.00 | 12 (octava) | 0 cent | 0.6 |
| 3 | 19.02 | 19 (quinta sobre la octava) | +2.0 cent | 0.36 |
| 4 | 24.00 | 24 (dos octavas) | 0 cent | 0.216 |
| 5 | 27.86 | 28 (tercera mayor sobre dos octavas) | −13.7 cent | 0.13 |
| 6 | 31.02 | 31 (quinta sobre dos octavas) | +2.0 cent | 0.078 |
| 7 | 33.69 | 34 | −31.2 cent | No se usa |

El 7.º armónico se aparta 31 cent del temperamento igual y caería por error en la casilla de otra nota, así que se ha excluido de la plantilla. Incluir los armónicos en el modelo tiene un gran efecto. Aunque solo se toque la tríada de C mayor (C, E, G), el 3.er armónico de E es B y el de G es D, de modo que, si se ignoran los armónicos, parece Cmaj7 o Cadd9. En la tríada menor Cm, el 5.º armónico de C produce un E (tercera mayor), y parece inclinarse hacia el modo mayor. La comparación solo es justa si la plantilla incluye también estos componentes.

#### Bandas de frecuencia por instrumento

| Sonido | Banda principal | Característica física | Uso en el análisis |
|---|---|---|---|
| Bombo | Aprox. 40–100 Hz | Golpe grave corto cuya altura desciende rápido | Flujo de graves → pulso, evidencia del primer tiempo |
| Bajo | Aprox. 41 Hz (E1)–400 Hz | Armónicos enteros, sostenido largo | Croma del bajo → inversiones (acordes con barra) |
| Caja | Cuerpo aprox. 150–250 Hz, ruido de la bordonera aprox. 2–10 kHz | Ruido en una banda ancha | Subida simultánea de medios y agudos → backbeat |
| Hi-hat | Aprox. 5–15 kHz | Ruido metálico | Flujo de agudos (con menos peso en la detección del pulso) |
| Piano, guitarra, voz | Fundamental aprox. 80 Hz–1 kHz, armónicos de varios kHz | Armónicos enteros | Croma de agudos → acordes |

#### El compromiso entre tiempo y frecuencia

La resolución en frecuencia de una ventana de longitud $T$ es aproximadamente $1/T$ , y el límite teórico inferior es $\Delta t\,\Delta f \ge 1/(4\pi)$ (con igualdad para la ventana gaussiana). En cambio, la separación entre semitonos es proporcional a la frecuencia.

```math
\Delta f_\text{semitone}(f) = f\,(2^{1/12} - 1) \approx 0.0595\,f
```

En la nota más grave del bajo, E1 (41.2 Hz), la separación entre semitonos es de solo 2.45 Hz, así que para distinguirlos hace falta $T \gtrsim 1/2.45 \approx 0.41$ segundos. En A2 (110 Hz) es de 6.5 Hz y en A4 (440 Hz) de 26.2 Hz, con mucho más margen. Por eso se usa una ventana distinta para cada uso.

| Uso | Frecuencia de muestreo | Ventana | Longitud de ventana | Salto | Separación entre casillas |
|---|---|---|---|---|---|
| Ritmo (ataques) | 22,050 Hz | 1024 | 46.4 ms | 11.6 ms | 21.5 Hz |
| Agudos (acordes) | 11,025 Hz | 2048 | 185.8 ms | 23.2 ms | 5.38 Hz |
| Bajo, afinación | 11,025 Hz | 4096 | 371.5 ms | 46.4 ms | 2.69 Hz |

La ventana del bajo se queda algo por debajo de 0.41 segundos, pero como normalmente suena una sola nota de bajo a la vez, se compensa estimando la posición del pico con interpolación parabólica logarítmica, con mucha más precisión que la separación entre casillas.

#### Muestreo y aliasing

Con una frecuencia de muestreo $f_s$ no se pueden representar componentes por encima de $f_s/2$ (frecuencia de Nyquist), y si se reduce sin más, los componentes altos se pliegan hacia frecuencias bajas (aliasing). Por eso el remuestreador hace a la vez de filtro paso bajo que corta en el 92 % de la nueva frecuencia de Nyquist. La señal de 22,050 Hz conserva hasta unos 10.1 kHz e incluye la banda del hi-hat (2.5–10 kHz), y la señal de 11,025 Hz conserva hasta unos 5.07 kHz e incluye el rango de picos de agudos (hasta 4.2 kHz). Como la información necesaria está por debajo de esos límites, reducir el número de muestras permite rebajar mucho el cálculo.

#### Volumen, reverberación y logaritmos

- La percepción humana del volumen es aproximadamente logarítmica (ley de Weber–Fechner), así que se trabaja en decibelios, $L = 20\log_{10}(A/A_\text{ref})$ . Los tramos con sonido se definieron como −38 dB o más respecto a las partes fuertes.
- Si el espectro se comprime con $\ln(1 + \lambda|X|)$ , se revela el **cambio relativo** más que la magnitud absoluta, de modo que tanto un rasgueo suave de guitarra como un bombo fuerte se detectan como ataques.
- Incluso después de que una nota se detenga, la reverberación de la sala hace que la energía permanezca decayendo durante cientos de ms. Como el flujo solo suma **los aumentos** (rectificación de media onda), el decaimiento de la reverberación no genera ataques falsos. En la cola de reverberación del final de la canción no se añaden pulsos a la fuerza.

#### La percepción humana

- **Tempo preferido**: se sabe que los tempos en los que las personas cuentan el pulso con comodidad se concentran en torno a 120 BPM (Moelants, 2002). Este programa, teniendo en cuenta las baladas lentas, usa una distribución de preferencia centrada algo más abajo, en 110 BPM, con una anchura de una octava.
- **Ambigüedad del nivel de pulso**: en la música existen físicamente periodos en los niveles de corchea, negra y blanca. Cuál de ellos se percibe como "pulso" es una cuestión de percepción, y puede que no haya una única respuesta correcta. Por eso existen los botones de corrección.
- **Sensibilidad temporal**: se sabe que los intérpretes experimentados perciben desfases de unos pocos ms a varias decenas de ms. El objetivo de error se fijó en ±10 ms, y el error medio medido ronda 1 ms (4-6).

#### Las cuerdas del piano

Son los fenómenos físicos que imita la síntesis de piano (v2 de 1.12.0) de la interpretación de acordes.

| Fenómeno | Física | En la síntesis |
|---|---|---|
| Inarmonicidad | Por la rigidez a flexión de las cuerdas de acero, cuanto más alto es el armónico, más se eleva por encima del múltiplo entero. $B = \pi^3 E d^4 / (64 T L^2)$ ( $E$ módulo de Young, $d$ diámetro, $T$ tensión, $L$ longitud) | $f_k = k f_0\sqrt{1 + Bk^2}$, $B$ aumenta en el registro agudo. Desde la 1.27.0, $B$ se calcula a partir de la longitud, el calibre y la tensión fijados para cada nota |
| Posición de golpe | Si el martillo golpea la cuerda a aproximadamente 1/7–1/9 de su longitud, los armónicos que tienen un nodo (punto inmóvil) en ese punto apenas suenan | $\lvert\sin(\pi k x_h)\rvert$ , $x_h = 0.122$ (desde la 1.27.0, 0.119 hasta A3 y una bajada gradual hasta 0.065 en la nota más aguda) |
| Fieltro del martillo | El fieltro blando hace un contacto breve y filtra los componentes muy agudos | $1/(1 + (f_k/f_c)^{2.6})$ |
| Doble decaimiento | Las varias cuerdas de una nota intercambian energía a través del puente: al principio decae rápido y después permanece mucho tiempo | Sonido inmediato 60 %, resonancia 40 % |
| Batimientos | Las cuerdas de una nota están afinadas con diferencias de alrededor de 1 cent, y el sonido ondula despacio | Hasta el armónico 24.º se sintetiza con 2–3 cuerdas (±1.6 cent con un número aleatorio fijo por nota), y las cuerdas de un mismo armónico arrancan con la misma fase para que se desfasen poco a poco |
| Decaimiento por armónico | Cuanto más alto es el armónico, antes pierde energía, y el sonido se oscurece con el tiempo | $\tau_k \propto (f_0/f_k)^{0.75}$ |
| Sostenido por registro | Las cuerdas graves son largas y pesadas y suenan más tiempo | Resonancia de la fundamental de 1.2 a 11 segundos |
| Fuerza del martillo | Cuanto más fuerte es el golpe, más breve es el contacto del fieltro y más armónicos agudos quedan (el sonido se vuelve más brillante) | Corte del paso bajo del fieltro $f_c \propto 0.55 + 1.1v$ |
| Tabla armónica | La vibración de la cuerda pasa por el puente y la tabla armónica de madera la irradia al aire. Las numerosas resonancias de la tabla añaden al timbre la resonancia de la madera | Pasa por la respuesta de 160 modos amortiguados entre 70 y 4,500 Hz |
| Apagadores | Al soltar la tecla, el apagador de fieltro presiona la cuerda y el sonido decae rápido. El registro más agudo no tiene apagadores | 70~160 ms según el registro, 0.6 segundos en el más agudo. Desde la 1.28.0, las notas del acorde anterior se apagan con una constante de tiempo de unos 0.2~0.4 segundos, distinta en cada nota |
| Afinación estirada (1.27.0) | Los armónicos de una cuerda rígida quedan por encima de los múltiplos enteros, así que si la octava se afina exactamente al doble, los armónicos que coinciden baten. El afinador ensancha un poco las octavas para que coincidan los armónicos | Respecto de A4: A0 −9.0, C2 −3.6, C6 +2.2, C8 +15.8 cent |
| Estallido inicial (1.27.0) | Durante las primeras decenas de ms tras el golpe, las cuerdas de la nota empujan juntas el puente y suenan mucho más fuerte que lo que sigue | Los primeros 30 ms superan a la resonancia en 11.9 dB en C5~B5 y en 14.7 dB de C6 hacia arriba (12.0 y 15.5 en el real) |
| Tramo no sonoro (1.27.0) | El trozo de cuerda que queda detrás del puente también vibra débilmente (dúplex) | De A3 hacia arriba, 1/2·1/3·1/4 de la longitud vibrante, 34 dB por debajo de ese parcial |
| Cuerdas entorchadas (1.28.0) | En las cuerdas graves, el hilo de cobre enrollado sobre el alma de acero añade peso sin añadir rigidez. Los armónicos quedan bien alineados y una cuerda corta puede dar notas muy graves | Entorchadas solo las veinte teclas de A0~E2; desde F2, cuerdas lisas de acero |
| Sonido del martillo (1.28.0) | Cuanto más aguda es la tecla, más corta y ligera es la cuerda, y más fuerte resulta, en comparación con la nota, el sonido corto del martillo al golpear la cuerda | En los primeros 5 ms queda 11 dB por debajo de la nota en C5 y casi la iguala en C7 |
| Lugar de escucha (1.28.0) | Cerca del piano, los graves llegan casi iguales a los dos oídos y los agudos, distintos | En pianista se reduce la parte lateral de los graves; en público se deja como está |

#### Las cuerdas de la guitarra acústica

Son los fenómenos físicos que imita la síntesis de guitarra acústica (cuerdas de acero).

| Fenómeno | Física | En la síntesis |
|---|---|---|
| Decaimiento de la cuerda pulsada | Al vibrar, la cuerda pierde energía hacia el puente y el aire, y cuanto más agudo es el componente, antes la pierde | Paso bajo en el bucle de la línea de retardo (Karplus-Strong) |
| Afinación | Si la longitud de un periodo no es un número entero de muestras, la nota desafina | Retardo fraccionario con un paso todo de primer orden (error inferior a 0.21 cent) |
| Posición de la púa | Si se pulsa cerca del puente, los armónicos que tienen un nodo en ese punto se debilitan | Peine $x[n] - x[n - 0.14N]$ (desde la 1.27.0, en lugar de 0.14, posición de la mano ÷ longitud vibrante) |
| Fuerza de la púa | Cuanto más fuerte se pulsa, más brillante y fuerte es el sonido | Paso bajo de la excitación de 1.2~9 kHz, 3 capas de intensidad |
| Resonancia del cuerpo | El aire dentro de la caja (unos 100 Hz) y la tapa (unos 200 Hz) refuerzan los graves | Respuesta de 90 modos, realce de 102·205·420 Hz |
| Rasgueo | Hacia abajo, la púa llega primero a las cuerdas graves, y hacia arriba primero a las agudas, con diferencias de pocos ms. Al volver a tocar, la púa apaga brevemente la cuerda | unos 5~9 ms entre cuerdas (1.15.1, según la fuerza), se detiene el sonido anterior de la misma cuerda |
| Grosor de la púa (1.27.0) | La rigidez de la púa es proporcional al cubo del grosor. Si es menos rígida que la cuerda, la púa se dobla y destaca el chasquido con que salta; si es más rígida, empuja la cuerda a fondo y los graves suenan llenos | Seis grosores de 0.38 a 0.80 mm; la fuerza del ataque se resuelve en el tiempo y fija la forma de la excitación y el sonido de la púa |
| Misma nota, otra cuerda (1.27.0) | En un traste alto de una cuerda gruesa la longitud vibrante es menor, los armónicos se separan más y se apagan antes | Tiempo de decaimiento ×0.88 por cada cuerda hacia los graves, $B \propto 1/L^2$ |

#### Retardo y distancia

- El sonido viaja por el aire a unos 343 m/s, por lo que tarda unos 2.9 ms por metro. Si el altavoz está a 3 m, se oye unos 9 ms tarde, pero como la música y el clic salen del mismo altavoz no hay desfase entre ellos.
- La latencia del dispositivo de salida va de unos pocos ms a varias decenas de ms con cable, y con Bluetooth suele ser de 100–300 ms. Como la música, el clic y la interpretación de acordes pasan por el mismo grafo de Web Audio, se retrasan por igual y mantienen su alineación relativa (el breve retardo de anticipación del limitador también afecta igual a los tres); solo la pantalla se corrige con `outputLatency` (desde la 1.27.0, más los 6 ms que añade la protección de salida).
- La sincronización del clic (±50 ms) es un control para ajustarse al gusto del intérprete (por ejemplo, poner el clic ligeramente por delante), más que para corregir errores de alineación.

### 4-3. Arquitectura

#### Composición

```mermaid
flowchart LR
  subgraph UI["Script de UI"]
    LD["Carga<br/>selección de archivo, arrastrar y soltar, decodificación"]
    CT["Controles de corrección y ajustes"]
    RD["Renderizador<br/>tabla de acordes, indicadores, forma de onda"]
    PL["Reproductor y programador"]
    PN["Interpretación de acordes y batería<br/>voicing, síntesis de piano, guitarra acústica, batería, bajo y violín"]
  end
  subgraph EN["Script del motor Engine"]
    AN["analyze"]
    BT["buildTimeline"]
    TX["chartText"]
    DM["drumFeatures<br/>drums"]
    BM["bassPrep, bassLine<br/>stringsVox, stringsPart"]
    GM["genreWindow, genreOf<br/>danceTape, danceBars"]
  end
  LD -->|canales PCM| AN
  AN -->|resultado de análisis A| BT
  CT -->|ajustes| BT
  BT -->|línea de tiempo TL| RD
  BT -->|pulsos, primeros tiempos| PL
  BT -->|segmentos de acordes| PN
  BT --> TX
  LD -->|PCM a la frecuencia original| DM
  AN -->|A| DM
  BT -->|TL| DM
  DM -->|golpes de batería| PN
  LD -->|PCM a la frecuencia original| BM
  BT -->|TL| BM
  BM -->|lista de bajo, partitura de violín| PN
  LD -->|PCM a la frecuencia original| GM
  GM -->|género, puntuación| RD
  PL --> AO["Limitador, salida de AudioContext"]
  PN --> AO
```

#### Estructura del repositorio

```
.
├── chordity.html             toda la aplicación: script del motor + script de la interfaz + estilos (un solo archivo, unos 3.3 MB)
├── information.html          página de ayuda (en coreano): fundamentos de las decisiones, principios y fórmulas del análisis, resultados de verificación (un solo archivo)
├── LICENSE                   condiciones de uso
├── README.md
├── README.{en,ja,zh,fr,es}.md  traducciones del README: English, 日本語, 中文, Français, Español
└── docs/
    ├── DETAILS.md, DETAILS.{en,ja,zh,fr,es}.md  parte 4 del README e historial de las versiones anteriores
    ├── screenshot-desktop.png
    ├── screenshot-mobile.png
    ├── notation-name.png
    ├── notation-camelot.png
    ├── notation-roman.png
    ├── {top-row,elo-window,instruments,instruments-menu,drum-chart,stick-count}.png
    ├── {elo-ring,piano-seat,piano-strings,drum-fill}.svg
    └── signs/                dibujos de los signos de batería (SVG)
```

#### API del motor

El primer `<script>` de `chordity.html` define el objeto global `Engine` (al cargarlo desde Node también se exporta con `module.exports` ). Lo siguiente es una descripción que se usa para desarrollar y verificar este proyecto. Separar el motor y cargarlo en un programa propio constituye una modificación o un uso parcial, y no puede hacerse sin permiso del autor original ([LICENSE](../LICENSE), apartado 2-a).

```js
// buf: AudioBuffer (예: AudioContext.decodeAudioData 결과)
const channels = Array.from({ length: buf.numberOfChannels }, (_, c) => buf.getChannelData(c));

// 무거운 단계: 한 번만
const A = await Engine.analyze(
  { channels, sampleRate: buf.sampleRate },
  (progress, stage) => console.log(Math.round(progress * 100) + '%', stage ?? '')
);

// 가벼운 단계: 설정이 바뀔 때마다
const TL = Engine.buildTimeline(A, { vocab: 'extended', res: 2, slash: true });

console.log(Engine.chartText(TL, { title: '내 노래' }));
// # 내 노래  |  BPM 97.1  |  박자 4/4  |  조성 C 장조
//   1 | C . / . / . / . | G . / . / . / . | ...

// 카멜롯 표기로 내보내기: 조성은 C 장조(8B), 코드는 8B, 9A7 처럼
console.log(Engine.chartText(TL, { title: '내 노래', notation: 'camelot' }));

// 로마 숫자로 내보내기: I, V7/vi, ii65 처럼(자리바꿈 숫자는 이어서 적음)
console.log(Engine.chartText(TL, { title: '내 노래', notation: 'roman' }));
```

**Ajustes** (`Engine.defaultSettings()`)

| Clave | Valor | Predeterminado | Significado |
|---|---|---|---|
| `ops` | Array de `'half'`, `'x2'`, `'d2'`, `'d3'` | `[]` | Aplica en orden las operaciones de corrección de beats |
| `meter` | `'auto'` o un entero | `'auto'` | Pulsos por compás |
| `downShift` | Entero | `0` | Desplazamiento del primer tiempo (positivo = retrasar) |
| `vocab` | `'basic'`, `'standard'`, `'extended'` | `'standard'` | Vocabulario de acordes (la aplicación usa `'extended'` por defecto desde 1.20.0) |
| `res` | `1`, `2`, `4` | `1` | Unidad de cambio de acorde (1 pulso, subpulso: ½ pulso, ⅓ pulso en las canciones en tresillo, subpulso más fino (1.20.0): ¼ pulso, ⅙ pulso en las canciones en tresillo). La aplicación usa `2` por defecto desde 1.20.0 |
| `slash` | Verdadero, falso | `true` | Notación del bajo (inversiones) |

Campos principales del **resultado del análisis `A`**

| Campo | Contenido |
|---|---|
| `duration`, `sampleRate` | Duración original (segundos), frecuencia de muestreo original |
| `fl`, `fm`, `fh`, `rms`, `O` | Flujo de graves, medios y agudos, volumen, envolvente de ataques (por fotograma rítmico) |
| `nov`, `S`, `drum` | Cambio armónico, acento del pulso, curvas de bombo y caja |
| `audible`, `startT`, `endT` | Tramos con sonido |
| `harm` | `tuning` (semitonos), cromas `treble` y `bass` con sus saltos |
| `tempo` | `bpm`, `tau`, candidatos principales `cands` |
| `beats` | Instantes de los beats automáticos (segundos) |
| `phase`, `level` | Valores de decisión y fundamentos de la verificación de fase y de nivel de pulso |
| `level43` | Comprobación del nivel de pulso 4:3 y 3:2: `triple` (si el pulso parecía dividirse en tres), `applied`, si parecía ternario `curBpm` y los valores de decisión por candidato `alts`, y si se cambió `ratio` (4/3 = más lento, 2/3 = más rápido), `toBpm`, `flip` (desplazamiento de medio pulso) |
| `elapsed` | Tiempo de análisis (segundos) |

Campos principales de la **línea de tiempo `TL`**

| Campo | Contenido |
|---|---|
| `empty` | Si no se pudo crear la tabla por falta de beats |
| `beats`, `pos`, `barOfBeat` | Instantes de los beats, posición dentro del compás (0 es el primer tiempo), compás al que pertenece el beat |
| `bars[]` | `num`, `pickup`, `t0`, `t1`, `startBeat`, `nBeats`, `events[]` |
| `events[]` | `off`, `dur` (en pulsos), `tied`, `pcs` (notas del acorde, 0 = C), `bassPc` (bajo que se toca), `label` (`root`, `base`, `ext`, `bass`, `text`, `ascii`, `nc`, `cam`: Camelot `code`·`ext`·`text`·`ascii`, `rn`: números romanos `acc`·`num`·`qual`·`fig`·`sus`·`sec`·`text`·`ascii`) |
| `res`, `subRes` | Resolución real de las ranuras de acordes (1, 2, 3: 3 si `settings.res` es 2 y la canción está en tresillo), resolución al elegir el subpulso (2 o 3) Desde 1.20.0, 4 o 6 si `settings.res` es 4. |
| `bpm` | Tempo calculado con la mediana de los intervalos entre beats |
| `meter` | `m`, `triple`, `label` (p. ej., `4/4`, `12/8`), `contrast`, `alt` |
| `key` | Tonalidad inicial: `tonic`, `mode`, `score`, `name` (p. ej., `E♭ 장조`; `장조` = mayor) |
| `keys[]` | Tramos tonales: `name`, `cam` (código Camelot), `tonic`, `mode`, `startBeat`, `barNum` (número de compás), `beat` (en qué pulso), `t0` (segundos) |

#### Los tres relojes

| Reloj | Referencia | Dónde se usa |
|---|---|---|
| Tiempo de muestras | Número de muestra del búfer decodificado ÷ frecuencia de muestreo | Análisis, todos los instantes de beats (segundos) |
| Reloj de audio | `AudioContext.currentTime` | Reproducción de la música y programación de clics |
| Reloj de pantalla | `requestAnimationFrame` | Recuadro del acorde actual y ampliación del nombre, indicadores, posición de reproducción, pulsos que faltan para el siguiente acorde (1.26.0) |

Los instantes de los beats se calculan en tiempo de muestras y se trasladan al reloj de audio con la fórmula de (15) en 4-1. Como el búfer de reproducción y la señal de análisis proceden del mismo resultado de decodificación y el retardo del remuestreador es 0, no hay desfase entre ambos ejes temporales.

**Recuadro del acorde actual y ampliación del nombre (1.10.1).** En cada fotograma del reloj de pantalla, se busca el acorde dentro del compás a partir del pulso que contiene la posición de reproducción y de la posición dentro de ese pulso (proporción respecto a la duración del pulso). Durante la reproducción, a la posición se le resta la latencia de salida, pero sin que quede antes del punto donde empezó la reproducción, para que justo después de mover la posición no aparezca brevemente el acorde anterior. La unidad de acorde es un acorde tocado de nuevo (letra negra, `N.C.`) más los acordes grises mantenidos que le siguen, y puede continuar a través de compases. La pantalla solo se actualiza cuando cambia la unidad. El primer nombre se agranda en 0,1 segundos (transición CSS; al salir se reduce a lo largo de 0,7 segundos), y el factor de escala no supera 1.3 (1.15 en compases de dos líneas) y se fija por debajo de espacio restante hasta el siguiente nombre ÷ anchura del nombre, para que el nombre ampliado no toque al vecino. El eje de ampliación es el lado izquierdo del nombre (se mantiene la posición del pulso), y la altura es el 45 % en compases de una línea (entre las píldoras de la línea superior y las barras diagonales que se alargan durante la reproducción) y el borde superior en compases de dos líneas. Hay un recuadro de rotulador por cada línea de la tabla y, en cada línea que abarca la unidad, cubre desde 7px antes del primer nombre (el borde izquierdo de la línea si continúa desde la línea anterior) hasta 2px antes del nombre del acorde siguiente (si es el final del compás, justo antes de la barra de compás; al final de la canción, antes de la doble barra; si continúa en la línea siguiente, el borde derecho de la línea). Cada uno de los dos extremos $x$ del recuadro va hacia su objetivo $x^\ast$ siguiendo un oscilador amortiguado $\ddot x = \omega^2 (x^\ast - x) - 2\zeta\omega\dot x$ . El extremo que avanza, con $\omega = 24\ \mathrm{rad/s},\ \zeta = 0.42$ , sobrepasa el objetivo alrededor de un 23 % y vuelve; el extremo opuesto, con $\omega = 16\ \mathrm{rad/s},\ \zeta = 1$ (amortiguamiento crítico), lo sigue sin sobrepasarlo y se detiene hacia los 0,6 segundos. Como el extremo que sigue no sobrepasa, los dos extremos no se cruzan aunque se pase a un acorde corto. El recuadro de una línea nueva brota desde el inicio del acorde, y el de una línea que la unidad abandona se contrae hacia el lado de avance mientras se desvanece y desaparece cuando se juntan sus extremos. Al pasar el final de la canción se contrae hacia delante. Justo después de redibujar la tabla (cambio de notación o de ancho de pantalla) y con el ajuste de reducción de movimiento, el recuadro y el nombre van directamente a su sitio. Dentro del recuadro, el relleno de progreso (naranja) va desde el extremo izquierdo del fragmento hasta la posición de reproducción. La x de la posición de reproducción es el punto que divide las posiciones de pulso (posiciones de las barras diagonales) de ese compás según la posición dentro del pulso (proporción respecto a la duración del pulso) (1.10.2), y si la unidad viene de la línea anterior, el fragmento de la línea anterior se llena por completo. El relleno se dibuja en coordenadas del recuadro, de modo que su extremo permanece en la posición de reproducción mientras el recuadro se mueve como un muelle. El color del recuadro es `#ffed85` en el tema claro y `#4b4219` en el oscuro, y el relleno es `#ffc061` en el claro y `#5e3110` en el oscuro; incluido el gris de los acordes grises y de `N.C.` (claro `#4e5662`, oscuro `#aab1bb`), todo se lee con un contraste de 4.5:1 o más sobre el relleno, el recuadro o la superficie de la tabla. Por eso no se cambia el color del texto mientras el recuadro se mueve ni en compases de dos líneas donde el nombre es más largo que el recuadro. Desde la 1.26.0, ese mismo paso por fotograma calcula también los pulsos que faltan, mostrados junto a "Siguiente" arriba: ⌈posición en pulsos donde empieza el siguiente acorde − pulso actual⌉ (un acorde que empieza en medio pulso o en un cuarto de pulso cuenta como 1 dentro de ese pulso, antes del primer pulso se cuenta con el primer intervalo entre pulsos, y el texto solo cambia cuando cambia el valor). Los dígitos en doble círculo ⓵–⓾ del tema claro y los dígitos en círculo negro ❶–❿ del tema oscuro están ambos en la página y el CSS muestra solo uno según el tema, de modo que al cambiar de tema cambian al instante; el número se oculta cuando el siguiente acorde está a más de 10 pulsos o no lo hay. `tests/e2e-left.js` (incluido en `npm run test:ui`) comprueba el número y el aria-label en 32 posiciones, tres estados de tema, la cuenta atrás de uno en uno por pulso durante 9 s de reproducción y que no haya desbordamiento horizontal a 360 y 390 px (134 comprobaciones).

#### Grafo de audio

```mermaid
flowchart LR
  M["Búfer de música"] --> GM["Volumen de música"]
  C["Búfer de clic"] --> GC["Volumen de clic"]
  P["Notas de piano<br/>intensidad y panorama por nota"] --> PB["Bus de piano"] --> SB["Respuesta de la tabla armónica"]
  PN["Sonidos del pedal<br/>en los cambios de acorde, −20/−26 dB bajo las notas"] --> PB
  PB --> RS["Cuerdas simpáticas<br/>88 cuerdas, ×0.01"] --> SB
  SB --> MP["Ganancia de compensación ×1.15<br/>1.28.0 lugar de escucha (solo izquierda y derecha)"]
  SB --> RP["Reverberación de sala de conciertos<br/>RT60 2.3 s (medios)"] --> WP["Cantidad de reverberación 0.24"] --> MP
  K["Notas de sintetizador y pad (1.27.0)<br/>tabla de diente de sierra, filtro, intensidad y panorama por nota"] --> KB["Bus del sonido de teclado<br/>chorus en el sintetizador, ensemble en el pad"] --> MK["Nivel ajustado"]
  KB --> RK["Reverberación de sala de ensayo<br/>la misma sala que la batería"] --> WK["Cantidad de reverberación sintetizador −11, pad −9 dB"] --> MK
  G["Notas de guitarra acústica<br/>intensidad, púa, cuerda y traste (1.27.0) y panorama por rasgueo"] --> GB["Bus de guitarra acústica"] --> BD["Respuesta del cuerpo"]
  BD --> MG["Ganancia de compensación ×1.58"]
  BD --> RG["Cuerdas simpáticas<br/>6 cuerdas al aire, afinadas al tono de referencia"] --> WG["Cantidad de resonancia 0.03"] --> MG
  E["Tomas de guitarra eléctrica<br/>dos tomas pasadas por el amplificador, panorama ±0.8"] --> EB["Bus de guitarra eléctrica"] --> CB["Respuesta del gabinete<br/>cuerdas entorchadas (1.26.7): corte bajo 80 Hz, 115 Hz +6.5 dB, 300 Hz −2.5 dB"]
  CB --> ME["Ganancia de compensación 2.335 (2.94 hasta la 1.27.1)<br/>reverberación −2.9 dB, cuerdas entorchadas −1.89 dB"]
  CB --> RE["Reverberación de sala de ensayo (1.26.7)<br/>la misma sala que la batería"] --> WE["Cantidad de reverberación −6 dB"] --> ME
  D["Golpes de batería<br/>capa de intensidad y variante, nivel por tipo, panorama"] --> DB["Bus de batería"]
  DB --> MD["Ganancia de compensación por kit (1.27.0)<br/>rock 5.97, ligero 8.18, escobillas 9.09"]
  DB --> RD["Reverberación de sala de ensayo (1.26.6)<br/>8×6×3 m, RT60 unos 0.9 s"] --> WD["Cantidad de reverberación rock −12, ligero/escobillas −13 dB"] --> MD
  BA["Notas de bajo (1.28.0)<br/>intensidad, cuerda, traste y punto de pulsación por nota"] --> TB["Nivel por sonido y<br/>filtros de pico (dedos 420 y 1,100 Hz)"] --> MB["Nivel ajustado ×2.2"] --> GA["Volumen del bajo"] --> L
  BA --> HB["Sin lo que queda bajo 120 Hz"] --> RB["Reverberación de sala de ensayo<br/>la misma sala que el kit ligero"] --> WB["Cantidad de reverberación −14 dB"] --> MB
  VA["Trozos de violín (1.28.0)<br/>un cálculo sin cortes por violinista"] --> VB["Nivel ajustado<br/>solista ×2.44, sección ×1.66"] --> GV["Volumen del violín"] --> L
  VB --> VH["Reverberación de sala de conciertos 2.63 s<br/>respuesta calculada"] --> VW["Cantidad de reverberación −0.5~−5 dB (1.28.1)<br/>ondula despacio con el pulso"] --> GV
  MP --> GP["Volumen del piano"]
  MK --> GP
  MG --> GG["Volumen de la guitarra"]
  ME --> GG
  MD --> SC["Compresión suave (1.28.0, kits acústicos)<br/>−0.7 dB por encima de 3.5 kHz, −15.6 dBFS 1.8:1, +1.5 dB"] --> GD["Volumen de la batería"]
  GM --> L["Limitador −1 dBFS"]
  GC --> L
  GP --> L
  GG --> L
  GD --> L
  L --> O["Salida"]
```

#### Guardado de la configuración

La activación del metrónomo, el acento en el primer tiempo, el modo de mostrar los nombres de acorde (nombres de nota, Camelot, números romanos), la activación de la interpretación de acordes con piano y con guitarra acústica (la guitarra acústica desde 1.12.0) y el momento en que toca el piano, la forma en que toca la guitarra acústica (1.12.0), el sonido de teclado (1.27.0), el sonido de guitarra (acústica, eléctrica o automático; el automático, desde la 1.28.0), el grosor de la púa de la guitarra acústica y de la eléctrica (por separado, 1.27.0), la activación de la batería y el kit de batería (1.26.0), la activación del bajo, su sonido, su forma de tocar y el grosor de su púa (1.28.0), la activación del violín, su formación y su manera de tocar (1.28.0), el lugar de escucha del piano (1.28.0), el cambio automático de instrumento (1.28.1), los volúmenes de música, clic, piano y guitarra (piano y guitarra por separado desde la 1.15.0; un volumen de acordes guardado antes pasa a ambos), el volumen de la batería (1.26.0), los volúmenes del bajo y del violín (1.28.0), el ajuste de sincronía del clic, el desplazamiento automático, el tema, el vocabulario de acordes, la resolución y la notación con barra se guardan en `chordity-prefs-v1` de `localStorage` (si existen valores guardados con el nombre anterior, se trasladan). En entornos donde no se puede guardar, la aplicación funciona igualmente.

### 4-4. Problemas y soluciones

Problemas encontrados durante el desarrollo y sus soluciones. Las cifras se comprobaron con las pruebas de regresión de canciones sintéticas y con pruebas en un navegador real (4-6).

| Problema | Causa | Solución | Resultado |
|---|---|---|---|
| Las canciones lentas se detectan al doble de tempo y el clic suena en cada corchea | Arpegios densos de corcheas y una distribución a priori que favorece 110 BPM | Corrección a la mitad mediante una prueba de asimetría par/impar en la capa de batería | Balada de 68 BPM: 133 → 67.1 BPM |
| Las canciones rápidas se detectan a la mitad de tempo | Solo el bombo se reconoce como pulso | Corrección al doble mediante una prueba de alternancia: bombo en el pulso, caja entre pulsos | Funk de 176 BPM: 88 → 176 BPM |
| Riesgo de estropear una pieza de piano con el tempo correcto reduciéndola a la mitad | El bajo de la mano izquierda solo está en los tiempos 1 y 3, así que pares e impares son asimétricos | La corrección a la mitad solo se aplica a partir de 110 BPM | Piano de 72 BPM conservado |
| Una balada real se detecta al doble de tempo y los acordes cambian cada medio pulso (「세월이 가면」 (Sewori gamyeon): 135 frente a 68 BPM) | El hi-hat y el teclado llenan los contratiempos, de modo que la razón de intensidad par/impar es 1.59, por debajo del umbral de 2.4 | Se añade una condición que comprueba si bombo y caja se concentran en el mismo lado (con el pulso correcto están en lados opuestos por el backbeat) | Corregido a 68.1 BPM; todas las decisiones en canciones sintéticas sin cambios |
| Compases falsos de 3 o 2 pulsos tras corregir a la mitad | El seguimiento de corcheas se desliza una posición en un relleno y, al descartar pulsos alternos, todo lo que sigue queda afectado | En lugar de descartar, se vuelve a seguir con el nuevo período de pulso | Compases irregulares 5 → 1 |
| En canciones lentas, los pulsos se tambalean arrastrados por síncopas y rellenos | La penalización de intervalo (fija en 100) es relativa en porcentaje, así que en canciones lentas permite barato un vaivén de más de 100 ms | Se compara con la curva de tempo local y la penalización pasa a basarse en tiempo absoluto (α = 2000·T²) | RMS del residuo lineal por tramos 96~222 → 6~23 ms; canción de prueba con ritardando 80/80 |
| Rock rápido detectado a la mitad de tempo, y además con el pulso sobre la caja (tiempos 2 y 4), mezclando acordes cada medio pulso (una canción de 178 BPM a 89 BPM) | Las corcheas del bajo llenan los graves, el bombo se capta débil y la puntuación de tempo es similar en ambos niveles | Duplicación (tipo contratiempo) según el patrón caja en el pulso / bombo entre pulsos y la fuerza del candidato al doble de tempo | 177.9 BPM, F del primer tiempo 0 → 0.95, fundamental de acorde 62% → 86% |
| Canción rápida con sensación half-time detectada a la mitad (una canción de 170 BPM a 85 BPM) | El pulso lento cae sobre el bombo y la caja también aparece entre pulsos | Duplicación tipo half-time. Se excluyen las piezas de piano sin batería, que casi no tienen golpes graves entre pulsos | 170.1 BPM; piezas de piano sintéticas sin cambios |
| Canciones de 110~130 BPM reducidas a la mitad | Solo se miraba la diferencia de intensidad par/impar para concluir que se habían tomado corcheas como pulsos | Se comprueban los graves entre pulsos (deberían estar en posiciones de semicorchea) y el backbeat | 8 canciones pop de GTZAN corregidas; 「세월이 가면」 se mantiene en 68 BPM |
| Canciones en 4/4 anotadas como 7/4, 5/4 o 3/4 | En canciones de unos 30 segundos, se escogían unas pocas huellas grandes y escasas de primer tiempo y el contraste se inflaba | Se verifica la autocorrelación de la evidencia de primer tiempo; si el backbeat de batería es claro, solo compases de número par de pulsos | Canciones de GTZAN anotadas con compás impar 221 → 104 |
| En riffs sincopados el compás se desplaza un pulso y se cuelan compases falsos de 5 o 3 pulsos | La evidencia de primer tiempo sigue a los acordes que cambian una corchea antes | A priori par/impar de la batería (bombo en 1 y 3, caja en 2 y 4) | Compases irregulares 9 → 3 (「고민중독」 (Gomin jungdok)); F del primer tiempo en pop de GTZAN 0.557 → 0.608 |
| El final de la canción se anota como un cambio a 3/4 | Los acordes cambian un pulso antes y parecen tener un intervalo de 3 pulsos | Probabilidad de cambio de compás $10^{-6}$ → $10^{-7}$ | Se mantiene 4/4; las 4 canciones sintéticas con cambio de compás sin cambios |
| Aparecen muchos m7 con la tercera en el bajo, como Am7/C o Em7/G | Los acordes de sexta con las mismas notas (C6, G6) se leen como inversiones de m7 | Si la nota más fuerte del bajo es esa nota, se lee como tríada sobre el bajo | De los 13 puntos cambiados en GuitarSet, 12 coinciden con la respuesta correcta de la interpretación |
| A mitad de una canción en mayor se anota como si modulara a la relativa menor (G mayor → E menor) | Solo el tramo con muchas progresiones que reposan en vi (Em) y B7 → Em se juzgaba aparte como menor | Se fusionan los tramos vecinos divididos entre relativas mayor/menor y se vuelve a decidir; menor solo cuando claramente lleva ventaja | 「고민중독」 G mayor → A♭ mayor (igual que la respuesta correcta); la tonalidad de las demás canciones de prueba sin cambios |
| Se anota sus4 aunque suena la tercera | La cuarta mezclada en la melodía o en una batería con altura (parciales de la caja) | Si la tercera es al menos 0.7 veces la cuarta, tríada | Errores sus en 「고민중독」 10% → 2% |
| En canciones con skank marcado como el reggae, la decisión entre dos niveles se divide | La interpretación al doble de tempo también es musicalmente aceptada | No se fuerza automáticamente; se ofrece ÷2 | No resuelto a propósito |
| Los pulsos se marcan 6~8 ms antes | La ventana de 46 ms incluye el ataque por adelantado y el pico del flujo se adelanta | Constante de corrección de 6.5 ms | Error medio 0 ± 2 ms |
| El 61% de los acordes de séptima se reconoce como tríadas | Penalización a priori excesiva para los acordes de séptima | Reajuste de $\beta$, $\gamma$ y la penalización con búsqueda en rejilla | 0 séptimas omitidas, 0 tríadas confundidas con séptimas |
| Incluso las canciones con modulación muestran una sola tonalidad, y los acordes tras la modulación se escriben con la grafía de la tonalidad anterior (A♭m7 en un tramo en E mayor, etc.) | La tonalidad se estimaba una sola vez para toda la canción | Se dividen tramos con un HMM de tonalidad por armadura y en cada tramo se aplican por separado la grafía ♯/♭ y la bonificación tonal | 「세월이 가면」 en E mayor desde el tiempo 1 del compás 45, escrito después como G♯m7 y C♯7 |
| Una progresión claramente en la menor (Am … E7) se juzga como E menor | La tonalidad se decidía solo por la correlación entre la distribución de notas y el perfil tonal, sin penalizar lo suficiente las notas fuera de la tonalidad (F) | Se vuelve a decidir la tonalidad del tramo con los acordes reconocidos (ajuste a la escala, tiempo en tónica, V → I, primer y último acorde) y se mezcla con la correlación de distribución de notas | Juzgada como A menor, números romanos i v6 VI III6 … |
| Los tramos cortos se inclinan hacia la relativa menor (E mayor → C♯ menor) | Si el tramo termina en vi y contiene V/vi → vi, las pistas de acordes se inclinan hacia menor | Se añade como pista la proporción de tónica en el primer tiempo de las frases de 4 compases y se fija el peso de la distribución de notas con la prueba de 18 canciones | Las 18 canciones con tonalidad clara, todas correctas |
| Si el tempo cambia mucho a mitad de la canción, se pierden los pulsos de la segunda parte y hasta el compás sale mal | El tempo local solo se buscaba dentro de ±15% del tempo global | Se buscan saltos con un Viterbi de estados de tempo; en canciones sin saltos se usa la curva anterior tal cual | Pulsos 64→93/96, contratiempos 16→1 |
| Bebop detectado como un pulso por compás (65 BPM) | La repetición a nivel de compás es fuerte, así que la estimación de tempo elige el nivel lento, y la regla de duplicación solo miraba la caja del backbeat | Candidatos de tempo hasta 300 BPM y subida de un nivel cada vez según los graves entre pulsos (walking bass) | 260 BPM, pulsos 96/96 |
| Con el bajo en C, Cm7 se escribe como E♭ o E♭maj7 | Con las mismas notas (Cm7 = E♭6) la única pista para distinguir la fundamental es el bajo, y su peso es débil | Se probó subir el peso del bajo, pero las notas de paso provocaban errores como C♯maj7/C en otros puntos, así que se revirtió | Sin resolver; registrado en las limitaciones |
| Anacrusa falsa antes de que empiece la música | El camino de la DP se extiende hasta el silencio y el suavizado de vecinos en la limpieza de bordes lo conserva | Se eliminan los pulsos fuera de ±¼ de pulso del tramo con sonido y luego se extrapola | Eliminado |
| El ruido de fondo se considera sonido | El criterio del tramo con sonido era laxo | −40 dB → −38 dB | Eliminado |
| Riesgo de confundir un bombo con altura con una nota de bajo | El retumbo grave del bombo se acumula en el croma del bajo en cada pulso | Se resta la mitad de la mediana de toda la canción | Componente constante eliminado |
| 4 pulsos falsos en un archivo silencioso | Se mantenía el camino original aunque no hubiera tramo con sonido | Sin tramo con sonido, no hay pulsos | Línea de tiempo vacía y mensaje explicativo |
| Clic antes del comienzo de la canción tras desplazar ½ pulso | El cálculo de puntos medios añadía un pulso al principio | Se descartan los pulsos anteriores al tramo con sonido | Eliminado |
| Compás de 1 pulso en la reverberación final | La extrapolación solo comprobaba el borde final | Solo se prolonga si queda sonido al menos medio pulso después del nuevo pulso | Eliminado |
| Riesgo de gran ralentización si se cambia de pestaña durante el análisis | En pestañas en segundo plano, `setTimeout` puede retrasarse hasta en unidades de 1 segundo | Se cede el control con `MessageChannel`, que no está sujeto a la limitación de temporizadores | Sin efecto del retraso de temporizadores |
| Al mantener pulsada la tecla →, no se avanza al compás siguiente | Durante la reserva de reproducción (60 ms) la posición se lee antes del punto de destino | Se fija la posición en el punto de destino antes de la reserva | 5 pulsaciones seguidas → exactamente 5 compases |
| Los iconos de reproducir y pausa no cambian | Los elementos SVG no tienen la propiedad `.hidden` | Se alterna directamente el atributo `hidden` | Correcto |
| El control deslizante de sincronía del clic se aplasta hasta un punto | El CSS para casillas de verificación también se aplicaba a las entradas de rango | Se limitó el selector a las casillas de verificación | Correcto |
| En el móvil, la barra de reproducción fija crece hasta cuatro líneas | El botón del metrónomo y el volumen quedaban fijos con saltos de línea | El metrónomo pasa a ser un botón de icono y el volumen sale de la zona fija | Dos líneas (línea de reproducción y forma de onda), altura 125 px |
| Riesgo de desfase entre el eje temporal del análisis y el de la reproducción | Retraso del remuestreador del navegador y de una decodificación aparte | Se remuestrea directamente el búfer de reproducción, con retraso 0 | Desplazamiento 0 (prueba de impulso 1.00000 s) |
| El piano suena 18 cents más bajo que la grabación | El piano se sintetizaba con A4 = 440 Hz | Se sintetiza con el diapasón estimado en el análisis y la caché se rehace si este cambia | Las 11 notas a +17.7~+18.3 cent (correcto: +18) |
| Riesgo de saturación digital cuando se superponen música, clic y acordes | La suma de los tres sonidos puede superar 0 dBFS | Limitador justo antes de la salida (−1 dBFS, 20:1, ataque 1 ms) y, desde la 1.27.0, una protección de salida detrás (segundo compresor y curva de protección) | El mismo retraso para los tres mantiene la alineación; los resultados de la prueba del clic no cambian |
| El sonido de la reproducción de acordes es demasiado bajo | El primer instante del golpe de piano es 15~20 dB más fuerte que el cuerpo, así que un volumen ajustado al pico se oye bajo (RMS del primer segundo −28 dBFS con el volumen por defecto) | Ganancia de compensación fija en la vía del piano y fase inicial aleatoria por armónico para reducir el primer pico | Valor final decidido en la fila siguiente |
| Una ganancia de compensación de +11.4 dB es demasiado | El punto adecuado está entre un valor demasiado bajo (−28 dBFS) y uno demasiado alto (−18 dBFS) | Bisección en el punto medio en dB de ambos valores: ganancia de compensación +6.4 dB | Unas 1.8~2.1 veces más que antes (+5.1~+6.5 dB). Incluso al volumen máximo, el pico del piano ronda −3 dBFS, así que el limitador no comprime la música |
| La resonancia de la reproducción de acordes es corta | La proporción de sonido inmediato es alta y decae rápido tras el golpe | Sonido inmediato 72 → 60%, razón de tiempo de decaimiento inmediato 0.12 → 0.15, tiempo de decaimiento residual ×1.13, duración de nota +0.8 s | Cola de 1–2 s +2.7~+3.0 dB; tiempo de decaimiento de 10 dB 1.3~1.8 veces |
| Subir el volumen con un compresor alarga la resonancia unas 3 veces | Un compresor de liberación lenta levanta hasta la cola, y un limitador rápido no capta los picos de los primeros ms | Se quita el compresor y se ajusta con parámetros de síntesis y ganancia fija | Se alarga solo lo previsto (+3 dB) |
| Dar fase aleatoria a cada cuerda alarga en exceso la resonancia | El doble decaimiento se debe a que cuerdas que parten de la misma fase se desfasan poco a poco, y eso se rompía | Fase distinta por armónico, misma fase para las cuerdas del mismo armónico | Cambio de cola solo por el cambio de fase +5.9 → +0.6 dB |
| La batería se inflaba en cada golpe (1.26.6) | El compresor del bus de batería levantaba 10–16 dB la cola tras cada golpe y el recortador aplastaba los ataques (con la sala antigua sola y sin compresión los golpes seguían nítidos) | Quitar compresor y recortador, mezclar reverberación de sala de ensayo (primera reflexión 12.8 ms, RT60 unos 0.9 s) y fijar el nivel para que la pérdida del limitador no supere la de la 1.26.5 | Nitidez de la caja (0–15 ms frente a 40–120 ms) 5.1 → 6.6 dB en rock, 4.8 → 10.8 dB en ligero; batería 3–5 LU por debajo de la guitarra pareja |

### 4-5. Optimización

| Elemento | Método | Efecto |
|---|---|---|
| Separación de etapas | El procesamiento de señal pesado se hace una vez; la inferencia de compás y acordes, en cada cambio de ajuste | Aplicar una corrección tarda unos 40 ms (canción de 5 minutos) |
| FFT real | Una FFT compleja de $N/2$ puntos + posprocesado, con factores de giro y tabla de inversión de bits precalculados | Aproximadamente la mitad de cálculo de FFT |
| No se guarda el espectrograma | El flujo rítmico se calcula en streaming con un búfer circular de 3 tramas; para la armonía solo se guardan los picos principales por trama | En una canción de 4 minutos, unos 4 MB de picos en lugar de tres espectrogramas completos (ritmo, agudos, bajo, unos 85 MB cada uno, unos 254 MB en total) |
| Remuestreador polifásico | Núcleo precalculado como tabla de fases, acumulador entero, vía rápida sin comprobación de límites | Unas 48 multiplicaciones por muestra de salida (48 kHz → 22.05 kHz) |
| Sumas acumuladas | Las medias por tramo de la normalización de volumen y de la comparación de picos se calculan con sumas acumuladas | Tiempo lineal independiente de la longitud de ventana |
| Viterbi O(T·K) | Se aprovecha la estructura "mantener o cambiar desde el máximo"; la vuelta atrás usa `Int16Array` | Con el vocabulario ampliado (K = 289), 289 veces menos operaciones que O(T·K²) |
| Multitarea cooperativa | Cesión con `MessageChannel` cada 32 ms | El análisis no necesita workers y no bloquea la interfaz |
| Mínimas actualizaciones de pantalla | El DOM solo se modifica cuando cambian el compás, el pulso o el acorde. La forma de onda se dibuja una vez en dos lienzos y el progreso se muestra recortándolos con el ancho CSS | No se redibuja el lienzo en cada fotograma |
| Sonido del clic | Se crea de antemano como búfer y se reutiliza; se cancela todo de una vez con la lista de reservas | No se crea un grafo de osciladores en cada clic |
| Arrays tipados | `Float32Array`, `Float64Array`, `Int16Array`, `Int32Array`, `Uint8Array` | Continuidad de memoria, optimización JIT |
| Síntesis de piano y guitarra acústica | Seno generado por recurrencia de rotación (sin llamar a `Math.sin`), se omite el cálculo por debajo de −100 dB, cada nota se sintetiza una sola vez y se guarda en caché, y se presintetiza en el orden en que aparece en la canción. La guitarra acústica usa una sola línea de retardo, así que tarda unos 2 ms por nota (piano v2 unos 60 ms, v1 unos 30 ms; 48 kHz, node) | Desde la 1.27.0 se hace en Web Workers, así que durante la reproducción no se sintetiza nada en el hilo principal |
| Memoria de notas de la reproducción de acordes | Piano: solo las notas que usa la canción (23~25 en tres canciones de prueba en 1.23.3), en mono de hasta 8 s (14 s con el sonido de cola de 1.23.3) más variantes de la misma nota de 3.2 s; guitarra acústica: notas mono de 3 s, como máximo las 48 usadas más recientemente | Piano unos 46~49 MB por canción más hasta 14 MB de variantes (48 kHz), guitarra como máximo unos 28 MB. Desde la 1.27.0, como máximo 200 MB para los sonidos de todos los instrumentos juntos (128 MB en móviles, tabletas y ordenadores con 4 GB de memoria o menos) |

También hay una razón para no usar Web Workers en el análisis de pulsos y acordes. Un worker necesita un archivo de script aparte o una URL `blob:`, lo que supone una limitación en entornos con una política de seguridad de contenido estricta. Solo con ceder el control cada 32 ms, el indicador de progreso se mantiene fluido incluso durante el análisis de una canción de 5 minutos.

### 4-6. Verificación

#### Pruebas unitarias

| Elemento | Método | Resultado |
|---|---|---|
| FFT real | Señal aleatoria de 256 puntos comparada con una DFT calculada directamente | Error máximo 3.8×10⁻¹³ |
| Precisión del remuestreador | Seno de 1 kHz a 48 kHz → 22,050 Hz, comparado con un seno ideal | Error RMS 7.7×10⁻⁶ |
| Retraso del remuestreador | Se convierte un impulso situado en 1.0 s y se comprueba la posición del pico | 1.00000 s (retraso 0) |
| Frecuencia de muestreo | Entradas de 22.05, 44.1 y 96 kHz | 100% de aciertos de pulso, error medio dentro de 0.3 ms |
| Entradas especiales | Clips silenciosos de 5 s, 1.5 s y 0.2 s | Línea de tiempo vacía sin errores |

#### Pruebas de regresión con canciones sintéticas

Se probó con 18 canciones sintéticas cuya respuesta correcta (pulsos, primer tiempo, acordes) se conoce. Incluyen bombo, caja, hi-hat, bajo y teclado con armónicos, una melodía con un 20% de notas no armónicas y ruido de fondo; algunas tienen el diapasón desviado 18 cents o el tempo oscilando ±2%. Un pulso se considera acertado dentro de 70 ms, y el error es tiempo detectado − tiempo correcto. Un acorde solo cuenta como correcto si fundamental, calidad y bajo coinciden **todos** en el punto medio del pulso.

| Canción | BPM (correcto) | Aciertos de pulso | Contratiempos | Error medio / error absoluto medio | Compás | Primer tiempo | Acordes |
|---|---|---|---|---|---|---|---|
| Pop, hi-hat fuerte a contratiempo, +18 cent | 97.1 (97) | 96/96 | 0 | 0.1 / 1.5 ms | 4/4 | 24/24 | 100% |
| Pop | 128.1 (128) | 96/96 | 0 | 0.5 / 1.7 ms | 4/4 | 24/24 | 100% |
| Vals | 150.2 (150) | 48/48 | 0 | 0.5 / 1.8 ms | 3/4 | 16/16 | 100% |
| Balada en tresillos | 58.0 (58) | 48/48 | 0 | −1.4 / 2.0 ms | 12/8 | 12/12 | 100% |
| Balada con arpegios de corcheas, tempo oscilante | 67.1 (68) | 64/64 | 0 | −1.0 / 1.9 ms | 4/4 | 16/16 | 98.4% |
| Rock con caja débil | 118.0 (118) | 96/96 | 0 | 0.0 / 1.6 ms | 4/4 | 24/24 | 100% |
| Dance (4-on-the-floor, hi-hat abierto a contratiempo) | 123.9 (124) | 96/96 | 0 | −0.4 / 1.5 ms | 4/4 | 24/24 | 100% |
| Hip hop (hi-hat en semicorcheas, bombo sincopado) | 87.9 (88) | 64/64 | 0 | 0.7 / 2.0 ms | 4/4 | 16/16 | 100% |
| Funk | 176.2 (176) | 96/96 | 0 | 0.4 / 1.7 ms | 4/4 | 24/24 | 100% |
| Piano solo | 72.0 (72) | 64/64 | 0 | −3.2 / 3.2 ms | 4/4 | 16/16 | 98.4% |
| Piano solo, compás ternario | 84.0 (84) | 48/48 | 0 | −2.6 / 2.7 ms | 3/4 | 16/16 | 100% |
| Balada, la segunda mitad se ralentiza un 15% (ritardando) | 71.6 (72→63) | 80/80 | 0 | −0.8 / 2.0 ms | 4/4 | 20/20 | 88.8% |
| Modulación C → D (vía A7) | 110.2 (110) | 116/116 | 0 | 0.0 / 1.5 ms | 4/4 | 29/29 | 100% |
| Modulación E♭ → E (vía B7, balada) | 70.0 (70) | 116/116 | 0 | −1.1 / 2.0 ms | 4/4 | 29/29 | 93.1% |
| Modulación G → A♭ (directa) | 100.0 (100) | 112/112 | 0 | 0.0 / 1.4 ms | 4/4 | 28/28 | 100% |
| Estrofa en A menor → estribillo en C mayor (no es modulación) | 96.0 (96) | 64/64 | 0 | −0.2 / 1.5 ms | 4/4 | 16/16 | 100% |
| Introducción solo de batería + anacrusa | 104.0 (104) | 57/57 | 0 | −0.7 / 2.3 ms | 4/4 | 14/14 | 100%, N.C. 9/9 |
| Reggae one drop | 151.7 (76) | 48/48 | 47 | −3.8 / 3.8 ms | 4/4 | Nivel doble | 100% |

El reggae se detecta en el nivel doble, de modo que los pulsos restantes caen todos en posiciones de corchea. Es el caso no resuelto a propósito mencionado antes; una sola pulsación de ÷2 lo deja en 76 BPM. Los errores de acordes son un caso en el que, donde `Esus4 → E` cambia a mitad de compás, la E se detecta un pulso tarde, y dos canciones de arpegios tipo balada (ritardando, E♭ → E) en las que la séptima dentro del arpegio es débil y maj7·m7 se leen como tríadas (el resultado es el mismo activando o desactivando el tempo local o el seguimiento de modulaciones, así que no tiene relación con el seguimiento de pulsos ni de tonalidad).

#### Pruebas de modulación

Las 14 canciones sintéticas sin modulación salieron todas con una sola tonalidad (0 modulaciones falsas). La posición correcta de una modulación es el compás en el que empieza la tónica de la nueva tonalidad.

| Canción | Correcto | Resultado |
|---|---|---|
| C mayor → D mayor, vía A7 | D mayor desde el compás 18 | Compás 18 tiempo 1, error 0 pulsos |
| E♭ mayor → E mayor, vía B7 (balada) | E mayor desde el compás 18 | Compás 18 tiempo 1, error 0 pulsos |
| G mayor → A♭ mayor, directa sin acorde intermedio | A♭ mayor desde el compás 17 | Compás 17 tiempo 1, error 0 pulsos |
| Estrofa en A menor → estribillo en C mayor | Sin modulación (misma armadura) | Sin modulación |
| Canción que empieza con anacrusa | Posición de la tonalidad inicial | Compás 0 tiempo 4 (pulso real dentro de la anacrusa) |

También se comprobó la grafía tras la modulación. El tramo en D mayor se escribe F♯m; el tramo en E mayor, G♯m7·C♯m; el tramo en A♭ mayor, D♭·B♭m7.

#### Pruebas de notación Camelot

| Elemento | Resultado |
|---|---|
| Números de las 24 tonalidades comparados con la tabla estándar de la rueda Camelot | 24/24 coincidencias |
| Conversión por tipo de acorde | C → 8B, Am → 8A, G7 → 9B7, Dm7 → 7A7, Cmaj7 → 8Bmaj7, Esus4 → 12Bsus4, Bdim → 10Adim, Bm7♭5 → 10A7♭5, Bdim7 → 10Adim7, G/B → 9B |
| Cambio de notación en una grabación real (「세월이 가면」 (Sewori gamyeon)) | Tonalidad E♭ mayor (5B) → E mayor (12B), etiqueta de modulación "12B로" (con la partícula coreana 로, "a"). El gráfico, el acorde actual y el siguiente, el gráfico de texto y los nombres para lectores de pantalla pasan todos a Camelot, y vuelven al elegir nombres de nota |
| Resultados del análisis | Cambiar la notación no altera pulsos, primeros tiempos ni acordes (resultados idénticos en las 18 canciones sintéticas) |

#### Género y bailabilidad (1.28.0)

El material se repartió de modo que ningún artista esté a la vez en el aprendizaje y en la evaluación. Son fragmentos de 30 segundos de GTZAN (sin 55 grabaciones repetidas y con los fragmentos de números consecutivos en un mismo grupo) y de la colección Free Music Archive (fma, metadatos CC BY 4.0), y la bailabilidad se ajustó a los valores danceability de Echo Nest que traen esos metadatos. La aplicación contiene solo los números aprendidos.

| Canciones de artistas que no estaban en el aprendizaje | Acierto | Género cercano | Fallo | No está claro |
|---|---|---|---|---|
| GTZAN, 945 fragmentos (diez clases) | 73% | 12% | 5% | 10% |
| fma, 2,232 fragmentos (catorce clases, género puesto por sus autores) | 60% | 19% | 6% | 15% |
| 172 canciones enteras, reservadas aparte | 60% | 19% | 6% | 15% |
| Nueva medición con canciones nuevas, una vez terminado todo: 386 canciones enteras de Jamendo y 155 fragmentos de artistas de fma no usados | 64% | 13% | 5% | 17% |

El 1% que falta en la última fila son canciones sin un género anotado con el que comparar. "Acierto" es que el género de la colección esté entre los nombres mostrados (uno o dos), y "género cercano", un nombre vecino, como rock y metal. Lo que mejor se reconoce es la clásica, el hip hop y el metal; el blues y el R&B salen a menudo como un género vecino o como "no está claro". El country no se distingue y se escribe como folk. La bailabilidad tiene una correlación de 0.85 con los valores publicados. En 120 fragmentos de artistas que no estaban en el aprendizaje, la puntuación se desvió 367 puntos de media, y en nueve de cada diez, menos de 769. En 27 fragmentos nuevos escuchados más tarde, la desviación fue mayor: 508 puntos de media, y en nueve de cada diez, menos de 975. El orden de dos canciones separadas, según los valores publicados, por más de 400 puntos fue correcto en el 89% de los casos en los primeros y en el 83% en los segundos. Con las mismas 20 canciones en otra frecuencia de muestreo, en mono o a un volumen muy bajo, la puntuación cambió 59 puntos como máximo; recomprimidas en MP3 de 64 kbps, 102 como máximo. Si solo se dejan los primeros 20 segundos, puede cambiar más de 1,000 puntos, así que la puntuación de un fragmento corto es casi una conjetura. En el material casi no hay pop coreano, así que para él no hay ninguna medida.

La puntuación de cada compás se midió en 60 puntos de unión, hechos juntando de dos en dos pasajes de diez canciones reales. De los 29 puntos en los que los dos pasajes tienen valores claramente distintos, el valor cambió justo en ese compás en 14~18, y con un compás de diferencia como máximo en 18~20 (según dónde se ponga la línea de compás al medir). Incluso dentro de un mismo pasaje, el valor de baile oscila alrededor de 0.036 de un compás a otro (120 pasajes de 40 segundos de canciones públicas, incluidos los cambios de la propia canción).

#### Pruebas de números romanos

Se analizaron audios sintéticos con acordes claros y se comprobó que los números romanos de los acordes reconocidos coinciden con la notación de los manuales de armonía.

| Tonalidad | Acordes | Resultado |
|---|---|---|
| A menor | Am, Em/G, F, C/E, Dm, G, C, E7 | i, v6, VI, III6, iv, V/III, III, V7 |
| C mayor (dominantes secundarias, acordes prestados) | C, E7, Am, D7, G7, C, A7, Dm, G7, C, Fm, C, B♭, C | I, V7/vi, vi, V7/V, V7, I, V7/ii, ii, V7, I, iv, I, ♭VII, I |
| E♭ mayor (ii secundario, inversiones) | E♭, B♭/D, Cm, B♭m7, E♭7, A♭maj7, B♭7/A♭, Gm7, Cm7, Fm7, B♭7, E♭ | I, V6, vi, ii7/IV, V7/IV, IVM7, V⁴₂, iii7, vi7, ii7, V7, I |

De los 105 acordes de la grabación real (「세월이 가면」), 10 se escribieron como acordes secundarios (ii7/IV, V7/IV, V7/ii, etc.) y 16 como inversiones, y el B7 justo antes de la modulación se escribió como V7 de la nueva tonalidad, E mayor. La decisión de tonalidad en las 18 canciones sintéticas con tonalidad clara acertó en las 18 con el método actual, que mezcla acordes y distribución de notas (el método anterior, que solo usaba la distribución de notas, eligió E menor para una progresión en la menor y acertó 17).

#### Pruebas con grabaciones reales

Se probó con una grabación comercial (기현 (Kihyun), 「세월이 가면」, banda sonora de 응답하라 1988 (Reply 1988), 3 min 50 s). Como no hay marcas de pulso correctas, se aprovechó que es una grabación de estudio con tempo constante y se usó como indicador sustituto del error de seguimiento el residuo de ajustar los pulsos a una recta en cada tramo.

| Elemento | Antes | Ahora |
|---|---|---|
| Nivel de pulso | 135 BPM (corcheas como pulsos) | 68.1 BPM |
| Gráfico del tramo 36~40 s | A♭maj7 / Gm7 B♭/F │ Fsus4 / B♭ / (cambia cada medio pulso) | A♭maj7 / / B♭/F │ Gm7 / E♭ / |
| Compases de distinta longitud | 3 (3 pulsos, 2 pulsos, 3 pulsos) + final | 1 + final |
| RMS del residuo lineal por tramos | 96~222 ms (penalización fija 100, al tempo correcto) | 6~23 ms |
| Intervalo del clic en el tramo 33~48 s (navegador) | 0.80~1.02 s | 0.86~0.90 s |
| Modulación | No se mostraba; después de la modulación también se escribía según E♭ (A♭m7, etc.) | E mayor desde el compás 45 tiempo 1 (2:37) (en el lugar de E en B♭7 → B7 → E); después se escribe G♯m7·C♯7 |

#### Pruebas de extremo a extremo en un navegador real

Se manejó la página de verdad en Chromium sin interfaz (headless). Se interceptó `AudioBufferSourceNode.prototype.start` para **registrar todos los clics programados**, se reconstruyó el tiempo dentro de la canción ( $o_s + t^\text{click} - t_s$ ) a partir de la información del inicio de la música inmediatamente anterior y se comparó con los pulsos correctos. Se ejecutó mezclando reproducción, saltos de compás y parada.

| Archivo | Clics | En el pulso | A contratiempo | Error medio / máximo | Posición del acento del primer tiempo |
|---|---|---|---|---|---|
| Pop 97 BPM | 37 | 37 | 0 | 0.1 / 8.1 ms | 22/22 en el primer tiempo real |
| Anacrusa 104 BPM | 29 | 29 | 0 | 1.9 / 9.7 ms | 16/16 |
| Balada 68 BPM (corrección automática a la mitad) | 22 | 22 | 0 | 1.9 / 8.5 ms | 13/13 |

| Operación de corrección | Resultado |
|---|---|
| Desplazar ½ pulso | Los clics 4/4 pasan al punto medio de los pulsos correctos; al pulsar otra vez, vuelven a 5/5 en el pulso |
| ×2 y luego ÷2 | Intervalo de 310 ms (pulso + punto medio) → vuelve a 622 ms en el pulso |
| Retrasar un pulso | El acento del primer tiempo pasa al segundo pulso |
| Sincronía del clic +30 ms | Los clics se programan 29.2 ms más tarde |
| Fijar el compás en 3 | 3/4, 3 barras inclinadas por compás |
| Desactivar el metrónomo (M) | 0 clics programados |

Además, se comprobaron 0 errores de consola y 0 px de desbordamiento horizontal con anchos de escritorio y de móvil. Una canción de 63 segundos tardó unos 1.6 s desde la selección del archivo hasta mostrar el gráfico (Chromium headless), y el análisis de una canción de 5 minutos unos 2.7 s (Node 22) (medido en un entorno Linux).

#### Pruebas de reproducción de acordes

Las notas de piano programadas se interceptaron del mismo modo. Se estimó la altura de cada búfer de nota (primero de forma aproximada con autocorrelación y luego midiendo con precisión la frecuencia del parcial fundamental con un barrido de Goertzel), se agruparon como un solo golpe las notas que empiezan al mismo tiempo y se compararon con el acorde correcto. No se añadieron marcas de prueba al código de la aplicación.

| Elemento | Resultado |
|---|---|
| Cuando cambia el acorde | Las notas constitutivas coinciden en los 18 golpes; bajo 18/18 |
| Momento del golpe | Error frente al momento real del cambio de acorde: media 1.4 ms, máximo 8.1 ms |
| Inicio de la reproducción a mitad de un acorde | Los 10 golpes de reinicio, todos con el acorde correcto de ese instante |
| Por compás, por pulso | 3/3 y 5/5 correctos; error de tiempo del pulso medio 3.0 ms y 0.6 ms |
| Diapasón del piano | Frente a una afinación de la canción de +18 cent, parciales fundamentales de las 11 notas a +17.7~+18.3 cent |
| Desactivar con la tecla P | Después, 0 notas de piano programadas; el metrónomo sigue |
| Efecto en el metrónomo | Incluso tras añadir el limitador, clics 37/37, 29/29, 22/22 en el pulso, y el acento del primer tiempo, todo correcto |
| Hilo principal | 0 tareas de más de 50 ms durante la reproducción |
| Volumen y resonancia | Se renderizaron la función de síntesis y la vía de sonido de la aplicación real con OfflineAudioContext y se compararon con la versión anterior en los mismos controles deslizantes. RMS del primer segundo +5.1~+6.5 dB (unas 1.8~2.1 veces), cola de 1–2 s +2.7~+3.0 dB, tiempo de decaimiento de 10 dB 1.3~1.8 veces (C, G7, Am). Picos de −7 dBFS con el volumen por defecto y −2.3~−3.0 dBFS con el volumen máximo |

#### Pruebas de la guitarra acústica y del nuevo piano (1.12.0)

**Evaluación de "siguiendo el rasgueo".** A partir de las respuestas de notas por cuerda de las 180 canciones de GuitarSet, se consideraron rasgueos reales (8,551) los grupos en que 3 o más cuerdas sonaron en menos de 60 ms, y se clasificaron como hacia abajo si sonó primero la cuerda más grave y como hacia arriba si sonó primero la más aguda. Se contó como acierto cuando el instante del rasgueo elegido por el motor estaba dentro de ±50 ms.

| Método | Precisión | Exhaustividad | F |
|---|---|---|---|
| Subida del croma de agudos, umbral 0.5 | 0.48 | 0.61 | 0.54 |
| Envolvente de ataques (banda completa), umbral 0.5 | 0.53 | 0.64 | 0.58 |
| Flujo de la banda media, umbral 0.3 | 0.50 | 0.73 | 0.59 |
| Flujo de la banda media, umbral 0.5 (adoptado) | 0.54 | 0.64 | 0.59 |
| Flujo de la banda media, umbral 0.7 | 0.55 | 0.55 | 0.55 |
| Flujo de la banda media, media de la misma posición en los 2 compases anteriores y posteriores | 0.54 | 0.61 | 0.57 |

La F por tipo de canción es: rock 0.60, funk 0.62, bossa nova 0.64, jazz 0.65 y cantautor 0.43 (con mucho acompañamiento punteado con los dedos). El umbral 0.3 da la misma F pero menor precisión (toca a menudo donde no se tocó), así que se eligió 0.5; el patrón repetido promediado entre compases no mejoró, así que no se usó. En cuanto a la dirección, todo hacia abajo (70.4%) y hacia arriba solo en los contratiempos de semicorchea (70.3%) quedan casi iguales, y poner hacia arriba los contratiempos de corchea baja al 66.8%, así que se eligió la regla de semicorcheas, que mezcla rasgueos hacia arriba.

**Umbrales separados sobre el pulso y entre pulsos (1.12.1).** En las canciones reales la guitarra suena junto con batería, bajo y voz, así que también se hicieron versiones tipo banda mezclando en cada grabación de acompañamiento de GuitarSet una batería sintética alineada con los pulsos de referencia (bombo en los pulsos impares, caja en los pares, hi-hat en corcheas o semicorcheas, batería tan fuerte como la guitarra), y se puntuaron con las mismas respuestas (el modo siguiendo el rasgueo del motor tal cual). Solo guitarra usa el mismo método que la tabla de arriba (180 canciones); tipo banda solo cuenta los rasgueos de referencia dentro del tramo de pulsos analizado, en las canciones que el motor analizó en compás simple.

| | 1.12.0 (0.5 en todas las casillas) | 1.12.1 (0.4 sobre el pulso, 0.3 entre pulsos) |
|---|---|---|
| Solo guitarra, F (precisión / exhaustividad) | 0.587 (0.54 / 0.64) | 0.598 (0.51 / 0.72) |
| Solo guitarra, F rock / funk / cantautor | 0.601 / 0.616 / 0.429 | 0.633 / 0.634 / 0.425 |
| Solo guitarra, dirección / proporción hacia arriba (respuesta: 36% hacia arriba) | 70.4% / 12% | 69.2% / 16% |
| Tipo banda, F (hi-hat en corcheas / semicorcheas) | 0.583 / 0.582 | 0.596 / 0.595 |
| 11 grabaciones reales, rasgueos por pulso / proporción hacia arriba | 1.04 / 10% | 1.28 / 15% |

Sobre el pulso, los umbrales 0.5, 0.4 y 0.3 dan casi la misma F (tipo banda 0.595, 0.596, 0.594); el rock mejora cuanto más bajo y el cantautor cuanto más alto, así que se eligió el valor intermedio 0.4, y entre pulsos bajar a 0.2 deja igual el tipo banda pero baja solo guitarra (canciones en compás simple) de 0.622 a 0.615, así que se fijó en 0.3. Si sigue habiendo menos rasgueos hacia arriba que en las respuestas es por la dirección de los contratiempos de corchea. En las respuestas, esos contratiempos se tocan hacia arriba un 12% de las veces en rock y un 5% en funk, pero un 55% en cantautor y un 70% en bossa nova y jazz, y no se pudieron distinguir ambos casos por el sonido de la grabación original (fuerza, relación entre agudos y medios, tempo, fuerza de las casillas de semicorchea, etc.). Tocar hacia arriba los contratiempos de corchea cuando una canción tiene pocas casillas de semicorchea lleva la proporción de rasgueos hacia arriba al 40%, cerca de las respuestas, pero la dirección baja del 84 al 68% en rock y del 88 al 79% en funk, así que no se añadió.

**Evaluación de las variaciones de rasgueo de 4, 8 y 16 beat.** Con las mismas respuestas correctas se comparó, para cada tamaño de casilla, tocar solo el patrón básico con elegir una variación en cada compás ("cambios" es la proporción de grupos en que cambió el patrón).

| Tamaño de casilla | F solo con el patrón básico | F eligiendo variaciones | Dirección (básico → variaciones) | Cambios |
|---|---|---|---|---|
| 4 beat | 0.462 | 0.471 | 75.8% → 75.6% | 0.31 |
| 8 beat | 0.462 | 0.501 | 63.4% → 67.6% | 0.24 |
| 16 beat | 0.314 | 0.415 | 70.0% → 69.8% | 0.18 |

En todos los tipos de canción (rock, funk, bossa nova, jazz, cantautor), el resultado fue igual o mejor que tocar solo el patrón básico. Con una bonificación por continuidad $\sigma$ de 0, la F es algo más de 0.01 mayor, pero el patrón cambia casi en cada compás (0.5~0.7 veces por grupo), así que se dejó en 0.1. Añadir a las tablas de 8 y 16 beat patrones que solo tocan negras o corcheas da una F más alta, de 0.509 y 0.485, pero aun eligiendo 16 beat los compases que solo tocan negras pasan a ser los más frecuentes, así que no se añadieron; sumar el flujo de la banda alta (F ±0.003) y variar la densidad según la dinámica del compás (F −0.007~−0.011) solo se compararon. En cinco grabaciones reales de música popular, el 8 beat alternaba entre 6~13 patrones por canción según la sección (introducción ↓···↓·↓↑, estrofa ↓·↓↑·↑↓·, etc.), mientras que el 16 beat se quedaba mucho tiempo en un solo patrón del tipo ↓·↓·↓·↓↑ (corcheas hacia abajo y una semicorchea hacia arriba) en las canciones con un ritmo de batería regular (4-8).

**Sonido.** La fundamental de la guitarra acústica coincide con la altura objetivo dentro de 0.21 cent en todas las notas de E2 a E5 (MIDI 40~76), y sigue tal cual la desviación del diapasón de la canción (−30, +25 cent). El volumen (RMS) comparado con el mismo ajuste de volumen, renderizando la vía de sonido de la aplicación con OfflineAudioContext, fue, en 12 segundos de acompañamiento de rock de GuitarSet, de −24.6 dBFS para el piano de 1.11, −24.6 para el nuevo piano y −25.4 para la guitarra acústica, y en una canción sintética con pad de −27.1, −26.8 y −26.4 dBFS. Con el nuevo piano y la guitarra acústica activados a la vez, es de −22.1 y −24.0 dBFS, con picos de como máximo −5.5 y −5.3 dBFS, por debajo del limitador. Las digitaciones de los acordes salen con formas que se tocan con la mano, como C x32010, G 320003, Am x02210, D xx0232, E 022100, Bm7 x20202 y C/E 032010.

**Hilo principal.** Justo después de abrir una canción, se saltó a un compás posterior que aún no se había sintetizado de antemano y se contaron las tareas de más de 50 ms (longtask) durante 6 segundos de reproducción. La primera implementación, que sintetizaba el nuevo piano de una sola vez, tuvo 5 (51~93 ms); al solo dividir la síntesis en partes hubo 1 (195~267 ms), porque el primer acorde se terminaba de generar en ese momento; desde que se hace esperar a los acordes que no están listos, hay 0 tanto en el piano como en la guitarra acústica (1.11.11 también tiene 0). A cambio, el primer acorde justo después de abrir una canción o de saltar a un punto que aún no se ha visitado puede entrar un poco tarde (una vez, unos 70 ms en la prueba de "siguiendo la canción" (“곡 따라”)).

**Prueba en el navegador (`e2e-guitar.js`).** Al principio solo está activado el botón del piano, y si se activa el botón de la guitarra acústica, sigue activado al volver a abrir la página. Con ambos activados, al reproducir 7 segundos de la canción con pad, el piano toca las notas del acorde en el mismo instante (3 veces) y la guitarra acústica toca 17 rasgueos, de 4~6 cuerdas cada uno, uno tras otro con 7.7~11.0 ms entre cuerdas, de modo que los dos suenan juntos. Al desactivar el piano con la tecla P solo toca la guitarra acústica, y al desactivar la guitarra acústica con la tecla G y activar el piano solo toca el piano; si se desactiva la guitarra acústica durante la reproducción, ya no hay notas de guitarra después y el piano sigue tocando. En cada límite de acorde hubo un rasgueo tocado con el acorde nuevo (8/8, 15/15 y 9/9 en dos canciones de GuitarSet y en la canción con pad). En 4, 8 y 16 beat, en 9 segundos de una canción pop sintética con batería, todos los rasgueos cayeron sobre las casillas de pulso, corchea y semicorchea medidas con los clics del metrónomo (dentro del 2% del intervalo entre clics), y la dirección determinada por la altura de la primera y la última cuerda coincidió en todos los casos con la regla del péndulo (en 4 beat, los 14 rasgueos hacia abajo; 17 en 8 beat y 35 en 16 beat). Los resultados de las 18 canciones de regresión, de tonalidad, de números romanos, de las 37 canciones sintéticas y de las pruebas con grabaciones reales son iguales a los de 1.11.11 (el análisis no cambia).

**Evaluación del rasgueo swing.** Con las mismas respuestas correctas de GuitarSet se midió en cada canción la proporción de swing real (la posición del contratiempo de los rasgueos sobre los pulsos de la respuesta correcta), y las 97 canciones de compás simple en las que el motor tomó el pulso al mismo tempo que la respuesta correcta se dividieron en 22 canciones con swing (jazz 15, cantautor 4, bossa nova 2, rock 1) y 75 canciones sin swing. El error del contratiempo es la mediana de la diferencia de tiempo entre los rasgueos de contratiempo emparejados y la respuesta correcta.

| Modo de rasgueo | F en canciones con swing (±30 / ±50 ms) | F en canciones sin swing | Error del contratiempo en canciones con swing |
|---|---|---|---|
| Patrón básico de 8 beat (contratiempo en la posición de ½) | 0.344 / 0.399 | 0.491 / 0.513 | 30.5 ms |
| Variaciones de 8 beat (predeterminado de la aplicación) | 0.408 / 0.461 | 0.519 / 0.538 | 34.0 ms |
| Swing, siempre en la posición ⅔ del tresillo | 0.385 / 0.432 | 0.310 / 0.335 | 22.1 ms |
| Swing, proporción medida en la grabación original (adoptado) | 0.422 / 0.454 | 0.310 / 0.336 | 14.8 ms |

En las canciones con swing, la proporción medida en la grabación original difirió de la real en una mediana de 0.012 pulsos, pero las canciones que superaron las condiciones de fiabilidad y se tocaron con esa proporción fueron 15 de las 22 con swing (en las 7 restantes el contratiempo no era claro y se usó ⅔), y 74 de las 75 canciones sin swing se consideraron sin swing (la única tomada por error como swing fue 1 de bossa nova). En el kit de 11 grabaciones reales de música popular y en 17 WAV de prueba (sin contar el shuffle) tampoco hubo ninguna canción medida por error como swing, y en todas se tocó en la posición del tresillo (la balada en 12/8, al ser de compás compuesto, en ⅔ por definición). Que el swing quede por debajo del 8 beat en las canciones sin swing, y que en las canciones con swing quede también algo por debajo de las variaciones de 8 beat con ±50 ms, se debe a que toca en cada pulso: en las canciones sin swing, en una posición que no está en la grabación original (⅔), y en las canciones con swing, también en los contratiempos en que la grabación original descansa. Como el swing es un modo que convierte la interpretación a un ritmo de tresillo, más que seguir la grabación original, se deja así. La canción sintética shuffle (`shuffle.wav`, 96 BPM, proporción de swing 0.62, ↓·↑ en cada pulso) se tocó en 4/4, con proporción 0.626 y 0.95 rasgueos hacia arriba por pulso, y en el jazz swing sintético a 140 BPM y el bebop a 260 BPM (contratiempo del ride en ⅔) se midieron 0.673·0.661.

Al hacer que se eligiera una variación en cada compás (con silencios intercalados, como en 8 beat: ↓··↓··↓·↑↓·↑, etc.), la F de las canciones con swing de GuitarSet (15 de las 22 son de jazz) subió +0.030 / +0.029 y la de las canciones de compás compuesto +0.026 / +0.022, pero en la canción sintética shuffle se eligió en todos los compases ↓··↓··↓·↑↓·↑, que quita los golpes hacia arriba de los dos primeros pulsos, con lo que los golpes hacia arriba por pulso bajaron 0.95 → 0.48 y la F (±30 ms) 0.972 → 0.829, y en la balada sintética en 12/8 todos los compases pasaron también a D--D-UD--D-U, con la mitad de golpes hacia arriba, en lugar de cuatro ↓·↑ (D-UD-UD-UD-U). Esto ocurre porque, si los rasgueos hacia arriba son más débiles que los de hacia abajo, las intensidades de las casillas de contratiempo se concentran por debajo de la mediana de la canción. Aunque se probó a normalizar las intensidades de las casillas respecto al suelo entre casillas, como proporción respecto a los pulsos vecinos o por separado sobre el pulso y en el contratiempo, en las canciones de tipo popular sin swing de GuitarSet la capacidad de distinguir las casillas de contratiempo tocadas de las no tocadas (exactitud equilibrada) siguió igual, 0.69~0.70, así que el swing toca solo ↓·↑ en cada pulso, sin variaciones. La regla de considerar semicorcheas rectas cuando el contratiempo supera 0.70 aunque solo esté ocupada la posición de ½ evita falsos shuffles (0.75) con forma de tresillo cubano (3-3-2) o dembow hechos a mano, pero consideraba sin swing 1 canción de rock con swing de GuitarSet y la F de las canciones con swing bajaba 0.422 → 0.411, así que no se incorporó.

En la prueba en el navegador, la canción sintética shuffle tocó, en cada uno de los 14 intervalos entre clics de pulso, un golpe hacia abajo sobre el pulso y uno hacia arriba en la posición 0.63; la canción pop sin swing tocó en la posición ⅔ en 14/14, y la balada en 12/8 en las posiciones 0·⅔ del pulso de negra con puntillo. En el modo por ½ pulso, en los acordes que cambian entre pulsos (G → G7, Esus4 → E), las notas del acorde nuevo (F, G♯) estaban en el rasgueo hacia arriba de la posición ⅔ de ese pulso y no en el de hacia abajo de ese pulso, y no hubo rasgueos aparte en la posición de medio pulso. Los rasgueos de 4, 8 y 16 beat y del modo "siguiendo el rasgueo" no difieren en nada de los de antes de añadir el swing en las 180 canciones de GuitarSet, los 18 WAV de prueba y las 11 canciones del kit (más de 220,000 rasgueos).

**Evaluación de la unidad de ⅓ pulso.** Entre las canciones de prueba, las analizadas como tresillo son 38 de GuitarSet (el compás correcto es 4/4 en todas; tienen sensación de swing o shuffle, o, en 16 de ellas, se tomó la negra con puntillo como pulso), 72 de GTZAN y 1 de las 37 sintéticas (la balada en 12/8), y ninguna de las 11 grabaciones reales del kit. En las canciones que no están en tresillo (142 de GuitarSet, 927 de GTZAN, 11 del kit), el resultado por ½ pulso también es igual que en 1.11.11, y por 1 pulso (el predeterminado) todas las canciones son iguales. Como entre los 450 cambios correctos de las 38 canciones en tresillo de GuitarSet no hay ningún cambio entre pulsos y no se puede comprobar si los cambios en las posiciones de ⅓ son correctos, se crearon aparte 8 canciones sintéticas en 12/8 con cambios en las posiciones de corchea (⅓·⅔), con 64 cambios entre pulsos y 128 sobre el pulso, y se compararon.

| Unidad de cambio de acorde | Cambios entre pulsos en su sitio en las sintéticas (±¼ de corchea) | 29 canciones de tipo popular en tresillo de GuitarSet: fundamental / mayor·menor / F de límites de cambio | 72 canciones en tresillo de GTZAN: cambios entre pulsos (por compás) |
|---|---|---|---|
| ½ pulso | 0 / 64 | 77.3% / 68.1% / 0.418 | 0.385 |
| ⅓ pulso, penalización ×1.5 | 56 / 64 | 76.7% / 67.9% / 0.446 | 0.516 |
| ⅓ pulso, penalización ×1.75 (adoptado) | 56 / 64 | 77.2% / 68.5% / 0.466 | 0.375 |
| ⅓ pulso, penalización ×2.0 | 52 / 64 | 77.3% / 68.6% / 0.468 | 0.288 |
| ⅓ pulso, penalización ×2.5 | 40 / 64 | 78.0% / 69.7% / 0.490 | 0.159 |

Los 128 cambios sobre el pulso quedaron en su sitio con todos los ajustes. Con ×1.5 el coste de cambio por pulso es el mismo que con ½ pulso, pero en GTZAN los cambios entre pulsos aumentan un 34% y la fundamental en GuitarSet baja unos 0.7 puntos porcentuales, así que se eligió ×1.75, que capta tantos cambios en las posiciones de ⅓ como ×1.5 y deja un número de cambios entre pulsos parecido al de ½ pulso. Con ×2.0 o más la puntuación en GuitarSet es mayor (como en la respuesta correcta no hay cambios entre pulsos, cuantos menos cambios, más alta sale), pero se pierden los cambios en las posiciones de ⅓ de las canciones sintéticas. Multiplicar por separado, ×1.5 en las casillas sobre el pulso y ×2.0 solo en las casillas entre pulsos, dejó en su sitio 10 cambios (14 con ×1.75) en 2 de las canciones sintéticas anteriores (66·76 BPM, 16 cambios entre pulsos), así que no se incorporó. En la prueba en el navegador (`e2e-subtick.js`), con la balada en 12/8 por ⅓ pulso suenan dos "tic" entre cada par de pulsos vecinos, en las posiciones ⅓·⅔ (con menos de 5 ms de diferencia), las pequeñas barras inclinadas de la tabla también son dos por pulso, y en la lista desplegable y en el resumen de "Aplicado" aparece "Por ⅓ pulso" (“⅓박 단위”), y en la unidad de cambio de acorde de la información del análisis, "⅓ pulso" (“⅓박”).

**Evaluación del muteo en N.C.** Primero se midió qué es N.C. en las canciones reales. En 11 grabaciones reales de música popular, N.C. ocupaba 26 de 5,149 pulsos (0.5%), casi todos en comienzos y finales silenciosos, y en 600 canciones de tipo popular de GTZAN, 426 de 34,391 pulsos (1.2%, 73 canciones), con muchos breaks de solo batería y tramos de hip hop con solo bajo y batería. En 22 canciones sintéticas con respuesta correcta (66~150 BPM, pop·acústica·EDM·hip hop·rock·vals·12/8) se incluyeron introducciones de batería, breaks de batería, pausas completas, finales en que el último acorde queda sonando, fade-outs suaves, ruido ascendente, tramos con bajo+808 y voz de rap, etc., y se compararon anotando en cada pulso la respuesta correcta (acorde, muteo, palm mute con su nota, o silencio).

| Modo de rasgueo | Número de muteos | Precisión por pulso | Exhaustividad por pulso | Muteos falsos en tramos de silencio | Nota del palm mute acertada |
|---|---|---|---|---|---|
| Siguiendo el rasgueo | 324 | 1.000 | 0.573 | 0 | 100% |
| 4 beat | 181 | 1.000 | 0.564 | 0 | 100% |
| 8 beat | 273 | 1.000 | 0.579 | 0 | 100% |
| 16 beat | 456 | 1.000 | 0.601 | 0 | 100% |
| Swing | 386 | 1.000 | 0.601 | 0 | 100% |

El tipo (muteo o palm mute) acertó en el 78~80%, y todos los fallos fueron líneas de walking bass (cuya nota cambia en cada pulso) tocadas como muteo (se consideró que un 'chas' es mejor que una nota equivocada, y solo se toca palm mute cuando una misma nota continúa en más del 60%). Los 9 tramos sintéticos con solo bajo y bombo el motor los lee como acordes (A, D, etc.), así que no son N.C. y se tocan con esos acordes. En las 11 grabaciones reales los muteos son 0 en cualquier modo, y en los WAV de prueba solo hay muteos en las dos canciones con introducción de solo batería y en la canción de prueba de palm mute. En las grabaciones reales, los lugares con ritmo en los que había que evitar tocar eran el final de 「시간을 달려서」 (casillas fuertes 50%, −23 dB: lo impide el umbral de volumen) y el comienzo de 「고민중독」 (casillas fuertes 2/16, lo impide la condición del tramo); al comparar umbrales, con una proporción de casillas fuertes del tramo de 0.10 aparecían muteos en las grabaciones reales (고민중독·이젠 안녕), con 0.20 la exhaustividad por pulso bajaba 0.58 → 0.50, y con un umbral de volumen de −24 dB aparecía un muteo al final de 「시간을 달려서」, así que se fijaron 0.15·−18 dB. Sin la condición del fragmento de compás, cuando un compás silencioso quedaba unido en un mismo tramo con el break siguiente, el 4, 8 y 16 beat y el swing ponían 13 muteos en pulsos sin sonido. Al hacer que la nota del palm mute siguiera cada pulso, en GTZAN 20 de 225 notas chocaban a un semitono con la fundamental de un acorde vecino, así que se agrupó en una sola nota y solo se tocó cuando era de la escala de la tonalidad (0 de 162). Los rasgueos fuera de N.C. no cambiaron ni uno en las 180 canciones de GuitarSet, las 999 de GTZAN, los WAV de prueba ni las grabaciones reales. En la prueba en el navegador, en la introducción de batería, los 9 muteos de siguiendo el rasgueo y los 12 de 8 beat cayeron todos sobre las casillas del metrónomo según la regla del péndulo, y desde el primer acorde hubo rasgueos normales; en la introducción de rap con bajo+808 (`ncpalm.wav`) solo se tocaron palm mutes de A5 (nota más grave 110.3 Hz).

#### Pruebas del comienzo sin acompañamiento (1.12.2)

En una canción real cuyos primeros 28 segundos, aproximadamente, son voz sin acompañamiento y sonido de gotas de agua, el motor escribía acordes como G, D7, C♯m7, C♯dim y Gm. Las medianas de este tramo son: bajo 0.04 veces la mediana de la canción, grado de monofonía 0.62, relación lateral/central 0.00 e intensidad del bombo 0.24. Se comprobó de la siguiente manera que la detección no afecta a otras canciones.

| Grupo | Canciones | Canciones con tramo sin acompañamiento |
|---|---|---|
| Kit de grabaciones reales (música popular) | 11 | 0 (puntuaciones de acordes y pulsos iguales a las de 1.12.1) |
| WAV de prueba | 19 | 0 |
| GuitarSet | 180 | 0 |
| GTZAN | 999 | 0 |
| Puntuación de las canciones sintéticas (`npm run eval`) | 37 | 0 (sin diferencias canción por canción) |

En esa canción, aunque se mezcle a mono, se convierta a 48 kHz o se recorten los 2 primeros segundos, el mismo tramo (0.95~28.8 s, compases 0~8) pasa a N.C., y desde los 28.8 s, cuando entra la guitarra, los acordes son iguales a los de 1.12.1 tanto por 1 pulso como por ½ pulso. En el tramo sin acompañamiento la guitarra acústica no toca ni rasgueos ni muteos (en 1.12.1, siguiendo el rasgueo tocaba 39 veces y el 8 beat, 45).

No se examinan los tramos parecidos a mitad de la canción. Al convertir en N.C. los 8 tramos a mitad de canción casi sin bajo del kit, en todos los casos la precisión de la fundamental de esa canción bajó entre 1.6 y 2.9 puntos porcentuales (la respuesta correcta tiene acordes), y uno de ellos, el de 197~206 s de 「恋」 (un sonido sostenido suave bajo la voz), con un grado de monofonía de 0.72 y una relación lateral/central de 0.05, no se podía distinguir por el sonido de un comienzo sin acompañamiento. Sin la condición del bombo, el comienzo de GTZAN blues.00010 (un riff de una sola línea y batería) se toma como sin acompañamiento, y sin permitir que el tramo empiece dentro de los 2 primeros pulsos ni que se salga un pulso suelto, se pierde el audio con los 2 primeros segundos recortados. En la prueba sintética `tests/acaptest.js` (8 compases de voz construida con armónicos, formantes y vibrato, seguidos de la banda), el comienzo cantado salió N.C. (38/38 pulsos), la banda, con acordes (47/47 pulsos), y la guitarra acústica tocó 0 muteos; los comienzos en los que también suenan batería (bombo en cada pulso) o un acompañamiento de bajo y acordes, y las canciones que empiezan con la banda, no se consideraron sin acompañamiento.

#### Pruebas del sonido del piano y de la dinámica de la guitarra acústica (1.13.0)

**Piano.** En grabaciones de piano reales se eligieron pulsaciones aisladas, sin otras pulsaciones fuertes antes ni después (9 fragmentos de piano solo: tramos en que solo suena el piano en 5 piezas clásicas de GTZAN y 3 canciones populares del kit de grabaciones reales; 81 pulsaciones y, para el decaimiento, las 11 que sonaron solas más de 0.8 segundos), y se midieron su ataque y su decaimiento; con la misma síntesis y vía de sonido que la aplicación (respuesta de la tabla armónica, reverberación de sala, ganancia de compensación) se tocaron 6 acordes (C, Am, F, G7, y C·F de la mano derecha) y 5 notas sueltas (C3, C4, C5, E4, A3) a intervalos de 2.6 segundos y se midieron de la misma forma.

| | 1.12 | 1.13 | Grabaciones reales |
|---|---|---|---|
| Tiempo de subida en 2~5 kHz (10 → 90%) | 12.7 ms | 3.6 ms | 5.3 ms |
| "Pum" de 80~300 Hz en las notas agudas (cuánto superan los primeros 30 ms a la línea que prolonga hacia atrás el decaimiento posterior) | 2.2 dB | 11.4 dB | 5.3 dB |
| Decaimiento en banda completa a 0.25 / 0.5 / 1 s (respecto al pico) | −2.1 / −4.4 / −7.3 dB | −3.4 / −8.3 / −15.1 dB | −5.6 / −10.4 / −17.1 dB |
| Acorde de C mantenido, tras 1 / 2 s | −5.8 / −9.8 dB | −12.3 / −18.6 dB | |
| RT60 de la reverberación de sala | 2.38 s | 1.10 s | |

En 1.12 el decaimiento era aproximadamente la mitad del de las grabaciones reales, así que al mantener un acorde sonaba casi uniforme hasta la siguiente pulsación. 1.13 se ha acercado a las grabaciones reales, pero el decaimiento a 1 segundo todavía es 2 dB menos rápido. El volumen de un renderizado de 30 segundos con el piano y la guitarra acústica activados a la vez es igual que en 1.12 (canción pop sintética −21.81 → −21.76, balada en tresillos −24.32 → −24.19, canción con pad −23.53 → −23.75 dBFS), y los picos son unos 3 dB más altos por el sonido del martillo. Al reproducir a la vez la grabación original con el volumen predeterminado de la aplicación (0.9), la proporción de tramos de 10 ms en los que el limitador de salida (−1 dBFS) reduce más de 1 dB es, en 「結露」, 1.4 → 3.2% con solo el piano activado y 5.1 → 5.4% con el piano y la guitarra acústica activados a la vez. Con todos los interruptores de 1.13 desactivados, las notas de piano y la respuesta de la tabla armónica son idénticas a las de 1.12 muestra a muestra (`npm run test:piano`).

**Dinámica de la guitarra acústica: GuitarSet.** En las 180 canciones de GuitarSet se midió en la grabación la fuerza real de cada rasgueo de la respuesta correcta (3 cuerdas o más, 8,551 rasgueos) (al RMS de −5~+60 ms en la banda de 200~2,500 Hz se le restó la mitad de la potencia de los −30~−5 ms anteriores para quitar la resonancia del rasgueo anterior; si se deja tal cual, se mezcla esa resonancia, y si se resta entera, es demasiado). Lo que se mide es la correlación (r tras restar la media de cada canción) entre la fuerza con que se oyen en la aplicación los rasgueos del motor (los emparejados con la respuesta correcta dentro de ±50 ms) y esta fuerza real. Para cuánto más se oyen los rasgueos hacia arriba que los de hacia abajo se usaron valores medidos del mismo modo sobre renderizados con la vía de sonido de la aplicación (1.12 −2.1 dB, 1.13 sin la corrección de los golpes hacia arriba +2.1 dB), y se examinaron a la vez solo guitarra y versiones tipo banda con batería sintética (hi-hat en corcheas o semicorcheas) mezclada sobre los pulsos de la respuesta correcta de GuitarSet.

| | Siguiendo el rasgueo | 8 beat | 16 beat |
|---|---|---|---|
| Solo guitarra | 0.34 → 0.55 | 0.24 → 0.58 | 0.28 → 0.59 |
| Hi-hat en corcheas | 0.29 → 0.49 | 0.12 → 0.55 | 0.19 → 0.57 |
| Hi-hat en semicorcheas | 0.29 → 0.49 | 0.12 → 0.55 | 0.20 → 0.57 |

La corrección de los golpes hacia arriba $\delta_\text{up}$ se fijó en −2 dB porque con 0 / −1 / −2 / −3 / −4 dB la media de las 9 celdas es 0.517 / 0.542 / 0.549 / 0.537 / 0.511 (en 8 de las 9 celdas, −2 da el valor más alto o empatado). En la interpretación real los golpes hacia arriba son 1.4 dB más débiles que los de hacia abajo, pero la intensidad de casilla $u$ del motor ya recoge la suavidad de los golpes hacia arriba y la dirección del motor coincide con la respuesta correcta en un 70% aproximadamente, así que encaja mejor reducirlos menos que eso. Si solo se amplían las intensidades de casilla de toda la canción, como en 1.12, los tramos tranquilos se tocan más fuerte (en 12 grabaciones reales, el cuarto de compases más tranquilo queda +0.88 dB respecto al cuarto más fuerte), y centrando con los 2 compases anteriores y posteriores queda en +0.20 dB. La tabla por posición de pulso, usada sola, es mejor que la tabla de fuerzas fija de 1.12, pero sumada después de ampliar $u$ baja la r de 8 beat 0.563 → 0.500 (en la interpretación real el primer tiempo del compás es 1.9 dB más débil que los pulsos 2 y 4), y el flujo de la banda alta da 0.476 → 0.561 en solo guitarra, pero al mezclar batería sigue al hi-hat y da 0.413 → 0.328, así que no se incorporaron. En GuitarSet cada canción dura unos 30 segundos y su volumen es uniforme, así que la ganancia del compás (dinámica por tramos) se examinó con las grabaciones reales de abajo.

**Dinámica de la guitarra acústica: 12 grabaciones reales.** Se renderizaron de principio a fin 「結露」 y las 11 canciones del kit de grabaciones reales con solo la guitarra acústica, en cada modo, y se compararon con 1.12. Los compases de volumen alto son los compases con acorde cuya ganancia del compás es −1 dB o más; el seguimiento es la correlación de rangos entre la energía de la guitarra acústica en el compás y el volumen del compás de la grabación original $L_b$ ; y tranquilo − fuerte es la diferencia de energía entre el cuarto de compases más tranquilo y el cuarto más fuerte, ordenados por $L_b$ (todos son medianas de los valores por canción).

| Modo | Seguimiento 1.12 → 1.13 (canción más baja) | Tranquilo − fuerte 1.12 → 1.13 | Diferencia de fuerza de los golpes hacia abajo en compases de volumen alto | Diferencia de energía en compases de volumen alto | Rasgueos que llegan a 0 dB (canción con más) |
|---|---|---|---|---|---|
| Siguiendo el rasgueo | −0.13 → +0.60 (+0.19) | +0.41 → −3.88 dB | −0.01 dB | +0.27 dB | 3.2% (5.7%) |
| 4 beat | +0.08 → +0.74 (+0.19) | −0.33 → −4.51 dB | −0.12 dB | +0.21 dB | 3.3% (9.7%) |
| 8 beat | −0.07 → +0.69 (+0.18) | +0.02 → −4.02 dB | −0.10 dB | +0.48 dB | 5.0% (9.2%) |
| 16 beat | −0.01 → +0.77 (+0.13) | +0.10 → −4.37 dB | +0.05 dB | +0.34 dB | 1.2% (2.7%) |
| Swing | +0.05 → +0.72 (+0.14) | −0.03 → −3.61 dB | −0.30 dB | +0.47 dB | 3.0% (6.4%) |

En siguiendo el rasgueo, 1.12 tocaba los pasajes tranquilos incluso más fuerte en 8 de las 12 canciones (en los pasajes tranquilos el ritmo de la grabación original es nítido, así que hay más rasgueos y más fuertes), y en 1.13 los pasajes tranquilos son más suaves en todas las canciones y en todos los modos. La canción con el seguimiento más bajo es fuerte de principio a fin (rango de volumen de los compases con acorde de 1.9 dB, el 84% de los compases son de volumen alto), así que casi no hay cambios que seguir. La fuerza de los golpes hacia abajo en los compases de volumen alto (ataque −5~+60 ms) se igualó a la de 1.12, y en la medida en que los golpes hacia arriba subieron 1.4~2.3 dB, la energía de los compases de volumen alto aumentó un poco (−0.3~+0.8 dB según la canción). Los −0.30 dB del swing se deben a que los golpes hacia arriba, más fuertes, entran en la resta de la potencia del tramo anterior; en banda completa es +0.08 dB. En 4, 8 y 16 beat y swing desapareció el acento con que la tabla de fuerzas fija de 1.12 tocaba el primer tiempo del compás 0.9~1.8 dB más fuerte (en la interpretación real el primer tiempo del compás es, al contrario, más débil). Los rasgueos que llegan a 0 dB (la fuerza 1.0 de 1.12) son alrededor del 10% en 4 y 8 beat según la canción, y el pico de la guitarra acústica sola subió en la canción más fuerte −3.6 → −3.0 dBFS (16 beat −5.1 → −3.3). Esto se debe a que, a igual fuerza, la capa normal tiene picos más altos que la capa fuerte (1.12).

**「結露」 por secciones.** Se examinó el volumen de los rasgueos (mediana de la sonoridad con ponderación K en los 100 ms posteriores al ataque) tomando como referencia el estribillo 1.

| Sección | Siguiendo el rasgueo 1.12 → 1.13 | 8 beat 1.12 → 1.13 |
|---|---|---|
| Estrofa 1 | +0.4 → −2.0 dB | −0.2 → −2.3 dB |
| Preestribillo | +0.6 → −2.0 dB | +0.3 → −2.0 dB |
| Interludio | +0.4 → +0.2 dB | +0.1 → +0.6 dB |
| Estrofa 2 | −0.6 → −0.3 dB | 0.0 → +0.5 dB |
| Sección tranquila | +0.9 → −7.4 dB | −0.5 → −6.0 dB |
| Break | 0.0 → −12.1 dB | −1.1 → −11.4 dB |
| Último estribillo | −0.4 → −0.3 dB | +0.2 → +0.2 dB |

También se comprobó si los rasgueos se oyen por encima de la grabación original al reproducirla a la vez con el volumen predeterminado de la aplicación (0.9) (en los primeros 100 ms, la guitarra acústica no queda más de 6 dB por debajo de la grabación original en 3 o más de las 20 bandas de 1/3 de octava de 100 Hz~8 kHz). En todas las secciones con 8 rasgueos o más, la mediana del volumen de la guitarra acústica respecto a la grabación original es de −15 dB o más (la más baja, el preestribillo, con −13.8 dB), así que también se oyen las secciones tranquilas. Si el límite de la ganancia del compás (no reducir más de 3 dB por debajo de lo que daría seguir solo el volumen de la música) se pone en 4 dB, el preestribillo queda en −15.3 dB y no cumple este criterio, así que se fijó en 3 dB. En las secciones de volumen alto (estribillos, interludio, estrofa 2) el total de rasgueos audibles es igual, 87.7 → 88.1%; en siguiendo el rasgueo, los golpes hacia abajo bajaron 96.4 → 91.7% en la medida en que se ampliaron los acentos, y los de hacia arriba subieron 63.8 → 78.3%. En 8 beat los golpes hacia abajo siguen igual y los de hacia arriba aumentaron. Al fijar una sola capa de intensidad por compás, los cambios de capa entre golpes hacia abajo vecinos bajaron 16.1 → 1.0% en siguiendo el rasgueo y 51.4 → 1.0% en 8 beat; a cambio, en 8 beat los primeros tiempos de compás que 1.12 tocaba con la capa fuerte (el 27% de los golpes hacia abajo de las secciones de volumen alto) quedaron 0.19 octavas más oscuros en los primeros 50 ms.

Con la dinámica desactivada, las listas de rasgueos son idénticas a las de 1.12 a nivel de JSON (37 canciones sintéticas, 12 grabaciones reales, 180 canciones de GuitarSet, 19 WAV de prueba y otras 14 canciones × 5 modos) y la diferencia de renderizado es de 1.5×10⁻⁷ o menos. Con ella activada, los instantes en que se toca, las direcciones, los cambios de acorde y los muteos no cambian, y los resultados del análisis (pulsos, acordes, tonalidad, tabla) son iguales en las 262 canciones. El tiempo adicional para medir el volumen de la señal lateral es de unos 5 ms en una canción de 5 minutos. `npm run test:dyn` comprueba con canciones sintéticas que los rasgueos de un tramo tranquilo (−12 dB) quedan más de 6 dB más suaves en los 5 modos, y que en una canción estéreo de volumen uniforme un tramo poco abierto a izquierda y derecha se reduce dentro del límite (3 dB).

#### Pruebas de los signos de rasgueo de la guitarra acústica (1.14.0)

`tests/e2e-gm.js` (dentro de `npm run test:ui`) lo comprueba en un navegador real. Con la guitarra acústica desactivada no hay signos y los compases miden 86px de alto; activada, 106px (101px en ancho de teléfono). En una canción pop sintética con introducción de batería (N.C.), el 8 tiempos dibujó 67 signos para los 67 rasgueos tocados (13 hacia arriba, 12 con muteo) y el modo siguiendo el rasgueo 89 para 89, y el centro de los signos en pulsos y subpulsos quedó a 0.25px como máximo del centro de las barras diagonales. Los signos, corchetes y `M` no se superponen a las barras diagonales, a la franja de nombres de acordes ni al recuadro del acorde actual, y cada corchete de muteo tiene doblez izquierdo solo en su primer trozo, doblez derecho solo en su último trozo y una sola `M` (la canción con palm mute tiene 40 rasgueos con muteo en 2 pasajes). El contraste de los signos es 4.59:1 en claro y 5.47:1 en oscuro (4.23:1 y 4.83:1 sobre un compás con el ratón encima), el de la letra `M` 15.14:1 y 13.83:1, y no hay desbordamiento horizontal a 360, 375 y 390px. La notación de guitarra eléctrica de 1.26.1 la comprueba `tests/e2e-emark.js` (8 comprobaciones, dentro de `npm run test:ui`). En la canción con palm mute tocada con la guitarra eléctrica, las 24 etiquetas son todas `P.M.`, los 9 trozos de corchete son todos discontinuos y los 22 grupos de un pulso muestran solo `P.M.` sin corchete; en la canción con introducción de batería, los 18 dead mutes son 18 signos `×` y no hay ninguna etiqueta `M`. Tocada con la guitarra acústica, la misma canción con palm mute tiene 2 etiquetas, todas `M`, y 8 trozos de corchete, todos continuos.

#### Pruebas de rasgueos hacia arriba y rasgueo lento de la guitarra acústica (1.15.0)

Al medir la intensidad de las casillas con el flujo de los picos del espectro (`tests/strum/mixscore.js`, verdad de GuitarSet dentro de los pulsos analizados), la F de solo guitarra en compás simple sube de 0.622 a 0.628, en compás compuesto de 0.617 a 0.623, y en las mezclas tipo banda con batería sintética (charles en corcheas y en semicorcheas) de 0.596 a 0.612 y de 0.595 a 0.612, con los cinco tipos de canción iguales o mejores. La F del rasgueo de 4, 8 y 16 tiempos y del swing queda casi igual: 0.471 → 0.472, 0.501 → 0.503, 0.415 → 0.414, 0.381 → 0.381. Ajustar a cada canción el umbral de los contratiempos de semicorchea deja la F en compás simple casi igual, 0.628 → 0.626 (tipo banda 0.613, 0.614); el rock sube de 0.656 a 0.685 y el cantautor baja de 0.455 a 0.441, de modo que la música popular en conjunto sube de 0.583 a 0.594. Los rasgueos hacia arriba pasaron del 14 al 20% (verdad 36%). En grabaciones reales, las canciones rasgueadas densamente en semicorcheas pasaron del 26~31% al 47~54% de rasgueos hacia arriba, y las demás quedaron igual. Rellenar los rasgueos hacia arriba siguiendo la mano (solo donde la casilla llega al percentil 65 de las mismas casillas de la canción) lleva los rasgueos hacia arriba del 20 al 35% (verdad 36%) y la dirección del 71.4 al 72.0%, más cerca de la verdad; pero como GuitarSet tiene muchas interpretaciones poco densas (0.84 rasgueos por pulso en la verdad), la F baja de 0.626 a 0.602 (tipo banda 0.595, 0.592) y la dirección en rock del 84.5 al 76.4% (F 0.584 con la mediana, 0.524 con un umbral fijo de −0.35). En 14 grabaciones reales los rasgueos hacia arriba pasaron del 1~31% al 19~54%.
Métodos no incorporados: restar el flujo de la banda alta (charles) (F de solo guitarra 0.622 → 0.611), mezclar la señal lateral abierta a izquierda y derecha (los pulsos de corchea se volvieron aún más densos), tocar hacia arriba los contratiempos de corchea cuando un compás no tiene contratiempos de semicorchea (dirección en rock 85.1 → 72.7%), y descartar los rasgueos hacia arriba que no se repiten en los compases vecinos (hacia arriba 15 → 5%, F 0.622 → 0.616) o rellenarlos (F 0.610). En la verdad de GuitarSet, los contratiempos de corchea se tocan hacia arriba un 15% en rock, un 3% en funk y un 65~87% en bossa nova y jazz, e incluso entre canciones con pocos contratiempos de semicorchea va del 0 al 100% según la canción, así que tampoco se puede decidir por canción.
Con el modo siguiendo el rasgueo, los rasgueos lentos caían en la 1.15.0 en 1 a 11 lugares por canción en 8 grabaciones reales (último acorde, antes de un clímax, acordes sostenidos más de un compás, incluidos el principio y el medio de las canciones), y en la 1.15.1 caen en 1 a 3 lugares por canción en las 14 grabaciones reales, todos en los últimos compases (último acorde, compás antes del outro, acordes sostenidos en la parte final), y un rasgueo dura unos 0.21 s a 135 BPM y unos 0.44 s a 68 BPM. `tests/e2e-gm.js` comprueba que el número de líneas onduladas es igual al de rasgueos lentos y que cada una está junto a un signo hacia abajo en la misma posición (8 tiempos 2 = 2, siguiendo el rasgueo 2 = 2) sin solaparse con las barras diagonales ni con la franja de nombres de acordes, y en la reproducción en el navegador un rasgueo de 5 cuerdas tuvo 72 ms entre cuerdas (0.288 s ÷ 4). Durante la reproducción, un signo empieza a saltar entre 0.087 y 0.098 s antes de su rasgueo (0.1 s antes, dentro de un fotograma de pantalla); el salto dura 0.33 s, es máximo (1.45 veces) y 5px arriba a los 0.125 s, se aplasta a 0.7 veces su altura a los 0.21 s y vuelve a la normalidad, y con reducir el movimiento no salta. Los resultados del análisis (pulsos, acordes, tonalidades, tabla) no cambian en ninguna de las 37 canciones sintéticas.

El timbre de la guitarra acústica se ajustó por cuerda a partir de 4,008 notas sueltas de las 180 grabaciones solo de GuitarSet: para cada cuerda se midieron la proporción de 2~6 kHz, la de 6~12 kHz, la de 3~8 kHz en los primeros 30 ms (lo chillón del ataque) y el centroide espectral, y las notas sintetizadas (con la respuesta del cuerpo) se ajustaron con los mismos rasgos. Ajustarlas exactamente a las grabaciones reales (error por cuerda 537 → 16) también oscurecía el ataque del rasgueo hasta el nivel de las grabaciones reales (proporción de 3~8 kHz en los primeros 30 ms de 1,834 rasgueos hacia abajo de las grabaciones de acompañamiento de GuitarSet: −20.1 dB), así que la 1.15.0 queda a medio camino (−13.4 dB) entre eso y el timbre anterior (−6.1 dB). Los centroides de la 6.ª a la 1.ª cuerda pasaron de 889~1,200 Hz (todas las cuerdas casi igual de brillantes) a 380, 535, 776, 926, 1,121 y 1,221 Hz, y la altura queda a menos de 0.1 cent con tonos de referencia de 444.6 Hz y 432.4 Hz. En renderizados solo de guitarra, las cuerdas simpáticas añaden un 19~31% de la energía del sonido tras la respuesta del cuerpo (la reverberación de sala anterior añadía un 2% aproximadamente), y la ganancia de compensación mantiene el volumen total a ±0.3 dB del anterior. `tests/e2e-vol.js` (dentro de `npm run test:ui`) comprueba que al bajar a la mitad el control de la guitarra solo cambia la guitarra acústica, −6.02 dB, y al bajar a un cuarto el del piano solo cambia el piano, −12.04 dB (el otro instrumento 0.00 dB), que un volumen de acordes guardado antes pasa a ambos, que los valores se mantienen al volver a abrir y que a 360, 375 y 390px los controles quedan en dos filas de dos (sin solapes ni desbordes, controles de 114px o más). Renderizar el mismo tramo da siempre el mismo sonido (el orden de variantes de las notas de guitarra vuelve a empezar en cada renderizado). 1.15.1: `tests/raketest.js` (`npm run test:rake`) comprueba en los 5 modos que, en una canción sintética de 32 compases con tramos tranquilos al principio, en medio y al final, los rasgueos lentos solo aparecen desde el compás anterior al outro (compás 27), que una canción que termina sin outro solo rasguea despacio su último acorde, y que al volver a encender los interruptores de las posiciones de la 1.15.0 reaparecen los rasgueos de los compases 3 y 15. `tests/dyntest.js` comprueba, en una canción con tramos normal, fuerte y tranquilo, que la ganancia de compás del tramo fuerte es +3.0 dB (0 dB en la 1.15.0) y la del tranquilo −9.1 dB (−6.1 dB), así que la diferencia entre ambos pasa de 6.1 a 12.1 dB. El intervalo de referencia entre cuerdas se midió en los inicios de nota por cuerda de los rasgueos de más de cinco cuerdas en las grabaciones de acompañamiento de GuitarSet (768 hacia abajo, 403 hacia arriba); en 5 grabaciones reales la velocidad por canción tiene un percentil 10 de 0.80~0.93 veces y un percentil 90 de 1.11~1.13 veces, y la mediana de un rasgueo hacia abajo de seis cuerdas es de 29~30 ms (54 ms en la 1.15.0). Renderizando 40 segundos de 3 grabaciones reales con los volúmenes por defecto, solo guitarra y solo piano, el volumen con ponderación K respecto de la música pasó de −9.0~−13.6 LU y −8.8~−13.3 LU en la 1.15.0 a −3.0~−7.4 LU y −5.8~−10.3 LU en la 1.15.1 (incluida la dinámica más amplia). Tiempo de los rasgueos (1.15.1): el momento del pico dentro de cada casilla en el modo siguiendo el rasgueo se mide ahora con interpolación parabólica entre fotogramas (`ST_TPCAL`; hasta la 1.15.0 se redondeaba a fotogramas separados 11.6 ms: en 4 canciones sintéticas el percentil 10–90 de la diferencia con el inicio real del sonido pasó de ±5~7 ms a ±3 ms). Tocar en el momento de la casilla tal cual (`ST_GRID`) bajó la F de GuitarSet de 0.580 a 0.554, así que sigue apagado. Además, la app toca la primera cuerda antes en (intervalo entre cuerdas × −0.34 hacia abajo, 1.0 hacia arriba), para que el momento en que el rasgueo suena con más fuerza (el pico de inicio en la banda media, con resolución de 1 ms) caiga en el momento del rasgueo. Renderizando solo la guitarra en 5 grabaciones reales y comparando cada rasgueo con la grabación original, antes de esto había canciones con rasgueos hacia arriba +8.4 ms tarde, y ahora la mediana por canción es de −5.8~−0.4 ms hacia abajo (mediana de las 5 canciones −0.6 ms) y −7.2~+3.8 ms hacia arriba (`tests/timingdiag.js` diagnostica los tiempos de pulsos y rasgueos en canciones sintéticas). 1.16.0: `tests/sswtest.js` (`npm run test:ssw`) comprueba en canciones sintéticas el movimiento de la mano (corcheas a 128 BPM, semicorcheas a 80 BPM, tresillos en 12/8), que el tramo fuerte repetido usa los mismos patrones (7 de 8 compases), que los tramos tranquilos son más espaciados, rasgueos hacia abajo en el pulso y hacia arriba a contratiempo, que se tocan todos los pulsos con cambio de acorde, que dos llamadas dan lo mismo y que al apagarlo se obtiene 8 tiempos. En 14 grabaciones reales (coincidencia de estado de casillas y de pulsos completos entre pulsos que son pareja de repetición), cantautor llega a 0.84~0.99 por casilla y 0.63~0.97 por pulso (0.94 y 0.85 de media), y siguiendo el rasgueo pasa de 0.747 a 0.921 por casilla y de 0.354 a 0.763 por pulso con el ajuste de repeticiones (`ST_REP`). En los 180 acompañamientos reales de GuitarSet, cantautor tiene F 0.439 y dirección 69% (rock 0.507 y 74%, cantautor 0.333 y 65%), con una F algo menor pero una dirección más acertada que 8 tiempos (0.487 y 68%), y siguiendo el rasgueo pasa de F 0.581 a 0.579. Evaluación de 1.16.0: a seis jueces de IA, con el punto de vista de un guitarrista acústico de sesión, un cantautor, un arreglista, un profesor de guitarra, un acompañante en directo y un ingeniero de grabación, se les mostró solo la fuerza rítmica del original y la notación de rasgueo de las dos versiones (sin decir cuál era cuál) y se les pidió elegir. Cantautor ganó a siguiendo el rasgueo de 1.15.1 por 39 a 9 (8 canciones), la versión con las reglas de volumen absoluto, medio tiempo, final de la canción y final de frase ganó a la anterior por 27 a 15 (8 canciones, 6 empates), y la versión con las reglas corregidas de final de frase, tramos tranquilos y cortes ganó a la anterior por 52 a 20 (12 canciones). Los dos puntos que perdió en esta última comparación (una introducción de balada con la mano en semicorcheas tocada con el ritmo suave, y una introducción con el pulso 3 vacío tocada en blancas) reciben ahora el tratamiento que eligieron los jueces mediante `SSW_QG16` y `SSW_QB24`. `npm run test:ssw` también comprueba que, con el interruptor de golpes apagados activado, los apagados caen solo en el tiempo de los pulsos 2 y 4 de los compases fuertes y que los pulsos donde cambia el acorde se siguen tocando como acordes. 1.17.0: en las 14 grabaciones reales, la parte de compases tocados igual que el anterior pasa de 0.64 a 0.34, la de la forma más usada de 0.61 a 0.41, la racha más larga de una misma forma (por canción, de media) de 12.6 a 5.4 compases, la parte de casillas tocadas donde la fuerza del original es al menos 0.3 de 0.59 a 0.64, la parte de casillas fuertes del original (1 o más) que se tocan de 0.82 a 0.88, los golpes por pulso de 1.49 a 1.46, y la coincidencia entre pulsos pareja de repetición de 0.944 a 0.938 por casilla y de 0.846 a 0.822 por pulso. En las 180 canciones de GuitarSet, F pasa de 0.439 a 0.473 y la dirección del 69% al 70%, y la parte de compases tocados igual que el anterior baja de 0.62 a 0.25 (canciones de cantautor: de 0.70 a 0.33), cerca del 0.12 (0.28) de los intérpretes reales. `npm run test:ssw` también comprueba que, en una canción sintética de 100 BPM con ritmo, la racha más larga de una forma baja de 7 a 3 compases y que todos los compases con acorde tocan el pulso 1. 1.18.0: `npm run test:piano` comprueba que el sonido Steinway aumenta el ataque de los martillos (2~5 kHz en los primeros 10 ms) más de 1.5 dB en C3 y C4 (3.1 y 2.2 dB) con un volumen dentro de ±1 dB, y que al desactivarlo suena como 1.17.0. 1.19.0: `tests/e2e-pmode.js` (incluido en `npm run test:ui`) comprueba que la interpretación de piano tiene los dos modos, que suenan al renderizar, que la mano derecha de cantautor queda más aguda que siguiendo la canción (mediana de la nota más alta 67 → 79), y que con personalidad mezcla arpegios de una nota y arpegia el acorde final hacia arriba. Un panel de seis jueces de IA (mirando solo la notación de guitarra y piano) puntuó primero con personalidad 7.2, cantautor 5.0 y siguiendo la canción 2.9 sobre 10 (17 de las 18 mejores elecciones por canción fueron con personalidad); tras corregir lo que señalaron (acordes en bloque donde la guitarra deja espacio, acordes cortos en las posiciones de la guitarra, solapamiento de registro, final), las versiones revisadas ganaron a las anteriores 18 a 0 en ambos modos. `tests/e2e-wake.js` (incluido en `npm run test:ui`) usa un wakeLock falso para comprobar que al reproducir se toma uno, que pausar y el final de la canción lo sueltan, que se vuelve a tomar cuando la página es visible después de que el navegador lo soltara, que mover la posición o pulsar rápido nunca mantiene más de uno, y que se reproduce sin errores sin wakeLock o si se rechaza. `tests/e2e-vocab.js` (incluido en `npm run test:ui`) comprueba que al abrir por primera vez el tipo de acorde es ampliado, que al elegir estándar aparece “코드 표준” en la lista de ajustes aplicados y se mantiene al volver a abrir, y que un estándar guardado hasta 1.19.0 pasa una sola vez a ampliado mientras que básico (tríadas) se mantiene. `tests/e2e-res.js` (incluido en `npm run test:ui`) comprueba que la unidad de cambio de acorde ofrece 1, ½ y ¼ pulso (1, ⅓ y ⅙ en canciones en tresillo) con ½ (⅓) por defecto, que elegir ¼ (⅙) da 4 (6) ranuras y 4 (6) barras por pulso, que el número de acordes es 1 pulso ≤ ½ ≤ ¼, y que un 1 pulso guardado hasta 1.19.0 pasa una vez a ½ pulso. `tests/e2e-auto.js` (incluido en `npm run test:ui`) comprueba que las dos opciones de interpretación empiezan por Automático como valor por defecto, que el nombre de la opción Automático y la información del análisis muestran la elección y los valores del ritmo, que con Automático los golpes de piano y los rasgueos son iguales a los del modo elegido seleccionado directamente, que la canción sintética rubato da siguiendo la canción en el piano y siguiendo el rasgueo en la guitarra, y que solo los valores por defecto guardados hasta 1.20.0 (siguiendo la canción, cantautor) pasan a Automático. Desde 1.21.0, `tests/e2e-gm.js` comprueba también que el `V` hacia arriba salta hacia arriba y el `⊓` hacia abajo salta hacia abajo (alrededor de su centro superior), según la dirección de cada golpe, y que la línea ondulada del arpegio lento salta hacia abajo y se balancea entre −12° y +9° durante el adelanto más dos pulsos. `tests/e2e-auto.js` comprueba también que la información del análisis muestra la fila “피아노 패턴” (con “자동: ” delante en Automático) y la fila “통기타 스트럼” de siguiendo el rasgueo.

#### Pruebas de los nuevos sonidos de los instrumentos (1.27.0)

Cada sonido nuevo tiene su propio interruptor, así que se comprueba por separado que con el interruptor desactivado el sonido es el de la 1.26.7 y que con él activado se comporta como el instrumento.

| Prueba | Resultado |
|---|---|
| Con los interruptores desactivados | La salida de las funciones de síntesis es idéntica a la de la 1.26.7 muestra a muestra, a 44.1 y a 48 kHz. En el renderizado del navegador la diferencia queda por debajo de −110 dBFS en todos los instrumentos, y las listas de interpretación y los ajustes guardados también son iguales |
| Batería (`npm run test:drums`) | En los tres kits × tipos × intensidades × variantes × dos frecuencias de muestreo se comprueban el pico, el primer instante, el decaimiento y el equilibrio entre bandas, los modos del parche y del aire, el número de modos de las láminas, que el sonido de la bordonera no tenga altura definida, que el rimshot no supere en más de 2 dB la caja fuerte de su kit y que las bandas, el decaimiento y la altura del rimshot, del rim click y de las baquetas coincidan con los valores medidos en golpes reales (1.28.0) |
| Sintetizador y pad (`npm run test:keys`) | La similitud entre dos notas seguidas de igual altura e intensidad (1 = sonido idéntico) es de 0.82 como máximo en el sintetizador y de 0.92 en el pad. En acordes mantenidos durante 20 y 40 segundos no hay fragmentos que vuelvan. La primera muestra es 0 y no hay chasquidos |
| Aplicación frente al cálculo de referencia | La diferencia entre el sonido de los circuitos del navegador y el calculado con las fórmulas está por debajo de −60 dB en el sintetizador y de −51 dB en el pad |
| Púa de la guitarra acústica (`npm run test:pick`) | El volumen percibido de 168 notas coincide con el de la 1.26.7 con un margen de 0.11 dB. La correlación de los primeros 60 ms entre dos rasgueos seguidos del mismo acorde baja de 1.00 a 0.41 o menos. Al elegir uno a uno los seis grosores de la acústica y los ocho de la eléctrica, el grosor con que se toca, el valor guardado y la información del análisis coinciden con él, y al cambiarlo durante la reproducción no falta ningún rasgueo |
| Púa de la guitarra eléctrica (`npm run test:pickel`) | En las canciones de los tres niveles de distorsión, la diferencia de volumen no pasa de 0.24 LU. Al pasar de un ataque suave a uno fuerte, el centroide espectral sube de 1,483 a 1,924 Hz (en la 1.26.7 no cambia) |
| Afinación del piano (`npm run test:pianoscale`) | El primer parcial de todas las notas queda a menos de 0.06 cent de la afinación diseñada, y el volumen de cada nota coincide con el de la 1.26.7 con un margen de 0.07 dB. Tiempo de síntesis: +2.6% |
| Instante del golpe del piano (`npm run test:pianohit`) | Desactivado, idéntico muestra a muestra al sonido con solo las cuerdas y la afinación de la 1.27.0. Activado, los primeros 30 ms llegan a 11.9 dB en C5~B5 y a 14.7 dB de C6 hacia arriba, a menos de 0.8 dB de un gran cola real (12.0 y 15.5). El cuerpo de 80~200 Hz varía menos de 0.1 dB hasta A4 |
| Mano izquierda del piano (`npm run test:lh`) | En una canción lenta en 12/8, los lugares donde solo se alternan fundamental y quinta durante más de cinco notas existen con el interruptor desactivado y son 0 con él activado (seis formas de tocar, tonalidad original). Los momentos, el número de notas y la mano derecha son los mismos. Las canciones en 4/4 y una a 104 BPM no cambian al activarlo |
| Sincronización exacta (`npm run test:timing`) | Se intercepta cada sonido entregado al dispositivo de audio y se comparan su instante, nota y duración con la lista de referencia. Con la página 4 y 6 veces más lenta, bloqueada 0.3 s cada 1.5 s, bloqueada una vez durante 1 s y con la pestaña oculta: 0 sonidos ausentes o tardíos en las mediciones hechas (en un ordenador ya sobrecargado puede no ser 0). Con los bloqueos de 0.3 s, en la 1.26.7 faltan o llegan tarde 99 de 644 |

En el piano, los batimientos de los armónicos en que se encuentran dos notas se redujeron así (veces por segundo, en valor absoluto).

| Intervalo | 1.26.7 | 1.27.0 |
|---|---|---|
| Octava C2–C3 (6:3) | 0.64 | 0.04 |
| Octava C4–C5 (4:2) | 0.80 | 0.12 |
| Doble octava C4–C6 (4:1) | 1.37 | 0.33 |
| Mano izquierda y mano derecha, A1–A5 | 12.5 | 3.7 |
| Mano izquierda y mano derecha, D2–D6 | 16.1 | 3.5 |

#### Pruebas de los nuevos instrumentos y de la escucha de la batería (1.28.0)

Cada novedad tiene un interruptor y, con él desactivado, la lista de lo que se toca, la tabla y los ajustes guardados son los mismos que en la 1.27.1. Las partes que escuchan se midieron sobre todo con canciones generadas cuya respuesta correcta se conoce; donde se usaron grabaciones reales, lo indica la tabla siguiente. Por eso, solo con estos números no se puede decir cuánto aciertan en discos reales.

| Elemento | Resultado |
|---|---|
| Escucha del bajo original | En 10 canciones (1,498 notas) reservadas para el final y nunca vistas antes, F 0.89 en nombre de nota e instante; se pierde alrededor de una nota de cada diez |
| Interpretación del bajo | En seis canciones generadas sencillas (4/4, 5/4, 7/4, 3/4, 6/8), las 618 notas que había que tocar se tocan en su octava. En los cinco sonidos, la altura tiene menos de 5 cent de error |
| Escucha de la batería | Tabla de abajo |
| Cuenta con baquetas | De 200 canciones generadas que empiezan contando, se oye la cuenta completa en 193 (44.1 kHz) y 197 (48 kHz). En 1,713 fragmentos de discos reales sin cuenta, 0 cuentas añadidas por error |
| Completar la batería tapada | En 40 canciones nuevas (180 versiones), escuchadas por primera vez al hacer el último ajuste de las reglas, 103 de los 105 bombos y cajas completados están donde tocó el baterista y 2, donde no tocó (los dos, bombos). En 12 canciones difíciles (36 versiones), hechas para que la banda toque exactamente en los mismos puntos que la caja y solo se detenga la batería, 1 de 21 cae en un compás en el que la batería descansa. De los 794 compases de descanso de todas las canciones generadas, ese es el único completado por error |
| Sonido de guitarra automático | Acierta en el 94% de las canciones con guitarra acústica o con guitarra eléctrica distorsionada. De 130 versiones de canciones generadas sin guitarra eléctrica, 4 se toman por eléctrica (órgano o sintetizador distorsionados, etc.) |
| Mano izquierda del piano (`npm run test:lh`) | Medianas de 47 canciones generadas: compases vecinos con la mano izquierda idéntica nota por nota, 0%; pausa al final del compás, 0.42 → 0.89 segundos; proporción de notas repetidas, 44 → 2%, y de séptimas, novenas, décimas y duodécimas, 5 → 32%. Ninguna nota choca a un semitono con la mano derecha |
| Sonido del piano (`npm run test:pianokeys`) | Los parciales 2 a 6 de C3~B3 ganan 12~17 dB respecto del primero, las doce teclas de C5~B5 se apagan cada una a su manera, los valores de las cuerdas entorchadas no se extienden de F2 hacia arriba, el sonido del martillo es más fuerte cuanto más aguda es la tecla y distinto en cada pulsación, y no falta ningún parcial al sumar los dos canales en uno. Al cambiar el lugar de escucha, el volumen varía menos de 0.35 dB, y si se cambia durante la reproducción, 0 notas cortadas |
| Compresión suave de la batería | El sonido sale en la reproducción en la misma muestra que en el renderizado. En nueve canciones, el volumen de la batería cambia entre −0.7 y −0.1 dB con el kit ligero y entre −0.4 y +0.3 dB con el de rock |
| Violín | La reproducción y el renderizado sin conexión suenan igual, y las uniones de los trozos no tienen saltos. El 97% de las notas queda a 1.5 cent como máximo de la afinación justa. En la melodía del original, con el violín tan fuerte como todo lo demás, acierta el 95% de las notas que considera claras y encuentra el 46% del total |

La escucha de la batería se midió con canciones que no se usaron ni para aprender ni para elegir. Son medidas F de los golpes (±50 ms, y solo cuentan si el tipo también es correcto); entre paréntesis, el valor de la 1.27.1 en las mismas canciones.

| Canciones de prueba | Total | Bombo | Caja | Hi-hat y platillos |
|---|---|---|---|---|
| 14 canciones generadas (56 mezclas con cuatro niveles de batería) | 0.738 (0.489) | 0.956 (0.594) | 0.834 (0.584) | 0.793 (0.715) |
| 30 canciones tocadas con sonidos grabados de baterías reales (90 mezclas) | 0.698 (0.495) | 0.961 (0.824) | 0.817 (0.556) | 0.750 (0.611) |

#### Pruebas de los cambios de instrumento y del violín (1.28.1)

Con todo lo nuevo desactivado, el análisis, el sonido y las listas que se tocan son iguales que en la 1.28.0. Si no se indica otra cosa, las canciones son sintéticas y de respuesta conocida.

| Elemento | Resultado |
|---|---|
| Detección de los compases en que cambia un instrumento | En 92 canciones nunca vistas, 60 de los 61 lugares anotados eran correctos y 1 estaba a un compás. En las 37 canciones sin cambios no se anotó nada. Encontrados: 44 de 58 en la parte grave y 16 de 54 en el teclado. En grabaciones reales se han comprobado muy pocos lugares para decir con qué frecuencia acierta |
| Interpretación al cambiar | Al reproducir 10 cambios, cada nota prevista sonó una vez, con un error de una muestra como máximo. 4,248 marcas (anchos de 320 a 1180 px) no se solaparon con ningún otro texto, y la altura de la tabla no varió |
| La sección de violines | En 12 canciones ejecutadas con un reloj simulado, hubo siempre cuatro violinistas por voz hasta en un dispositivo el doble de lento de lo normal, con 0 cambios mientras tocaban (1.28.0: de 1 a 4 violinistas, 18 cambios). Tiempo programado sin sonido: 0 segundos (1.28.0: hasta 28 segundos) |
| Nivel del violín | En nueve canciones reales, la parte del tiempo en que el original no tapa la fundamental de las notas largas de la primera línea subió del 34–94% al 75–96% (enmascaramiento calculado) |
| Tempo de las baladas lentas | De 54 canciones lentas que la 1.28.0 subía al doble o al cuádruple de su tempo, 38 están ahora bien y 4 pasaron del cuádruple al doble. El swing con walking bass no cambia. De 213 canciones hechas aparte, 6 se leen peor que con la 1.28.0, a la mitad del tempo (4 de rock rápido con bajo en una sola nota y casi sin caja, 2 de swing con bajo a dos tiempos) |
#### Pruebas de ampliación de tipos de canción (1.5.0)

Se añadieron 17 canciones de tipos que no estaban en las 18 de regresión y se compararon con 1.4.2. Son 10 canciones de tipo popular (cambio brusco de tempo, piano rubato, bajo fuera del acorde, variación de altura de cinta, K-pop·EDM, power chords de pop rock, balada R&B con acordes con barra, hip hop con batería fuerte, rock con batería muy fuerte, pop con rasgueo acústico) y 7 de géneros especiales (5/4, 7/4, jazz swing, bebop, bossa nova, metal, ambient).

El criterio de verificación es dar prioridad a la música popular. Una modificación que empeora los resultados de las canciones de música popular (las 18 de regresión, las de tipo popular y la grabación real) no se incorpora aunque mejoren los géneros especiales, y una que mejora la música popular se incorpora aunque los géneros especiales empeoren un poco.

| Grupo | Elemento | 1.4.2 | 1.5.0 |
|---|---|---|---|
| 18 canciones de regresión | Pulsos, primer tiempo, acordes, tonalidad | 100%, 100%, 98.6%, 18 canciones | Igual |
| 10 canciones de tipo popular | Pulsos | 95.7% | 99.6% |
| | Clics a contratiempo | 16 | 1 |
| | Primer tiempo | 95.7% | 99.5% |
| | Acordes (exactos) | 88.1% | 97.0% |
| 7 canciones de géneros especiales | Pulsos | 80.0% | 93.8% |
| | Primer tiempo | 74.4% | 93.2% |
| | Acordes (exactos) | 52.7% | 56.0% |
| Grabación real | Coincidencia con 1.4.2 | | Acordes 100%, primer tiempo 66/66, pulsos 257/257 |

Por canción, los pulsos de la canción con cambio brusco de tempo pasaron de 64→93/96 (contratiempos 16→1); los compases de 5/4 y 7/4 se determinan correctamente (primer tiempo 16/16, 12/12); los pulsos del bebop, de 24→96/96; la canción con bajo fuera del acorde, de 50→100%; la balada R&B con acordes con barra, de 82→91%; y la canción de power chords de pop rock, de 50→88%.

**Métodos comparados pero no incorporados**

| Método | Música popular | Géneros especiales | Decisión |
|---|---|---|---|
| Variantes con extensiones 9·13 de los acordes de séptima | Cambia el 18% de los acordes de la grabación real (A♭→A♭maj7, etc.) | Coincidencia en la familia del jazz swing 28→32% | No incorporado |
| Separación armónica/percusiva (HPSS) | Sin cambios; cambia un 3% de los acordes de la grabación real; el doble de tiempo de análisis | Acordes exactos 56→61% | No incorporado |
| Croma por descomposición de notas NNLS | Acordes de regresión 98.6→97.4%, tipo popular 97.0→95.7% | Acordes exactos 56→63% | No incorporado |
| Modelo bar pointer | Clics a contratiempo en regresión 47→304, primer tiempo 100→56.7% | Primer tiempo 93→44% | No incorporado |

El modelo bar pointer está pensado para usarse con las activaciones de pulso y primer tiempo de una red neuronal entrenada, así que con curvas de ataque y acento hechas a mano no logró distinguir el nivel del pulso ni el compás. Los cuatro métodos siguen en el motor como ajustes desactivados, de modo que se puede repetir la misma comparación.

#### Pruebas de cambio de compás y visualización del tempo (1.6.0)

| Canción | Correcto | Resultado |
|---|---|---|
| Pop, 4/4 → 3/4 → 4/4 (8 compases cada uno) | 3/4 desde el compás 9, 4/4 desde el compás 17 | Igual, primer tiempo 24/24 |
| Estrofa de vals → estribillo en 4/4 | 4/4 desde el compás 9 | Igual, primer tiempo 20/20 |
| Cambio brusco de tempo 96 → 132 | 132 desde el compás 13 tiempo 1 | Igual |
| Balada que se ralentiza un 15% en la segunda mitad | La segunda mitad pasa poco a poco de 72 → 63 | Del compás 11 tiempo 2 al compás 20 tiempo 4, poco a poco 72 → 63 (marco hexagonal); píldora blanca 63 en el compás 20 tiempo 4 |
| 35 canciones con compás constante y la grabación real | Sin cambio de compás | 0 cambios de compás falsos |
| Las 36 canciones restantes y la grabación real | Sin tramos de cambio gradual | 0 marcos hexagonales |

Incluso tras activar el modelo de cambio de compás, los pulsos, primeros tiempos, acordes y tonalidades de las 37 canciones comparadas con 1.5.0 fueron todos iguales, y la grabación real coincidió con 1.4.2 en acordes 100%, primer tiempo 66/66 y pulsos 257/257. En el piano rubato, cuyo tempo oscila aleatoriamente hasta ±12%, apareció una marca en un único lugar donde se acelera de golpe más de un 12%.

#### Banco de pruebas con grabaciones reales (1.10.0)

En 1.10.0, al corregir las reglas del nivel de pulso, el primer tiempo y los nombres de acordes, se comparó con 1.9.4 usando grabaciones reales con respuestas correctas anotadas por personas. GTZAN tiene respuestas de pulso y primer tiempo para 998 extractos de 30 segundos de 10 géneros, y GuitarSet tiene respuestas de acordes, pulsos y primeros tiempos para 180 acompañamientos de guitarra solista. Pulsos y primeros tiempos se midieron con el valor F de emparejamientos uno a uno dentro de ±70 ms, y los acordes contando si la fundamental y la familia mayor/menor (maj·7·maj7 como mayor, m·m7 como menor) coinciden en el punto medio del pulso correcto (en GuitarSet, la respuesta es la del lead sheet). El grupo de música popular comprende blues, country, disco, metal, pop y rock de GTZAN, y rock, cantautor y funk de GuitarSet.

| Datos | Elemento | 1.9.4 | 1.10.0 |
|---|---|---|---|
| 600 canciones de música popular de GTZAN | F de pulso / F de primer tiempo | 0.829 / 0.557 | 0.837 / 0.608 |
| | Canciones con tempo y pulso correctos / canciones a la mitad de tempo | 452 / 54 | 465 / 39 |
| Las 998 canciones de GTZAN | F de pulso / F de primer tiempo | 0.786 / 0.511 | 0.794 / 0.556 |
| | Canciones anotadas con 3, 5 o 7 pulsos | 221 | 104 |
| 108 canciones de música popular de GuitarSet | F de pulso / F de primer tiempo | 0.656 / 0.550 | 0.663 / 0.568 |
| | Fundamental del acorde / mayor·menor | 81.7% / 68.5% | 81.9% / 69.0% |
| Las 180 canciones de GuitarSet | Fundamental del acorde / mayor·menor | 77.0% / 66.8% | 77.8% / 67.9% |

Los valores F del primer tiempo de GTZAN por género subieron todos: blues 0.328 → 0.361, country 0.778 → 0.794, disco 0.676 → 0.708, metal 0.363 → 0.476, pop 0.676 → 0.717, rock 0.519 → 0.593, hip hop 0.482 → 0.541, reggae 0.634 → 0.679, jazz 0.349 → 0.360, clásica 0.293 → 0.315. Por canción, de las 600 de música popular, 61 subieron más de 0.05 en F del primer tiempo y 34 bajaron. De las que bajaron, 22 son casos en que una canción en 4/4 que se anotaba erróneamente como 7/4, 5/4 o 3/4 se corrigió a 4/4 y perdió algunos primeros tiempos que acertaba por casualidad; las canciones cuyo primer tiempo empeoró con el mismo compás son 8. En GuitarSet, dos canciones de funk (114 BPM) se corrigieron de la mitad de tempo al tempo correcto y, al hacerse más densos los pulsos, la fundamental del acorde bajó entre 6 y 9 puntos porcentuales.

También se comprobó con tres grabaciones de canciones populares. 「고민중독」 (Gomin jungdok) se midió con una respuesta correcta obtenida alineando por compases un gráfico de acordes publicado con la batería y el bajo del audio (solo el 62% de tramos en que se puede tener certeza), y en 「크리스마스의 기억」 (Keuriseumaseuui gieok) solo se miraron el tempo conocido (170 BPM) y el compás.

| Canción | Elemento | 1.9.4 | 1.10.0 |
|---|---|---|---|
| QWER 「고민중독」 (correcto: 178 BPM, 4/4, 129 compases) | Tempo | 89.0 (mitad de tempo sobre la caja) | 177.9 |
| | F de pulso / F de primer tiempo / compases irregulares | 0.64 / 0 / 9 | 0.96 / 0.95 / 3 |
| | Fundamental del acorde / mayor·menor (por pulso) | 61.6% / 50.5% | 85.5% / 83.5% |
| | Acordes por compás | 66.7% | 91.3% |
| | Proporción de nombres con añadidos como 7 o sus | 91% | 67% |
| | Tonalidad | E menor → F menor | G mayor → A♭ mayor (desde el compás 104, igual que la respuesta correcta) |
| Warak 「크리스마스의 기억」 (170 BPM) | Tempo / compases irregulares | 85.0 / 3 | 170.1 / 2 (primer y último compás de la canción) |
| 기현 (Kihyun) 「세월이 가면」 (Sewori gamyeon) | Coincidencia con 1.4.2 (acordes, primer tiempo, pulsos) | 97.7%, 66/66, 257/257 | Igual |

Los pulsos, primeros tiempos, acordes y tonalidades de las 37 canciones sintéticas (18 de regresión, 10 de tipo popular, 9 de géneros especiales) y de 37 canciones sintéticas nunca vistas son iguales, canción por canción, a los de 1.9.4.

#### Verificación con 5 grabaciones reales (1.10.3)

Se comprobaron tempo, compás, posición de los compases, tonalidad y acordes con cinco canciones populares de distintos géneros e idiomas. La posición de los compases se comparó con un analizador independiente (madmom: seguimiento entrenado de pulso y primer tiempo y reconocimiento de acordes mayores/menores), y los acordes se midieron cada 0.1 s (fundamental, familia mayor/menor) contra una respuesta correcta obtenida alineando por pulsos gráficos de acordes publicados con el audio y, donde el gráfico y el audio difieren (arreglos de versiones, etc.), midiendo las bandas del bajo y de la armonía. Por derechos de autor, no se distribuyen las respuestas correctas ni los resultados de madmom; solo se indican las puntuaciones. Para 「여래아」 (Yeoraea) no hay gráfico de acordes publicado, así que solo se miraron tempo, compás, compases y tonalidad.

| Canción | Tempo (valor publicado) | Compás | Coincidencia de primer tiempo (madmom) | Tonalidad | Fundamental / mayor·menor 1.10.2 → 1.10.3 | madmom con la misma puntuación |
|---|---|---|---|---|---|---|
| 여자친구 (GFRIEND) 「시간을 달려서」 (Sigan-eul dallyeoseo) | 112.0 (112) | 4/4 | 0.96 → 0.99 | F menor | 89.0% / 86.2% → 89.5% / 86.8% | 83.7% / 84.0% |
| 「もう恋なんてしない」, versión con voz femenina (7 semitonos más alta y un 5% más rápida que la original) | 109.9 | 4/4 | 0.99 | B mayor | 90.1% / 92.9% → 90.4% / 92.9% | 84.1% / 88.1% |
| あいみょん 「マリーゴールド」 | 106.0 (106) | 4/4 | 0.96 | D mayor | 89.4% / 88.9% → 90.4% / 89.9% | 92.9% / 92.9% |
| YOASOBI 「夜に駆ける」 | 130.0 (130) | 4/4 | 1.00 | C menor → B menor → D menor | 88.6% / 80.6% → 88.6% / 80.5% | 83.4% / 82.7% |
| 시드 사운드 (Seed Sound) 「여래아」 | 90.0 | 4/4 | 1.00 | C menor → D menor (1.10.2: C menor → F mayor) | Sin gráfico | - |

En las cinco canciones el nivel de tempo y el compás son correctos, y la posición de los compases coincide con madmom y con los gráficos de acordes. Los dos primeros compases de 「시간을 달려서」 se corrigieron en 1.10.3, y las barras de compás de la introducción de 「マリーゴールド」 en 1.10.4. Como madmom también detecta la introducción de 「マリーゴールド」 de otro modo (1.78·4.78 s), la coincidencia del primer tiempo sigue en 0.96; las barras de compás se comprobaron con el período y el punto de inicio con que se repite el riff de la introducción. Las modulaciones de un semitono abajo y arriba de 「夜に駆ける」 existen de verdad; la tonalidad medio tono más baja se mostraba hasta 1.10.3 dos compases antes (compás 102) y desde 1.10.4 se muestra en el compás 104, donde empieza el estribillo en B menor. La mayoría de los errores de acordes restantes son: la melodía cantada o notas tenidas se mezclan en la banda armónica y se lee un acorde vecino con muchas notas comunes (A → Bm7/A, G7 → Gm7, C → Cm7, etc.); se pierden acordes cortos de medio compás o de un pulso; y una sus4 que resuelve en tríada se funde en un solo acorde. Un método que reducía el peso del registro agudo subió la fundamental entre 0.6 y 1.1 puntos porcentuales en estas cinco canciones, pero empeoró la balada R&B sintética, GuitarSet y 「고민중독」 (Gomin jungdok), así que no se incorporó.

1.10.4 (rejilla de la introducción, ajuste fino de los bordes de modulación) no cambió los acordes, los demás compases ni los demás bordes de tonalidad de las cinco canciones, y las 37 canciones sintéticas, las 18 de regresión, las pruebas de tonalidad y números romanos, GuitarSet, los acordes·primeros tiempos·pulsos de 「고민중독」 y 「세월이 가면」 (Sewori gamyeon), Warak y las puntuaciones de GTZAN siguen todos igual. El borde de tonalidad se movió un compás hacia la respuesta correcta en 「고민중독」, y en 9 puntos de los 1000 extractos de 30 segundos de GTZAN sin respuesta de tonalidad (clásica 3, metal 4, jazz y rock 1 cada uno) y en 1 canción de GuitarSet la marca de modulación se desplazó 1~2 compases hacia atrás (al ser extractos cortos, la mayoría parecen modulaciones que en realidad no existen).

Otros resultados de pruebas de 1.10.3: las 37 canciones sintéticas son iguales canción por canción; 「고민중독」, fundamental 85.5% → 85.9%, mayor·menor 83.5% → 83.8%; música popular de GuitarSet, fundamental igual (81.9%) y F del primer tiempo 0.568 → 0.574; los 6 géneros populares de GTZAN, F de pulso y de primer tiempo iguales con compases irregulares 711 → 695; y 「세월이 가면」 sigue igual que 1.4.2 con 97.7%, 66/66, 257/257.

#### Kit de verificación con 10 grabaciones reales (1.11.0)

A las cinco canciones de 1.10.3 se añadieron cinco de distintos géneros y velocidades (김종국 (Kim Jong-kook) 「이 사람이다」 (I saramida), 015B 「이젠 안녕」 (Ijen annyeong), versión en directo de 박명수 (Park Myung-soo) 「바다의 왕자」 (Badaui wangja), y versiones con voz femenina de 디셈버 (December) 「별이 될게」 (Byeori doelge) y 피노키오 (Pinocchio) 「사랑과 우정 사이」 (Saranggwa ujeong sai)) y 「세월이 가면」 (기현 (Kihyun), banda sonora de 응답하라 1988 (Reply 1988)), para crear un kit de verificación con 10 grabaciones reales con respuestas de acordes. Para cada canción se alinearon al menos dos gráficos de acordes publicados con los pulsos del audio; donde el gráfico y el audio difieren, se decidió midiendo las bandas del bajo y de la armonía; y luego se volvió a comprobar por separado con ojo crítico (se corrigieron entre 1 y 9 puntos por canción), creando las respuestas junto con las de pulso, primer tiempo y tonalidad. Por derechos de autor, las respuestas no se distribuyen. 「여래아」 quedó fuera porque no tiene gráfico publicado, y 「고민중독」 se puntúa por separado.

Las reglas y los valores se eligieron solo con las cuatro primeras canciones, 「고민중독」, GuitarSet y las canciones sintéticas; las cinco nuevas y 「세월이 가면」 no se miraron al elegir los valores y solo se midieron al final.

| Canción | Fundamental / mayor·menor 1.10.5 → 1.11.0 | madmom con la misma puntuación |
|---|---|---|
| 여자친구 「시간을 달려서」 | 89.3% / 86.5% → 91.8% / 90.0% | 83.7% / 84.0% |
| 「もう恋なんてしない」, versión | 90.4% / 92.6% → 92.8% / 94.1% | 84.1% / 88.1% |
| あいみょん 「マリーゴールド」 | 90.4% / 89.8% → 97.0% / 94.9% | 92.9% / 92.9% |
| YOASOBI 「夜に駆ける」 | 88.6% / 80.5% → 90.7% / 85.0% | 83.4% / 82.7% |
| 김종국 「이 사람이다」 | 87.6% / 83.5% → 90.0% / 85.6% | 83.3% / 80.9% |
| 015B 「이젠 안녕」 | 85.8% / 83.2% → 91.0% / 88.8% | 83.2% / 82.7% |
| 박명수 「바다의 왕자」, versión en directo | 94.0% / 93.6% → 99.3% / 99.3% | 90.3% / 90.3% |
| 디셈버 「별이 될게」, versión | 90.4% / 89.8% → 90.9% / 88.5% | 88.6% / 88.5% |
| 피노키오 「사랑과 우정 사이」, versión | 97.7% / 96.2% → 98.0% / 95.8% | 91.1% / 91.9% |
| 기현 「세월이 가면」 | 88.4% / 84.8% → 94.7% / 91.2% | 90.8% / 89.8% |
| Las 4 primeras (canciones usadas para elegir valores) | 89.7% / 87.2% → 93.3% / 91.0% | 86.5% / 87.3% |
| Las 6 siguientes (no vistas al elegir valores) | 90.8% / 88.6% → 94.0% / 91.5% | 88.0% / 87.5% |
| Las 10 canciones | 90.4% / 88.0% → 93.7% / 91.3% | 87.4% / 87.4% |

La puntuación comprueba, en cada muestra de 0.1 s, si la fundamental y la familia mayor/menor del acorde del motor coinciden con alguna de las etiquetas correctas, y los lugares sin acorde (antes del primer tiempo, al final) también cuentan como error. La tabla del apartado de 1.10.3 usa una puntuación antigua que difiere en cómo busca el acorde correspondiente a cada instante y en que excluye esas muestras del denominador mayor/menor, por lo que los valores difieren entre 0.1 y 0.7 puntos porcentuales.

La fundamental subió en las 10 canciones, y las muestras con fundamental errónea bajaron del 9.6% al 6.3% (lecturas como acorde vecino con muchas notas comunes 5.0% → 3.6%). Mayor·menor bajó un poco en 「별이 될게」 y 「사랑과 우정 사이」. La proporción en que coinciden fundamental y calidad (mayor, menor, 7, maj7, m7, sus, etc.) subió del 64.3% al 66.0% (en las cuatro primeras canciones, cuyos gráficos correctos solo anotan tríadas, esta proporción es baja de por sí). Pulsos, primeros tiempos y tonalidades siguen igual en las 10 canciones. 「이젠 안녕」 (correcto: 71 BPM) y 「사랑과 우정 사이」 (64 BPM) se detectan al doble de tempo, contando corcheas como pulsos; si se amplían las condiciones de la verificación del nivel de pulso, más canciones de GTZAN con el tempo correcto bajan a la mitad, así que no se corrigió (4-8).

**Cambio del criterio de prueba de 「세월이 가면」 a una respuesta correcta (1.11.0).** Hasta entonces, la regresión de esta canción se comprobaba por la coincidencia con el resultado de 1.4.2 (coincidencia de acordes 97.7%, primer tiempo 66/66, pulsos 257/257), pero el propio resultado de 1.4.2, comparado con la respuesta correcta, tenía una fundamental de un 88%. Desde 1.11.0 se compara con la respuesta correcta y se considera regresión quedar por debajo de los valores registrados (fundamental 94.7%, mayor·menor 91.2%, calidad 78.1%, F de pulso 0.948, F de primer tiempo 0.937); la coincidencia con 1.4.2 queda solo como referencia (en 1.11.0, acordes 85.9%, primer tiempo y pulsos iguales, 66/66 y 257/257).

Otros resultados de pruebas de 1.11.0: 37 canciones sintéticas, fundamental 96.52% → 96.81%, familia mayor/menor 95.60% → 95.78% (mejoran tres canciones —bebop, jazz swing y balada R&B— y el resto queda igual; pulsos y primeros tiempos iguales); 「고민중독」, fundamental 85.9% → 93.3%, mayor·menor 83.8% → 88.2%; música popular de GuitarSet, fundamental 81.87% → 82.47%, mayor·menor 68.97% → 69.72%; todo GuitarSet, fundamental 77.87% → 78.35%; las 18 de regresión, las pruebas de tonalidad y números romanos y los pulsos·primeros tiempos·compases de GTZAN y Warak quedan igual. En GTZAN cambió la tonalidad de 23 de las 1000 canciones; comparadas con las respuestas de tonalidad publicadas para GTZAN (Lerch), 7 cambiaron a correctas y 5 a incorrectas (el resto no tiene respuesta o ambas son incorrectas), con lo que la precisión de tonalidad de los 6 géneros populares subió del 55.3% al 56.0% (puntuación MIREX, que da crédito parcial a relativas y quintas, 64.4% → 65.0%). Los archivos estéreo tardan en analizarse un 40% más por canción (media de las 10 del kit 2.9 s → 4.0 s, mismo ordenador).

#### Verificación de 1.11.8 (acorde de un pulso en el primer tiempo del compás)

El segundo compás de 「해질녘 예스터데이」 (Haejilnyeok yesuteodei) toca A♯m7 en el primer tiempo y D♯m7 a partir del segundo. Mirando solo el primer tiempo, A♯m7 supera a D♯m7 por 3.79, pero es menos que la penalización por cambiar de acorde en el segundo tiempo (4.0), así que en 1.11.7 todo el compás salía como `D♯m7`.

Al principio solo se puso una condición de puntuación: "si en el primer tiempo otro acorde supera por más de 3.5 y en el segundo tiempo el acorde actual es mejor, el primer tiempo pasa a ese acorde". Con ello cambiaron 102 de las 1,268 canciones de prueba, y las 6 canciones de GuitarSet (que tiene respuestas de acordes) cuya puntuación se movió empeoraron todas. Según las respuestas, en todos esos lugares el nuevo acorde empezaba ya en el primer tiempo, y el otro acorde visto en el primer tiempo era la reverberación del acorde anterior mezclada con el nuevo. La diferencia de puntuación no permitía separar esta canción de aquellas (GuitarSet 00_Jazz3-150-C tenía una diferencia de 3.94, mayor que esta canción). Una condición que dividía el primer tiempo en dos y comprobaba si también ganaba en el medio pulso posterior no se usó, porque precisamente el A♯m7 de esta canción es débil en la parte posterior (0.88).

Si los dos acordes se tocaron realmente por separado se distinguió por el comienzo del sonido (ataque). En esta canción, las notas exclusivas de A♯m7 suenan de nuevo 2.25 veces más fuerte en el primer tiempo, las exclusivas de D♯m7 2.03 veces en el segundo, y los bajos de los dos acordes son distintos. Los 6 puntos erróneos de GuitarSet tenían un ataque débil en el primer tiempo (3 por debajo de 1.2 veces), no se volvía a tocar el acorde original en el segundo tiempo (2), o los dos acordes tenían el mismo bajo (1). Para el umbral de ataque se usó el mismo 1.2 que en la decisión de ligado (gris).

| Condición | Canciones que cambian (de 1,268) | Puntuación de acordes en GuitarSet |
|---|---|---|
| Diferencia de puntuación de 3.5 o más | 102 | Empeoran 6 canciones |
| + condiciones de ataque y bajo, diferencia de 3.0 o más | 51 | Empeoran 2, mejora 1 |
| + condiciones de ataque y bajo, diferencia de 3.25 o más | 34 | Ninguna cambia |
| + condiciones de ataque y bajo, diferencia de 3.5 o más (adoptada) | 23 | Ninguna cambia |

Con 3.25 tampoco empeoró nada en las canciones con respuesta, pero como está cerca de 3.0, donde aparecen canciones que empeoran, se fijó 3.5 para dejar margen. Con la condición final cambian 23 canciones (uno o dos compases cada una). En 「해질녘 예스터데이」 el segundo compás volvió a ser `A♯m7 D♯m7`, y se añadió D♭ en el primer tiempo del compás 93, cerca del final (`A♭sus4 Fm7/C B♭m7` → `D♭ A♭sus4 Fm7/C B♭m7`). En 「고민중독」 del kit de grabaciones reales se añadió B7/F♯ en el primer tiempo de un compás hacia 2:21, pero es una casilla sin acorde anotado en el gráfico correcto, así que la puntuación no cambia (el archivo m4a de la misma canción, igual). Las 20 restantes son canciones de GTZAN sin respuestas de acordes. Las 18 de regresión, las pruebas de tonalidad y números romanos, la puntuación de las 37 canciones sintéticas, la prueba con respuesta correcta de 「세월이 가면」 y la puntuación de acordes y pulsos de las 180 canciones de GuitarSet son iguales que en 1.11.7, y las canciones que cambiaron conservan pulsos, primeros tiempos, compases y tonalidades.

#### Verificación de 1.11.7 (desfase local en la introducción)

En 「해질녘 예스터데이」 (Haejilnyeok yesuteodei), que nos señaló un usuario, la introducción es de piano hasta los 10.88 s, cuando entra la batería, y los pulsos se detectaban de forma irregular con intervalos de 0.40~0.53 s, con lo que los acordes se desajustaban desde el primer compás. Al prolongar hacia atrás el período de pulso de la parte principal (0.455 s, 132 BPM) se llega exactamente al primer sonido (3.14 s), y casi todos los ataques del piano de la introducción caen en posiciones de semicorchea de esa rejilla (51 de 58 picos de ataque dentro de ±25 ms), lo que confirmó que la canción se hizo con un tempo fijo de 132 BPM desde el principio. Hasta entonces, los pulsos seguían las anticipaciones de semicorchea (5.31·9.40 s, etc.) y llegaban hasta 0.12 s antes. En 1.11.7 los pulsos de la introducción se colocan con intervalos de 0.455 s, y el tercer compás pasó de `G♯m G♯m7` a `G♯m7 C♯7` (progresión que desciende por quintas). Sin embargo, el segundo compás pasó de `A♯m7 D♯m7` a `D♯m7`: en la rejilla correcta, A♯m7 solo suena en el primer tiempo (y una semicorchea), así que ese acorde corto de un pulso se fundió con el vecino. Esto se corrigió en 1.11.8 (véase la verificación de 1.11.8 más arriba). El primer compás pasó de `B G♯7/F♯` a `G♯m7/B`, y fuera de la introducción, al reunir las puntuaciones de acordes entre tramos repetidos, los pulsos cambiados de la introducción se usaron como pareja y el cuarto tiempo del compás 44 pasó de `Em7` a `Cmaj7` (por las notas de ese pulso, Em7 es más plausible). El resto de los compases sigue igual.

En las 1,268 canciones de prueba se fueron añadiendo condiciones una a una y se contaron las canciones que cambiaban. Solo con las condiciones de tempo uniforme, desviación local y ajuste a semicorcheas cambiaban 4 canciones (2 de GTZAN con las mismas puntuaciones de pulso y primer tiempo); en GuitarSet 05_Funk2-119-G las puntuaciones de pulso y primer tiempo eran iguales, pero aparecía un compás de distinta longitud y la fundamental bajaba de 0.254 → 0.222 y mayor·menor de 0.316 → 0.263, así que se excluyó añadiendo una condición de evidencia de tempo fijo (al menos 30 picos de ataque, ajuste a semicorcheas de al menos 0.85). Esta canción es una guitarra sola de principio a fin, con solo 19 ataques en la introducción y un ajuste de 0.84. Con la condición final solo cambia 「해질녘 예스터데이」; las otras 1,267 canciones, las 18 de regresión, las pruebas de tonalidad y números romanos, la puntuación de las 37 canciones sintéticas, el kit de grabaciones reales, la prueba con respuesta correcta de 「세월이 가면」 (Sewori gamyeon) y las puntuaciones de GTZAN y GuitarSet son iguales que en 1.11.6. Como entre las canciones de prueba no hay otra con una introducción así (canción a tempo fijo que empieza sin batería, con anticipaciones de semicorchea), todavía no se ha medido cuántas otras canciones corrige esta regla.

#### Verificación de 1.11.6 (comprobación del nivel de pulso 3:2)

Con el mismo método que en 1.11.5, para cada una de las 119 canciones —de las 125 cuyo pulso parece dividirse en tres— que la comprobación 4:3 no cambia, se generaron de antemano los resultados volviendo a detectarlas a un tempo 3/2 veces más rápido, y se fueron añadiendo condiciones una a una.

| Condición | Canciones que cambian | Mejoran | Empeoran (pulso o primer tiempo) |
|---|---|---|---|
| Cambiar todas sin condiciones | 119 | 34 | 84 |
| El nuevo pulso no es de tresillo y está entre 60~240 BPM | 107 | 32 | 75 |
| + agrupación por cambios de armonía $G \ge 0.05$ | 48 | 26 | 22 |
| + razón de puntuaciones sin distribución a priori de al menos 0.93 | 12 | 9 | 3 |
| + razón de acento en las nuevas posiciones de pulso de al menos 1.05 | 9 | 8 | 1 (un acompañamiento de guitarra, primer tiempo) |
| + el nuevo pulso se divide claramente en dos corcheas (1.4 veces) | 8 | 8 | 0 (en pulso y primer tiempo) |
| + nuevo tempo de al menos 90 BPM (adoptada) | 7 | 7 | 0 |

Al ejecutar la puntuación de acordes de GuitarSet en la etapa de 8 canciones, 02_BN2-166-Ab (12/8, 56 BPM → 4/4, 83 BPM, la mitad del correcto 166) mejoró en pulso y primer tiempo, pero la precisión mayor·menor de los acordes bajó de 0.44 a 0.22, así que se excluyó subiendo el límite inferior del nuevo tempo de 60 a 90 BPM. Las canciones que cambiaron son estas 7.

| Canción | Qué cambió | Comparación con la respuesta correcta |
|---|---|---|
| GTZAN metal.00017 | 12/8, 144 BPM → 4/4, 216 BPM (correcto: 217) | F de pulso 0.38 → 0.76, F de primer tiempo 0.04 → 0.70 |
| GTZAN metal.00034, metal.00094 (el mismo audio incluido dos veces) | 12/8, 107 BPM → 4/4, 160 BPM (correcto: 159) | F de pulso 0.38 → 0.88, 0.37 → 1.00 / F de primer tiempo 0.12 → 0.35, 0 → 0 |
| GTZAN rock.00064 | 12/8, 102 BPM → 5/4, 152 BPM (correcto: 152, también con compases de 5 pulsos) | F de pulso 0.39 → 1.00, F de primer tiempo 0.21 → 1.00 |
| GuitarSet 01_Rock1-130-A | 12/8, 87 BPM → 4/4, 130 BPM | F de pulso 0.40 → 0.99, F de primer tiempo 0.29 → 0.96, fundamental 0.83 → 0.96, mayor·menor 0.81 → 0.96 |
| GuitarSet 02_Rock3-148-C | 6/8, 98 BPM → 4/4, 150 BPM | F de pulso 0.40 → 0.60, F de primer tiempo 0.28 → 0.63, fundamental 0.87 → 0.97, mayor·menor 0.76 → 0.87 |
| GTZAN jazz.00086 | 12/8, 137 BPM → 5/4, 206 BPM (el doble del correcto 104) | F de pulso 0.28 → 0.59, F de primer tiempo 0.12 → 0.17 |

Las 6 primeras quedaron en el tempo correcto, y jazz.00086 (que en realidad tenía un error 4:3) quedó al doble del correcto, así que ahora se puede arreglar con el botón ÷2 de la corrección (antes estaba en 12/8 y no se podía arreglar con el botón). Las canciones de prueba con el mismo error (anotadas en 12/8 o 6/8 con un tempo 2/3 del correcto) son 28: 10 de GTZAN y 18 de GuitarSet; de ellas, 6 quedaron en el tempo correcto. Las restantes no superaron una o más condiciones (sobre todo la razón de puntuaciones de 0.93). Si se baja ese umbral, también cambian —y empeoran— acompañamientos de guitarra (00_BN1-129, etc.) en los que el tempo es correcto pero los pulsos se pegan a los contratiempos, así que no se amplió. Al analizar por separado las 1,268 canciones y compararlas con 1.11.5 (límite inferior de 60 BPM), todo fue igual salvo las 7 canciones anteriores y 02_BN2-166, y tras subir el límite inferior a 90 se volvieron a ejecutar las 125 canciones cuyo pulso parece dividirse en tres, confirmando que solo 02_BN2-166 volvió al resultado de 1.11.5. En la puntuación de acordes de las 180 canciones de GuitarSet solo mejoran estas 2 y el resto queda igual; las 18 de regresión, las pruebas de tonalidad y números romanos, la puntuación de las 37 canciones sintéticas, el kit de grabaciones reales, la prueba con respuesta correcta de 「세월이 가면」 y la tonalidad de GTZAN son iguales que en 1.11.5.

#### Verificación de 1.11.5 (comprobación del nivel de pulso 4:3)

En las mismas 1,268 canciones de prueba que en 1.11.4, para cada una de las 125 canciones cuyo pulso parece dividirse en tres (anotadas en 12/8 o 6/8) se generaron de antemano los resultados volviendo a detectarlas a un tempo 4/3 veces más lento, y se fueron añadiendo condiciones una a una contando las canciones que cambiaban. En las canciones con respuesta correcta, se consideró que empeoraban si bajaba cualquiera de los dos, F de pulso o F de primer tiempo.

| Condición | Canciones que cambian | Mejoran | Empeoran (pulso o primer tiempo) |
|---|---|---|---|
| Cambiar todas sin condiciones | 124 | 26 | 96 |
| El nuevo pulso no es de tresillo y está entre 50~140 BPM | 97 | 25 | 70 |
| + razón de puntuaciones sin distribución a priori de al menos 0.93 | 14 | 5 + 1 sin respuesta | 8 (7 acompañamientos de guitarra, 1 canción muy rápida) |
| + el nuevo pulso se divide claramente en dos corcheas (1.4 veces) | 9 | 5 + 1 sin respuesta | 3 (2 acompañamientos de guitarra, 1 canción muy rápida) |
| + casi empate también en la estimación inicial (0.85) | 6 | 5 + 1 sin respuesta | 0 |
| + agrupación por cambios de armonía $G \ge 0$ (adoptada) | 6 | 5 + 1 sin respuesta | 0 |

Las canciones que cambiaron son estas 6.

| Canción | Qué cambió | Comparación con la respuesta correcta |
|---|---|---|
| 「아주 먼 옛날」 (Aju meon yennal) (informada por un usuario) | 12/8, 92 BPM → 4/4, 69 BPM; compases de distinta longitud 4 → 0 (sin contar el último compás) | Sin archivo de respuesta (los acordes caen en el primer y tercer tiempo del compás y avanzan de forma regular como C–Em–Dm7–G7) |
| GTZAN pop.00004 | 6/8, 107 BPM → 4/4, 80 BPM | F de pulso 0.30 → 1.00, F de primer tiempo 0.17 → 1.00 |
| GTZAN pop.00062 | 6/8, 107 BPM → 2/4, 81 BPM | F de pulso 0.30 → 1.00, F de primer tiempo 0.11 → 0.67 |
| GTZAN hiphop.00035 | 12/8, 112 BPM → 4/4, 84 BPM | F de pulso 0.28 → 1.00, F de primer tiempo 0.15 → 1.00 |
| GTZAN rock.00049 | 12/8, 111 BPM → 4/4, 84 BPM | F de pulso 0.27 → 0.98, F de primer tiempo 0 → 0 (igual) |
| GuitarSet 00_Rock2-85-F | 12/8, 113 BPM → 4/4, 85 BPM | F de pulso 0.30 → 0.99, F de primer tiempo 0.21 → 0.97 |

En pop.00004 y pop.00062 los pulsos redetectados seguían al bombo y se pegaban a los contratiempos (F de pulso 0), así que solo mejoraron con la regla de desplazar medio pulso. Las canciones con el mismo error (anotadas en 12/8 o 6/8 con un tempo 4/3 del correcto) son 19: 11 de GTZAN, 7 de GuitarSet y 「아주 먼 옛날」; de ellas se corrigieron 6. Las 13 restantes no superaron una o más de las condiciones anteriores, y si se amplían las condiciones, acompañamientos de guitarra cuyo tempo correcto es 3/2 veces más rápido o canciones de tempo muy rápido pasan a medio tempo o a contratiempo, así que no se ampliaron. Las canciones cuyo pulso no parece dividirse en tres no pasan por esta comprobación, por lo que sus resultados son iguales que en 1.11.4. Al analizar por separado las 1,268 canciones con el motor de 1.11.4 y con este y comparar, todo fue igual salvo las 6 canciones anteriores, y las 18 de regresión, las pruebas de tonalidad y números romanos, la puntuación de las 37 canciones sintéticas, el kit de grabaciones reales y la prueba con respuesta correcta de 「세월이 가면」 son iguales que en 1.11.4.

#### Verificación de 1.11.4 (no empeorar ni una sola canción existente)

Las condiciones de las tres reglas de 1.11.4 (comprobación de cambio de compás, revisión de compases de distinta longitud y nombre de tonalidad cuando m7 y acorde de sexta se solapan) se fijaron para que no empeorara ni una sola de las 1,268 canciones de prueba (37 canciones sintéticas y 37 canciones sintéticas nunca vistas, 15 grabaciones reales (incluidas 11 canciones populares con respuesta correcta), 999 de GTZAN, 180 de GuitarSet). Al resultado de un único análisis por canción se le aplicaron ambos ajustes, con las reglas activadas y desactivadas, y se compararon compases, acordes, tonalidad, compás y tempo. Con las reglas desactivadas todas las canciones son iguales que en 1.11.3, y con ellas activadas solo cambiaron estas 7.

| Canción | Qué cambió | Comparación con la respuesta correcta |
|---|---|---|
| Canción en 4/4 cuyo último estribillo salía en 5/4 y en la que se colaba un compás de 2 pulsos en cada estribillo (informada por un usuario) | Sin cambio de compás; compases de distinta longitud 27 → 0; nombre de tonalidad menor → mayor | Sin archivo de respuesta (4/4 y mayor confirmados por análisis de repeticiones y del bajo) |
| GTZAN hiphop.00067, reggae.00022, reggae.00077 | Menos compases de distinta longitud | F de primer tiempo 0.56·0.89·0.81 → 1.00 |
| GTZAN country.00039, jazz.00074 | Nombre de tonalidad F♯ menor → A mayor, E menor → G mayor | Incorrecto → correcto |
| GTZAN blues.00061 | Nombre de tonalidad F menor → A♭ mayor | Correcto: G menor; incorrecto antes y después (misma puntuación MIREX) |

Ninguna canción empeoró en pulso, primer tiempo, acordes ni tonalidad. En tonalidad también se hizo que ninguna canción redujera su cercanía a la respuesta correcta (puntuación ponderada MIREX) (con el umbral en 0.1 había una canción que pasaba de una tonalidad vecina por quinta de la correcta a otra más lejana, así que se puso en 0.15). Las 18 de regresión, las pruebas de tonalidad y números romanos, la puntuación de las 37 canciones sintéticas, el kit de 11 grabaciones reales, la prueba con respuesta correcta de 「세월이 가면」 y GuitarSet son iguales que en 1.11.3.

**Lo que no se incorporó sin condiciones.** Usadas sin condiciones, las tres reglas cambiaban muchas canciones: la comprobación de cambio de compás, 8 (empeoraba el primer tiempo de 3); la revisión de compases, 159 (mejoraba el primer tiempo de 72 y empeoraba el de 34); el nombre de tonalidad, 118 (26 tonalidades pasaban a correctas y 29 a incorrectas). Para proteger las canciones existentes se aplican solo cuando la evidencia es clara, renunciando también a la mayoría de las canciones que mejoraban. También se probaron, sin incorporarlos, un método que solo cuenta como mayor los m7 cuyo bajo no es la fundamental (76 canciones, 17 tonalidades a correctas y 13 a incorrectas) y una regla de nombres que escribe un m7 de la tonalidad con la séptima en el bajo como tríada mayor/bajo (D♯m7/C♯ → F♯/C♯, fundamental de 「바다의 왕자」 (Badaui wangja) 99.3% → 99.1%).

#### Verificación de 1.11.1 (revisión del momento de los acordes, la calidad y la velocidad)

**Velocidad de análisis.** Sin cambiar ni un solo bit de los resultados del cálculo (las mismas operaciones en el mismo orden), el análisis se hizo unas 1.8 veces más rápido. La conversión de frecuencia de muestreo calcula en paralelo 8 salidas de la misma fase, y la FFT hace dos etapas a la vez y solo obtiene las bandas de frecuencia que se usan. En Chrome, el tiempo total de análisis y creación del gráfico de 5 grabaciones reales bajó de 20.2 s a 11.3 s (se recupera lo que había aumentado en 1.11.0 y es incluso más rápido que 1.10.5), y la memoria máxima durante el análisis es la misma que en 1.11.0. Que el resultado es el mismo se comprobó comparando todos los números que produce el motor con grabaciones reales (incluidas versiones mono, de 3 canales y a 48 kHz), 90 canciones de GuitarSet, 74 canciones sintéticas, entradas con varias frecuencias de muestreo, duraciones y silencio, y combinaciones de interruptores desactivados.

**Corrección de una regresión de tonalidad.** En 1.11.0, la tonalidad de 「고민중독」 (Gomin jungdok) pasó a anotarse erróneamente como B menor → E menor → F menor (1.10.5 daba G mayor → A♭ mayor, igual que la respuesta correcta). Como el kit no tenía archivo de respuesta de tonalidad para esta canción, se pasó por alto en las pruebas de 1.11.0. La causa era que un único nombre de acorde de séptima que dejaba la reducción de la melodía cantada (la C de la introducción como C7) hacía que la tonalidad de la introducción fuera D mayor por una diferencia de puntuación de 0.007; se corrigió con un filtro de modulaciones casi empatadas. Esta regla solo cambió 「고민중독」 y una modulación falsa en una canción de hip hop de las 1000 de GTZAN (esa canción difiere de la respuesta correcta antes y después), y el kit de 10 canciones, las 180 de GuitarSet, las canciones sintéticas y las pruebas de tonalidad y números romanos siguen iguales, tonalidad incluida.

**Nombres de calidad.** Al añadir el nombre del semidisminuido, la calidad respecto a la interpretación de GuitarSet pasó de 59.37% → 60.28%, la calidad en el kit de 10 canciones de 66.0% → 66.2% (los m7♭5 de 「이 사람이다」 (I saramida) y 「もう恋なんてしない」), y el tiempo de análisis por canción, en node en el mismo ordenador, de una media de 4.0 s → 2.1 s. Fundamental, mayor·menor, pulso y tonalidad siguen iguales en todos los grupos de prueba.

**Lo que se investigó pero no se incorporó.**
- Momento del cambio de acorde: al desglosar el 2.1% de errores de "desfase dentro de un pulso" en las grabaciones reales, los verdaderos errores de momento —el mismo cambio de acorde en otro pulso— eran 0.36 puntos porcentuales, y de ellos 0.21 se debían a diferencias en cómo los gráficos correctos anotan las anticipaciones. El resto eran acordes cortos de 1~2 pulsos perdidos o leídos como acordes vecinos, así que las reglas que mueven los bordes (ajuste de la penalización de cambio, refuerzo de la regla de anticipación al final del compás, resolución de ½ pulso) empeoraban todas al menos una canción de música popular y no se incorporaron.
- Tríadas mayores escritas como acordes de séptima: en canciones cuyo gráfico correcto solo anota tríadas, los m7·7·maj7 que añadía el motor eran en su mayoría (77~88%) notas correctas comparados con la interpretación real de GuitarSet. Los casos claramente erróneos son aquellos en que la cuarta (melodía o nota tenida) sobre el acorde V se toma por un armónico de la séptima de la dominante; la regla para evitarlo (admitir en la casilla de la cuarta solo lo que podría generar la séptima) mejoraba las canciones usadas para elegir valores, pero en 「바다의 왕자」 (Badaui wangja), una de las 6 canciones de comprobación final, convertía una verdadera séptima de dominante en tríada y bajaba la calidad 3.07 puntos porcentuales, así que no se incorporó. Cambiar la propia plantilla de los acordes de séptima desplazaba los errores hacia sus4 y bajaba mucho mayor·menor.
- Convertir en tríada una sus4 cuya tercera es clara en el acompañamiento: subía mayor·menor 1.1 puntos porcentuales en las canciones usadas para elegir valores, pero en 「세월이 가면」 (Sewori gamyeon), una de las 6 de comprobación final, se perdía una verdadera sus4, así que no se incorporó.
- Los criterios de adopción de las dos reglas se fijaron antes de ejecutar las canciones de comprobación final, y al no superarlos no se cambiaron valores para volver a medir.

Otros resultados de pruebas de 1.11.1: las 37 canciones sintéticas y las 37 nunca vistas, las 18 de regresión, las pruebas de tonalidad y números romanos, Warak y los pulsos·primeros tiempos·fundamentales·mayor·menor de GTZAN y GuitarSet son iguales que en 1.11.0. La prueba con respuesta correcta de 「세월이 가면」 sigue en fundamental 94.7%, mayor·menor 91.2% y calidad 78.1%.

#### Pruebas de ligado y posición de los cambios (1.8.4)

| Elemento | 1.8.3 | 1.8.4 |
|---|---|---|
| Gris al comienzo de compás en canciones sintéticas (todos son lugares tocados de nuevo) | 49 lugares | 8 lugares, todos la resonancia del último acorde tras el final de la canción |
| Cambios de acorde en el mismo pulso que la respuesta / un pulso antes / un pulso después / cambios que no están en la respuesta | 772 / 50 / 19 / 35 | 776 / 46 / 19 / 35 |
| 18 de regresión: acordes exactos / familia | 98.6% / 99.8% | 98.9% / 100% |
| Canciones de tipo popular: acordes exactos / familia | 97.0% / 99.2% | 97.2% / 99.3% |
| Pulsos, primer tiempo, tonalidad, géneros especiales, pruebas de números romanos | | Igual |
| Grabación real | | Acordes, primer tiempo y pulsos iguales. De los 6 grises, solo el tocado de nuevo (compás 24) pasa a letra negra |
| Canción con pad que mezcla acordes sostenidos (8 lugares donde sigue el mismo acorde) | | 7 lugares correctos |

También se comprobó la posición en que se dibuja en pantalla. Al abrir 6 canciones con anchos de escritorio y de móvil, los 306 nombres de acorde estaban todos a la misma distancia de la barra inclinada de su pulso.

### 4-7. Puntos fuertes

- **Metrónomo pegado a los pulsos reales de la canción.** No toca a un BPM fijo, sino en el momento de cada pulso detectado, así que sigue el tempo aunque oscile.
- **Varias capas de diseño contra los contratiempos.** Se superponen la verificación de fase, la verificación de nivel (más estricta hacia el lado del doble, que es más arriesgado), la corrección del retraso de detección y la programación con el reloj de audio, y se comprobó contrastando todos los clics programados en un navegador real.
- **Gráfico de acordes por compases, fácil de leer.** Admite varios acordes por compás, colocación según la posición de los pulsos, acordes con barra, anacrusas, N.C., indicación de acordes ligados, grafía ♯/♭ según la tonalidad de cada tramo, elección de notación Camelot (8B, 8A) y números romanos (I, V7/vi, ii⁶₅), indicación de la posición de las modulaciones (desde qué compás y pulso, a qué tonalidad) y copia del gráfico como texto.
- **Acordes con menos errores aunque haya voz.** En grabaciones estéreo se atenúa la voz situada en el centro y se reúnen las evidencias de acordes entre estrofas y estribillos que se repiten, reduciendo los errores de acordes vecinos arrastrados por la melodía cantada (fundamental en 10 canciones populares reales: 90.4% → 93.7%).
- **Corrección automática del diapasón.** Incluso en grabaciones con A4 distinto de 440 Hz, se estima la afinación y se corrige antes de buscar los acordes.
- **Comprobar de oído los acordes reconocidos.** Un piano o una guitarra acústica (los dos juntos si ambos están activados) toca los acordes con el diapasón de la grabación original, así que se puede juzgar al instante si los acordes son correctos escuchándolos superpuestos al original. La guitarra acústica busca el ritmo tocado en la grabación original y rasguea siguiendo ese ritmo, o elige en cada compás, entre las variaciones de rasgueo de 4, 8 y 16 beat de los métodos de guitarra, la que encaja con el original. Desde la 1.26.0 la aplicación también transcribe la batería de la grabación original y la toca a la vez con un kit sintetizado (los compases sin batería quedan en silencio). Desde la 1.28.0 sigue el bajo de la grabación original, toca una partitura de violín escrita expresamente para la canción y elige la guitarra y el kit de batería escuchando el original. El volumen de cada instrumento se ajusta por separado. Desde la 1.27.0 se puede escuchar un sintetizador o un pad en lugar del piano, y la guitarra acústica y la eléctrica tocan con una púa de grosor ajustado a la canción o con uno de los grosores que se venden, elegido a mano.
- **Corrección inmediata.** El nivel de pulso y el primer tiempo, que cada persona percibe de forma distinta, se corrigen con un solo botón y se aplican en decenas de ms sin volver a analizar.
- **Totalmente sin conexión y con privacidad.** No hay subida de archivos, y funciona con un único archivo HTML, sin bibliotecas externas, CDN ni fuentes web.
- **Decisiones explicables.** Los pulsos, los compases, los acordes y la tonalidad se encuentran con procesamiento de señal y modelos probabilísticos, sin modelos de caja negra entrenados, y en pantalla se pueden ver los candidatos de tempo, la evidencia de las verificaciones de fase y nivel, el contraste de compás y la correlación tonal. Solo se usan números aprendidos de antemano en el género y la bailabilidad, que son una simple curiosidad, y en la parte que escucha los instrumentos del original para el acompañamiento (1.28.0).
- **Diseño de reloj que no pierde la alineación.** Análisis y reproducción usan el mismo búfer, y música, clic y reproducción de acordes pasan por el mismo grafo de audio, así que todo se mueve junto incluso en dispositivos con mucha latencia, como los Bluetooth.
- **Interfaz cómoda.** Admite atajos de teclado (también con la entrada de coreano activa), tema a elegir entre sistema, claro y oscuro (barra arriba a la derecha, aplicado también a la página de ayuda), pantallas de móvil, etiquetas para lectores de pantalla y el ajuste de reducir movimiento, y la configuración se guarda en el navegador.
- **Motor reutilizable.** El motor no depende del DOM, así que funciona tal cual también en Node.

### 4-8. Limitaciones y próximos pasos

**Limitaciones**

- La verificación se centró en **audio sintético** con respuestas conocidas; las grabaciones reales se comprobaron con las 998 canciones de GTZAN con respuestas de pulso y primer tiempo, las 180 de GuitarSet con respuestas de acordes y algunas canciones populares (4-6). En grabaciones reales con voz fuerte y arreglos densos, la precisión es menor que en las canciones sintéticas. El valor F del primer tiempo del compás en los géneros de música popular de GTZAN es de aproximadamente 0.61.
- Las baladas lentas de 60~75 BPM pueden detectarse al doble de tempo, contando corcheas como pulsos (「이젠 안녕」 (Ijen annyeong), 「사랑과 우정 사이」 (Saranggwa ujeong sai)). En ese caso cada compás sale como medio compás real, y se corrige con el botón "mitad" ("절반") de la corrección.
- En canciones lentas divididas en semicorcheas, puede tomarse una corchea con puntillo (3 semicorcheas) como un pulso, con lo que el tempo sale 4/3 veces mayor, se anota en 12/8 o 6/8 y los acordes pueden quedar en posiciones irregulares a mitad de compás. Desde 1.11.5, si la evidencia es clara, se vuelve a detectar a un tempo 4/3 veces más lento, pero de las 19 canciones de prueba con este error solo se corrigen 6, 1 (GTZAN jazz.00086) quedó al doble del tempo correcto con la comprobación 3:2 de 1.11.6 (verificación de 1.11.6 en 4-6), y las 12 restantes siguen igual (ampliarlo más empeora canciones realmente en 12/8 y acompañamientos de guitarra). No se puede corregir con los botones de corrección (×2·÷2·÷3·medio pulso) (a veces el tempo correcto aparece entre los candidatos de tempo de la información del análisis). A la inversa, cuando canciones de corcheas regulares (como acompañamientos de guitarra solista) se detectan en 12/8 o 6/8 a 2/3 del tempo, desde 1.11.6 se vuelven a detectar 3/2 veces más rápido si la evidencia es clara, pero de las 28 canciones de prueba con este error solo 6 quedan en el tempo correcto y el resto sigue igual (ampliarlo más empeora canciones realmente en 12/8 y acompañamientos de guitarra cuyos pulsos se pegan a los contratiempos). Esto tampoco se puede corregir con los botones de corrección.
- El nivel de tempo, doble o mitad, puede variar según la canción. Entre las canciones muy rápidas de más de 160 BPM, las que no se pueden distinguir por el patrón de batería se detectan a la mitad de tempo, y algunas de 75~100 BPM al doble (se corrige con ÷2, ×2).
- El vocabulario de acordes no incluye tensiones 9, 11, 13, acordes de sexta ni add9, así que se simplifican a la tríada o séptima más cercana. En el jazz con muchas tensiones y walking bass se falla a menudo la fundamental (fundamental en jazz swing sintético de un 32%).
- Los power chords (E5) solo se anotan si aparecen con suficiente frecuencia en la canción, y en el metal con distorsión muy fuerte, que llena hasta la banda de la tercera, no se reconocen. En ese caso, la tonalidad también puede inclinarse hacia mayor.
- Las modulaciones solo se muestran si duran aproximadamente 6 compases (24 pulsos) o más. No se muestran las modulaciones cortas de pocos compases ni el paso entre relativas mayor y menor (C mayor ↔ A menor).
- Las modulaciones que pasan por la dominante se marcan, según la convención de las partituras, en el lugar de la tónica, así que pueden diferir en un compás de partituras que consideran la nueva tonalidad desde el compás de la dominante.
- La notación Camelot es un sistema para tonalidades, así que no puede representar el bajo (inversión) y lo omite; los acordes sus sin tercera se colocan, por convención, en B (familia mayor).
- Los números romanos se deciden por reglas. Los acordes secundarios solo se escriben como V/x cuando resuelven en el acorde inmediatamente siguiente; los acordes fuera de la tonalidad que no resuelven se escriben según su grado (p. ej., un I7 que no va a IV). El acorde napolitano se escribe ♭II6 en lugar de N6, y los enarmónicos como ♯IV y ♭V se escriben solo de una de las dos formas de la tabla. La grafía de los nombres de acorde sigue el grado del número romano (♭II en C mayor es D♭, vii°/ii es C♯, y el bajo de una inversión se escribe con la letra de la nota constitutiva, E♭7/D♭). Cuando haría falta un doble accidente o saldría F♭·C♭·E♯·B♯, que no están en la tonalidad, se usa el nombre enarmónico (♭VI en D♭ mayor es A en lugar de B𝄫).
- Los números romanos dependen de la decisión de tonalidad, así que si se elige mal entre relativas mayor y menor, todos los números cambian (p. ej., i … en lugar de vi …).
- Los cambios de compás solo se muestran si el nuevo compás dura 4 compases o más; los cambios de uno o dos compases se dejan como compases irregulares (indicación "3 pulsos" ("3박")). Los candidatos automáticos son 2, 3, 4, 5 y 7 pulsos (4 y 2 en compases compuestos), y no se pueden seguir canciones que alternan entre compás simple y compuesto (6/8, 12/8). Las canciones detectadas un nivel más lento, como la bossa nova que se siente en unidades de dos pulsos, se anotan con compases de doble longitud (se corrige con ×2).
- Los cambios de tempo a mitad de la canción se siguen cuando el nuevo tempo dura más de 10 segundos. Los cambios bruscos de pocos segundos y el rubato intenso pueden hacer perder pulsos, y una introducción que empieza sin pulso se extrapola con el primer tempo. Cuando la introducción tiene el mismo tempo que la parte principal pero los pulsos se desvían por acentos sincopados, se reajustan a la rejilla de la parte principal (1.10.4).
- En canciones cuyos acordes cambian cada dos pulsos, el primer tiempo puede desfasarse un pulso. En canciones con un backbeat de batería claro se refuerza con el patrón par/impar de la batería, pero en riffs donde la batería descansa o en tramos con muchas síncopas todavía pueden quedar compases irregulares.
- Los acordes anticipados una corchea (que entran antes del primer tiempo) se anotan por pulsos, así que en riffs con muchas síncopas el nombre del acorde puede aparecer medio pulso antes o después.
- Si un pad que entra lentamente vuelve a tocar el mismo acorde sin interrupción (superpuesto al sonido anterior, con intensidad plana), puede quedar en gris.
- Si la melodía cantada o notas tenidas se mezclan en la banda armónica, puede leerse un acorde vecino con muchas notas comunes (A → Bm7/A, G7 → Gm7, C → Cm7, etc.). Con la reducción de la melodía cantada y el ajuste de repeticiones de 1.11.0, estos errores bajaron del 5.0% al 3.6% (muestras de 0.1 s) en 10 canciones populares reales, pero la reducción de la melodía cantada solo funciona en grabaciones estéreo con la voz en el centro, y el ajuste de repeticiones no tiene efecto, o puede arrastrar en sentido contrario, en tramos que aparecen una sola vez o donde los acordes cambian en cada repetición.
- La detección de tramos sin acompañamiento solo examina el comienzo de la canción. Donde a mitad de la canción solo suena la voz sin acompañamiento, se siguen escribiendo acordes a partir de las notas cantadas, como antes. Incluso al comienzo, si bajo la voz solo suena un sonido sostenido muy suave sin bajo (un pad o la mano derecha del piano), puede tomarse como sin acompañamiento y escribirse N.C. (si ese tramo de 「恋」 se coloca al principio de la canción, sale N.C.). Una voz masculina sola puede no detectarse como sin acompañamiento porque su frecuencia fundamental cae en la banda del bajo, y una voz sola en estéreo con una reverberación muy abierta, porque no cumple la condición de la señal lateral (prueba sintética).
- En acordes con las mismas notas (Cm7 y E♭6, Cm9 con novena y E♭maj7, etc.) el bajo es la única pista, y por el equilibrio con líneas de bajo con muchas notas de paso a veces se falla la fundamental.
- Como el archivo entero se decodifica en memoria, los archivos muy largos (decenas de minutos) pueden toparse con el límite de memoria del navegador.
- El piano y la guitarra acústica de la reproducción de acordes no son muestras grabadas, sino sonidos sintetizados que imitan los fenómenos físicos, así que su timbre difiere del de los instrumentos reales. La disposición de voces del piano es de un solo tipo (una nota de bajo y la mano derecha en posición cerrada), y la de la guitarra acústica también (afinación estándar, sin cejilla y digitaciones dentro de 4 trastes). La batería (kits de rock, ligero, de escobillas y dos electrónicos), el bajo y el violín tampoco son muestras grabadas, sino sonidos sintetizados, así que suenan distintos de los instrumentos reales.
- Sintetizar una nota puede tardar decenas de ms, así que las notas que usa la canción se preparan de antemano. Si pulsa reproducir en cuanto aparece la canción, o empieza en un punto que aún no está listo, en los primeros segundos algunas notas pueden sonar con una versión cercana de la misma nota (otra variante o intensidad). En canciones de unos 4 minutos o en dispositivos lentos, tras cambiar un ajuste el nuevo sonido puede tardar de 1 a 3 segundos en tomar el relevo, y más de 5 en dispositivos muy lentos; mientras tanto continúa el anterior. Si el ordenador está tan sobrecargado que va unas diez veces más lento de lo normal, pueden perderse bastantes notas, o un instrumento puede empezar a oírse unos segundos tarde. Incluso entonces, en cuanto se ha creado un solo sonido de un instrumento, este sigue tocando con ese sonido cercano. Un instrumento que se activa nada más aparecer la canción puede perder algunas notas en su primer segundo. Si abre una canción en los primeros segundos después de abrir la página, puede tardar unos 2 segundos más en aparecer que en la 1.26.7, porque la página todavía está creando sonidos. En la 1.28.0 la aplicación escucha más cosas, así que la canción tarda un poco más en aparecer, y con el bajo y el violín activados se usa también más memoria (el violín es el que más usa). El primer cambio a la guitarra eléctrica puede tardar casi 3 segundos.
- La dinámica de la guitarra acústica sigue el volumen de toda la grabación original y el volumen del acompañamiento repartido a izquierda y derecha, así que puede diferir de la fuerza con que realmente se tocó la guitarra de la grabación original. En el audio mono solo se mira el volumen general, así que en canciones con una masterización fuerte la diferencia entre estrofa y estribillo sale pequeña, y los pasajes tranquilos tampoco se reducen más de 12 dB por debajo de los más fuertes.
- El modo "siguiendo el rasgueo" de la guitarra acústica busca los momentos en que el sonido de la grabación original vuelve a crecer, así que en canciones con batería fuerte rasguea siguiendo el ritmo de la batería, y también toca como rasgueos los acompañamientos punteados con los dedos (arpegios). En las 180 canciones de GuitarSet, la coincidencia con los rasgueos reales (3 o más cuerdas tocadas en menos de 60 ms) es F 0.60, la dirección (abajo·arriba) acierta en el 69%, y los rasgueos hacia arriba se rellenan siguiendo el movimiento de la mano, de modo que salen con una frecuencia parecida (35%) a la real (36%); pero como también se añaden rasgueos hacia arriba que no están en la grabación original, la coincidencia con los rasgueos reales baja un poco (F dentro de los pulsos analizados 0.63 → 0.60). Como no se puede distinguir por el sonido si un contratiempo de corchea se toca hacia arriba o hacia abajo, lo decide el tempo: a 116 BPM o más la mano va en corcheas y se tocan hacia arriba; por debajo va en semicorcheas y se tocan hacia abajo. Por eso, en el rock rápido que toca los contratiempos de corchea hacia abajo, la dirección acierta menos (rock 85 → 76%). Los rasgueos de 4, 8 y 16 beat se tocan sobre los pulsos analizados, así que si los pulsos o los primeros tiempos están desplazados, también se desplazan, y en canciones con un ritmo de batería regular el 16 beat puede quedarse mucho tiempo en un solo patrón. Todavía no hay rasgueos apagados (brushing, con muteo) intercalados entre los acordes fuera de N.C. El palm mute de N.C. solo se toca donde el motor lee N.C., así que, si un riff de solo bajo se lee como un acorde (p. ej., A), se toca ese acorde, y un bajo cuya nota cambia en cada pulso se toca con muteo en lugar de palm mute. No toca antes del primer pulso ni después del último, y el volumen del palm mute varía un poco según la fundamental (el E♭5 de la cuerda 5, traste 6, suena unos 2~4 dB más bajo que las demás notas). Las variaciones de 8 y 16 beat pueden elegir, en canciones cuyos rasgueos hacia arriba son mucho más débiles que los de hacia abajo, patrones dispersos sin golpes hacia arriba (en una canción pop sintética que rasguea ↓↑ en cada pulso, el 8 beat sale con la forma ↓·↓·↓·↓↑). El rasgueo swing, aunque la grabación original tenga swing, no hace variaciones en cada compás y solo toca ↓·↑ en cada pulso, y en las canciones sin un contratiempo claro o con un balanceo menor de 0.56 (incluidas las de swing ligero, de alrededor de 0.55) toca en la posición del tresillo (2:1) en lugar de la proporción de swing de la grabación original. Las síncopas de semicorcheas rectas con acento cerca de 0.75 (tresillo cubano, dembow, etc.) pueden medirse como un shuffle con puntillo (3:1), y los shuffles de 120 BPM o menos pueden detectarse como 12/8 y tocarse como tresillo de compás compuesto, con ⅔ fijo (en shuffles sintéticos, 18 de 24 canciones a 80 BPM, 8 de 24 a 120 BPM y ninguna a 160 BPM). La unidad de ⅓ pulso solo se usa en canciones de compás compuesto, cuyo pulso se divide en tres, así que las canciones que se tocan con swing pero se detectan en 4/4 se dividen en ½ pulso. Además, en ⅓ pulso se omite la votación entre tramos repetidos en canciones de más de unos 1,000 pulsos. En canciones con batería fuerte y rasgueos hacia arriba de semicorchea muy suaves puede no encontrar casi ningún rasgueo hacia arriba y tocar sobre todo hacia abajo (en ese caso el rasgueo de 16 tiempos toca los rasgueos hacia arriba de su patrón). El clímax antes del que rasguea despacio solo se encuentra donde la grabación original sube de volumen, así que en canciones de volumen parejo de principio a fin solo se rasguean despacio el último acorde y los acordes sostenidos.
- La transcripción de batería (1.26.0) busca en el sonido del original, así que puede diferir de la parte de batería real. Con el método usado hasta la 1.27.1, en la mitad no usada para el ajuste de 23 grabaciones multipista reales con la parte de batería conocida (MDB Drums, Southall et al. 2017; con licencia CC BY-NC-SA, por lo que solo se usan para medir la precisión y no se distribuyen), la medida F de los golpes (±50 ms) es 0.725 para el bombo, 0.438 para la caja y 0.750 para hi-hat y platillos (media 0.638; 0.555 si se busca solo con las curvas de bombo, caja y agudos ya existentes en el motor), y 0.928 en la mitad no usada para el ajuste (11 canciones) de 22 canciones sintéticas con respuestas conocidas. En 4 canciones reales de pop y J-rock, transcribir la mezcla completa y transcribir una pista de batería aislada coinciden en 0.898. El método nuevo de la 1.28.0 solo se ha medido con canciones de prueba cuya respuesta correcta se conoce (pruebas de la 1.28.0 en 4-6); todavía no se puede decir con números cuánto acierta en discos reales. La aplicación casi nunca oye el rim click. En el reggae o la bossa nova, donde el rim click suena junto con el bombo, ese golpe falta o se escribe como hi-hat. La campana del ride se escribe como ride o como hi-hat. Los crash, los hi-hats abiertos y los toms a menudo se escriben como otra cosa o se pierden. El hi-hat tocado solo con el pedal se escribe únicamente cuando es claro, así que falta más de la mitad de las veces, y el que se pisa a la vez que el bombo no se escribe. El ride suave de un swing muy rápido también queda vacío a menudo. En canciones de baile con palmadas muy abiertas a izquierda y derecha en los tiempos 2 y 4, a veces esos golpes se pierden en las estrofas. En canciones sin batería, a veces se toman por batería las palmadas, las congas, la pandereta, el bajo con slap, las cuerdas en staccato o una guitarra acústica rasgueada (en 15 de 34 canciones de prueba nuevas; la 1.27.1, en 30). Una batería unos 18 dB más débil que el acompañamiento puede pasar por inexistente, y entonces se toca el ritmo sencillo. Si el pulso o el compás son erróneos (medio tempo, compás compuesto confundido con 4/4), las casillas de batería también se desplazan. La presencia de batería se decide con estadísticas de toda la canción, así que en un popurrí muy largo el carácter de una parte puede extenderse a toda la canción. Escuchar el original tarda de 1 a 2 segundos en una canción de 4 minutos, y mientras tanto no suena la batería. La cuenta con baquetas (1.28.0) solo se reconoce en zonas silenciosas. Si durante la cuenta suenan otro instrumento o una voz, o si los chasquidos son muy débiles, se pierde. Al revés, si justo antes de que entre la banda suenan a intervalos regulares ruidos cortos y duros, como el tictac de un reloj o un metrónomo que imita la madera, pueden tomarse por baquetas. Los golpes tapados (1.28.0) solo se completan cuando están claros, así que no son muchos y puede quedar algún compás vacío. En los compases en los que la banda toca exactamente en los mismos puntos que la caja y solo descansa la batería, en raras ocasiones se completan por error.

- Los nuevos sonidos de la 1.27.0 también tienen límites. El piano genera como máximo 64 armónicos por nota, así que a las notas más graves (A0–D1) les faltan los armónicos altos. El hi-hat y la campana del ride, por fuerte que se toquen, solo ganan volumen y apenas brillo. El rimshot no se reconoce en la grabación original, sino que se decide por la intensidad de la caja, así que aparece pocas veces en canciones con una masterización muy comprimida. El signo de nota fantasma (1.28.0) también es raro: las cajas muy suaves quedan tapadas por el acompañamiento y casi nunca se transcriben. El rim click apenas se distingue de la caja, así que rara vez aparece un `◇` por sí solo. Solo se puede elegir un sonido, sintetizador o pad, para toda la canción, y la aplicación no reconoce el sonido de teclado del original. El grosor de la púa y el punto de ataque se eligen según la velocidad y el volumen de la canción, por lo que pueden no coincidir con la púa del guitarrista original. En la guitarra eléctrica, cambiar solo el grosor produce una diferencia pequeña. Las cuerdas simpáticas de la guitarra acústica resuenan como seis cuerdas al aire, sea cual sea el acorde pisado.
- En el piano de la 1.28.0, los parciales por debajo de C5 se han ajustado a los medidos nota a nota en un piano de cola real, y los de más arriba, a los de una sola grabación elegida como modelo. Los parciales de las notas más agudas (por encima de C6) no se pudieron medir y siguen los valores de las notas vecinas. El límite entre las notas con dos cuerdas y con tres se ha estimado a partir del sonido.
- El bajo (1.28.0) pierde notas en los graves de la música de baile con bombos de sonido largo, con el 808 y en semicorcheas por encima de 160 BPM, y en las líneas que alternan octavas toca a veces una nota grave una octava más arriba. Si el bajo se mueve solo por encima de D3, la canción se considera sin bajo. El modo automático no elige el slap por el sonido del original, sino solo con ritmos claros de funk y de disco. Todavía no hay sonido de contrabajo, así que el jazz también se toca con los dedos. En canciones de menos de 12 segundos entre el primer pulso y el último, calla. En dispositivos con altavoces pequeños, las notas graves apenas se oyen.
- El violín (1.28.0) puede tomar por hueco un pasaje en el que se canta muy suave. Si una melodía de cuerdas está tapada, no la transcribe y toca la partitura escrita por la aplicación. No puede quitar las cuerdas del original. En dispositivos ocupados entra tarde o calla alguna frase. La regla que elige dónde toca (1.28.1) prefiere callar en caso de duda, así que puede dejar vacío un estribillo en el que encajaría y estar mucho tiempo en silencio cuando el primer estribillo llega tarde. No hay viola ni violonchelo.
- Los compases en que cambia un instrumento (1.28.1) solo se anotan cuando está claro. Los pads en canciones con batería y los cambios de teclado dentro de una banda completa se escapan a menudo. En raras ocasiones se toma por pad un bajo de sintetizador grave bajo acordes sostenidos de sintetizador, o por piano una guitarra acústica que entra después de un pad. No se anotan los cambios de la guitarra ni de la batería, ni entre bajo de cuerda y bajo de sintetizador.
- La elección del kit de oído (1.28.0) solo pasa al electrónico o al de escobillas cuando está claro. Si una máquina repite sonidos grabados de tambores reales, no se considera batería electrónica, y alrededor de la mitad de las canciones tocadas con escobillas también se pasa por alto. Aunque la batería cambie a mitad de canción, el kit es uno solo. Las palmadas de máquina se reconocen bien, pero las palmadas grabadas de varias personas y las que se superponen a la caja se pierden a menudo (entonces suena solo la caja).
- El sonido de guitarra automático (1.28.0) solo elige la guitarra eléctrica cuando está clara. A veces pasa por alto una eléctrica que solo suena en el estribillo, que queda muy tapada por el acompañamiento o que apenas está distorsionada, y entonces toca con la acústica. Al revés, a veces toma por eléctrica un órgano o un sintetizador distorsionados con un amplificador. En las canciones dudosas, la respuesta puede cambiar en un archivo con los agudos 3 dB más altos o más bajos. Aunque en una canción se alternen la acústica y la eléctrica, se toca con una sola guitarra. Los archivos con una frecuencia de muestreo inferior a 22 kHz no se escuchan y se tocan con la acústica.
- No se ha podido medir cuánto acierta el género (1.28.0) en el pop coreano (casi no hay en el material con que se aprendió). El trot, la música latina y la folclórica no tienen nombre y salen como "no está claro" o como un género vecino; el country se escribe como folk; el blues y el R&B salen a menudo como un género vecino, y el reggae, a veces, como disco o hip hop. La bailabilidad es una estimación que puede desviarse, normalmente, unos 400 o 500 puntos, y a veces cerca de 1,000, así que de dos canciones con puntuaciones algo distintas no se puede decir cuál se baila mejor. La puntuación de cada compás se estima escuchando los 10 segundos de alrededor, de modo que, si un solo compás se queda vacío de repente, sale menos baja de lo que debería. La aplicación no sabe el nombre de los pasajes, como estrofa o estribillo, así que en la ventana pequeña solo hay números de compás.

**Lo que valdría la pena probar**

- Añadir vocabulario de sexta, add9 y tensiones de una forma que no desestabilice las grabaciones reales
- Soporte para walking bass y tensiones del jazz
- Combinar activaciones entrenadas de pulso y primer tiempo con el modelo bar pointer
- Ampliar el conjunto de evaluación formado por grabaciones reales con respuestas anotadas por personas (ahora, 11 canciones populares)
- Nivel de pulso en baladas lentas (nuevas evidencias, como el intervalo entre cambios de acorde o la longitud de las frases cantadas)
- Reconocer acordes cortos de 1~2 pulsos (la mayoría de los errores de fundamental restantes) y casos en que el pulso se desliza medio pulso a mitad de la canción
- Reproducción en bucle de un tramo y reproducción lenta manteniendo la altura
- Diseño de impresión del gráfico de acordes, transposición e indicación de cejilla
- Añadir timbres a la reproducción de acordes (piano eléctrico, etc.), seguir la guitarra punteada con los dedos (arpegios) y elegir el estilo de disposición de voces
- Batería: oír el rim click y la campana del ride, distinguir mejor el hi-hat abierto, el crash y los toms, oír los rimshots del original, medir con discos reales y elegir también con indicios de la batería si el pulso se divide en tres o en cuatro

### 4-9. Referencias

- D. P. W. Ellis, "Beat Tracking by Dynamic Programming," *Journal of New Music Research*, 36(1), 2007.
- S. Böck and G. Widmer, "Maximum Filter Vibrato Suppression for Onset Detection," *Proc. DAFx*, 2013.
- E. D. Scheirer, "Tempo and Beat Analysis of Acoustic Musical Signals," *JASA*, 103(1), 1998.
- D. Moelants, "Preferred Tempo Reconsidered," *Proc. ICMPC*, 2002.
- T. Fujishima, "Realtime Chord Recognition of Musical Sound: A System Using Common Lisp Music," *Proc. ICMC*, 1999.
- M. Mauch and S. Dixon, "Simultaneous Estimation of Chords and Musical Context from Audio," *IEEE Trans. Audio, Speech, and Language Processing*, 18(6), 2010.
- C. L. Krumhansl and E. J. Kessler, "Tracing the Dynamic Changes in Perceived Tonal Organization in a Spatial Representation of Musical Keys," *Psychological Review*, 89(4), 1982.
- C. Harte, M. Sandler, S. Abdallah, and E. Gómez, "Symbolic Representation of Musical Chords: A Proposed Syntax for Text Annotations," *Proc. ISMIR*, 2005.
- B. McFee et al., "librosa: Audio and Music Signal Analysis in Python," *Proc. SciPy*, 2015. (Referencia para la elección del último pulso y la limpieza de bordes en el seguimiento de pulsos)
- J. O. Smith III, "Digital Audio Resampling Home Page," CCRMA, Stanford University.
- C. Wilson, "A Tale of Two Clocks: Scheduling Web Audio with Precision," 2013.
- H. Fletcher, "Normal Vibration Frequencies of a Stiff Piano String," *JASA*, 36(1), 1964.
- G. Weinreich, "Coupled Piano Strings," *JASA*, 62(6), 1977.
- N. Whiteley, A. T. Cemgil, and S. Godsill, "Bayesian Modelling of Temporal Structure in Musical Audio," *Proc. ISMIR*, 2006.
- F. Krebs, S. Böck, and G. Widmer, "An Efficient State-Space Model for Joint Tempo and Meter Tracking," *Proc. ISMIR*, 2015.
- D. FitzGerald, "Harmonic/Percussive Separation using Median Filtering," *Proc. DAFx*, 2010.
- M. Mauch and S. Dixon, "Approximate Note Transcription for the Improved Identification of Difficult Chords," *Proc. ISMIR*, 2010.
- S. Kostka, D. Payne, and B. Almén, *Tonal Harmony*, 8th ed., McGraw-Hill, 2018. (Convenciones de notación de números romanos y cifrado de inversiones)
- C. Southall, C.-W. Wu, A. Lerch, and J. Hockman, "MDB Drums: An Annotated Subset of MedleyDB for Automatic Drum Transcription," *Proc. ISMIR Late-Breaking Demos*, 2017. (Usado solo para medir la precisión de la transcripción de batería y ajustar los sonidos de batería)
- C.-W. Wu et al., "A Review of Automatic Drum Transcription," *IEEE/ACM Trans. Audio, Speech, and Language Processing*, 26(9), 2018. (Panorama de los métodos de transcripción de batería)
- M. Defferrard, K. Benzi, P. Vandergheynst, and X. Bresson, "FMA: A Dataset for Music Analysis," *Proc. ISMIR*, 2017. (metadatos CC BY 4.0; se usan para aprender y medir el género y la bailabilidad)
- G. Tzanetakis and P. Cook, "Musical Genre Classification of Audio Signals," *IEEE Trans. Speech and Audio Processing*, 10(5), 2002. (GTZAN)
- A. E. Elo, *The Rating of Chessplayers, Past and Present*, Arco, 1978. (fórmula que corrige la puntuación después de cada partida)
- M. E. McIntyre, R. T. Schumacher, and J. Woodhouse, "On the Oscillations of Musical Instruments," *JASA*, 74(5), 1983. (cómo resolver el rozamiento entre el arco y la cuerda)
- W3C, especificación de la *Web Audio API*.

<p align="right"><a href="#índice">↑ Volver al índice</a></p>

## Historial de las versiones anteriores

### Chordity 1.x

#### 1.28.0 (2026-12-28)

Una versión con más instrumentos y mejor oído. Se añaden un bajo que escucha la grabación original y la sigue, y un violín que toca una partitura escrita expresamente para la canción. El piano tiene un sonido y una mano izquierda nuevos, y en la batería han cambiado la forma de escuchar el original, los kits y los signos de la notación. La guitarra escucha la del original y elige entre acústica y eléctrica. Bajo el título de la canción aparecen el número Camelot y el género y, al lado, la bailabilidad, que cambia compás a compás. El análisis de pulsos, compases, acordes y tonalidad y la tabla de acordes son los mismos que en la 1.27.1. Como siempre, no se incluye ningún sonido grabado; el archivo ha pasado de unos 1.7 MB a 3.3 MB.

**Piano**

- **El sonido es nuevo.** Se ha ajustado midiendo una a una las notas en grabaciones de un piano de cola real. Antes, junto a otros instrumentos, la mano derecha sonaba a veces como un hilo fino y limpio de sonido electrónico. Ahora cada nota tiene todos sus armónicos y se oye como un piano.
- **En las notas graves se oye el grano de la cuerda al vibrar.** Como en un piano de cola real, las veinte teclas más graves (de A0 a E2) suenan con cuerdas entorchadas con cobre, y las demás, con cuerdas lisas de acero. Antes los graves retumbaban sordos.
- **En las notas agudas y cortas se oye el martillo.** En un piano real, cuanto más aguda es la tecla, más fuerte es, en comparación con la nota, el "toc" del martillo contra la cuerda. Antes era al revés, y las notas agudas sonaban demasiado limpias.
- **Cada tecla tiene un carácter algo distinto.** Dos teclas vecinas difieren en brillo y en resonancia. La misma tecla suena siempre igual, también en otro dispositivo.
- **Al cambiar de acorde, el anterior se apaga con naturalidad.** No se corta de golpe: cada nota se apaga a su manera y dura más. También se han añadido los pequeños ruidos de la tecla al llegar al fondo y al volver.
- **Se puede elegir el lugar de escucha.** En **Ajustar el pulso · Ajustes de instrumentos** (“박 맞추기 · 악기 설정”), dentro de **Interpretación de piano** (“피아노 연주”), elija **pianista** (“연주자”, ante el teclado) o **público** (“객석”, más abierto). **Automático** (“자동”, predeterminado) usa el lugar del pianista cuando toca a la vez la guitarra eléctrica, y el del público en los demás casos.
- **La mano izquierda canta.** Antes tocaba una o dos veces por compás la fundamental y la quinta, o subía y bajaba sin descanso con la misma figura. Ahora sube desde el bajo hasta una nota nueva, se detiene y la deja sonar. Los compases se enlazan de 4 en 4 como pregunta y respuesta, así que dos compases seguidos no son iguales; el estribillo se toca más grave y más abierto, y cuando vuelve una sección vuelve su mano izquierda.
- **Las dos manos se reparten una misma línea.** En el modo con personalidad, cuando la izquierda sube, la derecha toma el relevo; en el modo siguiendo la canción, donde la izquierda descansa, la derecha responde con una nota. Con la guitarra eléctrica, la mano derecha no se sube una octava.
- **Junto a otros instrumentos, el piano suena un poco más fuerte.** Si suena a la vez la grabación original o está activado otro instrumento de la aplicación, suena 2.7 dB más fuerte. Las barras de volumen se usan igual que antes.
- **Cómo se usa:** para el sonido y la mano izquierda nuevos no hay que hacer nada especial. El lugar de escucha se puede cambiar durante la reproducción sin cortes, y el elegido se guarda. Solo cambia el reparto entre izquierda y derecha; las notas y el volumen son los mismos.
- **Lo que no cambia:** los seis modos que deciden cuándo toca, cuánto toca según la unidad de cambio de acorde, las octavas repetidas en las secciones grandes del rock rápido, la cantidad de reverberación y los sonidos del sintetizador y del pad.
- **En detalle:** el nivel de los parciales y la rapidez con que se apagan, la tecla en que terminan las cuerdas entorchadas y el sonido del martillo son valores medidos nota a nota en un piano de cola de 211 cm de largo. En 47 canciones generadas, los compases vecinos con la mano izquierda idéntica nota por nota son el 0% (mediana), y la proporción de séptimas, novenas, décimas y duodécimas ha subido del 5% al 32% ([(16) de 4-1](#16-síntesis-de-piano)).

**Bajo**

- **Es un instrumento nuevo.** Al activar el botón **Bajo** (“베이스”) de la parte superior (tecla B), la aplicación escucha cuándo y qué notas toca el bajo de la grabación original y las toca también. En los compases en los que el original no tiene bajo o no se oye con claridad, toca una figura ajustada a los acordes y al bombo, y donde el bajo del original calla, calla también.
- **Tiene cinco sonidos.** Son **dedos** (“핑거”), **dedos vintage** (“옛 핑거”), **púa** (“피크”), **slap** (“슬랩”) y **sintetizador** (“신스”); **automático** (“자동”, predeterminado) elige según el sonido del bajo original y el ritmo de la canción.
- **También se elige cómo toca.** Puede seguir el original, tocar un **patrón** (“패턴”) ajustado a los acordes y al bombo o tocar **solo fundamentales** (“근음만”). Con la púa se puede elegir también su grosor.
- **No choca con el piano.** En los compases en los que toca el bajo, el piano, el sintetizador y el pad dejan libres las notas graves.
- **Cómo se usa:** al principio está desactivado. El sonido y la forma de tocar se eligen en **Ajustar el pulso · Ajustes de instrumentos**, dentro de **Interpretación de bajo** (“베이스 연주”), y el volumen se ajusta con la barra de bajo. El motivo de la elección y en qué medida ha seguido el original aparecen en "bajo" (“베이스”) y "sonido de bajo" (“베이스 소리”) de la información del análisis.
- **Lo que no puede hacer:** en música de baile con bombos de sonido largo, con el 808 y en semicorcheas muy rápidas puede perder notas o cambiarlas de octava. Todavía no hay sonido de contrabajo. En diez canciones generadas nunca vistas antes, el acierto en nombre de nota e instante fue de F 0.89.

**Violín**

- **Es un instrumento nuevo.** Al activar el botón **Violín** (“바이올린”) de la parte superior (tecla V), toca una partitura escrita expresamente para los acordes y el desarrollo de la canción. Donde hay voz da un paso atrás, y en la intro, los interludios y el estribillo pasa a primer plano. No dobla la melodía de la voz.
- **Si el violín del original se oye con claridad, lo sigue.** Los pasajes en los que una melodía de violín o de cuerdas destaca con claridad en primer plano se transcriben y se tocan.
- **Se elige entre solista y sección.** Puede elegir **solista (uno)** (“독주(한 명)”), **sección (varios)** (“합주(여러 명)”) o **solista + sección** (“독주 + 합주”); **automático** (“자동”, predeterminado) se ajusta a la canción. Hay tres maneras de tocar: **envolvente** (“감싸듯”), **normal** (“보통”) e **impetuoso** (“몰아치듯”).
- **El sonido sale del arco.** Para cada violinista se calcula cómo las cerdas agarran y sueltan la cuerda. En la sección, cada persona toca en un momento y a una altura un poco distintos. La afinación es justa respecto de la fundamental del acorde, así que los acordes suenan sin batimientos.
- **Cómo se usa:** al principio está desactivado. La formación y la manera de tocar se eligen en **Ajustar el pulso · Ajustes de instrumentos**, dentro de **Interpretación de violín** (“바이올린 연주”). Como hay que escribir la partitura y calcular el sonido, al activarlo entra un poco después, al principio de la primera frase o del primer compás que esté listo.
- **Lo que no puede hacer:** puede pasar por alto una voz que canta muy suave. No puede seguir las cuerdas tapadas por otros instrumentos ni quitar las del original. En dispositivos ocupados entra tarde o calla alguna frase. Es el instrumento que más memoria usa. Todavía no hay viola ni violonchelo.

**Batería**

- **Hay una forma nueva de escuchar la batería del original.** Primero aprende, con los golpes que se oyen claros, cómo suenan el bombo, la caja, el hi-hat y el ride de esa canción, y después resuelve en cada instante qué instrumentos de la batería han sonado juntos. También transcribe el **ride**, el **hi-hat de pedal** (cerrado solo con el pie), los toms de los redobles y las cajas suaves. Encuentra mejor los bombos y las cajas tapados por la guitarra o la voz, y añade menos cajas que no existen.
- **En caso de duda, escribe lo más sencillo.** En canciones muy llenas de agudos, por los platillos y las guitarras, si no está claro que sea un ride, escribe hi-hat. Si no está claro en absoluto, lo deja vacío.
- **También se tocan los bombos y las cajas tapados.** En los compases en los que un acompañamiento muy fuerte esconde uno o dos golpes, el golpe se toca si los compases vecinos siempre lo tienen y el tambor de la propia canción sigue estando en el sonido. Suena tan fuerte como en los compases vecinos y aparece también en la notación de batería y en la información del análisis. Los compases en los que la batería descansa, los redobles y los lugares dudosos quedan vacíos.
- **Si la canción empieza contando con las baquetas, la aplicación también.** Cuando en el original se cuenta la entrada entrechocando las baquetas, "clac, clac, clac, clac", la batería también las entrechoca en esos pulsos. No lo hace en las canciones que cuentan con el hi-hat, con la voz o con el pitido de un metrónomo.
- **Se añaden dos kits electrónicos.** El de **sonido redondo** (“둥근 소리”) tiene un bombo largo y profundo; el de **sonido duro** (“단단한 소리”), un bombo corto y fuerte. En los pasajes en los que el original lleva palmadas en los tiempos 2 y 4, también suenan palmadas.
- **El kit también se elige escuchando el original.** En **automático** (“자동”) se toca con un kit electrónico si el original lleva batería electrónica y con el de escobillas si se toca con escobillas. En las demás canciones sigue, como antes, a los instrumentos que tocan.
- **El rimshot tiene un sonido nuevo.** El rimshot, en que la baqueta golpea a la vez el parche y el aro metálico de la caja, suena "¡crac!", corto y claro. El rim click, que golpea solo el aro, se ha rehecho de la misma manera.
- **La notación de batería tiene más signos.** El rim click es `◇`; el rimshot de caja, `◇` dentro de `□`; con bombo y rim click, `○` rodea a `◇`; y con bombo y rimshot de caja, `○` va dentro de `□` y `◇` dentro de `○`. La caja muy suave entre los tiempos (nota fantasma) es un `□` con dos líneas verticales dentro, una a cada lado, y dos baquetas golpeadas entre sí son `|\`. También aparecen ya el ride `×` y el pedal `:`, fijados en la 1.27.1. También se ha corregido que, en pantallas con casillas estrechas, como las de los móviles, los signos vecinos se montaran unos sobre otros. Ya no se omite nada de lo que se golpea a la vez: bombo, tom agudo y crash son `○` con `△` dentro y `*` dentro de este, y dos toms se dibujan pegados.
- **Toca con algo más de suavidad.** Con los kits de rock, ligero y de escobillas, cada golpe ya no salta con tanta fuerza por encima de los demás instrumentos. El volumen general de la batería casi no cambia, y un hi-hat que suena solo queda algo más fuerte.
- **Cómo se usa:** no hay que hacer nada especial. Al activar la batería, toca lo que ha oído con el método nuevo. El kit se elige en **Ajustar el pulso · Ajustes de instrumentos**, dentro de **Interpretación de batería** (“드럼 연주”), y el elegido a mano siempre tiene prioridad.
- **Lo que no puede hacer:** en el original casi nunca distingue el rim click. En el reggae, donde el rim click suena junto con el bombo, a veces oye menos que antes. El crash, el hi-hat abierto y los toms todavía fallan a menudo. En canciones sin batería, a veces toma por batería las palmadas o una pandereta. Las palmadas de varias personas se pierden a menudo, y alrededor de la mitad de las canciones tocadas con escobillas no se reconocen como tales.
- **En detalle:** en canciones de prueba nuevas cuya respuesta correcta se conoce, el acierto de los golpes (medida F) ha subido de 0.49 a 0.74 en total, de 0.59 a 0.96 en el bombo y de 0.58 a 0.83 en la caja ([4-6](#4-6-verificación)). No se ha podido medir cuánto acierta en discos reales.

**Guitarra**

- **Escucha la guitarra del original y elige el sonido.** En el sonido de guitarra hay una opción nueva, **automático (escucha la guitarra del original y elige)** (“자동(원곡의 기타를 듣고 고름)”), que es ahora la predeterminada. Si en el original se oye con claridad una guitarra eléctrica con amplificador, toca con la eléctrica; si no, con la acústica.
- **La distorsión también sigue el original.** En las canciones en las que la guitarra eléctrica se oye con claridad, toca en cada parte lo que ha oído: limpio, crunch o high gain. En las partes en las que no se oye, sigue como antes el nivel del compás.
- **Ajustes guardados:** si tenía guardada la guitarra acústica, la aplicación cambia ese ajuste una sola vez, la primera, a **automático**. Para oír siempre la acústica, vuelva a elegirla; a partir de ahí ya no cambia. Si tenía elegida la eléctrica, no cambia nada.
- **La guitarra eléctrica suena 2 dB más baja.** Queda más equilibrada con los demás instrumentos. Para oírla más fuerte, suba la barra de guitarra.
- **Cómo se usa:** se elige en **Ajustar el pulso · Ajustes de instrumentos**, en la primera lista de **Interpretación de guitarra acústica** (“통기타 연주”). Lo que se ha oído aparece en "sonido de guitarra" (“기타 소리”) de la información del análisis.
- **Lo que no puede hacer:** a veces pasa por alto una guitarra eléctrica que solo suena en el estribillo o que queda tapada por el acompañamiento, y a veces toma por eléctrica un órgano o un sintetizador distorsionados. Aunque en una canción se alternen dos guitarras, toca con una sola.

**Camelot, género y bailabilidad**

- **Bajo el título de la canción aparece siempre el número Camelot.** Muestra la tonalidad como número Camelot, se escriban como se escriban los acordes, y si la canción modula, lo escribe como `8B → 10B`.
- **Aparece el género.** Se estima a partir del sonido. Si dos géneros suenan parecidos, se escriben los dos; si ninguno está claro, pone "no está claro" (“불분명”).
- **Aparece la bailabilidad.** Se muestra con una puntuación y un anillo, como `ELO 1684 (66.5%)`. Es la puntuación Elo que se usa en el ajedrez. Se ha hecho jugar 1250 partidas a cada una de algo más de 1,900 canciones cuya bailabilidad se conoce, empezando todas en 1250 puntos, y la puntuación se da por comparación con ese resultado. En cada partida se mueven como máximo 45 puntos. 1250 es lo normal y llena medio anillo; por arriba no hay tope, y por abajo el mínimo es 1 punto. El color del anillo va del 0% al 100% pasando por morado, azul, verde, amarillo, naranja, rojo y carmesí.
- **Durante la reproducción cambia compás a compás.** La cifra corre hasta la puntuación del compás que está sonando, y el %, el anillo y el color se mueven con ella. Antes de empezar y al terminar se ve la puntuación de toda la canción.
- **Al pulsarla se abre una ventana pequeña.** La ventana aparece dentro de la página; en ella cada barra es un compás, y al pulsarla se va a ese compás. Con la ventana abierta se pueden seguir usando la tabla y los botones que tiene debajo, y se mueve arrastrando la franja superior.
- **Cómo se usa:** no hay que hacer nada especial. Los datos se rellenan un poco después de abrirse la canción, y las puntuaciones de los compases aparecen más tarde. Hasta entonces se mantiene la puntuación de toda la canción. Todo se escucha dentro del navegador, y la canción no se envía a ninguna parte.
- **Lo que no puede hacer:** tómelo como una curiosidad. En las colecciones públicas usadas para el aprendizaje casi no hay pop coreano, así que con él puede acertar menos, y la bailabilidad también es una estimación que puede desviarse, normalmente, unos 400 o 500 puntos, y a veces cerca de 1,000, de modo que una diferencia pequeña no significa nada. La puntuación de cada compás se estima escuchando unos 10 segundos alrededor de él. Ni el análisis de acordes ni el acompañamiento usan estos valores.

**Conviene saber**

- **El panel situado debajo de la barra de reproducción tiene un nombre nuevo: Ajustar el pulso · Ajustes de instrumentos** (“박 맞추기 · 악기 설정”). Antes se llamaba “¿El pulso no encaja? Corregir”. Dentro están tanto los botones que corrigen el pulso como los ajustes de cada instrumento, y ahora el nombre dice las dos cosas.
- **La batería se retrasa menos aunque pulse reproducir enseguida.** Si reproducía la canción nada más aparecer, la batería podía tardar unos segundos más incluso después de haberse escuchado entera la del original. Ahora ocurre menos.
- **Ya no se pierden notas al cambiar un ajuste.** Desde la 1.27.0, en dispositivos ocupados, si el paso al ajuste nuevo llegaba justo después de que la pantalla se quedara parada un momento, en raras ocasiones se perdían algunas notas. También están corregidos otros tres fallos: si justo después de aparecer una canción se elegía un archivo que no se puede abrir, la página podía quedarse congelada; la primera nota justo después de activar un instrumento podía perderse; y, en un dispositivo ocupado, el primer pulso podía faltar la primera vez que se reproducía.
- **Con más instrumentos, el dispositivo trabaja más.** La canción tarda un poco más en aparecer, y con el bajo y el violín activados se usa más memoria. En dispositivos lentos, dejar el violín desactivado aligera la carga.
- **Ahora hay partes que usan números aprendidos de antemano.** El género y la bailabilidad se han aprendido de colecciones públicas de música (GTZAN, Free Music Archive), y la parte que escucha los instrumentos del original, sobre todo de canciones generadas. La aplicación contiene solo números. Los pulsos, los compases, los acordes y la tonalidad se encuentran, como antes, sin nada aprendido.

#### 1.27.1 (2026-12-23)

Una versión con signos nuevos para la notación de batería. El sonido y la transcripción son los mismos que en la 1.27.0.

- Los signos de la notación de batería han cambiado. El bombo sigue siendo `○`; la caja pasa de `●` a `□`, y los toms, de un único `O`, a `△` agudo, `◁` medio y `▽` grave. El ride `×` y el hi-hat cerrado solo con el pedal `:` también tienen signo, pero todavía no aparecen, porque la aplicación aún no sabe distinguir el ride y el pedal en el original.
- Los golpes simultáneos forman un solo signo. El platillo va dentro del tambor, y bombo y caja juntos son un círculo dentro de un cuadrado. Hasta la 1.27.0 solo se mostraba el signo del bombo y la caja no se veía.
- Los signos se dibujan como imágenes en lugar de caracteres, así que su forma y su tamaño son los mismos con cualquier fuente del dispositivo.

#### 1.27.0 (2026-12-23)

Versión con nuevos sonidos de los instrumentos. Cambia el sonido de los tres kits de batería, se añaden un sintetizador y un pad que se pueden elegir en lugar del piano, el grosor de la púa de la guitarra acústica y de la eléctrica se ajusta a la canción o se elige a mano, y el piano sigue las cuerdas y la afinación de un gran cola de concierto. Cuando el ordenador está ocupado, se pierden o se retrasan muchos menos sonidos que antes y, al cambiar un ajuste durante la reproducción, el sonido anterior sigue hasta que el nuevo toma el relevo. El análisis de pulsos, acordes y tonalidad, la tabla, los golpes de batería transcritos del original y el ritmo que tocan el piano y la guitarra son los mismos que en la 1.26.7; las notas solo cambian en la mano izquierda del piano en canciones lentas en 12/8 y 6/8. Como siempre, no se incluye ni un solo sonido grabado; como hay más cálculo para crear los sonidos, el archivo ha pasado de unos 1.2 MB a 1.7 MB.

**Batería**

- **Qué cambia:** se han rehecho todos los golpes (bombo, caja, rim click, hi-hat, ride, crash y toms) de los tres kits: rock, ligero y escobillas. Cada kit tiene su propio bombo, sus toms, su ride y sus baquetas, mazas o escobillas (la caja y el hi-hat del kit de escobillas son los del kit ligero tocados con escobillas).
- **Por qué suena distinto:** antes se imitaba la forma del sonido que se oye; ahora se calcula desde el instante en que la baqueta toca el parche o el platillo. El "chas" de la caja son los alambres de la bordonera que vuelven a chocar contra el parche inferior, así que se para con el parche; el crash empieza en los graves y se abre hacia los agudos; y los tambores suenan más brillantes cuanto más fuerte se tocan, porque la baqueta está menos tiempo en contacto.
- **Se añade el rimshot.** Cuando la caja de los tiempos 2 y 4 suena fuerte en un pasaje fuerte del original, el kit de rock golpea a la vez el parche y el aro metálico. El kit ligero solo lo hace una vez, justo antes de que el pasaje fuerte cambie o termine, y el kit de escobillas no lo hace.
- **Se añaden los barridos de escobillas.** El kit de escobillas toca la caja con escobillas de alambre y, en los compases sin redoble, barre el parche cada 2 tiempos (en los compases de 3 tiempos, una vez por compás).
- **Volumen reajustado.** Con el mismo volumen de batería, el kit de rock suena unos 3 dB más bajo frente a la guitarra eléctrica que en la 1.26.7. El primer instante del nuevo bombo es corto y alto y, si se subiera más, el limitador que evita que el sonido se distorsione aplastaría a toda la banda en cada golpe. Los kits ligero y de escobillas suenan más o menos como antes. El hi-hat suena entre 2 y 4 dB más bajo que antes respecto de la caja. Para oír la batería más fuerte, suba su barra (al máximo da 4.4 dB más que el valor por defecto en la barra; como el limitador la contiene, lo que se oye sube unos 2.6 dB).
- **Sin huecos al cambiar de kit durante la reproducción.** El kit anterior sigue tocando hasta que los sonidos del nuevo están listos y entonces el cambio se hace de una vez. Antes podían faltar golpes durante ese rato.
- **Cómo se usa:** no hay que hacer nada especial. Al activar la batería se oye el sonido nuevo, y el kit se elige como antes en **Ajustar el pulso · Ajustes de instrumentos**, dentro de **Interpretación de batería** (“드럼 연주”; la última opción de la lista se llama ahora **Kit de escobillas (una batería de jazz tocada con escobillas)**). Para oírla más fuerte o más suave, mueva la barra de batería. En "batería" de la información del análisis aparecen el número de rimshots y el de barridos de escobillas.
- **Lo que no cambia:** la forma de activar y desactivar la batería, las reglas con que el modo automático elige el kit, los golpes transcritos y los signos de la tabla (el rimshot lleva también el signo de la caja) y la reverberación de sala de ensayo. Las canciones que llevan el pulso en el ride se siguen tocando con el hi-hat.
- **En detalle:** se integra el choque de la baqueta (masa y muelle de contacto) con el parche, se resuelven juntos los dos parches y el aire del casco, y se calculan 56 modos del parche, los modos apretados que quedan por encima y los choques de las diez masas de la bordonera. En los platillos se usan, sin descartar ninguno, unos 1,000–1,300 modos de una lámina de bronce, y en los crash fuertes se resuelve la ecuación del paso de energía hacia los agudos. También se han reajustado a los nuevos kits la mezcla por tipo de golpe y el volumen base de cada kit. Las fórmulas y la tabla de instrumentos están en (26) de 4-1.

**Sintetizador y pad**

- **Qué cambia:** se añaden dos sonidos de teclado que se pueden usar en el lugar del piano.
- El **sintetizador** suena como un sintetizador analógico. Toca las mismas notas y el mismo ritmo que tocaría el piano y sigue igual que él la unidad de cambio de acorde. Entra brillante, con mordiente, y se suaviza en menos de 0.3 segundos; como no hay pedal, se corta al levantar la mano y el ritmo queda bien marcado.
- El **pad** suena como los teclados antiguos de conjunto de cuerdas. Mantiene pulsadas cinco o seis notas mientras dura el acorde y, cuando cambia, mueve solo las teclas necesarias. Suena ligado sea cual sea la unidad de cambio de acorde, y crece y baja despacio siguiendo el volumen de cada tramo del original.
- **Al repetirse no suena idéntico:** la deriva de los osciladores y el chorus avanzan con el tiempo de la canción, así que un mismo acorde suena un poco distinto cada vez y, aunque se mantenga mucho tiempo, no da la sensación de un bucle. Un mismo punto de la canción suena siempre igual.
- **Cómo se usa:** en **Ajustar el pulso · Ajustes de instrumentos**, dentro de **Interpretación de piano** (“피아노 연주”), elija en **sonido de teclado** (“건반 소리”) entre **piano** (“피아노”), **sintetizador** (“신스”) y **pad** (“패드”). El botón de activar (tecla P) y la barra de volumen son los mismos que los del piano, se puede cambiar durante la reproducción y el sonido elegido se guarda. Si elige el sintetizador o el pad, aparece también en **Aplicado** (“적용 중”) y en "sonido de teclado" (“건반 소리”) de la información del análisis.
- **Lo que no cambia:** el valor por defecto es el piano. Si lo deja así, toca en los mismos momentos que en la 1.26.7 (sobre las notas de la mano izquierda en canciones lentas en 12/8 y 6/8, véase Piano más abajo).
- **En detalle:** el sintetizador consta, en cada nota, de dos osciladores de diente de sierra separados 9 cent y un filtro de 4 polos que se abre según la intensidad, además de ocho circuitos con distintas tolerancias de componentes y un chorus estéreo. El pad obtiene sus notas dividiendo un único oscilador entre números enteros y pasa por tres líneas de retardo que ondulan a velocidades distintas. A los dos se les mezcla la misma reverberación de sala de ensayo que a la batería y a la guitarra eléctrica ((25) de 4-1).

**Guitarra acústica**

- **Qué cambia:** la púa tiene ahora grosor. Hasta ahora no había un sonido propio de la púa; ahora, según el grosor, cambia la proporción entre el "chac" de la púa al rozar las cuerdas y el sonido de las cuerdas.
- **Por qué suena distinto:** una púa fina se dobla y salta, así que destaca su propio sonido y las cuerdas suenan ligeras. Una púa gruesa empuja la cuerda a fondo, y los graves suenan llenos y redondos.
- **Cada cuerda y cada traste suenan distinto.** Se tiene en cuenta que la longitud de cuerda que queda libre depende de dónde se pisa: cuanto más alto es el traste, más cerca del centro de la cuerda cae el ataque y más redondo es el sonido, y una misma nota se apaga antes si se toca en una cuerda más gruesa.
- **Los rasgueos ya no se repiten idénticos.** Los rasgueos hacia abajo y hacia arriba suenan distinto; incluso cuando se encadenan en el mismo sentido se alternan dos variantes, y la fuerza de cada cuerda y el intervalo entre cuerdas oscilan un poco.
- **Cómo se usa:** el valor por defecto es automático. Elige 0.80 o 0.73 mm para los acompañamientos de rasgueos espaciados que se dejan sonar, 0.60 mm para un rasgueo corriente y, cuanto más denso es, una púa más fina de 0.50, 0.46 o 0.38 mm, y en "púa de guitarra acústica" (“통기타 피크”) de la información del análisis muestra el grosor, el motivo y el punto de ataque. Para elegirlo a mano, en **Ajustar el pulso · Ajustes de instrumentos**, dentro de **Interpretación de guitarra acústica** (“통기타 연주”), elija uno de los grosores que se venden en las tiendas: 0.38 · 0.46 · 0.50 · 0.60 · 0.73 · 0.80 mm.
- **Si elige el grosor a mano,** toda la canción se toca con él, y la posición de la mano que ataca las cuerdas se sigue ajustando a la canción. Se puede cambiar durante la reproducción sin cortes, no afecta al grosor de la eléctrica y se guarda para la próxima vez. La información del análisis muestra también el grosor que habría elegido el modo automático, y su elección aparece en **Aplicado** (“적용 중”). Para volver atrás, elija el modo automático al principio de la lista (**Restablecer ajustes**, “설정 기본값으로”, restablece también todos los demás ajustes).
- **Lo que no cambia:** el ritmo que toca y las digitaciones de los acordes, el volumen de la guitarra acústica y la resonancia del cuerpo y de las cuerdas simpáticas.
- **En detalle:** la púa se trata como una lámina elástica y se resuelve la fuerza con que empuja y suelta la cuerda, de lo que salen la energía que recibe la cuerda y el sonido de la púa al vibrar (2.8–6.0 kHz). El modo automático solo cambia de grosor en los tramos de 8 compases o más con otro carácter. El volumen percibido de cada nota se ha igualado al de la 1.26.7 ((27) de 4-1).

**Guitarra eléctrica**

- **Qué cambia:** la guitarra eléctrica también toca con una púa acorde con la canción, y su grosor se puede elegir aparte del de la acústica. También es distinto el timbre al tocar suave y al tocar fuerte.
- **Por qué suena distinto:** antes la fuerza solo cambiaba el volumen. Ahora, al tocar suave el amplificador distorsiona menos y el sonido es más limpio, y al tocar fuerte es más áspero y brillante. Desde 1.00 mm la púa es puntiaguda, así que el ataque se oye más definido. En conjunto, el ataque es algo más brillante que en la 1.26.7.
- **Cuerda y punto de ataque:** con sonido limpio se ataca más hacia el mástil y con high gain más hacia el puente, y una misma nota suena más oscura y más corta en un traste alto de una cuerda gruesa. La cuerda se elige de forma que la mano izquierda se mueva menos.
- **Cómo se usa:** el valor por defecto es automático. Elige una púa fina con sonido limpio, media con ritmos de rock y gruesa con high gain, palm mutes repetidos y riffs rápidos, y lo muestra en "púa de guitarra eléctrica" (“일렉 기타 피크”) de la información del análisis. Para elegirlo a mano, deje el sonido de guitarra en guitarra eléctrica y, en el mismo panel, elija uno de estos grosores: 0.50 · 0.60 · 0.73 · 0.88 · 1.00 · 1.14 · 1.35 · 1.50 mm. El grosor elegido se guarda aparte del de la acústica.
- **Lo que no cambia:** la forma del acompañamiento de banda (palm mutes repetidos, acordes abiertos, galope), el amplificador y el gabinete, la reverberación de sala de ensayo y el "chk" del dead mute. Como en la guitarra eléctrica las cuerdas son menos rígidas y la pastilla no capta el sonido de la púa, la diferencia al cambiar solo el grosor es menor que en la acústica.
- **En detalle:** a partir del grosor de la púa, la forma de la punta y la fuerza del ataque se obtienen lo brusca que es la suelta y el nivel que entra en el amplificador, y el punto de ataque se fija según el timbre y la velocidad, a 7–14 cm del puente ((27) de 4-1).

**Piano**

- **Qué cambia:** el diseño de las cuerdas y la afinación siguen los de un gran cola de concierto. En las notas agudas se oye con más claridad el instante en que el martillo golpea la cuerda.
- **Por qué suena distinto:** los armónicos de una cuerda rígida quedan algo por encima de los múltiplos enteros, así que, si las octavas se afinan según la fórmula, los armónicos de las dos notas baten. Como haría un afinador, las notas graves se afinan un poco más bajas y las agudas un poco más altas, y los batimientos al sonar juntos el bajo de la mano izquierda y los acordes de la derecha se han reducido mucho. Los graves siguen el diseño de cuerdas largas y sus armónicos están mejor alineados. La cuerda golpeada por el martillo estalla con fuerza durante las primeras decenas de ms, y a las notas agudas de la aplicación les faltaba ese estallido. Desde una octava por encima del do central, el instante del golpe suena ahora unos 5 dB más fuerte, cerca de un gran cola real.
- **La mano izquierda ya no suena a chunda-chunda en las canciones lentas en 12/8 y 6/8.** En acordes de fundamental alta, como A♭ o B♭, solo iba y venía entre la fundamental y la quinta. En canciones de menos de 102 BPM, el bajo de esos acordes baja ahora una octava y la mano se abre por la fundamental, la quinta, la octava y la décima.
- **Hay menos reverberación de sala de conciertos.** Su cantidad baja al 60 % de la anterior (0.40 → 0.24). Al cambiar de acorde queda menos del acorde anterior sobre el nuevo, y las dos manos se oyen con más claridad. La menor reverberación por sí sola dejaría el piano alrededor de 1 dB más bajo; junto con el ataque más nítido, dentro de la banda el piano suena más o menos como antes, hasta 0.7 dB más fuerte.
- **Cómo se usa:** no hay que hacer nada especial. El piano se sigue ajustando a la nota de referencia de la canción como antes.
- **Lo que no cambia:** la resonancia de la cuerda después del golpe, el cuerpo de las notas graves, el decaimiento, los sonidos del pedal, el carácter de la sala de conciertos, las notas de la mano derecha y los momentos en que toca. En canciones de más de 102 BPM, o que no estén en 12/8 o 6/8, tampoco cambia la mano izquierda.
- **En detalle:** para cada una de las 88 notas se fijan la longitud, el calibre y la tensión de las cuerdas, y de ahí salen la inarmonicidad y el punto en que golpea el martillo; la afinación parte de A4 y hace coincidir los armónicos de las octavas (A0 −9.0, C2 −3.6, C6 +2.2 cent). Los batimientos de la octava C2–C3 pasan de 0.64 a 0.04 por segundo, y los de D2–D6, a cuatro octavas de distancia, de 16.1 a 3.5. De A3 hacia arriba suena también, muy débilmente, el tramo de cuerda que queda detrás del puente. Los valores de las cuerdas graves del gran cola de concierto salen de reglas de diseño, no de un instrumento real ((16) de 4-1).

**Sincronización exacta**

- **Qué cambia:** los sonidos salen a tiempo aunque el ordenador esté ocupado. El piano, la guitarra, la batería, el sintetizador, el pad y el metrónomo se programan hasta 2.5 segundos por delante, así que rara vez se pierden o se retrasan notas cuando la página se detiene un momento o está ocupada con otra cosa. Lo mismo vale mientras mira otra pestaña.
- **El sonido anterior sigue mientras se cambia.** Al cambiar durante la reproducción la forma de tocar, el sonido de guitarra, el grosor de la púa, el kit de batería, el sonido de teclado o la unidad de cambio de acorde, el sonido anterior sigue sin más y el nuevo toma el relevo a tempo desde una nota que suele llegar en medio segundo. El cambio se hace de modo que nada se corte ni suene dos veces. El instrumento que se activa entra desde el acorde que está sonando o desde la nota siguiente (por lo general en medio segundo; recién abierta la canción o en dispositivos lentos puede tardar poco más de un segundo), y el que se desactiva se detiene al momento.
- **Los momentos más fuertes ya no se distorsionan.** Cuando batería, piano y guitarra tocan fuerte a la vez, unos picos breves superaban el límite de la salida. Ahora una última etapa los retiene con suavidad. El volumen general es el mismo que antes.
- **La canción se puede reproducir en cuanto aparece.** Los sonidos de la batería y del piano se van creando desde que se abre la página en un ordenador, y desde que se pulsa para abrir un archivo en móviles y tabletas. Mientras se analiza una canción, se empiezan a crear las notas que más usa.
- **Cómo se usa:** no hay que hacer nada especial. Funciona igual sin conexión a Internet, abriéndola como un solo archivo.
- **Lo que no cambia:** esto no ha cambiado ninguna nota, volumen ni timbre. Solo cambian el momento en que se crean los sonidos y la forma de programarlos.
- **En detalle:** los sonidos los crean Web Workers que funcionan aparte de la página, y la página solo programa los que ya están terminados. Cada nota programada se puede retirar, así que, al cambiar un ajuste, la programación antigua se retira en la primera nota cuyo sonido nuevo está listo y la nueva sigue desde ahí. Primero se crea toda la canción en su estado actual y después, en el tiempo libre, los próximos segundos de aquellas opciones a una pulsación cuyos sonidos tardan más en crearse. A cambio usa más memoria: como máximo 200 MB de sonidos terminados en un ordenador y 128 MB en móviles, tabletas y ordenadores con 4 GB de memoria o menos. En canciones de unos 4 minutos o en dispositivos lentos, el sonido nuevo puede tardar de 1 a 3 segundos tras el cambio (más de 5 en dispositivos muy lentos); mientras tanto continúa el anterior.

#### 1.26.7 (2026-11-03)
- La guitarra eléctrica recibe ahora una buena dosis de la misma reverberación de sala de ensayo que la batería (el sonido tras el gabinete se envía a −6 dB). La ganancia de compensación baja 2,9 dB para compensar la reverberación añadida, así que la sonoridad no cambia.
- Las tres cuerdas gruesas de la guitarra eléctrica (6.ª, 5.ª y 4.ª, E2, A2, D3) suenan ahora como cuerdas entorchadas (un hilo enrollado como un resorte sobre un alma de acero), con graves reforzados. Al aire y en palm mute la fundamental dura 1,4 veces más, los parciales graves ganan unos 2 dB de cuerpo y en el ataque se oye un leve chirrido del entorchado (2,5–6 kHz). Se bajó el corte de graves a la entrada del amplificador (clean 40 → 35, crunch 80 → 60, high gain 100 → 70 Hz), el corte de graves del gabinete pasa de 85 a 80 Hz, se suben 6,5 dB los 115 Hz y se bajan 2,5 dB los 300 Hz que embarran. Comparado a igual sonoridad, 80–150 Hz gana 4,2 dB, por debajo de 80 Hz 3,5 dB, 150–400 Hz 1,3 dB, y por encima de 400 Hz casi nada cambia (el nivel global baja 1,89 dB para mantener la sonoridad).

#### 1.26.6 (2026-11-03)
- Se quitaron el compresor y el recortador (limitador) de la batería, que hacían que cada golpe se inflara, y se añadió una reverberación de sala de ensayo (8×6×3 m, primera reflexión a 12,8 ms, unos 0,9 s). Con el volumen por defecto la batería queda 3–5 LU por debajo de la guitarra que la acompaña (súbela con el control de batería).
- El inflado venía del compresor, que levantaba 10–16 dB la cola tras cada golpe, y del recortador, que aplastaba los ataques. La primera reflexión de la nueva reverberación llega a los 12,8 ms, así que los primeros 10 ms de cada golpe siguen secos; el envío es de −12 dB en el kit de rock y −13 dB en los kits ligero y de escobillas. Sin compresión los picos son más altos, por eso el nivel por defecto se eligió para que el limitador de salida no aplaste a la banda más que en la 1.26.5 (3,5 LU por debajo de la guitarra pareja con el kit de rock, 5 LU con el ligero y 3 LU con el de escobillas, mediana de las canciones).

#### 1.26.5 (2026-11-03)
- La fila de símbolos de rasgueo de guitarra sube 6 px (escritorio 50→44 px, ancho de teléfono 47→41 px).

#### 1.26.4 (2026-11-03)
- El rojo de un símbolo de batería aparece en 0,05 s y se va en 0,2 s; los símbolos crecen en 0,075 s y vuelven en 0,35 s (el zoom de los nombres de acorde no cambia).

#### 1.26.3 (2026-11-03)
- Con la guitarra acústica y la batería activadas a la vez, la fila de rasgueos de guitarra se dibuja encima de la fila de batería y la ampliación de los signos de batería es menor (signo recién golpeado ×1,35, casilla siguiente ×1,15, casilla posterior ×1,05, centrada), de modo que no toca ni los signos de guitarra ni las barras de los tiempos. Con solo la batería, la ampliación crece hacia arriba desde abajo (origen 50% 95%) y no toca las barras.
- El signo de batería que se golpea ahora pasa a rojo (tema claro #d7263d, tema oscuro #ff6b6b) en 0,1 s y vuelve en 0,7 s, junto con la ampliación.

#### 1.26.2 (2026-11-03)
- Durante la reproducción, una banda violeta claro tipo rotulador fluorescente se llena detrás de la fila de notación de **batería** del compás actual, desde el inicio del compás hasta la posición de reproducción (como el relleno naranja de la casilla del acorde actual); se vacía al cambiar de compás.
- Los signos de batería se amplían con el mismo ritmo que la ampliación de los nombres de acordes (crecen en 0,1 s y vuelven en 0,7 s): el signo recién golpeado ×1,9, el de la casilla inmediatamente siguiente ×1,2 y el de la casilla posterior ×1,07; si la casilla siguiente está vacía no hay ×1,2, solo el ×1,07. Continúa a través de las barras de compás y solo se mueve durante la reproducción.

#### 1.26.1 (2026-11-03)
- Si elige la **guitarra eléctrica** como sonido de guitarra, los signos de rasgueo de la tabla pasan a la notación de guitarra eléctrica: los pasajes con palm mute llevan `P.M.` sobre un corchete discontinuo, los dead mutes se escriben `×` en lugar de `⊓` `V`, y los acordes abiertos conservan `⊓` `V` (la notación de la guitarra acústica no cambia).
- Tanto en la guitarra acústica como en la eléctrica, un muteo corto que termina en menos de un pulso muestra solo la etiqueta, sin corchete (`M` en la guitarra acústica, `P.M.` en la guitarra eléctrica).
- Con la **batería** activada aparece en la tabla una fila de notación de batería, con un signo por casilla con golpes (`○` bombo, `⊛` bombo + crash, `*` crash, `⊝`/`⊜` bombo + hi-hat cerrado/abierto, `●` caja, `◕`/`◒` caja + hi-hat cerrado/abierto, `−`/`=` hi-hat cerrado/abierto, `O` redoble). Si el bombo y la caja suenan juntos se usa el signo del bombo, y con los rasgueos de la guitarra acústica mostrados aparece en la fila de debajo.

#### 1.26.0 (2026-11-03)
- Se añade la **batería** (botón de batería de la parte superior o tecla D; desactivada al principio). La aplicación escucha una vez el original, transcribe su batería (bombo, caja, hi-hat, crash, toms de los redobles) sobre el pulso de la canción, intensidad incluida, y la toca a la vez con una batería sintetizada en el navegador. Los compases en los que el original no tiene batería quedan en silencio, y una canción sin nada de batería recibe un ritmo sencillo.
- El kit de batería se elige en **Interpretación de batería** (“드럼 연주”), dentro de **Ajustar el pulso · Ajustes de instrumentos**. El valor por defecto, Automático, toca el kit de rock con la guitarra eléctrica y el kit ligero con la guitarra acústica o el piano, y también se puede fijar en el kit de rock, el ligero o el de escobillas. “Batería” en la información del análisis muestra el kit en uso, el número de golpes transcritos y los patrones de compás más usados.
- Las barras de volumen suman una de batería, cinco en total (en el teléfono la música ocupa la fila superior y debajo van clic y piano, y guitarra y batería). En pantallas de 760 px de ancho o menos, los botones de activar y desactivar muestran solo el icono (antes, 640 px o menos). Con la batería desactivada, todo suena igual que en la 1.25.0.
- La barra de reproducción de arriba ahora hace una cuenta atrás, justo al lado de "Siguiente" (“다음”), de los pulsos que faltan para el siguiente acorde, con números en círculo (⓾ ⓽ … ⓵; ❿ ❾ … ❶ en el tema oscuro). Baja de uno en uno con cada pulso, marca ⓵ en el último pulso antes del cambio y no aparece si el siguiente acorde está a más de 10 pulsos.

#### 1.25.0 (2026-11-02)
- Se añade **Guitarra eléctrica (banda)** como sonido de guitarra. Con el mismo botón, volumen y estilo de toque toca power chords como la guitarra rítmica de una banda siguiendo la intensidad del original: palm mute en las secciones tranquilas, acordes abiertos en las fuertes, galope y empuje justo antes de una subida, además de anticipaciones del acorde siguiente y paradas. El sonido está doblado y pasa por una pastilla, un amplificador (crunch, high gain) y un gabinete.
- Corregido el piano (cantautor, con personalidad) que se saltaba notas o volvía a tocar una nota recién tocada después de cambiar el estilo de la guitarra acústica durante la reproducción (problema presente desde la 1.24.0).

#### 1.24.0 (2026-11-02)
- Los modos cantautor y con personalidad del piano tocan como el pianista de una banda real. La mano derecha mezcla acordes con las dos notas superiores y las dos inferiores en figuras rítmicas acordes con el tamaño de la sección, las secciones más grandes llevan acordes llenos con la nota superior doblada a la octava, y con el piano solo el arpegio que barre hacia arriba recorre dos octavas con ambas manos.
- Las secciones repetidas, donde vuelve la misma progresión de acordes, se tocan con la misma figura y las mismas notas, y una progresión distinta recibe otra figura. En los acordes donde encaja, la novena sustituye a la fundamental para dar color.
- En las juntas de sección y antes de que una sección crezca, el acorde siguiente se anticipa en el & del último pulso (el pedal también cambia ahí), y el compás anterior a que la sección crezca sube y se hace más fuerte. Cuando la mano derecha toca a contratiempo, la izquierda descansa para que las manos se entrelacen, y la izquierda siempre queda por debajo del acorde de la derecha.

#### 1.23.3 (2026-11-01)
- Al oír que el piano seguía sonando a clavecín, lo comparamos de nuevo con 33 notas reales de Steinway y lo corregimos: en el registro medio y agudo la fundamental es ahora el parcial más fuerte, desaparecen los huecos de la tabla armónica que recortaban algunas fundamentales y el volumen de las notas es uniforme, el ataque se levanta en 5 ms y desaparece el "tic" de cuerda pulsada, y las notas agudas suenan, decaen y dejan resonancia. El brillo estridente se redujo un poco, según lo elegido entre tres timbres.
- Los graves son más profundos, como cuerdas entorchadas de cobre: la octava más grave se apaga despacio desde el principio y resuena más, la fundamental suena más llena y el volumen de cada nota no cambia.
- El piano recibe una generosa reverberación de sala de conciertos (tiempo de reverberación medio 2.3 s, cantidad de reverberación 0.18 → 0.40).
- El pedal de resonancia se pisa en cada acorde, así que todas las notas suenan hasta el acorde siguiente, y en cada cambio de acorde se oye soltar y pisar el pedal.
- El piano suena menos a máquina: las notas suaves tienen agudos más oscuros, la misma nota suena algo distinta cada vez, los instantes de pulsación y las notas de los acordes oscilan unos ms como los de una persona, y las demás cuerdas resuenan con el pedal pisado.
- Se corrigió que a veces se perdiera el primer acorde del piano justo después de pulsar reproducir.
- Con el piano solo, la mano derecha de cantautor y con personalidad se queda en el registro medio, el volumen de cada nota varía un poco, los arpegios de las canciones lentas se aceleran hacia arriba y el acorde final se arpegia rápido. La variación de volumen, los sonidos del pedal y las variantes de rasgueo de la guitarra acústica quedan fijos para cada canción, así que son idénticos en cualquier dispositivo.
- Se corrigió que el modo de guitarra acústica elegido (seguir los rasgueos, cantautor) pasara a cantautor o automático al volver a abrir la aplicación (un problema de migración de los ajustes guardados presente desde la 1.21.0).

#### 1.23.2 (2026-11-01)
- En las canciones lentas el piano también arpegia los acordes desde la nota más grave: despacio en las secciones suaves y apenas en las fuertes.

#### 1.23.1 (2026-11-01)
- En las canciones lentas, la guitarra acústica recorre las cuerdas despacio ("drrrrin") cuanto más suave toca, y las desgrana un poco ("driin") incluso cuando toca fuerte.

#### 1.23.0 (2026-11-01)
- La mano izquierda del piano se mueve por el registro grave y medio. Elige entre redondas, quintas abiertas, acordes partidos en negras y corcheas, síncopas, octavas y bajo bombeado según el tamaño de la sección y el tempo, usa otra figura cuando una sección vuelve y añade una nota de paso hacia el acorde siguiente al final de las frases.
- Ningún modo de piano suena tan monótono: la mano derecha cambia de registro y volumen según la sección y su nota superior se mueve por grados, y con personalidad cambia la textura y la forma del arpegio cada dos compases.

#### 1.22.0 (2026-11-01)
- La **unidad de cambio de acorde** también fija la densidad de los instrumentos. Los modos que tocan siguiendo la canción tocan solo sobre los pulsos por pulso, unas dos veces más por ½ pulso y unas cuatro veces más por ¼ pulso (en canciones en tresillo, unas una, tres y seis veces por 1, ⅓ y ⅙ de pulso). La información del análisis muestra la densidad junto a la unidad (“코드 변화 단위”).
- Para que el piano no suene como un clavecín, se reducen sus agudos según grabaciones reales de un Steinway y aparecen el cuerpo cerca de la fundamental y el sonido grave del martillo.

#### 1.21.0 (2026-10-31)
- La interpretación de piano y de guitarra acústica añade **Automático**, ahora por defecto. Al abrir una canción mira el ritmo del original y elige siguiendo la canción, cantautor o con personalidad para el piano, y cantautor o siguiendo el rasgueo para la guitarra.
- Durante la reproducción, la marca de golpe hacia abajo (⊓) salta hacia abajo, y la línea ondulada del arpegio lento se balancea despacio al ritmo del pulso mientras salta.
- La información del análisis muestra el patrón que toca realmente el piano (“피아노 패턴”) y los patrones de siguiendo el rasgueo (“통기타 스트럼”). En los patrones de guitarra, una casilla sin golpe se escribe ✗ y un silenciado M.

#### 1.20.0 (2026-10-31)
- La pantalla ya no se oscurece ni se apaga durante la reproducción.
- **Tipo de acorde** pasa a tener por defecto "Ampliado" (hasta sus2, aug, m7♭5 y dim7). Los ajustes guardados con el valor anterior (estándar) hasta 1.19.0 pasan una vez a ampliado; si se eligió básico (tríadas), se mantiene.
- **Unidad de cambio de acorde** añade "Por ¼ pulso" ("Por ⅙ pulso" en canciones en tresillo) y pasa a tener por defecto "Por ½ pulso" ("Por ⅓ pulso" en canciones en tresillo). Por ¼ pulso conserva casi todos los acordes hallados por ½ pulso y añade los cortos, así que aparecen más acordes.

#### 1.19.0 (2026-10-31)
- La interpretación de piano añade **Cantautor** (acompañamiento ajustado a la canción) y **Con personalidad** (arpegios, carreras y acorde final arpegiado). Con la guitarra activada, el piano rellena en un registro más agudo los huecos que deja la guitarra.

#### 1.18.0 (2026-10-31)
- El piano se acerca ahora a un gran cola Steinway, con un golpe de los martillos sobre las cuerdas más claro.
- La guitarra siguiendo el rasgueo cae ahora justo en el pulso. El “di-ri-ring” del acorde final se oye cuerda a cuerda, y los golpes hacia arriba que llegan solos, no justo después de uno hacia abajo, suenan un poco más fuertes.

#### 1.17.0 (2026-10-30)
- La guitarra cantautor ya no repite un mismo patrón durante demasiado tiempo. Cada compás elige, entre varias formas de rasgueo, la que encaja con el ritmo del original, añade golpes donde el original golpea fuerte y deja huecos donde está vacío. Los compases tocados igual que el anterior bajan del 64% al 34% (acompañantes reales: 28%) y la coincidencia con acompañamientos reales de guitarra (F de GuitarSet) sube de 0.439 a 0.473.

#### 1.16.1 (2026-10-30)
- El piano suena más brillante y nítido. Los armónicos agudos (2~8 kHz) son 6~10 dB más claros y el volumen no cambia.

#### 1.16.0 (2026-10-30)
- El acompañamiento de guitarra acústica tiene ahora como modo predeterminado **cantautor**. En lugar de seguir cada sonido de la grabación original, elige, como un acompañante de guitarra acústica, un patrón de rasgueo acorde con el tempo y el carácter de la canción, toca más espaciado en los tramos tranquilos y más lleno en los fuertes, y toca igual los tramos que se repiten. Llena antes de un tramo que sube mucho y anticipa los acordes que cambian entre pulsos. Los tramos tranquilos siguen el ritmo del original: mantienen el ritmo suave o se aligeran con una sola densidad; en los cortes donde paran los acordes se detiene tras un golpe, y el último acorde se toca una vez y se deja sonar. Los modos anteriores (siguiendo el rasgueo, 4, 8 y 16 tiempos, swing) se pueden seguir eligiendo en “Ajustar el pulso · Ajustes de instrumentos”.
- El modo siguiendo el rasgueo también toca con el mismo ritmo los tramos que se repiten (estrofas, estribillos) (la proporción de pulsos repetidos tocados igual pasó del 35% al 76%).

#### 1.15.1 (2026-10-29)
- La guitarra acústica ya no recorre las cuerdas tan despacio que cada rasgueo suena arrastrado. Ahora rasguea a la velocidad de una guitarra acústica real, hasta 1.25 veces más rápido cuanto más fuerte y hasta 0.8 veces más lento cuanto más suave.
- El rasgueo lento arpegiado solo se hace en la parte final de la canción (último acorde, compás que lleva al outro, acordes sostenidos al final). Se quitaron los rasgueos lentos al principio y en medio de la canción.
- La guitarra acústica toca un poco más fuerte cuanto más fuerte suena la grabación original y un poco más suave cuanto más tranquila. Antes, todas las partes fuertes se tocaban con la misma fuerza.
- La guitarra acústica ya no rasguea ligeramente desfasada respecto de la grabación original. Mide el momento del rasgueo original entre los fotogramas de análisis (en vez de redondearlo a fotogramas separados 11.6 ms) y adelanta un poco los rasgueos hacia arriba, que empiezan por las cuerdas finas y por eso sonaban tarde, para que cada rasgueo suene justo a tiempo con la grabación original.
- La guitarra acústica suena más fuerte (+6 dB) y el piano un poco más fuerte (+3 dB).

#### 1.15.0 (2026-10-29)
- La guitarra acústica ahora rasguea despacio desde las cuerdas graves, sonando como un acorde arpegiado en lugar de un golpe seco, en el último acorde de la canción, en el primer pulso del compás justo antes de una parte que sube mucho de volumen (un clímax) y en los acordes sostenidos más de un compás. Cuanto más lenta la canción, más lento el rasgueo, y la tabla lo marca con una línea ondulada vertical a la izquierda del `⊓`.
- La guitarra acústica ahora coloca los rasgueos hacia arriba con alegría y a ritmo, siguiendo una mano que sube y baja sin parar. Las canciones rápidas llevan ↓↑ en corcheas y las lentas un ↓↑ en semicorcheas antes del pulso siguiente, y si falta el rasgueo hacia abajo que lleva a un rasgueo hacia arriba añadido, también se añade. En las canciones rasgueadas densamente en semicorcheas también encuentra los rasgueos hacia arriba suaves tapados por la batería. En 14 grabaciones reales, los rasgueos hacia arriba pasaron del 1~31% al 19~54%.
- Durante la reproducción, los signos de rasgueo de la guitarra acústica se hinchan y dan un pequeño salto 0.1 s antes de cada rasgueo, al caer se aplastan como un muelle, vuelven a erguirse y recuperan su tamaño normal en 0.33 s.
- La guitarra acústica tiene ahora un timbre distinto en cada cuerda. Las cuerdas entorchadas (E, A, D, G) suenan más oscuras y llenas y las lisas (B, E) más brillantes, lo que corrige las cuerdas finas chillonas y las gruesas demasiado bajas sin perder el ataque del rasgueo.
- La resonancia de la guitarra acústica sale ahora de la propia guitarra en lugar de una reverberación de sala. Además de la resonancia del cuerpo, las cuerdas al aire que no se tocan resuenan con ella, afinadas al tono de referencia de la canción.
- Los controles de volumen regulan ahora el piano y la guitarra por separado. Un volumen de acordes guardado antes pasa a ambos controles.

#### 1.14.0 (2026-10-29)
- Con la guitarra acústica activada, la tabla muestra los rasgueos que toca como signos entre los nombres de acordes y las barras diagonales. Los rasgueos hacia abajo se marcan con `⊓` y los rasgueos hacia arriba con `V` donde se tocan, y los pasajes con muteo o palm mute llevan una `M` sobre un corchete que une su primer y su último rasgueo. Si cambia el modo de interpretación de la guitarra acústica (siguiendo el rasgueo, 4, 8 o 16 tiempos, swing), los signos cambian con él.

#### 1.13.0 (2026-10-26)
- La guitarra acústica regula la fuerza con que toca. Donde la grabación original suena tranquila (estrofas, interludios tranquilos) toca suave, y donde crece (estribillos) toca fuerte, y también dentro de un compás toca fuerte en los puntos en que la grabación original toca fuerte y suave en los contratiempos tocados con poca fuerza. Hasta 1.12 a menudo tocaba, al contrario, más fuerte en los pasajes tranquilos. También se corrigió que los rasgueos hacia arriba fueran demasiado débiles en comparación con los de hacia abajo, y el timbre que depende de la fuerza se fija uno solo por compás para que no parpadee de un rasgueo a otro.
- Se volvió a pulir el sonido del piano de la interpretación de acordes ajustándolo a grabaciones de piano reales. Se oye el martillo golpeando la cuerda, y el sonido disminuye rápido al principio y luego se apaga de forma natural en la reverberación de una sala pequeña. Se corrigió que sonara de forma uniforme hasta tocar el acorde siguiente, como si se mantuviera pisado el pedal. El volumen es el mismo que en 1.12.
- Se corrigió que se vieran caracteres `\n` cerca de las fórmulas en la página de ayuda.

#### 1.12.2 (2026-10-26)
- Los tramos del comienzo de una canción en los que solo suena la voz, sin acompañamiento (aunque haya efectos de sonido), ya no llevan acordes y quedan como N.C. Se corrigió que las notas cantadas se leyeran como un acorde y aparecieran acordes que no venían al caso; en estos tramos tampoco tocan el piano ni la guitarra acústica. Aparece en la información del análisis la línea "sin acompañamiento" ("무반주").

#### 1.12.1 (2026-10-26)
- El modo siguiendo el rasgueo de la guitarra acústica ahora también toca los rasgueos a contratiempo que en la grabación original se tocan suavemente. En canciones de banda toca con menos frecuencia solo rasgueos hacia abajo dispersos en los pulsos: en 11 grabaciones reales los rasgueos pasaron de 1.04 a 1.28 por pulso y hay unas 1.7 veces más rasgueos hacia arriba.

#### 1.12.0 (2026-10-25)
- Se ha añadido la guitarra acústica (“통기타”) a la interpretación de acordes. Con los botones de piano y guitarra acústica de la parte superior se activan y desactivan por separado (la tecla P para el piano, la tecla G para la guitarra acústica), y si ambos están activados tocan juntos. La guitarra acústica busca el ritmo tocado en la grabación original y toca rasgueos hacia abajo y hacia arriba siguiendo ese ritmo ("siguiendo el rasgueo", “스트로크 따라”), y forma los acordes con digitaciones reales de guitarra.
- La guitarra acústica también puede tocar rasgueos de 4 beat, 8 beat y 16 beat. Entre las muchas variaciones de rasgueo que se aprenden en los métodos de guitarra, elige en cada compás la que mejor encaja con el ritmo de la grabación original y la toca hacia abajo y hacia arriba al pulso de la canción; los patrones elegidos aparecen en la información del análisis.
- Incluso donde no hay acorde (N.C.), si la grabación original tiene ritmo de batería u otros instrumentos, la guitarra acústica toca un muteo ("chas") con las cuerdas apagadas, o, si la nota del bajo es clara, un palm mute de esa nota. No toca en los comienzos, finales ni pausas silenciosos.
- Se ha añadido a la guitarra acústica el rasgueo swing (“스윙 스트럼”). En cada pulso toca dos corcheas, una larga y otra corta (↓·↑), en la primera y la tercera posición del tresillo, y si la grabación original tiene swing se ajusta a la proporción medida en ella.
- En las canciones analizadas como tresillo (12/8·6/8, etc.), la opción "Por ½ pulso" (“½박 단위”) de la unidad de cambio de acorde pasa a ser "Por ⅓ pulso" (“⅓박 단위”) y divide el pulso en partes de ⅓. Los acordes que cambian en posiciones de corchea se escriben en esa posición, y el metrónomo también añade dos "tic" entre pulsos.
- Se rehízo el sonido del piano de la interpretación de acordes. Se añadieron un timbre que cambia según la fuerza del martillo, batimientos en todos los armónicos, el sonido del martillo al percutir la tabla armónica, la resonancia de la madera de la tabla armónica y apagadores distintos según el registro.
- Con el mismo ajuste del volumen de acordes ("코드"), el piano y la guitarra acústica suenan con el mismo volumen.

#### 1.11.11 (2026-10-25)
- Se corrigió que, al reproducir con un panel abierto, la página se desplazara al compás actual y alejara el panel. Mientras el panel de corrección y ajustes de arriba, o el de cifrado en texto o el de información del análisis de abajo, esté abierto, el desplazamiento automático se detiene; vuelve a funcionar al cerrar los paneles.

#### 1.11.10 (2026-10-21)
- El README ahora está disponible en seis idiomas (한국어 · English · 日本語 · 中文 · Français · Español). Cambie de idioma con el selector de la parte superior. La interfaz de la aplicación y la página de ayuda siguen en coreano.

#### 1.11.9 (2026-10-18)
- Se corrigió que, al desactivar en la configuración la notación de bajo ("베이스음 표기"), la decisión de 1.11.8 sobre acordes de un pulso en el primer tiempo del compás pudiera cambiar. Al desactivar la notación se omitía el ajuste de inversiones, y el mismo acorde con distinta inversión se trataba como otro acorde. Ahora la decisión es la misma con la notación activada o desactivada, y el resultado con la configuración por defecto (notación activada) no cambia.

#### 1.11.8 (2026-10-18)
- Se corrigieron los casos en que un acorde de un pulso que solo suena en el primer tiempo del compás se fundía con el acorde de los pulsos siguientes y desaparecía (segundo compás de 「해질녘 예스터데이」 (Haejilnyeok yesuteodei), `A♯m7 D♯m7`). El primer tiempo se anota aparte solo cuando en él otro acorde lleva una clara ventaja, las notas de ese acorde se tocan de nuevo en el primer tiempo y el acorde original se vuelve a tocar en el segundo, y los dos acordes tienen distinto bajo. No se cambian los casos en que la reverberación del acorde anterior se mezcla y suena como otro acorde.
- De las 1,268 canciones de prueba cambiaron 23 (uno o dos compases cada una), y no empeoró ningún punto en las canciones con respuestas de acordes.

#### 1.11.7 (2026-10-15)
- Se corrigieron los casos en que, en canciones que empiezan sin batería, con piano u otro instrumento, las semicorcheas anticipadas de la introducción se tomaban como pulsos, de modo que los pulsos salían irregulares y los acordes se desajustaban desde el primer compás (「해질녘 예스터데이」). Solo cuando la parte principal posterior tiene un tempo regular y las notas de la introducción encajan bien en posiciones de semicorchea de ese tempo, los pulsos de la introducción se prolongan hacia atrás con el tempo de la parte principal.
- De las 1,268 canciones de prueba solo cambió esta, y todas las demás siguen igual.

#### 1.11.6 (2026-10-14)
- Se corrigieron los casos en que canciones con corcheas regulares (acompañamientos de guitarra, rock de 8 tiempos, etc.) se anotaban en 12/8 o 6/8 a 2/3 del tempo real. Solo en las canciones cuyo pulso parece dividirse en tres y que la comprobación 4/3 de 1.11.5 no cambió, se prueba a volver a detectarlas a un tempo 3/2 veces más rápido, y solo se cambia cuando la puntuación de tempo, el acento y la división en corcheas del nuevo pulso y el intervalo de cambio de armonía apuntan todos en esa dirección.
- De las 1,268 canciones de prueba cambiaron 7, y en todas el pulso y el primer tiempo mejoraron o quedaron igual (en las 2 con respuestas de acordes, los acordes también mejoraron). 6 quedaron en el tempo correcto y 1 al doble del correcto (algo que se puede arreglar con los botones de corrección).
- La línea "nivel de pulso 4:3" ("4:3 박 단계") de la información del análisis pasa a ser "nivel de pulso 4:3·3:2" ("4:3·3:2 박 단계") y muestra también en qué sentido se volvió a detectar.

#### 1.11.5 (2026-10-14)
- Se corrigieron los casos en que canciones lentas con semicorcheas densas se anotaban en 12/8 a un tempo 4/3 veces más rápido (「아주 먼 옛날」 (Aju meon yennal) 92 BPM 12/8 → 69 BPM 4/4). Solo en las canciones cuyo pulso parece dividirse en tres se prueba a volver a detectarlas a un tempo 4/3 veces más lento, y solo se cambia cuando la puntuación de tempo, la división en corcheas del nuevo pulso y el intervalo de cambio de armonía apuntan todos en esa dirección.
- De las 1,268 canciones de prueba cambiaron 6; en las 5 con respuesta, los pulsos mejoraron y el primer tiempo mejoró o quedó igual. Las otras 13 de las 19 canciones de prueba con el mismo error se dejaron igual para no perjudicar a otras canciones.
- Aparece en la información del análisis la línea "nivel de pulso 4:3" ("4:3 박 단계") (solo en canciones cuyo pulso parece dividirse en tres; desde 1.11.6, "nivel de pulso 4:3·3:2").

#### 1.11.4 (2026-10-14)
- Se corrigieron los casos en que el último estribillo de una canción en 4/4 de principio a fin se anotaba como un cambio a 5/4. Si el tramo considerado como cambio de compás es largo, se comprueba si la armonía se repite a intervalos de 4 u 8 compases y, si se repite mejor con el compás original, no se anota el cambio de compás.
- Se corrigieron los casos en que, en canciones que tocan los acordes un poco antes del primer tiempo del compás, las barras de compás se desplazaban medio compás y se colaban compases cortos de 2 pulsos. Solo en las canciones con compases de distinta longitud se vuelve a buscar el primer tiempo del compás por los cambios de armonía en unidades de 2 pulsos, y ese resultado solo se usa si toda la canción se agrupa de forma regular y además coincide con los tramos que se repiten.
- Se corrigieron los casos en que, si una canción en mayor tenía muchos acordes vi7 (p. ej., D♯m7 en F♯ mayor), el nombre de la tonalidad se anotaba como la relativa menor (D♯ menor). Solo se escribe el nombre mayor cuando la distribución de notas apunta claramente a mayor.
- Estas tres correcciones solo actúan dentro del margen en que ninguna de las 1,268 canciones de prueba empeora. Cambiaron 7 canciones, y las que tienen respuesta correcta mejoraron todas o quedaron igual.

#### 1.11.3 (2026-10-14)
- El logotipo de Chordity de la cabecera de la aplicación aparece como icono (favicon) en las pestañas y los marcadores del navegador (Safari a partir de 26). La aplicación y la página de ayuda usan el mismo icono, y el icono también va dentro de la página, así que no se descarga ningún archivo aparte.
- El color del icono no sigue la elección de tema de la página, sino el modo claro u oscuro del navegador y del sistema operativo: en modo claro se dibuja con trazo oscuro y en modo oscuro con trazo claro. Tras cambiar de modo, puede que haya que recargar la página para que cambie el color del icono. Safari (según 26) lo dibuja con trazo oscuro sea cual sea el modo. Por eso se rodeó el trazo con un borde del color de fondo, para que el icono se vea incluso cuando el color de la pestaña y el del trazo son parecidos.

#### 1.11.2 (2026-10-13)
- En el aviso al pie de la aplicación y de la página de ayuda, "Chordity es una IA" ("Chordity는 AI이며") se corrigió a "Chordity analiza el sonido automáticamente, por lo que puede equivocarse" ("Chordity는 소리를 자동으로 분석하므로 틀릴 수 있습니다"). Chordity no usa modelos de inteligencia artificial entrenados; analiza con procesamiento de señal y modelos probabilísticos.
- Cambiaron las condiciones de uso. El uso personal y no comercial sigue siendo gratuito, pero modificar este software o extraer una parte (como el motor de análisis) para usarla en un programa propio requiere el permiso del autor original, incluso si solo lo usa usted. Los detalles están en [LICENSE](../LICENSE).

#### 1.11.1 (2026-10-13)
- El análisis es unas 1.8 veces más rápido. Se aceleró sin cambiar el orden de los cálculos, así que en esta parte los resultados son iguales; se recupera el tiempo que había aumentado en 1.11.0 y es incluso más rápido que 1.10.5.
- Se corrigió que en 1.11.0 la tonalidad de algunas canciones se anotara erróneamente hacia la relativa menor (「고민중독」 (Gomin jungdok): de B menor → E menor → F menor a G mayor → A♭ mayor).
- Los acordes semidisminuidos se escriben m7♭5 (número romano ø) en lugar de dim.
- Se añadieron a la sección de verificación los resultados de la revisión del momento y la calidad de los acordes.

#### 1.11.0 (2026-10-13)
- Se redujeron mucho los casos en que la melodía cantada se mezclaba con la armonía y se leía erróneamente un acorde vecino con muchas notas comunes (C ↔ Am, G7 ↔ Gm7, etc.). En grabaciones estéreo, se atenúa la voz situada en el centro y se decide el acorde escuchando más fuerte el acompañamiento, y se reúnen las evidencias de acordes entre lugares que se repiten, como la 1.ª y 2.ª estrofa o los estribillos, para corregir errores arrastrados por una sola aparición de la melodía. En 10 canciones populares reales, la fundamental del acorde subió del 90.4% al 93.7%, y las 10 mejoraron.
- Pulso, primer tiempo y compás no cambian. La tonalidad no cambia en las 10 grabaciones reales, y al cambiar los acordes cambió la tonalidad de 23 de las 1000 canciones de GTZAN (comparadas con la respuesta correcta, 7 pasaron a correctas y 5 a incorrectas).
- Los archivos estéreo tardan un 40% más en analizarse.
- Se añadieron los resultados de la verificación con 10 grabaciones reales a la página de ayuda y a la sección de verificación de este documento.

#### 1.10.5 (2026-10-11)
- Se corrigió que la regla de ajuste de la posición de las modulaciones anotara un compás tarde incluso los casos en que, en el primer compás de la nueva tonalidad, hay una breve pausa y enseguida se toca la tónica nueva. Solo se anota la nueva tonalidad desde el compás siguiente cuando más de la mitad del compás es silencio y la nueva tónica todavía no ha aparecido.
- Se corrigió que, en canciones cuyos pulsos de introducción se reajustaron a la parte principal, si en la introducción se había detectado también otro compás, la indicación de compás pudiera quedar desalineada con los compases o se anotara un cambio de compás inexistente.
- Al adelantar o retrasar el primer tiempo con la corrección, las barras de compás de la introducción reajustada se desplazan junto con la parte principal.
- Se evitó que, en archivos en los que la canción empieza a sonar de inmediato, al reajustar la introducción pudiera aparecer un pulso antes de 0 segundos.

#### 1.10.4 (2026-10-11)
- Se corrigió que, en introducciones con pocos instrumentos, los pulsos se deslizaran un poco más lentos, arrastrados por acentos anticipados al final del compás, y las barras de compás se desfasaran como medio pulso. Si la introducción continúa con el mismo tempo que la parte principal, esos pulsos y barras de compás se prolongan hacia atrás hasta el final de la introducción (p. ej., la introducción de 「マリーゴールド」 queda en tres compases completos).
- Se pulió que la marca de modulación apareciera uno o dos compases antes de la frase de la nueva tonalidad. Los acordes que pertenecen a la tonalidad anterior, como su dominante (V7), se dejan en la tonalidad anterior, y si el primer compás de la nueva tonalidad empieza con una pausa (break), la nueva tonalidad se anota desde el compás siguiente (p. ej., el B menor de 「夜に駆ける」 desde el compás en que empieza el estribillo).

#### 1.10.3 (2026-10-11)
- Se verificaron tempo, compás, compases, tonalidad y acordes con cinco canciones populares reales de varios géneros ("Verificación con 5 grabaciones reales" en 4-6). En las cinco, tempo y compás son correctos, y en los acordes, comparados con gráficos publicados, la fundamental acierta en torno al 90%.
- Los acordes anticipados en el último pulso del compás (síncopa, nota de aproximación del bajo) se anotan, como en una partitura, como cambio en el primer tiempo del compás siguiente.
- Se corrigió que, al principio de la canción, el primer tiempo se detectara un pulso tarde y aparecieran una anacrusa falsa y compases de "3 pulsos" ("3박").
- Se evitó que solo la introducción se asignara a otra tonalidad y se anotara una falsa modulación al principio de la canción. Además, en canciones con modulación cuyo nombre de tonalidad mezclaba mayor y menor, como "C menor → F mayor", ahora se ajusta al modo principal de la canción y se escribe, por ejemplo, "C menor → D menor".

#### 1.10.2 (2026-10-11)
- El interior del recuadro amarillo que rodea el acorde actual se llena de naranja a medida que avanza la reproducción, como una barra de progreso. El extremo del relleno es la posición actual de reproducción y, al empezar un pulso, llega a la barra inclinada de ese pulso. Si un acorde sostenido continúa en el compás siguiente o en la línea siguiente, ese recuadro también se sigue llenando.
- En el tema claro, los acordes grises y el texto `N.C.` se oscurecieron un poco para que se lean también sobre el relleno naranja.

#### 1.10.1 (2026-10-11)
- Durante la reproducción, el acorde que suena en ese momento se rodea con un recuadro de rotulador amarillo claro. El recuadro abarca desde el pulso en que se tocó ese acorde hasta donde aparece el siguiente, y mientras se sostiene el mismo acorde (acorde gris) se extiende hasta el compás siguiente. Si cambia la línea, se dibuja un trozo por línea. Sustituye al rotulador que coloreaba el compás entero. En el tema oscuro, el recuadro es de un amarillo apagado para que el texto blanco se lea bien. El gris de los acordes grises y de `N.C.` se ajustó un poco para que se lean tanto sobre el recuadro como sobre el fondo.
- Cuando cambia el acorde, el recuadro salta como un muelle hacia el acorde siguiente. El extremo en la dirección del movimiento sale primero, se pasa un poco del objetivo y vuelve, y el extremo opuesto lo sigue.
- El nombre del acorde que suena se agranda de golpe al entrar y, al pasar al acorde siguiente, vuelve despacio a su tamaño. Solo crece lo justo para no tocar el nombre del acorde siguiente ni las indicaciones de encima y debajo del compás.
- Si está activado el ajuste de reducir movimiento del dispositivo, el recuadro y el nombre cambian al instante, sin movimiento.
- Se corrigió que, justo después de pulsar otro compás o moverse con las flechas durante la reproducción, el acorde y el compás inmediatamente anteriores al destino se mostraran un momento como posición actual.

#### 1.10.0 (2026-10-11)
- Las barras inclinadas de los pulsos en que se toca un acorde nuevo se dibujan más gruesas, para que se vea con qué ritmo se tocan los acordes. Se engrosa la barra del pulso (o del medio pulso en el modo "por medio pulso" ("½박 단위")) donde hay un acorde en letra negra, y en los lugares de acordes grises (que sostienen el anterior) y de `N.C.` la barra es normal.
- Se corrigió que, cuando un tramo de cambio gradual de tempo se detectaba dividido en dos o tres, los marcos hexagonales se dibujaran superpuestos y la píldora del tempo de llegada quedara encima de otro marco o se marcara dos veces en el mismo lugar. Los tramos que se superponen o se tocan en la misma dirección se fusionan en uno, y si se superponen cambiando de dirección, como al acelerar y luego frenar, se dividen en el pulso más rápido (o más lento).
- Después de dibujar el gráfico se mide el ancho real de las etiquetas de encima y debajo de los compases según el ancho de la pantalla, y las píldoras blancas, los marcos hexagonales, las píldoras negras (tonalidad y compás) y las indicaciones `N박` (N pulsos) se colocan de modo que no se solapen ni se salgan de la línea. Si las píldoras quedan cerca, la píldora de llegada se aparta un poco; el marco acorta el extremo que toca la píldora; y si el marco es tan corto que no cabe `여기까지 63` ("hasta aquí 63"), solo se escribe el número.
- Se corrigieron la píldora blanca del último pulso del último compás de la canción, que en pantallas estrechas se salía de la doble barra final, y el fondo de la indicación `N박`, que invadía la parte superior de la casilla del nombre del acorde. También se evitaron disposiciones en que la píldora del pulso final de una línea se salía de ella y provocaba desbordamiento horizontal en pantallas estrechas, la píldora de modulación al principio de una línea tocaba la línea bajo las barras inclinadas de la línea superior, o la píldora de modulación se solapaba con la indicación `N박`.
- Se corrigió que los nombres de acorde se solaparan cuando hay muchos acordes en un compás. El tamaño de letra ya no se estima por el número de caracteres, sino que se decide midiendo el ancho real tras dibujar, por lo que, según la canción, el tamaño de los nombres de acorde de algunos compases puede diferir un poco del anterior. En los compases donde no caben ni con la letra más pequeña, los nombres se alternan en dos líneas, arriba y abajo, y en el raro caso de que, en pantallas estrechas, un nombre largo en el último pulso del compás no quepa ni en dos líneas, se quita primero el bajo (`/F♯`) y se añade `…`.
- Se corrigió que, sin cambio de tonalidad, se anotara una modulación a la misma tonalidad, como `C 장조 → C 장조` (C mayor → C mayor). Si tras dividir los tramos de tonalidad y volver a decidir la tonalidad por los acordes dos tramos vecinos quedan en la misma tonalidad, se fusionan en uno.
- Se corrigieron los casos en que canciones rápidas (160~180 BPM) se detectaban a la mitad de tempo. En particular, las canciones en que el pulso lento caía sobre la caja (tiempos 2 y 4), el primer tiempo del compás se desfasaba y dos acordes se mezclaban en un pulso, generando muchos acordes de séptima y con barra (p. ej., un rock de 178 BPM detectado a 89 BPM), ahora se detectan con su tempo y sus compases correctos. Las canciones rápidas con sensación half-time (p. ej., 170 BPM detectadas a 85 BPM) también se corrigen al doble.
- Se hizo más estricta la decisión de reducir el tempo a la mitad, con lo que se redujeron los casos en que canciones de 110~130 BPM se reducían a la mitad por confundirlas con detecciones de corcheas como pulsos.
- En canciones en que la batería toca un backbeat, el patrón par/impar del bombo (tiempos 1 y 3) y la caja (tiempos 2 y 4) se usa también para decidir el primer tiempo del compás. Se redujeron los casos en que, en riffs sincopados donde el acorde cambia antes del primer tiempo, el compás se desplazaba un pulso o se colaban compases falsos de 3 o 5 pulsos, y bajaron mucho los casos en que canciones en 4/4 se anotaban erróneamente como 7/4, 5/4 o 3/4. También se corrigió que, en finales de canción donde los acordes cambian un pulso antes, se anotara un cambio a 3/4.
- Si la unidad de cambio de acorde es ½ pulso, el metrónomo añade entre pulsos un "tic" suave y agudo, sonando como "TOC-tic-tac-tic-tac-tic-tac-tic".
- Se corrigió que, a mitad de una canción en mayor, se anotara como si modulara a la relativa menor (p. ej., G mayor → E menor). Los tramos vecinos divididos entre relativas mayor y menor se fusionan y se vuelven a decidir, y solo se anota menor cuando claramente lleva ventaja.
- Los m7 con la tercera en el bajo, como Am7/C o Em7/G, son acordes de sexta con las mismas notas, así que se escriben C y G. Se conserva el nombre original donde el bajo es difuso y pudo oírse mal, y en los m7 que pasan fugazmente entre dos acordes iguales. También se corrigieron a tríada los casos en que se anotaba sus4 aunque la tercera sonaba claramente.
- Se añadieron a 4-6 los resultados comprobados con grabaciones reales (998 de GTZAN, 180 de GuitarSet y tres canciones populares). En algunas de las canciones que cambiaron, la posición del primer tiempo del compás o los nombres de acordes pueden diferir de antes.

#### 1.9.4 (2026-10-10)
- Se corrigió que, en pantallas muy estrechas (320px o menos), la aplicación se desbordara horizontalmente al abrir una canción. Los tres controles deslizantes de volumen se reparten el ancho y caben en una línea, y las listas desplegables del panel de corrección se ajustan a sus casillas. En pantallas aún más estrechas (menos de unos 310px), la barra de tema baja a la línea siguiente.
- Se corrigió que el cuadro del gráfico de acordes en texto sobrepasara el borde derecho del panel.
- En pantallas estrechas, los títulos de los paneles ya no se parten a mitad de palabra.

#### 1.9.3 (2026-10-10)
- Se corrigieron la cabecera de la página de ayuda, que se desbordaba un poco horizontalmente en pantallas muy estrechas (320px), y la etiqueta "ayuda" ("도움말"), que con anchos de móvil (375~410px) se aplastaba verticalmente y hacía crecer la cabecera a dos o tres líneas. Con anchos de móvil se oculta la etiqueta "ayuda", y en pantallas más estrechas la barra de tema baja a la línea siguiente.

#### 1.9.2 (2026-10-10)
- Se añadió al pie de la aplicación y de la página de ayuda un aviso de derechos de autor y condiciones de uso. Las condiciones detalladas están en el archivo LICENSE del repositorio.
- El texto del aviso del pie se oscureció un poco para superar el criterio de legibilidad (4.5:1) también en el tema claro.

#### 1.9.1 (2026-09-30)
- El botón de tema de arriba a la derecha pasó a ser una barra de tres casillas: sistema, claro y oscuro. La casilla elegida se rellena para mostrar el estado actual, y al elegir sistema se vuelve a seguir el ajuste del dispositivo.
- La aplicación y la página de ayuda comparten el mismo tema. También se puede elegir con las flechas del teclado, y se respeta el ajuste de reducir movimiento.

#### 1.9.0 (2026-09-30)
- Se añadió a la reproducción de acordes el modo "seguir la canción" ("곡 따라") y se hizo el predeterminado. Los lugares que en el original se tocan de nuevo (letra negra en el gráfico) se vuelven a tocar, y los sostenidos (gris) siguen sonando, imitando la textura de ataque del original.
- En la configuración se puede elegir, como antes, "cuando cambia el acorde" ("코드가 바뀔 때"), "de nuevo en cada compás" ("마디마다 다시") y "en cada pulso" ("박마다").

#### 1.8.4 (2026-09-30)
- El gris (ligado) solo se anota cuando el acorde del compás anterior se sostiene sin tocarse de nuevo. Aunque sea el mismo acorde, si se vuelve a tocar en el primer tiempo del compás se escribe en letra negra.
- Cuando se decide que un acorde cambió en un tiempo débil, pero lo correcto es considerar que ya había cambiado en el tiempo fuerte anterior (p. ej., Esus4 → E en un acompañamiento arpegiado), el cambio se traslada al tiempo fuerte anterior.

#### 1.8.3 (2026-09-30)
- La barra de reproducción, que queda fija en la parte superior de la pantalla al desplazarse, muestra el tempo actual. Así se ve cómo cambia el tempo incluso mientras se recorre el gráfico hacia abajo.
- Se ajustaron los espacios para que la barra de reproducción no se haga más gruesa en pantallas estrechas (375px o más).

#### 1.8.2 (2026-09-30)
- La grafía de los nombres de acorde sigue la función armónica (números romanos). El acorde napolitano de C mayor se escribe D♭/F y no C♯/F, y el bajo de las inversiones con la letra de la nota constitutiva (E♭7/D♭, no E♭7/C♯).
- Cuando haría falta un doble accidente o saldría F♭·C♭·E♯·B♯, que no están en la tonalidad, se usa el nombre enarmónico.

#### 1.8.1 (2026-09-30)
- En el primer compás de la canción se muestran la tonalidad y el compás iniciales, como la armadura y la indicación de compás de una partitura (`C 장조` `4/4`, es decir, "C mayor" y 4/4).
- En las etiquetas de los lugares donde algo cambia, se añade al nuevo valor la partícula coreana `로/으로` ("a") según la ortografía (`D 장조로`, `3/4으로`, `132로`, `63으로`). En las etiquetas del comienzo de la canción no se añade partícula.

#### 1.8.0 (2026-09-30)
- La indicación de tempo (píldoras blancas, marcos hexagonales) se trasladó a la línea bajo las barras inclinadas, para que las barras y el pulso actual se vean incluso en los tramos de cambio gradual de tempo.
- Durante la reproducción, el marco hexagonal se llena del color del rotulador a medida que se avanza y, al llenarse por completo, se desvanece a blanco durante 0.8 segundos.
- La píldora de llegada al final del marco se enciende en el pulso de llegada durante un pulso × 1.1 + 0.06 segundos y luego se apaga.

#### 1.7.0 (2026-09-30)
- En los tramos de cambio gradual de tempo se dibuja un marco hexagonal blanco (triángulos en ambos extremos, rectángulo en el centro) que los abarca. La longitud que cubre el marco es el tramo en que cambia el tempo.
- Dentro del marco se escribe normalmente el tempo de llegada, como `여기까지 63` ("hasta aquí 63"), y si la posición de reproducción está dentro del marco se muestra el tempo actual, como `현재 67` ("ahora 67").
- En el pulso donde termina el cambio se escribe el tempo de llegada en una píldora blanca.
- Los tramos de cambio gradual se indican en la información del análisis y en el gráfico de texto.

#### 1.6.0 (2026-09-30)
- Si el compás cambia a mitad de la canción, en la casilla de compás de arriba se muestra algo como `4/4 → 3/4 → 4/4`, y en el compás donde cambia se pone la etiqueta `3/4로` ("a 3/4").
- En el pulso donde empieza la canción y en los lugares donde el tempo cambia de golpe, el tempo se escribe en una píldora blanca (`120`) en el lugar de la barra inclinada.
- Durante la reproducción, la casilla de tempo de arriba sigue el tempo de cada punto. Si el tempo cambia gradualmente, el número también cambia paso a paso.
- Los cambios de compás y de tempo también se anotan en el gráfico de texto y en la información del análisis.

#### 1.5.0 (2026-09-30)
- Se siguen las canciones cuyo tempo cambia mucho a mitad. Los resultados de las canciones con tempo constante son iguales que antes.
- Se reconocen automáticamente los compases de 5/4 y 7/4.
- Se corrigió el problema de que el swing rápido con walking bass se tocara una vez por compás (candidatos de tempo hasta 300 BPM).
- Se reconocen los acordes cuyo bajo es una nota fuera del acorde (un tono por encima), como F/G o B♭/C, y los power chords del rock (E5).
- Se redujeron los casos en que el walking bass o un bajo que alterna fundamental y quinta se anotaban erróneamente como inversiones.
- Se verificó con el criterio de dar prioridad a los resultados de la música popular. Las variantes con extensiones, la separación armónica/percusiva, el croma NNLS y el modelo bar pointer se compararon, pero no se incorporaron porque empeoraban o no mejoraban los resultados de la música popular.

#### 1.4.2 (2026-09-27)
- Se muestra la versión junto al título de la aplicación y de la página de ayuda.
- Se añadieron al README las reglas de versión y el historial de cambios.

#### 1.4.1 (2026-09-27)
- El aviso del pie se retocó a "Chordity es una IA y puede equivocarse. Compruebe de oído las partes importantes." ("Chordity는 AI이며 실수할 수 있습니다. 중요한 부분은 귀로 들어 다시 한번 확인해 주세요.").
- Se puso al principio del README un índice que lleva a todas las secciones.

#### 1.4.0 (2026-09-26)
- Se creó una página de ayuda (`information.html`) que reúne la base de las decisiones. Contiene los casos en que el resultado puede ser erróneo y cómo comprobarlo, cómo leer la información del análisis, los principios, las fórmulas, la física del sonido, la estructura, la verificación, la terminología y las referencias, con índice, búsqueda y temas claro y oscuro.
- Se puso un aviso al pie de la pantalla que abre la página de ayuda al pulsarlo.
- Desde la información del análisis se enlaza a la página de ayuda que explica el significado de cada elemento.

#### 1.3.1 (2026-09-26)
- La elección de notación de acordes (nombres de nota, Camelot, números romanos) se trasladó del panel de configuración a una barra justo encima del gráfico. Con el foco en la barra, también se cambia con ← y →.
- El ajuste de reconocimiento de acordes que quedó en el panel de configuración se renombró como "tipos de acorde" ("코드 종류").
- Se añadieron al README imágenes y explicaciones de cada notación.

#### 1.3.0 (2026-09-26)
- Se añadió la notación de análisis armónico con números romanos. Se anotan el grado y la familia de tríada mayor o menor (mayúsculas y minúsculas), °·ø·+·M, el cifrado de inversiones (6, ⁶₄, ⁶₅, ⁴₃, ⁴₂), los acordes secundarios (V/x, vii°/x, ii/x) y los acordes prestados (♭VI, etc.).
- La tonalidad se comprueba una vez más con los acordes reconocidos. Junto con la distribución de notas se miran la escala en la que encajan los acordes, el tiempo en que aparece la tónica, la cadencia V → I, el primer y el último acorde y el primer acorde de las frases de 4 compases. La tonalidad de las 18 canciones sintéticas con tonalidad clara pasó a ser correcta en todas (antes, 17).

#### 1.2.0 (2026-09-26)
- Los acordes y la tonalidad se pueden ver con los números de la rueda Camelot (8B, 8A). El gráfico de texto también se exporta en Camelot.

#### 1.1.1 (2026-09-26)
- "En uso" ("적용 중") muestra por separado no solo las correcciones de pulso, sino también los ajustes distintos de los predeterminados.
- El deshacer se dividió en dos: "deshacer correcciones de pulso" ("박 보정 되돌리기") y "restablecer la configuración predeterminada" ("설정 기본값으로").

#### 1.1.0 (2026-09-26)
- Si la tonalidad cambia dentro de la canción, se busca desde qué compás y pulso y a qué tonalidad, y se muestra en el gráfico, en la casilla de tonalidad, en el gráfico de texto y en la información del análisis.
- En cada tramo, los acordes se escriben con los ♯/♭ propios de su tonalidad (en un tramo en E mayor, G♯m7 en lugar de A♭m7).
- En las modulaciones que pasan por la dominante de la nueva tonalidad, siguiendo la convención de las partituras, se toma como posición de la modulación el lugar donde aparece la nueva tónica.

#### 1.0.0 (2026-09-26)
- Se fijó el nombre Chordity. El logotipo, el título y los documentos pasaron al nuevo nombre, y la configuración guardada se sigue usando tal cual.

### Versiones de desarrollo 0.x (마디 코드)

Antes de decidir el nombre oficial, se desarrolló con el nombre "마디 코드" ("acordes por compás").

#### 0.4.1 (2026-09-26)
- Se corrigieron las fórmulas del README para que se vean bien en GitHub.
- Se ordenó la estructura del repositorio (carpeta `docs`) para que las capturas de pantalla se vean en el README.

#### 0.4.0 (2026-09-25)
- Con un seguimiento de pulsos que sigue el tempo local en unidades de pocos segundos, los pulsos no se desplazan ni siquiera en tramos de ritmo complejo como los rellenos.
- Si el bombo y la caja se concentran en pulsos del mismo lado, se considera que se han tomado corcheas como pulsos y se vuelve a seguir con el nuevo tempo. Se corrigió el problema de que las baladas lentas se detectaran al doble de tempo.

#### 0.3.1 (2026-09-25)
- Se subió el volumen de la reproducción de acordes y se alargó la resonancia.
- El piano se afina según el diapasón de la canción.

#### 0.3.0 (2026-09-25)
- En el momento en que cambia el acorde, se toca el acorde con un piano (al cambiar, en cada compás, en cada pulso).
- Los volúmenes de música, clic y acordes se ajustan por separado, y se añadió un limitador para que el sonido no se rompa aunque se superpongan los tres.
- Las notas de piano se sintetizan directamente imitando la física de las cuerdas.

#### 0.2.1 (2026-09-25)
- Se escribió el README. Contiene una explicación sencilla, los principios, el funcionamiento, los algoritmos y las fórmulas.

#### 0.2.0 (2026-09-25)
- Se creó la interfaz. Incluye abrir archivos y arrastrar y soltar, gráfico de acordes por compás con rotulador, metrónomo ajustado a la música, corrección de pulsos, copia del gráfico de texto, información del análisis, temas claro y oscuro y atajos de teclado.

#### 0.1.0 (2026-09-25)
- Se creó el motor de análisis. Incluye remuestreo sin retraso, FFT real, ataques por banda, estimación de tempo, seguimiento de pulsos por programación dinámica, verificación de fase y de nivel de pulso, diapasón y croma, inferencia del primer tiempo del compás, inferencia de acordes con inversiones y pruebas de regresión con audio sintético.

<p align="right"><a href="#índice">↑ Volver al índice</a></p>
