# ENTREGA ÚNICA · Reto 01

> Este documento reúne toda la información necesaria para exportar la entrega final a PDF.

---

## 1. Portada

- Alumno/a: Aarón
- Grupo: 5
- Curso: 1º ASIR
- Fecha: 14/04/2026

## 2. Introducción

En este reto se plantea una situación parecida a la de un taller técnico real: antes de instalar un sistema en un equipo antiguo, conviene preparar varias opciones y comprobarlas.

El equipo objetivo es un **HP Compaq dc7800**, un ordenador veterano que puede presentar limitaciones de hardware. Por ello, en lugar de apostar por una sola distribución, se seleccionan varias **ISOs Linux ligeras** y se validan previamente en una **máquina virtual**.

La idea es parecida a llevar tres llaves para una cerradura vieja: puede que la primera abra a la primera, puede que otra se atasque, y puede que una tercera sea la que finalmente permita trabajar sin problemas. Por eso en este reto se eligen **tres candidatas**, se comparan y se prueban.

Los objetivos concretos son:

- analizar el hardware del equipo real;
- seleccionar tres distribuciones Linux razonables;
- justificar técnicamente cada elección;
- probar las tres en una VM;
- documentar resultados con capturas;
- decidir un orden de instalación para el aula taller.

## 3. Análisis del equipo real

# 1. Identificación del equipo
- **Marca y modelo:** HP Compaq dc7800
- **Número o variante del equipo (si aparece):**  
- **Ubicación o identificación en el aula:** PC05 

# 2. Procesador
- **Modelo de CPU:**  
- **Número de núcleos (si se conoce):** 2 núcleos 
- **Arquitectura observada o probable:** mATX 

# 3. Memoria RAM
- **Cantidad total instalada:** 2GB 
- **Tipo de memoria (si se conoce):** DDR2 

# 4. Almacenamiento
- **Tipo de unidad (HDD/SSD):** HDD
- **Capacidad:** 160GB
- **Observaciones:** 

# 5. Arranque y firmware
- **¿Se ha observado BIOS o UEFI?:** Sí
- **Observaciones del menú de arranque:** No tiene sistema operativo
- **Comentarios sobre el particionado previsto:**

# 6. Puertos y conectividad
- **USB disponibles:** Sí 
- **Red:** Sí
- **Otros datos relevantes:** Una ranura de RAM parecía no funcionar

# 7. Valoración inicial
Al tratarse de un equipo de sobremesa algo viejo y con años de uso a sus espaldas, lo ideal sería usar sistemas operativos con capacidades inferiores a los actuales y más ligeros. En este caso usaremos 2 distros de Linux que nos pueden servir y una de cosecha propia (kolibri OS).

## 4. Selección de las 3 ISOs

### 4.1 Criterios usados
Explica con qué criterios habéis elegido las distribuciones.

### 4.2 Tabla comparativa

| ISO     | Versión | Arquitectura | RAM mínima | Disco mínimo | Tamaño ISO | Ventajas                                                                               | Inconvenientes                                                       | Decisión         |
| --------- | ---------- | -------------: | ------------: | --------------: | ------------: | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------- |
| Lubuntu | 24.04.4  |      64 bits |      1/2 GB |         20 GB |     3.08 GB | Entorno LXQt extremadamente ligero; deja espacio a la RAM para funcionar sin problema. | Puede ir un poco más lento al abrir varias pestañas del navegador. | Opción Principal |
| AntiX   | 23.1     |      32 bits |      256 MB |          5 GB |     1.96 GB | Requiere menos recursos que Lubuntu para tener una experiencia parecida y distinta.    | No debería dar ningún fallo o problema.                            | Alternativa       |
| Kolibri | 0.7.7.0  |      64 bits |     8/12 MB |       94.8 MB |     94.7 MB | "Prueba de PALO". Es tan pequeño que no requiere instalación.                        | Ninguna, si no arranca el problema es del PC.                        | Respaldo          |

## Resumen de la comparación

La más fuerte es sin duda Lubuntu, la más segura AntiX y Kolibri es la de prueba por si las otras dos fallan.

### 4.3 Ficha resumida de ISO 01
- Distribución: Lubuntu
- Versión: 24.04.4
- Motivo de elección: Experiencia de usuario familiar e intuitiva
- Papel dentro del plan: Opción Principal

### 4.4 Ficha resumida de ISO 02
- Distribución: AntiX Linux
- Versión: 23.1
- Motivo de elección: Es una versión más antigua y que consume menos recursos en caso de fallar Lubuntu
- Papel dentro del plan: Alternativa

### 4.5 Ficha resumida de ISO 03
- Distribución: Kolibri
- Versión: 0.7.7.0
- Motivo de elección: Es la prueba de si el equipo puede funcionar incluso con este SO
- Papel dentro del plan: Respaldo

## 5. Configuración de la máquina virtual

# Software utilizado
- **Aplicación:** VirtualBox 
- **Versión:** 7.1.4

# Configuración aplicada
- **CPU:** 2 núcleos 
- **RAM:** 2 GB 
- **Disco virtual:** 20 GB (Depende del SO) 
- **Controlador de almacenamiento:** IDE
- **Red:** NAT
- **Audio / vídeo / otros ajustes relevantes:** Predeterminado

## 6. Resultados de las pruebas

### 6.1 ISO 01
- ¿Arranca? Sí
- ¿Entra al instalador? Sí
- ¿Se instala? Sí
- ¿Arranca después? Sí
- Incidencias: Ninguna
- Capturas: 
- ![Arranque](../assets/img/20-vm_iso_01/Arranque.PNG "Arranque")
- ![Instalador](../assets/img/20-vm_iso_01/Instalador.PNG "Instalador")
- ![Resultado](../assets/img/20-vm_iso_01/Resultado.PNG "Resultado")

### 6.2 ISO 02
- ¿Arranca? Sí
- ¿Entra al instalador? Sí
- ¿Se instala? Sí
- ¿Arranca después? Sí
- Incidencias: Ninguna
- Capturas:
  - ![Arranque](../assets/img/21-vm_iso_02/Arranque.PNG "Arranque")
  - ![Instalador](../assets/img/21-vm_iso_02/Instalador.PNG "Instalador")
  - ![Resultado](../assets/img/21-vm_iso_02/Resultado.PNG "Resultado")

### 6.3 ISO 03
- ¿Arranca? Sí
- ¿Entra al instalador? Sí
- ¿Se instala? Sí
- ¿Arranca después? Sí
- Incidencias: Ninguna
- Capturas:
  - ![Arranque](../assets/img/22-vm_iso_03/Arranque.PNG "Arranque")
  - ![Resultado](../assets/img/22-vm_iso_03/Resultado.PNG "Resultado")

## 7. Conclusión final

- Lubuntu, porque es una experiencia de usuario familiar e intuitiva
- AntiX, porque es una versión más antigua y que consume menos recursos en caso de fallar Lubuntu
- Kolibri, porque es la prueba de si el equipo puede funcionar incluso con este SO

## 8. Bibliografía

-  https://lubuntu.me
-  https://antixlinux.com
-  https://kolibrios.org/es

