## 写作原因/目的
简单介绍`高阶Observable`。

## 创建`高阶Observable`？
var clicks = Rx.Observable.fromEvent(document, 'click');
var higherOrder = clicks.map((ev) => Rx.Observable.interval(1000))

## 压扁`高阶Observable`
mergeAll
switch

## 一口气创建并压扁`高阶Observable`
mergeMap
switchMap



