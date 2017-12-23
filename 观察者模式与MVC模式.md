
# 模式概述
观察者模式又成为订阅发布模式。其设计的意图为解耦各参与者，让各参与者只关注自己应该实现的操作，各参与者通过消息来相互协作。主要用于实现事件机制。
通常的实现为订阅者把自己的某个函数注册到发布者中，该函数通常叫做监听函数(Listener)。当发布者运行到某个事件的时候，回调注册的监听函数。订阅者即收到了发布者发送的通知。
该模式有两个参与者:发布者Publisher与订阅者subscriber，其职责与作用如下:
* 发布者:提供订阅接口，让订阅者可以订阅事件;发布事件。
* 订阅者:对感兴趣的发布者，注册监听函数。

# 接口
发布者一般具有以下接口:
`  /**
     * 观察者模式中发布者接口定义
     * 
     * @export
     * @interface IObservable
     */
    export interface IObservable{
        /**
         * 提供订阅接口，让订阅者可以注册监听函数
         * 
         * @param {(string|Function)} nameOrHandler  事件名称
         * @param {Function} [handler] 监听函数
         * @returns {IObservable} 发布者自己
         * @memberof IObservable
         */
        subscribe(nameOrHandler:string|Function,handler?:Function):IObservable;
        /**
         * 取消订阅，让订阅者可以取消对某个事件的订阅
         * 
         * @param {(string|Function)} nameOrHandler 事件名称 
         * @param {Function} [handler] 要取消的监听函数
         * @returns {IObservable} 发布者自己
         * @memberof IObservable
         */
        unsubscribe(nameOrHandler:string|Function,handler?:Function):IObservable;
        /**
         * 事件通知函数，给注册的订阅者发送事件通知
         * 其实现为调用注册的监听函数
         * 
         * @param {string} evtname 事件名
         * @param {any} evtargs 事件参数，监听函数会收到该参数
         * @param {any} [applyInvocation] 是否用apply方式调用监听函数。js可以用call/apply两种方式调用函数，apply可以动态设定调用参数的个数，但运行速度比较慢。默认用call
         * @memberof IObservable
         */
        notify(evtname:string,evtargs:any,applyInvocation?:any);
    }

`
# 模型-视图-控制器模式(MVC)
观察者模式是实现MVC的关键模式。或者说,MVC模式就是基于观察者模式的。
在MVC模式中有3个参与者，其各自职责如下:
* 视图(View):负责显示数据(只负责显示数据，不做其他操作)；负责通知用户在视图界面上的操作(给控制器或其他参与者)。
* 控制器(Controller):负责事件处理；负责显示逻辑/业务逻辑。
* 模型(Model or ViewModel):负责获取数据(视图的)；负责维持数据(视图的)状态;负责通知数据变更(给视图或控制器)。

可以看到，在MVC各参与者都有自己，他们之间用消息机制传递变化。
在Quic中，Quic.Views.View实现了视图功能;Quic.Models.Model实现了模型功能，控制器由Quic使用者负责书写(控制逻辑);Quic对象负责串联各组件之间的通信与通知。

# 监听函数的悬垂引用
监听者模式实现了各参与者的解耦，通过消息来实现相互协作。发布者不知道订阅者的具体功能与运行状态。订阅者知道发布者存在，以及会在某个不特定的时刻调用它注册的监听函数；除此之外，它对订阅者也一无所知。订阅者的实体对象与发布者实体对象的生命周期也完全无关，可能订阅者实体对象先被销毁，也可能发布者先于订阅者被销毁。
通常订阅者会在内部维护一个订阅者的监听者列表。当订阅者先于发布者被销毁，订阅者注册到发布者中去的监听函数是无效函数。
可以让订阅者采用Dispose模式来避免监听函数的悬垂引用:

* 订阅者提供一个dispose函数，订阅者显示调用dispose来结束生命周期。在dispose函数中，订阅者退订消息。
* 采取某种垃圾回收机制，当检测到订阅者不再有效时，垃圾回收代码调用订阅者的dispose函数来退订消息。

Quic中，View对象实现了dispose函数，在该函数中，View会退订所有订阅过的事件。同时，Quic的View工厂定期检查View是否在DomDocument中，如果长时间不在文档树中，会判定该View已经失效，对其进行销毁。