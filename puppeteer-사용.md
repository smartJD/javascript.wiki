```console
npm install puppeteer
```

```javascript
const pu = require('puppeteer')  //라이브러리 가져오기

const run = async () => {
    const browser = await pu.launch({headless:false});
    const page = await browser.newPage();
    page.addListener('dialog', async (d)=> {
        await d.dismiss()
    })
    await page.goto('https://www.danjae.go.kr/main/login.go');
    await page.waitFor(2000);
    await page.type('#p_username', 'talksis')
    await browser.close();
}

run()
```
ctrl + shift + i 개발자 창 열림
Api_1484_  .Debug = true
Api~~~.SetValue("~~~", "completed")
Api~~.commit

setInterval(function(){








