### 目录
>* <a href="#1">1.判断是否滚动到页面底部</a>
>* <a href="#2">2.判断元素是否在可视范围内</a>
>* <a href="#3">3.函数节流</a>
>* <a href="#4">4.函数防抖</a>
>* <a href="#5">5.获取页面链接的指定参数</a>
>* <a href="#6">6.获取用户地理位置</a>


### <a name="1">1.判断是否滚动到页面底部</a>
>* 返回值为true/false
```javascript
export const bottomVisible = () => {
  return document.documentElement.clientHeight + window.scrollY >= (document.documentElement.scrollHeight || document.documentElement.clientHeight)
}
```
### <a name="2">2.判断元素是否在可视范围内</a>
>* partiallyVisible为是否为部分可见
```javascript
export const elementIsVisibleInViewport = (el, partiallyVisible = false) => {
  const {top, left, bottom, right} = el.getBoundingClientRect()
  return partiallyVisible ?
    ((top > 0 && top < innerHeight) || (bottom > 0 && bottom < innerHeight)) &&
    ((left > 0 && left < innerWidth) || (right > 0 && right < innerWidth)) :
    top >= 0 && left >= 0 && bottom <= innerHeight && right <= innerWidth
}
```
### <a name="3">3.函数节流</a>
```javascript
export const throttle = (fn, interval = 300) => {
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
export const debounce = (fn, interval = 300) => {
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
export const getURLParam = (key) => {
  const params = window.location.href.match(/([^?=&]+)(=([^&]*))/g)
  return (params?params.reduce(
    (a, v) => (a[v.slice(0, v.indexOf('='))] = v.slice(v.indexOf('=') + 1), a), {}
  ):[])[key]
}
```

###  <a name="6">6.获取用户地理位置</a>
```javascript
/**
 * @description 获取用户地理位置
 * @returns promise resolve 用户地理位置对象
 */
export const getUserLocation = () => {
  return new Promise((resolve, reject) => {
    // 20s后，无论用户是否点击了弹出框中的"允许""不允许"，都reject()一次
    // 需要注意的是，弹框显示的过程中，等待的时间也计算在内
    setTimeout(function () {
      reject(new Error('用户长时间未授权获取地理位置'))
    }, 20000)
    if (navigator && navigator.geolocation) {
      navigator.geolocation.getCurrentPosition(function (position) {
        let coords = (position || {}).coords
        if (coords && coords.latitude && coords.longitude) {
          resolve(coords)
        } else {
          reject(new Error('获取位置失败，请稍后重试'))
        }
      }, function (error) {
        reject(error)
      }, {
        enableHighAccuracy: true, // 是否使用其最高精度来表示结果, 注意，这会导致较慢的响应时间或者增加电量消耗（比如对于支持gps的移动设备来说）
        timeout: 20000, // 设备必须在多长时间（单位毫秒）内返回一个位置，默认值是 Infinity
        maximumAge: 60000 // 可以返回多长时间（即最长年龄，单位毫秒）内的可获取的缓存位置。默认值：0。如果设置为 0, 说明设备不能使用一个缓存位置，而且必须去获取一个真实的当前位置。
      })
    } else {
      reject(new Error('您的手机似乎不允许定位，请检查后重试'))
    }
  })
}
```