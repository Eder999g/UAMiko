# UAMiko — Aplicación de Automatización y Configuración de Red Multifabricante

![Versión](https://img.shields.io/badge/versi%C3%B3n-v1.2.0-1ABC9C)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11%20x64-0078D6)
![Python](https://img.shields.io/badge/Python-3.10-3776AB)
![Proyecto](https://img.shields.io/badge/UAM--Azcapotzalco-Ingenier%C3%ADa%20en%20Computaci%C3%B3n-2E7D32)

Aplicación de escritorio para Windows diseñada para el aprovisionamiento concurrente, respaldo filtrado y restauración segura de equipos **Cisco IOS**, **Juniper JunOS**, **MikroTik CHR**, **VyOS** y **FortiGate** mediante SSH.

Nacida como proyecto tecnológico en la Licenciatura en Ingeniería en Computación de la **UAM-Azcapotzalco** (`v1.0.0`) y ampliada posteriormente a cinco fabricantes en **`v1.2.0`**, **UAMiko** encapsula el cálculo VLSM, las plantillas Jinja2 y la ejecución en paralelo (Nornir + Netmiko) dentro de una interfaz gráfica en PyQt6.

---

## Plataformas soportadas

| Fabricante / Sistema | Imagen probada en laboratorio | Puerto por defecto | Guardado / persistencia |
| :--- | :--- | :--- | :--- |
| **Cisco IOS** | `c7200` (`12.4-24.T5`) | `GigabitEthernet0/0` | Manual (`Write`) |
| **Juniper JunOS** | `vSRX` (`12.1X44-D10.4`) | `ge-0/0/0` | Confirmación explícita (`commit`) |
| **MikroTik CHR** | RouterOS `v6.39` | `ether2` | Automático |
| **VyOS** | `1.5-rolling` | `eth1` | `commit` y `save` opcional en disco |
| **FortiGate** | FortiOS `v6.2.3` | `port2` | Automático |

> Las plantillas, expresiones regulares y perfiles SSH fueron calibrados sobre las imágenes de laboratorio indicadas arriba. Entregas más recientes (Cisco IOS XE, JunOS modernos o RouterOS v7) pueden requerir ajustes de compatibilidad o negociación criptográfica.

---

## Características principales

* **Aprovisionamiento concurrente:** Configuración simultánea de múltiples equipos con hilos en segundo plano (`QThread`), barras de progreso individuales y consola integrada en tiempo real sin congelar la interfaz.
* **Motor matemático VLSM:** Segmentación automática de subredes con prevención dinámica de colisiones IP y traslapes en el modo por pestañas, además de asignación manual en formato CIDR.
* **Interfaces dinámicas:** Alta y baja flexible de interfaces físicas o lógicas por equipo (`+ Añadir interfaz` / `− Quitar`) con autocompletado secuencial de nombres de puerto.
* **Enrutamiento y redistribución:** Despliegue de direccionamiento IPv4, `Loopback0`, ruteo estático, OSPF (Área 0) con `Router-ID` manual opcional, EIGRP (exclusivo Cisco IOS) y redistribución entre protocolos.
* **Respaldo filtrado y restauración selectiva:** Extracción de configuraciones limpias excluyendo la interfaz de gestión SSH y entradas DHCP (además de registros dinámicos en MikroTik CHR), junto con restauración asíncrona para los cinco fabricantes.
* **Orquestación masiva desde Excel (Modo Golden, experimental):** Importación y exportación de inventarios `.xlsx` con perfiles maestros por fabricante y lectura dinámica de columnas adicionales (`IP_Int4`, `IP_Int5`, etc.).

---

## Novedades y mejoras en `v1.2.0`

Principales cambios respecto a **`v1.0.0`**:

* **Expansión a cinco fabricantes:** Se incorporó soporte completo para **MikroTik CHR**, **VyOS** y **FortiGate** junto con sus plantillas Jinja2, payloads JSON en `configuraciones/` y soporte en validación SSH y restauración.
* **Idempotencia y ajustes por plataforma:** Filtrado previo en vivo en **MikroTik CHR** y **FortiGate** (sumado a la detección nativa de cambios en `commit` de **VyOS**), cambio diferido de `hostname` en MikroTik y FortiGate para evitar pérdidas de prompt, limpieza de eco y sufijo `+ct200w` en RouterOS v6 y ajuste automático de ancho/largo de terminal en JunOS.
* **Campos específicos y `Router-ID`:** Se agregó `allowaccess` por interfaz e `Interfaz Salida` (con deducción automática desde el próximo salto) para **FortiGate**, además de `Router-ID` OSPF manual opcional en las cinco plataformas.
* **Interfaces dinámicas:** Se eliminó el límite fijo de tres interfaces por equipo, incorporando los botones **`+ Añadir interfaz`** y **`− Quitar`**.
* **Validación preventiva reforzada:** Rechazo explícito de direcciones de red y broadcast en modo estándar y al lanzar el despliegue en Modo Golden, así como validación sintáctica de red destino y próximo salto en ruteo estático.
* **Limpieza total ampliada:** Al desmarcar *Conservar configuraciones existentes*, **MikroTik CHR**, **VyOS** y **FortiGate** depuran también rutas estáticas previas protegiendo la ruta por defecto (`0.0.0.0/0`).
* **Restauración diferencial segura:** Restauración inteligente por diferencias en **MikroTik CHR** y **FortiGate** protegiendo la puerta SSH/DHCP y sin afectar políticas ni configuraciones de sistema ajenas a UAMiko.
* **Mejoras en Modo Golden:** Soporte de columnas de interfaz dinámicas en Excel (`IP_Int4`, `IP_Int5`, ...) y excepción de contraseña vacía por defecto para **MikroTik CHR**.

---

## Nota sobre el Modo Golden (fase experimental)

En **`v1.2.0`**, el **Modo Golden** se encuentra en una **fase muy experimental**. Aunque ya permite desplegar inventarios homogéneos y topologías con sobrescritura por fila desde Excel, todavía requiere depuración y controles adicionales antes de considerarse listo para escenarios críticos:

* Al abrir la vista por primera vez es normal percibir una breve pausa mientras PyQt6 construye y renderiza las cinco pestañas maestras.
* Las columnas opcionales del Excel solo se aplican si la casilla correspondiente está habilitada en la pestaña maestra de su fabricante.
* Toda interfaz habilitada requiere una IPv4 válida (definida en Excel o heredada del perfil maestro).
* En clonación pura (celdas vacías en Excel), las interfaces de datos configuradas no deben interconectarse en el mismo dominio de difusión para evitar conflictos de IP duplicada.

---

## Descarga y ejecución (Windows x64)

### Versión recomendada: `UAMiko v1.2.0` *(Latest)*
1. Dirígete a la sección [**Releases**](../../releases) en el panel derecho de este repositorio y descarga **`UAMiko_v1.2.0.zip`**.
2. Extrae **todo el contenido** del `.zip` en una carpeta local con permisos de escritura (por ejemplo, `C:\UAMiko\`).
3. Ejecuta **`UAMiko.exe`** manteniendo el ejecutable dentro de su carpeta para conservar las rutas relativas (`gui/`, `plantillas/`, `inventario/` y `backups/`).

### Versión histórica: `UAMiko v1.0.0` *(Oldest)*
La versión **`UAMiko_v1.0.0.zip`** (soporte para Cisco IOS y Juniper JunOS) permanece disponible en [**Releases**](../../releases) como respaldo histórico de la entrega inicial del proyecto tecnológico.

> **Notas de operación y requisitos:**
> * Se recomienda Windows 10/11 (64 bits), procesador de 2.0 GHz o superior y al menos 4 GB de RAM.
> * Al ser un ejecutable empaquetado con PyInstaller sin firma digital comercial, Windows Defender puede mostrar una advertencia preventiva la primera vez; basta autorizar su ejecución en *Más información -> Ejecutar de todas formas*.
> * Los equipos destino deben contar previamente con conectividad IP y acceso SSH habilitado.

---

## Limitaciones conocidas y hoja de ruta

Estos puntos permanecen abiertos en **`v1.2.0`** y forman parte de las mejoras planeadas para futuras versiones:

* **Seguridad y persistencia:**
  * Cifrado en reposo de credenciales SSH (actualmente `inventario/hosts.yaml` almacena usuarios y contraseñas en texto claro; restringir su uso a entornos de laboratorio o equipos de confianza).
  * Versionado de respaldos con fecha y hora (actualmente `backups/<plataforma>_<ip_ssh>.txt` se sobrescribe al respaldar de nuevo la misma plataforma e IP).
  * Manejo explícito de `PermissionError` al escribir archivos bloqueados por otros programas.
  * Firma digital del ejecutable para evitar falsos positivos en antivirus.
* **Validaciones y paridad entre plataformas:**
  * Replicar en Modo Golden la detección global de IPs duplicadas, direcciones `ip_ssh` repetidas, traslapes de subredes, colisiones de `Router-ID` y validación de saltos multicast/`0.0.0.0`.
  * Desacoplar la lectura de columnas Excel de las casillas de las pestañas maestras y optimizar la carga inicial del Modo Golden en PyQt6.
  * Extender la limpieza automática de rutas estáticas previas a **Cisco IOS** y **Juniper JunOS**, y detectar dinámicamente el número de AS de EIGRP al restaurar en Cisco IOS (actualmente fija `no router eigrp 1`).
  * Validar numéricamente el AS de EIGRP (`1` a `65535`), rechazar espacios internos en hostnames/puertos y filtrar valores no positivos en el motor VLSM.
* **Cobertura de red y evolución técnica:**
  * Soporte nativo para IPv6/OSPFv3, OSPF multiárea, BGP-4, conmutación VLAN (IEEE 802.1Q) y ACLs.
  * Incorporación de plataformas adicionales (como Huawei VRP, Arista EOS y RouterOS v7).
  * Compatibilidad híbrida mediante NETCONF/RESTCONF para equipos modernos y verificación automática post-despliegue con reversión ante fallos.

---

## Comentarios, reportes de errores y mejoras

Este proyecto nació en el salón de clases y sigue creciendo con cada prueba real. Si encontraste algún error, tienes alguna sugerencia, quieres compartir cómo te funcionó en tu laboratorio o proponer alguna mejora para futuras versiones de **UAMiko**, escríbeme con toda confianza a:

**Correo de contacto:** `eder999g@gmail.com`

Si reportas un fallo, ayuda muchísimo incluir en tu mensaje:

* Versión de UAMiko (`v1.0.0` o `v1.2.0`).
* Plataforma y versión de SO del equipo (ej. Cisco IOS 12.4, FortiOS 6.2.3, RouterOS 6.39).
* Pasos para reproducir el problema o captura del mensaje en la consola integrada.

**Este es un proyecto meramente institucional: el código fuente no es el mejor del mundo y puede tener muchos fallos por pulir, pero se hizo con mucho orgullo esperando que pueda llegar a ser útil a más de uno.**

---

> **"Cree en ti y en lo que eres capaz de construir; todo gran proyecto empieza con un primer intento."**

---

## Disponibilidad del código fuente

De acuerdo con los lineamientos de entrega del proyecto tecnológico, el paquete íntegro con el código fuente de **UAMiko v1.2.0** fue entregado solamente y formalmente a la **División de Ciencias Básicas e Ingeniería (CBI)** y a la **Coordinación de Estudios de la Licenciatura en Ingeniería en Computación** de la **Universidad Autónoma Metropolitana, Unidad Azcapotzalco**.
