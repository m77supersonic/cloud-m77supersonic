# Практическая работа в Yandex Cloud

Тарасова Софья Евгеньевна 262  
Ожидаемое количество баллов: 8  
Ожидаемые Terraform-бонусы: 0

## Конфигурация

Облачная платформа: Yandex Cloud  
Облачная сеть: `traktor`  
Подсеть: `traktor-74`  
CIDR подсети: `10.74.74.0/24`  
Зона доступности: `ru-central1-a`  
Виртуальная машина 1: `karpovich`  
Внутренний IP karpovich: `10.74.74.8`  
Виртуальная машина 2: `shabanov`  
Внутренний IP shabanov: `10.74.74.4`  
Операционная система: Ubuntu  
Веб-сервер: Nginx  
Порт веб-серверов: TCP 80  
Балансировщик: `traktor-balancer`  
Публичный IP балансировщика: `89.169.155.105`  
Целевая группа: `traktor-group`  
Порт backend: 80

## 4 балла — зарегистрироваться в облаке

**Консоль Yandex Cloud после входа.**

![Сетевые параметры виртуальной машины](images/12.webp)

## 6 баллов — создать ВМ и сеть

### Создание собственной виртуальной сети

В Yandex Virtual Private Cloud создана облачная сеть `traktor`.

![Обзор сети](images/01-network.webp)

### Создание подсети

Создана подсеть `traktor-74` с диапазоном `10.74.74.0/24`.

![Подсеть](images/02-subnet.webp)

### Создание Linux-ВМ и подключение к подсети

Создана виртуальная машина `karpovich` с ОС Ubuntu. ВМ подключена к сети `traktor` через подсеть `traktor-74`.

![Виртуальная машина](images/03-vm-running.webp)

![Сетевой интерфейс](images/04-vm-network.webp)

### Подключение по SSH

Выполнены команды:

```bash
hostname
ip -brief address
```

![Результат команд](images/05-ssh-commands.webp)

## 8 баллов — ВМ за балансировщиком

Создан внешний балансировщик `traktor-balancer` с публичным IP-адресом `89.169.155.105`. Настроен слушатель на порту 80. В целевую группу `traktor-group` добавлены обе виртуальные машины.

### Проверка состояния целевой группы

Обе виртуальные машины отображались со статусом `Healthy`.

![Целевая группа](images/04-target-group.webp)

![Обе ВМ Healthy](images/05-healthy.webp)

### Распределение запросов между двумя ВМ

Выполнена серия HTTP-запросов к балансировщику:

```bash
for i in {1..74}; do
    curl --max-time 5 http://89.169.155.105
done
```

Получены ответы от обоих веб-серверов.

![Ответы от karpovich и shabanov](images/06-balancing.webp)

### Отказ одного HTTP-сервиса

На ВМ `karpovich` остановлена служба Nginx:

```bash
sudo systemctl stop nginx
sudo systemctl is-active nginx
```

![Остановка Nginx](images/07-stop-nginx.webp)

После срабатывания health checks ВМ `karpovich` получила статус `Unhealthy`, а `shabanov` осталась `Healthy`.

![Результат health checks](images/08-unhealthy.webp)

При повторной серии запросов к балансировщику ответы поступали только от `shabanov`.

![Ответы оставшейся ВМ](images/09-failover.webp)
