## 写作原因/目的
翻滚翻滚翻滚。

## 参考
[RxJS官方教程 - State Stores][]
[reactjs/redux][]

## 相关概念
Observer
Observable
Subject
BehaviorSubject
Subscription

## 代码  

故事梗概：  
action$$和state$$都是Subject，在外部推送数据给他们后，他们会转发出去。  
外部推action给action$$，action被map成state，再推给state$$，再推给console.log。  
比如，外部推INCREASE给action$$，INCREASE被map成{value: oldState.value+1}，再推给state$$，再推给console.log。  

变量命名规则：  
Observable，以`$`结尾，如`state$`；  
Subject，以`$$`结尾， 如`state$$`：  
Subscription，以`_`结尾，如`ultimate_`。  

编写步骤：  

1. 定义interfaces；
2. 创建action$$，一个简单Subject，外部推数据给它，它转出去；
3. 创建state$$，一个BehaviorSubject，有一个缓存，外部推给它，它存下来，转出去，有初始值，即初始state；
4. 马上用console.log订阅state$$，所有推给state$$的数据，都会被转出去，避免漏掉；
5. 将action$$收到的action映射（map）成state，整个Observable命名为state$；
6. 用state$$订阅state$，通过`subscribe()`启动state$；
7. 开始向action$$推送数据。  
 
```js

interface Action { type: 'INCREASE' | 'DECREASE' }
interface State { value: number }

const actions$$: Subject<Action> = new Subject()
const state$$: BehaviorSubject<State> = new BehaviorSubject({value: 0})
const ultimate_: Subscription = state$$.subscribe(console.log);    // {value: 0}

const state$: Observable<State> = actions$$
  .map((action: Action) => {
    const state: State = Object.assign({}, state$$.getValue())
    switch (action.type) {
      case 'INCREASE':
        Object.assign(state, {value: state.value + 1});
        break;
      case 'DECREASE':
        Object.assign(state, {value: state.value - 1});
        break;
      // default:
    }
    return state
  })

const intermediate_ = state$.subscribe(state$$);

actions$$.next({type: 'INCREASE'}) // {value: 1}
actions$$.next({type: 'INCREASE'}) // {value: 2}
actions$$.next({type: 'DECREASE'}) // {value: 1}

console.log(state$$.getValue())    // current state is {value: 1}
```

## repo

## 总结
可以少一个dependency了。



[RxJS官方教程 - State Stores]: https://github.com/ReactiveX/rxjs/blob/master/doc/tutorial/applications.md#state-stores
[reactjs/redux]: https://github.com/reactjs/redux#the-gist
