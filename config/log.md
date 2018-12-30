# Конфигурация модуля журналирования

Модуль конфигурируется отдельно для каждой из программ в специальной секции конфигурационного файла `<Log> … </Log>`. 

## Параметры конфигурации

В конфигурационном файле внутри секции `<Log> … </Log>` указывается следующие параметры:

* `WriteToConsole` – флаг разрешения вывода сообщений на терминал.
* `LogLevel` – минимальный уровень сообщений.
* `LogDir` – директория на диске для хранения файлов журналов.
* `LogFile`, `StatsFile`, `QueueStatsFile` – названия файлов журналов.

## Пример

```XML
<Log WriteToConsole="true" LogLevel="DEBUG">
  <LogFile>serverLog.txt</LogFile>
  <StatsFile>serverStats.csv</StatsFile>
  <QueueStatsFile>serverQueue.csv</QueueStatsFile>
  <LogDir />
</Log>

```