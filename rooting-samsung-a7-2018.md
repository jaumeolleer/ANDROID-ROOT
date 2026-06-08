# 🔓 Rooting Samsung Galaxy A7 2018 (SM-A750F) — Android 10

**Proyecto personal de investigación de seguridad y personalización avanzada de dispositivos Android**

---

> **Aviso legal:** Este proceso anula la garantía del dispositivo y puede dejarlo inutilizable si se ejecuta incorrectamente. Este documento tiene fines exclusivamente educativos y de documentación técnica. Aplica únicamente en dispositivos de tu propiedad.

---

## 📋 Índice

1. [Resumen del proyecto](#resumen-del-proyecto)
2. [Especificaciones del dispositivo](#especificaciones-del-dispositivo)
3. [Conceptos técnicos previos](#conceptos-técnicos-previos)
4. [Herramientas y requisitos](#herramientas-y-requisitos)
5. [Fase 1 — Preparación del sistema](#fase-1--preparación-del-sistema)
6. [Fase 2 — Desbloqueo del Bootloader](#fase-2--desbloqueo-del-bootloader)
7. [Fase 3 — Obtención del firmware y extracción de boot.img](#fase-3--obtención-del-firmware-y-extracción-de-bootimg)
8. [Fase 4 — Parcheo del boot.img con Magisk](#fase-4--parcheo-del-bootimg-con-magisk)
9. [Fase 5 — Flash del boot parcheado via Odin](#fase-5--flash-del-boot-parcheado-via-odin)
10. [Fase 6 — Verificación del entorno root](#fase-6--verificación-del-entorno-root)
11. [Análisis post-root y casos de uso](#análisis-post-root-y-casos-de-uso)
12. [Troubleshooting y errores comunes](#troubleshooting-y-errores-comunes)
13. [Conclusiones técnicas](#conclusiones-técnicas)

---

## Resumen del proyecto

Este proyecto documenta el proceso completo de obtención de privilegios root en un **Samsung Galaxy A7 2018 (SM-A750F)** ejecutando **Android 10** con la capa de personalización **One UI 2.x**, a través de una cadena de herramientas que involucra:

- Desbloqueo del bootloader mediante el flag OEM Unlock
- Descarga del firmware oficial exacto desde **SamFW.com** para extraer la imagen de boot
- Parcheo manual del `boot.img` con Magisk directamente desde Android
- Flash de la imagen parcheada via Odin, sin necesidad de custom recovery

El método empleado evita el uso de TWRP, que presentó incompatibilidades con el build específico del dispositivo. En su lugar, se utilizó el flujo de **parcheo directo de boot.img** que el propio Magisk ofrece como alternativa oficial, descargando el firmware exacto que coincide con el número de compilación del dispositivo desde SamFW.com.

El objetivo principal fue entender a nivel técnico los mecanismos de protección que implementa Samsung (Knox, dm-verity, bootloader signing) y cómo el ecosistema open-source los aborda sin modificar la partición `/system`.

**Resultado:** Root funcional con Magisk en un dispositivo de uso cotidiano recuperado del cajón, sin coste económico y sin recovery custom.

---

## Especificaciones del dispositivo

| Parámetro | Valor |
|---|---|
| Modelo | Samsung Galaxy A7 2018 |
| Referencia | SM-A750F / SM-A750FN |
| SoC | Exynos 7885 (Octa-core 2.2 GHz + 1.6 GHz) |
| RAM / Almacenamiento | 4 GB / 64 GB |
| Sistema operativo | Android 10 — One UI 2.5 |
| Kernel base | Linux 4.4.x |
| Build número objetivo | A750FXXU8BTK1 (o similar serie BTx) |
| Recovery de stock | Samsung Recovery (sin ADB sideload) |
| Knox versión | Knox 3.x |

---

## Conceptos técnicos previos

Antes de ejecutar cualquier paso, es fundamental comprender la arquitectura de arranque del dispositivo:

### Bootloader y cadena de confianza

El bootloader de Samsung implementa **Secure Boot** basado en firma criptográfica de cada partición. Cada componente del arranque verifica la firma del siguiente antes de cederle el control: `BL1 → BL2 → Bootloader → Kernel → System`. Romper esta cadena requiere desbloquear el bootloader, lo que activa un **flag permanente en los fusibles de hardware** que incrementa el contador Knox (`0x0 → 0x1`). Este cambio es **irreversible**.

### Knox y dm-verity

**Samsung Knox** es la plataforma de seguridad integrada a nivel hardware. Al desbloquear el bootloader, el bit Knox queda "quemado" y ciertos servicios corporativos (Samsung Pay, Knox Workspace) dejan de funcionar permanentemente. Por su parte, **dm-verity** (Device Mapper Verity) es un mecanismo del kernel Linux que verifica la integridad criptográfica de la partición `/system` en cada lectura de bloque. Magisk opera de forma **systemless** precisamente para evitar modificar `/system` y, con ello, no disparar dm-verity.

### Particiones relevantes

```
/boot        → Kernel + ramdisk (esta partición se extraerá, parcheará y reflasheará)
/recovery    → Entorno de recuperación stock (no se modifica en este método)
/system      → Android OS (NO se modifica con este método)
/data        → Datos de usuario (se borra al desbloquear el bootloader)
/vendor      → HALs y drivers específicos del fabricante
```

### Magisk — Root Systemless

Magisk modifica el **ramdisk del boot** para inyectar su proceso `magiskd` antes de que arranque el framework Android. Esto le permite elevar privilegios sin tocar `/system`, usando un sistema de montaje tipo **overlay** (Magic Mount) para presentar a las apps los módulos instalados.

---

## Herramientas y requisitos

### Software necesario

| Herramienta | Versión recomendada | Función |
|---|---|---|
| **Odin3** | v3.14.4 | Flash de particiones Samsung via USB |
| **Magisk APK** | v26.x o superior | Parcheo de boot.img y framework de root |
| **Samsung USB Drivers** | Última versión | Comunicación ADB/Download Mode |
| **ADB + Fastboot** | Platform Tools r35+ | Shell y comandos de gestión |
| **7-Zip** | Cualquier versión reciente | Extracción del firmware `.zip` descargado |

### Fuente del firmware

- **SamFW.com** — repositorio de firmware oficial Samsung, descarga directa por número de modelo y región. Es imprescindible que el firmware descargado coincida exactamente con el **número de compilación (build number)** que muestra el dispositivo en `Ajustes → Información del teléfono`.

> El número de compilación determina la versión exacta del `boot.img`. Usar un firmware de una versión diferente generará un boot parcheado incompatible, causando bootloop.

### Archivos que se generarán durante el proceso

- `boot.img` — extraído del paquete de firmware descargado de SamFW
- `magisk_patched_XXXXX.img` — imagen de boot parcheada por Magisk, lista para flashear
- `magisk_patched.tar` — la misma imagen empaquetada como `.tar` para Odin

### Requisitos de hardware

- Cable USB-A a USB-C de datos (no exclusivamente de carga)
- PC con Windows 10/11 (Odin no tiene soporte nativo en Linux/macOS)
- Batería del dispositivo por encima del **70%**

---

## Fase 1 — Preparación del sistema

### 1.1 Habilitar las opciones de desarrollador

Navegar a `Ajustes → Información del teléfono → Información del software` y pulsar **7 veces sobre "Número de compilación"** hasta recibir el mensaje de confirmación. Esto desbloquea el menú `Ajustes → Opciones de desarrollador`.

📸 *[INSERTAR CAPTURA: Pantalla "Información del software" con el número de compilación visible y el mensaje "Ya eres desarrollador"]*

### 1.2 Activar la depuración USB y OEM Unlock

En `Opciones de desarrollador`, activar:
- **Depuración USB** (`adb`)
- **Desbloqueo OEM** (puede estar en gris si la SIM no ha activado el dispositivo; se requiere tener cuenta Samsung y el dispositivo activado al menos una vez con datos)

📸 *[INSERTAR CAPTURA: Menú Opciones de Desarrollador con los dos toggles activados]*

### 1.3 Verificar la conexión ADB

Con el dispositivo conectado al PC y la depuración USB activa:

```bash
adb devices
```

Salida esperada:
```
List of devices attached
R58M4XXXXX     device
```

Si aparece `unauthorized`, aceptar la huella RSA en la pantalla del dispositivo.

---

## Fase 2 — Desbloqueo del Bootloader

> ⚠️ **PUNTO DE NO RETORNO:** Este paso borrará todos los datos del dispositivo y activará de forma permanente el bit Knox. No hay vuelta atrás.

### 2.1 Entrar en Download Mode

Con el dispositivo **apagado**, mantener pulsados simultáneamente:

```
Botón Bajar Volumen + Botón Subir Volumen + USB conectado al PC
```

Aparecerá la pantalla de **Warning** de Samsung. Pulsar **Subir Volumen** para confirmar y entrar en Download Mode.

📸 *[INSERTAR CAPTURA: Pantalla azul/verde de Download Mode con el texto "Downloading... Do not turn off target!!"]*

### 2.2 Ejecutar Odin y preparar el flash del BL desbloqueado

En algunos modelos A750F es necesario flashear un bootloader específico que tenga el flag OEM unlock habilitado desde firmware. En la mayoría de unidades, si el toggle OEM Unlock estaba activo en el paso 1.2, el desbloqueo se puede confirmar directamente.

Abrir **Odin3** como administrador. En el panel de ID:COM debe aparecer el puerto detectado en amarillo/azul:

```
[COM3] Added!!
```

📸 *[INSERTAR CAPTURA: Interfaz de Odin3 con el dispositivo detectado, campo ID:COM iluminado en azul/amarillo]*

### 2.3 Confirmar el desbloqueo via ADB (método alternativo)

Si el dispositivo vuelve al sistema operativo después del Download Mode sin haber flasheado nada, verificar mediante:

```bash
adb shell getprop ro.boot.flash.locked
```

Valor `0` = bootloader desbloqueado. Valor `1` = bloqueado.

---

## Fase 3 — Obtención del firmware y extracción de boot.img

### 3.1 Identificar el número de compilación exacto del dispositivo

Antes de descargar nada, anotar el número de compilación exacto del dispositivo en:

```
Ajustes → Información del teléfono → Información del software → Número de compilación
```

Ejemplo: `A750FXXU8BTK1`

Este código identifica: modelo (`A750F`) + región (`XXU` = Europa desbloqueado) + versión (`8BTK1`). El firmware a descargar debe coincidir **exactamente** con este código.

📸 *[INSERTAR CAPTURA: Pantalla "Información del software" mostrando el número de compilación completo]*

### 3.2 Descargar el firmware desde SamFW.com

Acceder a [samfw.com](https://samfw.com) y buscar el modelo `SM-A750F`. Seleccionar la región correspondiente al dispositivo y localizar el firmware cuyo **PDA/Build** coincida con el número anotado en el paso anterior.

SamFW proporciona firmware oficial Samsung sin modificar, obtenido directamente de los servidores FOTA de Samsung. La descarga es un archivo `.zip` de varios GB.

📸 *[INSERTAR CAPTURA: Página de SamFW mostrando el listado de firmwares del SM-A750F con el build coincidente seleccionado]*

### 3.3 Extraer boot.img del paquete de firmware

El archivo descargado de SamFW tiene estructura:

```
A750FXXU8BTK1_A750FOXM8BTK1_ITV.zip
└── AP_A750FXXU8BTK1_...tar.md5    ← partición AP (Application Processor)
    ├── boot.img                    ← ESTE es el archivo necesario
    ├── system.img.lz4
    ├── vendor.img.lz4
    └── ...
```

Pasos de extracción con 7-Zip:

1. Descomprimir el `.zip` principal → aparecen varios archivos `.tar.md5`
2. Abrir con 7-Zip el archivo que comienza por `AP_` (no renombrar ni modificar la extensión; 7-Zip lee `.tar.md5` correctamente)
3. Extraer únicamente `boot.img` a una carpeta accesible

📸 *[INSERTAR CAPTURA: 7-Zip mostrando el contenido del archivo AP_ con boot.img visible en la lista]*

### 3.4 Copiar boot.img al almacenamiento interno del dispositivo

Con el dispositivo arrancado en Android y la depuración USB activa:

```bash
adb push boot.img /sdcard/boot.img
```

📸 *[INSERTAR CAPTURA: Terminal mostrando el comando adb push de boot.img con confirmación de transferencia]*

---

## Fase 4 — Parcheo del boot.img con Magisk

### 4.1 Instalar Magisk APK en el dispositivo

Transferir el APK de Magisk al dispositivo e instalarlo directamente:

```bash
adb install Magisk-v26.1.apk
```

Si la instalación desde fuentes desconocidas está bloqueada, habilitarla en `Ajustes → Biometría y seguridad → Instalar apps desconocidas`.

### 4.2 Parchear boot.img desde Magisk

Abrir la app **Magisk** en el dispositivo. En la pantalla principal, junto a la sección "Magisk", pulsar **Instalar → Seleccionar e Parchear un Archivo** y navegar hasta `/sdcard/boot.img`.

Magisk ejecutará el proceso de parcheo que realiza internamente las siguientes operaciones:

```
[*] Unpacking boot image
[*] Checking ramdisk status
[*] Patching ramdisk
[*] Repacking boot image
[*] Output file is written to /sdcard/Download/magisk_patched_XXXXX.img
```

Lo que Magisk hace en este paso es inyectar `magiskinit` en el ramdisk del boot. Durante el arranque del sistema, `magiskinit` toma el control antes que el `init` nativo de Android, arranca el daemon `magiskd` con privilegios de root y luego cede el control al arranque normal. Todo esto ocurre en el ramdisk, sin modificar `/system`.

📸 *[INSERTAR CAPTURA: App de Magisk mostrando la opción "Seleccionar e Parchear un Archivo" y la pantalla de progreso del parcheo con el log de salida]*

### 4.3 Recuperar el boot parcheado en el PC

```bash
adb pull /sdcard/Download/magisk_patched_XXXXX.img
```

Renombrar el archivo como `magisk_patched.img` y empaquetarlo en `.tar` para que Odin lo acepte:

```bash
# En Windows con tar (disponible desde Win10 build 17063):
tar -cf magisk_patched.tar magisk_patched.img
```

O simplemente renombrar el `.img` a `.img.tar` — Odin acepta ambos formatos.

📸 *[INSERTAR CAPTURA: Terminal mostrando el adb pull del archivo magisk_patched con la ruta de destino visible]*

---

## Fase 5 — Flash del boot parcheado via Odin

### 5.1 Entrar en Download Mode

Con el dispositivo **apagado**, mantener pulsados simultáneamente:

```
Botón Bajar Volumen + Botón Subir Volumen + USB conectado al PC
```

Aparecerá la pantalla de Warning. Pulsar **Subir Volumen** para confirmar y entrar en Download Mode.

📸 *[INSERTAR CAPTURA: Pantalla de Download Mode con el texto "Downloading... Do not turn off target!!"]*

### 5.2 Configurar Odin para el flash del boot parcheado

Abrir **Odin3** como administrador. Verificar que el dispositivo aparece detectado en el panel ID:COM:

```
[COM3] Added!!
```

En Odin, cargar **únicamente** el archivo en el slot **AP**:

1. Clic en **AP** → seleccionar `magisk_patched.img.tar`
2. En la pestaña **Options**, dejar **Auto Reboot** activo (en este caso no hay riesgo, ya que el recovery stock no sobreescribirá nada)
3. Verificar que los demás slots (BL, CP, CSC) están **vacíos**

> Es crítico no cargar nada en los demás slots. Flashear BL, CP o CSC innecesariamente puede brickear el dispositivo o resetear el IMEI.

📸 *[INSERTAR CAPTURA: Odin con solo el slot AP cargado con magisk_patched y los demás slots vacíos]*

### 5.3 Iniciar el flash

Pulsar **Start**. El log de Odin mostrará:

```
<OSM> All threads completed. (succeed 1 / failed 0)
PASS
```

El dispositivo se reiniciará automáticamente.

📸 *[INSERTAR CAPTURA: Log de Odin mostrando "PASS" en fondo verde con el mensaje de éxito]*

### 5.4 Primer arranque post-root

El primer arranque tras el flash del boot parcheado tardará entre 2 y 4 minutos. Magisk inicializa su entorno, monta los overlays y configura el daemon. Es normal que el logo de Samsung permanezca más tiempo del habitual.

📸 *[INSERTAR CAPTURA: Pantalla de arranque con el logo Samsung mostrando el tiempo extendido de inicialización]*

---

## Fase 6 — Verificación del entorno root

### 6.1 Instalar Magisk Manager

En el primer arranque, aparecerá una notificación para instalar la app de Magisk. Seguir el asistente de instalación que descargará el APK completo de gestión.

📸 *[INSERTAR CAPTURA: Notificación de Magisk para completar la instalación + pantalla principal de Magisk Manager con el estado "Installed"]*

### 6.2 Verificar el acceso root via ADB

```bash
adb shell
su
whoami
```

Salida esperada:
```
root
```

### 6.3 Verificar mediante Magisk Manager

La pantalla principal de Magisk debería mostrar:

- **Magisk:** Installed (vXX.X)
- **Ramdisk:** Yes
- **MagiskHide / Zygisk:** Enabled

📸 *[INSERTAR CAPTURA: Pantalla principal de Magisk Manager mostrando todos los campos en verde con "Installed"]*

### 6.4 Verificar el estado de Knox

```bash
adb shell getprop ro.boot.warranty_bit
```

Valor `1` confirma que el bit Knox está activado (esperado y permanente tras el proceso).

---

## Análisis post-root y casos de uso

Con el entorno root funcional, las posibilidades de personalización e investigación se amplían considerablemente:

### Módulos Magisk destacados

| Módulo | Descripción técnica |
|---|---|
| **LSPosed** | Framework Xposed reimplementado sobre Zygisk; permite hooking de clases Java en runtime |
| **MagiskHide / DenyList** | Oculta el estado root de apps específicas mediante manipulación del entorno de proceso |
| **Busybox for Android NDK** | Suite de utilidades Unix completas en el entorno shell del dispositivo |
| **ViPER4Android** | DSP de audio a nivel kernel para procesado de señal en tiempo real |

### Inspección del sistema

Con root se puede auditar el sistema de una forma que no es posible en un dispositivo stock:

```bash
# Ver todos los procesos del sistema con sus permisos reales
adb shell su -c "ps -A"

# Inspeccionar la tabla de montajes
adb shell su -c "cat /proc/mounts"

# Leer propiedades de hardware protegidas
adb shell su -c "getprop | grep -i baseband"

# Explorar la partición vendor
adb shell su -c "ls -la /vendor/lib/hw/"
```

---

## Troubleshooting y errores comunes

| Error | Causa probable | Solución |
|---|---|---|
| Odin: `FAIL (auth)` | Bootloader bloqueado | Verificar que OEM Unlock esté activo antes del flash |
| Bootloop tras flash del boot parcheado | Build de firmware descargado no coincide con el del dispositivo | Verificar el número de compilación exacto y descargar el firmware correcto desde SamFW |
| `adb devices` devuelve `unauthorized` | Debugging RSA no aceptado | Revocar autorizaciones USB en Opciones de Desarrollador y reconectar |
| Magisk no detecta boot.img al seleccionarlo | Archivo corrupto o path incorrecto | Reextaer el boot.img del AP_.tar.md5 con 7-Zip y copiar de nuevo via adb push |
| Magisk muestra "No ramdisk" tras el arranque | El boot.img flasheado no fue el parcheado | Verificar que se cargó `magisk_patched.img.tar` en Odin, no el original |
| Knox counter no aumenta | La unidad puede tener BL ya desbloqueado de fábrica | No es un error, es un escenario favorable |
| Odin: `FAIL` al cargar el .tar | El archivo no está correctamente empaquetado | Usar `tar -cf` en lugar de renombrar manualmente, o comprimir con 7-Zip en formato tar |
| SamFW no ofrece el build exacto | Build muy antiguo o eliminado del servidor | Buscar en [samfrew.com](https://www.samfrew.com) o [samdb.org](https://samdb.org) como fuentes alternativas |

---

## Conclusiones técnicas

Este proyecto permitió explorar de forma práctica varios conceptos de seguridad en sistemas embebidos Android:

1. **La cadena de confianza de Samsung** es robusta a nivel de software pero depende de un flag hardware (OEM Unlock) que el propio fabricante expone para facilitar el desarrollo. La seguridad real de Knox aplica a nivel de servicios empresariales, no al acceso físico al dispositivo.

2. **Magisk demuestra** que es posible obtener acceso root sin comprometer la integridad del sistema de ficheros principal, lo que lo hace más difícil de detectar por apps de attestation como SafetyNet (hoy Google Play Integrity API). El método de parcheo directo de `boot.img` es además más limpio que el enfoque via recovery custom, ya que no requiere instalar software intermedio en el dispositivo.

3. **La dependencia del número de compilación exacto** es un aspecto crítico que suele pasarse por alto en guías genéricas. El `boot.img` que se parchea debe provenir del mismo firmware que corre el dispositivo: un ramdisk de otra versión generará un kernel incompatible con los módulos cargados y producirá bootloop. SamFW.com resuelve este problema al indexar todos los firmwares históricos por build number.

4. **TWRP presentó incompatibilidades** con el build específico de este dispositivo, lo que llevó a adoptar el método de parcheo manual. Esta es una situación habitual en dispositivos Samsung con builds recientes de One UI, donde el recovery custom puede no estar actualizado para la versión exacta del kernel en uso.

5. **Para dispositivos legacy** fuera de soporte oficial, el root es una vía válida para extender la vida útil del hardware instalando ROMs custom con parches de seguridad actualizados.

---

## Referencias y recursos

- [Magisk GitHub — topjohnwu](https://github.com/topjohnwu/Magisk)
- [SamFW.com — Firmware Samsung oficial](https://samfw.com)
- [XDA Developers — SM-A750F Forum](https://forum.xda-developers.com/c/samsung-galaxy-a7-2018.8256/)
- [Android Source — Verified Boot](https://source.android.com/security/verifiedboot)
- [Samsung Knox Architecture Documentation](https://docs.samsungknox.com/admin/fundamentals/knox-platform/)

---

*Proyecto desarrollado sobre hardware personal en desuso. Documentado con fines educativos y de exploración técnica.*

*SM-A750F · Android 10 · One UI 2.5 · Magisk v26 · SamFW firmware · Sin custom recovery*
