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

千万不要吝啬使用new，本想全局新建a，然后每次都a.clear,每次重新更改元素来节省空间，结果由于ans.add(a),加入的应该是引用,每次虽然都add了对的结果，但是你改了引用地址对应的实例内容，所以当sum=9时最终结果为[[8,9][8,9]].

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