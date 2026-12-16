# Resumen del laboratorio: implementación mínima de IoT con HTTP

## Objetivo

Implementar y comprobar un sistema IoT mínimo usando una ESP32-C6, Zephyr,
Wi-Fi, HTTP y un dashboard en Python.

El sistema ofrece dos capacidades principales:

- **Detección (sensing):** entrega una temperatura simulada.
- **Actuación (actuating):** enciende y apaga el LED RGB integrado.

## Arquitectura general

```text
Navegador web
    |
    | HTTP en localhost:5000
    v
Dashboard Flask en el PC
    |
    | Wi-Fi + HTTP
    v
ESP32-C6 (servidor HTTP, puerto 80)
    |                         |
    | GET /api/sensor         | POST /api/control
    v                         v
Temperatura simulada      LED RGB WS2812
```

El dashboard se ejecuta en el PC. La ESP32 se conecta a la misma red y actúa
como servidor HTTP. JSON es el formato usado para transportar los datos.

## Cómo funcionan HTTP y el servidor de la ESP32

**HTTP** es un protocolo basado en solicitudes y respuestas: un **cliente**
solicita algo y un **servidor** responde. En este laboratorio, `curl` y el
dashboard Flask son clientes; la ESP32 es el servidor y escucha en el puerto
80. Wi-Fi transporta los mensajes por la red; HTTP define su estructura.

La placa no envía datos espontáneamente: espera una solicitud. Una solicitud
contiene un método, una ruta y, cuando es necesario, cabeceras y un cuerpo:

```text
POST /api/control
Content-Type: application/json

{"state": 1}
```

- `POST` indica que se envía una orden.
- `/api/control` identifica el recurso de la ESP32.
- `Content-Type` declara que el cuerpo tiene formato JSON.
- `{"state": 1}` es la orden concreta de encender el LED.

El servidor responde con un estado, cabeceras y un cuerpo. Por ejemplo:

```text
HTTP 200 OK
Content-Type: application/json

{"status": "ok"}
```

`200 OK` indica que la solicitud fue atendida correctamente. En Zephyr las
rutas se registran de forma declarativa:

```text
GET  /api/sensor  -> sensor_handler()  -> {"temperature": 25.2}
POST /api/control -> control_handler() -> led_set(state) -> {"status": "ok"}
```

`sensor_handler()` prepara datos para responder. `control_handler()` recibe el
JSON; como este puede llegar en varios fragmentos, usa `payload` para guardarlo
y `cursor` para contar sus bytes. Al llegar el fragmento final, interpreta
`state`, llama a `led_set()` y prepara la respuesta.

## Partes principales

| Parte | Responsabilidad |
|---|---|
| `prj.conf` | Selecciona las funciones de Zephyr que se incluyen en el firmware. |
| `src/main.c` | Contiene la conexión Wi-Fi, los manejadores HTTP y el control del LED. |
| `boards/weact_esp32c6_mini_hpcore.overlay` | Adapta la aplicación a la ESP32-C6 Mini, su LED y su consola USB. |
| `sections-rom.ld` | Permite que el linker reúna los recursos HTTP registrados. |
| `tools/dashboard_http.py` | Ejecuta el dashboard Flask en el PC y se comunica con la placa. |

## Tareas implementadas

### Tarea 1: subsistemas del firmware

En `prj.conf` se habilitaron cuatro componentes:

```conf
CONFIG_WIFI=y
CONFIG_HTTP_SERVER=y
CONFIG_JSON_LIBRARY=y
CONFIG_LED_STRIP=y
```

El valor `y` significa que esa capacidad debe incluirse al compilar:

- `CONFIG_WIFI`: permite conectar la placa a una red Wi-Fi.
- `CONFIG_HTTP_SERVER`: proporciona el servidor HTTP de Zephyr.
- `CONFIG_JSON_LIBRARY`: permite interpretar mensajes JSON.
- `CONFIG_LED_STRIP`: permite controlar el LED direccionable WS2812.

### Tarea 2: actuación física

La función `led_set(int on)` controla el LED RGB:

```c
struct led_rgb pixel = { .r = 0, .g = on ? 0x40 : 0, .b = 0 };
led_strip_update_rgb(strip, &pixel, 1);
```

- `.r`, `.g` y `.b` representan rojo, verde y azul.
- Si `on` vale `1`, el canal verde usa la intensidad hexadecimal `0x40`.
- Si `on` vale `0`, los tres canales quedan en cero y el LED se apaga.
- `led_strip_update_rgb()` transmite el color al LED WS2812.

### Tarea 3: capacidad de detección

La ruta `GET /api/sensor` es atendida por `sensor_handler()`.

La temperatura se simula dentro del firmware en el intervalo de `20.0` a
`29.9` grados. La respuesta tiene formato JSON:

```json
{"temperature": 25.2}
```

Todavía no se utiliza un sensor físico. El objetivo es practicar el recorrido
completo de un dato desde el nodo IoT hasta la aplicación.

### Tarea 4: capacidad de actuación

La ruta `POST /api/control` es atendida por `control_handler()`.

El cliente envía uno de estos mensajes:

```json
{"state": 1}
```

```json
{"state": 0}
```

El manejador acumula los fragmentos en `payload`, utiliza `cursor` para contar
los bytes recibidos, interpreta el JSON y llama a `led_set(cmd.state)`.

La respuesta de confirmación es:

```json
{"status": "ok"}
```

## Flujo de detección

1. El navegador solicita datos al dashboard cada 1,5 segundos.
2. Flask envía `GET /api/sensor` a la ESP32.
3. `sensor_handler()` genera la temperatura simulada.
4. La ESP32 devuelve un objeto JSON.
5. El dashboard agrega el valor a la gráfica **Live Telemetry**.

## Flujo de actuación

1. El usuario pulsa **Turn ON** o **Turn OFF**.
2. El navegador entrega la orden al dashboard.
3. Flask envía `POST /api/control` a la ESP32.
4. `control_handler()` interpreta el campo `state`.
5. `led_set()` realiza el cambio físico en el LED.
6. La ESP32 responde con `{"status": "ok"}`.

## Conceptos importantes

- **Wi-Fi:** medio de comunicación entre el PC y la ESP32.
- **Dirección IP:** identifica la placa dentro de la red. Puede cambiar porque
  normalmente se obtiene mediante DHCP.
- **HTTP:** protocolo basado en solicitudes y respuestas.
- **GET:** solicita información sin ordenar un cambio físico.
- **POST:** envía información para ejecutar una acción.
- **JSON:** formato de texto usado para representar los datos.
- **Puerto 80:** puerto del servidor HTTP de la ESP32.
- **Puerto 5000:** puerto del dashboard Flask en el PC.
- **`localhost`:** representa el propio PC.

## Compilación, escritura y supervisión

- **Compilar:** transforma el código y la configuración en un firmware.
- **Flashear:** escribe ese firmware en la memoria de la ESP32.
- **Monitorizar:** muestra por USB los mensajes producidos por la placa.

Entorno de Zephyr:

```bash
source ~/zephyrproject/.venv/bin/activate
source ~/zephyrproject/zephyr/zephyr-env.sh
cd ~/4201327-iot_systems_design/firmware/lab0_http
```

Compilación para la ESP32-C6 Mini de 4 MB:

```bash
west build -p always \
  -b weact_esp32c6_mini/esp32c6/hpcore . \
  -- -DCONFIG_LAB_WIFI_SSID='"NOMBRE_DE_RED"' \
     -DCONFIG_LAB_WIFI_PSK='"CONTRASENA"'
```

Escritura y monitor serial:

```bash
west flash
west espressif monitor -p /dev/ttyACM0
```

## Verificación directa

Antes de usar el dashboard se comprobaron las rutas con `curl`. Se debe
reemplazar `IP_DE_LA_PLACA` por la dirección mostrada en el monitor:

```bash
curl http://IP_DE_LA_PLACA/api/sensor
```

```bash
curl -X POST http://IP_DE_LA_PLACA/api/control \
  -H 'Content-Type: application/json' \
  -d '{"state": 1}'
```

Estas pruebas separan los problemas del firmware de los problemas del
dashboard. Si `curl` funciona, la placa y sus rutas HTTP están operativas.

## Ejecución del dashboard

```bash
cd ~/4201327-iot_systems_design
source .venv-dashboard/bin/activate
python3 tools/dashboard_http.py
```

Después se abre `http://localhost:5000` en el navegador. La variable
`ESP32_IP` de `tools/dashboard_http.py` debe contener la IP actual de la placa.

El entorno `.venv-dashboard` contiene Flask y `requests`; el entorno
`~/zephyrproject/.venv` contiene las herramientas usadas para Zephyr. Son
entornos diferentes porque cumplen responsabilidades diferentes.

## Problemas resueltos durante el laboratorio

| Problema | Causa y solución |
|---|---|
| `west: unknown command "build"` | Faltaba cargar `zephyr-env.sh` en esa terminal. |
| Imagen configurada para 8 MB | La placa tiene 4 MB; se usó la configuración de la ESP32-C6 Mini. |
| `/dev/ttyUSB0` no existía | La placa usa USB nativo y apareció como `/dev/ttyACM0`. |
| `Wi-Fi association failed (4)` | El SSID configurado no coincidía exactamente con el nombre real. |
| No aparecía una dirección IP | Sin asociación Wi-Fi no podía ejecutarse DHCP. |

## Resultado final

Se verificó el sistema completo:

- La placa se conecta a la red y obtiene una dirección IP.
- `GET /api/sensor` devuelve una temperatura simulada.
- `POST /api/control` enciende y apaga el LED.
- El dashboard muestra la telemetría en vivo.
- Los botones del dashboard controlan físicamente el LED.

Con esto quedaron demostradas la capacidad de detección, la capacidad de
actuación y la comunicación entre el dispositivo IoT y el dominio de
aplicación.
