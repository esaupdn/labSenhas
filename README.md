# 🔒 Laboratório de Ataques e Enumeração — Estudos em Cibersegurança

Este repositório documenta a construção e os experimentos realizados em um ambiente de laboratório voltado para o estudo de técnicas ofensivas e de enumeração em Cibersegurança.  
Foram simulados ataques como **Bruteforce em FTP**, **Automação de tentativas em formulários de login** e **Password Spraying em SMB** — tudo em ambiente controlado e isolado. 🧪

---

## 🖥️ Arquitetura do Laboratório

Foram utilizadas duas máquinas virtuais:

- **Kali Linux** — máquina atacante  
- **Metasploitable 2** — máquina alvo vulnerável

---

## 🛠️ Ferramentas Utilizadas

### 🔑 Medusa  
Ferramenta de bruteforce paralelizado contra serviços como FTP e SSH, permitindo testar rapidamente listas de usuários e senhas.

### 🔍 enum4linux  
Utilizada para enumeração SMB/NetBIOS, coletando informações como:  
- Usuários  
- Compartilhamentos  
- Políticas  
- Versões  
Excelente para mapear superfícies de ataque em serviços Windows/Samba.

### 🛰️ Nmap  
Usado para:  
- Descoberta de hosts  
- Varredura de portas  
- Identificação de serviços e versões  
- Execução de scripts NSE (Network Scripting Engine) para enumeração avançada

### 🌐 DVWA (Damn Vulnerable Web App)  
Aplicação web vulnerável criada para fins educacionais.  
Permite praticar técnicas como:  
- SQL Injection  
- Cross-Site Scripting (XSS)  
- CSRF  
- Brute Force em formulários web

---

## 🎯 Objetivo do Laboratório

O foco é aprofundar conhecimentos em:

- Reconhecimento  
- Enumeração  
- Vetores de ataque  
- Exploração básica  
- Análise de comportamento de serviços vulneráveis  

Tudo foi realizado em **um ambiente isolado**, garantindo segurança e ética no processo de aprendizado. 📚🛡️

---

## 📌 Observações

Este projeto destina-se exclusivamente ao estudo de Cibersegurança em ambientes controlados.  
**Nunca realize testes sem autorização e fora de laboratórios próprios.**

---
