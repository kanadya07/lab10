# Отчет по лабораторной работе №10

## Тема работы

Изучение Vagrant.

## Цель работы

Познакомиться с созданием и настройкой виртуальной среды разработки через
Vagrant.

## Ход работы

### 1. Подготовка репозитория

Для лабораторной работы был создан отдельный репозиторий `lab10`.

```bash
git init
git remote add origin https://github.com/kanadya07/lab10.git
```

### 2. Создание Vagrantfile

Дальше был создан файл `Vagrantfile`. В нем описана виртуальная машина на базе
Ubuntu, настройки VirtualBox и provision-скрипт.

### 3. Provision-скрипт

В provision-скрипте устанавливается Docker, скачивается образ
`fastide/ubuntu:19.04` и создается пользователь `developer`.

### 4. Синхронизируемая папка

Для обмена файлами между основной системой и виртуальной машиной была создана
папка `shared`.

```bash
mkdir shared
```

В `Vagrantfile` она подключается так:

```ruby
config.vm.synced_folder("shared", "/vagrant", type: "rsync")
```

### 5. Проверка

Для проверки конфигурации используются команды:

```bash
vagrant validate
vagrant status
vagrant up
vagrant ssh
vagrant snapshot list
vagrant snapshot push
vagrant halt
vagrant snapshot pop
```

## Что находится в репозитории

1. `TASK.md`
2. `REPORT.md`
3. `Vagrantfile`
4. `shared/.gitkeep`

## Вывод

Во время выполнения этой лабораторной работы я познакомилась с Vagrant и
поняла, как можно описывать виртуальную машину в виде конфигурационного файла.

## Ссылка на репозиторий

https://github.com/kanadya07/lab10
