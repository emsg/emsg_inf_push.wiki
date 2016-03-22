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


**接口描述：**

<pre><code>//emsg_inf_push.thrift
namespace java com.cc14514.inf

service emsg_inf_push{

        //推送接口，每次只能发1条
        //参数说明
        // licence ：传 admin.lcemsg.com 申请的 appkey 
        // sn : 随机流水号，建议用 uuid ，如遇异常可以拿此流水号查找异常日志
        // content : 推送的消息内容，必须是一个完整的 packet 字符串，格式如 {"envelope":{...},"payload":{...},"vsn":"..."} 
	string process(1:string licence, 2:string sn, 3:string content) 

        //推送接口，批量发送
        //参数说明
        // licence ：传 admin.lcemsg.com 申请的 appkey 
        // sn : 随机流水号，建议用 uuid ，如遇异常可以拿此流水号查找异常日志
        // contents : packet 字符串数组 
	string process_batch(1:string licence, 2:string sn, 3:list<string> contents) 
}  
</code></pre>

**接口调用实例（python 版）**
<pre><code>
#/usr/bin/env python
#coding=utf8

import json
import uuid

# 需要先安装 thrift ： pip install thrift
from thrift import Thrift
from thrift.protocol import TBinaryProtocol
from thrift.transport import TSocket, TTransport
# 需要先下载 emsg_inf_push 模块到类路径
from emsg_inf_push import emsg_inf_push

host = 'push.lcemsg.com'
port = 4281
licence = '8b035d3b57744b669dd8700bf694bc36'

def process(packet_str):
    '''
    发送单条消息
    后台发送消息给 emsg server, content 内容为 标准的消息结构,具体参见文档
    https://github.com/cc14514/emsg_sdk/wiki
    :param packet_str: 消息包字符串
    :return:
    '''
    try:
        transport = TSocket.TSocket(host, port)
        transport = TTransport.TBufferedTransport(transport)
        protocol = TBinaryProtocol.TBinaryProtocol(transport)
        client = emsg_inf_push.Client(protocol)
        transport.open()
        client.process(licence=licence, sn=uuid.uuid4().hex, content=packet_str)
        transport.close()
    except Thrift.TException, tx:
        print '%s' % (tx.message)
</code></pre>