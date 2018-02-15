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
## 2. promise all과 for 문 사용
```js
let value = [1,2,3,4,5];
var promises = [];

for(let i=0;i<5;i++){
	promises.push(
		((data)=>{
			return new Promise((resolve, reject)=>{
				setTimeout(() => {
					resolve(data*10);
				}, 3000);
			});
		})(value[i])
	);
}

Promise.all(promises).then((data) => {
	console.log(data);
}).catch((e) => {
	console.log(e);
});
```
### 결과
```
[10, 20, 30, 40, 50]
```
***
