# 一、配置
## 编译器和扩展
我在 Windows 上用 VS Code 写 C++。刚开始装完扩展，能补全代码了，还是不知道怎么把 cpp 文件跑起来。后来我把这几样东西分开记。

VS Code 负责编辑，C/C++ 扩展提供补全、跳转和调试支持。把源文件编译成 exe 的是编译器，我用的是 g++。

我用 MSYS2 的 UCRT64 环境。打开 MSYS2 UCRT64 终端，用它自带的包管理器 pacman 安装 GCC。
```
pacman -S mingw-w64-ucrt-x86_64-gcc
```
![[9202d98feb82a53d719b6a3baf277a68.png]]
这里最容易踩的坑是包名和路径没对上。UCRT64 对应 ucrt64 目录，MINGW64 对应 mingw64 目录。我的笔记里一开始把这两套写法混在了一起。

按 Win + R，输入 sysdm.cpl，在“高级 → 环境变量”里编辑用户 Path，新增安装目录下 ucrt64\bin 的完整路径。比如安装在 D:\msys2，就填 D:\msys2\ucrt64\bin。重开 VS Code 后，在 PowerShell 里检查实际找到的编译器。
```
where.exe g++
g++ --version
```

## 编译和运行
在 cpp 文件所在目录打开 PowerShell。假设文件叫 main.cpp，先编译，成功后再运行。
```
g++ -std=c++17 main.cpp -o main.exe
.\main.exe
```
如果代码修改后运行结果还跟上一次一样，先检查文件有没有保存、刚才编译有没有报错。旧的 exe 可能还在。

用 Code Runner 跑带 cin 的程序时，我遇到过输出面板只能看、不能输入的问题。按 Ctrl + , 打开设置，搜索 Code Runner: Run In Terminal，勾选后重新运行，在终端里输入。
Shift + Alt + F 可以格式化当前文件。

## 中文乱码
我遇到的情况是源码和程序输出都用 UTF-8，终端用的却是代码页 936。可以在同一个终端里先执行下面这行，再运行程序。
```
chcp.com 65001
```

# 基础语法
## cin、cout 和 scanf、printf
从 C 转过来，我最容易把输入输出的箭头写反。我记的是数据往哪儿走，cin 把数据送给变量，变量把数据送给 cout。
```
int a, b;
scanf("%d %d", &a, &b);
printf("%d\n", a + b);

int x, y;
cin >> x >> y;
cout << x + y << '\n';
```
大量输入输出时，cin、cout 默认与 C 标准流同步，cin 还会在读取前刷新绑定的 cout。如果只用 C++ 流，可以在第一次输入输出前写这两行。
```
ios::sync_with_stdio(false);
cin.tie(nullptr);
```
关闭同步后尽量别混用两套输入输出。普通换行用 '\n' 就够了，endl 还会强制刷新缓冲区。

## cin 和 getline 连用，为什么名字读出来是空的
假设第一行输入 18，第二行输入 Zhang San。cin >> age 读完数字，行尾的换行符还留在输入流里。紧接着用 getline，就会先读到一个空行。
```
int age;
string name;
cin >> age;
getline(cin >> ws, name);  // 读到 Zhang San
```
ws 会跳过开头所有空白，包括空行和行首空格。想保留下一行的缩进，就在读完 age 后跳过当前行剩余内容，再用 getline。
```
// 需要 #include <limits>
cin.ignore(numeric_limits<streamsize>::max(), '\n');
getline(cin, name);
```

## substr 的第二个参数
```
string s = "abcdef";
cout << s.substr(2, 3);  // cde
```
下标从 0 开始。第二个参数是要取的字符个数，所以从 c 开始数三个字符。

# STL
## vector 的小括号和大括号
```
vector<int> a(5);          // 5 个 0
vector<int> b(10, 2);      // 10 个 2
vector<int> c{10, 2};      // 两个元素，10 和 2
vector<int> d{1, 2, 3, 4};
```
第一次写二维数组时，我把内层 vector 拼成了 victor。其实每一行本身就是一个 vector。
```
vector<vector<int>> v(3, vector<int>(5, 2));
cout << v.size();       // 3 行
cout << v[0].size();    // 第 0 行有 5 个元素

vector<vector<vector<int>>> cube(10, vector<vector<int>>(10, vector<int>(10, 2)));
```
外层为空时不能访问 v[0]。每行可以有不同的长度，所以遍历第 i 行时用 v[i].size()。

## begin、end 和归并时剩下的元素
我原来把 end() 理解成最后一个元素的位置。拿 {10, 20, 30} 来说，最后一个元素是 30，而 end() 在 30 后面。解引用 end() 属于未定义行为。空容器的 begin() 等于 end()，同样不能解引用。
```
vector<int> a{10, 20, 30};
vector<int> c{5, 10, 15};
int i = 1;
c.insert(c.end(), a.begin() + i, a.end());
// c 变成 5 10 15 20 30
```
归并时，一个数组用完了，另一个数组还剩一截。第一个参数表示插到 c 的末尾，后两个参数表示从 a 的下标 i 开始，一直复制到末尾。范围左闭右开，刚好包含最后一个元素。

## 范围遍历
我把冒号读成 Python 里的 in。只想打印就取值，想改原来的元素就加引用。
```
vector<int> v{1, 2, 3};
for (int x : v) cout << x << " ";
for (int& x : v) ++x;  // v 变成 2 3 4
```

## set
判断一个数在不在，用 count。需要拿到它的位置，用 find。
```
set<int> s{1, 2, 3};
s.insert(3);              // 重复的 3 不会再插入
cout << s.count(3);       // 1
cout << s.count(5);       // 0

auto it = s.find(3);
if (it != s.end()) {
    cout << *it;
}
```
set 里键唯一，所以 count 只会返回 0 或 1。find 没找到就返回 end()，先判断再解引用。

## map
map 把键映射到值。默认按键从小到大遍历，想用哈希表可以选 unordered_map。
```
map<string, int> m;
m["张三"] = 138;
m["李四"] = 139;
m["王五"] = 137;
```
我最喜欢用 map 统计出现次数。用下标访问不存在的键时，会插入一项。这里的值是 int，初值为 0，所以第一次自增后就是 1。
```
map<int, int> cnt;
vector<int> nums{1,2,3,4,23,2,2,1,45,1,2,2,3,1,5,3,2,1,1,1,1,2,3,43,4};
for (int x : nums) ++cnt[x];

for (const auto& [x, y] : cnt) {
    cout << x << " " << y << '\n';
}
```
输出的左列是数字，右列是出现次数。
```
1 8
2 7
3 4
4 2
5 1
23 1
43 1
45 1
```
这里的 [x, y] 是 C++17 的结构化绑定。也可以用 first 和 second 访问键和值。
```
for (const auto& p : cnt) {
    cout << p.first << " " << p.second << '\n';
}
```
set 默认按元素排，map 默认按键排。如果只想查一个键是否存在，用 count 或 find，避免下标访问顺手插入一条记录。
```
if (m.count("张三")) cout << "找到了";
if (m.erase("张三")) cout << "删除成功";
m.clear();
```
按键删除返回删掉的元素个数，类型为 map 的 size_type。普通 map 的键唯一，所以这里返回 0 或 1。

## stack、queue
pop() 负责删除元素。要拿到被删的值，先判空，再读取，最后删除。
```
if (!st.empty()) {
    int x = st.top();    // 栈顶
    st.pop();
}
if (!q.empty()) {
    int x = q.front();   // 队头
    q.pop();
}
```

# 面向对象
## 类的初始化
class 的成员默认是 private。

之前的 show() 打印不出名字，是因为默认构造的 string 为空。用 cout << "[" << name << "]" 就能看到 []。在 C++17 中，普通局部对象里没有初始化的 int、float 成员不能直接读取，哪怕有一次碰巧打印了 0。
```
class Student {
public:
    string name = "no name";
    int age = 18;
    float score = 0;

    bool isPass() const { return score >= 60; }
    void addScore(float x) { score += x; }
};
```
成员函数末尾的 const 表示它不能修改当前对象的普通成员。isPass() 只读取成绩，addScore() 要修改成绩。调用 s1.addScore(10) 时，改的是 s1.score。

## 成员变量和成员函数
char 可以装一个英文字母 'Z'。完整的 "ZHAO" 用 string 存，能直接赋值。用 char 数组则至少需要 5 个位置，最后一个留给 '\0'。
成员是 float，但我把构造函数的形参写成了 int s。83.3 在传参时就变成了 83。形参也要用 float，传入时可以写 83.3f。
score = x 会覆盖旧成绩，score += x 才是累加。从 0 开始只加一次看不出区别。连续加 10 和 5，前者得到 5，后者得到 15。
void 函数可以打印 PASS，if (s1.isPass()) 需要能判断真假的返回值。直接 return score >= 60 就包含了刚好 60 分的情况。
struct 的成员默认是 public。类定义最后要写 };。show() 输出不同字段时记得加空格。

这次中文乱码是 UTF-8 输出遇到了代码页 936。练习目录的 Code Runner 已配置为运行前执行 chcp.com 65001，切换到 UTF-8。

## 值传递、引用传递和const引用
我以前把 & 理解成“修改完再传回来”。实际上，引用从一开始就指向原变量。const 和 & 可以一起用，我可以通过这个名字读原变量，同时限制写入。
```
int a = 10;
int b = a;         // 复制一份
int& c = a;        // a 的别名
const int& d = a;  // 通过 d 只能读

c = 50;            // a 也变成 50
// d = 20;         // 编译报错
// 此时 a、b、c、d 分别为 50、10、50、50
```
d 读到的是 a 当前的值。const 没把 10 保存成一份快照。
用在函数传参里也是一样的
```
void f(int x)        { ++x; }  // 改的是副本
void g(int& x)       { ++x; }  // 改的是调用者的变量
void h(const int& x) { cout << x; }
```
这也解释了为什么遍历整型vector时，for (int x : v) 里改 x 不影响数组元素，而 for (int& x : v) 可以直接修改元素。

## x++和++x
```
int add(int& x) {
    return x++;
}
int n = 5;
int result = add(n);  // result 是 5，n 是 6
```
后置 x++ 取旧值，前置 ++x 取新值。两种写法都会让 x 加 1。我的构造次数从 0 开始打印，就是因为写了 cout << cnt++。想第一次显示 1，就用 cout << ++cnt。

## 局部静态变量static
局部static只初始化一次，之后可以反复赋值。
```
int next(int start) {
    static int n = start;
    return ++n;
}
```
第一次执行到声明时，用当次的 start 初始化 n。以后再调用，形参 start 每次都接收新值，但不会重新给 n 赋初值。
```
next(10);  // n 从 10 变为 11，返回 11
next(50);  // n 从 11 变为 12，返回 12
next(0);   // n 从 12 变为 13，返回 13
```
如果把声明拆成下面两行，第二行就是普通赋值。每次都把 n 覆盖为本次的 start，再执行 ++n，三次就会得到 11、51、1。
```
static int n;
n = start;
```
作用域决定在哪里能用这个名字，生命周期决定对象能活多久。函数返回后，外面用不了局部变量名 n，但下次调用还能接着用它的值。

## 静态成员变量
```
class Student {
public:
    int id;
    inline static int cnt = 0;  // C++17，整个类共享
    Student() {
        id = ++cnt;             // 复制本次的编号
    }
};
Student s1, s2, s3;
```
三个对象都建好以后，id 依次是 1、2、3。再去读 s1.cnt、s2.cnt 和 Student::cnt，三次都是 3。读取不会触发构造，也不会自增。
如果把 static int cnt = 0 分别写进不同的构造函数，每个函数各有一份计数器。上面的 cnt 只统计执行过 ++cnt 的次数，销毁对象时不会自动减 1。

## 构造函数和重载
```
class Student {
public:
    int age = 18;
    Student() {}                  // 定义无参构造函数
    Student(int a) { age = a; }   // 重载，接收年龄
};
```
```
Student a;      // 创建对象，age 为 18
Student b{};    // 创建对象，age 也为 18
Student c();    // 声明函数 c，返回类型是 Student
Student d(25);  // 创建对象，age 为 25
```
空的 {} 没有传入参数。这里 a 和 b 都调用无参构造函数，类内写的 18 仍然生效。不能把 {} 一律理解为所有成员清零。
只写了带参构造函数后，编译器不会再自动补一个无参构造函数。如果还要用 Student a;，可以在类的 public 区域加 Student() = default;。
构造函数和类同名，析构函数在类名前加 ~。两者都不写返回类型。构造函数可以按参数个数或类型重载，只改形参名字不算重载。

## 析构函数和static对象
假设 Student(int) 保存编号，并在构造和析构时打印编号。下面是当时容易漏算的代码片段。
```
void fun(int x) {
    Student a(x);
    static Student b(x + 1);
}
// main 中依次执行 fun(1)、打印 Hello、fun(5)
```
第一次调用，构造 1，构造 2，析构 1。离开函数时 b 仍然存活。
第二次调用，打印 Hello 之后，构造 5，析构 5。b 已初始化，所以不会构造 6。
正常退出，最后析构 2。局部静态对象保留了第一次构造时的编号。
同一个作用域里的普通局部对象按构造完成的逆序销毁。遇到内层右大括号时，先处理这一层该销毁的对象，别把所有析构都留到 main 最后。

## 拷贝构造函数
```
// 写在 Student 类的 public 区域
Student(const Student& other) {
    age = other.age;
    name = other.name;
    score = other.score;
    cout << "拷贝构造" << endl;
}
```
执行 Student s2 = s1; 时，other 是 s1 的别名，等号左边的 age、name、score 属于正在创建的 s2。改 s2.name 不会改变 s1.name。
为什么要加&？如果形参按值传递，进入函数体之前就得先复制一个 Student 作为形参。为了完成这次复制，又得先完成同一种复制。C++ 在编译时就禁止 Student(Student other) 这种写法。
为什么加const？Student(Student& other) 也合法。加 const 能防止通过 other 改动原对象的普通成员，还能接受常量对象。
对象作为函数参数时也会用到拷贝构造函数
```
void f(Student x) {}         // f(s1) 复制出形参 x
void g(const Student& x) {}  // g(s1) 直接引用 s1
```
这里 s1 是已有的 Student 对象。调用 f(s1) 时，先拷贝构造形参，再进入函数体。即使函数体是空的，按值传参也会产生这个副本。

## 拷贝构造和拷贝赋值的区别
```
Student s1(18, "ZHAO", 95);
Student s2 = s1;   // 新对象，拷贝构造
Student s3(s1);    // 新对象，拷贝构造
Student& r = s1;   // 别名，没有新对象
s3 = s1;           // s3 已存在，拷贝赋值
```
先看左边的对象是否已经存在。用 s1 创建新的 Student 才会走这里的拷贝构造。给已有对象重新赋值会调用拷贝赋值运算符。
对今天的 Student 类，没手写拷贝构造函数时，编译器生成的版本会逐个复制非静态成员。它没有写 cout，所以不会重复打印“普通构造”。

## this 和 return *this
以前我看到 Student& operator=(const Student& other)，总觉得只要带了两个 &，赋值后两个学生就成了“命运共同体”。把这次调用里面的名字都换回去，就容易看出来了。
```
s2 = s1;             // 相当于 s2.operator=(s1)
Student& r = s2;     // r 是 s2 的别名
```
赋值时，other 引用右边的 s1，this 指向左边的 s2。this->age 和 (*this).age 都是 s2.age。把 other.age 复制给 age 之后，两个年龄各自独立。
返回类型写 Student&，配合 return *this，整个赋值表达式就代表左边的 s2。写 s3 = s2 = s1 时，先给 s2 赋值，再把 s2 赋给 s3。自赋值提前返回，正常赋值结束也要返回。

## 初始化列表和 const 学号
```
class Student {
    int age = 18;
    const int id;
public:
    Student() : id(0) {}
    Student(int a, int i) : age(a), id(i) {}
    Student(const Student& s) : age(s.age), id(s.id) {}
};
```
每个学生的学号可以不同，一旦创建就固定。进入构造函数体时，成员已经完成初始化，所以 const int id 要在这之前拿到值。初始化列表可以只写一部分成员。实际初始化顺序由成员在类里的声明顺序决定。
如果要给已有学生更新资料并保留学号，可以自己写 operator=，只更新允许修改的字段。后面成绩管理题要求连同学号一起赋值，那里用的是普通 int id。

# 指针和动态数组
## 改地址和改数值
```
int a = 10, b = 20;
int* p = &a;
int* q = p;       // 两个指针都保存 a 的地址
*q = 30;          // a 变成 30
p = &b;           // p 转向 b，q 仍指向 a
*p = 40;          // b 变成 40
```
我会把 p = &b 读成“改 p 指向谁”，把 *p = 40 读成“改它指着的那个数”。对象指针也一样，p->age 和 (*p).age 等价，前提是 p 指向一个有 age 成员的有效对象。

## new 和 delete 怎么配对
```
int* p = new int(10);       // 一个整数，值为 10
int* a = new int[10]{};     // 十个整数，全是 0
delete p;
delete[] a;
```
new int[10] 省掉最后的 {} 时，这十个整数没有初值。new int(*a) 只会用第一个元素创建一个整数。复制整个数组要按长度申请空间，再复制每个元素。
```
int* p1 = new int[3]{10, 20, 30};
int* p2 = p1;
int* p3 = new int[3];
for (int i = 0; i < 3; ++i) p3[i] = p1[i];
p2[0] = 100;   // p1[0] 是 100，p3[0] 仍为 10
delete[] p1;   // p2 此时也悬空了
delete[] p3;
```
两次 new[]，对应两次 delete[]。再对 p2 执行 delete[] 就会重复释放。指针变量离开作用域也不会自动释放它指向的动态数组。

## 浅拷贝、深拷贝和自赋值
我的 Student 类用 int* scores 保存成绩。如果只写 scores = other.scores，两个学生对象就会访问同一份成绩。两个析构函数都去释放这块内存，还会重复释放。
深拷贝要求副本拥有独立的数组。自己写循环和使用 copy 都可以。只要类负责管理这份数组，就一起检查拷贝构造、拷贝赋值、析构这三个地方。

我给 s2 赋值时走过两个极端。直接给 scores 存新地址，旧数组没人释放。先 delete[] 再复制，一旦遇到 s2 = s2，就会读取刚刚释放的内存。即使是两个不同对象，先释放再申请也有申请失败的风险。
下面用临时副本解决。先靠拷贝构造把新数据准备好，交换后旧数组归 temp，函数结束时由它的析构函数释放。swap 需要包含 <utility>。
```
Student& operator=(const Student& other) {
    if (this == &other) return *this;
    Student temp(other);
    std::swap(name, temp.name);
    std::swap(id, temp.id);
    std::swap(n, temp.n);
    std::swap(scores, temp.scores);
    return *this;
}
```

## object3.cpp 里的几个实际错误
我把 n = other.n 写成了 n = other.id。学号是 1、课程有 3 门时，程序只复制一门。学号比课程数大时，还会读出原数组的范围。
平均分函数返回 double 也可能算出 93。因为两个 int 先做整数除法，再转成 double，小数部分已经丢了。用 double sum = 0 累加，280 / 3.0 才会得到约 93.33。
display() 里把学生信息放在外层循环，三门课就会把同一个学生打印三遍。姓名和学号输出一次，循环只负责成绩。
average() const 和 display() const 都能通过 const Student& 调用。末尾的 const 限制通过 this 修改成员。特别注意，scores 指针本身不能改指向，但 scores[0] 仍然能写，查询函数里要自己避免修改数组内容。

# 友元和输出流
## 什么时候需要 friend
我当时的疑问是，直接写一个 public 的 display() 不就行了？如果只想打印信息，当然可以。我后来想写的是 cout << s1，这里的左边是 cout，而学生在右边。把 << 写成普通的非成员函数，两个参数就可以按这个顺序传进来。

若函数需要直接读 name 和 id 这些私有成员，就在类里声明 friend。只调用公开接口时可以省掉友元权限。友元声明放在 public 或 private 区域都可以。在类里定义的这个非成员友元函数没有 this，所以要写 s.name、s.n 和 s.scores[i]。

## return out 到底返回了什么
```
// 写在 Student 类里
friend ostream& operator<<(ostream& out, const Student& s) {
    out << s.name << " " << s.id;
    for (int i = 0; i < s.n; ++i) {
        out << " " << s.scores[i];
    }
    return out;
}
```
cout << s1 相当于 operator<<(cout, s1)。out 是 cout 的别名，s 是 s1 的别名。循环里已经把成绩写出去了，return out 让下一段 << 接着用同一条输出流。
```
cout << s1 << " 平均分 " << s1.average() << '\n';
```
我最初漏写了 return out。只要返回类型写的是 ostream&，执行到结尾就得返回有效的流引用。把换行留给调用者，后面就还能接平均分。写文件时也可以复用这段输出逻辑，所以函数里面统一用 out。

## 友元类和前向声明
```
class Teacher;
class Student {
    int score = 60;
    friend class Teacher;
};
class Teacher {
public:
    void change(Student& s) { s.score = 100; }
};
```
class Teacher; 是前向声明。一个普通函数要同时读取两个类的私有成员，可以让两个类都授予它友元权限。写 friend class Teacher 则让 Teacher 的成员函数都获得访问权限。友元关系是单向的，不会自动传递给朋友的朋友，也不会被继承。
