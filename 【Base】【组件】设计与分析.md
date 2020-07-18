## v0.0.3


Gradle Dependencies:

```
implementation 'com.dvsnier:base:0.0.3'
```

### Adapter

- IAdapter

  > 1. 通用`RecyclerView` 适配器接口类;

### ViewHolder

- ~~IBaseViewHolder~~

### View

- IRecyclerView

  > 1. 通用`RecyclerView` 接口类;

- ~~ICompatV1BaseView~~


## v0.0.2

Gradle Dependencies:

```
implementation 'com.dvsnier:base:0.0.2'
```

### Adapter

- AbstractRecyclerViewAdapter

  > 1. 添加对`单个元素`，`多元素集合`的`增`，`删`操作;
  > 2. 提供`清空数据源`的操作;

### Presenter

- AbstractBasePresenter

  > 1. accessibility // 无障碍标识
  > 2. 增加组件对生命周期的支持;

- AbstractCycleBasePresenter

  > 1. 提供抽象生命周期Presenter 抽象类;
  > 2. handleAdapter // handle 句柄适配器
  > 3. 提供`可视范围`暂存并执行(延迟执行)线程能力;

- ICyclePresenter

  > 1. 生命周期Presenter 接口类;

- IPresenter

  > 1. 提供对生命周期接口支持;


### Task

- handle...

  > 1. 提供基础生命周期服务包;

- I...Runnable...

  > 1. 提供暂存并执行(延迟执行)的载体包;


### View

- ...BaseView

  > 1. 提供基础生命周期服务的视图包;

- AbstractViewWrapper

  > 1. 提供基础生命周期服务的视图抽象类;

- ViewWrapper

  > 1. 提供基础生命周期服务的视图抽象类;
  > 2. 提供`可视范围`暂存并执行(延迟执行)线程句柄;

## v0.0.1


Gradle Dependencies:

```
implementation 'com.dvsnier:base:0.0.1'
```


### Adapter

- AbstractRecyclerViewAdapter

  > 1. 提供通用适配器的基础封装;
  > 2. TAG 字段  // 类名
  > 3. context  字段  // 上下文
  > 4. dataSet 字段  // 泛型数据源
  > 5. onClickListener 字段  // 点击事件抽象接口

- BaseRecyclerViewAdapter

  > 1. 提供对外使用的基础类;

- IAdapter

  > 1. getAdapter()  	//提供获取适配器的通用接口;


### Bean

- BaseBean

  > 1. Bean 的顶层抽象封装类;


### ViewHolder

- BaseViewHolder

  > 1. 提供对外使用的基础类;
  > 2. context  字段  // 上下文
  > 3. onClickListener 字段  // 点击事件抽象接口

- IBaseBindViewHolder

  > 1. 提供(V,P,B) 三元素;

- ~~IBaseViewHolder~~


### Presenter

- AbstractBasePresenter

  > 1. 提供Presenter 的基础抽象;
  > 2. TAG 字段  // 类名
  > 3. context  字段  // 上下文

- IBasePresenter

  > 1. DEFAULTS // 默认值

- ~~IBasePresenterResult~~

- IPresenter

  > 1. Presenter 的顶层接口;


### Task

- IBaseResult

  > 1. onResponse 监听器;

- IBaseTask

  > 1. Task 的顶层接口;

- IOnErrorListener

  > 1. onError 监听器

- IQueueTask

  > 1. QueueTask 对外暴漏的抽象接口;

- ITask

  > 1. Task 对外暴漏的抽象接口;


### View

- IBaseView

  > 1. View 对外暴漏的抽象接口;

- IView

  > 1. View 对外暴漏的顶层接口;


### IBaseOnClickListener

- IBaseOnClickListener

  > 1. onClick 对外暴漏的顶层接口;



## FAQ

### 一. 线程策略问题？

  1. `v0.0.2` 版本中，默认策略模式`TRADITIONAL_STRATEGY`,且支持`TIMEOUT_STRATEGY` 策略模式，建议使用前者保证线程超时在有限生命周期内执行，后者则`执行丢弃`;

### 二. `可视性`与`可操作性`问题？

  1. `v0.0.2` 版本中，发生`可视性`与`可操作性`关联性问题，`可视性` 则保证视图可见，`可操作性` 则保证视图可被操作，默认上述`线程策略`问题发生在视图`可操作性` 阶段;

(完)
