# ПЗ 1.21. Впровадження VPN для топології «мережа-мережа»

Між двома прикордонними маршрутизаторами MikroTik (RouterOS 7.17) побудовано тунель IPsec у режимі tunnel (IKEv2). Обидва боки зібрані в одній лабораторії.

## Топологія

![Топологія](01-topology.jpg)

Рис. 1. Схема лабораторії

| Пристрій | Інтерфейс | Адреса | Призначення |
|---|---|---|---|
| MikroTik | ether4 | 203.0.113.1/30 | зовнішній канал |
| MikroTik | ether2 | 192.168.88.1/24 | локальна мережа 1 |
| VPC | eth0 | 192.168.88.10/24 | хост мережі 1 |
| MikroTik2 | ether1 | 203.0.113.2/30 | зовнішній канал |
| MikroTik2 | ether2 | 192.168.99.1/24 | локальна мережа 2 |
| VPC2 | eth0 | 192.168.99.10/24 | хост мережі 2 |

Winserver і NAT на схемі залишилися з попередньої роботи й у цьому тунелі участі не беруть.

## 1. Налаштування IPsec VPN

Адреси та маршрути:

```
# MikroTik
/ip address add address=203.0.113.1/30 interface=ether4
/ip route add dst-address=192.168.99.0/24 gateway=203.0.113.2

# MikroTik2
/ip address add address=203.0.113.2/30 interface=ether1
/ip address add address=192.168.99.1/24 interface=ether2
/ip route add dst-address=192.168.88.0/24 gateway=203.0.113.1
```

Рис. 2. Адреси та статичні маршрути

IPsec на MikroTik (на MikroTik2 так само, але адреси й мережі поміняні місцями):

```
/ip ipsec profile add name=prof-s2s enc-algorithm=aes-256 hash-algorithm=sha256 \
    dh-group=modp2048 dpd-interval=10s dpd-maximum-failures=3
/ip ipsec proposal add name=prop-s2s enc-algorithms=aes-256-cbc \
    auth-algorithms=sha256 pfs-group=modp2048
/ip ipsec peer add name=peer-r2 address=203.0.113.2/32 local-address=203.0.113.1 \
    profile=prof-s2s exchange-mode=ike2
/ip ipsec identity add peer=peer-r2 auth-method=pre-shared-key secret="********"
/ip ipsec policy add src-address=192.168.88.0/24 dst-address=192.168.99.0/24 \
    tunnel=yes action=encrypt level=require peer=peer-r2 proposal=prop-s2s
```

Рис. 3. Фаза 1 (profile, peer, identity) та фаза 2 (proposal, policy). Спільний ключ приховано

NAT: трафік у тунель не маскується, тому правило `accept` стоїть вище за `masquerade`.

```
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade
/ip firewall nat add chain=srcnat src-address=192.168.88.0/24 \
    dst-address=192.168.99.0/24 action=accept place-before=0

# CHAIN   ACTION      BYTES  PACKETS
0 srcnat  accept        252        3
1 srcnat  masquerade    620        2
```

Рис. 4. Правила NAT та лічильники: трафік між мережами потрапляє в `accept`

## 2. Перевірка тунелю

```
VPC> ping 192.168.99.10
Reply from 192.168.99.10: bytes=56 time=3ms ttl=62
Reply from 192.168.99.10: bytes=56 time=3ms ttl=62
Reply from 192.168.99.10: bytes=56 time=2ms ttl=62
Reply from 192.168.99.10: bytes=56 time=3ms ttl=62
Reply from 192.168.99.10: bytes=56 time=3ms ttl=62

5 packets transmitted, 5 received, 0% packet loss
```

Рис. 5. Ping з мережі 1 до мережі 2

```
VPC2> ping 192.168.88.10
Reply from 192.168.88.10: bytes=56 time=4ms ttl=62
Reply from 192.168.88.10: bytes=56 time=3ms ttl=62
Reply from 192.168.88.10: bytes=56 time=3ms ttl=62
Reply from 192.168.88.10: bytes=56 time=5ms ttl=62
Reply from 192.168.88.10: bytes=56 time=5ms ttl=62

5 packets transmitted, 5 received, 0% packet loss
```

Рис. 6. Ping з мережі 2 до мережі 1

```
[admin@MikroTik] > /ip ipsec active-peers print
# ID           STATE        UPTIME  PH2-TOTAL  REMOTE-ADDRESS
0 203.0.113.2  established  1m33s           1  203.0.113.2
```

Рис. 7. Фаза 1 встановлена

```
[admin@MikroTik] > /ip ipsec installed-sa print
Flags: S - SEEN-TRAFFIC; E - ESP
#    SPI        STATE   SRC-ADDRESS  DST-ADDRESS  AUTH-ALG  ENC-ALG  KEY-SIZE
0 SE 0x2ADE43   mature  203.0.113.2  203.0.113.1  sha256    aes-cbc       256
1 SE 0x85E0BE0  mature  203.0.113.1  203.0.113.2  sha256    aes-cbc       256
```

Рис. 8. Асоціації безпеки фази 2 в обох напрямках

```
[admin@MikroTik2] > /ip ipsec policy print
Flags: T - TEMPLATE; A - ACTIVE; * - DEFAULT
#     PEER     TUN  SRC-ADDRESS      DST-ADDRESS      ACTION   LEVEL
0 T *               ::/0             ::/0
1  A  peer-r1  yes  192.168.99.0/24  192.168.88.0/24  encrypt  require
```

Рис. 9. Політика на другому маршрутизаторі активна

Корисні команди для діагностики: `/ip ipsec statistics print` (усі лічильники помилок дорівнюють 0) та `/system logging add topics=ipsec,debug` (докладний журнал).

Типові проблеми:

| Ознака | Що перевірити |
|---|---|
| Фаза 1 не встановлюється | однаковий ключ, алгоритми profile, адреси peer |
| Фаза 1 є, SA немає | proposal (шифр, хеш, PFS) та дзеркальні мережі в policy |
| Тунель є, ping не проходить | порядок правил NAT, маршрути |

## 3. Стійкість VPN

На обох маршрутизаторах увімкнено DPD (Dead Peer Detection): `dpd-interval=10s`, `dpd-maximum-failures=3`. Якщо сусід перестає відповідати, маршрутизатор виявляє це, прибирає старі асоціації та встановлює тунель заново.

Для резервування каналу можна додати другий зовнішній канал і другий peer. У цій роботі він не будувався.
