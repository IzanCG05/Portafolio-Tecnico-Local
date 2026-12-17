# A241 - Instalaciones

# Tarea 1. Instalar GNU/Linux y actualizar

## 1.1. Creación e instalación de SI-UT2-Linux

![Captura 1](imagenes/tarea1.1.1.png)

![Captura 2](imagenes/tarea1.1.2.png)

![Captura 3](imagenes/tarea1.1.3.png)

![Captura 4](imagenes/tarea1.1.4.png)

## 1.2. Actualización en Lubuntu

![Actualización en Lubuntu](imagenes/tarea1.2.1.png)

## 1.3. Caso práctico: EndeavourOS

### Actualización de paquetes

```bash
sudo apt update
```

![Actualización de paquetes](imagenes/tarea1.3.1.png)

### Actualización del sistema

```bash
sudo apt upgrade -y
```

![Actualización del sistema](imagenes/tarea1.3.2.png)

---

# Tarea 2. Instalar Windows

## 2.1. Creación e instalación de SI-UT2-Windows

![Captura 1](imagenes/tarea2.1.1.png)

![Captura 2](imagenes/tarea2.1.2.png)

![Captura 3](imagenes/tarea2.1.3.png)

## 2.2. Recurso de red (FTP del profesor)

No es posible acceder ni añadir el FTP del profesor desde dentro de la máquina virtual, aunque sí es viable realizando un cambio en su configuración de red.

La máquina virtual suele estar configurada en modo NAT, lo que la sitúa en una subred privada y aislada detrás del equipo anfitrión. Esto le impide ver o comunicarse directamente con otros equipos de la red local del aula.

La forma de hacerlo sería mediante un adaptador de red en modo puente (*Bridged Adapter*).

---

# Tarea 3. Controladores

## Identificación del hardware

Para conocer la placa base del ordenador podemos utilizar CPU-Z.

![Identificación del hardware con CPU-Z](imagenes/tarea3.1.png)

## Desinstalación previa

Para poder desinstalar previamente el controlador de red podemos acceder desde el Administrador de dispositivos, en el apartado de adaptadores de red. Hacemos clic derecho sobre el adaptador de red del ordenador y seleccionamos la opción de desinstalar dispositivo.

![Desinstalación del controlador de red](imagenes/tarea3.2.png)

---

# Tarea 4. Línea de comandos GNU/Linux: instalación de aplicaciones

## Tienda de aplicaciones

Lubuntu trae por defecto Discover. Si no aparece, podemos instalarla con:

```bash
sudo apt install plasma-discover -y
```

![Instalación de Discover](imagenes/tarea4.1.png)

## Instalar Kazam con apt

En Ubuntu/Lubuntu Kazam está disponible directamente en los repositorios oficiales:

```bash
sudo apt install kazam -y
```

![Instalación de Kazam](imagenes/tarea4.2.png)

## Instalar Flatpak y Spotify

Instalamos Flatpak y añadimos el repositorio Flathub:

```bash
sudo apt install flatpak -y
```

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org
```

![Instalación de Flatpak](imagenes/tarea4.3.1.png)

![Configuración de Flathub](imagenes/tarea4.3.2.png)

## Gestor nativo de Lubuntu

Instalamos y actualizamos Snap:

```bash
sudo apt update && sudo apt install snapd -y
```

![Instalación de Snap](imagenes/tarea4.4.1.png)

Instalamos Spotify:

```bash
sudo snap install spotify
```

![Instalación de Spotify](imagenes/tarea4.4.2.png)

---

# Tarea 5. Línea de comandos Windows: Winget

## Nivel básico

### 1. Buscar aplicaciones

Buscamos VLC:

```powershell
winget search VLC
```

![Búsqueda de VLC](imagenes/tarea5.1.1.png)

Buscamos 7-Zip:

```powershell
winget search 7-Zip
```

![Búsqueda de 7-Zip](imagenes/tarea5.1.2.png)

Buscamos Notepad++:

```powershell
winget search Notepad++
```

![Búsqueda de Notepad++](imagenes/tarea5.1.3.png)

### 2. Instalar una aplicación

Instalamos 7-Zip:

```powershell
winget install 7zip.7zip
```

![Instalación de 7-Zip](imagenes/tarea5.2.1.png)

### 3. Mostrar información

Consultamos los datos del paquete VLC:

```powershell
winget show VideoLAN.VLC
```

![Información de VLC](imagenes/tarea5.3.1.png)

## Nivel intermedio

### 4. Actualizar aplicaciones

Listamos las actualizaciones disponibles:

```powershell
winget upgrade
```
![Actualización de aplicaciones](imagenes/tarea5.4.1.png)

Actualizamos solamente Notepad++:

```powershell
winget upgrade Notepad++.Notepad++
```

![Actualización de aplicaciones](imagenes/tarea5.4.2.png)

### 5. Desinstalar software

Desinstalamos 7-Zip:

```powershell
winget uninstall 7zip.7zip
```

![Desinstalación de 7-Zip](imagenes/tarea5.5.1.png)

### 6. Exportar programas

Generamos un archivo JSON con los programas instalados:

```powershell
winget export -o apps.json
```

### 7. Importar programas

En otra máquina, importamos la lista de programas:

```powershell
winget import apps.json
```

## Nivel avanzado

### 8. Instalar versiones concretas

Comprobamos las versiones disponibles de Node.js:

```powershell
winget search NodeJS
```

![Búsqueda de versiones de Node.js](imagenes/tarea5.8.1.png)

Instalamos la versión seleccionada:

```powershell
winget install OpenJS.NodeJS --version 26.12.1
```

![Instalación de Node.js](imagenes/tarea5.8.2.png)

### 9. Uso de parámetros avanzados

Buscamos Google Chrome:

```powershell
winget search Google.Chrome
```

![Búsqueda de Google Chrome](imagenes/tarea5.9.1.png)

Instalamos Google Chrome sin interacción:

```powershell
winget install Google.Chrome --silent --accept-package-agreements --accept-source-agreements
```

![Instalación silenciosa de Google Chrome](imagenes/tarea5.9.2.png)

### 10. Gestión de orígenes

Listamos los orígenes configurados:

```powershell
winget source list
```

Deshabilitamos y volvemos a habilitar el origen `msstore`.

![Gestión de orígenes de Winget](imagenes/tarea5.10.1.png)