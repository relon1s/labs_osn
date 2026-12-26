Лабораторная работа: Сетевые сервисы и мониторинг в Debian

ФИО студента: Локтионов Данила Алексеевич

Цель работы

Настроить взаимодействие между двумя виртуальными машинами Debian в локальной сети, развернуть и проверить работу сетевых сервисов (веб-сервер Nginx, NFS-сервер, Samba-сервер), 
освоить мониторинг сетевой активности (tcpdump) и системных ресурсов (top).

Задание 1. Настройка сети для двух виртуальных машин

1.1. Создание ВМ и настройка сети

Созданы две виртуальные машины с Debian. В настройках VirtualBox для обеих ВМ выбран режим Bridged Adapter (физический интерфейс хоста), чтобы машины находились в одной подсети.

Проверка IP-адресов:

<img width="739" height="477" alt="Снимок экрана 2026-12-26 104434" src="https://github.com/user-attachments/assets/9edd3bc2-2ad4-4e77-b700-88421d0d7b9b" />

<img width="732" height="485" alt="Снимок экрана 2026-12-26 104833" src="https://github.com/user-attachments/assets/d2ebfbc9-2a49-4dc3-9a4b-6876ed25f73c" />

1.2. Проверка доступности (ping и SSH)

На обеих машинах установлен SSH-сервер
Проверка связи с VM2 на VM1:

<img width="576" height="176" alt="Снимок экрана 2026-12-26 104925" src="https://github.com/user-attachments/assets/f327c2de-be39-4b31-b31c-a6e96ac0a914" />

Подключение по SSH с VM2 на VM1:

<img width="725" height="227" alt="Снимок экрана 2026-12-26 105902" src="https://github.com/user-attachments/assets/93511cba-5767-4637-a351-3771c5426298" />

1.3. Настройка файрвола (UFW)

На обеих машинах установлен и настроен UFW. 
    sudo apt install ufw -y
    sudo ufw default deny incoming
    sudo ufw default allow outgoing
    sudo ufw allow ssh
    sudo ufw allow from IP_другой_ВМ
    sudo ufw enable
    sudo ufw status 

<img width="576" height="403" alt="Снимок экрана 2026-12-26 110611" src="https://github.com/user-attachments/assets/f3d5e0df-611b-4482-af0c-131c7349bd61" />

<img width="592" height="344" alt="Снимок экрана 2026-12-26 111001" src="https://github.com/user-attachments/assets/e7eddc22-1820-4c66-ad66-49261cfdff5b" />

Задание 2. Настройка веб-сервера и клиента

2.1. Установка Nginx

На VM1 установлен веб-сервер Nginx:

    sudo apt update
    sudo apt install nginx -y
    sudo systemctl enable --now nginx
    sudo systemctl status nginx

<img width="620" height="75" alt="Снимок экрана 2026-12-26 111222" src="https://github.com/user-attachments/assets/7e0f557e-96e4-424f-be47-50c722b1a5c9" />

2.2. Создание HTML-страницы

    sudo tee /var/www/html/index.html > /dev/null <<'EOF'
    <html>
    <head><title>Test Page</title></head>
    <body><h1>Hello from Debian!</h1></body>
    </html>
    EOF

<img width="435" height="98" alt="Снимок экрана 2026-12-26 111445" src="https://github.com/user-attachments/assets/32769425-5c91-4075-a26e-1ea641c61893" />

2.3. Проверка доступности с клиента

    curl http://172.20.10.4

<img width="445" height="114" alt="Снимок экрана 2026-12-26 111652" src="https://github.com/user-attachments/assets/4700013e-6f65-48e7-bea1-2c15d67a1cf9" />

2.4. Доступ по доменному имени через /etc/hosts

На VM2 добавлена запись в /etc/hosts:

<img width="684" height="240" alt="Снимок экрана 2026-12-26 112310" src="https://github.com/user-attachments/assets/479ae97c-16f6-471c-a64e-094199b836f7" />

<img width="430" height="93" alt="Снимок экрана 2026-12-26 112317" src="https://github.com/user-attachments/assets/6a604d93-8360-43a4-9863-053572944eb4" />

Задание 3. Настройка NFS-сервера

3.1. Установка и настройка NFS на сервере

На VM1 установлен nfs-kernel-server, создан каталог /srv/nfs/share:

    sudo apt install nfs-kernel-server -y
    sudo mkdir -p /srv/nfs/share
    sudo chown nobody:nogroup /srv/nfs/share
    sudo chmod 777 /srv/nfs/share
    echo "/srv/nfs/share 172.20.10.X(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
    sudo exportfs -ra
    sudo systemctl restart nfs-kernel-server
    sudo exportfs -v

<img width="646" height="342" alt="Снимок экрана 2026-12-26 112937" src="https://github.com/user-attachments/assets/6fc306e3-617f-43c6-875a-625baf3fd18d" />

3.2. Подключение NFS на клиенте

    sudo apt install nfs-common -y
    sudo mkdir -p /mnt/nfs/share
    sudo mount 172.20.10.4:/srv/nfs/share /mnt/nfs/share
    df -h | grep nfs

<img width="579" height="46" alt="Снимок экрана 2026-12-26 113202" src="https://github.com/user-attachments/assets/a01a9a11-a3c8-4262-9a39-67da27a3a1d4" />

3.3. Проверка доступности

На клиенте создан файл, проверено его наличие на сервере:

# На VM2:
    echo "test from client" | sudo tee /mnt/nfs/share/test.txt

# На VM1:
    cat /srv/nfs/share/test.txt

<img width="435" height="41" alt="Снимок экрана 2026-12-26 113319" src="https://github.com/user-attachments/assets/7a97b5a4-b4f2-4eef-91d5-68ecac637365" />

3.4. Постоянное монтирование через /etc/fstab

На VM2:

    echo "172.20.10.4:/srv/nfs/share /mnt/nfs/share nfs defaults 0 0" | sudo tee -a /etc/fstab
    sudo mount -a
    cat /etc/fstab

<img width="1028" height="358" alt="Снимок экрана 2026-12-26 113519" src="https://github.com/user-attachments/assets/d1166bcb-af12-42a1-8e13-1efbefecef24" />

3.5. Права через UID/GID (дополнительно)

Созданы пользователи с одинаковыми UID на сервере и клиенте (user1 — UID 1001, user2 — UID 1002), в шаре созданы подкаталоги с правами 700 и соответствующими владельцами.
В /etc/exports использованы опции anonuid/anongid для сопоставления анонимного пользователя.

    sudo useradd -u 1001 -m user1
    sudo useradd -u 1002 -m user2
    sudo mkdir -p /srv/nfs/share/user1dir /srv/nfs/share/user2dir
    sudo chown 1001:1001 /srv/nfs/share/user1dir
    sudo chown 1002:1002 /srv/nfs/share/user2dir
    sudo chmod 700 /srv/nfs/share/user1dir /srv/nfs/share/user2dir


Задание 4. Настройка Samba-сервера

4.1. Установка Samba и создание пользователей

    sudo apt install samba -y
    sudo useradd -m admin
    sudo useradd -m user1
    sudo mkdir -p /home/admin/shared
    sudo chown -R admin:admin /home/admin/shared
    sudo chmod 755 /home/admin
    sudo chmod 775 /home/admin/shared
    sudo usermod -aG admin user1

Добавление пользователей в базу Samba (для каждого задаётся отдельный Samba-пароль):

    sudo smbpasswd -a admin
    sudo smbpasswd -a user1
    sudo pdbedit -L

<img width="613" height="175" alt="Снимок экрана 2026-12-26 114108" src="https://github.com/user-attachments/assets/76d95856-385c-43c0-9f97-ec4aa5b050d1" />

4.2. Настройка /etc/samba/smb.conf

В конец файла добавлена секция:

    [shared]
    path = /home/admin/shared
    valid users = admin, user1
    read only = no
    browsable = yes

Проверка конфигурации и перезапуск:

    sudo testparm
    sudo systemctl restart smbd
    sudo systemctl status smbd

<img width="676" height="83" alt="Снимок экрана 2026-12-26 114335" src="https://github.com/user-attachments/assets/2561bebd-0baf-4299-9a3a-440d433a6584" />

4.3. Подключение с клиента


    sudo apt install smbclient -y
    smbclient //172.20.10.4/shared -U admin

Внутри сеанса выполнены ls и put /etc/hostname test.txt. Аналогично проверено подключение под user1.

<img width="690" height="344" alt="Снимок экрана 2026-12-26 120639" src="https://github.com/user-attachments/assets/1196dfa1-0389-4ce9-b081-c2d20573e587" />

Задание 5. Мониторинг сетевой активности

5.1. Установка и запуск tcpdump

    sudo apt install tcpdump -y
    sudo tcpdump -i enp0s3 -c 20

С клиента отправлен запрос curl http://172.20.10.4, в выводе видны пакеты HTTP.

<img width="1180" height="516" alt="Снимок экрана 2026-12-26 121116" src="https://github.com/user-attachments/assets/b266be1c-ef5b-43ed-b35f-722a06d878d9" />

5.2. Сохранение захвата в файл

    sudo tcpdump -i enp0s3 -w traffic.pcap -c 50
    ls -l traffic.pcap
    sudo tcpdump -r traffic.pcap

<img width="1140" height="279" alt="Снимок экрана 2026-12-26 121245" src="https://github.com/user-attachments/assets/3770c2e9-3375-448d-8ad0-4521749265ef" />

Задание 6. Мониторинг системы с помощью top

6.1. Изучение вывода top

Запущена команда top. Изучены показатели

<img width="942" height="286" alt="Снимок экрана 2026-12-26 121321" src="https://github.com/user-attachments/assets/62aa3f24-f92c-4146-a554-4587c800385b" />

6.2. Поиск процесса Nginx

В top найдены процессы nginx, зафиксировано потребление CPU и памяти.

<img width="1004" height="478" alt="Снимок экрана 2026-12-26 122120" src="https://github.com/user-attachments/assets/e1ec6d7b-231d-4ac3-b863-075c5208a1ad" />

6.3. Создание нагрузки

Установлен пакет apache2-utils (сам веб-сервер Apache не устанавливался):

    sudo apt install apache2-utils -y
    ab -n 1000 -c 10 http://127.0.0.1/

<img width="1740" height="514" alt="Снимок экрана 2026-12-26 123225" src="https://github.com/user-attachments/assets/98c77fe7-9ad8-4ca3-aca7-b1401c60d190" />

Вывод

В ходе работы настроены две виртуальные машины Debian в единой сети (Bridged), проверено взаимодействие по ping и SSH, настроен файрвол UFW.
Развёрнут веб-сервер Nginx с тестовой страницей, проверен доступ по IP и доменному имени через /etc/hosts. Настроен NFS-сервер с экспортом /srv/nfs/share, проверено монтирование на клиенте, 
добавлено постоянное монтирование через /etc/fstab и разграничение прав по UID/GID. Настроен Samba-сервер с общим каталогом /home/admin/shared и пользователями admin, user1, проверено подключение через smbclient. 
Освоен захват трафика tcpdump с сохранением в .pcap. С помощью top изучены показатели CPU, памяти, load average и зомби-процессов; создана нагрузка на Nginx через ab и проанализировано потребление ресурсов.
