## What is Promise ? How to utilize it ?
- The Promise object is used for deferred and asynchronous computations. A Promise is in one of the three states:

> pending: initial state, not fulfilled or rejected.  
> fulfilled: successful operation  
> rejected: failed operation.

- Another term describing the state is settled: the Promise is either fulfilled or rejected, but not pending.
- The Promise interface represents a proxy for a value not necessarily known when the promise is created. It allows you to associate handlers to an asynchronous action's eventual success or failure. This lets asynchronous methods return values like synchronous methods: instead of the final value, the asynchronous method returns a promise of having a value at some point in the future.
- 以下是個人理解, 可能有誤
 - Promise 可以把原本 async 的傳回來的值, 變成用 .then 的 method 可以接續使用, 像是 synchronous 的方法在使用
```javascript
new Promise(executor);
new Promise(function(resolve, reject) { ... });
```
- 可以傳入 executor(其實就是有兩個 argument 的 function object) 或是 `function(resolve, reject)`
 - async 成功回來的 value 餵給 resolve, ex: `resolve(value)`
 - async 發生錯誤時把 error 傳給 reject, ex: `reject(error)`

- 流程圖:  
[[https://github.com/roylo/Note/blob/master/PromistNote/promises_flow.png]]

## Methods
- [Promise.resolve()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve)

## Reference Link
- [Promise Summary](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)