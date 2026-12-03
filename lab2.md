Лабораторная работа № 2. Управление пользователями, группами и правами доступа в Linux

ФИО студента: Локтионов Данила Алексеевич
1. Создание пользователей и групп

1.1. Создание пользователей

С помощью  adduser созданы три новых пользователя: admin, user1 и user2. При создании для всех пользователей заданы пароли.

<img width="560" height="262" alt="Снимок экрана 2026-12-03 192930" src="https://github.com/user-attachments/assets/3f15416e-0cc4-4a6a-8eaf-dfdd6f26f69e" />
<img width="485" height="115" alt="Снимок экрана 2026-12-03 193048" src="https://github.com/user-attachments/assets/c52278db-7d20-4e8b-8021-dce1e0738279" />
<img width="507" height="243" alt="Снимок экрана 2026-12-03 193503" src="https://github.com/user-attachments/assets/1d8a5212-5405-4822-9bbe-371e3a23a850" />

1.2. Создание групп и добавление пользователей

Созданы две группы developers и testers с помощью команды groupadd. Далее пользователи распределены по группам с помощью usermod -aG: пользователь admin добавлен в группу developers, а user1 и user2  в группу testers.

<img width="434" height="120" alt="Снимок экрана 2026-12-03 193847" src="https://github.com/user-attachments/assets/fb61c935-371e-4667-b854-0293b071165c" />

Проверка состава созданных групп выполнена командой getent:

<img width="343" height="75" alt="Снимок экрана 2026-12-03 194058" src="https://github.com/user-attachments/assets/71077fa2-8e6e-4a62-8e52-3a59c6032758" />


2. Настройка прав доступа

2.1. Создание каталогов

В домашнем каталоге пользователя admin созданы подкаталоги /home/admin/data и /home/admin/logs:

<img width="414" height="61" alt="Снимок экрана 2026-12-03 200917" src="https://github.com/user-attachments/assets/2832771a-ebe9-46a5-932b-cc1ebc53892b" />

2.2. Настройка владельцев и прав доступа

Пользователь admin должен иметь права на редактирование файлов в каталоге data (права 700 - полный доступ только владельцу admin), 
а группа developers должна иметь права на чтение и запись в каталог logs (права 770 - полный доступ владельцу admin и группе developers).

<img width="502" height="42" alt="Снимок экрана 2026-12-03 201151" src="https://github.com/user-attachments/assets/975a8bf9-54b1-4cd8-8236-da3632a9e5e5" />
<img width="536" height="41" alt="Снимок экрана 2026-12-03 201254" src="https://github.com/user-attachments/assets/a891ca3e-c50b-4efe-a017-15b4e0b07719" />

Проверка назначенных прав доступа показала:

<img width="591" height="60" alt="Снимок экрана 2026-12-03 201408" src="https://github.com/user-attachments/assets/72531e07-ef78-4dfb-b1b4-1cfc184488b5" />

3. Изучение команд для работы с пользователями

3.1. Основные команды
| Команда | Назначение | Пример использования |
| --- | --- | --- |
| `useradd` | Создание новой учётной записи пользователя | `sudo useradd -m test` |
| `usermod` | Изменение параметров существующего пользователя | `sudo usermod -aG testers test` |
| `groupadd` | Создание новой группы пользователей | `sudo groupadd developers` |
| `passwd` | Установка или изменение пароля, блокировка/разблокировка | `sudo passwd user1` |
| `chown` | Изменение владельца и группы файла или каталога | `sudo chown admin:developers /home/admin/logs` |
| `chmod` | Изменение прав доступа к файлу или каталогу | `sudo chmod 770 /home/admin/logs` |

3.2. Изменение пароля пользователя user1

Для смены пароля пользователя user1 выполнена команда passwd:

<img width="343" height="77" alt="Снимок экрана 2026-12-03 201528" src="https://github.com/user-attachments/assets/f75f87b9-1836-4ee8-b0fc-0a9df605b8c5" />

3.3. Блокировка учётной записи пользователя user2

Для блокировки учётной записи пользователя user2 использована команда usermod -L, после чего выполнена попытка входа под этим пользователем (su - user2), завершившаяся ошибкой аутентификации:

<img width="326" height="75" alt="Снимок экрана 2026-12-03 201648" src="https://github.com/user-attachments/assets/56271db4-42bb-4347-90c8-2129ceb03c21" />

4. Мониторинг активности пользователей

Для отслеживания активных сессий и истории входов в систему используются три основные утилиты:
| Команда | Назначение | 
| --- | --- |
| `who` | Показывает список пользователей, вошедших в систему в данный момент, их терминалы (`tty`/`pts`), время входа и IP-адрес хоста. | 
| `w` | Показывает, кто находится в системе, чем именно занят каждый пользователь (текущий процесс), время простоя (`IDLE`) и нагрузку на систему (`load average`). | 
| `last` | Выводит историю входов и выходов пользователей (из файла `/var/log/wtmp` / `wtmpdb`), включая перезагрузки системы и длительность сессий. | 

Выполнение команд who и w в терминале показало активную SSH-сессию, просмотр последних 10 записей истории входов и перезагрузок системы выполнен командой last -n 10:

<img width="679" height="442" alt="Снимок экрана 2026-12-03 201805" src="https://github.com/user-attachments/assets/7fbc9cef-e01c-496a-a068-33d5f0952c61" />


5. Автоматизация управления пользователями

5.1. Подготовка текстового файла со списком пользователей

В каталоге ~/bash_script создан текстовый файл create_users.txt со списком пользователей и групп в формате пользователь:группа.

<img width="1280" height="800" alt="VirtualBox_home1_03_12_2026_20_35_12" src="https://github.com/user-attachments/assets/5ab6b126-ae42-4831-a2b9-fcc40acc7c1c" />

5.2. Создание и запуск bash-скрипта

Создан скрипт create_user, который запрашивает имя входного файла, проверяет его существование, построчно считывает пары username:group,
создаёт группу и создаёт пользователя с домашним каталогом и добавлением в указанную группу.


    #!/bin/bash
    # Скрипт create_user.sh
    if [ "$EUID" -ne 0 ]; then
      echo "Запустите скрипт с правами root (sudo)."
      exit 1
    fi

    read -p "Введите имя файла: " FILE
    if [ ! -f "$FILE" ]; then
      echo "Файл $FILE не найден!"
      exit 1
    fi

    while IFS=':' read -r username groupname; do
    if [ -z "$username" ]; then continue; fi
    if ! getent group "$groupname" > /dev/null; then
        groupadd "$groupname"
        echo "Группа $groupname создана."
    fi
    if ! id "$username" &>/dev/null; then
        useradd -m -s /bin/bash -G "$groupname" "$username"
        echo "Пользователь $username создан."
    else
        echo "Пользователь $username уже существует."
    fi
    done < "$FILE"

После выполнения скрипта проверено наличие созданных пользователей  и обновлённый состав групп developers и testers:

<img width="629" height="250" alt="Снимок экрана 2026-12-03 204406" src="https://github.com/user-attachments/assets/42d5ae8f-76df-4e08-98ed-d338b3e7032b" />

Вывод

В ходе лабораторной работы освоены базовые инструменты администрирования пользователей и групп в Debian (adduser, useradd, groupadd, usermod, passwd).
Созданы пользователи admin, user1, user2 и группы developers, testers с распределением участников.
Настроены права доступа для каталогов /home/admin/data (700, только admin) и /home/admin/logs (770, admin и группа developers) с использованием chown и chmod.
Выполнены смена пароля для user1 и блокировка учётной записи user2 с проверкой через su. Изучены команды мониторинга активности пользователей (who, w, last)
и разработан bash-скрипт create_user для автоматического создания пользователей и групп из текстового файла create_users.txt. 
