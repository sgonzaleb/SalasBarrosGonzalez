# Análisis de visualizaciones

## Visualización 1: La Brecha del 9: Eficiencia xG vs. Sentimiento del Hincha
Eje X: Goles menos Goles Esperados (xG). Eje Y: Aprobación en redes (%). Tamaño: volumen de comentarios.
- **Qué dimensiones y mensajes comunica:** ...
  -Nuestro primer hallazgo, el sesgo de resultado, que al final un nueve es mediáticamente sobrevalorado solo por el hecho de marcar gol, ósea el factor gol desequilibra las actuaciones individuales y eleva desproporcionalmente el mérito o la actuación del jugador. El gráfico entonces muestra la diferencia de las críticas que recibe un jugador a la hora de marcar un gol y en otro partido cuando no lo hace, teniendo a veces otras estádisitcas individuales que demuestran su gran aporte al equipo pero que no se compara con el facftor gol. Es un contraste marcado que el gráfico lo resalta, además se puede ver con cada jugador por separado.

  -Tema 02: Rendimiento en cancha vs. ruido en Instagram
Escala normalizada de 1 a 10. Selecciona un caso para comparar el partido real frente a su impacto digital.

-Este gráfico cumple misma función que el anterior, demostrar lo que se dice con elementos visuales directos, en este caso se comunica la diferencia que existe cuando un jugador reconocido como Haaland se mantiene al nivel de las expectativas(jugando muy bien) pero no sobresalta, versus la diferencia de cuando un jugador que no genera tantas expectativas y por lo mismo cuando sorpende con alguna actuación arrasa con las redes. Lo que también genera un balance desproporcional en la medición de la calidad del jugador. Por lo que muestra que los grandes jugadores viven condenados a la execlencia, otro sesgo.

-Tema 03: La ceguera de la promesa: el doble estándar de la ilusión juvenil en la Premier.
Misma función que los anteriores pero que comunica de otra fomra. Mostrando con porcentajes y también con el contraste de la parte subjetiva que son los comentarios. Esto demuestra el último sesgo el cual es, como la ilusión se mantiene muy alta por los jugadores promesas (muy jóvenes) que podrían beneficiar al equipo en un futuro cercano versus a los veteranos que representan a la realifad actual del equipo, lo que genera una distorción en el trato y la valoración de los jugadores en los medios. Ilusión por las expectativas más que la realidad objetiva.


- **Cómo aporta a la historia / hipótesis:** ....ç
- Estos formatos aportan con dinamismo y un elemento visual potente que deja visto lo abstracto de nuestros análisis respaldado con evidencia clara y precisa.
  
- **Cómo se generó (código o herramienta utilizada):** ...
  -Se usaron dos mecanismos de ayuda para crear los gráficos, la IA de gémini que aportaba con los códigos específicos, y la IA de Aistudio, que los desarrollaba. Usamos los datos previos que teníamos y los formatos o estilos de gráficos de las entregas anteriores, solo que ahora se volvieron interactivos e integramos un poco más de detalles. Las ideas fueron nuestras y fuimos modelando y corregiendo la IA hasta que estuvimos satisfechos con el resultado. 
Base de datos asociada: base_datos/delanteros_premier_sentimiento_limpio.csv (18 actuaciones agregadas de delanteros del Big Six) y base_datos/comentarios_premier_final.csv (974 comentarios individuales de Instagram), además de la tabla comparativa normalizada en escala de 1 a 10 sobre rendimiento en cancha y menciones digitales.

Ficha técnica de los datos:

Fuente: Publicaciones oficiales de Instagram de los clubes del Big Six de la Premier League (Manchester City, Manchester United, Liverpool, Chelsea, Arsenal y Tottenham), cruzadas con registros estadísticos de rendimiento y Goles Esperados (xG).

Fecha de extracción: Registros correspondientes a tres jornadas consecutivas de la Premier League disputadas entre el 22 de agosto y el 14 de septiembre de 2026, junto con comentarios extraídos de publicaciones oficiales de liga y copa de dichos clubes.

Variables principales: En la base agregada (18 filas) se utilizan delantero_nombre, club_nombre, fecha_partido, minutos_jugados, goles, xg_partido, eficiencia_xg, total_comentarios, clasificacion_sentimiento (Positivo, Neutro y Negativo) y porcentaje_aprobacion. En la base de comentarios (974 filas) se consideran Equipo, Partido, Comentario_Limpio y la clasificación de respaldo entre promesas y consagrados. En el comparativo de expectativas se evalúa la nota real en cancha frente al índice de menciones en Instagram en escala de 1 a 10.

Limpieza realizada en exel: Filtrado de spam, ruido y mensajes fuera de contexto para construir Comentario_Limpio, unificación de nombres de futbolistas y clubes, cálculo de la eficiencia de gol (goles menos xg_partido), normalización de indicadores a escala de 1 a 10 y agrupación porcentual según sentimiento.
