# 一、grpc的proto
## 1.1 grpc的proto的意义
![gRPC的概念](https://img-blog.csdnimg.cn/img_convert/d797674e51c39e19263d368dfd45e277.png)![gRPC服务定义](https://img-blog.csdnimg.cn/9d4de2fad7974c58901e133585b83f26.png#pic_center)
```
客户端                   服务端         
       \                /
        \ _ .proto文件_/

约定了其双方通信的channel、通信消息格式Message

GRPC使用http2作为底层通信协议，再用TCP封装再传输

GRPC编程的方式：（1） 异步  （2）同步
``` 
## 1.2 grpc需要编写的文件
```
(1) 编写用于双端通信的.proto文件

(2) 编写server.cc文件

(3) 编写client.cc文件

(4) 编写CMakeList.txt文件 --------参考原grpc提供的CMakeList.txt文件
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

（3） 编写client.cc文件，详见2.3

（4） 编写CMakeList.txt文件 

（5） 运行即可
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
class IMServiceImpl : public IMLogin::Service {
    // 注册
    virturl Status Regist(ServiceContext* ctx, const IMRegistReq* req, IMRegistRes* res) override 
    {
        cout << "Regist Request username: " << req->user_name() << endl;
        res->set_user_name(req->user_name());
        res->set_user_id(10);
        res->set_return_code(0);
        return Status::OK;
    }
   
    virturl Status Login(ServiceContext* ctx, const IMLoginReq* req, IMLoginRes* res) override
    {
        cout << "Login Request username: " << req->user_name() << endl;
        res->set_user_name(req->user_name());
        res->set_result_code(1);
        return Status::OK;
    }
};
void RunServer()
{
    std::string server_addr("0.0.0.0:50051");
    // 定义自己服务对象
    IMServiceImpl imservice;

    // RPC提供的服务对象构造器、添加channel属性
    ServerBuilder builder;
    builder.AddListeningPort(server_addr, grpc::InsecureServerCredientials());
    builder.AddChannelArgument(GRPC_ARG_KEEPALIVE_TIME_MS, 5000);
    builder.AddChannelArgument(GRPC_ARG_KEEPALIVE_TIMEOUT_MS, 10000);
    builder.AddChannelArgument(GRPC_ARG_KEEPALIVE_PERMIT_WITHOUT_CALSS, 1);

    // builder绑定自定义imservice
    builder.RegisterService(&imservice);

    // 创建启动
    std::unique_ptr<Server> server(builder.BuildAndStart());

    // 进入服务器循环
    server.Wait();
}
------------------------------------------Server实现Servie类中虚函数--------------------------------------------
int main (int argc, char** argv)
{
    RunServer();
    return 0;
}
```
## 2.3 编写client.cc文件
```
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
// 这些是grpc Client必要的命名空间 ---------与Server有差异
using grpc::Channel;
using grpc::ClientContext;
using grpc::Status;

// 与.proto文件呼应的自定义命名空间
using IM::Login::IMLogin;                 # IM::Login其实是对应package的值IM.Login； IMLogin是指的Service的类名
using IM::Login::IMRegistReq;             # 前面部分同上; IMRegistReq指的是Message IMRegistReq
using IM::Login::IMRegistRes;
using IM::Login::IMLoginReq;
using IM::Login::IMLoginRes;
------------------------------------------Client实现自己的类--------------------------------------------
class ImLoginClient
{
public:      
      ImLoginClient(std::shared_ptr<Channel> channel) : stub_(ImLogin::NewStub(channel)) {}

      void ClientRegister(const std::string username, const string password)
      {
          // 组装请求体
          IMRegistReq req;
          req.set_user_name(username);
          req.set_password(password);
          // 出参 response 及 context
          IMRegistRes res;
          ClientContext ctx;
          // 通过客户端stub_对象调用rpc注册的远程接口
          Status status = stub_->Regist(&ctx, &req, &res);
          if (status.ok()) {
              std::cout << "Register-->Response username: " << res.user_name() << ", user_id: " << res.user_id() << std::endl;
          } else {
              std::cout << "Register-->Response failed result_code : " << res.result_code () << std::endl;
          }
      }

      void ClientLogin(const std::string username, const string password)
      {
          // 组装请求体
          IMRegistReq req;
          req.set_user_name(username);
          req.set_password(password);
          // 出参 response 及 context
          IMRegistRes res;
          ClientContext ctx;
          // 通过客户端stub_对象调用rpc注册的远程接口
          Status status = stub_->Regist(&ctx, &req, &res);
          if (status.ok()) {
              std::cout << "Login-->Response username: " << res.user_name() << std::endl;
          } else {
              std::cout << "Login-->Response failed result_code : " << res.result_code() << std::endl;
          }
      }
private:
      std::unique_ptr<ImLogin::Stub> stub_;
};
------------------------------------------Client实现自己的类--------------------------------------------

void RunClient()
{
    std::string clientaddr = "localhost::50051";
     
    // 通过Channel创建对象ImLoginClient
    ImLoginClient imLoginClientObj(grpc::CreateChannel(clientaddr, grpc::InsecureChannelCredientials()));

    string username = "baibing";
    string password = "123456";
    
    // 客户端对象调用 自己的方法
    imLoginClientObj.ImLoginClient(username, password);
    imLoginClientObj.ClientLogin(username, password);
}
```