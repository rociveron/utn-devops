Vagrant.configure("2") do |config|

  # Imagen base Ubuntu
  config.vm.box = "ubuntu/focal64"

  # Redirección VM puerto 80 → HOST 8080
  config.vm.network "forwarded_port", guest: 80, host: 8080

  # Mapeo de carpeta del host → /vagrant en VM
  config.vm.synced_folder ".", "/vagrant"

  # Copiar archivo de configuración desde host a VM
  config.vm.provision "file", 
    source: "config/default", 
    destination: "/home/vagrant/default"

  # Script de aprovisionamiento
  config.vm.provision "shell", inline: <<-SHELL
    echo "== Actualizando paquetes =="
    sudo apt update

    echo "== Instalando Apache2 =="
    sudo apt install -y apache2

    echo "== Reemplazando configuración de Apache =="
    sudo mv /home/vagrant/default /etc/apache2/sites-available/000-default.conf

    echo "== Copiando la aplicación web al servidor =="
    sudo cp -R /vagrant/app/* /var/www/html/

    echo "== Reiniciando Apache =="
    sudo systemctl restart apache2
   
  config.vm.boot_timeout = 600

  SHELL
end
