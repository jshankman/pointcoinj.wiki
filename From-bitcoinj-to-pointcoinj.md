```
    ____        _       __  ______      _      _____
   / __ \____  (_)___  / /_/ ____/___  (_)___ /_   /
  / /_/ / __ \/ / __ \/ __/ /   / __ \/ / __ \_/  /
 / ____/ /_/ / / / / / /_/ /___/ /_/ / / / / /   /
/_/    \____/_/_/ /_/\__/\____/\____/_/_/ /_/___/ 
```

#Changes Made
**The following is a list of changes made to bitcoinj to make it into pointcoinj:**    
1. Changed the mining base subsidy from 50 BTC to 10 PTC (4/11/15)    
2. Changed the target timespan from 2 weeks to 4 hours (4/11/15)    
3. Changed the target spacing to 10 minutes (4/11/15)    
4. Set the magic number to `0xbaceface`  instead of `0xd9b4bef9`* (4/11/15)    
5. Set the default port to `22228` (4/12/15)    
6. Make all PointCoin addresses start with `P` (4/13/15)   
7. Changed genesis block and MainNet params to match those found in github.com/pointcoin/btcnet (4/16/15)              

*`0xbaceface` was coded as `0xcefaceba` due to endian-ness  
#Changes to Make
**The following is a list of changes left to make in order for the base bitcoinj to become compliant with the PointCoin protocol:**    
2. Change references from bitcoinj to pointcoinj