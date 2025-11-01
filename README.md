# Comandos-usados-en-SO3-Adrian-Alcantara-Modulo-5[Comandos SO3 Modulo 5.txt](https://github.com/user-attachments/files/23280172/Comandos.SO3.Modulo.5.txt)
Comandos Laboratorios SO3 Modulo 5

Practica 1: Syncronizacion de carpetas con Rsync 

sudo dnf install rsync* -y

sudo mkdir ~/Rsync

cd Rsync 

sudo touch prueba{001..100}.txt

rsync ~/Rsync/* ariel(ip):~/Documents

sudo touch tareatab.txt

sudo nano sinc.sh

rsync -a ~/tareatab.txt ariel(ip):~/Documents

sudo chmod +x sinc.sh

crontab -e 

*****/home/ariel/sinc.sh

crontab -l


Practica 2: Instalacion y configuracion del Cluster (2Pts)

dnf repolist --all

dnf config-manager --enable ol10_addons

sudo dnf install pcs pacemaker corosync -y

sudo systemctl status pcsd

sudo systemctl enable pcsd && sudo systemctl start pcsd 

sudo passwd hacluster

sudo nano /etc/hosts/

agregar las ip del nodo1 y nodo2

hacer pings desde los 2 nodos

sudo firewall-cmd --permanent --add-port=2214/tcp

sudo firewall-cmd --permanent --add-service=high-availability

sudo firewall-cmd --reload

en los 2 nodos configurar el firewall

sudo pcs host auth nodo1 nodo2 -u hacluster -p passwd

o simplemente pcs host auth nodo1 nodo2

sudo pcs cluster setup --micluster nodo1 nodo2

sudo pcs cluster setup config nodo1 nodo2

sudo pcs cluster start --all

sudo pcs cluster enable --all

sudo pcs cluster status --all

sudo pcs resource create ClusterIP pcf:heartbeat:IPaddr2 \
ip= ip_flotante cidr_netmask= mascara \
op monitor interval =5

sudo pcs property set stonith-enable false

sudo systemctl stop pacemaker

Practica 3: Cluster de Alta Disponibilidad HTTP

sudo dnf install httpd -y

sudo dnf install keepalived -y

en nuestro nodo1 

echo "<h1>Servidor 1 - nodo1</h1>" | sudo tee /var/www/html/index.html

en nuestro nodo2 

echo "<h1>Servidor 2 - nodo2</h1>" | sudo tee /var/www/html/index.html

sudo nano /etc/keepalived/keepalived.conf

en nuestro nodo1

vrrp_instance VI_1 {
    state MASTER
    interface ens160
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass clave123
    }
    virtual_ipaddress {
        10.0.0.210/24
    }
}


en nuestro nodo2

vrrp_instance VI_1 {
    state BACKUP
    interface ens33
    virtual_router_id 51
    priority 90
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass clave123
    }
    virtual_ipaddress {
        10.0.0.210/24
    }
}

en ambos nodos

sudo systemctl enable keepalived
sudo systemctl start keepalived
sudo systemctl status keepalived

pruebas finales

http://10.0.0.210

sudo systemctl stop keepalived

