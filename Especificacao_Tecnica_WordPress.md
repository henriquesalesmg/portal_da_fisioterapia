# Especificação Técnica WordPress - Portal da Fisioterapia

## 1. ARQUITETURA DO PROJETO

### 1.1 Estrutura de Diretórios WordPress
```
wp-content/
├── themes/
│   └── portal-fisioterapia/
│       ├── style.css
│       ├── functions.php
│       ├── header.php
│       ├── footer.php
│       ├── index.php
│       ├── single-fisioterapeuta.php
│       ├── archive-fisioterapeuta.php
│       ├── taxonomy-especialidade.php
│       ├── page-cadastro.php
│       ├── page-buscar.php
│       ├── assets/
│       │   ├── css/
│       │   ├── js/
│       │   └── images/
│       └── template-parts/
│           ├── content-fisioterapeuta.php
│           └── card-fisioterapeuta.php
├── plugins/
│   ├── portal-fisioterapia-core/    (Plugin customizado)
│   ├── advanced-custom-fields-pro/
│   ├── contact-form-7/
│   └── ...
└── uploads/
    └── fisioterapeutas/
        └── [fotos dos profissionais]
```

---

## 2. CUSTOM POST TYPE - FISIOTERAPEUTAS

### 2.1 Registro do CPT (functions.php ou plugin)

```php
function registrar_cpt_fisioterapeutas() {
    $labels = array(
        'name'                  => 'Fisioterapeutas',
        'singular_name'         => 'Fisioterapeuta',
        'menu_name'             => 'Fisioterapeutas',
        'add_new'               => 'Adicionar Novo',
        'add_new_item'          => 'Adicionar Novo Fisioterapeuta',
        'edit_item'             => 'Editar Fisioterapeuta',
        'new_item'              => 'Novo Fisioterapeuta',
        'view_item'             => 'Ver Fisioterapeuta',
        'search_items'          => 'Buscar Fisioterapeutas',
        'not_found'             => 'Nenhum fisioterapeuta encontrado',
        'not_found_in_trash'    => 'Nenhum fisioterapeuta na lixeira',
    );

    $args = array(
        'labels'                => $labels,
        'public'                => true,
        'has_archive'           => true,
        'publicly_queryable'    => true,
        'show_ui'               => true,
        'show_in_menu'          => true,
        'query_var'             => true,
        'rewrite'               => array('slug' => 'fisioterapeuta'),
        'capability_type'       => 'post',
        'menu_icon'             => 'dashicons-groups',
        'supports'              => array('title', 'editor', 'thumbnail'),
        'show_in_rest'          => true, // Gutenberg
        'menu_position'         => 5,
    );

    register_post_type('fisioterapeuta', $args);
}
add_action('init', 'registrar_cpt_fisioterapeutas');
```

---

## 3. TAXONOMIAS

### 3.1 Taxonomia: Especialidades

```php
function registrar_taxonomia_especialidades() {
    $labels = array(
        'name'              => 'Especialidades',
        'singular_name'     => 'Especialidade',
        'search_items'      => 'Buscar Especialidades',
        'all_items'         => 'Todas as Especialidades',
        'edit_item'         => 'Editar Especialidade',
        'update_item'       => 'Atualizar Especialidade',
        'add_new_item'      => 'Adicionar Nova Especialidade',
        'new_item_name'     => 'Nova Especialidade',
        'menu_name'         => 'Especialidades',
    );

    $args = array(
        'hierarchical'      => true, // Como categorias
        'labels'            => $labels,
        'show_ui'           => true,
        'show_admin_column' => true,
        'query_var'         => true,
        'rewrite'           => array('slug' => 'especialidade'),
        'show_in_rest'      => true,
    );

    register_taxonomy('especialidade', 'fisioterapeuta', $args);
}
add_action('init', 'registrar_taxonomia_especialidades');
```

### 3.2 Taxonomia: Cidades

```php
function registrar_taxonomia_cidades() {
    $labels = array(
        'name'              => 'Cidades',
        'singular_name'     => 'Cidade',
        'search_items'      => 'Buscar Cidades',
        'all_items'         => 'Todas as Cidades',
        'edit_item'         => 'Editar Cidade',
        'update_item'       => 'Atualizar Cidade',
        'add_new_item'      => 'Adicionar Nova Cidade',
        'new_item_name'     => 'Nova Cidade',
        'menu_name'         => 'Cidades',
    );

    $args = array(
        'hierarchical'      => true,
        'labels'            => $labels,
        'show_ui'           => true,
        'show_admin_column' => true,
        'query_var'         => true,
        'rewrite'           => array('slug' => 'cidade'),
        'show_in_rest'      => true,
    );

    register_taxonomy('cidade', 'fisioterapeuta', $args);
}
add_action('init', 'registrar_taxonomia_cidades');
```

---

## 4. ADVANCED CUSTOM FIELDS (ACF)

### 4.1 Grupo de Campos: Dados do Fisioterapeuta

**Nome do Grupo:** `dados_fisioterapeuta`  
**Localização:** Post Type = fisioterapeuta

#### Campos ACF:

```php
// Informações Pessoais
'cpf_cnpj' => [
    'label' => 'CPF/CNPJ',
    'name' => 'cpf_cnpj',
    'type' => 'text',
    'required' => 1,
],

'crefito' => [
    'label' => 'Registro CREFITO',
    'name' => 'crefito',
    'type' => 'text',
    'required' => 1,
],

'email_profissional' => [
    'label' => 'Email',
    'name' => 'email_profissional',
    'type' => 'email',
    'required' => 1,
],

'telefone' => [
    'label' => 'Telefone',
    'name' => 'telefone',
    'type' => 'text',
    'required' => 1,
],

'whatsapp' => [
    'label' => 'WhatsApp',
    'name' => 'whatsapp',
    'type' => 'text',
    'required' => 1,
],

// Endereço
'cep' => [
    'label' => 'CEP',
    'name' => 'cep',
    'type' => 'text',
    'required' => 1,
],

'endereco' => [
    'label' => 'Endereço',
    'name' => 'endereco',
    'type' => 'text',
    'required' => 1,
],

'numero' => [
    'label' => 'Número',
    'name' => 'numero',
    'type' => 'text',
    'required' => 1,
],

'complemento' => [
    'label' => 'Complemento',
    'name' => 'complemento',
    'type' => 'text',
    'required' => 0,
],

'bairro' => [
    'label' => 'Bairro',
    'name' => 'bairro',
    'type' => 'text',
    'required' => 1,
],

'estado' => [
    'label' => 'Estado',
    'name' => 'estado',
    'type' => 'select',
    'choices' => [
        'AC' => 'Acre',
        'AL' => 'Alagoas',
        // ... todos os estados
    ],
    'required' => 1,
],

// Localização (autocompleta via ViaCEP)
'latitude' => [
    'label' => 'Latitude',
    'name' => 'latitude',
    'type' => 'text',
    'readonly' => 1,
],

'longitude' => [
    'label' => 'Longitude',
    'name' => 'longitude',
    'type' => 'text',
    'readonly' => 1,
],

// Informações Adicionais
'horario_atendimento' => [
    'label' => 'Horário de Atendimento',
    'name' => 'horario_atendimento',
    'type' => 'textarea',
    'required' => 0,
],

'convenios' => [
    'label' => 'Convênios Aceitos',
    'name' => 'convenios',
    'type' => 'textarea',
    'required' => 0,
],

'formas_pagamento' => [
    'label' => 'Formas de Pagamento',
    'name' => 'formas_pagamento',
    'type' => 'checkbox',
    'choices' => [
        'dinheiro' => 'Dinheiro',
        'pix' => 'PIX',
        'cartao_credito' => 'Cartão de Crédito',
        'cartao_debito' => 'Cartão de Débito',
        'transferencia' => 'Transferência Bancária',
    ],
],

// Redes Sociais
'site_pessoal' => [
    'label' => 'Site Pessoal',
    'name' => 'site_pessoal',
    'type' => 'url',
    'required' => 0,
],

'instagram' => [
    'label' => 'Instagram',
    'name' => 'instagram',
    'type' => 'text',
    'placeholder' => '@usuario',
    'required' => 0,
],

'facebook' => [
    'label' => 'Facebook',
    'name' => 'facebook',
    'type' => 'url',
    'required' => 0,
],

'linkedin' => [
    'label' => 'LinkedIn',
    'name' => 'linkedin',
    'type' => 'url',
    'required' => 0,
],

// Status
'status_aprovacao' => [
    'label' => 'Status de Aprovação',
    'name' => 'status_aprovacao',
    'type' => 'select',
    'choices' => [
        'pendente' => 'Pendente',
        'aprovado' => 'Aprovado',
        'reprovado' => 'Reprovado',
    ],
    'default_value' => 'pendente',
],
```

---

## 5. FORMULÁRIO DE CADASTRO

### 5.1 Usando Contact Form 7

```html
<!-- Shortcode: [contact-form-7 id="123" title="Cadastro Fisioterapeuta"] -->

<div class="cadastro-fisioterapeuta">
    <h2>Cadastre-se Gratuitamente</h2>
    
    <fieldset>
        <legend>Informações Pessoais</legend>
        [text* nome_completo placeholder "Nome Completo"]
        [text* cpf_cnpj placeholder "CPF ou CNPJ"]
        [text* crefito placeholder "Registro CREFITO"]
        [email* email placeholder "Email"]
        [tel* telefone placeholder "Telefone"]
        [tel* whatsapp placeholder "WhatsApp"]
        [file foto_perfil filetypes:jpg|jpeg|png limit:2mb]
    </fieldset>

    <fieldset>
        <legend>Localização</legend>
        [text* cep id:cep placeholder "CEP"]
        [text* endereco id:endereco placeholder "Endereço"]
        [text* numero placeholder "Número"]
        [text complemento placeholder "Complemento"]
        [text* bairro id:bairro placeholder "Bairro"]
        [text* cidade id:cidade placeholder "Cidade"]
        [select* estado "Selecione" "AC" "AL" ... "SP" "RJ"]
    </fieldset>

    <fieldset>
        <legend>Especialidades</legend>
        [checkbox* especialidades use_label_element 
            "Fisioterapia Ortopédica" 
            "Fisioterapia Neurológica" 
            "Fisioterapia Respiratória"
            "Fisioterapia Pediátrica"
            "Fisioterapia Geriátrica"
            "Fisioterapia Desportiva"
            "RPG"
            "Pilates"
        ]
    </fieldset>

    <fieldset>
        <legend>Informações Profissionais</legend>
        [textarea descricao_profissional placeholder "Conte um pouco sobre você e sua experiência"]
        [textarea horarios placeholder "Horários de Atendimento (opcional)"]
        [textarea convenios placeholder "Convênios Aceitos (opcional)"]
    </fieldset>

    <fieldset>
        <legend>Redes Sociais (opcional)</legend>
        [url site placeholder "Site Pessoal"]
        [text instagram placeholder "Instagram (@usuario)"]
        [url facebook placeholder "Facebook"]
        [url linkedin placeholder "LinkedIn"]
    </fieldset>

    <div class="termos">
        [acceptance termos] Li e aceito os <a href="/termos-de-uso">Termos de Uso</a> 
        e a <a href="/politica-privacidade">Política de Privacidade</a>
    </div>

    [submit "Enviar Cadastro"]
</div>
```

### 5.2 Processamento do Formulário (functions.php)

```php
// Hook para processar o formulário CF7
add_action('wpcf7_before_send_mail', 'processar_cadastro_fisioterapeuta');

function processar_cadastro_fisioterapeuta($contact_form) {
    // Verifica se é o formulário correto
    if ($contact_form->id() != 123) { // ID do formulário
        return;
    }

    $submission = WPCF7_Submission::get_instance();
    $posted_data = $submission->get_posted_data();

    // Criar o post
    $fisio_id = wp_insert_post([
        'post_title'    => sanitize_text_field($posted_data['nome_completo']),
        'post_content'  => sanitize_textarea_field($posted_data['descricao_profissional']),
        'post_type'     => 'fisioterapeuta',
        'post_status'   => 'draft', // Pendente de aprovação
    ]);

    if ($fisio_id) {
        // Salvar campos ACF
        update_field('cpf_cnpj', $posted_data['cpf_cnpj'], $fisio_id);
        update_field('crefito', $posted_data['crefito'], $fisio_id);
        update_field('email_profissional', $posted_data['email'], $fisio_id);
        update_field('telefone', $posted_data['telefone'], $fisio_id);
        update_field('whatsapp', $posted_data['whatsapp'], $fisio_id);
        update_field('cep', $posted_data['cep'], $fisio_id);
        update_field('endereco', $posted_data['endereco'], $fisio_id);
        update_field('numero', $posted_data['numero'], $fisio_id);
        update_field('bairro', $posted_data['bairro'], $fisio_id);
        update_field('estado', $posted_data['estado'], $fisio_id);
        update_field('status_aprovacao', 'pendente', $fisio_id);
        // ... outros campos

        // Processar especialidades
        if (!empty($posted_data['especialidades'])) {
            $especialidades = $posted_data['especialidades'];
            wp_set_object_terms($fisio_id, $especialidades, 'especialidade');
        }

        // Upload da foto
        if (!empty($_FILES['foto_perfil'])) {
            $attachment_id = upload_foto_perfil($_FILES['foto_perfil']);
            if ($attachment_id) {
                set_post_thumbnail($fisio_id, $attachment_id);
            }
        }

        // Geocodificar endereço
        geocodificar_endereco($fisio_id);

        // Enviar notificação para admin
        notificar_admin_novo_cadastro($fisio_id);
    }
}
```

---

## 6. SISTEMA DE BUSCA

### 6.1 Formulário de Busca (Front-end)

```php
<!-- template-parts/search-form.php -->
<form class="busca-fisioterapeutas" method="GET" action="<?php echo home_url('/buscar'); ?>">
    <div class="search-fields">
        <div class="field">
            <label>O que você procura?</label>
            <select name="especialidade">
                <option value="">Todas as Especialidades</option>
                <?php
                $especialidades = get_terms(['taxonomy' => 'especialidade']);
                foreach ($especialidades as $esp) {
                    echo '<option value="' . $esp->slug . '">' . $esp->name . '</option>';
                }
                ?>
            </select>
        </div>

        <div class="field">
            <label>Onde?</label>
            <input type="text" name="cidade" placeholder="Digite sua cidade">
        </div>

        <div class="field">
            <label>CEP (opcional)</label>
            <input type="text" name="cep" placeholder="Digite seu CEP">
        </div>

        <button type="submit">Buscar Fisioterapeutas</button>
    </div>
</form>
```

### 6.2 Página de Resultados (page-buscar.php)

```php
<?php
get_header();

$args = [
    'post_type' => 'fisioterapeuta',
    'post_status' => 'publish',
    'posts_per_page' => 12,
    'paged' => get_query_var('paged') ? get_query_var('paged') : 1,
];

// Filtro por especialidade
if (!empty($_GET['especialidade'])) {
    $args['tax_query'] = [[
        'taxonomy' => 'especialidade',
        'field' => 'slug',
        'terms' => sanitize_text_field($_GET['especialidade']),
    ]];
}

// Filtro por cidade
if (!empty($_GET['cidade'])) {
    $args['meta_query'][] = [
        'key' => 'cidade',
        'value' => sanitize_text_field($_GET['cidade']),
        'compare' => 'LIKE',
    ];
}

// Filtro por proximidade (se CEP fornecido)
if (!empty($_GET['cep'])) {
    // Implementar lógica de geolocalização
    $coords = obter_coordenadas_cep($_GET['cep']);
    if ($coords) {
        // Ordenar por distância
        add_filter('posts_orderby', 'orderby_distance');
    }
}

$query = new WP_Query($args);
?>

<div class="resultados-busca">
    <div class="sidebar">
        <h3>Filtros</h3>
        <!-- Filtros aqui -->
    </div>

    <div class="grid-fisioterapeutas">
        <?php if ($query->have_posts()) : ?>
            <?php while ($query->have_posts()) : $query->the_post(); ?>
                <?php get_template_part('template-parts/card', 'fisioterapeuta'); ?>
            <?php endwhile; ?>
            
            <?php
            // Paginação
            the_posts_pagination();
            ?>
        <?php else : ?>
            <p>Nenhum fisioterapeuta encontrado.</p>
        <?php endif; ?>
        <?php wp_reset_postdata(); ?>
    </div>
</div>

<?php get_footer(); ?>
```

---

## 7. TEMPLATE DA PÁGINA INDIVIDUAL

### 7.1 single-fisioterapeuta.php

```php
<?php get_header(); ?>

<?php while (have_posts()) : the_post(); ?>
    <article class="fisioterapeuta-single">
        <div class="container">
            <div class="fisio-header">
                <div class="foto-perfil">
                    <?php the_post_thumbnail('large'); ?>
                </div>
                
                <div class="fisio-info">
                    <h1><?php the_title(); ?></h1>
                    <p class="crefito">CREFITO: <?php the_field('crefito'); ?></p>
                    
                    <div class="especialidades">
                        <?php
                        $termos = get_the_terms(get_the_ID(), 'especialidade');
                        if ($termos) {
                            foreach ($termos as $termo) {
                                echo '<span class="badge">' . $termo->name . '</span>';
                            }
                        }
                        ?>
                    </div>

                    <div class="contatos">
                        <a href="https://wa.me/55<?php the_field('whatsapp'); ?>" 
                           class="btn btn-whatsapp" target="_blank">
                            <i class="fab fa-whatsapp"></i> WhatsApp
                        </a>
                        <a href="tel:<?php the_field('telefone'); ?>" class="btn btn-phone">
                            <i class="fas fa-phone"></i> <?php the_field('telefone'); ?>
                        </a>
                    </div>
                </div>
            </div>

            <div class="fisio-content">
                <div class="main-content">
                    <section class="sobre">
                        <h2>Sobre</h2>
                        <?php the_content(); ?>
                    </section>

                    <section class="informacoes">
                        <h2>Informações</h2>
                        
                        <?php if (get_field('horario_atendimento')) : ?>
                            <div class="info-item">
                                <strong>Horário de Atendimento:</strong>
                                <p><?php the_field('horario_atendimento'); ?></p>
                            </div>
                        <?php endif; ?>

                        <?php if (get_field('convenios')) : ?>
                            <div class="info-item">
                                <strong>Convênios Aceitos:</strong>
                                <p><?php the_field('convenios'); ?></p>
                            </div>
                        <?php endif; ?>

                        <?php if (get_field('formas_pagamento')) : ?>
                            <div class="info-item">
                                <strong>Formas de Pagamento:</strong>
                                <p><?php echo implode(', ', get_field('formas_pagamento')); ?></p>
                            </div>
                        <?php endif; ?>
                    </section>

                    <?php
                    $redes = [
                        'site_pessoal' => ['label' => 'Site', 'icon' => 'fas fa-globe'],
                        'instagram' => ['label' => 'Instagram', 'icon' => 'fab fa-instagram'],
                        'facebook' => ['label' => 'Facebook', 'icon' => 'fab fa-facebook'],
                        'linkedin' => ['label' => 'LinkedIn', 'icon' => 'fab fa-linkedin'],
                    ];
                    
                    $tem_redes = false;
                    foreach ($redes as $campo => $info) {
                        if (get_field($campo)) {
                            $tem_redes = true;
                            break;
                        }
                    }
                    ?>

                    <?php if ($tem_redes) : ?>
                        <section class="redes-sociais">
                            <h2>Redes Sociais</h2>
                            <div class="social-links">
                                <?php foreach ($redes as $campo => $info) : ?>
                                    <?php if (get_field($campo)) : ?>
                                        <a href="<?php the_field($campo); ?>" target="_blank">
                                            <i class="<?php echo $info['icon']; ?>"></i>
                                            <?php echo $info['label']; ?>
                                        </a>
                                    <?php endif; ?>
                                <?php endforeach; ?>
                            </div>
                        </section>
                    <?php endif; ?>
                </div>

                <aside class="sidebar-localizacao">
                    <div class="box-localizacao">
                        <h3>Localização</h3>
                        <address>
                            <?php the_field('endereco'); ?>, <?php the_field('numero'); ?><br>
                            <?php if (get_field('complemento')) : ?>
                                <?php the_field('complemento'); ?><br>
                            <?php endif; ?>
                            <?php the_field('bairro'); ?> - <?php the_field('cidade'); ?>/<?php the_field('estado'); ?><br>
                            CEP: <?php the_field('cep'); ?>
                        </address>

                        <div class="mapa">
                            <?php
                            $lat = get_field('latitude');
                            $lng = get_field('longitude');
                            if ($lat && $lng) :
                            ?>
                                <iframe
                                    width="100%"
                                    height="300"
                                    frameborder="0"
                                    style="border:0"
                                    src="https://www.google.com/maps?q=<?php echo $lat; ?>,<?php echo $lng; ?>&output=embed"
                                    allowfullscreen>
                                </iframe>
                            <?php endif; ?>
                        </div>
                    </div>
                </aside>
            </div>
        </div>
    </article>
<?php endwhile; ?>

<?php get_footer(); ?>
```

---

## 8. DASHBOARD ADMINISTRATIVO

### 8.1 Customizar Colunas Admin

```php
// Adicionar colunas customizadas
add_filter('manage_fisioterapeuta_posts_columns', 'custom_fisioterapeuta_columns');
function custom_fisioterapeuta_columns($columns) {
    $new_columns = [];
    $new_columns['cb'] = $columns['cb'];
    $new_columns['featured_image'] = 'Foto';
    $new_columns['title'] = 'Nome';
    $new_columns['crefito'] = 'CREFITO';
    $new_columns['especialidades'] = 'Especialidades';
    $new_columns['cidade'] = 'Cidade';
    $new_columns['status_aprovacao'] = 'Status';
    $new_columns['contato'] = 'Contato';
    $new_columns['date'] = 'Data';
    
    return $new_columns;
}

// Preencher colunas customizadas
add_action('manage_fisioterapeuta_posts_custom_column', 'custom_fisioterapeuta_column_content', 10, 2);
function custom_fisioterapeuta_column_content($column, $post_id) {
    switch ($column) {
        case 'featured_image':
            echo get_the_post_thumbnail($post_id, array(50, 50));
            break;
        
        case 'crefito':
            echo get_field('crefito', $post_id);
            break;
        
        case 'especialidades':
            $terms = get_the_terms($post_id, 'especialidade');
            if ($terms) {
                $esp_names = array_map(function($term) {
                    return $term->name;
                }, $terms);
                echo implode(', ', $esp_names);
            }
            break;
        
        case 'cidade':
            echo get_field('cidade', $post_id) . '/' . get_field('estado', $post_id);
            break;
        
        case 'status_aprovacao':
            $status = get_field('status_aprovacao', $post_id);
            $class = '';
            switch ($status) {
                case 'aprovado':
                    $class = 'status-aprovado';
                    break;
                case 'pendente':
                    $class = 'status-pendente';
                    break;
                case 'reprovado':
                    $class = 'status-reprovado';
                    break;
            }
            echo '<span class="' . $class . '">' . ucfirst($status) . '</span>';
            break;
        
        case 'contato':
            echo get_field('whatsapp', $post_id);
            break;
    }
}

// Adicionar filtros
add_action('restrict_manage_posts', 'fisioterapeuta_admin_filters');
function fisioterapeuta_admin_filters() {
    global $typenow;
    
    if ($typenow == 'fisioterapeuta') {
        // Filtro por status de aprovação
        $status_atual = isset($_GET['status_aprovacao']) ? $_GET['status_aprovacao'] : '';
        ?>
        <select name="status_aprovacao">
            <option value="">Todos os Status</option>
            <option value="pendente" <?php selected($status_atual, 'pendente'); ?>>Pendentes</option>
            <option value="aprovado" <?php selected($status_atual, 'aprovado'); ?>>Aprovados</option>
            <option value="reprovado" <?php selected($status_atual, 'reprovado'); ?>>Reprovados</option>
        </select>
        <?php
    }
}
```

### 8.2 Página de Aprovação Rápida

```php
// Adicionar submenu personalizado
add_action('admin_menu', 'adicionar_menu_aprovacao');
function adicionar_menu_aprovacao() {
    add_submenu_page(
        'edit.php?post_type=fisioterapeuta',
        'Cadastros Pendentes',
        'Pendentes <span class="awaiting-mod count-1"><span class="pending-count">0</span></span>',
        'manage_options',
        'fisio-pendentes',
        'pagina_aprovacao_fisioterapeutas'
    );
}

function pagina_aprovacao_fisioterapeutas() {
    // Query para buscar pendentes
    $args = [
        'post_type' => 'fisioterapeuta',
        'post_status' => 'any',
        'meta_query' => [[
            'key' => 'status_aprovacao',
            'value' => 'pendente',
        ]],
        'posts_per_page' => -1,
    ];
    
    $pendentes = new WP_Query($args);
    
    ?>
    <div class="wrap">
        <h1>Cadastros Pendentes de Aprovação</h1>
        
        <?php if ($pendentes->have_posts()) : ?>
            <table class="wp-list-table widefat fixed striped">
                <thead>
                    <tr>
                        <th>Foto</th>
                        <th>Nome</th>
                        <th>CREFITO</th>
                        <th>Cidade</th>
                        <th>Especialidades</th>
                        <th>Data</th>
                        <th>Ações</th>
                    </tr>
                </thead>
                <tbody>
                    <?php while ($pendentes->have_posts()) : $pendentes->the_post(); ?>
                        <tr>
                            <td><?php the_post_thumbnail(array(50, 50)); ?></td>
                            <td><strong><?php the_title(); ?></strong></td>
                            <td><?php the_field('crefito'); ?></td>
                            <td><?php the_field('cidade'); ?>/<?php the_field('estado'); ?></td>
                            <td>
                                <?php
                                $terms = get_the_terms(get_the_ID(), 'especialidade');
                                if ($terms) {
                                    echo implode(', ', wp_list_pluck($terms, 'name'));
                                }
                                ?>
                            </td>
                            <td><?php echo get_the_date(); ?></td>
                            <td>
                                <a href="<?php echo admin_url('post.php?post=' . get_the_ID() . '&action=edit'); ?>" 
                                   class="button">Ver Detalhes</a>
                                <button class="button button-primary aprovar-fisio" 
                                        data-id="<?php echo get_the_ID(); ?>">
                                    Aprovar
                                </button>
                                <button class="button reprovar-fisio" 
                                        data-id="<?php echo get_the_ID(); ?>">
                                    Reprovar
                                </button>
                            </td>
                        </tr>
                    <?php endwhile; ?>
                </tbody>
            </table>
        <?php else : ?>
            <p>Não há cadastros pendentes no momento.</p>
        <?php endif; ?>
        
        <?php wp_reset_postdata(); ?>
    </div>
    <?php
}
```

---

## 9. AJAX E JAVASCRIPT

### 9.1 Aprovação via AJAX

```javascript
// assets/js/admin-aprovacao.js
jQuery(document).ready(function($) {
    $('.aprovar-fisio').on('click', function() {
        var postId = $(this).data('id');
        var $row = $(this).closest('tr');
        
        $.ajax({
            url: ajaxurl,
            type: 'POST',
            data: {
                action: 'aprovar_fisioterapeuta',
                post_id: postId,
                nonce: fisio_ajax.nonce
            },
            success: function(response) {
                if (response.success) {
                    $row.fadeOut();
                    alert('Fisioterapeuta aprovado com sucesso!');
                } else {
                    alert('Erro ao aprovar.');
                }
            }
        });
    });
});
```

```php
// functions.php - Handler AJAX
add_action('wp_ajax_aprovar_fisioterapeuta', 'aprovar_fisioterapeuta_ajax');
function aprovar_fisioterapeuta_ajax() {
    check_ajax_referer('fisio_nonce', 'nonce');
    
    $post_id = intval($_POST['post_id']);
    
    // Atualizar status
    update_field('status_aprovacao', 'aprovado', $post_id);
    
    // Publicar o post
    wp_update_post([
        'ID' => $post_id,
        'post_status' => 'publish',
    ]);
    
    // Enviar email de aprovação
    enviar_email_aprovacao($post_id);
    
    wp_send_json_success();
}
```

### 9.2 Autocomplete CEP (ViaCEP)

```javascript
// assets/js/cadastro.js
jQuery(document).ready(function($) {
    $('#cep').on('blur', function() {
        var cep = $(this).val().replace(/\D/g, '');
        
        if (cep.length == 8) {
            $.getJSON('https://viacep.com.br/ws/' + cep + '/json/', function(data) {
                if (!data.erro) {
                    $('#endereco').val(data.logradouro);
                    $('#bairro').val(data.bairro);
                    $('#cidade').val(data.localidade);
                    $('#estado').val(data.uf);
                }
            });
        }
    });
});
```

---

## 10. FUNÇÕES AUXILIARES

### 10.1 Geocodificação

```php
function geocodificar_endereco($post_id) {
    $endereco = get_field('endereco', $post_id);
    $numero = get_field('numero', $post_id);
    $cidade = get_field('cidade', $post_id);
    $estado = get_field('estado', $post_id);
    
    $endereco_completo = $endereco . ', ' . $numero . ' - ' . $cidade . ', ' . $estado . ', Brasil';
    $endereco_encoded = urlencode($endereco_completo);
    
    // Google Maps Geocoding API
    $api_key = 'SUA_API_KEY_AQUI';
    $url = "https://maps.googleapis.com/maps/api/geocode/json?address={$endereco_encoded}&key={$api_key}";
    
    $response = wp_remote_get($url);
    
    if (!is_wp_error($response)) {
        $body = json_decode(wp_remote_retrieve_body($response), true);
        
        if ($body['status'] == 'OK') {
            $lat = $body['results'][0]['geometry']['location']['lat'];
            $lng = $body['results'][0]['geometry']['location']['lng'];
            
            update_field('latitude', $lat, $post_id);
            update_field('longitude', $lng, $post_id);
        }
    }
}
```

### 10.2 Envio de Emails

```php
function enviar_email_aprovacao($post_id) {
    $email = get_field('email_profissional', $post_id);
    $nome = get_the_title($post_id);
    $link = get_permalink($post_id);
    
    $assunto = 'Seu cadastro foi aprovado!';
    $mensagem = "
    Olá {$nome},
    
    Seu cadastro no Portal da Fisioterapia foi aprovado!
    
    Seu perfil já está visível em: {$link}
    
    Agradecemos por fazer parte da nossa rede.
    
    Atenciosamente,
    Equipe Portal da Fisioterapia
    ";
    
    $headers = ['Content-Type: text/html; charset=UTF-8'];
    
    wp_mail($email, $assunto, nl2br($mensagem), $headers);
}

function notificar_admin_novo_cadastro($post_id) {
    $admin_email = get_option('admin_email');
    $nome = get_the_title($post_id);
    $edit_link = admin_url('post.php?post=' . $post_id . '&action=edit');
    
    $assunto = 'Novo cadastro de fisioterapeuta';
    $mensagem = "
    Um novo fisioterapeuta se cadastrou:
    
    Nome: {$nome}
    
    Aprovar/Ver detalhes: {$edit_link}
    ";
    
    wp_mail($admin_email, $assunto, $mensagem);
}
```

---

## 11. SEGURANÇA

### 11.1 Validações

```php
function validar_crefito($crefito) {
    // Validação básica do formato CREFITO: XXXXX-X/UF
    $pattern = '/^[0-9]{5}-[A-Z]{1}\/[A-Z]{2}$/';
    return preg_match($pattern, $crefito);
}

function validar_cpf($cpf) {
    $cpf = preg_replace('/[^0-9]/', '', $cpf);
    
    if (strlen($cpf) != 11) {
        return false;
    }
    
    // Validação completa de CPF
    // [implementar algoritmo de validação]
    
    return true;
}
```

### 11.2 Sanitização

```php
add_filter('wpcf7_posted_data', 'sanitizar_dados_formulario');
function sanitizar_dados_formulario($posted_data) {
    // Sanitizar telefones
    if (isset($posted_data['telefone'])) {
        $posted_data['telefone'] = preg_replace('/[^0-9]/', '', $posted_data['telefone']);
    }
    
    // Sanitizar CPF/CNPJ
    if (isset($posted_data['cpf_cnpj'])) {
        $posted_data['cpf_cnpj'] = preg_replace('/[^0-9]/', '', $posted_data['cpf_cnpj']);
    }
    
    return $posted_data;
}
```

---

## 12. SEO E PERFORMANCE

### 12.1 Schema.org (JSON-LD)

```php
function adicionar_schema_fisioterapeuta() {
    if (is_singular('fisioterapeuta')) {
        $schema = [
            '@context' => 'https://schema.org',
            '@type' => 'Physician',
            'name' => get_the_title(),
            'image' => get_the_post_thumbnail_url(get_the_ID(), 'large'),
            'telephone' => get_field('telefone'),
            'address' => [
                '@type' => 'PostalAddress',
                'streetAddress' => get_field('endereco') . ', ' . get_field('numero'),
                'addressLocality' => get_field('cidade'),
                'addressRegion' => get_field('estado'),
                'postalCode' => get_field('cep'),
                'addressCountry' => 'BR',
            ],
            'geo' => [
                '@type' => 'GeoCoordinates',
                'latitude' => get_field('latitude'),
                'longitude' => get_field('longitude'),
            ],
            'url' => get_permalink(),
        ];
        
        echo '<script type="application/ld+json">' . json_encode($schema) . '</script>';
    }
}
add_action('wp_head', 'adicionar_schema_fisioterapeuta');
```

### 12.2 Otimização de Imagens

```php
// Tamanhos personalizados de imagens
add_image_size('fisio-thumb', 300, 300, true);
add_image_size('fisio-card', 400, 400, true);
add_image_size('fisio-profile', 600, 600, true);

// Lazy loading automático
add_filter('wp_get_attachment_image_attributes', 'add_lazy_loading');
function add_lazy_loading($attr) {
    $attr['loading'] = 'lazy';
    return $attr;
}
```

---

## 13. CHECKLIST DE IMPLEMENTAÇÃO

### Fase 1 - Configuração Inicial
- [ ] Verificar configurações do servidor (PHP, MySQL)
- [ ] Instalar WordPress (se necessário)
- [ ] Instalar tema (Astra/GeneratePress/Hello)
- [ ] Instalar plugins essenciais
- [ ] Configurar SSL/HTTPS
- [ ] Configurar permalinks (/%postname%/)

### Fase 2 - Estrutura de Dados
- [ ] Criar Custom Post Type "Fisioterapeutas"
- [ ] Criar Taxonomia "Especialidades"
- [ ] Criar Taxonomia "Cidades"
- [ ] Configurar ACF (todos os campos)
- [ ] Popular especialidades iniciais

### Fase 3 - Formulários
- [ ] Criar formulário de cadastro (CF7/WPForms)
- [ ] Implementar processamento do formulário
- [ ] Configurar validações
- [ ] Testar upload de imagens
- [ ] Configurar emails

### Fase 4 - Templates Front-end
- [ ] Desenvolver página inicial
- [ ] Desenvolver página de busca
- [ ] Desenvolver página de resultados
- [ ] Desenvolver single-fisioterapeuta.php
- [ ] Desenvolver taxonomy-especialidade.php
- [ ] Criar cards/componentes reutilizáveis

### Fase 5 - Busca e Filtros
- [ ] Implementar busca básica
- [ ] Implementar filtros
- [ ] Implementar geolocalização
- [ ] Integrar Google Maps
- [ ] Implementar ordenação de resultados

### Fase 6 - Dashboard Admin
- [ ] Customizar colunas de listagem
- [ ] Criar página de aprovação
- [ ] Implementar AJAX para aprovações
- [ ] Configurar notificações
- [ ] Criar relatórios básicos

### Fase 7 - Integrações
- [ ] Integrar ViaCEP
- [ ] Integrar Google Maps API
- [ ] Integrar reCAPTCHA
- [ ] Configurar SMTP
- [ ] Integrar Google Analytics

### Fase 8 - SEO e Performance
- [ ] Instalar e configurar Yoast SEO
- [ ] Configurar Schema.org
- [ ] Otimizar imagens
- [ ] Configurar cache
- [ ] Testar velocidade (GTmetrix/PageSpeed)

### Fase 9 - Segurança
- [ ] Instalar Wordfence
- [ ] Configurar backups (UpdraftPlus)
- [ ] Implementar validações
- [ ] Testar formulários contra spam
- [ ] Revisar permissões de usuários

### Fase 10 - Testes
- [ ] Testar cadastro completo
- [ ] Testar aprovação/reprovação
- [ ] Testar busca e filtros
- [ ] Testar responsividade
- [ ] Testar emails
- [ ] Testar em diferentes navegadores

### Fase 11 - Lançamento
- [ ] Criar páginas institucionais (Sobre, Contato)
- [ ] Criar Termos de Uso
- [ ] Criar Política de Privacidade
- [ ] Configurar Google Ads
- [ ] Configurar Facebook Pixel
- [ ] Lançar site!

---

## 14. PLUGINS RECOMENDADOS - RESUMO

| Plugin | Propósito | Gratuito/Pago |
|--------|-----------|---------------|
| Advanced Custom Fields PRO | Campos personalizados | Pago |
| Contact Form 7 | Formulários | Gratuito |
| Yoast SEO | SEO | Gratuito |
| Wordfence Security | Segurança | Gratuito |
| WP Super Cache | Cache | Gratuito |
| Smush | Otimização de imagens | Gratuito |
| UpdraftPlus | Backup | Gratuito |
| WP Mail SMTP | Emails | Gratuito |
| Admin Columns | Gestão admin | Gratuito/Pago |
| Elementor/Gutenberg | Page builder | Gratuito |

---

**Próximo passo:** Iniciar desenvolvimento da Fase 1 (MVP)
