# Introdução ao Laboratório

## 1. Visão geral

O laboratório teve como objetivo estudar, na prática, vulnerabilidades relacionadas à autenticação e compreender como ferramentas de segurança podem ser utilizadas para identificar falhas em serviços e aplicações.

Para isso, foram utilizadas duas máquinas virtuais no VirtualBox: Kali Linux, como sistema de análise e execução dos testes, e Metasploitable 2, como ambiente intencionalmente vulnerável.

## 2. Configuração do ambiente

As duas máquinas foram configuradas no modo de rede **Host-Only**, permitindo a comunicação entre elas em uma rede virtual isolada.

Endereços IP utilizados:

- **Kali Linux:** `192.168.56.101`
- **Metasploitable 2:** `192.168.56.102`

O endereço IP da máquina Metasploitable 2 foi identificado por meio do terminal, utilizando o comando `ip a`.

## 3. Ferramentas utilizadas

- **Kali Linux:** distribuição Linux voltada para testes de segurança e análise de vulnerabilidades.
- **Metasploitable 2:** máquina virtual desenvolvida para práticas de segurança ofensiva.
- **Medusa:** ferramenta utilizada para automatizar tentativas de autenticação com listas de usuários e senhas.
- **DVWA:** aplicação Web intencionalmente vulnerável, utilizada para estudar falhas de segurança.

## 4. Atividades desenvolvidas

Durante o laboratório, foram realizadas três atividades principais:

1. **FTP Brute Force:** estudo de tentativas automatizadas de autenticação em um serviço FTP.
2. **DVWA:** automação de tentativas de autenticação em um formulário Web.
3. **SMB Password Spraying:** enumeração de usuários e testes controlados de senhas em um serviço SMB.

Cada atividade possui uma documentação própria, contendo conceitos, procedimentos, evidências e recomendações de segurança.

## 5. Isolamento e finalidade

Todos os procedimentos foram realizados em máquinas virtuais destinadas à prática, dentro de uma rede virtual isolada.

Evidências disponíveis em :

![](../images/ambiente/96.png),![](../images/ambiente/116.png),![](../images/ambiente/KaliLinux_ambiente.png).

O laboratório possui finalidade exclusivamente educacional, com foco na compreensão de vulnerabilidades e no aprendizado de medidas de proteção.
