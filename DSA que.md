1) [Maximum Difference Between Increasing Elements](https://leetcode.com/problems/maximum-difference-between-increasing-elements/description/)

solution:
```c++
class Solution {
public:
    int maximumDifference(vector<int>& nums) {
        int mini = nums[0];
        int maxDiff = -1;

        for(int i =1 ; i<nums.size();i++){
            if(nums[i]>mini){
                maxDiff = max(maxDiff,(nums[i]-mini));
            }

            mini = min(mini,nums[i]);
        }
        return maxDiff;
    }
};
```

2) Check if Binary String Has at Most One Segment of Ones ([Link](https://leetcode.com/problems/check-if-binary-string-has-at-most-one-segment-of-ones/))

```c++
class Solution {
public:
    bool checkOnesSegment(string s) {
        int count = 0;
        char curr=0 ;   
        for(char c: s){
            
            if(curr != '1' && c == '1'){
                curr = '1';
                count++;
            }
            else if(c == '0'){
                curr = '0';
            }
        }
        if(count == 1)return true;

        return false;

    }
};
```

3) Pairs of Songs With Total Durations Divisible by 60 ([Link](https://leetcode.com/problems/pairs-of-songs-with-total-durations-divisible-by-60/description/))

```c++
class Solution {
public:
    int numPairsDivisibleBy60(vector<int>& time) {

        vector<int> freq(60, 0);

        int count = 0;

        for (int t : time) {

            int rem = t % 60;

            // Complement needed
            int needed = (60 - rem) % 60;

            // Add previous matching remainders
            count += freq[needed];

            // Store current remainder
            freq[rem]++;
        }

        return count;
    }
};
```

4) Expressive Words [link](https://leetcode.com/problems/expressive-words/)



