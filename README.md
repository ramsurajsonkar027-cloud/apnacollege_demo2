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
