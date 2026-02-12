# Análise de Requisitos - Portal da Fisioterapia

**Data:** 11 de Fevereiro de 2026  
**Plataforma:** WordPress (HostGator)  
**Tipo de Projeto:** Portal de Cadastro e Divulgação de Fisioterapeutas

---

## 1. VISÃO GERAL DO PROJETO

### 1.1 Objetivo
Desenvolver um portal WordPress que permita fisioterapeutas se cadastrarem com suas informações profissionais e especialidades, facilitando que pacientes/clientes encontrem profissionais próximos a eles através de busca e filtros.

### 1.2 Problema a Ser Resolvido
- Pacientes têm dificuldade em encontrar fisioterapeutas especializados próximos à sua localização
- Fisioterapeutas precisam de uma plataforma para divulgar seus serviços e especialidades
- Necessidade de centralizar informações de profissionais de fisioterapia em um único local

### 1.3 Público-Alvo
- **Primário:** Pacientes/Clientes buscando serviços de fisioterapia
- **Secundário:** Fisioterapeutas profissionais querendo divulgar seus serviços

---

## 2. STAKEHOLDERS

| Stakeholder | Papel | Interesse |
|-------------|-------|-----------|
| Cliente (Proprietário) | Dono do portal | Gestão, monetização e divulgação |
| Fisioterapeutas | Usuários cadastrados | Divulgação profissional |
| Pacientes | Visitantes | Encontrar profissionais |
| Administrador | Gestor técnico | Manutenção e moderação |

---

## 3. REQUISITOS FUNCIONAIS

### 3.1 Área Pública (Front-end)

#### RF01 - Página Inicial
- [ ] Exibir menu principal com especialidades de fisioterapia
- [ ] Barra de busca por localização/especialidade
- [ ] Seções destacadas com profissionais em destaque
- [ ] Call-to-action para cadastro de fisioterapeutas
- [ ] Informações sobre o portal

#### RF02 - Sistema de Busca/Filtros
- [ ] Busca por especialidade
- [ ] Busca por localização (CEP, cidade, bairro)
- [ ] Filtro por proximidade geográfica
- [ ] Filtro por disponibilidade
- [ ] Resultados ordenados por relevância/distância

#### RF03 - Listagem de Profissionais
- [ ] Cards com informações resumidas do fisioterapeuta
- [ ] Foto do profissional
- [ ] Nome e registro profissional
- [ ] Especialidades
- [ ] Localização (cidade/bairro)
- [ ] Avaliação/Classificação (futuro)

#### RF04 - Página do Profissional
- [ ] Informações completas do fisioterapeuta
- [ ] Foto de perfil
- [ ] Dados de contato (telefone, WhatsApp, email)
- [ ] Endereço completo do consultório
- [ ] Mapa de localização (Google Maps)
- [ ] Lista de especialidades
- [ ] Descrição profissional
- [ ] Horários de atendimento
- [ ] Links para redes sociais
- [ ] Botão de contato direto (WhatsApp)

#### RF05 - Páginas de Especialidades
- [ ] Página dedicada para cada especialidade
- [ ] Listagem de profissionais da especialidade
- [ ] Descrição da especialidade
- [ ] SEO otimizado para cada especialidade

#### RF06 - Cadastro de Fisioterapeutas
- [ ] Formulário público de cadastro
- [ ] Campos obrigatórios e opcionais
- [ ] Validação de dados
- [ ] Upload de foto
- [ ] Confirmação por email
- [ ] Status de aprovação pendente

### 3.2 Área Administrativa (Back-end)

#### RF07 - Dashboard Administrativo
- [ ] Painel com estatísticas gerais
- [ ] Total de cadastros
- [ ] Cadastros pendentes de aprovação
- [ ] Visualizações do site
- [ ] Buscas mais realizadas

#### RF08 - Gestão de Fisioterapeutas
- [ ] Listagem completa de cadastros
- [ ] Filtros (aprovados, pendentes, inativos)
- [ ] Aprovar/Reprovar cadastros
- [ ] Editar informações
- [ ] Excluir cadastros
- [ ] Visualizar detalhes completos

#### RF09 - Gestão de Especialidades
- [ ] Criar/Editar/Excluir especialidades
- [ ] Associar ícones às especialidades
- [ ] Definir descrições e SEO
- [ ] Ordenar especialidades no menu

#### RF10 - Sistema de Aprovação
- [ ] Notificação de novos cadastros
- [ ] Revisão de dados enviados
- [ ] Moderação de conteúdo
- [ ] Histórico de aprovações

---

## 4. CAMPOS DO FORMULÁRIO DE CADASTRO

### 4.1 Informações Pessoais (Obrigatórios)
- Nome completo
- CPF/CNPJ
- Registro profissional (CREFITO)
- Email
- Telefone
- WhatsApp
- Foto de perfil

### 4.2 Informações Profissionais (Obrigatórios)
- Especialidades (múltipla escolha)
- Descrição profissional (breve biografia)

### 4.3 Localização (Obrigatórios)
- CEP
- Endereço completo
- Cidade
- Estado
- Bairro
- Complemento

### 4.4 Informações Adicionais (Opcionais)
- Horários de atendimento
- Site pessoal
- Instagram
- Facebook
- LinkedIn
- Convênios aceitos
- Forma de pagamento

---

## 5. REQUISITOS NÃO-FUNCIONAIS

### RNF01 - Performance
- Tempo de carregamento < 3 segundos
- Otimização de imagens
- Cache ativo
- CDN para recursos estáticos

### RNF02 - Segurança
- Proteção contra spam (reCAPTCHA)
- Validação de dados no servidor
- Proteção contra SQL Injection
- SSL/HTTPS obrigatório
- Backup automático diário

### RNF03 - Usabilidade
- Interface intuitiva e responsiva
- Mobile-first design
- Acessibilidade (WCAG 2.1)
- Navegação clara e simples

### RNF04 - SEO
- URLs amigáveis
- Meta tags otimizadas
- Schema.org para profissionais
- Sitemap XML
- Google Analytics integrado

### RNF05 - Compatibilidade
- Responsivo (Desktop, Tablet, Mobile)
- Compatível com navegadores modernos
- Compatibilidade com WordPress 6.0+

---

## 6. ESPECIALIDADES DE FISIOTERAPIA

### Lista Inicial de Especialidades
1. Fisioterapia Ortopédica
2. Fisioterapia Neurológica
3. Fisioterapia Respiratória
4. Fisioterapia Pediátrica
5. Fisioterapia Geriátrica
6. Fisioterapia Desportiva
7. Fisioterapia do Trabalho
8. Fisioterapia Dermato-Funcional
9. Fisioterapia Uroginecológica
10. Fisioterapia Cardiovascular
11. Fisioterapia em Oncologia
12. RPG (Reeducação Postural Global)
13. Pilates
14. Acupuntura
15. Osteopatia

---

## 7. FLUXO DE USUÁRIOS

### 7.1 Fluxo do Paciente
```
Acessa o site → Busca por especialidade/localização → 
Visualiza resultados → Clica no profissional → 
Vê informações completas → Contata via WhatsApp/Telefone
```

### 7.2 Fluxo do Fisioterapeuta
```
Acessa página de cadastro → Preenche formulário → 
Envia cadastro → Aguarda aprovação → 
Recebe email de aprovação → Perfil fica visível no portal
```

### 7.3 Fluxo do Administrador
```
Recebe notificação de novo cadastro → 
Acessa painel administrativo → Revisa dados → 
Aprova/Reprova cadastro → Envia notificação ao fisioterapeuta
```

---

## 8. ESTRUTURA WORDPRESS RECOMENDADA

### 8.1 Tipo de Conteúdo
- **Custom Post Type:** "Fisioterapeutas"
- **Taxonomia:** "Especialidades"
- **Taxonomia:** "Cidades/Estados"

### 8.2 Páginas Principais
1. Home (Página Inicial)
2. Buscar Fisioterapeuta
3. Especialidades (com submenu)
4. Como Funciona
5. Cadastre-se (Fisioterapeutas)
6. Contato
7. Sobre
8. Termos de Uso
9. Política de Privacidade

### 8.3 Plugins Necessários

#### Essenciais
- **Advanced Custom Fields (ACF) PRO** - Campos personalizados
- **Custom Post Type UI** - Criar tipo de conteúdo personalizado
- **Contact Form 7 / WPForms** - Formulários
- **Google Maps** - Mapas de localização
- **Yoast SEO** - Otimização SEO

#### Funcionalidades Específicas
- **GeoDirectory** ou **WP Job Manager** - Sistema de listagem
- **SearchWP** - Busca avançada
- **Admin Columns** - Gestão administrativa
- **User Role Editor** - Permissões de usuários
- **WP Mail SMTP** - Emails transacionais

#### Segurança e Performance
- **Wordfence Security** - Segurança
- **WP Super Cache** ou **W3 Total Cache** - Cache
- **Smush** - Otimização de imagens
- **UpdraftPlus** - Backups
- **Google reCAPTCHA** - Anti-spam

#### Opcional
- **WooCommerce** - Se houver planos pagos futuramente
- **WPML** - Multilíngue (futuro)
- **Google Analytics Dashboard** - Estatísticas

---

## 9. ESTRUTURA DE DADOS

### 9.1 Tabela: Fisioterapeutas (Custom Post Type)

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| post_title | String | Sim (Nome) |
| post_content | Text | Sim (Descrição) |
| post_status | String | Sim (draft/publish) |
| featured_image | Image | Sim (Foto) |
| cpf_cnpj | String | Sim |
| crefito | String | Sim |
| email | Email | Sim |
| telefone | String | Sim |
| whatsapp | String | Sim |
| cep | String | Sim |
| endereco | String | Sim |
| cidade | String | Sim |
| estado | String | Sim |
| bairro | String | Sim |
| complemento | String | Não |
| horario_atendimento | Text | Não |
| site | URL | Não |
| instagram | String | Não |
| facebook | String | Não |
| linkedin | String | Não |
| convenios | Text | Não |
| formas_pagamento | Text | Não |
| latitude | Float | Auto |
| longitude | Float | Auto |

### 9.2 Taxonomia: Especialidades
- Nome
- Slug
- Descrição
- Ícone
- Ordem

---

## 10. WIREFRAME/ESTRUTURA DAS PÁGINAS

### 10.1 Página Inicial
```
┌────────────────────────────────────────┐
│ HEADER (Logo + Menu + Botão Cadastro) │
├────────────────────────────────────────┤
│ HERO SECTION                           │
│ - Título Principal                     │
│ - Busca (Especialidade + Localização) │
├────────────────────────────────────────┤
│ ESPECIALIDADES EM DESTAQUE (Grid)     │
├────────────────────────────────────────┤
│ COMO FUNCIONA (3 passos)              │
├────────────────────────────────────────┤
│ PROFISSIONAIS RECENTES (Carrossel)    │
├────────────────────────────────────────┤
│ CALL TO ACTION (Fisioterapeutas)      │
├────────────────────────────────────────┤
│ FOOTER (Links + Redes Sociais)        │
└────────────────────────────────────────┘
```

### 10.2 Página de Resultados
```
┌────────────────────────────────────────┐
│ HEADER                                 │
├────────────────────────────────────────┤
│ BREADCRUMB + Filtros                   │
├─────────────┬──────────────────────────┤
│ SIDEBAR     │ GRID DE PROFISSIONAIS    │
│ - Filtros   │ ┌──────┐ ┌──────┐       │
│ - Espec.    │ │ Card │ │ Card │       │
│ - Local     │ └──────┘ └──────┘       │
│ - Ordenar   │ ┌──────┐ ┌──────┐       │
│             │ │ Card │ │ Card │       │
│             │ └──────┘ └──────┘       │
│             │ PAGINAÇÃO                │
└─────────────┴──────────────────────────┘
```

### 10.3 Página do Profissional
```
┌────────────────────────────────────────┐
│ HEADER                                 │
├────────────────────────────────────────┤
│ BREADCRUMB                             │
├─────────────┬──────────────────────────┤
│ ┌─────────┐ │ NOME DO PROFISSIONAL     │
│ │  FOTO   │ │ CREFITO: XXXXX           │
│ │         │ │ ⭐⭐⭐⭐⭐ (futuro)         │
│ └─────────┘ │                          │
│             │ ESPECIALIDADES (tags)    │
│ [WhatsApp]  │                          │
│ [Telefone]  │ SOBRE                    │
│             │ Descrição profissional   │
├─────────────┤                          │
│ LOCALIZAÇÃO │ INFORMAÇÕES              │
│ [Mapa]      │ - Endereço               │
│             │ - Horários               │
│             │ - Convênios              │
│             │                          │
│             │ REDES SOCIAIS            │
└─────────────┴──────────────────────────┘
```

---

## 11. DASHBOARD ADMINISTRATIVO

### 11.1 Menu WordPress Personalizado
```
Dashboard
├─ Visão Geral
├─ Fisioterapeutas
│  ├─ Todos
│  ├─ Pendentes
│  ├─ Aprovados
│  └─ Adicionar Novo
├─ Especialidades
│  ├─ Todas
│  └─ Adicionar Nova
├─ Configurações
│  ├─ Campos do Formulário
│  ├─ Email Templates
│  └─ Integrações
└─ Relatórios
   ├─ Estatísticas
   └─ Exportar Dados
```

### 11.2 Funcionalidades do Dashboard
- Tabela com listagem de fisioterapeutas
- Filtros rápidos (status, especialidade, cidade)
- Ações em massa (aprovar, reprovar, excluir)
- Edição inline de dados
- Exportação para Excel/CSV
- Notificações de novos cadastros

---

## 12. INTEGRAÇÕES NECESSÁRIAS

### 12.1 APIs e Serviços
- **Google Maps API** - Mapas e geolocalização
- **ViaCEP API** - Autocompletar endereço
- **Google reCAPTCHA** - Anti-spam
- **SMTP** - Envio de emails
- **Google Analytics** - Métricas
- **Google Tag Manager** - Tracking
- **Facebook Pixel** - Ads tracking

### 12.2 Redes Sociais
- Links para perfis sociais
- Compartilhamento de perfis
- Meta Tags (Open Graph)

---

## 13. ESTRATÉGIA DE MARKETING (Planejamento)

### 13.1 Google Ads
- Campanhas por especialidade
- Campanhas por localização
- Landing pages específicas

### 13.2 Meta Ads (Facebook/Instagram)
- Público-alvo: pessoas com dores
- Retargeting
- Posts patrocinados

### 13.3 SEO Orgânico
- Conteúdo para cada especialidade
- Blog com artigos
- Link building

---

## 14. FASES DE DESENVOLVIMENTO

### Fase 1 - MVP (Mínimo Produto Viável) ✓ PRIORIDADE
- [ ] Instalação e configuração WordPress
- [ ] Tema responsivo instalado
- [ ] Criação do Custom Post Type "Fisioterapeutas"
- [ ] Criação da Taxonomia "Especialidades"
- [ ] Formulário de cadastro básico
- [ ] Página de listagem de profissionais
- [ ] Página individual do profissional
- [ ] Sistema de aprovação administrativo
- [ ] Integração com Google Maps
- [ ] Busca básica por especialidade

### Fase 2 - Melhorias
- [ ] Busca avançada com filtros
- [ ] Geolocalização e busca por proximidade
- [ ] Sistema de avaliações (5 estrelas)
- [ ] Notificações por email
- [ ] Painel do fisioterapeuta (editar próprio perfil)
- [ ] Página de especialidades dinâmicas

### Fase 3 - Recursos Avançados
- [ ] Blog integrado
- [ ] Sistema de agendamento
- [ ] Planos pagos (destaque, premium)
- [ ] Sistema de favoritos
- [ ] Comparação de profissionais
- [ ] App mobile (PWA)

---

## 15. CRONOGRAMA ESTIMADO (MVP)

| Atividade | Duração | Responsável |
|-----------|---------|-------------|
| Configuração inicial WordPress | 1 dia | Dev |
| Instalação de plugins | 0.5 dia | Dev |
| Criação Custom Post Type + ACF | 1 dia | Dev |
| Desenvolvimento do formulário | 2 dias | Dev |
| Design das páginas (front-end) | 3 dias | Dev/Designer |
| Página de listagem | 2 dias | Dev |
| Página do profissional | 1.5 dia | Dev |
| Dashboard administrativo | 2 dias | Dev |
| Sistema de aprovação | 1 dia | Dev |
| Integração Google Maps | 1 dia | Dev |
| Testes e ajustes | 2 dias | Dev |
| **TOTAL** | **~17 dias úteis** | |

---

## 16. REQUISITOS DE HOSPEDAGEM (HostGator)

### 16.1 Checklist HostGator
- [x] Acesso ao painel WordPress
- [ ] Verificar versão do PHP (mínimo 7.4)
- [ ] Verificar limite de memória (mínimo 256MB)
- [ ] SSL instalado
- [ ] Backup automático configurado
- [ ] Email configurado
- [ ] Domínio apontado

### 16.2 Recursos Necessários
- PHP 7.4+
- MySQL 5.7+
- Memória: 256MB+
- Espaço em disco: 5GB+
- Largura de banda: Ilimitada

---

## 17. CONSIDERAÇÕES SOBRE LGPD

### 17.1 Conformidade
- [ ] Termo de consentimento no cadastro
- [ ] Política de Privacidade
- [ ] Termos de Uso
- [ ] Opção de exclusão de dados
- [ ] Criptografia de dados sensíveis
- [ ] Log de consentimentos

### 17.2 Dados Coletados
- Justificar cada campo coletado
- Tempo de retenção de dados
- Processo de exclusão

---

## 18. MÉTRICAS DE SUCESSO (KPIs)

### 18.1 Indicadores
- Número de fisioterapeutas cadastrados
- Taxa de aprovação de cadastros
- Número de visitantes únicos/mês
- Taxa de conversão (visita → contato)
- Tempo médio no site
- Páginas mais visitadas
- Especialidades mais buscadas
- Cidades com mais cadastros

### 18.2 Metas (3 meses)
- 100+ fisioterapeutas cadastrados
- 1.000+ visitantes/mês
- 50+ contatos gerados/mês

---

## 19. RISCOS E MITIGAÇÕES

| Risco | Impacto | Probabilidade | Mitigação |
|-------|---------|---------------|-----------|
| Baixa adesão inicial | Alto | Média | Campanha de lançamento, incentivos |
| Cadastros falsos | Médio | Alta | Validação CREFITO, moderação |
| Performance lenta | Alto | Média | Cache, CDN, otimização |
| Problemas de SEO | Alto | Baixa | Consultoria SEO, conteúdo |
| Abandono de formulário | Médio | Alta | Formulário simples, UX |

---

## 20. PRÓXIMOS PASSOS

### Imediato
1. ✅ Análise de requisitos concluída
2. Validação com cliente
3. Aprovação do escopo
4. Início do desenvolvimento (Fase 1 - MVP)

### Preparação Técnica
1. Acesso completo ao painel HostGator
2. Verificar configurações do servidor
3. Criar ambiente de staging (testes)
4. Documentar credenciais

### Antes do Desenvolvimento
1. Definir lista final de especialidades
2. Criar identidade visual (logo, cores)
3. Definir textos institucionais
4. Obter Google Maps API Key

---

## 21. OBSERVAÇÕES FINAIS

### 21.1 Ambiente WordPress HostGator
- Painel já configurado pelo cliente
- Assistente IA disponível (conforme imagem)
- Recomenda-se usar tema leve como Astra, GeneratePress ou Hello Elementor
- Considerar Elementor PRO para facilitar personalização

### 21.2 Escalabilidade
O projeto foi pensado para crescer:
- Estrutura permite adicionar avaliações
- Possibilidade de monetização futura
- Sistema pode ser replicado para outras profissões
- Preparado para multi-idiomas

### 21.3 Diferenciais Competitivos
- Foco exclusivo em fisioterapia
- Busca por proximidade
- Especialidades bem definidas
- Interface simples e direta
- Gratuito para fisioterapeutas (inicialmente)

---

## 22. GLOSSÁRIO

- **ACF:** Advanced Custom Fields
- **CPT:** Custom Post Type
- **CREFITO:** Conselho Regional de Fisioterapia e Terapia Ocupacional
- **KPI:** Key Performance Indicator
- **LGPD:** Lei Geral de Proteção de Dados
- **MVP:** Minimum Viable Product
- **SEO:** Search Engine Optimization
- **UX:** User Experience

---

## ANEXOS

### A. Referências de Portals Similares
- GetNinjas
- Profissionais.com
- Doctoralia
- ZocDoc

### B. Especialidades - Descrições Futuras
(Criar conteúdo SEO para cada especialidade)

### C. Emails Templates
- Email de confirmação de cadastro
- Email de aprovação
- Email de reprovação
- Email de boas-vindas

---

**Documento preparado por:** GitHub Copilot  
**Versão:** 1.0  
**Status:** Aguardando aprovação do cliente

