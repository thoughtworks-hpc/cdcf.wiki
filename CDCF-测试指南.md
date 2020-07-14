# CDCF测试指南

基于 CAF 测试框架，基本概念有：

- Checks  检察断言语句，返回一个 布尔值
- Tests 测试单元，包含一个或多个 Checks
- Fixtures 测试夹具，为多个测试提供固定的数据域
- Suite 组织测试结构，多个 Tests 组成一个 Suites

## Demo1 基本结构

```c++
// 宏定义了 Suite， 以下所有 Tests 皆属于 math Suite
#define CAF_SUITE math

// 测试需要的头文件
#include "caf/test/dsl.hpp"

// 公用的数据域
namespace { 
	struct fixture {}; 
} // namespace 

// 将 测试组 和 fixture 通用数据关联, 此例中 fixture 没有实际数据
CAF_TEST_FIXTURE_SCOPE(math_tests, fixture)

// 
CAF_TEST(divide) {
CAF_CHECK(1 / 1 == 0); // 失败 CAF_CHECK 失败不会终止测试
CAF_CHECK(2 / 2 == 1); // 通过
CAF_REQUIRE(3 + 3 == 5); // 注意 这里的 REQUIRE 失败，将会终止测试
CAF_CHECK(4 - 4 == 0); // 无法到达的测试，因为上一个 REQUIRE 失败了
}

CAF_TEST_FIXTURE_SCOPE_END()
```

<div STYLE="page-break-after: always;"></div>

## Demo2 测试单个Actor

```c++
namespace {
	struct fixture { 
    caf::actor_system_config cfg; 
    caf::actor_system sys; 
    caf::scoped_actor self;
		fixture() : sys(cfg), self(sys) {}
  };
  
  caf::behavior adder() { 
    return {
      [=](int x, int y){ 
        return x + y;
      } 
    };
  }
} // namespace 

CAF_TEST_FIXTURE_SCOPE(actor_tests, fixture)

CAF_TEST(simple actor test) {
	// 定义 待测的 actor
	auto aut = self->spawn(adder); 
  self->request(aut, caf::infinite, 3, 4).receive(
    [=](int r) {
      // 检测返回值
      CAF_CHECK(r == 7);
    },
    [&](caf::error& err) {
    // 一旦收到错误消息 CAF_FALL 将打印错误消息并且停止测试
    CAF_FAIL(sys.render(err)); 
    });
} 

CAF_TEST_FIXTURE_SCOPE_END()
```

<div STYLE="page-break-after: always;"></div>

## Demo3 测试多个 Actor

CAF 提供了自带配置好的 actor system(sys)， testing scheduler(sched) 的模版 test_coordinator_fixture

测试节点之间发送的消息，需要依赖 sched 对象。

同时，有三个新的测试宏：

- expect 检测一条 message，检验消息，可以检查消息的发送者，接受者是谁，消息类型，消息内容。如果不存在符合所有期望的消息，则测试会报失败并且直接终止所有测试。
- allow 和 expect 功能上一样，不同点在于 如果 不存在期望的消息， allow 不会终止测试，而是返回 false。如果存在这样的消息，allow 会返回 true。
- disallow 终止测试，如果特定的消息发送到某个 actor。

```c++
namespace {

behavior ping(event_based_actor* self, actor pong_actor, int n) {
  // 初始化时 已经发送了第一条消息, 从而触发 ping pong 互相发送消息
  self->send(pong_actor, ping_atom_v, n);
  return {
    [=](pong_atom, int x) {
      if (x > 1)
        self->send(pong_actor, ping_atom_v, x - 1);
    },
  };
}

behavior pong() {
  return {
    [=](ping_atom, int x) { return make_result(pong_atom_v, x); },
  };
}

//  引入 test_coordinator_fixture
struct ping_pong_fixture : test_coordinator_fixture<> {
  actor pong_actor;

  ping_pong_fixture() {
    // 创建 Pong actor.
    pong_actor = sys.spawn(pong);
    // 初始化 Pong actor， 实际上 run 方法的源码没有任何作用，CAF测试框架尚未完善，run 可以注释不要
    run();
  }
};

} // namespace

CAF_TEST_FIXTURE_SCOPE(ping_pong_tests, ping_pong_fixture)

CAF_TEST(three pings) {
  // 创建 ping actor.
  auto ping_actor = sys.spawn(ping, pong_actor, 3);
  // 	启动 shced
  sched.run_once();
  // 测试 ping pong actor 的通信.
  expect((ping_atom, int), from(ping_actor).to(pong_actor).with(_, 3));
  expect((pong_atom, int), from(pong_actor).to(ping_actor).with(_, 3));
  expect((ping_atom, int), from(ping_actor).to(pong_actor).with(_, 2));
  expect((pong_atom, int), from(pong_actor).to(ping_actor).with(_, 2));
  expect((ping_atom, int), from(ping_actor).to(pong_actor).with(_, 1));
  expect((pong_atom, int), from(pong_actor).to(ping_actor).with(_, 1));
  // No further messages allowed.
  disallow((ping_atom, int), from(ping_actor).to(pong_actor).with(_, 1));
}

CAF_TEST_FIXTURE_SCOPE_END()

```

<div STYLE="page-break-after: always;"></div>

## Demo4 集成到杨辉三角 - worker actor 测试

**cdcf / demos / yanghui_cluster / worker_test.cc** 

```c++
// 测试 杨辉三角中的 worker actor 
using namespace caf;

//模版代码
namespace {
  struct fixture {
    caf::actor_system_config cfg;
    caf::actor_system sys;
    caf::scoped_actor self;
    fixture() : sys(cfg), self(sys) {
    }
  };
} // namespace

CAF_TEST_FIXTURE_SCOPE(actor_tests, fixture)

CAF_TEST(simple actor test) {
  // spawn 杨辉的 worker actor， 待测 actor
  auto actor = sys.spawn<typed_calculator>();

  // 测试 Add 方法，判断返回值是否为两数之和
  self->request(actor, caf::infinite, 3, 4).receive(
      [=](int r) {
        CAF_CHECK(r == 7);
      },
      [&](caf::error& err) {
        CAF_FAIL(sys.render(err));
      });

  std::vector<int> numbers = {0,1,2,3,4,5,6,7,8,9};
  NumberCompareData send_data;
  send_data.numbers = numbers;

  // 测试 Compare 方法，判断返回值是否为最小元素
  self->request(actor, caf::infinite, send_data).receive(
      [=](int r) {
        CAF_CHECK(r == 0);
      },
      [&](caf::error& err) {
        CAF_FAIL(sys.render(err));
      });
}

CAF_TEST_FIXTURE_SCOPE_END()
```

## Demo5 集成到杨辉三角 - yanghui actor 测试

在写测试的同时也重构了之前 杨辉三角 demo的 代码，使之便于测试。

`auto yanghui_actor = sys.spawn(yanghui, counter);`  最初的yanghui actor 依赖于计算杨辉三角的方法 yanghui， 和一个管理 actor 通讯的类 counter。 

重构的核心思路是 在 counter 之上写了一个接口， 将 yanghui 方法中使用 counter 的地方转换为 使用 接口。 这样在 测试的时候，就可以 fake 一个实现该接口的 test_counter，模拟 counter 的功能，便于本地做单元测试。 因为 counter 内部实现依赖远端 actor 集群，做测试时，不希望启动集群，所以需要 fake 一个 counter 模拟远端集群返回的消息。

**cdcf / demos / yanghui_cluster / yanghui_actor_test.cc** 

```c++
namespace {
// 模版代码
struct fixture {
  caf::actor_system_config cfg;
  caf::actor_system sys;
  caf::scoped_actor self;
  fixture() : sys(cfg), self(sys) {
    // nop
  }
};
}  // namespace

std::vector<std::vector<int>> kYanghuiTestData = {
    {5},
    {7, 8},
    {2, 1, 4},
    {4, 2, 6, 1},
    {2, 7, 3, 4, 5},
    {2, 3, 7, 6, 8, 3},
    {2, 3, 4, 4, 2, 7, 7},
    {8, 4, 4, 3, 4, 5, 6, 1},
    {1, 2, 8, 5, 6, 2, 9, 1, 1},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 1},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9, 9},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9, 9, 1},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9, 9, 1, 6},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9, 9, 1, 6, 8},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9, 9, 1, 6, 8, 7},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9, 9, 1, 6, 8, 7, 7},
    {1, 2, 8, 5, 6, 2, 9, 1, 1, 8, 9, 9, 1, 6, 8, 7, 7, 6}};

CAF_TEST_FIXTURE_SCOPE(yanghui_tests, fixture)

CAF_TEST(divide) {
  // new 一个实现接口的 FakeCounter 类，传入 yanghui_actor
  CounterInterface* counter = new FakeCounter();
  auto yanghui_actor = sys.spawn(yanghui, counter);
  self->request(yanghui_actor, caf::infinite, kYanghuiTestData)
      .receive([=](int r) { CAF_CHECK(r == 42); },
               [&](caf::error& err) { CAF_FAIL(sys.render(err)); });
}

CAF_TEST_FIXTURE_SCOPE_END()
```

**cdcf / demos / yanghui_cluster / fake_counter.h** 

```c++
// FakeCounter 的定义
class FakeCounter : public CounterInterface{
 public:
  int AddNumber(int a, int b, int& result) override;
  int Compare(std::vector<int> numbers, int& min) override;
};
```

**cdcf / demos / yanghui_cluster / fake_counter.cc** 

```c++
int FakeCounter::AddNumber(int a, int b, int& result) {
  result = a + b;
  return 0;
}

int FakeCounter::Compare(std::vector<int> numbers, int& min) {
  min = INT_MAX;
  for (auto one_number : numbers){
    if (min > one_number){
      min = one_number;
    }
  }
  return 0;
}
```



<div STYLE="page-break-after: always;"></div>

## Demo6 集成到杨辉三角 - 多 actor 间通讯测试

CAF 的测试文档本身写的内容简略，略过了很多细节，且本身开发不算完善，所以这次 Demo 使用了一个 重新写的 简化版 杨辉三角，而没有直接集成到原有的 yanghui demo 中，简化版的杨辉详见 yanghui_simple_actor.h 和 simple_counter.h，以下仅展示测试代码：

**cdcf / demos / yanghui_cluster / yanghui_test.cc** 

```c++
namespace {

caf::behavior test_init_actor(caf::event_based_actor* self) { return {}; };

caf::behavior test_end_actor(caf::event_based_actor* self) {
  return {[](int result) {
    std::cout << "test complete, get result:" << result << std::endl;
  }};
};

/*
*  这里 test_coordinator_fixture<> 中需要传递 config 参数( 在yanghui_config.h 定义)，config 中
*  有 add_actor_type("calculator", calculator_fun)， 在实际系统中，如果没有定义 actor_type 而直
*  接 system.spawn<typed_calculator>(); 会报错， 但是在测试里面不会报错，所以如果没有 引入 config，
*  而直接 spwan， 后续的 收发请求 会找不到对象，而超时停止。
*  在 fixture 中准备好测试所需要的 actors
*/
struct yanghui_fixture : test_coordinator_fixture<config> {
  actor counter_;
  actor yanghui_count_path_;
  actor yanghui_get_min_;
  actor test_end_actor_;

  yanghui_fixture() {
    auto worker = sys.spawn(simple_counter);
    test_end_actor_ = sys.spawn(test_end_actor);
    std::cout << "spawn test_end_actor_:" << test_end_actor_.id() << std::endl;
    // 做强制类型转换，使其符合其他接口类型要求
    counter_ = caf::actor_cast<caf::actor>(worker);
    std::cout << "spawn worker_:" << counter_.id() << std::endl;
    yanghui_get_min_ =
        sys.spawn(yanghui_get_final_result, counter_, test_end_actor_);
    std::cout << "spawn yanghui_get_min_:" << yanghui_get_min_.id()
              << std::endl;
    yanghui_count_path_ =
        sys.spawn(yanghui_count_path, counter_, yanghui_get_min_);
    std::cout << "spawn yanghui_count_path_:" << yanghui_count_path_.id()
              << std::endl;

    /* 
    *  这个 run 方法在 CAF 给的例子 Demo3 里面写了，但是通过源码判断，这个方法没有实际作用，测试框架本
    *  身写的不健全，所以直接注释掉也不会影响以下代码实现。
    */ 
    //run();
  }
};

}  // namespace

//  三层杨辉数据
std::vector<std::vector<int>> kYanghuiTestData = {{5}, {7, 8}, {2, 1, 4}};

CAF_TEST_FIXTURE_SCOPE(yanghui_trangle, yanghui_fixture)

CAF_TEST(yanghui interact) {
  // 测试需要一个入口，触发 yanghui 任务，所以 spawn 一个发送 yanghui 任务请求的 actor
  auto test_init = sys.spawn(test_init_actor);
  auto sender = caf::actor_cast<caf::event_based_actor*>(test_init);
  sender->send(yanghui_count_path_, kYanghuiTestData);
  
  /*
  *  一定注意，这行代码要写在触发请求之后，因为实际上，当触发 yanghui 任务的请求发送时，整个任务已经开始
  *  运行了， sched.run_once() 的作用是类似于 查找历史记录，去获得在跑 yanghui 任务时的请求过程
  */
  sched.run_once();

  /*
  *   测试代码，这里的 expect 顺序，要严格按照 请求的顺序 书写，不能错位，不能漏过任何中间消息，否则测试
  *   会报匹配失败。例如有整个集群完成某一任务的消息序列为 A B C D E,  expect 的顺序可以为 A B C     
  *		D E，也可以只测前几个消息 例如 A B C， 但是不可以 A C B D E 或者 A D E 等。
  *   例外情况为：
  *          Request A1 >>
  *        /
  *   root                        <<  Response a1
  *        \ Request A2 >>                        \
  *		  																						worker
  *		 																					 /
  *		 												   <<  Response a2
  *
  *  root 发送完 A1 后 马上发送 A2， 它不关心 Response a1 是否在发送 A1 后马上返回， 此时 expect 的
  *  顺序可以为 expect A1 a1 A2 a2， 也可以为 expect A1 A2 a1 a2。
  *
  *  因为 expect 不能漏过中间任何请求，而原有 yanghui demo 封装了多层，依赖 ActorUnion 等组件，需要
  *  expect 的中间请求过多，且在测试里全写出来也不直观，不易理解，所以 重新写了一个简化版的 yanghui 
  *  demo 专门来做这个 多节点的测试 展示。
  */
  expect((std::vector<std::vector<int>>),
         from(test_init).to(yanghui_count_path_).with(kYanghuiTestData));
  expect((int), from(yanghui_count_path_).to(yanghui_count_path_).with(1));
  expect((int, int, int), from(yanghui_count_path_).to(counter_).with(5, 7, 0));
  expect((int, int), from(counter_).to(yanghui_count_path_).with(12, 0));
  expect((int, int, int), from(yanghui_count_path_).to(counter_).with(5, 8, 1));
  expect((int, int), from(counter_).to(yanghui_count_path_).with(13, 1));
  expect((int), from(yanghui_count_path_).to(yanghui_count_path_).with(2));
  expect((int, int, int),
         from(yanghui_count_path_).to(counter_).with(12, 2, 0));
  expect((int, int), from(counter_).to(yanghui_count_path_).with(14, 0));
  expect((int, int, int, int),
         from(yanghui_count_path_).to(counter_).with(12, 13, 1, 1));
  expect((int, int), from(counter_).to(yanghui_count_path_).with(13, 1));
  expect((int, int, int),
         from(yanghui_count_path_).to(counter_).with(13, 4, 2));
  expect((int, int), from(counter_).to(yanghui_count_path_).with(17, 2));
  expect((int), from(yanghui_count_path_).to(yanghui_count_path_).with(3));
  expect((std::vector<int>), from(yanghui_count_path_)
                                 .to(yanghui_get_min_)
                                 .with(std::vector<int>{14, 13, 17}));
	/*
	*  需要注意的是， expect( ... with( )) with 里面判断 参数是否是所期望的 参数时，
	*  用的是 == 所以当 传入自定义类型时，要重载 ==， 使之能达到预期的效果
	*/
  NumberCompareData number_compare;
  number_compare.numbers = {14, 13, 17};
  number_compare.index = 0;
  expect((NumberCompareData),
         from(yanghui_get_min_).to(counter_).with(number_compare));
  expect((int, int), from(counter_).to(yanghui_get_min_).with(13, 0));
  expect(
      (std::vector<int>),
      from(yanghui_get_min_).to(yanghui_get_min_).with(std::vector<int>{13}));

  // 最终结果
  expect((int), from(yanghui_get_min_).to(test_end_actor_).with(13));
}

CAF_TEST_FIXTURE_SCOPE_END()
```

## 常见测试失败报错

`REQUIRED: sched_.prioritize(whom)`  from( sender ) to( receiver ) 出错，找不到符合这样的 接发者 的消息， 建议检查是否有漏掉中间消息，或者收发者是否写对。

`Message does not match expected pattern`  比较友好的提示，参数模式不匹配(不是参数值不匹配)，具体后面还会有 实际收到的 参数模式( 比如参数个数，类型)。

`没有提示，直接显示测试结果 例如 checks:  112 (111/1)` 有一个测试失败，可以考虑是 参数值 未成功匹配，这个报错不友好，因为它不告诉你具体哪个 参数值 没匹配上，建议手动注释掉部分 expect，再运行，再定位。

