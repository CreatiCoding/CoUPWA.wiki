## 1. promise 와 request의 사용
```js
const request = require('request');
new Promise((resolve, reject)=>{
	console.log(1);
	resolve(new Promise((resolve, reject)=>{
		request({url:'http://www.naver.com'},()=>{
			console.log(2);
			resolve(3);
		});
	}));
}).then(data=>{
	console.log(data);
});
```
### 결과
```
1
2
3
```
***
