## 최댓값과 최솟값
https://school.programmers.co.kr/learn/courses/30/lessons/12939



```Java

# Array 순수 구현 
class Solution {
    public String solution(String s) {
        String[] numbers = s.split(" ");
        
        // 첫 번째 숫자로 최소값과 최대값 초기화
        int min = Integer.parseInt(numbers[0]);
        int max = Integer.parseInt(numbers[0]);
        
        // 배열을 순회하면서 직접 비교
        for (String num : numbers) {
            int currentNum = Integer.parseInt(num);
            if (currentNum < min) min = currentNum;
            if (currentNum > max) max = currentNum;
        }
        
        return min + " " + max;
    }
}


```
```java

# Array 사용 구현 
import java.util.Arrays;

class Solution {
    public String solution(String s) {
        int[] numbers = Arrays.stream(s.split(" "))
                             .mapToInt(Integer::parseInt)
                             .toArray();
        
        return Arrays.stream(numbers).min().getAsInt() 
               + " " + 
               Arrays.stream(numbers).max().getAsInt();
    }
}

```


```java
public class GetMinMaxString {
    public String getMinMaxString(String str) {
        String[] tmp = str.split(" ");
        int min, max, n;
        min = max = Integer.parseInt(tmp[0]);
        for (int i = 1; i < tmp.length; i++) {
                n = Integer.parseInt(tmp[i]);
            if(min > n) min = n;
            if(max < n) max = n;
        }

        return min + " " + max;

    }

public class GetMinMaxString {
    public String getMinMaxString(String str) {
        String[] tmp = str.split(" ");
        int min, max, n;
        min = max = Integer.parseInt(tmp[0]);
        for (int i = 1; i < tmp.length; i++) {
                n = Integer.parseInt(tmp[i]);
            if(min > n) min = n;
            if(max < n) max = n;
        }

        return min + " " + max;

    }

    public static void main(String[] args) {
        String str = "1 2 3 4";
        GetMinMaxString minMax = new GetMinMaxString();
        //아래는 테스트로 출력해 보기 위한 코드입니다.
        System.out.println("최대값과 최소값은?" + minMax.getMinMaxString(str));
    }
}
```


