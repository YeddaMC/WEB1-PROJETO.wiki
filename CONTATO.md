# FORMULÁRIO DE CONTATO

| Seção                     | HTML                                                                                     | CSS                                                                                                                                | JavaScript                                                                                                 |
|---------------------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| **HTML e Body**           | `<body>`                                                                                 | `body { font-family: Arial, sans-serif; background-color: #e0f7fa; padding: 20px; }`                                               | -                                                                                                          |
| **Navbar**                | `<div class="navbar"> <a href="index.html">🏠</a> </div>`                                  | `.navbar { background-color: #0056b3; padding: 10px; display: flex; justify-content: center; align-items: center; border: 2px double #072f60; border-radius: 10px; box-shadow: -5px 5px -3px 30px rgba(0, 72, 186, 0.6); -4px -4px 1px 5px rgba(0, 72, 186, 0.5); max-width: 92%; margin: auto; }` | -                                                                                                          |
| **Navbar Links**          | `<a href="index.html">🏠</a>`                                                             | `.navbar a { text-decoration: none; color: #000; }`                                                                                 | -                                                                                                          |
| **Container**             | `<div class="container"> ... </div>`                                                     | `.container { max-width: 90%; margin: auto; background: #fff; padding: 20px; border: 2px double #072f60; border-radius: 10px; box-shadow: -4px -4px 1px 5px rgba(0, 72, 186, 0.3); }` | -                                                                                                          |
| **Título do Formulário**  | `<h2>Formulário de Contato</h2>`                                                         | `h2 { text-align: center; color: #072f60; box-shadow: 5px 8px 12px rgba(0, 72, 186, 0.3); }`                                        | -                                                                                                          |
| **Grupo do Formulário**   | `<div class="grupo-formulario"> <label for="nome">Nome:</label> <input type="text" ...> </div>` | `.grupo-formulario { margin-bottom: 15px; box-shadow: 5px 8px 12px rgba(0, 72, 186, 0.3); }`                                        | -                                                                                                          |
| **Label**                 | `<label for="nome">Nome:</label>`                                                        | `label { display: block; margin-bottom: 5px; color: #072f60; box-shadow: 5px 8px 12px rgba(0, 72, 186, 0.3); }`                     | -                                                                                                          |
| **Input e Textarea**      | `<input type="text" id="nome" name="nome" required>`                                      | `input, textarea { width: 100%; padding: 10px; border: 4px double #072f60; border-radius: 5px; box-sizing: border-box; box-shadow: 5px 8px 12px rgba(0, 72, 186, 0.3); }` | -                                                                                                          |
| **Botão Enviar**          | `<button type="submit">Enviar</button>`                                                  | `button { display: block; width: 100%; padding: 10px; background-color: #007bff; color: white; border: none; border-radius: 5px; cursor: pointer; box-shadow: 5px 8px 12px rgba(0, 72, 186, 0.3); } button:hover { background-color: #0056b3; box-shadow: 5px 8px 12px rgba(0, 72, 186, 0.3); }` | -                                                                                                          |
| **Formulário**            | `<form action="https://formspree.io/f/mrbbkkpz" method="POST"> ... </form>`              | -                                                                                                                                  | `document.addEventListener('DOMContentLoaded', function() { const form = document.getElementById('contact-form'); form.addEventListener('submit', function(event) { const nome = document.getElementById('nome'); const email = document.getElementById('email'); const mensagem = document.getElementById('mensagem'); if (nome.value.trim() === '' || email.value.trim() === '' || mensagem.value.trim() === '') { event.preventDefault(); alert('Por favor, preencha todos os campos.'); } }); });` |

 ## required(html)
    atributo required em um campo de formulário HTML indica que aquele campo é obrigatório
**## Estrutura do Ouvinte de Evento no Código JavaScript**

1. **Adiciona um ouvinte de evento `DOMContentLoaded` ao documento**:
    ```javascript
   document.addEventListener('DOMContentLoaded', function() {
    ```
   - Adiciona um ouvinte que executa a função quando o documento HTML é completamente carregado.

2. **Seleciona o formulário pelo ID `contact-form`**:
    ```javascript
    const form = document.getElementById('contact-form');
    ```
    - Encontra o formulário e guarda uma referência a ele na variável `form`.

3. **Adiciona um ouvinte de evento `submit` ao formulário**:
    ```javascript
    form.addEventListener('submit', function(event) {
    ```
    - Adiciona um ouvinte que executa a função quando o formulário é submetido.

4. **Seleciona os campos do formulário pelos seus IDs**:
    ```javascript
    const nome = document.getElementById('nome');
    const email = document.getElementById('email');
    const mensagem = document.getElementById('mensagem');
    ```

5. **Verifica se algum campo está vazio**:
    ```javascript
    if (nome.value.trim() === '' || email.value.trim() === '' || mensagem.value.trim() === '') {
    ```

6. **Impede a submissão do formulário se houver campos vazios**:
    ```javascript
    event.preventDefault();
    ```

7. **Exibe um alerta solicitando o preenchimento dos campos**:
    ```javascript
    alert('Por favor, preencha todos os campos.');
    ```

8. **Fecha as funções e o evento**:
    ```javascript
    });
    });
    ```


## tabela js
| Seção                  | JavaScript                                                                                                      | Descrição                                                 |
|------------------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| **Definição de evento**| `document.addEventListener('DOMContentLoaded', function() { ... });`                                             | Garante que o script seja executado após o carregamento da página. |
| **Seleção do formulário**| `const form = document.getElementById('contact-form');`                                                        | Seleciona o formulário de contato pelo seu ID.            |
| **Evento de submissão**| `form.addEventListener('submit', function(event) { ... });`                                                     | Adiciona um ouvinte de evento para a submissão do formulário. |
| **Seleção de campos**  | `const nome = document.getElementById('nome');` <br> `const email = document.getElementById('email');` <br> `const mensagem = document.getElementById('mensagem');` | Seleciona os campos de nome, email e mensagem pelo seu ID. |
| **Verificação de campos**| `if (nome.value.trim() === '' || email.value.trim() === '' || mensagem.value.trim() === '') { ... }`           | Verifica se algum dos campos está vazio.                  |
| **Prevenção da submissão**| `event.preventDefault();`                                                                                   | Impede a submissão do formulário se houver campos vazios. |
| **Alerta de aviso**    | `alert('Por favor, preencha todos os campos.');`                                                                | Exibe um alerta solicitando que todos os campos sejam preenchidos. |


### Observações sobre o código Formspree
- **Uso**: O código HTML `<form action="https://formspree.io/f/(codigo)" method="POST"> ... </form>` define um formulário que usa o serviço [Formspree](https://formspree.io/) para enviar mensagens.
- **Funcionalidade**: 
  - **Formspree**: Um serviço que permite enviar formulários HTML diretamente para um endereço de email, sem a necessidade de criar um backend.
  - **Endpoint**: O URL `https://formspree.io/f/` é um endpoint  gerado pelo Formspree para este formulário.
  - **Método**: O método `POST`envia os dados do formulário para o servidor do Formspree.
- **Importante**:
  - Certifique-se de substituir o endpoint pelo seu próprio fornecido pelo Formspree ao criar um formulário.
  - Verifique se todos os campos do formulário têm o atributo `name` corretamente configurado, pois o Formspree utiliza esses nomes para mapear os dados enviados.


