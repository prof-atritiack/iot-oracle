# Laboratório IoT na Oracle Cloud Infrastructure (OCI)

Este guia documenta todo o processo para criar uma VM Ubuntu na OCI, configurar rede, segurança, acesso por SSH e instalar serviços de IoT (Node-RED e Mosquitto) via Docker Compose.

---

## 1. Preparar Ambiente na OCI

### 1.1 Criar Compartimento
- Nome: `cmp-lab-iot`
- Descrição: Recursos do laboratório IoT

### 1.2 Criar Virtual Cloud Network (VCN)
- Nome: `vcn-lab-iot`
- IPv4 CIDR Block: `10.0.0.0/16`
- Tipo: **VCN with Internet Connectivity**

### 1.3 Criar Subnet Pública
- Nome: `sn-public-1`
- IPv4 CIDR Block: `10.0.1.0/24`
- Tipo: **Public Subnet**

### 1.4 Configurar Security List
Adicionar regras de **Ingress** para liberar portas:

| Protocol | Source     | Source Port | Destination Port | Descrição     |
|----------|------------|-------------|------------------|---------------|
| TCP      | 0.0.0.0/0  | All         | 22               | SSH           |
| TCP      | 0.0.0.0/0  | All         | 80               | HTTP          |
| TCP      | 0.0.0.0/0  | All         | 443              | HTTPS         |
| TCP      | 0.0.0.0/0  | All         | 1880             | Node-RED      |
| TCP      | 0.0.0.0/0  | All         | 1883             | MQTT          |
| TCP      | 0.0.0.0/0  | All         | 8000             | API (FastAPI) |

### 1.5 Conectar Subnet à Internet
- Vá em **Subnet → sn-public-1 → Quick actions**
- Clique em **Connect public subnet to internet**
- Será criado:
  - **Internet Gateway**
  - Rota `0.0.0.0/0 → IGW`
  - Network Security Group padrão

---

## 2. Criar Par de Chaves SSH

### Windows (PowerShell)
```powershell
mkdir $env:USERPROFILE\.ssh
ssh-keygen -t rsa -b 2048 -C "oci" -f $env:USERPROFILE\.ssh\oci_vm
type $env:USERPROFILE\.ssh\oci_vm.pub
```

### Linux/macOS
```bash
mkdir -p ~/.ssh
ssh-keygen -t rsa -b 2048 -C "oci" -f ~/.ssh/oci_vm
cat ~/.ssh/oci_vm.pub
```

- **oci_vm.pub** → chave pública (colar na OCI)
- **oci_vm** → chave privada (fica no PC local)

---

## 3. Criar Instância (VM)

- Nome: `vm-iot-ubuntu`
- Compartment: `cmp-lab-iot`
- Image: **Canonical Ubuntu 22.04**
- Shape: `VM.Standard.E2.Flex` (1 OCPU, 2 GB RAM)
- VCN: `vcn-lab-iot`
- Subnet: `sn-public-1`
- Assign Public IPv4: **ativado**
- SSH Key: colar conteúdo de `oci_vm.pub`
- Boot volume: 50 GB (padrão)

Após criada, anotar o **Public IP**.

---

## 4. Conectar à VM

### Ubuntu
```powershell
ssh -i $env:USERPROFILE\.ssh\oci_vm ubuntu@SEU_IP_PUBLICO
```

### Oracle Linux
```powershell
ssh -i $env:USERPROFILE\.ssh\oci_vm opc@SEU_IP_PUBLICO
```

---

## 5. Preparar Sistema

### Atualizar pacotes
```bash
sudo apt update && sudo apt -y upgrade
```

### Instalar utilitários básicos
```bash
sudo apt install -y curl wget git unzip
```

### Instalar Docker e Docker Compose
```bash
sudo apt install -y docker.io docker-compose
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ubuntu
```

> ⚠️ Após `usermod`, sair do SSH e conectar novamente.

---

## 6. Configurar Node-RED e Mosquitto

### Criar diretório de trabalho
```bash
mkdir ~/iot-lab
cd ~/iot-lab
```

### Criar arquivo `docker-compose.yml`
```yaml
version: "3.8"

services:
  nodered:
    image: nodered/node-red
    container_name: nodered
    restart: always
    ports:
      - "1880:1880"
    volumes:
      - ./data/nodered:/data

  mosquitto:
    image: eclipse-mosquitto
    container_name: mosquitto
    restart: always
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./data/mosquitto:/mosquitto
```

### Subir containers
```bash
docker-compose up -d
docker ps
```

---

## 7. Acessar Serviços

- Node-RED: `http://SEU_IP_PUBLICO:1880`
- Mosquitto (MQTT broker): porta `1883`

---

## 8. Testar MQTT

Instalar cliente MQTT:
```bash
sudo apt install -y mosquitto-clients
```

Assinar tópico:
```bash
mosquitto_sub -h localhost -t "teste/topico"
```

Publicar mensagem:
```bash
mosquitto_pub -h localhost -t "teste/topico" -m "Olá MQTT"
```

---

## 9. Próximos Passos

- Conectar um **ESP32** ao broker MQTT (usando IP público e porta 1883).  
- Integrar Node-RED a bancos de dados ou APIs na OCI.  
- Hospedar APIs no FastAPI (porta 8000) dentro da mesma VM.

---
