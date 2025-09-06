# Third-max-num-in-array
class Solution {
    public int thirdMax(int[] nums) {
        Integer firstMax = null, secondMax = null, thirdMax = null;

        for (int n : nums) {
            // Skip if n is already counted as one of the maximums
            if ((firstMax != null && n == firstMax) || 
                (secondMax != null && n == secondMax) || 
                (thirdMax != null && n == thirdMax)) continue;

            if (firstMax == null || n > firstMax) {
                thirdMax = secondMax;
                secondMax = firstMax;
                firstMax = n;
            } else if (secondMax == null || n > secondMax) {
                thirdMax = secondMax;
                secondMax = n;
            } else if (thirdMax == null || n > thirdMax) {
                thirdMax = n;
            }
        }

        return thirdMax != null ? thirdMax : firstMax;
    }
}
