# Objetivo
Utilizar la API de wit para procesar el lenguaje natural del usuario final y poder abstraer de manera sencilla ,sin tener limitaciones de lenguaje y que el usuario no sienta que esta ejecutando una serie de comandos para obtener su producto

# Entrenamiento 
Se realiza por medio de la aplicación, consta de dos partes:
* Diccionario

![](https://lh3.googleusercontent.com/R3fB_Stc3DPlgx99MNyQGBUbnDjoLnBOXrNsdZazRex0jftIYhxBHfpAarcGu8NWlC_ktf4K_rwfvlQ=w1920-h913)

* Estructura o Flujo de la Conversación

![](https://lh5.googleusercontent.com/XL55hcqwwfbEDlh_3pjZFnjKGym-9EKboCRNCg_0-w9TS3yIgDd841N-ljPXIn1pczCNIKd2q7PU-as=w1920-h913)


# Uso de la API

Instanciar el cliente de wit.AI

```javascript 
const client = new Wit({accessToken:TOKEN, actions});
```

Ejecutar las acciones proporcionadas en el paso anterior (la API es la que decide cual utilizar)

```javascript 
sendToWit = function(sessionId, messageText) {
    client.runActions(sessionId, // Current session
            messageText, context // Current session state
    ).then(function (context) {
        if (context['result']) {
           //reset conversation
        }   
    }).catch(function (err) {
        console.error('WIT ERROR MSG: ', err.stack || err);
    });
}
```

Objeto con los métodos que puede ejecutar el bot.

```javascript 
const actions = {

  send(request, response) {
    const {sessionId, context, entities} = request;
    const {text, quickreplies} = response;
    answer = response.text;
    },  

  searchProduct({context, entities}) {
    return new Promise(function(resolve, reject) {
      //after product abstraction
      var product = firstEntityValue(entities, "product")
      //API CALL     
      context.result = product;
      return resolve(context);
    });
  }

};

``` 