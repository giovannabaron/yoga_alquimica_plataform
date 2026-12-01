# Yoga Alquímica

Plataforma web para acesso a aulas de yoga, gerenciamento de assinaturas e administração de conteúdo.

## Tecnologias

- React
- Vite
- React Router
- Supabase
- Mercado Pago

## Funcionalidades

- Cadastro e acesso de usuários
- Aviso de uso dos dados durante a criação da conta
- Assinaturas mensais e anuais
- Pagamento por Pix
- Área de aulas organizadas por nível
- Carrosséis horizontais para navegação pelas aulas
- Aulas gratuitas disponíveis sem assinatura
- Painel administrativo para cadastrar e remover aulas
- Gestão da validade das assinaturas dos usuários

## Desenvolvimento

Instale as dependências:

```bash
npm install
```

Inicie o servidor local:

```bash
npm run dev
```

Gere a versão de produção:

```bash
npm run build
```

Execute a verificação de lint:

```bash
npm run lint
```

## Configuração

O projeto utiliza Supabase para autenticação, banco de dados e funções serverless. As configurações de ambiente devem ser definidas no painel do provedor utilizado pelo projeto.

Consulte também:

- `supabase/PAGAMENTOS.md` para detalhes da integração de pagamentos
- `supabase/config.toml` para configurações locais do Supabase
