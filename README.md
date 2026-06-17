# Pure CSS Emoji Star Rating Widget - CodingNepal

Um componente de avaliação interativo (Rating Widget) moderno, lúdico e altamente responsivo desenvolvido exclusivamente com HTML5 e CSS3. O projeto apresenta um sistema de classificação por estrelas onde a reação de um emoji central muda dinamicamente de acordo com a pontuação selecionada pelo usuário, utilizando puramente técnicas avançadas de estilização e seletores irmãos em CSS, sem depender de JavaScript.

## Tecnologias Utilizadas

* HTML5: Estruturação semântica do card, uso de inputs ocultos do tipo radio (`<input type="radio">`) para gerenciar os estados de pontuação e tags `<label>` para renderizar as estrelas.
* CSS3: Estilização completa, uso de cantos suavizados, gerenciamento de profundidade com sombras e posicionamento preciso de imagens/SVGs.
* Animações em CSS: Aplicação de transições dinâmicas e transições de opacidade/deslocamento para alternar suavemente as expressões dos emojis.

## Funcionalidades e Técnicas Aplicadas

* Sistema de Rating Interativo em CSS Puro: Uso avançado da pseudo-classe `:checked` combinada com o seletor irmão geral (`~`) para iluminar as estrelas e alternar a exibição do emoji correspondente à nota clicada.
* Expressões Emocionais Dinâmicas: Exibição centralizada de emojis realistas (como a face irritada/brava para notas baixas) que se transformam conforme a interação do utilizador, aumentando o apelo visual da interface de feedback.
* Rodapé com Métricas Claras: Inclusão de uma barra divisória sutil na base inferior que organiza simetricamente uma chamada para ação ("Rate your experience") paralela ao contador dinâmico de pontuação ("0 out of 5").
* Layout Flutuante Limpo: O card principal branco apresenta cantos arredondados por meio de `border-radius` e uma leve projeção de sombra (`box-shadow`), centralizado perfeitamente com Flexbox sobre um plano de fundo amarelo plano e vibrante.

## Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone 
