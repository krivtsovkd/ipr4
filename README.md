Кривцов Кирилл Денисович дз 4 на 6 баллов, terraform бонусов 0

шаг 1 (4б):
зарегистрировался, открыл консоль

![screenshot1](login.png)

шаг 2 (6б):

создал сеть net2, в ней подсеть subnet2 `10.0.0.0/24`

внутренний адрес `10.0.0.16`, внешний `51.250.41.196`

результат выполнения команд:

```sh
$ ssh admin1@51.250.41.196
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec 13 11:39:12 UTC 2026

  System load:  0.27               Processes:             110
  Usage of /:   13.0% of 18.75GB   Users logged in:       0
  Memory usage: 11%                IPv4 address for eth0: 10.0.0.16
  Swap usage:   0%


Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

admin1@compute-vm-2-2-20-hdd-1797160397682:~$ hostname
compute-vm-2-2-20-hdd-1797160397682
admin1@compute-vm-2-2-20-hdd-1797160397682:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.0.0.16/24 metric 100 fe80::d20d:33ff:fe55:8980/64
```

скриншоты:

![screenshot2](vm1.png)
![screenshot2](nets.png)
