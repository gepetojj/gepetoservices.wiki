## Translator

### Endpoints

#### /

> https://gepetoservices.herokuapp.com/api/status

  * Método GET
  * Resposta da API

 ```
        {
           error: Booleano,  
           message: String [Mensagem enviada pelo servidor],  
           storage: {  [Pode não existir caso "error" for "true"]  
              access: {  
                 statusCode: Número [Status HTTP que a API devolveu],  
                 timeToRespond: Número [Tempo em 'ms' que a API levou para responder],  
                 classifiedAs: String [Classificação do status da API, pode ser: "OK", "ALERT", "ERROR", "UNKNOWN"]
              }, 
              delete: {  
                 statusCode: Número [Status HTTP que a API devolveu],  
                 timeToRespond: Número [Tempo em 'ms' que a API levou para responder],  
                 classifiedAs: String [Classificação do status da API, pode ser: "OK", "ALERT", "ERROR", "UNKNOWN"]
              },  
              upload: {  
                 statusCode: Número [Status HTTP que a API devolveu],  
                 timeToRespond: Número [Tempo em 'ms' que a API levou para responder],  
                 classifiedAs: String [Classificação do status da API, pode ser: "OK", "ALERT", "ERROR", "UNKNOWN"]
              },  
           },  
           translator: {  [Pode não existir caso "error" for "true"]  
              statusCode: Número [Status HTTP que a API devolveu],  
              timeToRespond: Número [Tempo em 'ms' que a API levou para responder],  
              classifiedAs: String [Classificação do status da API, pode ser: "OK", "ALERT", "ERROR", "UNKNOWN"]
           },  
        }
```