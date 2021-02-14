## Documentação do GepetoServices

O GepetoServices pode ser utilizado por qualquer pessoa, respeitando o limite imposto pela API.  
Acesse pelo link: https://gepetoservices.herokuapp.com/

### API's

* [Translator](https://github.com/gepetojj/gepetoservices/wiki/Translator)
* [Storage](https://github.com/gepetojj/gepetoservices/wiki/Storage)
* [Status](https://github.com/gepetojj/gepetoservices/wiki/Status)
* [Users](https://github.com/gepetojj/gepetoservices/wiki/Users)

### Limitação da API

Em cada request, existirão 4 headers sobre a limitação:

```
Retry-After - Milisegundos a se esperar até o próximo request ser válido
X-RateLimit-Limit - Limite total de requests
X-RateLimit-Remaining - O tanto de requests restantes até a limitação
X-RateLimit-Reset - Quando o limite da API vai resetar
```
