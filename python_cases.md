case001:
import re
re.findall(r'\bf[z-z]*','which foot or hand fell fastest')


print(re.match('www', 'www.runoob.com').span())  # 不在起始位置匹配
# re.match只匹配字符串的开始，如果字符串开始不符合正则表达式，则匹配失败，函数返回None；而re.search匹配整个字符串，直到找到一个匹配。
print(re.match('com', 'www.runoob.com'))         # 在起始位置开始匹配
# 以上实例运行输出结果为：
#
# (0, 3)
# None

# Python 的 re 模块提供了re.sub用于替换字符串中的匹配项。

line = 'Cats are smarter than dogs'
matchObj = re.match(r'(.*) are (.*?) .*',line,re.M|re.I)

if matchObj:
    print('matchObj.group():',matchObj.group())
    print('matchObj.group(1):',matchObj.group(1))
    print('matchObj.group(2):',matchObj.group(2))
else:
    print('No match!')
searchObj = re.search(r'(.*) are (.*?) .*',line,re.M|re.I)
if searchObj:
    print('searchObj.group():',searchObj.group())
    print('searchObj.group(1):',searchObj.group(1))
    print('searchObj.group(2):',searchObj.group(2))
else:
    print('Nothing found!')

case002:
import glob
#显示当前目录下的.py文件
a = glob.glob('*.py')
print(a)

case003:
#Sys.argv[ ]其实就是一个列表，里边的项为用户输入的参数，关键就是要明白这参数是从程序外部输入的，而非代码本身的什么地方，要想看到它的效果就应该将程序保存了，从外部来运
#行程序并给出参数。
import sys
#D:/Users/pbalongnw/PycharmProjects/Python100Cases/python090/case103.py
#sys.argv[0]文件路径
a = sys.argv[1]
print(a)
for arg in sys.argv[0]:
    try:
        f = open(arg,'r')
    except IOError:
        print('cannot open',arg)
    else:
        print(arg,'has',len(f.readline()),'lines')
        f.close()

case004:
import sys
try:
    f = open('case102.py','r')
    s = f.readline()
    i = int(s.strip())
except OSError as error:
    print('OS error:{0}'.format(error))
except ValueError:
    print('can not convert data to an integer.')
except:
    print('unexcepted error:',sys.exc_info()[0])
    raise

case005:
while True:
    try:
        x = int(input('请输入一个数字：\n'))
        break
    except ValueError:
        print('输入错误，重新输入！')

case006:
# 列表转换为字典
i = ['a','b']
l = [2,3]
z = dict(zip(i,l))
print(z)

case007:
# 有两个磁盘文件A和B,各存放一行字母,要求把这两个文件中的信息合并(按字母顺序排列), 输出到一个新文件C中
if __name__ == '__main__':
    fp = open('test_97','r')
    test97 = fp.read()
    fp.close()

    fp = open('test_98.txt','r')
    test98 = fp.read()
    fp.close()
    test99 = test97 + test98
    #字符串转列表
    test99 = list(test99)
    test99.sort()
    s = ''
    # 列表转字符串
    s = s.join(test99)

    fp = open('test_99','w')
    fp.write(s)
    fp.close()

case008:
# 从键盘输入一个字符串，将小写字母全部转换成大写字母，然后输出到一个磁盘文件"test"中保存
if __name__ == '__main__':
    fp = open('test_98.txt','w')
    string = input('please input a string:\n')
    string = string.upper()
    fp.write(string)
    fp = open('test_98.txt','r')
    print(fp.read())
    fp.close()

case009:
# 从键盘输入一些字符，逐个把它们写到磁盘文件上，直到输入一个 # 为止。
if __name__ == '__main__':
    from sys import stdout
    filename = input('输入文件名：\n')
    fp = open(filename,'w')
    ch = input('输入字符串：\n')
    while ch != '#':
        fp.write(ch)
        stdout.write(ch)
        ch = input('')
    fp.close()

case010:
# 计算字符串中子串出现的次数
s1 = 'xuexixuebixuexixuebixuexixuexixuexi'
s2 = 'xuexi'
print(s1.count(s2))

case011:
import time
#epoch 是时间开始的点，其值取决于平台。对于Unix， epoch 是1970年1月1日00:00:00（UTC）。要找出给定平台上的 epoch ，请查看 time.gmtime(0)
t = time.gmtime(0)
print(t)

case012:
# 函数以浮点数计算的秒数返回当前的CPU时间。用来衡量不同程序的耗时，比time.time()更有用。
# Python 3.8 已移除 clock() 方法 可以使用 time.perf_counter() 或 time.process_time() 方法替代。
if __name__ == '__main__':
    import time
    import random
    play_it = input('do you want to play it.(\'y\' or \'n\')')
    while play_it == 'y':
        c = input('input a character:\n')
        i = random.randint(0,2 ** 32) % 100
        print('please input a number you guess:\n')
        start = time.process_time()
        a = time.time()
        guess = int(input('input your guess:\n'))
        while guess != i:
            if guess > i:
                print('please input a little smaller')
                guess = int(input('input your guess:\n'))
            else:
                print('please input a little bigger')
                guess = int(input('input yout guess:\n'))
        end = time.process_time()
        b = time.time()
        var_ = b - a
        var = (end - start)
        print(var_)
        if var_ < 15:
            print('you are very clever!')
        elif var_ < 25:
            print('you are normal!')
        else:
            print('you are stupid!')
        print('Congradulations')
        print('The number you guess is %d' % i)
        play_it = input('do you want to play it.')


case013:
# 函数以浮点数计算的秒数返回当前的CPU时间。用来衡量不同程序的耗时，比time.time()更有用。
# Python 3.8 已移除 clock() 方法 可以使用 time.perf_counter() 或 time.process_time() 方法替代。
if __name__ == "__main__":
    import time

    # start = time.clock()
    start = time.perf_counter()
    print(start)
    for i in range(100):
        print(i)
    end = time.perf_counter()
    print('different is %6.7f' % (end - start))
case014:
if __name__ == '__main__':
    import time
    start = time.time()
    for i in range(3000):
        print(i)
    end = time.time()
    print(end - start)

case015:
if __name__ == "__main__":
    import time
    tl = time.ctime(time.time())
    print(tl[:3])
    print(tl)
    testl = time.asctime(time.localtime(time.time()))
    print(testl)

    testlist = time.asctime(time.gmtime(time.time()))
    print(testlist)

case016:
# 列表使用实例
#新建列表
testlist = [10086,'中国移动',[1,2,4,5]]

#访问列表长度
print(testlist.__len__())
print(len(testlist))

#到列表结尾
print(testlist[1:])

#向列表添加元素
testlist.append('I\'m new here')
print(testlist)
#访问列表最后一个元素
print(testlist[-1])

#弹出列表索引值为1，-1的元素
print(testlist.pop(1))
print(testlist)
print(testlist.pop(-1))
print(testlist)

matrix = [
    [1,2,3],
    [4,5,6],
    [7,8,9]
]
print(matrix)
print(matrix[1])
#访问列[1]
col2 = [row[1] for row in matrix]
print(col2)

col2even = [row[1] for row in matrix if row[1] % 2 == 0]
print(col2even)

col2even_ = [i for i in col2 if i % 2 == 0]
print(col2even_)

case017:
# 某个公司采用公用电话传递数据，数据是四位的整数，在传递过程中是加密的
# 加密规则如下：每位数字都加上5,然后用和除以10的余数代替该数字，再将第一位和第四位交换，第二位和第三位交换
n = int(input('输入一个四位数：\n'))
n = str(n)
a = []
for i in range(4):
    a.append((int(n[i])+5)%10)
a[0],a[3] = a[3],a[0]
a[1],a[2] = a[2],a[1]
print(''.join('%s' %s for s in a))

case018:
# 打印星号
# 读取7个数（1—50）的整数值，每读取一个值，程序打印出该值个数的＊
for i in range(7):
    print('*' * int(input('input a number:\n')))

case019:
#回答结果（结构体变量传递）
if __name__ == '__main__':
    class student:
        x = 0
        c = 0
    def f(stu):
        stu.x = 20
        stu.c = 'c'
    a = student()
    a.x = 3
    a.c = 'c'
    f(a)
    print(a.x,a.c)

case020:
#输入一个奇数，然后判断最少几个 9 除于该数的结果为整数
i = 1
n = int(input("请输入一个奇数："))
while True:
    if (10 ** i - 1) % n == 0:
        print(i)
        print((10 ** i - 1.0)/n)
        break
    else:
        i += 1

case021:
#连接字符串
str1 = ','
mylist = ['Brazil','Russia','India','China']
print(str1.join(mylist))

case022:
# 求0—7所能组成的奇数个数
sum = 0
x = 0
for i in range(1,9):
    if i == 1:
        x = 4
    elif i == 2:
        x = 7 * 4
    else:
        x = 7 * (8 ** (i - 2)) * 4
        print(x)
    sum = sum + x
print(sum)

case023:
#八进制转换为十进制
n = eval('0o'+str(int(input('八进制输入：'))))
print(n)

case024:
#海滩上有一堆桃子，五只猴子来分。第一只猴子把这堆桃子平均分为五份，多了一个，这只猴子把多的一个扔入海中，拿走了一份。
#第二只猴子把剩下的桃子又平均分成五份，又多了一个，它同样把多的一个扔入海中，拿走了一份，
#第三、第四、第五只猴子都是这样做的，问海滩上原来最少有多少个桃子？
if __name__ == "__main__":
    i,x = 0,0
    j = 1
    # x为第5只猴子拿走一份后剩余桃子数量
    # j为正整数
    while(i<5):
        x = 4 * j
        for i in range(0,5):
            if (x % 4 != 0):
                break
            else:
                i += 1
            x = (x / 4) * 5 + 1
        j += 1
    print(x)

case025:
#字符串排序。
#list排序
list = ['baaa','aaab','aaba','aaaa','abaa']
list.sort()
print(list)

case026:
#循环输出列表
# 获取最大值的 key
# 获取最大值
import operator
l = ['huawei','apple','xiaomi','meizu']
for i in l:
    pass
    # print(i)



# 找到年龄最大的人，并输出
if __name__ == "__main__":
    person = {"huawei":100,"apple":99,"xiaomi":98,"meizu":97}
    m = "meizu"
    for k in person.keys():
        if person[m] < person[k]:
            m = k
    # print('%s,%d' % (m,person[m]))
    # 获取最大值的 key
    print(max(person.items(),key = operator.itemgetter(1))[0])
    # 获取最大值
    print(max(person.values()))

case027:
#编写一个函数，输入n为偶数时，调用函数求1/2+1/4+...+1/n,当输入n为奇数时，调用函数1/1+1/3+...+1/n
#偶数 even number
def even(n):
    i = 0
    s = 0.0
    for i in range(2,n+1,2):
        s += 1.0 / i
    return s
def odd(n):
    i = 0
    s = 0.0
    for i in range(1,n+1,2):
        s += 1.0 / i
    return s
if __name__ == "__main__":
    while True:
        n = int(input("input a number:\n"))
        if n == 0:
            print("输入错误！")
            continue
        if n % 2 == 0:
            s = even(n)
        else:
            s = odd(n)
        print(s)
        break

case028:
#列表排序及连接。
a = [2,6,8]
b = [7,0,4]
a.extend(b)
print(a)
a.sort()
print(a)

case029:
#反向输出一个链表。
class Node:
    def __init__(self,data):
        self.data = data
        self.next  = None
    def get_data(self):
        return self.data

class List:
    def __init__(self,head):
        self.head = head
    def is_empty(self):
        return self.get_len() == 0
    def get_len(self):
        length = 0
        temp = self.head
        while temp is not None:
            length += 1
            temp = temp.next
        return length
    def append(self,node):
        temp = self.head
        while temp.next is not None:
            temp = temp.next
        temp.next = node
    def delete(self,index):
        if index < 1 or index > self.get_len():
            print("给定位置不合理")
            return
        if index == 1:
            self.head = self.head.next
            return
        temp = self.head
        cur_pos = 0
        while temp is not None:
            cur_pos += 1
            if cur_pos == index - 1:
                temp.next = temp.next.next
            temp = temp.next
    def insert(self,pos,node):
        if pos < 1 or pos > self.get_len():
            print("给定位置不合理")
            return
        temp = self.head
        cur_pos = 0
        while temp is not Node:
            cur_pos += 1
            if cur_pos == pos - 1:
                node.next = temp.next
                temp.next = node
                break
            temp = temp.next
    def reverse(self,head):
        if head is None and head.next is None:
            return head
        pre = head
        cur = head.next
        while cur is not None:
            temp = cur.next
            cur.next = pre
            pre = cur
            cur = temp
        head.next = None
        return pre
    def print_list(self,head):
        init_data = []
        while head is not None:
            init_data.append(head.get_data())
            head = head.next
        return init_data


if __name__ == "__main__":
    head = Node('head')
    link = List(head)
    for i in range(10):
        node = Node(i)
        link.append(node)
    print(link.print_list(head))
    print(link.print_list(link.reverse(head)))

case030:
# 反向输出一个链表。
if __name__ == "__main__":
    ptr = []
    for i in range(5):
        ptr.append(i)
    print(ptr)
    ptr.reverse()
    ptr.insert(1,1)
    print(ptr)

case031:
#创建一个链表。
class Node:
    def __init__(self,data):
        self.data = data
        self.next = None
    def get_data(self):
        return self.data
class List:
    def __init__(self,head):
        self.head = head
    def is_empty(self):
        return self.get_len() == 0
    def get_len(self):
        length = 0
        temp = self.head
        while temp is not None:
            length += 1
            temp = temp.next
        return length
    def append(self,node):
        temp = self.head
        while temp.next is not None:
            temp = temp.next
        temp.next = node
    def delete(self,index):
        if index < 1 or index > self.get_len():
            print("给定位置不合理")
            return
        if index == 1:
            self.head = self.head.next
            return
        temp = self.head
        cur_pos = 0
        while temp is not None:
            cur_pos += 1
            if cur_pos == index - 1:
                temp.next = temp.next.next
            temp = temp.next
    def insert(self,pos,node):
        if pos < 1 or pos > self.get_len():
            print("给定位置不合理")
            return
        temp = self.head
        cur_pos = 0
        while temp is not Node:
            cur_pos += 1
            if cur_pos == pos - 1:
                node.next = temp.next
                temp.next = node
                break
            temp = temp.next
    def reverse(self,head):
        if head is None and head.next is None:
            return head
        pre = head
        cur = head.next
        while cur is not None:
            temp = cur.next
            cur.next = pre
            pre = cur
            cur = temp
        head.next = None
        return pre
    def print_list(self,head):
        init_data = []
        while head is not None:
            init_data.append(head.get_data())
            head = head.next
        print(init_data)
        return
if __name__ == "__main__":
    head = Node('head')
    link = List(head)
    for i in range(10):
        node = Node(i)
        link.append(node)
    link.print_list(head)
    link.print_list(link.reverse(head))

case032:
N = 3
#stu
#num:string
#score[4]:list
student = []
for i in range(5):
    student.append(['','',[]])
def input_stu(stu):
    for i in range(N):
        stu[i][0] = input("input student num:\n")
        stu[i][1] = input("input sutdent name:\n")
        for j in range(3):
            stu[i][2].append(int(input('score:\n')))
def output_stu(stu):
    for i in range(N):
        print('%-6s%-10s' % (stu[i][0],stu[i][1]))
        for j in range(3):
            print('%-8d' % stu[i][2][j])
if __name__ == '__main__':
    input_stu(student)
    print(student)
    output_stu(student)

case033:
def lenofstr(s):
    return len(s)
print(lenofstr("huahuashijie"))

case034:
if __name__ == "__main__":
    nmax = 50
    n = int(input("请输入总人数："))
    num = []
    for i in range(n):
        num.append(i + 1)
    i,k,m = 0,0,0
    while m < n - 1:
        if num[i] != 0 :
            k += 1
        if k == 3:
            num[i] = 0
            k = 0
            m += 1
        i += 1
        if i == n:
            i = 0
    i = 0
    while num[i] == 0:
        i += 1
    print(num[i])

case035:
#L[-10:]取后面10个数
#实例068：旋转数列
#**题目：**有n个整数，使其前面各数顺序向后移m个位置，最后m个数变成最前面的m个数
from collections import *
list_1 = [4,5,6,7,8,9,3,2,1]
def newList():
    # 使用全局变量
    global list_1
    n = list_1.__len__()
    print(n)
    m = len(list_1)
    print(m)
    k = 4
    list_1 = list_1[-k:] + list_1[0:n-k]
    print(list_1)

deq = deque(list_1,maxlen=len(list_1))
print(list_1)
deq.rotate(int(input("rotate:")))
print(list(deq))

case036:
import math
from tkinter import *
class PTS:
    def __init__(self):
        self.x = 0
        self.y = 0
points = []

def lineToDemo():
    screenx = 400
    screeny = 400
    canvas = Canvas(width = screenx,height = screeny,bg = 'white')

    aspectRatio = 0.85
    maxpts = 15
    h = screeny
    w = screenx
    xcenter = w / 2
    ycenter = h / 2
    radius = (h - 30) / (aspectRatio * 2) - 20
    step = 360 / maxpts
    angle = 0.0
    for i in range(maxpts):
        rads = angle * math.pi / 180.0
        p = PTS()
        p.x = xcenter + int(math.cos(rads) * radius)
        p.y = ycenter + int(math.sin(rads) * radius * aspectRatio)
        angle += step
        points.append(p)
    canvas.create_oval(xcenter - radius,ycenter - radius,xcenter + radius,ycenter + radius)
    for i in range(maxpts):
        for j in range(i,maxpts):
            canvas.create_oval(points[i].x,points[i].y,points[j].x,points[j].y)
    canvas.pack()
    mainloop()
if __name__ == '__main__':
    lineToDemo()

case037:


case038:
case039:
case040:
case041:
case042:
case043:
case044:
case045:
case046:
case047:
case048:
case049:
case050:
case051:
case052:
case053:
case054:
case055:
