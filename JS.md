### 目录
>* <a href="#1">1.判断是否滚动到页面底部</a>
>* <a href="#2">2.判断元素是否在可视范围内</a>
>* <a href="#3">3.函数节流</a>
>* <a href="#4">4.函数防抖</a>
>* <a href="#5">5.获取页面链接的指定参数</a>


### <a name="1">1.判断是否滚动到页面底部</a>
>* 返回值为true/false
```javascript
function bottomVisible() {
  return document.documentElement.clientHeight + window.scrollY >= (document.documentElement.scrollHeight || document.documentElement.clientHeight)
}
```
### <a name="2">2.判断元素是否在可视范围内</a>
>* partiallyVisible为是否为完全可见
```javascript
function elementIsVisibleInViewport(el, partiallyVisible = false) {
  const {top, left, bottom, right} = el.getBoundingClientRect()
  return partiallyVisible ?
    ((top > 0 && top < innerHeight) || (bottom > 0 && bottom < innerHeight)) &&
    ((left > 0 && left < innerWidth) || (right > 0 && right < innerWidth)) :
    top >= 0 && left >= 0 && bottom <= innerHeight && right <= innerWidth
}
```
### <a name="3">3.函数节流</a>
```javascript
function throttle(fn, interval = 300) {
  let canRun = true;
  return function () {
    if (!canRun) return;
    canRun = false;
    fn.apply(this, arguments);
    setTimeout(() => {
      canRun = true;
    }, interval);
  };
}
```
### <a name="4">4.函数防抖</a>
```javascript
function debounce(fn, interval = 300) {
  let timeout = null;
  return function () {
    clearTimeout(timeout);
    timeout = setTimeout(() => {
      fn.apply(this, arguments);
    }, interval);
  };
}
```
### <a name="5">5.获取页面链接的指定参数</a>
```javascript
function getURLParam(key) {
  const params = window.location.href.match(/([^?=&]+)(=([^&]*))/g)
  return (params?params.reduce(
    (a, v) => (a[v.slice(0, v.indexOf('='))] = v.slice(v.indexOf('=') + 1), a), {}
  ):[])[key]
}
```