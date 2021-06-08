# hello
hello world

## 1.编译可执行文件:
		gcc hello.c
		gcc -o hello hello.c
## [2.预编译](https://github.com/zhang-xixi/study-c-app-hello/wiki/1.%E9%A2%84%E7%BC%96%E8%AF%91):
		gcc -E hello.c -o hello.i
## 3.编译:
		gcc -S hello.i -o hello.s	
## 4.汇编:
		gcc -c hello.s -o hello.o
## 5.链接:
		gcc hello.o -o hello