## Go 反射(reflect)
#### 反射的基本概念
两个基本概念：Type和Value，他们是Go语言包中Reflect空间里最重要的两个类型，Type主要表达的是被反射的这个变量本身的类型信息，而Value则为该变量实例本身的信息
#### 反射的作用
通过反射，你将获取丰富的类型信息，并且可以通过这些类型信息做非常灵活的工作。

例如：
```
package main

func main() {
	fmt.Println(Hello())
	//var x float64 = 3.4
	//p := reflect.ValueOf(&x)
	//fmt.Println("type of p :", p.Type())
	//fmt.Println("set :", p.CanSet())
	//v := p.Elem()
	//fmt.Println("set: ", v)
	//fmt.Println(v.CanSet())
	//v.SetFloat(7.1)
	//fmt.Println(v.Interface())
	//fmt.Println(v, reflect.TypeOf(v))

	//type T struct {
	//	A int
	//	B string
	//}
	//t := T{
	//	A: 0,
	//	B: "b",
	//}
	//s := reflect.ValueOf(&t).Elem()
	//fmt.Println(s)
	//typeOfT := s.Type()
	//fmt.Println(typeOfT, s.NumField())
	//for i:=0; i<s.NumField(); i++ {
	//	f := s.Field(i)
	//	fmt.Printf("%d: %s %s = %v\n", i, typeOfT.Field(i).Name, f.Type(), f.Interface())
	//}
}
```
