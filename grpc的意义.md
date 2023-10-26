# 一、grpc的proto
## 1.1 grpc的proto的意义
```
客户端                   服务端         
       \                /
        \ _ .proto文件_/

约定了其双方通信的channel、通信消息格式Message
``` 
## 1.2 grpc需要编写的文件
```
(1) 编写用于双端通信的.proto文件

(2) 编写client.cc文件

(3) 编写server.cc文件
```
## 1.3 grpc注册服务的步骤
```
（1）编写完proto文件后，通过proto文件生成code

    （I） protoc --cpp_out=. IM.Login.proto                     

       # 通过protoc工具将IM.Login.proto文件编译在当前目录下生成 IM.Login.pb.h和IM.Login.pb.cc文件，该文件只有关于message定义设置，没有关于Service中定义

    （II）protoc --cpp_out=. --grpc_out=. --plugin=proto-gen-grpc=/usr/local/bin/grpc_cpp_plugin IM.Login.proto
     
          protoc --cpp_out=. --grpc_out=. --plugin=proto-gen-grpc='which proto-gen-grpc' *.proto                    

       # 以上的两条命令等价，但在当前目录下会生成IM.Login.pb.h、IM.Login.grpc.pb.h、IM.Login.pb.cc、IM.Login.grpc.pb.cc四个文件

       # 且Service定义设置存在于IM.Login.grpc.pb.h和IM.Login.grpc.pb.cc文件中

（2） 编写server.cc文件，详见2.2
```
# 二、 grpc的proto文件示例
## 2.1 grpc的proto文件
```
syntax = "proto3";
package = IM.Login;             

// 定义服务
Service IMLogin {
    rpc Regist(IMRegistReq) returns (IMRegistRes) {}
    rpc Login(IMLoginReq) returns (IMLoginRes) {}
}

// 定义注册消息Request
Message IMRegistReq {
    string user_name = 1;
    string password  = 2;
}

// 定义注册消息Response 
Message IMRegistRes {
    string user_name   = 1;
    string user_id     = 2;
    string result_code = 3;
}

// 定义登录消息Request 
Message IMLoginReq {
    string user_name = 1;
    string password  = 2;
}

// 定义登录消息Response
Message IMLoginRes {
    string user_name   = 1;
    string result_code = 2;
}
```
## 2.2 编写grpc的server.cc文件
```
-------------------------------------------头文件---------------------------------------------
// 标准C++头文件
#include <string>
#include <iostream>

// grpc的头文件
#include <grpcpp/grpcpp.h>

// 通过proto文件生成的.h文件
#include "IM.Login.pb.h"
#include "IM.Login.grpc.pb.h"
-------------------------------------------头文件---------------------------------------------

------------------------------------------命名空间--------------------------------------------
// 这些是grpc必要的命名空间
using grpc::Server;
using grpc::ServerBuilder;
using grpc::ServerContext;
using grpc::Status;

// 与.proto文件呼应的自定义命名空间
using IM::Login::IMLogin;                 # IM::Login其实是对应package的值IM.Login； IMLogin是指的Service的类名
using IM::Login::IMRegistReq;             # 前面部分同上; IMRegistReq指的是Message IMRegistReq
using IM::Login::IMRegistRes;
using IM::Login::IMLoginReq;
using IM::Login::IMLoginRes;
------------------------------------------Server实现Servie类中虚函数--------------------------------------------
class IMServerImpl : public IMLogin::Service {
    // 注册
    virturl Status Regist(ServiceContext* ctx, const IMRegistReq* req, IMRegistRes* res)
   
    virturl Status Login(ServiceContext* ctx, const IMLoginReq* req, IMLoginRes* res)         
};
------------------------------------------Server实现Servie类中虚函数--------------------------------------------
int main (int argc, char** argv)
{

}
```