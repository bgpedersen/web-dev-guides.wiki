## Contents
* [Retry promise function with times and delay](#retry-promise-function-with-times-and-delay)
## Promises
### Retry promise function with times and delay
```javascript
retry = (fn, times, delay) => {
  return new Promise((resolve, reject) => {
    let error;
    const attempt = () => {
      if (times === 0) {
        reject(error);
      } else {
        fn()
          .then(resolve)
          .catch(e => {
            times--;
            error = e;
            console.error(
              `${times} attempts left. Error: ${JSON.stringify(error)}`
            );
            setTimeout(() => {
              attempt();
            }, delay);
          });
      }
    };
    attempt();
  });
};
```
**use like so:**
```javascript
await retry(
    someAsyncFunction,
    5,
    2000
  );
```
