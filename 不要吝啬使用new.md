[牛客JZ-41 和为s的正数连续序列](https://www.nowcoder.com/practice/c451a3fd84b64cb19485dad758a55ebe?tpId=13&rp=1&ru=%2Fta%2Fcoding-interviews&qru=%2Fta%2Fcoding-interviews%2Fquestion-ranking)


错误示范：
```java
import java.util.ArrayList;
public class Solution {
    public ArrayList<ArrayList<Integer> > FindContinuousSequence(int sum) {
        int p=1;
        ArrayList<Integer> a=new ArrayList<Integer>();
        ArrayList<ArrayList<Integer>> ans=new ArrayList <ArrayList<Integer>>();
        while(p<sum){
            a.clear();
            int count=p;
            int total=p;
            a.add(p);
            while(total<sum){
                count++;
                total=total+count;
                a.add(count);
            }
            if(total==sum){
                ans.add(a);
            }
            p++;
        }
        return ans;
    }
}
```

千万不要吝啬使用new，本想全局新建a，然后每次都a.clear(),每次重新更改元素来减少new的次数，试图节省空间（想的多余了，要相信JVM是可以自动回收的，现在还用着c++的思想），结果由于ans.add(a),加入的应该是a的引用地址（也就是加入的只有是a这个对象）,每次虽然都add了对的结果比如[2,3,4]和[4,5]（但是实际add的是【a，a】），每次循环都改了引用地址对应的实例内容（即a的内容），所以当sum=9时最终结果为[[8,9][8,9]].

正确：
```java
import java.util.ArrayList;
public class Solution {
    public ArrayList<ArrayList<Integer> > FindContinuousSequence(int sum) {
        int p=1;
        ArrayList<ArrayList<Integer>> ans=new ArrayList <ArrayList<Integer>>();
        while(p<sum){
            //千万不要吝啬使用new，本想全局新建a，然后每次都a.clear,每次重新更改元素来节省空间，结果由于ans.add(a),加入的应该是引用,每次虽然都add了对的结果，但是你 
              改了引用地址对应的实例内容，所以最终结果为[[8,9][8,9]].
            ArrayList<Integer> a=new ArrayList<Integer>();
            int count=p;
            int total=p;
            a.add(p);
            while(total<sum){
                count++;
                total=total+count;
                a.add(count);
            }
            if(total==sum){
                ans.add(a);
            }
            p++;
        }
        return ans;
    }
}
```