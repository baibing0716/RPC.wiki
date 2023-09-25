# 1. *.proto后缀名的文件介绍
## 1.1 文件大致的框架
```
(1) 版本号   ------------- 必须指定

(2) 命名空间 ------------- 最好指定，避免命名冲突

(3) 消息的定义
```
## 1.2 .proto文件定义时的注意事项
```
-------------------------------------------------------------------------------
(I) *.proto文件名应该使用全lower的字母命名，多个words之间采用“_”连接

(II) *.proto文件的注释和C语言的注释一致，单号注释、多行注释一致

(III) *proto文件定义必须指定版本号 syntax = "proto3"; 

(IV) *proto文件的每条语句以“;”结尾
-------------------------------------------------------------------------------
对于message的一些规范：
（a） 字段名称命名规范应该使用全lower的字母命名，多个words之间采用“_”连接

（b） 字段类型： 采用protobuf提供的合适的类型（简单类型、复合类型）

（c） 字段编号： 具有唯一性，一旦使用就不能改变
```

## 1.2  示例说明
```
// A.proto文件

syntax = "proto3";                // 该.proto文件采用proto3的语法格式进行解析

package foo.bar;                  // 为.proto文件添加package声明符，防止不同.proto项目间消息类型的命名冲突（命名空间）

message Open{
   ......
}

// B.proto文件
syntax = "proto3";                // 该.proto文件采用proto3的语法格式进行解析
package mynamespace;              // 定义B.proto的命名空间
import "./A.proto";               // 导入当前目录下的A.proto文件
message Foo {
   ......
   foo.bar.Open open = 1;        // 引用A.proto文件Open作为B.proto消息Foo对象的成员
   ......
}
```
# 2. Message定义
## 2.1 message模板如下
```
消息成员的定义
message TestName {               // 消息名称建议采用驼峰命名，首字母大写
   [修饰符] 类型 字段名称 = 唯一编号;                    
   ......
}
```
## 2.2 消息字段的修饰符
```
(1) required： 表示该字段必须字段；

               必须字段对于发送方（sender）：在发送消息时必须设置该字段的值；         没有设置，编码异常，消息会被丢失

               必须字段对于接受方（receiver）: 在接受消息时必须能够识别该字段的值；   无法识别，编码异常，消息会被丢失

(2) optional： 表示该字段可选； 

               可选字段对于发送方（sender）：可以设置、也可以不设置该字段

               可选字段对于接受方（receiver）: 如果能识别该字段，就处理； 不能识别该字段，则忽略；

(3) repeated:  表示该字段可以包含0-N个元素，表示一次可以发送或接受0-N个该元素的值；（可以认为传递了一个数组）
```
## 2.3 消息类型
```
(1) 基本数据类型

(2) 复合的数据类型
```
### 2.3.1 基本数据类型
```
bool       1个字节

double     N      

float      N

int32      N

uint32     N

int64      N

uint64     N

sint32     N

sint64     N

fixed32    4个字节

fixed64    8个字节

sfixed32   4个字节                 sfixed32、sfixed64、sint32、sint64主要是为了处理负数，处理负数更高效

sfixed64   8个字节

string     N                       只能处理ASCII码字符

bytes      N                       处理多字节语言字符（中文）

enum       N(uint32)               用户自定义枚举类型

message    N                       用户自定义消息类型（嵌套）

---------------------------------------------------------------
N的大小：并不固定，根据数据本身的大小或长度，在传输的过程中会进行压缩
```
### 2.3.2 复合数据类型
```
(1) 枚举enum               

枚举类型的第一个元素的值必须从0开始，default值默认也是第一个元素的值, enum可以为不同枚举常量定义相同的值 allow_alias = true;

当枚举类型在message内部被定义，若同文件的另一个message'也想使用该enum，引用方式 messageName.enumName; 示例格式1： SearchRequest.Corpus（类型） o(对象)

// 格式1：
message SearchRequest {
    string query = 1;
    int32 page_number = 2;
    int32 result_per_page = 3;
    enum Corpus {                          // 可以定义在同一个文件的外部
       UNIVERSAL = 0;
       WEB = 1;
       IMAGES = 2;
       LOCAL = 3;
       NEWS = 4;
       PRODUCTS = 5;
       VIDEO = 6;
    }
    message PhoneNumber {                  // message嵌套建议定义在内部 
        string number = 1;
        int32  type = 2;
    }
    Corpus corpus = 4;       
}
// 格式2
message SearchRequest {
    string query = 1;
    int32 page_number = 2;
    int32 result_per_page = 3;
    message PhoneNumber {                 // message嵌套建议定义在内部 
        string number = 1;
        int32  type = 2;
    }
    Corpus corpus = 4;       
}
enum Corpus {
   optional allow_alias = true;       // VIDEO 和 VIDEO_3D 设置同样的val
   UNIVERSAL = 0;
   WEB = 1;
   IMAGES = 2;
   LOCAL = 3;
   NEWS = 4;
   PRODUCTS = 5;
   VIDEO = 6;
   VIDEO_3D = 6;
}

(2) Any类型 

Any类型类似C++泛型概念，可以定义为任意类型，任意类型<--->Any   序列化方法： PackFrom(对象名称)  反序列化方法： UnpackTo(对象地址)

Any类型的使用必须导入 import "google/protobuf/any.proto";

Any类型可以repeated修饰

示例：
message ErrorStatus {
    string message = 1;
    repeated google.protobuf.Any details = 2;              // 存在多个details
}

// 在.cpp文件中对Any类型打包
NetworkErrorStatus netstatus = ...;
ErrorStatus status;
status.add_details()->PackFrom(netstatus);

// 在.cpp文件中对Any类型解析
ErrorStatus status = ...;
for (const Any& d : status.details()) {                   // status.details(): protoc编译.proto生成的*.pb.cc 和*.pb.h中返回成员变量的方法
    if (d.Is<NetworkErrorStatus>()) {
        NetworkErrorStatus neterrstatus;
        d.UnpackTo(&neterrstatus);
        // ...... 对解析的网络错误进行处理
    }
}

(3) oneof类型

（a）oneof 类似C++中的union，所有字段共享一段内存，只能同时设置一个字段的值，设置oneof的任何字段都会自动清除所有其它的字段

（b）oneof 使用case() 或 WhichOneof()检测使用的是哪个字段

（c）oneof 不能声明为repeated

（d）oneof 可以在内部添加和删除字段，但添加和删除时必须要小心（不建议随便添加删除）

示例：
message SampleMessage {
   oneof test {
      string name = 4;
      SubMessage submessage = 9; 
   }
}

// 验证特性a
SampleMessage m;
m.set_name("fanchen");
CHECK(m.has_name());
m.mutable_submessage();         // 清空该字段
CHECK(!m.has_name());

// oneof容易出现内存崩溃问题
SampleMessage m;
SubMessage* submsg = m.mutable_submessage();
m.set_name("fanchen");         // 清空submessage 
submsg->set_...或其它方法会出现内存崩溃

（4）map类型

map定义与C++的定义较为类似， 通常key的类型是 int、string;     而value的类型则不局限，value可以为自定义message类型

map对象可以用repeated修饰，但内部的key、val不能用repeated修饰

多个map对象，在.proto生成文本格式的时候会按照key进行排序

map中key如果有重复的，只会使用第一个key

// 格式1
map<key_type, val_type> m = 编号;

// 格式2
message SampleMap {
    key_type key = 1;
    val_type val = 2;
}
repeated SampleMap m = 编号;
```
## 2.4 对于message中声明的各个字段类型的默认值
```
string  空的字符串
bytes   默认是空的
bool    false
数值    默认是0
枚举    第一个枚举值，即0
repeated 默认空
```
## 2.5 编号
```
编号： 唯一性 每个字段有个唯一的Tag，不得随意改动

1-15： 占1个字节，包含标识符和字段

16-2047：占2个字节

最小编号： 1

最大编号: 2^29 - 1

不可以使用的编号：【19000-19999】

*******考虑将来业务扩展： 可以预留一些标识符、编号； 预留的要么是标识符、要么是编号
message Foo {
   reserved 2, 15, 9 to 11;           // 预留编号 2 9 10 11 15
   reserved "foo", "bar";             // 预留标识符 foo bar
}
```
## 2.5 复杂的message
```
// (1) 单个.proto文件定义多个消息类型
syntax = "proto3";
message T1 {
    int32 type = 1;
    int32 len = 2;
}
message T2 {
    string query = 1;
    int32 page_number = 2;
}

// (2) message可以多级嵌套
message Outer {                          // Level0
    message MiddleA {                    // Level1
        message InnerA {                 // Level2
           int64 ival = 1;
           bool  flag = 2;
        }
    }
    message MiddleB {                    // Level1
        message InnerB {                 // Level2
           string name = 1;
           int32 type = 2;
        }         
    }
}
```
## 2.6 随着业务扩展，message的扩展
```
(1) 不得更改当前已有字段的标识、编号

(2) 在定义消息的最初尽量多reserved一些标识、编号
```

# 三、 消息如何在RPC的系统中被调用
```
==============在.proto中message想要被RPC系统调用，必须在.proto文件中定义一个RPC服务接口==============
示例：
service MyselfService {
    // 关键字(rpc) 包含函数名(GetUser)、函数参数类型(Request)、返回值类型(Response) 
    rpc GetUser(Request) returns (Response);               
}
```
# 四、 .proto文件的意义
```
.proto文件意义： 规定了客户端 与 RPC服务端通信的消息格式

.proto文件在实际编写code中使用：  *.proto文件--------->protoc编译器------>生成*.pb.cc和*.pb.h文件

编译范例：
（1） protoc --proto_path = ".proto所在的路径" --cpp_out = "生成*.pb.cc和*.pb.h文件所在路径";     // 详见 protoc  --help

（2）编译C++文件必须链接 -lprotobuf
```