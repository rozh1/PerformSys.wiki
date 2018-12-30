# Конфигурация модуля *router*

## Параметры командной строки

1. `--host` – адрес узла balancer или router.
2. `--port` – порт к которому будет осуществлено подключение.

Пример использования параметров командной строки:

```PowerShell
router.exe --host 10.114.20.10 --port 52330
```


## Конфигурационный файл

В конфигурационном файле `routerConfig.xml` программы `router` указывается:

* Секция `<router>` служит для настройки работы программы.
    * Параметр `Port` указывает на порт приема подключения от `server`.
* Секция `<Log>` описывает параметры журналирования и указывает названия файлов журналов.

Пример файла конфигурации:

```XML
<?xml version="1.0" encoding="utf-8"?>
<RouterConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Router Port="3411">
    <RBN Port="3410" Host="localhost"/>
  </Router>
  <Log WriteToConsole="true" LogLevel="DEBUG">
    <LogFile>routerLog.txt</LogFile>
    <StatsFile>routerStats.csv</StatsFile>
    <QueueStatsFile>routerQueue.csv</QueueStatsFile>
    <LogDir />
  </Log>
</RouterConfig>

```