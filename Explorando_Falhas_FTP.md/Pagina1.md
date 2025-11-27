# Explorando falhas no FTP

Vulnerabilidades no FTP:

- Anonymous authentication;
- Directory traversal attack;
- Cross-site scripting;
- Dridex.

# Ferramenta utilizada: 

### Metasploit

É uma ferramenta utilizaza por cibercriminosos e hackers
éticos para investigar vulnerabilidades em redes e servidores.

## Ferramentas do Metasploit

 ### msfconsole: modo console;

- msfweb: Interface gráfica via browser;
- msfplayload: gerar e customizar payloads;
- msfcli: Interface de automatização de invasão;
- msflogdump: exibirá as sessões de arquivos

### Payloads

Módulos para exploit, sendo de três tipos:
- Singles;
- Stagers;
- Stages.

## Meterpreter

Ou Meta-Interpreter, é um payload que funciona por
injecção dll.
O meterpreter reside inteiramente na memória do
anfitrião e não deixa vestígios no disco rígido (o que a
torna de difícil detecção nas técnicas forenses).

## Prática

Vamos explorar vulnerabilidades do protocolo FTP com o
Metasploit e Meterpreter.

# Primeira etapa

Abrir Metasploitable e criar arquivo "flag.txt" pois, iremos tentar acessar o ftp dessa maquina para ter acesso a esse arquivo. 
(para criar o arquivo utilizamos o "nano" )

![Python](/imgs/imgs/C1.png)

### Observação:

🎯 O que o exploit faz?

- O módulo do Metasploit automatiza esse processo:
- Envia um login malicioso contendo :)
- Ativa a backdoor
- Conecta à porta 6200
- Gera uma shell backdoor no alvo (geralmente root ou nobody)
- Entrega uma sessão ao atacante (no LAB)
- No fim, você ganha uma shell remota na máquina vulnerável.

⚠️ IMPORTANTE!

Esse exploit:

- só funciona na versão vulnerável específica: VSFTPD 2.3.4
- a vulnerabilidade é antiga e famosa, e praticamente não existe mais em ambientes reais
- é usado quase sempre em máquinas de laboratório, como: Metasploitable, VulnHub, TryHackMe/HackTheBox labs

Ou seja:

➡️ Não funciona em servidores modernos
➡️ Não funciona em qualquer FTP
➡️ Só em ambientes de teste

## 

# Segunda Etapa 

- A cesse o Linux e utilize o script " msfconsole" 
- Utilize o script "use exploit/unix/ftp/vsftpd_234_backdoor" = para atacar o VSFTPD 2.3.4 que é uma versão do servidor FTP comprometida por um atacante em 2011.
- Para saber o Ip da maquina Metasploitable utilize o "ip a", feito isso, utilize o script a seguir
- "set rhost 192.168.56.103" (utilize o ip da maquina que deseja ter acesso) = Esse script Define o alvo que será atacado
- Em seguida utilize "set payload payload/cmd/unix/interact"  = Define um payload que abre um shell simples UNIX
- Utilize "exploit"  para realizar a conexão e se der certo, terá esse retorno: 

![Python](/imgs/imgs/c2.png)

Note que agora ao utilizar o Ls e acessar a home > msfadmin podemos localizar o arquivo flag.txt que criamos na maquina metasploitable

![Python](/imgs/imgs/c3.png)


## O que aconteceu?

- Rodamos o exploit do VSFTPD 2.3.4, que é um FTP com uma backdoor escondida.

- O Metasploit se conectou ao FTP do alvo e enviou um usuário especial que ativa essa backdoor.

- A backdoor abriu uma porta secreta (6200) dentro da máquina alvo.

- O Metasploit conectou nessa porta secreta.

- Essa porta deu acesso direto ao sistema como root (administrador total).

- O Metasploit abriu para você um command shell (terminal simples) dentro da máquina alvo.