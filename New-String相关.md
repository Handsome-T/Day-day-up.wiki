
intern()函数用法：返回字符串的规范化表示。首先检查常量池中是否存在与此字符串equal的字符串，如果存在则返回该引用；不存在，把字符串放入常量池中。JDK1.7后，不再拷贝一份字符串放入常量池，而是在常量池中生成一个对堆中对象的引用。
```
public class HelloWorld {
    public static void main(String []args) {
	String str2 = new String("str")+new String("01");
	String str1 = "str01";
	str2.intern();
	System.out.println(str2==str1);
    }
}
```
```
false
```
解析：在new“str”和“01”时，会分别在常量池放入“str”和“01”，然后使用stringbuilder.append()方法拼接字符串，在堆中新建“str01”对象。当新建字符串“str01”常量池中不存在此字符串，因此需要在常量池中加入并建立引用str1指向常量池中的对象。str2.intern()检查发现此时常量池中存在该字符串，那么返回引用（注意此时返回的引用并没有赋值给str2，因此str2还是指向堆中的对象）。所以返回false。
```
public class HelloWorld {
    public static void main(String []args) {
	String str2 = new String("str")+new String("01");
	String str1 = "str01";
	str2=str2.intern();
	System.out.println(str2==str1);
    }
}
```
```
true
```

解析：区别在于把返回的常量池中字符串的引用赋值给了str2，这样str2和str1都指向常量池字符串，所以结果为true。而且堆中的对象可以被回收了。
```
public class HelloWorld {
    public static void main(String []args) {
	String str2 = new String("str")+new String("01");
	str2.intern();
	String str1 = "str01";
	System.out.println(str2==str1);
    }
}
```
```
true
```

解析：改变了代码顺序。str2.intern()检查发现此时常量池没有此字符串，因此在常量池中加入该对象的引用。而在进行String str1 = “str01”;字面量赋值的时候，常量池中已经存在一个引用，所以直接返回了该引用，因此str1和str2都指向堆中的同一个字符串，返回true。

```
public class HelloWorld {
    public static void main(String []args) {
	String str1 = "ab";
	String str2 = "a"+"b";
	String str3 = str1 +"b";
	String str4 = new String("ab");
	String str5 = new String("ab");

	System.out.println(str1 == str2);
        //因为有变量的+实际上是使用StringBuilder.append来完成，会生成不同的对象。
	System.out.println(str1 == str3);
	System.out.println(str3 == str4);
	System.out.println(str4 == str5);

    }
}
```
```
String s1 = “abc”;
final String s2 = “a”;
final String s3 = “bc”;
String s4 = s2 + s3;
System.out.println(s1 == s4);
```
解析：A：true，因为final变量在编译后会直接替换成对应的值，所以实际上等于s4=”a”+”bc”，而这种情况下，编译器会直接合并为s4=”abc”，所以最终s1==s4。
```
String s = new String(“abc”);
String s1 = “abc”;
String s2 = new String(“abc”);
System.out.println(s == s1.intern());
System.out.println(s == s2.intern());
System.out.println(s1 == s2.intern());
A：false，false，true。
```

https://blog.csdn.net/soonfly/article/details/70147205
