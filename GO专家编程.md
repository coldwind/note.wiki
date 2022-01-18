# golang 专家编程
## 常用类型机制
### channel
```
type hchan struct {
    qcount uint // 当前队列中剩余元素个数
    dataqsiz uint // 环形队列长度，即可以存放的元素个数
    buf unsafe.Pointer // 环形队列指针
    elemsize uint16 // 每个元素的大小
    closed uint32 // 标识关闭状态
    elemtype *_type // 元素类型
    sendx uint // 队列下标，指示元素写入时存放到队列中的位置
    recvx uint // 队列下标，指示元素从队列的该位置读出
    recvq waitq // 等待读消息的goroutine队列
    sendq waitq // 等待写消息的goroutine队列
    lock mutex // 互斥锁，chan不允许并发读写
}
```
* channel 关闭时 read方会被唤醒 发送所有数据 状态参数为false, write方挂起的协程会panic。

### slice
```
type slice struct {
    array unsafe.Pointer
    len int
    cap int
}
```
* 切片底层是数组
* 通过函数传递切片时，不会拷贝整个切片，因为切片本身只是个结构体
* 扩容时 slice容量<1024, 2倍； >=1024,1.25倍。
* 生成新切片[m:n]，以m为始，一值到末尾被定义为新slice的容量。
* [low:high:cap] cap不能大于原切片cap
* append时 len满了则扩容，然后迁移数据 再追加到新空间。
* copy取两个slice[长度]最小的那个空间，拷贝相应长度数据过去，不会扩容

### map
```
type hmap struct {
    count int // 当前保存的元素个数
    ...
    B uint8 // 指示bucket数组的大小
    ...
    buckets unsafe.Pointer // bucket数组指针，数组的大小为2^B
    oldbuckets unsafe.Pointer
    ...
}

// buckets 数据结构
type bmap struct {
    tophash [8]uint8 //存储哈希值的高8位
    data byte[1] //key value数据:key/key/key/.../value/value/value...
    overflow *bmap //溢出bucket的地址
}
```
* B buckets数组大小，大小为2^B个，如：有4个bucket，则B为2(2^2)
* 每个bucket可以存放8值键值对，超出部分新建bucket，与tophash未匹配也会新建bucket，通过overflow指针链接
* 负载因子：衡量map的冲突情况，负载因子=元素数量/bucket数量，因子过小 空间利用率低，因子过大 冲突严重，存取效率低。
* 冲突过大时会rehash(扩容), 当因子大于6.5时，go会进行rehash;当overflow数量大于2^15时会进行rehash。
* 扩容会扩成原先buckets数量的一倍，oldbuckets指向老buckets数组，buckets指向新的数组。
* 迁移过程：新的元素会插入新的buckets中，老的元素在访问的时候会迁移到新的buckets中，迁移完后会删除oldbuckets

#### 取过程
* 跟据key值算出哈希值
* 取哈希值低位与hmpa.B取模确定bucket位置
* 取哈希值高位在tophash数组中查询
* 如果tophash[i]中存储值也哈希值相等，则去找到该bucket中的key值进行比较
* 当前bucket没有找到，则继续从下个overflow的bucket中查找。
* 如果当前处于搬迁过程，则优先从oldbuckets查找 注：如果查找不到，也不会返回空值，而是返回相应类型的0值。 
  
#### 写过程
* 跟据key值算出哈希值
* 取哈希值低位与hmap.B取模确定bucket位置
* 查找该key是否已经存在，如果存在则直接更新值
* 如果没找到将key，将key插入

### Tag
```
type Test struct {
    P1 string `key1:"value1" key2:"value2"`
}
```
* tag用于反射出tag值
```
p := Test{}
st := reflect.TypeOf(p)
field := st.Field(0)
field.Tag.Get("key1")
```
### iota
> iota代表了const声明块的行索引（下标从0开始）
```
const (
    bit0, mask0 = 1 << iota, 1<<iota - 1 //const声明第0行，即iota==0
    bit1, mask1 //const声明第1行，即iota==1, 表达式继承上面的语句
    _, _ //const声明第2行，即iota==2
```
### string
```
type stringStruct struct {
    str unsafe.Pointer
    len int
}
```
* str 首地址 len 长度
* string在runtime包中就是stringStruct，对外呈现叫做string
```
// 转换函数
func GetStringBySlice(s []byte) string {
    return string(s)
}
```
* byte数组转string和string转byte数组，都需要一次内存拷贝
* 字符串拼接，需要进行两次遍历，第一次是获取长度，分配切片空间，第二次是将数据放入切片空间
* 而字符串字面量存储位置是只读段，而不是堆或栈上，所以才有了string不可 修改的约定。
#### 以下三种临时情形[]byte转string不会拷贝内存
* map的key临时使用时：m[string(b)]
* 字符串拼接时："abc" + string(b) + "efg"
* 字符串比较时：string(b) == "abc"
#### string和[]byte应用场景
> string
* 不需要nil的场景
* string比较
* 直观显示
> []byte
* 需要修改值
* 需要切片操作
* 函数返回值
* 有nil需求
## 常见控制结构
### defer
> defer在有返回值函数中，执行顺序是：设置返回值到返回函数—>执行defer—>ret