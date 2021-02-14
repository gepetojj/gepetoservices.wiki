## Users

### Endpoints

#### /register

> https://gepetoservices.herokuapp.com/api/users/register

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

#### /login

> https://gepetoservices.herokuapp.com/api/users/login

* Método POST
* Parâmetros do Body
   * Username -> Nome do usuário
   * Password -> Senha do usuário
* Resposta da API

```
{  
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor],  
   token: String [Token JWT, caso "error" seja "false"]  
}  
```

#### /verify

> https://gepetoservices.herokuapp.com/api/users/verify

* Método GET
* Headers
   * Authorization -> Token JWT com o prefix "Bearer"  
   * X-From-App -> Nome do app de qual o request veio (pode ser "noapp")  
* Resposta da API

```
{  
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor],  
   user: Objeto [Dados não sensíveis do usuário]  
}  
```

#### /confirm

> https://gepetoservices.herokuapp.com/api/users/confirm?t=exemplo

* Método GET
* Parâmetros da Query
   * T -> Token JWT de autorização
* Resposta da API

```
{  
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor]  
}  
```

#### /change/avatar

> https://gepetoservices.herokuapp.com/api/users/change/avatar

* Método PUT
* Parâmetros do Body
   * File -> Avatar do usuário (Imagem .png ou .jpg que irá ser redimensionada para 128x128 pixels)
* Headers
   * Authorization -> Token JWT com o prefix "Bearer"  
* Resposta da API

```
{  
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor],  
   link: String [Link de acesso para o avatar]  
}  
```