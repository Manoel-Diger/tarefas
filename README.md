# md-tarefas

Aplicação web simples para gerenciamento de tarefas (To-Do List) desenvolvida com Django.

## Funcionalidades

- Adicionar, marcar como concluída e remover tarefas
- Barra de progresso com percentual de tarefas concluídas
- Interface simples e responsiva

## Instalação

1. Clone este repositório:
   ```
   git clone https://github.com/seu-usuario/md-tarefas.git
   cd md-tarefas
   ```

2. Crie e ative um ambiente virtual:
   ```
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   venv\Scripts\activate     # Windows
   ```

3. Instale as dependências:
   ```
   pip install -r requirements.txt
   ```

4. Execute as migrações do banco de dados:
   ```
   python manage.py migrate
   ```

5. Inicie o servidor de desenvolvimento:
   ```
   python manage.py runserver
   ```

6. Acesse em [http://localhost:8000/](http://localhost:8000/)

## Estrutura do Projeto

- `tarefas/` - App principal com modelos, views e templates
- `templates/tarefas/` - Templates HTML
- `static/` - Arquivos estáticos (CSS, JS, imagens)

## Contribuição

Pull requests são bem-vindos! Para mudanças maiores, abra uma issue primeiro para discutir o que você gostaria de modificar.

## Licença

Este projeto está licenciado sob a licença MIT.
