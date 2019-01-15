[불마 링크](https://bulma.io/documentation/)

위의 경로에서 
```html
<link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/bulma/0.7.2/css/bulma.min.css"
    />
    <script
      defer
      src="https://use.fontawesome.com/releases/v5.3.1/js/all.js"
    ></script>
```
복사해서 html에 넣음

```javascript
      <div className="container has-text-centered">
        <h1 className="title is-1">{this.state.n}</h1>
        <button className="button is-primary is-fullwidth" onClick={this.add}>  //classname에 지정된 내용을 넣어 사용
          증가
        </button>
        <button class="button is-primary is-fullwidth" onClick={this.remove}>
          감소
        </button>
      </div>
    );
