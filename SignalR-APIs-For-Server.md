### ShowMessage

**参数列表**

参数 | 类型 | 备注
----|------|----
标题 | string | 提示信息的标题
内容 | string | 提示信息内容

**介绍**

该方法被Invoke时，会在客户端弹出一个提示框显示对应的内容。

----------

### OnLoginSucceeded

**参数列表**

参数 | 类型 | 备注
----|------|----
Token | string | 登录成功后，服务端反馈的Token，下次可直接使用Token登录。
过期时间 | DateTime | 该Token的过期时间，超过时间需要重新登录。

**介绍**

该方法被Invoke时，客户端会跳转至项目列表界面，同时持久化存储Token。

----------

### OnTokenSignInFailed

**参数列表**

无参数

**介绍**

该方法被Invoke时，客户端会删除存储的Token内容，并跳转至用户名、密码登录界面。

----------

### OnNodeDistributed

**参数列表**

参数 | 类型 | 备注
----|------|----
节点IP | string | 分配到的节点的IP
Key | string | 连接该节点所需的Key

**介绍**

该方法被Invoke时，客户端将尝试连接节点服务器。

----------

### OnProjectTemplatesReceived

**参数列表**

参数 | 类型 | 备注
----|------|----
模板集合 | string | 项目模板的JSON形式集合

**介绍**

该方法被Invoke时，客户端将展示返回的项目模板列表。