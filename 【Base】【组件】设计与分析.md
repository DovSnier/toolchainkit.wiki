
## v0.0.1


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


### Holder

- BaseViewHolder

  > 1. 提供对外使用的基础类;
  > 2. context  字段  // 上下文
  > 3. onClickListener 字段  // 点击事件抽象接口

- IBaseBindViewHolder

  > 1. 提供(V,P,B) 三元素;

- ~~IBaseViewHolder~~

  > 1. 已弃用;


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


(完)
