定义c函数hello
倒入C
go函数调用c函数
在go main中调用go函数 这样就是相当于调用c函数hello
```

package main

/*
#include <stdio.h>
int hello() {
    printf("hello, cgo");
    return 1;
}
*/
import "C"
import "fmt"

func Hello() int {
	return int(C.hello())
}

func main() {
	fmt.Println(Hello())
}

```