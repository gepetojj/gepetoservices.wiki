## Users

### Endpoints

#### /create

> https://gepetoservices.herokuapp.com/api/users/create

* Método POST
* Parâmetros do Body
   * Username -> Nome do usuário (até 13 caracteres)
   * Email -> Email do usuário
   * Password -> Senha do usuário (pelo menos 10 caracteres)
   * PasswordConfirm -> Senha do usuário novamente
* Resposta da API

```
{  
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor],  
   errors: Array<String> [Caso "error" seja "true"]  
}  
```

#### /verify

> https://gepetoservices.herokuapp.com/api/users/verify?token=exemplo

* Método GET
* Parâmetros da Query
   * Token -> Token JWT obtido pelo Frontend
* Resposta da API

```
{  
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor]  
}  
```