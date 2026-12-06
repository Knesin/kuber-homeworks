# Домашнее задание к занятию «Установка Kubernetes» - Максим Клочек

### Цель задания

Установить кластер K8s.

### Чеклист готовности к домашнему заданию

1. Развёрнутые ВМ с ОС Ubuntu 20.04-lts.


### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Инструкция по установке kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/).
2. [Документация kubespray](https://kubespray.io/).

-----

### Задание 1. Установить кластер k8s с 1 master node

1. Подготовка работы кластера из 5 нод: 1 мастер и 4 рабочие ноды.
2. В качестве CRI — containerd.
3. Запуск etcd производить на мастере.
4. Способ установки выбрать самостоятельно.

## Дополнительные задания (со звёздочкой)

**Настоятельно рекомендуем выполнять все задания под звёздочкой.** Их выполнение поможет глубже разобраться в материале.   
Задания под звёздочкой необязательные к выполнению и не повлияют на получение зачёта по этому домашнему заданию. 

------
## Решение 1

- Будем использовать версию Ubuntu 22.04 LTS, как для последних версий Kubernetes необходима более новая версия ядра
- Конфикурация ВМ [Vagrantfile](./Vagrantfile)
- Плэйбук [playbook.yml](./playbook.yml) при развертывании ВМ отключает swap, настраивает модули ядра, устанавливает пакеты для kubeadm, настраивает containerd, устанавливает kubеadm и выводит информацию о ноде
- Запуск `vagrant up`
  
    ![screen1](img/img1.png)
- Подключаемся к мастеру `vagrant ssh k8s-master` и выполняем запуск
    ```bash
    sudo kubeadm init \
        --apiserver-advertise-address=192.168.56.10 \
        --pod-network-cidr=10.244.0.0/16 \
        --cri-socket=unix:///var/run/containerd/containerd.sock
    ```

    ![screen2](img/img2.png)
- Выполняем команды для начала использования кластера

    ![screen3](img/img3.png)
- На воркерах  `vagrant ssh k8s-worker-*` выполняем подключение к мастеру
    ```bash
    sudo kubeadm join 192.168.56.10:6443 --token 0kardc.uwyclj3n9ac0eedc \
            --discovery-token-ca-cert-hash sha256:e61cc5d64cdece7a333eec9327b24ea21721527cde4948b33872f293951d6447
    ```

    ![screen4](img/img4.png)
- Проверка `kubectl get nodes`

    ![screen5](img/img5.png)
- Установка плагина Flanel
     ```bash
     kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
     ```

     ![screen6](img/img6.png)
- Повторная проверка `kubectl get nodes`

    ![screen7](img/img7.png)
---
### Задание 2*. Установить HA кластер

1. Установить кластер в режиме HA.
2. Использовать нечётное количество Master-node.
3. Для cluster ip использовать keepalived или другой способ.

### Правила приёма работы

1. Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl get nodes`, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.