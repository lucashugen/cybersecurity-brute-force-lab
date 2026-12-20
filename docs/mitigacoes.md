# Medidas de Mitigação e Segurança

## 1. Introdução

Os exercícios realizados demonstraram como falhas nos mecanismos de autenticação podem permitir tentativas automatizadas de acesso a serviços e aplicações.

A adoção de medidas preventivas é fundamental para reduzir os riscos relacionados a ataques de força bruta e Password Spraying.

## 2. Proteção de serviços FTP

- Priorizar protocolos seguros, como SFTP e FTPS.
- Implementar bloqueio temporário de endereços IP após várias tentativas malsucedidas.
- Utilizar senhas fortes.
- Restringir o acesso a redes autorizadas.
- Monitorar registros de autenticação.

## 3. Proteção de aplicações Web

- Implementar rate limiting.
- Aplicar bloqueio progressivo de contas.
- Utilizar CAPTCHA quando necessário.
- Adotar autenticação multifator.
- Implementar mecanismos de proteção contra requisições indevidas.

## 4. Proteção de serviços SMB

- Desabilitar sessões nulas e acessos anônimos desnecessários.
- Aplicar políticas contra senhas comuns e vazadas.
- Monitorar eventos de falha de autenticação, como o Event ID 4625 em ambientes Windows.
- Restringir o tráfego SMB na rede.
- Revisar permissões e contas de usuários.

## 5. Considerações finais

A realização do laboratório permitiu compreender, na prática, como ferramentas de segurança podem ser utilizadas para identificar fragilidades em mecanismos de autenticação.

Mais importante do que conhecer as técnicas de ataque é compreender como prevenir, detectar e corrigir essas vulnerabilidades.

A segurança deve ser tratada de forma preventiva, com políticas adequadas de senhas, monitoramento contínuo e controle de acesso.
