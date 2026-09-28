# XKeen UI CSQTT

Панель для KeeneticOS с Entware и [XKeen](https://github.com/jameszeroX/XKeen). Это версия **Fikisq/xkeen-csqtt** с маршрутизацией Xray, CSQTT, WDTT Plus и nfqws2 · zapret2.

## Установка

Сейчас опубликована [пробная сборка ARM64](https://github.com/Fikisq/xkeen-csqtt/releases). Сборок MIPS пока нет. На роутере уже должны работать Entware и XKeen.

Подключитесь по SSH и выполните:

```sh
mkdir -p /opt/tmp
curl -fsSL https://raw.githubusercontent.com/Fikisq/xkeen-csqtt/main/setup.sh -o /opt/tmp/xkeen-ui-setup.sh
sh /opt/tmp/xkeen-ui-setup.sh
```

Выберите **1 — установить**. Откройте `http://IP-роутера:1000`. Для обновления запустите тот же скрипт и выберите **2 — обновить**. Установщик скачивает релиз **этого** репозитория и сверяет SHA-256.

Команда установки исходного XKeen UI загружает другую панель. Команда `xkeen-ui setup` также может указывать на исходный установщик.

## После установки

1. Включите пароль через **Настройки → Авторизация**. По умолчанию вход без пароля.
2. Проверьте Xray или Mihomo в **Управлении ядром**.
3. Добавьте подписку, выберите выход в **Маршрутизации** и нажмите **Сохранить и применить**.
4. Для nfqws2 нажмите **Управление ядром → nfqws2 → Подключить к Xray**. Это кратко перезапустит Xray. Затем nfqws2 можно выбирать для общей или выборочной маршрутизации.

CSQTT и WDTT Plus устанавливаются отдельно кнопкой **Установить** в управлении ядром. Им нужны совместимые серверы и настройки подключения. После удаления их можно восстановить из [релиза этого репозитория](https://github.com/Fikisq/xkeen-csqtt/releases). Без доступа к GitHub повторная загрузка недоступна.

## Подробнее

- [Пошаговое руководство](Guide)
- [Частые вопросы](FAQ)
- [README проекта](https://github.com/Fikisq/xkeen-csqtt#readme)
- [Релизы](https://github.com/Fikisq/xkeen-csqtt/releases)
