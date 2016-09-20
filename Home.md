# Android编程规范

> 初步整理的代码规范,还请大家一起完善

## 变量

1. **命名**

   * 非public非static的域要声明以m开头
   * static域以s开头
   * 其他类型的域都以小写字母开头
   * 常量名命名模式为CONSTANT_CASE，全部字母大写，用下划线分隔单词
   * 非常量字段名以lowerCamelCase风格编写
   
   如下：
   
		   public class MyClass {
		      public static final int SOME_CONSTANT = 42;
		      private static MyClass sSingleton;
		      
		      public int publicField;      
		      private int mPrivate;
		   }

2. **XML命名**

   **格式：** 控件_模块名_作用 
   
   如下：
   
		TextView id:        tv_模块名_作用
		RelativeLayout  id: rl_模块名_作用
   
3. **限制变量的作用域**
   
   即用即声明，减小每个变量的生命周期

4. **根据变量作用域设定声明顺序**
   
		   public static final ...;
		   private static final ...;
		   
		   public static ...;
		   private static ...;
		   
		   public final ...;
		   public ...;
		   
		   private final ...; 
		   private ...;    

## 方法

1. **命名**

  * 方法名都以lowerCamelCase风格编写。
  * 方法名通常是动词或动词短语，在表达清楚的情况下尽可能简短
  
2. **统一的{}书写**

  前半括号同行书写，后半括号提行
  
  如下：
  
		  int func() {
		        if (something) {
		            // ...
		        } else if (somethingElse) {
		            // ...
		        } else {
		            // ...
		        }
		   }
		   
3. **根据变量作用域设定声明顺序**
   
		   public static final ...;
		   private static final ...;
		   
		   public static ...;
		   private static ...;
		   
		   public final ...;
		   public ...;
		   
		   private final ...; 
		   private ...;
		   
4.  **相似方法**
    
    当一个类有多个构造函数，或是多个同名方法，这些函数或方法应该按顺序出现在一起，中间不要放进其它函数或方法.
    
5. **大括号**
    
    大括号与if, else, for, do, while语句一起使用，即使只有一条语句(或是空)，也应该把大括号写上。
    
6. **空块**

    一个空的块状结构里什么也不包含，大括号可以简洁地写成{}，不需要换行。例外：如果它是一个多块语句的一部分(if/else 或 try/catch/finally) ，即使大括号内没内容，右大括号也要换行。
    
		    void doNothing() {}
		    
7. **列限制**

    为了代码便于阅读，一个项目一行最多可以有100个字符，除了下述例外，任何一行如果超过这个字符数限制，必须换行。
    
    * 不可能满足列限制的行(例如，Javadoc中的一个长URL等)
    * package和import语句
    * 注释中那些可能被剪切并粘贴到shell中的命令行
		   
## 注释

* 尽量删掉无用的注释代码
* 注释添加规则：

  * 在比较复杂的策略前面加上说明，解释为什么使用该策略
  * 诡异的产品设计
  * 关键变量与函数 

## 日志

* 尽量删除无用的日志打印，频繁打印Log 会影响性能

## 异常

* **catch具体的异常**

不要使用以下方式：

		try {
		   someComplicatedIOFunction();        // may throw IOException
		   someComplicatedParsingFunction();   // may throw ParsingException
		   someComplicatedSecurityFunction();  // may throw SecurityException
		   // phew, made it all the way
		} catch (Exception e) {                 // I'll just catch all exceptions
		   handleError();                      // with one generic handler!
		}

推荐使用以下方式：

		Set createSet(Class cl) {
		   // Instantiate class cl, which represents some sort of Set
		   try {
		       return (Set) cl.newInstance();
		   } catch(IllegalAccessException e) {
		       throw new IllegalArgumentException(cl + " not accessible");
		   } catch(InstantiationException e) {
		       throw new IllegalArgumentException(cl + " not instantiable");
		   }
		}


## 其他

* Hard Code

  避免在代码中把字符串写死，尽量集中放在Constats类中，ui中展示的string需要声明在string.xml中，可以根据语言环境进行切换.

## 参考链接

[Code Style for Contributors](http://source.android.com/source/code-style.html )
