
## v0.0.3


Gradle Dependencies:

```
// 默认支持版本
implementation 'com.dvsnier:base:0.0.2+'
implementation 'com.dvsnier:common:0.0.3'


// 建议版本
implementation 'com.dvsnier:base:0.0.3'
implementation 'com.dvsnier:common:0.0.3'
```


### Compat

- ICompatBaseView

  > 1. 基础兼容View 接口类;

- ICompatView

  > 1. View 接口类;


## v0.0.2


Gradle Dependencies:

```
implementation 'com.dvsnier:base:0.0.2'
implementation 'com.dvsnier:common:0.0.2'
```


### Listener

- IOnClickListener

  > 1. 公共抽象点击监听器;

- IOnItemClickListener

  > 1. 公共抽象Item 点击监听器;


### Presenter

- ~~BaseFragmentPresenter~~

  > 1. 已删除，该版本`不兼容`

- ~~BasePresenter~~

  > 1. 已删除，该版本`不兼容`

- BaseCompatPresenter

  > 1. 通用且兼容生命周期的Presenter 基础类;
  > 2. 提供基础的暂存执行能力;


### View

- BaseCompatFragment

  > 1. 通用且兼容生命周期的Fragment 基础类;
  > 2. 提供基础的线程句柄能力;

- BaseCompatActivity

  > 1. 通用且兼容生命周期的Activity 基础类;
  > 2. 提供基础的线程句柄能力;

## v0.0.1


Gradle Dependencies:

```
implementation 'com.dvsnier:base:0.0.1'
implementation 'com.dvsnier:common:0.0.1'
```


### Presenter

- BaseFragmentPresenter

  > 1. 提供Fragment Presenter 基础类;
  > 2. fragment  // fragment 句柄

- BasePresenter

  > 1. 提供Presenter 的基础类;
  > 2. view // view 句柄


### View

- BaseCompatFragment

  > 1. 提供兼容Fragment 的基础类;
  > 2. TAG // 类名
  > 3. presenter // presenter 句柄

- BaseCompatActivity

  > 1. 提供兼容Activity 的基础类;
  > 2. TAG // 类名
  > 3. presenter // presenter 句柄


(完)
