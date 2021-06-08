# hello
hello world

## 1.编译可执行文件:
		gcc hello.c
		gcc -o hello hello.c
![编译流程](https://img-blog.csdn.net/20140705144329062?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvYnVwdDA3MzExNA==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)
## [2.预编译](https://github.com/zhang-xixi/study-c-app-hello/wiki/2.%E9%A2%84%E7%BC%96%E8%AF%91):
		gcc -E hello.c -o hello.i
## [3.编译](https://github.com/zhang-xixi/study-c-app-hello/wiki/3.%E7%BC%96%E8%AF%91):
		gcc -S hello.i -o hello.s	
## [4.汇编](https://github.com/zhang-xixi/study-c-app-hello/wiki/4.%E6%B1%87%E7%BC%96):
		gcc -c hello.s -o hello.o
## [5.链接](https://github.com/zhang-xixi/study-c-app-hello/wiki/5.%E9%93%BE%E6%8E%A5):
		gcc hello.o -o hello