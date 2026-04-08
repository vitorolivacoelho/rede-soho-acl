# 🌐 Rede de Escritório com Política de Segurança (ACL)

![Cisco Packet Tracer](https://img.shields.io/badge/Ferramenta-Cisco%20Packet%20Tracer-005a70?style=for-the-badge&logo=cisco)
![Nível](https://img.shields.io/badge/N%C3%ADvel-Iniciante-blue?style=for-the-badge)
![Objetivo](https://img.shields.io/badge/Foco-Portfolio%20Profissional-orange?style=for-the-badge)

## 📝 Descrição do Projeto
Este projeto simula a infraestrutura de rede de uma empresa dividida entre os departamentos de **RH** e **Financeiro**. O foco principal é a demonstração técnica de segmentação de rede e controle de acesso via **ACL (Access Control List)**.

A regra de segurança central impede que o departamento de RH acesse a rede do Financeiro por questões de privacidade, enquanto garante que ambos os setores consigam acessar o servidor central livremente.

---

## 🏗️ Topologia da Rede
A rede foi estruturada com as seguintes especificações técnicas:

* **Roteador Central:** Cisco 2911 (Interliga as sub-redes e aplica as regras de segurança).
* **Departamentos:** Switches independentes para RH e Financeiro.
* **Hosts:** 3 PCs para cada departamento e 1 Servidor central.

### Endereçamento IP (Máscara /24)
| Dispositivo | Endereço IP | Gateway |
| :--- | :--- | :--- |
| **Sub-rede RH** | 192.168.1.0 | 192.168.1.1 |
| **Sub-rede Financeiro** | 192.168.2.0 | 192.168.2.1 |
| **Sub-rede Servidor** | 192.168.3.0 | 192.168.3.1 |

> [!NOTE]
> Todos os dispositivos foram configurados com a máscara de sub-rede `255.255.255.0`.

---

## 🛠️ Configuração Técnica (Cisco CLI)

### 1. Configuração de Interfaces
As interfaces do roteador foram
