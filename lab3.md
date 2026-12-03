Блок 3: Управление пакетами, системными сервисами и настройка сети

ФИО студента: Локтионов Данила Алексеевич
1. Управление пакетами

1.1. Настройка /etc/apt/sources.list

Файл /etc/apt/sources.list был проверен и отредактирован с помощью sudo nano /etc/apt/sources.list для использования официальных репозиториев Debian 13 «Trixie» (deb.debian.org и security.debian.org).

Добавление зеркального репозитория (Яндекс): 

<img width="1236" height="585" alt="изображение" src="https://github.com/user-attachments/assets/fe7cb15d-5004-452a-a0f2-f447d724cdcb" />

После сохранения файла выполнено обновление списка доступных пакетов:

<img width="957" height="319" alt="изображение" src="https://github.com/user-attachments/assets/0330d7aa-635a-4883-a414-928d1f6237b8" />

1.2. Установка пакетов (vim, curl, net-tools, apache2)

Установка необходимых пакетов выполнена одной командой с флагом -y для автоматического подтверждения:

<img width="644" height="134" alt="Снимок экрана 2026-12-04 013610" src="https://github.com/user-attachments/assets/4dca49d5-cf36-48f3-88b6-c4ca7268d2d6" />

1.3. Bash-скрипт для автоматической установки пакетов

В каталоге ~/bash_script создан скрипт install_tools.sh, который обновляет индекс пакетов и устанавливает vim, curl, net-tools и apache2.

Файл install_tools.sh:

<img width="1205" height="86" alt="Снимок экрана 2026-12-04 013550" src="https://github.com/user-attachments/assets/8a6b4676-24f4-466a-a0d2-7375c0aa2727" />


Создание файла, выдача прав на выполнение и запуск скрипта:
<img width="675" height="254" alt="изображение" src="https://github.com/user-attachments/assets/ec2fd785-fa2a-4bd2-baf8-0026b362092f" />

2. Работа с системными сервисами
2.1. Настройка автозапуска Apache и SSH

Для автоматического запуска веб-сервера apache2 и SSH-сервера ssh при старте системы использованы команды:

<img width="988" height="133" alt="Снимок экрана 2026-12-04 013801" src="https://github.com/user-attachments/assets/0ed819df-835c-4749-a05c-29be18ab6105" />

2.2. Проверка статуса и управление сервисами через systemctl

Проверка статуса сервиса apache2:

<img width="798" height="323" alt="Снимок экрана 2026-12-04 014253" src="https://github.com/user-attachments/assets/bf7cdf88-9ac3-4000-90bb-ef324f2b2357" />

Остановка, запуск и отключение автозапуска сервиса:

<img width="837" height="338" alt="Снимок экрана 2026-12-04 014338" src="https://github.com/user-attachments/assets/cc861641-f717-4efb-825a-e1f00a30cdbc" />

<img width="797" height="383" alt="Снимок экрана 2026-12-04 014405" src="https://github.com/user-attachments/assets/0fb3b910-5611-480f-b3a0-af7366f0d46a" />

<img width="977" height="400" alt="Снимок экрана 2026-12-04 014513" src="https://github.com/user-attachments/assets/346f22dc-296c-4253-bcd9-c23820a7a1d0" />

После проверки команды disable автозапуск был включен снова командой sudo systemctl enable apache2.

2.3. Настройка ежедневного перезапуска Apache через cron

Для настройки периодической задачи от имени суперпользователя открыта таблица crontab:

    sudo crontab -e

В конец файла добавлена строка для ежедневного перезапуска apache2 в 05:00:

<img width="1228" height="530" alt="Снимок экрана 2026-12-04 014706" src="https://github.com/user-attachments/assets/1c6ce869-df64-478e-8fc2-a2ee40f2944d" />

<img width="647" height="470" alt="Снимок экрана 2026-12-04 014740" src="https://github.com/user-attachments/assets/ad6caf40-8d26-4b2a-9c27-34d6bf293b11" />


3. Конфигурация сети
3.1. Анализ текущих параметров и настройка /etc/network/interfaces

В виртуальной машине настроены два сетевых интерфейса: enp0s3 (режим NAT для выхода в интернет) и enp0s8 (режим Bridged Adapter для доступа из локальной сети).

Перед настройкой статического адреса проверены сетевые интерфейсы и таблица маршрутизации командами ip a и ip r. 
Изначально интерфейс enp0s8 получал динамический адрес 192.168.1.142/24 по DHCP со шлюзом по умолчанию 192.168.1.1.

<img width="962" height="378" alt="Снимок экрана 2026-12-04 015009" src="https://github.com/user-attachments/assets/058568c9-1d82-4a40-aaa4-96e177bbdc88" />

В файле /etc/network/interfaces для интерфейса enp0s8 настроена статическая IP-адресация. 
Интерфейс enp0s3 неизменен.

<img width="1221" height="489" alt="Снимок экрана 2026-12-04 015328" src="https://github.com/user-attachments/assets/2f27476e-a643-43cd-82eb-6b31a0284986" />

Основные директивы:

    auto enp0s8 - автоматический запуск интерфейса при загрузке;

    iface enp0s8 inet static - указание статической конфигурации IPv4;

    address - статический IP-адрес (192.168.1.150);

    netmask - маска подсети (255.255.255.0);

    gateway - адрес шлюза (192.168.1.1);

    dns-nameservers - адреса DNS-серверов.

Для применения настроек и сброса  была выполнена перезагрузка виртуальной машины:

    sudo reboot

3.2. Проверка сетевой конфигурации (ifconfig, ip, ping)

После перезагрузки проверено состояние интерфейсов командой ip a. На интерфейсе enp0s8 установлен только статический адрес 192.168.1.150/24. На интерфейсе enp0s3 присутствует динамический адрес 10.0.2.15/24 (NAT).

  <img width="938" height="481" alt="Снимок экрана 2026-12-04 015621" src="https://github.com/user-attachments/assets/512ee068-d594-4141-ac6c-f72c31f39c3c" />

Проверка через ifconfig:
Утилита ifconfig (из установленного ранее пакета net-tools) также подтверждает наличие статического адреса на интерфейсе enp0s8 и динамического на enp0s3:

<img width="749" height="578" alt="Снимок экрана 2026-12-04 022708" src="https://github.com/user-attachments/assets/b5e95551-6624-4abc-a583-c51f20113bc1" />

Проверка таблицы маршрутизации (ip r):

    ip r

(Маршрут по умолчанию должен идти через 192.168.1.1 на интерфейсе enp0s8).

Проверка доступности внешнего узла (ping -c 4 8.8.8.8):

<img width="938" height="481" alt="Снимок экрана 2026-12-04 015621" src="https://github.com/user-attachments/assets/b1a9755e-dbbe-4903-8899-d2afea129de4" />

4. Диагностика сетевых проблем
4.1. Назначение команд и примеры использования

1) traceroute
Назначение: отслеживает маршрут следования пакетов до целевого узла через промежуточные маршрутизаторы, показывая задержки на каждом шаге (помогает локализовать обрыв связи или узел с высокой задержкой).

       traceroute 8.8.8.8

<img width="1202" height="419" alt="Снимок экрана 2026-12-04 015913" src="https://github.com/user-attachments/assets/03cded48-b904-4bdb-9198-c8d0b1bcf23a" />


2) netstat
Назначение: классическая утилита из пакета net-tools для просмотра активных сетевых соединений, открытых портов и таблиц маршрутизации.

        netstat 

<img width="761" height="155" alt="Снимок экрана 2026-12-04 020057" src="https://github.com/user-attachments/assets/7bb51ad3-312a-4ef0-8c03-f1117ba5b74d" />

3) ss
Назначение: современная и более быстрая замена netstat, получающая информацию о сокетах напрямую из ядра Linux.

        ss 

<img width="1173" height="182" alt="Снимок экрана 2026-12-04 020123" src="https://github.com/user-attachments/assets/85a771ac-4cd7-40e5-9760-f215cb0721c0" />
    
Вывод

В ходе лабораторной работы освоены базовые навыки администрирования Debian 13 «Trixie»: 
настроены официальные и зеркальные репозитории в /etc/apt/sources.list, выполнена ручная и автоматическая (через bash-скрипт) установка пакетов (vim, curl, net-tools, apache2).
Изучено управление системными службами через systemctl и планирование задач в cron на примере веб-сервера apache2.
Настроена статическая IP-адресация (192.168.1.150) для интерфейса enp0s8 в /etc/network/interfaces при сохранении NAT (enp0s3),
а корректность работы и диагностика сети проверены с помощью утилит ifconfig, ip, ping, traceroute, netstat и ss. 
Цель работы достигнута.
