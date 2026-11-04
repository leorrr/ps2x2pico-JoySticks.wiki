
Macro | Valor RGB | Aspecto | Cuándo se enciende | Dónde
--- | ----- | --- | --- | ---
azul | 0, 0, 255 | Azul | Se conecta y se registra un dispositivo HID (teclado, ratón o gamepad USB) | tuh_hid_mount_cb (ps2x2pico.c)
verde | 255, 255, 0 | Amarillo | Se conecta un mando XInput (Xbox 360) | tuh_xinput_mount_cb (ps2x2pico.c)
negro | 0, 0, 0 | Apagado | Se desconecta un dispositivo HID o un mando XInput | tuh_hid_umount_cb y tuh_xinput_umount_cb (ps2x2pico.c)
violeta | 218, 5, 248 | Violeta | Llega un report de un teclado USB | kb_usb_receive (ps2kb.c)
coral | 0, 255, 162 | Verde azulado (aguamarina) | Llega un report de un ratón, o del stick usado como ratón | ms_usb_receive (ps2ms.c)
rojo | 255, 0, 0 | Rojo | Se envía a la ESP32 un código de joystick (DB9, gamepad USB o mando XInput) | Esp_code_send (espec_to_ps2.c)

Definidos pero sin usar

naranja (250, 173, 8), azulito (3, 232, 250) y amarillo (246, 250, 3) están en neopixel.h y no se llaman desde ningún sitio.
