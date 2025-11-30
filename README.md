# kali-medusa-bruteforce-projeto
Projeto prático de brute force com Medusa, Kali Linux bootável e ambiente de teste para DIO.

🧪 Simulação de Ataques de Força Bruta com Medusa em Ambiente Controlado (Kali Linux + Metasploitable 2)

Este repositório documenta a implementação prática de um laboratório de segurança ofensiva utilizando Kali Linux, Medusa e a máquina vulnerável Metasploitable 2, conforme solicitado no desafio da DIO.
Todo o ambiente é totalmente isolado, controlado e criado apenas para fins educativos.

🔧 1. Configuração do Ambiente

O laboratório foi montado utilizando duas máquinas virtuais no VirtualBox, com rede Host-Only.

Máquina 1 – Kali Linux (atacante)

Sistema: Kali Linux

Função: execução dos testes de força bruta

Rede: Host-Only

Máquina 2 – Metasploitable 2 (alvo)

Sistema vulnerável para fins educacionais

Serviços habilitados: FTP, SSH, Telnet, HTTP (DVWA), Samba/SMB

Rede: Host-Only

Essa topologia impede qualquer tráfego externo, garantindo testes seguros.

🔍 2. Descobrindo o IP da Máquina Alvo

No Kali Linux, foi realizada a verificação de rede:

ip a


No Metasploitable 2:

ifconfig


Exemplo de IP encontrado:
192.168.56.101

🔎 3. Mapeamento de Serviços com Nmap

Antes dos testes, foi feita uma varredura completa para identificar serviços abertos:

nmap -sV -sC 192.168.56.101


Serviços normalmente encontrados:

21/tcp — FTP

22/tcp — SSH

23/tcp — Telnet

80/tcp — HTTP (DVWA)

445/tcp — SMB/Samba

🗂️ 4. Wordlists Utilizadas

Foram utilizadas wordlists simples, criadas especialmente para este projeto educacional:

users.txt
admin
user
msfadmin

pass.txt
123456
password
msfadmin

🧨 5. Ataque de Força Bruta em FTP com Medusa

Com o serviço FTP habilitado, foi realizada uma tentativa de força bruta:

medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp


Resultado esperado (ambiente vulnerável):

Credencial válida: msfadmin:msfadmin

Esse teste demonstra como senhas previsíveis facilitam a comprometer serviços.

🌐 6. Ataque em Aplicação Web (DVWA – Low Security)

Acessando a DVWA:

http://192.168.56.101/dvwa

O nível foi configurado para Low para fins de estudo.

Foram testadas tentativas automatizadas no formulário de login:

medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http -m FORM:"/dvwa/login.php:user=^USER^&pass=^PASS^:Login failed"


Esse teste mostra como aplicações sem controles de segurança ficam expostas.

📦 7. Enumeração SMB + Password Spraying
7.1 — Enumeração de usuários SMB
enum4linux -U 192.168.56.101


Os usuários identificados podem ser adicionados à wordlist.

7.2 — Password Spraying com Medusa
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M smbnt


Essa técnica demonstra como uma única senha fraca pode comprometer vários usuários.

🔐 8. Validação Manual das Credenciais

Após encontrar uma credencial válida, o acesso foi testado manualmente:

FTP
ftp 192.168.56.101

SMB
smbclient -L 192.168.56.101 -U msfadmin


Esses testes confirmam a autenticidade das credenciais descobertas.

🛡️ 9. Medidas de Mitigação

Com base nos resultados, foram registradas boas práticas de defesa:

Senhas fortes e únicas

Política de bloqueio após tentativas falhas

MFA/2FA sempre que possível

Monitoramento contínuo dos logs

Desinstalar serviços desnecessários

Segmentar e isolar redes internas

Aplicar atualizações regularmente

Essas práticas reduzem significativamente ataques de força bruta em sistemas reais.

🎯 10. Conclusão

Este projeto demonstrou, na prática:

✔ Como montar um laboratório seguro
✔ Como mapear serviços vulneráveis
✔ Como usar o Medusa em diferentes cenários
✔ Como criar wordlists simples
✔ Como testar credenciais encontradas
✔ Como documentar recomendações de segurança

O objetivo principal foi compreender técnicas ofensivas para fortalecer a segurança real, sempre dentro de um ambiente ético e autorizado.
