# gcc
gcc(GNU Compiler Collection)為跨平台編譯程式，作用為把.c檔編譯成一個執行檔，總共會執行以下四個步驟
* 預處理(preprocessing)，產生 .i 的檔案
* 編譯(compiling)將預處理的檔案組譯成組合語言, 產生 .s 的檔案
* 組譯(assembling)將組合語言變成機器碼 .o 的檔案
* 連接(linking)連接函式庫與其他檔案，產生可執行檔
而gcc發展至今，不僅支援C語言，有支援C++, Java, Objective-C等等，因此，gcc由原本GNU C Compiler，逐漸轉變為GNU Compiler Collection。
> hello.c:

```c
// hello.c
#include <stdio.h>
 
int main() {
    printf("Hello, world!\n");
    return 0;
}

> gcc hello.c
$ chmod a+x a.out
$ ./a.out
// (Windows) In CMD shell
> gcc -o hello.exe hello.c
  // Compile and link source file hello.c into executable hello.exe
> hello
  // Execute hello.exe under CMD shell

// (Unixes / Mac OS X) In Bash shell
$ gcc -o hello hello.c
$ chmod a+x hello
$ ./hello
```
