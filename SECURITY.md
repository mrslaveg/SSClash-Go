### [Security] Keenetic: DNS Redirect ignores WAN exclusion due to incorrect iptables rule order

Обнаружил проблему безопасности DNS Redirect на Keenetic Hopper KN-3811, KeeneticOS 5.1.10.

Роутер с публичным IP становится открытым DNS-резолвером и используется для DNS amplification.

Настройки SSClash-Go:

```ini
INTERFACE_MODE=exclude
AUTO_DETECT_LAN=true
AUTO_DETECT_WAN=true
DETECTED_LAN=br0
DETECTED_WAN=eth3
EXCLUDED_INTERFACES=eth3
ENABLE_DNS_UPSTREAM=false
ENABLE_DNS_REDIRECT=true
```

После явного добавления WAN в исключения и применения настроек получаем следующий порядок правил в `nat PREROUTING`:

```text
1 CLASH_REDIRECT
2 REDIRECT tcp dpt:53 redir ports 7874
3 REDIRECT udp dpt:53 redir ports 7874
4 RETURN tcp eth3 dpt:53
5 RETURN udp eth3 dpt:53
```

Правила исключения WAN создаются после глобальных правил REDIRECT, вследствие чего не срабатывают.

При автоматическом определении WAN без ручного исключения правила RETURN вообще отсутствуют.

Проблема подтверждена через tcpdump: входящие DNS-запросы ANY к wisc.edu размером 65 байт приводят к отправке крупных фрагментированных DNS-ответов в интернет.

Временное решение — DROP входящих TCP/UDP запросов на порты 53 и 7874 в mangle PREROUTING на интерфейсе eth3. Блокировка успешно проверена.

Необходимо:

- Учитывать автоматически определённый WAN при создании DNS Redirect.
- Исправить порядок правил при ручном исключении интерфейсов.
- Исключить прямой доступ к DNS-порту Mihomo со стороны WAN.
- Проверить аналогичное поведение на OpenWrt.

Готов предоставить полные дампы iptables и tcpdump, а также протестировать исправление на Keenetic и OpenWrt.
