# Intersection-of-Multiple-Arrays-
class Solution:
    def intersection(self, nums: list[list[int]]) -> list[int]:
        n=len(nums)
        count=Counter()
        for i in nums:
            count.update(i)
        r=[]
        for i,c in count.items():
            if c==n:
                r.append(i)
        return sorted(r)
