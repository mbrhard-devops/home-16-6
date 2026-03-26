# Домашнее задание к занятию 16.6 "`Оркестрация кластером Docker контейнеров на примере Docker Swarm`" - `Маховский Виктор`

#### Это задание для самостоятельной отработки навыков и не предполагает обратной связи от преподавателя. Его выполнение не влияет на завершение модуля. Но мы рекомендуем его выполнить, чтобы закрепить полученные знания. Все вопросы, возникающие в процессе выполнения заданий, пишите в раздел "Вопросы по заданиям" в личном кабинете.

---

## Важно

**Перед началом работы над заданием изучите [Инструкцию по экономии облачных ресурсов](https://github.com/netology-code/devops-materials/blob/master/cloudwork.MD).**
Перед отправкой работы на проверку удаляйте неиспользуемые ресурсы.
Это нужно, чтобы не расходовать средства, полученные в результате использования промокода.
Подробные рекомендации [здесь](https://github.com/netology-code/virt-homeworks/blob/virt-11/r/README.md).

[Ссылки для установки открытого ПО](https://github.com/netology-code/devops-materials/blob/master/README.md).

---

## Задача 1

Создайте ваш первый Docker Swarm-кластер в Яндекс Облаке.
Документация swarm: https://docs.docker.com/engine/reference/commandline/swarm_init/
1. Создайте 3 облачные виртуальные машины в одной сети.
2. Установите docker на каждую ВМ.
3. Создайте swarm-кластер из 1 мастера и 2-х рабочих нод.

4. Проверьте список нод командой:
```
docker node ls
```


### Ответ:

1. Установка Docker Engine на Ubuntu
```
Для установки докера потребуется дополнительно загрузить 4 пакета, а именно:
•	curl — необходим для работы с веб-ресурсами;
•	software-properties-common — пакет для управления ПО с помощью скриптов;
•	ca-certificates — содержит информацию о центрах сертификации;
•	apt-transport-https — необходим для передачи данных по протоколу HTTPS.

# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Для запуск без root
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# Проверяем
docker --version
docker compose version

```

2. Создаем 3 виртуальные машины в одной сети
```
curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash
yc init
yc config list

yc vpc network list
yc vpc subnet list
yc vpc security-group list


# Создаём сеть
yc vpc network create \
  --name swarm-net \
  --description "Home - Docker Swarm cluster"

# Создаём подсеть 
yc vpc subnet create \
  --name swarm-subnet \
  --zone ru-central1-a \
  --range 10.0.1.0/24 \
  --network-name swarm-net \
  --description "Home - Subnet Swarm nodes"

# Создаём группу  
yc vpc security-group create \
  --name swarm-sg \
  --network-name swarm-net \
  --description "Docker Swarm SG with egress" \
  --rule direction=ingress,port=22,protocol=tcp,v4-cidrs=0.0.0.0/0 \
  --rule direction=ingress,port=2377,protocol=tcp,v4-cidrs=10.0.1.0/24 \
  --rule direction=ingress,port=7946,protocol=tcp,v4-cidrs=10.0.1.0/24 \
  --rule direction=ingress,port=7946,protocol=udp,v4-cidrs=10.0.1.0/24 \
  --rule direction=ingress,port=4789,protocol=udp,v4-cidrs=10.0.1.0/24 \
  --rule direction=egress,from-port=0,to-port=65535,protocol=tcp,v4-cidrs=0.0.0.0/0 \
  --rule direction=egress,from-port=0,to-port=65535,protocol=udp,v4-cidrs=0.0.0.0/0 \
  --rule direction=egress,protocol=icmp,v4-cidrs=0.0.0.0/0  
  
  
yc compute image list

# Задаем переменные
# ID подсети
SUBNET_ID=$(yc vpc subnet list --format json | jq -r '.[] | select(.name=="swarm-subnet") | .id')

# ID группы безопасности  
SG_ID=$(yc vpc security-group list --format json | jq -r '.[] | select(.name=="swarm-sg") | .id')

# Образ и ключ
IMAGE_ID=fd805090je9atk2b9jon
SSH_KEY="ubuntu:$(cat ~/.ssh/id_ed25519.pub)"

# Проверка
echo "SUBNET_ID=$SUBNET_ID"
echo "SG_ID=$SG_ID"

# Менеджер
yc compute instance create \
  --name swarm-manager \
  --zone ru-central1-a \
  --platform standard-v3 \
  --cores 2 --memory 4GB --core-fraction 20 \
  --create-disk type=network-hdd,size=20GB,image-id=$IMAGE_ID \
  --network-interface subnet-id=$SUBNET_ID,nat-ip-version=ipv4,security-group-ids=$SG_ID \
  --metadata ssh-keys="$SSH_KEY" \
  --hostname swarm-manager

# Worker 1
yc compute instance create \
  --name swarm-worker-1 \
  --zone ru-central1-a \
  --platform standard-v3 \
  --cores 2 --memory 4GB --core-fraction 20 \
  --create-disk type=network-hdd,size=20GB,image-id=$IMAGE_ID \
  --network-interface subnet-id=$SUBNET_ID,nat-ip-version=ipv4,security-group-ids=$SG_ID \
  --metadata ssh-keys="$SSH_KEY" \
  --hostname swarm-worker-1

# Worker 2
yc compute instance create \
  --name swarm-worker-2 \
  --zone ru-central1-a \
  --platform standard-v3 \
  --cores 2 --memory 4GB --core-fraction 20 \
  --create-disk type=network-hdd,size=20GB,image-id=$IMAGE_ID \
  --network-interface subnet-id=$SUBNET_ID,nat-ip-version=ipv4,security-group-ids=$SG_ID \
  --metadata ssh-keys="$SSH_KEY" \
  --hostname swarm-worker-2


# Проверяем
yc compute instance list


ssh -i ~/.ssh/id_ed25519 ubuntu@158.160.118.80
ssh -i ~/.ssh/id_ed25519 ubuntu@158.160.122.27
ssh -i ~/.ssh/id_ed25519 ubuntu@89.169.136.185
```

![docker-swarm-task 1-1](img/HW-16-6-1-1.png)
![docker-swarm-task 1-2](img/HW-16-6-1-2.png)

3. Создаем swarm-кластер
```
ssh -i ~/.ssh/id_ed25519 ubuntu@158.160.118.80
### На ВМ swarm-manager
# Получаем внутренний IP
MANAGER_IP=$(hostname -I | awk '{print $1}')
echo "Manager Internal IP: $MANAGER_IP"

# Инициализируем Swarm
docker swarm init --advertise-addr $MANAGER_IP

docker swarm join-token worker

Результат
-> docker swarm join --token SWMTKN-1-5gd9j8nsytiejgi6dhwhu8o92htpj5d6ufm34hpj4gjl47ho4d-00krm925hvvse5pmqjg6pmld9 10.0.1.26:2377


# Присоединяем другие машины
ssh -i ~/.ssh/id_ed25519 ubuntu@158.160.122.27
### На ВМ swarm-worker-1
docker swarm join --token SWMTKN-1-5gd9j8nsytiejgi6dhwhu8o92htpj5d6ufm34hpj4gjl47ho4d-00krm925hvvse5pmqjg6pmld9 10.0.1.26:2377

ssh -i ~/.ssh/id_ed25519 ubuntu@89.169.136.185
### На ВМ swarm-worker-2
docker swarm join --token SWMTKN-1-5gd9j8nsytiejgi6dhwhu8o92htpj5d6ufm34hpj4gjl47ho4d-00krm925hvvse5pmqjg6pmld9 10.0.1.26:2377


### На ВМ swarm-manager
# Проверяем
docker node ls
```

![docker-swarm-task 1-3](img/HW-16-6-1-3.png)

4. Удаление
```
yc compute instance delete swarm-manager --async
yc compute instance delete swarm-worker-1 --async
yc compute instance delete swarm-worker-2 --async

yc vpc security-group delete swarm-sg
yc vpc subnet delete swarm-subnet
yc vpc network delete swarm-net
```

---

## Задача 2 (*) (необязательное задание *).
Задеплойте ваш python-fork из предыдущего ДЗ(05-virt-04-docker-in-practice) в получившийся кластер.
Удалите стенд.


## Задача 3 (*)
Если вы уже знакомы с terraform и ansible - повторите практику по примеру лекции "Развертывание стека микросервисов в Docker Swarm кластере". Попробуйте улучшить пайплайн, запустив ansible через terraform с динамическим инвентарем.

Проверьте доступность grafana.

Иначе вернитесь к выполнению задания после прохождения модулей "terraform" и "ansible".

---


