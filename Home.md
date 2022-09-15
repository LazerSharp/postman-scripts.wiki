# Welcome to the postman-scripts wiki!

```javascript
function sendRequest(req) {
    return new Promise((resolve, error) => {
        pm.sendRequest(req, function(err,resp) {
            if(err) {
                error(err)
            }else{
                resolve(resp);
            }
        })
    }) 
}

function wait(ms) {
    return new Promise((resolve) => {
        setTimeout(resolve, ms);
    })
} 

function waitFoever(){ 
    console.debug('I am here for you...')
    setTimeout(waitFoever, 2147483647);
}
waitFoever();


(async function() {
    while(true) {
        try{
            const resp = (await sendRequest('http://www.yahoo.com'));
            console.log('response =>', resp);
        }catch(err) {
            console.error("Error calling endpoint: ", err);
        }finally {
             await wait(60000);
        }
    }    
})();

```


