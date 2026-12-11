# Desafio_Dio
## Desafio do programa Dio em parceria com Santander sobre força bruta com FTP, ataques em cadeia com SMB e Password Spraying

Este repositório tem o objetivo de explorar todos os conceitos abordados e aplicar os conhecimentos adquiridos nas aulas.

## Configuração:
Configuração do Ambiente: Após o download do Kali Linux e do Metasploitable 2 temos que realizar a configuração de rede (host only) Fazer o mesmo procedimento no Kali Linux e no Metasploitable 2.   

<img width="1072" height="512" alt="Configuração 01" src="https://github.com/user-attachments/assets/377f33b0-e762-4525-ba9e-6ef0407c3022" />


<img width="1098" height="516" alt="Configuração 02" src="https://github.com/user-attachments/assets/7d1f97ed-9bd8-4ff9-b548-293bb178f2f2" />


### Após, é a hora de iniciar o Metasploitable 2, e ao iniciar essa Máquina Virtual é necessário que criemos um snapshot, que vai recuperar os recursos do sistema como está no momento da instalação. Após a máquina virtual iniciar ela pede usuário e senha para acesso, que são: msfadmin.

<img width="631" height="650" alt="Snapshot 1" src="https://github.com/user-attachments/assets/55f7ee18-4d09-41a8-b55a-826aee7fed0a" />


Após usamos o comando “ip a” no terminal para identificar o ip local da máquina virtual do Metasploitable 2.

<img width="640" height="400" alt="IP a 01" src="https://github.com/user-attachments/assets/43481578-54ed-4d2d-9f01-47a2bb3b0fc1" />


Com o IP que pegamos no Metasploitable 2, abrimos a VM do Kali Linux e pingamos, com resposta sabemos que as maquinas estão se comunicando e enviamos comando com 3 pacotes: ping –c 3 192.168.56.101, obtendo a resposta sabemos que as maquinas estão se comunicando.

<img width="653" height="227" alt="ping no Kali 01" src="https://github.com/user-attachments/assets/84ad5e86-276e-42ca-9fb2-25475ce44935" />


Após precisamos enumerar quais serviços estão abertos para começar a planejar o ataque em FTP. Se a porta 21 estiver aberta, saberemos que o FTP está habilitado e rodando numa versão antiga e vulnerável. Então usamos o comando: 
nmap –sV –p 21,22,80,139 192.168.56.101

<img width="824" height="400" alt="nmap 01 " src="https://github.com/user-attachments/assets/66f7b14f-b8c7-49b5-820e-8010546da545" />


Após identificar que o FTP esta aberto, podemos realizar a tentativa de acesso por ele pelo terminal:
FTP 192.168.56.101

<img width="511" height="270" alt="tentativa de acesso ftp" src="https://github.com/user-attachments/assets/1b33c45d-3611-4f04-943c-253082407113" />


Agora que sabemos que o FPT está vulnerável, precisamos descobrir o login e senha, para isso iremos realizar um ataque de força bruta com a ferramenta medusa. Mas antes precisamos criar duas listas, a primeira com os possíveis nomes de usuários e a segunda com as possíveis senhas.
Para criar arquivos com possíveis nomes de usuários usamos o comando e salvamos no arquivo ‘users.txt’:
echo -e "user\nmsfadmin\nadmin\root" > users.txt

E para criar uma lista de senhas, digitamos o comando e salvamos no arquivo ‘pass.txt’:
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt

<img width="568" height="220" alt="ftp lista usu e senha" src="https://github.com/user-attachments/assets/66855a9a-d018-4328-8f9c-b0947dd7629f" />


Após criar as possíveis listas podemos começar o ataque com a ferramenta medusa no Kali Linux, com o seguinte comando:
medusa -h 192.168.50.101 -U users.txt -P pass.txt -M ftp -t 6
Explicando o comando:
- Citamos a ferramenta que iremos usar e o ip que será atacado
- Citamos também, a lista de possíveis usuários e possíveis senhas, que criamos anteriormente.
- Após, colocamos o serviço que iremos atacar, que é o FTP e ‘-t 6’ informando que iremos usar 6 treads simultâneas, que deixa o ataque mais rápido.

<img width="957" height="466" alt="medusa01" src="https://github.com/user-attachments/assets/079b514d-3ba3-476a-893d-8af7b8069ab5" />


Após o ataque bem sucedido, vamos testar o acesso, no terminal: 
ftp 192.168.56.101

<img width="515" height="269" alt="medusa sucesso01" src="https://github.com/user-attachments/assets/2793562c-2c72-40b6-bb0a-b2efa4532758" />


## DVWA:
Vamos entender como ataque de força bruta funciona com sistema web, especialmente em formulários de login que são portas mais comuns em toda aplicação. O objetivo e presenciar como um atacante automatiza tentativas de login em massa, simulando preenchimento de formulário com múltiplas combinações de usuários e senhas. É o tipo de ataque comum e tem que ser mitigado senão pode comprometer totalmente o sistema. Iremos simular o cenário pelo D Vulnerable Web: DVWA.
Vamos acessar o link: http://192.168.56.101/dvwa/login.php

Após vamos abrir a barra de desenvolvedor apertando o botão ‘F12’ no teclado e ir à parte de ‘Network’. Tentaremos realizar login com nome e senha ‘admin’ e perceberemos que nos retornara uma falha, clicando no primeiro post conseguimos ver em ‘request’ o que ele nos retorna e identificamos que se estiver errado, o login vai retornar ‘Login failed’, usaremos como indicador de falhas.

<img width="1275" height="681" alt="DVWA01" src="https://github.com/user-attachments/assets/a9dabdd2-57d3-401c-8bf7-4d4ebd7235f6" />

### Criando Word lists
Para automatizar o ataque iremos fornecer ao medusa dois arquivos de texto com os possíveis usuários e com as senhas mais comuns. Esses arquivos são chamados de word lists.
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt

<img width="748" height="248" alt="wordlist 01" src="https://github.com/user-attachments/assets/7e328cfc-8b77-4759-a13d-eb1bc21578c7" />

Agora podemos realizar o ataque de força bruta com o seguinte comando:
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM: 'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6

<img width="940" height="459" alt="sucess01" src="https://github.com/user-attachments/assets/89425b55-5f13-4e6b-bf32-7bb54bf136f9" />

Após a forca bruta verificamos os que aparecem ‘Sucess’ e tentamos fazer acesso.

<img width="1163" height="697" alt="Acesso01" src="https://github.com/user-attachments/assets/8487bd98-9fde-4a18-a986-bdd819807ecb" />


## Ataque em Cadeia: Enumeração SMB e Password Spraying
Enumeração de usuários:
enum4linux -a 192.168.56.101 | tee enum_output.txt

<img width="953" height="514" alt="enum01" src="https://github.com/user-attachments/assets/056f1ea2-853d-46e9-ac15-207250cfb3ac" />


Após, usar para explorar as informações:
less enum_output.txt


<img width="958" height="515" alt="less01" src="https://github.com/user-attachments/assets/09728c72-3d7b-44bb-aa8e-3b5d839cd30d" />


Criação de Word list de usuários:
echo -e "user\nmsfadmin\nservice" > smb_users.txt

Criação de Word list de senhas:
Password Spraying diferente do brute force, que vai tentar varias senhas em um usuário, o Spraying testará poucas senhas em muitos usuários, o que é mais difícil de detectar.
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas spray.txt

<img width="959" height="516" alt="usu e senha final" src="https://github.com/user-attachments/assets/a3a2bb3d-6072-432b-a9a6-541a380d0da6" />


Realizando ataque com medusa com esse código:
medusa -h 192.168.56.101 -U smb_users.txt -P senhas spray.txt -M smbnt -t 2 -T 50

Após ele retonar as informações, todas as tentativas vão estar com a palavra 'ACOUNT CHECK' que significa que ele testou, quando aparecer a palavra 'ACOUNT FOUND' é porque ele achou o acesso e a partir daí é fazer os testes.
