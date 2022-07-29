# Nvidia

Ir a la pagian oficial de
[Nvidia](https://www.nvidia.es/Download/index.aspx?lang=es)


## Identificar la tarjeta en terminal

```sh
lspci
```

result

```sh
00:00.0 Host bridge: Intel Corporation 82G33/G31/P35/P31 Express DRAM Controller (rev 02)
00:02.0 VGA compatible controller: Intel Corporation 82G33/G31 Express Integrated Graphics Controller (rev 02)
00:1b.0 Audio device: Intel Corporation NM10/ICH7 Family High Definition Audio Controller (rev 01)
00:1c.0 PCI bridge: Intel Corporation NM10/ICH7 Family PCI Express Port 1 (rev 01)
00:1c.1 PCI bridge: Intel Corporation NM10/ICH7 Family PCI Express Port 2 (rev 01)
00:1d.0 USB controller: Intel Corporation NM10/ICH7 Family USB UHCI Controller #1 (rev 01)
00:1d.1 USB controller: Intel Corporation NM10/ICH7 Family USB UHCI Controller #2 (rev 01)
00:1d.2 USB controller: Intel Corporation NM10/ICH7 Family USB UHCI Controller #3 (rev 01)
00:1d.3 USB controller: Intel Corporation NM10/ICH7 Family USB UHCI Controller #4 (rev 01)
00:1d.7 USB controller: Intel Corporation NM10/ICH7 Family USB2 EHCI Controller (rev 01)
00:1e.0 PCI bridge: Intel Corporation 82801 PCI Bridge (rev e1)
00:1f.0 ISA bridge: Intel Corporation 82801GB/GR (ICH7 Family) LPC Interface Bridge (rev 01)
00:1f.2 IDE interface: Intel Corporation NM10/ICH7 Family SATA Controller [IDE mode] (rev 01)
00:1f.3 SMBus: Intel Corporation NM10/ICH7 Family SMBus Controller (rev 01)
02:00.0 Ethernet controller: Realtek Semiconductor Co., Ltd. RTL8111/8168/8411 PCI Express Gigabit Ethernet Controller (rev 02)
```

Identificar nombre de la tarjeta

### Llenar el formulario 

Ingresar los datos de la tarjeta grafica, para linux. Luego descargar

Descarga un archivo `file.run`

## Dar permiso de ejecucion

click derecho sobre el archivo, opciones avanzados. Permisos de ejecucion, marcar como ejecutable.

Abrir una terminal, ir a download y ejecutar el archivo

```sh
sudo ./file.run
```
- [x] Muestra un mensaje de error, pero vamos a darle continuar. 

> Mensaje: Actualmente utiliza driver libre... y no es compatible con el driver privativo.

- [x] Genera una opcion: desactivar driver. Le damos `ok` desactivalo. Y continuamos hasta finalizar el proceso de desabilitarlo.

### Actualizar los datos en la `RAM`

Con el siguiente comando

```sh
sudo update-initramfs -u

# message error, it's usually don't worry! You continue...
```

Al finalizar el proceso `reiniciamos el equipo`

- [X] Descontrol total en la resolucion.
> Los controlladores no estan funcionando 

## Instalar Drivers

Ir a Downloads, como quieras. Abrir terminal. Ejecutamos el binario

```sh
sudo ./nvidia.rn
```

Automaticamente se abre una nueva ventana, click en continuar e instalar.

> En las siguientes opciones dar click en continuar | ok | siguiente | Install ... Al finalizar, reiniciamos el equipo.

- [x] End install driver, Barra de tareas, en la opcion preferencias creo. Genera el control | opciones | o ventana de detalles de la tarjeta y la version de los driver.


... Listo, los drivers estan instalados. A programar.

```sh
# detail nvidia
nvidia-smi
```

Probar la tarjeta

```sh
sudo pacman -S virtualgl
```

```sh
glxspheres64
```






