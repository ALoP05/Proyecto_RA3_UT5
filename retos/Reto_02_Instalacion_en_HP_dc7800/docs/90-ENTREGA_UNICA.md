# ENTREGA ÚNICA · Reto 02

> Este documento reúne toda la información necesaria para exportar la entrega final a PDF.

---

**Alumno/a:** Aarón López Pérez
**Grupo:**  3
**Curso:**  1º ASIR
**Fecha:**  24/04/2026

> En este reto se prepara un USB con Ventoy, se dejan cargadas las 3 ISOs seleccionadas en el Reto 01 y se instala al menos una de ellas en el equipo real HP Compaq dc7800, documentando todo el proceso.

## Orden previsto

1. **Primera opción:** PUPPY LINUX
   - Motivo: Ligero y unico aceptado por el pc al estar en rufus
2. **Segunda opción:** 
   - Motivo: Es puppy linux pero mas moderno 
3. **Tercera opción:**
   - Motivo: Lubuntu la opcion mas ligera y moderna 

## Justificación breve

Esta en este orden debido a los recursos que consume cada iso el que menos Puppy linux u el que mas lubuntu

## Regla de cambio

-Arranque de iso haciendo saber que se soporta e intentar una mas pesada para ver el limite
-La ISO no funciona haciendo que cambiemos la iso 
-No funciona ventoy haciendo que cambiemos a Rufus

# Preparación del USB con Ventoy/Rufus

## 1. Datos básicos del pendrive
- Marca y modelo: Philips
- Capacidad: 64GB
- Sistema desde el que se preparó: Windows 11

## 2. Preparación de Ventoy
- Programa utilizado: Rufus
- Versión de Ventoy: 4,13
- Pasos seguidos para instalar Ventoy en el USB:
  1.Instalar Rufus
  2.Instalar ISO elegida
  3.Reforamatear el pen
  4.Hacer el pen booteable con rufus

## 3. Precauciones tomadas
- ¿Se comprobó que el USB correcto era el seleccionado?
  Si
- ¿Se hizo copia de seguridad de los datos del pendrive antes de formatearlo?
  Si
- ¿Se verificó que Ventoy quedó instalado correctamente?
  Si

## 4. Evidencias
- Captura o foto del proceso de instalación de Ventoy:
  ![VENTOY](../../../assets/img/10-ventoy_preparado/funcionamiento.png "Img")
- Captura o foto del contenido del USB ya preparado:
  ![CONTEN](../../../assets/img/10-ventoy_preparado/ventoy.png "Img")
- Observaciones:rufus permite solo tener una iso booteable a la vez y nada mas ,aunque,tiene mayor compatibilidad con equipos antiguos

## 5. Valoración
La preparacion fue sencilla ya que lo unico a hacer es darle a un boton y seleccionar los parametros que se necesitan si no se ponen de manera automatica

# Relación de ISOs copiadas en el USB

## ISO 01
- Distribución: Puppy Linux 
- Versión: 22.12
- Nombre del archivo ISO: TrixiePup64-Retro-2509-260401.iso
- Papel previsto: Principal
  
## ISO 02
- Distribución: Lubuntu
- Versión: 24.04.4
- Nombre del archivo ISO:lubuntu-24.04.4-desktop-amd64.iso
- Papel previsto: Alternativa 

## ISO 03

- Distribución: Bodhi Linux
- Versión: 7.0.0
- Nombre del archivo ISO: bodhi-7.0.0-64.iso
- Papel previsto: Respaldo

## Evidencias
- Captura del explorador mostrando las 3 ISOs copiadas:
  ![CONTEN](../../../assets/img/10-ventoy_preparado/evidencia.png "Img")
- Captura del menú de Ventoy donde aparezcan las 3 ISOs:

# Intento de instalación 1

## 1. Datos básicos
- ISO utilizada:PUPPY LINUX
- Fecha y hora aproximada:21-04-2026 16:15
- Puesto dentro del plan: principal

## 2. Arranque
- ¿Se seleccionó la ISO desde Ventoy?
  Arraque exitoso con rufus no con ventoy 
- ¿La ISO arrancó correctamente?
  Si
- Evidencia:
  ![Evidencia](../../../assets/img/20-intento_iso_01/arranque.jpg "Img")
## 3. Instalación

- ¿Se llegó al instalador?
  Si 
- Tipo de instalación elegido: Instalación guiada automática
- Esquema de particionado usado:Particionado automático
  
- Pasos principales realizados(TODOS LOS RELEVANTES):
  1.Cambiar la pila del equipo
  2.Cambiar la fecha del equipo
  3.Cambiar de ventoy a Rufus

## 4. Resultado del intento
- ¿La instalación finalizó correctamente?
- ¿El sistema arrancó después?
- Estado final: éxito

## 5. Problemas encontrados
- Problema 1:Date & Time no se cambia 
- Problema 2:No acepta el pc ventoy 

## 6. Soluciones aplicadas
- Solución 1:El date & Time esta mal puesto se procede con el cambio pero no funciona haciendo que se tenga que cambiar de pila ya que dicha pila estaba "corrupta".
- Solución 2:El pc es muy antiguo para como aceptar ventoy haciendo que tengamos que usar rufus


## 7. Decisión tomada
Se continua con esta ya que funciona

## 8. Evidencias
- Captura de arranque:
  ![Evidencia](../../../assets/img/20-intento_iso_01/arranque.jpg "Img")
- Captura del instalador:
  ![Evidencia](../../../assets/img/20-intento_iso_01/instalacion(2).jpg "Img")
- Captura del resultado final o del error:
  
# Intento de instalación 2

## 1. Datos básicos
- ISO utilizada:Lubuntu
- Fecha y hora aproximada:
- Puesto dentro del plan: alternativa 

## 2. Arranque
- ¿Se llegó al instalador?
  Si 
- Tipo de instalación elegido: Instalación guiada automática
- Esquema de particionado usado:Particionado automático

## 3. Instalación
- ¿Se llegó al instalador?
- Tipo de instalación elegido:
- Esquema de particionado usado:
- Pasos principales realizados(TODOS LOS RELEVANTES):
  1.Cambiar la pila del equipo
  2.Cambiar la fecha del equipo

## 4. Resultado del intento
- ¿La instalación finalizó correctamente?
  Si
- ¿El sistema arrancó después?
  Si
- Estado final:  intento descartado

## 5. Problemas encontrados
- Problema 1:Date & Time no se cambia 
- Problema 2:No acepta el pc ventoy 
  
## 6. Soluciones aplicadas
- Solución 1:El date & Time esta mal puesto se procede con el cambio pero no funciona haciendo que se tenga que cambiar de pila ya que dicha pila estaba "corrupta".
- Solución 2:El pc es muy antiguo para como aceptar ventoy haciendo que tengamos que usar rufus

## 7. Decisión tomada
Se cambia ya que es una instalacion decartada

## 8. Evidencias
- Captura de arranque:
- Captura del instalador:
- Captura del resultado final o del error:

# Intento de instalación 3

## 1. Datos básicos
- ISO utilizada:Bodhi Linux
- Fecha y hora aproximada:
- Puesto dentro del plan:respaldo

## 2. Arranque
- ¿Se seleccionó la ISO desde Ventoy?
- ¿La ISO arrancó correctamente?
- Evidencia:

## 3. Instalación
- ¿Se llegó al instalador?
- Tipo de instalación elegido:
- Esquema de particionado usado:
- Pasos principales realizados:
  1.
  2.
  3.
  4.

## 4. Resultado del intento
- ¿La instalación finalizó correctamente?
- ¿El sistema arrancó después?
- Estado final: intento descartado

## 5. Problemas encontrados
- Problema 1:
- Problema 2:
- Problema 3:

## 6. Soluciones aplicadas
- Solución 1:
- Solución 2:
- Solución 3:

## 7. Decisión tomada
Indica si se continúa con esta ISO o se pasa a la siguiente, y explica por qué.

## 8. Evidencias
- Captura de arranque:
- Captura del instalador:
- Captura del resultado final o del error:

# Registro general de la instalación

## 1. Datos de la sesión de trabajo
- Fecha:23-04-226
- Aula o taller:1.1
- Miembros del grupo: Aaron, Javi, Dani y Jesus Soto
- Equipo utilizado: HP Compaq dc7800

## 2. Preparación previa
- ¿El USB con Ventoy estaba listo?
  Si aunque no arrancaba en el pc elegido debido a su antiguedad
- ¿Estaban copiadas las 3 ISOs?
  Rufus solo admite 1 
- ¿Se sabía el orden de intento?
  Si 

## 3. Arranque del equipo
- Tecla o método usado para seleccionar el arranque:
- ¿Entró correctamente en el menú de arranque?
  Si 
- ¿Se detectó el USB?
  Si cuando el usb estaba en rufus
- ¿Ventoy arrancó correctamente?
  No solo rufus

## 4. Resultado global
- ISO finalmente instalada:Puppy linux
- ¿La instalación terminó correctamente?
  Si
- ¿El sistema arranca después de instalar?
  Si
- Observaciones generales:Admite dos SO diferentes,es deci,aguanta linux y windows

## 5. Evidencias clave
- Foto o captura del menú de arranque:
  ![Evidencia](../../../assets/img/20-intento_iso_01/si.jpg "Img")
- Foto o captura del menú de Ventoy:
  ![Evidencia](../../../assets/img/20-intento_iso_01/arranque.jpg "Img")
- Foto o captura del sistema ya instalado:

# Sistema instalado · Evidencia final

## Distribución finalmente instalada
- Nombre: Puppy linux
- Versión: 22.12
- Entorno de escritorio: Linux
- Arquitectura: x64

## Evidencias obligatorias
   ![Arranque](../assets/img/20-intento_iso_01/arranque.jpg "Arranque")
   ![Arranque](../assets/img/20-intento_iso_01/arranque.jpg "Arranque")
   ![Instalación](../assets/img/20-intento_iso_01/instalacion(2).jpg "Instalación")

## Estado del equipo al finalizar
- ¿Arranca sin el USB?
  Si
- ¿Se ve estable el sistema?
  Si
- ¿Hubo que reiniciar varias veces?
  No
- Observaciones:

## Valoración final de la instalación
La iso de Puppy es muy ligera y facil de administrar e instalar 
El PC solo aceptaba Rufus y es la que teníamos en ese USB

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

# Bibliografía

Incluye aquí las fuentes consultadas para preparar Ventoy y para resolver incidencias.

## Fuentes utilizadas
- [Ventoy](https://www.ventoy.net/)
- [Rufus](https://rufus.ie/es/)