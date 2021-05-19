# Creación de Jenkins local en Windows con Virtual Box

* Instalación de Virtual Box
* Descarga de minimal iso Centos
* Instalación de Centos en una máquina virtual
* Configuración y uso del SSH en Putty
> Instalar Docker en el sistema Operativo
  
  1. Verificar ping a google  `ping google.com`
  2. Paquete requerido `sudo yum install -y yum-utils \ device-mapper-persistent-data \ lvm2 `
  3. Repo `sudo yum-config-manager \ --add-repo \ https://download.docker.com/linux/centos/docker-ce.repo`
  4. Instalar docker `sudo yum install docker-ce`     rta: y/y
5. Iniciar el servicio `sudo systemctl start docker`
6. `sudo systemctl start enable docker`
8. Verificar el nombre de usuario `whoami`
7. Añadir el usuario obtenido en el paso anterior `sudo usermod -aG docker user`
8. Reestablecer la sesión en Putty , probar con `docker ps`

> Instalar Docker-Compose
1. `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
2. Permisos `sudo chmod +x /usr/local/bin/docker-compose`
3. Probar con `docker-compose`

> Instalar Jenkins usando docker
1. Descargar la imagen de jenkins `docker pull jenkins/jenkins`
2. Ver imagen `docker images`
3. Crear una carpeta `mkdir jenkins-data`
4. Crear un docker-compose `vi docker-compose.yml`
 