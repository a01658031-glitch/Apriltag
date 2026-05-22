# Apriltag

Este proyecto implementa un sistema de navegación autónoma para el dron **DJI Tello**, utilizando **visión por computadora** y **AprilTags** para controlar su movimiento sin intervención humana.

El dron avanza, detecta un AprilTag, ejecuta la acción asignada a ese ID y luego continúa avanzando hasta encontrar el siguiente.

---

#  ¿Quién soy?

Soy **Bruno Mendoza**, estudiante de **Ingeniería Mecatrónica**.  

---

#  ¿Por qué hice este código?

El objetivo es demostrar cómo un dron puede:

- Navegar **autónomamente** usando solo su cámara.
- Interpretar **AprilTags** como señales visuales.
- Ejecutar acciones como giros, avance continuo o aterrizaje.
- Seguir una ruta definida únicamente por etiquetas visuales.

En otras palabras:

> **Hice este sistema para que el dron pueda moverse solo, leyendo “señales” visuales como si fueran instrucciones de tráfico.**

---

#  ¿Cómo funciona? (explicado técnicamente pero fácil de entender)

A continuación se explica el funcionamiento del sistema de forma técnica, pero clara, para que cualquiera lo pueda entender.

---

##  1. El dron enciende la cámara

El Tello transmite video en tiempo real.  
El programa toma cada frame y lo convierte a escala de grises para procesarlo más rápido.

```python
frame = frame_reader.frame
gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

```

## 2. El programa busca AprilTags en la imagen
Se usa la librería robotpy_apriltag para detectar patrones cuadrados llamados AprilTags.

Cada tag tiene un ID numérico.

```python
detections = detector.detect(gray)
```
Si no detecta nada, el dron sigue avanzando.

## 3. Cada AprilTag tiene una acción asignada
Cuando el dron detecta un tag, lee su ID y ejecuta la acción correspondiente.

Esto permite crear rutas visuales sin necesidad de GPS ni sensores adicionales.

## 4. El dron avanza continuamente
El movimiento continuo se logra con:

```python
t.send_rc_control(0, 15, 0, 0)
```
Esto significa:

- 0: no moverse a la izquierda/derecha
- 15: avanzar
- 0: no subir/bajar
- 0 :  no girar

El dron avanza sin parar hasta que ve otro tag.

## 5. Cuando detecta un tag, ejecuta la acción y vuelve a avanzar
Ejemplo:

```python
if id == 3:
    t.rotate_clockwise(360)
    avanzar()

```
El dron gira 360° y luego sigue avanzando.

## 6. Si detecta un ID de fin de vuelo, aterriza
```python
if id in [1, 9]:
    t.land()
```
