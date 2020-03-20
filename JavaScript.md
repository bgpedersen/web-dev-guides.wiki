## Contents
* [Retry promise function with times and delay](#retry-promise-function-with-times-and-delay)

## Web Guides
* [The definitive source of the best JavaScript libraries, frameworks, and plugins.](https://www.javascripting.com/)
* [ECMAScript compatibility table](http://kangax.github.io/compat-table/es6/)
* [JSONPlaceholder - Fake Online REST API for Testing and Prototyping](https://jsonplaceholder.typicode.com/)
* [CDNjs](https://cdnjs.com/libraries)
* [The Modern JavaScript Tutorial](https://javascript.info/)
* [Developer Roadmaps](https://roadmap.sh/roadmaps)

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
