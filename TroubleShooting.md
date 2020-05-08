## 目次
* [DurableFunctionインスタンスが「Running」状態から更新されない](https://github.com/tomosugi00/sanmokunarabe/wiki/TroubleShooting/_edit#durablefunction%E3%82%A4%E3%83%B3%E3%82%B9%E3%82%BF%E3%83%B3%E3%82%B9%E3%81%8Crunning%E7%8A%B6%E6%85%8B%E3%81%8B%E3%82%89%E6%9B%B4%E6%96%B0%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84)

## DurableFunctionインスタンスが「Running」状態から更新されない
### 概要
以下のDurableFunctionインスタンスのステータスが「Running」状態から更新されない
* CalendarLoopUpdateOrchestration
* CalendarPushUpdateOrchestration
* CalendarSubscriptionOrchestration

### 解決策
* AdvancedRESTclient等を使って
[Purge single instance history](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-http-api#purge-single-instance-history)
を実行する。

※Functions ランタイムバージョン 1.x の場合
|項目名|値|
|:--|:--|
|RequestLine|DELETE /admin/extensions/DurableTaskExtension/instances/{instanceId}<br>{instanceId}：対象インスタンスのPartitionKey|
|Query|&code={systemKey}<br>{systemKey}：対象Functionのホストキー「durabletaskextension_extension」(存在しない場合「default」)|
|Header|なし|
|Body|なし|
