# Password Spraying em SMB e Enumeração de Usuários

## 1. Conceito

O SMB (Server Message Block) é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

O Password Spraying é uma técnica que consiste em testar uma ou poucas senhas comuns contra diferentes usuários, em vez de testar muitas senhas para uma única conta.

A enumeração de usuários consiste em identificar contas existentes no sistema antes da realização dos testes.

## 2. Funcionamento

A atividade foi dividida em duas etapas:

**Enumeração de usuários**

Busca pela identificação de contas válidas no serviço, utilizando informações disponibilizadas pelo ambiente.

**Password Spraying**

Realização de tentativas controladas utilizando senhas selecionadas contra diferentes usuários.

Essa abordagem pode dificultar a identificação de ataques quando existem mecanismos de bloqueio baseados exclusivamente em várias tentativas contra uma única conta.

## 3. Procedimento realizado

Foram utilizadas ferramentas disponíveis no Kali Linux para realizar a enumeração de usuários e os testes de autenticação contra o serviço SMB da máquina Metasploitable 2.

Entre as ferramentas utilizadas estavam:

- enum4linux;
- Medusa;
- smbclient.

## 4. Resultado observado

Durante a atividade, foram identificadas informações de usuários e realizadas tentativas automatizadas de autenticação.

O laboratório registrou uma autenticação bem-sucedida utilizando a conta `msfadmin`, pertencente ao ambiente Metasploitable 2.

## 5. Evidências

As capturas de tela relacionadas à enumeração e aos testes estão disponíveis em ![](../images/sbm/105.png),![](../images/sbm/107.png),![](../images/sbm/108.png),![](../images/sbm/109.png),![](../images/sbm/111.png),![](../images/sbm/112.png),![](../images/sbm/113.png).

## 6. Medidas de proteção

- Desabilitar sessões nulas e acessos anônimos desnecessários.
- Impedir o uso de senhas comuns ou comprometidas.
- Monitorar falhas de autenticação.
- Restringir o tráfego SMB às redes autorizadas.
- Aplicar políticas adequadas de autenticação e controle de acesso.
