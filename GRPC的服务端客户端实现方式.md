# 1. grpc客户端服务端的实现方式
```
(1) 基本形式 同步编程方式实现client、server

(2) 异步编程方式实现client、server

(3) 以回调编程形式实现client、server
```
# 2. .proto文件
```
syntax = "proto3";

package helloworld;

service Greeter {
  
  rpc SayHello (HelloRequest) returns (HelloReply) {}                                         // 简单RPC

}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```
# 3.同步方式
## 3.1 同步的client.cc
```
#include <iostream>
#include <memory>
#include <string>

#include "absl/flags/flag.h"
#include "absl/flags/parse.h"

#include <grpcpp/grpcpp.h>

#ifdef BAZEL_BUILD
#include "examples/protos/helloworld.grpc.pb.h"
#else
#include "helloworld.grpc.pb.h"
#endif

ABSL_FLAG(std::string, target, "localhost:50051", "Server address");                 // 服务器端 IP地址端口等宏定义

using grpc::Channel;
using grpc::ClientContext;
using grpc::Status;
using helloworld::Greeter;
using helloworld::HelloReply;
using helloworld::HelloRequest;

class GreeterClient {
 public:
  GreeterClient(std::shared_ptr<Channel> channel) : stub_(Greeter::NewStub(channel)) {}
  
  std::string ClientSayHello(const std::string& user) {
  
    HelloRequest request;
    HelloReply reply;    
    ClientContext context;              // 客户端上下文作用：向服务器携带内容修改RPC行为
    
    request.set_name(user);
    
    Status status = stub_->SayHello(&context, request, &reply);    
    if (status.ok()) {
      return reply.message();
    } else {
      std::cout << status.error_code() << ": " << status.error_message()
                << std::endl;
      return "RPC failed";
    }
  }

 private:
  std::unique_ptr<Greeter::Stub> stub_;
};

int main(int argc, char** argv) {
  absl::ParseCommandLine(argc, argv); 
  std::string target_str = absl::GetFlag(FLAGS_target);                                           
  // 实例化Client前提需要一个channel, channel与指定端点相连参数"--target="，这是唯一预期的参数。
  GreeterClient greeter(grpc::CreateChannel(target_str, grpc::InsecureChannelCredentials()));     // 指示通道未经过身份验证(使用不安全通道凭据)
  std::string user("world");
  std::string reply = greeter.ClientSayHello(user);
  std::cout << "Greeter received: " << reply << std::endl;
  return 0;
}
```
## 3.2 同步的server.cc
```
```
# 4.异步方式
## 4.1 异步的client.cc
```
```
## 4.2 异步的server.cc
```
```
# 5.回调方式
## 5.1 回调的client.cc
```
```
## 5.2 回调的server.cc
```
```