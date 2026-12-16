# Resumen del laboratorio: implementación mínima de IoT con MQTT

## Objetivo

Se reconstruyó el sistema IoT del laboratorio HTTP usando MQTT:

- La ESP32-C6 Mini publica una temperatura simulada cada dos segundos.
- El dashboard Python muestra la telemetría.
- Los botones del dashboard encienden y apagan el LED RGB.
- Mosquitto, ejecutado en el PC, enruta todos los mensajes.

## HTTP frente a MQTT

| HTTP, laboratorio anterior | MQTT, este laboratorio |
|---|---|
| Solicitud/respuesta. | Publicación/suscripción. |
| Dashboard y ESP32 se comunican directamente. | Ambos se conectan al broker. |
| ESP32: servidor HTTP en puerto 80. | ESP32: cliente MQTT hacia puerto 1883. |
| Dashboard consulta la temperatura. | ESP32 publica la temperatura automáticamente. |
| Dashboard necesita la IP de la ESP32. | Ambos necesitan la IP del broker y los mismos topics. |

Wi-Fi transporta los datos entre equipos. HTTP o MQTT define cómo se organizan esos datos. Wi-Fi y MQTT no son lo mismo.

## Arquitectura

```text
ESP32-C6 Mini (SCD)
  ├─ Temperatura simulada
  ├─ Publica: iot/sensor
  ├─ Se suscribe: iot/control
  └─ LED RGB WS2812
               │ Wi-Fi + MQTT
               ▼
Mosquitto Broker (Operations Domain, PC)
               │ Wi-Fi + MQTT
               ▼
Dashboard Flask (ASD, PC)
               │ localhost:5000
               ▼
Navegador / usuario (User Domain)
```

- **SCD:** la ESP32 detecta información y actúa sobre el LED.
- **Operations Domain:** Mosquitto recibe y distribuye mensajes.
- **ASD:** el dashboard presenta datos y publica órdenes.
- **User Domain:** el usuario usa el navegador.

## Conceptos MQTT

### Broker

El broker es el intermediario central. Mosquitto recibe mensajes y los entrega a los clientes suscritos. No genera temperaturas ni controla el LED.

### Topics

Un topic es el nombre de un canal MQTT; no es una IP ni una ruta HTTP.

| Topic | Publicador | Suscriptor | Uso |
|---|---|---|---|
| `iot/sensor` | ESP32 | Dashboard | Temperatura simulada. |
| `iot/control` | Dashboard | ESP32 | Órdenes del LED. |

`iot/#` es un comodín para todos los topics que comienzan por `iot/`.

### Calidad de servicio (QoS)

| QoS | Garantía | Decisión usada |
|---|---|---|
| QoS 0 | Como máximo una vez; sin confirmación. | Telemetría en `iot/sensor`. Perder una lectura no importa porque llega otra en dos segundos. |
| QoS 1 | Al menos una vez; el broker espera confirmación. | Órdenes en `iot/control`. No conviene perder una orden. |
| QoS 2 | Exactamente una vez; usa más intercambios. | No se usa en este laboratorio. |

Una orden QoS 1 requiere `PUBACK`. Si la ESP32 no confirma la recepción, Mosquitto puede reenviar el mismo mensaje.

## Mosquitto en el PC

Se instaló el broker y las utilidades de prueba:

```bash
sudo apt install mosquitto mosquitto-clients
```

Se creó `/etc/mosquitto/conf.d/lab.conf` con:

```text
listener 1883
allow_anonymous true
```

Después se aplicó la configuración:

```bash
sudo systemctl restart mosquitto
```

`listener 1883` permite conexiones desde la red local. `allow_anonymous true` permite clientes sin usuario ni contraseña; sirve solo para un laboratorio en red controlada, no para producción.

La comprobación:

```bash
ss -lnt | grep 1883
```

mostró `0.0.0.0:1883`, señal de que Mosquitto acepta conexiones desde la red y no solo desde `localhost`.

## Prueba inicial de publicación y suscripción

```bash
# Terminal 1
mosquitto_sub -h localhost -t "test/hello"

# Terminal 2
mosquitto_pub -h localhost -t "test/hello" -m "Hello from MQTT!"
```

La segunda terminal publica. Mosquitto recibe el mensaje y lo entrega a la primera porque está suscrita al mismo topic. `localhost` significa el mismo PC desde el que se ejecuta el comando.

## Firmware Zephyr

### Tarea 1: subsistemas habilitados

En `prj.conf` se habilitó:

```conf
CONFIG_WIFI=y
CONFIG_MQTT_LIB=y
CONFIG_JSON_LIBRARY=y
CONFIG_LED_STRIP=y
```

- `CONFIG_WIFI`: conexión a la red.
- `CONFIG_MQTT_LIB`: cliente MQTT de Zephyr; reemplaza a `CONFIG_HTTP_SERVER`.
- `CONFIG_JSON_LIBRARY`: interpreta JSON como `{"state": 1}`.
- `CONFIG_LED_STRIP`: controla el LED WS2812.

### Tarea 2: dirección del broker

En `Kconfig` se declararon `LAB_BROKER_ADDR` y `LAB_BROKER_PORT`. La dirección se pasa durante la compilación con la IP actual del PC. No se usa `localhost`: desde la ESP32, `localhost` sería la propia ESP32.

### Tarea 3: LED RGB

```c
struct led_rgb pixel = { .r = 0, .g = on ? 0x40 : 0, .b = 0 };
led_strip_update_rgb(strip, &pixel, 1);
```

Con `on = 1` se usa verde; con `on = 0` los tres componentes RGB quedan apagados.

### Tarea 4: recibir una orden MQTT

Cuando la conexión es aceptada (`MQTT_EVT_CONNACK`), la ESP32 se suscribe a `iot/control`. Cuando llega `MQTT_EVT_PUBLISH`:

1. `mqtt_read_publish_payload_blocking()` lee los bytes reales desde el socket.
2. `json_obj_parse()` extrae `state` del JSON.
3. `led_set(cmd.state)` cambia físicamente el LED.
4. `mqtt_publish_qos1_ack()` envía el PUBACK de QoS 1.

El evento MQTT trae el topic y la longitud, pero no entrega el payload listo para interpretar; por eso primero debe leerse desde el socket.

### Tarea 5: publicar telemetría

La temperatura simulada queda en un arreglo `payload` como JSON:

```json
{"temperature": 24.5}
```

`struct mqtt_publish_param` describe el mensaje:

```c
param.message.topic.topic.utf8 = (uint8_t *)TOPIC_SENSOR;
param.message.topic.topic.size = strlen(TOPIC_SENSOR);
param.message.topic.qos = MQTT_QOS_0_AT_MOST_ONCE;
param.message.payload.data = payload;
param.message.payload.len = len;
param.message_id = sys_rand16_get();

return mqtt_publish(c, &param);
```

El mensaje se publica en `iot/sensor` con QoS 0.

## El ciclo MQTT

El servidor HTTP de Zephyr podía funcionar en segundo plano. En MQTT, el firmware debe mantener su propio ciclo:

```text
1. Conectar al broker.
2. Esperar paquetes con zsock_poll().
3. Procesarlos con mqtt_input().
4. Mantener viva la sesión con mqtt_live().
5. Publicar temperatura cada 2 segundos.
6. Ante una falla, esperar 5 segundos y reconectar.
```

`mqtt_live()` envía el ping MQTT cuando corresponde. Si no se llama, el broker puede cerrar la conexión por inactividad.

## Adaptación a la ESP32-C6 Mini

La guía trae un overlay para DevKitC. Para la ESP32-C6 Mini se creó `boards/weact_esp32c6_mini_hpcore.overlay`.

- Relaciona `led-strip` con `rgb_led`, para que `DT_ALIAS(led_strip)` encuentre el LED real.
- Configura `usb_serial` como consola Zephyr.
- Permite usar el monitor en `/dev/ttyACM0`.

## Por qué se abren varias terminales

| Terminal | Comando o programa | Responsabilidad |
|---|---|---|
| Zephyr | `west build`, `west flash`, `west espressif monitor -p /dev/ttyACM0` | Compilar, escribir firmware y ver los mensajes de la ESP32. |
| Suscriptor | `mosquitto_sub -h IP_DEL_PC -t "iot/#" -v` | Ver cada topic y mensaje que Mosquitto entrega. |
| Dashboard | Activar `.venv-dashboard` y ejecutar `python3 tools/dashboard_mqtt.py` | Ejecutar Flask y el cliente MQTT del dashboard. Debe continuar abierta mientras se usa el navegador. |
| Publicador manual | `mosquitto_pub ...` | Probar una orden MQTT sin utilizar aún el dashboard. |

Se necesitan varias terminales porque monitor, suscriptor y dashboard son procesos que deben seguir ejecutándose simultáneamente. Cada una permite observar una parte diferente del mismo flujo.

## Compilar, flashear y ejecutar

Entorno de Zephyr:

```bash
source ~/zephyrproject/.venv/bin/activate
source ~/zephyrproject/zephyr/zephyr-env.sh
cd ~/4201327-iot_systems_design/firmware/lab0_mqtt
```

Compilación para la ESP32-C6 Mini:

```bash
west build -p always \
  -b weact_esp32c6_mini/esp32c6/hpcore . \
  -- -DCONFIG_LAB_WIFI_SSID='"NOMBRE_DE_RED"' \
     -DCONFIG_LAB_WIFI_PSK='"CONTRASENA"' \
     -DCONFIG_LAB_BROKER_ADDR='"IP_DEL_PC"'
```

La IP del PC se consulta con `ip addr`; puede cambiar por DHCP.

```bash
west flash
west espressif monitor -p /dev/ttyACM0
```

Dashboard:

```bash
cd ~/4201327-iot_systems_design
source .venv-dashboard/bin/activate
python3 tools/dashboard_mqtt.py
```

Luego se abre `http://localhost:5000`. El dashboard no necesita la IP de la ESP32: solo usa Mosquitto y los topics compartidos.

## Verificación final

```text
Detección:
ESP32 publica iot/sensor → Mosquitto → suscriptor y dashboard → gráfica

Actuación:
Botón → dashboard publica iot/control → Mosquitto → ESP32 → LED → PUBACK
```

Se verificó que la gráfica recibe telemetría y que Turn ON / Turn OFF cambian el LED.

## Problemas frecuentes

| Síntoma | Causa probable |
|---|---|
| `mqtt_connect failed (-111)` | Mosquitto no escucha en la red o el puerto 1883 está bloqueado. |
| `mqtt_connect failed (-113)` | IP del broker incorrecta o equipos en subredes distintas. |
| Desconexiones periódicas | `mqtt_live()` no se ejecuta lo suficiente. |
| Misma orden repetida | Falta el PUBACK de QoS 1. |
| Dashboard sin datos | Topic distinto de `iot/sensor` o ESP32 sin publicaciones. |
| LED sin respuesta | Falta `CONFIG_LED_STRIP` o el overlay de la Mini. |

## Resultado

La ESP32 se conecta al Wi-Fi y a Mosquitto, publica telemetría, recibe órdenes, controla el LED y confirma las órdenes QoS 1. El broker desacopla la placa y el dashboard: pueden participar en el sistema sin conocerse directamente.
