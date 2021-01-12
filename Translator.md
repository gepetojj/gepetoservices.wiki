## Translator

### Endpoints

#### /

> https://gepetoservices.herokuapp.com/api/translator?text=Exemplo&from=pt&to=en

  * Método GET
  * Parâmetros da Query 
     * Text -> Texto a ser traduzido
     * From -> Língua original do texto a ser traduzido (ISO 639-1 ou "auto")
     * To -> Língua para o texto ser traduzido (ISO 639-1)
  * Resposta da API

     ```
        {
           error: Booleano,  
           message: {  
              text: String [Texto traduzido para a língua escolhida],  
              from: {  
                 language: {  
                    didYouMean: Booleano [Caso o tradutor reconheça algum erro de escrita],  
                    iso: String [Língua original do texto]  
                 },
                 text: {
                    autoCorrected: Booleano [Caso o tradutor tenha corrigido seu texto automaticamente],  
                    value: String [Correção automática do tradutor],  
                    didYouMean: Booleano [Caso o tradutor reconheça algum erro de escrita]  
                 }    
              }  
           }  
        }
     ```






