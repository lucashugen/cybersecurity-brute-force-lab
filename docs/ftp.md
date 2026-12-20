# Ataque de Força Bruta em FTP

## 1. Conceito

O FTP (File Transfer Protocol) é um protocolo utilizado para transferência de arquivos entre computadores.

O ataque de força bruta consiste em realizar tentativas automatizadas de autenticação, utilizando diferentes combinações de usuários e senhas até encontrar credenciais válidas.

O FTP tradicional utiliza a porta 21 e não oferece criptografia nativa para proteger as credenciais transmitidas.

## 2. Procedimento realizado

Neste laboratório, foi utilizado o Kali Linux para executar testes contra o serviço FTP disponibilizado pela máquina Metasploitable 2.

A ferramenta Medusa foi utilizada para automatizar as tentativas de autenticação, utilizando listas de usuários e senhas.

Após a identificação das credenciais válidas, foi realizada uma conexão manual ao serviço para verificar o resultado.

## 3. Resultado observado

O teste identificou credenciais válidas no ambiente de laboratório.

A conexão manual apresentou a mensagem:

`230 Login successful`

Esse código indica que a autenticação foi realizada com sucesso.

## 4. Análise

O experimento demonstrou como a ausência de mecanismos adequados de proteção contra tentativas repetidas pode facilitar a descoberta de credenciais.

Também evidenciou a importância de proteger serviços de transferência de arquivos e controlar as tentativas de autenticação.

## 5. Evidências

As capturas de tela relacionadas ao teste estão disponíveis em ![](../images/ftp/97.png),![](../images/ftp/98.png),![](../images/ftp/99.png),![](../images/ftp/100.png),![](../images/ftp/101.png).

## 6. Medidas de proteção

- Substituir FTP tradicional por SFTP ou FTPS.
- Implementar bloqueios temporários após tentativas malsucedidas.
- Utilizar senhas fortes e exclusivas.
- Restringir o acesso ao serviço a redes autorizadas.
- Monitorar tentativas de autenticação.
