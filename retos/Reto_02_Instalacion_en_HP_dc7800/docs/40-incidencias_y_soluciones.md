# Problemas encontrados y soluciones aplicadas

En esta sección se recopilan los fallos o dificultades del proceso.  
No importa que hayan sido pequeños o grandes: lo importante es que queden bien explicados.

## Incidencia 1
- Descripción: La fecha y la hora no se cambia como debe y solo cambiaba el mes con un patrón extraño.
- Cuándo apareció: Nada mas arrancar el PC.
- Posible causa: Que la pila esté en un pésimo estado y esto afecte a la BIOS.
- Solución aplicada: Cambiamos la pila hasta 3 veces por una completamente funcional.
- Resultado: Ya se cambia bien la fecha y hora.

## Incidencia 2
- Descripción: Nuestro PC no acepta Ventoy (aunque hay otros que sí).
- Cuándo apareció: Después de arrancar por el USB.
- Posible causa: Que el modelo de la RAM estñe muy anticuado y no lo capte.
- Solución aplicada: Usar otro USB booteado con Rufus (nuestra otra opción).
- Resultado: Que podemos hacer uso del USB pero Rufus solo acepta 1 ISO, con lo cuál tenemos opciones limitadas en un solo dispositivo. 

## Aprendizaje técnico
1. Prestar atención a la pantalla de arranque en busca de algún fallo, sobre todo en PCs antiguos anteriores a 2010.
2. Los ordenadores más antiguos pueden no aceptar Ventoy debido a la actualidad de este.