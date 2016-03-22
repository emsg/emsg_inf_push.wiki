# 消息推送消息接口

* 使用此接口可以完成从系统后台直接推 emsg 的 packet 到 app 端的功能；
* 可用在 系统通知、专题推送、事件通知等场景；
* 以下拿添加联系人为例，展示事件通知类的应用场景

**添加联系人**

![](http://7rfl3s.com1.z0.glb.clouddn.com/emsg_inf_push.jpg)

1. user_a 向后台请求添加联系人接口，添加 user_b 为好友；
1. app接口收到添加联系人请求后将 user_a 和 user_b 的好友关系保存在数据库中，状态为“等待确认”，然后调用 emsg_info_push 接口推送一个添加好友的事件通知给 user_b;
1. emsg_server 收到 emsg_inf_push 的请求后校验 licence(appkey)，校验通过将 packet 推送给 user_b;
1. user_b 收到添加好友的事件通知后可选择调用 “接受／拒绝” 接口来回应此次通知，此处假设接受，则调用后台接受接口；
1. app接口收到接受添加联系人的请求后将 user_a 和 user_b 的好友关系数据状态改为“已添加”，然后调用 emsg_info_push 将此结果推送给 user_a;
1. emsg_server 处理方式与第三步相同。