1. install geth  https://github.com/ethereum/go-ethereum/
2. start in fast mode `geth  --fast`
4. using range
```
function range(start, stop, step) {
    if (typeof stop == 'undefined') {
        // one param defined                                                                                             
        stop = start;
        start = 0;
    }

    if (typeof step == 'undefined') {
        step = 1;
    }

    if ((step > 0 && start >= stop) || (step < 0 && start <= stop)) {
        return [];
    }

    var result = [];
    for (var i = start; step > 0 ? i < stop : i > stop; i += step) {
        result.push(i);
    }

    return result;
};```

3. > `eth.syncing` to see the current block numbers
```
{
  currentBlock: 3945227,
  highestBlock: 5253722,
  knownStates: 13545052,
  pulledStates: 13511495,
  startingBlock: 984978
}
```

3. get the top zero transactions from eth.syncing.startingBlock to  eth.syncing.highestBlock
`items2={}; items = range( eth.syncing.startingBlock, eth.syncing.highestBlock).map(function(b){ l= eth.getBlock(b).transactions.map(function(f) { t= eth.getTransaction(f); v = t.value;  if (v == 0) { items2[t.to] = (items2[t.to] || 0) + 1 ;} else { return false;} }); return l.filter(Boolean); }); items2; `

4. sort them `keysSorted = Object.keys(items2).sort(function(a,b){return items2[a]-items2[b]})`

