# Projeto-Medusa-Dio
Simulação de ataque de força bruta com medusa e KaliLinux em ambiente local de laboratório
PROJETO DIO

SIMULANDO UM ATAQUE DE BRUTE FORCE DE SENHAS COM MEDUSA E KALI LINUX

Projeto prático de Cibersegurança — DIO

Área: Segurança da Informação
Ferramenta principal: Medusa
Sistema operacional: Kali Linux
Objetivo: Simulação de auditoria de credenciais em ambiente controlado.

---

1. INTRODUÇÃO

Este projeto tem como objetivo demonstrar, na prática, o funcionamento de uma auditoria de senhas utilizando Kali Linux e a ferramenta Medusa.

A atividade consiste em simular tentativas automatizadas de autenticação em um ambiente controlado, utilizando uma lista de senhas (wordlist), para compreender como ataques de força bruta podem identificar credenciais vulneráveis.

O projeto também busca desenvolver conhecimentos sobre segurança de autenticação, identificação de vulnerabilidades e aplicação de medidas preventivas.

2. OBJETIVOS DE APRENDIZAGEM

- Compreender ataques de força bruta em diferentes serviços (FTP, Web e SMB).
- Utilizar Kali Linux e Medusa para auditoria de segurança.
- Documentar procedimentos técnicos de forma clara e estruturada.
- Reconhecer vulnerabilidades comuns.
- Propor medidas de mitigação.
- Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.

3. AMBIENTE E FERRAMENTAS UTILIZADAS

Ferramenta| Finalidade
Kali Linux| Sistema operacional utilizado nos testes
Medusa v2.3| Ferramenta de auditoria de credenciais
SSH| Serviço utilizado no teste documentado
127.0.0.1| Endereço local do laboratório
Wordlist| Lista de senhas utilizada nos testes
Terminal Linux| Execução dos comandos

A proposta original da DIO apresenta a configuração de duas máquinas virtuais: Kali Linux e Metasploitable 2, utilizando rede interna (Host-Only).

Nos procedimentos documentados, foi realizado um teste SSH local utilizando o endereço 127.0.0.1.

4. PREPARAÇÃO DO AMBIENTE

Inicialmente, foi aberto o Kali Linux e iniciado o terminal para verificar a disponibilidade da ferramenta Medusa.

Comando utilizado:

medusa -V

Resultado:

Medusa v2.3.

A verificação confirmou que a ferramenta estava instalada e disponível para utilização.

5. CONFIGURAÇÃO DA CONTA DE LABORATÓRIO

Foi utilizada a conta de laboratório:

Usuário: medusa-lab

Foi realizada uma conexão SSH local para verificar o funcionamento do acesso.

Comando utilizado:

ssh medusa-lab@127.0.0.1

Após a autenticação, foi possível acessar o ambiente e verificar o usuário conectado.

Comando de verificação:

whoami

Resultado observado:

medusa-lab

A conexão foi encerrada utilizando:

exit

6. PREPARAÇÃO DA WORDLIST

Foi criada uma lista personalizada de senhas para utilização no laboratório.

Nome do arquivo:

lista-senhas.txt

Localização:

/home/kali/lista-senhas.txt

Comando utilizado para criação:

printf 'teste123\nmedusalab\n' > ~/lista-senhas.txt

Para verificar a quantidade de linhas:

wc -l ~/lista-senhas.txt

Resultado:

2 /home/kali/lista-senhas.txt

Para visualizar o conteúdo:

cat ~/lista-senhas.txt

Conteúdo da lista:

teste123
medusalab

A lista continha duas senhas de teste.

7. EXECUÇÃO DO TESTE COM MEDUSA

Foi utilizado o módulo SSH da ferramenta Medusa para realizar a auditoria das credenciais no endereço local do laboratório.

Comando registrado:

medusa -h 127.0.0.1 -u medusa-lab -P ~/lista-senhas.txt -M ssh -t 1 -f

Descrição dos parâmetros:

- -h: define o endereço do host de destino.
- -u: define o nome do usuário.
- -P: informa o caminho do arquivo de senhas.
- -M ssh: seleciona o módulo SSH.
- -t 1: define uma tarefa concorrente.
- -f: interrompe a verificação após encontrar uma credencial válida.

8. RESULTADO OBTIDO

Durante a execução, o Medusa verificou as credenciais presentes na wordlist.

Nos registros apresentados pelo terminal, foi possível observar:

- Verificação das credenciais pelo serviço SSH.
- Primeira senha testada sem sucesso.
- Segunda senha identificada como válida.
- Mensagem ACCOUNT FOUND.
- Mensagem SUCCESS.

O resultado demonstrou que a ferramenta conseguiu identificar uma credencial
