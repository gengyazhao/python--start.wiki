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
case018:
case019:
case020:
case021:
case022:
case023:
case024:
case025:
case026:
case027:
case028:
case029:
case030:
case031:
case032:
case033:
case034:
case035:
case036:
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
