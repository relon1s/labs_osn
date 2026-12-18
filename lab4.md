Блок 4: Безопасность системы и файловые системы

ФИО студента: Локтионов Данила Алексеевич

Цель:

Освоить настройку межсетевого экрана UFW, обеспечить базовую защиту системы (автоматические обновления безопасности, защита от брутфорс-атак через fail2ban), 
выполнить подключение и форматирование нового виртуального диска, настроить автоматическое монтирование, а также освоить мониторинг дискового пространства и автоматизацию оповещений.

1. Настройка файрвола

1.1. Установка и настройка UFW

Устанавливаем UFW и разрешаем только необходимые порты (SSH и HTTP/HTTPS):

<img width="509" height="199" alt="Снимок экрана 2026-12-18 193314" src="https://github.com/user-attachments/assets/edd15a8e-6519-4947-80a5-9fffec24f803" />

<img width="717" height="249" alt="Снимок экрана 2026-12-18 193827" src="https://github.com/user-attachments/assets/2f66ca95-217d-43ea-bc6e-6cc832a6f30d" />

1.2. Проверка правил файрвола

Проверяем статус UFW и правила iptables:

<img width="490" height="255" alt="Снимок экрана 2026-12-18 194045" src="https://github.com/user-attachments/assets/1c412164-ca35-4e93-8f1c-805ec8625429" />

<img width="546" height="417" alt="Снимок экрана 2026-12-18 194847" src="https://github.com/user-attachments/assets/71fed0bb-4b3b-406a-b2f1-51b9d020fb38" />
<img width="593" height="104" alt="Снимок экрана 2026-12-18 194830" src="https://github.com/user-attachments/assets/bccb752b-7cc4-41fd-b785-c21add1b6191" />

2. Обеспечение безопасности системы
2.1. Настройка автоматических обновлений безопасности

Устанавливаем и настраиваем пакет unattended-upgrades:

    sudo apt install unattended-upgrades -y
    sudo dpkg-reconfigure --priority=low unattended-upgrades

<img width="1218" height="504" alt="Снимок экрана 2026-12-18 195131" src="https://github.com/user-attachments/assets/2f44fb76-353b-4e13-b133-8452f6418c04" />

В результате создаётся файл `/etc/apt/apt.conf.d/20auto-upgrades`.

2.2. Установка и настройка fail2ban

Устанавливаем fail2ban для защиты от брутфорс-атак:

    sudo apt install fail2ban -y
    sudo systemctl enable fail2ban
    sudo systemctl start fail2ban

Создаём локальную конфигурацию:

    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
    sudo nano /etc/fail2ban/jail.local

В файле jail.local убеждаемся, что включена защита SSH:

    [sshd]
    enabled = true
    port = ssh
    maxretry = 3
    bantime = 1h

Перезапускаем сервис и проверяем статус:

    sudo systemctl restart fail2ban
    sudo fail2ban-client status sshd

<img width="505" height="174" alt="Снимок экрана 2026-12-18 200054" src="https://github.com/user-attachments/assets/a67c90e1-ec88-4086-9d68-b66e44029a26" />

3. Управление файловыми системами

3.1. Создание и подключение нового виртуального диска

В настройках VirtualBox добавляем новый виртуальный диск. После запуска ВМ проверяем, что диск виден:

<img width="401" height="170" alt="Снимок экрана 2026-12-18 200804" src="https://github.com/user-attachments/assets/4bda9a7a-c286-4425-8843-c9b02cc40b8e" />

3.2. Форматирование в ext4 и монтирование

Форматируем диск в ext4 и монтируем в /mnt/storage и проверяем монтирование:

<img width="581" height="361" alt="Снимок экрана 2026-12-18 201348" src="https://github.com/user-attachments/assets/48374687-5c0e-43b9-a0fb-1ec5c260eaef" />

3.3. Автоматическое монтирование при загрузке

Получаем UUID диска и добавляем запись в /etc/fstab:

    sudo blkid /dev/sdb
    sudo nano /etc/fstab

Добавляем строку:

UUID=<ваш-UUID> /mnt/storage ext4 defaults 0 2

<img width="1226" height="345" alt="Снимок экрана 2026-12-18 201821" src="https://github.com/user-attachments/assets/568cd714-9b50-49d0-bd80-8089603b01c0" />

Проверяем корректность fstab:

    sudo mount -a

4. Мониторинг дискового пространства

4.1. Анализ использования диска

Используем команды du, df, lsblk, fdisk:

<img width="354" height="50" alt="Снимок экрана 2026-12-18 202217" src="https://github.com/user-attachments/assets/b036a6a5-53b8-40fd-9c59-790ab3af827d" />

<img width="724" height="229" alt="Снимок экрана 2026-12-18 202115" src="https://github.com/user-attachments/assets/c3951e79-f534-4e12-bd59-a45ee995b316" />

<img width="405" height="171" alt="Снимок экрана 2026-12-18 202306" src="https://github.com/user-attachments/assets/13a19c9f-8805-4c64-8fbc-ab1e16cd8b8c" />

<img width="657" height="406" alt="Снимок экрана 2026-12-18 202338" src="https://github.com/user-attachments/assets/7e256560-6ff0-49b4-9f37-ff6b360dd7a5" />

4.2. Автоматическое оповещение при достижении 80% использования

Создаём скрипт /usr/local/bin/disk_check.sh:

    sudo nano /usr/local/bin/disk_check.sh

Содержимое скрипта:

<img width="1229" height="413" alt="Снимок экрана 2026-12-18 202720" src="https://github.com/user-attachments/assets/7faf1434-17e4-4251-a0b9-4d99dcf6db2a" />

Делаем скрипт исполняемым:

    sudo chmod +x /usr/local/bin/disk_check.sh

Добавляем задание в cron (проверка каждый час):

    sudo crontab -e

Добавляем строку:

    0 * * * * /usr/local/bin/disk_check.sh

<img width="1228" height="421" alt="Снимок экрана 2026-12-18 215124" src="https://github.com/user-attachments/assets/56aef49a-cb0e-4bc5-91a6-bd76f1ee5fb1" />

Вывод

В ходе выполнения блока 4 настроен файрвол UFW с разрешёнными портами SSH и HTTP/HTTPS, проверены правила iptables. 
Настроены автоматические обновления безопасности через unattended-upgrades и защита от брутфорс-атак с помощью fail2ban. 
Создан и подключён новый виртуальный диск, отформатированный в ext4 и смонтированный в /mnt/storage с автоматическим монтированием через /etc/fstab. 
Освоены команды мониторинга дискового пространства (df, du, lsblk, fdisk), а также настроено автоматическое оповещение при достижении 80% использования диска через скрипт и cron. Цель работы достигнута.
