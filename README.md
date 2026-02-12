# 🏥 Portal da Fisioterapia

<div align="center">

![WordPress](https://img.shields.io/badge/WordPress-6.0+-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)

**Portal de cadastro e busca de fisioterapeutas profissionais**

[Documentação](#-documentação) •
[Funcionalidades](#-funcionalidades) •
[Tecnologias](#-tecnologias) •
[Instalação](#-instalação) •
[Roadmap](#-roadmap)

</div>

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Documentação](#-documentação)
- [Instalação](#-instalação)
- [Roadmap](#-roadmap)
- [Screenshots](#-screenshots)
- [Equipe](#-equipe)
- [Licença](#-licença)

---

## 🎯 Sobre o Projeto

O **Portal da Fisioterapia** é uma plataforma web desenvolvida em WordPress que conecta **fisioterapeutas profissionais** com **pacientes** que buscam atendimento especializado próximo à sua localização.

### 🎨 Conceito

Criar um ecossistema onde fisioterapeutas podem divulgar seus serviços gratuitamente e pacientes podem encontrar profissionais qualificados através de busca inteligente por:
- ✅ Especialidade
- ✅ Localização geográfica (CEP, cidade, bairro)
- ✅ Proximidade
- ✅ Convênios aceitos

### 🏆 Diferenciais

| Diferencial | Descrição |
|-------------|-----------|
| 🎯 **Especializado** | Foco exclusivo em fisioterapia, não é generalista |
| 💰 **Gratuito** | Cadastro sem custo para profissionais |
| 📍 **Geolocalização** | Busca por proximidade com integração Google Maps |
| 📱 **Mobile-First** | Interface otimizada para dispositivos móveis |
| 🚀 **SEO Otimizado** | Estrutura preparada para ranquear no Google |

---

## ✨ Funcionalidades

### 👥 Para Pacientes

- 🔍 **Busca Avançada** - Encontre fisioterapeutas por especialidade e localização
- 📍 **Mapa Interativo** - Visualize a localização do consultório no Google Maps
- 📞 **Contato Direto** - WhatsApp e telefone com um clique
- 🏷️ **Filtros Inteligentes** - Refine resultados por especialidade, cidade e proximidade
- ⭐ **Perfis Completos** - Informações detalhadas sobre cada profissional

### 👨‍⚕️ Para Fisioterapeutas

- 📝 **Cadastro Simples** - Formulário intuitivo e rápido
- 🆓 **Totalmente Gratuito** - Sem custos de cadastro ou mensalidade
- 🌐 **Perfil Público** - Página personalizada com suas informações
- 🏅 **Múltiplas Especialidades** - Cadastre todas as suas áreas de atuação
- 🔗 **Redes Sociais** - Links para Instagram, Facebook, LinkedIn e site pessoal
- ✉️ **Notificações** - Receba email quando seu perfil for aprovado

### 🛠️ Para Administradores

- ⚡ **Aprovação Rápida** - Sistema ágil para aprovar/reprovar cadastros
- 📊 **Dashboard Completo** - Estatísticas e métricas do portal
- 🔍 **Gestão Eficiente** - Filtros e busca avançada no painel admin
- 📧 **Notificações Automáticas** - Email quando novo cadastro é enviado
- 🗂️ **Moderação** - Controle total sobre conteúdo publicado

---

## 🛠️ Tecnologias

### Core

```
WordPress 6.0+
PHP 7.4+
MySQL 5.7+
```

### Plugins Essenciais

| Plugin | Versão | Propósito | Licença |
|--------|--------|-----------|---------|
| **Advanced Custom Fields PRO** | 6.0+ | Campos personalizados | Pago |
| **Contact Form 7** | Latest | Formulários | Gratuito |
| **Yoast SEO** | Latest | Otimização SEO | Gratuito |
| **Wordfence Security** | Latest | Segurança | Gratuito |
| **WP Super Cache** | Latest | Performance | Gratuito |
| **UpdraftPlus** | Latest | Backups | Gratuito |
| **Smush** | Latest | Otimização de imagens | Gratuito |

### APIs e Integrações

- 🗺️ **Google Maps API** - Geolocalização e mapas
- 📮 **ViaCEP API** - Autocompletar endereço por CEP
- 🤖 **Google reCAPTCHA** - Proteção anti-spam
- 📊 **Google Analytics** - Métricas e estatísticas
- 📧 **SMTP** - Envio de emails transacionais

### Frontend

- HTML5 + CSS3
- JavaScript (ES6+)
- jQuery
- Bootstrap/Flexbox (responsivo)

---

## 📁 Estrutura do Projeto

```
Portal_da_Fisioterapia/
├── 📄 README.md                                    # Este arquivo
├── 📄 Resumo_Executivo.md                          # Visão geral do projeto
├── 📄 Analise_de_Requisitos.md                     # Análise completa e detalhada
├── 📄 Especificacao_Tecnica_WordPress.md           # Implementação técnica
├── 📄 Estrutura.txt                                # Estrutura de arquivos
│
├── 📁 wp-content/                                  # WordPress (não versionado)
│   ├── 📁 themes/
│   │   └── 📁 portal-fisioterapia/                # Tema customizado
│   │       ├── style.css
│   │       ├── functions.php
│   │       ├── header.php
│   │       ├── footer.php
│   │       ├── single-fisioterapeuta.php
│   │       ├── archive-fisioterapeuta.php
│   │       ├── taxonomy-especialidade.php
│   │       ├── 📁 assets/
│   │       │   ├── 📁 css/
│   │       │   ├── 📁 js/
│   │       │   └── 📁 images/
│   │       └── 📁 template-parts/
│   │
│   ├── 📁 plugins/
│   │   └── 📁 portal-fisioterapia-core/           # Plugin customizado
│   │       ├── portal-fisioterapia-core.php
│   │       ├── 📁 includes/
│   │       ├── 📁 admin/
│   │       └── 📁 public/
│   │
│   └── 📁 uploads/
│       └── 📁 fisioterapeutas/                     # Fotos dos profissionais
│
├── 📁 docs/                                        # Documentação adicional
└── 📁 assets/                                      # Assets do projeto
    ├── 📁 design/                                  # Mockups e designs
    └── 📁 screenshots/                             # Capturas de tela
```

---

## 📚 Documentação

O projeto possui documentação completa e detalhada:

| Documento | Descrição | Link |
|-----------|-----------|------|
| 📊 **Resumo Executivo** | Visão geral, funcionalidades e cronograma | [Resumo_Executivo.md](Resumo_Executivo.md) |
| 📋 **Análise de Requisitos** | Análise completa com 22 seções detalhadas | [Analise_de_Requisitos.md](Analise_de_Requisitos.md) |
| 💻 **Especificação Técnica** | Código, implementação e arquitetura WordPress | [Especificacao_Tecnica_WordPress.md](Especificacao_Tecnica_WordPress.md) |

### 📖 Seções da Documentação

A documentação inclui:

- ✅ Visão geral e objetivos
- ✅ Requisitos funcionais e não-funcionais
- ✅ Campos do formulário de cadastro
- ✅ Especialidades de fisioterapia
- ✅ Fluxo de usuários (paciente, fisioterapeuta, admin)
- ✅ Estrutura WordPress (CPT, taxonomias, ACF)
- ✅ Wireframes e estrutura de páginas
- ✅ Dashboard administrativo
- ✅ Integrações e APIs
- ✅ Estratégia de marketing
- ✅ Fases de desenvolvimento
- ✅ Cronograma estimado
- ✅ Considerações LGPD
- ✅ Métricas de sucesso (KPIs)
- ✅ Riscos e mitigações
- ✅ Código completo de implementação
- ✅ Checklist de desenvolvimento

---

## 🚀 Instalação

### Pré-requisitos

```bash
PHP >= 7.4
MySQL >= 5.7
WordPress >= 6.0
Servidor web (Apache/Nginx)
SSL/HTTPS configurado
```

### Configuração Inicial

1. **Clone o repositório**
```bash
git clone https://gitlab.com/seu-usuario/portal-fisioterapia.git
cd portal-fisioterapia
```

2. **Configure o WordPress**
```bash
# Copie o arquivo de configuração
cp wp-config-sample.php wp-config.php

# Edite com suas credenciais de banco de dados
nano wp-config.php
```

3. **Instale os plugins essenciais**
- Advanced Custom Fields PRO
- Contact Form 7
- Yoast SEO
- Wordfence Security
- WP Super Cache

4. **Configure as APIs**
```php
// Google Maps API Key
define('GOOGLE_MAPS_API_KEY', 'sua-api-key-aqui');
```

5. **Importe as especialidades**
- Acesse: `WP Admin > Fisioterapeutas > Especialidades`
- Importe a lista pré-definida de especialidades

6. **Configure os campos ACF**
- Importe o arquivo JSON com os campos personalizados
- Ou crie manualmente seguindo a especificação técnica

### Configuração do Ambiente de Produção

```bash
# .htaccess - Segurança e performance
# Veja arquivo de exemplo em docs/htaccess-exemplo.txt

# Configurar SMTP para emails
# WP Admin > Configurações > WP Mail SMTP
```

---

## 🗺️ Roadmap

### ✅ Fase 1 - MVP (17 dias) - **EM DESENVOLVIMENTO**

- [x] Análise de requisitos completa
- [x] Especificação técnica
- [ ] Configuração WordPress + Plugins
- [ ] Custom Post Type "Fisioterapeutas"
- [ ] Taxonomias (Especialidades, Cidades)
- [ ] Formulário de cadastro
- [ ] Páginas públicas (Home, Busca, Perfil)
- [ ] Sistema de aprovação admin
- [ ] Integração Google Maps
- [ ] Busca básica

**Prazo:** ~17 dias úteis

### 📌 Fase 2 - Melhorias (Futuro)

- [ ] Busca avançada com mais filtros
- [ ] Geolocalização por proximidade (raio em km)
- [ ] Sistema de avaliações (5 estrelas)
- [ ] Painel do fisioterapeuta (editar próprio perfil)
- [ ] Notificações push
- [ ] Blog integrado
- [ ] Depoimentos de pacientes

**Prazo:** A definir

### 📌 Fase 3 - Recursos Avançados (Futuro)

- [ ] Sistema de agendamento online
- [ ] Planos pagos (destaque, premium)
- [ ] Comparação de profissionais lado a lado
- [ ] Favoritos e listas
- [ ] Progressive Web App (PWA)
- [ ] App mobile nativo
- [ ] Chatbot com IA

**Prazo:** A definir

---

## 📸 Screenshots

> 🚧 Screenshots serão adicionados conforme o desenvolvimento avança

### Páginas Planejadas

- 🏠 **Home** - Busca + Especialidades em destaque
- 🔍 **Busca** - Resultados com filtros laterais
- 👤 **Perfil** - Página individual do fisioterapeuta
- 📝 **Cadastro** - Formulário para profissionais
- ⚙️ **Dashboard Admin** - Painel administrativo

---

## 👥 Equipe

| Papel | Nome | Contato |
|-------|------|---------|
| **Cliente** | - | - |
| **Desenvolvedor** | GitHub Copilot | - |
| **Hospedagem** | HostGator | - |

---

## 📊 Métricas de Sucesso

### KPIs - 3 Meses

| Métrica | Meta |
|---------|------|
| 👨‍⚕️ Fisioterapeutas cadastrados | 100+ |
| 👥 Visitantes únicos/mês | 1.000+ |
| 📞 Contatos gerados/mês | 50+ |
| ⏱️ Tempo médio no site | >2 min |
| 📈 Taxa de aprovação | >80% |
| 📱 Tráfego mobile | >60% |

---

## 🔐 Segurança e LGPD

### Conformidade LGPD

✅ Termo de consentimento no cadastro  
✅ Política de Privacidade clara  
✅ Termos de Uso  
✅ Direito de exclusão de dados  
✅ Criptografia de dados sensíveis  
✅ Log de consentimentos

### Segurança

- 🔒 SSL/HTTPS obrigatório
- 🛡️ Wordfence Security ativo
- 🔐 Senhas fortes obrigatórias
- 📧 Autenticação de dois fatores (admin)
- 💾 Backups diários automáticos
- 🚫 Proteção contra SQL Injection
- 🤖 reCAPTCHA anti-spam

---

## 🤝 Contribuindo

Este é um projeto proprietário desenvolvido sob demanda. Contribuições externas não são aceitas neste momento.

---

## 📝 Licença

**Proprietary** - Todos os direitos reservados.

Este projeto é de propriedade exclusiva do cliente e não pode ser reproduzido, distribuído ou modificado sem autorização expressa.

---

## 📞 Suporte

Para questões relacionadas ao projeto:

- 📧 Email: [a definir]
- 🌐 Site: [a definir]
- 📱 WhatsApp: [a definir]

---

## 🙏 Agradecimentos

- **HostGator** - Hospedagem WordPress
- **WordPress Community** - Plataforma open-source
- **Comunidade de Fisioterapia** - Feedback e requisitos

---

## 📅 Histórico de Versões

| Versão | Data | Descrição |
|--------|------|-----------|
| 0.1.0 | 11/02/2026 | 📋 Análise de requisitos completa |
| 0.2.0 | TBD | 🏗️ Desenvolvimento MVP iniciado |
| 1.0.0 | TBD | 🚀 Lançamento oficial |

---

<div align="center">

**Desenvolvido com ❤️ para conectar fisioterapeutas e pacientes**

⭐ **Portal da Fisioterapia** - Cuidando da sua saúde, perto de você

![WordPress](https://img.shields.io/badge/WordPress-Powered-21759B?style=flat-square&logo=wordpress)
![Made in Brazil](https://img.shields.io/badge/Made%20in-Brazil-009739?style=flat-square&logo=brazil)

</div>
