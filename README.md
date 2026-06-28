# Instruções de Execução 

Pré-requisitos: Docker e Docker Compose instalados. 

### Levantar o ambiente 

- git clone <repositorio> the-truth-ctf 
- cd the-truth-ctf 
- docker compose up --build -d 

O container levará cerca de 60 segundos para estar completamente operacional. 

### Verificar serviços ativos 

- docker ps 
- nmap -sV -sC <IP_DO_CONTAINER> 

O container expõe as portas 21 (FTP), 22 (SSH) e 80 (HTTP). Em ambiente local, o IP padrão é 127.0.0.1. Caso esteja em rede, use o IP da máquina host. 

### Encerrar o ambiente 

- docker compose down 
