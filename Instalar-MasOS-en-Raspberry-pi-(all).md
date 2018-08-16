 # Welcome to the MasOS-Setup wiki!#
![center](https://github.com/DOCK-PI3/MasOS-Setup/blob/master/scriptmodules/supplementary/retropiemenu/icons/raspiconfig.png)

 Instalación limpia en Raspberry pi con Raspbian guía rápida para noobs.
NOTA: Para usar MasOS-Setup se recomienda un sistema limpio para su instalación como raspbian streech [Lite](http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2018-06-29/2018-06-27-raspbian-stretch-lite.zip) o [Desktop](http://downloads.raspberrypi.org/raspbian/images/raspbian-2018-06-29/2018-06-27-raspbian-stretch.zip).
------------------------------------------
 MasOS-Setup instalar en Raspberry pi 1 2 3 + all paso a paso
@ **Después de instalar raspbian y entrar en el sistema con usuario **pi** y contraseña **raspberry**  procedemos a seguir el tuto. Hay que escribir el comando exactamente como es!**
------------------------------------------

1º sudo apt-get update

2º sudo apt-get upgrade

3º sudo apt-get install git

4º git clone --depth=1 https://github.com/DOCK-PI3/MasOS-Setup.git

5º sudo chmod -R +x MasOS-Setup/

6º cd MasOS-Setup

7º sudo ./masos_setup.sh

8º "PARA PONER EMULATIONSTATION EN ESPAÑOL,INGRESAR ESTOS CUATRO COMANDOS DESDE PUTTY"x ejemplo.
sudo apt-get install -y libboost-all-dev
sudo killall emulationstation
sudo cp -R /home/pi/MasOS-Setup/scriptmodules/extras/es_idioma/* /opt/masos/supplementary/emulationstation/

NOTA: antes de reiniciar pueden ir a ... configuration / tools ,luego a ... autostart y activar el inicio automático de emulationstation. También pueden instalar y configurar samba para añadir ficheros en carpetas compartidas.

sudo reboot 

------------------------------------------------------