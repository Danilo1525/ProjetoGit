# Resumo de Redes de Computadores

## 1. Classificação e Arquitetura
* **PAN:** Pessoal (metros). Ex: Bluetooth/NFC.
* **LAN:** Local (casa/escritório). Ex: Wi-Fi/Ethernet.
* **MAN:** Metropolitana (cidade). Ex: Redes de fibra.
* **WAN:** Global (países). Ex: Internet.

## 2. Topologias (Formato)
* **Estrela:** Centralizada no Switch. Se o cabo falha, só cai um; se o Switch falha, cai tudo. (Padrão atual).
* **Barramento:** Cabo único. Se quebrar, a rede toda para. (Obsoleto).
* **Anel:** Círculo, usa Token. Sem colisão, mas lento e sem redundância.
* **Malha:** Múltiplas conexões. Alta redundância. (Usado na Internet/WAN).

## 3. Protocolos (Regras)
* **TCP:** Confiável, garante entrega (Web/Email).
* **UDP:** Rápido, sem garantia (Jogos/Streaming).
* **IP:** Endereçamento e Rota.
* **DHCP:** Distribui IPs automaticamente.
* **DNS:** Traduz Nomes $\to$ IPs.
* **HTTP vs HTTPS:** Texto puro (inseguro) vs Criptografado (seguro com TLS).
* **IoT:** **MQTT** (Leve/Sensores) e **CoAP** (HTTP simplificado).

## 4. Malware (Ameaças)
* **Vírus:** Precisa de hospedeiro + clique humano.
* **Worm:** Autônomo (se espalha sozinho na rede).
* **Trojan:** Falso programa legítimo + Backdoor.
* **Ransomware:** Criptografa dados e pede resgate.
* **Spyware:** Monitora/Rouba dados em segredo.
* **Rootkit:** Esconde-se no núcleo do sistema (invisível).
