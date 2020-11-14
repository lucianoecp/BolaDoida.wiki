Graphical User Interface (GUI) - Tutorial básico
---------
## Sumário:
####    Introdução
####    Java Foundation Classes (JFC)
####	Containers
####	Components
####    Principais Componentes do Swing
####	LayoutManagers
---


### Introdução
Esse tutorial é um guia básico para utilização de algumas funcionalidades disponíveis nas bibliotecas de classes Java (Swing e AWT), que possibilitam a interação humano-máquina pela modalidade gráfica.

Antes de tudo, para a criação de uma Interface Gráfica do Usuário (GUI), se fazem necessários os elementos dos pacotes:

- java.awt: Abstract Windowing Toolkit (classes básicas);
- javax.swing: Swing Components, que oferece diversos elementos mais interessantes se comparado aos componentes definidos da classe java.awt.

### Java Foundation Classes (JFC):
- Conjunto de funcionalidades do Java que facilita a criação de interfaces gráficas (GUI) com elementos gráficos e interatividade.
- Os componentes Swing são um subconjunto do que a JFC disponibiliza para o programador.

### Swing: 
- Sua classes fazem parte de um conjunto mais genérico de capacidades gráficas, o JFC. 
- Totalmente implementado em Java, por isso se é mais flexível que o awt que é implementado em código nativo.
- Possui uma série de componentes gráficos que permitem a criação de aplicações com interfaces gráficas ricas, por exemplo:
	- Janelas;
	- Paineis;
	- Caixa de texto;
	- Caixas de seleção;
	- etc.

> Obs.: Existe também suporte a eventos

>Uma interface gráfica em Java é baseada em dois elementos, sendo eles: 

>**containers:** que agrupam e exibem componentes.

>**componentes:** que nada mais são que componentes gráficos, como botões, labels, scrollbars, etc.


---
### Containers:
-  todo programa que ofereça uma interface vai possuir pelo menos um container.
- podem conter diversos componentes.
- podem ter diversos componentes.
- O JFrame é o mais utilizado.

Exemplo: Como criar uma janela simples:
- AWT:

        class First extends Frame
        {  
            First()
            {  
                Button b=new Button("clique aqui");  
                b.setBounds(30,100,80,30);
                add(b);//adding button into frame  
                setSize(300,300);
                setLayout(null);
                setVisible(true); 
            }
            public static void main(String args[])
            {  
            First f=new First();
            }
        }  


- Swing:

        JFrame frame = new JFrame();
        frame.setSize(1940, 1080);
        frame.setLocation(100, 100);
        frame.setTitle(“Janela Principal”);

        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setVisible(true);

---
Components: 
- Componentes gráficos usados para criar a interface gráfica.
- São inseridos dentro dos containers ou até dentro de outros componentes.
- O Swing possui uma variedade de componentes, como:
    - Caixas de texto,
    - Combos boxes,
    - Radio bottons,
    - Botões,
    - etc...
---
### Principais componentes do swing

#### JLabel: permite escrever textos.

    JLabel l = new JLabel();
    l.setText(“Texto”);
    frame.add(l);

#### JTextField: Caixa de texto para entreda de dados.

    JTextField t = new JTextField();
    t.setText(“Texto digitado”);
    t.setColumns(15);
    frame.add(t);

#### JTextArea: Caixa de texto para entrada de dados com suporte a múltiplas linhas.

    JTextArea t = new JTextArea();
    t.setText(“Texto digitado\n em mais de uma linha”);
    t.setRows(5);
    t.setColumns(20);
    frame.add(t);

#### JComboBox: Caixa de seleção de itens.

    JComboBox c = new JComboBox();
    c.addItem(“Item 1”);
    c.addItem(“Item 2”);
    c.addItem(“Item 3”);
    c.addItem(“Item 4”);
    c.addItem(“Item n”);
    frame.add(c)
---
### Layout Managers
- Gerenciam a forma como os componentes devem ser organizados.
- A apresentação dos componentes se adapta de acordo com o redimensionamento da janela.
- O programador possui pouco dominio da posição dos componentes com alguns LayoutManagers.

#### FlowLayout:
- Os componentes são distribuidos da esquerda para a direita e de cima para baixo.
- Respeita o tamanho padrão dos componentes mesmo quando não houver espaço suficiente no container.

>Exempo:

    Panel c = new Panel();
    c.add(new Button("1"));
    c.add(new TextField(9));
    c.add(new Button("dois"));
    c.add(new Button("três"));

#### GridLayout:
- Similar ao FlowLayout, mas cada component é alocado em uma célula de tamanho igual. Ele possibilita a definição de um vetor ou matriz de células nas quais os componentes são alocados.
- Divide a área na forma de grade.
- Dispõe os elementos da esquerda para a direita de cima para baixo.
- Todos possuem o mesmo tamanho.

Exemplo:

    Panel c = new Panel();
    c.setLayout(new GridLayout(2,2));
    c.add(new Button("um"));
    c.add(new TextField(5));
    c.add(new Button("dois"));
    c.add(new Button("três"));

#### BoderLayout:
- É o Layout padrão para a maioria da aplicações gráficas.
- Ao se adicionar um componente, se faz necessário especificar em qual das áreas ele dever ser adicionado.
- Divide um container em 5 regioões (NORT, WEST, CENTER, EAST e SOUTH).

Exemplo 

    JPanel jpanel = new JPanel(new BorderLayout());
    JButton b = new JButton("Botão");
    jpanel.add(b, BorderLayout.CENTER);

    JFrame f = new JFrame();

    f.getContentPane().add(jpanel);
    f.pack();
    f.setVisible(true);

#### CardLayout:
- Usado para exibir um componente de cada vez como em uma pilha de cartas.
- somente o objeto que estiver acima pode ser visto.
  
>Métodos:
>  - first(Container), last(Container),
>  - next(Container). previous(Container),
>  - show(Container, String).

#### BoxLayout:
- Esse Layout respeita o tamanho padrão dos componentes.
- Coloca os componentes em uma linha ou coluna.
    - BoxLayout.X_AXIS: componentes em linha.
    - BoxLayout.Y_AXIS: componentes em coluna.

Exemplo:

    JPanel c =new JPanel();

    c.setLayout(new BoxLayout(c,BoxLayout.Y_AXIS));

    c.add(new JButton("um"));
    c.add(new JButton("dois"));
    c.add(new JButton("três"));
    c.add(new JButton("quatro"));

