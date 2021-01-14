## Storage

### Endpoints

#### /access

> https://gepetoservices.herokuapp.com/api/storage/access?filename=exemplo.png

* Método GET
* Parâmetros da Query
   * Filename -> Nome do arquivo (obtido fazendo um upload)
* Resposta da API

```
{
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor],  
   file: String [Link do arquivo caso "error" seja "false"]
}
```

#### /delete

> https://gepetoservices.herokuapp.com/api/storage/delete?filename=exemplo.png

* Método DELETE
* Parâmetros da Query
   * Filename -> Nome do arquivo (obtido fazendo um upload)
* Resposta da API

```
{
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor]
}
```

#### /upload

> https://gepetoservices.herokuapp.com/api/storage/upload

* Método POST
* Parâmetros do Body
   * File -> Arquivo a ser feito upload (Somente vídeo, imagem, áudio ou texto com até 5MB)
* Resposta da API

```
{
   error: Booleano,  
   message: String [Mensagem enviada pelo servidor],  
   filename: String [Nome do arquivo caso "error" seja "false"]
}
```



