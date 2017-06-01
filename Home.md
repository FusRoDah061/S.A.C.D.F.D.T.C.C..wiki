# Menu interativo

## Introdução

- Cada item do menu é representado pela estrutura `_NODE`;
- Ao adicionar um item, deve-se alterar também a variável `QTD_ITENS`, adicionando +1 para cada item adicionado;
- A variável `LIST_START` define a linha inicial da lista, ou seja, a linha onde o primeiro item da lista será exibido.
- A função `void clear_line(int line)` imprime uma sequência de espaços em branco em cima da linha indicada por `line`.

## Como criar uma lista de itens

### Criar um item

Itens são criado dentro da função `void init_nodes(_NODE * nodes)`:

    //Item 1
    nodes[0].x = 9;
    nodes[0].y = 4;
    strcpy(nodes[0].value, "0");
    strcpy(nodes[0].label, "Item 1:");

Cada item é representado por um _NODE, definido como:

    //Estrutura que representa cada item da lista
    typedef struct
    {
        int x; //Coordenadas x da posição para a qual o cursor deve ser movido no console
        int y; //Coordenadas y da posição para a qual o cursor deve ser movido no console
        char value[15]; //Valor entrado pelo usuário
        char label[128]; //Descrição do item que será mostrado na tela

    }_NODE;

Onde:

- `x` e `y` são as coordenada da tela onde o cursor será posicionado para aquele item (que é um `_NODE`) específico. Essas coordenadas são referente à coluna (x, que varia de acordo com o tamanho do texto em `label`), e y que determina a linha que aquele item será posicionado.
- `value` se refere ao valor que aquele item irá armazenar. Esse valor é entrado pelo usuário, ao escolher o item e digitar um valor. Todos os valores entrados são tratados como `string`.
- `label` se refere ao "título" daquele item. A coordenada `y` do item depende do tamanho (quantidade de caracteres) desse título + 1 (um espaço é adicionado após o título ao mostrar o título do item).

Para acessar algum desses valores, usa-se a notação de `.`: `node.value` retorna o valor daquele item.

**Exemplo:**
Podemos definir um item da seguinte maneira:

    _NODE item;
    item.x = 0; //Será exibido na primeira coluna da tela (junto à margem esquerda)
    strcpy(item.value, "0"); //Inicializa o valor do item com algum valor (até 14 caracteres). Esse valor é o que vai ser exibido na frente do título do item
    strcpy(item.label, "Digite seu nome:"); //Esse é o título do item, que será exibido na lista
    item.y = 16; //Definimos a coluna baseada no tamanho do título (nesse caso, 15)

### Adicionar funcionalidades adicionais em um item

Para adicionar alguma funcionalidade extra em um item, estas são inseridas na função `void handle_ops(_NODE node, int index)`, onde `node` é o item da lista selecionado pelos usuário, e `index` é o índice (ou a posição do item no vetor de itens que armazenam os itens da lista) desse item selecionado pelo usuário. Para realizar um operação adicional, basta verificar se esse índice do parâmetro é o que deve disparar uma operação adicional.

**Exemplo:**

    void handle_ops(_NODE node, int index){

        mgotoxy(0, QTD_ITENS + 7);

        //index representa o índice do item, na ordem posição que este aparece na lista (começando em zero)
        switch(index){

        case 0:
            printf("\n------\nSoma:\n");
            int a, soma;

            printf("Digite A: ");
            scanf("%d", &a);

            soma = a + atoi(node.value) ;

            printf("\nSoma = %d\n", soma);
        }

    }

Nesse exemplo o item na posição `0` do vetor (e por consequência, o primeiro da lista) irá disparar o fluxo dentro do `case 0:`, onde `0` se refere ao índice do item.

## Exemplo completo

//Itens da lista
    _NODE nodes[QTD_ITENS];

    //Inicializa a lista
    init_nodes(nodes);

    int current_node = 0, //Item da lista no qual o cursor se encontra atualmente
        update_screen = TRUE; //Controla quando a lista deve ser atualizada. Inicia TRUE para que a lista seja desenhada na inicialização do programa

    char key; //Tecla pressionada no teclado

    do{

        if(update_screen == TRUE){

            //system("cls");

            mgotoxy(0, 0);

            printf("Navegue com as setas para cima e para baixo\nPressione ENTER em um item pra editá-lo\nPressione a tecla ESC para sair\n");

            //Imprime a lista
            int i;
            for(i = 0; i < QTD_ITENS; i++){
                printf("\n %s %s", nodes[i].label, nodes[i].value);
            }

            //Move o cursor para o item especificado por "current_node"
            update_caret(nodes[current_node]);
            //Indica para não atualizar a lista
            update_screen = FALSE;

        }

        //Lê a tecla pressionada no teclado
        key = getch();

        //Sobe um item na lista
        if(key == KEY_UP){

            //Sobe um item na lista. Caso já esteja no primeiro item, indica o último item como próximo.
            //Altera o valor do item, que será carregado ao final dessa iteração
            if(current_node <= 0){
                current_node = QTD_ITENS - 1;
            }
            else{
                current_node--;
            }

        }
        //Desce um item na lista
        else if(key == KEY_DOWN){

            //Desce um item na lista. Caso já esteja no último item, indica o primeiro item como próximo.
            //Altera o valor do item, que será carregado ao final dessa iteração
            if(current_node >= QTD_ITENS - 1){
                current_node = 0;
            }
            else{
                current_node++;
            }

        }
        //Seleciona um item na lista
        else if(key == KEY_ENTER){

            //Posiciona o cursor na posição de edição
            mgotoxy(0, QTD_ITENS + 5);
            printf("Digite um valor para o item: "); //Essa linha é apagada no final da edição

            //update_caret(coords, current_node);

            scanf("%14[^\n]", nodes[current_node].value);

            //Executa alguma operação adicional para o item
            handle_ops(nodes[current_node], current_node);

            //Limpa o buffer de entrada
            setbuf(stdin, NULL);
            fflush(stdin);

            //Limpa a linha de edição ( printf("Digite um valor para o item: "); )
            clear_line(QTD_ITENS + 5);

            update_screen = TRUE;
            update_caret(nodes[current_node]);

        }

        //Atualiza o cursor para a posição do item atual (ao pressionar a tecla cima/baixo, o cursor é atualizado aqui)
        update_caret(nodes[current_node]);

    }while(key != KEY_ESC);

    //Ao pressionar ESC o programa é finalizado
    mgotoxy(0, QTD_ITENS + 5);

    system("pause");