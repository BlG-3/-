# 封装

### 合理隐藏，合理暴露

举个例子，汽车方向盘需要暴露，发动机需要隐藏

```Java
public class Test{
	public static void main(String[] args){
	//目标：搞清楚封装的核心思想：合理隐藏，合理暴露
        Student s1 = new Student();
	}
}
```

```Java
package com.itheima.capsulation:

public class Student{
	//合理隐藏，使用private关键字修饰成员变量，就只能在本类中直接访问
    private String name;
	private int age;
	private double chinese;
	private double math;
    
    //合理暴露，运用set和get方法堆成员变量进行赋值
    public void setAge(int age){
        //进行合理判断后赋值，防止随意赋值
        if(age > 0&&age < 200){
            this.age = age;
        }else{
        	System.out.println("您输入的数据不符合实际");
        }
    }
    
    public int getAge(){
        return age;
    }
	
	public void printAllScore(){
	 	System.out.println(name + "的总成绩是：" +(chinese+math));
	}
	
	public void printAverageScore(){
		System.out.println(name + "平均成绩是：" + (chinese+math)/2);
	}
}
```

## 小结:

![image-20250918154131305](C:\Users\21423\AppData\Roaming\Typora\typora-user-images\image-20250918154131305.png)

