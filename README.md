# Cybersecurity Brute Force Lab

## Sobre o projeto

Este repositório documenta a realização de um laboratório prático de cibersegurança, com foco no estudo de ataques de força bruta e na utilização da ferramenta Medusa em um ambiente controlado.

O laboratório foi desenvolvido utilizando Kali Linux e Metasploitable 2, em máquinas virtuais configuradas no VirtualBox.

## Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Praticar a utilização da ferramenta Medusa.
- Analisar vulnerabilidades em serviços FTP, SMB e aplicações Web.
- Identificar riscos relacionados à autenticação.
- Conhecer medidas de prevenção e mitigação.

## Ambiente utilizado

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema utilizado para os testes |
| Metasploitable 2 | Máquina virtual vulnerável para laboratório |
| VirtualBox | Virtualização do ambiente |
| Medusa | Automação de tentativas de autenticação |
| DVWA | Aplicação Web vulnerável para testes |

## Atividades realizadas

1. **FTP:** testes controlados de força bruta e verificação de autenticação.
2. **DVWA:** automação de tentativas de autenticação em formulário Web.
3. **SMB:** enumeração de usuários e prática de Password Spraying.

## Estrutura do repositório

```text
cybersecurity-brute-force-lab/
├── README.md
├── docs/
│   ├── introducao.md
│   ├── ftp.md
│   ├── dvwa.md
│   ├── smb.md
│   └── mitigacoes.md
└── images/
    ├── ambiente/
    ├── ftp/
    ├── web/
    └── smb/
```

## Aviso

Todos os testes foram realizados em ambiente virtual controlado, com máquinas destinadas à prática de segurança da informação. Este material tem finalidade exclusivamente educacional.

## Documentação

Os procedimentos, comandos utilizados, resultados observados e medidas de mitigação estão organizados na pasta `docs/`. As capturas de tela das atividades estão disponíveis na pasta `images/`.
