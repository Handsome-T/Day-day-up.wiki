```
dp[0][0]=arr[0]
dp[0][1]=0
dp[1][0]=arr[0]+arr[1]
dp[1][1]=arr[0]
for i in range(2,n):
    dp[i][0]=min(dp[i-2][1]+arr[i-1]+arr[i],dp[i-1][1]+arr[i])
    dp[i][1]=min(dp[i-2][0],dp[i-1][0])
return(min(dp[i]))
```