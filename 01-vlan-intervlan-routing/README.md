# Lab 01: Inter-VLAN Routing (SVI & Router-on-a-Stick) with Static Routing

## Topologiya
![Network Topology](./topology.png)

## Labın Məqsədi
Bu laboratoriyada iki fərqli şəbəkə seqmenti arasında həm **Multilayer Switch (SVI)**, həm də **Router-on-a-Stick** üsulu ilə Inter-VLAN marşrutlama qurulmuş və iki tərəf arasında **Static Routing** vasitəsilə tam əlaqə təmin edilmişdir.

## Şəbəkə və VLAN Planı
| VLAN / Seqment | Şəbəkə Ünvanı | Subnet Mask | Default Gateway | Marşrutlama Cihazı |
| :--- | :--- | :--- | :--- | :--- |
| VLAN 10 | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | Router (`2911`) |
| VLAN 20 | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` | Router (`2911`) |
| VLAN 30 | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` | Router (`2911`) |
| VLAN 40 | `192.168.40.0/24` | `255.255.255.0` | `192.168.40.1` | CORE (`3650-24PS`) |
| VLAN 50 | `192.168.50.0/24` | `255.255.255.0` | `192.168.50.1` | CORE (`3650-24PS`) |
| VLAN 60 (Transit) | `10.40.40.0/30` | `255.255.255.252` | `.1` (Router) / `.2` (CORE) | Point-to-Point Link |

## Konfiqurasiya Faylları
* [Multilayer Switch0 (CORE) Config](./configs/Multilayer%20Switch0_running-config.txt)
* [Router0 Config](./configs/Router0_running-config.txt)
* [Switch0 Config](./configs/Switch0_running-config.txt)
* [Switch1 Config](./configs/Switch1_running-config.txt)
