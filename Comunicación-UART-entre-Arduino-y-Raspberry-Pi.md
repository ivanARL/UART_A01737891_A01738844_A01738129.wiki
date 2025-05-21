## **Descripción:**

En esta práctica se implementó una comunicación serial utilizando el protocolo UART entre un Arduino y una Raspberry Pi. El propósito principal fue comprender el funcionamiento y configuración de la transmisión de datos mediante UART. El Arduino fue programado como dispositivo emisor para enviar una secuencia de siete mensajes a través de su puerto serial, mientras que la Raspberry Pi actuó como receptor, capturando dichos mensajes a través de su puerto UART (/dev/ttyAMA0) y mostrándolos en pantalla.

## **Herramientas utilizadas:**

* Raspberry Pi con puerto UART habilitado (/dev/ttyAMA0)

* Arduino Uno/Nano (cualquier modelo compatible)

* Adaptador USB-TTL (opcional, pero recomendado)

* Cables de conexión (TX-RX cruzados, GND común)

* Python 3 y librería pyserial en la Raspberry Pi


## **Metodología:**

**Para llevar a cabo la práctica de comunicación serial UART entre Arduino y Raspberry Pi, se diseñó un sistema básico de transmisión y recepción de datos, conforme al siguiente procedimiento:**

1. Programación del emisor (Arduino): Se configuró el Arduino para enviar una secuencia de siete mensajes de texto utilizando su puerto serial (UART). Cada mensaje fue enviado con un retardo suficiente para permitir su recepción individual.

2. Configuración del receptor (Raspberry Pi): En la Raspberry Pi, se desarrolló un script en Python que hace uso de la biblioteca serial para abrir el puerto UART /dev/ttyAMA0 y recibir los datos enviados por el Arduino.

3. Lectura y almacenamiento de datos: El script fue diseñado para leer línea por línea cada mensaje recibido a través del puerto serial. Estos mensajes fueron almacenados en una lista hasta completar los siete requeridos.

4. Visualización de los mensajes: Una vez recibidos todos los mensajes, el script los imprimió en la consola uno por uno, dejando un intervalo de tres segundos entre cada impresión para facilitar su observación.

5. Entradas: Mensajes enviados por el Arduino a través del protocolo UART.

6. Salidas: Mensajes recibidos y mostrados en la consola de la Raspberry Pi.

**Condiciones de operación**:

* Velocidad de transmisión: 9600 baudios (baud rate), configurado igual tanto en el Arduino como en la Raspberry Pi.

* Bits de parada: 1.

* Tamaño de palabra: 8 bits.

* Puerto de comunicación: /dev/ttyAMA0 en la Raspberry Pi.

* Nivel de voltaje: Se recomienda el uso de un adaptador de nivel lógico o divisores de voltaje si la conexión entre Arduino (5V) y Raspberry Pi (3.3V) es directa, para evitar daños al puerto UART de la Raspberry.

## Análisis del código:
```python
import serial
import time
```

serial permite establecer comunicación UART (serial) entre la Raspberry Pi y otro dispositivo (como el Arduino), ademas, time se usa para generar pausas temporales entre acciones, como mostrar mensajes.

***

```python
ser = serial.Serial(
    port='/dev/ttyAMA0',
    baudrate=9600,
    parity=serial.PARITY_NONE,
    stopbits=serial.STOPBITS_ONE,
    bytesize=serial.EIGHTBITS,
    timeout=1
)
```

Aquí se configura el canal UART. Se define el puerto /dev/ttyAMA0, usado en la Raspberry Pi para UART. La velocidad se fija en 9600 baudios, con 8 bits de datos, sin paridad, un bit de parada, y un tiempo de espera (timeout) de 1 segundo para la lectura

***
```python
mensajes = []
```

Se crea una lista vacía para guardar los mensajes recibidos desde el Arduino.

***
```python
try:
    while len(mensajes) < 7:
        x = ser.readline().decode('utf-8').strip()
        if x:
            mensajes.append(x)
```

Se crea una lista vacía para guardar los mensajes recibidos desde el Arduino.

***

```python
try:
    while len(mensajes) < 7:
        x = ser.readline().decode('utf-8').strip()
        if x:
            mensajes.append(x)
```

Dentro del bloque try, se inicia un bucle que espera recibir siete mensajes. En cada iteración, se lee una línea del puerto UART con ser.readline(), se decodifica desde bytes a texto (.decode('utf-8')) y se eliminan espacios y saltos de línea innecesarios (.strip()). Si la línea no está vacía, se guarda en la lista mensajes.

***

```python
for m in mensajes:
        print(m)
        time.sleep(3)
```

Después de recibir los siete mensajes, se recorren con un ciclo for. Cada mensaje se imprime por consola con print(m), y se espera 3 segundos antes de mostrar el siguiente, usando time.sleep(3) para que cada mensaje sea claramente visible.

***

```python
finally:
    ser.close()
```

El bloque finally se ejecuta al final, sin importar si hubo errores o interrupciones. Se utiliza para cerrar el puerto serial con ser.close(), lo cual es una buena práctica para liberar recursos y evitar conflictos futuros en la comunicación UART.

## Resultados:
**Resultado esperado:**

Se esperaba que la Raspberry Pi, actuando como receptor UART, recibiera de forma secuencial siete mensajes enviados por el Arduino y cada mensaje debía mostrarse en la pantalla con un intervalo de 3 segundos entre uno y otro, garantizando una lectura clara y ordenada.

**Resultado obtenido:**

El sistema funcionó de acuerdo con lo esperado. La Raspberry Pi recibió correctamente los siete mensajes enviados por el Arduino a través del puerto UART. Todos los mensajes fueron almacenados en una lista y posteriormente impresos en la consola, cada uno con una pausa de tres segundos. La comunicación se mantuvo estable durante toda la transmisión, sin pérdidas ni errores de sincronización.

**Errores detectados y calibración:**

Durante la implementación, se verificó cuidadosamente la coincidencia de los parámetros de comunicación UART entre el Arduino y la Raspberry Pi, asegurando que los bits de datos, paridad y bits de parada fueran idénticos, para evitar la recepción de caracteres corruptos o basura, se utilizó la función .decode('utf-8').strip() en la Raspberry Pi, lo que permitió limpiar correctamente los datos recibidos. No se detectaron pérdidas de información durante la transmisión, lo que indica que la comunicación fue confiable y estable.

[link de video demostrativo:](https://youtube.com/shorts/yRi11xw1sNA?feature=share)

## Conclusión:
El protocolo UART demostró ser una solución eficaz y sencilla para la transmisión de datos entre microcontroladores y sistemas embebidos, como Arduino y Raspberry Pi, para garantizar un funcionamiento correcto, es fundamental asegurar la compatibilidad de los niveles de voltaje entre los dispositivos o utilizar los adaptadores adecuados cuando sea necesario.

**Imagen del circuito completo:**

![image](https://github.com/user-attachments/assets/24ddb05e-6b8a-493a-ac0b-d7c5bcb18eeb)





