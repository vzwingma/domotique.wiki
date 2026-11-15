# RaspBee II — ancienne configuration

> **Historique :** cette passerelle GPIO/UART a été retirée le 15/11/2026.
> Le système en service utilise une clé USB ConBee III ; ne pas suivre ces
> anciennes instructions pour une installation actuelle.

Le RaspBee II était monté sur les broches GPIO du Raspberry Pi et utilisait
`/dev/ttyAMA0`. Cette configuration n'est plus active depuis la migration vers
la ConBee III. L'ancien réglage Raspberry Pi OS était :

```ini
# /boot/firmware/config.txt (ancienne configuration uniquement)
[all]
dtoverlay=pi3-disable-bt
enable_uart=1
```

L'image ci-dessous est conservée uniquement comme référence historique.

![Ancienne installation RaspBee II](https://github.com/vzwingma/domotique/wiki/images/raspbee2-on-pinheader.png)

Pour l'installation actuelle, consulter [ConBee III & deCONZ](Raspbee-II-deCONZ)
et [Raspberry Pi](Raspberry-Pi).
