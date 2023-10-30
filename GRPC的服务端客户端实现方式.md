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
#include <iostream>
#include <memory>
#include <string>

#include "absl/flags/flag.h"
#include "absl/flags/parse.h"
#include "absl/strings/str_format.h"

#include <grpcpp/ext/proto_server_reflection_plugin.h>
#include <grpcpp/grpcpp.h>
#include <grpcpp/health_check_service_interface.h>

#ifdef BAZEL_BUILD
#include "examples/protos/helloworld.grpc.pb.h"
#else
#include "helloworld.grpc.pb.h"
#endif

using grpc::Server;
using grpc::ServerBuilder;
using grpc::ServerContext;
using grpc::Status;
using helloworld::Greeter;
using helloworld::HelloReply;
using helloworld::HelloRequest;

ABSL_FLAG(uint16_t, port, 50051, "Server port for the service");

class GreeterServiceImpl final : public Greeter::Service {
  Status SayHello(ServerContext* context, const HelloRequest* request, HelloReply* reply) override {
    std::string prefix("Hello ");
    reply->set_message(prefix + request->name());
    return Status::OK;
  }
};

void RunServer(uint16_t port) {
  std::string server_address = absl::StrFormat("0.0.0.0:%d", port);
  GreeterServiceImpl service;

  grpc::EnableDefaultHealthCheckService(true);
  grpc::reflection::InitProtoReflectionServerBuilderPlugin();
  
  ServerBuilder builder;
  builder.AddListeningPort(server_address, grpc::InsecureServerCredentials());
  builder.RegisterService(&service);
 
  std::unique_ptr<Server> server(builder.BuildAndStart());
  std::cout << "Server listening on " << server_address << std::endl;

  // mainloop
  server->Wait();
}

int main(int argc, char** argv) {
  absl::ParseCommandLine(argc, argv);
  RunServer(absl::GetFlag(FLAGS_port));
  return 0;
}
```
# 4.异步方式
## 4.1 异步的client.cc实现方式一
```
#include <iostream>
#include <memory>
#include <string>

#include "absl/flags/flag.h"
#include "absl/flags/parse.h"

#include <grpc/support/log.h>
#include <grpcpp/grpcpp.h>

#ifdef BAZEL_BUILD
#include "examples/protos/helloworld.grpc.pb.h"
#else
#include "helloworld.grpc.pb.h"
#endif

ABSL_FLAG(std::string, target, "localhost:50051", "Server address");

using grpc::Channel;
using grpc::ClientAsyncResponseReader;
using grpc::ClientContext;
using grpc::CompletionQueue;
using grpc::Status;
using helloworld::Greeter;
using helloworld::HelloReply;
using helloworld::HelloRequest;

class GreeterClient {
 public:
  explicit GreeterClient(std::shared_ptr<Channel> channel) : stub_(Greeter::NewStub(channel)) {}

  std::string ClientSayHello(const std::string& user) {
    
    Status status;
    HelloRequest request;
    HelloReply reply;
    ClientContext context;
    request.set_name(user);
  
    CompletionQueue cq;             // 用来生产者消费者模型异步通信的队列

    std::unique_ptr<ClientAsyncResponseReader<HelloReply> > rpc (stub_->AsyncSayHello(&context, request, &cq)); // 构建rpc对象时cq传下去
    
    rpc->Finish(&reply, &status, (void*)1); // rpc请求完成后，返回服务器的reply、status、(void*)1可以认为时一个tag，该tag时req的别名
    
    void* got_tag;
    bool ok = false;    
    GPR_ASSERT(cq.Next(&got_tag, &ok));     // 阻塞，直至cq队列中下一个结果可用，可以检查cq是否正在关闭，是否有任何类型的事件发生    
    GPR_ASSERT(got_tag == (void*)1);        // 验证“cq”的结果是否对应于我们的上一个的tag请求   
    GPR_ASSERT(ok);                         // 请求成功完成

    if (status.ok()) {
      return reply.message();
    } else {
      return "RPC failed";
    }
  }

 private:
  std::unique_ptr<Greeter::Stub> stub_;
};

int main(int argc, char** argv) {
  absl::ParseCommandLine(argc, argv);
  std::string target_str = absl::GetFlag(FLAGS_target)
  GreeterClient greeter(grpc::CreateChannel(target_str, grpc::InsecureChannelCredentials()));
  
  std::string user("world");
  std::string reply = greeter.ClientSayHello(user);  // The actual RPC call!
  std::cout << "Greeter received: " << reply << std::endl;

  return 0;
}
```
## 4.2 异步的client.cc实现方式二
```
#include <iostream>
#include <memory>
#include <string>
#include <thread>

#include "absl/flags/flag.h"
#include "absl/flags/parse.h"

#include <grpc/support/log.h>
#include <grpcpp/grpcpp.h>

#ifdef BAZEL_BUILD
#include "examples/protos/helloworld.grpc.pb.h"
#else
#include "helloworld.grpc.pb.h"
#endif

ABSL_FLAG(std::string, target, "localhost:50051", "Server address");

using grpc::Channel;
using grpc::ClientAsyncResponseReader;
using grpc::ClientContext;
using grpc::CompletionQueue;
using grpc::Status;
using helloworld::Greeter;
using helloworld::HelloReply;
using helloworld::HelloRequest;

class GreeterClient {
 public:
  explicit GreeterClient(std::shared_ptr<Channel> channel) : stub_(Greeter::NewStub(channel)) {}

  void SayHello(const std::string& user) {
  
    HelloRequest request;
    request.set_name(user);

    // 构建异步调用对象
    AsyncClientCall* call = new AsyncClientCall;

    // stub_->PrepareAsyncSayHello异步接口创建一个异步调用实例
    call->response_reader = stub_->PrepareAsyncSayHello(&call->context, request, &cq_);

    // StartCall才是真正启动异步调用
    call->response_reader->StartCall();

    // 请求在RPC完成后，使用服务器的响应；“状态”，指示操作是否成功。(void*)call表示一个tag标记请求对象内存地址。
    call->response_reader->Finish(&call->reply, &call->status, (void*)call);
  }

  // 轮询检查服务端已完成的响应
  void AsyncCompleteRpc() {    
    void* got_tag;
    bool ok = false;
    
    while (cq_.Next(&got_tag, &ok)) {   // 阻塞，直到完成队列"cq"中的下一个结果可用。
      
      AsyncClientCall* call = static_cast<AsyncClientCall*>(got_tag); // 本例中的标签是调用对象的内存位置
      
      GPR_ASSERT(ok);                                                 // 验证请求是否成功完成

      if (call->status.ok())
        std::cout << "Greeter received: " << call->reply.message() << std::endl;
      else
        std::cout << "RPC failed" << std::endl;
      delete call;                                                    // 完成后，取消分配调用对象
    }
  }

 private:
  struct AsyncClientCall {                                            // 封装的异步客户端调用信息
    HelloReply reply;
    ClientContext context;
    Status status;
    std::unique_ptr<ClientAsyncResponseReader<HelloReply>> response_reader;
  };
  
  std::unique_ptr<Greeter::Stub> stub_;                               // 从通道中传递的serverstub
  CompletionQueue cq_;                                                // CS模型通信队列
};

int main(int argc, char** argv) {
  // 通过channel创建greeter对象
  absl::ParseCommandLine(argc, argv);  
  std::string target_str = absl::GetFlag(FLAGS_target);
  GreeterClient greeter(grpc::CreateChannel(target_str, grpc::InsecureChannelCredentials()));

  // 生成无限循环的读取器线程
  std::thread thread_ = std::thread(&GreeterClient::AsyncCompleteRpc, &greeter); // 开启一个线程执行异步轮询函数AsyncCompleteRpc

  for (int i = 0; i < 100; i++) {
    std::string user("world " + std::to_string(i));
    greeter.SayHello(user);
  }

  std::cout << "Press control-c to quit" << std::endl << std::endl;
  thread_.join();

  return 0;
}
```
## 4.3 异步的server.cc
```
```
# 5.回调方式
## 5.1 回调的client.cc
```
```
## 5.2 回调的server.cc
```
```