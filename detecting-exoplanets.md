Una gran ventaja del método del periodograma es que genera un valor llamado potencia. Scargle (1982) demostró que la distribución de probabilidad devuelta por este método es exponencial, y por lo tanto la probabilidad de una falsa alarma se define como:
donde z es la potencia en una frecuencia dada y N es el número de frecuencias muestreadas.
Lamentablemente, la formulación para calcular el FAP solo es válida en el caso en que los datos no se agrupen en su muestreo. Los datos informados aquí son agrupados ya que se toman hasta cuatro observaciones por noche, pero ninguna durante el día.

Para superar este problema, Eaton et al. (1995) sugirieron calcular el poder del período más probable en un conjunto de datos creados aleatorizando el número nocturno asociado con las observaciones de una estrella determinada. Al calcular la potencia máxima en una gran cantidad de datos aleatorizados, la conversión de potencia a FAP se puede determinar individualmente para cada conjunto de observaciones de manera estadística. Sin embargo, aún es posible tener varios períodos posibles con menos del 1% de probabilidad de ser cierto. Esto se debe a un aliasing en el conjunto de datos. El aliasing es causado por la periodicidad en las observaciones de temporización que se combinan con la naturaleza periódica de la fuente. El teorema de muestreo muestra que si la frecuencia de una función continua (en este caso, la amplitud) es menor que la mitad de la frecuencia de muestreo (la frecuencia de Nyquist), la señal original puede recuperarse. Dado un intervalo de tiempo de muestreo, uno puede identificar observaciones individuales en el tiempo t como las observaciones. Si uno observara un número infinito de veces, uno obtendría:


donde: 

es la frecuencia de Nyquist. Esto tiene un desafortunado efecto secundario, Dos ondas, y da las mismas muestras si difieren en 1 /. Esto implica que cualquier muestra dada puede reconstruirse en un número infinito de señales originales, todas separadas por n / en el espacio de frecuencia. Cualquier potencia en la densidad espectral que existe fuera del rango de búsqueda se mueve al rango de búsqueda. Dos períodos p1 y p2 darán las mismas muestras, y por lo tanto serán indistinguibles, si difieren por la inversa de la frecuencia de muestreo. El problema se complica por las dos frecuencias de muestreo en los datos, el ciclo diurno y las tres horas entre muestras cada noche. El aliasing hace que varios picos en el análisis del periodograma aparezcan con un poder similar.

(El periodograma Lomb-Scargle arroja una estimación de la potencia de Fourier en función del período de oscilación.)

* Primero: Para buscar/ver si existe algún planeta en la estrella se hace un periodograma un "power spectrum"
* 

**51peg**: 