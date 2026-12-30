# 从 C 转到 C++，我踩过的坑：为什么改了一个学生的成绩，另一个也跟着变了？

我在准备东南大学 553 复试时，做了一道学生成绩管理题。每个学生的课程数都可能不同，练习要求用 new[] 和 delete[] 管理成绩数组。

写到拷贝构造时，我卡在了第二行。两个学生对象各有一个名字，那他们的成绩也天然分开了吗？

```
Student s1("Zhang", 1, 3, a);
Student s2 = s1;
s2.setScore(0, 95);
```

假设 a 里存的是 80、90、100。改完以后，s1 的第一门课还是 80 吗？

这要看 Student 怎么复制那份成绩。以前写 C 的时候，我知道指针存的是地址。换成一个类，把指针藏进 private 以后，我反倒忘了这件事。

这篇按我当时的学习顺序写。前面是 Windows 配置、输入输出和 STL，已经能熟练用 vector 的朋友可以直接跳到第四节。示例按 C++17 编写，短片段省略了头文件和 std::，文末的学生类可以直接编译运行。

## 一、VS Code 能补全代码，为什么还跑不起来？

我在 Windows 上用 VS Code 写 C++。刚开始装完扩展，能补全代码了，还是不知道怎么把 cpp 文件跑起来。后来我把这几样东西分开记。

VS Code 负责编辑，C/C++ 扩展提供补全、跳转和调试支持。把源文件编译成 exe 的是编译器，我用的是 g++。

我选了 MSYS2 的 UCRT64 环境。打开 MSYS2 UCRT64 终端，用它自带的包管理器 pacman 安装 GCC。

```
pacman -S mingw-w64-ucrt-x86_64-gcc
```

这里最容易踩的坑是包名和路径没对上。UCRT64 对应 ucrt64 目录，MINGW64 对应 mingw64 目录。我的笔记里一开始把这两套写法混在了一起。

按 Win + R，输入 sysdm.cpl，在“高级 → 环境变量”里编辑用户 Path，新增安装目录下 ucrt64\bin 的完整路径。比如安装在 D:\msys2，就填 D:\msys2\ucrt64\bin。重开 VS Code 后，在 PowerShell 里检查实际找到的编译器。

```
where.exe g++
g++ --version
```

### 编译和运行

在 cpp 文件所在目录打开 PowerShell。假设文件叫 main.cpp，先编译，成功后再运行。

```
g++ -std=c++17 main.cpp -o main.exe
.\main.exe
```

如果代码修改后运行结果还跟上一次一样，先检查文件有没有保存、刚才编译有没有报错。旧的 exe 可能还在。

用 Code Runner 跑带 cin 的程序时，我遇到过输出面板只能看、不能输入的问题。按 Ctrl + , 打开设置，搜索 Code Runner: Run In Terminal，勾选后重新运行，在终端里输入。

Shift + Alt + F 可以格式化当前文件。

### 中文乱码

我遇到的情况是源码和程序输出都用 UTF-8，终端用的却是代码页 936。可以在同一个终端里先执行下面这行，再运行程序。

```
chcp.com 65001
```

## 二、输入完年龄，名字怎么被跳过去了？

### cin、cout 和 scanf、printf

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

### cin 和 getline 连用，为什么名字读出来是空的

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

### substr 的第二个参数

```
string s = "abcdef";
cout << s.substr(2, 3);  // cde
```

下标从 0 开始。第二个参数是要取的字符个数，所以从 c 开始数三个字符。

## 三、从数组到 STL，我最容易记反的几个细节

### vector 的小括号和大括号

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

### begin、end 和归并时剩下的元素

我原来把 end() 理解成最后一个元素的位置。拿 {10, 20, 30} 来说，最后一个元素是 30，而 end() 在 30 后面。解引用 end() 属于未定义行为。空容器的 begin() 等于 end()，同样不能解引用。

```
vector<int> a{10, 20, 30};
vector<int> c{5, 10, 15};
int i = 1;
c.insert(c.end(), a.begin() + i, a.end());
// c 变成 5 10 15 20 30
```

归并时，一个数组用完了，另一个数组还剩一截。第一个参数表示插到 c 的末尾，后两个参数表示从 a 的下标 i 开始，一直复制到末尾。范围左闭右开，刚好包含最后一个元素。

### 范围遍历

我把冒号读成 Python 里的 in。只想打印就取值，想改原来的元素就加引用。

```
vector<int> v{1, 2, 3};
for (int x : v) cout << x << " ";
for (int& x : v) ++x;  // v 变成 2 3 4
```

### set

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

### map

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

### stack、queue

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

## 四、写到 Student，我才发现自己把三种“等号”混在了一起

### 成绩 83.3，打印出来怎么成了 83？

我第一反应是检查输出格式。后来发现，成绩传进构造函数时，小数就已经丢了。

```
class Student {
public:
    float score;
    Student(int s) { score = s; }
};
Student s(83.3);  // 传给 int s 的时候已经变成了 83
```

把参数也改成 float，再写成 Student(float s) : score(s) {}，就能在初始化时把小数部分保留下来。后来写平均分又踩了一回。假设总分和门数都是 int，280 / 3 先算出 93，即使函数返回 double，小数部分也回不来了。

### 这几行里，到底创建了几个学生？

```
Student s2 = s1;    // 创建新对象，调用拷贝构造
Student& r = s1;    // r 是 s1 的另一个名字
s2 = s1;            // 两个人都已经存在，调用拷贝赋值
```

我一开始看到 & 就想到两个变量成了“命运共同体”。用在第二行还算好记，用在函数声明里就容易搞混。

```
Student& operator=(const Student& other);
```

执行 s2 = s1 时，从右往左读这行代码就容易多了。other 引用右边的 s1，this 指向左边的 s2。最后的 return *this 返回 s2 的引用，所以 s3 = s2 = s1 能接着执行。两个 & 各有自己的作用，s1 和 s2 依然是两个对象。

### 我拿两个指针做了一次最小实验

```
int a[] = {80, 90, 100};
int* p = a;
int* q = p;
q[0] = 95;
cout << p[0];  // 95
```

p 和 q 各自保存了一个地址，两个地址恰好相同。把这两个指针分别放进 s1 和 s2，事情也一样。即使两个学生对象独立，默认的逐成员复制仍会让两个 scores 指向同一块内存。

这还会带来第二个问题。如果两个学生都在析构时执行 delete[] scores，先析构的学生释放了数组，后一个就会重复释放。上面的实验里 a 是局部数组，所以 p 和 q 都不能拿去 delete[]。

### 我怎么确认自己的深拷贝真的写对了

我没有只打印一次副本。刚复制完，深拷贝和浅拷贝打印出来都一样。要改掉副本里的一门成绩，再回头看原件。

还有一个很容易漏过的错误。我把课程数写成过 n = other.id。假如测试时学号刚好是 3，课程也正好有 3 门，这行代码看起来完全正常。后来我干脆让学号和课程数故意不同，再让一个选了两门课的学生接收三门成绩。

## 五、为什么写完输出，还要 return out？

刚开始学友元时，我问过一个问题。写个 public 的 display() 已经能打印学生信息了，为什么还要 friend？

后来我想把成绩和平均分放在同一行，调用处最好能直接写成这样。

```
cout << s1 << " 平均分 " << s1.average() << '\n';
```

这里左边是 cout，右边是 s1。把 operator<< 写成非成员函数，两个参数刚好按这个顺序传进去。如果要直接读取私有的姓名、学号和成绩，就由 Student 把它声明成友元。只通过公有接口取数据时，也可以不用 friend。

我第一次写时，输出完信息就结束了，忘了 return out。把上面的代码拆开，就能看出它的作用。

```
ostream& out = operator<<(cout, s1);
out << " 平均分 " << s1.average() << '\n';
```

第一句已经打印了学生信息。返回的 out 引用的是同一个 cout，所以第二句可以继续写。换行放在调用处，想把平均分接在后面还是另起一行，都由我决定。

## 六、把这些坑放进一份能运行的代码里

下面的例子假设每人至少有一门成绩，传入的数组长度和课程数一致。我用临时副本处理赋值，先复制，再交换。这样旧数组会随临时对象一起释放，自己给自己赋值也能安全处理。

```
#include <iostream>
#include <stdexcept>
#include <string>
#include <utility>
using namespace std;

class Student {
private:
    string name;
    int id;
    int n;
    int* scores;

public:
    Student(const string& studentName, int studentId,
            int count, const int* data)
        : name(studentName), id(studentId), n(count), scores(new int[n]) {
        for (int i = 0; i < n; ++i) {
            scores[i] = data[i];
        }
    }

    Student(const Student& other)
        : Student(other.name, other.id, other.n, other.scores) {}

    Student& operator=(const Student& other) {
        if (this == &other) return *this;
        Student temp(other);
        swap(name, temp.name);
        swap(id, temp.id);
        swap(n, temp.n);
        swap(scores, temp.scores);
        return *this;
    }

    ~Student() {
        delete[] scores;
    }

    void setScore(int index, int score) {
        if (index < 0 || index >= n) {
            throw out_of_range("Invalid course index");
        }
        scores[index] = score;
    }

    double average() const {
        double sum = 0;
        for (int i = 0; i < n; ++i) sum += scores[i];
        return sum / n;
    }

    friend ostream& operator<<(ostream& out, const Student& s) {
        out << s.name << " " << s.id;
        for (int i = 0; i < s.n; ++i) {
            out << " " << s.scores[i];
        }
        return out;
    }
};

int main() {
    int a[] = {80, 90, 100};
    int b[] = {60, 70};
    Student s1("Zhang", 1, 3, a);
    Student s2 = s1;
    Student s3("Li", 2, 2, b);

    s2.setScore(0, 95);
    s3 = s2;
    s3.setScore(1, 85);
    s1 = s1;

    cout << s1 << '\n' << s2 << '\n' << s3 << '\n';
    cout << s3.average() << '\n';
    s3 = s2 = s1;
    cout << s3 << '\n';
}
```

每行依次是姓名、学号和各科成绩。第四行单独输出平均分。

```
Zhang 1 80 90 100
Zhang 1 95 90 100
Zhang 1 95 85 100
93.3333
Zhang 1 80 90 100
```

这里我复制的是一整份学生记录，姓名和学号也跟着复制。前三行最值得看的是开头两门课。第二行的 95 没改掉第一行的 80，第三行的 85 也没改掉第二行的 90。最后再做一次连续赋值，成绩才重新相同。

如果这道题允许用 vector<int>，我会直接拿它存成绩。它自己管理内存，复制后两份成绩各自独立。手写一遍 new[] 和 delete[] 的收获，是我现在知道 vector 替我处理了哪些事。

下次再碰到“复制完怎么一起变了”，我会先画出两个对象，顺着各自的指针往下找。两个箭头落在同一份成绩上，开头那个问题就有了答案。
