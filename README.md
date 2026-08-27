# 🍽️ ContratAI

> **Slogan:** Conectando Talentos na Gastronomia.

<img width="276" height="305" alt="image" src="https://github.com/user-attachments/assets/a6e4e94a-a6e7-440f-a5e7-d5e38b0e0ced" />

O **ContratAI** é uma plataforma digital focada exclusivamente no nicho gastronômico (Food Service). O sistema conecta diretamente estabelecimentos comerciais a profissionais especializados, viabilizando contratações ágeis com validação de dados e aceite direto.

---

## 1. Documentação Inicial

### Problema e Solução
* **O Problema:** O setor de food service enfrenta enorme lentidão e dependência de métodos arcaicos (telefone, boca a boca) para contratação de mão de obra.
* **A Solução:** Uma plataforma que conecta diretamente os restaurantes aos profissionais da área, permitindo buscas por especialidade e contratações ágeis e seguras.

### Personas (Público-Alvo)
1. **Contratantes:** Proprietários e gerentes de restaurantes, bares e buffets que precisam de mão de obra rápida e sem burocracia.
2. **Profissionais (Freelancers):** Cozinheiros, garçons, pizzaiolos e auxiliares buscando recolocação ou bicos por diária.

### Escopo do Projeto (MVP - Primeira Versão)
* **O que entra:** Cadastro/Validação de usuários (CNPJ/CPF), autenticação, edição de perfil, busca cruzada de vagas/profissionais e aceite de proposta com 1 clique.
* **O que fica de fora (Próximas Versões):** Chat interno, acompanhamento de histórico de vagas e módulo de contratação imediata por geolocalização.

### Requisitos Funcionais (RF)
* **RF01:** Cadastro diferenciado para Contratantes (CNPJ) e Profissionais (CPF).
* **RF02:** Login seguro e recuperação de senha via e-mail.
* **RF03:** Validação de autenticidade do e-mail e checagem de CNPJ.
* **RF04:** Busca de profissionais e vagas filtradas por especialidade gastronômica.
* **RF05:** Envio de convites para processos seletivos pela empresa.
* **RF06:** Aceite rápido de propostas de freelance com 1 clique pelo profissional.
* **RF07:** Gestão de conta e edição de perfil para ambos os usuários.

### Requisitos Não Funcionais (RNF)
* **RNF01:** Interface multiplataforma (Web e Mobile) com design responsivo.
* **RNF02:** Usabilidade intuitiva para usuários com baixa afinidade técnica.
* **RNF03:** Proteção de dados e senhas via criptografia.
* **RNF04:** Validação rigorosa para impedir cadastros duplicados (único CPF/CNPJ/e-mail no banco).

---

## 2. Desenvolvimento de Marca

* **Tipografia:** Inter (Google Fonts)
* **Paleta de Cores:** 
  * Laranja Principal: `#FF6B35`
  * Branco / Off-White: `#FFFFFF`
  * Grafite de Apoio: `#1E1E24`

---

## 3. Stack Tecnológica

* **Backend:** Java 17+ / Spring Boot (Spring Web, Spring Security, Spring Data JPA)
* **Banco de Dados:** PostgreSQL
* **Frontend / Mobile:** React / React Native
* **Design & UI:** Figma

---

## 4. Modelagem do Sistema

Abaixo está o Diagrama de Casos de Uso representando os fluxos da versão MVP:

<img width="5371" height="3858" alt="ContratAI MVP User Journey-2026-08-27-161356" src="https://github.com/user-attachments/assets/eb372aeb-69fb-40ca-8409-5d0adfa6362b" />
