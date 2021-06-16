### Установка Raspbian:
Прошить flash карту проще всего с помощью [Raspberry Pi Imager](https://www.raspberrypi.org/software/)
В Imager выбираем Raspbian Stretch Lite (или Raspbian Stretch with desktop, если планируется подключать экран)  
Далее необходимо создать два дополнительных файла в директории /boot флеш-карты. Пустой файл с именем ssh (для автозапуска sshd) и wpa_supplicant.conf содержащий настройки для подключения к сети WiFi:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
 ssid="ssid_name"
 scan_ssid=1
 psk="password"
 key_mgmt=WPA-PSK
}
```
не забудьте заменить ssid_name и password на свои. Если не планируется подключаться к сети WiFi второй файл можно не создавать.

### Загрузка и установка необходимого ПО:  
Вставляем флеш-карту в Raspberry Pi подключаем питание и дожидаемся загрузки, далее используя интерфейс WiFi роутера (или с помощью команды nmap  -sn 192.168.0.0/24) узнаем выделенный IP адрес.  
Подключаемся к терминалу используя имя `pi` и пароль `raspberry`: `ssh pi@IP_ADDRESS`.  
Пользователи Windows могут использовать [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)  
Устанавливаем git, docker и docker-compose:
```
sudo apt-get update && sudo apt-get install git

curl -sSL https://get.docker.com/ | sh

sudo gpasswd -a ${USER} docker

sudo apt-get install python-pip
sudo pip install docker-compose
```

### Клонирование проекта:  
```
sudo git clone https://github.com/rocket-home/z2m-docker /srv/z2m
cd /srv/z2m
```
### Запуск контейнеров:
```
docker-compose up -d
```