visual studio code에서
html만 친 상태에서 html:5를 선택하면 html 기본형이 나오게 됩니다.
ctrl + space를 쳐서 선택해도 됨

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
</head>
<script>
    function test(){
        console.log("야~~");
    }
</script>
<body>
    <div>
        <h1 class="chance"> 연수입니다.-1</h1>     
    </div>
    <div>
        <p>React 연수입니다.-2</p>     
    </div>
    <button onclick="te()">확인</button>

    <script>    
        var chance = document.querySelector('.chance');
        console.log(chance);
        function te(){
            chance.textContent = "내 마음대로 바꾸겠다!"
        }
        
    </script>   
</body>

</html>
```



