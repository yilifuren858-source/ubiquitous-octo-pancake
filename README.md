# ExpressRouting 快递网点配送路径规划系统 — 逐行代码详解

> 本文档对项目全部 C++/Qt 源代码进行逐行解释，涵盖：
>
> - `Containers.h` — 自实现容器库（DynArray / HashMap / MinHeap / Queue）
> - `Graph.h / Graph.cpp` — 有向加权图邻接表实现
> - `Dijkstra.h / Dijkstra.cpp` — Dijkstra 最短路径 + 拓扑排序
> - `OrderManager.h / OrderManager.cpp` — 订单管理 + 文件读写
> - `main.cpp` — 程序入口
> - `MainWindow.h / MainWindow.cpp` — Qt 图形界面

---

# 一、Containers.h — 自实现容器库

文件位置：`Containers.h`

该文件实现了四个基础数据结构，完全不依赖 STL 容器。

---

## 1.1 DynArray — 动态数组

```cpp
template<typename T>
class DynArray {
    T*  data = nullptr;   // 堆数组指针
    int length = 0;       // 当前元素个数
    int capacity = 0;     // 已分配容量
```

- **第 14 行**：`template<typename T>` — 模板声明，`T` 为任意类型参数。
- **第 15 行**：`T* data = nullptr` — data 是指向堆上动态分配的 `T` 类型数组的指针，初始为 `nullptr`。
- **第 16 行**：`int length = 0` — 记录当前数组中实际存储的元素个数。
- **第 17 行**：`int capacity = 0` — 记录当前已分配内存能容纳的元素个数（`capacity >= length`）。

---

```cpp
    void expand() {
        int newCap = capacity ? capacity * 2 : 4;
        T*  newData = new T[newCap];
        for (int i = 0; i < length; ++i)
            newData[i] = data[i];
        delete[] data;
        data = newData;
        capacity = newCap;
    }
```

- **第 19 行**：`expand()` 是私有扩容函数。
- **第 20 行**：如果当前容量为 0（首次扩容），则新容量设为 4；否则翻倍（`capacity * 2`）。翻倍策略保证了均摊 O(1) 插入。
- **第 21 行**：`new T[newCap]` — 在堆上分配新容量的数组。
- **第 22-23 行**：逐元素将旧数据拷贝到新数组。
- **第 24 行**：`delete[] data` — 释放旧数组的内存。
- **第 25-26 行**：更新指针和容量。

---

```cpp
public:
    DynArray() = default;
```

- **第 30 行**：默认构造函数，使用初始化器将 data/length/capacity 设为默认值（`nullptr / 0 / 0`）。

---

```cpp
    DynArray(const DynArray& other) {
        for (int i = 0; i < other.length; ++i)
            push_back(other.data[i]);
    }
```

- **第 32-35 行**：拷贝构造函数。遍历 `other` 的每个元素，逐个调用 `push_back` 复制。这保证了深拷贝。

---

```cpp
    ~DynArray() { delete[] data; }
```

- **第 37 行**：析构函数，释放堆数组内存。

---

```cpp
    DynArray& operator=(const DynArray& other) {
        if (this == &other) return *this;
        delete[] data;
        data = nullptr; length = capacity = 0;
        for (int i = 0; i < other.length; ++i)
            push_back(other.data[i]);
        return *this;
    }
```

- **第 39-46 行**：赋值运算符。
  - **第 40 行**：自赋值检查，避免 `a = a` 时自我销毁。
  - **第 41-42 行**：先释放当前数据，重置状态。
  - **第 43-44 行**：从 `other` 逐个拷贝元素。
  - **第 45 行**：返回自身引用以支持链式赋值。

---

```cpp
    // ---- 增删 ----
    void push_back(const T& value) {
        if (length == capacity) expand();
        data[length++] = value;
    }
```

- **第 49-52 行**：`push_back` — 在尾部追加一个元素。
  - **第 50 行**：如果数组已满，先扩容。
  - **第 51 行**：将值放入尾部，`length` 自增。

```cpp
    void pop_back() {
        if (length > 0) --length;
    }
```

- **第 54-56 行**：`pop_back` — 删除尾部元素。只需将 `length` 减 1，逻辑上删除（数据仍在内存中，但不属于有效区间）。

---

```cpp
    void erase(int index) {
        for (int i = index; i < length - 1; ++i)
            data[i] = data[i + 1];
        --length;
    }
```

- **第 58-62 行**：`erase` — 删除指定位置的元素。
  - **第 59-60 行**：从 `index` 开始，所有后续元素向前移动一位，覆盖被删除元素。
  - **第 61 行**：长度减 1。
  - 时间复杂度 O(n)，因为需要移动元素。

---

```cpp
    template<typename P>
    bool remove_first(P check) {
        for (int i = 0; i < length; ++i)
            if (check(data[i])) { erase(i); return true; }
        return false;
    }
```

- **第 64-69 行**：`remove_first` — 删除第一个满足条件的元素。
  - `template<typename P>` — `P` 是可调用对象（函数/仿函数/lambda）类型。
  - 遍历数组，对每个元素调用 `check(data[i])`，如果返回 `true` 就删除它并返回 `true`；遍历完没找到返回 `false`。

---

```cpp
    template<typename P>
    void remove_all(P check) {
        for (int i = 0; i < length; ) {
            if (check(data[i])) erase(i);
            else ++i;
        }
    }
```

- **第 71-77 行**：`remove_all` — 删除所有满足条件的元素。
  - 注意：当删除元素时，下标 `i` **不递增**，因为后续元素已经前移，需要重新检查当前位置。

---

```cpp
    // ---- 访问 ----
    T&       operator[](int i)       { return data[i]; }
    const T& operator[](int i) const { return data[i]; }
    T&       back()                  { return data[length - 1]; }
    const T& back() const            { return data[length - 1]; }
```

- **第 80-83 行**：
  - `operator[]` — 下标访问，提供非常量和常量两个版本（用于读写 vs 只读）。
  - `back()` — 返回最后一个元素的引用。

---

```cpp
    int  size()  const { return length; }
    bool empty() const { return length == 0; }
    void clear()       { length = 0; }
```

- **第 85-87 行**：
  - `size()` — 返回当前元素个数。
  - `empty()` — 判断是否为空。
  - `clear()` — 逻辑清空（只需 `length = 0`，不用释放内存，后续复用时不需重新分配）。

---

```cpp
    T* begin()             { return data; }
    T* end()               { return data + length; }
    const T* begin() const { return data; }
    const T* end()   const { return data + length; }
```

- **第 89-92 行**：`begin()` / `end()` — 返回指向数据起始和末尾的指针，使得 `DynArray` 支持范围 for 循环（`for (auto& x : arr)`）。

---

## 1.2 HashMap — 开放地址哈希表

```cpp
template<typename V>
class HashMap {
    struct Slot {
        int  key;
        V    value;
        bool used    = false;
        bool deleted = false;
    };
```

- **第 99-106 行**：
  - `HashMap<V>` — 键固定为 `int`，值类型参数为 `V`。
  - `Slot` 是槽位结构体，包含：
    - `key` / `value` — 键值对。
    - `used` — 该槽位是否被使用过（包括当前正在使用和已惰性删除的）。
    - `deleted` — 该槽位是否已被惰性删除（逻辑删除，标记法）。

---

```cpp
    Slot* slots = nullptr;
    int   cap   = 0;
    int   cnt   = 0;
```

- **第 108-110 行**：
  - `slots` — 指向堆上槽位数组的指针。
  - `cap` — 哈希表总容量（槽位数）。
  - `cnt` — 当前有效元素个数（不含已删除的）。

---

```cpp
    unsigned hashIndex(int k) const {
        return (unsigned)k * 2654435761u % (unsigned)cap;
    }
```

- **第 112-114 行**：`hashIndex` — 计算键的哈希桶下标。
  - 使用**乘法哈希法**：将整数键乘以黄金比例近似值 `2654435761u`（`2^32 * (√5-1)/2`，即 Knuth 乘法哈希），然后对容量取模。这种方法能较好地分散整型键。

---

```cpp
    void rebuild(int newCap) {
        Slot* oldSlots = slots;
        int   oldCap   = cap;
        slots = new Slot[newCap]();
        cap   = newCap;
        cnt   = 0;
        for (int i = 0; i < oldCap; ++i)
            if (oldSlots[i].used && !oldSlots[i].deleted)
                (*this)[oldSlots[i].key] = oldSlots[i].value;
        delete[] oldSlots;
    }
```

- **第 116-126 行**：`rebuild` — 重新分配哈希表（扩容或缩容）。
  - 先保存旧数组指针和旧容量。
  - 分配新数组（`new Slot[newCap]()` — 值初始化，所有槽位 `used=false, deleted=false`）。
  - 遍历旧数组，将有效（`used && !deleted`）的键值对通过 `operator[]` 重新插入新表。
  - 删除旧数组。
  - `new Slot[newCap]()` 后的 `()` 保证所有 `Slot` 的 `used` 和 `deleted` 被初始化为 `false`。

---

```cpp
public:
    HashMap(int initCap = 16) : slots(new Slot[initCap]()), cap(initCap), cnt(0) {}
```

- **第 129 行**：构造函数，默认初始容量为 16。使用 `new Slot[initCap]()` 分配并零初始化槽位数组。

---

```cpp
    HashMap(const HashMap& other)
        : slots(new Slot[other.cap]()), cap(other.cap), cnt(other.cnt) {
        for (int i = 0; i < cap; ++i) slots[i] = other.slots[i];
    }
```

- **第 131-134 行**：拷贝构造函数。分配同容量新数组，逐槽位拷贝。

---

```cpp
    ~HashMap() { delete[] slots; }
```

- **第 136 行**：析构函数，释放槽位数组内存。

---

```cpp
    HashMap& operator=(const HashMap& other) {
        if (this == &other) return *this;
        delete[] slots;
        slots = new Slot[other.cap]();
        cap   = other.cap;
        cnt   = other.cnt;
        for (int i = 0; i < cap; ++i) slots[i] = other.slots[i];
        return *this;
    }
```

- **第 138-146 行**：赋值运算符。自赋值检查 → 释放旧内存 → 分配新内存 → 逐槽位拷贝。

---

```cpp
    V& operator[](int k) {
        if (cnt * 2 >= cap) rebuild(cap * 2);
        unsigned i = hashIndex(k);
        int firstDel = -1;
        while (slots[i].used) {
            if (slots[i].deleted) {
                if (firstDel < 0) firstDel = (int)i;
            } else if (slots[i].key == k) {
                return slots[i].value;
            }
            i = (i + 1) % (unsigned)cap;
        }
        int dest = (firstDel >= 0) ? firstDel : (int)i;
        slots[dest] = { k, V{}, true, false };
        ++cnt;
        return slots[dest].value;
    }
```

- **第 149-168 行**：`operator[]` — 插入/访问的核心方法。
  - **第 150 行**：负载因子检查。当 `cnt * 2 >= cap`（即负载因子 ≥ 0.5）时扩容 2 倍。这种及早扩容策略保持哈希表稀疏，减少冲突。
  - **第 152 行**：计算哈希桶下标 `i`。
  - **第 153 行**：`firstDel = -1` — 记录第一个遇到的惰性删除槽位（用于复用）。
  - **第 155-162 行**：线性探测。如果当前槽位被占用：
    - 如果槽位是惰性删除的：记录第一个删除槽位的位置。
    - 如果槽位的键匹配：直接返回其值的引用。
    - 否则继续探测下一个槽位（取模环绕）。
  - **第 164-167 行**：如果没找到，则在合适的空位（优先复用删除槽位）插入新键值对。

---

```cpp
    void set(int k, const V& v) { (*this)[k] = v; }
```

- **第 170 行**：`set` — 简便设置方法，内部调用 `operator[]`。

---

```cpp
    V* find(int k) {
        unsigned i = hashIndex(k), start = i;
        while (slots[i].used) {
            if (!slots[i].deleted && slots[i].key == k)
                return &slots[i].value;
            if ((i = (i + 1) % (unsigned)cap) == start) break;
        }
        return nullptr;
    }
```

- **第 172-180 行**：`find` — 查找键，返回指向值的指针（不存在则返回 `nullptr`）。
  - 线性探测查找，跳过已删除的槽位。
  - 如果绕回起点（表已满且目标不存在），跳出循环。

---

```cpp
    const V* find(int k) const { ... }
```

- **第 181-189 行**：const 版本的 `find`，逻辑相同，返回 const 指针。

---

```cpp
    bool contains(int k) const { return find(k) != nullptr; }
```

- **第 191 行**：`contains` — 检查键是否存在。

---

```cpp
    bool erase(int k) {
        unsigned i = hashIndex(k), start = i;
        while (slots[i].used) {
            if (!slots[i].deleted && slots[i].key == k) {
                slots[i].deleted = true;
                --cnt;
                return true;
            }
            if ((i = (i + 1) % (unsigned)cap) == start) break;
        }
        return false;
    }
```

- **第 193-204 行**：`erase` — 删除键值对。
  - 使用**惰性删除**：找到目标槽位后，将 `deleted` 设为 `true`，有效计数减 1，但不实际清除数据。这样线性探测链不会断裂，保证查找的正确性。

---

```cpp
    int  size()  const { return cnt; }
    bool empty() const { return cnt == 0; }

    void clear() {
        for (int i = 0; i < cap; ++i)
            slots[i].used = slots[i].deleted = false;
        cnt = 0;
    }
```

- **第 206-213 行**：`size()` / `empty()` / `clear()` — 大小、判空、清空（重置所有槽位标记）。

---

```cpp
    template<typename F>
    void forEach(F f) {
        for (int i = 0; i < cap; ++i)
            if (slots[i].used && !slots[i].deleted)
                f(slots[i].key, slots[i].value);
    }
```

- **第 215-226 行**：`forEach` — 遍历所有有效槽位，对每个键值对调用 `f(key, value)`。提供常量和非常量两个版本。

---

## 1.3 MinHeap — 二叉最小堆

```cpp
template<typename T>
struct HeapLess {
    bool operator()(const T& a, const T& b) const { return a < b; }
};
```

- **第 234-236 行**：默认比较器，使用 `<` 运算符比较。`HeapLess<T>` 是一个函数对象（仿函数），满足 `a < b` 时返回 true。

---

```cpp
template<typename T, typename Cmp = HeapLess<T>>
class MinHeap {
    DynArray<T> data;
    Cmp         cmp;
```

- **第 238-241 行**：最小堆模板。
  - `DynArray<T> data` — 用前面实现的动态数组作为底层存储。
  - `Cmp cmp` — 比较器实例，用于决定元素的优先级顺序。

---

```cpp
    void shiftUp(int i) {
        while (i > 0) {
            int parent = (i - 1) / 2;
            if (cmp(data[i], data[parent])) {
                T temp = data[i]; data[i] = data[parent]; data[parent] = temp;
                i = parent;
            } else break;
        }
    }
```

- **第 243-251 行**：`shiftUp`（上浮）— 新元素插入后调整堆。
  - 从节点 i 开始，反复和父节点比较。
  - **第 245 行**：父节点下标为 `(i - 1) / 2`（二叉堆完全二叉树特性）。
  - **第 246 行**：如果当前节点比父节点"更小"（符合比较器），则交换。
  - 继续上浮直到到达根或不再需要交换。

---

```cpp
    void shiftDown(int i) {
        int len = data.size();
        while (true) {
            int best  = i;
            int left  = 2 * i + 1;
            int right = 2 * i + 2;
            if (left < len && cmp(data[left], data[best]))   best = left;
            if (right < len && cmp(data[right], data[best])) best = right;
            if (best == i) break;
            T temp = data[i]; data[i] = data[best]; data[best] = temp;
            i = best;
        }
    }
```

- **第 253-265 行**：`shiftDown`（下沉）— 弹出堆顶后调整堆。
  - 从节点 i 开始，找出 i 和左右子节点中的"最优先"（最小）节点。
  - **第 257-258 行**：左子节点下标 `2*i+1`，右子节点 `2*i+2`。
  - 如果当前节点不是最优先的，则和最优先的子节点交换，继续下沉。

---

```cpp
public:
    bool      empty() const { return data.empty(); }
    const T&  top()   const { return data[0]; }
```

- **第 268-269 行**：`empty()` — 判空；`top()` — 返回堆顶（最小元素）的常量引用。

---

```cpp
    void push(const T& value) {
        data.push_back(value);
        shiftUp(data.size() - 1);
    }
```

- **第 271-274 行**：`push` — 插入元素。
  - 先将元素追加到数组尾部，然后从尾部上浮调整堆。

---

```cpp
    void pop() {
        if (data.empty()) return;
        data[0] = data.back();
        data.pop_back();
        if (!data.empty()) shiftDown(0);
    }
```

- **第 276-281 行**：`pop` — 弹出堆顶。
  - 将最后一个元素移到堆顶，然后删除尾部，最后从根节点下沉调整堆。

---

## 1.4 Queue — 队列（FIFO）

```cpp
template<typename T>
class Queue {
    DynArray<T> data;
    int head = 0;
```

- **第 288-290 行**：队列前端指针 `head` 记录第一个有效元素的下标，避免频繁的数据搬移。

---

```cpp
public:
    bool empty() const    { return head >= data.size(); }
    T&   front()          { return data[head]; }
    void push(const T& v) { data.push_back(v); }
    void pop()            { if (!empty()) ++head; }
    void clear()          { data.clear(); head = 0; }
```

- **第 293-298 行**：
  - `empty()` — `head >= data.size()` 表示没有有效元素（注意：`data.size()` 是历史总入队数，`head` 是已出队数）。
  - `front()` — 返回队首元素。
  - `push()` — 入队，直接追加到动态数组尾部。
  - `pop()` — 出队，只需 `head++`，不实际删除元素（惰性出队）。
  - `clear()` — 清空所有元素。

---

# 二、Graph.h — 图数据结构（头文件）

文件位置：`Graph.h`

```cpp
#pragma once
```

- **第 1 行**：防止头文件被重复包含。

---

```cpp
#include "Containers.h"
#include <string>
```

- **第 9 行**：引入自实现容器库。
- **第 10 行**：引入 `std::string`。

---

## 2.1 Node & Edge 结构体

```cpp
struct Node {
    int id = 0;
    std::string name;
    std::string address;
    double lon = 0;
    double lat = 0;

    Node() = default;
    Node(int nodeId, const std::string& nodeName, const std::string& nodeAddr,
         double nodeLon = 0, double nodeLat = 0)
        : id(nodeId), name(nodeName), address(nodeAddr), lon(nodeLon), lat(nodeLat) {}
};
```

- **第 13-24 行**：`Node` 结构体表示一个网点（顶点）。
  - `id` — 唯一编号。
  - `name` — 城市/网点名称（如"北京总仓"）。
  - `address` — 详细地址。
  - `lon / lat` — 经度/纬度，用于地图坐标映射。
  - 提供了默认构造函数和带参构造函数，其中经纬度有默认值 0。

---

```cpp
struct Edge {
    int    from = 0, to = 0;
    double time = 0;
    double cost = 0;

    Edge() = default;
    Edge(int edgeFrom, int edgeTo, double edgeTime, double edgeCost)
        : from(edgeFrom), to(edgeTo), time(edgeTime), cost(edgeCost) {}
};
```

- **第 27-35 行**：`Edge` 结构体表示一条有向边（运输路线）。
  - `from` / `to` — 起点和终点节点编号。
  - `time` — 运输耗时（小时），即边的第一个权重。
  - `cost` — 运输费用（元），即边的第二个权重。

---

## 2.2 Graph 类

```cpp
class Graph {
public:
    bool  addNode(const Node& node);
    bool  deleteNode(int id);
    bool  updateNode(int id, const Node& node);
    Node*       findNode(int id);
    const Node* findNode(int id) const;

    bool addEdge(const Edge& edge);
    bool deleteEdge(int from, int to);

    const DynArray<Edge>& getNeighbors(int id) const;
    DynArray<int>         getAllNodeIds() const;
    bool hasNode(int id) const;
    int  nodeCount() const;
    int  edgeCount() const;
    void clear();

private:
    HashMap<Node>           nodes;
    HashMap<DynArray<Edge>> adj;
    static const DynArray<Edge> emptyAdj;
};
```

- **第 38-63 行**：`Graph` 类，以**邻接表**存储有向加权图。

| 方法                  | 说明                                           |
| --------------------- | ---------------------------------------------- |
| `addNode`             | 添加节点（重复检查、空名检查）                 |
| `deleteNode`          | 删除节点及所有关联边                           |
| `updateNode`          | 修改节点信息                                   |
| `findNode`            | 按编号查找节点（const 和非 const 版本）        |
| `addEdge`             | 添加有向边（端点存在性、自环、负权、重复检查） |
| `deleteEdge`          | 删除有向边                                     |
| `getNeighbors`        | 获取某节点的所有出边（邻接表）                 |
| `getAllNodeIds`       | 获取所有节点编号                               |
| `nodeCount/edgeCount` | 节点/边数量                                    |
| `clear`               | 清空图                                         |

- **第 60 行**：`HashMap<Node> nodes` — 节点表（编号 → 节点信息）。
- **第 61 行**：`HashMap<DynArray<Edge>> adj` — 邻接表（节点编号 → 出边数组）。
- **第 62 行**：`static const DynArray<Edge> emptyAdj` — 静态空邻接表引用，用于 `getNeighbors` 的默认返回值，避免返回空指针。

---

# 三、Graph.cpp — 图实现

文件位置：`Graph.cpp`

---

## 3.1 静态空邻接表

```cpp
const DynArray<Edge> Graph::emptyAdj;
```

- **第 8 行**：定义静态成员变量，作为 `getNeighbors` 查询不存在的节点时的默认返回值。

---

## 3.2 节点 CRUD

```cpp
bool Graph::addNode(const Node& node) {
    if (node.name.empty()) {
        std::cerr << "[警告] 添加节点失败：名称为空\n";
        return false;
    }
    if (nodes.contains(node.id)) {
        std::cerr << "[警告] 添加节点失败：编号 " << node.id << " 已存在\n";
        return false;
    }
    nodes.set(node.id, node);
    adj[node.id];
    std::cout << "[OK] 添加节点：[" << node.id << "] " << node.name << "\n";
    return true;
}
```

- **第 14-27 行**：`addNode` — 添加节点。
  - 先检查名称是否为空。
  - 再检查编号是否已存在。
  - 在 `nodes` 中插入节点。
  - **第 24 行**：`adj[node.id]` — 在邻接表中为该节点初始化一个空出边列表（`operator[]` 会自动创建空 `DynArray`）。
  - 打印成功日志。

---

```cpp
bool Graph::deleteNode(int id) {
    if (!nodes.contains(id)) {
        std::cerr << "[警告] 删除失败：节点 " << id << " 不存在\n";
        return false;
    }
    nodes.erase(id);
    adj.erase(id);
    adj.forEach([id](int, DynArray<Edge>& edges) {
        edges.remove_all([id](const Edge& e) { return e.to == id; });
    });
    std::cout << "[OK] 删除节点：" << id << "\n";
    return true;
}
```

- **第 29-44 行**：`deleteNode` — 删除节点。
  - 从 `nodes` 和 `adj` 中删除该节点。
  - **第 38-40 行**：遍历所有其他节点的邻接表，删除所有指向该节点的入边（`remove_all` 配合 lambda 匹配 `e.to == id`）。

---

```cpp
bool Graph::updateNode(int id, const Node& node) {
    if (!nodes.contains(id)) {
        std::cerr << "[警告] 修改失败：节点不存在\n";
        return false;
    }
    if (node.name.empty()) {
        std::cerr << "[警告] 修改失败：名称为空\n";
        return false;
    }
    Node updated = node;
    updated.id = id;
    nodes.set(id, updated);
    std::cout << "[OK] 修改节点：" << id << "\n";
    return true;
}
```

- **第 46-60 行**：`updateNode` — 修改节点信息。
  - 强制将要修改的节点的 `id` 设为原 id（防止传入的 `node` 有不同 id）。
  - 名称不能为空。

---

```cpp
Node* Graph::findNode(int id)             { return nodes.find(id); }
const Node* Graph::findNode(int id) const { return nodes.find(id); }
```

- **第 62-63 行**：`findNode` 委托给 `HashMap::find`。

---

## 3.3 边 CRUD

```cpp
bool Graph::addEdge(const Edge& edge) {
    if (!nodes.contains(edge.from) || !nodes.contains(edge.to)) {
        std::cerr << "[警告] 添加边失败：节点不存在\n";
        return false;
    }
    if (edge.from == edge.to) {
        std::cerr << "[警告] 添加边失败：不允许自环\n";
        return false;
    }
    if (edge.time < 0 || edge.cost < 0) {
        std::cerr << "[警告] 添加边失败：权重不能为负\n";
        return false;
    }
    DynArray<Edge>& edgeList = adj[edge.from];
    for (int i = 0; i < edgeList.size(); ++i)
        if (edgeList[i].to == edge.to) {
            std::cerr << "[警告] 边 " << edge.from << "→" << edge.to << " 已存在\n";
            return false;
        }
    edgeList.push_back(edge);
    std::cout << "[OK] 添加边：..." << "\n";
    return true;
}
```

- **第 69-95 行**：`addEdge` — 添加有向边。
  - 多条检查：起点终点存在性、自环、负权重、重复边。
  - 通过 `adj[edge.from]` 获取邻接表项，然后 `push_back`。

---

```cpp
bool Graph::deleteEdge(int from, int to) {
    DynArray<Edge>* found = adj.find(from);
    if (!found) {
        std::cerr << "[警告] 删除边失败：起点不存在\n";
        return false;
    }
    bool ok = found->remove_first([to](const Edge& e) { return e.to == to; });
    if (!ok) {
        std::cerr << "[警告] 删除边失败：边 " << from << "→" << to << " 不存在\n";
        return false;
    }
    std::cout << "[OK] 删除边：...\n";
    return true;
}
```

- **第 97-110 行**：`deleteEdge` — 删除边。通过 `remove_first` 按条件匹配 `to` 来删除。

---

## 3.4 查询

```cpp
const DynArray<Edge>& Graph::getNeighbors(int id) const {
    const DynArray<Edge>* found = adj.find(id);
    return found ? *found : emptyAdj;
}
```

- **第 116-119 行**：返回邻接表引用。如果节点不存在，返回静态 `emptyAdj` 引用（避免返回空引用或创建临时对象）。

---

```cpp
DynArray<int> Graph::getAllNodeIds() const {
    DynArray<int> ids;
    nodes.forEach([&](int id, const Node&) { ids.push_back(id); });
    return ids;
}
```

- **第 121-125 行**：遍历 `HashMap`，收集所有节点编号。

---

```cpp
int Graph::edgeCount() const {
    int total = 0;
    adj.forEach([&](int, const DynArray<Edge>& edges) { total += edges.size(); });
    return total;
}
```

- **第 130-134 行**：遍历邻接表，累加每个节点的出边数量。

---

# 四、Dijkstra.h — 最短路径算法（头文件）

文件位置：`Dijkstra.h`

```cpp
struct PathResult {
    DynArray<int> path;
    double totalTime = 0;
    double totalCost = 0;
    bool   reachable = false;
};
```

- **第 9-14 行**：`PathResult` 存储一条路径的计算结果。
  - `path` — 路径节点序列（从起点到终点）。
  - `totalTime` — 总耗时（小时）。
  - `totalCost` — 总费用（元）。
  - `reachable` — 是否可达。

---

```cpp
struct TopoResult {
    bool          hasCycle = false;
    DynArray<int> order;
    DynArray<int> cycleNodes;
};
```

- **第 17-21 行**：`TopoResult` 存储拓扑排序结果。
  - `hasCycle` — 是否存在环路。
  - `order` — 拓扑序列。
  - `cycleNodes` — 环路涉及节点。

---

```cpp
class Dijkstra {
public:
    static HashMap<PathResult> shortestTimeFrom(const Graph& graph, int start);
    static PathResult cheapestPath(const Graph& graph, int start, int target);
};
```

- **第 26-33 行**：`Dijkstra` 类（全是静态方法）。
  - `shortestTimeFrom` — 单源最短耗时，返回从起点到**所有节点**的路径结果 `HashMap<PathResult>`。
  - `cheapestPath` — 两点间最低费用路径。

---

```cpp
class TopoSort {
public:
    static TopoResult sort(const Graph& graph, const DynArray<int>& nodeIds);
};
```

- **第 39-41 行**：`TopoSort::sort` — 对指定节点子集进行拓扑排序。

---

# 五、Dijkstra.cpp — 最短路径算法实现

文件位置：`Dijkstra.cpp`

---

## 5.1 辅助函数

```cpp
static const double INF = 1e18;
```

- **第 9 行**：定义一个极大值（1e18）代表"无穷远"距离，用于初始化。

---

```cpp
struct HeapItem { double dist; int node; };
struct HeapItemCmp { bool operator()(const HeapItem& a, const HeapItem& b) const { return a.dist < b.dist; } };
```

- **第 12-13 行**：
  - `HeapItem` — 优先队列元素，含距离和节点编号。
  - `HeapItemCmp` — 自定义比较器，按 `dist` 比较（最小堆）。

---

```cpp
static DynArray<int> rebuildPath(const HashMap<int>& prev, int target) {
    DynArray<int> path;
    for (int cur = target; cur != -1; ) {
        path.push_back(cur);
        const int* pp = prev.find(cur);
        cur = pp ? *pp : -1;
    }
    for (int l = 0, r = path.size() - 1; l < r; ++l, --r) {
        int temp = path[l]; path[l] = path[r]; path[r] = temp;
    }
    return path;
}
```

- **第 16-28 行**：`rebuildPath` — 从 `prev`（前驱节点映射）回溯重建路径。
  - 从目标节点开始，不断通过 `prev.find(cur)` 找前驱，直到遇到 `-1`（起点哨兵）。
  - 得到的是逆序路径（终点→起点），**第 24-26 行**通过双指针翻转得到正序（起点→终点）。

---

```cpp
static void initMaps(const DynArray<int>& ids,
                     HashMap<double>& dist, HashMap<double>& aux,
                     HashMap<int>& prev) {
    for (int i = 0; i < ids.size(); ++i) {
        dist[ids[i]] = INF;
        aux[ids[i]] = INF;
        prev[ids[i]] = -1;
    }
}
```

- **第 31-39 行**：初始化所有节点的距离为 `INF`，前驱为 `-1`。

---

## 5.2 shortestTimeFrom — 单源最短耗时

```cpp
HashMap<PathResult> Dijkstra::shortestTimeFrom(const Graph& graph, int start) {
    if (!graph.hasNode(start)) {
        std::cerr << "[错误] Dijkstra 起点 " << start << " 不存在\n";
        return {};
    }
```

- **第 44-48 行**：检查起点是否存在，不存在则返回空 `HashMap`。

---

```cpp
    DynArray<int> ids = graph.getAllNodeIds();
    HashMap<double> minTime;
    HashMap<double> minCost;
    HashMap<int>    prev;
    initMaps(ids, minTime, minCost, prev);
    minTime[start] = minCost[start] = 0;
```

- **第 50-55 行**：初始化三个 HashMap。
  - `minTime` — 从起点到各节点的最短耗时。
  - `minCost` — 对应路径的总费用（跟随耗时路径）。
  - `prev` — 前驱节点，用于路径回溯。
  - 起点的距离设为 0。

---

```cpp
    MinHeap<HeapItem, HeapItemCmp> heap;
    heap.push({ 0.0, start });
```

- **第 57-58 行**：创建最小堆（优先队列），将起点入队，距离为 0。

---

```cpp
    while (!heap.empty()) {
        HeapItem cur = heap.top(); heap.pop();

        double* curDist = minTime.find(cur.node);
        if (!curDist || cur.dist > *curDist) continue;
```

- **第 60-65 行**：Dijkstra 主循环。
  - 取出堆顶（当前距离最小的节点）。
  - **第 64-65 行**：**惰性删除** — 如果堆顶的距离大于已记录的最短距离，说明这是一个过时的旧条目，直接跳过。这是堆优化的标准技巧，避免了手动更新堆中已有元素的复杂操作。

---

```cpp
        for (const Edge& edge : graph.getNeighbors(cur.node)) {
            double newDist = *curDist + edge.time;
            double* oldDist = minTime.find(edge.to);
            if (oldDist && newDist < *oldDist) {
                *oldDist = newDist;
                *minCost.find(edge.to) = *minCost.find(cur.node) + edge.cost;
                prev[edge.to] = cur.node;
                heap.push({ newDist, edge.to });
            }
        }
    }
```

- **第 68-78 行**：松弛操作。
  - 对当前节点的每个邻居，计算新的距离 `curDist + edge.time`。
  - 如果新距离小于已记录的旧距离，则更新：
    - 更新 `minTime`、`minCost`（路径跟随耗时路径走，所以费用也同步更新）。
    - 更新 `prev` 前驱。
    - 将新距离入堆（旧距离仍留在堆中，后续会被惰性删除）。

---

```cpp
    HashMap<PathResult> result;
    for (int i = 0; i < ids.size(); ++i) {
        PathResult pr;
        double* d = minTime.find(ids[i]);
        if ((pr.reachable = (d && *d != INF))) {
            pr.totalTime = *d;
            pr.totalCost = *minCost.find(ids[i]);
            pr.path = rebuildPath(prev, ids[i]);
        }
        result.set(ids[i], pr);
    }
    return result;
}
```

- **第 81-93 行**：构建结果。
  - 遍历所有节点，检查其 `minTime` 是否可达（非 INF）。
  - 如果可达，填充时间、费用和路径。
  - 返回以节点编号为键的 `HashMap<PathResult>`。

---

## 5.3 cheapestPath — 两点最低费用

```cpp
PathResult Dijkstra::cheapestPath(const Graph& graph, int start, int target) {
    if (!graph.hasNode(start) || !graph.hasNode(target)) {
        std::cerr << "[错误] cheapestPath：节点不存在\n";
        return {};
    }
```

- **第 98-102 行**：检查起点和终点是否存在。

```cpp
    DynArray<int> ids = graph.getAllNodeIds();
    HashMap<double> minCost;
    HashMap<double> totalTime;
    HashMap<int>    prev;
    initMaps(ids, minCost, totalTime, prev);
    minCost[start] = totalTime[start] = 0;
```

- **第 104-109 行**：与最短耗时完全对称，但这次在 `minCost` 上运行 Dijkstra，`totalTime` 跟随记录。

---

```cpp
    MinHeap<HeapItem, HeapItemCmp> heap;
    heap.push({ 0.0, start });

    while (!heap.empty()) {
        HeapItem cur = heap.top(); heap.pop();
        double* curDist = minCost.find(cur.node);
        if (!curDist || cur.dist > *curDist) continue;

        for (const Edge& edge : graph.getNeighbors(cur.node)) {
            double newDist = *curDist + edge.cost;
            double* oldDist = minCost.find(edge.to);
            if (oldDist && newDist < *oldDist) {
                *oldDist = newDist;
                *totalTime.find(edge.to) = *totalTime.find(cur.node) + edge.time;
                prev[edge.to] = cur.node;
                heap.push({ newDist, edge.to });
            }
        }
    }
```

- **第 111-129 行**：与 `shortestTimeFrom` 完全相同的算法结构，只是用 `cost` 替代了 `time`。

---

```cpp
    PathResult pr;
    double* d = minCost.find(target);
    if ((pr.reachable = (d && *d != INF))) {
        pr.totalCost = *d;
        pr.totalTime = *totalTime.find(target);
        pr.path = rebuildPath(prev, target);
    }
    return pr;
}
```

- **第 131-139 行**：只返回目标节点的结果，而非全部节点。

---

## 5.4 TopoSort::sort — Kahn 拓扑排序

```cpp
TopoResult TopoSort::sort(const Graph& graph, const DynArray<int>& nodeIds) {
    TopoResult result;
    if (nodeIds.empty()) return result;
```

- **第 144-146 行**：空集直接返回。

---

```cpp
    HashMap<bool> inSubSet;
    for (int i = 0; i < nodeIds.size(); ++i)
        inSubSet.set(nodeIds[i], true);
```

- **第 148-151 行**：建立子集查找表。将传入的 `nodeIds` 中所有节点标记为"在子集中"，用于后续判断边的终点是否属于子集。

---

```cpp
    HashMap<int> ruDu;
    for (int i = 0; i < nodeIds.size(); ++i) ruDu[nodeIds[i]] = 0;
    for (int i = 0; i < nodeIds.size(); ++i)
        for (const Edge& edge : graph.getNeighbors(nodeIds[i]))
            if (inSubSet.contains(edge.to)) ++ruDu[edge.to];
```

- **第 154-158 行**：统计子集内入度。
  - `ruDu` 存储每个节点的入度（入边数量，Rù Dù，拼音命名）。
  - 遍历子集中每个节点，对其所有出边，如果终点在子集中，则终点的入度加 1。

---

```cpp
    Queue<int> queue;
    for (int i = 0; i < nodeIds.size(); ++i)
        if (ruDu[nodeIds[i]] == 0) queue.push(nodeIds[i]);
```

- **第 161-163 行**：将所有入度为 0 的节点入队。

---

```cpp
    while (!queue.empty()) {
        int node = queue.front(); queue.pop();
        result.order.push_back(node);
        for (const Edge& edge : graph.getNeighbors(node))
            if (inSubSet.contains(edge.to) && --ruDu[edge.to] == 0)
                queue.push(edge.to);
    }
```

- **第 166-172 行**：BFS 拓扑排序。
  - 取出队首节点，加入拓扑序列。
  - 对其所有出边，如果终点在子集中，将终点入度减 1；减完后入度为 0 则入队。
  - 这就是 Kahn 算法的核心：不断移除入度为 0 的节点。

---

```cpp
    if (result.order.size() < nodeIds.size()) {
        result.hasCycle = true;
        HashMap<bool> sorted;
        for (int i = 0; i < result.order.size(); ++i)
            sorted.set(result.order[i], true);
        for (int i = 0; i < nodeIds.size(); ++i)
            if (!sorted.contains(nodeIds[i]))
                result.cycleNodes.push_back(nodeIds[i]);
    }
    return result;
}
```

- **第 175-184 行**：判环。
  - 如果拓扑序列节点数 < 子集总节点数，说明存在环路。
  - 找出未出现在拓扑序列中的节点（即环路节点）。
  - 这些节点由于相互依赖（环），入度永远无法降到 0。

---

# 六、OrderManager.h — 订单管理（头文件）

文件位置：`OrderManager.h`

```cpp
struct Order {
    int orderId;
    int srcNode, dstNode;
    std::string goods;
    bool preferTime = false;

    Order() = default;
    Order(int id, int src, int dst, const std::string& goodsName, bool useTime)
        : orderId(id), srcNode(src), dstNode(dst), goods(goodsName), preferTime(useTime) {}
};
```

- **第 10-19 行**：`Order` 结构体。
  - `orderId` — 订单号。
  - `srcNode / dstNode` — 起/终点节点编号。
  - `goods` — 货物描述。
  - `preferTime` — 优化偏好：`true`=最短耗时，`false`=最低费用。

---

```cpp
struct DeliveryPlan {
    Order order;
    PathResult result;
};
```

- **第 22-25 行**：`DeliveryPlan` — 配送计划，包含订单信息和计算结果。

```cpp
class OrderManager {
public:
    bool addOrder(const Order& order);
    bool removeOrder(int id);
    void listOrders() const;
    void clear() { orderList.clear(); }
    DynArray<DeliveryPlan> planAllOrders(const Graph& graph) const;
    TopoResult planBatchSequence(const Graph& graph) const;
    const DynArray<Order>& getOrders() const { return orderList; }
private:
    DynArray<Order> orderList;
};
```

- **第 30-47 行**：`OrderManager` 管理订单列表。

---

```cpp
class FileManager {
public:
    static bool loadNetwork(const std::string& filePath, Graph& graph);
    static bool saveNetwork(const std::string& filePath, const Graph& graph);
    static bool loadOrders(const std::string& filePath, OrderManager& orderMgr);
    static bool savePlans(const std::string& filePath, const Graph& graph,
                          const DynArray<DeliveryPlan>& plans);
};
```

- **第 52-59 行**：`FileManager` 是静态工具类，处理所有文件 I/O。

---

# 七、OrderManager.cpp — 订单管理实现

文件位置：`OrderManager.cpp`

---

## 7.1 订单管理

### addOrder

```cpp
bool OrderManager::addOrder(const Order& order) {
    for (int i = 0; i < orderList.size(); ++i)
        if (orderList[i].orderId == order.orderId) {
            std::cerr << "[警告] 订单 " << order.orderId << " 已存在\n";
            return false;
        }
    orderList.push_back(order);
    std::cout << "[OK] 添加订单 " << order.orderId << ": "
              << order.srcNode << "→" << order.dstNode << "\n";
    return true;
}
```

- **第 17-27 行**：添加订单前检查订单号是否重复。

### removeOrder

```cpp
bool OrderManager::removeOrder(int id) {
    bool ok = orderList.remove_first([id](const Order& o) { return o.orderId == id; });
    if (!ok) {
        std::cerr << "[警告] 订单 " << id << " 不存在\n";
        return false;
    }
    std::cout << "[OK] 删除订单 " << id << "\n";
    return true;
}
```

- **第 29-37 行**：使用 `DynArray::remove_first` 按订单号匹配删除。

---

### listOrders

```cpp
void OrderManager::listOrders() const {
    if (orderList.empty()) { std::cout << "  （当前无订单）\n"; return; }
    // ... 格式化输出所有订单
}
```

- **第 39-56 行**：以表格形式输出所有订单信息，包含订单号、起终点、货物、优化目标。

---

### planAllOrders

```cpp
DynArray<DeliveryPlan> OrderManager::planAllOrders(const Graph& graph) const {
    DynArray<DeliveryPlan> plans;
    for (int i = 0; i < orderList.size(); ++i) {
        DeliveryPlan plan;
        plan.order = orderList[i];
        if (orderList[i].preferTime) {
            auto allPaths = Dijkstra::shortestTimeFrom(graph, orderList[i].srcNode);
            PathResult* found = allPaths.find(orderList[i].dstNode);
            plan.result = found ? *found : PathResult{};
        } else {
            plan.result = Dijkstra::cheapestPath(graph, orderList[i].srcNode, orderList[i].dstNode);
        }
        plans.push_back(plan);
    }
    return plans;
}
```

- **第 58-75 行**：批量规划所有订单。
  - 对每个订单，根据 `preferTime` 选择最短耗时或最低费用算法。
  - 注意 `shortestTimeFrom` 返回所有节点的结果，需要从中取出目标节点的结果。

---

### planBatchSequence

```cpp
TopoResult OrderManager::planBatchSequence(const Graph& graph) const {
    HashMap<bool> seen;
    DynArray<int> nodeIds;
    for (int i = 0; i < orderList.size(); ++i) {
        if (!seen.contains(orderList[i].srcNode)) {
            seen.set(orderList[i].srcNode, true);
            nodeIds.push_back(orderList[i].srcNode);
        }
        if (!seen.contains(orderList[i].dstNode)) {
            seen.set(orderList[i].dstNode, true);
            nodeIds.push_back(orderList[i].dstNode);
        }
    }
    return TopoSort::sort(graph, nodeIds);
}
```

- **第 77-91 行**：收集所有订单涉及的去重节点集合，调用 `TopoSort::sort` 进行拓扑排序，得到批次配送顺序。

---

## 7.2 文件读写

### loadNetwork

```cpp
bool FileManager::loadNetwork(const string& filePath, Graph& graph) {
    std::ifstream inFile(filePath);
    if (!inFile) { std::cerr << "[错误] 无法打开路网文件：" << filePath << "\n"; return false; }
    graph.clear();
    string line, section;
    int nodeCnt = 0, edgeCnt = 0;
```

- **第 97-106 行**：打开文件，初始化状态。

```cpp
    while (std::getline(inFile, line)) {
        if (line.empty()) continue;
        if (line[0] == '#') {
            if (line.find("NODES") != string::npos)       section = "N";
            else if (line.find("EDGES") != string::npos)  section = "E";
            continue;
        }
```

- **第 108-115 行**：解析段落标记。
  - 以 `#` 开头的行是段落标记。`# NODES` 切换为节点段，`# EDGES` 切换为边段。

```cpp
        if (section == "N") {
            DynArray<string> words;
            string word;
            std::istringstream stream(line);
            while (stream >> word) words.push_back(word);
            if (words.size() >= 4) {
                int    nodeId   = std::stoi(words[0]);
                string nodeName = words[1];
                double nodeLon  = std::stod(words[words.size() - 2]);
                double nodeLat  = std::stod(words[words.size() - 1]);
                string nodeAddr;
                for (int j = 2; j + 2 < words.size(); ++j) {
                    if (j > 2) nodeAddr += " ";
                    nodeAddr += words[j];
                }
                if (graph.addNode(Node(nodeId, nodeName, nodeAddr, nodeLon, nodeLat)))
                    ++nodeCnt;
            }
        }
```

- **第 118-138 行**：解析节点行。
  - 格式：`编号 名称 地址... 经度 纬度`
  - 第一词 = 编号，第二词 = 名称，倒数第二词 = 经度，倒数第一词 = 纬度。
  - 中间的所有词拼接为地址（支持多词地址）。

```cpp
        } else if (section == "E") {
            std::istringstream stream(line);
            int from, to; double time, cost;
            if (stream >> from >> to >> time >> cost) {
                if (graph.addEdge(Edge(from, to, time, cost))) ++edgeCnt;
            }
        }
    }
    std::cout << "[OK] 路网导入：" << nodeCnt << " 节点 / " << edgeCnt << " 边\n";
    return true;
}
```

- **第 139-149 行**：解析边行。格式：`起点 终点 耗时 费用`

---

### saveNetwork

```cpp
bool FileManager::saveNetwork(const string& filePath, const Graph& graph) {
    std::ofstream outFile(filePath);
    if (!outFile) { std::cerr << "[错误] 无法写入：" << filePath << "\n"; return false; }
    DynArray<int> ids = graph.getAllNodeIds();
    // 排序（冒泡）
    for (int i = 0; i < ids.size() - 1; ++i)
        for (int j = i + 1; j < ids.size(); ++j)
            if (ids[i] > ids[j]) { int temp = ids[i]; ids[i] = ids[j]; ids[j] = temp; }
    outFile << "# NODES\n";
    for (int i = 0; i < ids.size(); ++i) {
        const Node* node = graph.findNode(ids[i]);
        if (node) outFile << node->id << " " << node->name << " " << node->address
                          << " " << node->lon << " " << node->lat << "\n";
    }
    outFile << "# EDGES\n";
    outFile << std::fixed << std::setprecision(2);
    for (int i = 0; i < ids.size(); ++i) {
        const DynArray<Edge>& edgeList = graph.getNeighbors(ids[i]);
        for (int j = 0; j < edgeList.size(); ++j)
            outFile << edgeList[j].from << " " << edgeList[j].to << " "
                    << edgeList[j].time << " " << edgeList[j].cost << "\n";
    }
    std::cout << "[OK] 路网已保存：" << filePath << "\n";
    return true;
}
```

- **第 152-182 行**：`saveNetwork` — 将路网写入文件。
  - 节点按编号排序后写入（格式与读入兼容）。
  - 边写入 `from to time cost` 格式。

---

### loadOrders

```cpp
bool FileManager::loadOrders(const string& filePath, OrderManager& orderMgr) {
    std::ifstream inFile(filePath);
    if (!inFile) { std::cerr << "[错误] 无法打开订单文件：" << filePath << "\n"; return false; }
    int count = 0;
    string line;
    while (std::getline(inFile, line)) {
        if (line.empty() || line[0] == '#') continue;
        std::istringstream stream(line);
        int orderId, src, dst, useTime;
        string goodsName;
        if (stream >> orderId >> src >> dst >> goodsName >> useTime) {
            if (orderMgr.addOrder(Order(orderId, src, dst, goodsName, useTime != 0)))
                ++count;
        }
    }
    std::cout << "[OK] 导入订单：" << count << " 条\n";
    return true;
}
```

- **第 184-207 行**：加载订单文件。
  - 格式：`订单号 起点 终点 货物 优化目标（1=最短耗时, 0=最低费用）`
  - 以 `#` 开头的行被跳过。

---

### savePlans

```cpp
bool FileManager::savePlans(const string& filePath, const Graph&,
                             const DynArray<DeliveryPlan>& plans) {
    std::ofstream outFile(filePath);
    if (!outFile) { std::cerr << "[错误] 无法写入配送方案：" << filePath << "\n"; return false; }
    outFile << std::fixed << std::setprecision(2) << "# 配送方案\n";
    for (int i = 0; i < plans.size(); ++i) {
        const Order& order = plans[i].order;
        const PathResult& pathRes = plans[i].result;
        outFile << order.orderId << " " << order.goods << " "
                << (order.preferTime ? "最短耗时" : "最低费用") << " ";
        if (!pathRes.reachable) { outFile << "不可达\n"; continue; }
        outFile << "耗时" << pathRes.totalTime << "h 费用" << pathRes.totalCost << "元 路径: ";
        for (int j = 0; j < pathRes.path.size(); ++j) {
            outFile << pathRes.path[j];
            if (j + 1 < pathRes.path.size()) outFile << "→";
        }
        outFile << "\n";
    }
    std::cout << "[OK] 方案已保存：" << filePath << "\n";
    return true;
}
```

- **第 209-240 行**：`savePlans` — 将配送方案写入文件。
  - 每条方案输出：订单号、货物、优化目标、时间、费用、路径。

---

# 八、main.cpp — 程序入口

文件位置：`main.cpp`

```cpp
#include <QApplication>
#include <QDir>
#include "MainWindow.h"

int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    QDir::setCurrent(QCoreApplication::applicationDirPath());
    MainWindow win;
    win.show();
    return app.exec();
}
```

| 行           | 说明                                                         |
| ------------ | ------------------------------------------------------------ |
| **第 17 行** | 创建 `QApplication` 对象，管理应用程序资源。`argc/argv` 用于解析命令行参数。 |
| **第 20 行** | `QDir::setCurrent(QCoreApplication::applicationDirPath())` — 将工作目录切换到可执行文件所在目录。这是为了确保 `data/` 相对路径能正确解析。在 Qt Creator 中运行程序时，工作目录可能是 `build/` 目录，切换到 exe 所在目录可以保证数据文件路径的相对性。 |
| **第 22 行** | 创建主窗口（此时构造函数中会加载路网数据）。                 |
| **第 23 行** | 显示主窗口。                                                 |
| **第 24 行** | `app.exec()` — 进入 Qt 事件循环，程序在此阻塞直到窗口关闭。  |

---

# 九、MainWindow.h — 主窗口头文件

文件位置：`MainWindow.h`

---

## 9.1 GraphWidget — 画布控件

```cpp
class GraphWidget : public QWidget {
    Q_OBJECT
```

- **第 19 行**：`Q_OBJECT` 宏必须出现在所有定义了信号/槽的 QObject 子类中，启用 Qt 的元对象系统。

```cpp
public:
    explicit GraphWidget(QWidget* parent = nullptr);
    void setGraph(const Graph* graph);
    void setHighlight(const DynArray<int>& nodeList, const DynArray<int>& edgeSrcList,
                      const DynArray<int>& edgeDstList, int start, int target);
    void clearHighlight();
```

- **第 23-28 行**：
  - `setGraph` — 设置要显示的图。
  - `setHighlight` — 设置高亮路径（节点列表、边列表、起点、终点）。
  - `clearHighlight` — 清除高亮。

```cpp
signals:
    void nodeHovered(int id);
    void nodeClicked(int id);
```

- **第 30-32 行**：信号声明。鼠标悬停/点击节点时发射信号，`MainWindow` 可以连接这些信号实现状态栏显示等功能。

```cpp
protected:
    void paintEvent(QPaintEvent*) override;
    void mouseMoveEvent(QMouseEvent*) override;
    void mousePressEvent(QMouseEvent*) override;
    void resizeEvent(QResizeEvent*) override;
```

- **第 35-38 行**：重写 Qt 事件。
  - `paintEvent` — 绘制画布内容。
  - `mouseMoveEvent` — 鼠标移动检测悬停。
  - `mousePressEvent` — 鼠标点击检测。
  - `resizeEvent` — 窗口大小变化时重算坐标。

```cpp
private:
    const Graph* graphPtr = nullptr;
    HashMap<QPointF> nodePos;
    DynArray<int> hlNodes, hlEdgeSrc, hlEdgeDst;
    int startHL = -1, targetHL = -1, hoverNode = -1;
    static constexpr float nodeRadius = 18.0f;
```

- **第 41-55 行**：私有成员。
  - `graphPtr` — 指向要渲染的图的指针（不拥有所有权）。
  - `nodePos` — 节点编号到屏幕坐标的映射。
  - `hlNodes/hlEdgeSrc/hlEdgeDst` — 高亮路径数据。
  - `startHL/targetHL` — 起点/终点编号（专用颜色高亮）。
  - `hoverNode` — 当前鼠标悬停的节点编号。
  - `nodeRadius` — 节点绘制半径。

- **第 56-61 行**：私有辅助方法。
  - `updatePositions` — 计算经纬度到屏幕坐标的映射。
  - `isNodeHL/isEdgeHL` — 判断节点/边是否在高亮列表中。
  - `nodeAt` — 根据屏幕坐标寻找节点。
  - `drawEdge/drawNode` — 绘制边和节点的具体实现。

---

## 9.2 MainWindow — 主窗口

```cpp
class MainWindow : public QMainWindow {
    Q_OBJECT
```

```cpp
private slots:
    // 页面导航
    void goMain(); void goNodePage(); void goNetworkPage();
    void goPathPage(); void goDeliveryPage();

    // 网点管理
    void onAddNode(); void onDeleteNode(); void onUpdateNode();
    void onFindNode(); void onListNodes();

    // 路网管理
    void onAddEdge(); void onDeleteEdge(); void onListEdges();
    void onImportNet(); void onExportNet();

    // 路径查询
    void onShortestTime(); void onCheapestPath(); void onClearHL();

    // 批次配送
    void onAddOrder(); void onDelOrder(); void onListOrders();
    void onImportOrd(); void onPlanAll(); void onTopoSort(); void onExportPlans();
```

- **第 74-108 行**：所有槽函数声明。这些方法响应按钮点击等用户操作。
  - 按功能分四个板块：网点管理、路网管理、路径查询、批次配送。

```cpp
private:
    Graph        graph;
    OrderManager orderMgr;
    DynArray<int> hlNodes, hlEdgeSrc, hlEdgeDst;
    int startHL = -1, targetHL = -1;
    QStackedWidget* pageStack = nullptr;
    QLabel*         statsLabel = nullptr;
    QTextEdit*      logBox = nullptr;
    GraphWidget*    canvas = nullptr;
    QLabel*         modeLabel = nullptr;
```

- **第 111-123 行**：数据成员和 Qt 控件指针。

---

# 十、MainWindow.cpp — 主窗口实现

文件位置：`MainWindow.cpp`

---

## 10.1 GraphWidget 实现

### 构造函数与配置

```cpp
GraphWidget::GraphWidget(QWidget* parent) : QWidget(parent) {
    setMouseTracking(true);
    setMinimumSize(500, 400);
}
```

- **第 32-35 行**：启用鼠标跟踪（无需按下即可接收 `mouseMoveEvent`），设置最小画布尺寸。

---

### setGraph / setHighlight / clearHighlight

```cpp
void GraphWidget::setGraph(const Graph* graph) { graphPtr = graph; updatePositions(); update(); }
```

- **第 37 行**：设置图指针，更新坐标，重绘。

```cpp
void GraphWidget::setHighlight(const DynArray<int>& nodeList, ..., int start, int target) {
    hlNodes = nodeList; hlEdgeSrc = edgeSrcList; hlEdgeDst = edgeDstList;
    startHL = start; targetHL = target;
    update();
}
```

- **第 39-44 行**：保存高亮数据，触发重绘。

```cpp
void GraphWidget::clearHighlight() {
    hlNodes.clear(); hlEdgeSrc.clear(); hlEdgeDst.clear();
    startHL = targetHL = -1;
    update();
}
```

- **第 46-50 行**：清除高亮。

---

### updatePositions — 经纬度坐标映射

```cpp
void GraphWidget::updatePositions() {
    if (!graphPtr || graphPtr->nodeCount() == 0) return;
    DynArray<int> ids = graphPtr->getAllNodeIds();
    double minLon = 1e9, maxLon = -1e9, minLat = 1e9, maxLat = -1e9;
    bool hasGeo = false;
    for (int i = 0; i < ids.size(); ++i) {
        const Node* node = graphPtr->findNode(ids[i]);
        if (node && (node->lon != 0 || node->lat != 0)) {
            hasGeo = true;
            if (node->lon < minLon) minLon = node->lon;
            if (node->lon > maxLon) maxLon = node->lon;
            if (node->lat < minLat) minLat = node->lat;
            if (node->lat > maxLat) maxLat = node->lat;
        }
    }
```

- **第 53-68 行**：遍历所有节点，找到经纬度的最小/最大值，确定地图范围。

```cpp
    if (!hasGeo) { minLon = 0; maxLon = 100; minLat = 0; maxLat = 100; }
```

- **第 70 行**：如果没有地理坐标数据，使用默认范围 0~100。

```cpp
    float margin = 40.0f;
    float drawW = width() - 2 * margin;
    float drawH = height() - 2 * margin;
    if (drawW < 1 || drawH < 1) return;
    float rangeX = maxLon - minLon;
    float rangeY = maxLat - minLat;
    if (rangeX < 0.01f) rangeX = 1.0f;
    if (rangeY < 0.01f) rangeY = 1.0f;
```

- **第 72-80 行**：计算绘制区域尺寸和经纬度跨度，边界处理避免除零。

```cpp
    for (int i = 0; i < ids.size(); ++i) {
        const Node* node = graphPtr->findNode(ids[i]);
        if (!node) continue;
        float screenX = (node->lon != 0 || node->lat != 0)
            ? margin + (node->lon - minLon) / rangeX * drawW
            : margin + (float)(ids[i] * 37 % (int)drawW);
        float screenY = (node->lon != 0 || node->lat != 0)
            ? margin + drawH - (node->lat - minLat) / rangeY * drawH
            : margin + (float)(ids[i] * 53 % (int)drawH);
        nodePos.set(ids[i], QPointF(screenX, screenY));
    }
}
```

- **第 82-92 行**：对每个节点：
  - 如果有经纬度坐标，进行线性映射：经度 → X，纬度 → Y（Y 轴翻转，因为屏幕 Y 轴向下）。
  - 如果没有坐标，用节点编号的哈希值（`ids[i] * 37 % drawW`）作为伪随机坐标分布。
  - 将结果存入 `nodePos` 映射。

```cpp
void GraphWidget::resizeEvent(QResizeEvent*) { updatePositions(); }
```

- **第 95 行**：窗口大小改变时重算坐标。

---

### isNodeHL / isEdgeHL — 高亮判断

```cpp
bool GraphWidget::isNodeHL(int id) const {
    for (int i = 0; i < hlNodes.size(); ++i)
        if (hlNodes[i] == id) return true;
    return false;
}
```

- **第 98-102 行**：遍历高亮节点列表，匹配返回 true。

```cpp
bool GraphWidget::isEdgeHL(int from, int to) const {
    for (int i = 0; i < hlEdgeSrc.size(); ++i)
        if (hlEdgeSrc[i] == from && hlEdgeDst[i] == to) return true;
    return false;
}
```

- **第 104-108 行**：遍历高亮边列表，同时匹配起点和终点。

---

### nodeAt — 屏幕坐标取节点

```cpp
int GraphWidget::nodeAt(QPoint screenPt) const {
    if (!graphPtr) return -1;
    DynArray<int> ids = graphPtr->getAllNodeIds();
    for (int i = 0; i < ids.size(); ++i) {
        const QPointF* pos = nodePos.find(ids[i]);
        if (!pos) continue;
        float dx = screenPt.x() - pos->x(), dy = screenPt.y() - pos->y();
        if (std::sqrt(dx * dx + dy * dy) <= nodeRadius + 4) return ids[i];
    }
    return -1;
}
```

- **第 111-121 行**：计算鼠标点击/悬停点到各节点的距离，如果在节点半径+4 像素内，则认为点击了该节点。

---

### drawEdge — 绘制边

```cpp
void GraphWidget::drawEdge(QPainter& painter, QPointF fromPt, QPointF toPt,
                            QColor color, float width, bool isBidir) {
    QPointF dir = toPt - fromPt;
    float length = std::sqrt(dir.x() * dir.x() + dir.y() * dir.y());
    if (length < 1) return;
    QPointF unitDir(dir.x() / length, dir.y() / length);
    QPointF normal(-unitDir.y(), unitDir.x());
    float offset = isBidir ? 5.0f : 0;
    QPointF startPt = fromPt + unitDir * nodeRadius + normal * offset;
    QPointF endPt   = toPt - unitDir * nodeRadius + normal * offset;
```

- **第 125-135 行**：
  - 计算边的方向向量和单位法向量。
  - **第 133 行**：如果是双向边，`offset = 5.0`，将双向边各偏移 5 像素，避免重叠绘制。
  - **第 134-135 行**：起点/终点缩进 `nodeRadius` 距离，使边不覆盖节点圆。

```cpp
    painter.setPen(QPen(color, width));
    painter.drawLine(startPt, endPt);
```

- **第 137-138 行**：绘制边线。

```cpp
    float arrowSize = 10.0f;
    QPolygonF arrowHead;
    arrowHead << endPt
              << (endPt - unitDir * arrowSize + normal * (arrowSize * 0.42f))
              << (endPt - unitDir * arrowSize - normal * (arrowSize * 0.42f));
    painter.setPen(Qt::NoPen);
    painter.setBrush(color);
    painter.drawPolygon(arrowHead);
}
```

- **第 140-149 行**：绘制箭头三角形。
  - 箭头的三个顶点：尖在 `endPt`，底边在后方两侧。
  - `0.42f` 控制箭头的宽高比。

---

### drawNode — 绘制节点

```cpp
void GraphWidget::drawNode(QPainter& painter, int id, QPointF pos, QColor color) {
    painter.setPen(Qt::NoPen);
    painter.setBrush(QColor(0, 0, 0, 45));
    painter.drawEllipse(pos + QPointF(2, 2), (double)nodeRadius + 2, (double)nodeRadius + 2);
```

- **第 152-156 行**：绘制阴影（向右下偏移 2 像素的半透明黑色圆）。

```cpp
    painter.setPen(QPen(Qt::white, 1.5));
    painter.setBrush(color);
    painter.drawEllipse(pos, (double)nodeRadius, (double)nodeRadius);
```

- **第 158-161 行**：绘制节点主体圆。

```cpp
    QFont font = painter.font();
    font.setPointSize(10);
    font.setBold(true);
    painter.setFont(font);
    painter.setPen(Qt::white);
    painter.drawText(QRectF(pos.x() - nodeRadius, pos.y() - nodeRadius,
                            nodeRadius * 2, nodeRadius * 2),
                     Qt::AlignCenter, QString::number(id));
```

- **第 163-171 行**：在节点中心绘制白色粗体编号。

```cpp
    if (graphPtr) {
        const Node* node = graphPtr->findNode(id);
        if (node && !node->name.empty()) {
            QString name = QString::fromStdString(node->name);
            font.setPointSize(8);
            font.setBold(false);
            painter.setFont(font);
            painter.setPen(QColor(30, 45, 60));
            painter.drawText(QRectF(pos.x() - 45, pos.y() + nodeRadius + 2, 90, 30),
                           Qt::AlignHCenter | Qt::TextWordWrap, name);
        }
    }
}
```

- **第 174-185 行**：在节点下方绘制节点名称（小号字体，自动换行）。

---

### paintEvent — 主绘制

```cpp
void GraphWidget::paintEvent(QPaintEvent*) {
    QPainter painter(this);
    painter.setRenderHint(QPainter::Antialiasing);
    painter.fillRect(rect(), QColor(240, 245, 250));
```

- **第 189-192 行**：设置抗锯齿，用浅蓝灰填充背景。

```cpp
    if (!graphPtr || graphPtr->nodeCount() == 0) {
        painter.setPen(QColor(150, 160, 170));
        painter.drawText(rect(), Qt::AlignCenter, "（路网为空，请导入数据）");
        return;
    }
```

- **第 194-198 行**：如果图为空，显示提示文字。

```cpp
    DynArray<int> ids = graphPtr->getAllNodeIds();
```

- **第 200 行**：获取所有节点编号。

```cpp
    // 1. 画所有边
    for (int i = 0; i < ids.size(); ++i) {
        const QPointF* posFrom = nodePos.find(ids[i]);
        if (!posFrom) continue;
        const DynArray<Edge>& neighbors = graphPtr->getNeighbors(ids[i]);
        for (int j = 0; j < neighbors.size(); ++j) {
            const QPointF* posTo = nodePos.find(neighbors[j].to);
            if (!posTo) continue;
```

- **第 203-210 行**：遍历所有节点和它们的出边。

```cpp
            bool isBidir = false;
            const DynArray<Edge>& reverseEdges = graphPtr->getNeighbors(neighbors[j].to);
            for (int k = 0; k < reverseEdges.size(); ++k)
                if (reverseEdges[k].to == ids[i]) { isBidir = true; break; }
```

- **第 213-216 行**：检查是否为双向边（检查终点的出边中是否有指向当前节点的）。

```cpp
            bool highlight = isEdgeHL(ids[i], neighbors[j].to);
            drawEdge(painter, *posFrom, *posTo,
                     highlight ? QColor(230, 100, 30) : QColor(160, 180, 200, 180),
                     highlight ? 3.0f : 1.5f, isBidir);
```

- **第 218-221 行**：绘制边。高亮边用橙色粗线，非高亮边用浅灰色细线。

```cpp
            if (!highlight) {
                QPointF mid = (*posFrom + *posTo) / 2.0;
                QPointF dir = *posTo - *posFrom;
                QPointF normal(-dir.y(), dir.x());
                float nLen = std::sqrt(normal.x() * normal.x() + normal.y() * normal.y());
                if (nLen > 0) {
                    normal = QPointF(normal.x() / nLen * 12, normal.y() / nLen * 12);
                    // ... 绘制"X.Xh/XX"格式的边权标签
                }
            }
```

- **第 224-237 行**：在非高亮边上绘制"耗时h/费用"的权重标签，文字沿边的法线方向偏移，避免与边线重叠。

```cpp
    // 2. 画所有节点
    for (int i = 0; i < ids.size(); ++i) {
        const QPointF* pos = nodePos.find(ids[i]);
        if (!pos) continue;
        QColor color = QColor(74, 144, 217);         // 默认蓝色
        if (ids[i] == startHL)        color = QColor(39, 174, 96);    // 起点绿色
        else if (ids[i] == targetHL)  color = QColor(231, 76, 60);    // 终点红色
        else if (isNodeHL(ids[i]))    color = QColor(243, 156, 18);   // 路径橙色
        else if (ids[i] == hoverNode) color = QColor(100, 180, 255);  // 悬停亮蓝
        drawNode(painter, ids[i], *pos, color);
    }
```

- **第 242-253 行**：绘制所有节点，根据状态选择颜色：
  - 默认蓝色
  - 起点绿色
  - 终点红色
  - 路径节点橙色
  - 鼠标悬停亮蓝色

```cpp
    // 3. 悬停浮窗
    if (hoverNode > 0 && graphPtr) {
        const Node* node = graphPtr->findNode(hoverNode);
        const QPointF* pos = nodePos.find(hoverNode);
        if (node && pos) {
            float boxX = pos->x() + nodeRadius + 8, boxY = pos->y() - 35;
            if (boxX + 200 > width()) boxX = pos->x() - 208;    // 左侧溢出则移到左侧
            if (boxY < 5) boxY = 5;
            QRectF box(boxX, boxY, 200, 70);
            painter.setPen(Qt::NoPen);
            painter.setBrush(QColor(18, 32, 50, 220));
            painter.drawRoundedRect(box, 6, 6);
            painter.setPen(QColor(70, 130, 190));
            painter.drawRoundedRect(box, 6, 6);
            // ... 在浮窗内绘制节点详细信息
        }
    }
}
```

- **第 256-283 行**：当鼠标悬停在一个节点上时，绘制一个半透明深色浮窗（tooltip），显示：
  - 节点编号和名称（第 273-274 行，亮蓝色）
  - 地址（第 276-277 行，灰白色）
  - 出边数量（第 279-280 行，淡蓝色）
  - 浮窗位置默认在节点右方，如果超出右边界则移到左侧（第 261 行）。

---

### mouseMoveEvent / mousePressEvent — 鼠标交互

```cpp
void GraphWidget::mouseMoveEvent(QMouseEvent* ev) {
    int id = nodeAt(ev->pos());
    if (id != hoverNode) {
        hoverNode = id;
        emit nodeHovered(id);
        update();
    }
}
```

- **第 285-292 行**：鼠标移动时检测悬停节点，如果发生变化则发射信号并重绘。

```cpp
void GraphWidget::mousePressEvent(QMouseEvent* ev) {
    if (ev->button() == Qt::LeftButton) {
        int id = nodeAt(ev->pos());
        if (id > 0) emit nodeClicked(id);
    }
}
```

- **第 294-299 行**：鼠标左键点击节点时发射 `nodeClicked` 信号。

---

## 10.2 MainWindow 实现

### 样式常量

```cpp
static const char* BTN_PRIMARY   = "background:#3498db;color:white;border:none;border-radius:4px;padding:6px;";
static const char* BTN_SECONDARY = "background:#5a6a7a;color:white;border:none;border-radius:4px;padding:6px;";
```

- **第 305-306 行**：Qt 样式表，定义主按钮（蓝色）和次按钮（灰色）样式。

---

### 构造函数

```cpp
MainWindow::MainWindow(QWidget* parent) : QMainWindow(parent) {
    setWindowTitle("快递网点配送路径规划系统");
    resize(1280, 760);
    buildUI();
    if (FileManager::loadNetwork("data/network.txt", graph)) {
        logOK(QString("路网加载完成：%1 节点 / %2 条边")
              .arg(graph.nodeCount()).arg(graph.edgeCount()));
        refreshStats();
        refreshCanvas();
    } else {
        logErr("未找到 data/network.txt，请通过菜单导入路网数据");
    }
}
```

- **第 308-322 行**：
  - 设置窗口标题和初始尺寸为 1280×760。
  - 调用 `buildUI()` 构建界面。
  - 尝试从 `data/network.txt` 加载路网数据，成功则刷新统计和画布，失败则显示错误日志。

---

### makeBtn / makePage — 辅助构建方法

```cpp
QPushButton* MainWindow::makeBtn(const QString& text, bool secondary) {
    auto* btn = new QPushButton(text);
    btn->setFixedHeight(40);
    btn->setStyleSheet(secondary ? BTN_SECONDARY : BTN_PRIMARY);
    return btn;
}
```

- **第 325-330 行**：创建统一样式的按钮，固定高度 40px。

```cpp
QWidget* MainWindow::makePage(std::initializer_list<std::pair<QString, void(MainWindow::*)()>> items) {
    auto* widget = new QWidget;
    auto* layout = new QVBoxLayout(widget);
    layout->setSpacing(6);
    for (auto& [text, slot] : items) {
        auto* btn = makeBtn(text, text.startsWith("←"));
        connect(btn, &QPushButton::clicked, this, slot);
        layout->addWidget(btn);
    }
    layout->addStretch();
    return widget;
}
```

- **第 333-344 行**：`makePage` 高效批量创建侧边栏页面。
  - 使用 `std::initializer_list` 接受一组 `(按钮文本, 槽函数指针)` 对。
  - 以 `←` 开头的按钮使用次按钮样式（灰色返回按钮）。
  - 每个按钮连接到对应的槽函数。
  - 返回包含所有按钮的垂直布局面板。

---

### buildUI — 构建完整界面

```cpp
void MainWindow::buildUI() {
    auto* fileMenu = menuBar()->addMenu("文件(&F)");
    connect(fileMenu->addAction("导入路网..."), &QAction::triggered, this, &MainWindow::onImportNet);
    connect(fileMenu->addAction("导出路网..."), &QAction::triggered, this, &MainWindow::onExportNet);
    fileMenu->addSeparator();
    connect(fileMenu->addAction("导入订单..."), &QAction::triggered, this, &MainWindow::onImportOrd);
    connect(fileMenu->addAction("导出方案..."), &QAction::triggered, this, &MainWindow::onExportPlans);
    fileMenu->addSeparator();
    connect(fileMenu->addAction("退出(&X)"), &QAction::triggered, this, &QMainWindow::close);
```

- **第 347-357 行**：创建菜单栏。`文件` 菜单包含导入/导出路网、导入订单/导出方案、退出等操作。

```cpp
    auto* central = new QWidget(this);
    setCentralWidget(central);
    auto* mainLayout = new QHBoxLayout(central);
    mainLayout->setContentsMargins(0, 0, 0, 0);
    mainLayout->setSpacing(0);
```

- **第 358-362 行**：中央控件使用无间距水平布局。

```cpp
    auto* leftPanel = new QWidget;
    leftPanel->setFixedWidth(260);
    leftPanel->setStyleSheet("background:#1e2d3d;");
    auto* leftLayout = new QVBoxLayout(leftPanel);
    leftLayout->setContentsMargins(8, 8, 8, 8);
    leftLayout->setSpacing(6);
```

- **第 365-370 行**：左侧深色导航面板，固定宽度 260px。

```cpp
    auto* title = new QLabel("🚚 快递路径规划系统");
    title->setStyleSheet("color:#5ab4ff;font-size:15px;font-weight:bold;padding:6px 0;");
    title->setAlignment(Qt::AlignCenter);
    leftLayout->addWidget(title);
```

- **第 374-377 行**：标题标签。

```cpp
    statsLabel = new QLabel;
    statsLabel->setStyleSheet("color:#56d78a;...");
    statsLabel->setAlignment(Qt::AlignCenter);
    leftLayout->addWidget(statsLabel);
```

- **第 380-383 行**：统计信息标签（节点数/边数/订单数）。

```cpp
    modeLabel = new QLabel("▶ 主菜单");
    modeLabel->setStyleSheet("color:#a0c8f0;font-size:12px;padding:2px 4px;");
    leftLayout->addWidget(modeLabel);
```

- **第 386-388 行**：当前页面指示标签。

```cpp
    pageStack = new QStackedWidget;
    pageStack->addWidget(makePage({
        {"网点管理",   &MainWindow::goNodePage},
        {"路网管理",   &MainWindow::goNetworkPage},
        {"路径查询",   &MainWindow::goPathPage},
        {"批次配送",   &MainWindow::goDeliveryPage},
    }));
    pageStack->addWidget(makePage({
        {"添加网点", ...}, {"删除网点", ...}, {"修改网点", ...},
        {"查询网点", ...}, {"显示所有网点", ...}, {"← 返回主菜单", &MainWindow::goMain},
    }));
    // ... 类似地添加路网管理页、路径查询页、批次配送页
```

- **第 391-429 行**：`QStackedWidget` 管理 5 个页面（主菜单、网点管理、路网管理、路径查询、批次配送），每个页面通过 `makePage` 批量创建按钮。

```cpp
    logBox = new QTextEdit;
    logBox->setReadOnly(true);
    logBox->setMaximumHeight(180);
    logBox->setStyleSheet("background:#0f1a26;color:#b0c8e0;...");
    leftLayout->addWidget(logBox);
```

- **第 438-443 行**：日志框，只读，深色背景，最大高度 180px。

```cpp
    canvas = new GraphWidget;
    connect(canvas, &GraphWidget::nodeHovered, this, [this](int id) {
        if (id > 0) {
            const Node* node = graph.findNode(id);
            if (node) statusBar()->showMessage(
                QString("[%1] %2  %3").arg(id)...);
        } else { statusBar()->clearMessage(); }
    });
    mainLayout->addWidget(canvas, 1);
```

- **第 448-461 行**：创建 `GraphWidget` 画布，连接 `nodeHovered` 信号到状态栏显示（当鼠标悬停节点时，在状态栏显示节点信息）。

---

### 页面导航

```cpp
void MainWindow::goMain()         { pageStack->setCurrentIndex(0); modeLabel->setText("▶ 主菜单"); }
void MainWindow::goNodePage()     { pageStack->setCurrentIndex(1); modeLabel->setText("▶ 网点管理"); }
void MainWindow::goNetworkPage()  { pageStack->setCurrentIndex(2); modeLabel->setText("▶ 路网管理"); }
void MainWindow::goPathPage()     { pageStack->setCurrentIndex(3); modeLabel->setText("▶ 路径查询"); }
void MainWindow::goDeliveryPage() { pageStack->setCurrentIndex(4); modeLabel->setText("▶ 批次配送"); }
```

- **第 467-471 行**：切换页面堆栈的当前页，同时更新模式标签。

---

### 辅助方法

```cpp
void MainWindow::refreshStats() {
    statsLabel->setText(QString("网点: %1  路段: %2  订单: %3")
                    .arg(graph.nodeCount()).arg(graph.edgeCount()).arg(orderMgr.getOrders().size()));
}
```

- **第 474-477 行**：刷新统计信息显示。

```cpp
void MainWindow::refreshCanvas() {
    canvas->setGraph(&graph);
    canvas->setHighlight(hlNodes, hlEdgeSrc, hlEdgeDst, startHL, targetHL);
}
```

- **第 479-482 行**：刷新画布显示。

```cpp
void MainWindow::log(const QString& msg, const QString& color) {
    logBox->append(QString("<span style='color:%1'>%2</span>").arg(color).arg(msg));
    logBox->verticalScrollBar()->setValue(logBox->verticalScrollBar()->maximum());
}
```

- **第 484-487 行**：向日志框追加彩色 HTML 文本，并自动滚动到底部。

```cpp
void MainWindow::logOK(const QString& msg)  { log(msg, "#56d78a"); }
void MainWindow::logErr(const QString& msg) { log(msg, "#e05050"); }
```

- **第 489-490 行**：绿色日志（成功）和红色日志（错误）。

---

### applyPathToHL / clearHL

```cpp
void MainWindow::applyPathToHL(const DynArray<int>& path) {
    for (int i = 0; i + 1 < path.size(); ++i) {
        hlEdgeSrc.push_back(path[i]);
        hlEdgeDst.push_back(path[i + 1]);
        hlNodes.push_back(path[i]);
        hlNodes.push_back(path[i + 1]);
    }
    refreshCanvas();
}
```

- **第 492-500 行**：将路径转换为高亮边和节点列表。对路径中相邻节点对，分别加入边和节点的高亮集合。

```cpp
void MainWindow::clearHL() {
    hlNodes.clear(); hlEdgeSrc.clear(); hlEdgeDst.clear();
    startHL = targetHL = -1;
    canvas->clearHighlight();
}
```

- **第 502-506 行**：清除所有高亮。

---

### 对话框辅助宏

```cpp
#define MAKE_DLG(title) \
    QDialog dlg(this); dlg.setWindowTitle(title); \
    auto* form = new QFormLayout(&dlg); \
    auto* btns = new QDialogButtonBox(QDialogButtonBox::Ok | QDialogButtonBox::Cancel); \
    connect(btns, &QDialogButtonBox::accepted, &dlg, &QDialog::accept); \
    connect(btns, &QDialogButtonBox::rejected, &dlg, &QDialog::reject);

#define SPIN(var, lo, hi) auto* var = new QSpinBox; var->setRange(lo, hi);
#define DSPIN(var, lo, hi) auto* var = new QDoubleSpinBox; ... ; var->setDecimals(1);
```

- **第 509-517 行**：宏定义简化对话框创建。
  - `MAKE_DLG` — 创建对话框、表单布局、确定/取消按钮。
  - `SPIN` — 创建整数微调框。
  - `DSPIN` — 创建双精度浮点微调框（1 位小数）。

---

### 10.3 网点管理操作

#### onAddNode

```cpp
void MainWindow::onAddNode() {
    MAKE_DLG("添加网点");
    SPIN(idSpin, 1, 9999);
    auto* nameEdit = new QLineEdit;
    auto* addrEdit = new QLineEdit;
    DSPIN(lonSpin, 0, 200); DSPIN(latSpin, 0, 100);
    form->addRow("编号:", idSpin);
    form->addRow("名称:", nameEdit);
    form->addRow("地址:", addrEdit);
    form->addRow("经度:", lonSpin);
    form->addRow("纬度:", latSpin);
    form->addRow(btns);
    if (dlg.exec() != QDialog::Accepted) return;
    if (graph.addNode(Node(...))) {
        logOK(...); refreshStats(); refreshCanvas();
    } else { logErr("添加失败"); }
}
```

- **第 522-542 行**：弹出添加网点对话框，输入编号/名称/地址/经纬度。确认后调用 `graph.addNode`。

类似地，`onDeleteNode`、`onUpdateNode`、`onFindNode`、`onListNodes` 也是弹出对应对话框，执行相应图操作。

---

### 10.4 路网管理操作

#### onAddEdge / onDeleteEdge / onListEdges

- **第 612-661 行**：与节点管理类似，通过对话框添加/删除/列出边。

#### onImportNet / onExportNet

```cpp
void MainWindow::onImportNet() {
    QString filePath = QFileDialog::getOpenFileName(this, "导入路网", "data", "文本文件 (*.txt)");
    if (filePath.isEmpty()) return;
    graph.clear(); clearHL();
    if (FileManager::loadNetwork(filePath.toStdString(), graph)) {
        logOK(...); refreshStats(); refreshCanvas();
    } else { logErr("导入失败"); }
}
```

- **第 663-674 行**：使用 `QFileDialog` 选择文件，清空当前图，加载新路网。

```cpp
void MainWindow::onExportNet() {
    QString filePath = QFileDialog::getSaveFileName(this, "导出路网", "data/network.txt", "文本文件 (*.txt)");
    if (filePath.isEmpty()) return;
    if (FileManager::saveNetwork(filePath.toStdString(), graph)) logOK(...);
    else logErr(...);
}
```

- **第 676-683 行**：使用 `QFileDialog::getSaveFileName` 选择保存路径，调用 `FileManager::saveNetwork`。

---

### 10.5 路径查询操作

#### onShortestTime

```cpp
void MainWindow::onShortestTime() {
    // 弹出对话框输入起点
    clearHL();
    auto allPaths = Dijkstra::shortestTimeFrom(graph, startSpin->value());
    if (allPaths.empty()) { logErr("起点不存在"); return; }
    startHL = startSpin->value();
    // 遍历所有节点，输出可达节点的时间和费用
    // 同时将所有路径的边加入高亮
    refreshCanvas();
}
```

- **第 688-723 行**：单源最短耗时查询。
  - 调用 `Dijkstra::shortestTimeFrom` 得到所有节点的最短距离。
  - 输出各节点名称、耗时、费用到日志。
  - 将所有路径的边加入高亮集合。

#### onCheapestPath

```cpp
void MainWindow::onCheapestPath() {
    // 弹出对话框输入起点和终点
    clearHL();
    PathResult pathRes = Dijkstra::cheapestPath(graph, srcSpin->value(), dstSpin->value());
    if (!pathRes.reachable) { logErr("不可达"); return; }
    startHL = srcSpin->value();
    targetHL = dstSpin->value();
    applyPathToHL(pathRes.path);
    // 输出路径文字描述和总费用/耗时
    refreshCanvas();
}
```

- **第 725-752 行**：两点最低费用查询。
  - 调用 `Dijkstra::cheapestPath`。
  - 将路径文字描述输出到日志（如 `[1]北京 → [3]上海 → [5]广州`）。

---

### 10.6 批次配送操作

#### onAddOrder / onDelOrder / onListOrders

- **第 759-808 行**：添加/删除/列出订单，通过 `OrderManager` 管理。

#### onImportOrd

- **第 810-819 行**：导入订单文件。

#### onPlanAll

```cpp
void MainWindow::onPlanAll() {
    clearHL();
    DynArray<DeliveryPlan> plans = orderMgr.planAllOrders(graph);
    // 输出每个订单的路径方案到日志，同时进行高亮
    for (int i = 0; i < plans.size(); ++i) {
        // 可达则格式化输出路径和时间/费用
        applyPathToHL(plan.result.path);
    }
}
```

- **第 821-843 行**：批量规划所有订单。调用 `orderMgr.planAllOrders` 并展示结果。

#### onTopoSort

```cpp
void MainWindow::onTopoSort() {
    clearHL();
    TopoResult topoRes = orderMgr.planBatchSequence(graph);
    if (topoRes.hasCycle) {
        // 输出环路节点
    } else {
        // 输出拓扑排序的配送顺序
    }
    refreshCanvas();
}
```

- **第 846-877 行**：拓扑排序配送顺序。展示拓扑序列（无环）或环路节点（有环）。

#### onExportPlans

- **第 879-887 行**：导出配送方案到文件。

---

# 附录：整体架构与数据流

## 项目架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        main.cpp                                │
│              QApplication + MainWindow                          │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                     MainWindow                                 │
│  ┌─────────────────────────────────┐   ┌─────────────────────┐ │
│  │      左侧导航面板 (260px)       │   │   GraphWidget 画布  │ │
│  │  ┌───────────────────────────┐  │   │                     │ │
│  │  │ 标题 + 统计 + 模式标签    │  │   │  - 自动坐标映射    │ │
│  │  ├───────────────────────────┤  │   │  - 绘制节点/边     │ │
│  │  │ QStackedWidget (5页)      │  │   │  - 高亮路径        │ │
│  │  │  - 主菜单                 │  │   │  - 悬停浮窗        │ │
│  │  │  - 网点管理               │  │   │                     │ │
│  │  │  - 路网管理               │  │   └─────────────────────┘ │
│  │  │  - 路径查询               │  │                           │
│  │  │  - 批次配送               │  │                           │
│  │  ├───────────────────────────┤  │                           │
│  │  │ 操作日志 (QTextEdit)      │  │                           │
│  │  └───────────────────────────┘  │                           │
│  └─────────────────────────────────┘                           │
└──────────────────────────┬──────────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
     ┌──────────┐   ┌────────────┐   ┌───────────┐
     │  Graph   │   │ Dijkstra  │   │OrderMgr  │
     │ - Node   │   │ - 最短耗时│   │ - 订单   │
     │ - Edge   │   │ - 最低费用│   │ - 拓扑   │
     │ - 邻接表 │   │ - 拓扑排序│   │ - 文件IO │
     └──────────┘   └────────────┘   └───────────┘
                           │
                    ┌──────┴──────┐
                    ▼             ▼
             ┌──────────┐  ┌──────────┐
             │ Containers  │
             │ DynArray  │  │ MinHeap │
             │ HashMap  │  │ Queue   │
             └──────────┘  └──────────┘
```

## 数据流

```
                 ┌──────────────┐
                 │ network.txt  │
                 │ orders.txt   │
                 └──────┬───────┘
                        │ FileManager
                        ▼
              ┌─────────────────┐
              │   Graph 图数据   │◄──── MainWindow 增删改
              │   OrderManager   │
              └────────┬─────────┘
                       │
               ┌───────┴───────┐
               ▼               ▼
        ┌────────────┐  ┌──────────────┐
        │ Dijkstra   │  │ TopoSort    │
        │ 最短耗时   │  │ Kahn 拓扑排序│
        │ 最低费用   │  │              │
        └──────┬─────┘  └──────┬───────┘
               │               │
               ▼               ▼
        ┌──────────────────────────┐
        │   PathResult / TopoResult │
        │   → 显示到日志和画布      │
        │   → 导出到 plans.txt      │
        └──────────────────────────┘
```

## 算法复杂度

| 数据结构/算法          | 操作                 | 时间复杂度    | 空间复杂度 |
| :--------------------- | :------------------- | :------------ | :--------- |
| **DynArray**           | push_back            | 均摊 O(1)     | O(n)       |
|                        | erase / remove_first | O(n)          | —          |
| **HashMap**            | operator[] / find    | 均摊 O(1)     | O(n)       |
|                        | erase                | 均摊 O(1)     | —          |
| **MinHeap**            | push / pop           | O(log n)      | O(n)       |
| **Queue**              | push / pop           | 均摊 O(1)     | O(n)       |
| **Dijkstra**（堆优化） | 单源最短路径         | O((V+E)log V) | O(V)       |
| **Kahn 拓扑排序**      | 拓扑排序             | O(V+E)        | O(V)       |

---

> 本文档由 Claude 自动生成，对 ExpressRouting 系统的全部源代码进行了逐行解释。
> 最后更新：2026 年 6 月
