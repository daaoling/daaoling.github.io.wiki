lua framework net 模块


* 网络框架讲解 / proto
* lua-protobuf
* ByteBuffer 的使用


# 网络框架讲解 / proto

    message LoginRequest {
        required int32 id = 1;
        required string name = 2;
        optional string email = 3;
    }

    message LoginResponse {
        required int32 id = 1;
    }

NetWorkManager -> SlefNetClient => send / receive 

![net模块](./pic/net模块.png)

# lua-protobuf

pblua 生成的lua文件 需要我们重新自己定义使用的 protoc-gen-lua 库的路径

修改 protoc-gen-lua/plugin/protoc-gen-lua

   412 lua('local protobuf = require "protobuf/protobuf"\n') 

# ByteBuffer 的使用

send

    local login = Login_pb.LoginRequest()
    login.id = 2000;
    login.name = 'game';
    login.email = 'jarjin@163.com';
    local msg = login:SerializeToString();

    local buffer = ByteBuffer.New();
    buffer:WriteInt(Opcodes.login);
    buffer:WriteBuffer(msg);
    networkMgr:SendMessage(buffer); 

receive

    local protocal = buffer:ReadInt();
    log('OnMessage-------->>>'..tostring(protocal));

    local data = buffer:ReadBuffer();

    local msg = Login_pb.LoginResponse();
    msg:ParseFromString(data);
    log('TestLoginPblua: protocal:>'..protocal..' msg:>'..msg.id);