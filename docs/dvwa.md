# Automação de Tentativas de Autenticação Web — DVWA

## 1. Conceito

O DVWA (Damn Vulnerable Web Application) é uma aplicação Web intencionalmente vulnerável, desenvolvida para estudos e práticas de segurança da informação.

Neste exercício, o foco foi compreender como ferramentas automatizadas podem realizar múltiplas tentativas de autenticação em formulários Web.

## 2. Funcionamento

O processo consiste no envio repetido de requisições HTTP, geralmente utilizando os métodos GET ou POST, com diferentes combinações de usuários e senhas.

A identificação de uma possível autenticação bem-sucedida pode considerar alterações na resposta do servidor, como:

- Desaparecimento de mensagens de erro.
- Redirecionamento HTTP 302.
- Mudança no tamanho da página retornada.

## 3. Procedimento realizado

Foi utilizado o Kali Linux e a ferramenta Medusa para configurar tentativas automatizadas contra o formulário de autenticação do DVWA.

Durante a configuração, foram definidos o endereço da aplicação, os campos do formulário e o critério utilizado para identificar respostas de falha.

## 4. Resultado e observações

As evidências registram a configuração da ferramenta e sua utilização no formulário de autenticação.

A configuração demonstra a preparação da automação, mas não deve ser interpretada isoladamente como comprovação de uma autenticação bem-sucedida.

## 5. Evidências

As capturas de tela relacionadas ao exercício estão disponíveis em ![](../images/web/104.png),![](../images/web/114.png),![](../images/web/115.png).

## 6. Medidas de proteção

- Implementar limitação de requisições (rate limiting).
- Aplicar bloqueio progressivo após falhas de autenticação.
- Utilizar CAPTCHA quando apropriado.
- Implementar autenticação multifator (MFA).
- Utilizar mecanismos de proteção contra requisições indevidas.
