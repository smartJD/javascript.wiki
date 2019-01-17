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

firebase에 넣은 내용을 get 하는 방법(가져오는 방법)
```javascript
  componentDidMount() {
    const tasks = []
    firestore.collection('tasks')
      .get()            //firebase 내용 가져오는 명령
      .then(docs => {
        docs.forEach(   //firebase는 map을 사용할 수 없고 forEach를 사용함.
          doc => tasks.push({ ...doc.data() })  //...을 통해서 펼쳐서 하나씩 넣음
          )
          this.setState({tasks})    
          //get()이 된 다음에 갱신하도록 하기위해서 get() 안쪽에 집어넣음
      }
```

```javascript
class App extends Component {
  state = {
    tasks: [
      { todo: '회식참가' },
    ],
    task: ""
  }
  componentDidMount() {
    const tasks = []
    firestore.collection('tasks')
      .get()            //firebase 내용 가져오는 명령
      .then(docs => {
        docs.forEach(   //firebase는 map을 사용할 수 없고 forEach를 사용함.
          doc => tasks.push({ ...doc.data(), id:doc.id })  //...을 통해서 펼쳐서 하나씩 넣음
          )
          this.setState({tasks})    
          //get()이 된 다음에 갱신하도록 하기위해서 get() 안쪽에 집어넣음
      }
      
      )
    

  }
  click = () => {
    if(this.state.task ==="") return
    console.log("클릭")
    firestore.collection('tasks').add( {todo:this.state.task}  ) 
    ////firebase에서 id를 만들어주므로 현재는 없음
      .then(doc=>{
        this.setState({
          tasks: [...this.state.tasks, { todo: this.state.task,id:doc.id }],  
          //펼침상태로 넣고 추가로 넣음. 지금 id가 있으므로 저장할 때도 id를 넣어서 저장함.
          task: ""
        })    
      }) 

  change = (e) => {
    this.setState({
      task: e.target.value

    })
  }
  remove = (e) => {
    firestore.collection('tasks').doc(e).delete()
    const tasks = this.state.tasks.filter((task, i) => e !== task.id)
    // 필터는 false인것만 삭제함 그래서 e와 i가 같으면 false를 반환해서 삭제시킴!!
    this.setState({ tasks })

    console.log(e)
  }

  render() {
    const tasks = this.state.tasks
    const tasksDis = tasks.map((task, i) => {
      return <li key={task.id} onClick={() => this.remove(task.id)}>{task.todo}  </li>
      // onClick = {this.remove(i)} 로 만들면 remove가 나오자마자 실햄됨
      // 따라서 위에 처럼 함수가 선언되게 해야함. 
    })
    return (
      <div className="App">
        <input onChange={this.change} value={this.state.task}></input>
        <button onClick={this.click}>저장</button>
        <div>
          <ul>
            {tasksDis}
          </ul>

        </div>
      </div>
    );
  }
}

export default App;
```

.get()을 했을데 성공하면 .then이 실행이 되고, 실패하면 .catch()가 실행이 되게 만듭니다.
이게바로 포로미스  약속해줘~~



