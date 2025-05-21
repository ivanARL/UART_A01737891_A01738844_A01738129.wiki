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

* Se establece la comunicación por el puerto /dev/ttyAMA0 (UART).

* baudrate=9600: velocidad de transmisión (debe coincidir con el Arduino).

* parity=PARITY_NONE: sin verificación de paridad.

* stopbits=STOPBITS_ONE: un solo bit de parada.

* bytesize=EIGHTBITS: cada mensaje tiene 8 bits de datos.

* timeout=1: espera hasta 1 segundo por una línea de texto.

***
```python
mensajes = []
```

Se crea una lista vacía para guardar los mensajes recibidos desde el Arduino.

***





