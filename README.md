# Distinct-subsequences
class Solution(object):     def numDistinct(self, s, t):         m,n=len(s),len(t)         dp=[[1]+[0]*n for _ in range(m+1)]         for i in range(m):             for j in range(n):                 dp[i+1][j+1]=dp[i][j]+dp[i][j+1] if s[i]==t[j] else dp[i][j+1]         return dp[m][n]
