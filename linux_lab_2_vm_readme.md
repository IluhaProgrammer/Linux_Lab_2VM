#  Linux\_Lab\_2VM

Учебный проект по настройке NAT и правил фильтрации трафика с использованием `nftables` на двух виртуальных машинах (сервер + клиент).\
Сервер выступает в роли маршрутизатора и обеспечивает доступ клиентской ВМ в интернет через NAT.

---

## 🧩 Схема сети

```
┌─────────────┐        ┌─────────────────┐
│   Client    │  →     │     Server      │
│ 192.168.15.100        │ 192.168.15.1 (LAN)
│                     │ 192.168.174.131 (WAN)
└─────────────┘        └─────────────────┘
                          │
                          ↓
                      Интернет
```

---

## ⚙️ IP-конфигурация

| Роль         | IP-адрес          | Интерфейс | Описание               |
| ------------ | ----------------- | --------- | ---------------------- |
| Сервер (WAN) | 192.168.174.131   | ens33     | Доступ во внешнюю сеть |
| Сервер (LAN) | 192.168.15.1      | ens37     | Локальная сеть / шлюз  |
| Клиент       | 192.168.15.100    | ens33     | Рабочая машина         |
| DNS клиента  | 8.8.8.8 / 1.1.1.1 |           | Публичные DNS          |

---

## 🔥 Правила nftables (разбивка на блоки)

### 1️⃣ NAT (SNAT)

```bash
table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100;
        oifname "ens33" ip saddr 192.168.15.0/24 snat to 192.168.174.131
    }
}
```

### 2️⃣ FORWARD

```bash
table ip filter {
    chain forward {
        type filter hook forward priority 0;
        iifname "ens37" oifname "ens33" accept
        iifname "ens33" oifname "ens37" ct state established,related accept
    }
}
```

### 3️⃣ (опц.) DROP по умолчанию

```bash
chain forward {
    policy drop;
}
```

### ✅ Проверка работоспособности

На клиенте:

```bash
ping 192.168.50.1         # Проверка шлюза
ping 8.8.8.8              # Проверка выхода в интернет
ping google.com           # Проверка DNS
```

На сервере анализ трафика:

```bash
tcpdump -i ens37 icmp      # Трафик от клиента
tcpdump -i ens33 icmp      # NAT'нутый трафик
```

---

## 🔧 Troubleshooting

| Симптом                             | Возможная причина       | Решение                           |
| ----------------------------------- | ----------------------- | --------------------------------- |
| Клиент пингует шлюз, но не интернет | Нет SNAT                | `nft list ruleset`                |
| Есть пинг 8.8.8.8 но не google.com  | DNS проблема            | Проверить `/etc/resolv.conf`      |
| Нет трафика на tcpdump              | `ip_forward` не включён | `sysctl -w net.ipv4.ip_forward=1` |
| Правила слетают после reboot        | Нет persist             | `systemctl enable nftables`       |

---

## 🚀 Передача файлов (scp)

```bash
scp archive.tar user@192.168.174.131:/home/user/
```

---

## 🧠 Полезные команды

```bash
nft list ruleset
sysctl net.ipv4.ip_forward
ip route show
```

---

## 🧑‍💻 Автор

Проект выполнен в рамках учебной работы по сетям и брандмауэру в Linux (nftables).

Выполнил Рябинин Илья студент колледжа КАИТ 20

