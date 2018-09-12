**Best practice :

https://hackernoon.com/creating-adaptable-data-stores-in-angular-38df2d22b5c
https://blog.angular-university.io/angular-2-redux-ngrx-rxjs/
notification => https://blog.angular-university.io/angular-ngrx-store-and-effects-crash-course/


1. khi loadchildren module lazy thì nên dùng canLoad thay vì dùng canactive :) vì khi chạy vòng đời của nó sẽ check và bỏ qua việc load module home trước khi vào ứng dụng

2. exemple ngrx:  https://mherman.org/blog/authentication-in-angular-with-ngrx/#ngrx-effects-1

https://blog.angularindepth.com/ngrx-tips-tricks-69feb20a42a7

3. npm audit fix -> fix securety khi install pageket

4. ngrx là có thể sử dụng lại reducer/action cho nhiều component
	dùng thêm ngrx entities﻿

5. function in angular js
https://rxjs-dev.firebaseapp.com/api/operators/switchMap
http://reactivex.io/rxjs/class/es6/Observable.js~Observable.html#instance-method-switchMap