# piserver
Este repositorio contiene las insturcciones básicas para crear un Servidor Docker con Raspberry Pi.

El objetivo es tener corriendo servicios interesantes como jellyfin, nextcloud, nodered, mosquitto, etc.

## Hardware

Estoy usando lo siguiente.

- Raspberry Pi 5 de 8GB de RAM
- Memoria microSD 265GB
- Carcasa de aluminio con doble ventilador

## Software

Tengo instalado lo siguiente

- Raspberry Pi OS Trixie
- Docker
- Docker Compose
- Portainer

## Instalaciones

### Docker
Doquer es un servicio que permite tener instancias aisladas de programas tipo servidor, ayuda a evitar problemas con dependencias y bilbiotecas, ayuda a no romper el sistema en proyectos con muchos componentes.  Para instalar docker se necesita lo siguiente.

Actualiza el sistema.
```
sudo apt update
sudo apt upgrade -y
```

Instala Docker via Script.
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Agrega el usuario al grupo Docker.
```
sudo usermod -aG docker $USER
```

Reinicia Raspberry Pi
```
sudo reboot
```

Verifica la instalación.
```
docker --version
```

Prueba el contenedor básico.
```
docker run hello-world
```

### Docker Compose
Instala Docker Compose.
```
sudo apt install docker-compose-plugin -y
```

Comprueba la versión de Compose.
```
docker compose version
```

**Activa el servicio de Docker**

Usa el siguiente comando `sudo systemctl enable docker`

## Portainer
Portainer es un servicio de gestión de contenedores, ayuda a hacer fáciles algunas configuraciones y a tener una interfaz visual. Se usará Compose para crear el contenedor de Portainer, se usarán volumenes externos para poder realizar migraciones.

Crea los directorios de Portainer.
```
mkdir -p ~/docker/portainer
mkdir -p ~/docker/volumes/portainer_data
```

Crea el archivo Compose
```
nano ~/docker/portainer/docker-compose.yml
```

Pega este contenido para describir las configuraciones de Portainer.
```
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped

    ports:
      - "8000:8000"
      - "9443:9443"

    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ../volumes/portainer_data:/data
```

Ajusta los permisos de las carpetas de volúmenes.
```
sudo chown -R root:root ~/docker/volumes/portainer_data
sudo chmod -R 755 ~/docker/volumes/portainer_data
```

Verifica.
```
docker ps
```

Entra a la interfaz de portainer desde cualquier navegador en `https://127.0.0.1:9443`

Crea un nombre de usuario y contraseña para administrar tus contenedores.