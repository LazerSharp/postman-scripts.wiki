# Welcome to the postman-scripts wiki!

```javascript
const sendRequest = (req) =>  {
    return new Promise((resolve, error) => {
        pm.sendRequest(req, (err,resp) => {
            if(err) {
                error(err)
            }else{
                resolve(resp);
            }
        })
    }) 
}

const wait = (ms) => {
    return new Promise((resolve) => {
        setTimeout(resolve, ms);
    })
} 

const waitFoever =  () => { 
    console.debug('I am here for you...',)
    setTimeout(waitFoever, 2147483647);
}


const loop = (fn, interval) => {
    waitFoever();
    (async () => {
        while(true) {
            try{
               await fn();
            }catch(err) {
                console.error("Error calling endpoint: ", err);
            }finally {
                await wait(interval);
            }
        }    
    })();
}

loop(async () => {
     const resp = (await sendRequest('https://postman-echo.com/get'));
     console.log('response =>', resp);
}, 60000);

```


