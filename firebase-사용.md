```console
npm install -g firebase-tools

firebase login

npm run build

```
중요한 부분 init를 했을 때 npm run build가 된것을 할 것이므로 build라고 쳐야함 not Public!!!
```console
firebase init

firebase use --add

firebase deploy
```

***

# 데이터 베이스 사용

컬렉션 --> 도큐먼트

           컬렉션 --> 도큐먼트

이런 식으로 만들 수 있는데 도큐먼트가 모여 컬렉션이 되는 것임.

데이터베이스 연결을 위해 설치 할 것들
```console
npm install --save firebase
```


```javascript
import app from 'firebase'
import 'firebase/app'

const config = {
    apiKey: "AIzaNtDI",
    authDomain: "
    databaseURL: "",
    projectId: ",
    storageBucket: "b",
    messagingSenderId: "86"
  };

  app.initializeApp(config)

  const firestore = new app.firestore()
  firestore.settings({timestampsInSnapshots:true})
  export default firestore
```


```javascript
import React, { Component } from 'react';
import firestore from './firebase'    //firebase.js에서 firestore를 불러옴

class App extends Component {
  state = {
    tasks: [
      { todo: '회식참가' },
    ],
    task: ""
  }
  componentDidMount(){   //화면에 붙고나서 시작됨
    firestore.collection('tasks').doc('1').get()   //1번째 문서에서 doc.data를 불러옴
    .then(doc=>console.log(doc.data()))
  }
```