# 一、 GRPC
## 1.1 GRPC的流对于服务定义
```
GRPC基于定义服务的思想，通过指定参数、指定返回类型远程调用方法，默认情况下：GRPC使用协议缓冲区作为接口定义语言(IDL),用来描述服务接口和有效载荷消息结构

(1)  一元RPC， 客户端向服务端发送单个请求并返回单个响应； （1 Req 1 Res）
     
     rpc SayHello(IMLoginReq) returns (IMLoginRes) {}

(2) Server Stream RPC即服务端流RPC，客户端发送Req并获取stream以读取服务端一系列消息，客户端从返回stream读取消息【消息有序的】，直至没有。(1 Req 消息流响应) 

     rpc SayHello(IMLoginReq) returns (Stream IMLoginRes) {}

(3) Client Stream RPC即客户端流RPC，客户端发送stream（一系列有序消息）到服务端，客户端消息写入完成，则等待Server读取并返回其响应（消息流发送 1 Res）

    rpc SayHello(Stream IMLoginReq) returns (IMLoginRes) {}

(4) 双向流RPC, Client和Server都使用Stream方式发送一系列消息，两个Stream独立运行，客户端和服务端可以按照自定义【format】进行send、receive（消息流发送 消息流响应）
```
## 1.2 RPC传输数据的介绍
```
RPC服务在传输数据包含 （1）方法名称、自定义的属性（时间等） （2）客户端metadata(message) （3）服务端status、statuscode、和一些可选的尾随数据

metadata: .proto文件中定义的message

channel: 目的为了提供主机和端口上的GRPC服务器的连接，为了创建客户端_stub时使用；

         channel: 指定通道的参数来修改grpc的行为（如打卡、关闭消息压缩功能）

         channel status: connected状态、idle状态

时间： deadline  GRPC允许指定Client因为DEADLINE_EXCEEDED错误终止之前，让其等愿意等待多长时间;(针对Client)

      timeout   GRPC允许指定Server查询特定服务是否超时，或者还剩余多长时间来完成该项服务（针对Server)

RPC服务传输数据结论判断： 客户端、服务端各自对调用成功与否都有独立的判断，即成功与否判断客户端、服务端的判别条件不一样

RPC服务传输数据过程中RPC服务随时可以中断：之前修改的数据不会做回滚
```
## 1.2 一元RPC在Client调用Server方法时发生的事情
```
1. 一旦客户端调用了存根方法，服务器就会收到通知：RPC 已经被调用，其中包含客户端的(元数据)、方法名称和指定时间。

2. 然后服务器可以立即发回它自己的初始元数据（必须在任何响应之前发送），或者等待客户端的请求消息。首先发生的是特定于应用程序的。

3. 一旦服务器收到客户端的请求消息，它就会执行创建和填充响应所需的任何工作。然后将响应（如果成功）连同状态详细信息（状态代码和可选状态消息）和可选的尾随元数据一起返回给客户端。

4. 如果响应状态为OK，则客户端得到响应，在客户端完成调用。
```
## 1.3 服务器流式RPC
```
服务器流式 RPC 类似于一元 RPC，不同之处在于服务器返回消息流以响应客户端的请求。

发送完所有消息后，服务器的状态详细信息（状态代码和可选状态消息）和可选的尾随元数据将发送到客户端。这样就完成了服务器端的处理。

一旦客户端拥有服务器的所有消息，它就完成了。
```
## 1.4 客户端流式RPC
```
客户端流式 RPC 类似于一元 RPC，不同之处在于客户端向服务器发送消息流而不是单个消息;

服务器用一条消息（连同它的状态详细信息和可选的尾随元数据）进行响应，通常但不一定是在它收到所有客户端的消息之后。
```
## 1.5 双向流式RPC
```
在双向流式 RPC 中，调用由调用方法的客户端和接收客户端元数据、方法名称和截止日期的服务器发起。服务器可以选择发回其初始元数据或等待客户端开始流式传输消息。

客户端和服务器端流处理是特定于应用程序的。由于两个流是独立的，客户端和服务器可以按任意顺序读写消息。

例如，服务器可以等到收到所有客户端的消息后再写入消息，或者服务器和客户端可以玩“乒乓”——服务器收到请求，然后发回响应，然后客户端发送基于响应的另一个请求，依此类推
```
# 二、 GRPC的使用场景
```
(1) 低延迟的、高度可扩展的分布式系统

(2) 开发与云服务器通信的移动客户端

(3) 自定义一个准确的、高效的独立于语言的新协议

(4) 分层设计【启用扩展】： 身份验证、负载均衡、日志记录、监控等
```
# 三、GRPC的数据发送协议
## 3.1 GRPC数据封装协议
```
           |GRPC|                      第一层

      |    HTTP2.0     |               第二层

|           TCP             |          第三层
```
## 3.2 HTTP各个协议之间对比
```
HTTP1.0 : 一请求，一响应；    （等响应结束才能发下一个请求）

HTTP1.1:  pipeline方式， 多个请求可以同时下发，但必须按序返回响应 （但根据请求reqID按序返回响应） 缺点：

HTTP2.0:   多个请求可以同时下发, 谁先响应谁先返回（epoll方式底层TCP协议、头部压缩技术）          缺点：传输过程中丢包，整个TCP的包就会重传，导致后面包阻塞

HTTP3.0： QUIC协议基于UDP协议，哪个包丢了发哪个包
```
# 四、 RPC四种流的示例
## 4.1 proto文件定义
```
service RouteGuide {
  // 简单RPC 输入：点      输出：构建特征
  rpc GetFeature(Point) returns (Feature) {}

  // 服务端流 输入：特征矩形框  返回：是否包含了某个景点
  rpc ListFeatures(Rectangle) returns (stream Feature) {}

  // 客户端流 输入：点流 输出：路径总结
  rpc RecordRoute(stream Point) returns (RouteSummary) {}

  // 双向流RPC 输入：路径标记流 返回：路径标记流
  rpc RouteChat(stream RouteNote) returns (stream RouteNote) {}
}

// 表示经纬度的点
message Point {
  int32 latitude = 1;
  int32 longitude = 2;
}

// 由点构成的矩形框
message Rectangle {
  Point lo = 1;
  Point hi = 2;
}

// 根据一些点构成一个路径标记 并给其路径标记命名
message Feature {
  string name = 1;
  Point location = 2;
}

// 给定的点构成了RoutineNote消息
message RouteNote {
  Point location = 1;
  string message = 2;
}

// RouteSummary是响应记录 包含点的个数、特征点数、覆盖的总距离数、时间
message RouteSummary {
  int32 point_count = 1;
  int32 feature_count = 2;
  int32 distance = 3;
  int32 elapsed_time = 4;
}
```
## 4.2 route_guide.client.cc文件
```
#include <chrono>
#include <iostream>
#include <memory>
#include <random>
#include <string>
#include <thread>

#include "helper.h"

#include <grpc/grpc.h>
#include <grpcpp/channel.h>
#include <grpcpp/client_context.h>
#include <grpcpp/create_channel.h>
#include <grpcpp/security/credentials.h>
#ifdef BAZEL_BUILD
#include "examples/protos/route_guide.grpc.pb.h"
#else
#include "route_guide.grpc.pb.h"
#endif

using grpc::Channel;
using grpc::ClientContext;
using grpc::ClientReader;
using grpc::ClientReaderWriter;
using grpc::ClientWriter;
using grpc::Status;
using routeguide::Feature;
using routeguide::Point;
using routeguide::Rectangle;
using routeguide::RouteGuide;
using routeguide::RouteNote;
using routeguide::RouteSummary;

Point MakePoint(long latitude, long longitude) {
  Point p;
  p.set_latitude(latitude);
  p.set_longitude(longitude);
  return p;
}

Feature MakeFeature(const std::string& name, long latitude, long longitude) {
  Feature f;
  f.set_name(name);
  f.mutable_location()->CopyFrom(MakePoint(latitude, longitude));
  return f;
}

RouteNote MakeRouteNote(const std::string& message, long latitude,
                        long longitude) {
  RouteNote n;
  n.set_message(message);
  n.mutable_location()->CopyFrom(MakePoint(latitude, longitude));
  return n;
}

class RouteGuideClient {
 public:
  RouteGuideClient(std::shared_ptr<Channel> channel, const std::string& db)
      : stub_(RouteGuide::NewStub(channel)) {
    routeguide::ParseDb(db, &feature_list_);
  }
------------------------------------------简单RPC---------------------------------------------------
  void GetFeature() {
    Point point;
    Feature feature;
    point = MakePoint(409146138, -746188906);
    GetOneFeature(point, &feature);
    point = MakePoint(0, 0);
    GetOneFeature(point, &feature);
  }
------------------------------------------简单RPC---------------------------------------------------
------------------------------------------服务端流RPC-----------------------------------------------
  void ListFeatures() {
    routeguide::Rectangle rect;
    Feature feature;
    ClientContext context;

    rect.mutable_lo()->set_latitude(400000000);
    rect.mutable_lo()->set_longitude(-750000000);
    rect.mutable_hi()->set_latitude(420000000);
    rect.mutable_hi()->set_longitude(-730000000);
    std::cout << "Looking for features between 40, -75 and 42, -73"
              << std::endl;

    std::unique_ptr<ClientReader<Feature> > reader(                        // 构造reader
        stub_->ListFeatures(&context, rect));
    while (reader->Read(&feature)) {                                       // reader->Read()
      std::cout << "Found feature called " << feature.name() << " at "
                << feature.location().latitude() / kCoordFactor_ << ", "
                << feature.location().longitude() / kCoordFactor_ << std::endl;
    }
    Status status = reader->Finish();                                      // reader->finish()
    if (status.ok()) {
      std::cout << "ListFeatures rpc succeeded." << std::endl;
    } else {
      std::cout << "ListFeatures rpc failed." << std::endl;
    }
  }
------------------------------------------服务端流RPC-----------------------------------------------

------------------------------------------客户端流RPC-----------------------------------------------
  void RecordRoute() {
    Point point;
    RouteSummary stats;
    ClientContext context;
    const int kPoints = 10;
    unsigned seed = std::chrono::system_clock::now().time_since_epoch().count();

    std::default_random_engine generator(seed);
    std::uniform_int_distribution<int> feature_distribution(
        0, feature_list_.size() - 1);
    std::uniform_int_distribution<int> delay_distribution(500, 1500);

    std::unique_ptr<ClientWriter<Point> > writer(                              // 构造writer智能指针 <ClientWriter<Point> >
        stub_->RecordRoute(&context, &stats));
    for (int i = 0; i < kPoints; i++) {
      const Feature& f = feature_list_[feature_distribution(generator)];
      std::cout << "Visiting point " << f.location().latitude() / kCoordFactor_
                << ", " << f.location().longitude() / kCoordFactor_
                << std::endl;
      if (!writer->Write(f.location())) {                                     // writer->Write()
        // Broken stream.
        break;
      }
      std::this_thread::sleep_for(
          std::chrono::milliseconds(delay_distribution(generator)));
    }
    writer->WritesDone();                                                    // writer->Finish();
    Status status = writer->Finish();
    if (status.ok()) {
      std::cout << "Finished trip with " << stats.point_count() << " points\n"
                << "Passed " << stats.feature_count() << " features\n"
                << "Travelled " << stats.distance() << " meters\n"
                << "It took " << stats.elapsed_time() << " seconds"
                << std::endl;
    } else {
      std::cout << "RecordRoute rpc failed." << std::endl;
    }
  }
------------------------------------------客户端流RPC-----------------------------------------------
-------------------------------------------双向流RPC------------------------------------------------
  void RouteChat() {
    ClientContext context;

    std::shared_ptr<ClientReaderWriter<RouteNote, RouteNote> > stream(                    // stream指针 <ClientReaderWriter<RouteNote, RouteNote> >
        stub_->RouteChat(&context));

    std::thread writer([stream]() {                                                       // 构造写的线程 std::thread writer 写的流程一样的
      std::vector<RouteNote> notes{MakeRouteNote("First message", 0, 0),
                                   MakeRouteNote("Second message", 0, 1),
                                   MakeRouteNote("Third message", 1, 0),
                                   MakeRouteNote("Fourth message", 0, 0)};
      for (const RouteNote& note : notes) {
        std::cout << "Sending message " << note.message() << " at "
                  << note.location().latitude() << ", "
                  << note.location().longitude() << std::endl;
        stream->Write(note); // ****
      }
      stream->WritesDone();  // ****
    });

    RouteNote server_note;                                                                // stream->Read()
    while (stream->Read(&server_note)) {
      std::cout << "Got message " << server_note.message() << " at "
                << server_note.location().latitude() << ", "
                << server_note.location().longitude() << std::endl;
    }
    writer.join();                                                                       // writer线程阻塞直至写完
    Status status = stream->Finish();                                                    // stream->Finish()
    if (!status.ok()) {
      std::cout << "RouteChat rpc failed." << std::endl;
    }
  }
-------------------------------------------双向流RPC------------------------------------------------
 private:
  bool GetOneFeature(const Point& point, Feature* feature) {
    ClientContext context;
    Status status = stub_->GetFeature(&context, point, feature);
    if (!status.ok()) {
      std::cout << "GetFeature rpc failed." << std::endl;
      return false;
    }
    if (!feature->has_location()) {
      std::cout << "Server returns incomplete feature." << std::endl;
      return false;
    }
    if (feature->name().empty()) {
      std::cout << "Found no feature at "
                << feature->location().latitude() / kCoordFactor_ << ", "
                << feature->location().longitude() / kCoordFactor_ << std::endl;
    } else {
      std::cout << "Found feature called " << feature->name() << " at "
                << feature->location().latitude() / kCoordFactor_ << ", "
                << feature->location().longitude() / kCoordFactor_ << std::endl;
    }
    return true;
  }

  const float kCoordFactor_ = 10000000.0;
  std::unique_ptr<RouteGuide::Stub> stub_;             // 客户端stub_
  std::vector<Feature> feature_list_;                  // featurelist
};

int main(int argc, char** argv) {
  // Expect only arg: --db_path=path/to/route_guide_db.json.
  std::string db = routeguide::GetDbFileContent(argc, argv);
  RouteGuideClient guide(
      grpc::CreateChannel("localhost:50051",
                          grpc::InsecureChannelCredentials()),
      db);

  std::cout << "-------------- GetFeature --------------" << std::endl;
  guide.GetFeature();
  std::cout << "-------------- ListFeatures --------------" << std::endl;
  guide.ListFeatures();
  std::cout << "-------------- RecordRoute --------------" << std::endl;
  guide.RecordRoute();
  std::cout << "-------------- RouteChat --------------" << std::endl;
  guide.RouteChat();

  return 0;
}
```
## 4.3 route_guide_server.cc
```
#include <algorithm>
#include <chrono>
#include <cmath>
#include <iostream>
#include <memory>
#include <string>

#include "helper.h"

#include <grpc/grpc.h>
#include <grpcpp/security/server_credentials.h>
#include <grpcpp/server.h>
#include <grpcpp/server_builder.h>
#include <grpcpp/server_context.h>
#ifdef BAZEL_BUILD
#include "examples/protos/route_guide.grpc.pb.h"
#else
#include "route_guide.grpc.pb.h"
#endif

using grpc::Server;
using grpc::ServerBuilder;
using grpc::ServerContext;
using grpc::ServerReader;
using grpc::ServerReaderWriter;
using grpc::ServerWriter;
using grpc::Status;
using routeguide::Feature;
using routeguide::Point;
using routeguide::Rectangle;
using routeguide::RouteGuide;
using routeguide::RouteNote;
using routeguide::RouteSummary;
using std::chrono::system_clock;

float ConvertToRadians(float num) { return num * 3.1415926 / 180; }

// The formula is based on http://mathforum.org/library/drmath/view/51879.html
float GetDistance(const Point& start, const Point& end) {
  const float kCoordFactor = 10000000.0;
  float lat_1 = start.latitude() / kCoordFactor;
  float lat_2 = end.latitude() / kCoordFactor;
  float lon_1 = start.longitude() / kCoordFactor;
  float lon_2 = end.longitude() / kCoordFactor;
  float lat_rad_1 = ConvertToRadians(lat_1);
  float lat_rad_2 = ConvertToRadians(lat_2);
  float delta_lat_rad = ConvertToRadians(lat_2 - lat_1);
  float delta_lon_rad = ConvertToRadians(lon_2 - lon_1);

  float a = pow(sin(delta_lat_rad / 2), 2) +
            cos(lat_rad_1) * cos(lat_rad_2) * pow(sin(delta_lon_rad / 2), 2);
  float c = 2 * atan2(sqrt(a), sqrt(1 - a));
  int R = 6371000;  // metres

  return R * c;
}

std::string GetFeatureName(const Point& point,
                           const std::vector<Feature>& feature_list) {
  for (const Feature& f : feature_list) {
    if (f.location().latitude() == point.latitude() &&
        f.location().longitude() == point.longitude()) {
      return f.name();
    }
  }
  return "";
}

class RouteGuideImpl final : public RouteGuide::Service {
 public:
  explicit RouteGuideImpl(const std::string& db) {
    routeguide::ParseDb(db, &feature_list_);
  }
------------------------------------------简单RPC---------------------------------------------------
  Status GetFeature(ServerContext* context, const Point* point,
                    Feature* feature) override {
    feature->set_name(GetFeatureName(*point, feature_list_));
    feature->mutable_location()->CopyFrom(*point);
    return Status::OK;
  }
------------------------------------------简单RPC---------------------------------------------------
------------------------------------------服务端流RPC-----------------------------------------------
  Status ListFeatures(ServerContext* context,
                      const routeguide::Rectangle* rectangle,
                      ServerWriter<Feature>* writer) override {             // 参数：const routeguide::Rectangle* rectangle和ServerWriter<Feature>* writer
    auto lo = rectangle->lo();
    auto hi = rectangle->hi();
    long left = (std::min)(lo.longitude(), hi.longitude());
    long right = (std::max)(lo.longitude(), hi.longitude());
    long top = (std::max)(lo.latitude(), hi.latitude());
    long bottom = (std::min)(lo.latitude(), hi.latitude());
    for (const Feature& f : feature_list_) {
      if (f.location().longitude() >= left &&
          f.location().longitude() <= right &&
          f.location().latitude() >= bottom && f.location().latitude() <= top) {
        writer->Write(f);                                                  // writer->Write()
      } 
    }
    return Status::OK;
  }
------------------------------------------客户端流RPC-----------------------------------------------
  Status RecordRoute(ServerContext* context, ServerReader<Point>* reader,
                     RouteSummary* summary) override {                   // 参数 ServerReader<Point>* reader, RouteSummary* summary
    Point point;
    int point_count = 0;
    int feature_count = 0;
    float distance = 0.0;
    Point previous;

    system_clock::time_point start_time = system_clock::now();
    while (reader->Read(&point)) {                                     // reader->Read();
      point_count++;
      if (!GetFeatureName(point, feature_list_).empty()) {
        feature_count++;
      }
      if (point_count != 1) {
        distance += GetDistance(previous, point);
      }
      previous = point;
    }
    system_clock::time_point end_time = system_clock::now();
    summary->set_point_count(point_count);
    summary->set_feature_count(feature_count);
    summary->set_distance(static_cast<long>(distance));
    auto secs =
        std::chrono::duration_cast<std::chrono::seconds>(end_time - start_time);
    summary->set_elapsed_time(secs.count());

    return Status::OK;
  }
------------------------------------------客户端流RPC-----------------------------------------------
-------------------------------------------双向流RPC------------------------------------------------
  Status RouteChat(ServerContext* context,
                   ServerReaderWriter<RouteNote, RouteNote>* stream) override { // 参数：ServerReaderWriter<RouteNote, RouteNote>* stream
    RouteNote note;
    while (stream->Read(&note)) {                                               // stream->Read()
      std::unique_lock<std::mutex> lock(mu_);
      for (const RouteNote& n : received_notes_) {
        if (n.location().latitude() == note.location().latitude() &&
            n.location().longitude() == note.location().longitude()) {
          stream->Write(n);                                                     // stream->Write()
        }
      }
      received_notes_.push_back(note);
    }

    return Status::OK;
  }
-------------------------------------------双向流RPC------------------------------------------------
 private:
  std::vector<Feature> feature_list_;                          // featureList
  std::mutex mu_;                                              // mutex
  std::vector<RouteNote> received_notes_;                      // vector<RouteNote>
};

void RunServer(const std::string& db_path) {
  std::string server_address("0.0.0.0:50051");
  RouteGuideImpl service(db_path);

  ServerBuilder builder;
  builder.AddListeningPort(server_address, grpc::InsecureServerCredentials());
  builder.RegisterService(&service);
  std::unique_ptr<Server> server(builder.BuildAndStart());
  std::cout << "Server listening on " << server_address << std::endl;
  server->Wait();
}

int main(int argc, char** argv) {
  // Expect only arg: --db_path=path/to/route_guide_db.json.
  std::string db = routeguide::GetDbFileContent(argc, argv);
  RunServer(db);

  return 0;
}
```