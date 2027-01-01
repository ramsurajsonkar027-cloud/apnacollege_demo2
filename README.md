# apnacollege_demo2
This is my first repositry
<br>
Author-Ram suraj sonkar
this is a surya change
this is my day 10
Today date 17/12/2026
class Solution {
    public int diagonalSum(int[][] mat) {
        int sum = 0;
        int n= mat.length;
        for(int i=0; i<n; i++){
            sum += mat[i][i];
            sum += mat[i][n -1 -i];
        }
        if(n%2 == 1){
            sum -= mat[n/2][n/2];
        }
        return sum;
    }
}
283 problem
class Solution {
    public void moveZeroes(int[] nums) {
        int n = nums.length;
        int j=0;
        for(int i=0; i<n; i++){
                if(nums[i] != 0){
                    // if(i!=j){
                     int temp = nums[i];
                     nums[i] = nums[j];
                     nums[j] = temp;
                     j++;
            // }
        }
    }
}
}



2956

class Solution {
    public int[] findIntersectionValues(int[] nums1, int[] nums2) {

        int count1 = 0;
        int count2 = 0;

        for (int i = 0; i < nums1.length; i++) {
            for (int j = 0; j < nums2.length; j++) {
                if (nums1[i] == nums2[j]) {
                    count1++;
                    break;
                }
            }
        }

        for (int i = 0; i < nums2.length; i++) {
            for (int j = 0; j < nums1.length; j++) {
                if (nums2[i] == nums1[j]) {
                    count2++;
                    break;
                }
            }
        }

        return new int[]{count1, count2};
    }
}
...

....
==

